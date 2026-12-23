---
title: "Chapter 11 Solutions: Externalities and Public Goods"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "269–290"
printed_pages: "11-1—11-22"
transcribed: "2026-12-02"
---

# Chapter 11　Externalities and Public Goods

**11.B.1.**　Note first that the technologies are CRS so that producers will either choose no production or will choose producing at full capacity. Assume that the prices of apples and honey in the market are such that producing both products is efficient. Since technologies are CRS, maximum profits are equivalent to minimum costs, and generically Jones will choose only one of the possible technologies. In particular, he will choose artificial production if and only if $H(p_m + w) < H(bp_b + kw)$, or, if and only if

$$p_m < bp_b + (k - 1)w.$$

Now, artificial production is socially optimal if and only if the total cost of producing both capacities is cheaper under artificial production of honey. i.e., if and only if

$$H(p_m + w) + Aw < H(bp_b + kw) + \left(A - \frac{Hb}{c}\right)w,$$

or, if and only if

$$p_m < bp_b + \left(k - \frac{b}{c}\right)w.$$

So, if $\frac{b}{c} \le 1$, Jones' choice of honey production will be socially efficient. If $\frac{b}{c} > 1$ then for $bp_b + \left(k - \frac{b}{c}\right)w < p_m < bp_b + (k - 1)w$ Jones will choose artificial production but natural production is socially optimal (for other values of $p_m$ Jones' choice will be socially optimal).

Clearly, $k$ and $p_b$ have no effect on the efficiency of Jones' choice. changes in the value of $p_m$ will cause Jones' choice to be efficient or inefficient as described above. The values of $b$ and $c$ will determine the degree of the externality: as $b$ increases, or as $c$ decreases, the externality becomes stronger and thus the possibility of inefficiency is larger (the interval in which $p_m$ will cause an inefficient choice becomes larger).

Smith's costs of producing $A$ apples when Jones uses artificial honey production is $Aw$, while his costs when Jones uses natural honey production is $\left(A - \frac{Hb}{c}\right)w$. Therefore, Smith will be willing to pay up to $\frac{Hb}{c}\cdot w$ in order to bribe Jones to switch to natural honey.

It is obvious that if both farms were owned by the same owner then full efficiency would be reached since the owner would minimize total costs. A government can achieve such efficiency by subsidizing bees so that when it is socially optimal to produce naturally, the subsidized price of bees will cause Jones to do so. This can be financed by a lump sum tax on Smith.

**11.B.2.**　(a) The problem becomes:

$$\max_{h,T}\ \phi_1(h) + w_1 - T$$

$$\text{s.t.}\quad \phi_2(h, w_2 + T) \ge \bar u$$

Letting $\lambda$ denote the Kuhn-Tucker multiplier, and assuming an interior solution, the FOCs are:

$$\phi_1'(h) + \lambda \cdot \frac{\partial \phi_2(h, w_2 + T)}{\partial h} = 0 \tag{1}$$

$$-1 + \lambda \cdot \frac{\partial \phi_2(h, w_2 + T)}{\partial w} = 0, \tag{2}$$

which together yield,

$$\phi_1'(h^\circ) = -\frac{\partial \phi_2(h^\circ, w_2 + T^\circ)/\partial h}{\partial \phi_2(h^\circ, w_2 + T^\circ)/\partial w}.$$

(b) Consider consumer 2's problem:

$$\max_{h}\ \phi_2(h, w_2 - p_h \cdot h)$$

Letting $h(p_h, w_2)$ denote his demand for $h$, the FOC satisfies:

$$\frac{\partial \phi_2(h(p_h, w_2), w_2 - p_h \cdot h(p_h, w_2))}{\partial h} - p_h \cdot \frac{\partial \phi_2(h(p_h, w_2), w_2 - p_h \cdot h(p_h, w_2))}{\partial h} = 0$$

Differentiating this expression with respect to $w_2$ we get:

$$\begin{aligned} &\frac{\partial^2 \phi_2}{\partial h^2}\cdot\frac{\partial h(p_h, w_2)}{\partial w_2} + \frac{\partial^2 \phi_2}{\partial w_2 \partial h}\cdot\left(1 - p_h \cdot \frac{\partial h(p_h, w_2)}{\partial w_2}\right) - p_h \cdot \frac{\partial^2 \phi_2}{\partial h \partial w_2}\cdot\frac{\partial h(p_h, w_2)}{\partial w_2} \\ &- p_h \cdot \frac{\partial^2 \phi_2}{\partial w_2^2}\cdot\left(1 - p_h \cdot \frac{\partial h(p_h, w_2)}{\partial w_2}\right) = 0. \end{aligned}$$

Under very general conditions (which we usually assume) we have that the cross partials are equivalent, i.e., that $\frac{\partial^2 \phi_2}{\partial w_2 \partial h} = \frac{\partial^2 \phi_2}{\partial h \partial w_2}$, which changes the above to (we discard the subscript 2 since only consumer 2 is relevant):

$$\frac{\partial h(p_h, w)}{\partial w} = \frac{p_h \cdot \frac{\partial^2 \phi}{\partial w^2} - \frac{\partial^2 \phi}{\partial h \partial w}}{\frac{\partial^2 \phi}{\partial h^2} - 2 p_h \cdot \frac{\partial^2 \phi}{\partial h \partial w} + p_h^2 \cdot \frac{\partial^2 \phi}{\partial w^2}} \tag{*}$$

From the FOC we have that $p_h = \frac{\partial \phi/\partial h}{\partial \phi/\partial w}$, and substituting this into the expression (*) above will express the wealth effect in the required terms.

(c) From part (a) above we have that $\phi_1'(h^\circ) = -\frac{\partial \phi_2/\partial h}{\partial \phi_2/\partial w_2}$. Differentiating this with respect to $w_2$ and rearranging terms we get:

$$\frac{\partial h^\circ}{\partial w_2} = \frac{\frac{\partial \phi_2}{\partial h}\cdot\frac{\partial^2 \phi_2}{\partial w_2^2} - \frac{\partial \phi_2}{\partial w_2}\cdot\frac{\partial^2 \phi_2}{\partial h \partial w}}{\left(\frac{\partial \phi_2}{\partial w_2}\right)^2 \cdot \phi_1''(h^\circ) + \frac{\partial \phi_2}{\partial w_2}\cdot\frac{\partial^2 \phi_2}{\partial h^2} - \frac{\partial \phi_2}{\partial h}\cdot\frac{\partial^2 \phi_2}{\partial h \partial w_2}} \tag{**}$$

