---
title: "Chapter 2: Mathematics for Microeconomics"
book: "Nicholson & Snyder, Microeconomic Theory: Basic Principles and Extensions, 12th Edition"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\中级微观经济学\\英文教材\\(Walter_Nicholson;_Christopher_M._Snyder)_Microeconomic_Theory_Basic_Principles_and_Extensions_12th_Edition.pdf"
pdf_pages: "45-110"
printed_pages: "21-86"
transcribed: "2026-12-25"
---

# Chapter 2　Mathematics for Microeconomics

Microeconomic models are constructed using a wide variety of mathematical techniques. In this chapter we provide a brief summary of some of the most important of these that you will encounter in this book. A major portion of the chapter concerns mathematical procedures for finding the optimal value of some function. Because we will frequently adopt the assumption that an economic actor seeks to maximize or minimize some function, we will encounter these procedures (most of which are based on calculus) many times.

After our detailed discussion of the calculus of optimization, we look into four topics that are covered more briefly. First, we look at a few special types of functions that arise in economics. Knowledge of properties of these functions can often be helpful in solving problems. Next, we provide a brief summary of integral calculus. Although integration is used in this book far less frequently than is differentiation, we will nevertheless encounter situations where we will want to use integrals to measure areas that are important to economic theory or to add up outcomes that occur over time or across many individuals. One particular use of integration is to examine problems in which the objective is to maximize a stream of outcomes over time. Our third added topic focuses on techniques to be used for such problems in dynamic optimization. Finally, the chapter concludes with a brief summary of mathematical statistics, which will be particularly useful in our study of economic behavior in uncertain situations.

## 2.1 MAXIMIZATION OF A FUNCTION OF ONE VARIABLE

We can motivate our study of optimization with a simple example. Suppose that a manager of a firm desires to maximize[1] the profits received from selling a particular good. Suppose also that the profits ($\pi$) received depend only on the quantity ($q$) of the good sold. Mathematically,

$$\pi = f(q).\tag{2.1}$$

> **[Note 1]**　Here we will generally explore maximization problems. A virtually identical approach would be taken to study minimization problems because maximization of $f(x)$ is equivalent to minimizing $-f(x)$.

Figure 2.1 shows a possible relationship between $\pi$ and $q$. Clearly, to achieve maximum profits, the manager should produce output $q^*$, which yields profits $\pi^*$. If a graph such as that of Figure 2.1 were available, this would seem to be a simple matter to be accomplished with a ruler.

![Figure 2.1](../images/chapter2/fig2-1-hypothetical-quantity-profit.png)

*Figure 2.1 Hypothetical relationship between quantity produced and profits.*

Suppose, however, as is more likely, the manager does not have such an accurate picture of the market. He or she may then try varying $q$ to see where a maximum profit is obtained. For example, by starting at $q_1$, profits from sales would be $\pi_1$. Next, the manager may try output $q_2$, observing that profits have increased to $\pi_2$. The commonsense idea that profits have increased in response to an increase in $q$ can be stated formally as

$$\frac{\pi_2 - \pi_1}{q_2 - q_1} > 0 \quad\text{or}\quad \frac{\Delta\pi}{\Delta q} > 0.\tag{2.2}$$

where the $\Delta$ notation is used to mean “the change in” $\pi$ or $q$. As long as $\Delta\pi/\Delta q$ is positive, profits are increasing and the manager will continue to increase output. For increases in output to the right of $q^*$, however, $\Delta\pi/\Delta q$ will be negative, and the manager will realize that a mistake has been made.

### 2.1.1 Derivatives

As you probably know, the limit of $\Delta\pi/\Delta q$ for small changes in $q$ is called the *derivative* of the function, $\pi = f(q)$, and is denoted by $d\pi/dq$ or $df/dq$ or $f'(q)$. More formally, the derivative of a function $\pi = f(q)$ at the point $q_1$ is defined as

$$\frac{d\pi}{dq} = \frac{df}{dq} = \lim_{h \to 0} \frac{f(q_1 + h) - f(q_1)}{h}.\tag{2.3}$$

Notice that the value of this ratio obviously depends on the point $q_1$ that is chosen. The derivative of a function may not always exist or it may be undefined at certain points. Most of the functions studied in this book are fully differentiable, however.

### 2.1.2 Value of the derivative at a point

A notational convention should be mentioned: Sometimes we wish to note explicitly the point at which the derivative is to be evaluated. For example, the evaluation of the derivative at the point $q = q_1$ could be denoted by

$$\left.\frac{d\pi}{dq}\right|_{q = q_1}.\tag{2.4}$$

At other times, we are interested in the value of $d\pi/dq$ for all possible values of $q$, and no explicit mention of a particular point of evaluation is made.

In the example of Figure 2.1,

$$\left.\frac{d\pi}{dq}\right|_{q = q_1} > 0,$$

whereas

$$\left.\frac{d\pi}{dq}\right|_{q = q_3} < 0.$$

What is the value of $d\pi/dq$ at $q^*$? It would seem to be 0 because the value is positive for values of $q$ less than $q^*$ and negative for values of $q$ greater than $q^*$. The derivative is the slope of the curve in question; this slope is positive to the left of $q^*$ and negative to the right of $q^*$. At the point $q^*$, the slope of $f(q)$ is 0.

### 2.1.3 First-order condition for a maximum

This result is general. For a function of one variable to attain its maximum value at some point, the derivative at that point (if it exists) must be 0. Hence if a manager could estimate the function $f(q)$ from some sort of real-world data, it would theoretically be possible to find the point where $df/dq = 0$. At this optimal point (say, $q^*$),

$$\left.\frac{df}{dq}\right|_{q = q^*} = 0.\tag{2.5}$$

### 2.1.4 Second-order conditions

An unsuspecting manager could be tricked, however, by a naive application of this first-derivative rule alone. For example, suppose that the profit function looks like that shown in either Figure 2.2a or 2.2b. If the profit function is that shown in Figure 2.2a, the manager, by producing where $d\pi/dq = 0$, will choose point $q_a^*$. This point in fact yields minimum, not maximum, profits for the manager. Similarly, if the profit function is that shown in Figure 2.2b, the manager will choose point $q_b^*$, which, although it yields a profit greater than that for any output lower than $q_b^*$, is certainly inferior to any output greater than $q_b^*$. These situations illustrate the mathematical fact that $d\pi/dq = 0$ is a *necessary* condition for a maximum, but not a *sufficient* condition. To ensure that the chosen point is indeed a maximum point, a second condition must be imposed.

Intuitively, this additional condition is clear: The profit available by producing either a bit more or a bit less than $q^*$ must be smaller than that available from $q^*$. If this is not true, the manager can do better than $q^*$. Mathematically, this means that $d\pi/dq$ must be greater than 0 for $q < q^*$ and must be less than 0 for $q > q^*$. Therefore, at $q^*$, $d\pi/dq$ must be decreasing. Another way of saying this is that the derivative of $d\pi/dq$ must be negative at $q^*$.

![Figure 2.2](../images/chapter2/fig2-2-misleading-profit-functions.png)

*Figure 2.2 Two profit functions that give misleading results if the first derivative rule is applied uncritically.*

### 2.1.5 Second derivatives

The derivative of a derivative is called a *second derivative* and is denoted by

$$\frac{d^2\pi}{dq^2} \quad\text{or}\quad \frac{d^2f}{dq^2} \quad\text{or}\quad f''(q).$$

The additional condition for $q^*$ to represent a (local) maximum is therefore

$$\left.\frac{d^2\pi}{dq^2}\right|_{q = q^*} = \left.f''(q)\right|_{q = q^*} < 0,\tag{2.6}$$

where the notation is again a reminder that this second derivative is to be evaluated at $q^*$.

Hence, although Equation 2.5 ($d\pi/dq = 0$) is a necessary condition for a maximum, that equation must be combined with Equation 2.6 ($d^2\pi/dq^2 < 0$) to ensure that the point is a local maximum for the function. Therefore, Equations 2.5 and 2.6 together are sufficient conditions for such a maximum. Of course, it is possible that by a series of trials the manager may be able to decide on $q^*$ by relying on market information rather than on mathematical reasoning (remember Friedman’s poolplayer analogy). In this book we shall be less interested in how the point is discovered than in its properties and how the point changes when conditions change. A mathematical development will be helpful in answering these questions.

### 2.1.6 Rules for finding derivatives

Here are a few familiar rules for taking derivatives of a function of a single variable. We will use these at many places in this book.

1. If $a$ is a constant, then $da/dx = 0$.
2. If $a$ is a constant, then $\dfrac{d[af(x)]}{dx} = af'(x)$.
3. If $a$ is a constant, then $\dfrac{dx^a}{dx} = ax^{a-1}$.
4. $\dfrac{d\ln x}{dx} = \dfrac{1}{x}$ where $\ln$ signifies the logarithm to the base $e$ ($e = 2.71828$).
5. $\dfrac{da^x}{dx} = a^x\ln a$ for any constant $a$. A particular case of this rule is $de^x/dx = e^x$.

Now suppose that $f(x)$ and $g(x)$ are two functions of $x$ and that $f'(x)$ and $g'(x)$ exist, then:

6. $\dfrac{d[f(x) + g(x)]}{dx} = f'(x) + g'(x)$.
7. $\dfrac{d[f(x)\cdot g(x)]}{dx} = f(x)g'(x) + f'(x)g(x)$.
8. $\dfrac{d[f(x)/g(x)]}{dx} = \dfrac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}$, provided that $g(x) \neq 0$.

Finally, if $y = f(x)$ and $x = g(z)$ and if both $f'(x)$ and $g'(z)$ exist, then

9. $\dfrac{dy}{dz} = \dfrac{dy}{dx}\cdot\dfrac{dx}{dz} = \dfrac{df}{dx}\cdot\dfrac{dg}{dz}$.

This result is called the *chain rule*. It provides a convenient way to study how one variable ($z$) affects another variable ($y$) solely through its influence on some intermediate variable ($x$). Some examples are

10. $\dfrac{de^{ax}}{dx} = \dfrac{de^{ax}}{d(ax)}\cdot\dfrac{d(ax)}{dx} = e^{ax}\cdot a = ae^{ax}$.
11. $\dfrac{d[\ln(ax)]}{dx} = \dfrac{d[\ln(ax)]}{d(ax)}\cdot\dfrac{d(ax)}{dx} = \dfrac{1}{ax}\cdot a = \dfrac{1}{x}$.
12. $\dfrac{d[\ln(x^2)]}{dx} = \dfrac{d[\ln(x^2)]}{d(x^2)}\cdot\dfrac{d(x^2)}{dx} = \dfrac{1}{x^2}\cdot 2x = \dfrac{2}{x}$.

**Example 2.1　Profit Maximization**

Suppose that the relationship between profits ($\pi$) and quantity produced ($q$) is given by

$$\pi(q) = 1{,}000q - 5q^2.\tag{2.7}$$

A graph of this function would resemble the parabola shown in Figure 2.1. The value of $q$ that maximizes profits can be found by differentiation:

$$\frac{d\pi}{dq} = 1{,}000 - 10q = 0.\tag{2.8}$$

Thus,

$$q^* = 100.\tag{2.9}$$

At $q = 100$, Equation 2.7 shows that profits are 50,000—the largest value possible. If, for example, the firm opted to produce $q = 50$, profits would be 37,500. At $q = 200$, profits are precisely 0.

That $q = 100$ is a “global” maximum can be shown by noting that the second derivative of the profit function is $-10$ (see Equation 2.8). Hence the rate of increase in profits is always decreasing—up to $q = 100$ this rate of increase is still positive, but beyond that point it becomes negative. In this example, $q = 100$ is the only local maximum value for the function $\pi$. With more complex functions, however, there may be several such maxima.

**QUERY:** Suppose that a firm’s output ($q$) is determined by the amount of labor ($l$) it hires according to the function $q = 2\sqrt{l}$. Suppose also that the firm can hire all the labor it wants at <span>&#36;</span>10 per unit and sells its output at <span>&#36;</span>50 per unit. Therefore, profits are a function of $l$ given by $\pi(l) = 100\sqrt{l} - 10l$. How much labor should this firm hire to maximize profits, and what will those profits be?

## 2.2 FUNCTIONS OF SEVERAL VARIABLES

Economic problems seldom involve functions of only a single variable. Most goals of interest to economic agents depend on several variables, and trade-offs must be made among these variables. For example, the *utility* an individual receives from activities as a consumer depends on the amount of each good consumed. For a firm’s *production function*, the amount produced depends on the quantity of labor, capital, and land devoted to production. In these circumstances, this dependence of one variable ($y$) on a series of other variables ($x_1, x_2, \dots, x_n$) is denoted by

$$y = f(x_1, x_2, \dots, x_n).\tag{2.10}$$

### 2.2.1 Partial derivatives

We are interested in the point at which $y$ reaches a maximum and in the trade-offs that must be made to reach that point. It is again convenient to picture the agent as changing the variables at his or her disposal (the $x$’s) to locate a maximum. Unfortunately, for a function of several variables, the idea of *the* derivative is not well defined. Just as the steepness of ascent when climbing a mountain depends on which direction you go, so does the slope (or derivative) of the function depend on the direction in which it is taken. Usually, the only directional slopes of interest are those that are obtained by increasing one of the $x$’s while holding all the other variables constant (the analogy for mountain climbing might be to measure slopes only in a north–south or east–west direction). These directional slopes are called *partial derivatives*. The partial derivative of $y$ with respect to (i.e., in the direction of) $x_1$ is denoted by

$$\frac{\partial y}{\partial x_1}\quad\text{or}\quad \frac{\partial f}{\partial x_1}\quad\text{or}\quad f_{x_1}\quad\text{or}\quad f_1.$$

It is understood that in calculating this derivative all the other $x$’s are held constant. Again it should be emphasized that the numerical value of this slope depends on the value of $x_1$ and on the (preassigned and constant) values of $x_2, \dots, x_n$.

A somewhat more formal definition of the partial derivative is

$$\left.\frac{\partial f}{\partial x_1}\right|_{\bar{x}_2, \dots, \bar{x}_n} = \lim_{h \to 0} \frac{f(x_1 + h, \bar{x}_2, \dots, \bar{x}_n) - f(x_1, \bar{x}_2, \dots, \bar{x}_n)}{h},\tag{2.11}$$

where the notation is intended to indicate that $x_2, \dots, x_n$ are all held constant at the preassigned values $\bar{x}_2, \dots, \bar{x}_n$ so the effect of changing $x_1$ only can be studied. Partial derivatives with respect to the other variables ($x_2, \dots, x_n$) would be calculated in a similar way.

### 2.2.2 Calculating partial derivatives

It is easy to calculate partial derivatives. The calculation proceeds as for the usual derivative by *treating* $x_2, \dots, x_n$ *as constants* (which indeed they are in the definition of a partial derivative). Consider the following examples.

1. If $y = f(x_1, x_2) = ax_1^2 + bx_1x_2 + cx_2^2$, then

    $$\frac{\partial f}{\partial x_1} = f_1 = 2ax_1 + bx_2,$$

    and

    $$\frac{\partial f}{\partial x_2} = f_2 = bx_1 + 2cx_2.$$

Notice that $\partial f/\partial x_1$ is in general a function of both $x_1$ and $x_2$; therefore, its value will depend on the particular values assigned to these variables. It also depends on the parameters $a$, $b$, and $c$, which do not change as $x_1$ and $x_2$ change.

2. If $y = f(x_1, x_2) = e^{ax_1 + bx_2}$, then

    $$\frac{\partial f}{\partial x_1} = f_1 = ae^{ax_1 + bx_2},$$

    and

    $$\frac{\partial f}{\partial x_2} = f_2 = be^{ax_1 + bx_2}.$$

3. If $y = f(x_1, x_2) = a\ln x_1 + b\ln x_2$, then

    $$\frac{\partial f}{\partial x_1} = f_1 = \frac{a}{x_1},$$

    and

    $$\frac{\partial f}{\partial x_2} = f_2 = \frac{b}{x_2}.$$

Notice here that the treatment of $x_2$ as a constant in the derivation of $\partial f/\partial x_1$ causes the term $b\ln x_2$ to disappear on differentiation because it does not change when $x_1$ changes. In this case, unlike our previous examples, the size of the effect of $x_1$ on $y$ is independent of the value of $x_2$. In other cases, the effect of $x_1$ on $y$ will depend on the level of $x_2$.

### 2.2.3 Partial derivatives and the ceteris paribus assumption

In Chapter 1, we described the way in which economists use the ceteris paribus assumption in their models to hold constant a variety of outside influences, so the particular relationship being studied can be explored in a simplified setting. Partial derivatives are a precise mathematical way of representing this approach; that is, they show how changes in one variable affect some outcome when other influences are held constant—exactly what economists need for their models. For example, Marshall’s demand curve shows the relationship between price ($p$) and quantity ($q$) demanded when other factors are held constant. Using partial derivatives, we could represent the slope of this curve by $\partial q/\partial p$ to indicate the ceteris paribus assumptions that are in effect. The fundamental law of demand—that price and quantity move in opposite directions when other factors do not change—is therefore reflected by the mathematical statement $\partial q/\partial p < 0$. Again, the use of a partial derivative serves as a reminder of the ceteris paribus assumptions that surround the law of demand—that is, the law of demand only holds when the other factors that affect demand (such as income or other prices) are held constant.

### 2.2.4 Partial derivatives and units of measurement

In mathematics relatively little attention is paid to how variables are measured. In fact, most often no explicit mention is made of the issue. However, the variables used in economics usually refer to real-world magnitudes; therefore, we must be concerned with how they are measured. Perhaps the most important consequence of choosing units of measurement is that the partial derivatives often used to summarize economic behavior will reflect these units. For example, if $q$ represents the quantity of gasoline demanded by all U.S. consumers during a given year (measured in billions of gallons) and $p$ represents the price in dollars per gallon, then $\partial q/\partial p$ will measure the change in demand (in billions of gallons per year) for a dollar per gallon change in price. The numerical size of this derivative depends on how $q$ and $p$ are measured. A decision to measure consumption in millions of gallons per year would multiply the size of the derivative by 1,000, whereas a decision to measure price in cents per gallon would reduce it by a factor of 100.

The dependence of the numerical size of partial derivatives on the chosen units of measurement poses problems for economists. Although many economic theories make predictions about the sign (direction) of partial derivatives, any predictions about the numerical magnitude of such derivatives would be contingent on how authors chose to measure their variables. Making comparisons among studies could prove practically impossible, especially given the wide variety of measuring systems in use around the world. For this reason, economists have chosen to adopt a different, unit-free way to measure quantitative impacts.

### 2.2.5 Elasticity—a general definition

Economists use elasticities to summarize virtually all the quantitative impacts that are of interest to them. Because such measures focus on the proportional effect of a change in one variable on another, they are unit-free—the units “cancel out” when the elasticity is calculated. For example, suppose that $y$ is a function of $x$ (which we can denote by $y(x)$). Then the elasticity of $y$ with respect to $x$ (which we will denote by $e_{y,x}$) is defined as

$$e_{y,x} = \frac{\frac{\Delta y}{y}}{\frac{\Delta x}{x}} = \frac{\Delta y}{\Delta x}\cdot\frac{x}{y} = \frac{dy(x)}{dx}\cdot\frac{x}{y}\tag{2.12}$$

If the variable $y$ depends on several variables in addition to $x$ (as will often be the case), the derivative in Equation 2.12 would be replaced by a partial derivative. In either case, the units in which $y$ and $x$ are measured cancel out in the definition of elasticity; the result is a figure that is a pure number with no dimensions. This makes it possible for economists to compare elasticities across different countries or across rather different goods. You should already be familiar with the price elasticities of demand and supply usually encountered in a first economics course. Throughout this book you will encounter many more such concepts.

**Example 2.2　Elasticity and Functional Form**

The definition in Equation 2.12 makes clear that elasticity should be evaluated at a specific point on a function. In general the value of this parameter would be expected to vary across different ranges of the function. This observation is most clearly shown in the case where $y$ is a linear function of $x$ of the form

$$y = a + bx + \text{other terms.}$$

In this case,

$$e_{y,x} = \frac{dy}{dx}\cdot\frac{x}{y} = b\cdot\frac{x}{y} = b\cdot\frac{x}{a + bx + \dots},\tag{2.13}$$

which makes clear that $e_{y,x}$ is not constant. Hence for linear functions it is especially important to note the point at which elasticity is to be computed.

If the functional relationship between $y$ and $x$ is of the exponential form

$$y = ax^b,$$

then the elasticity is a constant, independent of where it is measured:

$$e_{y,x} = \frac{dy}{dx}\cdot\frac{x}{y} = abx^{b-1}\cdot\frac{x}{ax^b} = b.$$

A logarithmic transformation of this equation also provides a convenient alternative definition of elasticity. Because

$$\ln y = \ln a + b\ln x,$$

we have

$$e_{y,x} = b = \frac{d\ln y}{d\ln x}.\tag{2.14}$$

Hence elasticities can be calculated through “logarithmic differentiation.” As we shall see, this is frequently the easiest way to proceed in making such calculations.

**QUERY:** Are there any functional forms in addition to the exponential that have a constant elasticity, at least over some range?

### 2.2.6 Second-order partial derivatives

The partial derivative of a partial derivative is directly analogous to the second derivative of a function of one variable and is called a *second-order partial derivative*. This may be written as

$$\frac{\partial(\partial f/\partial x_i)}{\partial x_j}$$

or more simply as

$$\frac{\partial^2 f}{\partial x_j\partial x_i} = f_{ij}.\tag{2.15}$$

For the examples discussed previously:

1. $y = f(x_1, x_2) = ax_1^2 + bx_1x_2 + cx_2^2$

    $$f_{11} = 2a$$

    $$f_{12} = b$$

    $$f_{21} = b$$

    $$f_{22} = 2c$$

2. $y = f(x_1, x_2) = e^{ax_1 + bx_2}$

    $$f_{11} = a^2e^{ax_1 + bx_2}$$

    $$f_{12} = abe^{ax_1 + bx_2}$$

    $$f_{21} = abe^{ax_1 + bx_2}$$

    $$f_{22} = b^2e^{ax_1 + bx_2}$$

3. $y = a\ln x_1 + b\ln x_2$

    $$f_{11} = -ax_1^{-2}$$

    $$f_{12} = 0$$

    $$f_{21} = 0$$

    $$f_{22} = -bx_2^{-2}$$

### 2.2.7 Young’s theorem

These examples illustrate the mathematical result that, under general conditions, the order in which partial differentiation is conducted to evaluate second-order partial derivatives does not matter. That is,

$$f_{ij} = f_{ji}\tag{2.16}$$

for any pair of variables $x_i$, $x_j$. This result is sometimes called *Young’s theorem*. For an intuitive explanation of the theorem, we can return to our mountain-climbing analogy. In this example, the theorem states that the gain in elevation a hiker experiences depends on the directions and distances traveled, but not on the order in which these occur. That is, the gain in altitude is independent of the actual path taken as long as the hiker proceeds from one set of map coordinates to another. He or she may, for example, go one mile north, then one mile east or proceed in the opposite order by first going one mile east, then one mile north. In either case, the gain in elevation is the same because in both cases the hiker is moving from one specific place to another. In later chapters we will make good use of this result because it provides a convenient way of showing some of the predictions that economic models make about behavior.[2]

> **[Note 2]**　Young’s theorem implies that the matrix of the second-order partial derivatives of a function is symmetric. This symmetry offers a number of economic insights. For a brief introduction to the matrix concepts used in economics, see the Extensions to this chapter.

### 2.2.8 Uses of second-order partials

