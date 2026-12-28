---
title: "Chapter 9: Production Functions"
book: "Nicholson & Snyder, Microeconomic Theory: Basic Principles and Extensions, 12th Edition"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\中级微观经济学\\英文教材\\(Walter_Nicholson;_Christopher_M._Snyder)_Microeconomic_Theory_Basic_Principles_and_Extensions_12th_Edition.pdf"
pdf_pages: "321-348"
printed_pages: "297-324"
transcribed: "2026-12-25"
---

# Chapter 9　Production Functions

The principal activity of any firm is to turn inputs into outputs. Because economists are interested in the choices the firm makes in accomplishing this goal, but wish to avoid discussing many of the engineering intricacies involved, they have chosen to construct an abstract model of production. In this model the relationship between inputs and outputs is formalized by a production function of the form

$$q = f(k, l, m, \ldots), \tag{9.1}$$

where $q$ represents the firm's output of a particular good during a period,[1] $k$ represents the machine (i.e., capital) usage during the period, $l$ represents hours of labor input, $m$ represents raw materials used,[2] and the notation indicates the possibility of other variables affecting the production process. Equation 9.1 is assumed to provide, for any conceivable set of inputs, the engineer's solution to the problem of how best to combine those inputs to get output.

> **[Note 1]**　Here we use a lowercase $q$ to represent one firm's output. We reserve the uppercase $Q$ to represent total output in a market. Generally, we assume that a firm produces only one output. Issues that arise in multiproduct firms are discussed in a few footnotes and problems.

> **[Note 2]**　In empirical work, raw material inputs often are disregarded, and output, $q$, is measured in terms of “value added.”

## 9.1 MARGINAL PRODUCTIVITY

In this section we look at the change in output brought about by a change in one of the productive inputs. For the purposes of this examination (and indeed for most of the purposes of this book), it will be more convenient to use a simplified production function defined as follows.

**DEFINITION　Production function.** The firm's production function for a particular good, $q$,

$$q = f(k, l), \tag{9.2}$$

shows the maximum amount of the good that can be produced using alternative combinations of capital ($k$) and labor ($l$).

Of course, most of our analysis will hold for any two inputs to the production process we might wish to examine. The terms *capital* and *labor* are used only for convenience. Similarly, it would be a simple matter to generalize our discussion to cases involving more than two inputs; occasionally, we will do so. For the most part, however, limiting the discussion to two inputs will be helpful because we can show these inputs on two-dimensional graphs.

### 9.1.1 Marginal physical product

To study variation in a single input, we define marginal physical product as follows.

**DEFINITION　Marginal physical product.** The *marginal physical product* of an input is the additional output that can be produced by using one more unit of that input while holding all other inputs constant. Mathematically,

$$\begin{aligned}\text{marginal physical product of capital} &= MP_k = \frac{\partial q}{\partial k} = f_k,\\ \text{marginal physical product of labor} &= MP_l = \frac{\partial q}{\partial l} = f_l.\end{aligned}\tag{9.3}$$

Notice that the mathematical definitions of marginal product use partial derivatives, thereby properly reflecting the fact that all other input usage is held constant while the input of interest is being varied. For example, consider a farmer hiring one more laborer to harvest the crop but holding all other inputs constant. The extra output this laborer produces is that farmhand's marginal physical product, measured in physical quantities, such as bushels of wheat, crates of oranges, or heads of lettuce. We might observe, for example, that 50 workers on a farm are able to produce 100 bushels of wheat per year, whereas 51 workers, with the same land and equipment, can produce 102 bushels. The marginal physical product of the 51st worker is then 2 bushels per year.

### 9.1.2 Diminishing marginal productivity

We might expect that the marginal physical product of an input depends on how much of that input is used. Labor, for example, cannot be added indefinitely to a given field (while keeping the amount of equipment, fertilizer, and so forth fixed) without eventually exhibiting some deterioration in its productivity. Mathematically, the assumption of diminishing marginal physical productivity is an assumption about how second-order partial derivatives of the production function behave in the limit:

$$\begin{aligned}\frac{\partial MP_k}{\partial k} &= \frac{\partial^2 f}{\partial k^2} = f_{kk} < 0 \quad \text{for high enough } k;\\ \frac{\partial MP_l}{\partial l} &= \frac{\partial^2 f}{\partial l^2} = f_{ll} < 0 \quad \text{for high enough } l.\end{aligned}\tag{9.4}$$

The assumption of diminishing marginal productivity was originally proposed by the nineteenth-century economist Thomas Malthus, who worried that rapid increases in population would result in lower labor productivity. His gloomy predictions for the future of humanity led economics to be called the “dismal science.” But the mathematics of the production function suggests that such gloom may be misplaced. Changes in the marginal productivity of labor over time depend not only on how labor input is growing but also on changes in other inputs, such as capital. That is, we must also be concerned with $\partial MP_l/\partial k = f_{lk}$. In most cases, $f_{lk} > 0$, thus, declining labor productivity as both $l$ and $k$ increase is not a foregone conclusion. Indeed, it appears that labor productivity has risen significantly since Malthus' time, primarily because increases in capital inputs (along with technical improvements) have offset the impact of decreasing marginal productivity alone.

### 9.1.3 Average physical productivity

In common usage, the term *labor productivity* often means *average productivity*. When it is said that a certain industry has experienced productivity increases, this is taken to mean that output per unit of labor input has increased. Although the concept of average productivity is not nearly as important in theoretical economic discussions as marginal productivity is, it receives a great deal of attention in empirical discussions. Because average productivity is easily measured (say, as so many bushels of wheat per labor-hour input), it is often used as a measure of efficiency. We define the average product of labor ($AP_l$) to be

$$AP_l = \frac{\text{output}}{\text{labor input}} = \frac{q}{l} = \frac{f(k, l)}{l}. \tag{9.5}$$

Notice that $AP_l$ also depends on the level of capital used. This observation will prove to be important when we examine the measurement of technical change at the end of this chapter.

**Example 9.1　A Two-Input Production Function**

Suppose the production function for flyswatters during a particular period can be represented by

$$q = f(k, l) = 600k^2l^2 - k^3l^3. \tag{9.6}$$

To construct the marginal and average productivity functions of labor ($l$) for this function, we must assume a particular value for the other input, capital ($k$). Suppose $k = 10$. Then the production function is given by

$$q = 60{,}000l^2 - 1{,}000l^3. \tag{9.7}$$

**Marginal product.** The marginal productivity function (when $k = 10$) is given by

$$MP_l = \frac{\partial q}{\partial l} = 120{,}000l - 3{,}000l^2, \tag{9.8}$$

which diminishes as $l$ increases, eventually becoming negative. This implies that $q$ reaches a maximum value. Setting $MP_l$ equal to 0,

$$120{,}000l - 3{,}000l^2 = 0, \tag{9.9}$$

yields $40l = l^2$ or $l = 40$ as the point at which $q$ reaches its maximum value. Labor input beyond 40 units per period actually reduces total output. For example, when $l = 40$, Equation 9.7 shows that $q = 32$ million flyswatters, whereas when $l = 50$, production of flyswatters amounts to only 25 million.

**Average product.** To find the average productivity of labor in flyswatter production, we divide $q$ by $l$, still holding $k = 10$:

$$AP_l = \frac{q}{l} = 60{,}000l - 1{,}000l^2. \tag{9.10}$$

Again, this is an inverted parabola that reaches its maximum value when

$$\frac{\partial AP_l}{\partial l} = 60{,}000 - 2{,}000l = 0, \tag{9.11}$$

which occurs when $l = 30$. At this value for labor input, Equation 9.10 shows that $AP_l = 900{,}000$, and Equation 9.8 shows that $MP_l$ is also 900,000. When $AP_l$ is at a maximum, average and marginal productivities of labor are equal.[3]

> **[Note 3]**　This result is general. Because
> $$\frac{\partial AP_l}{\partial l} = \frac{l \cdot MP_l - q}{l^2},$$
> at a maximum $l \cdot MP_l = q$ or $MP_l = AP_l$.

Notice the relationship between total output and average productivity that is illustrated by this example. Even though total production of flyswatters is greater with 40 workers (32 million) than with 30 workers (27 million), output per worker is higher in the second case. With 40 workers, each worker produces 800,000 flyswatters per period, whereas with 30 workers each worker produces 900,000. Because capital input (flyswatter presses) is held constant in this definition of productivity, the diminishing marginal productivity of labor eventually results in a declining level of output per worker.

**QUERY:** How would an increase in $k$ from 10 to 11 affect the $MP_l$ and $AP_l$ functions here? Explain your results intuitively.

## 9.2 ISOQUANT MAPS AND THE RATE OF TECHNICAL SUBSTITUTION

To illustrate possible substitution of one input for another in a production function, we use its isoquant map. Again, we study a production function of the form $q = f(k, l)$, with the understanding that “capital” and “labor” are simply convenient examples of any two inputs that might happen to be of interest. An isoquant (from *iso*, meaning “equal”) records those combinations of $k$ and $l$ that are able to produce a given quantity of output. For example, all those combinations of $k$ and $l$ that fall on the curve labeled “$q = 10$” in Figure 9.1 are capable of producing 10 units of output per period. This isoquant then records the fact that there are many alternative ways of producing 10 units of output. One way might be represented by point $A$: We would use $l_A$ and $k_A$ to produce 10 units of output. Alternatively, we might prefer to use relatively less capital and more labor and therefore would choose a point such as $B$. Hence we may define an isoquant as follows.

**DEFINITION　Isoquant.** An *isoquant* shows those combinations of $k$ and $l$ that can produce a given level of output (say, $q_0$). Mathematically, an isoquant records the set of $k$ and $l$ that satisfies

$$f(k, l) = q_0. \tag{9.12}$$

As was the case for indifference curves, there are infinitely many isoquants in the $k - l$ plane. Each isoquant represents a different level of output. Isoquants record successively higher levels of output as we move in a northeasterly direction.

![Figure 9.1](../images/chapter9/fig9-1-isoquant-map.png)

*Figure 9.1　An Isoquant Map*

*Isoquants record the alternative combinations of inputs that can be used to produce a given level of output. The slope of these curves shows the rate at which $l$ can be substituted for $k$ while keeping output constant. The negative of this slope is called the (marginal) rate of technical substitution (RTS). In the figure, the RTS is positive and diminishing for increasing inputs of labor.*

