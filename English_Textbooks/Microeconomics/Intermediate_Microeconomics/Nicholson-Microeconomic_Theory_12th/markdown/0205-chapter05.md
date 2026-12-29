---
title: "Chapter 5: Income and Substitution Effects"
book: "Nicholson & Snyder, Microeconomic Theory: Basic Principles and Extensions, 12th Edition"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\中级微观经济学\\英文教材\\(Walter_Nicholson;_Christopher_M._Snyder)_Microeconomic_Theory_Basic_Principles_and_Extensions_12th_Edition.pdf"
pdf_pages: "165-206"
printed_pages: "141-182"
transcribed: "2026-12-25"
---

# Chapter 5　Income and Substitution Effects

In this chapter we will use the utility-maximization model to study how the quantity of a good that an individual chooses is affected by a change in that good’s price. This examination allows us to construct the individual’s demand curve for the good. In the process we will provide a number of insights into the nature of this price response and into the kinds of assumptions that lie behind most analyses of demand.

## 5.1 DEMAND FUNCTIONS

As we pointed out in Chapter 4, in principle it will usually be possible to solve the necessary conditions of a utility maximum for the optimal levels of $x_1, x_2, \ldots, x_n$ (and $\lambda$, the Lagrange multiplier) as functions of all prices and income. Mathematically, this can be expressed as $n$ demand functions[1] of the form

$$\begin{aligned} x_1^* &= x_1(p_1, p_2, \ldots, p_n, I), \\ x_2^* &= x_2(p_1, p_2, \ldots, p_n, I), \\ &\;\;\vdots \\ x_n^* &= x_n(p_1, p_2, \ldots, p_n, I). \end{aligned} \tag{5.1}$$

> **[Note 1]**　Sometimes the demand functions in Equation 5.1 are referred to as *Marshallian demand functions* (after Alfred Marshall) to differentiate them from the *Hicksian demand functions* (named for John Hicks) we will encounter later in this chapter. The difference between the two concepts derives from whether income or utility enters the functions. For simplicity, throughout this text the term *demand functions* or *demand curves* will refer to the Marshallian concept, whereas references to Hicksian (or “compensated”) demand functions and demand curves will be explicitly noted.

If there are only two goods, $x$ and $y$ (the case we will usually be concerned with), this notation can be simplified a bit as

$$\begin{aligned} x^* &= x(p_x, p_y, I), \\ y^* &= y(p_x, p_y, I). \end{aligned} \tag{5.2}$$

Once we know the form of these demand functions and the values of all prices and income, we can “predict” how much of each good this person will choose to buy. The notation stresses that prices and income are “exogenous” to this process; that is, these are parameters over which the individual has no control at this stage of the analysis. Changes in the parameters will, of course, shift the budget constraint and cause this person to make different choices. That question is the focus of this chapter and the next. Specifically, in this chapter we will be looking at the partial derivatives $\partial x/\partial I$ and $\partial x/\partial p_x$ for any arbitrary good $x$. Chapter 6 will carry the discussion further by looking at “cross-price” effects of the form $\partial x/\partial p_y$ for any arbitrary pair of goods $x$ and $y$.

### 5.1.1 Homogeneity

A first property of demand functions requires little mathematics. If we were to double all prices and income (indeed, if we were to multiply them all by any positive constant), then the optimal quantities demanded would remain unchanged. Doubling all prices and income changes only the units by which we count, not the “real” quantity of goods demanded. This result can be seen in a number of ways, although perhaps the easiest is through a graphic approach. Referring back to Figures 4.1 and 4.2, it is clear that doubling $p_x$, $p_y$, and $I$ does not affect the graph of the budget constraint. Hence $x^*$, $y^*$ will still be the combination that is chosen. In algebraic terms, $p_xx + p_yy = I$ is the same constraint as $2p_xx + 2p_yy = 2I$. Somewhat more technically, we can write this result as saying that, for any good $x_i$,

$$x_i^* = x_i(p_1, p_2, \ldots, p_n, I) = x_i(tp_1, tp_2, \ldots, tp_n, tI) \tag{5.3}$$

for any $t > 0$. Functions that obey the property illustrated in Equation 5.3 are said to be homogeneous of degree 0.[2] Hence we have shown that individual *demand functions are homogeneous of degree 0 in all prices and income*. Changing all prices and income in the same proportions will not affect the physical quantities of goods demanded. This result shows that (in theory) individuals’ demands will not be affected by a “pure” inflation during which all prices and incomes increase proportionally. They will continue to demand the same bundle of goods. Of course, if an inflation were not pure (i.e., if some prices increased more rapidly than others), this would not be the case.

> **[Note 2]**　More generally, as we saw in Chapters 2 and 4, a function $f(x_1, x_2, \ldots, x_n)$ is said to be homogeneous of degree $k$ if $f(tx_1, tx_2, \ldots, tx_n) = t^kf(x_1, x_2, \ldots, x_n)$ for any $t > 0$. The most common cases of homogeneous functions are $k = 0$ and $k = 1$. If $f$ is homogeneous of degree 0, then doubling all its arguments leaves $f$ unchanged in value. If $f$ is homogeneous of degree 1, then doubling all its arguments will double the value of $f$.

**Example 5.1　Homogeneity**

Homogeneity of demand is a direct result of the utility-maximization assumption. Demand functions derived from utility maximization will be homogeneous, and, conversely, demand functions that are not homogeneous cannot reflect utility maximization (unless prices enter directly into the utility function itself, as they might for goods with snob appeal). If, for example, an individual’s utility for food ($x$) and housing ($y$) is given by

$$\text{utility} = U(x, y) = x^{0.3}y^{0.7}, \tag{5.4}$$

then it is a simple matter (following the procedure used in Example 4.1) to derive the demand functions

$$\begin{aligned} x^* &= \frac{0.3I}{p_x}, \\ y^* &= \frac{0.7I}{p_y}. \end{aligned} \tag{5.5}$$

These functions obviously exhibit homogeneity because a doubling of all prices and income would leave $x^*$ and $y^*$ unaffected.

If the individual’s preferences for $x$ and $y$ were reflected instead by the CES function

$$U(x, y) = x^{0.5} + y^{0.5}, \tag{5.6}$$

then (as shown in Example 4.2) the demand functions are given by

$$\begin{aligned} x^* &= \left(\frac{1}{1 + p_x/p_y}\right) \cdot \frac{I}{p_x}, \\ y^* &= \left(\frac{1}{1 + p_y/p_x}\right) \cdot \frac{I}{p_y}. \end{aligned} \tag{5.7}$$

As before, both of these demand functions are homogeneous of degree 0; a doubling of $p_x$, $p_y$, and $I$ would leave $x^*$ and $y^*$ unaffected.

**QUERY:** Do the demand functions derived in this example ensure that total spending on $x$ and $y$ will exhaust the individual’s income for *any* combination of $p_x$, $p_y$, and $I$? Can you prove that this is the case?

## 5.2 CHANGES IN INCOME

As a person’s purchasing power increases, it is natural to expect that the quantity of each good purchased will also increase. This situation is illustrated in Figure 5.1. As expenditures increase from $I_1$ to $I_2$ to $I_3$, the quantity of $x$ demanded increases from $x_1$ to $x_2$ to $x_3$. Also, the quantity of $y$ increases from $y_1$ to $y_2$ to $y_3$. Notice that the budget lines $I_1$, $I_2$, and $I_3$

![Figure 5.1](../images/chapter5/fig5-1-effect-of-an-increase-in-income-on-the-quantities-of-x-and-y-chosen.png)

*Figure 5.1　Effect of an Increase in Income on the Quantities of x and y Chosen*

As income increases from $I_1$ to $I_2$ to $I_3$, the optimal (utility-maximizing) choices of $x$ and $y$ are shown by the successively higher points of tangency. Observe that the budget constraint shifts in a parallel way because its slope (given by $-p_x/p_y$) does not change.

are all parallel, reflecting that only income is changing, not the relative prices of $x$ and $y$. Because the ratio $p_x/p_y$ stays constant, the utility-maximizing conditions also require that the *MRS* stay constant as the individual moves to higher levels of satisfaction. Therefore, the *MRS* is the same at point $(x_3, y_3)$ as at $(x_1, y_1)$.

### 5.2.1 Normal and inferior goods

In Figure 5.1, both $x$ and $y$ increase as income increases—both $\partial x/\partial I$ and $\partial y/\partial I$ are positive. This might be considered the usual situation, and goods that have this property are called *normal goods* over the range of income change being observed.

For some goods, however, the quantity chosen may decrease as income increases in some ranges. Examples of such goods are rotgut whiskey, potatoes, and secondhand clothing. A good $z$ for which $\partial z/\partial I$ is negative is called an *inferior good*. This phenomenon is illustrated in Figure 5.2. In this diagram, the good $z$ is inferior because, for increases in income in the range shown, less of $z$ is chosen. Notice that indifference curves do not have to be “oddly” shaped to exhibit inferiority; the curves corresponding to goods $y$ and $z$ in Figure 5.2 continue to obey the assumption of a diminishing *MRS*. Good $z$ is inferior because of the way it relates to the other goods available (good $y$ here), not because of a peculiarity unique to it. Hence we have developed the following definitions.

![Figure 5.2](../images/chapter5/fig5-2-an-indifference-curve-map-exhibiting-inferiority.png)

*Figure 5.2　An Indifference Curve Map Exhibiting Inferiority*

In this diagram, good $z$ is inferior because the quantity purchased decreases as income increases. Here, $y$ is a normal good (as it must be if there are only two goods available), and purchases of $y$ increase as total expenditures increase.

**DEFINITION　Inferior and normal goods.** A good $x_i$ for which $\partial x_i/\partial I < 0$ over some range of income changes is an *inferior good* in that range. If $\partial x_i/\partial I \ge 0$ over some range of income variation, then the good is a *normal* (or “noninferior”) good in that range.

## 5.3 CHANGES IN A GOOD’S PRICE

The effect of a price change on the quantity of a good demanded is more complex to analyze than is the effect of a change in income. Geometrically, this is because changing a price involves changing not only one of the intercepts of the budget constraint but also its slope. Consequently, moving to the new utility-maximizing choice entails not only moving to another indifference curve but also changing the *MRS*. Therefore, when a price changes, two analytically different effects come into play. One of these is a *substitution effect*: Even if the individual were to stay on the *same* indifference curve, consumption patterns would be allocated so as to equate the *MRS* to the new price ratio. A second effect, the *income effect*, arises because a price change necessarily changes an individual’s “real” income. The individual cannot stay on the initial indifference curve and must move to a new one. We begin by analyzing these effects graphically. Then we will provide a mathematical development.

### 5.3.1 Graphical analysis of a decrease in price

Income and substitution effects are illustrated in Figure 5.3. This individual is initially maximizing utility (subject to total expenditures, $I$) by consuming the combination $x^*$, $y^*$. The initial budget constraint is $I = p_x^1x + p_yy$. Now suppose that the price of $x$ decreases to $p_x^2$. The new budget constraint is given by the equation $I = p_x^2x + p_yy$ in Figure 5.3.

It is clear that the new position of maximum utility is at $x^{**}$, $y^{**}$, where the new budget line is tangent to the indifference curve $U_2$. The movement to this new point can be viewed as being composed of two effects. First, the change in the slope of the budget constraint would have motivated a move to point $B$, even if choices had been confined to those on the original indifference curve $U_1$. The dashed line in Figure 5.3 has the same slope as the new budget constraint $(I = p_x^2x + p_yy)$ but is drawn to be tangent to $U_1$ because we are conceptually holding “real” income (i.e., utility) constant. A relatively lower price for $x$ causes a move from $x^*$, $y^*$ to $B$ if we do not allow this individual to be made better off as a result of the lower price. This movement is a graphic demonstration of the *substitution effect*. The additional move from $B$ to the optimal point $x^{**}$, $y^{**}$ is analytically identical to the kind of change exhibited earlier for changes in income. Because the price of $x$ has decreased, this person has a greater “real” income and can afford a utility level $(U_2)$ that is greater than that which could previously be attained. If $x$ is a normal good, more of it will be chosen in response to this increase in purchasing power. This observation explains the origin of the term *income effect* for the movement. Overall then, the result of the price decrease is to cause more $x$ to be demanded.

It is important to recognize that this person does not actually make a series of choices from $x^*$, $y^*$ to $B$ and then to $x^{**}$, $y^{**}$. We never observe point $B$; only the two optimal positions are reflected in observed behavior. However, the notion of income and substitution effects is analytically valuable because it shows that a price change affects the quantity of $x$ that is demanded in two conceptually different ways. We will see how this separation offers major insights in the theory of demand.

### 5.3.2 Graphical analysis of an increase in price

If the price of good $x$ were to increase, a similar analysis would be used. In Figure 5.4, the budget line has been shifted inward because of an increase in the price of $x$ from $p_x^1$ to $p_x^2$. The movement from the initial point of utility maximization $(x^*, y^*)$ to the new point $(x^{**}, y^{**})$ can be decomposed into two effects. First, even if this person could stay on the initial indifference curve $(U_2)$, there would still be an incentive to substitute $y$ for $x$ and move along $U_2$ to point $B$. However, because purchasing power has been reduced by the

![Figure 5.3](../images/chapter5/fig5-3-demonstration-of-the-income-and-substitution-effects-of-a-decrease-in-the-price-of-x.png)

*Figure 5.3　Demonstration of the Income and Substitution Effects of a Decrease in the Price of x*