Second-order partial derivatives will play an important role in many of the economic theories that are developed throughout this book. Probably the most important examples relate to the “own” second-order partial, $f_{ii}$. This function shows how the marginal influence of $x_i$ on $y$ (i.e., $\partial y/\partial x_i$) changes as the value of $x_i$ increases. A negative value for $f_{ii}$ is the mathematical way of indicating the economic idea of diminishing marginal effectiveness. Similarly, the cross-partial $f_{ij}$ indicates how the marginal effectiveness of $x_i$ changes as $x_j$ increases. The sign of this effect could be either positive or negative. Young’s theorem indicates that, in general, such cross-effects are symmetric. More generally, the second-order partial derivatives of a function provide information about the curvature of the function. Later in this chapter we will see how such information plays an important role in determining whether various second-order conditions for a maximum are satisfied. They also play an important role in determining the signs of many important derivatives in economic theory.

### 2.2.9 The chain rule with many variables

Calculating partial derivatives can be rather complicated in cases where some variables depend on other variables. As we will see, in many economic problems it can be hard to tell exactly how to proceed in differentiating complex functions. In this section we illustrate a few simple cases that should help you to get the general idea. We start with looking at how the “chain rule” discussed earlier in a single-variable context can be generalized to many variables. Specifically, suppose that $y$ is a function of three variables, $y = f(x_1, x_2, x_3)$. Suppose further that each of these $x$’s is itself a function of a single parameter, say $a$. Hence we can write $y = f[x_1(a), x_2(a), x_3(a)]$. Now we can ask how a change in $a$ affects the value of $y$, using the chain rule:

$$\frac{dy}{da} = \frac{\partial f}{\partial x_1}\cdot\frac{dx_1}{da} + \frac{\partial f}{\partial x_2}\cdot\frac{dx_2}{da} + \frac{\partial f}{\partial x_3}\cdot\frac{dx_3}{da}.\tag{2.17}$$

In words, changes in $a$ affect each of the $x$’s, and then these changes in the $x$’s affect the final value of $y$. Of course, some of the terms in this expression may be zero. That would be the case if one of the $x$’s is not affected by $a$ or if a particular $x$ had no effect on $y$ (in which case it should not be in the function). But this version of the chain rule shows that $a$ can influence $y$ through many routes.[3] In our economic models we will want to be sure that all those routes are taken into account.

> **[Note 3]**　If the $x$’s in Equation 2.17 depended on several parameters, all the derivatives in the equation would be partial derivatives to indicate that the chain rule looks at the effect of only one parameter at a time, holding the others constant.

**Example 2.3　Using the Chain Rule**

As a simple (and probably unappetizing) example, suppose that each week a pizza fanatic consumes three kinds of pizza, denoted by $x_1$, $x_2$, and $x_3$. Type 1 pizza is a simple cheese pizza costing $p$ per pie. Type 2 pizza adds two toppings and costs $2p$. Type 3 pizza is the house special, which includes five toppings and costs $3p$. To ensure a (modestly) diversified menu, this fanatic decides to allocate <span>&#36;</span>30 each week to each type of pizza. Here we wish to examine how the total number of pizzas purchased is affected by the underlying price $p$. Notice that this problem includes a single exogenous variable, $p$, which is set by the pizza shop. The quantities of each pizza purchased (and total purchases) are the endogenous variables in the model.

Because of the way this fanatic budgets his pizza purchases, the quantity purchased of each type depends only on the price $p$. Specifically, $x_1 = 30/p$, $x_2 = 30/2p$, $x_3 = 30/3p$. Now total pizza purchases ($y$) are given by

$$y = f[x_1(p), x_2(p), x_3(p)] = x_1(p) + x_2(p) + x_3(p).\tag{2.18}$$

Applying the chain rule from Equation 2.17 to this function yields:

$$\frac{dy}{dp} = f_1\cdot\frac{dx_1}{dp} + f_2\cdot\frac{dx_2}{dp} + f_3\cdot\frac{dx_3}{dp} = -30p^{-2} - 15p^{-2} - 10p^{-2} = -55p^{-2}.\tag{2.19}$$

We can interpret this with a numerical illustration. Suppose that initially $p = 5$. With this price total pizza purchases will be 11 pies. Equation 2.19 implies that each unit price increase would reduce purchases by 2.2 (=55/25) pies, but such a change is too large for calculus (which assumes small changes) to work correctly. Therefore, instead, let’s assume $p$ increases by 5 cents to $p = 5.05$. Equation 2.19 now predicts that total pizza purchases will decrease by 0.11 pies (0.05 × 55/25). If we calculate pie purchases directly, we get $x_1 = 5.94$, $x_2 = 2.97$, $x_3 = 1.98$. Hence total pies purchased are 10.89—a reduction of 0.11 from the original level, just what was predicted by Equation 2.19.

**QUERY:** It should be obvious that a far easier way to solve this problem would be to define total pie purchases ($y$) directly as a function of $p$. Provide a proof using this approach, and then describe some reasons why this simpler approach may not always be possible to implement.

One special case of this chain rule might be explicitly mentioned here. Suppose $x_3(a) = a$. That is, suppose that the parameter $a$ enters directly into the determination of $y = f[x_1(a), x_2(a), a]$. In this case, the effect of $a$ on $y$ can be written as:[4]

$$\frac{dy}{da} = \frac{\partial f}{\partial x_1}\cdot\frac{dx_1}{da} + \frac{\partial f}{\partial x_2}\cdot\frac{dx_2}{da} + \frac{\partial f}{\partial a}.\tag{2.20}$$

> **[Note 4]**　The expression in Equation 2.20 is sometimes called the *total derivative* or *full derivative* of the function $f$, although this usage is not consistent across various fields of applied mathematics.

This shows that the effect of $a$ on $y$ can be decomposed into two different kinds of effects: (1) a direct effect (which is given by $f_a$) and (2) an indirect effect that operates only through the ways in which $a$ affects the $x$’s. In many economic problems, analyzing these two effects separately can provide a number of important insights.

### 2.2.10 Implicit functions

If the value of a function is held constant, an implicit relationship is created among the independent variables that enter into the function. That is, the independent variables can no longer take on any values, but must instead take on only that set of values that result in the function’s retaining the required value. Examining these implicit relationships can often provide another analytical tool for drawing conclusions from economic models.

Probably the most useful result provided by this approach is in the ability to quantify the trade-offs inherent in most economic models. Here we will look at a simple case. Consider the function $y = f(x_1, x_2)$. If we hold the value of $y$ constant, we have created an implicit relationship between the $x$’s showing how changes in them must be related to keep the value of the function constant. In fact, under fairly general conditions[5] (the most important of which is that $f_2 \neq 0$) it can be shown that holding $y$ constant allows the creation of an *implicit function* of the form $x_2 = g(x_1)$. Although computing this function may sometimes be difficult, the derivative of the function $g$ is related in a specific way to the partial derivatives of the original function $f$. To show this, first set the original function equal to a constant (say, zero) and write the function as

$$y = 0 = f(x_1, x_2) = f(x_1, g(x_1)).\tag{2.21}$$

> **[Note 5]**　For a detailed discussion of this implicit function theorem and of how it can be extended to many variables, see Carl P. Simon and Lawrence Blume, *Mathematics for Economists* (New York: W.W. Norton, 1994), chapter 15.

Using the chain rule to differentiate this relationship with respect to $x_1$ yields:

$$0 = f_1 + f_2\cdot\frac{dg(x_1)}{dx_1}.\tag{2.22}$$

Rearranging terms gives the final result that

$$\frac{dg(x_1)}{dx_1} = \frac{dx_2}{dx_1} = -\frac{f_1}{f_2}.\tag{2.23}$$

Thus, we have shown[6] that the partial derivatives of the function $f$ can be used to derive an explicit expression for the trade-offs between $x_1$ and $x_2$. The next example shows how this can make computations much easier in certain situations.

> **[Note 6]**　An alternative approach to proving this result uses the total differential of $f$: $dy = f_1\,dx_1 + f_2\,dx_2$. Setting $dy = 0$ and rearranging terms gives the same result (assuming one can make the mathematically questionable move of dividing by $dx_1$).

**Example 2.4　A Production Possibility Frontier—Again**

In Example 1.3 we examined a production possibility frontier for two goods of the form

$$x^2 + 0.25y^2 = 200.\tag{2.24}$$

Because this function is set equal to a constant, we can study the relationship between the variables by using the implicit function result:

$$\frac{dy}{dx} = -\frac{f_x}{f_y} = -\frac{2x}{0.5y} = -\frac{4x}{y},\tag{2.25}$$

which is precisely the result we obtained earlier, with considerably less work.

**QUERY:** Why does the trade-off between $x$ and $y$ here depend only on the ratio of $x$ to $y$ and not on the size of the labor force as reflected by the 200 constant?

### 2.2.11 A Special Case—Comparative Statics Analysis

One important application of the implicit function theorem arises when one of the variables is an exogenous variable defined outside the model (such as a price) and the other variable is an endogenous variable depending on that exogenous variable (such as quantity supplied). If we let this exogenous variable be represented by $a$, then the two-variable function in Equation 2.21 can be written in implicit form as $f(a, x(a)) = 0$ and applying the implicit function theorem would yield:

$$\frac{dx(a)}{da} = -\frac{f_1}{f_2} = -\frac{\dfrac{\partial f}{\partial a}}{\dfrac{\partial f}{\partial x}}.\tag{2.26}$$

This shows how changes in the exogenous variable $a$ affect the endogenous variable $x$ directly. That is, this version of the implicit function theorem often provides a direct route to exploring the “comparative statics” of an economic model. We will use this approach in two general situations in this book depending on the origin of the function $f$. First, the function might represent a first-order condition for an optimization problem. In this case, the implicit function theorem can be used to examine how the optimal value of $x$ changes when some exogenous variable changes. A second use occurs when the function $f$ represents an equilibrium condition (such as a supply–demand equilibrium). In this case, the implicit function theorem can be used to show how the equilibrium value of $x$ changes when the parameter $a$ changes. Perhaps the most useful aspect of this approach to such problems is that the result in Equation 2.26 can be readily generalized to include multiple exogenous variables or multiple endogenous variables. We look briefly at the latter case in the Extensions to this chapter, since dealing with multiple endogenous variables will usually require the use of matrix algebra.

**Example 2.5　Comparative Statics of a Price-Taking Firm**

In Example 1.1 we showed that the first-order condition for a profit firm that takes market price as given was $f[p, q(p)] = p - C'(q(p)) = 0$. Applying the implicit function theorem to this expression yields:

$$\frac{dq(p)}{dp} = -\frac{\dfrac{\partial f}{\partial p}}{\dfrac{\partial f}{\partial q}} = -\frac{1}{\partial(-C'(q))/\partial q} = \frac{1}{C''(q)} > 0,\tag{2.27}$$

which is precisely the result we obtained earlier. In later chapters we will find it quite useful to follow this approach to study the comparative static implications of the equilibrium conditions in some of our models.

**QUERY:** In elementary economics we usually assume that a price-taking firm has an upward sloping supply curve. Is the argument used to show that the result here is the same as the one used in that course?

## 2.3 MAXIMIZATION OF FUNCTIONS OF SEVERAL VARIABLES

Using partial derivatives allows us to find the maximum (or minimum) value for a function of several variables. To understand the mathematics used in solving this problem, an analogy to the one-variable case is helpful. In this one-variable case, we can picture an agent varying $x$ by a small amount, $dx$, and observing the change in $y$, $dy$. This change is given by

$$dy = f'(x)\,dx.$$

The identity in Equation 2.26 records the fact that the change in $y$ is equal to the change in $x$ times the slope of the function. This formula is equivalent to the *point-slope* formula used for linear equations in basic algebra. As before, the necessary condition for a maximum is $dy = 0$ for small changes in $x$ around the optimal point. Otherwise, $y$ could be increased by suitable changes in $x$. But because $dx$ does not necessarily equal 0 in Equation 2.26, $dy = 0$ must imply that at the desired point $f'(x) = 0$. This is another way of obtaining the first-order condition for a maximum that we already derived.

Using this analogy, let's look at the decisions made by an economic agent who must choose the levels of several variables. Suppose that this agent wishes to find a set of $x$'s that will maximize the value of $y = f(x_1, x_2, \dots, x_n)$. The agent might consider changing only one of the $x$'s, say $x_1$, while holding all the others constant. The change in $y$ (i.e., $dy$) that would result from this change in $x_1$ is given by

$$dy = \frac{\partial f}{\partial x_1}dx_1 = f_1 dx_1.\tag{2.28}$$

This says that the change in $y$ is equal to the change in $x_1$ times the slope measured in the $x_1$ direction. Using the mountain analogy again, the gain in altitude a climber heading north would achieve is given by the distance northward traveled times the slope of the mountain measured in a northward direction.

### 2.3.1 First-order conditions for a maximum

For a specific point to provide a (local) maximum value to the function $f$, it must be the case that no small movement in any direction can increase its value. Hence all the directional terms similar to Equation 2.28 must not increase $y$, and the only way this can happen is if all the directional (partial) derivatives are zero (remember, the term $dx_1$ in Equation 2.28 could be either positive or negative). That is, a necessary condition for a point to be a local maximum is that at this point:

$$f_1 = f_2 = \cdots = f_n = 0.\tag{2.29}$$

Technically, a point at which Equation 2.29 holds is called a *critical point* of the function. It is not necessarily a maximum point unless certain second-order conditions (to be discussed later) hold. In most of our economic examples, however, these conditions will hold; thus, applying the first-order conditions will allow us to find a maximum.

The necessary conditions for a maximum described by Equation 2.29 also have an important economic interpretation. They say that for a function to reach its maximal value, any input to the function must be increased up to the point at which its marginal (or incremental) value to the function is zero. If, say, $f_1$ were positive at a point, this could not be a true maximum because an increase in $x_1$ (holding all other variables constant) would increase $f$.

**Example 2.6　Finding a Maximum**

Suppose that $y$ is a function of $x_1$ and $x_2$ given by

$$y = -(x_1 - 1)^2 - (x_2 - 2)^2 + 10$$

or

$$y = -x_1^2 + 2x_1 - x_2^2 + 4x_2 + 5.$$

For example, $y$ might represent an individual's health (measured on a scale of 0 to 10), and $x_1$ and $x_2$ might be daily dosages of two health-enhancing drugs. We wish to find values for $x_1$ and $x_2$ that make $y$ as large as possible. Taking the partial derivatives of $y$ with respect to $x_1$ and $x_2$ and applying the necessary conditions yields

$$\begin{aligned}\frac{\partial y}{\partial x_1} &= -2x_1 + 2 = 0,\\ \frac{\partial y}{\partial x_2} &= -2x_2 + 4 = 0\end{aligned}\tag{2.30}$$

or

$$\begin{aligned}x_1^* &= 1,\\ x_2^* &= 2.\end{aligned}$$

Therefore, the function is at a critical point when $x_1 = 1$, $x_2 = 2$. At that point, $y = 10$ is the best health status possible. A bit of experimentation provides convincing evidence that this is the greatest value $y$ can have. For example, if $x_1 = x_2 = 0$, then $y = 5$, or if $x_1 = x_2 = 1$, then $y = 9$. Values of $x_1$ and $x_2$ larger than 1 and 2, respectively, reduce $y$ because the negative quadratic terms become large. Consequently, the point found by applying the necessary conditions is in fact a local (and global) maximum.[7]

> **[Note 7]**　More formally, the point $x_1 = 1$, $x_2 = 2$ is a global maximum because the function is concave (see our discussion later in this chapter).

**QUERY:** Suppose $y$ took on a fixed value (say, 5). What would the relationship implied between $x_1$ and $x_2$ look like? How about for $y = 7$? Or $y = 10$? (These graphs are *contour lines* of the function and will be examined in more detail in several later chapters. See also Problem 2.1.)

### 2.3.2 Second-order conditions

Again, however, the conditions of Equation 2.29 are not sufficient to ensure a maximum. This can be illustrated by returning to an already overworked analogy: All hilltops are (more or less) flat, but not every flat place is a hilltop. A second-order condition is needed to ensure that the point found by applying the first-order conditions is a local maximum. Intuitively, for a local maximum, $y$ should be decreasing for any small changes in the $x$'s away from the critical point. As in the single-variable case, this involves looking at the curvature of the function around the critical point to be sure that the value of the function really does decrease for movements in every direction. To do this, we must look at the second partial derivatives of the function. A first condition (that draws in obvious ways from the single-variable case) is that the own second partial derivative for any variable ($f_{ii}$) must be negative. If we confine our attention only to movements in a single direction, a true maximum must be characterized by a pattern in which the slope of the function goes from positive (up), to zero (flat), to negative (down). That is what the mathematical condition $f_{ii} < 0$ means. Unfortunately, the conditions that assure the value of $f$ decreases for movements in any arbitrary direction involve all the second partial derivatives. A two-variable example is discussed later in this chapter, but the general case is best discussed with matrix algebra (see the Extensions to this chapter). For economic theory, however, the fact that the own second partial derivatives must be negative for a maximum is often the most important fact.

## 2.4 THE ENVELOPE THEOREM

One major application related to the idea of implicit functions, which will be used many times in this book, is called the *envelope theorem*; it concerns how an optimized function changes when a parameter of the function changes. Because many of the economic problems we will be studying concern the effects of changing a parameter (e.g., the effects that changing the market price of a commodity will have on an individual's purchases), this is a type of calculation we will frequently make. The envelope theorem often provides a nice shortcut to solving the problem.

### 2.4.1 A specific example

Perhaps the easiest way to understand the envelope theorem is through an example. Suppose $y$ is a function of a single variable ($x$) and an exogenous parameter ($a$) given by

$$y = -x^2 + ax.\tag{2.31}$$

For different values of the parameter $a$, this function represents a family of inverted parabolas. If $a$ is assigned a specific value, Equation 2.31 is a function of $x$ only, and the value of $x$ that maximizes $y$ can be calculated. For example, if $a = 1$, then $x^* = \frac{1}{2}$ and, for these values of $x$ and $a$, $y = \frac{1}{4}$ (its maximal value). Similarly, if $a = 2$, then $x^* = 1$ and $y^* = 1$. Hence an increase of 1 in the value of the parameter $a$ has increased the maximum value of $y$ by $\frac{3}{4}$. In Table 2.1, integral values of $a$ between 0 and 6 are used to calculate the optimal values for $x$ and the associated values of the objective, $y$. Notice that as $a$ increases, the maximal value for $y$ also increases. This is also illustrated in Figure 2.3, which shows that the relationship between $a$ and $y^*$ is quadratic. Now we wish to calculate explicitly how $y^*$ changes as the parameter $a$ changes.

![Table 2.1 Optimal Values of y and x](../images/chapter2/table2-1-optimal-values-y-and-x.png)

<!--
\caption{Optimal Values of $y$ and $x$ for Alternative Values of $a$ in $y = -x^2 + ax$}
\label{tab:optimal-values-y-and-x}
\begin{tabular}{ccc}
\hline
Value of $a$ & Value of $x^*$ & Value of $y^*$ \\ \hline
0 & 0 & 0 \\ \hline
1 & $\frac{1}{2}$ & $\frac{1}{4}$ \\ \hline
2 & 1 & 1 \\ \hline
3 & $\frac{3}{2}$ & $\frac{9}{4}$ \\ \hline
4 & 2 & 4 \\ \hline
5 & $\frac{5}{2}$ & $\frac{25}{4}$ \\ \hline
6 & 3 & 9 \\ \hline
\end{tabular}
-->

*Table 2.1　Optimal Values of $y$ and $x$ for Alternative Values of $a$ in $y = -x^2 + ax$*

> The envelope theorem states that the slope of the relationship between $y^*$ (the maximum value of $y$) and the parameter $a$ can be found by calculating the slope of the auxiliary relationship found by substituting the respective optimal values for $x$ into the objective function and calculating $\partial y/\partial a$.

![Figure 2.3](../images/chapter2/fig2-3-illustration-of-the-envelope-theorem.png)

*Figure 2.3 Illustration of the Envelope Theorem.*

### 2.4.2 A direct, time-consuming approach

The envelope theorem states that there are two equivalent ways we can make this calculation. First, we can calculate the slope of the function in Figure 2.3 directly. To do so, we must solve Equation 2.32 for the optimal value of $x$ for any value of $a$:

$$\frac{dy}{dx} = -2x + a = 0;$$

hence

$$x^* = \frac{a}{2}.$$

Substituting this value of $x^*$ in Equation 2.31 gives

$$\begin{aligned}y^* &= -(x^*)^2 + a(x^*)\\ &= -\left(\frac{a}{2}\right)^2 + a\left(\frac{a}{2}\right)\\ &= -\frac{a^2}{4} + \frac{a^2}{2} = \frac{a^2}{4},\end{aligned}\tag{2.32}$$

and this is precisely the relationship shown in Figure 2.3. From the previous equation, it is easy to see that

$$\frac{dy^*}{da} = \frac{2a}{4} = \frac{a}{2}\tag{2.33}$$

and, for example, at $a = 2$, $dy^*/da = 1$. That is, near $a = 2$ the marginal impact of increasing $a$ is to increase $y^*$ by the same amount. Near $a = 6$, any small increase in $a$ will increase $y^*$ by three times this change. Table 2.1 illustrates this result.

### 2.4.3 The envelope shortcut

Arriving at this conclusion was a bit complicated. We had to find the optimal value of $x$ for each value of $a$ and then substitute this value for $x^*$ into the equation for $y$. In more general cases this may be burdensome because it requires repeatedly maximizing the objective function. The envelope theorem, providing an alternative approach, states that for small changes in $a$, $dy^*/da$ can be computed by holding $x$ at its optimal value and simply calculating $\partial y/\partial a$ from the objective function directly.

Proceeding in this way gives

$$\frac{dy^*}{da} = \left.\frac{\partial y}{\partial a}\right|_{x=x^*(a)} = \left.\frac{\partial(-x^2 + ax)}{\partial a}\right|_{x=x^*(a)} = x^*(a)\tag{2.34}$$

The notation here is a reminder that the partial derivative used in the envelope theorem must be evaluated at the value of $x$ which is optimal for the particular parameter value for $a$. In Equation 2.32 we showed that, for any value of $a$, $x^*(a) = a/2$. Substitution into Equation 2.34 now yields:

$$\frac{dy^*}{da} = x^*(a) = \frac{a}{2}\tag{2.35}$$

This is precisely the result obtained earlier. The reason that the two approaches yield identical results is illustrated in Figure 2.3. The tangents shown in the figure report values of $y$ for a fixed $x^*$. The tangents' slopes are $\partial y/\partial a$. Clearly, at $y^*$ this slope gives the value we seek.

This result is general, and we will use it at several places in this book to simplify our analysis. To summarize, the envelope theorem states that the change in the value of an optimized function with respect to a parameter of that function can be found by partially differentiating the objective function while holding $x$ at its optimal value. That is,

$$\frac{dy^*}{da} = \frac{\partial y}{\partial a}\{x = x^*(a)\},\tag{2.36}$$

where the notation again provides a reminder that $\partial y/\partial a$ must be computed at that value of $x$ that is optimal for the specific value of the parameter $a$ being examined.

### 2.4.4 Many-variable case

An analogous envelope theorem holds for the case where $y$ is a function of several variables. Suppose that $y$ depends on a set of $x$'s $(x_1, \dots, x_n)$ and on a particular parameter of interest, say, $a$:

$$y = f(x_1, \dots, x_n, a)\tag{2.37}$$

Finding an optimal value for $y$ would consist of solving $n$ first-order equations of the form

$$\frac{\partial y}{\partial x_i} = 0 \quad (i = 1, \dots, n),\tag{2.38}$$

and a solution to this process would yield optimal values for these $x$'s $(x_1^*, x_2^*, \dots, x_n^*)$ that would implicitly depend on the parameter $a$. Assuming the second-order conditions are met, the implicit function theorem would apply in this case and ensure that we could solve each $x_i^*$ as a function of the parameter $a$:

$$\begin{aligned}x_1^* &= x_1^*(a),\\ x_2^* &= x_2^*(a),\\ &\;\;\vdots\\ x_n^* &= x_n^*(a).\end{aligned}\tag{2.39}$$

Substituting these functions into our original objective (Equation 2.37) yields an expression in which the optimal value of $y$ (say, $y^*$) depends on the parameter $a$ both directly and indirectly through the effect of $a$ on the $x^*$'s:

$$y^* = f[x_1^*(a), x_2^*(a), \dots, x_n^*(a), a].$$

This function, which we will encounter at many places in this book, is sometimes called a “value function” because it shows how the optimized value of the function depends on its parameters. Totally differentiating this function with respect to $a$ yields

$$\frac{dy^*}{da} = \frac{\partial f}{\partial x_1}\cdot\frac{dx_1}{da} + \frac{\partial f}{\partial x_2}\cdot\frac{dx_2}{da} + \cdots + \frac{\partial f}{\partial x_n}\cdot\frac{dx_n}{da} + \frac{\partial f}{\partial a}.\tag{2.40}$$

But because of the first-order conditions, all these terms, except the last, are equal to 0 if the $x$'s are at their optimal values. Hence we have the envelope result:

$$\frac{dy^*}{da} = \left.\frac{\partial f}{\partial a}\right|_{x_i=x_i^*(a)} \quad \text{for all } x_i.\tag{2.41}$$

Notice again that the partial derivative on the right side of this equation is to be evaluated at the optimal values of all of the $x$'s. The fact that these endogenous variables are at their optimal values is what makes the envelope theorem so useful because we can often use it to study the characteristics of these optimal values without actually having to compute them.

**Example 2.7　A Price-Taking Firm's Supply Function**

Suppose that a price-taking firm has a cost function given by $C(q) = 5q^2$. A direct way of finding its supply function is to use the first-order condition $p = C'(q) = 10q$ to get $q^* = 0.1p$. An alternative, and seemingly roundabout, way to get this result is to calculate the firm's profit function. Since profits are given by $\pi(p, q) = pq - C(q)$, we can calculate the optimal value of the firm's profits as:

$$\pi^*(p) = pq^* - C(q^*) = p(0.1p) - 5(0.1p)^2 = .05p^2.\tag{2.42}$$

Notice how we have substituted the optimal value for $q$ (as a function of $p$) into the expression for profits to obtain a value function in which the firm's optimal profits ultimately depend only on the price of its product. Now, the envelope theorem states that:

$$\frac{d\pi^*(p)}{dp} = 0.1p = \left.\frac{\partial \pi(p, q)}{\partial p}\right|_{q=q^*} = \left.q\right|_{q=q^*} = q^*.\tag{2.43}$$

Hence, in this case, simple differentiation of the value function of the firm with respect to output price yields the firm's supply function—a quite general result. Although use of the envelope theorem is certainly over-kill for this example, later we will find that this type of derivation often provides results more easily than does brute force application of the first-order conditions. This is especially true if a firm's profit function has been estimated from some sort of market data that provides an accurate picture of the ceteris paribus relationship between price and profits.

**QUERY:** Why does the application of the envelope theorem in Equation 2.43 involve a total derivative on the left-hand side of the equation, but a partial derivative on the right-hand side? Why is the value for this partial derivative $q^*$?

## 2.5 CONSTRAINED MAXIMIZATION

Thus far we have focused our attention on finding the maximum value of a function without restricting the choices of the $x$’s available. In most economic problems, however, not all values for the $x$’s are feasible. In many situations, for example, it is required that all the $x$’s be positive. This would be true for the problem faced by the manager choosing output to maximize profits; a negative output would have no meaning. In other instances the $x$’s may be constrained by economic considerations. For example, in choosing the items to consume, an individual is not able to choose any quantities desired. Rather, choices are constrained by the amount of purchasing power available; that is, by this person’s budget constraint. Such constraints may lower the maximum value for the function being maximized. Because we are not able to choose freely among all the $x$’s, $y$ may not be as large as it could be. The constraints would be “nonbinding” if we could obtain the same level of $y$ with or without imposing the constraint.

### 2.5.1 Lagrange multiplier method

One method for solving constrained maximization problems is the *Lagrange multiplier method*, which involves a clever mathematical trick that also turns out to have a useful economic interpretation. The rationale of this method is simple, although no rigorous presentation will be attempted here.[8] In a previous section, the necessary conditions for a local maximum were discussed. We showed that at the optimal point all the partial derivatives of $f$ must be 0. Therefore, there are $n$ equations ($f_i = 0$ for $i = 1, \ldots, n$) in $n$ unknowns (the $x$’s). Generally, these equations can be solved for the optimal $x$’s. When the $x$’s are constrained, however, there is at least one additional equation (the constraint) but no additional variables. Therefore, the set of equations is overdetermined. The Lagrangian technique introduces an additional variable (the Lagrange multiplier), which not only helps to solve the problem at hand (because there are now $n + 1$ equations in $n + 1$ unknowns) but also has an interpretation that is useful in a variety of economic circumstances.

> **[Note 8]**　For a detailed presentation, *see* A. K. Dixit, *Optimization in Economic Theory*, 2nd ed. (Oxford: Oxford University Press, 1990), chapter 2.

### 2.5.2 The formal problem

More specifically, suppose that we wish to find the values of $x_1, x_2, \ldots, x_n$ that maximize

$$y = f(x_1, x_2, \ldots, x_n),\tag{2.44}$$

subject to a constraint that permits only certain values of the $x$’s to be used. A general way of writing that constraint is

$$g(x_1, x_2, \ldots, x_n) = 0,\tag{2.45}$$

where the function[9] $g$ represents the relationship that must hold among all the $x$’s.

> **[Note 9]**　As we pointed out earlier, any function of $x_1, x_2, \ldots, x_n$ can be written in this implicit way. For example, the constraint $x_1 + x_2 = 10$ could be written $10 - x_1 - x_2 = 0$. In later chapters, we will usually follow this procedure in dealing with constraints. Often the constraints we examine will be linear.

### 2.5.3 First-order conditions

The Lagrange multiplier method starts with setting up the Lagrangian expression

$$\mathcal{L} = f(x_1, x_2, \ldots, x_n) + \lambda g(x_1, x_2, \ldots, x_n),\tag{2.46}$$

where $\lambda$ is an additional variable called the Lagrange multiplier. Later we will interpret this new variable. First, however, notice that when the constraint holds, $\mathcal{L}$ and $f$ have the same value [because $g(x_1, x_2, \ldots, x_n) = 0$]. Consequently, if we restrict our attention only to values of the $x$’s that satisfy the constraint, finding the constrained maximum value of $f$ is equivalent to finding a critical value of $\mathcal{L}$. Let’s proceed then to do so, treating $\lambda$ also as a variable (in addition to the $x$’s). From Equation 2.46, the conditions for a critical point are:

$$\begin{aligned}\frac{\partial\mathcal{L}}{\partial x_1} &= f_1 + \lambda g_1 = 0,\\ \frac{\partial\mathcal{L}}{\partial x_2} &= f_2 + \lambda g_2 = 0,\\ &\;\;\vdots\\ \frac{\partial\mathcal{L}}{\partial x_n} &= f_n + \lambda g_n = 0,\\ \frac{\partial\mathcal{L}}{\partial \lambda} &= g(x_1, x_2, \ldots, x_n) = 0.\end{aligned}\tag{2.47}$$

The equations comprised by Equation 2.47 are then the conditions for a critical point for the function $\mathcal{L}$. Notice that there are $n + 1$ equations (one for each $x$ and a final one for $\lambda$) in $n + 1$ unknowns. The equations can generally be solved for $x_1, x_2, \ldots, x_n$ and $\lambda$. Such a solution will have two properties: (1) The $x$’s will obey the constraint because the last line in Equation 2.47 imposes that condition and (2) among all those values of $x$’s that satisfy the constraint, those that also solve Equation 2.47 will make $\mathcal{L}$ (and hence $f$) as large as possible (assuming second-order conditions are met). Therefore, the Lagrange multiplier method provides a way to find a solution to the constrained maximization problem we posed at the outset.[10]

> **[Note 10]**　Strictly speaking, these are the necessary conditions for an interior local maximum. In some economic problems, it is necessary to amend these conditions (in fairly obvious ways) to take account of the possibility that some of the $x$’s may be on the boundary of the region of permissible $x$’s. For example, if all the $x$’s are required to be non-negative, it may be that the conditions of Equation 2.47 will not hold exactly because these may require negative $x$’s. We look at this situation later in this chapter.

The solution to Equation 2.47 will usually differ from that in the unconstrained case (see Equation 2.29). Rather than proceeding to the point where the marginal contribution of each $x$ is 0, Equation 2.47 requires us to stop short because of the constraint. Only if the constraint were ineffective (in which case, as we show below, $\lambda$ would be 0) would the constrained and unconstrained equations (and their respective solutions) agree. These revised marginal conditions have economic interpretations in many different situations.

### 2.5.4 Interpretation of the Lagrange multiplier

Thus far we have used the Lagrange multiplier ($\lambda$) only as a mathematical “trick” to arrive at the solution we wanted. In fact, that variable also has an important economic interpretation, which will be central to our analysis at many points in this book. To develop this interpretation, rewrite the first $n$ equations of Equation 2.47 as

$$\frac{f_1}{-g_1} = \frac{f_2}{-g_2} = \cdots = \frac{f_n}{-g_n} = \lambda.\tag{2.48}$$

In other words, at the maximum point, the ratio of $f_i$ to $g_i$ is the same for every $x_i$. The numerators in Equation 2.48 are the marginal contributions of each $x$ to the function $f$. They show the *marginal benefit* that one more unit of $x_i$ will have for the function that is being maximized (i.e., for $f$).

A complete interpretation of the denominators in Equation 2.48 is probably best left until we encounter these ratios in actual economic applications. There we will see that these usually have a “marginal cost” interpretation. That is, they reflect the added burden on the constraint of using slightly more $x_i$. As a simple illustration, suppose the constraint required that total spending on $x_1$ and $x_2$ be given by a fixed dollar amount, $F$. Hence the constraint would be $p_1x_1 + p_2x_2 = F$ (where $p_i$ is the per unit cost of $x_i$). Using our present terminology, this constraint would be written in implicit form as

$$g(x_1, x_2) = F - p_1x_1 - p_2x_2 = 0.\tag{2.49}$$

In this situation then,

$$-g_i = p_i,\tag{2.50}$$

and the derivative $-g_i$ does indeed reflect the per unit, marginal cost of using $x_i$. Practically all the optimization problems we will encounter in later chapters have a similar interpretation.

### 2.5.5 Lagrange multiplier as a benefit–cost ratio

Now we can give Equation 2.48 an intuitive interpretation. The equation indicates that, at the optimal choices for the $x$’s, the ratio of the marginal benefit of increasing $x_i$ to the marginal cost of increasing $x_i$ should be the same for every $x$. To see that this is an obvious condition for a maximum, suppose that it were not true: Suppose that the “benefit–cost ratio” were higher for $x_1$ than for $x_2$. In this case, slightly more $x_1$ should be used to achieve a maximum. Consider using more $x_1$ but giving up just enough $x_2$ to keep $g$ (the constraint) constant. Hence the marginal cost of the additional $x_1$ used would equal the cost saved by using less $x_2$. But because the benefit–cost ratio (the amount of benefit per unit of cost) is greater for $x_1$ than for $x_2$, the additional benefits from using more $x_1$ would exceed the loss in benefits from using less $x_2$. The use of more $x_1$ and appropriately less $x_2$ would then increase $y$ because $x_1$ provides more “bang for your buck.” Only if the marginal benefit–marginal cost ratios are equal for all the $x$’s, will there be a local maximum, one in which no small changes in the $x$’s can increase the objective. Concrete applications of this basic principle are developed in many places in this book. The result is fundamental for the microeconomic theory of optimizing behavior.

The Lagrange multiplier ($\lambda$) can also be interpreted in light of this discussion. $\lambda$ is the common benefit–cost ratio for all the $x$’s. That is,

$$\lambda = \frac{\text{marginal benefit of } x_i}{\text{marginal cost of } x_i}\tag{2.51}$$

for every $x_i$. If the constraint were relaxed slightly, it would not matter exactly which $x$ is changed (indeed, all the $x$’s could be altered) because, at the margin, each promises the same ratio of benefits to costs. The Lagrange multiplier then provides a measure of how such an overall relaxation of the constraint would affect the value of $y$. In essence, $\lambda$ assigns a “shadow price” to the constraint. A high $\lambda$ indicates that $y$ could be increased substantially by relaxing the constraint because each $x$ has a high benefit–cost ratio. A low value of $\lambda$, on the other hand, indicates that there is not much to be gained by relaxing the constraint. If the constraint is not binding, $\lambda$ will have a value of 0, thereby indicating that the constraint is not restricting the value of $y$. In such a case, finding the maximum value of $y$ subject to the constraint would be identical to finding an unconstrained maximum. The shadow price of the constraint is 0. This interpretation of $\lambda$ can also be shown using the envelope theorem as described later in this chapter.[11]

> **[Note 11]**　The discussion in the text concerns problems involving a single constraint. In general, one can handle $m$ constraints ($m < n$) by simply introducing $m$ new variables (Lagrange multipliers) and proceeding in an analogous way to that discussed above.

### 2.5.6 Duality

This discussion shows that there is a clear relationship between the problem of maximizing a function subject to constraints and the problem of assigning values to constraints. This reflects what is called the mathematical principle of *duality*: Any constrained maximization problem has an associated dual problem in constrained *minimization* that focuses attention on the constraints in the original (primal) problem. For example, to jump a bit ahead of our story, economists assume that individuals maximize their utility, subject to a budget constraint. This is the consumer’s primal problem. The dual problem for the consumer is to minimize the expenditure needed to achieve a given level of utility. Or, a firm’s primal problem may be to minimize the total cost of inputs used to produce a given level of output, whereas the dual problem is to maximize output for a given total cost of inputs purchased. Many similar examples will be developed in later chapters. Each illustrates that there are always two ways to look at any constrained optimization problem. Sometimes taking a frontal attack by analyzing the primal problem can lead to greater insights. In other instances the “back door” approach of examining the dual problem may be more instructive. Whichever route is taken, the results will generally, although not always, be identical; thus, the choice made will mainly be a matter of convenience.

**Example 2.8　Optimal Fences and Constrained Maximization**

Suppose a farmer had a certain length of fence, $P$, and wished to enclose the largest possible rectangular area. What shape area should the farmer choose? This is clearly a problem in constrained maximization. To solve it, let $x$ be the length of one side of the rectangle and $y$ be the length of the other side. The problem then is to choose $x$ and $y$ so as to maximize the area of the field (given by $A = x \cdot y$), subject to the constraint that the perimeter is fixed at $P = 2x + 2y$.

Setting up the Lagrangian expression gives

$$\mathcal{L} = x \cdot y + \lambda(P - 2x - 2y),\tag{2.52}$$

where $\lambda$ is an unknown Lagrange multiplier. The first-order conditions for a maximum are

$$\begin{aligned}\frac{\partial\mathcal{L}}{\partial x} &= y - 2\lambda = 0,\\ \frac{\partial\mathcal{L}}{\partial y} &= x - 2\lambda = 0,\\ \frac{\partial\mathcal{L}}{\partial\lambda} &= P - 2x - 2y = 0.\end{aligned}\tag{2.53}$$

These three equations must be solved simultaneously for $x$, $y$, and $\lambda$. The first two equations say that $y/2 = x/2 = \lambda$, showing that $x$ must be equal to $y$ (the field should be square). They also imply that $x$ and $y$ should be chosen so that the ratio of marginal benefits to marginal cost is the same for both variables. The benefit (in terms of area) of one more unit of $x$ is given by $y$ (area is increased by $1 \cdot y$), and the marginal cost (in terms of perimeter) is 2 (the available perimeter is reduced by 2 for each unit that the length of side $x$ is increased). The maximum conditions state that this ratio should be equal for each of the variables.

Because we have shown that $x = y$, we can use the constraint to show that

$$x = y = \frac{P}{4},\tag{2.54}$$

and because $y = 2\lambda$,

$$\lambda = \frac{P}{8}.\tag{2.55}$$

**Interpretation of the Lagrange multiplier.** If the farmer were interested in knowing how much more field could be fenced by adding an extra yard of fence, the Lagrange multiplier suggests that he or she could find out by dividing the present perimeter by 8. Some specific numbers might make this clear. Suppose that the field currently has a perimeter of 400 yards. If the farmer has planned “optimally,” the field will be a square with 100 yards $(=P/4)$ on a side. The enclosed area will be 10,000 square yards. Suppose now that the perimeter (i.e., the available fence) were enlarged by one yard. Equation 2.55 would then “predict” that the total area would be increased by approximately 50 $(=P/8)$ square yards. That this is indeed the case can be shown as follows: Because the perimeter is now 401 yards, each side of the square will be 401/4 yards. Therefore, the total area of the field is $(401/4)^2$, which, according to the author’s calculator, works out to be 10,050.06 square yards. Hence the “prediction” of a 50-square-yard increase that is provided by the Lagrange multiplier proves to be remarkably close. As in all constrained maximization problems, here the Lagrange multiplier provides useful information about the implicit value of the constraint.

**Duality.** The dual of this constrained maximization problem is that for a given area of a rectangular field, the farmer wishes to minimize the fence required to surround it. Mathematically, the problem is to minimize

$$P = 2x + 2y,\tag{2.56}$$

subject to the constraint

$$A = x \cdot y.\tag{2.57}$$

Setting up the Lagrangian expression

$$\mathcal{L}^{D} = 2x + 2y + \lambda^{D}(A - x \cdot y)\tag{2.58}$$

(where the $D$ denotes the dual concept) yields the following first-order conditions for a minimum:

$$\begin{aligned}\frac{\partial\mathcal{L}^{D}}{\partial x} &= 2 - \lambda^{D}\cdot y = 0,\\ \frac{\partial\mathcal{L}^{D}}{\partial y} &= 2 - \lambda^{D}\cdot x = 0,\\ \frac{\partial\mathcal{L}^{D}}{\partial\lambda^{D}} &= A - x \cdot y = 0.\end{aligned}\tag{2.59}$$

Solving these equations as before yields the result

$$x = y = \sqrt{A}.\tag{2.60}$$

Again, the field should be square if the length of fence is to be minimized. The value of the Lagrange multiplier in this problem is

$$\lambda^{D} = \frac{2}{y} = \frac{2}{x} = \frac{2}{\sqrt{A}}.\tag{2.61}$$

As before, this Lagrange multiplier indicates the relationship between the objective (minimizing fence) and the constraint (needing to surround the field). If the field were 10,000 square yards, as we saw before, 400 yards of fence would be needed. Increasing the field by one square yard would require about 0.02 more yards of fence ($2/\sqrt{A} = 2/100$). The reader may wish to fire up his or her calculator to show this is indeed the case—a fence 100.005 yards on each side will exactly enclose 10,001 square yards. Here, as in most duality problems, the value of the Lagrange multiplier in the dual is the reciprocal of the value for the Lagrange multiplier in the primal problem. Both provide the same information, although in a somewhat different form.

**QUERY:** How would the answers to this problem change if one side of the field required a double fence?

## 2.6 ENVELOPE THEOREM IN CONSTRAINED MAXIMIZATION PROBLEMS

The envelope theorem, which we discussed previously in connection with unconstrained maximization problems, also has important applications in constrained maximization problems. Here we will provide only a brief presentation of the theorem. In later chapters we will look at a number of applications.

Suppose we seek the maximum value of

$$y = f(x_1, \ldots, x_n; a),\tag{2.62}$$

subject to the constraint

$$g(x_1, \ldots, x_n; a) = 0,\tag{2.63}$$

where we have made explicit the dependence of the functions $f$ and $g$ on some parameter $a$. As we have shown, one way to solve this problem is to set up the Lagrangian expression

$$\mathcal{L} = f(x_1, \ldots, x_n; a) + \lambda g(x_1, \ldots, x_n; a)\tag{2.64}$$

and solve the first-order conditions (see Equation 2.59) for the optimal, constrained values $x_1^{*}, \ldots, x_n^{*}$. These values (which will depend on the parameter $a$) can then be substituted back into the original function $f$ to yield a value function for the problem. For this value function, the envelope theorem states that:

$$\frac{dy^{*}}{da} = \frac{\partial\mathcal{L}}{\partial a}(x_1^{*}, \ldots, x_n^{*}; a).\tag{2.65}$$

That is, the change in the maximal value of $y$ that results when the parameter $a$ changes (and all the $x$’s are recalculated to new optimal values) can be found by partially differentiating the Lagrangian expression (Equation 2.64) and evaluating the resultant partial derivative at the optimal values of the $x$’s. Hence the Lagrangian expression plays the same role in applying the envelope theorem to constrained problems as does the objective function alone in unconstrained problems. The next example shows this for the optimal fencing problem. A sketch of the proof of the envelope theorem in constrained problems is provided in Problem 2.12.

**Example 2.9　Optimal Fences and the Envelope Theorem**

In the fencing problem in Example 2.8, the value function shows the area of the field as a function of the perimeter fencing available, the only exogenous variable in the problem:

$$A^{*} = x^{*} \cdot y^{*} = \frac{P}{4} \cdot \frac{P}{4} = \frac{P^2}{16}.\tag{2.66}$$

Now applying the envelope theorem yields—remember that the Lagrangian expression for this problem is $\mathcal{L} = xy + \lambda(P - 2x - 2y)$:

$$\frac{dA^{*}}{dP} = \frac{P}{8} = \frac{\partial\mathcal{L}}{\partial P} = \lambda.\tag{2.67}$$

In this case, as we already know, the Lagrange multiplier shows how the optimized area of the field would be affected by a small increase in the available fencing. More generally, this problem illustrates the fact that the Lagrangian multiplier in a constrained maximization problem will often show the marginal gain in the objective function that can be obtained from a slight relaxation of the constraint.

**QUERY:** How would you apply the envelope theorem to the dual problem of minimizing the fencing needed to enclose a certain field area?

## 2.7 INEQUALITY CONSTRAINTS

In some economic problems the constraints need not hold exactly. For example, an individual’s budget constraint requires that he or she spend no more than a certain amount per period, but it is at least possible to spend less than this amount. Inequality constraints also arise in the values permitted for some variables in economic problems. Usually, for example, economic variables must be non-negative (although they can take on the value of zero). In this section we will show how the Lagrangian technique can be adapted to such circumstances. Although we will encounter only a few problems later in the text that require this mathematics, development here will illustrate a few general principles that are consistent with economic intuition.

### 2.7.1 A two-variable example

To avoid much cumbersome notation, we will explore inequality constraints only for the simple case involving two choice variables. The results derived are readily generalized. Suppose that we seek to maximize $y = f(x_1, x_2)$ subject to three inequality constraints:

$$\begin{aligned}1.\;& g(x_1, x_2) \geq 0;\\ 2.\;& x_1 \geq 0;\quad \text{and}\\ 3.\;& x_2 \geq 0.\end{aligned}\tag{2.68}$$

Hence we are allowing for the possibility that the constraint we introduced before need not hold exactly (a person need not spend all his or her income) and for the fact that both of the $x$’s must be non-negative (as in most economic problems).

### 2.7.2 Slack variables

One way to solve this optimization problem is to introduce three new variables ($a$, $b$, and $c$) that convert the inequality constraints into equalities. To ensure that the inequalities continue to hold, we will square these new variables, ensuring that the resulting values are positive. Using this procedure, the inequality constraints become

$$\begin{aligned}1.\;& g(x_1, x_2) - a^2 = 0;\\ 2.\;& x_1 - b^2 = 0;\quad \text{and}\\ 3.\;& x_2 - c^2 = 0.\end{aligned}\tag{2.69}$$

Any solution that obeys these three equality constraints will also obey the inequality constraints. It will also turn out that the optimal values for $a$, $b$, and $c$ will provide several insights into the nature of the solutions to a problem of this type.

### 2.7.3 Solution using Lagrange multipliers

By converting the original problem involving inequalities into one involving equalities, we are now in a position to use Lagrangian methods to solve it. Because there are three constraints, we must introduce three Lagrange multipliers: $\lambda_1$, $\lambda_2$, and $\lambda_3$. The full Lagrangian expression is

$$\mathcal{L} = f(x_1, x_2) + \lambda_1[g(x_1, x_2) - a^2] + \lambda_2(x_1 - b^2) + \lambda_3(x_2 - c^2).\tag{2.70}$$

We wish to find the values of $x_1$, $x_2$, $a$, $b$, $c$, $\lambda_1$, $\lambda_2$, and $\lambda_3$ that constitute a critical point for this expression. This will necessitate eight first-order conditions:

$$\begin{aligned}\frac{\partial\mathcal{L}}{\partial x_1} &= f_1 + \lambda_1g_1 + \lambda_2 = 0,\\ \frac{\partial\mathcal{L}}{\partial x_2} &= f_2 + \lambda_1g_2 + \lambda_3 = 0,\\ \frac{\partial\mathcal{L}}{\partial a} &= -2a\lambda_1 = 0,\\ \frac{\partial\mathcal{L}}{\partial b} &= -2b\lambda_2 = 0,\\ \frac{\partial\mathcal{L}}{\partial c} &= -2c\lambda_3 = 0,\\ \frac{\partial\mathcal{L}}{\partial\lambda_1} &= g(x_1, x_2) - a^2 = 0,\\ \frac{\partial\mathcal{L}}{\partial\lambda_2} &= x_1 - b^2 = 0,\\ \frac{\partial\mathcal{L}}{\partial\lambda_3} &= x_2 - c^2 = 0.\end{aligned}\tag{2.71}$$

In many ways these conditions resemble those that we derived earlier for the case of a single equality constraint. For example, the final three conditions merely repeat the three revised constraints. This ensures that any solution will obey these conditions. The first two equations also resemble the optimal conditions developed earlier. If $\lambda_2$ and $\lambda_3$ were 0, the conditions would in fact be identical. But the presence of the additional Lagrange multipliers in the expressions shows that the customary optimality conditions may not hold exactly here.

### 2.7.4 Complementary slackness

The three equations involving the variables $a$, $b$, and $c$ provide the most important insights into the nature of solutions to problems involving inequality constraints. For example, the third line in Equation 2.71 implies that, in the optimal solution, either $\lambda_1$ or $a$ must be 0.[12] In the second case ($a = 0$), the constraint $g(x_1, x_2) = 0$ holds exactly, and the calculated value of $\lambda_1$ indicates its relative importance to the objective function, $f$. On the other hand, if $a \neq 0$, then $\lambda_1 = 0$, and this shows that the availability of some slackness in the constraint implies that its marginal value to the objective is 0. In the consumer context, this means that if a person does not spend all his or her income, even more income would do nothing to raise his or her well-being.

> **[Note 12]**　We will not examine the degenerate case where both of these variables are 0.

Similar complementary slackness relationships also hold for the choice variables $x_1$ and $x_2$. For example, the fourth line in Equation 2.71 requires that the optimal solution have either $b$ or $\lambda_2$ as 0. If $\lambda_2 = 0$, then the optimal solution has $x_1 > 0$, and this choice variable meets the precise benefit–cost test that $f_1 + \lambda_1g_1 = 0$. Alternatively, solutions where $b = 0$ have $x_1 = 0$, and also require that $\lambda_2 > 0$. Thus, such solutions do not involve any use of $x_1$ because that variable does not meet the benefit–cost test as shown by the first line of Equation 2.71, which implies that $f_1 + \lambda_1g_1 < 0$. An identical result holds for the choice variable $x_2$.

These results, which are sometimes called *Kuhn–Tucker conditions* after their discoverers, show that the solutions to optimization problems involving inequality constraints will differ from similar problems involving equality constraints in rather simple ways. Hence we cannot go far wrong by working primarily with constraints involving equalities and assuming that we can rely on intuition to state what would happen if the problems involved inequalities. That is the general approach we will take in this book.[13]

> **[Note 13]**　The situation can become much more complex when calculus cannot be relied on to give a solution, perhaps because some of the functions in a problem are not differentiable. For a discussion, see Avinash K. Dixit, *Optimization in Economic Theory*, 2nd ed. (Oxford: Oxford University Press, 1990).

## 2.8 SECOND-ORDER CONDITIONS AND CURVATURE

Thus far our discussion of optimization has focused primarily on necessary (first-order) conditions for finding a maximum. That is indeed the practice we will follow throughout much of this book because, as we shall see, most economic problems involve functions for which the second-order conditions for a maximum are also satisfied. This is because these functions have the right curvature properties to ensure that the necessary conditions for an optimum are also sufficient. In this section we provide a general treatment of these curvature conditions and their relationship to second-order conditions. The economic implications of these curvature conditions will be discussed throughout the text.

### 2.8.1 Functions of one variable

First consider the case in which the objective, $y$, is a function of only a single variable, $x$. That is,

$$y=f(x).\tag{2.72}$$

A necessary condition for this function to attain its maximum value at some point is that

$$\frac{dy}{dx}=f'(x)=0\tag{2.73}$$

at that point. To ensure that the point is indeed a maximum, we must have $y$ decreasing for movements away from it. We already know that for small changes in $x$, the value of $y$ does not change; what we need to check is whether $y$ is increasing before that “plateau” is reached and decreasing thereafter. We have already derived an expression for the change in $y$ $(dy)$:

$$dy=f'(x)dx.\tag{2.74}$$

What we now require is that $dy$ be decreasing for small increases in the value of $x$. The differential of Equation 2.74 is given by

$$d(dy)=d^2y=\frac{d[f'(x)dx]}{dx}\cdot dx=f''(x)dx\cdot dx=f''(x)dx^2.\tag{2.75}$$

But

$$d^2y<0$$

implies that

$$f''(x)dx^2<0,\tag{2.76}$$

and because $dx^2$ must be positive (because anything squared is positive), we have

$$f''(x)<0\tag{2.77}$$

as the required second-order condition. In words, this condition requires that the function $f$ have a concave shape at the critical point (contrast Figures 2.1 and 2.2). The curvature conditions we will encounter in this book represent generalizations of this simple idea.

### 2.8.2 Functions of two variables

As a second case, we consider $y$ as a function of two independent variables:

$$y=f(x_1,x_2).\tag{2.78}$$

A necessary condition for such a function to attain its maximum value is that its partial derivatives, in both the $x_1$ and the $x_2$ directions, be 0. That is,

$$\begin{aligned}\frac{\partial y}{\partial x_1}&=f_1=0,\\ \frac{\partial y}{\partial x_2}&=f_2=0.\end{aligned}\tag{2.79}$$

A point that satisfies these conditions will be a “flat” spot on the function (a point where $dy=0$) and therefore will be a candidate for a maximum. To ensure that the point is a local maximum, $y$ must diminish for movements in any direction away from the critical point: In pictorial terms, there is only one way to leave a true mountaintop, and that is to go down.

### 2.8.3 An intuitive argument

Earlier we described why a simple generalization of the single-variable case shows that both own second partial derivatives $(f_{11}$ and $f_{22})$ must be negative for a local maximum. In our mountain analogy, if attention is confined only to north–south or east–west movements, the slope of the mountain must be diminishing as we cross its summit—the slope must change from positive to negative. The particular complexity that arises in the two-variable case involves movements through the optimal point that are not solely in the $x_1$ or $x_2$ directions (say, movements from northeast to southwest). In such cases, the second-order partial derivatives do not provide complete information about how the slope is changing near the critical point. Conditions must also be placed on the cross-partial derivative $(f_{12}=f_{21})$ to ensure that $dy$ is decreasing for movements through the critical point in any direction. As we shall see, those conditions amount to requiring that the own second-order partial derivatives be sufficiently negative so as to counterbalance any possible “perverse” cross-partial derivatives that may exist. Intuitively, if the mountain falls away steeply enough in the north–south and east–west directions, relatively minor failures to do so in other directions can be compensated for.

### 2.8.4 A formal analysis

We now proceed to make these points more formally. What we wish to discover are the conditions that must be placed on the second partial derivatives of the function $f$ to ensure that $d^2y$ is negative for movements in any direction through the critical point. Recall first that the total differential of the function is given by

$$dy=f_1dx_1+f_2dx_2.\tag{2.80}$$

The differential of that function is given by

$$d^2y=(f_{11}dx_1+f_{12}dx_2)dx_1+(f_{21}dx_1+f_{22}dx_2)dx_2$$

or

$$d^2y=f_{11}dx_1^2+f_{12}dx_2dx_1+f_{21}dx_1dx_2+f_{22}dx_2^2.$$

Because by Young's theorem, $f_{12}=f_{21}$, we can arrange terms to get

$$d^2y=f_{11}dx_1^2+2f_{12}dx_1dx_2+f_{22}dx_2^2.\tag{2.81}$$

For this equation to be unambiguously negative for any change in the $x$'s (i.e., for any choices of $dx_1$ and $dx_2$), it is obviously necessary that $f_{11}$ and $f_{22}$ be negative. If, for example, $dx_2=0$, then

$$d^2y=f_{11}dx_1^2\tag{2.82}$$

and $d^2y<0$ implies

$$f_{11}<0.\tag{2.83}$$

An identical argument can be made for $f_{22}$ by setting $dx_1=0$. If neither $dx_1$ nor $dx_2$ is 0, we then must consider the cross-partial, $f_{12}$, in deciding whether $d^2y$ is unambiguously negative. Relatively simple algebra can be used to show that the required condition is[14]

$$f_{11}f_{22}-f_{12}^2>0.\tag{2.84}$$

> **[Note 14]**　The proof proceeds by adding and subtracting the term $(f_{12}\,dx_2)^2/f_{11}$ to Equation 2.81 and factoring. But this approach is only applicable to this special case. A more easily generalized approach that uses matrix algebra recognizes that Equation 2.81 is a “Quadratic Form” in $dx_1$ and $dx_2$, and that Equations 2.83 and 2.84 amount to requiring that the Hessian matrix $\begin{bmatrix} f_{11} & f_{12}\\ f_{21} & f_{22}\end{bmatrix}$ be “negative definite.” In particular, Equation 2.84 requires that the determinant of this Hessian matrix be positive. For a discussion, see the Extensions to this chapter.

### 2.8.5 Concave functions

Intuitively, what Equation 2.84 requires is that the own second partial derivatives ($f_{11}$ and $f_{22}$) be sufficiently negative so that their product (which is positive) will outweigh any possible perverse effects from the cross-partial derivatives ($f_{12}=f_{21}$). Functions that obey such a condition are called *concave functions*. In three dimensions, such functions resemble inverted teacups (for an illustration, see Example 2.11). This image makes it clear that a flat spot on such a function is indeed a true maximum because the function always slopes downward from such a spot. More generally, concave functions have the property that they always lie below any plane that is tangent to them—the plane defined by the maximum value of the function is simply a special case of this property.

**Example 2.10　Second-Order Conditions: Health Status for the Last Time**

In Example 2.6 we considered the health status function

$$y=f(x_1,x_2)=-x_1^2+2x_1-x_2^2+4x_2+5.\tag{2.85}$$

The first-order conditions for a maximum are

$$\begin{aligned}f_1&=-2x_1+2=0,\\ f_2&=-2x_2+4=0.\end{aligned}\tag{2.86}$$

or

$$\begin{aligned}x_1^{*}&=1,\\ x_2^{*}&=2.\end{aligned}\tag{2.87}$$

The second-order partial derivatives for Equation 2.85 are

$$\begin{aligned}f_{11}&=-2,\\ f_{22}&=-2,\\ f_{12}&=0.\end{aligned}\tag{2.88}$$

These derivatives clearly obey Equations 2.83 and 2.84, so both necessary and sufficient conditions for a local maximum are satisfied.[15]

> **[Note 15]**　Notice that Equation 2.88 obeys the sufficient conditions not only at the critical point but also for all possible choices of $x_1$ and $x_2$. That is, the function is concave. In more complex examples this need not be the case: The second-order conditions need be satisfied only at the critical point for a local maximum to occur.

**QUERY:** Describe the concave shape of the health status function, and indicate why it has only a single global maximum value.

### 2.8.6 Constrained maximization

As another illustration of second-order conditions, consider the problem of choosing $x_1$ and $x_2$ to maximize

$$y=f(x_1,x_2),\tag{2.89}$$

subject to the linear constraint

$$c-b_1x_1-b_2x_2=0\tag{2.90}$$

where $c$, $b_1$, and $b_2$ are constant parameters in the problem. This problem is of the type that will be frequently encountered in this book and is a special case of the constrained maximum problems that we examined earlier. There we showed that the first-order conditions for a maximum may be derived by setting up the Lagrangian expression

$$\mathcal{L}=f(x_1,x_2)+\lambda(c-b_1x_1-b_2x_2).\tag{2.91}$$

Partial differentiation with respect to $x_1$, $x_2$, and $\lambda$ yields the familiar results:

$$\begin{aligned}f_1-\lambda b_1&=0,\\ f_2-\lambda b_2&=0,\\ c-b_1x_1-b_2x_2&=0.\end{aligned}\tag{2.92}$$

These equations can in general be solved for the optimal values of $x_1$, $x_2$, and $\lambda$. To ensure that the point derived in that way is a local maximum, we must again examine movements away from the critical points by using the “second” total differential:

$$d^2y=f_{11}dx_1^2+2f_{12}dx_1dx_2+f_{22}dx_2^2.\tag{2.93}$$

In this case, however, not all possible small changes in the $x$'s are permissible. Only those values of $x_1$ and $x_2$ that continue to satisfy the constraint can be considered valid alternatives to the critical point. To examine such changes, we must calculate the total differential of the constraint:

$$-b_1dx_1-b_2dx_2=0\tag{2.94}$$

or

$$dx_2=-\frac{b_1}{b_2}dx_1.\tag{2.95}$$

This equation shows the relative changes in $x_1$ and $x_2$ that are allowable in considering movements from the critical point. To proceed further on this problem, we need to use the first-order conditions. The first two of these imply

$$\frac{f_1}{f_2}=\frac{b_1}{b_2},\tag{2.96}$$

and combining this result with Equation 2.95 yields

$$dx_2=-\frac{f_1}{f_2}dx_1.\tag{2.97}$$

We now substitute this expression for $dx_2$ in Equation 2.93 to demonstrate the conditions that must hold for $d^2y$ to be negative:

$$\begin{aligned}d^2y &= f_{11}dx_1^2+2f_{12}dx_1dx_2\left(-\frac{f_1}{f_2}dx_1\right)+f_{22}\left(-\frac{f_1}{f_2}dx_1\right)^2\\ &= f_{11}dx_1^2-2f_{12}\frac{f_1}{f_2}dx_1^2+f_{22}\frac{f_1^2}{f_2^2}dx_1^2.\end{aligned}\tag{2.98}$$

Combining terms and putting each over a common denominator gives

$$d^2y=\left(f_{11}f_2^2-2f_{12}f_1f_2+f_{22}f_1^2\right)\frac{dx_1^2}{f_2^2}.\tag{2.99}$$

Consequently, for $d^2y<0$, it must be the case that

$$f_{11}f_2^2-2f_{12}f_1f_2+f_{22}f_1^2<0.\tag{2.100}$$

### 2.8.7 Quasi-concave functions

Although Equation 2.100 appears to be little more than an inordinately complex mass of mathematical symbols, the condition is an important one. It characterizes a set of functions termed *quasi-concave functions*. These functions have the property that the set of all points for which such a function takes on a value greater than any specific constant is a convex set (i.e., any two points in the set can be joined by a line contained completely within the set). Many economic models are characterized by such functions and, as we will see in considerable detail in Chapter 3, in these cases the condition for quasi-concavity has a relatively simple economic interpretation. Problems 2.9 and 2.10 examine two specific quasi-concave functions that we will frequently encounter in this book. Example 2.11 shows the relationship between concave and quasi-concave functions.

**Example 2.11　Concave and Quasi-Concave Functions**

The differences between concave and quasi-concave functions can be illustrated with the function[16]

$$y=f(x_1,x_2)=(x_1\cdot x_2)^k,\tag{2.101}$$

> **[Note 16]**　This function is a special case of the Cobb–Douglas function. See also Problem 2.10 and the Extensions to this chapter for more details on this function.

where the $x$'s take on only positive values, and the parameter $k$ can take on a variety of positive values.

No matter what value $k$ takes, this function is quasi-concave. One way to show this is to look at the “level curves” of the function by setting $y$ equal to a specific value, say $c$. In this case,

$$y=c=(x_1x_2)^k\quad\text{or}\quad x_1x_2=c^{1/k}=c'.\tag{2.102}$$

But this is just the equation of a standard rectangular hyperbola. Clearly the set of points for which $y$ takes on values larger than $c$ is convex because it is bounded by this hyperbola.

A more mathematical way to show quasi-concavity would apply Equation 2.99 to this function. Although the algebra of doing this is a bit messy, it may be worth the struggle. The various components of the equation are:

$$\begin{aligned}f_1 &= kx_1^{k-1}x_2^k,\\ f_2 &= kx_1^kx_2^{k-1},\\ f_{11} &= k(k-1)x_1^{k-2}x_2^k,\\ f_{22} &= k(k-1)x_1^kx_2^{k-2},\\ f_{12} &= k^2x_1^{k-1}x_2^{k-1}.\end{aligned}\tag{2.103}$$

Thus,

$$\begin{aligned}f_{11}f_2^2-2f_{12}f_1f_2+f_{22}f_1^2 &= k^3(k-1)x_1^{3k-2}x_2^{2k-2}-2k^4x_1^{3k-2}x_2^{2k-2}\\ &\quad +k^3(k-1)x_1^{3k-2}x_2^{2k-2}\\ &= 2k^3x_1^{3k-2}x_2^{2k-2}(-1),\end{aligned}\tag{2.104}$$

which is clearly negative, as is required for quasi-concavity.

Whether the function $f$ is concave depends on the value of $k$. If $k<0.5$, the function is indeed concave. An intuitive way to see this is to consider only points where $x_1=x_2$. For these points,

$$y=(x_1^2)^k=x_1^{2k},\tag{2.105}$$

which, for $k<0.5$, is concave. Alternatively, for $k>0.5$, this function is convex.

A more definitive proof makes use of the partial derivatives of this function. In this case the condition for concavity can be expressed as

$$\begin{aligned}f_{11}f_{22}-f_{12}^2 &= k^2(k-1)^2x_1^{2k-2}x_2^{2k-2}-k^4x_1^{2k-2}x_2^{2k-2}\\ &= x_1^{2k-2}x_2^{2k-2}[k^2(k-1)^2-k^4]\\ &= x_1^{2k-1}x_2^{2k-1}[k^2(-2k+1)],\end{aligned}\tag{2.106}$$

![Figure 2.4](../images/chapter2/fig2-4-concave-and-quasi-concave-functions.png)

*Figure 2.4 Concave and Quasi-Concave Functions.*

In all three cases these functions are quasi-concave. For a fixed $y$, their level curves are convex. But only for $k=0.2$ is the function strictly concave. The case $k=1.0$ clearly shows nonconcavity because the function is not below its tangent plane.

and this expression is positive (as is required for concavity) for

$$(-2k+1)>0\quad\text{or}\quad k<0.5.$$

On the other hand, the function is convex for $k>0.5$.

**A graphic illustration.** Figure 2.4 provides three-dimensional illustrations of three specific examples of this function: for $k=0.2$, $k=0.5$, and $k=1$. Notice that in all three cases the level curves of the function have hyperbolic, convex shapes. That is, for any fixed value of $y$, the functions are similar. This shows the quasi-concavity of the function. The primary differences among the functions are illustrated by the way in which the value of $y$ increases as both $x$'s increase together. In Figure 2.4a (when $k=0.2$), the increase in $y$ slows as the $x$'s increase. This gives the function a rounded, teacup-like shape that indicates its concavity. For $k=0.5$, $y$ appears to increase linearly with increases in both of the $x$'s. This is the borderline between concavity and convexity. Finally, when $k=1$ (as in Figure 2.4c), simultaneous increases in the values of both of the $x$'s increase $y$ rapidly. The spine of the function looks convex to reflect such increasing returns. More formally, the function is above its tangent plane, whereas it should be below that plane for concavity.

A careful look at Figure 2.4a suggests that any function that is concave will also be quasi-concave. You are asked to prove that this is indeed the case in Problem 2.9. This example shows that the converse of this statement is not true—quasi-concave functions need not necessarily be concave. Most functions we will encounter in this book will also illustrate this fact; most will be quasi-concave but not necessarily concave.

**QUERY:** Explain why the functions illustrated both in Figures 2.4a and 2.4c would have maximum values if the $x$'s were subject to a linear constraint, but only the graph in Figure 2.4a would have an unconstrained maximum.

## 2.9 HOMOGENEOUS FUNCTIONS

Many of the functions that arise naturally out of economic theory have additional mathematical properties. One particularly important set of properties relates to how the functions behave when all (or most) of their arguments are increased proportionally. Such situations arise when we ask questions such as what would happen if all prices increased by 10 percent or how would a firm's output change if it doubled all the inputs that it uses. Thinking about these questions leads naturally to the concept of homogeneous functions. Specifically, a function $f(x_1,x_2,\ldots,x_n)$ is said to be homogeneous of degree $k$ if

$$f(tx_1,tx_2,\ldots,tx_n)=t^kf(x_1,x_2,\ldots,x_n).\tag{2.107}$$

The most important examples of homogeneous functions are those for which $k=1$ or $k=0$. In words, when a function is homogeneous of degree 1, a doubling of all its arguments doubles the value of the function itself. For functions that are homogeneous of degree 0, a doubling of all its arguments leaves the value of the function unchanged. Functions may also be homogeneous for changes in only certain subsets of their arguments—that is, a doubling of some of the $x$'s may double the value of the function if the other arguments of the function are held constant. Usually, however, homogeneity applies to changes in all the arguments in a function.

### 2.9.1 Homogeneity and derivatives

If a function is homogeneous of degree $k$ and can be differentiated, the partial derivatives of the function will be homogeneous of degree $k-1$. A proof of this follows directly from the definition of homogeneity. For example, differentiating Equation 2.107 with respect to $x_1$:

$$\frac{\partial f(tx_1,\ldots,tx_n)}{\partial x_1}=\frac{\partial f(tx_1,\ldots,tx_n)}{\partial tx_1}\cdot\frac{\partial tx_1}{\partial x_1}=f_1(tx_1,\ldots,tx_n)\cdot t=t^k\frac{\partial f(x_1,\ldots,x_n)}{\partial x_1}$$

or

$$f_1(tx_1,\ldots,tx_n)=t^{k-1}f_1(x_1,\ldots,x_n),\tag{2.108}$$

which shows that $f_1$ meets the definition for homogeneity of degree $k-1$. Because marginal ideas are so prevalent in microeconomic theory, this property shows that some important properties of marginal effects can be inferred from the properties of the underlying function itself.

### 2.9.2 Euler's theorem

Another useful feature of homogeneous functions can be shown by differentiating the definition for homogeneity with respect to the proportionality factor, $t$. In this case, we differentiate the right side of Equation 2.107 first, then the left side:

$$kt^{k-1}f(x_1,\ldots,x_n)=x_1f_1(tx_1,\ldots,tx_n)+\cdots+x_nf_n(tx_1,\ldots,tx_n).$$

If we let $t=1$, this equation becomes

$$kf(x_1,\ldots,x_n)=x_1f_1(x_1,\ldots,x_n)+\cdots+x_nf_n(x_1,\ldots,x_n).\tag{2.109}$$

This equation is termed *Euler's theorem* (after the mathematician who also discovered the constant $e$) for homogeneous functions. It shows that, for a homogeneous function, there is a definite relationship between the values of the function and the values of its partial derivatives. Several important economic relationships among functions are based on this observation.

### 2.9.3 Homothetic functions

A homothetic function is one that is formed by taking a monotonic transformation of a homogeneous function.[17] Monotonic transformations, by definition, preserve the order of the relationship between the arguments of a function and the value of that function. If certain sets of $x$'s yield larger values for $f$, they will also yield larger values for a monotonic transformation of $f$. Because monotonic transformations may take many forms, however, they would not be expected to preserve an exact mathematical relationship such as that embodied in homogeneous functions. Consider, for example, the function $y=f(x_1,x_2)=x_1x_2$. Clearly, this function is homogeneous of degree 2—a doubling of its two arguments will multiply the value of the function by 4. However, the monotonic transformation that simply adds 1.0 to $f$ (i.e., $F(f)=f+1=x_1x_2+1$) is not homogeneous at all. Thus, except in special cases, homothetic functions do not possess the homogeneity properties of their underlying functions. Homothetic functions, however, do preserve one nice feature of homogeneous functions—that the implicit trade-offs implied by the function depend only on the ratio of the two variables being traded, not on their absolute levels. To show this, remember the implicit function theorem which showed that for

> **[Note 17]**　Because a limiting case of a monotonic transformation is to leave the function unchanged, all homogeneous functions are also homothetic.

a two-variable function of the form $y=f(x_1,x_2)$ the implicit trade-off between the two variables required to keep the value of the function constant is given by

$$\frac{dx_2}{dx_1}=-\frac{f_1}{f_2}.$$

If we assume that $f$ is homogeneous of degree $k$, its partial derivatives will be homogeneous of degree $k-1$; therefore, we can write this trade-off as:

$$\frac{dx_2}{dx_1}=-\frac{t^{k-1}f_1(x_1,x_2)}{t^{k-1}f_2(x_1,x_2)}=-\frac{f_1(tx_1,tx_2)}{f_2(tx_1,tx_2)}.\tag{2.110}$$

Now let $t=1/x_2$ so Equation 2.110 becomes

$$\frac{dx_2}{dx_1}=-\frac{f_1(x_1/x_2,1)}{f_2(x_1/x_2,1)},\tag{2.111}$$

which shows that the trade-offs implicit in $f$ depend only on the ratio of $x_1$ to $x_2$. If we apply any monotonic transformation $F$ (with $F'>0$) to the original homogeneous function $f$, the trade-offs implied by the new homothetic function $F[f(x_1,x_2)]$ are unchanged

$$\frac{dx_2}{dx_1}=-\frac{F'f_1(x_1/x_2,1)}{F'f_2(x_1/x_2,1)}=-\frac{f_1(x_1/x_2,1)}{f_2(x_1/x_2,1)}.\tag{2.112}$$

At many places in this book we will find it instructive to discuss some theoretical results with two-dimensional graphs, and Equation 2.112 can be used to focus our attention on the ratios of the key variables rather than on their absolute levels.

**Example 2.12　Cardinal and Ordinal Properties**

In applied economics it is sometimes important to know the exact numerical relationship among variables. For example, in the study of production, one might wish to know precisely how much extra output would be produced by hiring another worker. This is a question about the “cardinal” (i.e., numerical) properties of the production function. In other cases, one may only care about the order in which various points are ranked. In the theory of utility, for example, we assume that people can rank bundles of goods and will choose the bundle with the highest ranking, but that there are no unique numerical values assigned to these rankings. Mathematically, ordinal properties of functions are preserved by any monotonic transformation because, by definition, a monotonic transformation preserves order. Usually, however, cardinal properties are not preserved by arbitrary monotonic transformations.

These distinctions are illustrated by the functions we examined in Example 2.11. There we studied monotonic transformations of the function

$$f(x_1,x_2)=(x_1x_2)^k\tag{2.113}$$

by considering various values of the parameter $k$. We showed that quasi-concavity (an ordinal property) was preserved for all values of $k$. Hence when approaching problems that focus on maximizing or minimizing such a function subject to linear constraints, we need not worry about precisely which transformation is used. On the other hand, the function in Equation 2.113 is concave (a cardinal property) only for a narrow range of values of $k$. Many monotonic transformations destroy the concavity of $f$.

The function in Equation 2.113 can also be used to illustrate the difference between homogeneous and homothetic functions. A proportional increase in the two arguments of $f$ would yield

$$f(tx_1,tx_2)=t^{2k}x_1x_2=t^{2k}f(x_1,x_2).\tag{2.114}$$

Hence the degree of homogeneity for this function depends on $k$—that is, the degree of homogeneity is not preserved independently of which monotonic transformation is used. Alternatively, the function in Equation 2.113 is homothetic because

$$\frac{dx_2}{dx_1}=-\frac{f_1}{f_2}=-\frac{kx_1^{k-1}x_2^k}{kx_1^kx_2^{k-1}}=-\frac{x_2}{x_1}.\tag{2.115}$$

That is, the trade-off between $x_2$ and $x_1$ depends only on the ratio of these two variables and is unaffected by the value of $k$. Hence homotheticity is an ordinal property. As we shall see, this property is convenient when developing graphical arguments about economic propositions involving situations where the ratios of certain variables do not change (often because they are determined by unchanging prices).

**QUERY:** How would the discussion in this example be changed if we considered monotonic transformations of the form $f(x_1,x_2,k)=x_1x_2+k$ for various values of $k$?

## 2.10 INTEGRATION

Integration is another of the tools of calculus that finds a number of applications in microeconomic theory. The technique is used both to calculate areas that measure various economic outcomes and, more generally, to provide a way of summing up outcomes that occur over time or across individuals. Our treatment of the topic here necessarily must be brief; therefore, readers desiring a more complete background should consult the references at the end of this chapter.

### 2.10.1 Antiderivatives

Formally, integration is the inverse of differentiation. When you are asked to calculate the integral of a function, $f(x)$, you are being asked to find a function that has $f(x)$ as its derivative. If we call this “antiderivative” $F(x)$, this function is supposed to have the property that

$$\frac{dF(x)}{dx}=F'(x)=f(x).\tag{2.116}$$

If such a function exists, then we denote it as

$$F(x)=\int f(x)dx.\tag{2.117}$$

The precise reason for this notation will be described in detail later. First, let’s look at a few examples. If $f(x)=x$, then

$$F(x)=\int f(x)dx=\int xdx=\frac{x^{2}}{2}+C,\tag{2.118}$$

where $C$ is an arbitrary “constant of integration” that disappears on differentiation. The correctness of this result can be easily verified:

$$F'(x)=\frac{d(x^{2}/2+C)}{dx}=x+0=x.\tag{2.119}$$

### 2.10.2 Calculating antiderivatives

Calculation of antiderivatives can be extremely simple, difficult, agonizing, or impossible, depending on the particular $f(x)$ specified. Here we will look at three simple methods for making such calculations, but, as you might expect, these will not always work.

1. *Creative guesswork.* Probably the most common way of finding integrals (antiderivatives) is to work backward by asking “What function will yield $f(x)$ as its derivative?” Here are a few obvious examples:

$$\begin{aligned}F(x)&=\int x^{2}dx=\frac{x^{3}}{3}+C,\\ F(x)&=\int x^{n}dx=\frac{x^{n+1}}{n+1}+C,\\ F(x)&=\int (ax^{2}+bx+c)dx=\frac{ax^{3}}{3}+\frac{bx^{2}}{2}+cx+C,\\ F(x)&=\int e^{x}dx=e^{x}+C,\\ F(x)&=\int a^{x}dx=\frac{a^{x}}{\ln a}+C,\\ F(x)&=\int \left(\frac{1}{x}\right)dx=\ln\left(|x|\right)+C,\\ F(x)&=\int (\ln x)dx=x\ln x-x+C.\end{aligned}\tag{2.120}$$

You should use differentiation to check that all these obey the property that $F'(x)=f(x)$. Notice that in every case the integral includes a constant of integration because antiderivatives are unique only up to an additive constant, which would become zero on differentiation. For many purposes, the results in Equation 2.120 (or trivial generalizations of them) will be sufficient for our purposes in this book. Nevertheless, here are two more methods that may work when intuition fails.

2. *Change of variable.* A clever redefinition of variables may sometimes make a function much easier to integrate. For example, it is not at all obvious what the integral of $2x/(1+x^{2})$ is. But, if we let $y=1+x^{2}$, then $dy=2xdx$ and

$$\int\frac{2x}{1+x^{2}}dx=\int\frac{1}{y}dy=\ln\left(|y|\right)=\ln\left(|1+x^{2}|\right).\tag{2.121}$$

The key to this procedure is in breaking the original function into a term in $y$ and a term in $dy$. It takes a lot of practice to see patterns for which this will work.

3. *Integration by parts.* A similar method for finding integrals makes use of the identity $duv=udv+vdu$ for any two functions $u$ and $v$. Integration of this differential yields

$$\int duv=uv=\int udv+\int vdu\quad\text{or}\quad\int udv=uv-\int vdu.\tag{2.122}$$

Here the strategy is to define functions $u$ and $v$ in a way that the unknown integral on the left can be calculated by the difference between the two known expressions on the right. For example, you probably have no idea what the integral of $xe^{x}$ is. But we can define $u=x$ (thus, $du=dx$) and $dv=e^{x}dx$ (thus, $v=e^{x}$). Hence we now have

$$\int xe^{x}dx=\int udv=uv-\int vdu=xe^{x}-\int e^{x}dx=(x-1)e^{x}+C.\tag{2.123}$$

Again, only practice can suggest useful patterns in the ways in which $u$ and $v$ can be defined.

### 2.10.3 Definite integrals

The integrals we have been discussing thus far are “indefinite” integrals—they provide only a general function that is the antiderivative of another function. A somewhat different, although related, approach uses integration to sum up the area under a graph of a function over some defined interval. Figure 2.5 illustrates this process. We wish to know the area under the function $f(x)$ from $x=a$ to $x=b$. One way to do this would be to partition the interval into narrow slivers of $x(\Delta x)$ and sum up the areas of the rectangles shown in the figure. That is:

$$\text{area under }f(x)\approx\sum_{i}f(x_{i})\Delta x_{i},\tag{2.124}$$

where the notation is intended to indicate that the height of each rectangle is approximated by the value of $f(x)$ for a value of $x$ in the interval. Taking this process to the limit by shrinking the size of the $\Delta x$ intervals yields an exact measure of the area we want and is denoted by:

$$\text{area under }f(x)=\int\limits_{x=a}^{x=b}f(x)dx.\tag{2.125}$$

This then explains the origin of the oddly shaped integral sign—it is a stylized S, indicating “sum.” As we shall see, integrating is a general way of summing the values of a continuous function over some interval.

### 2.10.4 Fundamental theorem of calculus

Evaluating the integral in Equation 2.125 is simple if we know the antiderivative of $f(x)$, say, $F(x)$. In this case we have

![Figure 2.5](../images/chapter2/fig2-5-definite-integrals.png)

*Figure 2.5 Definite Integrals Show the Areas under the Graph of a Function.*

Definite integrals measure the area under a curve by summing rectangular areas as shown in the graph. The dimension of each rectangle is $f(x)dx$.

$$\text{area under }f(x)=\int\limits_{x=a}^{x=b}f(x)dx=F(b)-F(a)\tag{2.126}$$

That is, all we need do is calculate the antiderivative of $f(x)$ and subtract the value of this function at the lower limit of integration from its value at the upper limit of integration. This result is sometimes termed the *fundamental theorem of calculus* because it directly ties together the two principal tools of calculus—derivatives and integrals. In Example 2.13, we show that this result is much more general than simply a way to measure areas. It can be used to illustrate one of the primary conceptual principles of economics—the distinction between “stocks” and “flows.”

**Example 2.13　Stocks and Flows**

The definite integral provides a useful way for summing up any function that is providing a continuous flow over time. For example, suppose that net population increase (births minus deaths) for a country can be approximated by the function $f(t)=1{,}000e^{0.02t}$. Hence the net population change is growing at the rate of 2 percent per year—it is 1,000 new people in year 0, 1,020 new people in the first year, 1,041 in the second year, and so forth. Suppose we wish to know how much in total the population will increase over a 50-year period. This might be a tedious calculation without calculus, but using the fundamental theorem of calculus provides an easy answer:

$$\begin{aligned}\text{increase in population}&=\int\limits_{t=0}^{t=50}f(t)dt=\int\limits_{t=0}^{t=50}1{,}000e^{0.02t}dt=\left.F(t)\right|_{0}^{50}\\&=\left.\frac{1{,}000e^{0.02t}}{0.02}\right|_{0}^{50}=\frac{1{,}000e}{0.02}-50{,}000=85{,}914\end{aligned}\tag{2.127}$$

[where the notation $\left.\right|_{a}^{b}$ indicates that the expression is to be evaluated as $F(b)-F(a)$]. Hence the conclusion is that the population will grow by nearly 86,000 people over the next 50 years. Notice how the fundamental theorem of calculus ties together a “flow” concept, net population increase (which is measured as an amount *per year*), with a “stock” concept, total population (which is measured at a specific date and does not have a time dimension). Note also that the 86,000 calculation refers only to the total *increase* between year 0 and year 50. To know the actual total population at any date, we would have to add the number of people in the population at year 0. That would be similar to choosing a constant of integration in this specific problem.

Now consider an application with more economic content. Suppose that total costs for a particular firm are given by $C(q)=0.1q^{2}+500$ (where $q$ represents output during some period). Here the term $0.1q^{2}$ represents variable costs (costs that vary with output), whereas the 500 figure represents fixed costs. Marginal costs for this production process can be found through differentiation—$MC=dC(q)/dq=0.2q$—hence marginal costs are increasing with $q$ and fixed costs drop out on differentiation. What are the total costs associated with producing, say, $q=100$? One way to answer this question is to use the total cost function directly: $C(100)=0.1(100)^{2}+500=1{,}500$. An alternative way would be to integrate marginal cost over the range 0 to 100 to get total variable cost:

$$\text{variable cost}=\int\limits_{q=0}^{q=100}0.2qdq=\left.0.1q^{2}\right|_{0}^{100}=1{,}000-0=1{,}000,\tag{2.128}$$

to which we would have to add fixed costs of 500 (the constant of integration in this problem) to get total costs. Of course, this method of arriving at total cost is much more cumbersome than just using the equation for total cost directly. But the derivation does show that total variable cost between any two output levels can be found through integration as the area below the marginal cost curve—a conclusion that we will find useful in some graphical applications.

**QUERY:** How would you calculate the total variable cost associated with expanding output from 100 to 110? Explain why fixed costs do not enter into this calculation.

### 2.10.5 Differentiating a definite integral

Occasionally, we will wish to differentiate a definite integral—usually in the context of seeking to maximize the value of this integral. Although performing such differentiations can sometimes be rather complex, there are a few rules that should make the process easier.

1. *Differentiation with respect to the variable of integration.* This is a trick question, but instructive nonetheless. A definite integral has a constant value; hence its derivative is zero. That is:

$$\frac{d\int_{a}^{b}f(x)dx}{dx}=0.\tag{2.129}$$

The summing process required for integration has already been accomplished once we write down a definite integral. It does not matter whether the variable of integration is $x$ or $t$ or anything else. The value of this integrated sum will not change when the variable $x$ changes, no matter what $x$ is (but see rule 3 below).

2. *Differentiation with respect to the upper bound of integration.* Changing the upper bound of integration will obviously change the value of a definite integral. In this case, we must make a distinction between the variable determining the upper bound of integration (say, $x$) and the variable of integration (say, $t$). The result then is a simple application of the fundamental theorem of calculus. For example:

$$\frac{d\int_{a}^{x}f(t)dt}{dx}=\frac{d[F(x)-F(a)]}{dx}=f(x)-0=f(x),\tag{2.130}$$

where $F(x)$ is the antiderivative of $f(x)$. By referring back to Figure 2.5, we can see why this conclusion makes sense—we are asking how the value of the definite integral changes if $x$ increases slightly. Obviously, the answer is that the value of the integral increases by the height of $f(x)$ (notice that this value will ultimately depend on the specified value of $x$).

If the upper bound of integration is a function of $x$, this result can be generalized using the chain rule:

$$\frac{d\int_{a}^{g(x)}f(t)dt}{dx}=\frac{d[F(g(x))-F(a)]}{dx}=\frac{d[F(g(x))]}{dx}=f\frac{dg(x)}{dx}=f(g(x))g'(x),\tag{2.131}$$

where, again, the specific value for this derivative would depend on the value of $x$ assumed.

Finally, notice that differentiation with respect to a lower bound of integration just changes the sign of this expression:

$$\frac{d\int_{g(x)}^{b}f(t)dt}{dx}=\frac{d[F(b)-F(g(x))]}{dx}=-\frac{dF(g(x))}{dx}=-f(g(x))g'(x).\tag{2.132}$$

3. *Differentiation with respect to another relevant variable.* In some cases we may wish to integrate an expression that is a function of several variables. In general, this can involve multiple integrals, and differentiation can become complicated. But there is one simple case that should be mentioned. Suppose that we have a function of two variables, $f(x,y)$, and that we wish to integrate this function with respect to the variable $x$. The specific value for this integral will obviously depend on the value of $y$, and we might even ask how that value changes when $y$ changes. In this case, it is possible to “differentiate through the integral sign” to obtain a result. That is:

$$\frac{d\int_{a}^{b}f(x,y)dx}{dy}=\int_{a}^{b}f_{y}(x,y)dx.\tag{2.133}$$

This expression shows that we can first partially differentiate $f(x,y)$, with respect to $y$ before proceeding to compute the value of the definite integral. Of course, the resulting value may still depend on the specific value that is assigned to $y$, but often it will yield more economic insights than the original problem does. Some further examples of using definite integrals are found in Problem 2.8.

## 2.11 DYNAMIC OPTIMIZATION

Some optimization problems that arise in microeconomics involve multiple periods.[18] We are interested in finding the optimal time path for a variable or set of variables that succeeds in optimizing some goal. For example, an individual may wish to choose a path of lifetime consumptions that maximizes his or her utility. Or a firm may seek a path for input and output choices that maximizes the present value of all future profits. The particular feature of such problems that makes them difficult is that decisions made in one period affect outcomes in later periods. Hence one must explicitly take account of this interrelationship in choosing optimal paths. If decisions in one period did not affect later periods, the problem would not have a “dynamic” structure—one could just proceed to optimize decisions in each period without regard for what comes next. Here, however, we wish to explicitly allow for dynamic considerations.

> **[Note 18]**　Throughout this section we treat dynamic optimization problems as occurring over time. In other contexts, the same techniques can be used to solve optimization problems that occur across a continuum of firms or individuals when the optimal choices for one agent affect what is optimal for others. The material in this section will be used in only a few places in the text, but is provided here as a convenient reference.

### 2.11.1 The optimal control problem

Mathematicians and economists have developed many techniques for solving problems in dynamic optimization. The references at the end of this chapter provide broad introductions to these methods. Here, however, we will be concerned with only one such method that has many similarities to the optimization techniques discussed earlier in this chapter—the optimal control problem. The framework of the problem is relatively simple. A decision-maker wishes to find the optimal time path for some variable $x(t)$ over a specified time interval $[t_{0},t_{1}]$. Changes in $x$ are governed by a differential equation:

$$\frac{dx(t)}{dt}=g[x(t),c(t),t],\tag{2.134}$$

where the variable $c(t)$ is used to “control” the change in $x(t)$. In each period, the decision-maker derives value from $x$ and $c$ according to the function $f[x(t),c(t),t]$ and his or her goal to optimize $\int_{t_{0}}^{t_{1}}f[x(t),c(t),t]dt$. Often this problem will also be subject to “end-point” constraints on the variable $x$. These might be written as $x(t_{0})=x_{0}$ and $x(t_{1})=x_{1}$.

Notice how this problem is “dynamic.” Any decision about how much to change $x$ this period will affect not only the future value of $x$, but it will also affect future values of the outcome function $f$. The problem then is how to keep $x(t)$ on its optimal path.

Economic intuition can help to solve this problem. Suppose that we just focused on the function $f$ and chose $x$ and $c$ to maximize it at each instant of time. There are two difficulties with this “myopic” approach. First, we are not really free to “choose” $x$ at any time. Rather, the value of $x$ will be determined by its initial value $x_{0}$ and by its history of changes as given by Equation 2.134. A second problem with this myopic approach is that it disregards the dynamic nature of the problem by forgetting to ask how this period’s decisions affect the future. We need some way to reflect the dynamics of this problem in a single period’s decisions. Assigning the correct value (price) to $x$ at each instant of time will do just that. Because this implicit price will have many similarities to the Lagrange multipliers studied earlier in this chapter, we will call it $\lambda(t)$. The value of $\lambda$ is treated as a function of time because the importance of $x$ can obviously change over time.

### 2.11.2 The maximum principle

Now let’s look at the decision-maker’s problem at a single point in time. He or she must be concerned with both the current value of the objective function $f[x(t),c(t),t]$ and with the implied change in the value of $x(t)$. Because the current value of $x(t)$ is given by $\lambda(t)x(t)$, the instantaneous rate of change of this value is given by:

$$\frac{d[\lambda(t)x(t)]}{dt}=\lambda(t)\frac{dx(t)}{dt}+x(t)\frac{d\lambda(t)}{dt},\tag{2.135}$$

and so at any time $t$, a comprehensive measure of the value of concern[19] to the decision-maker is

$$H=f[x(t),c(t),t]+\lambda(t)g[x(t),c(t),t]+x(t)\frac{d\lambda(t)}{dt}.\tag{2.136}$$

> **[Note 19]**　We denote this current value expression by $H$ to suggest its similarity to the Hamiltonian expression used in formal dynamic optimization theory. Usually the Hamiltonian expression does not have the final term in Equation 2.136, however.

This comprehensive value represents both the current benefits being received and the instantaneous change in the value of $x$. Now we can ask what conditions must hold for $x(t)$ and $c(t)$ to optimize this expression.[20] That is:

$$\begin{aligned}\frac{\partial H}{\partial c}&=f_{c}+\lambda g_{c}=0\quad\text{or}\quad f_{c}=-\lambda g_{c};\\ \frac{\partial H}{\partial x}&=f_{x}+\lambda g_{x}+\frac{d\lambda(t)}{dt}=0\quad\text{or}\quad f_{x}+\lambda g_{x}=-\frac{d\lambda(t)}{dt}.\end{aligned}\tag{2.137}$$

> **[Note 20]**　Notice that the variable $x$ is not really a choice variable here—its value is determined by history. Differentiation with respect to $x$ can be regarded as implicitly asking the question: “If $x(t)$ were optimal, what characteristics would it have?”

These are then the two optimality conditions for this dynamic problem. They are usually referred to as the *maximum principle*. This solution to the optimal control problem was first proposed by the Russian mathematician L. S. Pontryagin and his colleagues in the early 1960s.

Although the logic of the maximum principle can best be illustrated by the economic applications we will encounter later in this book, a brief summary of the intuition behind them may be helpful. The first condition asks about the optimal choice of $c$. It suggests that, at the margin, the gain from increasing $c$ in terms of the function $f$ must be balanced by the losses from increasing $c$ in terms of the way in which such a change would affect the change in $x$ (where that change is valued by the time-varying Lagrangian multiplier). That is, present gains must be weighed against future costs.

The second condition relates to the characteristics that an optimal time path of $x(t)$ should have. It implies that, at the margin, any net gains from more current $x$ (either in terms of $f$ or in terms of the accompanying value of changes in $x$) must be balanced by changes in the implied value of $x$ itself. That is, the net current gain from more $x$ must be weighed against the declining future value of $x$.

**Example 2.14　Allocating a Fixed Supply**

As an extremely simple illustration of the maximum principle, assume that someone has inherited 1,000 bottles of wine from a rich uncle. He or she intends to drink these bottles over the next 20 years. How should this be done to maximize the utility from doing so?

Suppose that this person’s utility function for wine is given by $u[c(t)]=\ln c(t)$. Hence the utility from wine drinking exhibits diminishing marginal utility ($u'>0$, $u''<0$). This person’s goal is to maximize

$$\int\limits_{0}^{20}u[c(t)]dt=\int\limits_{0}^{20}\ln c(t)dt.\tag{2.138}$$

Let $x(t)$ represent the number of bottles of wine remaining at time $t$. This series is constrained by $x(0)=1{,}000$ and $x(20)=0$. The differential equation determining the evolution of $x(t)$ takes the simple form:[21]

$$\frac{dx(t)}{dt}=-c(t).\tag{2.139}$$

> **[Note 21]**　The simple form of this differential equation (where $dx/dt$ depends only on the value of the control variable, $c$) means that this problem is identical to the one explored using the “calculus of variations” approach to dynamic optimization. In such a case, one can substitute $dx/dt$ into the function $f$ and the first-order conditions for a maximum can be compressed into the single equation $f_{x}=df_{dx/dt}/dt$, which is termed the *Euler equation*. In Chapter 17 we will encounter many Euler equations.

That is, each instant’s consumption just reduces the stock of remaining bottles by the amount consumed. The current value Hamiltonian expression for this problem is

$$H=\ln c(t)+\lambda[-c(t)]+x(t)\frac{d\lambda}{dt},\tag{2.140}$$

and the first-order conditions for a maximum are

$$\begin{aligned}\frac{\partial H}{\partial c}&=\frac{1}{c}-\lambda=0,\\ \frac{\partial H}{\partial x}&=\frac{d\lambda}{dt}=0.\end{aligned}\tag{2.141}$$

The second of these conditions requires that $\lambda$ (the implicit value of wine) be constant over time. This makes intuitive sense: Because consuming a bottle of wine always reduces the available stock by one bottle, any solution where the value of wine differed over time would provide an incentive to change behavior by drinking more wine when it is cheap and less when it is expensive. Combining this second condition for a maximum with the first condition implies that $c(t)$ itself must be constant over time. If $c(t)=k$, the number of bottles remaining at any time will be $x(t)=1{,}000-kt$. If $k=50$, the system will obey the endpoint constraints $x(0)=1{,}000$ and $x(20)=0$. Of course, in this problem you could probably guess that the optimum plan would be to drink the wine at the rate of 50 bottles per year for 20 years because diminishing marginal utility suggests one does not want to drink excessively in any period. The maximum principle confirms this intuition.

**More complicated utility.** Now let’s take a more complicated utility function that may yield more interesting results. Suppose that the utility of consuming wine at any date, $t$, is given by

$$u[c(t)]=\begin{cases}[c(t)^{\gamma}]/\gamma & \text{if }\gamma\neq0\ \gamma<1;\\ \ln c(t) & \text{if }\gamma=0.\end{cases}\tag{2.142}$$

Assume also that the consumer discounts future consumption at the rate $\delta$. Hence this person’s goal is to maximize

$$\int\limits_{0}^{20}u[c(t)]dt=\int\limits_{0}^{20}e^{-\delta t}\frac{[c(t)]^{\gamma}}{\gamma}dt,\tag{2.143}$$

subject to the following constraints:

$$\begin{aligned}\frac{dx(t)}{dt}&=-c(t),\\ x(0)&=1{,}000,\\ x(20)&=0.\end{aligned}\tag{2.144}$$

Setting up the current value, Hamiltonian expression yields

$$H=e^{-\delta t}\frac{[c(t)]^{\gamma}}{\gamma}+\lambda(-c)+x(t)\frac{d\lambda(t)}{dt},\tag{2.145}$$

and the maximum principle requires that

$$\begin{aligned}\frac{\partial H}{\partial c}&=e^{-\delta t}[c(t)]^{\gamma-1}-\lambda=0\quad\text{and}\\ \frac{\partial H}{\partial x}&=0+0+\frac{d\lambda}{dt}=0.\end{aligned}\tag{2.146}$$

Hence we can again conclude that the implicit value of the wine stock ($\lambda$) should be constant over time (call this constant $k$) and that

$$e^{-\delta t}[c(t)]^{\gamma-1}=k\quad\text{or}\quad c(t)=k^{1/(\gamma-1)}e^{\delta t/(\gamma-1)}.\tag{2.147}$$

Thus, optimal wine consumption should fall over time (because the coefficient of $t$ in the exponent of $e$ is negative) to compensate for the fact that future consumption is being discounted in the consumer’s mind. If, for example, we let $\delta=0.1$ and $\gamma=-1$ (“reasonable” values, as we will show in later chapters), then

$$c(t)=k^{-0.5}e^{-0.05t}.\tag{2.148}$$

Now we must do a bit more work in choosing $k$ to satisfy the endpoint constraints. We want

$$\begin{aligned}\int\limits_{0}^{20}c(t)dt&=\int\limits_{0}^{20}k^{-0.5}e^{-0.05t}dt=\left.-20k^{-0.5}e^{-0.05t}\right|_{0}^{20}\\&=-20k^{-0.5}(e^{-1}-1)=12.64k^{-0.5}=1{,}000.\end{aligned}\tag{2.149}$$

Finally, then, we have the optimal consumption plan as

$$c(t)\approx79e^{-0.05t}.\tag{2.150}$$

This consumption plan requires that wine consumption start out fairly high and decrease at a continuous rate of 5 percent per year. Because consumption is continuously decreasing, we must use integration to calculate wine consumption in any particular year ($x$) as follows:

$$\begin{aligned}\text{consumption in year }x&\approx\int\limits_{x-1}^{x}c(t)dt=\int\limits_{x-1}^{x}79e^{-0.05t}dt=\left.-1{,}580e^{-0.05t}\right|_{x-1}^{x}\\&=1{,}580\left(e^{-0.05(x-1)}-e^{-0.05x}\right).\end{aligned}\tag{2.151}$$

If $x=1$, consumption is approximately 77 bottles in this first year. Consumption then decreases smoothly, ending with approximately 30 bottles being consumed in the 20th year.

**QUERY:** Our first illustration was just an example of the second in which $\delta=\gamma=0$. Explain how alternative values of these parameters will affect the path of optimal wine consumption. Explain your results intuitively (for more on optimal consumption over time, see Chapter 17).

## 2.12 MATHEMATICAL STATISTICS

In recent years microeconomic theory has increasingly focused on issues raised by uncertainty and imperfect information. To understand much of this literature, it is important to have a good background in mathematical statistics. Therefore, the purpose of this section is to summarize a few of the statistical principles that we will encounter at various places in this book.

### 2.12.1 Random variables and probability density functions

A *random variable* describes (in numerical form) the outcomes from an experiment that is subject to chance. For example, we might flip a coin and observe whether it lands heads or tails. If we call this random variable $x$, we can denote the possible outcomes (“realizations”) of the variable as:

$$x=\begin{cases}1 & \text{if coin is heads,}\\ 0 & \text{if coin is tails.}\end{cases}$$

Notice that, before the flip of the coin, $x$ can be either 1 or 0. Only after the uncertainty is resolved (i.e., after the coin is flipped) do we know what the value of $x$ is.[22]

> **[Note 22]**　Sometimes random variables are denoted by $\widetilde{x}$ to make a distinction between variables whose outcome is subject to random chance and (nonrandom) algebraic variables. This notational device can be useful for keeping track of what is random and what is not in a particular problem, and we will use it in some cases. When there is no ambiguity, however, we will not use this special notation.

### 2.12.2 Discrete and continuous random variables

The outcomes from a random experiment may be either a finite number of possibilities or a continuum of possibilities. For example, recording the number that comes up on a single die is a random variable with six outcomes. With two dice, we could either record the sum of the faces (in which case there are 12 outcomes, some of which are more likely than others) or we could record a two-digit number, one for the value of each die (in which case there would be 36 equally likely outcomes). These are examples of discrete random variables.

Alternatively, a continuous random variable may take on any value in a given range of real numbers. For example, we could view the outdoor temperature tomorrow as a

continuous variable (assuming temperatures can be measured finely) ranging from, say, −50°C to +50°C. Of course, some of these temperatures would be unlikely to occur, but in principle the precisely measured temperature could be anywhere between these two bounds. Similarly, we could view tomorrow’s percentage change in the value of a particular stock index as taking on all values between −100% and, say, +1,000%. Again, of course, percentage changes around 0% would be considerably more likely to occur than would the extreme values.

### 2.12.3 Probability density functions

For any random variable, its *probability density function* (PDF) shows the probability that each specific outcome will occur. For a discrete random variable, defining such a function poses no particular difficulties. In the coin flip case, for example, the PDF [denoted by $f(x)$] would be given by

$$\begin{aligned}f(x=1)&=0.5,\\ f(x=0)&=0.5.\end{aligned}\tag{2.152}$$

For the roll of a single die, the PDF would be:

$$\begin{aligned}f(x=1)&=1/6,\\ f(x=2)&=1/6,\\ f(x=3)&=1/6,\\ f(x=4)&=1/6,\\ f(x=5)&=1/6,\\ f(x=6)&=1/6.\end{aligned}\tag{2.153}$$

Notice that in both these cases, the probabilities specified by the PDF sum to 1.0. This is because, by definition, one of the outcomes of the random experiment must occur. More generally, if we denote all the outcomes for a discrete random variable by $x_{i}$ for $i=1,\dots,n$, then we must have:

$$\sum_{i=1}^{n}f(x_{i})=1.\tag{2.154}$$

　　For a continuous random variable, we must be careful in defining the PDF concept. Because such a random variable takes on a continuum of values, if we were to assign any nonzero value as the probability for a specific outcome (i.e., a temperature of +25.53470°C), we could quickly have sums of probabilities that are infinitely large. Hence for a continuous random variable we define the PDF $f(x)$ as a function with the property that the probability that $x$ falls in a particular small interval $dx$ is given by the area of $f(x)dx$. Using this convention, the property that the probabilities from a random experiment must sum to 1.0 is stated as follows:

$$\int\limits_{-\infty}^{+\infty}f(x)dx=1.0.\tag{2.155}$$

### 2.12.4 A few important PDFs

Most any function will do as a PDF provided that $f(x)\geq0$ and the function sums (or integrates) to 1.0. The trick, of course, is to find functions that mirror random experiments that occur in the real world. Here we look at four such functions that we will find useful in various places in this book. Graphs for all four of these functions are shown in Figure 2.6.

1. **Binomial distribution.** This is the most basic discrete distribution. Usually $x$ is assumed to take on only two values, 1 and 0. The PDF for the binomial is given by:

$$\begin{aligned}f(x=1)&=p,\\ f(x=0)&=1-p,\\ \text{where}\quad &0<p<1.\end{aligned}\tag{2.156}$$

The coin flip example is obviously a special case of the binomial where $p=0.5$.

2. **Uniform distribution.** This is the simplest continuous PDF. It assumes that the possible values of the variable $x$ occur in a defined interval and that each value is equally likely. That is:

$$\begin{aligned}f(x)&=\frac{1}{b-a} && \text{for }a\leq x\leq b;\\ f(x)&=0 && \text{for }x<a\text{ or }x>b.\end{aligned}\tag{2.157}$$

Notice that here the probabilities integrate to 1.0:

$$\int\limits_{-\infty}^{+\infty}f(x)dx=\int\limits_{a}^{b}\frac{1}{b-a}dx=\left.\frac{x}{b-a}\right|_{a}^{b}=\frac{b}{b-a}-\frac{a}{b-a}=\frac{b-a}{b-a}=1.0.\tag{2.158}$$

3. **Exponential distribution.** This is a continuous distribution for which the probabilities decrease at a smooth exponential rate as $x$ increases. Formally:

$$f(x)=\begin{cases}\lambda e^{-\lambda x} & \text{if }x>0,\\ 0 & \text{if }x\leq0,\end{cases}\tag{2.159}$$

where $\lambda$ is a positive constant. Again, it is easy to show that this function integrates to 1.0:

$$\int\limits_{-\infty}^{+\infty}f(x)dx=\int\limits_{0}^{\infty}\lambda e^{-\lambda x}dx=\left.-e^{-\lambda x}\right|_{0}^{\infty}=0-(-1)=1.0.\tag{2.160}$$

4. **Normal distribution.** The Normal (or Gaussian) distribution is the most important in mathematical statistics. Its importance stems largely from the *central limit theorem*, which states that the distribution of any sum of independent random variables will increasingly approximate the Normal distribution as the number of such variables increases. Because sample averages can be regarded as sums of independent random variables, this theorem says that any sample average will have a Normal distribution no matter what the distribution of the population from which the sample is selected. Hence it may often be appropriate to assume a random variable has a Normal distribution if it can be thought of as some sort of average.

　　The mathematical form for the Normal PDF is

$$f(x)=\frac{1}{\sqrt{2\pi}}e^{-x^{2}/2},\tag{2.161}$$

and this is defined for all real values of $x$. Although the function may look complicated, a few of its properties can be easily described. First, the function is symmetric around zero (because of the $x^{2}$ term). Second, the function is asymptotic to zero as $x$ becomes large or small. Third, the function reaches its maximal value at $x=0$. This value is $1/\sqrt{2\pi}\approx0.4$. Finally, the graph of this function has a general “bell shape”—a shape used throughout the study of statistics. Integration of this function is relatively tricky (although easy in polar coordinates). The presence of the constant $1/\sqrt{2\pi}$ is needed if the function is to integrate to 1.0.

### 2.12.5 Expected value

The *expected value* of a random variable is the numerical value that the random variable might be expected to have, on average.[23] It is the “center of gravity” of the PDF. For a discrete random variable that takes on the values $x_{1},x_{2},\dots,x_{n}$, the expected value is defined as

$$E(x)=\sum_{i=1}^{n}x_{i}f(x_{i}).\tag{2.162}$$

> **[Note 23]**　The expected value of a random variable is sometimes referred to as the *mean* of that variable. In the study of sampling this can sometimes lead to confusion between the expected value of a random variable and the separate concept of the sample arithmetic average.

That is, each outcome is weighted by the probability that it will occur, and the result is summed over all possible outcomes. For a continuous random variable, Equation 2.162 is readily generalized as

$$E(x)=\int\limits_{-\infty}^{+\infty}xf(x)dx.\tag{2.163}$$

Again, in this integration, each value of $x$ is weighted by the probability that this value will occur.

　　The concept of expected value can be generalized to include the expected value of any function of a random variable [say, $g(x)$]. In the continuous case, for example, we would write

$$E[g(x)]=\int\limits_{-\infty}^{+\infty}g(x)f(x)dx.\tag{2.164}$$

As a special case, consider a linear function $y=ax+b$. Then

$$\begin{aligned}E(y)=E(ax+b)&=\int\limits_{-\infty}^{+\infty}(ax+b)f(x)dx\\&=a\int\limits_{-\infty}^{+\infty}xf(x)dx+b\int\limits_{-\infty}^{+\infty}f(x)dx=aE(x)+b.\end{aligned}\tag{2.165}$$

Sometimes expected values are phrased in terms of the *cumulative distribution function* (CDF) $F(x)$, defined as

$$F(x)=\int\limits_{-\infty}^{x}f(t)dt.\tag{2.166}$$

That is, $F(x)$ represents the probability that the random variable $t$ is less than or equal to $x$.

　　Using this notation, the expected value of $x$ can be written as

$$E(x)=\int\limits_{-\infty}^{+\infty}xdF(x).\tag{2.167}$$

Because of the fundamental theorem of calculus, Equation 2.167 and Equation 2.163 mean exactly the same thing.

![Figure 2.6](../images/chapter2/fig2-6-four-common-pdfs.png)

*Figure 2.6 Four common probability density functions. Random variables that have these PDFs are widely used. Each graph indicates the expected value of the PDF shown.*

**Example 2.15　Expected Values of a Few Random Variables**

　　The expected values of each of the random variables with the simple PDFs introduced earlier are easy to calculate. All these expected values are indicated on the graphs of the functions’ PDFs in Figure 2.6.

　　1. *Binomial.* In this case:

$$E(x)=1\cdot f(x=1)+0\cdot f(x=0)=1\cdot p+0\cdot(1-p)=p.\tag{2.168}$$

　　For the coin flip case (where $p=0.5$), this says that $E(x)=p=0.5$—the expected value of this random variable is, as you might have guessed, one half.

2. *Uniform.* For this continuous random variable,

$$E(x)=\int\limits_{a}^{b}\frac{x}{b-a}dx=\left.\frac{x^{2}}{2(b-a)}\right|_{a}^{b}=\frac{b^{2}}{2(b-a)}-\frac{a^{2}}{2(b-a)}=\frac{b+a}{2}.\tag{2.169}$$

　　Again, as you might have guessed, the expected value of the uniform distribution is precisely halfway between $a$ and $b$.

3. *Exponential.* For this case of declining probabilities:

$$E(x)=\int\limits_{0}^{\infty}x\lambda e^{-\lambda x}dx=\left.-xe^{-\lambda x}-\frac{1}{\lambda}e^{-\lambda x}\right|_{0}^{\infty}=\frac{1}{\lambda},\tag{2.170}$$

where the integration follows from the integration by parts example shown earlier in this chapter. Notice here that the faster the probabilities decline, the lower is the expected value of $x$. For example, if $\lambda=0.5$, then $E(x)=2$, whereas if $\lambda=0.05$, then $E(x)=20$.

4. *Normal.* Because the Normal PDF is symmetric around zero, it seems clear that $E(x)=0$. A formal proof uses a change of variable integration by letting $u=x^{2}/2$ ($du=xdx$):

$$\int\limits_{-\infty}^{+\infty}\frac{1}{\sqrt{2\pi}}xe^{-x^{2}/2}dx=\frac{1}{\sqrt{2\pi}}\int\limits_{-\infty}^{+\infty}e^{-u}du=\left.\frac{1}{\sqrt{2\pi}}\left[-e^{-x^{2}/2}\right]\right|_{-\infty}^{+\infty}=\frac{1}{\sqrt{2\pi}}[0-0]=0.\tag{2.171}$$

　　Of course, the expected value of a normally distributed random variable (or of any random variable) may be altered by a linear transformation, as shown in Equation 2.165.

**QUERY:** A linear transformation changes a random variable’s expected value in a predictable way—if $y=ax+b$, then $E(y)=aE(x)+b$. Hence for this transformation [say, $h(x)$] we have $E[h(x)]=h[E(x)]$. Suppose instead that $x$ were transformed by a concave function, say, $g(x)$ with $g'>0$ and $g''<0$. How would $E[g(x)]$ compare with $g[E(x)]$?

**NOTE:** This is an illustration of Jensen’s inequality, a concept we will pursue in detail in Chapter 7. See also Problem 2.14.

### 2.12.6 Variance and standard deviation

The expected value of a random variable is a measure of central tendency. On the other hand, the *variance* of a random variable [denoted by $\sigma_{x}^{2}$ or $\text{Var}(x)$] is a measure of dispersion. Specifically, the variance is defined as the “expected squared deviation” of a random variable from its expected value. Formally:

$$\text{Var}(x)=\sigma_{x}^{2}=E[(x-E(x))^{2}]=\int\limits_{-\infty}^{+\infty}(x-E(x))^{2}f(x)dx.\tag{2.172}$$

Somewhat imprecisely, the variance measures the “typical” squared deviation from the central value of a random variable. In making the calculation, deviations from the expected value are squared so that positive and negative deviations from the expected value will both contribute to this measure of dispersion. After the calculation is made, the squaring process can be reversed to yield a measure of dispersion that is in the original units in which the random variable was measured. This square root of the variance is called the *standard deviation* and is denoted as $\sigma_{x}(=\sqrt{\sigma_{x}^{2}})$. The wording of the term effectively

conveys its meaning: $\sigma_{x}$ is indeed the typical (“standard”) deviation of a random variable from its expected value.

　　When a random variable is subject to a linear transformation, its variance and standard deviation will be changed in a fairly obvious way. If $y=ax+b$, then

$$\sigma_{y}^{2}=\int\limits_{-\infty}^{+\infty}[ax+b-E(ax+b)]^{2}f(x)dx=\int\limits_{-\infty}^{+\infty}a^{2}[x-E(x)]^{2}f(x)dx=a^{2}\sigma_{x}^{2}.\tag{2.173}$$

Hence addition of a constant to a random variable does not change its variance, whereas multiplication by a constant multiplies the variance by the square of the constant. Therefore, it is clear that multiplying a variable by a constant multiplies its standard deviation by that constant: $\sigma_{ax}=a\sigma_{x}$.

**Example 2.16　Variances and Standard Deviations for Simple Random Variables**

　　Knowing the variances and standard deviations of the four simple random variables, we have been looking at can sometimes be useful in economic applications.

　　1. *Binomial.* The variance of the binomial can be calculated by applying the definition in its discrete analog:

$$\begin{aligned}\sigma_{x}^{2}=\sum_{i=1}^{n}(x_{i}-E(x))^{2}f(x_{i})&=(1-p)^{2}\cdot p+(0-p)^{2}(1-p)\\&=(1-p)(p-p^{2}+p^{2})=p(1-p).\end{aligned}\tag{2.174}$$

　　Hence $\sigma_{x}=\sqrt{p(1-p)}$. One implication of this result is that a binomial variable has the largest variance and standard deviation when $p=0.5$, in which case $\sigma_{x}^{2}=0.25$ and $\sigma_{x}=0.5$. Because of the relatively flat parabolic shape of $p(1-p)$, modest deviations of $p$ from 0.5 do not change this variance substantially.

2. *Uniform.* Calculating the variance of the uniform distribution yields a mildly interesting result:

$$\begin{aligned}\sigma_{x}^{2}&=\int\limits_{a}^{b}\left(x-\frac{a+b}{2}\right)^{2}\frac{1}{b-a}dx=\left.\left(x-\frac{a+b}{2}\right)^{3}\cdot\frac{1}{3(b-a)}\right|_{a}^{b}\\&=\frac{1}{3(b-a)}\left[\frac{(b-a)^{3}}{8}-\frac{(a-b)^{3}}{8}\right]=\frac{(b-a)^{2}}{12}.\end{aligned}\tag{2.175}$$

　　This is one of the few places where the number 12 has any use in mathematics other than in measuring quantities of oranges or doughnuts.

3. *Exponential.* Integrating the variance formula for the exponential is relatively laborious. Fortunately, the result is simple; for the exponential, it turns out that $\sigma_{x}^{2}=1/\lambda^{2}$ and $\sigma_{x}=1/\lambda$. Hence the expected value and standard deviation are the same for the exponential distribution—it is a “one-parameter distribution.”

4. *Normal.* The integration can also be burdensome in this case. But again the result is simple: For the Normal distribution, $\sigma_{x}^{2}=\sigma_{x}=1$. Areas below the Normal curve can be readily calculated, and tables of these are available in any statistics text. Two useful facts about the Normal PDF are:

$$\int\limits_{-1}^{+1}f(x)dx\approx0.68\quad\text{and}\quad\int\limits_{-2}^{+2}f(x)dx\approx0.95.\tag{2.176}$$

　　That is, the probability is approximately two thirds that a Normal variable will be within ±1 standard deviation of the expected value, and “most of the time” (i.e., with probability 0.95) it will be within ±2 standard deviations.

**Standardizing the Normal.** If the random variable $x$ has a standard Normal PDF, it will have an expected value of 0 and a standard deviation of 1. However, a simple linear transformation can be used to give this random variable any desired expected value (μ) and standard deviation (σ). Consider the transformation $y=\sigma x+\mu$. Now

$$E(y)=\sigma E(x)+\mu=\mu\quad\text{and}\quad\text{Var}(y)=\sigma_{y}^{2}=\sigma^{2}\text{Var}(x)=\sigma^{2}.\tag{2.177}$$

Reversing this process can be used to “standardize” any Normally distributed random variable ($y$) with an arbitrary expected value (μ) and standard deviation (σ) this is sometimes denoted as $y\sim N(\mu,\sigma)$ by using $z=(y-\mu)/\sigma$. For example, SAT scores ($y$) are distributed Normally with an expected value of 500 points and a standard deviation of 100 points [i.e., $y\sim N(500,100)$]. Hence $z=(y-500)/100$ has a standard Normal distribution with expected value 0 and standard deviation 1. Equation 2.176 shows that approximately 68 percent of all scores lie between 400 and 600 points and 95 percent of all scores lie between 300 and 700 points.

**QUERY:** Suppose that the random variable $x$ is distributed uniformly along the interval [0, 12]. What are the mean and standard deviation of $x$? What fraction of the $x$ distribution is within ±1 standard deviation of the mean? What fraction of the distribution is within ±2 standard deviations of the expected value? Explain why this differs from the fractions computed for the Normal distribution.

### 2.12.7 Covariance

Some economic problems involve two or more random variables. For example, an investor may consider allocating his or her wealth among several assets, the returns on which are taken to be random. Although the concepts of expected value, variance, and so forth carry over more or less directly when looking at a single random variable in such cases, it is also necessary to consider the relationship between the variables to get a complete picture. The concept of covariance is used to quantify this relationship. Before providing a definition, however, we will need to develop some background.

　　Consider a case with two continuous random variables, $x$ and $y$. The PDF for these two variables, denoted by $f(x,y)$, has the property that the probability associated with a set of outcomes in a small area (with dimensions $dxdy$) is given by $f(x,y)dxdy$. To be a proper PDF, it must be the case that:

$$f(x,y)\geq0\quad\text{and}\quad\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}f(x,y)dxdy=1.\tag{2.178}$$

The single-variable measures we have already introduced can be developed in this two-variable context by “integrating out” the other variable. That is,

$$\begin{aligned}E(x)&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}xf(x,y)dydx\quad\text{and}\\ \text{Var}(x)&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}[x-E(x)]^{2}f(x,y)dydx.\end{aligned}\tag{2.179}$$

In this way, the parameters describing the random variable $x$ are measured over all possible outcomes for $y$ after taking into account the likelihood of those various outcomes.

　　In this context, the *covariance* between $x$ and $y$ seeks to measure the direction of association between the variables. Specifically the covariance between $x$ and $y$ [denoted as $\text{Cov}(x,y)$] is defined as

$$\text{Cov}(x,y)=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}[x-E(x)][y-E(y)]f(x,y)dxdy.\tag{2.180}$$

The covariance between two random variables may be positive, negative, or zero. If values of $x$ that are greater than $E(x)$ tend to occur relatively frequently with values of $y$ that are greater than $E(y)$ (and similarly, if low values of $x$ tend to occur together with low values of $y$), then the covariance will be positive. In this case, values of $x$ and $y$ tend to move in the same direction. Alternatively, if high values of $x$ tend to be associated with low values for $y$ (and vice versa), the covariance will be negative.

　　Two random variables are defined to be *independent* if the probability of any particular value of, say, $x$ is not affected by the particular value of $y$ that might occur (and vice versa).[24] In mathematical terms, this means that the PDF must have the property that $f(x,y)=g(x)h(y)$—that is, the joint PDF can be expressed as the product of two single-variable PDFs. If $x$ and $y$ are independent, their covariance will be zero:

$$\begin{aligned}\text{Cov}(x,y)&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}[x-E(x)][y-E(y)]g(x)h(y)dxdy\\&=\int\limits_{-\infty}^{+\infty}[x-E(x)]g(x)dx\cdot\int\limits_{-\infty}^{+\infty}[y-E(y)]h(y)dy=0\cdot0=0.\end{aligned}\tag{2.181}$$

> **[Note 24]**　A formal definition relies on the concept of conditional probability. The conditional probability of an event $B$ given that $A$ has occurred (written $P(B|A)$) is defined as $P(B|A)=P(A\text{ and }B)/P(A)$; $B$ and $A$ are defined to be independent if $P(B|A)=P(B)$. In this case, $P(A\text{ and }B)=P(A)\cdot P(B)$.

The converse of this statement is not necessarily true, however. A zero covariance does not necessarily imply statistical independence.

　　Finally, the covariance concept is crucial for understanding the variance of sums or differences of random variables. Although the expected value of a sum of two random variables is (as one might guess) the sum of their expected values:

$$\begin{aligned}E(x+y)&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}(x+y)f(x,y)dxdy\\&=\int\limits_{-\infty}^{+\infty}xf(x,y)dydx+\int\limits_{-\infty}^{+\infty}yf(x,y)dxdy=E(x)+E(y),\end{aligned}\tag{2.182}$$

the relationship for the variance of such a sum is more complicated. Using the definitions we have developed yields

$$\begin{aligned}\text{Var}(x+y)&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}[x+y-E(x+y)]^{2}f(x,y)dxdy\\&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}[x-E(x)+y-E(y)]^{2}f(x,y)dxdy\\&=\int\limits_{-\infty}^{+\infty}\int\limits_{-\infty}^{+\infty}\left\{[x-E(x)]^{2}+[y-E(y)]^{2}+2[x-E(x)][y-E(y)]\right\}f(x,y)dxdy\\&=\text{Var}(x)+\text{Var}(y)+2\text{Cov}(x,y).\end{aligned}\tag{2.183}$$