Presumably, using more of each of the inputs will permit output to increase. Two other isoquants (for $q = 20$ and $q = 30$) are shown in Figure 9.1. You will notice the similarity between an isoquant map and the individual's indifference curve map discussed in Part 2. They are indeed similar concepts because both represent “contour” maps of a particular function. For isoquants, however, the labeling of the curves is measurable—an output of 10 units per period has a quantifiable meaning. Therefore, economists are more interested in studying the shape of production functions than in examining the exact shape of utility functions.

### 9.2.1 The marginal rate of technical substitution (RTS)

The slope of an isoquant shows how one input can be traded for another while holding output constant. Examining the slope provides information about the technical possibility of substituting labor for capital. A formal definition follows.

**DEFINITION　Marginal rate of technical substitution.** The *marginal rate of technical substitution* (RTS) shows the rate at which, having added a unit of labor, capital can be decreased while holding output constant along an isoquant. In mathematical terms,

$$RTS\ (l \text{ for } k) = -\left.\frac{dk}{dl}\right|_{q = q_0}. \tag{9.13}$$

In this definition, the notation is intended as a reminder that output is to be held constant as $l$ is substituted for $k$. The particular value of this trade-off rate will depend not only on the level of output but also on the quantities of capital and labor being used. Its value depends on the point on the isoquant map at which the slope is to be measured.

### 9.2.2 RTS and marginal productivities

To examine the shape of production function isoquants, it is useful to prove the following result: The RTS (of $l$ for $k$) is equal to the ratio of the marginal physical productivity of labor ($MP_l$) to the marginal physical productivity of capital ($MP_k$). Imagine using Equation 9.12 to graph the $q_0$ isoquant. We would substitute a sequence of increasing values of $l$ and see how $k$ would have to adjust to keep output constant at $q_0$. The graph of the isoquant is really the graph of the implicit function $k(l)$ satisfying

$$q_0 = f(k(l), l). \tag{9.14}$$

Just as we did in the section on implicit functions in Chapter 2 (see in particular Equation 2.22), we can use the chain rule to differentiate Equation 9.14, giving

$$0 = f_k \frac{dk}{dl} + f_l = MP_k \frac{dk}{dl} + MP_l, \tag{9.15}$$

where the initial 0 appears because $q_0$ is being held constant; therefore, the derivative of the left side of Equation 9.14 with respect to $l$ equals 0. Rearranging Equation 9.15 gives

$$RTS\ (l \text{ for } k) = -\left.\frac{dk}{dl}\right|_{q = q_0} = \frac{MP_l}{MP_k}. \tag{9.16}$$

Hence the RTS is given by the ratio of the inputs' marginal productivities.

Equation 9.16 shows that those isoquants that we actually observe must be negatively sloped. Because both $MP_l$ and $MP_k$ will be non-negative (no firm would choose to use a costly input that reduced output), the RTS also will be positive (or perhaps zero). Because the slope of an isoquant is the negative of the RTS, any firm we observe will not be operating on the positively sloped portion of an isoquant. Although it is mathematically possible to devise production functions whose isoquants have positive slopes at some points, it would not make economic sense for a firm to opt for such input choices.

### 9.2.3 Reasons for a diminishing RTS

The isoquants in Figure 9.1 are drawn not only with a negative slope (as they should be) but also as convex curves. Along any one of the curves, the RTS is diminishing. For high ratios of $k$ to $l$, the RTS is a large positive number, indicating that a great deal of capital can be given up if one more unit of labor becomes available. On the other hand, when a lot of labor is already being used, the RTS is low, signifying that only a small amount of capital can be traded for an additional unit of labor if output is to be held constant. This assumption would seem to have some relationship to the assumption of diminishing marginal productivity. A hasty use of Equation 9.16 might lead one to conclude that an increase in $l$ accompanied by a decrease in $k$ would result in a decrease in $MP_l$, an increase in $MP_k$, and, therefore, a decrease in the RTS. The problem with this quick “proof” is that the marginal productivity of an input depends on the level of both inputs—changes in $l$ affect $MP_k$ and vice versa. It is not possible to derive a diminishing RTS from the assumption of diminishing marginal productivity alone.

To see why this is so mathematically, assume that $q = f(k, l)$ and that $f_k$ and $f_l$ are positive (i.e., the marginal productivities are positive). Assume also that $f_{kk} < 0$ and $f_{ll} < 0$ (that the marginal productivities are diminishing). To show that isoquants are convex, we would like to show that $d(RTS)/dl < 0$. Because RTS = $f_l/f_k$, we have

$$\frac{dRTS}{dl} = \frac{d(f_l/f_k)}{dl}. \tag{9.17}$$

Because $f_l$ and $f_k$ are functions of both $k$ and $l$, we must be careful in taking the derivative of this expression:

$$\frac{dRTS}{dl} = \frac{f_k(f_{ll} + f_{lk} \cdot dk/dl) - f_l(f_{kl} + f_{kk} \cdot dk/dl)}{(f_k)^2}. \tag{9.18}$$

Using the fact that $dk/dl = -f_l/f_k$ along an isoquant and Young's theorem ($f_{kl} = f_{lk}$), we have

$$\frac{dRTS}{dl} = \frac{f_k^2 f_{ll} - 2f_k f_l f_{kl} + f_l^2 f_{kk}}{(f_k)^3}. \tag{9.19}$$

Because we have assumed $f_k > 0$, the denominator of this function is positive. Hence the whole fraction will be negative if the numerator is negative. Because $f_{ll}$ and $f_{kk}$ are both assumed to be negative, the numerator definitely will be negative if $f_{kl}$ is positive. If we can assume this, we have shown that $dRTS/dl < 0$ (that the isoquants are convex).[4]

> **[Note 4]**　As we pointed out in Chapter 2, functions for which the numerator in Equation 9.19 is negative are called (strictly) quasi-concave functions.

### 9.2.4 Importance of cross-productivity effects

Intuitively, it seems reasonable that the cross-partial derivative $f_{kl} = f_{lk}$ should be positive. If workers had more capital, they would have higher marginal productivities. Although this is probably the most prevalent case, it does not necessarily have to be so. Some production functions have $f_{kl} < 0$, at least for a range of input values. When we assume a diminishing RTS (as we will throughout most of our discussion), we are therefore making a stronger assumption than simply diminishing marginal productivities for each input—specifically, we are assuming that marginal productivities diminish “rapidly enough” to compensate for any possible negative cross-productivity effects. Of course, as we shall see later, with three or more inputs, things become even more complicated.

**Example 9.2　A Diminishing RTS**

In Example 9.1, the production function for flyswatters was given by

$$q = f(k, l) = 600k^2l^2 - k^3l^3. \tag{9.20}$$

General marginal productivity functions for this production function are

$$\begin{aligned}MP_l &= f_l = \frac{\partial q}{\partial l} = 1{,}200k^2l - 3k^3l^2,\\ MP_k &= f_k = \frac{\partial q}{\partial k} = 1{,}200kl^2 - 3k^2l^3.\end{aligned}\tag{9.21}$$

Notice that each of these depends on the values of both inputs. Simple factoring shows that these marginal productivities will be positive for values of $k$ and $l$ for which $kl < 400$.

Because

$$\begin{aligned}f_{ll} &= 1{,}200k^2 - 6k^3l,\\ f_{kk} &= 1{,}200l^2 - 6kl^3,\end{aligned}\tag{9.22}$$

it is clear that this function exhibits diminishing marginal productivities for sufficiently large values of $k$ and $l$. Indeed, again by factoring each expression, it is easy to show that $f_{ll}, f_{kk} < 0$ if $kl > 200$. However, even within the range $200 < kl < 400$ where the marginal productivity relations for this function behave “normally,” this production function may not necessarily have a diminishing RTS. Cross-differentiation of either of the marginal productivity functions (Equation 9.21) yields

$$f_{kl} = f_{lk} = 2{,}400kl - 9k^2l^2, \tag{9.23}$$

which is positive only for $kl < 266$.

Therefore, the numerator of Equation 9.19 will definitely be negative for $200 < kl < 266$, but for larger-scale flyswatter factories the case is not so clear because $f_{kl}$ is negative. When $f_{kl}$ is negative, increases in labor input reduce the marginal productivity of capital. Hence the intuitive argument that the assumption of diminishing marginal productivities yields an unambiguous prediction about what will happen to the RTS ($= f_l/f_k$) as $l$ increases and $k$ decreases is incorrect. It all depends on the relative effects on marginal productivities of diminishing marginal productivities (which tend to reduce $f_l$ and increase $f_k$) and the contrary effects of cross-marginal productivities (which tend to increase $f_l$ and reduce $f_k$). Still, for this flyswatter case, it is true that the RTS is diminishing throughout the range of $k$ and $l$ where marginal productivities are positive. For cases where $266 < kl < 400$, the diminishing marginal productivities exhibited by the function are sufficient to overcome the influence of a negative value for $f_{kl}$ on the convexity of isoquants.

**QUERY:** For cases where $k = l$, what can be said about the marginal productivities of this production function? How would this simplify the numerator for Equation 9.19? How does this permit you to more easily evaluate this expression for some larger values of $k$ and $l$?

## 9.3 RETURNS TO SCALE

We now proceed to characterize production functions. A first question that might be asked about them is how output responds to increases in all inputs together. For example, suppose that all inputs were doubled: Would output double or would the relationship not be so simple? This is a question of the *returns to scale* exhibited by the production function that has been of interest to economists ever since Adam Smith intensively studied the production of pins. Smith identified two forces that came into operation when the conceptual experiment of doubling all inputs was performed. First, a doubling of scale permits a greater division of labor and specialization of function. Hence there is some presumption that efficiency might increase—production might more than double. Second, doubling of the inputs also entails some loss in efficiency because managerial overseeing may become more difficult given the larger scale of the firm. Which of these two tendencies will have a greater effect is an important empirical question.

These concepts can be defined technically as follows:

**DEFINITION　Returns to scale.** If the production function is given by $q = f(k, l)$ and if all inputs are multiplied by the same positive constant $t$ (where $t > 1$), then we classify the *returns to scale* of the production function by