When the price of $x$ decreases from $p_x^1$ to $p_x^2$, the utility-maximizing choice shifts from $x^*$, $y^*$ to $x^{**}$, $y^{**}$. This movement can be broken down into two analytically different effects: first, the substitution effect, involving a movement along the initial indifference curve to point $B$, where the *MRS* is equal to the new price ratio; and second, the income effect, entailing a movement to a higher level of utility because real income has increased. In the diagram, both the substitution and income effects cause more $x$ to be bought when its price decreases. Notice that point $I/p_y$ is the same as before the price change; this is because $p_y$ has not changed. Therefore, point $I/p_y$ appears on both the old and new budget constraints.

increase in the price of $x$, he or she must move to a lower level of utility. This movement is again called the *income effect*. Notice in Figure 5.4 that both the income and substitution effects work in the same direction and cause the quantity of $x$ demanded to be reduced in response to an increase in its price.

### 5.3.3 Effects of price changes for inferior goods

Thus far we have shown that substitution and income effects tend to reinforce one another. For a price decrease, both cause more of the good to be demanded, whereas for a price increase, both cause less to be demanded. Although this analysis is accurate for the case of normal (noninferior) goods, the possibility of inferior goods complicates the story. In this case, income and substitution effects work in opposite directions, and the combined result of a price change is indeterminate. A decrease in price, for example, will always cause an

![Figure 5.4](../images/chapter5/fig5-4-demonstration-of-the-income-and-substitution-effects-of-an-increase-in-the-price-of-x.png)

*Figure 5.4　Demonstration of the Income and Substitution Effects of an Increase in the Price of x*

When the price of $x$ increases, the budget constraint shifts inward. The movement from the initial utility-maximizing point $(x^*, y^*)$ to the new point $(x^{**}, y^{**})$ can be analyzed as two separate effects. The substitution effect would be depicted as a movement to point $B$ on the initial indifference curve $(U_2)$. The price increase, however, would create a loss of purchasing power and a consequent movement to a lower indifference curve. This is the income effect. In the diagram, both the income and substitution effects cause the quantity of $x$ to decrease as a result of the increase in its price. Again, the point $I/p_y$ is not affected by the change in the price of $x$.

individual to tend to consume more of a good because of the substitution effect. But if the good is inferior, the increase in purchasing power caused by the price decrease may cause less of the good to be bought. Therefore, the result is indeterminate: The substitution effect tends to increase the quantity of the inferior good bought, whereas the (perverse) income effect tends to reduce this quantity. Unlike the situation for normal goods, it is not possible here to predict even the direction of the effect of a change in $p_x$ on the quantity of $x$ consumed.

### 5.3.4 Giffen’s paradox

If the income effect of a price change is strong enough, the change in price and the resulting change in the quantity demanded could actually move in the same direction. Legend has it that the English economist Robert Giffen observed this paradox in nineteenth-century Ireland: When the price of potatoes rose, people reportedly consumed more of them. This peculiar result can be explained by looking at the size of the income effect of a change in the price of potatoes. Potatoes were not only inferior goods but they also used up a large portion of the Irish people’s income. Therefore, an increase in the price of potatoes reduced real income substantially. The Irish were forced to cut back on other luxury food consumption to buy more potatoes. Even though this rendering of events is historically implausible, the possibility of an increase in the quantity demanded in response to an increase in the price of a good has come to be known as *Giffen’s paradox*.[3] Later we will provide a mathematical analysis of how Giffen’s paradox can occur.

> **[Note 3]**　A major problem with this explanation is that it disregards Marshall’s observation that both supply and demand factors must be taken into account when analyzing price changes. If potato prices increased because of the potato blight in Ireland, then supply should have become smaller; therefore, how could more potatoes possibly have been consumed? Also, because many Irish people were potato farmers, the potato price increase should have increased real income for them. For a detailed discussion of these and other fascinating bits of potato lore, see G. P. Dwyer and C. M. Lindsey, “Robert Giffen and the Irish Potato,” *American Economic Review* (March 1984): 188–92.

### 5.3.5 A summary

Hence our graphical analysis leads to the following conclusions.

**OPTIMIZATION PRINCIPLE　Substitution and income effects.** The utility-maximization hypothesis suggests that, for normal goods, a decrease in the price of a good leads to an increase in quantity purchased because (1) the *substitution effect* causes more to be purchased as the individual moves *along* an indifference curve and (2) the *income effect* causes more to be purchased because the price decrease has increased purchasing power, thereby permitting movement to a *higher* indifference curve. When the price of a normal good increases, similar reasoning predicts a decrease in the quantity purchased. For inferior goods, substitution and income effects work in opposite directions, and no definite predictions can be made.

## 5.4 THE INDIVIDUAL’S DEMAND CURVE

Economists frequently wish to graph demand functions. It will come as no surprise to you that these graphs are called “demand curves.” Understanding how such widely used curves relate to underlying demand functions provides additional insights to even the most fundamental of economic arguments. To simplify the development, assume there are only two goods and that, as before, the demand function for good $x$ is given by

$$x^* = x(p_x, p_y, I).$$

The demand curve derived from this function looks at the relationship between $x$ and $p_x$ while holding $p_y$, $I$, and preferences constant. That is, it shows the relationship

$$x^* = x(p_x, \bar{p}_y, \bar{I}), \tag{5.8}$$

where the bars over $p_y$ and $I$ indicate that these determinants of demand are being held constant. This construction is shown in Figure 5.5. The graph shows utility-maximizing choices of $x$ and $y$ as this individual is presented with successively lower prices of good $x$ (while holding $p_y$ and $I$ constant). We assume that the quantities of $x$ chosen increase from $x'$ to $x''$ to $x'''$ as that good’s price decreases from $p_x'$ to $p_x''$ to $p_x'''$. Such an assumption is in accord with our general conclusion that, except in the unusual case of Giffen’s paradox, $\partial x/\partial p_x$ is negative.

![Figure 5.5](../images/chapter5/fig5-5-construction-of-an-individuals-demand-curve.png)

*Figure 5.5　Construction of an Individual’s Demand Curve*

In (a), the individual’s utility-maximizing choices of $x$ and $y$ are shown for three different prices of $x$ ($p_x'$, $p_x''$, and $p_x'''$). In (b), this relationship between $p_x$ and $x$ is used to construct the demand curve for $x$. The demand curve is drawn on the assumption that $p_y$, $I$, and preferences remain constant as $p_x$ varies.

In Figure 5.5b, information about the utility-maximizing choices of good $x$ is transferred to a *demand curve* with $p_x$ on the vertical axis and sharing the same horizontal axis as Figure 5.5a. The negative slope of the curve again reflects the assumption that $\partial x/\partial p_x$ is negative. Hence we may define an individual demand curve as follows.

**DEFINITION　Individual demand curve.** An *individual demand curve* shows the relationship between the price of a good and the quantity of that good purchased by an individual, assuming that all other determinants of demand are held constant.

The demand curve illustrated in Figure 5.5 stays in a fixed position only so long as all other determinants of demand remain unchanged. If one of these other factors were to change, then the curve might shift to a new position, as we now describe.

### 5.4.1 Shifts in the demand curve

Three factors were held constant in deriving this demand curve: (1) income, (2) prices of other goods (say, $p_y$), and (3) the individual’s preferences. If any of these were to change, the entire demand curve might shift to a new position. For example, if $I$ were to increase, the curve would shift outward (provided that $\partial x/\partial I > 0$, i.e., provided the good is a “normal” good over this income range). More $x$ would be demanded at *each* price. If another price (say, $p_y$) were to change, then the curve would shift inward or outward, depending precisely on how $x$ and $y$ are related. In the next chapter we will examine that relationship in detail. Finally, the curve would shift if the individual’s preferences for good $x$ were to change. A sudden advertising blitz by the McDonald’s Corporation might shift the demand for hamburgers outward, for example.

As this discussion makes clear, one must remember that the demand curve is only a two-dimensional representation of the true demand function (Equation 5.8) and that it is stable only if other things do stay constant. It is important to keep clearly in mind the difference between a movement along a given demand curve caused by a change in $p_x$ and a shift in the entire curve caused by a change in income, in one of the other prices, or in preferences. Traditionally, the term *an increase in demand* is reserved for an outward shift in the demand curve, whereas the term *an increase in the quantity demanded* refers to a movement along a given curve caused by a fall in $p_x$.

**Example 5.2　Demand Functions and Demand Curves**

To be able to graph a demand curve from a given demand function, we must assume that the preferences that generated the function remain stable and that we know the values of income and other relevant prices. In the first case studied in Example 5.1, we found that

$$x = \frac{0.3I}{p_x}, \tag{5.9}$$

and

$$y = \frac{0.7I}{p_y}.$$

If preferences do not change and if this individual’s income is <span>&#36;</span>100, these functions become

$$\begin{aligned} x &= \frac{30}{p_x}, \\ y &= \frac{70}{p_y}, \end{aligned} \tag{5.10}$$

or

$$\begin{aligned} p_xx &= 30, \\ p_yy &= 70, \end{aligned}$$

which makes clear that the demand curves for these two goods are simple hyperbolas. An increase in income would shift both of the demand curves outward. Notice also, in this case, that the demand curve for $x$ is not shifted by changes in $p_y$ and vice versa.

For the second case examined in Example 5.1, the analysis is more complex. For good $x$, we know that

$$x = \left(\frac{1}{1 + p_x/p_y}\right) \cdot \frac{I}{p_x}, \tag{5.11}$$

so to graph this in the $p_x - x$ plane we must know both $I$ and $p_y$. If we again assume $I = 100$ and let $p_y = 1$, then Equation 5.11 becomes

$$x = \frac{100}{p_x^2 + p_x}, \tag{5.12}$$

which, when graphed, would also show a general hyperbolic relationship between price and quantity consumed. In this case the curve would be relatively flatter because substitution effects are larger than in the Cobb–Douglas case. From Equation 5.11, we also know that

$$\frac{\partial x}{\partial I} = \left(\frac{1}{1 + p_x/p_y}\right) \cdot \frac{1}{p_x} > 0 \tag{5.13}$$

and

$$\frac{\partial x}{\partial p_y} = \frac{I}{(p_x + p_y)^2} > 0,$$

thus increases in $I$ or $p_y$ would shift the demand curve for good $x$ outward.

**QUERY:** How would the demand functions in Equations 5.10 change if this person spent half of his or her income on each good? Show that these demand functions predict the same $x$ consumption at the point $p_x = 1$, $p_y = 1$, $I = 100$ as does Equation 5.11. Use a numerical example to show that the CES demand function is more responsive to an increase in $p_x$ than is the Cobb–Douglas demand function.

## 5.5 COMPENSATED (HICKSIAN) DEMAND CURVES AND FUNCTIONS

In Figure 5.5, the level of utility this person gets varies along the demand curve. As $p_x$ decreases, he or she is made increasingly better off, as shown by the increase in utility from $U_1$ to $U_2$ to $U_3$. The reason this happens is that the demand curve is drawn on the assumption that *nominal* income and other prices are held constant; hence a decline in $p_x$ makes this person better off by increasing his or her real purchasing power. Although this is the most common way to impose the ceteris paribus assumption in developing a demand curve, it is not the only way. An alternative approach holds *real* income (or utility) constant while examining reactions to changes in $p_x$. The derivation is illustrated in Figure 5.6, where we hold utility constant (at $U_2$) while successively reducing $p_x$. As $p_x$ decreases, the individual’s nominal income is effectively reduced, thus preventing any increase in utility. In other words, the effects of the price change on purchasing power are “compensated” to constrain the individual to remain on $U_2$. Reactions to changing prices include only substitution effects. If we were instead to examine effects of increases in $p_x$, income compensation would be positive: This individual’s income would have to be increased to permit him or her to stay on the $U_2$ indifference curve in response to the price increases. We can summarize these results as follows.

![Figure 5.6](../images/chapter5/fig5-6-construction-of-a-compensated-demand-curve.png)

*Figure 5.6　Construction of a Compensated Demand Curve*

The curve $x^c$ shows how the quantity of $x$ demanded changes when $p_x$ changes, holding $p_y$ and *utility* constant. That is, the individual’s income is “compensated” to keep utility constant. Hence $x^c$ reflects only substitution effects of changing prices.

**DEFINITION　Compensated demand curve.** A *compensated demand curve* shows the relationship between the price of a good and the quantity purchased on the assumption that other prices *and utility* are held constant. Therefore, the curve (which is sometimes termed a *Hicksian demand curve* after the British economist John Hicks) illustrates only substitution effects. Mathematically, the curve is a two-dimensional representation of the *compensated demand function*

$$x^c = x^c(p_x, p_y, U). \tag{5.14}$$

Notice that the only difference between the compensated demand function in Equation 5.14 and the uncompensated demand functions in Equations 5.1 or 5.2 is whether utility or income enters the functions. Hence the major difference between compensated and uncompensated demand curves is whether utility or income is held constant in constructing the curves.

### 5.5.1 Shephard’s lemma

Many facts about compensated demand functions can be easily proven by using a remarkable result from duality theory called *Shephard’s lemma* (named for R. W. Shephard, who pioneered the use of duality theory in production and cost functions—see Chapters 9 and 10). Consider the dual expenditure minimization problem discussed in Chapter 4. The Lagrangian expression for this problem was

$$\mathcal{L} = p_xx + p_yy + \lambda[U(x, y) - \bar{U}]. \tag{5.15}$$

The solution to this problem yields the expenditure function $E(p_x, p_y, U)$. Because this is a value function, the envelope theorem applies. This means that we can interpret derivatives of the expenditure function by differentiating the original Lagrangian expression that produced it. Differentiation with respect to the price of good $x$, for example, yields

$$\frac{dE(p_x, p_y, U)}{dp_x} = \frac{\partial \mathcal{L}}{\partial p_x} = x^c(p_x, p_y, U). \tag{5.16}$$