Hence if $x$ and $y$ are independent, then $\text{Var}(x+y)=\text{Var}(x)+\text{Var}(y)$. The variance of the sum will be greater than the sum of the variances if the two random variables have a positive covariance and will be less than the sum of the variances if they have a negative covariance. Problems 2.14–2.16 provide further details on some of the statistical results that are used in microeconomic theory.

## SUMMARY

Despite the formidable appearance of some parts of this chapter, this is not a book on mathematics. Rather, the intention here was to gather together a variety of tools that will be used to develop economic models throughout the remainder of the text. Material in this chapter will then be useful as a handy reference.

　　One way to summarize the mathematical tools introduced in this chapter is by stressing again the economic lessons that these tools illustrate:

- Using mathematics provides a convenient, shorthand way for economists to develop their models. Implications of various economic assumptions can be studied in a simplified setting through the use of such mathematical tools.

- The mathematical concept of the derivatives of a function is widely used in economic models because economists are often interested in how marginal changes in one variable affect another variable. Partial derivatives are especially useful for this purpose because they are defined to represent such marginal changes when all other factors are held constant.

- The mathematics of optimization is an important tool for the development of models that assume that economic agents rationally pursue some goal. In the unconstrained case, the first-order conditions state that any activity that contributes to the agent’s goal should be expanded up to the point at which the marginal contribution of further expansion is zero. In mathematical terms, the first-order condition for an optimum requires that all partial derivatives be zero.