![Table 9.1 Returns to Scale](../images/chapter9/table9-1-returns-to-scale.png)

<!--
\caption{Returns to Scale Classification}
\label{tab:returns-to-scale}
\begin{tabular}{ll}
Effect on Output & Returns to Scale \\ \hline
$f(tk,tl) = tf(k,l) = tq$ & Constant \\ \hline
$f(tk,tl) < tf(k,l) = tq$ & Decreasing \\ \hline
$f(tk,tl) > tf(k,l) = tq$ & Increasing
\end{tabular}
-->

*Table 9.1　Returns to Scale Classification*

In intuitive terms, if a proportionate increase in inputs increases output by the same proportion, the production function exhibits constant returns to scale. If output increases less than proportionately, the function exhibits diminishing returns to scale. And if output increases more than proportionately, there are increasing returns to scale. As we shall see, it is theoretically possible for a function to exhibit constant returns to scale for some levels of input usage and increasing or decreasing returns for other levels.[5] Often, however, economists refer to returns to scale of a production function with the implicit understanding that only a fairly narrow range of variation in input usage and the related level of output is being considered.

### 9.3.1 Constant returns to scale

There are economic reasons why a firm's production function might exhibit constant returns to scale. If the firm operates many identical plants, it may increase or decrease production simply by varying the number of them in current operation. That is, the firm can double output by doubling the number of plants it operates, and that will require it to employ precisely twice as many inputs. Empirical studies of production functions often find that returns to scale are roughly constant for the firms studied (at least around outputs close to the firms' established operating levels—the firms may exhibit increasing returns to scale as they expand to their established size). For all these reasons, the constant returns-to-scale case seems worth examining in somewhat more detail.

When a production function exhibits constant returns to scale, it meets the definition of “homogeneity” that we introduced in Chapter 2. That is, the production is homogeneous of degree 1 in its inputs because

$$f(tk, tl) = t^{1}f(k, l) = tq. \tag{9.24}$$

In Chapter 2 we showed that, if a function is homogeneous of degree $k$, its derivatives are homogeneous of degree $k - 1$. In this context this implies that the marginal productivity functions derived from a constant returns-to-scale production function are homogeneous of degree 0. That is,

$$\begin{aligned}MP_k &= \frac{\partial f(k, l)}{\partial k} = \frac{\partial f(tk, tl)}{\partial k},\\ MP_l &= \frac{\partial f(k, l)}{\partial l} = \frac{\partial f(tk, tl)}{\partial l},\end{aligned}\tag{9.25}$$

for any $t > 0$. In particular, we can let $t = 1/l$ in Equations 9.25 and get

$$\begin{aligned}MP_k &= \frac{\partial f(k/l, 1)}{\partial k},\\ MP_l &= \frac{\partial f(k/l, 1)}{\partial l}.\end{aligned}\tag{9.26}$$

That is, the marginal productivity of any input depends only on the ratio of capital to labor input, not on the absolute levels of these inputs. This fact is especially important, for example, in explaining differences in productivity among industries or across countries.

> **[Note 5]**　A local measure of returns to scale is provided by the scale elasticity, defined as
> $$e_{q,\,t} = \frac{\partial f(tk, tl)}{\partial t}\cdot \frac{t}{f(tk, tl)},$$
> where this expression is to be evaluated at $t = 1$. This parameter can, in principle, take on different values depending on the level of input usage. For some examples using this concept, see Problem 9.9.

### 9.3.2 Homothetic production functions

One consequence of Equations 9.26 is that the $RTS\ (= MP_l/MP_k)$ for any constant returns-to-scale production function will depend only on the ratio of the inputs, not on their absolute levels. That is, such a function will be homothetic (see Chapter 2)—its isoquants will be radial expansions of one another. This situation is shown in Figure 9.2. Along any ray through the origin (where the ratio $k/l$ does not change), the slopes of successively higher isoquants are identical. This property of the isoquant map will be useful to us on several occasions.

![Figure 9.2](../images/chapter9/fig9-2-homothetic-isoquant-map.png)

*Figure 9.2　Isoquant Map for a Constant Returns-to-Scale Production Function*

*Because a constant returns-to-scale production function is homothetic, the RTS depends only on the ratio of $k$ to $l$, not on the scale of production. Consequently, along any ray through the origin (a ray of constant $k/l$), the RTS will be the same on all isoquants. An additional feature is that the isoquant labels increase proportionately with the inputs.*

A simple numerical example may provide some intuition about this result. Suppose a large bread order (consisting of, say, 200 loaves) can be filled in one day by three bakers working with three ovens or by two bakers working with four ovens. Therefore, the $RTS$ of ovens for bakers is one for one—one extra oven can be substituted for one baker. If this production process exhibits constant returns to scale, two large bread orders (totaling 400 loaves) can be filled in one day, either by six bakers with six ovens or by four bakers with eight ovens. In the latter case, two ovens are substituted for two bakers, so again the $RTS$ is one for one. In constant returns-to-scale cases, expanding the level of production does not alter trade-offs among inputs; thus, production functions are homothetic.

A production function can have a homothetic indifference curve map even if it does not exhibit constant returns to scale. As we showed in Chapter 2, this property of homotheticity is retained by any monotonic transformation of a homogeneous function. Hence increasing or decreasing returns to scale can be incorporated into a constant returns-to-scale function through an appropriate transformation. Perhaps the most common such transformation is exponential. Thus, if $f(k, l)$ is a constant returns-to-scale production function, we can let

$$F(k, l) = [f(k, l)]^{\gamma}, \tag{9.27}$$

where $\gamma$ is any positive exponent. If $\gamma > 1$, then

$$F(tk, tl) = [f(tk, tl)]^{\gamma} = [tf(k, l)]^{\gamma} = t^{\gamma}[f(k, l)]^{\gamma} = t^{\gamma}F(k, l) > tF(k, l) \tag{9.28}$$

for any $t > 1$. Hence this transformed production function exhibits increasing returns to scale. The exponent $\gamma$ captures the *degree* of the increasing returns to scale. A doubling of inputs would lead to a four-fold increase in output if $\gamma = 2$ but an eight-fold increase if $\gamma = 3$. An identical proof shows that the function $F$ exhibits decreasing returns to scale for $\gamma < 1$. Because this function remains homothetic through all such transformations, we have shown that there are important cases where the issue of returns to scale can be separated from issues involving the shape of an isoquant. In these cases, changes in the returns to scale will just change the labels on the isoquants rather than their shapes. In the next section, we will look at how shapes of isoquants can be described.

### 9.3.3 The $n$-input case

The definition of returns to scale can be easily generalized to a production function with $n$ inputs. If that production function is given by

$$q = f(x_1, x_2, \ldots, x_n) \tag{9.29}$$

and if all inputs are multiplied by $t > 1$, we have

$$f(tx_1, tx_2, \ldots, tx_n) = t^{k}f(x_1, x_2, \ldots, x_n) = t^{k}q \tag{9.30}$$

for some constant $k$. If $k = 1$, the production function exhibits constant returns to scale. Decreasing and increasing returns to scale correspond to the cases $k < 1$ and $k > 1$, respectively.

The crucial part of this mathematical definition is the requirement that all inputs be increased by the same proportion, $t$. In many real-world production processes, this provision may make little economic sense. For example, a firm may have only one “boss,” and that number would not necessarily be doubled even if all other inputs were. Or the output of a farm may depend on the fertility of the soil. It may not be literally possible to double the acres planted while maintaining fertility because the new land may not be as good as that already under cultivation. Hence some inputs may have to be fixed (or at least imperfectly variable) for most practical purposes. In such cases, some degree of diminishing productivity (a result of increasing employment of variable inputs) seems likely, although this cannot properly be called “diminishing returns to scale” because of the presence of inputs that are held fixed.

## 9.4 THE ELASTICITY OF SUBSTITUTION

Another important characteristic of the production function is how “easy” it is to substitute one input for another. This is a question about the shape of a single isoquant rather than about the whole isoquant map. Along one isoquant, the rate of technical substitution will decrease as the capital–labor ratio decreases (i.e., as $k/l$ decreases); now we wish to define some parameter that measures this degree of responsiveness. If the $RTS$ does not change at all for changes in $k/l$, we might say that substitution is easy because the ratio of the marginal productivities of the two inputs does not change as the input mix changes. Alternatively, if the $RTS$ changes rapidly for small changes in $k/l$, we would say that substitution is difficult because minor variations in the input mix will have a substantial effect on the inputs' relative productivities. A scale-free measure of this responsiveness is provided by the *elasticity of substitution*, a concept we encountered informally in our discussion of CES utility functions. Here we will work on providing a more formal definition. For discrete changes, the elasticity of substitution is given by

$$\sigma = \frac{\text{percent }\Delta(k/l)}{\text{percent }\Delta RTS} = \frac{\Delta(k/l)}{k/l}\div \frac{\Delta RTS}{RTS} = \frac{\Delta(k/l)}{\Delta RTS}\cdot \frac{RTS}{k/l}. \tag{9.31}$$

More often, we will be interested in considering small changes; therefore, a modification of Equation 9.31 will be of more interest:

$$\sigma = \frac{d(k/l)}{d RTS}\cdot \frac{RTS}{k/l} = \frac{d\ln (k/l)}{d\ln RTS}. \tag{9.32}$$

The logarithmic expression follows from mathematical derivations along the lines of Example 2.2 from Chapter 2. All these equations can be collected in the following formal definition.

**DEFINITION　Elasticity of substitution.** For the production function $q = f(k, l)$, the *elasticity of substitution* ($\sigma$) measures the proportionate change in $k/l$ relative to the proportionate change in the $RTS$ along an isoquant. That is,

$$\sigma = \frac{\text{percent }\Delta(k/l)}{\text{percent }\Delta RTS} = \frac{d(k/l)}{d RTS}\cdot \frac{RTS}{k/l} = \frac{d\ln (k/l)}{d\ln RTS} = \frac{d\ln (k/l)}{d\ln (f_l/f_k)}. \tag{9.33}$$