That is, the compensated demand function for a good can be found from the expenditure function by differentiation with respect to that good’s price. To see intuitively why such a derivative is a compensated demand function notice first that both the expenditure function and the compensated demand function depend on the same variables $(p_x, p_y, \text{ and } U)$—the value of any derivative will always depend on the same variables that enter into the original function. Second, because we are differentiating a value function, we are assured that any change in prices will be met by a series of adjustments in quantities bought that will continue to minimize the expenditures needed to reach a given utility level. Finally, changes in the price of a good will affect expenditures roughly in proportion to the quantity of that good being bought—that is precisely what Equation 5.16 says.

One of the many insights that can be derived from Shephard’s lemma concerns the slope of the compensated demand curve. In Chapter 4 we showed that the expenditure function must be concave in prices. In mathematical terms, $\partial^2E(p_x, p_y, V)/\partial p_x^2 < 0$. Taking account of Shephard’s lemma, however, implies that

$$\frac{\partial^2E(p_x, p_y, V)}{\partial p_x^2} = \frac{\partial[\partial E(p_x, p_y, V)/\partial p_x]}{\partial p_x} = \frac{\partial x^c(p_x, p_y, V)}{\partial p_x} < 0. \tag{5.17}$$

Hence the compensated demand curve must have a negative slope. The ambiguity that arises when substitution and income effects work in opposite directions for Marshallian demand curves does not arise in the case of compensated demand curves because they involve only substitution effects and the assumption of quasi-concavity ensures that these will be negative.

### 5.5.2 Relationship between compensated and uncompensated demand curves