- Most economic optimization problems involve constraints on the choices agents can make. In this case, the first-order conditions for a maximum suggest that each activity be operated at a level at which the ratio of the marginal benefit of the activity to its marginal cost is the same for all activities actually used. This common marginal benefit–marginal cost ratio is also equal to the Lagrange multiplier, which is often introduced to help solve constrained optimization problems. The Lagrange multiplier can also be interpreted as the implicit value (or shadow price) of the constraint.

- The implicit function theorem is a useful mathematical device for illustrating the dependence of the choices that result from an optimization problem on the parameters of that problem (e.g., market prices). The envelope theorem is useful for examining how these optimal choices change when the problem’s parameters (prices) change.

- Some optimization problems may involve constraints that are inequalities rather than equalities. Solutions to these problems often illustrate “complementary slackness.” That is, either the constraints hold with equality and their related Lagrange multipliers are nonzero, or the constraints are strict inequalities and their related Lagrange multipliers are zero. Again this illustrates how the Lagrange multiplier implies something about the “importance” of constraints.

- The first-order conditions shown in this chapter are only the necessary conditions for a local maximum or minimum. One must also check second-order conditions that require that certain curvature conditions be met.

- Certain types of functions occur in many economic problems. Quasi-concave functions (those functions for which the level curves form convex sets) obey the second-order conditions of constrained maximum or minimum problems when the constraints are linear. Homothetic functions have the useful property that implicit trade-offs among the variables of the function depend only on the ratios of these variables.