We need to show that (**) is positive (for a positive externality. To proceed, we define consumer 2's indirect utility function in the usual way, denoted by:

$$\psi_2(p_h, w_2) = \max_{h}\ \phi_2(h, w_2 - p_h \cdot h).$$

Now, consumer 2's demand for the externality, $h(p_h, w_2)$, can be obtained using Roy's identity:

$$h(p_h, w_2) = -\frac{\partial \psi_2(p_h, w_2)/\partial p_h}{\partial \psi_2(p_h, w_2)/\partial w_2},$$

and differentiating this with respect to $w_2$ we get:

$$\frac{\partial h(p_h, w_2)}{\partial w_2} = -\frac{\partial^2 \psi_2/\partial p_h \partial w_2}{\partial \psi_2/\partial w_2} + \frac{\partial \psi_2/\partial p_h}{(\partial \psi_2/\partial w_2)^2}\cdot\frac{\partial^2 \psi_2}{\partial w_2^2} \tag{3}$$

It is given that consumer 2's demand for the externality is normal, so that $\partial h(p_h, w_2)/\partial w_2 > 0$, which together with (3) above (after multiplying all terms in (3) by $(\partial \psi_2/\partial w_2)^2 > 0$) implies that:

$$\frac{\partial \psi_2}{\partial p_h}\cdot\frac{\partial^2 \psi_2}{\partial w_2^2} > \frac{\partial^2 \psi_2}{\partial p_h \partial w_2}\cdot\frac{\partial \psi_2}{\partial w_2} \tag{4}$$

Since the externality is a normal good, it is not a Giffen good, which implies that $\frac{\partial h}{\partial p_h} < 0$, or in inverse terms, $\frac{\partial p_h}{\partial h} < 0$. Multiplying both sides of (4) by this we get:

$$\left(\frac{\partial \psi_2}{\partial p_h}\cdot\frac{\partial p_h}{\partial h}\right)\cdot\frac{\partial^2 \psi_2}{\partial w_2^2} > \left(\frac{\partial^2 \psi_2}{\partial p_h \partial w_2}\cdot\frac{\partial p_h}{\partial h}\right)\cdot\frac{\partial \psi_2}{\partial w_2} \tag{5}$$

From consumer theory (chapter 3) we know that the following identities relate the indirect utility function with the utility function:

$$\left(\frac{\partial \psi_2}{\partial p_h}\cdot\frac{\partial p_h}{\partial h}\right) = \frac{\partial \phi_2}{\partial h}; \quad \left(\frac{\partial^2 \psi_2}{\partial p_h \partial w_2}\cdot\frac{\partial p_h}{\partial h}\right) = \frac{\partial^2 \phi_2}{\partial h \partial w}; \quad \frac{\partial \psi_2}{\partial w_2} = \frac{\partial \phi_2}{\partial w_2}.$$

Substituting these identities into (5) above we obtain:

$$\frac{\partial \phi_2}{\partial h}\cdot\frac{\partial^2 \phi_2}{\partial w_2^2} < \frac{\partial^2 \phi_2}{\partial h \partial w}\cdot\frac{\partial \phi_2}{\partial w_2},$$

which implies that the numerator of the expression (**) is negative. It is given in the model that $\phi_1'' < 0$, $\frac{\partial \phi_2}{\partial w_2} > 0$, and $\frac{\partial \phi_2}{\partial h} > 0$. Furthermore, strict quasiconcavity of $\phi_2(h, w_2)$ implies that $\frac{\partial^2 \phi_2}{\partial w_2^2} < 0$, and $\frac{\partial^2 \phi_2}{\partial h^2} < 0$. All these inequalities cause the denominator of (**) to be negative as well, thus we have shown that $\frac{\partial h^\circ}{\partial w_2} > 0$ for a positive externality. The reverse can be shown for the case of a negative externality using the same methods.

**11.B.3.**　With a Pigovian tax, bargaining will change the level of the externality. To see this consider the situation where an optimal tax is chosen such that consumer 1 chooses the efficient level $h^\circ$, and assume (w.l.o.g.) that $h$ is a negative externality. An infinitesimal reduction in $h$ has a zero first-order effect on agent 1, and a positive first-order effect on agent 2. Therefore, there are gains from reduction of $h$ below $h^\circ$, and the agents can bargain to obtain some $\hat h < h^\circ$ which will be the final choice of $h$ given the Pigovian tax and the ability to bargain.

On the other hand, this argument will not hold for quotas. At the point $h^\circ$, an infinitesimal reduction in the level of $h$ will reduce consumer 1's utility by $\phi_1'(h^\circ)$ and will increase 2's utility by $-\phi_2'(h^\circ)$, which cancel out given the optimal choice of $h^\circ$. Therefore there are no gains from trade and the optimal level will not be bargained down (the opposite holds for a positive externality).

**11.B.4.**　Assume that $\phi_2(h,e)$ is such that given any level of $h$ chosen by consumer 1, there is a unique optimal level of $e$ that is consumer 2's "best response". That is, there exists a function $e^*(h)$. Since $e$ will be optimally chosen by 2, and it has no external effect on consumer 1, there is no reason to tax or subsidize this activity - it is not an externality. It may, however, still be optimal to impose some tax/subsidy on $h$, even though consumer 2 can choose an $e$ in response.

**11.B.5.**　(a) The firm solves

$$\max_{q,h}\ p \cdot q - c(q,h),$$

and the FOCs are:

$$p \le \frac{\partial c(q^*, h^*)}{\partial q}, \quad \text{with equality if } q^* > 0, \tag{1}$$

$$0 \le \frac{\partial c(q^*, h^*)}{\partial h}, \quad \text{with equality if } h^* > 0. \tag{2}$$

(b) Since the consumer's utility function is quasilinear with respect to money, the utility possibility frontier is a linear line with slope $-1$, and therefore we can find the Pareto optimal level of $h$ and $q$ by maximizing the sum of the profit function and the utility function without wealth, i.e.,

$$\max_{q,h}\ p \cdot q - c(q,h) + \phi(h),$$

which yields the FOCs,

$$p \le \frac{\partial c(q^\circ, h^\circ)}{\partial q}, \quad \text{with equality if } q^\circ > 0, \tag{3}$$

$$\phi'(h) \le \frac{\partial c(q^\circ, h^\circ)}{\partial h}, \quad \text{with equality if } h^\circ > 0. \tag{4}$$

(c) Let $t$ denote the tax rate on output, the firm solves:

$$\max_{q,h}\ p \cdot q - c(q,h) - t \cdot q,$$

which yields the FOCs,

$$p \le \frac{\partial c(q,h)}{\partial q} + t, \quad \text{with equality if } q > 0, \tag{5}$$

$$0 \le \frac{\partial c(q,h)}{\partial h}, \quad \text{with equality if } h > 0. \tag{6}$$

This gives the same level of $h = h^*$ as in part (a) above. If, however, a tax is imposed on $h$, say $\tau$, the firm solves:

$$\max_{q,h}\ p \cdot q - c(q,h) - \tau \cdot h,$$

which yields the FOCs,

$$p \le \frac{\partial c(q,h)}{\partial q}, \quad \text{with equality if } q > 0, \tag{7}$$

$$-\tau \le \frac{\partial c(q,h)}{\partial h}, \quad \text{with equality if } h > 0, \tag{8}$$

and if we set $\tau = -\phi_1'(h^\circ)$ then this gives the level $h = h^\circ$ as in part (b) above, and efficiency is restored.

(d) Let $t$ denote the tax rate on output, the firm solves:

$$\max_{q}\ p \cdot q - c(q, \alpha q) - t \cdot q,$$

which yields the FOC,

$$p \le \frac{\partial c(q, \alpha q)}{\partial q} + \frac{\partial c(q, \alpha q)}{\partial q} + t, \quad \text{with equality if } q > 0, \tag{9}$$

and if we set $t = -\alpha \cdot \phi_1'(h^\circ)$ then the pair $(q^\circ, h^\circ)$ will solve this FOC as in part (b) above, and efficiency is restored.

**11.C.1.**　Following the analysis of he textbook, it can easily be shown that the subsidies which will lead to an efficient equilibrium are $s_i = \sum_{j \ne i}\phi_j'(q^\circ)$.

**11.C.2.**　The analysis of the textbook regarding private provision of a public good yields two FOCs (numbered as in the textbook):

$$\phi_1'(x^*) \le p^* \quad \text{with equality if } x_1^* > 0 \tag{11.C.3},$$

$$p^* \le c'(q) \quad \text{with equality if } q > 0 \tag{11.C.4}.$$

If we have a subsidy $s$ for the firm then (11.C.4) becomes:

$$p^* + s \le c'(q) \quad \text{with equality if } q > 0.$$

Let $k \equiv \mathrm{Argmax}_i \{\phi_i'(x^\circ)\}$, i.e., $k$ is the index of the consumer with the highest marginal utility at the optimal level $x^\circ$ (there will generically be only one such consumer, if there are more then simple modifications will do). Set the subsidy in the following way: $s = \sum_{j \ne k}\phi_j'(x^\circ)$. The pair $(x^\circ, p^\circ)$, where $p^\circ = \phi_k'(x^\circ)$, will constitute a competitive equilibrium where consumer $k$ will purchase exactly $x_i = x^\circ$, and all other consumers will have $\phi_j'(x^\circ) < p^\circ$ so they will not purchase any additional amount of the public good. Clearly, the firm will produce $q^\circ = x^\circ$ since it faces a gross price of $p^\circ + s = \sum_{i}\phi_i'(x^\circ)$.

**11.C.3.**　First, we refer to the solution of exercise 10.E.3 for the basic setup and the results of the Ramsey taxation problem without a public good. Second, We modify the setup of this exercise so that the consumers have identical utility functions so that we can view the problem as if we had a representative consumer. The more general case is a straightforward extension, yet the algebra is messier. Furthermore, the qualitative results are not affected. Let each consumer's utility function be given by:

$$u(x_0, x_1, \dots, x_L) = x_1 + \sum_{l=2}^{L}\phi_l(x_l, x_0).$$

The government budget constraint becomes (the cost is divided by the number of consumers since we are looking at a representative consumer):

$$\sum_{l=2}^{L} t_l x_l = \frac{c(x_0)}{I}.$$

The Lagrangian of the problem becomes:

$$\begin{aligned} L = &\, x_1 + \sum_{l=2}^{L}\phi_l(x_l, x_0) + \lambda_1\left(\omega - x_1 - \sum_{l=2}^{L}(c_l + t_l)x_l\right) + \sum_{l=2}^{L}\lambda_l\left(c_l + t_l - \frac{\partial\phi_l(x_l, x_0)}{\partial x_l}\right) \\ &\, + \lambda_{L+1}\left(\frac{c(x_0)}{1} - \sum_{l=2}^{L}t_l x_l\right) \end{aligned}$$

which yields the FOCs

$$\frac{\partial L}{\partial x_1} = 1 - \lambda_1 = 0, \tag{1}$$

$$\frac{\partial L}{\partial x_l} = \frac{\partial\phi_l(x_l, x_0)}{\partial x_l} - \lambda_1(c_l + t_l) - \lambda_l\frac{\partial^2\phi_l(x_l, x_0)}{\partial x_l^2} - \lambda_{L+1}t_l = 0, \quad l = 2, \dots, L, \tag{2}$$

$$\frac{\partial L}{\partial x_0} = \sum_{l=2}^{L}\frac{\partial\phi_l(x_l, x_0)}{\partial x_0} - \sum_{l=2}^{L}\lambda_l\frac{\partial^2\phi_l(x_l, x_0)}{\partial x_l \partial x_0} + \frac{c'(x_0)}{I} = 0, \tag{3}$$

$$\frac{\partial L}{\partial t_l} = -\lambda_1 x_l + \lambda_l - \lambda_{L+1}x_l = 0, \quad l = 2, \dots, L. \tag{4}$$

Note that the first, second and fourth of these equations are the equivalent to those in the regular Ramsey taxation problem, and the conclusions of that model apply. The difference is that here the level of taxes to be generated is endogenous and is chosen to maximize the utility of the representative consumer. The condition for this is in (3) above, which states that the marginal social benefit from a marginal unit of the public good must equal the marginal cost of that marginal unit.

**11.D.1.**　Suppose that $h_1 = h_2 = \cdots = h_I \equiv h^*$ is a symmetric Nash equilibrium of the simultaneous move game. The it must be that for every $i$, $h^*$ solves

$$\max_{h_i}\ \phi\left(\frac{h_i}{\frac{1}{I}h_i + \frac{I-1}{I}h^*}\right) - \frac{h_i^2}{2},$$

which yields the FOC

$$\phi'\left(\frac{h_i}{\frac{1}{I}h_i + \frac{I-1}{I}h^*}\right)\cdot\frac{\left(\frac{1}{I}h_i + \frac{I-1}{I}h^*\right) - h_i \cdot \frac{1}{I}}{\left(\frac{1}{I}h_i + \frac{I-1}{I}h^*\right)^2} - h_i = 0.$$

For $h^*$ to be a NE this should hold for $h_i = h^*$, i.e., $\phi'(1)\cdot\frac{\frac{I-1}{I}\cdot h^*}{(h^*)^2} - h^* = 0$, which yields $h^* = \left((1 - \frac{1}{I})\cdot\phi'(1)\right)$.

Now, let $h_1 = h_2 = \cdots = h_I \equiv h^\circ$ be a symmetric Pareto optimum. The utility of each student $i$ will be $u_i = \phi(1) - \frac{(h^\circ)^2}{2}$, which immediately implies that $h^\circ = 0$ is the Pareto optimal outcome. The intuition is simple; by studying, every student imposes a negative externality on others, and the competitive outcome has too much studying.

**11.D.2.**　For the Pareto optimal outcome we solve

$$\max_{\{h_i\}}\ \sum_{i=1}^{I}\left(\phi_i\left(h_i, \sum_j h_j\right) + w_i\right),$$

which yields the FOCs

$$\frac{\partial\phi_i}{\partial h_i} + \frac{\partial\phi_i}{\partial\sum_j h_j} + \sum_{k \ne i}\left(\frac{\partial\phi_k}{\partial\sum_j h_j}\right) \le 0 \quad \text{with equality if } h_i^\circ > 0$$

for all $i=1,\dots,I$. On the other hand, in a competitive equilibrium each individual solves $\max_{h_i}\phi_i(h_i, h_i + \sum_{j \ne i}h_j) + w_i$, which yields the FOC (for every $i$)

$$\frac{\partial\phi_i}{\partial h_i} + \frac{\partial\phi_i}{\partial\sum_j h_j} \le 0 \quad \text{with equality if } h_i^* > 0.$$

If, e.g., $\frac{\partial\phi_i}{\partial h_i} > 0$ and the externality is negative (i.e., $\frac{\partial\phi_k}{\partial\sum_j h_j}$ for all $k$), then if $h_i^* > 0$ we will necessarily have $h_i^* > h_i^\circ$ (due to the concavity of $\phi$). To restore the Pareto optimal outcome in a competitive equilibrium, we must set an individual tax for each $i$ of

$$t_i = \sum_{k \ne i}\left(\frac{\partial\phi_k(h_k^\circ, \sum_j h_j^\circ)}{\partial\sum_j h_j}\right).$$

**11.D.3.**　In a competitive equilibrium a price-taking firm $j$ solves

$$\max_{q_j}\ \pi_j(q_j, q_{-j}) = p \cdot q_j - c(q_j, Q),$$

where $Q = q_j + \sum_{k \ne j}q_k$. The FOC for this program is

$$p - c_q(q_j, Q) - c_Q(q_j, Q) = 0,$$

and the SOC is satisfied by the assumptions in the exercise,

$$-c_{qq}(q_j, Q) - 2c_{qQ}(q_j, Q) - c_{QQ}(q_j, Q) < 0.$$

Therefore, this program has a unique solution $q^*$, independent of $j$. Let $Q^* = Jq^*$, then a competitive equilibrium $Q^*$ will be determined by

$$p = c_q\left(\frac{Q^*}{J}, Q^*\right) + c_Q\left(\frac{Q^*}{J}, Q^*\right), \tag{1}$$

which has a solution for $p > 0$ because $c_q > 0$, $c_Q < 0$, and $c_q + Jc_Q > 0$ together imply that $c_q\left(\frac{Q^*}{J}, Q^*\right) + c_Q\left(\frac{Q^*}{J}, Q^*\right) > 0$.

In contrast, the program for maximizing total surplus is

$$\max_{q_1, \dots, q_J}\ S \equiv \int_0^{Q}p(x)dx - \sum_{j=1}^{J}c(q_j, Q),$$

and the FOCs for this program are

$$\frac{\partial S}{\partial q_j} = p(Q) - c_q(q_j, Q) - c_Q(q_j, Q) - \sum_{k \ne j}c_Q(q_k, Q) = 0,$$

and we can check that the assumptions ensure that the SOC is satisfied. Let $q^\circ$ denote the solution to this program (again, independent of $j$), and let $Q^\circ = Jq^\circ$. The optimal $Q^\circ$ will then be determined by

$$p(Q^\circ) = c_q\left(\frac{Q^\circ}{J}, Q^\circ\right) + c_Q\left(\frac{Q^\circ}{J}, Q^\circ\right) + (J-1)c_Q\left(\frac{Q^\circ}{J}, Q^\circ\right). \tag{2}$$

(Again, by $c_q > 0$, $c_Q < 0$, and $c_q + Jc_Q > 0$, a solution will exist.) Since $c_Q < 0$, (2) implies that $p(Q^\circ) < c_q\left(\frac{Q^\circ}{J}, Q^\circ\right) + c_Q\left(\frac{Q^\circ}{J}, Q^\circ\right)$. Also, since $p'(Q) < 0$, and $\frac{d}{dQ}\left[c_q\left(\frac{Q}{J}, Q\right) + c_Q\left(\frac{Q}{J}, Q\right)\right] = \frac{1}{J}\left(c_{qq}\left(\frac{Q}{J}, Q\right) + (J+1)c_{qQ}\left(\frac{Q}{J}, Q\right) + Jc_{QQ}\left(\frac{Q}{J}, Q\right)\right) > 0$ (by assumption), then we must have that $Q^\circ > Q^*$. This is intuitive since firms ignore the positive externality that they create, and we have an under-production competitive equilibrium. To restore efficiency the government can subsidize production with a subsidy of $s = -(J-1)c_Q\left(\frac{Q^\circ}{J}, Q^\circ\right)$. Firm $j$'s FOC will then be $p - (J-1)c_Q\left(\frac{Q^\circ}{J}, Q^\circ\right) = c_q(q_j, Q) + c_Q(q_j, Q)$, and it is easy to see that $Q = Q^\circ$ and $p = p(Q^\circ)$ will cause $q_j = \frac{Q^\circ}{J}$ to solve this FOC.

**11.D.4.**　For the Pareto optimal outcome we solve

$$\max_{\{h_j\}}\ \sum_{i=1}^{I}\phi_i(h_1, \dots, h_J) + \sum_{j=1}^{J}\pi_j(h_j),$$

which yields the FOCs

$$\sum_{i=1}^{I}\left(\frac{\partial\phi_i(h_1^\circ, \dots, h_J^\circ)}{\partial h_j}\right) \le \pi_j'(h_j^\circ) \quad \text{with equality if } h_j^\circ > 0$$

for all $j=1,\dots,J$. On the other hand, in a competitive equilibrium each firm maximizes profits individually, and we get the FOC shown in condition (11.D.1) in the textbook. To restore the Pareto optimal outcome in a competitive equilibrium, we must set an individual tax for each $j$ of

$$t_j = -\sum_{i=1}^{I}\left(\frac{\partial\phi_i(h_1^\circ, \dots, h_J^\circ)}{\partial h_j}\right).$$

Each firm will face the same tax rate if and only if we have

$$\sum_{i=1}^{I}\left(\frac{\partial\phi_i(h_1^\circ, \dots, h_J^\circ)}{\partial h_j}\right) = \sum_{i=1}^{I}\left(\frac{\partial\phi_i(h_1^\circ, \dots, h_J^\circ)}{\partial h_k}\right) \quad \text{for all } j,k.$$

**11.D.5.**　[First Printing Errata: the assumption that $f(0) = 0$ should be added.]

(a) This is a model of free entry so fishermen will send out boats as long as there are positive profits from doing so. Therefore, the equilibrium number of boats, $b^*$, will be reached when $p\cdot\frac{f(b^*)}{b^*}-r=0$, or, $\frac{f(b^*)}{b^*}=\frac{r}{p}$. This condition is that average revenue equals average cost. (We ignore integer problems, but if we are to give the integer equilibrium number then it is $b^*$ such that $p\cdot\frac{f(b^*)}{b^*}-r\ge 0$ and $p\cdot\frac{f(b^*+1)}{b^*+1}-r<0$.)

(b) To characterize the optimal number of boats we must solve for maximum total surplus, i.e., $\max_b p\cdot f(b)-r\cdot b$, the FOC is $p\cdot f'(b^\circ)-r\le 0$, which is necessary and sufficient since the SOC, $p\cdot f''(b)<0$, is satisfied. Therefore, the condition for the optimal number of boats is $f'(b^\circ)=\frac{r}{p}$, i.e., that marginal revenue equals marginal (and in this case average) cost. Assuming that $f(0)=0$ ensures that $b^\circ\le b^*$ (equality only at 0).

(c) To restore efficiency we need the equilibrium condition satisfied at $b^\circ$, i.e., we need the tax level to satisfy $\frac{f(b^*)}{b^*}=\frac{r+t}{p}$, or $t=p\cdot\frac{f(b^*)}{b^*}-r$.

(d) Clearly, if owned by a single individual, the problem to be solved is exactly that solved in part (b) above, which results in $b^\circ$.

**11.D.6.**　(a) First, if the firm decides to go off and generate any level of the externality, absent of an agreement, it solves $\max_h p(h)=\alpha+\beta h-\mu h^2$, the (necessary and sufficient) FOC is $\beta-2\mu h^*=0$, or $h^*=\frac{\beta}{2\mu}$. This yields the firm profits of $\pi(h^*)=\alpha+\frac{\beta^2}{4\mu}$, which is the firm's reservation profits.

A coalition of $\theta I$ consumers making a take-it-or-leave-it offer to the firm, and we assume that the coalition splits $T$ equally among its members. We can therefore maximize the utility of a representative member, subject to the firm accepting the offer

$$\max_{h,T}\ \frac{1}{I}\cdot(\gamma-\eta h)-\frac{T}{\theta I}$$

$$\text{s.t.}\quad \pi(h)+T\ge\pi(h^*).$$

Clearly, at the optimum the constraint will bind, thus for any $h$ that solves the program, $T=\pi(h^*)-\pi(h)=\alpha+\frac{\beta^2}{4\mu}-(\alpha+\beta h-\mu h^2)=\frac{\beta^2}{4\mu}-\beta h+\mu h^2$. Substituting this into the objective function we obtain the (necessary and sufficient) FOC, $-\frac{\eta}{I}+\frac{\beta}{\theta I}-\frac{2\mu h}{\theta I}=0$, which yields $h^\circ(\theta)=\frac{\beta-\theta\eta}{2\mu}$, and $T^\circ(\theta)=\frac{\theta^2\eta^2}{4\mu}$.

We can now determine the subgame perfect Nash equilibrium level of $\theta$ by requiring that no (marginal) individual outside the coalition wishes to enter it, given that the values $h^\circ(\theta)$ and $T^\circ(\theta)$ will be offered, and the firm will accept the offer. Given $\theta$, the utility of an outsider to the coalition is:

$$u_{out}=\frac{1}{I}\cdot(\gamma-\eta h^\circ(\theta)).$$

If this individual joins the coalition then $\theta$ increases by $\frac{1}{I}$ which reduces the equilibrium externality level, but this individual now has to share the transfer $T$ and pay $\frac{T^\circ\left(\theta+\frac{1}{I}\right)}{\left(\theta+\frac{1}{I}\right)\cdot I}=\frac{\left(\theta+\frac{1}{I}\right)\cdot\eta^2}{4\mu I}$. Thus an outsider will be indifferent between staying out and entering the coalition if:

$$\frac{1}{I}\cdot(\gamma-\eta h^\circ(\theta^\circ))=\frac{1}{I}\cdot\left(\gamma-\eta h^\circ\left(\theta^\circ+\frac{1}{I}\right)\right)-\frac{\left(\theta^\circ+\frac{1}{I}\right)\cdot\eta^2}{4\mu I},$$

and substituting for $h^\circ(\cdot)$ from above we get,

$$\frac{\left(\theta^\circ+\frac{1}{I}\right)\cdot\eta^2}{4\mu I}=\frac{\eta^2}{4\mu I},$$

which gives us the equilibrium fraction $\theta^\circ=\frac{1}{I}$, i.e., the equilibrium coalition consists of only one individual (the second individual may be indifferent, therefore may enter).

(b) Note that $h^\circ(1)$ (the externality generated when $\theta=1$) is the socially optimal level of externality. From the analysis in part (a) above, when $I=1$, we have $\theta^\circ=1$. When $I=2$, we have $\theta^\circ\in\left(\frac{1}{2},1\right)$. Generally, we have that for all $I\ge 2$, we have that $\theta^\circ\in\left(\frac{1}{I},\frac{2}{I}\right)$, so that $\lim_{I\to\infty}\theta^\circ=0$.

**11.D.7.**　[First Printing Errata: (i) The question should begin with "A continuum of Individuals can build..." (ii) Part (c) should continue with "...and allowing transfers between individuals."]

(a) Assume in negation that only one neighborhood is occupied. First assume it is $B$, and consider the most prestigious individual with $\theta=1$. Since $\bar\theta_B=\frac{1}{2}$, then this individual's utility from staying in neighborhood $B$ is $(1+1)\left(1+\frac{1}{2}\right)-c_B=3-c_B\le 3$. If he would move to neighborhood $A$ his utility would be $(1+1)(1+1)-c_A=4-c_A>3$, so all individuals in neighborhood $B$ cannot be an equilibrium. Now assume that only $A$ is occupied and again consider the most prestigious individual with $\theta=1$. His utility from staying in neighborhood $A$ is $(1+1)\left(1+\frac{1}{2}\right)-c_A=3-c_A$, and his utility from moving to neighborhood $B$ is $(1+1)(1+1)-c_B=4-c_B>3-c_A$ so all individuals in neighborhood $A$ cannot be an equilibrium - contradiction.

(b) Let an equilibrium be a pair $(\Theta_A,\Theta_B)$, where $\Theta_i\equiv\{\theta:\text{type }\theta\text{ locates in neighborhood }i\}$, and let $\bar\theta_A,\bar\theta_B$ be the average prestige levels associated with such an equilibrium.

Claim: $\bar\theta_A$ must take on the form $[\hat\theta,1]$, for some $\hat\theta$.

*Proof:* Assume $\theta'$ prefers $A$ to $B$: $(1+\theta')(1+\bar\theta_A)-c_A>(1+\theta')(1+\bar\theta_B)-c_B$. Rearranging gives us: $(1+\theta')\ge\frac{c_A-c_B}{\bar\theta_A-\bar\theta_B}$, which implies that all types locates in which neighborhood, and it is calculated by solving:

$$(1+\hat\theta)\left(1+\frac{1+\hat\theta}{2}\right)-c_A=(1+\hat\theta)\left(1+\frac{\hat\theta}{2}\right)-c_B,$$

which yields, $\hat\theta=2(c_A-c_B)-1$.

(c) Starting at the equilibrium with $\hat\theta$ as given above, if a small group of individuals from the lower end of neighborhood $A$ move to neighborhood $B$, then the average prestige in both neighborhoods will rise. In particular, if for some $\epsilon>0$ the segment $[\hat\theta,\hat\theta+\epsilon]$ moved from $A$ to $B$, the average prestige in both neighborhoods would rise by $\frac{\epsilon}{2}$. So, in both neighborhoods, an individual of type $\theta$ who did not move will have a positive change in utility of $(1+\theta)\frac{\epsilon}{2}$.

For a type $\theta$ individual who moved from $A$ to $B$, there will be a negative change in utility equal to

$$(1+\theta)\left(1+\frac{\hat\theta}{2}+\frac{\epsilon}{2}\right)-c_B-\left[(1+\theta)\left(1+\frac{1}{2}+\frac{\hat\theta}{2}\right)-c_A\right]=(1+\theta)\left(\frac{\epsilon-1}{2}\right)+(c_A-c_B).$$

We denote the total benefit from such a change as $B$, and the total cost as $C$, so that we have

$$B(\epsilon)=\int_0^{\hat\theta}(1+\theta)\frac{\epsilon}{2}\,d\theta+\int_{\hat\theta+\epsilon}^{1}(1+\theta)\frac{\epsilon}{2}\,d\theta,$$

$$C(\epsilon)=\int_{\hat\theta}^{\hat\theta+\epsilon}\left[(1+\theta)\left(\frac{\epsilon-1}{2}\right)+(c_A-c_B)\right]d\theta,$$

and we can evaluate the effect of such a change when $\epsilon=0$:

$$\left.\frac{dB(\epsilon)}{d\epsilon}\right|_{\epsilon=0}=\int_0^{\hat\theta}(1+\theta)\frac{1}{2}\,d\theta+\int_{\hat\theta+\epsilon}^{1}(1+\theta)\frac{1}{2}\,d\theta-(1+\hat\theta+\epsilon)\frac{\epsilon}{2}$$

$$=\frac{\hat\theta}{2}+\frac{\hat\theta^2}{4}+\frac{1}{2}+\frac{1}{4}-\frac{\hat\theta+\epsilon}{2}-\frac{(\hat\theta+\epsilon)^2}{4}-(1+\hat\theta+\epsilon)\frac{\epsilon}{2}=\frac{3}{4},$$

$$\left.\frac{dC(\epsilon)}{d\epsilon}\right|_{\epsilon=0}=\int_{\hat\theta}^{\hat\theta+\epsilon}(1+\theta)\frac{1}{2}\,d\theta+\left[(1+\hat\theta+\epsilon)\left(\frac{\epsilon-1}{2}\right)+c_A-c_B\right]$$

$$=\frac{\hat\theta+\epsilon}{2}-\frac{\hat\theta}{2}+\frac{(\hat\theta+\epsilon)^2}{4}-\frac{\hat\theta^2}{4}+[2(c_A-c_B)+\epsilon]\left(\frac{\epsilon-1}{2}\right)+c_A-c_B=0.$$

(Note that the last equality is true since from the conclusion of part (b) above we have that $1+\hat\theta=2(c_A-c_B)]$. We conclude that a marginal increase in $\epsilon$ at $\epsilon=0$ will lead to higher benefits than costs, and therefore we can find an $\epsilon>0$ and transfers from the individuals who don't move to those that move that will make all individuals better off.

**11.E.1.**　(a) The optimal quantity $\hat h$ is determined by solving

$$\max_{\hat h}\ E_\eta[\phi(h,\eta)] + E_\theta[\pi(h,\theta)],$$

which yields the FOC $E_\eta\left[\frac{\partial\phi(\hat h,\eta)}{\partial h}\right] + E_\theta\left[\frac{\partial\pi(\hat h,\theta)}{\partial h}\right] \le 0$, and substituting the functional form we have $\gamma - c\hat h + E[\eta] + \beta - b\hat h + E[\theta] \le 0$, from which we solve: $\hat h \ge \frac{\gamma + \beta}{c + b}$, with equality for $\hat h \ge 0$.

(b) Given a tax $t$, the firm will maximize profits and will choose $h$ according to the FOC $\frac{\partial\pi(h,\theta)}{\partial h} - t = 0$, which yields the firm's "reaction" function to a tax $t$, given $\theta$, as $h(t,\theta) = \frac{\theta + \beta - t}{b}$. The optimal tax $\hat t$ will be given by

$$\max_{\hat t}\ E[\phi(h(t,\theta),\eta)] + E[\pi(h(t,\theta),\theta)],$$

which yields the FOC $E\left[\frac{\partial\phi(h(t,\theta),\eta)}{\partial h}\cdot\frac{\partial h(t,\theta)}{\partial t}\right] + E\left[\frac{\partial\pi(h(t,\theta),\theta)}{\partial h}\cdot\frac{\partial h(t,\theta)}{\partial t}\right] = 0$. Since $\frac{\partial h(t,\theta)}{\partial t} = -\frac{1}{b}$ is a constant, we can cancel out the $\frac{\partial h(t,\theta)}{\partial t}$ from the FOC, and substituting the functional form of our functions the FOC becomes:

$$\gamma - c\cdot\frac{E[\theta] + \beta - t}{b} + E[\eta] + \beta - b\cdot\frac{E[\theta] + \beta - t}{b} + E[\theta] = 0,$$

from which we solve: $\hat t = \frac{\beta c - \gamma b}{c + b}$.

(c) The choices of $\hat h$ and $\hat t$ are depicted in figure 11.E.1(a). The intersection of the expected marginal profits and marginal utility curves solves for $\hat h$ and $\hat t$ as shown. Consider a realization of $\theta$ and $\eta$ that gives rise to curves intersecting at the point $x$ as shown. The optimal level of the externality is, therefore, $h^*$. If we use quantity regulation $\hat h$, the dead weight loss (or just "loss") is the triangle $xuv$, while if we use tax regulation $\hat t$, the firm will choose $h(\hat t,\theta)$, and the loss is the triangle $xyz$.

![Figure 11.E.1(a)](../images/chapter11/fig11E1a-tax-vs-quantity-loss.png)

*Figure 11.E.1(a)*

We need to compare the expected difference in losses to determine which policy is better.

Before we proceed, we will introduce a non standard, yet helpful way of calculating the area of a triangle. Consider the triangle in figure 11.E.1(b). The area is normally calculated using the formula $A = \frac{1}{2}ed$. We can divide the edge $e$ into $e_1$ and $e_2$, and we can then write $d = \frac{e_1}{b}$, where $b$ is the slope of the top edge of the triangle. We can also write $e_1 = \frac{b}{b+c}\cdot e$, which we can then substitute into the above to get: $A = \frac{1}{2}\cdot\frac{e^2}{b+c}$.

![Figure 11.E.1(b)](../images/chapter11/fig11E1b-triangle-area.png)

*Figure 11.E.1(b)*

Getting back to Figure 11.E.1(a), we can apply this to calculate the area of the triangle $xuv$: it is the edge $uv$ squared, divided by twice the sum of the slopes of both marginal curves. The height of the edge $uv$ is

$$\frac{\partial\pi(\hat h,\theta)}{\partial h} - \left(-\frac{\partial\phi(\hat h,\eta)}{\partial h}\right) = \left(\beta - b\cdot\frac{\gamma + \beta}{c + b} + \theta\right) + \left(\gamma - c\cdot\frac{\gamma + \beta}{c + b} + \eta\right) = \theta + \eta,$$

so that the loss from quantity regulation is,

$$L_h = \frac{(\theta + \eta)^2}{2(b+c)}.$$

To calculate the area of the loss from taxation, we need the height of the edge $yz$, which is calculated by

$$\frac{\partial\phi(h(\hat t,\theta),\eta)}{\partial h} - \frac{\partial\pi(h(\hat t,\theta),\theta)}{\partial h} = -\left(\gamma - c\cdot\frac{\theta + \beta - \hat t}{b} + \eta\right) - \left(\beta - b\cdot\frac{\theta + \beta - \hat t}{b} + \theta\right)$$

$$= -\gamma + \frac{c}{b}(\theta + \beta - \hat t) - \eta - \hat t$$

$$= c[h(\hat t,\theta) - \hat h] - \eta,$$

where the last equality follows because we can rewrite $\hat t = c\cdot\hat h - \gamma$ (follows by simple algebra). We need to find $h(\hat t,\theta) - \hat h$, and again using simple algebra we get that $h(\hat t,\theta) - \hat h = \frac{\theta}{b}$, which gives us the loss from taxation,

$$L_t = \frac{\left(\frac{\theta c}{b} - \eta\right)^2}{2(b+c)}.$$

We can now calculate the expected difference in losses,

$$E[L_h - L_t] = \frac{1}{2(b+c)}\cdot E\left[(\theta + \eta)^2 - \left(\frac{\theta c}{b} - \eta\right)^2\right] = \frac{\sigma_\theta^2(b-c)}{2b^2},$$

which implies that the optimal choice between quantity and tax regulation depends on the sign of $(b-c)$. When this term is positive, the economy is more sensitive to changes in the firm, and therefore taxation is better since it changes the level of the externality depending on the firm's realized marginal profits. The reverse is true when the term is negative.

**11.E.2.**　The optimal quantities $(\hat h_1,\hat h_2)$ are determined by solving

$$\max_{\hat h_1,\hat h_2}\ E_\eta[\phi(h_1 + h_2,\eta)] + E_\theta[\pi(h_1,\theta)] + E_\theta[\pi(h_2,\theta)],$$

which yields the FOCs

$$E_\eta\left[\frac{\partial\phi(\hat h_1 + \hat h_2,\eta)}{\partial h}\right] + E_{\theta_1}\left[\frac{\partial\pi(\hat h_1,\theta_1)}{\partial h_1}\right] \le 0,$$

$$E_\eta\left[\frac{\partial\phi(\hat h_1 + \hat h_2,\eta)}{\partial h}\right] + E_{\theta_2}\left[\frac{\partial\pi(\hat h_2,\theta_2)}{\partial h_2}\right] \le 0,$$

Substituting the functional form we get $\hat h_2 = \hat h_2 \ge \frac{\gamma + \beta}{2c + b}$, with equality for $\hat h \ge 0$.

Similarly, given a pair of taxes $(t_1,t_2)$, each firm will maximize profits and will choose $h_i$ according to the FOC $\frac{\partial\pi_i(h_i,\theta_i)}{\partial h_i} - t = 0$, which yields each firm's "reaction" function to a tax $t$, given $\theta_i$, as $h_i(t,\theta_i) = \frac{\theta_i + \beta - t}{b}$.

The optimal taxes $\hat t_i$ will be given by

$$\max_{\hat t_1,\hat t_2}\ E[\phi(h_1(t_1,\theta_1) + h_2(t_2,\theta_2),\eta)] + E[\pi_1(h_1(t_1,\theta_1),\theta_1)] + E[\pi_2(h_2(t_2,\theta_2),\theta_2)],$$

Which can be calculated in a similar way as in exercise 11.E.1.

When comparing between the two instruments things become a little more cumbersome, and for an analysis we refer the reader to Section V in:

M. Weitzman (1974) "Prices vs. Quantities," *Review of Economic Studies* 41:477–91.

It is, however, worthwhile to convey the intuition for the effects of $\sigma_{12}$: If the marginal profits of each firm are perfectly correlated, then it is as if we have one producer and the analysis of exercise 11.E.1 follows through. As $\sigma_{12}$ falls (they become less correlated) then it is more likely that taxes, which yield negatively correlated output decisions when the shocks are negatively correlated, will be more efficient than quantity quotas.

**11.E.3.**　Assume that there exists another weakly dominant strategy that is not truth telling, i.e., there exists $c'$ such that the consumer announces $\hat c(c') = c'' \ne c'$. If $c'' > c'$ then when $c'' > \hat b > c'$, the consumer is not playing a best response to $\hat b$, and any $\hat c > \hat b$ is strictly better for him. Similarly, if $c'' < c'$ then when $c'' < \hat b < c'$, the consumer is not playing a best response to $\hat b$, and any $\hat c < \hat b$ is strictly better for him - a contradiction to there being a weakly dominant strategy which is not truth telling.