Because along an isoquant $k/l$ and $RTS$ move in the same direction, the value of $\sigma$ is always positive. Graphically, this concept is illustrated in Figure 9.3 as a movement from point $A$ to point $B$ on an isoquant. In this movement, both the $RTS$ and the ratio $k/l$ will change; we are interested in the relative magnitude of these changes. If $\sigma$ is high, then the $RTS$ will not change much relative to $k/l$ and the isoquant will be close to linear. On the other hand, a low value of $\sigma$ implies a rather sharply curved isoquant; the $RTS$ will change by a substantial amount as $k/l$ changes. In general, it is possible that the elasticity of substitution will vary as one moves along an isoquant and as the scale of production changes. Often, however, it is convenient to assume that $\sigma$ is constant along an isoquant. If the production function is also homothetic, then—because all the isoquants are merely radial blowups—$\sigma$ will be the same along all isoquants. We will encounter such functions later in this chapter and in many of the end of chapter problems.[6]

![Figure 9.3](../images/chapter9/fig9-3-elasticity-substitution.png)

*Figure 9.3　Graphic Description of the Elasticity of Substitution*

*In moving from point $A$ to point $B$ on the $q_0$ isoquant, both the capital–labor ratio $(k/l)$ and the $RTS$ will change. The elasticity of substitution $(\sigma)$ is defined to be the ratio of these proportional changes; it is a measure of how curved the isoquant is.*

> **[Note 6]**　The elasticity of substitution can be phrased directly in terms of the production function and its derivatives in the constant returns-to-scale case as
> $$\sigma = \frac{f_k\cdot f_l}{f\cdot f_{kl}}.$$
> But this form is cumbersome. Hence usually the logarithmic definition in Equation 9.33 is easiest to apply. For a concise summary, see P. Berck and K. Sydsaeter, *Economist's Mathematical Manual* (Berlin, Germany: Springer-Verlag, 1999), chap. 5.

### 9.4.1 The $n$-input case

Generalizing the elasticity of substitution to the many-input case raises several complications. One approach is to adopt a definition analogous to Equation 9.33, that is, to define the elasticity of substitution between two inputs to be the proportionate change in the ratio of the two inputs to the proportionate change in the $RTS$ between them while holding output constant.[7] To make this definition complete, it is necessary to require that all inputs other than the two being examined be held constant. However, this latter requirement (which is not relevant when there are only two inputs) restricts the value of this potential definition. In real-world production processes, it is likely that any change in the ratio of two inputs will also be accompanied by changes in the levels of other inputs. Some of these other inputs may be complementary with the ones being changed, whereas others may be substitutes, and to hold them constant creates a rather artificial restriction. For this reason, an alternative definition of the elasticity of substitution that permits such complementarity and substitutability in the firm's cost function is generally used in the $n$-good case. Because this concept is usually measured using cost functions, we will describe it in the next chapter.

> **[Note 7]**　That is, the elasticity of substitution between input $i$ and input $j$ might be defined as
> $$\sigma_{ij} = \frac{\partial \ln (x_i/x_j)}{\partial \ln (f_j/f_i)}$$
> for movements along $f(x_1, x_2, \ldots, x_n) = q_0$. Notice that the use of partial derivatives in this definition effectively requires that all inputs other than $i$ and $j$ be held constant when considering movements along the $q_0$ isoquant.

## 9.5 FOUR SIMPLE PRODUCTION FUNCTIONS

In this section we illustrate four simple production functions, each characterized by a different elasticity of substitution. These are shown only for the case of two inputs, but generalization to many inputs is easily accomplished (see the Extensions for this chapter).

### 9.5.1 Case 1: Linear $(\sigma = \infty)$

Suppose that the production function is given by

$$q = f(k, l) = \alpha k + \beta l. \tag{9.34}$$

It is easy to show that this production function exhibits constant returns to scale: For any $t > 1$,

$$f(tk, tl) = \alpha tk + \beta tl = t(\alpha k + \beta l) = tf(k, l). \tag{9.35}$$

All isoquants for this production function are parallel straight lines with slope $-\beta/\alpha$. Such an isoquant map is pictured in Figure 9.4a. Because the $RTS$ is constant along any straight-line isoquant, the denominator in the definition of $\sigma$ (Equation 9.33) is equal to 0 and hence $\sigma$ is infinite. Although this linear production function is a useful example, it is rarely encountered in practice because few production processes are characterized by such ease of substitution. Indeed, in this case, capital and labor can be thought of as perfect substitutes for each other. An industry characterized by such a production function could use *only* capital or *only* labor, depending on these inputs' prices. It is hard to envision such a production process: Every machine needs someone to press its buttons, and every laborer requires some capital equipment, however modest.

![Figure 9.4](../images/chapter9/fig9-4-simple-production-functions.png)

*Figure 9.4　Isoquant Maps for Simple Production Functions with Various Values for $\sigma$*

*Three possible values for the elasticity of substitution are illustrated in these figures. In (a), capital and labor are perfect substitutes. In this case, the $RTS$ will not change as the capital–labor ratio changes. In (b), the fixed-proportions case, no substitution is possible. The capital–labor ratio is fixed at $\beta/\alpha$. A case of intermediate substitutability is illustrated in (c).*

### 9.5.2 Case 2: Fixed proportions $(\sigma = 0)$

Production functions characterized by $\sigma = 0$ have L-shaped isoquants as depicted in Figure 9.4b. At the corner of an L-shaped isoquant, a negligible increase in $k/l$ causes an infinite increase in $RTS$ because the isoquant changes suddenly from horizontal to vertical there. Substituting 0 for the change in $k/l$ in the numerator of the formula for $\sigma$ in Equation 9.31 and infinity for the change in $RTS$ in the denominator implies $\sigma = 0$. A firm would always operate at the corner of an isoquant. Operating anywhere else is inefficient because the same output could be produced with fewer inputs by moving along the isoquant toward the corner.

As drawn in Figure 9.4, the corners of the isoquants all lie along the same ray from the origin. This illustrates the important special case of a *fixed-proportions production function*. Because the firm always operates at the corner of some isoquant, and all isoquants line up along the same ray, it must be the case that the firm uses inputs in the fixed proportions given by the slope of this ray regardless of how much it produces.[8] The inputs are perfect complements in that, starting from the fixed proportion, an increase in one input is useless unless the other is increased as well.

The mathematical form of the fixed-proportions production function is given by

$$q = \min(\alpha k, \beta l),\quad \alpha, \beta > 0, \tag{9.36}$$

where the operator “min” means that $q$ is given by the smaller of the two values in parentheses. For example, suppose that $\alpha k < \beta l$; then $q = \alpha k$, and we would say that capital is the binding constraint in this production process. The employment of more labor would not increase output, and hence the marginal product of labor is zero; additional labor is superfluous in this case. Similarly, if $\alpha k > \beta l$, then labor is the binding constraint on output, and additional capital is superfluous. When $\alpha k = \beta l$, both inputs are fully utilized. When this happens, $k/l = \beta/\alpha$, and production takes place at a vertex on the isoquant map. If both inputs are costly, this is the only cost-minimizing place to operate. The locus of all such vertices is a straight line through the origin with a slope given by $\beta/\alpha$.[9]

> **[Note 8]**　Production functions with $\sigma = 0$ need not be fixed proportions. The other possibility is that the corners of the isoquants lie along a nonlinear curve from the origin rather than lining up along a ray.

> **[Note 9]**　With the form reflected by Equation 9.36, the fixed-proportions production function exhibits constant returns to scale because
> $$f(tk, tl) = \min(\alpha tk, \beta tl) = t\cdot \min(\alpha k, \beta l) = tf(k, l)$$
> for any $t > 1$. As before, increasing or decreasing returns can be easily incorporated into the functions by using a nonlinear transformation of this functional form—such as $[f(k, l)]^{\gamma}$, where $\gamma$ may be greater than or less than 1.

The fixed-proportions production function has a wide range of applications. Many machines, for example, require a certain number of people to run them, but any excess labor is superfluous. Consider combining capital (a lawn mower) and labor to mow a lawn. It will always take one person to run the mower, and either input without the other is not able to produce any output at all. It may be that many machines are of this type and require a fixed complement of workers per machine.[10]

### 9.5.3 Case 3: Cobb–Douglas $(\sigma = 1)$

The production function for which $\sigma = 1$, called a *Cobb–Douglas production function*,[11] provides a middle ground between the two polar cases previously discussed. Isoquants for the Cobb–Douglas case have the “normal” convex shape and are shown in Figure 9.4c. The mathematical form of the Cobb–Douglas production function is given by

$$q = f(k, l) = Ak^{\alpha}l^{\beta}, \tag{9.37}$$

where $A$, $\alpha$, and $\beta$ are all positive constants.

The Cobb–Douglas function can exhibit any degree of returns to scale, depending on the values of $\alpha$ and $\beta$. Suppose all inputs were increased by a factor of $t$. Then

$$\begin{aligned}f(tk, tl) &= A(tk)^{\alpha}(tl)^{\beta} = At^{\alpha+\beta}k^{\alpha}l^{\beta}\\ &= t^{\alpha+\beta}f(k, l).\end{aligned}\tag{9.38}$$

Hence if $\alpha + \beta = 1$, the Cobb–Douglas function exhibits constant returns to scale because output also increases by a factor of $t$. If $\alpha + \beta > 1$, then the function exhibits increasing returns to scale, whereas $\alpha + \beta < 1$ corresponds to the decreasing returns-to-scale case. It is a simple matter to show that the elasticity of substitution is 1 for the Cobb–Douglas function.[12] This fact has led researchers to use the constant returns-to-scale version of the function for a general description of aggregate production relationships in many countries.

The Cobb–Douglas function has also proved to be useful in many applications because it is linear in logarithms:

$$\ln q = \ln A + \alpha \ln k + \beta \ln l. \tag{9.39}$$

The constant $\alpha$ is then the elasticity of output with respect to capital input, and $\beta$ is the elasticity of output with respect to labor input.[13] These constants can sometimes be estimated from actual data, and such estimates may be used to measure returns to scale (by examining the sum $\alpha + \beta$) and for other purposes.

> **[Note 10]**　The lawn mower example points up another possibility, however. Presumably there is some leeway in choosing what size of lawn mower to buy. Hence before the actual purchase, the capital–labor ratio in lawn mowing can be considered variable: Any device, from a pair of clippers to a gang mower, might be chosen. Once the mower is purchased, however, the capital–labor ratio becomes fixed.