- Integral calculus is often used in economics both as a way of describing areas below graphs and as a way of summing results over time. Techniques that involve various ways of differentiating integrals play an important role in the theory of optimizing behavior.

- Many economic problems are dynamic in that decisions at one date affect decisions and outcomes at later dates. The mathematics for solving such dynamic optimization problems is often a straightforward generalization of Lagrangian methods.

- Concepts from mathematical statistics are often used in studying the economics of uncertainty and information. The most fundamental concept is the notion of a random variable and its associated PDF. Parameters of this distribution, such as its expected value or its variance, also play important roles in many economic models.

## PROBLEMS

**2.1**

Suppose $f(x,y)=4x^{2}+3y^{2}$.

a. Calculate the partial derivatives of $f$.

b. Suppose $f(x,y)=16$. Use the implicit function theorem to calculate $dy/dx$.

c. What is the value of $dy/dx$ if $x=1$, $y=2$?

d. Graph your results and use it to interpret the results in parts (b) and (c) of this problem.

**2.2**

Suppose a firm’s total revenues depend on the amount produced ($q$) according to the function

$$R=70q-q^{2}.$$

Total costs also depend on $q$:

$$C=q^{2}+30q+100.$$

a. What level of output should the firm produce to maximize profits ($R-C$)? What will profits be?