**11.E.4.**　We can write the scheme for the consumer as $t(\hat b,\hat c) + T(\hat b)$, where $t(\hat b,\hat c)$ is the scheme described in the textbook. Given $\hat b$, the consumer will want to maximize his utility, $u(\hat b,\hat c) = t(\hat b,\hat c) + T(\hat b) - c$. But this is equivalent to maximizing $t(\hat b,\hat c) - c$, the same as in the textbook. Therefore, adding $T(\hat b)$ changes nothing (as does adding $T(\hat c)$ to the firm).

**11.E.5.**　Consider the scheme where every agent $i$ announces a benefit $\hat b_i$. We call an agent $i$ "pivotal to build" if $\sum_{i=1}^{I}\hat b_i \ge K$ and $\sum_{j\ne i}\hat b_j < K$. That is, if agent $i$'s announcement causes the project to be built. Similarly, we call an agent $i$ "pivotal to not build" if $\sum_{i=1}^{I}\hat b_i < K$ and $\sum_{j\ne i}\hat b_j \ge K$. (Note that if $\sum_{i=1}^{I}\hat b_i \ge K$ then there can be more than one pivotal agent to build but no pivotal agents not to build, and similarly, but reversed, for $\sum_{i=1}^{I}\hat b_i < K$.)

The scheme works as follows. If $\sum_{i=1}^{I}\hat b_i \ge K$ then the project is built, and each agent pays a tax $t_i$ in the following way:

