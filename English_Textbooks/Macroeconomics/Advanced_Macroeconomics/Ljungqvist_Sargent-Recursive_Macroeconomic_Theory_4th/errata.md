# errata.md — 照印疑误台账

口径：**一律照印保留（未改）**，只登记、不改正文。每条一节，标题写「小节＋页」，条目写位置、原文、疑误说明、处置。
本册底本为 TeX 排版 PDF，文字层与渲染页不一致时以渲染页为准；发现的排版疑误、式号异常、符号错排记在此处。

| 小节 | 页（印刷/PDF） | 位置 | 原书原文 | 疑误说明 | 处置 |
| --- | --- | --- | --- | --- | --- |
| 1.3.1 Linear quadratic permanent income theory | 6 / 44 | 段末（式 1.3.5 之后） | `… consists of nonhuman wealth (the present value of future income) and financial wealth, A)t.` | 「`A)t.`」疑为排版错位（应为「`A_t.`」或正文与括号错排）；dvips 文字层同为 `A)t.`，非扫描噪声 | 照印未改 |
| 1.4.5 Dynamic principal-agent problems | 23 / 62 | 式 (1.4.10) | `P(v) = \max … [\overline{y}_s - c_s + \beta P(w_s)]\Pi_s` | 右侧缺 `\sum_s`（同页 1.4.8 有），疑漏排求和号 | 照印未改 |
| 2.4 Stochastic linear difference equations | 43 / 82 | 式 (2.4.2a)(2.4.2b) | `E_t w_{t+1} \mid J_t = 0`；`E w_{t+1} w'_{t+1} \mid J_t = I` | 两式均缺外层括号，条件期望记号应为 `E_t(w_{t+1}\mid J_t)`、`E(w_{t+1}w'_{t+1}\mid J_t)`；疑排版漏括号（同书他处皆带括号） | 照印未改 |
| 2.2.9 The likelihood function | 40 / 79 | 式 (2.2.15) | 路径写作 `(\overline{e}_{i_0}, \ldots, \overline{e}_{i_T})`，同式 `L` 内却写 `\overline{x}_{i_T}, \ldots, \overline{x}_{i_0}` | 同一句内用 `\overline{e}` 与 `\overline{x}` 两套记号，疑后一处应为 `\overline{e}` | 照印未改 |
| 2.4.1 First and second moments | 45 / 84 | 式 (2.4.6) 右乘向量第 2 分量 | `\begin{bmatrix} x_{1,t} \\ x_{2t} \end{bmatrix}` | 第 2 分量印作 `x_{2t}`，按上下文应为 `x_{2,t}`（同向量第 1 分量作 `x_{1,t}`） | 照印未改 |
| 2.4.1 First and second moments | 45 / 84；46 / 85 | 条件 A1 前一段；§2.4.1 段首 | `(\mu_0, \Sigma_0) = (Ex_0, E(x - Ex_0)(x - Ex_0)')`；`\Sigma_0 = E(x - Ex_0)(x - Ex_0)'` | 括号内两处变量均印作 `x`，按语义应为 `x_0`（`E(x_0 - Ex_0)(x_0 - Ex_0)'`） | 照印未改 |
| 2.4.1 First and second moments | 47 / 86 | 段「In the special case…」 | `\Sigma_{t+j,t} = A_0^j\Sigma_\infty` | 下标 `0` 疑为多余，按上文非随机差分方程应为 `A^j\Sigma_\infty` | 照印未改 |
| 2.7 The Kalman filter | 57 / 96 | §2.7 首段 | `We want seek an expression …` | `want` 后漏 `to`，应为 `We want to seek` | 照印未改 |
| 2.11 The spectrum | 70 / 109；71 / 110 | 图 2.11.3 图注与正文 | 图注 `(1 - .8L^1)y_t = w_t`，正文同页作 `a = 1 - .8L^4, b = 1` | 图注指数印作 `L^1`，正文作 `L^4`，两处不一致，季节性设定应以 `L^4` 为准 | 照印未改 |
| 2.12.5 Invariant subspace approach | 81 / 120 | 式 (2.12.26) 左端矩阵对角元 | `\begin{bmatrix} \beta & 0 & 0 \\ 0 & I & 0 \\ 0 & 0 & 1 \end{bmatrix}` | 对角第 2 元排作斜体 `I`（字母），按上下文应为数字 `1`（与第 3 元同为恒等元） | 正文按 `1` 转录，台账登记 |
| 2.A.2 A second-order difference equation | 84 / 123 | 首段第二句（引语） | `by "solving stable roots (in this case $\lambda_1$ backward, and unstable roots (in this case $\lambda_2$) forward"` | 引语内「(in this case $\lambda_1$」缺右括号，括号不配对；疑应为「(in this case $\lambda_1$) backward」 | 照印未改（括注照印） |
| 2. Exercises | 103 / 142 | Exercise 2.29 | 首个子问 `a.`（Show that），紧接的子问亦印作 `a.`（Guess that $\mu_t = Px_t$） | 同一习题内 `a.` 重复，后一处按序列应为 `b.` | 照印未改（两处均作 `**a.**`） |
| 2. Exercises | 104 / 143 | Exercise 2.30 c | $U(x)=\max_u\{r(x,u)+\delta\beta V(Ax+Bu)\}$ 与紧随的 $U(x)=r(x,-Gx)+\delta\beta V((A-BG)x)$ 均编号 `(2)` | 同页两式重号，后者按序列应为 `(3)` | 照印未改（两式均标 `\tag{2}`） |
| 3.1.4 A sample Euler equation | 111 / 150 | 式 (3.1.17) | `\beta u'\left[f\left(\tilde{k}\right) - \hat{k}\right]f'\left(\tilde{k}\right)` | 同一式第 2 个括号内的 `k` 印作 `\hat{k}`（尖帽），与本节他处（含上页 (3.1.15)(3.1.16)）的 `\tilde{k}`（波浪）不一致；下一句又称 "where $\hat{k}$ denotes the two-period-ahead value of $k$" | 照印未改（`\hat{k}` 照排） |
| 3.1.1 Three computational methods | 109 / 148 | 第三段 | `Chapter 4 describes computational methods that can applied to problems that cannot be solved by hand.` | `can` 与 `applied` 之间漏 `be`，应为 `that can be applied` | 照印未改 |
| 4.4 Application of Howard improvement algorithm | 118 / 157；119 / 158 | 正文人名 | `Following Putterman and Brumelle (1979) and Putterman and Shin (1978)`；`Following Putterman and Brumelle, ...` | 原书将 Puterman（人名，单 t）排作 `Putterman`（双 t），共 3 处；引文年份无误 | 照印未改（一律 `Putterman`） |
| 4.7 Polynomial approximations | 122 / 161；125 / 164 | (4.7.1)–(4.7.3) 与正文 | 式内作 `V^e, V^u`，正文却写 `$V_u$ is a value for next period`；步骤 7 又写 `\min_{V^u}\tilde{C}_i(V_u)` | 同一记号上标 `V^u` 与下标 `V_u` 混用，疑为排印不一致 | 照印未改（各自按原样排） |
| 4.7.3 Algorithm: summary | 127 / 166 | 步骤 5、步骤 8 | `for example, $c_j = 0, \ldots, n$`；`these $m$ values of $C_{j+1}(V_\ell^u)$` | 步骤 5 疑应为 `c_j = 0`（此处 j 非区间变量）；步骤 8 的 `C_{j+1}`、`V_\ell^u` 与上文 `C_{i+1}(V_i^u)` 迭代下标不成序 | 照印未改 |
| 5.3 The stochastic optimal linear regulator problem | 133 / 172 | 式 (5.3.6) | `F = \beta\left(Q + \beta B'P'B\right)^{-1}B'PA` | 括号内印作 `B'P'B`（P 带撇），与同页 (5.3.4)(5.3.5) 及第 5.2 节各式的 `B'PB` 不一致，疑为多一个撇 | 照印未改 |
| 5.3.1 Discussion of certainty equivalence | 134 / 173 | 首段第 1 句 | `although through $d$ the objective function (5.3.3) depends on $CC'$` | 目标函数编号印作 (5.3.3)（该式是 $E\epsilon_t\epsilon_t' = I$），按上下文应为 (5.3.1) | 照印未改 |
| 5.5 A Lagrangian formulation | 138 / 177 | $\mu_0$ 定义后一段 | `which is a time $t = 0$ counterpart to the second equation of system (5.5.1)` | 一阶条件方程组编号为 (5.5.2)，(5.5.1) 是拉格朗日函数式，此处应为 (5.5.2) | 照印未改 |
| 5.6 The Kalman filter again | 142 / 181 | 状态空间系统说明段 | `$w_t$ is an i.i.d. sequence Gaussian vector with $Ew_tw_t' = I$` | `sequence` 与 `Gaussian` 语序颠倒，按语义应为 `an i.i.d. Gaussian sequence vector` | 照印未改 |
| 5. Exercises | 154 / 193 | Exercise 5.13 题末 | `$\epsilon_{t+1}] \sim \mathcal{N}(0, 1)$` | 分布记号左括号缺失（印作 `ε_{t+1}]`），同章他处均作 `$\epsilon_{t+1} \sim \mathcal{N}(0,1)$` | 正文按 `$\epsilon_{t+1} \sim \mathcal{N}(0, 1)$` 转录，台账登记 |
| 5. Exercises | 155 / 194 | Exercise 5.14 约束式第 2 行 | `$y_{t+1} = (1 - \rho_1 - \rho_2) + \rho_1y_t + \rho_2y_{t-3} + \sigma_y\epsilon_{t+1}$` | 滞后项印作 `y_{t-3}`，参照 Exercise 5.13 同类式（`y_{t-1}`）及初条件 $y_{-1}, y_{-2}, y_{-3}$ 的设定，应为 `y_{t-1}`；此处照印 `y_{t-3}` | 照印未改 |
| 6.3.5 Firing | 171 / 210 | 首段 | `situations where they would facing possible firings` | `would` 后漏 `be`（应为 `would be facing`），与前文 `had we allowed…` 的反事实语气一致 | 照印未改 |
| 6.5 A model of career choice | 173 / 212 | 首段 | `whether to draw a new career and or job` | `and` 与 `or` 并列重复（应为 `a new career and job` 或 `a new career or job`） | 照印未改 |
| 6.5 A model of career choice | 176 / 215 | 「These results explain…」段首 | `… plotted in Figure 6.5.1 At the boundary separating …` | 句号缺失，`Figure 6.5.1` 与后句直接相连 | 照印未改 |
| 6.6 Offer distribution unknown | 180 / 219；181 / 220 | 图 6.6.3 前后正文 | `In both panels, the lower line shows the cumulative distribution function when nature draws from F and the lower panel shows the c.d.f. when nature draws from G.` | 前后自相矛盾：前半称「lower line」、后半称「lower panel」；按图 6.6.3 图注应为「下面板的下方实线为 F、虚点线为 G」 | 照印未改 |
| 6.7 An equilibrium price distribution | 185 / 224 | §6.7.3 首段 | `The firm begins by computing the fraction of its customers who will have received one offer and the fraction of its customers who will have received only one offer` | 并列两项实为同一件事（均为「只收到一份报价」），疑原意为「收到零份」与「收到一份」两类 | 照印未改 |
| 6.7 An equilibrium price distribution | 185 / 224 | §6.7.4 段中 | `We have assume that G is differentiable` | `assume` 漏末字母，应为 `assumed` | 照印未改 |
| 6.7 An equilibrium price distribution | 186 / 225 | §6.7.4 DEFINITION 第 (ii) 条 | `c = \int_{\underline{P}}^{\tilde p} dH\left(p\right)` | 积分漏被积的 `H(p)`（应为 `\int H(p)dp`，与 §6.7.2 式 (6.7.3) 的 `c = \int H(p)dp` 一致） | 照印未改 |
| 6.7.5 Special cases | 187 / 226 | 编号列表第 3 条 | `3 Finally, consider the general case in which q ∈ (0, 1) …` | 前两条编号为「1.」「2.」带句点，第 3 条印作「3」缺句点 | 照印未改 |
| Exercises 6.13 | 173 / 212 | 「Search and asset accumulation」资产预算段 | `The random gross return R_{t+1} is observed at the beginning of period t + 1 before the worker chooses n_{t+1}, c_{t+1}.` | 期初选择应为资产 `a_{t+1}` 与消费 `c_{t+1}`；`n_{t+1}` 疑为 `a_{t+1}` 之误（本题状态变量为资产 `a_t`） | 照印未改 |
| Exercises 6.18 | 177 / 216 | 「Jovanovic (1979b)」资本演化段 | `and x_0 = μ where t is tenure on the job, and μ is the value of the “match” parameter` | 语序错乱：`where t is tenure on the job` 悬空，与 `x_0 = μ` 无语法关系 | 照印未改 |
| Exercises 6.20 | 178 / 217 | 分段 c.d.f. 定义 | `1 − α for B − αB ≤ w < B` | 与 c.d.f. 单调性矛盾：`w = αB` 处已取值 `α`，末段却回到 `1 − α`；且 `α > .5` 时 `αB > B − αB`，分段区间倒置。疑原意为 `α + (w − αB)/B` 一类 | 照印未改 |
| 6.A.2 Example 5 | 204 / 243 | 「Numerical examples」参数设置句 | `while the second sets m = 10 and λ = 0 and third sets` | 缺并列连词前的逗号与第二处冠词，应为 `… and the third sets` | 照印未改 |
| 7.5.2 Decentralization | 237 / 276 | 式 (7.5.9) 的 wage 项 | `w_{st}S_t` | 前后各处均作 `w_{St}`（大写 S 表 skilled），此处小写 s 与本章记号不一致 | 照印未改 |
| 8.8.6 Equivalence of allocations | 273 / 312 | 末式 | `\tilde{c}_0^i(s_0) + \sum_{t=1}^{\infty}\sum_{s^t}q_t^0(s^t)[c_t^i(s^t) - y_t^i(s^t)] = y_t^i(s_0) + 0.` | 右端下标印作 `t`（`y_t^i(s_0)`），与本式的 `s_0` 期约定及上方式 (8.8.9) 的 `y_0^i(s_0)` 不一致，应为 `y_0^i(s_0)`。已放大 1:1 目视确认印的就是 `t` | 照印未改 |
| 8.9.4 Computing an equilibrium | 279 / 318 | "applying this procedure" 段 | 第二个消费者的交易量印作 `a_2^1(s_2 = 1) = \frac{.5}{1-\beta}`、`a_2^1(s_2 = 0) = \frac{-.5}{1-\beta}` | 与前半句第一消费者的 `a_2^1` 同号同名；按文意第二消费者应为 `a_2^2`（1.2× 放大确认印的就是上标 `1`） | 照印未改 |
| 8.9.4 Computing an equilibrium | 279 / 318 | 同段价格系统 | `Q_1(s_2 = 0\|s_1 = 0) = .5\beta` | 前一项为 `Q_1(s_2 = 1\|s_1 = 1) = .5\beta`；此处条件似应为 `s_1 = 1`（与下一项 `Q_1(s_2 = 0\|s_1 = 0)` 成对），存疑 | 照印未改 |
| 8.10.1 Arbitrage-free pricing | 282 / 321 | (8.10.4b) 后段 | `solve for \sum_{s_{t+1}} Q_1(s_{t+1}\|s_t)z_{t,1}(s_t)` | 同段其余处均作 `z_{t,1}(s^{t+1})`；此处上标印作 `s_t`，疑为 `s^{t+1}` 之误 | 照印未改 |
| 8.12 Recursive version of Pareto problem | 285 / 324 | `v` 的递归式 | `v = \sum_{s=1}^{S}[u_1(c_s) + \beta w_s]\Pi_i` | 末因子印作 `\Pi_i`，但求和指标为 `s`，应为 `\Pi_s`（与下页 `P(v) = \sum[u_2(1-c_s)+\beta P(w_s)]\Pi_s` 一致） | 照印未改 |
| 8.C.3 Beneficial market incompleteness | 301 / 340 | 注 22 首句 | `is that an consumer with subjective probabilities that differ from the true probabilities` | 冠词误排：`an consumer` 应为 `a consumer` | 照印未改 |
| Exercises 8.2 | 305 / 344 | 末句 | `Preferences are identical with those described in exercise 8.25.` | 8.2 是 8.1 的改写版，承接的是 8.1 的偏好；8.25 是同章另一题（Recovering probabilities from prices, II），与本题无关，应为 `exercise 8.1` | 照印未改 |
| 8.8 Optimal taxation | 311 / 350 | 政府支出约束句 | `The p value of its expenditures must not exceed the value of its revenues` | `present` 只剩首字母 `p`（1:1 放大与文字层同为 `The p`），疑排版截断，应为 `The present value` | 照印未改 |
| Exercise 8.14 | 316 / 355 | 衰退与繁荣的定义句 | `booms y_t(1) = \bar{y}^0` | 上一句刚定义 `y_t^1(s_t)=s_t\bar{y}^1` 且 `\bar{y}^0<\bar{y}^1`，繁荣期应为 `\bar{y}^1`；印作 `\bar{y}^0` 与「繁荣」二字矛盾 | 照印未改 |
| Exercise 8.23 c | 324 / 363 | 贝尔曼方程求和下标 | `P(v)=\max_{\{c_s,w_s\}}\sum_{i=s}^{S}[u_2(1-c_s)+\beta P(w_s)]\Pi_s^2` | 求和下限印作 `i=s`，与该式紧接着的约束式 `\sum_{s=1}^{S}[u_1(c_s)+\beta w_s]\Pi_s^1` 不一致，应为 `s=1` | 照印未改 |
| 9.2.4 Computing equilibria | 341 / 380 | example 5 后的检验段首句 | `See Figure 9.2.2.` | 本段讨论 example 5 的 α 序列与 Figure 9.2.4 的高低利率均衡；Figure 9.2.2 是非平稳均衡路径图，与本段无关，应为 `See Figure 9.2.4.` | 照印未改 |
| 9.2.4 Computing equilibria | 341 / 380 | 同段末句 | `Notice that Figure 9.2.2 suggests that the stationary α_i = 1 equilibrium is not stable, while the autarkic equilibrium is.` | 稳定性结论出自 Figure 9.2.4（两条可行性线与 offer curve 的交点），此处图号同属误引，应为 `Figure 9.2.4` | 照印未改 |
| 9.7 Optimality and the existence of monetary equilibria | 357 / 396 | (9.7.16) 化简说明首句 | `where we have used the stationary rate or return in (9.7.5)` | `or` 为 `of` 之误，应为 `the stationary rate of return` | 照印未改 |
| 9.10 前 Exercise 9.5 | 371 / 410 | Exercise 9.5 设题第二段 | `where $c_t^i$ is the consumption of the time $t$ good of an agent born in $i$` | 他处均作 `born at $i$`（同批 p405 Exercise 9.1 为 `born at $i$ in time $t`，9.8 节亦作 `born at $t$`），此处 `in` 疑为 `at` 之误 | 照印未改 |
| 10.1 Borrowing limits and Ricardian equivalence | 379 / 418 | 首段倒数第二句 | `Chapters 11 amd 13 will describe general equilibrium analyses of the Ricardian doctrine` | `amd` 为 `and` 之误（像素 1:1 目视确认印的就是 `amd`，非文字层噪声） | 照印未改 |
| 10.3.1 Effect on household | 384 / 423 | 首句（`A comparison of …` 段） | `A comparison of equations (10.2.3) and (10.3.5) indicates how taxes affect \tilde{b}_t` | 句末缺句点，与下一段「We use the following definition:」直接相连 | 照印未改（不加句点） |
| 11.4.1 Irrelevance of maturity structure of government debt | 398 / 437 | 注 6 首句 | `For models that restrict the maturity structure of government debt by imposing more imperfections than we does this chapter` | `than we does this chapter` 语法不成句，疑为 `than does this chapter`（多一个 `we`）；像素 1:1 确认印的就是 `we does` | 照印未改 |
| 11.6.7 No lump-sum taxes available | 408 / 447 | 段中条件句 | `If the government budget would have have a deficit in present value without lump sum taxes` | `have have` 衍字，疑为 `would have a deficit` | 照印未改 |
| 11.8 Effects of taxes on equilibrium allocations and prices | 410 / 449 | 首段第二句 | `The household can affect his payments of a *distorting* by altering a decision.` | `a distorting` 后疑脱 `tax`（对句为 `his payments of a *nondistorting* tax`）；像素 1:1 确认印的就是 `a distorting by` | 照印未改 |
| 11.11 Growth | 428 / 467 | 小标题 | `Immediate (unforeseen) jump in productivity growth at $t = 1$.` | 同段正文作 `an immediate jump in μ at $t = 0`，图 11.11.2 亦画在 $t = 0$；小标题的 1 疑为笔误 | 照印未改 |
| 11.12.1 Steady-state calculations | 431 / 470 | (11.12.5) | `1 = β[(1 + (1 − τ_k)(F_k(k̄,n̄) − δ)]` | 左括号多出一个、右括号缺一个；按 (11.11.7) 同构式应读作 $\beta[1+(1-\tau_k)(F_k-\delta)]$ | 照印未改，LaTeX 按平衡式录入 |
| 11.10.7 A remark about accuracy | 426 / 465 | 注 27 第 3 行 | `workers are oﬀtheir labor supply curve` | `oﬀtheir` 排字丢空格，应为 `off their` | 正文按 `off their` 录（排字问题，非语义疑误） |
| 11.12.2 | 436 / 475 | 首段第 7 行 | “the periods before $t = 0$” | 上下文为 $t = 10$ 的税收变动，此处应为 before $t = 10$；印作 0 系误 | 照印录为 $t = 0$，不改正文 |
| 11.13.4 | 440 / 479 | 末段列式 | “…(11.13.18), (11.13.19), (11.13.6), (11.13.9), and (11.13.18)” | (11.13.18) 在同一列举中出现两次；按上下文第二处疑应为 (11.13.10)/(11.13.11) | 照印录入，不改列式 |
| 11.13.5.1 | 442 / 481 | 第 6 句 | “Figure 11.13.2 presents the transitional dynamics.” | 本节讲开放贸易，对应图为 11.13.1；11.13.2 是下节 $g$ 上升之图 | 照印录入，图按 11.13.1 插入 |
| 11.13.5.2 | 443 / 482 | 第 3 段 | “all variable converge smoothly” | 应为 all variables converge | 照印录入 |
| 11.14 | 447 / 486 | 第 1 段 | “Europe has taxed labor more highly that the United States” | 比较句误用 that，应为 than | 照印录入 |
| A. Log linear | 448 / 487 | 第 1 段末 | “replaced by it's log here” | it's 应为 its | 照印录入 |
| Ex. 11.1 | 449 / 488 | 第 1 段 | “endowed wtih one unit of labor” | wtih 应为 with | 照印录入 |
| Ex. 11.4 c | 455 / 494 | 第 2 句后 | “Find the new steady state value of the capital stock in a competitive equilibrium.” 在同一问内出现两次 | 疑为排版重复 | 照印录入 |
| Ex. 11.7 d | 459 / 498 | d 段末 | “to balance it's budget” | it's 应为 its | 照印录入 |
| Ex. 11.10 | 462 / 501 | 题干末 | $\bar R_{t+1}=\frac{1+\tau_{ct}}{1+\tau_{ct+1}}[1+(1-\tau_{kt+1})(f'(k_{t+1}-\delta)]$ | 括号不配对：`(f'(k_{t+1}-\delta)` 少一个右括号，印作缺 | 照印录入（外层 \left[ \right] 补齐可编译） |
| Ex. 11.19 d | 470 / 509 | d 问 | “please tell how you would could a shooting algorithm” | 疑应为 would code | 照印录入 |
| 12.5.5 | 525 / 486 | 第 1 段第 2 句 | “This follows immediately from fact that the household's desired …” | 疑脱定冠词，应为 from the fact that | 照印录入 |
| 12.5.1 | 522 / 483 | (12.5.3b) 右端 | $\tilde Q_t(s_{t+1}\mid s^t)=\beta\frac{u_c(\cdot)}{u_c(\cdot)}\pi_t(s^{t+1}\mid s^t)$ | 概率下标作 $\pi_t$，而 (12.3.1c)、(12.5.2c) 同类式作 $\pi_{t+1}$；同一式下方正文亦写 $\pi_t(s^{t+1}\mid s^t)$ | 照印录入 |
| 12.4–12.9 多节 | 515–535 / 476–496 | (12.3.1b)(12.3.1c)(12.4.9a)(12.4.9b)(12.4.14b)(12.5.6a)(12.5.6b) | $F_k(s^t)$、$F_n(s^t)$ | 一阶导未写自变量，实为 $F_k(k,n)$、$F_n(k,n)$ 在各期各历史处的取值（简写） | 照印录入 |
| 12.7–12.9 | 528–535 / 489–496 | (12.7.5b)、(12.9.6c) | $[A's'F_K(X')+(1-\delta)]$ | 同书各处均作 $F_k$，此处两式印作大写 $F_K$，大小写不一致 | 照印录入 |
| 12.9 Recursive competitive equilibrium | 534 / 495 | 定义项 b 前的 decision rules 列举 | $\sigma^n(a,x)$ | 同句其余皆作 $\sigma^n(a,X)$，(12.8.4b) 亦为 $X$；此处小写 $x$ | 照印录入 |
| 12.A.4 Interpretation | 540 / 501 | 第 1 句 | “in representation (12.A.4) (12.A.5) here” | 两处式号之间仅换行、无连接符（疑脱 en dash） | 照印录入 |
| 13.4 Equivalent martingale measure | 510 / 549 | 注 9 中部展示式 | $E[\tilde\pi(s_t\mid s_{t-1})/\pi(s_t\mid s_{t-1})\mid s^{t-1}]=\sum_{s_{t+1}\in S}\tilde\pi(s_t\mid s_{t-1})/\pi(s_t\mid s_{t-1})\cdot\pi(s_t\mid s_{t-1})=1$ | 求和下标作 $s_{t+1}\in S$，而求和项与被求和条件均为 $s_t\mid s_{t-1}$；下标应为 $s_t\in S$ | 照印录入 |
| 13.7.2 Example 2: finite-state version | 515 / 554 | 注 13 第 1 句 | the eigenvalue of maximum modulus $P$ has modulus unity | 「maximum modulus $P$」疑脱 of，应为 the eigenvalue of maximum modulus of $P$ | 照印录入 |
| 13.10 / Ex 13.1c | 544（544/583） | Exercise 13.1 c 题干 | an equilbrium pricing function | 拼写误（字母顺序颠倒） | 转录作 equilibrium |
| 13.A / Ex 13.3a | 546（546/585） | Exercise 13.3 a 题干末句 | what you are assuming about what the representative investor-consumer takes as given, and what she assumes about what she takes as given | 末句疑重复（后半疑应为 what she takes as given 之外的宾语，原书如此） | 照印录入，待核 |
| 14.3 The equity premium puzzle / 注 4 | 555 / 594 | 注 4 首句 | `The assertion that high values of γ are unreasonable is is based on calculations along the lines of Pratt’s described in the preceding section.` | `is is` 衍字一个，疑应为 `is based` | 照印未改 |
| 14.7.2 Stochastic discount factor / 注 22 | 573 / 612 | (14.7.23) 后注首词 | `Tallerini interpreted σ_c − w = σ_cγ as the market price of risk.` | 首词印作 `Tallerini`，疑为 `Tallarini`（注 17 与 §14.7 正文各处拼写为 Tallarini） | 照印未改 |
| 14.10 Reverse engineered consumption heterogeneity / 注 39 | 588 / 627 | 注 39 首词 | `Constantindes and Duffie (1996) assume that the {m_{t+1},C_{t+1}/C_t} processes satisfy …` | 首词印作 `Constantindes`（缺字母 t），应为 `Constantinides`（同节正文 p590 作 Constantinides） | 照印未改 |
| 14.10 Reverse engineered consumption heterogeneity | 590 / 629 | 特征 1 句 | `…together with our J securities, with security j have given return processes {R_{j,t+1}}.` | `have` 语法不合，疑应为 `having`（原书如此） | 照印未改 |
| 14.11.2 Affine term structure of yields | 594 / 633 | 段中 | `Yields are affine functions functions of z_t.` | `functions functions` 衍字一个，疑应为 `affine functions of` | 照印未改 |
| 14.C.3 Reverse engineering a stochastic discount factor | 607 / 646 | 性质 (a) 句末 | `…a volatile variable whose fluctuations are difficult to predict variable` | 句末衍一个 `variable`（像素 1:1 确认），疑应为 `difficult to predict.` | 照印未改 |
| Ex. 14.6 Exponential affine sdf | 615 / 654 | 第 2 段 | `…in the state vector z_t from the vector autoregresssion:` | `autoregresssion` 三 s 连写（像素 1:1 确认），应为 `autoregression` | 照印未改 |
| Ex. 14.21 Distorted beliefs | 626 / 665 | 首句 | `The “physical measure” that governs the log of consumption growth is conistent with the law of motion` | `conistent` 缺首字母 s（像素 1:1 确认），应为 `consistent` | 照印未改 |
| Ex. 14.21 Distorted beliefs | 626 / 665 | 式号序列 | 正文编号式仅印 `(1)`、`(3)`，无 `(2)`；a 问却引用 `specification (2)` | 式号跳号，按序列 `(3)` 应为 `(2)`；a 问所引式号随之存疑 | 照印未改 |
| Ex. 14.21 Distorted beliefs | 627 / 666 | b 问首句 | `Please reverse engineer a stochastic discount factor m_{t+1} that this econometrician would he uncover` | 语序颠倒，应为 `would he` → `he would`（像素 1:1 确认） | 照印未改 |
| Ex. 14.22 Costs of aggregate fluctuations | 628 / 667 | f、g 问首句 | `…under the P measure starting from a given known and C_0 and a deterministic process…` | `given known and` 措辞残缺，疑脱一词（原书如此）；g 问同句 | 照印未改 |
| Ex. 14.24 Unpriced risk | 629 / 668 | 第二系数式 | `\eta_t(j)=\eta_0(j)+\alpha_z(j)z_t` | 第二项矩阵印作 `\alpha_z(j)`，对照下页 p630 散文「$\alpha_z(j),\eta_z(j)$ 为 $m\times m$ 矩阵」应为 `\eta_z(j)` | 照印未改 |
| Ex. 14.24 Unpriced risk | 629 / 668 | 式 (14.11) 末冲击项 | `\eta_t(j)'u_{t+j}` | 末项时间下标印作 `u_{t+j}`（像素 1:1 确认）；对照 Ex.14.6 同类式末项为 $\varepsilon_{t+1}$，疑应为 `u_{t+1}` | 照印未改 |
| 15.1 Introduction | 632 / 671 | 末段（Romer 1990 句） | `growth must asymptotically come to an halt` | 冠词 `an` 后接辅音音素开头的 `halt`，语法应为 `a halt`；像素 1:1 确认原书印 `an` | 照印未改 |

| 16.1 Introduction | 663 / 702 | 段中（Chari, Christiano, and Kehoe 1996 句） | `the model of Chari el al. delivers a coherent general equilibrium analysis` | `el al.` 疑为 `et al.` 脱字母；像素 1:1 确认原书印 `el` | 照印未改 |
| 16.12. A stochastic economy without capital | 691 / 730 | §16.12 式 (16.12.5) 前一段 | `the elimination of multiplier θ0(s0) and invokation of resource constraint yields` | `invokation` 疑为 `invocation`（k/c 之差）；像素 1:1 放大确认原书印 `invokation` | 照印未改 |
| 16.15. Taxation without state-contingent debt | 706 / 745 | §16.15.4 段首句 | `We substitute resource constraint (16.12.1) into the the net-of-interest government surplus` | `the the` 衍一个定冠词；像素 1:1 放大确认原书两个 `the` | 照印未改 |
| 16.16. Nominal debt as state-contingent real debt | 717 / 756 | 注 20 第二行 | `within the straightjacket of a rational expectations competitive equilibrium` | `straightjacket` 标准拼作 `straitjacket`；像素 1:1 放大确认原书印 `straightjacket` | 照印未改 |
| Ex. 16.11 Another Lucas-Stokey economy | 751 / 790 | c 问首句 | `Please define an Arrow-Debreu style competitive equilibrium equilbrium with distorting taxes` | `equilbrium` 缺字母 i，应为 `equilibrium`；像素 1:1 放大确认原书印 `equilbrium` | 照印未改 |
| Ex. 16.12 Yet another Lucas-Stokey economy | 753 / 792 | c 问首句 | `Please define an Arrow-Debreu style competitive equilibrium equilbrium with distorting taxes` | `equilbrium` 缺字母 i，应为 `equilibrium`；像素 1:1 放大确认原书印 `equilbrium` | 照印未改 |
| Ex. 16.12 Yet another Lucas-Stokey economy | 753 / 792 | 预算约束段末句 | `w_t(s^t) is a pre-tax wage rate rate paid to labor` | `rate rate` 衍一个 `rate`；像素 1:1 放大确认原书两个 `rate` | 照印未改 |
| Ex. 16.11 e、f / Ex. 16.12 e、f | 751/790、752/791、754/793 | e、f 问首句 | `runs a balanced budget budget, i.e., …` | `budget budget` 衍一个 `budget`（共 4 处）；像素 1:1 确认原书重复 | 照印未改 |
| Ex. 16.12 Yet another Lucas-Stokey economy | 754 / 793 | a 问状态列举 | `(0, g_L), (1, g_L), (2, g_L), (2, g_H), t ≥ 3, g_L)` | `t ≥ 3` 一组缺左括号、末多一右括号；像素 1:1 确认原书即此排版 | 照印未改 |
| Note 15（§18.13.1 Explicit interest） | 816 / 855 | 注 15 引文作者 | `Diaz-Giménez, Prescott, Fitgerald, and Alvarez (1992)` | `Fitgerald` 应为 `Fitzgerald`，缺字母 z；像素 1:1 放大确认原书印 `Fitgerald` | 照印未改 |
| Ex. 18.6 Gluing stationary equilibria 题面 | 832 / 871 | 题面段首句 | `a continuum of ex ante identical consumer named i ∈ (0,1)` | `consumer` 缺复数 s，应为 `consumers`；像素 1:1 确认原书印 `consumer` | 照印未改 |
| Ex. 18.6 题面 | 832 / 871 | 题面段 | `we'll usually supress the i.)` | `supress` 应为 `suppress`，缺字母 p；像素 1:1 确认原书印 `supress` | 照印未改 |
| Ex. 18.6 题面 | 832 / 871 | 题面段 | `income at time t is ws_t where where w is a fixed positive number` | `where where` 叠词衍一个 `where`；像素 1:1 确认原书两个 `where` | 照印未改 |
| Ex. 18.6 c | 833 / 872 | c 问 | `negative in your Hugget model` | `Hugget` 缺末字母 t（同题 a、d、f、g 问及人名均作 `Huggett`）；像素 1:1 确认原书印 `Hugget` | 照印未改 |
| Ex. 18.6 c | 833 / 872 | c 问 | `average savings across agents as a funtion of r` | `funtion` 应为 `function`，缺字母 c；像素 1:1 确认原书印 `funtion` | 照印未改 |
| Ex. 18.6 e | 834 / 873 | e 问两处 | `stationary equilbrium`；`this equilbrium` | `equilbrium` 缺字母 i（两处），应为 `equilibrium`；像素 1:1 确认原书印 `equilbrium` | 照印未改 |
| Ex. 18.6 f | 834 / 873 | f 问 | `equliibrium of the Huggett model of part c` | `equliibrium` 字母 i/e 错位，应为 `equilibrium`；像素 1:1 确认原书印 `equliibrium` | 照印未改 |
| Ex. 18.7 Real bills | 835 / 874 | b 问首句 | `that sp is the constant equilibrium price level in the Bewley` | `sp` 两字母疑为噪声/误排（上下文应为价格水平记号 $p$）；像素 1:1 确认原书即印 `sp` | 照印未改 |
| 19.4.3 Subproblem 2 | 845 / 884 | 末段（$\mu_{xt}$ 说明段） | `it indicates that it is costly to firm the followers' expectations about time t ≥ 1 actions` | `firm` 疑为 `confirm` 之误；像素 1:1 确认原书印 `firm` | 照印未改 |
| Ex. 19.3 Duopoly c | 855 / 894 | c 问末句 | `thereby acquire the ability to ac a monopolist?` | `ac` 疑为 `act as` 漏排；像素 1:1 确认原书印 `ac` | 照印未改 |
| 20.3.4 Martingale replaces degeneracy | 868 / 907 | Remark 第二段（quasi-linear 段） | `Since μ(s) = −βVx(x(s), x) converges to zero` | 第二自变量印作 $x$，对照 (20.3.11) $\beta V_x(x(s),s)=-\mu(s)$ 应为 $s$；像素 1:1 确认原书印 $x$ | 照印未改 |
| 20.1 Introduction | 857 / 896 | 第二段 | `the dimension of the state is lower in the Lucas Stokey model than in the AMSS model` | `Lucas Stokey` 缺连字符（章标题与 §20.2 均作 Lucas-Stokey）；像素 1:1 确认原书印无连字符 | 照印未改 |
| 21.2 Basic environment | 875 / 914 | 数值例段（break even 句） | `We have initiated values for a villager that allow the money lender just to break even.` | `initiated` 措辞不通，疑为 `chosen`/`set` 一类；像素 1:1 确认原书印 `initiated` | 照印未改 |
| 21.2 Basic environment | 875 / 914 | 数值例段次句首 | `of consumption outcomes evidently differ substantially across the three environments` | 句首小写 `of`，疑脱一词（应为 `The consumption outcomes` 一类）；像素 1:1 确认原书小写；正文按句首大写处理 | 照印未改 |
| 22.11.1 Perturbation of parameter values | 968 / 1007 | 图 22.11.1 之后段中 | `Figure shows the sets $(\bar c,\hat c)\in[0.5,\bar y]\times[0.5,\bar c]$ that satisfy participation constraint …` | 图号脱落：前一句紧接双面板图 22.11.1，按文意应为 `Figure 22.11.1`（后一句才是 Figure 22.11.2）；像素 1:1 确认原书即印 `Figure shows`，无图号 | 照印未改 |
| 22.11.1 Perturbation of parameter values | 970 / 1009 | 注 12 所在段 | `the lucky agent's consumption would indeed by equalized across states.` | `by` 应为 `be`；像素 1:1 放大确认原书印 `by` | 照印未改 |
| 23.2.6 Computational details | 995 / 1034 | 段首句 | `… solve the Bellman equation numerically.In doing so` | `numerically` 与 `In` 之间漏空格（断行后未补空格）；像素 1:1 确认原书即此排版 | 照印未改 |
| 23.2.9 Extension: intermittent unemployment spells | 997 / 1036 | 段首句 | `employment is an absorbing state and there are not multiple spells of unemployment.` | `are not multiple spells` 文法略别扭，按文意应为 `there are no multiple spells`；像素 1:1 确认原书印 `are not` | 照印未改 |
| 23.3.4 Compensation dynamics while employed | 1003 / 1042 | 式 (23.3.13b) 末行 | 中间行 `C_v(w(y,u),u)=…` 与末行 `C_v(w(y,e),e)=…` 均标 `(23.3.13b)` | 式号重复：末行按序列应为 `(23.3.13c)`；文字层同为重复编号，非扫描噪声 | 照印未改（两行均标 `\tag{23.3.13b}`） |
| 23.3.4 Compensation dynamics while employed | 1003 / 1042 | 式 (23.3.15) 末项 | `C_v(w(y,e),e)).` | 句末多一右括号（印作双右括号）；文字层同为双括号 | 照印未改 |
| 23.3.4 Compensation dynamics while employed | 1004 / 1043 | §23.3.4 中部无编号式（(23.3.15) 之后） | $\frac{1}{u'(c_e(t))}=C_v(v_{u,t+1},u)=\frac{1}{c_u(t+1)}$ | 右项印作 $\frac{1}{c_u(t+1)}$，疑漏 $u'$；对照同页下一行不等式 $\frac{1}{u'(c_e(t))}>C_v(v_u(t+1),u)=\frac{1}{u'(c_u(t+1))}$ 应为 $\frac{1}{u'(c_u(t+1))}$；文字层同为无 $u'$ | 照印未改 |
| Ex. 23.6 Partially observed search effort | 1009 / 1048 | b 问前一段末句 | `…the last-period search intensity of an unemployed worker who was not successful in finding a job period.` | 句末 `period` 赘余（疑脱 `this` 或为衍字）；文字层同有 `period` | 照印未改 |
| Figure 24.4.1 | 1024 / 1063 | 图横轴标签 | `Tax rate` | 续值映射图横轴按文意应为 promised value（续值 $v$）；标签沿用了税收例 Figure 24.3.1 的 `Tax rate`，疑为绘图模板复用未改；像素 1:1 确认原书印 `Tax rate` | 照印未改 |
| 24.7.3 When reversion to Nash is not bad enough | 1033 / 1072 | 首段末句 | `although perhaps its is better than repeating the Nash outcome.` | `its` 应为 `it`（代词误用）；像素 1:1 确认原书印 `its` | 照印未改 |
| 24.7.3 When reversion to Nash is not bad enough | 1033 / 1072 | 次段首句 | `anticipating version to repetition of the one-period Nash outcome?` | `version` 疑为 `reversion` 脱首字母 re（本节标题与他处均作 reversion）；像素 1:1 确认原书印 `version` | 照印未改 |
| 24.7.3 When reversion to Nash is not bad enough | 1033 / 1072 | 次段首句 | `is there a better SPE than can be supported by anticipating version…` | `than` 按文意应为 `that`（定语从句引导词）；像素 1:1 确认原书印 `than` | 照印未改 |
| Ex. 24.3 Finding worst and best SPEs | 1057 / 1096 | l 问 | `find another cut off value $\tilde{\delta}_c$ for $\delta$` | 同题 k 问作 `cutoff value`（连写），l 问分写 `cut off`，两处不一致；文字层 k 问 `cutoﬀ`、l 问 `cut oﬀ` | 照印未改 |
| 25.3.4 An example | 1066 / 1105 | 数值参数句 | `…, $\bar{m}=30$, $\beta=9$ with $h$ is confined to the interval $[.8,1.3]$.` | 折现因子常理为 $0<\beta<1$，此处印作 `β = 9` 无小数点；疑应为 `.9`（像素 1:1 放大确认原书即印 `9`，文字层同为 9） | 照印未改 |
| 25.3.1 Subproblem 1 | 1064 / 1103 | 式 (25.3.4) 末两行 | `(m,h,x)\in E` 与 `θ'∈Ω` 均标 `(25.3.4d)` | 式号重复：末行 `θ'∈Ω` 按序列应为 `(25.3.4e)`；文字层同为重复编号，非扫描噪声 | 照印未改（两行均标 `\tag{25.3.4d}`） |
| 25.6.2 An operator | 1076 / 1115 | §25.6.2 末段 | `As a useful by-products, the algorithm that finds the largest fixed point …` | `by-products` 与冠词 `a` 数不一致，疑应为单数 `by-product`；像素 1:1 确认原书印 `by-products` | 照印未改 |
| Figure 25.6.2 | 1078 / 1117 | 图注 | `… with sustainable plans (the smaller set) for β=.8 The Ramsey plan …` | `.8` 与 `The` 之间缺句号（图注两句直接相连）；像素 1:1 确认原书无句号 | 照印未改 |
| 27.2.7 Equilibrium determination（参数化例） | 1131 / 1170 | 参数化效用函数 | `u(c_t,l_t)=c_t^{1−δ}/(1−δ)+l_t^{1−α}/(1−α)` | 效用函数自变量与第二项均作小写 `l_t`；本章时间约束 (27.2.3) 及他处休闲变量用花体 `ℓ_t`，此处记号不一致，疑应同为 `ℓ_t`；像素 1:1 确认原书印 `l_t` | 照印未改 |
| 29.7.1 A model of employment lotteries with layoff taxes | 1237 / 1276 | 式 (29.7.9) 之后 | `where the last inequality invokes relationship (29.7.8).` | (29.7.9) 末步是等式代入 (29.7.8)，用词应为 `equality`；印作 `inequality`；像素 1:1 确认原书印 `inequality` | 照印未改 |
| Ex. 29.8 Productivity shocks, job creation and destruction（Manuelli） | 1264 / 1303 | 题面匹配函数行 | $M(u_t,x_t)$ | 紧接正文定义 $v_t$ 为 vacancies（$u_t$ 为失业人数），匹配函数第二变量应为 $v_t$；原书印作 $x_t$，而 $x_t$ 在本题已被用作 income（效用和 $\sum\beta^t x_t$）；像素 1:1 确认原书印 $x_t$ | 照印未改 |
| 30.3.2 Hagedorn and Manovskii's high value of leisure | 1286 / 1325 | 首句（接 p1324 段尾） | `it implies a a small fundamental surplus fraction` | `a a` 衍一个冠词；像素 1:1 确认原书两个 `a` | 照印未改 |
| 30.3.3 Hall and Milgrom's alternating-offer bargaining | 1288 / 1327 | 首段第 5 句 | `Hall and Milgrom' raised the value of leisure to $z = 0.71$` | 所有格撇号后缺 `s`（应为 `Milgrom's`）；同段标题与首句均作 `Milgrom's`，仅此一处印作 `Milgrom'`；像素 1:1 确认原书缺 `s` | 照印未改 |
| 30.3.4 Matching and bargaining protocols in a DSGE model | 1290 / 1329 | 末句 | `Thus, the dashed line in Figure 30.3.6 show how unemployment becomes much less responsive …` | 主谓不一致：主语 `line` 单数，谓语印作 `show`（应为 `shows`）；像素 1:1 确认原书印 `show` | 照印未改 |
| 30.4.5 The optimal policy | 1301 / 1340 | 式 (30.4.31) 之后段 | `… market tightness θ is indeed the same whenever the reservation productivites are the same.` | `productivites` 漏字母 y，应为 `productivities`；像素 1:1 确认原书印 `productivites` | 照印未改 |
| 30.4.2 Reservation productivity is increasing in age | 1295 / 1334 | 式 (30.4.13) 分部积分第二行 | `[1 - R_{i+1}]G(1) - [R_{i+1} - R_{i+1}]G(R_{i+1}) - ∫ G(ε')dε'` | 分部积分下限项数学上应为 $R_{i+1}G(R_{i+1})$，原书印作 `[R_{i+1} - R_{i+1}]G(R_{i+1})`（括号内两项相减为 0）；像素 1:1 确认原书即此排版 | 照印未改 |
| 30.6 Concluding remarks | 1312 / 1351 | 首段（skill-biased 凸关系句） | `… so moving workers to a lower range of productivities causes a larger increase in unemployment than a decrease that would caused by moving workers to higher productivities.` | `would caused` 语法疑脱 `be`，应为 `would be caused`；像素 1:1 确认原书印 `would caused` | 照印未改 |
| 31.2.1 Choosing career length | 1320 / 1359 | 末段 | `… a corresponding employment lottery model yields the same (expected) lifetime utility to an agent and support the same set of aggregate allocations …` | 主谓不一致：主语 `model` 单数，并列第二谓语印作 `support`（应为 `supports`）；像素 1:1 确认原书印 `support` | 照印未改 |
| 31.3.1 Taxation | 1324 / 1363 | 末段 | `The reader can verify that a model with employment lotteries yield the same equilibrium consumption …` | 主谓不一致：主语 `a model` 单数，谓语印作 `yield`（应为 `yields`）；像素 1:1 确认原书印 `yield` | 照印未改 |
| 31.5.3 Prescott taxation | 1375 / 1336 | 第二段 | `… while adjustment along the extensive margin are made at a constant disutility of work …` | 主谓不一致：主语 `adjustment` 单数，谓语印作 `are`（应为 `is`）；像素 1:1 确认原书印 `are` | 照印未改 |
| 31.7.1 Interpretation of wealth and substitution effects | 1346 / 1385 | 次段（reduction 句） | `… lead to a reduction in life-time labor supply when time $\hat t$ assets are negative?` | 同段上句作 `lifetime labor supply`，此句印作 `life-time` 带连字符，两处拼写不一致；像素 1:1 确认原书印 `life-time` | 照印未改 |
| 31.8.2 Complete markets | 1349 / 1388 | 末段 | `The ex ante probability that a single member draws from a particular interval of productivities equals the post fraction of the family's members drawing from that interval.` | 与 `ex ante` 对偶的应为 `ex post`；此处只印 `post`，疑脱 `ex `；像素 1:1 确认原书印 `post` | 照印未改 |
| A.1 Metric spaces and operators | 1374 / 1414 | 两段（$t^n$ 两个 Cauchy 序列例子） | `{C[0,T], d_2(x,y)}`；`{C[0,T], d_\infty(x,y)}` | 两例定义域为 [0,1]（同段后句作 $(C[0,1], d_\infty)$），两处空间误印 `C[0,T]`，应为 `C[0,1]`；像素 1:1 确认原书印 `C[0,T]` | 照印未改 |
| B.1 Linear projections | 1385 / 1424 | 协方差矩阵第二式 | `E'_{yy}=\Sigma_{yy}` | 撇号排在 $E$ 右上而非 $yy$ 右上，按上一式 `Exx'=\Sigma_{xx}` 与下一式 `Eyx'=\Sigma_{yx}` 的同构，应为 `E yy'=\Sigma_{yy}`；像素 1:1 确认原书印 `E'_{yy}` | 照印未改 |
| B.1.3 Orthogonality principle | 1386 / 1425 | Proof 引用句 | `Follows from Theorem 21.3.` | 本附录内引用编号作 `21.3`（附录 B 节号体系为 B.1.x），疑编号误排；像素 1:1 确认原书印 `Theorem 21.3` | 照印未改 |
| References（Marcet, Sargent & Seppälä 2002 条） | 1392 / 1431 | 作者行 | `Aiyagari, Marcet, Albert, Thomas J. Sargent, and Juha Seppälä. 2002.` | 作者首词印作 `Aiyagari,`，与同页上一条（Aiyagari 条目）混排；该文实际作者为 Marcet, Albert, Sargent, Seppälä，首词疑应为 `Marcet,`；像素 1:1 确认原书首词印作 `Aiyagari,` | 照印未改 |
| References（Backus, Kehoe & Kydland 1992 条） | 1393 / 1432 | 作者行与页码 | `… and , Finn E. Kydland. 1992. … pp. 745-75.` | 作者列连词后多一个逗号（`and , Finn`）；页码 `745-75` 起止不全，疑应为 `745–765`；像素 1:1 确认原书印此排版 | 照印未改 |
| References（Chen & Scott 1993 条） | 1398 / 1437 | 页码 | `Journal of Fixed Income, pp. 95–09.` | 页码 `95–09` 疑起始/结束不全，应为 `95–109`；像素 1:1 确认原书印 `95–09` | 照印未改 |
| References（Christiano, Eichenbaum & Evans 2003 条） | 1398 / 1437 | 期刊名 | `Journal of Monetary Economy, forthcoming.` | 期刊名印作 `Journal of Monetary Economy`，按通行刊名疑应为 `Journal of Monetary Economics`；像素 1:1 确认原书印 `Economy` | 照印未改 |
| References（Fudenberg, Holmström & Milgrom 1990 条） | 1402 / 1441 | 条目末页码 | `Journal of Economic Theory, Vol. 51(1).` | 条目止于卷号、缺起止页码；同页他条均带 `pp.`；像素 1:1 确认原书未排页码 | 照印未改 |
| References（Fudenberg & Levine 1998 条） | 1402 / 1441 | 出版地 | `MIT Press, Cambridge, MA..` | 出版地末双句点（`MA..`），应为单句点；像素 1:1 确认原书印双点 | 照印未改 |
| References（Kletzer & Wright 2000 条） | 1408 / 1447 | 条目末页码 | `American Economic Review, Vol. 90(3), pp. 621–39.` | 页码 `621–39` 终点不全，疑应为 `621–639`；像素 1:1 确认原书印 `621–39` | 照印未改 |
| References（Kocherlakota 2004 条） | 1408 / 1447 | 期刊名与年款之间 | `Review of Economic Dynamics., forthcoming.` | 期刊名后误排双句点（`Dynamics.,`），应为单句点；像素 1:1 确认原书印双点 | 照印未改 |
| References（Koopmans 1965 条） | 1409 / 1448 | 书名与出版地之间 | `The Econometric Approach to Development Planning.Chicago: Rand McNally.` | `Planning.` 与 `Chicago` 之间缺空格；像素 1:1 确认原书排版 | 照印未改 |
| References（Krusell, Mukoyama, Rogerson & Şahin 2008 条） | 1409 / 1448 | 作者行 | `Krusell, Per, Toshihiko Mukoyama, Richard Rogerson, Ayşgül Şahin. 2008.` | 末位作者连词缺失（前三位用逗号并列，末位前未加 `and`）；像素 1:1 确认原书排版 | 照印未改 |
| References（Davig, Leeper & Walker 2010 条） | 1409 / 1448 | 条目标题 | `““Unfunded liabilities” and uncertain fiscal financing.”` | 标题起始处叠用双弯引号（`““Unfunded`），疑引号多排；像素 1:1 确认原书排版 | 照印未改 |
| References（Miller & Salmon 1985 条） | 1414 / 1453 | 条目末页码 | `Economic Journal, Vol. 95, pp. 124-37.` | 页码 `124-37` 终点不全，疑应为 `124–137`；像素 1:1 确认原书印 `124-37` | 照印未改 |
| References（Mendoza & Tesar 1998 条） | 1413 / 1452 | 作者行与末页码 | `Mendoza, Enrique G, and Linda L. Tesar. 1998. … pp. 226-45.` | 作者名 `Enrique G` 后缺句点；页码 `226-45` 终点不全，疑应为 `226–245`；像素 1:1 确认原书排版 | 照印未改 |
| References（Pearlman, Currie & Levine 1986 条） | 1415 / 1454 | 条目末页码 | `Economic Modeling, Vol. 3, pp. 90-1-5.` | 页码 `90-1-5` 分段异常，疑误；像素 1:1 确认原书印 `90-1-5` | 照印未改 |
| References（Prescott 1977 条） | 1416 / 1455 | 出处行 | `1977, Journal-of-Monetary-Economics. Supplementary Series.Vol. 7, pp. 13–38.` | 期刊名被连字符分写为 `Journal-of-Monetary-Economics`；`Series.Vol.` 间缺空格；像素 1:1 确认原书排版 | 照印未改 |
| References（Santos 1991 条） | 1419 / 1458 | 条目末页码 | `Econometrica, Vol. 59(5), pp. 1365-82.` | 页码 `1365-82` 终点不全，疑应为 `1365–1382`；像素 1:1 确认原书印 `1365-82` | 照印未改 |
| References（Sargent 1987a 条） | 1419 / 1458 | 作者行与书名行 | `Sargent, Thomas J,. 1987a. Macroeconomic Theory,. 2nd ed. …` | 作者行印作 `J,.`、书名行印作 `Theory,.`，句点与逗号位置误植；像素 1:1 确认原书排版 | 照印未改 |
| References（Taylor 1977 条） | 1422 / 1461 | 条目末页码 | `Econometrica, Vol. 45, pp. 1377–1185.` | 页码终点 `1185` 小于起点 `1377`，疑终点误排；像素 1:1 确认原书印 `1377–1185` | 照印未改 |
| References（Townsend 1994 条） | 1422 / 1461 | 条目末出处 | `Econometrica, Vol. 62.539–592.` | 卷号与页码之间印作句点 `62.539`，且缺 `pp.`；像素 1:1 确认原书排版 | 照印未改 |
| References（Wang 2003 条） | 1423 / 1462 | 条目标题 | `… The permanent-income hypothesis in general equilbrium` | `equilbrium` 漏字母 `i`，应为 `equilibrium`；标题后亦缺句点；像素 1:1 确认原书印 `equilbrium` | 照印未改 |
| References（Werning 2007 条） | 1423 / 1462 | 条目末页码 | `Quarterly Journal of Economics, Vol. 122(3), pp. 925–67.` | 页码 `925–67` 终点不全，疑应为 `925–967`；像素 1:1 确认原书印 `925–67` | 照印未改 |
| References（Tobin 1963 条） | 1422 / 1461 | 文集书名 | `Fiscal and Debt Management Policies.. Englewood Cliffs, N.J.: …` | 书名末双句点（`Policies..`），应为单句点；像素 1:1 确认原书印双点 | 照印未改 |
| References（Zhao 2001 条） | 1424 / 1463 | 作者机构名 | `University of Illinois, Champagne-Urbana, Department of Economics.` | 城市名 `Champaign-Urbana` 拼作 `Champagne-Urbana`（漏 `i`）；像素 1:1 确认原书印 `Champagne` | 照印未改 |