> **[Note 11]**　Named after C. W. Cobb and P. H. Douglas. See P. H. Douglas, *The Theory of Wages* (New York: Macmillan Co., 1934), pp. 132–35.

> **[Note 12]**　For the Cobb–Douglas function,
> $$RTS = \frac{f_l}{f_k} = \frac{\beta Ak^{\alpha}l^{\beta-1}}{\alpha Ak^{\alpha-1}l^{\beta}} = \frac{\beta}{\alpha}\frac{k}{l}$$
> or
> $$\ln RTS = \ln\left(\frac{\beta}{\alpha}\right) + \ln\left(\frac{k}{l}\right).$$
> Hence
> $$\sigma = \frac{\partial \ln (k/l)}{\partial \ln RTS} = 1.$$

> **[Note 13]**　See Problem 9.5.

### 9.5.4 Case 4: CES production function

A functional form that incorporates all three previous cases and allows $\sigma$ to take on other values as well is the constant elasticity of substitution (CES) production function first introduced by Arrow et al. in 1961.[14] This function is given by

$$q = f(k, l) = (k^{\rho} + l^{\rho})^{\gamma/\rho} \tag{9.40}$$

for $\rho \le 1$, $\rho \neq 0$, and $\gamma > 0$. This function closely resembles the CES utility function discussed in Chapter 3, although now we have added the exponent $\gamma/\rho$ to permit explicit introduction of returns-to-scale factors. For $\gamma > 1$ the function exhibits increasing returns to scale, whereas for $\gamma < 1$ it exhibits decreasing returns.

Direct application of the definition of $\sigma$ to this function[15] gives the important result that

$$\sigma = \frac{1}{1 - \rho}. \tag{9.41}$$

Hence the linear, fixed-proportions, and Cobb–Douglas cases correspond to $\rho = 1$, $\rho = -\infty$, and $\rho = -0$, respectively. Proof of this result for the fixed-proportions and Cobb–Douglas cases requires a limit argument.

Often the CES function is used with a distributional weight, $\alpha\ (0 \le \alpha \le 1)$, to indicate the relative significance of the inputs:

$$q = f(k, l) = [\alpha k^{\rho} + (1 - \alpha)l^{\rho}]^{\gamma/\rho}. \tag{9.42}$$

With constant returns to scale and $\rho = 0$, this function converges to the Cobb–Douglas form

$$q = f(k, l) = k^{\alpha}l^{1-\alpha}. \tag{9.43}$$

> **[Note 14]**　K. J. Arrow, H. B. Chenery, B. S. Minhas, and R. M. Solow, “Capital–Labor Substitution and Economic Efficiency,” *Review of Economics and Statistics* (August 1961): 225–50.

> **[Note 15]**　For the CES function we have
> $$RTS = \frac{f_l}{f_k} = \frac{(\gamma/\rho)\cdot q^{(\gamma-\rho)/\gamma}\cdot \rho l^{\rho-1}}{(\gamma/\rho)\cdot q^{(\gamma-\rho)/\gamma}\cdot \rho k^{\rho-1}} = \left(\frac{l}{k}\right)^{\rho-1} = \left(\frac{k}{l}\right)^{1-\rho}.$$
> Applying the definition of the elasticity of substitution then yields
> $$\sigma = \frac{\partial \ln (k/l)}{\partial \ln RTS} = \frac{1}{1-\rho}.$$
> Notice in this computation that the factor $\rho$ cancels out of the marginal productivity functions, thereby ensuring that these marginal productivities are positive even when $\rho$ is negative (as it is in many cases). This explains why $\rho$ appears in two different places in the definition of the CES function.

**Example 9.3　A Generalized Leontief Production Function**

Suppose that the production function for a good is given by

$$q = f(k, l) = k + l + 2\sqrt{kl}. \tag{9.44}$$

This function is a special case of a class of functions named for the Russian-American economist Wassily Leontief.[16] The function clearly exhibits constant returns to scale because

$$f(tk, tl) = tk + tl + 2t\sqrt{kl} = tf(k, l). \tag{9.45}$$

Marginal productivities for the Leontief function are

$$\begin{aligned}f_k &= 1 + (k/l)^{-0.5},\\ f_l &= 1 + (k/l)^{0.5}.\end{aligned}\tag{9.46}$$

Hence marginal productivities are positive and diminishing. As would be expected (because this function exhibits constant returns to scale), the $RTS$ here depends only on the ratio of the two inputs

$$RTS = \frac{f_l}{f_k} = \frac{1 + (k/l)^{0.5}}{1 + (k/l)^{-0.5}}. \tag{9.47}$$

This $RTS$ diminishes as $k/l$ falls, so the isoquants have the usual convex shape.

There are two ways you might calculate the elasticity of substitution for this production function. First, you might notice that in this special case the function can be factored as

$$q = k + l + 2\sqrt{kl} = (\sqrt{k} + \sqrt{l})^{2} = (k^{0.5} + l^{0.5})^{2}, \tag{9.48}$$

which makes clear that this function has a CES form with $\rho = 0.5$ and $\gamma = 1$. Hence the elasticity of substitution here is $\sigma = 1/(1 - \rho) = 2$.

Of course, in most cases it is not possible to do such a simple factorization. A more exhaustive approach is to apply the definition of the elasticity of substitution given in footnote 6 of this chapter:

$$\begin{aligned}\sigma = \frac{f_k f_l}{f\cdot f_{kl}} &= \frac{[1 + (k/l)^{0.5}][1 + (k/l)^{-0.5}]}{q\cdot (0.5/\sqrt{kl})}\\ &= \frac{2 + (k/l)^{0.5} + (k/l)^{-0.5}}{1 + 0.5(k/l)^{0.5} + 0.5(k/l)^{-0.5}} = 2.\end{aligned}\tag{9.49}$$

Notice that in this calculation the input ratio $(k/l)$ drops out, leaving a simple result. In other applications, one might doubt that such a fortuitous result would occur and hence doubt that the elasticity of substitution is constant along an isoquant (see Problem 9.7). But here the result that $\sigma = 2$ is intuitively reasonable because that value represents a compromise between the elasticity of substitution for this production function's linear part $(q = k + l,\ \sigma = \infty)$ and its Cobb–Douglas part $(q = 2k^{0.5}l^{0.5},\ \sigma = 1)$.

**QUERY:** What can you learn about this production function by graphing the $q = 4$ isoquant? Why does this function generalize the fixed-proportions case?

> **[Note 16]**　Leontief was a pioneer in the development of input–output analysis. In input–output analysis, production is assumed to take place with a fixed-proportions technology. The Leontief production function generalizes the fixed-proportions case. For more details see the discussion of Leontief production functions in the Extensions to this chapter.

## 9.6 TECHNICAL PROGRESS

Methods of production improve over time, and it is important to be able to capture these improvements with the production function concept. A simplified view of such progress is provided by Figure 9.5. Initially, isoquant $IQ'$ records those combinations of capital and labor that can be used to produce an output level of $q_0$. Following the development of superior production techniques, this isoquant shifts to $IQ''$. Now the same level of output can be

![Figure 9.5](../images/chapter9/fig9-5-technical-progress.png)

*Figure 9.5　Technical Progress*

*Technical progress shifts the $q_0$ isoquant, labeled $IQ'$, toward the origin. The new $q_0$ isoquant, $IQ''$, shows that a given level of output can now be produced with less input. For example, with $k_1$ units of capital it now only takes $l_1$ units of labor to produce $q_0$, whereas before the technical advance it took $l_2$ units of labor.*

produced with fewer inputs. One way to measure this improvement is by noting that with a level of capital input of, say, $k_1$, it previously took $l_2$ units of labor to produce $q_0$, whereas now it takes only $l_1$. Output per worker has risen from $q_0/l_2$ to $q_0/l_1$. But one must be careful in this type of calculation. An increase in capital input to $k_2$ would also have permitted a reduction in labor input to $l_1$ along the original $q_0$ isoquant. In this case, output per worker would also increase, although there would have been no true technical progress. Use of the production function concept can help to differentiate between these two concepts and therefore allow economists to obtain an accurate estimate of the rate of technical change.

### 9.6.1 Measuring technical progress

The first observation to be made about technical progress is that historically the rate of growth of output over time has exceeded the growth rate that can be attributed to the growth in conventionally defined inputs. Suppose that we let

$$q = A(t)f(k, l) \tag{9.50}$$

be the production function for some good (or perhaps for society’s output as a whole). The term $A(t)$ in the function represents all the influences that go into determining $q$ other than $k$ (machine-hours) and $l$ (labor-hours). Changes in $A$ over time represent technical progress. For this reason, $A$ is shown as a function of time. Presumably $dA/dt > 0$; particular levels of input of labor and capital become more productive over time.

### 9.6.2 Growth accounting

Differentiating Equation 9.50 with respect to time gives

$$\begin{aligned}\frac{dq}{dt} &= \frac{dA}{dt}\cdot f(k, l) + A\cdot\frac{df(k, l)}{dt}\\ &= \frac{dA}{dt}\cdot\frac{q}{A} + \frac{q}{f(k, l)}\left(\frac{\partial f}{\partial k}\cdot\frac{dk}{dt} + \frac{\partial f}{\partial l}\cdot\frac{dl}{dt}\right).\end{aligned} \tag{9.51}$$

Dividing by $q$ gives

$$\frac{dq/dt}{q} = \frac{dA/dt}{A} + \frac{\partial f/\partial k}{f(k, l)}\cdot\frac{dk}{dt} + \frac{\partial f/\partial l}{f(k, l)}\cdot\frac{dl}{dt} \tag{9.52}$$

or

$$\frac{dq/dt}{q} = \frac{dA/dt}{A} + \frac{\partial f}{\partial k}\cdot\frac{k}{f(k, l)}\cdot\frac{dk/dt}{k} + \frac{\partial f}{\partial l}\cdot\frac{l}{f(k, l)}\cdot\frac{dl/dt}{l}. \tag{9.53}$$

Now for any variable $x$, $(dx/dt)/x$ is the proportional rate of growth of $x$ per unit of time. We shall denote this by $G_x$.[17] Hence Equation 9.53 can be written in terms of growth rates as