$$t_i = 0 \text{ if agent } i \text{ is not pivotal to build,}$$

$$t_i = K - \sum_{j\ne i}\hat b_j > 0 \text{ if agent } i \text{ is pivotal to build.}$$

If $\sum_{i=1}^{I}\hat b_i < K$ then the project is not built, and each agent pays a tax $t_i$ in the following way:

$$t_i = 0 \text{ if agent } i \text{ is not pivotal not to build,}$$

$$t_i = \sum_{j\ne i}\hat b_j - K > 0 \text{ if agent } i \text{ is pivotal not to build.}$$

We need to show that this scheme chooses the choice of building in a Pareto optimal way, and that truth-telling is a weakly dominant strategy (we will deal with balancing the budget at the end). We show this for all cases:

Case 1: $\sum_{j\ne i}\hat b_j < K$ and $b_i + \sum_{j\ne i}\hat b_j \ge K$.

If agent $i$ announces some $\hat b_i$ such that the project is not built, he is not pivotal in any way and his utility is zero. If, however, he announces $\hat b_i$ such that the project is built (in particular $\hat b_i = b_i$), then he is pivotal to build and his utility will be $u_i = b_i - \left(K - \sum_{j\ne i}\hat b_j\right) \ge 0$, so that in this case truth telling is a best response.