This relationship between the two demand curve concepts is illustrated in Figure 5.7. At $p_x''$ the curves intersect because at that price the individual’s income is just sufficient to attain utility level $U_2$ (compare Figures 5.5 and Figure 5.6). Hence $x''$ is demanded under either demand concept. For prices below $p_x''$, however, the individual suffers a compensating reduction in income on the curve $x^c$ that prevents an increase in utility arising from the lower price. Assuming $x$ is a normal good, it follows that less $x$ is demanded at $p_x''$ along $x^c$ than along the uncompensated curve $x$. Alternatively, for a price above $p_x''$ (such as $p_x'$), income compensation is positive because the individual needs some help to remain on $U_2$. Again, assuming $x$ is a normal good, at $p_x'$ more $x$ is demanded along $x^c$ than along $x$. In general, then, for a normal good the compensated demand curve is somewhat less responsive to price changes than is the uncompensated curve. This is because the latter reflects both substitution and income effects of price changes, whereas the compensated curve reflects only substitution effects.

![Figure 5.7](../images/chapter5/fig5-7-comparison-of-compensated-and-uncompensated-demand-curves.png)

*Figure 5.7　Comparison of Compensated and Uncompensated Demand Curves*

The compensated ($x^c$) and uncompensated ($x$) demand curves intersect at $p_x''$ because $x''$ is demanded under each concept. For prices above $p_x'$, the individual’s purchasing power must be increased with the compensated demand curve; thus, more $x$ is demanded than with the uncompensated curve. For prices below $p_x''$, purchasing power must be reduced for the compensated curve; therefore, less $x$ is demanded than with the uncompensated curve. The standard demand curve is more price-responsive because it incorporates both substitution and income effects, whereas the curve $x^c$ reflects only substitution effects.

The choice between using compensated or uncompensated demand curves in economic analysis is largely a matter of convenience. In most empirical work, uncompensated (or Marshallian) demand curves are used because the data on prices and nominal incomes needed to estimate them are readily available. In the Extensions to Chapter 12 we will describe some of these estimates and show how they might be used for practical policy purposes. For some theoretical purposes, however, compensated demand curves are a more appropriate concept because the ability to hold utility constant offers some advantages. Our discussion of “consumer surplus” later in this chapter offers one illustration of these advantages.

**Example 5.3　Compensated Demand Functions**

In Example 3.1 we assumed that the utility function for hamburgers ($y$) and soft drinks ($x$) was given by

$$\text{utility} = U(x, y) = x^{0.5}y^{0.5}, \tag{5.18}$$

and in Example 4.1 we showed that we can calculate the Marshallian demand functions for such utility functions as

$$\begin{aligned} x(p_x, p_y, I) &= \frac{0.5I}{p_x}, \\ y(p_x, p_y, I) &= \frac{0.5I}{p_y}. \end{aligned} \tag{5.19}$$

In Example 4.4 we found that the expenditure function in this case is given by $E(p_x, p_y, U) = 2p_x^{0.5}p_y^{0.5}U$. Thus, we can now use Shephard’s lemma to calculate the compensated demand functions as

$$\begin{aligned} x^c(p_x, p_y, U) &= \frac{\partial E(p_x, p_y, U)}{\partial p_x} = p_x^{-0.5}p_y^{0.5}U, \\ y^c(p_x, p_y, U) &= \frac{\partial E(p_x, p_y, U)}{\partial p_y} = p_x^{0.5}p_y^{-0.5}U. \end{aligned} \tag{5.20}$$

Sometimes indirect utility, $V$, is used in these compensated demand functions rather than $U$, but this does not change the meaning of the expressions—these demand functions show how an individual reacts to changes in prices while holding utility constant.

Although $p_y$ did not enter into the uncompensated demand function for good $x$, it does enter into the compensated function: Increases in $p_y$ shift the compensated demand curve for $x$ outward. The two demand concepts agree at the assumed initial point $p_x = 1$, $p_y = 4$, $I = 8$, and $U = 2$; Equations 5.19 predict $x = 4$, $y = 1$ at this point, as do Equations 5.20. For $p_x > 1$ or $p_x < 1$, the demands differ under the two concepts, however. If, say, $p_x = 4$, then the uncompensated functions predict $x = 1$, $y = 1$, whereas the compensated functions predict $x = 2$, $y = 2$. The reduction in $x$ resulting from the increase in its price is smaller with the compensated demand function than it is with the uncompensated function because the former concept adjusts for the negative effect on purchasing power that comes about from the price increase.

This example makes clear the different ceteris paribus assumptions inherent in the two demand concepts. With uncompensated demand, expenditures are held constant at $I = 2$ and so the increase in $p_x$ from 1 to 4 results in a loss of utility; in this case, utility decreases from 2 to 1. In the compensated demand case, utility is held constant at $U = 2$. To keep utility constant, expenditures must increase to $E = 4(2) + 4(2) = 16$ to offset the effects of the price increase.

**QUERY:** Are the compensated demand functions given in Equations 5.20 homogeneous of degree 0 in $p_x$ and $p_y$ if utility is held constant? Why would you expect that to be true for all compensated demand functions?

## 5.6 A MATHEMATICAL DEVELOPMENT OF RESPONSE TO PRICE CHANGES

Up to this point we have largely relied on graphical devices to describe how individuals respond to price changes. Additional insights are provided by a more mathematical approach. Our basic goal is to examine the partial derivative $\partial x/\partial p_x$—that is, how a change in the price of a good affects its purchase, ceteris paribus for the usual Marshallian demand curve. In the next chapter, we take up the question of how changes in the price of one commodity affect purchases of another commodity.

### 5.6.1 Direct approach

Our goal is to use the utility-maximization model to learn something about how the demand for good $x$ changes when $p_x$ changes; that is, we wish to calculate $\partial x/\partial p_x$. Following the procedures outlined in the Extensions to Chapter 2 we could approach this problem using comparative static methods by differentiating the three first-order conditions for a maximum with respect to $p_x$. This would yield three new equations containing the partial derivative we seek, $\partial x/\partial p_x$. These could then be solved using matrix algebra and Cramer’s rule.[4] Unfortunately, obtaining this solution is cumbersome and the steps required yield little in the way of economic insights. Hence we will instead adopt an indirect approach that relies on the concept of duality. In the end, both approaches yield the same conclusion, but the indirect approach is much richer in terms of the economics it contains.

> **[Note 4]**　See, for example, Paul A. Samuelson, *Foundations of Economic Analysis* (Cambridge, MA: Harvard University Press, 1947), pp. 101–3.

### 5.6.2 Indirect approach

To begin our indirect approach,[5] we will assume (as before) there are only two goods ($x$ and $y$) and focus on the compensated demand function, $x^c(p_x, p_y, U)$, and its relationship to the ordinary demand function, $x(p_x, p_y, I)$.

> **[Note 5]**　The following proof was first made popular by Phillip J. Cook in “A ‘One Line’ Proof of the Slutsky Equation,” *American Economic Review* 62 (March 1972): 139.

By definition we know that

$$x^c(p_x, p_y, U) = x[p_x, p_y, E(p_x, p_y, U)]. \tag{5.21}$$

This conclusion was already introduced in connection with Figure 5.7, which showed that the quantity demanded is identical for the compensated and uncompensated demand functions when income is exactly what is needed to attain the required utility level. Equation 5.21 is obtained by inserting that expenditure level into the demand function, $x(p_x, p_y, I)$. Now we can proceed by partially differentiating Equation 5.21 with respect to $p_x$ and recognizing that this variable enters into the ordinary demand function in two places. Hence

$$\frac{\partial x^c}{\partial p_x} = \frac{\partial x}{\partial p_x} + \frac{\partial x}{\partial E} \cdot \frac{\partial E}{\partial p_x}, \tag{5.22}$$

and rearranging terms yields

$$\frac{\partial x}{\partial p_x} = \frac{\partial x^c}{\partial p_x} - \frac{\partial x}{\partial E} \cdot \frac{\partial E}{\partial p_x}. \tag{5.23}$$

### 5.6.3 The substitution effect

Consequently, the derivative we seek has two terms. Interpretation of the first term is straightforward: It is the slope of the compensated demand curve. But that slope represents movement along a single indifference curve; it is, in fact, what we called the *substitution effect* earlier. The first term on the right of Equation 5.23 is a mathematical representation of that effect.

### 5.6.4 The income effect

The second term in Equation 5.23 reflects the way in which changes in $p_x$ affect the demand for $x$ through changes in purchasing power. Therefore, this term reflects the income effect. The negative sign in Equation 5.23 reflects the inverse relationship between changes in prices and changes in purchasing power. For example, an increase in $p_x$ increases the expenditure level that would have been needed to keep utility constant (mathematically, $\partial E/\partial p_x > 0$). But because nominal income is held constant in Marshallian demand, these extra expenditures are not available. Hence expenditures on $x$ must be reduced to meet this shortfall. The extent of the reduction in $x$ is given by $\partial x/\partial E$. On the other hand, if $p_x$ decreases, the expenditure level required to attain a given utility decreases. But nominal income is constant in the Marshallian concept of demand, hence there is an increase in purchasing power and therefore an increase in spending on good $x$.

### 5.6.5 The Slutsky equation

The relationships embodied in Equation 5.23 were first discovered by the Russian economist Eugen Slutsky in the late nineteenth century. A slight change in notation is required to state the result the way Slutsky did. First, we write the substitution effect as

$$\text{substitution effect} = \frac{\partial x^c}{\partial p_x} = \left.\frac{\partial x}{\partial p_x}\right|_{U = \text{constant}} \tag{5.24}$$

to indicate movement along a single indifference curve. For the income effect, we have

$$\text{income effect} = -\frac{\partial x}{\partial E} \cdot \frac{\partial E}{\partial p_x} = -\frac{\partial x}{\partial I} \cdot \frac{\partial E}{\partial p_x}, \tag{5.25}$$

because changes in income or expenditures amount to the same thing in the function $x(p_x, p_y, I)$.

The second term of the income effect can be interpreted using Shephard’s lemma. That is, $\partial E/\partial p_x = x^c$. Consequently, the entire income effect is given by

$$\text{income effect} = -x^c\frac{\partial x}{\partial I}. \tag{5.26}$$

### 5.6.6 Final form of the Slutsky equation

Bringing together Equations 5.24–5.26 allows us to assemble the Slutsky equation in the form in which it was originally derived:

$$\frac{\partial x(p_x, p_y, I)}{\partial p_x} = \text{substitution effect} + \text{income effect} = \left.\frac{\partial x}{\partial p_x}\right|_{U = \text{constant}} - x^c\frac{\partial x}{\partial I} \tag{5.27}$$

where we have made use of the fact that $x(p_x, p_y, I) = x^c(p_x, p_y, V)$ at the utility-maximizing point.

This equation allows a more definitive treatment of the direction and size of substitution and income effects than was possible with a graphic analysis. First, as we have just shown, the substitution effect (and the slope of the compensated demand curve) is always negative. This result derives both from the quasi-concavity of utility functions (a diminishing *MRS*) and from the concavity of the expenditure function. We will show the negativity of the substitution effect in a somewhat different way in the final section of this chapter.

The sign of the income effect ($-x\partial x/\partial I$) depends on the sign of $\partial x/\partial I$. If $x$ is a normal good, then $\partial x/\partial I$ is positive and the entire income effect, like the substitution effect, is negative. Thus, for normal goods, price and quantity always move in opposite directions. For example, a decrease in $p_x$ increases real income, and because $x$ is a normal good, purchases of $x$ increase. Similarly, an increase in $p_x$ reduces real income and so purchases of $x$ decrease. Overall, then, as we described previously using a graphic analysis, substitution and income effects work in the same direction to yield a negatively sloped demand curve. In the case of an inferior good, $\partial x/\partial I < 0$ and the two terms in Equation 5.27 have different signs. Hence the overall impact of a change in the price of a good is ambiguous—it all depends on the relative sizes of the effects. It is at least theoretically possible that, in the inferior good case, the second term could dominate the first, leading to Giffen’s paradox ($\partial x/\partial p_x > 0$).

**Example 5.4　A Slutsky Decomposition**

The decomposition of a price effect that was first discovered by Slutsky can be nicely illustrated with the Cobb–Douglas example studied previously. In Example 5.3, we found that the Marshallian demand function for good $x$ was

$$x(p_x, p_y, I) = \frac{0.5I}{p_x} \tag{5.28}$$

and that the compensated demand function for this good was

$$x^c(p_x, p_y, U) = p_x^{-0.5}p_y^{0.5}U. \tag{5.29}$$

Hence the total effect of a price change on Marshallian demand can be found by differentiating Equation 5.28:

$$\frac{\partial x(p_x, p_y, I)}{\partial p_x} = \frac{-0.5I}{p_x^2}. \tag{5.30}$$

We wish to show that this is the sum of the two effects that Slutsky identified. To derive the substitution effect we must first differentiate the compensated demand function from Equation 5.29:

$$\text{substitution effect} = \frac{\partial x^c(p_x, p_y, U)}{\partial p_x} = -0.5p_x^{-1.5}p_y^{0.5}U. \tag{5.31}$$

Now in place of $U$ we use indirect utility, $V(p_x, p_y, I) = 0.5Ip_x^{-0.5}p_y^{-0.5}$:

$$\text{substitution effect} = -0.5p_x^{-1.5}p_y^{0.5}V = -0.25p_x^{-2}I. \tag{5.32}$$

Calculation of the income effect in this example is considerably easier. Applying the results from Equation 5.27, we have

$$\text{income effect} = -x\frac{\partial x}{\partial I} = -\left[\frac{0.5I}{p_x}\right] \cdot \frac{0.5}{p_x} = -\frac{0.25I}{p_x^2}. \tag{5.33}$$

A comparison of Equation 5.30 with Equations 5.32 and 5.33 shows that we have indeed decomposed the price derivative of this demand function into substitution and income components. Interestingly, the substitution and income effects are of precisely the same size. This, as we will see in later examples, is one of the reasons that the Cobb–Douglas is a special case.

The well-worn numerical example we have been using also demonstrates this decomposition. When the price of $x$ increases from <span>&#36;</span>1 to <span>&#36;</span>4, the (uncompensated) demand for $x$ decreases from $x = 4$ to $x = 1$, but the compensated demand for $x$ decreases only from $x = 4$ to $x = 2$. That decline of 50 percent is the substitution effect. The further 50 percent decrease from $x = 2$ to $x = 1$ represents reactions to the decline in purchasing power incorporated in the Marshallian demand function. This income effect does not occur when the compensated demand notion is used.

**QUERY:** In this example, the individual spends half of his or her income on good $x$ and half on good $y$. How would the relative sizes of the substitution and income effects be altered if the exponents of the Cobb–Douglas utility function were not equal?

## 5.7 DEMAND ELASTICITIES

Thus far in this chapter we have been examining how individuals respond to changes in prices and income by looking at the derivatives of the demand function. For many analytical questions this is a good way to proceed because calculus methods can be directly applied. However, as we pointed out in Chapter 2, focusing on derivatives has one major disadvantage for empirical work: The sizes of derivatives depend directly on how variables are measured. That can make comparisons among goods or across countries and time periods difficult. For this reason, most empirical work in microeconomics uses some form of elasticity measure. In this section we introduce the three most common types of demand elasticities and explore some of the mathematical relations among them. Again, for simplicity we will look at a situation where the individual chooses between only two goods, although these ideas can be easily generalized.

### 5.7.1 Marshallian demand elasticities

Most of the commonly used demand elasticities are derived from the Marshallian demand function $x(p_x, p_y, I)$. Specifically, the following definitions are used.

**DEFINITION**

1. *Price elasticity of demand* ($e_{x,p_x}$). This measures the proportionate change in quantity demanded in response to a proportionate change in a good’s own price. Mathematically,

$$e_{x,p_x} = \frac{\Delta x/x}{\Delta p_x/p_x} = \frac{\Delta x}{\Delta p_x} \cdot \frac{p_x}{x} = \frac{\partial x(p_x, p_y, I)}{\partial p_x} \cdot \frac{p_x}{x}. \tag{5.34}$$

2. *Income elasticity of demand* ($e_{x,I}$). This measures the proportionate change in quantity demanded in response to a proportionate change in income. In mathematical terms,

$$e_{x,I} = \frac{\Delta x/x}{\Delta I/I} = \frac{\Delta x}{\Delta I} \cdot \frac{I}{x} = \frac{\partial x(p_x, p_y, I)}{\partial I} \cdot \frac{I}{x}. \tag{5.35}$$

3. *Cross-price elasticity of demand* ($e_{x,p_y}$). This measures the proportionate change in the quantity of $x$ demanded in response to a proportionate change in the price of some other good ($y$):

$$e_{x,p_y} = \frac{\Delta x/x}{\Delta p_y/p_y} = \frac{\Delta x}{\Delta p_y} \cdot \frac{p_y}{x} = \frac{\partial x(p_x, p_y, I)}{\partial p_y} \cdot \frac{p_y}{x}. \tag{5.36}$$

Notice that all these definitions use partial derivatives, which signifies that all other determinants of demand are to be held constant when examining the impact of a specific variable. In the remainder of this section we will explore the own-price elasticity definition in some detail. Examining the cross-price elasticity of demand is the primary topic of Chapter 6.

### 5.7.2 Price elasticity of demand

The (own-) price elasticity of demand is probably the most important elasticity concept in all of microeconomics. Not only does it provide a convenient way of summarizing how people respond to price changes for a wide variety of economic goods, but it is also a central concept in the theory of how firms react to the demand curves facing them. As you probably already learned in earlier economics courses, a distinction is usually made between cases of elastic demand (where price affects quantity significantly) and inelastic demand (where the effect of price is small). One mathematical complication in making these ideas precise is that the price elasticity of demand itself is negative[6] because, except in the unlikely case of Giffen’s paradox, $\partial x/\partial p_x$ is negative. The dividing line between large and small responses is generally set at −1. If $e_{x,p_x} = -1$, changes in $x$ and $p_x$ are of the same proportionate size. That is, a 1 percent increase in price leads to a decrease of 1 percent in quantity demanded. In this case, demand is said to be “unit-elastic.” Alternatively, if $e_{x,p_x} < -1$, then quantity changes are proportionately larger than price changes, and we say that demand is “elastic.” For example, if $e_{x,p_x} = -3$, each 1 percent increase in price leads to a decrease of 3 percent in quantity demanded. Finally, if $e_{x,p_x} > -1$, then demand is inelastic, and quantity changes are proportionately smaller than price changes. A value of $e_{x,p_x} = -0.3$, for example, means that a 1 percent increase in price leads to a decrease in quantity demanded of 0.3 percent. In Chapter 12 we will see how aggregate data are used to estimate the typical individual’s price elasticity of demand for a good and how such estimates are used in a variety of questions in applied microeconomics.

> **[Note 6]**　Sometimes economists use the absolute value of the price elasticity of demand in their discussions. Although this is mathematically incorrect, such usage is common. For example, a study that finds that $e_{x,p_x} = -1.2$ may sometimes report the price elasticity of demand as “1.2.” We will not do so here, however.

### 5.7.3 Price elasticity and total spending

The price elasticity of demand determines how a change in price, ceteris paribus, affects total spending on a good. The connection is most easily shown with calculus:

$$\frac{\partial(p_x \cdot x)}{\partial p_x} = p_x \cdot \frac{\partial x}{\partial p_x} + x = x(e_{x,p_x} + 1). \tag{5.37}$$

Thus, the sign of this derivative depends on whether $e_{x,p_x}$ is larger or smaller than −1. If demand is inelastic ($0 > e_{x,p_x} > -1$), the derivative is positive and price and total spending move in the same direction. Intuitively, if price does not affect quantity demanded very much, then quantity stays relatively constant as price changes and total spending reflects mainly those price movements. This is the case, for example, with the demand for most agricultural products. Weather-induced changes in price for specific crops usually cause total spending on those crops to move in the same direction. On the other hand, if demand is elastic ($e_{x,p_x} < -1$), reactions to a price change are so large that the effect on total spending is reversed: An increase in price causes total spending to decrease (because quantity decreases a lot), and a decrease in price causes total spending to increase (quantity increases significantly). For the unit-elastic case ($e_{x,p_x} = -1$), total spending is constant no matter how price changes.

### 5.7.4 Compensated price elasticities

Because some microeconomic analyses focus on the compensated demand function, it is also useful to define elasticities based on that concept. Such definitions follow directly from their Marshallian counterparts.

**DEFINITION**

Let the compensated demand function be given by $x^c(p_x, p_y, U)$. Then we have the following definitions.

1. *Compensated own-price elasticity of demand* ($e_{x^c,p_x}$). This elasticity measures the proportionate compensated change in quantity demanded in response to a proportionate change in a good’s own price:

$$e_{x^c,p_x} = \frac{\Delta x^c/x^c}{\Delta p_x/p_x} = \frac{\Delta x^c}{\Delta p_x} \cdot \frac{p_x}{x^c} = \frac{\partial x^c(p_x, p_y, U)}{\partial p_x} \cdot \frac{p_x}{x^c}. \tag{5.38}$$

2. *Compensated cross-price elasticity of demand* ($e_{x^c,p_y}$). This measures the proportionate compensated change in quantity demanded in response to a proportionate change in the price of another good:

$$e_{x^c,p_y} = \frac{\Delta x^c/x^c}{\Delta p_y/p_y} = \frac{\Delta x^c}{\Delta p_y} \cdot \frac{p_y}{x^c} = \frac{\partial x^c(p_x, p_y, U)}{\partial p_y} \cdot \frac{p_y}{x^c}. \tag{5.39}$$

Whether these price elasticities differ much from their Marshallian counterparts depends on the importance of income effects in the overall demand for good *x*. The precise connection between the two can be shown by multiplying the Slutsky result from Equation 5.27 by the factor $p_x/x$ to yield the Slutsky equation in elasticity form:

$$\frac{p_x}{x} \cdot \frac{\partial x}{\partial p_x} = e_{x,p_x} = \frac{p_x}{x} \cdot \frac{\partial x^c}{\partial p_x} - \frac{p_x}{x} \cdot x \cdot \frac{\partial x}{\partial I} = e_{x^c,p_x} - s_xe_{x,I}, \tag{5.40}$$

where $s_x = p_xx/I$ is the share of total income devoted to the purchase of good *x*.

　　Equation 5.40 shows that compensated and uncompensated own-price elasticities of demand will be similar if either of two conditions hold: (1) The share of income devoted to good *x* ($s_x$) is small or (2) the income elasticity of demand for good *x* ($e_{x,I}$) is small. Either of these conditions serves to reduce the importance of the income effect as a component of the Marshallian price elasticity. If good *x* constitutes a small share of a person’s expenditures, his or her purchasing power will not be affected very much by a price change. Even if a good has a large budget share, if demand is not very responsive to changes in purchasing power, the income effect will have a relatively small influence on demand elasticity. Hence there will be many circumstances where one can use the two price elasticity concepts more or less interchangeably. Put another way, there are many economic circumstances in which substitution effects constitute the most important component of price responses.

### 5.7.5 Relationships among demand elasticities

There are a number of relationships among the elasticity concepts that have been developed in this section. All these are derived from the underlying model of utility maximization. Here we look at three such relationships that provide further insight on the nature of individual demand.

**Homogeneity.** The homogeneity of demand functions can also be expressed in elasticity terms. Because any proportional increase in all prices and income leaves quantity demanded unchanged, the net sum of all price elasticities together with the income elasticity for a particular good must sum to zero. A formal proof of this property relies on Euler’s theorem (see Chapter 2). Applying that theorem to the demand function $x(p_x, p_y, I)$ and remembering that this function is homogeneous of degree 0 yields

$$0 = p_x \cdot \frac{\partial x}{\partial p_x} + p_y \cdot \frac{\partial x}{\partial p_y} + I \cdot \frac{\partial x}{\partial I}. \tag{5.41}$$

If we divide Equation 5.41 by $x$, then we obtain

$$0 = e_{x,p_x} + e_{x,p_y} + e_{x,I} \tag{5.42}$$

as intuition suggests. This result shows that the elasticities of demand for any good cannot follow a completely flexible pattern. They must exhibit a sort of internal consistency that reflects the basic utility-maximizing approach on which the theory of demand is based.

**Engel aggregation.** In the Extensions to Chapter 4 we discussed the empirical analysis of market shares and took special note of Engel’s law that the share of income devoted to food decreases as income increases. From an elasticity perspective, Engel’s law is a statement of the empirical regularity that the income elasticity of demand for food is generally found to be considerably less than 1. Because of this, it must be the case that the income elasticity of all nonfood items must be greater than 1. If an individual experiences an increase in his or her income, then we would expect food expenditures to increase by a smaller proportional amount; but the income must be spent somewhere. In the aggregate, these other expenditures must increase proportionally faster than income.

　　A formal statement of this property of income elasticities can be derived by differentiating the individual’s budget constraint ($I = p_xx + p_yy$) with respect to income while treating the prices as constants:

$$1 = p_x \cdot \frac{\partial x}{\partial I} + p_y \cdot \frac{\partial y}{\partial I}. \tag{5.43}$$

A bit of algebraic manipulation of this expression yields

$$1 = p_x \cdot \frac{\partial x}{\partial I} \cdot \frac{xI}{xI} + p_y \cdot \frac{\partial y}{\partial I} \cdot \frac{yI}{yI} = s_xe_{x,I} + s_ye_{y,I}, \tag{5.44}$$

here, as before, $s_i$ represents the share of income spent on good $i$. Equation 5.44 shows that the weighted average on income elasticities for all goods that a person buys must be 1. If we knew, say, that a person spent a quarter of his or her income on food and the income elasticity of demand for food were 0.5, then the income elasticity of demand for everything else must be approximately 1.17 [= (1 − 0.25 · 0.5)/0.75]. Because food is an important “necessity,” everything else is in some sense a “luxury.”

**Cournot aggregation.** The eighteenth-century French economist Antoine Cournot provided one of the first mathematical analyses of price changes using calculus. His most important discovery was the concept of marginal revenue, a concept central to the profit-maximization hypothesis for firms. Cournot was also concerned with how the change in a single price might affect the demand for all goods. Our final relationship shows that there are indeed connections among all of the reactions to the change in a single price. We begin by differentiating the budget constraint again, this time with respect to $p_x$:

$$\frac{\partial I}{\partial p_x} = 0 = p_x \cdot \frac{\partial x}{\partial p_x} + x + p_y \cdot \frac{\partial y}{\partial p_x}.$$

Multiplication of this equation by $p_x/I$ yields

$$\begin{aligned} 0 &= p_x \cdot \frac{\partial x}{\partial p_x} \cdot \frac{p_x}{I} \cdot \frac{x}{x} + x \cdot \frac{p_x}{I} + p_y \cdot \frac{\partial y}{\partial p_x} \cdot \frac{p_x}{I} \cdot \frac{y}{y}, \\ 0 &= s_xe_{x,p_x} + s_x + s_ye_{y,p_x}, \end{aligned} \tag{5.45}$$

so the final Cournot result is

$$s_xe_{x,p_x} + s_ye_{y,p_x} = -s_x. \tag{5.46}$$

Because the share coefficients are positive in this expression, it shows that the budget constraint imposes some limits on the degree to which the cross-price elasticity ($e_{y,p_x}$) can be positive. This is the first of many connections among the demands for goods that we will study more intensively in the next chapter.

**Generalizations.** Although we have shown these aggregation results only for the case of two goods, they are easily generalized to the case of many goods. You are asked to do just that in Problem 5.11. A more difficult issue is whether these results should be expected to hold for typical economic data in which the demands of many people are combined. Often economists treat aggregate demand relationships as describing the behavior of a “typical person,” and these relationships should in fact hold for such a person. But the situation may not be that simple, as we will show when discussing aggregation later in the book.

**Example 5.5　Demand Elasticities: The Importance of Substitution Effects**

In this example we calculate the demand elasticities implied by three of the utility functions we have been using. Although the possibilities incorporated in these functions are too simple to reflect how economists study demand empirically, they do show how elasticities ultimately reflect people’s preferences. One especially important lesson is to show why most of the variation in demand elasticities among goods probably arises because of differences in the size of substitution effects.

**Case 1: Cobb–Douglas ($\sigma = 1$).** $U(x, y) = x^\alpha y^\beta$, where $\alpha + \beta = 1$.

　　The demand functions derived from this utility function are

$$x(p_x, p_y, I) = \frac{\alpha I}{p_x},$$

$$y(p_x, p_y, I) = \frac{\beta I}{p_y} = \frac{(1 - \alpha)I}{p_y}.$$

Application of the elasticity definitions shows that

$$\begin{aligned} e_{x,p_x} &= \frac{\partial x}{\partial p_x} \cdot \frac{p_x}{x} = \frac{-\alpha I}{p_x^2} \cdot \frac{p_x}{\alpha I/p_x} = -1, \\ e_{x,p_y} &= \frac{\partial x}{\partial p_y} \cdot \frac{p_y}{x} = 0 \cdot \frac{p_y}{x} = 0, \\ e_{x,I} &= \frac{\partial x}{\partial I} \cdot \frac{I}{x} = \frac{\alpha}{p_x} \cdot \frac{I}{\alpha I/p_x} = 1. \end{aligned} \tag{5.47}$$

The elasticities for good *y* take on analogous values. Hence the elasticities associated with the Cobb–Douglas utility function are constant over all ranges of prices and income and take on especially simple values. That these obey the three relationships shown in the previous section can be easily demonstrated using the fact that here $s_x = \alpha$ and $s_y = \beta$.

*Homogeneity:* $e_{x,p_x} + e_{x,p_y} + e_{x,I} = -1 + 0 + 1 = 0$.

*Engel aggregation:* $s_xe_{x,I} + s_ye_{y,I} = \alpha \cdot 1 + \beta \cdot 1 = \alpha + \beta = 1$.

*Cournot aggregation:* $s_xe_{x,p_x} + s_ye_{y,p_x} = \alpha(-1) + \beta \cdot 0 = -\alpha = -s_x$.

　　We can also use the Slutsky equation in elasticity form (Equation 5.40) to derive the compensated price elasticity in this example:

$$e_{x^c,p_x} = e_{x,p_x} + s_xe_{x,I} = -1 + \alpha(1) = \alpha - 1 = -\beta. \tag{5.48}$$

Here the compensated price elasticity for *x* depends on how important other goods (*y*) are in the utility function.

**Case 2: CES ($\sigma = 2$; $\delta = 0.5$).** $U(x, y) = x^{0.5} + y^{0.5}$.

　　In Example 4.2 we showed that the demand functions that can be derived from this utility function are

$$x(p_x, p_y, I) = \frac{I}{p_x(1 + p_xp_y^{-1})},$$

$$y(p_x, p_y, I) = \frac{I}{p_y(1 + p_x^{-1}p_y)}.$$

As you might imagine, calculating elasticities directly from these functions can take some time. Here we focus only on the own-price elasticity and make use of the result (from Problem 5.9) that the “share elasticity” of any good is given by

$$e_{s_x,p_x} = \frac{\partial s_x}{\partial p_x} \cdot \frac{p_x}{s_x} = 1 + e_{x,p_x}. \tag{5.49}$$

In this case,

$$s_x = \frac{p_xx}{I} = \frac{1}{1 + p_xp_y^{-1}},$$

so the share elasticity is more easily calculated and is given by

$$e_{s_x,p_x} = \frac{\partial s_x}{\partial p_x} \cdot \frac{p_x}{s_x} = \frac{-p_y^{-1}}{(1 + p_xp_y^{-1})^2} \cdot \frac{p_x}{(1 + p_xp_y^{-1})^{-1}} = \frac{-p_xp_y^{-1}}{1 + p_xp_y^{-1}}. \tag{5.50}$$

Because the units in which goods are measured are rather arbitrary in utility theory, we might as well define them so that initially $p_x = p_y$, in which case[7] we get

$$e_{x,p_x} = e_{s_x,p_x} - 1 = \frac{-1}{1 + 1} - 1 = -1.5. \tag{5.51}$$

> **[Note 7]**　Notice that this substitution must be made after differentiation because the definition of elasticity requires that we change only $p_x$ while holding $p_y$ constant.

Hence demand is more elastic in this case than in the Cobb–Douglas example. The reason for this is that the substitution effect is larger for this version of the CES utility function. This can be shown by again applying the Slutsky equation (and using the facts that $e_{x,I} = 1$ and $s_x = 0.5$):

$$e_{x^c,p_x} = e_{x,p_x} + s_xe_{x,I} = -1.5 + 0.5(1) = -1, \tag{5.52}$$

which is twice the size of the elasticity for a Cobb–Douglas with equal shares.

**Case 3: CES ($\sigma = 0.5$; $\delta = -1$).** $U(x, y) = -x^{-1} - y^{-1}$.

　　Referring back to Example 4.2, we can see that the share of good *x* implied by this utility function is given by

$$s_x = \frac{1}{1 + p_y^{0.5}p_x^{-0.5}},$$

so the share elasticity is given by

$$e_{s_x,p_x} = \frac{\partial s_x}{\partial p_x} \cdot \frac{p_x}{s_x} = \frac{0.5p_y^{0.5}p_x^{-1.5}}{(1 + p_y^{0.5}p_x^{-0.5})^2} \cdot \frac{p_x}{(1 + p_y^{0.5}p_x^{-0.5})^{-1}} = \frac{0.5p_y^{0.5}p_x^{-0.5}}{1 + p_y^{0.5}p_x^{-0.5}}. \tag{5.53}$$

If we again adopt the simplification of equal prices, we can compute the own-price elasticity as

$$e_{x,p_x} = e_{s_x,p_x} - 1 = \frac{0.5}{2} - 1 = -0.75 \tag{5.54}$$

and the compensated price elasticity as

$$e_{x^c,p_x} = e_{x,p_x} + s_xe_{x,I} = -0.75 + 0.5(1) = -0.25. \tag{5.55}$$

Thus, for this version of the CES utility function, the own-price elasticity is smaller than in Case 1 and Case 2 because the substitution effect is smaller. Hence the main variation among the cases is indeed caused by differences in the size of the substitution effect.

　　If you never want to work out this kind of elasticity again, it may be helpful to make use of the general result that

$$e_{x^c,p_x} = -(1 - s_x)\sigma. \tag{5.56}$$

You may wish to check out that this formula works in these three examples (with $s_x = 0.5$ and $\sigma = 1, 2, 0.5$, respectively), and Problem 5.9 asks you to show that this result is generally true. Because all these cases based on the CES utility function have a unitary income elasticity, the own-price elasticity can be computed from the compensated price elasticity by simply adding $-s_x$ to the figure computed in Equation 5.56.

**QUERY:** Why is it that the budget share for goods other than *x* (i.e., $1 - s_x$) enters into the compensated own-price elasticities in this example?

## 5.8 CONSUMER SURPLUS

An important problem in applied welfare economics is to devise a monetary measure of the utility gains and losses that individuals experience when prices change. One use for such a measure is to place a dollar value on the welfare loss that people experience when a market is monopolized with prices exceeding marginal costs. Another application concerns measuring the welfare gains that people experience when technical progress reduces the prices they pay for goods. Related applications occur in environmental economics (measuring the welfare costs of incorrectly priced resources), law and economics (evaluating the welfare costs of excess protections taken in fear of lawsuits), and public economics (measuring the excess burden of a tax). To make such calculations, economists use empirical data from studies of market demand in combination with the theory that underlies that demand. In this section we will examine the primary tools used in that process.

### 5.8.1 Consumer welfare and the expenditure function

The expenditure function provides the first component for the study of the price/welfare connection. Suppose that we wished to measure the change in welfare that an individual experiences if the price of good *x* increases from $p_x^0$ to $p_x^1$. Initially this person requires expenditures of $E(p_x^0, p_y, U_0)$ to reach a utility of $U_0$. To achieve the same utility once the price of *x* increases, he or she would require spending of at least $E(p_x^1, p_y, U_0)$. Therefore, to compensate for the price increase, this person would require a compensation (formally called a *compensating variation*[8] or CV) of

$$CV = E(p_x^1, p_y, U_0) - E(p_x^0, p_y, U_0). \tag{5.57}$$

> **[Note 8]**　Some authors define compensating variation as the amount of income that must be given to a person to increase utility from $U_1$ to $U_0$ given the new price of good $x$. Under this definition, $CV = E(p_x^1, p_y, U_0) - E(p_x^1, p_y, U_1)$. Rather than focusing on the added expenditures necessary to retain a given initial utility level as price changes, this definition focuses on the added expenditures necessary to return to the prior utility level at the new price. As suggested by the complex wording, however, these definitions are equivalent because of the way in which $U_1$ is defined — it is the utility obtainable with the old level of expenditures given the new price. That is, $E(p_x^0, p_y, U_0) \equiv E(p_x^1, p_y, U_1)$. So it is clear that the two definitions are algebraically equivalent. Some authors also look at CV from the point of view of a “social planner” who must make the required compensations for price changes. In that case, the positive CV illustrated here would be said to be negative.

This situation is shown graphically in the top panel of Figure 5.8. This figure shows the quantity of the good whose price has changed on the horizontal axis and spending on all other goods (in dollars) on the vertical axis. Initially, this person consumes the combination $x_0$, $y_0$ and obtains utility of $U_0$. When the price of *x* increases, he or she would be forced to move to combination $x_2$, $y_2$ and suffer a loss in utility. If he or she were compensated with extra purchasing power of amount CV, he or she could afford to remain on the $U_0$ indifference curve despite the price increase by choosing combination $x_1$, $y_1$. The distance CV, therefore, provides a monetary measure of how much this person needs to be compensated for the price increase.

### 5.8.2 Using the compensated demand curve to show CV

Unfortunately, individuals’ utility functions and their associated indifference curve maps are not directly observable. But we can make some headway on empirical measurement by determining how the CV amount can be shown on the compensated demand curve in the bottom panel of Figure 5.8. Shephard’s lemma shows that the compensated demand function for a good can be found directly from the expenditure function by differentiation:

![Figure 5.8](../images/chapter5/fig5-8-showing-compensating-variation.png)

*Figure 5.8　Showing Compensating Variation*

If the price of $x$ increases from $p_x^0$ to $p_x^1$, this person needs extra expenditures of CV to remain on the $U_0$ indifference curve. Integration shows that CV can also be represented by the shaded area below the compensated demand curve in panel (b).

$$x^c(p_x, p_y, U) = \frac{\partial E(p_x, p_y, U)}{\partial p_x}. \tag{5.58}$$

Hence the compensation described in Equation 5.57 can be found by integrating across a sequence of small increments to price from $p_x^0$ to $p_x^1$:

$$CV = \int_{p_x^0}^{p_x^1} \frac{\partial E(p_x, p_y, U_0)}{\partial p_x}dp_x = \int_{p_x^0}^{p_x^1} x^c(p_x, p_y, U_0)dp_x \tag{5.59}$$

while holding $p_y$ and utility constant. The integral defined in Equation 5.59 has a geometric interpretation, which is shown in the lower panel of Figure 5.8: It is the shaded area to the left of the compensated demand curve and bounded by $p_x^0$ and $p_x^1$. Thus, the welfare cost of this price increase can also be illustrated using changes in the area below the compensated demand curve.

### 5.8.3 The consumer surplus concept

There is another way to look at this issue. We can ask how much this person would be willing to pay for the right to consume all this good that he or she wanted at the market price of $p_x^0$ rather than doing without the good completely. The compensated demand curve in the bottom panel of Figure 5.8 shows that if the price of $x$ increased to $p_x^2$, this person’s consumption would decrease to zero, and he or she would require an amount of compensation equal to area $p_x^2Ap_x^0$ to accept the change voluntarily. Therefore, the right to consume $x_0$ at a price of $p_x^0$ is worth this amount to this individual. It is the extra benefit that this person receives by being able to make market transactions at the prevailing market price. This value, given by the area below the compensated demand curve and above the market price, is termed *consumer surplus*. Looked at in this way, the welfare problem caused by an increase in the price of *x* can be described as a loss in consumer surplus. When the price increases from $p_x^0$ to $p_x^1$, the consumer surplus “triangle” decreases in size from $p_x^2Ap_x^0$ to $p_x^2Bp_x^1$. As the figure makes clear, that is simply another way of describing the welfare loss represented in Equation 5.59.

### 5.8.4 Welfare changes and the Marshallian demand curve

Thus far our analysis of the welfare effects of price changes has focused on the compensated demand curve. This is in some ways unfortunate because most empirical work on demand actually estimates ordinary (Marshallian) demand curves. In this section we will show that studying changes in the area below a Marshallian demand curve may in fact be a good way to measure welfare losses.

Consider the Marshallian demand curve $x(p_x, \ldots)$ illustrated in Figure 5.9. Initially this consumer faces the price $p_x^0$ and chooses to consume $x_0$. This consumption yields a utility level of $U_0$, and the initial compensated demand curve for $x$ [i.e., $x^c(p_x, p_y, U_0)$] also passes through the point $x_0$, $p_x^0$ (which we have labeled point $A$). When price increases to $p_x^1$, the Marshallian demand for good $x$ decreases to $x_1$ (point $C$ on the demand curve), and this person’s utility also decreases to, say, $U_1$. There is another compensated demand curve associated with this lower level of utility, and it also is shown in Figure 5.9. Both the Marshallian demand curve and this new compensated demand curve pass through point $C$.

The presence of a second compensated demand curve in Figure 5.9 raises an intriguing conceptual question. Should we measure the welfare loss from the price

![Figure 5.9](../images/chapter5/fig5-9-welfare-effects-of-price-changes-and-the-marshallian-demand-curve.png)

*Figure 5.9　Welfare Effects of Price Changes and the Marshallian Demand Curve*

The usual Marshallian (nominal income constant) demand curve for good $x$ is $x(p_x, \ldots)$. Further, $x^c(\ldots, U_0)$ and $x^c(\ldots, U_1)$ denote the compensated demand curves associated with the utility levels experienced when $p_x^0$ and $p_x^1$, respectively, prevail. The area to the left of $x(p_x, \ldots)$ between $p_x^1$ and $p_x^0$ is bounded by the similar areas to the left of the compensated demand curves. Hence for small changes in price, the area to the left of the Marshallian demand curve is a good measure of welfare loss.

increase as we did in Figure 5.8 using the compensating variation (CV) associated with the initial compensated demand curve (area $p_x^1BAp_x^0$), or should we perhaps use this new compensated demand curve and measure the welfare loss as area $p_x^1CDp_x^0$? A potential rationale for using the area under the new curve would be to focus on the individual’s situation after the price increase (with utility level $U_1$). We might ask how much he or she would now be willing to pay to see the price return to its old, lower levels—a notion termed the “equivalent variation (EV)”.[9] The answer to this would be given by area $p_x^1CDp_x^0$. Therefore, the choice between which compensated demand curve to use boils down to choosing which level of utility one regards as the appropriate target for the analysis.

> **[Note 9]**　More formally, $EV = E(p_x^1, p_y, U_1) - E(p_x^0, p_y, U_0)$. Again, some authors use a different definition of EV as being the income necessary to restore utility given the old prices, that is, $EV = E(p_x^0, p_y, U_0) - E(p_x^0, p_y, U_1)$. But because $E(p_x^0, p_y, U_0) = E(p_x^1, p_y, U_1)$, these definitions are equivalent.

Luckily, the Marshallian demand curve provides a convenient compromise between these two measures. Because the size of the area between the two prices and below the Marshallian curve (area $p_x^1CAp_x^0$) is smaller than that below the compensated demand curve based on $U_0$ but larger than that below the curve based on $U_1$, it does seem an attractive middle ground. Hence this is the measure of welfare losses we will primarily use throughout this book.

**DEFINITION　Consumer surplus.** Consumer surplus is the area below the Marshallian demand curve and above market price. It shows what an individual would pay for the right to make voluntary transactions at this price. Changes in consumer surplus can be used to measure the welfare effects of price changes.

We should point out that some economists use either CV or EV to compute the welfare effects of price changes. Indeed, economists are often not clear about which measure of welfare change they are using. Our discussion in the previous section shows that if income effects are small, it really does not make much difference in any case.

**Example 5.6　Welfare Loss from a Price Increase**

These ideas can be illustrated numerically by returning to our old hamburger/soft drink example. Let’s look at the welfare consequences of an unconscionable price increase for soft drinks (good $x$) from <span>&#36;</span>1 to <span>&#36;</span>4. In Example 5.3, we found that the compensated demand for good $x$ was given by

$$x^c(p_x, p_y, V) = \frac{Vp_y^{0.5}}{p_x^{0.5}}. \tag{5.60}$$

Hence the welfare cost of the price increase is given by

$$CV = \int_1^4 x^c(p_x, p_y, V)dp_x = \int_1^4 Vp_y^{0.5}p_x^{-0.5}dp_x = 2Vp_y^{0.5}p_x^{0.5}\Big|_{p_x = 1}^{p_x = 4}. \tag{5.61}$$

If we use the values we have been assuming throughout this gastronomic feast ($V = 2$, $p_y = 4$), then

$$CV = 2 \cdot 2 \cdot 2 \cdot (4)^{0.5} - 2 \cdot 2 \cdot 2 \cdot (1)^{0.5} = 8. \tag{5.62}$$

This figure would be cut in half (to 4) if we believed that the utility level after the price increase ($V = 1$) were the more appropriate utility target for measuring compensation. If instead we had used the Marshallian demand function

$$x(p_x, p_y, I) = 0.5Ip_x^{-1}, \tag{5.63}$$

the loss would be calculated as

$$\text{loss} = \int_1^4 x(p_x, p_y, I)dp_x = \int_1^4 0.5Ip_x^{-1}dp_x = 0.5I\ln p_x\Big|_1^4. \tag{5.64}$$

Thus, with $I = 8$, this loss is

$$\text{loss} = 4\ln(4) - 4\ln(1) = 4\ln(4) = 4(1.39) = 5.55, \tag{5.65}$$

which seems a reasonable compromise between the two alternative measures based on the compensated demand functions.

**QUERY:** In this problem, none of the demand curves has a finite price at which demand goes to precisely zero. How does this affect the computation of total consumer surplus? Does this affect the types of welfare calculations made here?

## 5.9 REVEALED PREFERENCE AND THE SUBSTITUTION EFFECT

The principal unambiguous prediction that can be derived from the utility-maximization model is that the slope (or price elasticity) of the compensated demand curve is negative. We have shown this result in two related ways. The first proof was based on the quasi-concavity of utility functions, that is, because any indifference curve must exhibit a diminishing *MRS*, any change in a price will induce a quantity change in the opposite direction when moving along that indifference curve. A second proof derives from Shephard’s lemma—because the expenditure function is concave in prices, the compensated demand function (which is the derivative of the expenditure function) must have a negative slope. Again utility is held constant in this calculation as one argument in the expenditure function. To some economists, the reliance on a hypothesis about an unobservable utility function represented a weak foundation on which to base a theory of demand. An alternative approach, which leads to the same result, was first proposed by Paul Samuelson in the late 1940s.[10] This approach, which Samuelson termed the theory of revealed preference, defines a principle of rationality that is based on observed reactions to differing budget constraints and then uses this principle to approximate an individual’s utility function. In this sense, a person who follows Samuelson’s principle of rationality behaves as if he or she were maximizing a proper utility function and exhibits a negative substitution effect. Because Samuelson’s approach provides additional insights into our model of consumer choice, we will briefly examine it here.

> **[Note 10]**　Paul A. Samuelson, *Foundations of Economic Analysis* (Cambridge, MA: Harvard University Press, 1947).

![Figure 5.10](../images/chapter5/fig5-10-revealed-preference-rationality.png)

*Figure 5.10　Demonstration of the Principle of Rationality in the Theory of Revealed Preference*

With income $I_1$ the individual can afford both points $A$ and $B$. If $A$ is selected, then $A$ is revealed preferred to $B$. It would be irrational for $B$ to be revealed preferred to $A$ in some other price–income configuration.

### 5.9.1 Graphical approach

The principle of rationality in the theory of revealed preference is as follows: Consider two bundles of goods, $A$ and $B$. If, at some prices and income level, the individual can afford both $A$ and $B$ but chooses $A$, we say that $A$ has been “revealed preferred” to $B$. The principle of rationality states that under any different price–income arrangement, $B$ can never be revealed preferred to $A$. If $B$ is in fact chosen at another price–income configuration, it must be because the individual could not afford $A$. The principle is illustrated in Figure 5.10. Suppose that, when the budget constraint is given by $I_1$, point $A$ is chosen even though $B$ also could have been purchased. Then $A$ has been revealed preferred to $B$. If, for some other budget constraint, $B$ is in fact chosen, then it must be a case such as that represented by $I_2$, where $A$ could not have been bought. If $B$ were chosen when the budget constraint is $I_3$, this would be a violation of the principle of rationality because, with $I_3$, both $A$ and $B$ can be bought. With budget constraint $I_3$, it is likely that some point other than either $A$ or $B$ (say, $C$) will be bought. Notice how this principle uses observable reactions to alternative budget constraints to rank commodity bundles rather than assuming the existence of a utility function itself. Also notice how the principle offers a glimpse of why indifference curves are convex. Now we turn to a formal proof.

### 5.9.2 Revealed preference and the negativity of the substitution effect

Suppose that an individual is indifferent between two bundles, $C$ (composed of $x_C$ and $y_C$) and $D$ (composed of $x_D$ and $y_D$). Let $p_x^C, p_y^C$ be the prices at which bundle $C$ is chosen and $p_x^D, p_y^D$ the prices at which bundle $D$ is chosen.

Because the individual is indifferent between $C$ and $D$, it must be the case that when $C$ was chosen, $D$ cost at least as much as $C$:

$$p_x^C x_C + p_y^C y_C \le p_x^C x_D + p_y^C y_D. \tag{5.66}$$

A similar statement holds when $D$ is chosen:

$$p_x^D x_D + p_y^D y_D \le p_x^D x_C + p_y^D y_C. \tag{5.67}$$

Rewriting these equations gives

$$p_x^C(x_C - x_D) + p_y^C(y_C - y_D) \le 0, \tag{5.68}$$

$$p_x^D(x_D - x_C) + p_y^D(y_D - y_C) \le 0. \tag{5.69}$$

Adding these together yields

$$(p_x^C - p_x^D)(x_C - x_D) + (p_y^C - p_y^D)(y_C - y_D) \le 0. \tag{5.70}$$

Now suppose that only the price of $x$ changes; assume that $p_y^C = p_y^D$. Then

$$(p_x^C - p_x^D)(x_C - x_D) \le 0. \tag{5.71}$$

But Equation 5.71 says that price and quantity move in the opposite direction when utility is held constant (remember, bundles $C$ and $D$ are equally attractive). This is precisely a statement about the nonpositive nature of the substitution effect:

$$\frac{\partial x^c(p_x, p_y, V)}{\partial p_x} = \frac{\partial x}{\partial p_x}\bigg|_{U = \text{constant}} \le 0. \tag{5.72}$$

We have arrived at the result by an approach that does not require the existence of a quasi-concave utility function.

## SUMMARY

In this chapter, we used the utility-maximization model to study how the quantity of a good that an individual chooses responds to changes in income or to changes in that good’s price. The final result of this examination is the derivation of the familiar downward-sloping demand curve. In arriving at that result, however, we have drawn a wide variety of insights from the general economic theory of choice.

- Proportional changes in all prices and income do not shift the individual’s budget constraint and therefore do not change the quantities of goods chosen. In formal terms, demand functions are homogeneous of degree 0 in all prices and income.
- When purchasing power changes (i.e., when income increases with prices remaining unchanged), budget constraints shift and individuals will choose new commodity bundles. For normal goods, an increase in purchasing power causes more to be chosen. In the case of inferior goods, however, an increase in purchasing power causes less to be purchased. Hence the sign of $\partial x_i/\partial I$ could be either positive or negative, although $\partial x_i/\partial I \ge 0$ is the most common case.
- A decrease in the price of a good causes substitution and income effects that, for a normal good, cause more of the good to be purchased. For inferior goods, however, substitution and income effects work in opposite directions, and no unambiguous prediction is possible.
- Similarly, an increase in price induces both substitution and income effects that, in the normal case, cause less to be demanded. For inferior goods the net result is again ambiguous.
- Marshallian demand curves represent two-dimensional depictions of demand functions for which only the own-price varies—other prices and income are held constant. Changes in these other variables will usually shift the position of the demand curve. The sign of the slope of the Marshallian demand curve $\left(\frac{\partial x(p_x, p_y, I)}{\partial p_x}\right)$ is theoretically ambiguous because substitution and income effects may work in opposite directions. The Slutsky equation permits a formal study of this ambiguity.
- Compensated (or Hicksian) demand functions show how quantities demanded are functions of all prices and utility. The compensated demand function for a good can be generated by partially differentiating the expenditure function with respect to that good’s price (Shephard’s lemma).
- Compensated (or Hicksian) demand curves represent two-dimensional depictions of compensated demand functions for which only the own-price varies—other prices and utility are held constant. The sign of the slope of the compensated demand curve $\left(\frac{\partial x^c(p_x, p_y, U)}{\partial p_x}\right)$ is unambiguously negative because of the quasi-concavity of utility functions or the related concavity of the expenditure function.
- Demand elasticities are often used in empirical work to summarize how individuals react to changes in prices and income. The most important such elasticity is the (own-) price elasticity of demand, $e_{x, p_x}$. This measures the proportionate change in quantity in response to a 1 percent change in price. A similar elasticity can be defined for movements along the compensated demand curve.
- There are many relationships among demand elasticities. Some of the more important ones are (1) own-price elasticities determine how a price change affects total spending on a good; (2) substitution and income effects can be summarized by the Slutsky equation in elasticity form; and (3) various aggregation relations hold among elasticities—these show how the demands for different goods are related.
- Welfare effects of price changes can be measured by changing areas below either compensated or Marshallian demand curves. Such changes affect the size of the consumer surplus that individuals receive from being able to make market transactions.
- The negativity of the substitution effect is the most basic conclusion from demand theory. This result can be shown using revealed preference theory and so does not require assuming the existence of a utility function.

## PROBLEMS

**5.1**

Thirsty Ed drinks only pure spring water, but he can purchase it in two different-sized containers: 0.75 liter and 2 liter. Because the water itself is identical, he regards these two “goods” as perfect substitutes.

a. Assuming Ed’s utility depends only on the quantity of water consumed and that the containers themselves yield no utility, express this utility function in terms of quantities of 0.75-liter containers ($x$) and 2-liter containers ($y$).

b. State Ed’s demand function for $x$ in terms of $p_x, p_y$, and $I$.

c. Graph the demand curve for $x$, holding $I$ and $p_y$ constant.

d. How do changes in $I$ and $p_y$ shift the demand curve for $x$?

e. What would the compensated demand curve for $x$ look like in this situation?

**5.2**

David gets <span>&#36;</span>3 per week as an allowance to spend any way he pleases. Because he likes only peanut butter and jelly sandwiches, he spends the entire amount on peanut butter (at <span>&#36;</span>0.05 per ounce) and jelly (at <span>&#36;</span>0.10 per ounce). Bread is provided free of charge by a concerned neighbor. David is a particular eater and makes his sandwiches with exactly 1 ounce of jelly and 2 ounces of peanut butter. He is set in his ways and will never change these proportions.

a. How much peanut butter and jelly will David buy with his <span>&#36;</span>3 allowance in a week?

b. Suppose the price of jelly were to increase to <span>&#36;</span>0.15 an ounce. How much of each commodity would be bought?

c. By how much should David’s allowance be increased to compensate for the increase in the price of jelly in part (b)?

d. Graph your results in parts (a) to (c).

e. In what sense does this problem involve only a single commodity, peanut butter and jelly sandwiches? Graph the demand curve for this single commodity.

f. Discuss the results of this problem in terms of the income and substitution effects involved in the demand for jelly.

**5.3**

As defined in Chapter 3, a utility function is homothetic if any straight line through the origin cuts all indifference curves at points of equal slope: The *MRS* depends on the ratio $y/x$.

a. Prove that, in this case, $\partial x/\partial I$ is constant.

b. Prove that if an individual’s tastes can be represented by a homothetic indifference map then price and quantity must move in opposite directions; that is, prove that Giffen’s paradox cannot occur.

**5.4**

As in Example 5.1, assume that utility is given by

$$\text{utility} = U(x, y) = x^{0.3}y^{0.7}.$$

a. Use the uncompensated demand functions given in Example 5.1 to compute the indirect utility function and the expenditure function for this case.

b. Use the expenditure function calculated in part (a) together with Shephard’s lemma to compute the compensated demand function for good $x$.

c. Use the results from part (b) together with the uncompensated demand function for good $x$ to show that the Slutsky equation holds for this case.

**5.5**

Suppose the utility function for goods $x$ and $y$ is given by

$$\text{utility} = U(x, y) = xy + y.$$

a. Calculate the uncompensated (Marshallian) demand functions for $x$ and $y$, and describe how the demand curves for $x$ and $y$ are shifted by changes in $I$ or the price of the other good.

b. Calculate the expenditure function for $x$ and $y$.

c. Use the expenditure function calculated in part (b) to compute the compensated demand functions for goods $x$ and $y$. Describe how the compensated demand curves for $x$ and $y$ are shifted by changes in income or by changes in the price of the other good.

**5.6**

Over a 3-year period, an individual exhibits the following consumption behavior:

![Consumption behavior over three years](../images/chapter5/table5-6-consumption-revealed-preference.png)

<!-- 原书该表为习题 5.6 内嵌小表，截图无标题横幅；下列 caption/label 为底稿补写。
\caption{Consumption behavior over three years}
\label{tab:consumption-revealed-preference}
\begin{tabular}{lcccc}
 & $p_x$ & $p_y$ & $x$ & $y$ \\ \hline
Year 1 & 3 & 3 & 7 & 4 \\
Year 2 & 4 & 2 & 6 & 6 \\
Year 3 & 5 & 1 & 7 & 3 \\
\hline
\end{tabular}
-->

Is this behavior consistent with the principles of revealed preference theory?

**5.7**

Suppose that a person regards ham and cheese as pure complements—he or she will always use one slice of ham in combination with one slice of cheese to make a ham and cheese sandwich. Suppose also that ham and cheese are the only goods that this person buys and that bread is free.

a. If the price of ham is equal to the price of cheese, show that the own-price elasticity of demand for ham is $-0.5$ and that the cross-price elasticity of demand for ham with respect to the price of cheese is also $-0.5$.

b. Explain why the results from part (a) reflect only income effects, not substitution effects. What are the compensated price elasticities in this problem?

c. Use the results from part (b) to show how your answers to part (a) would change if a slice of ham cost twice the price of a slice of cheese.

d. Explain how this problem could be solved intuitively by assuming this person consumes only one good—a ham and cheese sandwich.

**5.8**

Show that the share of income spent on a good $x$ is $s_x = \frac{d \ln E}{d \ln p_x}$, where $E$ is total expenditure.

## ANALYTICAL PROBLEMS

**5.9　Share elasticities**

In the Extensions to Chapter 4 we showed that most empirical work in demand theory focuses on income shares. For any good $x$, the income share is defined as $s_x = p_xx/I$. In this problem we show that most demand elasticities can be derived from corresponding share elasticities.

a. Show that the elasticity of a good’s budget share with respect to income $\left(e_{s_x, I} = \partial s_x/\partial I \cdot I/s_x\right)$ is equal to $e_{x, I} - 1$. Interpret this conclusion with a few numerical examples.

b. Show that the elasticity of a good’s budget share with respect to its own price $\left(e_{s_x, p_x} = \partial s_x/\partial p_x \cdot p_x/s_x\right)$ is equal to $e_{x, p_x} + 1$. Again, interpret this finding with a few numerical examples.

c. Use your results from part (b) to show that the “expenditure elasticity” of good $x$ with respect to its own price $\left[e_{p_x \cdot x, p_x} = \partial(p_x \cdot x)/\partial p_x \cdot 1/x\right]$ is also equal to $e_{x, p_x} + 1$.

d. Show that the elasticity of a good’s budget share with respect to a change in the price of some other good $\left(e_{s_x, p_y} = \partial s_x/\partial p_y \cdot p_y/s_x\right)$ is equal to $e_{x, p_y}$.

e. In the Extensions to Chapter 4 we showed that with a CES utility function, the share of income devoted to good $x$ is given by $s_x = 1/(1 + p_y^k p_x^{-k})$, where $k = \delta/(\delta - 1) = 1 - \sigma$. Use this share equation to prove Equation 5.56: $e_{x, p_x}^c = -(1 - s_x)\sigma$.

**5.10　More on elasticities**

Part (e) of Problem 5.9 has a number of useful applications because it shows how price responses depend ultimately on the underlying parameters of the utility function. Specifically, use that result together with the Slutsky equation in elasticity terms to show:

a. In the Cobb–Douglas case $(\sigma = 1)$, the following relationship holds between the own-price elasticities of $x$ and $y$: $e_{x, p_x} + e_{y, p_y} = -2$.

b. If $\sigma > 1$, then $e_{x, p_x} + e_{y, p_y} < -2$, and if $\sigma < 1$, then $e_{x, p_x} + e_{y, p_y} > -2$. Provide an intuitive explanation for this result.

c. How would you generalize this result to cases of more than two goods? Discuss whether such a generalization would be especially meaningful.

**5.11　Aggregation of elasticities for many goods**

The three aggregation relationships presented in this chapter can be generalized to any number of goods. This problem asks you to do so. We assume that there are $n$ goods and that the share of income devoted to good $i$ is denoted by $s_i$. We also define the following elasticities:

$$e_{i, I} = \frac{\partial x_i}{\partial I} \cdot \frac{I}{x_i},$$

$$e_{i, j} = \frac{\partial x_i}{\partial p_j} \cdot \frac{p_j}{x_i}.$$

Use this notation to show:

a. Homogeneity: $\sum_{j=1}^{n} e_{i, j} + e_{i, I} = 0$.

b. Engel aggregation: $\sum_{i=1}^{n} s_i e_{i, I} = 1$.

c. Cournot aggregation: $\sum_{i=1}^{n} s_i e_{i, j} = -s_j$.

**5.12　Quasi-linear utility (revisited)**

Consider a simple quasi-linear utility function of the form $U(x, y) = x + \ln y$.

a. Calculate the income effect for each good. Also calculate the income elasticity of demand for each good.

b. Calculate the substitution effect for each good. Also calculate the compensated own-price elasticity of demand for each good.

c. Show that the Slutsky equation applies to this function.

d. Show that the elasticity form of the Slutsky equation also applies to this function. Describe any special features you observe.

e. A modest generalization of this quasi-linear utility function is given by $U(x, y) = x + f(y)$, where $f' > 0$, $f'' < 0$. How, if at all, would the results from parts a–d differ if this general function were used instead of $\ln y$ in the utility function?

**5.13　The almost ideal demand system**

The general form for the expenditure function of the almost ideal demand system (AIDS) is given by

$$\ln E(p_1, \ldots, p_n, U) = a_0 + \sum_{i=1}^{n}\alpha_i\ln p_i + \frac{1}{2}\sum_{i=1}^{n}\sum_{j=1}^{n}\gamma_{ij}\ln p_i\ln p_j + U\beta_0\prod_{i=1}^{k}p_k^{\beta_k}.$$

For analytical ease, assume that the following restrictions apply:

$$\gamma_{ij} = \gamma_{ji},\quad \sum_{i=1}^{n}\alpha_i = 1,\quad \text{and}\quad \sum_{j=1}^{n}\gamma_{ij} = \sum_{k=1}^{n}\beta_k = 0.$$

a. Derive the AIDS functional form for a two-goods case.

b. Given the previous restrictions, show that this expenditure function is homogeneous of degree 1 in all prices. This, along with the fact that this function resembles closely the actual data, makes it an “ideal” function.

c. Using the fact that $s_x = \frac{d \ln E}{d \ln p_x}$ (see Problem 5.8), calculate the income share of each of the two goods.

**5.14　Price indifference curves**

Price indifference curves are iso-utility curves with the prices of two goods on the X- and Y-axes, respectively. Thus, they have the following general form: $(p_1, p_2) \mid v(p_1, p_2, I) = v_0$.

a. Derive the formula for the price indifference curves for the Cobb–Douglas case with $\alpha = \beta = 0.5$. Sketch one of them.

b. What does the slope of the curve show?

c. What is the direction of increasing utility in your graph?

## BEHAVIORAL PROBLEMS

**5.15　The multi-self model**

Many of the topics in behavioral economics can be approached using a simple model that pictures economic decision makers as having multiple “selves,” each with a different utility function. Here we examine two versions of this model. In each we assume that this person’s choices are dictated by one of two possible quasi-linear utility functions:

(1) $U_1(x, y) = x + 2\ln y$,

(2) $U_2(x, y) = x + 3\ln y$.

a. **Decision utility:** In this model we make a distinction between the utility function that the person uses to make decisions—function (1)—and the function that determines the utility he or she actually experiences—function (2). These functions may differ for a variety of reasons such as lack of information about good $y$ or (in a two period setting) an unwillingness to change from past behavior. Whatever the cause, the divergence between the two concepts can lead to welfare losses. To see this, assume that $p_x = p_y = 1$ and $I = 10$.

i. What consumption choices will this person make using his or her decision utility function?

ii. What will be the loss of experienced utility if this person makes the choice specified in part i?

iii. How much of a subsidy would have to be given to good $y$ purchases if this person is to be encouraged to consume commodity bundle that actually maximizes experienced utility (remember, this person still maximizes decision utility in his or her decision making)?

iv. We know from the lump sum principle that an income transfer could achieve the utility level specified in part iii at a cost lower than subsidizing good $y$. Show this and then discuss whether this might not be a socially preferred solution to the problem.

b. **Preference uncertainty:** In this version of the multi-self model, the individual recognizes that he or she might experience either of the two utility functions in the future but does not know which will prevail. One possible solution to this problem is to assume either is equally likely, so make consumption choices that maximize $U(x, y) = x + 2.5\ln y$.

i. What commodity bundle will this person choose?

ii. Given the choice in part i what utility losses will be experienced once this person discovers his or her “true” preferences?

iii. How much would this person pay to gather information about his or her future preferences before making the consumption choices?

(Note: The distinction between decision utility and experienced utility is examined extensively in Chetty, 2015).

## SUGGESTIONS FOR FURTHER READING

Chetty, Raj. “Behavioral Economics and Public Policy: A Pragmatic Perspective.” *American Economic Review* (May 2015): 1–33.

　　*Provides a consistent theoretical framework for much of the literature on behavioral economics. Also describes several empirical examples that make use of modern “big data” techniques.*

Cook, P. J. “A ‘One Line’ Proof of the Slutsky Equation.” *American Economic Review* 62 (March 1972): 139.

　　*Clever use of duality to derive the Slutsky equation; uses the same method as in Chapter 5 but with rather complex notation.*

Fisher, F. M., and K. Shell. *The Economic Theory of Price Indices.* New York: Academic Press, 1972.

　　*Complete, technical discussion of the economic properties of various price indexes; describes “ideal” indexes based on utility-maximizing models in detail.*

Luenberger, D. G. *Microeconomic Theory.* New York: McGraw Hill, 1992.

　　*Pages 147–151 provide a concise summary of how to state the Slutsky equations in matrix notation.*

Mas-Colell, Andreu, Michael D. Whinston, and Jerry R. Green. *Microeconomic Theory.* New York: Oxford University Press, 1995.

　　*Chapter 3 covers much of the material in this chapter at a somewhat higher level. Section I on measurement of the welfare effects of price changes is especially recommended.*

Samuelson, Paul A. *Foundations of Economic Analysis.* Cambridge, MA: Harvard University Press, 1947, chapter 5.

　　*Provides a complete analysis of substitution and income effects. Also develops the revealed preference notion.*

Silberberg, E., and W. Suen. *The Structure of Economics: A Mathematical Analysis*, 3rd ed. Boston: Irwin/McGraw-Hill, 2001.

　　*Provides an extensive derivation of the Slutsky equation and a lengthy presentation of elasticity concepts.*

Sydsaetter, K., A. Strom, and P. Berck. *Economist’s Mathematical Manual.* Berlin, Germany: Springer-Verlag, 2003.

　　*Provides a compact summary of elasticity concepts. The coverage of elasticity of substitution notions is especially complete.*

Varian, H. *Microeconomic Analysis*, 3rd ed. New York: W. W. Norton, 1992.

　　*Formal development of preference notions. Extensive use of expenditure functions and their relationship to the Slutsky equation. Also contains a nice proof of Roy’s identity.*

## EXTENSIONS: DEMAND CONCEPTS AND THE EVALUATION OF PRICE INDICES

In Chapters 4 and 5 we introduced a number of related demand concepts, all of which were derived from the underlying model of utility maximization. Relationships among these various concepts are summarized in Figure E5.1. We have already looked at most of the links in the table formally. We have not yet discussed the mathematical relationship between indirect utility functions and Marshallian demand functions (Roy’s identity), and we will do that below. All the entries in the table make clear that there are many ways to learn something about the relationship between individuals’ welfare and the prices they face. In this extension we will explore some of these approaches. Specifically, we will look at how the concepts can shed light on the accuracy of the consumer price index (CPI), the primary measure of inflation in the United States. We will also look at a few other price index concepts.

![Figure E5.1](../images/chapter5/figE5-1-relationships-among-demand-concepts.png)

*Figure E5.1　Relationships among Demand Concepts*

The CPI is a “market basket” index of the cost of living. Researchers measure the amounts that people consume of a set of goods in some base period (in the two-good case these base-period consumption levels might be denoted by $x_0$ and $y_0$) and then use current price data to compute the changing price of this market basket. Using this procedure, the cost of the market basket initially would be $I_0 = p_x^0 x_0 + p_y^0 y_0$ and the cost in period 1 would be $I_1 = p_x^1 x_0 + p_y^1 y_0$. The change in the cost of living between these two periods would then be measured by $I_1/I_0$. Although this procedure is an intuitively plausible way of measuring inflation and market basket price indices are widely used, such indices have many shortcomings.

### E5.1 Expenditure functions and substitution bias

Market basket price indices suffer from “substitution bias.” Because the indices do not permit individuals to make substitutions in the market basket in response to changes in relative prices, they will tend to overstate the welfare losses that people incur from increasing prices. This exaggeration is illustrated in Figure E5.2. To achieve the utility level $U_0$ initially requires expenditures of $E_0$, resulting in a purchase of the basket $x_0, y_0$. If $p_x/p_y$ decrease, the initial utility level can now be obtained with expenditures of $E_1$ by altering the consumption bundle to $x_1, y_1$. Computing the expenditure level needed to continue consuming $x_0, y_0$ exaggerates how much extra purchasing power this person needs to restore his or her level of well-being. Economists have extensively studied the extent of this substitution bias. Aizcorbe and Jackman (1993), for example, find that this difficulty with a market basket index may exaggerate the level of inflation shown by the CPI by approximately 0.2 percent per year.

### E5.2 Roy’s identity and new goods bias

When new goods are introduced, it takes some time for them to be integrated into the CPI. For example, Hausman (1999, 2003) states that it took more than 15 years for cell phones to appear in the index. The problem with this delay is that market basket indices will fail to reflect the welfare gains that people experience from using new goods. To measure these costs, Hausman sought to measure a “virtual” price $(p^*)$ at which the demand for, say, cell phones would be zero and then argued that the introduction of the good at its market price represented a change in consumer surplus that could be measured. Hence the author was faced with the problem of how to get from the Marshallian demand function for cell phones (which he estimated econometrically) to the expenditure function. To do so he used Roy’s identity (see Roy, 1942). Remember that the consumer’s utility-maximizing problem can be represented by the Lagrangian expression $\mathcal{L} = U(x, y) + \lambda(I - p_xx - p_yy)$. The indirect utility function arising from this maximization problem is given by $V(p_x, p_y, I)$. Applying the envelope theorem to this value function yields

$$\begin{aligned} \frac{dV(p_x, p_y, I)}{dp_x} &= \frac{\partial\mathcal{L}}{\partial p_x} = -\lambda x(p_x, p_y, I), \\ \frac{dV(p_x, p_y, I)}{dI} &= \frac{\partial\mathcal{L}}{\partial I} = \lambda. \end{aligned} \tag{i}$$

![Figure E5.2](../images/chapter5/figE5-2-substitution-bias-in-the-cpi.png)

*Figure E5.2　Substitution Bias in the CPI*

Initially expenditures are given by $E_0$, and this individual buys $x_0, y_0$. If $p_x/p_y$ decreases, utility level $U_0$ can be reached most cheaply by consuming $x_1, y_1$ and spending $E_1$. Purchasing $x_0, y_0$ at the new prices would cost more than $E_1$. Hence holding the consumption bundle constant imparts an upward bias to CPI-type computations.

These equations allow us to extract the Marshall demand function as

$$x(p_x, p_y, I) = \frac{-\partial V/\partial p_x}{\partial V/\partial I}. \tag{ii}$$

This expression is called “Roy’s identity.”

Using his estimates of the Marshallian demand function, Hausman integrated Equation ii to obtain the implied indirect utility function and then calculated its inverse, the expenditure function (check Figure E5.1 to see the logic of the process). Although this certainly is a roundabout scheme, it did yield large estimates for the gain in consumer welfare from cell phones—a present value in 1999 of more than <span>&#36;</span>100 billion. Delays in the inclusion of such goods into the CPI can therefore result in a misleading measure of consumer welfare.

### E5.3 Other complaints about the CPI

Researchers have found several other faults with the CPI as currently constructed. Most of these focus on the consequences of using incorrect prices to compute the index. For example, when the quality of a good improves, people are made better off, although this may not show up in the good’s price. Throughout the 1970s and 1980s the reliability of color television sets improved dramatically, but the price of a set did not change much. A market basket that included “one color television set” would miss this source of improved welfare. Similarly, the opening of “big box” retailers such as Costco and Home Depot during the 1990s undoubtedly reduced the prices that consumers paid for various goods. But including these new retail outlets into the sample scheme for the CPI took several years, so the index misrepresented what people were actually paying. Assessing the magnitude of error introduced by these cases where incorrect prices are used in the CPI can also be accomplished by using the various demand concepts in Figure E5.1. For a summary of this research, see Moulton (1996).

### E5.4 Exact price indices

In principle, it is possible that some of the shortcomings of price indices such as the CPI might be ameliorated by more careful attention to demand theory. If the expenditure function for the representative consumer were known, for example, it would be possible to construct an “exact” index for changes in purchasing power that would take commodity substitution into account. To illustrate this, suppose there are only two goods and we wish to know how purchasing power has changed between period 1 and period 2. If the expenditure function is given by $E(p_x, p_y, U)$, then the ratio

$$I_{1,2} = \frac{E(p_x^2, p_y^2, \bar{U})}{E(p_x^1, p_y^1, \bar{U})} \tag{iii}$$

shows how the cost of attaining the target utility level $\bar{U}$ has changed between the two periods. If, for example, $I_{1,2} = 1.04$, then we would say that the cost of attaining the utility target had increased by 4 percent. Of course, this answer is only a conceptual one. Without knowing the representative person’s utility function, we would not know the specific form of the expenditure function. But in some cases Equation iii may suggest how to proceed in index construction. Suppose, for example, that the typical person’s preferences could be represented by the Cobb–Douglas utility function $U(x, y) = x^\alpha y^{1-\alpha}$. In this case it is easy to show that the expenditure function is a generalization of the one given in Example 4.4:

$$E(p_x, p_y, U) = p_x^{\alpha}p_y^{1-\alpha}U/\alpha^{\alpha}(1 - \alpha)^{1-\alpha} = k p_x^{\alpha}p_y^{1-\alpha}U.$$

Inserting this function into Equation iii yields

$$I_{1,2} = \frac{k(p_x^2)^{\alpha}(p_y^2)^{1-\alpha}\bar{U}}{k(p_x^1)^{\alpha}(p_y^1)^{1-\alpha}\bar{U}} = \frac{(p_x^2)^{\alpha}(p_y^2)^{1-\alpha}}{(p_x^1)^{\alpha}(p_y^1)^{1-\alpha}}. \tag{iv}$$

Thus, in this case, the exact price index is a relatively simple function of the observed prices. The particularly useful feature of this example is that the utility target cancels out in the construction of the cost-of-living index (as it will anytime the expenditure function is homogeneous in utility). Notice also that the expenditure shares ($\alpha$ and $1 - \alpha$) play an important role in the index—the larger a good’s share, the more important will changes be in that good’s price in the final index.

### E5.5 Development of exact price indices

The Cobb–Douglas utility function is, of course, a simple one. Much recent research on price indices has focused on more general types of utility functions and on the discovery of the exact price indices they imply. For example, Feenstra and Reinsdorf (2000) show that the almost ideal demand system described in the Extensions to Chapter 4 implies an exact price index ($I$) that takes a “Divisia” form:

$$\ln(I) = \sum_{i=1}^{n}w_i\Delta\ln p_i \tag{v}$$

(here the $w_i$ are weights to be attached to the change in the logarithm of each good’s price). Often the weights in Equation v are taken to be the budget shares of the goods. Interestingly, this is precisely the price index implied by the Cobb–Douglas utility function in Equation iv because

$$\begin{aligned} \ln(I_{1,2}) &= \alpha\ln p_x^2 + (1 - \alpha)\ln p_y^2 \\ &\quad - \alpha\ln p_x^1 - (1 - \alpha)\ln p_y^1 \\ &= \alpha\Delta\ln p_x + (1 - \alpha)\Delta\ln p_y. \end{aligned} \tag{vi}$$

In actual applications, the weights would change from period to period to reflect changing budget shares. Similarly, changes over several periods would be “chained” together from a number of single-period price change indices.

**Changing demands for food in China**

China has one of the fastest growing economies in the world: Its GDP per capita is currently growing at a rate of approximately 8 percent per year. Chinese consumers also spend a large fraction of their incomes on food—approximately 38 percent of total expenditures in recent survey data. One implication of the rapid growth in Chinese incomes, however, is that patterns of food consumption are changing rapidly. Purchases of staples, such as rice or wheat, are declining in relative importance, whereas purchases of poultry, fish, and processed foods are growing rapidly. An article by Gould and Villarreal (2006) studies these patterns in detail using the AIDS model. They identify a variety of substitution effects across specific food categories in response to changing relative prices. Such changing patterns imply that a fixed market basket price index (such as the U.S. Consumer Price Index) would be particularly inappropriate for measuring changes in the cost of living in China and that some alternative approaches should be examined.

**References**

Aizcorbe, Ana M., and Patrick C. Jackman. “The Commodity Substitution Effect in CPI Data, 1982–91.” *Monthly Labor Review* (December 1993): 25–33.

Feenstra, Robert C., and Marshall B. Reinsdorf. “An Exact Price Index for the Almost Ideal Demand System.” *Economics Letters* (February 2000): 159–62.

Gould, Brain W., and Hector J. Villarreal. “An Assessment of the Current Structure of Food Demand in Urban China.” *Agricultural Economics* (January 2006): 1–16.

Hausman, Jerry. “Cellular Telephone, New Products, and the CPI.” *Journal of Business and Economic Statistics* (April 1999): 188–94.

Hausman, Jerry. “Sources of Bias and Solutions to Bias in the Consumer Price Index.” *Journal of Economic Perspectives* (Winter 2003): 23–44.

Moulton, Brent R. “Bias in the Consumer Price Index: What Is the Evidence?” *Journal of Economic Perspectives* (Fall 1996): 159–77.

Roy, R. *De l’utilité, contribution à la théorie des choix.* Paris: Hermann, 1942.