$$G_q = G_A + \frac{\partial f}{\partial k}\cdot\frac{k}{f(k, l)}\cdot G_k + \frac{\partial f}{\partial l}\cdot\frac{l}{f(k, l)}\cdot G_l. \tag{9.54}$$

> **[Note 17]**　Two useful features of this definition are, first, $G_{x\cdot y} = G_x + G_y$, that is, the growth rate of a product of two variables is the sum of each one’s growth rate, and, second, $G_{x/y} = G_x - G_y$.

But

$$\frac{\partial f}{\partial k}\cdot\frac{k}{f(k, l)} = \frac{\partial q}{\partial k}\cdot\frac{k}{q} = \text{elasticity of output with respect to capital} = e_{q, k} \tag{9.55}$$

and

$$\frac{\partial f}{\partial l}\cdot\frac{l}{f(k, l)} = \frac{\partial q}{\partial l}\cdot\frac{l}{q} = \text{elasticity of output with respect to labor} = e_{q, l}. \tag{9.56}$$

Therefore, our growth equation finally becomes

$$G_q = G_A + e_{q, k}G_k + e_{q, l}G_l. \tag{9.57}$$

This shows that the rate of growth in output can be broken down into the sum of two components: growth attributed to changes in inputs ($k$ and $l$) and other “residual” growth (i.e., changes in $A$) that represents technical progress.

Equation 9.57 provides a way of estimating the relative importance of technical progress $(G_A)$ in determining the growth of output. For example, in a pioneering study of the entire U.S. economy between the years 1909 and 1949, R. M. Solow recorded the following values for the terms in the equation:[18]

> **[Note 18]**　R. M. Solow, “Technical Progress and the Aggregate Production Function,” *Review of Economics and Statistics* 39 (August 1957): 312–20.

$$\begin{aligned}G_q &= 2.75 \text{ percent per year}, & G_l &= 1.00 \text{ percent per year},\\ G_k &= 1.75 \text{ percent per year}, & e_{q, l} &= 0.65,\\ e_{q, k} &= 0.35.\end{aligned} \tag{9.58}$$

Consequently,

$$\begin{aligned}G_A &= G_q - e_{q, l}G_l - e_{q, k}G_k\\ &= 2.75 - 0.65(1.00) - 0.35(1.75)\\ &= 1.50.\end{aligned} \tag{9.59}$$

The conclusion Solow reached then was that technology advanced at a rate of 1.5 percent per year from 1909 to 1949. More than half of the growth in real output could be attributed to technical change rather than to growth in the physical quantities of the factors of production. More recent evidence has tended to confirm Solow’s conclusions about the relative importance of technical change. Considerable uncertainty remains, however, about the precise causes of such change.

**Example 9.4　Technical Progress in the Cobb–Douglas Production Function**

The Cobb–Douglas production function provides an especially easy avenue for illustrating technical progress. Assuming constant returns to scale, such a production function with technical progress might be represented by

$$q = A(t)f(k, l) = A(t)k^\alpha l^{1-\alpha}. \tag{9.60}$$

If we also assume that technical progress occurs at a constant exponential ($\theta$), then we can write $A(t) = Ae^{\theta t}$, and the production function becomes

$$q = Ae^{\theta t}k^\alpha l^{1-\alpha}. \tag{9.61}$$

A particularly easy way to study the properties of this type of function over time is to use “logarithmic differentiation”:

$$\begin{aligned}\frac{\partial\ln q}{\partial t} &= \frac{\partial\ln q}{\partial q}\cdot\frac{\partial q}{\partial t} = \frac{\partial q/\partial t}{q} = G_q = \frac{\partial[\ln A + \theta t + \alpha\ln k + (1-\alpha)\ln l]}{\partial t}\\ &= \theta + \alpha\cdot\frac{\partial\ln k}{\partial t} + (1-\alpha)\cdot\frac{\partial\ln l}{\partial t} = \theta + \alpha G_k + (1-\alpha)G_l.\end{aligned} \tag{9.62}$$

Thus, this derivation just repeats Equation 9.57 for the Cobb–Douglas case. Here the technical change factor is explicitly modeled, and the output elasticities are given by the values of the exponents in the Cobb–Douglas.

The importance of technical progress can be illustrated numerically with this function. Suppose $A = 10$, $\theta = 0.03$, $\alpha = 0.5$, and that a firm uses an input mix of $k = l = 4$. Then, at $t = 0$, output is $40\ (= 10\cdot 4^{0.5}\cdot 4^{0.5})$. After 20 years $(t = 20)$, the production function becomes

$$q = 10e^{0.03\cdot 20}k^{0.5}l^{0.5} = 10\cdot(1.82)k^{0.5}l^{0.5} = 18.2k^{0.5}l^{0.5}. \tag{9.63}$$

In year 20, the original input mix now yields $q = 72.8$. Of course, one could also have produced $q = 72.8$ in year 0, but it would have taken a lot more inputs. For example, with $k = 13.25$ and $l = 4$, output is indeed 72.8 but much more capital is used. Output per unit of labor input would increase from 10 ($q/l = 40/4$) to 18.2 ($= 72.8/4$) in either circumstance, but only the first case would have been true technical progress.

**Input-augmenting technical progress.** It is tempting to attribute the increase in the average productivity of labor in this example to, say, improved worker skills, but that would be misleading in the Cobb–Douglas case. One might just as well have said that output per unit of capital increased from 10 to 18.2 over the 20 years and attribute this increase to improved machinery.

A plausible approach to modeling improvements in labor and capital separately is to assume that the production function is

$$q = A(e^{\phi t}k)^\alpha(e^{\varepsilon t}l)^{1-\alpha}, \tag{9.64}$$

where $\phi$ represents the annual rate of improvement in capital input and $\varepsilon$ represents the annual rate of improvement in labor input. But because of the exponential nature of the Cobb–Douglas function, this would be indistinguishable from our original example:

$$q = Ae^{[\alpha\phi + (1-\alpha)\varepsilon]t}k^\alpha l^{1-\alpha} = Ae^{\theta t}k^\alpha l^{1-\alpha}, \tag{9.65}$$

where $\theta = \alpha\phi + (1-\alpha)\varepsilon$. Hence to study technical progress in individual inputs, it is necessary either to adopt a more complex way of measuring inputs that allows for improving quality or (what amounts to the same thing) to use a multi-input production function.

**QUERY:** Actual studies of production using the Cobb–Douglas tend to find $\alpha \approx 0.3$. Use this finding together with Equation 9.65 to discuss the relative importance of improving capital and labor quality to the overall rate of technical progress.

## SUMMARY

In this chapter we illustrated the ways in which economists conceptualize the production process of turning inputs into outputs. The fundamental tool is the production function, which—in its simplest form—assumes that output per period ($q$) is a simple function of capital and labor inputs during that period, $q = f(k, l)$. Using this starting point, we developed several basic results for the theory of production.

- If all but one of the inputs are held constant, a relationship between the single-variable input and output can be derived. From this relationship, one can derive the marginal physical productivity ($MP$) of the input as the change in output resulting from a one-unit increase in the use of the input. The marginal physical productivity of an input is assumed to decrease as use of the input increases.

- The entire production function can be illustrated by its isoquant map. The (negative of the) slope of an isoquant is termed the marginal rate of technical substitution ($RTS$) because it shows how one input can be substituted for another while holding output constant. The $RTS$ is the ratio of the marginal physical productivities of the two inputs.

- Isoquants are usually assumed to be convex—they obey the assumption of a diminishing $RTS$. This assumption cannot be derived exclusively from the assumption of diminishing marginal physical productivities. One must also be concerned with the effect of changes in one input on the marginal productivity of other inputs.

- The returns to scale exhibited by a production function record how output responds to proportionate increases in all inputs. If output increases proportionately with input use, there are constant returns to scale. If there are greater than proportionate increases in output, there are increasing returns to scale, whereas if there are less than proportionate increases in output, there are decreasing returns to scale.

- The elasticity of substitution ($\sigma$) provides a measure of how easy it is to substitute one input for another in production. A high $\sigma$ implies nearly linear isoquants, whereas a low $\sigma$ implies that isoquants are nearly L-shaped.

- Technical progress shifts the entire production function and its related isoquant map. Technical improvements may arise from the use of improved, more productive inputs or from better methods of economic organization.

## PROBLEMS

**9.1**

Power Goat Lawn Company uses two sizes of mowers to cut lawns. The smaller mowers have a 22-inch deck. The larger ones combine two of the 22-inch decks in a single mower. For each size of mower, Power Goat has a different production function, given by the rows of the following table.

![Table 9.2 Mower Production Functions](../images/chapter9/table9-2-mower-production-functions.png)