Case 2: $\sum_{j\ne i}\hat b_j < K$ and $b_i + \sum_{j\ne i}\hat b_j < K$.

If agent $i$ announces some $\hat b_i$ such that the project is not built (in particular $\hat b_i$), he is not pivotal in any way and his utility is zero. If, however, he announces $\hat b_i$ such that the project is built then he is pivotal to build and his utility will be $u_i = b_i - \left(K - \sum_{j\ne i}\hat b_j\right) < 0$, so that in this case truth telling is a best response.

Case 3: $\sum_{j\ne i}\hat b_j > K$ and $b_i + \sum_{j\ne i}\hat b_j > K$.

If agent $i$ announces some $\hat b_i$ such that the project is built (in particular $\hat b_i = b_i$), then he is not pivotal in any way and his utility is $b_i$. If, however, he announces $\hat b_i$ such that the project is not built, then he is pivotal to not build and his utility will be $u_i = 0 - \left(\sum_{j\ne i}\hat b_j - K\right) < b_i$, so that in this case truth telling is a best response.

Case 4: $\sum_{j\ne i}\hat b_j > K$ and $b_i + \sum_{j\ne i}\hat b_j < K$.

If agent $i$ announces some $\hat b_i$ such that the project is built, then he is not pivotal in any way and his utility is $b_i$. If, however, he announces $\hat b_i$ such that the project is not built (in particular $\hat b_i = b_i$), then he is pivotal to not build and his utility will be $u_i = 0 - \left(\sum_{j\ne i}\hat b_j - K\right) > b_i$, so that in this case truth telling is a best response.