b. Show that the second-order conditions for a maximum are satisfied at the output level found in part (a).

c. Does the solution calculated here obey the “marginal revenue equals marginal cost” rule? Explain.

**2.3**

Suppose that $f(x,y)=xy$. Find the maximum value for $f$ if $x$ and $y$ are constrained to sum to 1. Solve this problem in two ways: by substitution and by using the Lagrange multiplier method.

**2.4**

The dual problem to the one described in Problem 2.3 is

$$\begin{aligned}\text{minimize}\quad &x+y\\ \text{subject to}\quad &xy=0.25.\end{aligned}$$

　　Solve this problem using the Lagrangian technique. Then compare the value you get for the Lagrange multiplier with the value you got in Problem 2.3. Explain the relationship between the two solutions.

**2.5**

The height of a ball that is thrown straight up with a certain force is a function of the time ($t$) from which it is released given by $f(t)=-0.5gt^{2}+40t$ (where $g$ is a constant determined by gravity).

a. How does the value of $t$ at which the height of the ball is at a maximum depend on the parameter $g$?

b. Use your answer to part (a) to describe how maximum height changes as the parameter $g$ changes.

c. Use the envelope theorem to answer part (b) directly.

d. On the Earth $g=32$, but this value varies somewhat around the globe. If two locations had gravitational constants that differed by 0.1, what would be the difference in the maximum height of a ball tossed in the two places?

**2.6**

A simple way to model the construction of an oil tanker is to start with a large rectangular sheet of steel that is $x$ feet wide and $3x$ feet long. Now cut a smaller square that is $t$ feet on

a side out of each corner of the larger sheet and fold up and weld the sides of the steel sheet to make a traylike structure with no top.

a. Show that the volume of oil that can be held by this tray is given by

$$V=t(x-2t)(3x-2t)=3tx^{2}-8t^{2}x+4t^{3}.$$

b. How should $t$ be chosen to maximize $V$ for any given value of $x$?

c. Is there a value of $x$ that maximizes the volume of oil that can be carried?

d. Suppose that a shipbuilder is constrained to use only 1,000,000 square feet of steel sheet to construct an oil tanker. This constraint can be represented by the equation $3x^{2}-4t^{2}=1{,}000{,}000$ (because the builder can return the cut-out squares for credit). How does the solution to this constrained maximum problem compare with the solutions described in parts (b) and (c)?

**2.7**

Consider the following constrained maximization problem:

$$\begin{aligned}\text{maximize}\quad &y=x_{1}+5\ln x_{2}\\ \text{subject to}\quad &k-x_{1}-x_{2}=0,\end{aligned}$$

where $k$ is a constant that can be assigned any specific value.

a. Show that if $k=10$, this problem can be solved as one involving only equality constraints.

b. Show that solving this problem for $k=4$ requires that $x_{1}=-1$.

c. If the $x$’s in this problem must be non-negative, what is the optimal solution when $k=4$? (This problem may be solved either intuitively or using the methods outlined in the chapter.)

d. What is the solution for this problem when $k=20$? What do you conclude by comparing this solution with the solution for part (a)?

*Note:* This problem involves what is called a *quasi-linear function*. Such functions provide important examples of some types of behavior in consumer theory—as we shall see.

**2.8**

Suppose that a firm has a marginal cost function given by $MC(q)=q+1$.

a. What is this firm’s total cost function? Explain why total costs are known only up to a constant of integration, which represents fixed costs.

b. As you may know from an earlier economics course, if a firm takes price ($p$) as given in its decisions, then it will produce that output for which $p=MC(q)$. If the firm follows this profit-maximizing rule, how much will it produce when $p=15$? Assuming that the firm is just breaking even at this price, what are fixed costs?

c. How much will profits for this firm increase if price increases to 20?

d. Show that, if we continue to assume profit maximization, then this firm’s profits can be expressed solely as a function of the price it receives for its output.

e. Show that the increase in profits from $p=15$ to $p=20$ can be calculated in two ways: (i) directly from the equation derived in part (d) and (ii) by integrating the inverse marginal cost function [$MC^{-1}(p)=p-1$] from $p=15$ to $p=20$. Explain this result intuitively using the envelope theorem.

## ANALYTICAL PROBLEMS

**2.9　Concave and quasi-concave functions**

Show that if $f(x_{1},x_{2})$ is a concave function, then it is also a quasi-concave function. Do this by comparing Equation 2.100 (defining quasi-concavity) with Equation 2.84 (defining concavity). Can you give an intuitive reason for this result? Is the converse of the statement true? Are quasi-concave functions necessarily concave? If not, give a counterexample.

**2.10　The Cobb–Douglas function**

One of the most important functions we will encounter in this book is the Cobb–Douglas function:

$$y=(x_{1})^{\alpha}(x_{2})^{\beta},$$

where α and β are positive constants that are each less than 1.

a. Show that this function is quasi-concave using a “brute force” method by applying Equation 2.100.

b. Show that the Cobb–Douglas function is quasi-concave by showing that any contour line of the form $y=c$ (where $c$ is any positive constant) is convex and therefore that the set of points for which $y>c$ is a convex set.

c. Show that if $\alpha+\beta>1$, then the Cobb–Douglas function is not concave (thereby illustrating again that not all quasi-concave functions are concave).

*Note:* The Cobb–Douglas function is discussed further in the Extensions to this chapter.

**2.11　The power function**

Another function we will encounter often in this book is the *power function*:

$$y=x^{\delta},$$

where $0\leq\delta\leq1$ (at times we will also examine this function for cases where δ can be negative, too, in which case we will use the form $y=x^{\delta}/\delta$ to ensure that the derivatives have the proper sign).

a. Show that this function is concave (and therefore also, by the result of Problem 2.9, quasi-concave). Notice that the $\delta=1$ is a special case and that the function is “strictly” concave only for $\delta<1$.

b. Show that the multivariate form of the power function

$$y=f(x_{1},x_{2})=(x_{1})^{\delta}+(x_{2})^{\delta}$$

is also concave (and quasi-concave). Explain why, in this case, the fact that $f_{12}=f_{21}=0$ makes the determination of concavity especially simple.

c. One way to incorporate “scale” effects into the function described in part (b) is to use the monotonic transformation

$$g(x_{1},x_{2})=y^{\gamma}=[(x_{1})^{\delta}+(x_{2})^{\delta}]^{\gamma},$$

where γ is a positive constant. Does this transformation preserve the concavity of the function? Is $g$ quasi-concave?

**2.12　Proof of the envelope theorem in constrained optimization problems**

Because we use the envelope theorem in constrained optimization problems often in the text, proving this theorem in a simple case may help develop some intuition. Thus, suppose we wish to maximize a function of two variables and that the value of this function also depends on a parameter, $a$: $f(x_{1},x_{2},a)$. This maximization problem is subject to a constraint that can be written as: $g(x_{1},x_{2},a)=0$.

a. Write out the Lagrangian expression and the first-order conditions for this problem.

b. Sum the two first-order conditions involving the $x$’s.

c. Now differentiate the above sum with respect to $a$—this shows how the $x$’s must change as $a$ changes while requiring that the first-order conditions continue to hold.

d. As we showed in the chapter, both the objective function and the constraint in this problem can be stated as functions of $a$: $f(x_{1}(a),x_{2}(a),a)$, $g(x_{1}(a),x_{2}(a),a)=0$. Differentiate the first of these with respect to $a$. This shows how the value of the objective changes as $a$ changes while keeping the $x$’s at their optimal values. You should have terms that involve the $x$’s and a single term in $\partial f/\partial a$.

e. Now differentiate the constraint as formulated in part (d) with respect to $a$. You should have terms in the $x$’s and a single term in $\partial g/\partial a$.

f. Multiply the results from part (e) by λ (the Lagrange multiplier), and use this together with the first-order conditions from part (c) to substitute into the derivative from part (d). You should be able to show that

$$\frac{df(x_{1}(a),x_{2}(a),a)}{da}=\frac{\partial f}{\partial a}+\lambda\frac{\partial g}{\partial a},$$

which is just the partial derivative of the Lagrangian expression when all the $x$’s are at their optimal values. This proves the envelope theorem. Explain intuitively how the various parts of this proof impose the condition that the $x$’s are constantly being adjusted to be at their optimal values.

g. Return to Example 2.8 and explain how the envelope theorem can be applied to changes in the fence perimeter $P$—that is, how do changes in $P$ affect the size of the area that can be fenced? Show that, in this case, the envelope theorem illustrates how the Lagrange multiplier puts a value on the constraint.

**2.13　Taylor approximations**

Taylor’s theorem shows that any function can be approximated in the vicinity of any convenient point by a series of terms involving the function and its derivatives. Here we look at some applications of the theorem for functions of one and two variables.

a. Any continuous and differentiable function of a single variable, $f(x)$, can be approximated near the point $a$ by the formula