<!--
\caption{Mower Production Functions (Problem 9.1)}
\label{tab:mower-production-functions}
\begin{tabular}{lccc}
& \shortstack{Output per Hour\\(square feet)} & \shortstack{Capital Input\\(\# of 22" mowers)} & Labor Input \\ \hline
Small mowers & 5,000 & 1 & 1 \\ \hline
Large mowers & 8,000 & 2 & 1
\end{tabular}
-->

*Table 9.2　Mower Production Functions (Problem 9.1)*

a. Graph the $q = 40{,}000$ square feet isoquant for the first production function. How much $k$ and $l$ would be used if these factors were combined without waste?

b. Answer part (a) for the second function.

c. How much $k$ and $l$ would be used without waste if half of the 40,000-square-foot lawn were cut by the method of the first production function and half by the method of the second? How much $k$ and $l$ would be used if one fourth of the lawn were cut by the first method and three fourths by the second? What does it mean to speak of fractions of $k$ and $l$?

d. Based on your observations in part (c), draw a $q = 40{,}000$ isoquant for the combined production functions.

**9.2**

Suppose the production function for widgets is given by

$$q = kl - 0.8k^2 - 0.2l^2,$$

where $q$ represents the annual quantity of widgets produced, $k$ represents annual capital input, and $l$ represents annual labor input.

a. Suppose $k = 10$; graph the total and average productivity of labor curves. At what level of labor input does this average productivity reach a maximum? How many widgets are produced at that point?

b. Again assuming that $k = 10$, graph the $MP_l$ curve. At what level of labor input does $MP_l = 0$?

c. Suppose capital inputs were increased to $k = 20$. How would your answers to parts (a) and (b) change?

d. Does the widget production function exhibit constant, increasing, or decreasing returns to scale?

**9.3**

Sam Malone is considering renovating the bar stools at Cheers. The production function for new bar stools is given by

$$q = 0.1k^{0.2}l^{0.8},$$

where $q$ is the number of bar stools produced during the renovation week, $k$ represents the number of hours of bar stool lathes used during the week, and $l$ represents the number of worker hours employed during the period. Sam would like to provide 10 new bar stools, and he has allocated a budget of \$10,000 for the project.

a. Sam reasons that because bar stool lathes and skilled bar stool workers both cost the same amount (\$50 per hour), he might as well hire these two inputs in equal amounts. If Sam proceeds in this way, how much of each input will he hire and how much will the renovation project cost?

b. Norm (who knows something about bar stools) argues that once again Sam has forgotten his microeconomics. He asserts that Sam should choose quantities of inputs so that their marginal (not average) productivities are equal. If Sam opts for this plan instead, how much of each input will he hire and how much will the renovation project cost?

c. On hearing that Norm’s plan will save money, Cliff argues that Sam should put the savings into more bar stools to provide seating for more of his USPS colleagues. How many more bar stools can Sam get for his budget if he follows Cliff’s plan?

d. Carla worries that Cliff’s suggestion will just mean more work for her in delivering food to bar patrons. How might she convince Sam to stick to his original 10-bar stool plan?

**9.4**

Suppose that the production of crayons ($q$) is conducted at two locations and uses only labor as an input. The production function in location 1 is given by $q_1 = 10l_1^{0.5}$ and in location 2 by $q_2 = 50l_2^{0.5}$.

a. If a single firm produces crayons in both locations, then it will obviously want to get as large an output as possible given the labor input it uses. How should it allocate labor between the locations to do so? Explain precisely the relationship between $l_1$ and $l_2$.

b. Assuming that the firm operates in the efficient manner described in part (a), how does total output ($q$) depend on the total amount of labor hired ($l$)?

**9.5**

As we have seen in many places, the general Cobb–Douglas production function for two inputs is given by

$$q = f(k, l) = Ak^\alpha l^\beta,$$

where $0 < \alpha < 1$ and $0 < \beta < 1$. For this production function:

a. Show that $f_k > 0$, $f_l > 0$, $f_{kk} < 0$, $f_{ll} < 0$, and $f_{kl} = f_{lk} > 0$.

b. Show that $e_{q, k} = \alpha$ and $e_{q, l} = \beta$.

c. In footnote 5, we defined the scale elasticity as

$$e_{q, t} = \frac{\partial f(tk, tl)}{\partial t}\cdot\frac{t}{f(tk, tl)},$$

where the expression is to be evaluated at $t = 1$. Show that, for this Cobb–Douglas function, $e_{q, t} = \alpha + \beta$. Hence in this case the scale elasticity and the returns to scale of the production function agree (for more on this concept see Problem 9.9).

d. Show that this function is quasi-concave.

e. Show that the function is concave for $\alpha + \beta \leq 1$ but not concave for $\alpha + \beta > 1$.

**9.6**

Suppose we are given the constant returns-to-scale CES production function

$$q = (k^\rho + l^\rho)^{1/\rho}.$$

a. Show that $MP_k = (q/k)^{1-\rho}$ and $MP_l = (q/l)^{1-\rho}$.

b. Show that $RTS = (k/l)^{1-\rho}$; use this to show that $\sigma = 1/(1-\rho)$.

c. Determine the output elasticities for $k$ and $l$; and show that their sum equals 1.

d. Prove that

$$\frac{q}{l} = \left(\frac{\partial q}{\partial l}\right)^\sigma$$

and hence that

$$\ln\left(\frac{q}{l}\right) = \sigma\ln\left(\frac{\partial q}{\partial l}\right).$$

Note: The latter equality is useful in empirical work because we may approximate $\partial q/\partial l$ by the competitively determined wage rate. Hence $\sigma$ can be estimated from a regression of $\ln(q/l)$ on $\ln w$.

**9.7**

Consider a generalization of the production function in Example 9.3:

$$q = \beta_0 + \beta_1\sqrt{kl} + \beta_2k + \beta_3l,$$

where

$$0 \leq \beta_i \leq 1,\quad i = 0, \ldots, 3.$$

a. If this function is to exhibit constant returns to scale, what restrictions should be placed on the parameters $\beta_0, \ldots, \beta_3$?

b. Show that, in the constant returns-to-scale case, this function exhibits diminishing marginal productivities and that the marginal productivity functions are homogeneous of degree 0.

c. Calculate $\sigma$ in this case. Although $\sigma$ is not in general constant, for what values of the $\beta$’s does $\sigma = 0$, $1$, or $\infty$?

**9.8**

Show that Euler’s theorem implies that, for a constant returns-to-scale production function $q = f(k, l)$,

$$q = f_k k + f_l l.$$

Use this result to show that, for such a production function, if $MP_l > AP_l$ then $MP_k$ must be negative. What does this imply about where production must take place? Can a firm ever produce at a point where $AP_l$ is increasing?

## ANALYTICAL PROBLEMS

**9.9 Local returns to scale**

A local measure of the returns to scale incorporated in a production function is given by the scale elasticity $e_{q, t} = \partial f(tk, tl)/\partial t\cdot t/q$ evaluated at $t = 1$.

a. Show that if the production function exhibits constant returns to scale, then $e_{q, t} = 1$.

b. We can define the output elasticities of the inputs $k$ and $l$ as

$$e_{q, k} = \frac{\partial f(k, l)}{\partial k}\cdot\frac{k}{q}, \qquad e_{q, l} = \frac{\partial f(k, l)}{\partial l}\cdot\frac{l}{q}.$$

Show that $e_{q, t} = e_{q, k} + e_{q, l}$.

c. A function that exhibits variable scale elasticity is

$$q = (1 + k^{-1}l^{-1})^{-1}.$$

Show that, for this function, $e_{q, t} > 1$ for $q < 0.5$ and that $e_{q, t} < 1$ for $q > 0.5$.

d. Explain your results from part (c) intuitively. Hint: Does $q$ have an upper bound for this production function?

**9.10 Returns to scale and substitution**

Although much of our discussion of measuring the elasticity of substitution for various production functions has assumed constant returns to scale, often that assumption is not necessary. This problem illustrates some of these cases.

a. In footnote 6 we pointed out that, in the constant returns-to-scale case, the elasticity of substitution for a two-input production function is given by

$$\sigma = \frac{f_k f_l}{f\cdot f_{kl}}.$$

Suppose now that we define the homothetic production function $F$ as

$$F(k, l) = [f(k, l)]^\gamma,$$

where $f(k, l)$ is a constant returns-to-scale production function and $\gamma$ is a positive exponent. Show that the elasticity of substitution for this production function is the same as the elasticity of substitution for the function $f$.

b. Show how this result can be applied to both the Cobb–Douglas and CES production functions.

**9.11 More on Euler’s theorem**

Suppose that a production function $f(x_1, x_2, \ldots, x_n)$ is homogeneous of degree $k$. Euler’s theorem shows that $\sum_i x_i f_i = kf$, and this fact can be used to show that the partial derivatives of $f$ are homogeneous of degree $k - 1$.

a. Prove that $\sum_{i=1}^{n}\sum_{j=1}^{n}x_i x_j f_{ij} = k(k-1)f$.

b. In the case of $n = 2$ and $k = 1$, what kind of restrictions does the result of part (a) impose on the second-order partial derivative $f_{12}$? How do your conclusions change when $k > 1$ or $k < 1$?

c. How would the results of part (b) be generalized to a production function with any number of inputs?

d. What are the implications of this problem for the parameters of the multivariable Cobb–Douglas production function $f(x_1, x_2, \ldots, x_n) = \prod_{i=1}^{n}x_i^{\alpha_i}$ for $\alpha_i \geq 0$?

## SUGGESTIONS FOR FURTHER READING

Clark, J. M. “Diminishing Returns.” In *Encyclopaedia of the Social Sciences*, vol. 5. New York: Crowell-Collier and Macmillan, 1931, pp. 144–46.

　　*Lucid discussion of the historical development of the diminishing returns concept.*

Douglas, P. H. “Are There Laws of Production?” *American Economic Review* 38 (March 1948): 1–41.

　　*A nice methodological analysis of the uses and misuses of production functions.*

Ferguson, C. E. *The Neoclassical Theory of Production and Distribution*. New York: Cambridge University Press, 1969.

　　*A thorough discussion of production function theory (as of 1970). Good use of three-dimensional graphs.*

Fuss, M., and D. McFadden. *Production Economics: A Dual Approach to Theory and Application*. Amsterdam: North-Holland, 1980.

　　*An approach with a heavy emphasis on the use of duality.*

Mas-Collell, A., M. D. Whinston, and J. R. Green. *Microeconomic Theory*. New York: Oxford University Press, 1995.

　　*Chapter 5 provides a sophisticated, if somewhat spare, review of production theory. The use of the profit function (see Chapter 11) is sophisticated and illuminating.*

Shephard, R. W. *Theory of Cost and Production Functions*. Princeton, NJ: Princeton University Press, 1978.

　　*Extended analysis of the dual relationship between production and cost functions.*

Silberberg, E., and W. Suen. *The Structure of Economics: A Mathematical Analysis*, 3rd ed. Boston: Irwin/McGraw-Hill, 2001.

　　*Thorough analysis of the duality between production functions and cost curves. Provides a proof that the elasticity of substitution can be derived as shown in footnote 6 of this chapter.*

Stigler, G. J. “The Division of Labor Is Limited by the Extent of the Market.” *Journal of Political Economy* 59 (June 1951): 185–93.

　　*Careful tracing of the evolution of Smith’s ideas about economies of scale.*

## EXTENSIONS: MANY-INPUT PRODUCTION FUNCTIONS

Most of the production functions illustrated in Chapter 9 can be easily generalized to many-input cases. Here we show this for the Cobb–Douglas and CES cases and then examine two flexible forms that such production functions might take. In all these examples, the $\alpha$’s are non-negative parameters and the $n$ inputs are represented by $x_1, \ldots, x_n$.

### E9.1 Cobb–Douglas

The many-input Cobb–Douglas production function is given by

$$q = \prod_{i=1}^{n}x_i^{\alpha_i}. \tag{\mathrm{i}}$$

a. This function exhibits constant returns to scale if

$$\sum_{i=1}^{n}\alpha_i = 1. \tag{\mathrm{ii}}$$

b. In the constant-returns-to-scale Cobb–Douglas function, $\alpha_i$ is the elasticity of $q$ with respect to input $x_i$. Because $0 \leq \alpha_i < 1$, each input exhibits diminishing marginal productivity.

c. Any degree of increasing returns to scale can be incorporated into this function, depending on

$$\varepsilon = \sum_{i=1}^{n}\alpha_i. \tag{\mathrm{iii}}$$

d. The elasticity of substitution between any two inputs in this production function is 1. This can be shown by using the definition given in footnote 7 of this chapter:

$$\sigma_{ij} = \frac{\partial\ln(x_i/x_j)}{\partial\ln(f_j/f_i)}.$$

Here

$$\frac{f_j}{f_i} = \frac{\alpha_i x_j^{\alpha_j-1}\prod_{i\neq j}x_i^{\alpha_i}}{\alpha_i x_i^{\alpha_i-1}\prod_{j\neq i}x_j^{\alpha_j}} = \frac{\alpha_j}{\alpha_i}\cdot\frac{x_i}{x_j}.$$

Hence

$$\ln\left(\frac{f_j}{f_i}\right) = \ln\left(\frac{\alpha_j}{\alpha_i}\right) + \ln\left(\frac{x_i}{x_j}\right)$$

and $\sigma_{ij} = 1$. Because this parameter is so constrained in the Cobb–Douglas function, the function is generally not used in econometric analyses of microeconomic data on firms. However, the function has a variety of general uses in macroeconomics, as the next example illustrates.

**The Solow growth model**

The many-input Cobb–Douglas production function is a primary feature of many models of economic growth. For example, Solow’s (1956) pioneering model of equilibrium growth can be most easily derived using a two-input constant-returns-to-scale Cobb–Douglas function of the form

$$q = Ak^\alpha l^{1-\alpha}, \tag{\mathrm{iv}}$$

where $A$ is a technical change factor that can be represented by exponential growth of the form

$$A = e^{at}. \tag{\mathrm{v}}$$

Dividing both sides of Equation iv by $l$ yields

$$\hat{q} = e^{at}\hat{k}^{\alpha}, \tag{\mathrm{vi}}$$

where $\hat{q} = q/l$ and $\hat{k} = k/l$.

Solow shows that economies will evolve toward an equilibrium value of $\hat{k}$ (the capital–labor ratio). Hence cross-country differences in growth rates can be accounted for only by differences in the technical change factor, $a$.

Two features of Equation vi argue for including more inputs in the Solow model. First, the equation as it stands is incapable of explaining the large differences in per capita output $(\hat{q})$ that are observed around the world. Assuming $\alpha = 0.3$, say (a figure consistent with many empirical studies), it would take cross-country differences in $k/l$ of as much as 4,000,000 to 1 to explain the 100-to-1 differences in per capita income observed—a clearly unreasonable magnitude. By introducing additional inputs, such as human capital, these differences become more explainable.

A second shortcoming of the simple Cobb–Douglas formulation of the Solow model is that it offers no explanation of the technical change parameter, $a$—its value is determined “exogenously.” By adding additional factors, it becomes easier to understand how the parameter $a$ may respond to economic incentives. This is the key insight of literature on “endogenous” growth theory (for a summary, see Romer, 1996).

### E9.2 CES

The many-input constant elasticity of substitution (CES) production function is given by

$$q = \left[\sum\alpha_i x_i^\rho\right]^{\gamma/\rho},\quad \rho \leq 1. \tag{\mathrm{vii}}$$

a. By substituting $tx_i$ for each output, it is easy to show that this function exhibits constant returns to scale for $\gamma = 1$. For $\gamma > 1$, the function exhibits increasing returns to scale.

b. The production function exhibits diminishing marginal productivities for each input when $\gamma \leq 1$.

c. As in the two-input case, the elasticity of substitution here is given by

$$\sigma = \frac{1}{1-\rho}, \tag{\mathrm{viii}}$$

and this elasticity applies to substitution between any two of the inputs.

**Checking the Cobb–Douglas in the Soviet Union**

One way in which the multi-input CES function is used is to determine whether the estimated substitution parameter ($\rho$) is consistent with the value implied by the Cobb–Douglas ($\rho = 0$, $\sigma = 1$). For example, in a study of five major industries in the former Soviet Union, E. Bairam (1991) finds that the Cobb–Douglas provides a relatively good explanation of changes in output in most major manufacturing sectors. Only for food processing does a lower value for $\sigma$ seem appropriate.

The next three examples illustrate flexible-form production functions that may approximate any general function of $n$ inputs. In the Chapter 10 extensions, we examine the cost function analogs to some of these functions, which are more widely used than the production functions themselves.

### E9.3 Nested production functions

In some applications, Cobb–Douglas and CES production functions are combined into a “nested” single function. To accomplish this, the original $n$ primary inputs are categorized into, say, $m$ general classes of inputs. The specific inputs in each of these categories are then aggregated into a single composite input, and the final production function is a function of these $m$ composites. For example, assume there are three primary inputs, $x_1, x_2, x_3$. Suppose, however, that $x_1$ and $x_2$ are relatively closely related in their use by firms (e.g., capital and energy), whereas the third input (labor) is relatively distinct. Then one might want to use a CES aggregator function to construct a composite input for capital services of the form

$$x_4 = [\gamma x_1^\rho + (1-\gamma)x_2^\rho]^{1/\rho}. \tag{\mathrm{ix}}$$

Then the final production function might take a Cobb–Douglas form:

$$q = x_3^\alpha x_4^\beta. \tag{\mathrm{x}}$$

This structure allows the elasticity of substitution between $x_1$ and $x_2$ to take on any value $[\sigma = 1/(1-\rho)]$ but constrains the elasticity of substitution between $x_3$ and $x_4$ to be one. A variety of other options are available depending on how precisely the embedded functions are specified.

**The dynamics of capital/energy substitutability**

Nested production functions have been widely used in studies that seek to measure the precise nature of the substitutability between capital and energy inputs. For example, Atkeson and Kehoe (1999) use a model rather close to the one specified in Equations ix and x to try to reconcile two facts about the way in which energy prices affect the economy: (1) Over time, use of energy in production seems rather unresponsive to price (at least in the short run) and (2) across countries, energy prices seem to have a large influence over how much energy is used. By using a capital service equation of the form given in Equation ix with a low degree of substitutability $(\rho = -2.3)$—along with a Cobb–Douglas production function that combines labor with capital services—they are able to replicate the facts about energy prices fairly well. They conclude, however, that this model implies a much more negative effect of higher energy prices on economic growth than seems actually to have been the case. Hence they ultimately opt for a more complex way of modeling production that stresses differences in energy use among capital investments made at different dates.

### E9.4 Generalized Leontief

$$q = \sum_{i=1}^{n}\sum_{j=1}^{n}\alpha_{ij}\sqrt{x_i x_j},$$

where $\alpha_{ij} = \alpha_{ji}$.

a. The function considered in Problem 9.7 is a simple case of this function for the case $n = 2$. For $n = 3$, the function would have linear terms in the three inputs along with three radical terms representing all possible cross-products of the inputs.

b. The function exhibits constant returns to scale, as can be shown by using $tx_i$. Increasing returns to scale can be incorporated into the function by using the transformation

$$q' = q^\varepsilon,\quad \varepsilon > 1.$$

c. Because each input appears both linearly and under the radical, the function exhibits diminishing marginal productivities to all inputs.

d. The restriction $\alpha_{ij} = \alpha_{ji}$ is used to ensure symmetry of the second-order partial derivatives.

### E9.5 Translog

$$\ln q = \alpha_0 + \sum_{i=1}^{n}\alpha_i\ln x_i + 0.5\sum_{i=1}^{n}\sum_{j=1}^{n}\alpha_{ij}\ln x_i\ln x_j,\qquad \alpha_{ij} = \alpha_{ji}.$$

a. Note that the Cobb–Douglas function is a special case of this function where $\alpha_0 = \alpha_{ij} = 0$ for all $i, j$.

b. As for the Cobb–Douglas, this function may assume any degree of returns to scale. If

$$\sum_{i=1}^{n}\alpha_i = 1\quad\text{and}\quad \sum_{j=1}^{n}\alpha_{ij} = 0$$

for all $i$, then this function exhibits constant returns to scale. The proof requires some care in dealing with the double summation.

c. Again, the condition $\alpha_{ij} = \alpha_{ji}$ is required to ensure equality of the cross-partial derivatives.

**Immigration**

Because the translog production function incorporates a large number of substitution possibilities among various inputs, it has been widely used to study the ways in which newly arrived workers may substitute for existing workers. Of particular interest is the way in which the skill level of immigrants may lead to differing reactions in the demand for skilled and unskilled workers in the domestic economy. Studies of the United States and many other countries (e.g., Canada, Germany, and France) have suggested that the overall size of such effects is modest, especially given relatively small immigration flows. But there is some evidence that unskilled immigrant workers may act as substitutes for unskilled domestic workers but as complements to skilled domestic workers. Hence increased immigration flows may exacerbate trends toward increasing wage differentials. For a summary, see Borjas (1994).

## REFERENCES

Atkeson, Andrew, and Patrick J. Kehoe. “Models of Energy Use: Putty-Putty versus Putty-Clay.” *American Economic Review* (September 1999): 1028–43.

Bairam, Erkin. “Elasticity of Substitution, Technical Progress and Returns to Scale in Branches of Soviet Industry: A New CES Production Function Approach.” *Journal of Applied Economics* (January–March 1991): 91–96.

Borjas, G. J. “The Economics of Immigration.” *Journal of Economic Literature* (December 1994): 1667–717.

Romer, David. *Advanced Macroeconomics*. New York: McGraw-Hill, 1996.

Solow, R. M. “A Contribution to the Theory of Economic Growth.” *Quarterly Journal of Economics* (February 1956): 65–94.