We conclude from the cases above that truth telling is a weakly dominant strategy, so that in equilibrium we will have all agents telling the truth.

This, together with the building decision rule build if and only if $\sum_{i=1}^{I}\hat b_i \ge K$, implies that the Pareto optimal decision will always be carried out. Finally, it is clear that if we add a constant to the tax paid by agents, then truth telling is still a weakly dominant strategy, and we can add such a constant that on average will balance the budget.

**11.E.6.**　The analysis is almost identical to that of exercise 11.D.6, where each agent $i$ announces a vector $(\hat b_i(1),\dots,\hat b_i(N))$, project $n$ is built if and only if $\sum_{i=1}^{I}\hat b_i(n) \ge K(n)$, and the taxes are similarly defined. It can then be shown that truth telling is a weakly dominant strategy for each project $n$, independent of the other projects, so that truth telling is a weakly dominant strategy for all projects. The balance budgeting will also be done by adding constants to the taxes.

**11.E.7.**　We can describe the variable total tax as a function $T(h) = -\phi(h,\bar\eta)$, which promises that $T'(h) = -\frac{\partial\phi(h,\bar\eta)}{\partial h}$. Thus, when the firm maximizes its net profits, $\pi(h,\theta) - T(h)$, then for any realization of $\theta$ we will have $h$ chosen according to the FOC $\frac{\partial\pi(h,\theta)}{\partial h} = -\frac{\partial\phi(h,\bar\eta)}{\partial h}$, which is the condition for Pareto optimality.