$$\begin{aligned}f(x)=f(a)+f'(a)(x-a)&+0.5f''(a)(x-a)^{2}\\&+\text{terms in }f''',f''''',\dots.\end{aligned}$$

　　Using only the first three of these terms results in a *quadratic* Taylor approximation. Use this approximation together with the definition of concavity to show that any concave function must lie on or below the tangent to the function at point $a$.

b. The quadratic Taylor approximation for any function of two variables, $f(x,y)$, near the point $(a,b)$ is given by

$$\begin{aligned}f(x,y)=f(a,b)&+f_{1}(a,b)(x-a)+f_{2}(a,b)(y-b)\\&+0.5[f_{11}(a,b)(x-a)^{2}\\&+2f_{12}(a,b)(x-a)(y-b)+f_{22}(y-b)^{2}].\end{aligned}$$

　　Use this approximation to show that any concave function (as defined by Equation 2.84) must lie on or below its tangent plane at $(a,b)$.

**2.14　More on expected value**

Because the expected value concept plays an important role in many economic theories, it may be useful to summarize a few more properties of this statistical measure. Throughout this problem, $x$ is assumed to be a continuous random variable with PDF $f(x)$.

a. (Jensen’s inequality) Suppose that $g(x)$ is a concave function. Show that $E[g(x)]\leq g[E(x)]$. *Hint:* Construct the tangent to $g(x)$ at the point $E(x)$. This tangent will have the form $c+dx\geq g(x)$ for all values of $x$ and $c+dE(x)=g[E(x)]$, where $c$ and $d$ are constants.

b. Use the procedure from part (a) to show that if $g(x)$ is a convex function, then $E[g(x)]\geq g[E(x)]$.

c. Suppose $x$ takes on only non-negative values—that is, $0\leq x\leq\infty$. Use integration by parts to show that

$$E(x)=\int\limits_{0}^{\infty}[1-F(x)]dx,$$

where $F(x)$ is the cumulative distribution function for $x$ [i.e., $F(x)=\int_{0}^{x}f(t)dt$].

d. (Markov’s inequality) Show that if $x$ takes on only positive values, then the following inequality holds:

$$P(x\geq t)\leq\frac{E(x)}{t}.$$

　　*Hint:* $E(x)=\int_{0}^{\infty}xf(x)dx=\int_{0}^{t}xf(x)dx+\int_{t}^{\infty}xf(x)dx$.

e. Consider the PDF $f(x)=2x^{-3}$ for $x\geq1$.

**1.** Show that this is a proper PDF.

**2.** Calculate $F(x)$ for this PDF.

**3.** Use the results of part (c) to calculate $E(x)$ for this PDF.

**4.** Show that Markov’s inequality holds for this function.

f. The concept of conditional expected value is useful in some economic problems. We denote the expected value of $x$ conditional on the occurrence of some event, $A$, as $E(x|A)$. To compute this value we need to know the PDF for $x$ given that $A$ has occurred [denoted by $f(x|A)$]. With this notation, $E(x|A)=\int_{-\infty}^{+\infty}xf(x|A)dx$. Perhaps the easiest way to understand these relationships is with an example. Let

$$f(x)=\frac{x^{2}}{3}\quad\text{for}\quad-1\leq x\leq2.$$

**1.** Show that this is a proper PDF.

**2.** Calculate $E(x)$.

**3.** Calculate the probability that $-1\leq x\leq0$.

**4.** Consider the event $0\leq x\leq2$, and call this event $A$. What is $f(x|A)$?

**5.** Calculate $E(x|A)$.

**6.** Explain your results intuitively.

**2.15　More on variances**

The definition of the variance of a random variable can be used to show a number of additional results.

a. Show that $\text{Var}(x)=E(x^{2})-[E(x)]^{2}$.

b. Use Markov’s inequality (Problem 2.14d) to show that if $x$ can take on only non-negative values,

$$P[(x-\mu_{x})\geq k]\leq\frac{\sigma_{x}^{2}}{k^{2}}.$$

　　This result shows that there are limits on how often a random variable can be far from its expected value. If $k=h\sigma$ this result also says that

$$P[(x-\mu_{x})\geq h\sigma]\leq\frac{1}{h^{2}}.$$

　　Therefore, for example, the probability that a random variable can be more than 2 standard deviations from its expected value is always less than 0.25. The theoretical result is called *Chebyshev’s inequality*.

c. Equation 2.182 showed that if 2 (or more) random variables are independent, the variance of their sum is equal to the sum of their variances. Use this result to show that the sum of $n$ independent random variables, each of which has expected value $m$ and variance $\sigma^{2}$, has expected value $n\mu$ and variance $n\sigma^{2}$. Show also that the average of these $n$ random variables (which is also a random variable) will have expected value $m$ and variance $\sigma^{2}/n$. This is sometimes called the *law of large numbers*—that is, the variance of an average shrinks down as more independent variables are included.

d. Use the result from part (c) to show that if $x_{1}$ and $x_{2}$ are independent random variables each with the same expected value and variance, the variance of a weighted average of the two, $X=kx_{1}+(1-k)x_{2}$, $0\leq k\leq1$, is minimized when $k=0.5$. How much is the variance of this sum reduced by setting $k$ properly relative to other possible values of $k$?

e. How would the result from part (d) change if the two variables had unequal variances?

**2.16　More on covariances**

Here are a few useful relationships related to the covariance of two random variables, $x_{1}$ and $x_{2}$.

a. Show that $\text{Cov}(x_{1},x_{2})=E(x_{1}x_{2})-E(x_{1})E(x_{2})$. An important implication of this is that if $\text{Cov}(x_{1},x_{2})=0$, $E(x_{1}x_{2})=E(x_{1})E(x_{2})$. That is, the expected value of a product of two random variables is the product of these variables’ expected values.

b. Show that $\text{Var}(ax_{1}+bx_{2})=a^{2}\text{Var}(x_{1})+b^{2}\text{Var}(x_{2})+2ab\text{Cov}(x_{1},x_{2})$.

c. In Problem 2.15d we looked at the variance of $X=kx_{1}+(1-k)x_{2}$ $0\leq k\leq1$. Is the conclusion that this variance is minimized for $k=0.5$ changed by considering cases where $\text{Cov}(x_{1},x_{2})\neq0$?

d. The *correlation coefficient* between two random variables is defined as

$$\text{Corr}(x_{1},x_{2})=\frac{\text{Cov}(x_{1},x_{2})}{\sqrt{\text{Var}(x_{1})\text{Var}(x_{2})}}.$$

　　Explain why $-1\leq\text{Corr}(x_{1},x_{2})\leq1$ and provide some intuition for this result.

e. Suppose that the random variable $y$ is related to the random variable $x$ by the linear equation $y=\alpha+\beta x$. Show that

$$\beta=\frac{\text{Cov}(y,x)}{\text{Var}(x)}.$$

　　Here β is sometimes called the (theoretical) *regression coefficient of y on x*. With actual data, the sample analog of this expression is the ordinary least squares (OLS) regression coefficient.

## SUGGESTIONS FOR FURTHER READING

Dadkhan, Kamran. *Foundations of Mathematical and Computational Economics.* Mason, OH: Thomson/SouthWestern, 2007.

　　*This is a good introduction to many calculus techniques. The book shows how many mathematical questions can be approached using popular software programs such as Matlab or Excel.*

Dixit, A. K. *Optimization in Economic Theory*, 2nd ed. New York: Oxford University Press, 1990.

　　*A complete and modern treatment of optimization techniques. Uses relatively advanced analytical methods.*

Hoy, Michael, John Livernois, Chris McKenna, Ray Rees, and Thanasis Stengos. *Mathematics for Economists*, 2nd ed. Cambridge, MA: MIT Press, 2001.

　　*A complete introduction to most of the mathematics covered in microeconomics courses. The strength of the book is its presentation of many worked-out examples, most of which are based on microeconomic theory.*

Luenberger, David G. *Microeconomic Theory.* New York: McGraw Hill, Inc., 1995.

　　*This is an advanced text with a variety of novel microeconomic concepts. The book also has five brief but useful mathematical appendices.*

Mas-Colell, Andreu, Michael D. Whinston, and Jerry R. Green. *Microeconomic Theory.* New York: Oxford University Press, 1995.

　　*Encyclopedic treatment of mathematical microeconomics. Extensive mathematical appendices cover relatively high-level topics in analysis.*

Samuelson, Paul A. *Foundations of Economic Analysis.* Cambridge, MA: Harvard University Press, 1947. Mathematical Appendix A.

　　*A basic reference. Mathematical Appendix A provides an advanced treatment of necessary and sufficient conditions for a maximum.*

Silberberg, E., and W. Suen. *The Structure of Economics: A Mathematical Analysis*, 3rd ed. Boston: Irwin/McGraw-Hill, 2001.

　　*A mathematical microeconomics text that stresses the observable predictions of economic theory. The text makes extensive use of the envelope theorem.*

Simon, Carl P., and Lawrence Blume. *Mathematics for Economists.* New York: W. W. Norton, 1994.

　　*A useful text covering most areas of mathematics relevant to economists. Treatment is at a relatively high level. Two topics discussed better here than elsewhere are differential equations and basic point-set topology.*

Sydsaeter, K., A. Strom, and P. Berck. *Economists’ Mathematical Manual*, 4th ed. Berlin, Germany: Springer-Verlag, 2005.

　　*An indispensable tool for mathematical review. Contains 35 chapters covering most of the mathematical tools that economists use. Discussions are brief, so this is not the place to encounter new concepts for the first time.*

Taylor, Angus E., and W. Robert Mann. *Advanced Calculus*, 3rd ed. New York: John Wiley, 1983, pp. 183–95.

　　*A comprehensive calculus text with a good discussion of the Lagrangian technique.*

Thomas, George B., and Ross L. Finney. *Calculus and Analytic Geometry*, 8th ed. Reading, MA: Addison-Wesley, 1992.

　　*Basic calculus text with excellent coverage of differentiation techniques.*

## EXTENSIONS: SECOND-ORDER CONDITIONS AND MATRIX ALGEBRA

### Matrix algebra background

Many mathematical results can be written in compact ways by using matrix algebra. In this Extension, we look briefly at that notation. We return to this notation at a few other places in later chapters.

The extensions presented here assume some general familiarity with matrix algebra. A succinct reminder of these principles might include:

**1.** An $n\times k$ matrix, $\mathbf{A}$, is a rectangular array of terms of the form

$$\mathbf{A}=[a_{ij}]=\begin{bmatrix}a_{11}&a_{12}&\cdots&a_{1k}\\a_{21}&a_{22}&\cdots&a_{2k}\\\vdots&\vdots&&\vdots\\a_{n1}&a_{n2}&\cdots&a_{nk}\end{bmatrix}.$$

Here $i=1,n$; $j=1,k$. Matrices can be added, subtracted, or multiplied providing their dimensions are conformable.

**2.** If $n=k$, then $\mathbf{A}$ is a square matrix. A square matrix is symmetric if $a_{ij}=a_{ji}$. The *identity matrix*, $\mathbf{I_{n}}$, is an $n\times n$ square matrix where $a_{ij}=1$ if $i=j$ and $a_{ij}=0$ if $i\neq j$.

**3.** The *determinant* of a square matrix (denoted by $|\mathbf{A}|$) is a scalar (i.e., a single term) found by suitably multiplying together all the terms in the matrix. If $\mathbf{A}$ is $2\times2$,

$$|\mathbf{A}|=a_{11}a_{22}-a_{21}a_{12}.$$

Example: $\mathbf{A}=\begin{bmatrix}1&3\\5&2\end{bmatrix}$ then

$$|\mathbf{A}|=2-15=-13.$$

**4.** The *inverse* of an $n\times n$ square matrix, $\mathbf{A}$, is another $n\times n$ matrix, $\mathbf{A^{-1}}$, such that

$$\mathbf{A}\cdot\mathbf{A^{-1}}=\mathbf{I_{n}}.$$

Not every square matrix has an inverse. A necessary and sufficient condition for the existence of $\mathbf{A^{-1}}$ is that $|\mathbf{A}|\neq0$.

**5.** The *leading principal minors* of an $n\times n$ square matrix $\mathbf{A}$ are the series of determinants of the first $p$ rows and columns of $\mathbf{A}$, where $p=1,n$. If $\mathbf{A}$ is $2\times2$, then the first leading principal minor is $a_{11}$ and the second is $a_{11}a_{22}-a_{21}a_{12}$.

**6.** An $n\times n$ square matrix, $\mathbf{A}$, is *positive definite* if all its leading principal minors are positive. The matrix is *negative definite* if its principal minors alternate in sign starting with a minus.[25]

> **[Note 25]**　If some of the determinants in this definition are 0 then the matrix is said to be positive semidefinite or negative semidefinite.

**7.** A particularly useful symmetric matrix is the *Hessian matrix* formed by all the second-order partial derivatives of a function. If $f$ is a continuous and twice differentiable function of $n$ variables, then its Hessian is given by

$$\mathbf{H}(f)=\begin{bmatrix}f_{11}&f_{12}&\cdots&f_{1n}\\f_{21}&f_{22}&\cdots&f_{2n}\\\vdots&\vdots&&\vdots\\f_{n1}&f_{n2}&\cdots&f_{nn}\end{bmatrix}.$$

### E2.1 Concave and convex functions

A *concave function* is one that is always below (or on) any tangent to it. Alternatively, a *convex function* is always above (or on) any tangent. The concavity or convexity of any function is determined by its second derivative(s). For a function of a single variable, $f(x)$, the requirement is straightforward. Using the Taylor approximation at any point $(x_{0})$

$$f(x_{0}+dx)=f(x_{0})+f'(x_{0})dx+f''(x_{0})\frac{dx^{2}}{2}$$

$$+\text{higher-order terms}.$$

Assuming that the higher-order terms are 0, we have

$$f(x_{0}+dx)\leq f(x_{0})+f'(x_{0})dx$$

if $f''(x_{0})\leq0$ and

$$f(x_{0}+dx)\geq f(x_{0})+f'(x_{0})dx$$

if $f''(x_{0})\geq0$. Because the expressions on the right of these inequalities are in fact the equation of the tangent to the function at $x_{0}$, it is clear that the function is (locally) concave if $f''(x_{0})\leq0$ and (locally) convex if $f''(x_{0})\geq0$.

Extending this intuitive idea to many dimensions is cumbersome in terms of functional notation but relatively simple when matrix algebra is used. Concavity requires that the Hessian matrix be negative definite, whereas convexity requires that this matrix be positive definite. As in the single variable case, these

conditions amount to requiring that the function move consistently away from any tangent to it no matter what direction is taken.[26]

> **[Note 26]**　A proof using the multivariable version of Taylor’s approximation is provided in Simon and Blume (1994), chapter 21.

　　If $f(x_{1},x_{2})$ is a function of two variables, the Hessian is given by

$$\mathbf{H}=\begin{bmatrix}f_{11}&f_{12}\\f_{21}&f_{22}\end{bmatrix}.$$

This is negative definite if

$$f_{11}<0\quad\text{and}\quad f_{11}f_{12}-f_{21}f_{12}>0,$$

which is precisely the condition described in Equation 2.84. Generalizations to functions of three or more variables follow the same matrix pattern.

**Example 1**

For the health status function in Example 2.6 the Hessian is given by

$$\mathbf{H}=\begin{bmatrix}-2&0\\0&-2\end{bmatrix},$$

and the first and second leading principal minors are

$$\mathbf{H_{1}}=-2<0\text{ and}$$

$$\mathbf{H_{2}}=(-2)(-2)-0=4>0.$$

Hence the function is concave.

**Example 2**

The Cobb–Douglas function $x^{a}y^{b}$ where $a,b\in(0,1)$ is used to illustrate utility functions and production functions in many places in this text. The first- and second-order derivatives of the function are

$$\begin{aligned}f_{x}&=ax^{a-1}y^{b},\\ f_{y}&=bx^{a}y^{b-1},\\ f_{xx}&=a(a-1)x^{a-2}y^{b},\\ f_{yy}&=b(b-1)x^{a}y^{b-2}.\end{aligned}$$

Hence the Hessian for this function is

$$\mathbf{H}=\begin{bmatrix}a(a-1)x^{a-2}y^{b}&abx^{a-1}y^{b-1}\\abx^{a-1}y^{b-1}&b(b-1)x^{a}y^{b-2}\end{bmatrix}.$$

The first leading principal minor of this Hessian is

$$\mathbf{H_{1}}=a(a-1)x^{a-2}y^{b}<0,$$

and so the function will be concave, providing

$$\begin{aligned}\mathbf{H_{2}}&=a(a-1)(b)(b-1)x^{2a-2}y^{2b-2}-a^{2}b^{2}x^{2a-2}y^{2b-2}\\&=ab(1-a-b)x^{2a-2}y^{2b-2}>0.\end{aligned}$$

This condition clearly holds if $a+b<1$. That is, in production function terminology, the function must exhibit diminishing returns to scale to be concave. Geometrically, the function must turn downward as both inputs are increased together.

### E2.2 Maximization

As we saw in Chapter 2, the first-order conditions for an unconstrained maximum of a function of many variables require finding a point at which the partial derivatives are zero. If the function is concave, it will be below its tangent plane at this point; therefore, the point will be a true maximum.[27] Because the health status function is concave, for example, the first-order conditions for a maximum are also sufficient.

> **[Note 27]**　This will be a “local” maximum if the function is concave only in a region, or “global” if the function is concave everywhere.

### E2.3 Constrained maxima

When the $x$’s in a maximization or minimization problem are subject to constraints, these constraints have to be taken into account in stating second-order conditions. Again, matrix algebra provides a compact (if not intuitive) way of denoting these conditions. The notation involves adding rows and columns of the Hessian matrix for the unconstrained problem and then checking the properties of this augmented matrix.

　　Specifically, we wish to maximize

$$f(x_{1},\dots,x_{n})$$

subject to the constraint[28]

$$g(x_{1},\dots,x_{n})=0.$$

> **[Note 28]**　Here we look only at the case of a single constraint. Generalization to many constraints is conceptually straightforward but notationally complex. For a concise statement *see* Sydsaeter, Strom, and Berck (2005), p. 103.

We saw in Chapter 2 that the first-order conditions for a maximum are of the form

$$f_{i}+\lambda g_{i}=0,$$

where λ is the Lagrange multiplier for this problem. Second-order conditions for a maximum are based on the augmented (“bordered”) Hessian[29]

$$\mathbf{H_{b}}=\begin{bmatrix}0&g_{1}&g_{2}&\cdots&g_{n}\\g_{1}&f_{11}&f_{12}&&f_{1n}\\g_{2}&f_{21}&f_{22}&&f_{2n}\\\vdots&&&&\vdots\\g_{n}&f_{n1}&f_{n2}&\cdots&f_{nn}\end{bmatrix}.$$

> **[Note 29]**　Notice that, if $g_{ij}=0$ for all $i$ and $j$, then $\mathbf{H_{b}}$ can be regarded as the simple Hessian associated with the Lagrangian expression given in Equation 2.46, which is a function of the $n+1$ variables $\lambda,x_{1},\dots,x_{n}$.

For a maximum, $(-1)\mathbf{H_{b}}$ must be negative definite—that is, the leading principal minors of $\mathbf{H_{b}}$ must follow the pattern $-+-+-\dots$ and so forth, starting with the second such minor.[30]

> **[Note 30]**　Notice that the first leading principal minor of $\mathbf{H_{b}}$ is 0.

　　The second-order conditions for minimum require that $(-1)\mathbf{H_{b}}$ be positive definite—that is, all the leading principal minors of $\mathbf{H_{b}}$ (except the first) should be negative.

**Example**

In the optimal fence problem (Example 2.8), the bordered Hessian is

$$\mathbf{H_{b}}=\begin{bmatrix}0&-2&-2\\-2&0&1\\-2&1&0\end{bmatrix}$$

and

$$\begin{aligned}\mathbf{H_{b2}}&=-4,\\ \mathbf{H_{b3}}&=8,\end{aligned}$$

thus again the leading principal minors have the sign pattern required for a maximum.

### E2.4 Quasi-concavity

If the constraint $g$ is linear, then the second-order conditions explored in Extension 2.3 can be related solely to the shape of the function to be optimized, $f$. In this case the constraint can be written as

$$g(x_{1},\dots,x_{n})=c-b_{1}x_{1}-b_{2}x_{2}-\dots-b_{n}x_{n}=0,$$

and the first-order conditions for a maximum are

$$f_{i}=\lambda b_{i},\quad i=1,\dots,n.$$

Using the conditions, it is clear that the bordered Hessian $\mathbf{H_{b}}$ and the matrix

$$\mathbf{H'}=\begin{bmatrix}0&f_{1}&f_{2}&\cdots&f_{n}\\f_{1}&f_{11}&f_{12}&&f_{1n}\\f_{2}&f_{21}&f_{22}&&f_{2n}\\\vdots&&&&\vdots\\f_{n}&f_{n1}&f_{n2}&\cdots&f_{nn}\end{bmatrix}$$

have the same leading principal minors except for a (positive) constant of proportionality.[31] The conditions for a maximum of $f$ subject to a linear constraint will be satisfied provided $\mathbf{H'}$ follows the same sign conventions as $\mathbf{H_{b}}$—that is, $(-1)\mathbf{H'}$ must be negative definite. A function $f$ for which $\mathbf{H'}$ does follow this pattern is called *quasi-concave*. As we shall see, $f$ has the property that the set of points $x$ for which $f(x)\geq c$ (where

> **[Note 31]**　This can be shown by noting that multiplying a row (or a column) of a matrix by a constant multiplies the determinant by that constant.

$c$ is any constant) is convex. For such a function, the necessary conditions for a maximum are also sufficient.

**Example**

For the fences problem, $f(x,y)=xy$ and $\mathbf{H'}$ is given by

$$\mathbf{H'}=\begin{bmatrix}0&y&x\\y&0&1\\x&1&0\end{bmatrix}.$$

Thus,

$$\begin{aligned}\mathbf{H'_{2}}&=-y^{2}<0,\\ \mathbf{H'_{3}}&=2xy>0,\end{aligned}$$

and the function is quasi-concave.[32]

> **[Note 32]**　Because $f(x,y)=xy$ is a form of a Cobb–Douglas function that is not concave, this shows that not every quasi-concave function is concave. Notice that a monotonic function of $f$ (such as $f^{1/3}$) could be concave, however.

**Example**

More generally, if $f$ is a function of only two variables, then quasi-concavity requires that

$$\begin{aligned}\mathbf{H'_{2}}&=-(f_{1})^{2}<0\text{ and}\\ \mathbf{H'_{3}}&=-f_{11}f_{2}^{2}-f_{22}f_{1}^{2}+2f_{1}f_{2}f_{12}>0,\end{aligned}$$

which is precisely the condition stated in Equation 2.100. Hence we have a fairly simple way of determining quasi-concavity.

### E2.5 Comparative Statics with two Endogenous Variables

Often economists are concerned with models that have multiple endogenous variables. For example, simple supply and demand models typically have two endogenous variables, price and quantity, together with exogenous variables that may shift either the demand or supply curves. Often matrix algebra provides a useful tool for devising comparative static results from such models.

　　Consider a situation with two endogenous variables ($x_{1}$ and $x_{2}$) and a single exogenous parameter, $a$. It takes two equations to determine the equilibrium values of these two endogenous variables, and the values taken by these variables will depend on the exogenous parameter $a$. Write these two equations in implicit form as:

$$\begin{aligned}f^{1}[x_{1}(a),x_{2}(a),a]&=0\\ f^{2}[x_{1}(a),x_{2}(a),a]&=0\end{aligned}$$

　　The first of these might represent a demand curve and the second a supply curve. The above equations indicate that solving these equations will allow us to state the equilibrium

values of each of the endogenous variables as functions of the parameter $a$. Differentiation of these equilibrium equations with respect to $a$ yields:

$$\begin{aligned}f_{1}^{1}\frac{dx_{1}^{*}}{da}+f_{2}^{1}\frac{dx_{2}^{*}}{da}+f_{a}^{1}&=0\\ f_{1}^{2}\frac{dx_{1}^{*}}{da}+f_{2}^{2}\frac{dx_{2}^{*}}{da}+f_{a}^{2}&=0\end{aligned}$$

We wish to solve these simultaneous equations for the comparative static values of the derivatives that show how the equilibrium values change when $a$ changes. If we move the partial derivatives in $a$ to the right-hand side of the equations, we can write them in matrix notation as:

$$\begin{bmatrix}f_{1}^{1}&f_{2}^{1}\\f_{1}^{2}&f_{2}^{2}\end{bmatrix}\cdot\begin{bmatrix}\dfrac{dx_{1}^{*}}{da}\\\dfrac{dx_{2}^{*}}{da}\end{bmatrix}=\begin{bmatrix}-f_{a}^{1}\\-f_{a}^{2}\end{bmatrix}$$

and this can be solved as:

$$\begin{bmatrix}\dfrac{dx_{1}^{*}}{da}\\\dfrac{dx_{2}^{*}}{da}\end{bmatrix}=\begin{bmatrix}f_{1}^{1}&f_{2}^{1}\\f_{1}^{2}&f_{2}^{2}\end{bmatrix}^{-1}\cdot\begin{bmatrix}-f_{a}^{1}\\-f_{a}^{2}\end{bmatrix}$$

This is the two variable analogue of the single endogenous variable comparative statics problem illustrated in Equation 2.26. Extensions to more endogenous variables follow a similar process and can be readily solved using matrix algebra.

**Cramer’s Rule**

Although the matrix formulation of this approach is the most general, sometimes comparative statics problems are solved using Cramer’s rule—a clever shortcut that does not require matrix inversion and is often more illuminating. Specifically, Cramer’s rule shows that each of the comparative static derivatives can be solved as the ratio of two determinants (*see* Sydsaeter, Strom, and Berck, 2005, p. 144):

$$\frac{dx_{1}^{*}}{da}=\frac{\begin{vmatrix}-f_{a}^{1}&f_{2}^{1}\\-f_{a}^{2}&f_{2}^{2}\end{vmatrix}}{\begin{vmatrix}f_{1}^{1}&f_{2}^{1}\\f_{1}^{2}&f_{2}^{2}\end{vmatrix}}\qquad\frac{dx_{2}^{*}}{da}=\frac{\begin{vmatrix}f_{1}^{1}&-f_{a}^{1}\\f_{1}^{2}&-f_{a}^{2}\end{vmatrix}}{\begin{vmatrix}f_{1}^{1}&f_{2}^{1}\\f_{1}^{2}&f_{2}^{2}\end{vmatrix}}$$

All of the derivatives in these equations should be calculated at the equilibrium values of the variables. When the underlying equations are linear, this computation is especially easy, as the next supply and demand example shows.

**Example**

Suppose that the demand and supply functions for a product are given by:

$$\begin{aligned}q&=cp+a\quad\text{or}\quad q-cp-a=0\qquad(\text{demand},c<0)\\ q&=dp\quad\text{or}\quad q-dp=0\qquad(\text{supply},d>0).\end{aligned}$$

Note that in this example only the demand curve is shifted by the parameter $a$. Nevertheless, a change in $a$ affects the equilibrium values of both of the endogenous variables, $q$ and $p$. Now we can use the results of the previous section to derive:

$$\frac{dq^{*}}{da}=\frac{\begin{vmatrix}1&-c\\0&-d\end{vmatrix}}{\begin{vmatrix}1&-c\\1&-d\end{vmatrix}}=\frac{-d}{c-d}=\frac{d}{d-c}>0$$

$$\frac{dp^{*}}{da}=\frac{\begin{vmatrix}1&1\\1&0\end{vmatrix}}{\begin{vmatrix}1&-c\\1&-d\end{vmatrix}}=\frac{-1}{c-d}=\frac{1}{d-c}>0.$$

As is usually the case, a shift outward in the demand curve increases both quantity and price. Of course, this could have been shown more easily by direct substitution, but the use of Cramer’s rule will often make comparative statics problems easier to solve when the functions are messier. Because the denominators to both derivatives are the same in Cramer’s rule, often we need only to compute the numerators in order to discover whether the derivatives of the endogenous variables differ in sign.

**References**

Simon, C. P., and L. Blume. *Mathematics for Economists.* New York: W. W. Norton, 1994.

Sydsaeter, R., A. Strom, and P. Berck. *Economists’ Mathematical Manual*, 4th ed. Berlin, Germany: Springer-Verlag, 2005.
