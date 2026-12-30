# MWG — Microeconomic Theory 扫描稿

Mas-Colell, Whinston & Green, *Microeconomic Theory*（Oxford University Press）的逐页精读稿。

**文档分工**（接手先读这四份，职责不重叠）：

- **本文件 `README.md`**：交付说明 + **进度看板**（全书总览表、各章小节进度表、下一批指针）
- **[`agent.md`](agent.md)**：**施工图**：原件测绘、批次页区间表、口径对照、每批流程、风险清单、缺页台账、当前批指针
- **[`errata.md`](errata.md)**：**照印疑误台账**（处置一律「照印保留」）
- **成品规范不在本目录另存**：公式、脚注、插图、段落、体例、front matter、命名等写法统一在 [`agent.md`](agent.md) §4（原 `CONVENTIONS.md` 已并入并删除）

## 原件摘要

- 源 PDF：`textbooks\微观经济学\高级微观经济学\英文教材\` 下的 `(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Microeconomic_Theory.pdf`（完整路径与幅面/DPI 见 `agent.md` §1）。
- 全书 **1004 页**；书页 = PDF 页 − **20**；前置部分用罗马页码（xiii–xvii）。
- 正文范围 **PDF 15–990**；PDF 1–14（书名/版权/题献/目录）与 991–1004（Index）按约定不转录。
- 渲染基准 300dpi 整页 PNG（单页约 3330×4540 px）。

## 目录结构

```
markdown/
  0000-preface.md         # Preface（PDF 15–19，书页 xiii–xvii；已完成：5 页全文、脚注 1–3、符号约定表整框截图＋LaTeX 底稿）
  0100-part1-opening.md   # PART ONE 扉页导言（PDF 23–24，书页 3–4）
  0101-chapter01.md       # 第 1 章 Preference and Choice（PDF 25–36，书页 5–16）
  0102-chapter02.md       # 第 2 章 Consumer Choice（PDF 37–59，书页 17–39）
  0103-chapter03.md       # 第 3 章 Classical Demand Theory（PDF 60–124，书页 40–104）
  0104-chapter04.md       # 第 4 章 Aggregate Demand（PDF 125–146，书页 105–126）
  0105-chapter05.md       # 第 5 章 Production（PDF 147–186，书页 127–166）
  0106-chapter06.md       # 第 6 章 Choice Under Uncertainty（PDF 187–235，书页 167–215）
  0200-part2-opening.md   # PART TWO 扉页导言（PDF 237–238，书页 217–218）
  0207-chapter07.md       # 第 7 章 Basic Elements of Noncooperative Games（PDF 239–254，书页 219–234）
  0208-chapter08.md       # 第 8 章 Simultaneous-Move Games（PDF 255–286，书页 235–266）
  0209-chapter09.md       # 第 9 章 Dynamic Games（PDF 287–326，书页 267–306）
  0300-part3-opening.md   # PART THREE 扉页导言（PDF 327–329，书页 307–309）
  0310-chapter10.md       # 第 10 章 Competitive Markets（PDF 331–369，书页 311–349）
  0311-chapter11.md       # 第 11 章 Externalities and Public Goods（PDF 370–402，书页 350–382）
  0312-chapter12.md       # 第 12 章 Market Power（PDF 403–455，书页 383–435；已完成）
  0313-chapter13.md       # 第 13 章 Adverse Selection, Signaling, and Screening（PDF 456–496，书页 436–476；已完成）
  0314-chapter14.md       # 第 14 章 The Principal-Agent Problem（PDF 497–530，书页 477–510；已完成，含 14.A–14.D、Appendix A/B、References、Exercises）
  0400-part4-opening.md   # PART FOUR 扉页导言（PDF 531–534，书页 511–514；p534 为空白页）
  0415-chapter15.md       # 第 15 章 General Equilibrium Theory: Some Examples（PDF 535–564，书页 515–544；已完成 15.A–15.E + References + Exercises）
  0416-chapter16.md       # 第 16 章 Equilibrium and Its Basic Welfare Properties（PDF 565–597，书页 545–577；全章已完成）
  0417-chapter17.md       # 第 17 章 The Positive Theory of Equilibrium（PDF 598–671，书页 578–651；全章已完成：17.A–17.I、附录 A–B、References、Exercises，26 图）
 0418-chapter18.md       # 第 18 章 Some Foundations for Competitive Equilibria（PDF 672–706，书页 652–686；已完成：18.A–18.E、附录 A、REFERENCES、EXERCISES，共 20 题、21 图、脚注 1–33）
 0419-chapter19.md       # 第 19 章 General Equilibrium Under Uncertainty（PDF 707–751，书页 687–731；已完成：19.A–19.H、REFERENCES、EXERCISES，共 31 题、8 图、脚注 1–49）
 0420-chapter20.md       # 第 20 章 Equilibrium and Time（PDF 752–806，书页 732–786；已完成：20.A–20.I、REFERENCES、EXERCISES，共 42 题、21 图、脚注 1–44）
 0500-part5-opening.md   # PART FIVE 扉页导言（PDF 807–808，书页 787–788）
 0521-chapter21.md       # 第 21 章 Social Choice Theory（PDF 809–836，书页 789–816；已完成：21.A–21.E、REFERENCES、EXERCISES，共 24 题、8 图、脚注 1–15）
 0522-chapter22.md       # 第 22 章 Elements of Welfare Economics and Axiomatic Bargaining（PDF 837–876，书页 817–856；已完成：22.A–22.F、REFERENCES、EXERCISES，共 38 题、27 图、脚注 1–32）
 0523-chapter23.md       # 第 23 章 Incentives and Mechanism Design（PDF 877–945，书页 857–925；已完成：23.A–23.F、Appendix A/B、REFERENCES、EXERCISES，共 43 题、8 图＋2 张偏好序表截图、脚注 1–62）
  0600-math-appendix.md   # MATHEMATICAL APPENDIX（PDF 946–990，书页 926–970；已完成：扉页与导言、M.A–M.N + REFERENCES，PDF 946–990）
images/
  preface/              # 前言符号约定表（1 张整框截图，无编号无表题）
  chapter2/             # 第 2 章正文插图（19 个 PNG，与原书 19 个图号一一对应）
  chapter3/             # 第 3 章正文插图
  chapter4/             # 第 4 章正文插图（5 张）
  chapter5/             # 第 5 章正文插图（28 张）＋1 张习题 5.C.8 数据表整框截图
  chapter6/             # 第 6 章正文插图（19 张）＋1 张 Example 6.B.2 Allais 奖项表整框截图
  chapter7/             # 第 7 章正文插图（9 张，含习题 Figure 7.Ex.1）
  chapter8/             # 第 8 章正文插图（12 张）＋5 张习题支付矩阵表整框截图（8.C.4 / 8.D.6 / 8.D.9 / 8.F.2 B1/B2）
  chapter9/             # 第 9 章正文插图（21 张，含习题 Figure 9.Ex.1–9.Ex.2）＋2 张习题支付矩阵表（9.B.9 / 9.B.10）
  chapter10/            # 第 10 章正文插图（18 张）
  chapter11/            # 第 11 章正文插图（11 张）
  chapter12/            # 第 12 章正文插图（已完成，25 张：12.B.1–12.B.2、12.C.1–12.C.8、12.E.1–12.E.3、12.G.1–12.G.2、12.AA.1–12.AA.2、12.BB.1–12.BB.8）
  chapter13/            # 第 13 章正文插图（已完成，26 张：13.B.1–13.B.4、13.C.1–13.C.12、13.D.1–13.D.8、13.AA.1–13.AA.2）
  chapter14/            # 第 14 章正文插图（已完成 10 张：14.B.1、14.C.1–14.C.8、14.AA.1）
  chapter15/            # 第 15 章正文插图（已完成 24 张：15.B.1–15.B.14、15.C.1–15.C.3、15.D.1–15.D.7）
  chapter16/            # 第 16 章正文插图（已录 15 张：16.C.1、16.D.1–16.D.6、16.E.1–16.E.4、16.F.1、16.G.1–16.G.2、16.AA.1，共 15 张）
  chapter17/            # 第 17 章正文插图（已录 26 张：17.C.1–17.C.2、17.D.1–17.D.6、17.E.1–17.E.5、17.F.1–17.F.3、17.G.1、17.H.1–17.H.3、17.I.1–17.I.2、17.AA.1–17.AA.2、17.BB.1–17.BB.2）
  chapter18/            # 第 18 章正文插图（已录 21 张：18.B.1–18.B.3、18.C.1–18.C.4、18.D.1–18.D.6、18.AA.1–18.AA.8）
  chapter19/            # 第 19 章正文插图（已录 8 张：19.B.1–19.B.2、19.C.1–19.C.2、19.D.1、19.E.1–19.E.2、19.G.1）
  chapter20/            # 第 20 章正文插图（已录 21 张：20.C.1–20.C.2、20.D.1、20.E.1–20.E.3、20.F.1–20.F.7、20.G.1、20.H.1–20.H.6、20.I.1）
  chapter21/            # 第 21 章正文插图（已录 8 张：21.D.1–21.D.8）
  chapter22/            # 第 22 章正文插图（已录 27 张：22.B.1–22.B.9、22.C.1–22.C.7、22.D.1–22.D.2、22.E.1–22.E.9，其中 22.B.1/B.2、B.3/B.4、B.8/B.9、22.C.1/C.2、C.4/C.5、22.E.3/E.4、E.7/E.8 原书左右并排分裁；22.C.3 为原书单幅三面板 (a)(b)(c)，整幅保留；22.F 无编号插图）
  chapter23/            # 第 23 章正文插图（8 张：23.B.1 Edgeworth box 与 Walrasian 均衡；23.C.1 弱偏好反转矩阵表；23.C.2 单交叉性质下的偏好反转；23.C.3 单调性与分配不变；23.F.1/F.2/F.3 最优机制三图；23.BB.1 偏好与结果图）＋2 张偏好序表整框截图（Example 23.B.1 三列、习题 23.C.8 四列，无框线）
   math-appendix/        # 数学附录插图（已录 31 张：M.B.1 齐次函数水平集；M.C.1 凹/严格凹双面板；M.C.2 严格凸；M.C.3 切线在图像上方；M.C.4 拟凹水平集双面板；M.C.5 梯度与 (x′−x) 成锐角；M.E.1 局部可解方程双面板(a)(b)；M.E.2 (M.E.2) 被违反的切点；M.F.1 连续/间断函数双面板；M.F.2 相对 X 的开集与闭集双面板；M.F.3 最大化子存在性的连续性与紧性双面板；M.G.1 凸/非凸集合双面板(a)(b)；M.G.2 非凸集与其凸包；M.G.3 凸集的极点；M.G.4 超平面与半空间；M.G.5 分离超平面定理；M.G.6 支撑超平面定理；M.H.1 闭图与上半连续双面板(a)(b)；M.H.2 上下半连续双面板(a)(b)；M.H.3 连续对应；M.I.1 不动点定理双面板(a)(b)；M.I.2 不动点定理双面板(a)(b)；M.I.3 Tarski 不动点（p974 左图）；M.J.1 局部极大/极小（p974 右图）；M.K.1 约束品级条件的必要性；M.K.2 Kuhn–Tucker 条件的必要性；M.K.3 拟凸约束下的全局极大（p982 左图）；M.K.4 (M.K.9) 的必要性（p982 右图）；M.L.1 包络定理（p985 顶部整幅，含 v(·) 上包络与四条 f(x;·) 曲线）；M.M.1 线性规划（原书 p987 左图，primal 可行域与最优解 x̄=(1,2)）；M.M.2 对偶规划（原书 p987 右侧双面板，λ 平面可行域与 λ̄=(2/5,1/5)）；M.N 无编号插图）
```

第 1 章正文无插图，故无 `images/chapter1/`。

**状态一句话**：全书正文、篇扉页、前言与数学附录均已完成，未扫描正文为零；只有前置页（PDF 1–14）与 Index（PDF 991–1004）按约定不转录。逐单元状态见下文的单元清单。

命名规则：文件名前缀四位 `PPCC`，`PP` 是篇号（`01`=Part I、`02`=Part II、…），`CC` 是全书章号（篇扉页固定用 `00`）。  
因此文件夹视图从上到下即阅读顺序，且前缀末两位始终等于正文章号：`0101`–`0106`（Part I）、`0207`–`0209`（Part II）、`0310` 起（Part III）。  
`images/chapterN/` 目录名与正文章号一致，与 md 文件名前缀无关，正文里的 `../images/chapter6/…` 引用不受影响。  

## 全书扫描进度总览

全书 = 1 篇前言 + 5 篇扉页 + 23 章 + 数学附录，**均已完成**，无未扫描正文；仅 Index 不转录。书页 = PDF 页 − 20。

| 条目 | PDF 页 | 部分 | 状态 |
| --- | --- | --- | --- |
| Preface（书页 xiii–xvii） | 15–19 | 前置 | 已完成（`0000-preface.md`：全文、脚注 1–3、符号约定表整框截图＋LaTeX 底稿） |
| Contents（目录） | 9–14 | 前置 | 不转录（原书目录） |
| 书名 / 版权 / 题献 / 空白页 | 1–8、20–22 | 前置 | 不转录（无正文） |

- **部分**：PART ONE 扉页
- **PDF 页**：23–24
- **状态**：已完成（`0100-part1-opening.md`）

| 条目 | PDF 页 | 部分 | 状态 |
| --- | --- | --- | --- |
| 1 Preference and Choice | 25–36 | Part I | 已完成 |
| 2 Consumer Choice | 37–59 | Part I | 已完成 |
| 3 Classical Demand Theory | 60–124 | Part I | 已完成 |
| 4 Aggregate Demand | 125–146 | Part I | 已完成 |
| 5 Production | 147–186 | Part I | 已完成 |
| 6 Choice Under Uncertainty | 187–235 | Part I | 已完成 |

- **部分**：PART TWO 扉页
- **PDF 页**：237–238
- **状态**：已完成（`0200-part2-opening.md`）

| 条目 | PDF 页 | 部分 | 状态 |
| --- | --- | --- | --- |
| 7 Basic Elements of Noncooperative Games | 239–254 | Part II | 已完成 |
| 8 Simultaneous-Move Games | 255–286 | Part II | 已完成 |
| 9 Dynamic Games | 287–326 | Part II | 已完成 |

- **部分**：PART THREE 扉页
- **PDF 页**：327–329
- **状态**：已完成（`0300-part3-opening.md`）

| 条目 | PDF 页 | 部分 | 状态 |
| --- | --- | --- | --- |
| 10 Competitive Markets | 331–369 | Part III | 已完成 |
| 11 Externalities and Public Goods | 370–402 | Part III | 已完成 |
| 12 Market Power | 403–455 | Part III | 已完成 |
| 13 Adverse Selection, Signaling, and Screening | 456–496 | Part III | 已完成 |
| 14 The Principal-Agent Problem | 497–530 | Part III | 已完成 |

- **部分**：PART FOUR 扉页
- **PDF 页**：531–534
- **状态**：已完成（`0400-part4-opening.md`；p534 空白页）

| 条目 | PDF 页 | 部分 | 状态 |
| --- | --- | --- | --- |
| 15 General Equilibrium Theory: Some Examples | 535–564 | Part IV | 已完成 |
| 16 Equilibrium and Its Basic Welfare Properties | 565–597 | Part IV | 已完成 |
| 17 The Positive Theory of Equilibrium | 598–671 | Part IV | 已完成 |
| 18 Some Foundations for Competitive Equilibria | 672–706 | Part IV | 已完成 |
| 19 General Equilibrium Under Uncertainty | 707–751 | Part IV | 已完成 |
| 20 Equilibrium and Time | 752–806 | Part IV | 已完成 |

- **部分**：PART FIVE 扉页
- **PDF 页**：807–808
- **状态**：已完成（`0500-part5-opening.md`）

| 条目 | PDF 页 | 部分 | 状态 |
| --- | --- | --- | --- |
| 21 Social Choice Theory | 809–836 | Part V | 已完成 |
| 22 Elements of Welfare Economics and Axiomatic Bargaining | 837–876 | Part V | 已完成 |
| 23 Incentives and Mechanism Design | 877–945 | Part V | 已完成 |
| MATHEMATICAL APPENDIX**（M.A–M.N） | **946–990** | — | **已完成**（`0600-math-appendix.md`） |
| Index | 991–1004 | — | 不转录（原书索引） |

**未扫描部分：无正文。** 未转录的只有 PDF 1–14（前置页与目录）与 991–1004（Index）；**下一批指针：全书批次已全部完成，无待读页**（详见 `agent.md` 批次表与「当前批」指针）。

## 各章小节进度

下面按章逐节列细账：每节起止页、该节已录的图/脚注/公式/题量。章级结论见上文的总览，两者不符时以细账为准并回查 `agent.md` §2 的批次记录。

### 第 1 章　Preference and Choice（小节进度）

第 1 章只有 12 页、四节之间没有独立小节标题页，节级页码未逐节登记（整章范围见 `agent.md` §2 批次 0101）。

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 1.A Introduction | 25–36（整章） | 5–16 | 已完成 |
| 1.B Preference Relations | 同上 | — | 已完成 |
| 1.C Choice Rules | 同上 | — | 已完成 |
| 1.D The Relationship between Preference Relations and Choice Rules | 同上 | — | 已完成 |
| References | 35 | 15 | 已完成（书目照印） |
| Exercises（1.B.1–1.D.3 等，含 1.C.28 证明题） | 35–36 | 15–16 | 已完成 |

第 1 章正文无编号插图，故无 `images/chapter1/`。

### 第 2 章　Consumer Choice（小节进度）

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 2.A Introduction | 37 | 17 | 已完成 |
| 2.B Commodities | 37–38 | 17–18 | 已完成 |
| 2.C The Consumption Set | 38–40 | 18–20 | 已完成（图 2.C.1–2.C.6；Note 1–6） |
| 2.D Competitive Budgets | 40–43 | 20–23 | 已完成（图 2.D.1–2.D.4） |
| 2.E Demand Functions and Comparative Statics | 43–48 | 23–28 | 已完成（图 2.E.1–2.E.4） |
| 2.F The Weak Axiom of Revealed Preference and the Law of Demand | 48–56 | 28–36 | 已完成（图 2.F.1 五面板整张；Note 7–11） |
| References | 56 | 36 | 已完成（书目照印） |
| Exercises（2.D.1–2.F.17，共 29 题；含 2.F.3 两期数量—价格表，已整框截图＋LaTeX 底稿 `tab:2f3-quantity-price`） | 56–59 | 36–39 | 已完成 |

`images/chapter2/` 共 20 个 PNG：19 张插图与原书 19 个图号一一对应（2.C.1–2.C.6、2.D.1–2.D.4、2.E.1–2.E.4、2.F.1–2.F.5），外加 1 张习题 2.F.3 数量—价格表整框截图；2.C.3 与 2.C.4 在原书同页并排，已按图号分裁为两张，各带图注。

### 第 3 章　Classical Demand Theory（小节进度）

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 3.A Introduction | 60–61 | 40–41 | 已完成 |
| 3.B Preferences: Basic Properties | 61–66 | 41–46 | 已完成（图 3.B.1–3.B.6） |
| 3.C Preference and Utility | 66–70 | 46–50 | 已完成（图 3.C.1–3.C.3） |
| 3.D Utility Maximization Problem | 70–77 | 50–57 | 已完成（图 3.D.1–3.D.5） |
| 3.E Expenditure Minimization Problem | 77–83 | 57–63 | 已完成（图 3.E.1–3.E.4） |
| 3.F Duality: A Mathematical Introduction | 83–87 | 63–67 | 已完成（图 3.F.1–3.F.5） |
| 3.G Demand, Indirect Utility, and Expenditure Functions | 87–95 | 67–75 | 已完成（图 3.G.1–3.G.3） |
| 3.H Integrability | 95–100 | 75–80 | 已完成（图 3.H.1–3.H.3） |
| 3.I Welfare Evaluation of Economic Changes | 100–111 | 80–91 | 已完成（图 3.I.1–3.I.9） |
| 3.J The Strong Axiom of Revealed Preference | 111–112 | 91–92 | 已完成（无插图；Note 30–31） |
| Appendix A Continuity and Differentiability Properties of Walrasian Demand | 112–116 | 92–96 | 已完成（图 3.AA.1–3.AA.3；Note 32–33） |
| References | 115–116 | 95–96 | 已完成（20 条文献） |
| Exercises（3.B.1–3.AA.2，共 69 题） | 116–124 | 96–104 | 已完成 |

### 第 4 章　Aggregate Demand（小节进度）

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 4.A Introduction | 125–126 | 105–106 | 已完成（无插图；Note 1） |
| 4.B Aggregate Demand and Aggregate Wealth | 126–129 | 106–109 | 已完成（图 4.B.1；Note 2–4） |
| 4.C Aggregate Demand and the Weak Axiom of Revealed Preference | 129–136 | 109–116 | 已完成（图 4.C.1–4.C.2；Note 5–13；式 4.C.1–4.C.8） |
| 4.D Aggregate Demand and the Existence of a Representative Consumer | 136–142 | 116–122 | 已完成（图 4.D.1；Note 14–20；式 4.D.1–4.D.2） |
| Appendix A Regularizing Effects of Aggregation | 142–143 | 122–123 | 已完成（图 4.AA.1） |
| Exercises | 143–146 | 123–126 | 已完成（4.B.1–4.B.2、4.C.1–4.C.13、4.D.1–4.D.11，共 26 题） |

### 第 5 章　Production（小节进度）

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 5.A Introduction | 147–148 | 127–128 | 已完成（无插图；笔记式导言） |
| 5.B Production Sets | 148–155 | 128–135 | 已完成（3 例 3 练 2 命题；9 张插图；脚注 1–3） |
| 5.C Profit Maximization and Cost Minimization | 155–163 | 135–143 | 已完成（2 例 2 练 2 命题；2 张插图；脚注 4–9） |
| 5.D The Geometry of Cost and Supply in the Single-Output Case | 163–167 | 143–147 | 已完成（2 练（5.D.1–5.D.2）；7 张插图；脚注 10） |
| 5.E Aggregation | 167–169 | 147–149 | 已完成（Prop 5.E.1 + Proof；2 张插图；脚注 11–12） |
| 5.F Efficient Production | 169–172 | 149–152 | 已完成（Def 5.F.1；Prop 5.F.1–5.F.2 + Proof；Exercise 5.F.1；4 张插图；脚注 13） |
| 5.G Remarks on the Objectives of the Firm | 172–174 | 152–154 | 已完成（3 条假设评论 (i)–(iii)；Exercise 5.G.1 引用；脚注 14） |
| Appendix A The Linear Activity Model | 174–180 | 154–160 | 已完成（定义 5.AA.x 系列；Prop 5.AA.1–5.AA.2 + Proof；Example 5.AA.1；4 张插图） |
| References | 180 | 160 | 已完成（7 条文献） |
| Exercises | 180–186 | 160–166 | 已完成（5.B.1–5.AA.5 共 36 题；5.C.8 数据表已整框截图＋LaTeX 底稿 `tab:5c8-monthly-observations`） |

### 第 6 章　Choice Under Uncertainty（小节进度）

#### 6.A Introduction

- **PDF 页**：187–188
- **书页**：167–168
- **状态**：已完成（笔记式导言，8 段；无插图无脚注）

#### 6.B Expected Utility Theory

- **PDF 页**：188–203
- **书页**：168–183
- **状态**：已完成（Def 6.B.1–6.B.5；Prop 6.B.1–6.B.3 + Proof（Step 1–5）；Example 6.B.1–6.B.4；8 张插图；脚注 1–10；式 (6.B.1)–(6.B.4)）

#### 6.C Money Lotteries and Risk Aversion

- **PDF 页**：203–214
- **书页**：183–194
- **状态**：已完成（CDF/密度与式 (6.C.1)；Def 6.C.1–6.C.5；Prop 6.C.1–6.C.4 + Proof；Example 6.C.1–6.C.4；Exercise 6.C.8；4 张插图；脚注 11–19；式 (6.C.1)–(6.C.7)）

#### 6.D Comparison of Payoff Distributions in Terms of Return and Risk

- **PDF 页**：214–219
- **书页**：194–199
- **状态**：已完成（Def 6.D.1–6.D.2；Prop 6.D.1 + Proof、Prop 6.D.2；Example 6.D.1–6.D.3；5 张插图；脚注 20–21；式 (6.D.1)(6.D.2)）

#### 6.E State-dependent Utility

- **PDF 页**：219–224
- **书页**：199–204
- **状态**：已完成（Def 6.E.1–6.E.4；Prop 6.E.1 + Proof、Prop 6.E.2 + Idea of Proof；Example 6.E.1；2 张插图；脚注 22–25）

#### 6.F Subjective Probability Theory

- **PDF 页**：225–227
- **书页**：205–207
- **状态**：已完成（Def 6.F.1；Prop 6.F.1 + Proof；Example 6.F.1；脚注 26–27；无插图）

#### References

- **PDF 页**：227–228
- **书页**：207–208
- **状态**：已完成（18 条书目）

#### Exercises

- **PDF 页**：228–235
- **书页**：208–215
- **状态**：已完成（36 题：6.B.1–6.B.7、6.C.1–6.C.20、6.D.1–6.D.4、6.E.1–6.E.3、6.F.1–6.F.2）

### 第 7 章　Basic Elements of Noncooperative Games（小节进度）

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 7.A Introduction | 239 | 219 | 已完成（笔记式导言 5 段；无插图无脚注） |
| 7.B What Is a Game? | 239–241 | 219–221 | 已完成（游戏四要素 (i)–(iv)；Example 7.B.1–7.B.3；1 张插图） |
| 7.C The Extensive Form Representation of a Game | 241–248 | 221–228 | 已完成（Example 7.C.1–7.C.5；Def 7.C.1；形式化 (i)–(vii) + \Gamma_E 公式；5 张插图；脚注 1–2） |
| 7.D Strategies and the Normal Form Representation of a Game | 248–251 | 228–231 | 已完成（Def 7.D.1–7.D.2；Example 7.D.1–7.D.3；正文内 Exercise 7.D.2；2 张插图） |
| 7.E Randomized Choices | 251–253 | 231–233 | 已完成（Def 7.E.1–7.E.2；2 个行间公式；脚注 3；无插图） |
| References | 253 | 233 | 已完成（4 条书目） |
| Exercises | 253–254 | 233–234 | 已完成（4 题：7.C.1、7.D.1、7.D.2、7.E.1；含 Figure 7.Ex.1） |

### 第 8 章　Simultaneous-Move Games（小节进度）

#### 8.A Introduction

- **PDF 页**：255–256
- **书页**：235–236
- **状态**：已完成（5 段导言 + 全章记号约定；无插图无脚注）

#### 8.B Dominant and Dominated Strategies

- **PDF 页**：256–262
- **书页**：236–242
- **状态**：已完成（Def 8.B.1–8.B.4；Example 8.B.1–8.B.3；Prop 8.B.1；正文内 Exercise 8.B.6；灰框弱支配段；5 张插图；脚注 1–3）

#### 8.C Rationalizable Strategies

- **PDF 页**：262–265
- **书页**：242–245
- **状态**：已完成（Def 8.C.1–8.C.2；Example 8.C.1；Note 1–3；2 张插图）

#### 8.D Nash Equilibrium

- **PDF 页**：266–273
- **书页**：246–253
- **状态**：已完成（Def 8.D.1–8.D.2；Example 8.D.1–8.D.5；Prop 8.D.1–8.D.3；Corollary 8.D.1；5 个论点 (i)–(v)；3 张插图；脚注 4–5）

#### 8.E Games of Incomplete Information: Bayesian Nash Equilibrium

- **PDF 页**：273–277
- **书页**：253–257
- **状态**：已完成（Def 8.E.1；Prop 8.E.1 + Proof；Example 8.E.1–8.E.2；1 张插图；脚注 6–8；式 (8.E.1)–(8.E.3)）

#### 8.F The Possibility of Mistakes: Trembling-Hand Perfection

- **PDF 页**：278–280
- **书页**：258–260
- **状态**：已完成（Def 8.F.1；Prop 8.F.1–8.F.2；1 张插图；脚注 9–10）

#### Appendix A Existence of Nash Equilibrium

- **PDF 页**：280–281
- **书页**：260–261
- **状态**：已完成（Lemma 8.AA.1 + Proof；Prop 8.D.2–8.D.3 重述 + Proof；脚注 11）

#### References

- **PDF 页**：281
- **书页**：261
- **状态**：已完成（17 条文献）

#### Exercises

- **PDF 页**：282–286
- **书页**：262–266
- **状态**：已完成（8.B.1–8.B.7、8.C.1–8.C.4、8.D.1–8.D.9、8.E.1–8.E.3、8.F.1–8.F.3，共 30 题）

### 第 9 章　Dynamic Games（小节进度）

#### 9.A Introduction

- **PDF 页**：287–288
- **书页**：267–268
- **状态**：已完成（章扉页 + 8 段导言；脚注 1）

#### 9.B Sequential Rationality, Backward Induction, and Subgame Perfection

- **PDF 页**：288–302
- **书页**：268–282
- **状态**：已完成（Example 9.B.1–9.B.5；Prop 9.B.1（Zermelo）+ Proof、式 (9.B.1)；Prop 9.B.2–9.B.4 + Proof；Def 9.B.1–9.B.2；8 张插图；脚注 2–10）

#### 9.C Beliefs and Sequential Rationality

- **PDF 页**：302–312
- **书页**：282–292
- **状态**：已完成（Example 9.C.1–9.C.5；Def 9.C.1–9.C.4；Prop 9.C.1–9.C.2；5 张插图；脚注 11–14）

#### 9.D Reasonable Beliefs and Forward Induction

- **PDF 页**：312–316
- **书页**：292–296
- **状态**：已完成（Figure 9.D.1–9.D.3；forward induction、equilibrium domination、intuitive criterion；脚注 15）

#### Appendix A Finite and Infinite Horizon Bilateral Bargaining

- **PDF 页**：316–319
- **书页**：296–299
- **状态**：已完成（Example 9.AA.1–9.AA.2；1 张插图；脚注 16–17）

#### Appendix B Extensive Form Trembling-Hand Perfect Nash Equilibrium

- **PDF 页**：319–320
- **书页**：299–300
- **状态**：已完成（Def 9.BB.1；Figure 9.BB.1–9.BB.2；无脚注）

#### References

- **PDF 页**：321
- **书页**：301
- **状态**：已完成（17 条文献）

#### Exercises

- **PDF 页**：321–325
- **书页**：301–305
- **状态**：已完成（9.B.1–9.B.14、9.C.1–9.C.7、9.D.1，共 22 题；含 Figure 9.Ex.1–9.Ex.2）

### 第 10 章　Competitive Markets（小节进度）

#### 10.A The Demand Side

- **PDF 页**：331–332
- **书页**：311–312
- **状态**：已完成（无插图无脚注）

#### 10.B The Supply Side

- **PDF 页**：332–336
- **书页**：312–316
- **状态**：已完成（Def 10.B.1–10.B.3；Lemma 10.B.1 + Proof；式 (10.B.1)–(10.B.3)；1 张插图；脚注 1–2）

#### 10.C Competitive Equilibrium

- **PDF 页**：336–345
- **书页**：316–325
- **状态**：已完成（Example 10.C.1；8 张插图；脚注 3–14；式 (10.C.1)–(10.C.10)）

#### 10.D Pareto Optimality, Aggregate Surplus, and Competitive Equilibrium

- **PDF 页**：345–348
- **书页**：325–328
- **状态**：已完成（Prop 10.D.1–10.D.2；1 张插图；脚注 15；式 (10.D.1)–(10.D.6)）

#### 10.E Welfare Economics of Competitive Equilibrium: Normative Analysis

- **PDF 页**：348–354
- **书页**：328–334
- **状态**：已完成（Example 10.E.1；3 张插图；脚注 16–24；式 (10.E.1)–(10.E.12)）

#### 10.F Free Entry and Long-Run Competitive Equilibrium

- **PDF 页**：354–361
- **书页**：334–341
- **状态**：已完成（Def 10.F.1；Example 10.F.1；5 张插图；脚注 25–29；式 (10.F.1)(10.F.2)）

#### 10.G Concluding Remarks on Partial Equilibrium Analysis

- **PDF 页**：361–363
- **书页**：341–343
- **状态**：已完成（脚注 30–32；无插图；本章无 Appendix）

#### References

- **PDF 页**：363
- **书页**：343
- **状态**：已完成（3 条文献）

#### Exercises

- **PDF 页**：364–369
- **书页**：344–349
- **状态**：已完成（10.B.1–10.B.2、10.C.1–10.C.11、10.D.1–10.D.4、10.E.1–10.E.3、10.F.1–10.F.7、10.G.1–10.G.5，共 28 题）

### 第 11 章　Externalities and Public Goods（小节进度）

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 11.A Introduction | 370 | 350 | 已完成（章首页直接开节，无扉页；无插图；脚注 1–2） |
| 11.B Externalities | 371–379 | 351–359 | 已完成（Definition 11.B.1；式 (11.B.1)–(11.B.8)；3 张插图；脚注 3–11；含 Coase 谈判、Pigou 税） |
| 11.C Public Goods | 379–384 | 359–364 | 已完成（式 (11.C.1)–(11.C.8)；1 张插图；Lindahl 均衡） |
| 11.D Multilateral Externalities | 384–388 | 364–368 | 已完成（式 (11.D.1)–(11.D.6)；无插图；脚注 12–16；depletable / nondepletable、税额、可交易许可） |
| 11.E Private Information and Second-Best Solutions | 388–394 | 368–374 | 已完成（式 (11.E.1)；4 张插图；脚注 17–23；Weitzman、Groves–Clarke） |
| Appendix A Nonconvexities and the Theory of Externalities | 394–397 | 374–377 | 已完成（Example 11.AA.1–11.AA.3；3 张插图；脚注 24–26） |
| References | 397–398 | 377–378 | 已完成（21 条文献） |
| Exercises | 398–402 | 378–382 | 已完成（11.B.1–11.B.5、11.C.1–11.C.3、11.D.1–11.D.7、11.E.1–11.E.7，共 22 题） |

### 第 12 章　Market Power（小节进度）

#### 12.A Introduction

- **PDF 页**：403
- **书页**：383
- **状态**：已完成（无插图；脚注 1）

#### 12.B Monopoly Pricing

- **PDF 页**：404–407
- **书页**：384–387
- **状态**：已完成（式 (12.B.1)–(12.B.5)；Example 12.B.1；2 张插图；脚注 2–7）

#### 12.C Static Models of Oligopoly

- **PDF 页**：407–420
- **书页**：387–400
- **状态**：已完成（Prop 12.C.1–12.C.2 + Proof；Example 12.C.1–12.C.2；Exercise 12.C.1、12.C.6、12.C.7；8 张插图；脚注 8–18；式 (12.C.1)–(12.C.13)）

#### 12.D Repeated Interaction

- **PDF 页**：420–425
- **书页**：400–405
- **状态**：已完成（Prop 12.D.1–12.D.2 + Proof；式 (12.D.1)–(12.D.5)；Exercise 12.D.2；无插图；脚注 19–20）

#### 12.E Entry

- **PDF 页**：425–431
- **书页**：405–411
- **状态**：已完成（Example 12.E.1–12.E.4；Prop 12.E.1 + Proof；式 (12.E.1)–(12.E.8)；3 张插图；脚注 21–27）

#### 12.F The Competitive Limit

- **PDF 页**：431–434
- **书页**：411–414
- **状态**：已完成（Prop 12.F.1 + Proof；无插图；脚注 28–29）

#### 12.G Strategic Precommitments to Affect Future Competition

- **PDF 页**：434–437
- **书页**：414–417
- **状态**：已完成（Example 12.G.1；式 (12.G.1)–(12.G.2)；2 张插图；脚注 30）

#### Appendix A Infinitely Repeated Games and the Folk Theorem

- **PDF 页**：437–443
- **书页**：417–423
- **状态**：已完成（Definition 12.AA.1；Lemma 12.AA.1 + Proof；Prop 12.AA.1–12.AA.5 + Proof；Example 12.AA.1；Exercise 12.AA.1；式 (12.AA.1)–(12.AA.7)；2 张插图；脚注 31–35）

#### Appendix B Strategic Entry Deterrence and Accommodation

- **PDF 页**：443–447
- **书页**：423–427
- **状态**：已完成（三阶段设定；Stage 3 竞争与 Nash 均衡；Stage 2 进入决策；Stage 1 产能投资三情形；式 (12.BB.1)；Exercise 12.BB.1；8 张插图；脚注 36–37）

#### References

- **PDF 页**：447–448
- **书页**：427–428
- **状态**：已完成（29 条）

#### Exercises

- **PDF 页**：448–455
- **书页**：428–435
- **状态**：已完成（12.B.1–12.B.10、12.C.1–12.C.20、12.D.1–12.D.5、12.E.1–12.E.7、12.F.1–12.F.4、12.G.1、12.AA.1–12.AA.2、12.BB.1–12.BB.3，共 52 题）

### 第 13 章　Adverse Selection, Signaling, and Screening（小节进度）

#### 13.A Introduction

- **PDF 页**：456
- **书页**：436
- **状态**：已完成（章首页直接开节，无扉页；无插图；无脚注）

#### 13.B Adverse Selection and Market Unraveling

- **PDF 页**：457–470
- **书页**：437–450
- **状态**：已完成（Definition 13.B.1；Example 13.B.1；Prop 13.B.1–13.B.2 + Proof；式 (13.B.1)–(13.B.17)；4 张插图；脚注 1–19）

#### 13.C Signaling

- **PDF 页**：470–479
- **书页**：450–459
- **状态**：已完成（Lemma 13.C.1–13.C.2 + Proof；Exercise 13.C.1–13.C.3 指向；12 张插图；脚注 20；PBE 定义 (i)–(iii)；Cho–Kreps 直观准则；ESC）

#### 13.D Screening

- **PDF 页**：480–487
- **书页**：460–467
- **状态**：已完成（Prop 13.D.1–13.D.2 + Proof；Lemma 13.D.1–13.D.5 + Proof；8 张插图；脚注 21–25；Wilson / Hellwig / Miyazaki / Maskin–Tirole）

#### Appendix A Reasonable-Beliefs Refinements in Signaling Games

- **PDF 页**：487–492
- **书页**：467–472
- **状态**：已完成（式 (13.AA.1)–(13.AA.4)；Example 13.AA.1；2 张插图；脚注 26–29；domination-based / equilibrium domination / intuitive criterion）

#### References

- **PDF 页**：492
- **书页**：472
- **状态**：已完成（16 条）

#### Exercises

- **PDF 页**：493–496
- **书页**：473–476
- **状态**：已完成（13.B.1–13.B.10、13.C.1–13.C.6、13.D.1–13.D.4、13.AA.1，共 21 题）

### 第 14 章　The Principal-Agent Problem（小节进度）

#### 14.A Introduction

- **PDF 页**：497–498
- **书页**：477–478
- **状态**：已完成（无插图；脚注 1）

#### 14.B Hidden Actions (Moral Hazard)

- **PDF 页**：498–508
- **书页**：478–488
- **状态**：已完成（Prop 14.B.1–14.B.3、Lemma 14.B.1 + Proof；式 (14.B.1)–(14.B.11)；1 张插图（14.B.1 三联图）；脚注 2–9）

#### 14.C Hidden Information (and Monopolistic Screening)

- **PDF 页**：508–521
- **书页**：488–501
- **状态**：已完成（Prop 14.C.1–14.C.3、Lemma 14.C.1–14.C.4 + Proof；式 (14.C.1)–(14.C.10)；8 张插图（14.C.1–14.C.8，其中 C.4/C.5、C.6/C.7 并排分裁）；脚注 10–22；含小字排印的 The Monopolistic Screening Model）

#### 14.D Hidden Actions and Hidden Information: Hybrid Models

- **PDF 页**：521–522
- **书页**：501–502
- **状态**：已完成（隐藏行动–隐藏信息混合模型；三项契约条件 (i)–(iii)；forcing contract 与三种归约到 14.C 的特例）

#### Appendix A: Multiple Effort Levels in the Hidden Action Model

- **PDF 页**：522–524
- **书页**：502–504
- **状态**：已完成（三问 (a)–(c)；1 张插图（14.AA.1）；式 (14.AA.1)–(14.AA.3)）

#### Appendix B: A Formal Solution of the Principal-Agent Problem with Hidden Information

- **PDF 页**：524–526
- **书页**：504–506
- **状态**：已完成（问题 (14.C.8) 重排 + Lemma 14.C.1 简化；式 (14.BB.1)–(14.BB.7)；Step 1–5 反证）

#### References

- **PDF 页**：526–527
- **书页**：506–507
- **状态**：已完成（21 条文献）

#### Exercises

- **PDF 页**：527–530
- **书页**：507–510
- **状态**：已完成（14.B.1–14.B.8、14.C.1–14.C.9、14.AA.1–14.AA.2、14.BB.1，共 20 题）

### 第 15 章　General Equilibrium Theory: Some Examples（小节进度）

#### 15.A Introduction

- **PDF 页**：535
- **书页**：515
- **状态**：已完成（章首页直接开节；六段导言；无插图无脚注）

#### 15.B Pure Exchange: The Edgeworth Box

- **PDF 页**：535–546
- **书页**：515–526
- **状态**：已完成（Definition 15.B.1–15.B.3、Example 15.B.1–15.B.2；式 (15.B.1)–(15.B.2)；14 张插图（15.B.1–15.B.14，其中 15.B.7/15.B.13 两联、15.B.10 两联、15.B.11 三联整块裁）；脚注 1–4；含小字排印 *Welfare Properties of Walrasian Equilibria*）

#### 15.C The One-Consumer, One-Producer Economy

- **PDF 页**：545–549
- **书页**：525–529
- **状态**：已完成（式 (15.C.1)–(15.C.4)；3 张插图（15.C.1 两联、15.C.2 单图、15.C.3 两联）；脚注 5–8；代表消费者/代表厂商讨论）

#### 15.D The 2 × 2 Production Model

- **PDF 页**：549–558
- **书页**：529–538
- **状态**：已完成（Definition 15.D.1；式 (15.D.1)–(15.D.7)；7 张插图（15.D.1/15.D.2/15.D.6 两联，15.D.3 与 15.D.4 原书并排拆为两图，15.D.5/15.D.7 单图）；脚注 9–16；Proposition 15.D.1（Stolper-Samuelson）含完整证明、Proposition 15.D.2（Rybcszynski）；Exercise 15.D.1）

#### 15.E General Versus Partial Equilibrium Theory

- **PDF 页**：558–560
- **书页**：538–540
- **状态**：已完成（正文标题为 *General Versus Partial Equilibrium Theory*，TOC 短标题不同；式 (15.E.1)–(15.E.5)；小标题 *A Tax Incidence Example*（Town 1 征税例）；脚注 17–18；无插图）

#### References

- **PDF 页**：560
- **书页**：540
- **状态**：已完成（3 条：Bradford 1978、Johnson 1971、Newman 1965）

#### Exercises

- **PDF 页**：560–564
- **书页**：540–544
- **状态**：已完成（21 题：15.B.1–15.B.10、15.C.1–15.C.2、15.D.1–15.D.9）

### 第 16 章　Equilibrium and Its Basic Welfare Properties（小节进度）

#### 16.A Introduction

- **PDF 页**：565
- **书页**：545
- **状态**：已完成（章首页直接开节；10 段导言；无插图无脚注）

#### 16.B The Basic Model and Definitions

- **PDF 页**：566–568
- **书页**：546–548
- **状态**：已完成（Definition 16.B.1–16.B.4；式 (16.B.1)；含小字斜体小标题 *Private Ownership Economies*、*Price Equilibria with Transfers*；脚注 1–2；无插图）

#### 16.C The First Fundamental Theorem of Welfare Economics

- **PDF 页**：569–571
- **书页**：549–551
- **状态**：已完成（Definition 16.C.1；Proposition 16.C.1 及证明；式 (16.C.1)–(16.C.3)；1 张插图 16.C.1；无脚注）

#### 16.D The Second Fundamental Theorem of Welfare Economics

- **PDF 页**：571–578
- **书页**：551–558
- **状态**：已完成（Definition 16.D.1；Proposition 16.D.1–16.D.3 及证明（Step 1–9）；6 张插图 16.D.1–16.D.6；脚注 3–11）

#### 16.E Pareto Optimality and Social Welfare Optima

- **PDF 页**：578–581
- **书页**：558–561
- **状态**：已完成（Def/Prop 16.E.1–16.E.2 及证明；式 (16.E.1)–(16.E.2)；4 张插图 16.E.1–16.E.4；脚注 12–15）

#### 16.F First-Order Conditions for Pareto Optimality

- **PDF 页**：581–586
- **书页**：561–566
- **状态**：已完成（式 (16.F.1)–(16.F.14)；Exercise 16.F.1；Prop 16.F.1；1 张插图 16.F.1；脚注 16–19）

#### 16.G Some Applications

- **PDF 页**：586–593
- **书页**：566–573
- **状态**：已完成（2 张插图 16.G.1–16.G.2，脚注 20–26）

#### APPENDIX A: Technical Properties of the Set of Feasible Allocations

- **PDF 页**：593–594
- **书页**：573–574
- **状态**：已完成（1 张插图 16.AA.1，命题 16.AA.1–16.AA.2；脚注 27）

#### REFERENCES

- **PDF 页**：594–595
- **书页**：574–575
- **状态**：已完成（7 条）

#### EXERCISES

- **PDF 页**：595–597
- **书页**：575–577
- **状态**：已完成（22 题，16.C.1–16.AA.3）

### 第 17 章　The Positive Theory of Equilibrium（小节进度）

#### 17.A Introduction

- **PDF 页**：598–599
- **书页**：578–579
- **状态**：已完成（章首页直接开节；6 段导言；无插图无脚注）

#### 17.B Equilibrium: Definitions and Basic Equations

- **PDF 页**：599–603
- **书页**：579–583
- **状态**：已完成（Definition 17.B.1–17.B.2；Proposition 17.B.1–17.B.2 及证明；式 (17.B.1)(17.B.1′)(17.B.2)–(17.B.5)；斜体小标题 *Exchange Economies and Excess Demand Functions*、*Production Economies*；小字排印的线性活动扩展；脚注 1–4；无插图）

#### 17.C Existence of Walrasian Equilibrium

- **PDF 页**：604–609
- **书页**：584–589
- **状态**：已完成（Proposition 17.C.1–17.C.2 及证明、五步不动点论证、第二福利定理作为存在性推论；插图 17.C.1–17.C.2；脚注 6–12）

#### 17.D Local Uniqueness and the Index Theorem

- **PDF 页**：609–618
- **书页**：589–598
- **状态**：已完成（Definition 17.D.1–17.D.3；Proposition 17.D.1–17.D.5；Index Theorem 与同伦论证；式 (17.D.1)；插图 17.D.1–17.D.6（D.2/D.3 原书并排已分别裁出）；脚注 13–23）

#### 17.E Anything Goes: The Sonnenschein-Mantel-Debreu Theorem

- **PDF 页**：618–626
- **书页**：598–606
- **状态**：已完成（Proposition 17.E.1–17.E.4 及证明；式 (17.E.1)–(17.E.4)(17.E.4′)；*Proportionally one-to-one*、SA 定义、Debreu 同伦构造（小字）；插图 17.E.1–17.E.5；脚注 24–34）

#### 17.F Uniqueness of Equilibria

- **PDF 页**：626–636
- **书页**：606–616
- **状态**：已完成（Definition 17.F.1–17.F.2；Proposition 17.F.1–17.F.5 及证明；斜体小标题 *The Weak Axiom for Aggregate Excess Demand*、*Gross Substitution*、*Uniqueness as an Implication of Pareto Optimality*、*Index Analysis and Uniqueness (… and Nonuniqueness)*；式 (17.F.1)–(17.F.3)；Example 17.F.1–17.F.3；插图 17.F.1–17.F.3；脚注 35–49）

#### 17.G Comparative Statics Analysis

- **PDF 页**：636–640
- **书页**：616–620
- **状态**：已完成（Proposition 17.G.1–17.G.3 及证明；式 (17.G.1)–(17.G.3)；homotopy 与“anything goes”；插图 17.G.1；脚注 50–57）

#### 17.H Tâtonnement Stability

- **PDF 页**：640–647
- **书页**：620–627
- **状态**：已完成（斜体小标题 *Price Tâtonnement*、*Quantity Tâtonnement*；式 (17.H.1)(17.H.2)；Proposition 17.H.1–17.H.2 及证明；Definition 17.H.1；插图 17.H.1–17.H.3；脚注 58–70）

#### 17.I Large Economies and Nonconvexities

- **PDF 页**：647–650
- **书页**：627–630
- **状态**：已完成（replicas 与凸性依赖、凸化论证、near equilibrium、dispersed preferences；本节末尾两段（生产经济与近似均衡论证）排在 p650 顶部，已补录；插图 17.I.1–17.I.2；脚注 71–77；原书页眉与节号印作罗马数字 I）

#### APPENDIX A: Characterizing Equilibrium through Welfare Equations

- **PDF 页**：650–651
- **书页**：630–631
- **状态**：已完成（Definition 17.AA.1；Proposition 17.AA.1 及证明；式 (17.AA.1)；2 张插图 17.AA.1–17.AA.2；脚注 78）

#### APPENDIX B: A General Approach to the Existence of Walrasian Equilibrium

- **PDF 页**：652–660
- **书页**：632–640
- **状态**：已完成（Definition 17.BB.1–17.BB.3；Proposition 17.BB.1–17.BB.2 及证明；Lemma 17.BB.1–17.BB.6 及证明；式 (17.BB.1)；2 张插图 17.BB.1–17.BB.2；脚注 79–88）

#### REFERENCES

- **PDF 页**：660–661
- **书页**：640–641
- **状态**：已完成（44 条书目，跨 p660 中段与 p661）

#### EXERCISES

- **PDF 页**：661–671
- **书页**：641–651
- **状态**：已完成（60 题：17.B.1–17.B.6、17.C.1–17.C.6、17.D.1–17.D.8、17.E.1–17.E.7、17.F.1–17.F.17、17.G.1–17.G.3、17.H.1–17.H.3、17.I.1–17.I.3、17.AA.1–17.AA.3、17.BB.1–17.BB.9；17.H.1 含无编号式 (*)）

### 第 18 章　Some Foundations for Competitive Equilibria（小节进度）

#### 18.A Introduction

- **PDF 页**：672
- **书页**：652
- **状态**：已完成（全章导言四论题）

#### 18.B Core and Equilibria

- **PDF 页**：672–680
- **书页**：652–660
- **状态**：已完成（Definition 18.B.1–18.B.2；Proposition 18.B.1–18.B.3 及证明；式 (18.B.1)；3 张插图 18.B.1–18.B.3；脚注 1–6）

#### 18.C Noncooperative Foundations of Walrasian Equilibria

- **PDF 页**：680–685
- **书页**：660–665
- **状态**：已完成（Definition 18.C.1；Example 18.C.1–18.C.3；式 (18.C.1)；4 张插图 18.C.1–18.C.4；脚注 7–14）

#### 18.D The Limits of Redistribution

- **PDF 页**：685–690
- **书页**：665–670
- **状态**：已完成（Definition 18.D.1；Proposition 18.D.1 及证明；6 张插图 18.D.1–18.D.6，D.5/D.6 并排；脚注 15–19）

#### 18.E Equilibrium and the Marginal Productivity Principle

- **PDF 页**：690–693
- **书页**：670–673
- **状态**：已完成（Exercise 18.E.1；Definition 18.E.1；Proposition 18.E.1 及证明；式 (18.E.1)–(18.E.5)；无插图；脚注 20–22）

#### APPENDIX A: Cooperative Game Theory

- **PDF 页**：692–704
- **书页**：672–684
- **状态**：已完成（Definition 18.AA.1–18.AA.8；Example 18.AA.1–18.AA.8（18.AA.7 含 continued）；Exercise 18.AA.2；Proposition 18.AA.1 及证明；式 (18.AA.1)–(18.AA.4)；8 张插图；脚注 23–33）

#### REFERENCES

- **PDF 页**：704
- **书页**：684
- **状态**：已完成（25 条书目，p704 中段至 EXERCISES 标题前；原书 Osborne 排在 Roberts 之后的次序照印）

#### EXERCISES

- **PDF 页**：704–706
- **书页**：684–686
- **状态**：已完成（20 题：18.B.1–18.B.5、18.C.1、18.D.1、18.E.1–18.E.3、18.AA.1–18.AA.10；题号上标 A/B/C 照印；18.AA.9 含 (a)–(e)、18.AA.10 含 (a)–(d)）

### 第 19 章　General Equilibrium Under Uncertainty（小节进度）

#### 19.A Introduction

- **PDF 页**：707–708
- **书页**：687–688
- **状态**：已完成（章首页直接开节；8 段导言；无插图；脚注 1–3）

#### 19.B A Market Economy with Contingent Commodities: Description

- **PDF 页**：708–711
- **书页**：688–691
- **状态**：已完成（Definition 19.B.1；Example 19.B.1–19.B.3；2 张插图 19.B.1–19.B.2；脚注 1–3）

#### 19.C Arrow–Debreu Equilibrium

- **PDF 页**：711–714
- **书页**：691–694
- **状态**：已完成（Definition 19.C.1；Example 19.C.1–19.C.2（19.C.2 开头“as in Example 19.G.1”为原书误植）；2 张插图 19.C.1（双面板）–19.C.2；脚注 4）

#### 19.D Sequential Trade

- **PDF 页**：714–719
- **书页**：694–699
- **状态**：已完成（Definition 19.D.1；Proposition 19.D.1 及证明；式 (19.D.1)；Example 19.D.1；1 张插图 19.D.1；脚注 5–10）

#### 19.E Asset Markets

- **PDF 页**：719–729
- **书页**：699–709
- **状态**：已完成（Definition 19.E.1–19.E.3；Proposition 19.E.1（Proof 1 + Lemma 19.E.1 + Proof 2）、19.E.2（式 (19.E.1)–(19.E.2)）、19.E.3；Example 19.E.1–19.E.7；Exercise 19.E.4（正文内嵌）；2 张插图 19.E.1（双面板+右侧图注）–19.E.2；脚注 11–21）

#### 19.F Incomplete Markets

- **PDF 页**：729–733
- **书页**：709–713
- **状态**：已完成（Definition 19.F.1；Proposition 19.F.1；Example 19.F.1（Sunspots）–19.F.2；脚注 22–31；无插图）

#### 19.G Firm Behavior in General Equilibrium Models Under Uncertainty

- **PDF 页**：733–736
- **书页**：713–716
- **状态**：已完成（Definition 19.G.1；式 (19.G.1)；1 张插图 19.G.1（按坐标轴真实端点裁，1006×913）；脚注 32–38）

#### 19.H Imperfect Information

- **PDF 页**：736–744
- **书页**：716–724
- **状态**：已完成（Definition 19.H.1–19.H.2；Proposition 19.H.1 及证明；式 (19.H.1)；Example 19.H.1–19.H.6（19.H.2 含 continued）；斜体小标题 *Symmetric Information* / *Asymmetric Information*；脚注 39–49；无插图）

#### REFERENCES

- **PDF 页**：745
- **书页**：725
- **状态**：已完成（21 条书目，一条一段；刊名斜体、卷号加粗、页码 en dash）

#### EXERCISES

- **PDF 页**：745–751
- **书页**：725–731
- **状态**：已完成（31 题：19.C.1–19.C.5、19.D.1–19.D.4、19.E.1–19.E.6、19.F.1–19.F.5、19.G.1–19.G.4、19.H.1–19.H.7；题号上标 A/B/C 照印；19.H.7 含 2×2 效用表）

### 第 20 章　Equilibrium and Time（小节进度）

#### 20.A Introduction

- **PDF 页**：752
- **书页**：732
- **状态**：已完成（章扉页 `CHAPTER 20` / `Equilibrium and Time` 不转录；导言若干段；无插图无脚注）

#### 20.B Intertemporal Utility

- **PDF 页**：752–756
- **书页**：732–736
- **状态**：已完成（式 (20.B.1)–(20.B.3) 与递归效用讨论；comment (1)–(3) 小块；无插图；脚注 1–2）

#### 20.C Intertemporal Production and Efficiency

- **PDF 页**：756–763
- **书页**：736–743
- **状态**：已完成（Definition 20.C.1；Proposition 20.C.1 及证明；Example 20.C.1–20.C.7；式 (20.C.1)(20.C.2)(20.C.2′)(20.C.3)；2 张插图 20.C.1–20.C.2；脚注 3–7）

#### 20.D Equilibrium: The One-Consumer Case

- **PDF 页**：763–774
- **书页**：743–754
- **状态**：已完成（Definition 20.D.1；Proposition 20.D.1–20.D.7 及证明；式 (20.D.1)–(20.D.12)；Example 20.D.1–20.D.4；1 张插图 20.D.1；脚注 8–16）

#### 20.E Stationary Paths, Interest Rates, and Golden Rules

- **PDF 页**：774–779
- **书页**：754–759
- **状态**：已完成（Definition 20.E.1；Proposition 20.E.1–20.E.2 及证明；式 (20.E.1)；3 张插图 20.E.1–20.E.3；脚注 17–22）

#### 20.F Dynamics

- **PDF 页**：779–785
- **书页**：759–765
- **状态**：已完成（斜体小标题 *Low Discount of Time* 等；Proposition 20.F.1–20.F.4 及证明；Example 20.F.1；式 (20.F.1)–(20.F.4)；7 张插图 20.F.1–20.F.7；脚注 23–28）

#### 20.G Equilibrium: Several Consumers

- **PDF 页**：785–789
- **书页**：765–769
- **状态**：已完成（Definition 20.G.1；Proposition 20.G.1–20.G.6 及证明；式 (20.G.1)–(20.G.6)；1 张插图 20.G.1；脚注 29–32）

#### 20.H Overlapping Generations

- **PDF 页**：789–798
- **书页**：769–778
- **状态**：已完成（Definition 20.H.1；Proposition 20.H.1–20.H.2 及证明；式 (20.H.1)–(20.H.3)；6 张插图 20.H.1–20.H.6（H.1/H.2 同在 p792、H.5/H.6 在 p797 并排）；脚注 33–38；斜体小标题 *Pareto Optimality* / *Multiplicity of Equilibria*）

#### 20.I Remarks on Nonequilibrium Dynamics: Tâtonnement and Learning

- **PDF 页**：798–802
- **书页**：778–782
- **状态**：已完成（式 (20.I.1)–(20.I.3) + 2 个无编号展示式；1 张插图 20.I.1（p801 上半页）；脚注 39–44；斜体小标题 *Short-Run Equilibrium and Permanent Income* / *The (Short-Run) Law of Demand in Overlapping Generations Models* / *Learning*）

#### REFERENCES

- **PDF 页**：802
- **书页**：782
- **状态**：已完成（26 条书目，一条一段；刊名斜体、卷号加粗、页码 en dash）

#### EXERCISES

- **PDF 页**：802–806
- **书页**：782–786
- **状态**：已完成（42 题：20.B.1–20.B.5、20.C.1–20.C.6、20.D.1–20.D.9、20.E.1–20.E.9、20.F.1–20.F.5、20.G.1–20.G.5、20.H.1–20.H.2、20.I.1；题号上标 A/B/C 照印；20.C.4 含无编号展示式，20.C.4/20.C.5/20.E.2/20.G.3/20.H.2 含 (a)(b)(c)(d) 小问）

### 第 21 章　Social Choice Theory（小节进度）

#### 21.A Introduction

- **PDF 页**：809
- **书页**：789
- **状态**：已完成（章首 `CHAPTER 21` / `Social Choice Theory` 不转录；导言若干段：偏好聚合 vs 直接的社会决策、与 Arrow 定理及第 23 章激励分析的关联；无插图无脚注）

#### 21.B A Special Case: Social Preferences over Two Alternatives

- **PDF 页**：810–812
- **书页**：790–792
- **状态**：已完成（Definition 21.B.1–21.B.5；Example 21.B.1–21.B.2（Dictatorship）；Proposition 21.B.1（*May's Theorem*）及证明；无插图；脚注 1–2）

#### 21.C The General Case: Arrow's Impossibility Theorem

- **PDF 页**：812–819
- **书页**：792–799
- **状态**：已完成（Definition 21.C.1–21.C.4；Example 21.C.1（*The Borda Count*，含 *continued*）–21.C.2（*The Condorcet Paradox*）；Proposition 21.C.1（*Arrow's Impossibility Theorem*）及四步证明；式 (21.C.1)；无插图；脚注 3–8）

#### 21.D Some Possibility Results: Restricted Domains

- **PDF 页**：819–827
- **书页**：799–807
- **状态**：已完成（Definition 21.D.1–21.D.5；Example 21.D.1（*Oligarchy*）–21.D.6（*Euclidean Preferences*）；Proposition 21.D.1–21.D.2 及证明；8 张插图 21.D.1–21.D.8（21.D.8 双面板 (a)(b)）；脚注 9–12）

#### 21.E Social Choice Functions

- **PDF 页**：827–831
- **书页**：807–811
- **状态**：已完成（Definition 21.E.1–21.E.6；Proposition 21.E.1 及七步证明（Step 1–7）；Proposition 21.E.2（*no-incentive-to-misrepresent*）及证明；无插图；脚注 13–15）

#### REFERENCES

- **PDF 页**：831
- **书页**：811
- **状态**：已完成（10 条书目，跨 p831 中段；刊名斜体、卷号加粗、页码 en dash；Shepsle–Boncheck 的 `(1995),` 逗号照印）

#### EXERCISES

- **PDF 页**：832–836
- **书页**：812–816
- **状态**：已完成（24 题：21.B.1–21.B.3、21.C.1–21.C.3、21.D.1–21.D.14、21.E.1–21.E.4；题号上标 A/B/C 照印；21.B.3 含两段无标号续论，21.C.2 含 (a)–(f)，21.D.7–21.D.14 含分项小问；21.D.14 含五条个体偏好展示式；无插图）

### 第 22 章　Elements of Welfare Economics and Axiomatic Bargaining（小节进度）

#### 22.A Introduction

- **PDF 页**：837
- **书页**：817
- **状态**：已完成（章首 `CHAPTER 22` / 章名不转录；导言 7 段：与第 21 章之别（效用的基数性、人际可比性）、22.B–22.F 各节预告；无插图、无脚注）

#### 22.B Utility Possibility Sets

- **PDF 页**：838–845
- **书页**：818–825
- **状态**：已完成（Definition 22.B.1（UPS 与 Pareto frontier）；Example 22.B.1（Exchange Economies）–22.B.6（Unproductive Taxation）；式 (22.B.1) Ramsey 税收公式、(22.B.2) 补偿性扭曲；9 张插图 22.B.1–22.B.9（B.1/B.2、B.3/B.4、B.8/B.9 原书左右并排，分裁并在图注标 (left)/(right)）；脚注 1–7）

#### 22.C Social Welfare Functions and Social Optima

- **PDF 页**：845–851
- **书页**：825–831
- **状态**：已完成（导言 2 段；政策制定者问题式 (22.C.1)；四条性质 (i) Nonpaternalism、(ii) Paretian、(iii) Symmetry、(iv) Concavity；*The Compensation Principle* 小节；Example 22.C.1（Utilitarian）–22.C.4（Constant Elasticity）；7 张插图 22.C.1–22.C.7（C.1/C.2、C.4/C.5 原书左右并排分裁，图注标 (left)/(right)；C.3 为单幅三面板）；脚注 8–13（Note 11 跨 p847–p848，已合并续文）

#### 22.D Invariance Properties of Social Welfare Functions

- **PDF 页**：851–858
- **书页**：831–838
- **状态**：已完成（导言 3 段；Definition 22.D.1–22.D.5；Proposition 22.D.1–22.D.3 及其证明；正文内嵌 Exercise 22.D.3；式 (22.D.1) 起源不变形、(22.D.2) 纯功利型；*invariant to common ordinal transformations* 与 *independent of irrelevant individuals* 两段；Example 22.D.1；2 张插图 22.D.1–22.D.2；脚注 14–20，Note 19 跨 p856）

#### 22.E The Axiomatic Bargaining Approach

- **PDF 页**：858–866
- **书页**：838–846
- **状态**：已完成（导言 1 段（22.D 尾巴已在 22.D）；Definition 22.E.1–22.E.7（bargaining solution、IUO、IUU、Pareto、symmetry、IR、IIA）；Example 22.E.1–22.E.4（egalitarian、utilitarian、Nash、Kalai–Smorodinsky）；Proposition 22.E.1 及其证明；
- 末尾三类非正式性质 (i) 线性/可分解、(ii) 单调性、(iii) 一致性；9 张插图 22.E.1–22.E.9（E.3/E.4、E.7/E.8 原书左右并排分裁，图注标 (left)/(right)）；脚注 21–29；边界页 p866 顶部至 22.F 标题 1 段，已清点）

#### 22.F Coalitional Bargaining: The Shapley Value

- **PDF 页**：866–869
- **书页**：846–849
- **状态**：已完成（导言 2 段；Definition 22.F.1（characteristic form）；式 (22.F.1) Shapley 值；*Relating the Axiomatic and Coalitional Approaches* 一段；脚注 30–32；无编号插图；边界页 p869 顶部至 REFERENCES 标题 0 块）

#### REFERENCES

- **PDF 页**：869–870
- **书页**：849–850
- **状态**：已完成（26 条书目：d'Aspremont→Young (1994)，p870 顶部 2 条（Thomson 1995、Young 1994）；期刊卷号照原书加粗；照印点：Nash (1950) 卷号印作 **28**、Phelps (1973) 书名印 *Selected Reading*、Young (1994) 标题印 *Equity. In Theory and Practice.*；条目顺序非严格字母序（Bergson→Boiteux→Harsanyi→Guesnerie），照印；无插图、无脚注）

#### EXERCISES

- **PDF 页**：870–876
- **书页**：850–856
- **状态**：已完成（38 题：22.B 4、22.C 8、22.D 8、22.E 11、22.F 7；跨页续接 22.C.3、22.C.7、22.D.5、22.E.11、22.F.5/F.7 已拼合；22.C.3、22.D.1、22.E.11 含展示式共 7 块，均 pdflatex 通过；照印点：22.C.4(a) 印作 `Interpet`、22.F.2 末句印作 `axiom..`（双句点）；无插图、无脚注）

### 第 23 章　Incentives and Mechanism Design（小节进度）

#### 23.A Introduction

- **PDF 页**：877–878
- **书页**：857–858
- **状态**：已完成（章首 `CHAPTER 23` / 大号章号 23 / 章名不转录；正文 10 段：与第 21 章之别（偏好不可公开观察→须靠个体披露）、机制设计问题定义与应用、本章各节路线（23.B–23.F、附录 A/B、文献提示）；脚注 1；边界页 p878 顶部至 23.B 标题 6 段，已清点全录）

#### 23.B The Mechanism Design Problem

- **PDF 页**：878–888
- **书页**：858–868
- **状态**：已完成（含边界页 p889 顶部 3 段；定义 23.B.1–23.B.6 共 6 个；Example 23.B.1–23.B.7 共 7 个；编号式 (23.B.1)–(23.B.14) 共 14 式；Figure 23.B.1；脚注 2–13 共 12 条。照印保留：Example 23.B.6 编号后紧跟句号再加脚注标记 9；脚注 9 原书印作 `Vickrey (’1961)`；p883 双边贸易第二条件为 `$\underline\theta_1>\bar\theta_2$`）

#### 23.C Dominant Strategy Implementation

- **PDF 页**：889–902
- **书页**：869–882
- **状态**：已完成（含边界页 p903 顶部 0 块；定义 23.C.1–23.C.6 共 6 个；Proposition 23.C.1–23.C.6、Corollary 23.C.1–23.C.2 共 8 个；编号式 (23.C.1)–(23.C.17) 共 17 式；Figure 23.C.1–23.C.3 共 3 图；脚注 14–26 共 13 条。
- 照印保留：首次提及作 `Gibbard-Satterwaite`（缺 h，小标题与命题名作 `Gibbard-Satterthwaite`）；p896 作 `When ℛ_i ⊂ 𝒫 for all i`（集合方向与前后文反，照印）；`Max`/`Min` 正体、`\mathscr` 用于 𝒫/ℛ/𝒱）

#### 23.D Bayesian Implementation

- **PDF 页**：903–911
- **书页**：883–891
- **状态**：已完成（含边界页 p911 顶部 4 块；Definition 23.D.1–23.D.3 共 3 个；Proposition 23.D.1–23.D.3 共 3 个（均含 Proof）；编号式 (23.D.1)–(23.D.16) 共 16 式；无编号展示式 15 个；本批无插图；脚注 27–35 共 9 条。
- 照印保留：Definition 23.D.3 印作 “if $s_i^*(\theta_i)=\theta_i$ for all $\theta_i\in\Theta_i$, and $i=1,\ldots,I$ is a Bayesian Nash equilibrium of the direct revelation mechanism”；p906 三行推导末行作 $v_i(k^*(\hat\theta_i,\theta_{-i}),\theta_j)$（下标 j）；
- p909 特征化式作 $-\theta_i v_i(\theta_i)$（非 $\bar v_i$））

#### 23.E Participation Constraints

- **PDF 页**：911–917
- **书页**：891–897
- **状态**：已完成（止点 = p917 的 23.F 标题 y291；边界页 p917 标题上方 1 段已录入；Example 23.E.1 共 1 个；Proposition 23.E.1（Myerson–Satterthwaite 定理）含 Step 1/Step 2 两步证明；编号式 (23.E.1)–(23.E.7) 共 7 式；无编号展示式 7 个；本批无插图；脚注 36–43 共 8 条。照印保留：p914 称 bilateral trade setting 出自 Example 23.B.4、卖方为 agent 1、买方为 agent 2；p916 推导末行后另起一行印 “< 0,”）

#### 23.F Optimal Bayesian Mechanisms

- **PDF 页**：917–930
- **书页**：897–910
- **状态**：已完成（止点 = p930 的 APPENDIX A 标题 y510；边界页 p930 标题上方 1 段已录入；Definition 23.F.1–23.F.3 共 3 个；Proposition 23.F.1（ex ante ⇒ interim efficient）；
- Example 23.F.1（principal–agent with hidden information）、23.F.2（optimal auctions）、23.F.3（bilateral trade with adverse selection）共 3 个；编号式 (23.F.1)–(23.F.19) 共 19 式；无编号展示式 11 个；插图 3 张（Figure 23.F.1 (left) / 23.F.2 (right) 同页左右并排分别裁、23.F.3）；
- 脚注 44–54 共 11 条（55 属 Appendix A）。照印保留：Figure 23.F.1 图注印 $\bar u_H$ 而正文用 $\bar u_{1H}$；p928 (iv′) 印 “for all $i\ne 0$ and $\theta_i$”）

#### Appendix A: Implementation and Multiple Equilibria

- **PDF 页**：930–932
- **书页**：910–912
- **状态**：已完成（止点 = p932 的 APPENDIX B 标题 y835；边界页 p932 标题上方 4 段已录入；Definition 23.AA.1（strong implementation）；Example 23.AA.1（Multiple Equilibria in the Expected Externality Mechanism，含两段均衡论证，止 ■）；
- 正文 7 段（implementation 之弱、strong notion、dominant strategy 两种理由、Nash 类多均衡、Palfrey(1992) 文献段、strong implementation 两点、social choice correspondence 推广）；无编号展示式、无编号行别名、无插图；脚注 55–56）

#### Appendix B: Implementation in Environments with Complete Information

- **PDF 页**：932–936
- **书页**：912–916
- **状态**：已完成（止点 = p936 的 REFERENCES 标题 y881（TOC 缺 REFERENCES 条目，已人工补行）；边界页 p936 标题上方 7 块已录入；Definition 23.BB.1（Nash 实现／强实现）；Proposition 23.BB.1（单调性）+ Proof（含 Note 61）；23.BB.2（独裁性 ⇔ 强可实现）+ Proof；23.BB.3（单调 + no veto power）；
- 斜体小标题 *Implementation using Extensive Form Games: Subgame Perfect Implementation*；Example 23.BB.1（Moore–Repullo 交换经济，含 3 阶段动态机制 Stage 1–3）；无编号展示式 1 个（f(θ) 的 cases 式）；Figure 23.BB.1；正文 18 段；脚注 57–62 共 6 条。
- 照印保留：p935 “it is trivially satisfied: no two agents then ever …” 句中 no 后无标点；Example 23.BB.1 标题内方括号 [Adapted from Moore and Repullo (1988)] 原样保留）

#### REFERENCES

- **PDF 页**：936–937
- **书页**：916–917
- **状态**：已完成（35 条书目：Abreu & Matsushima (1994) → Vickrey (1961)，一条一段；刊名/书名斜体、卷号加粗、页码 en dash；p936 标题 y881 起 2 条（Abreu、Arrow）、p937 全页 31 条（页眉作 `REFERENCES 917`）、p938 顶部 2 条（Satterthwaite、Vickrey）；TOC 无此条目，边界行已人工补；
- 照印点：`Barberà` 带重音符、`Holmstrom` 无 ö、`Mathematics of Operation Research` 用单数、`Maskin and Riley (1984)` 页码 171–96；断行连字符 `informa-/tion` 已还原为 information）

#### EXERCISES

- **PDF 页**：938–945
- **书页**：918–925
- **状态**：已完成（43 题：23.B 4、23.C 11、23.D 6、23.E 7、23.F 10、23.AA 2、23.BB 3；题号上标 A/B/C 用 `$^{\mathrm{A}}$` 照印；23.C.8 含 4 列偏好表、23.D.4/23.E.5 等含 (a)(b)(c) 小问、23.E.4 含区间交非空记号、23.BB.3 含 (i)(ii) 两条性质；展示式共 8 块全部 pdflatex 通过；照印点：`23.C.2` 长括号内嵌套说明、`23.F.6` 标题后句点、`23.F.9(c)` 数值 t_L−20y_L ≥ t_H−40y_H）

目录树中第 23 章：`0523-chapter23.md`（已完成，23.A–23.F、Appendix A/B、REFERENCES、EXERCISES）与 `chapter23/`（8 个 PNG：Figure 23.B.1、23.C.1–23.C.3、23.F.1–23.F.3、23.BB.1；23.D、23.E 与附录 A 无插图）。

### MATHEMATICAL APPENDIX　小节进度

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| 扉页与导言 | 946 | 926 | 已完成 |
| M.A Matrix Notation for Derivatives | 946–948 | 926–928 | 已完成 |
| M.B Homogeneous Functions and Euler's Formula | 948–950 | 928–930 | 已完成（图 M.B.1） |
| M.C Concave and Quasiconcave Functions | 950–955 | 930–935 | 已完成（图 M.C.1–M.C.5） |
| M.D Matrices: Negative (Semi)Definiteness and Other Properties | 955–960 | 935–940 | 已完成 |
| M.E The Implicit Function Theorem | 960–963 | 940–943 | 已完成（图 M.E.1–M.E.2） |
| M.F Continuous Functions and Compact Sets | 963–966 | 943–946 | 已完成（图 M.F.1–M.F.3） |
| M.G Convex Sets and Separating Hyperplanes | 966–969 | 946–949 | 已完成（图 M.G.1–M.G.6） |
| M.H Correspondences | 969–972 | 949–952 | 已完成（图 M.H.1–M.H.3） |
| M.I Fixed Point Theorems | 972–974 | 952–954 | 已完成（图 M.I.1–M.I.3） |
| M.J Unconstrained Maximization | 974–976 | 954–956 | 已完成（图 M.J.1） |
| M.K Constrained Maximization | 976–984 | 956–964 | 已完成（图 M.K.1–M.K.4） |
| M.L The Envelope Theorem | 984–986 | 964–966 | 已完成（图 M.L.1） |
| M.M Linear Programming | 986–988 | 966–968 | 已完成（图 M.M.1–M.M.2） |
| M.N Dynamic Programming | 988–990 | 968–970 | 已完成 |
| REFERENCES | 990 | 970 | 已完成（书目照印） |

`images/math-appendix/` 共 31 张编号插图。

## 成品排版规范（摘要）

完整规范见 [`agent.md`](agent.md) §4「成品写法」，这里只列读者最容易踩到的六条：

1. **公式**：行内仍行内、行间仍行间；行间式用独占行的 `$$ … $$`，编号写 `\tag{5.C.2}` 且 `\tag` 必须在块内顶层最后一行（不得进 `aligned`）。
2. **脚注**：正文写裸 `[n]`，挂被注释句末；紧接着该段（或该段自己的展示式之后）写 `> **[Note n]**　正文`。原书一句话挂两条注时照印合并式 `[n,m]`。**不汇总到文末。**
3. **插图**：`![Figure 5.C.1](../images/chapter5/fig5C1-…png)`，**下一行紧接**斜体图注，图与注之间不留空行；图块前后各空一行。一个图号多面板 = 整张输出，不拆。
4. **段落**：并列小项 `　(i)`/`　(ii)` 各自成段且之间空行；注块之后必须空一行再接正文（否则正文被吞进引用块）。
5. **引号**：正文一律弯引号 `“ ”`，不得用 LaTeX 式 ``…''`` 或 ASCII `"`（会吞掉行内公式）。
6. **front matter**：`source_pdf` 等 Windows 路径在双引号内必须写双反斜杠（`"D:\\Document\\…"`），否则 Gitee 严格 YAML 解析失败、整篇回退纯文本；Trae 不校验，本地预览正常不算通过。

## 符号对照（转录时使用）

| 条目 | LaTeX | 说明 |
| --- | --- | --- |
| `≽` | `\succcurlyeq` | preference relation（弱偏好） |
| `≻` | `\succ` | strict preference |
| `∼` | `\sim` | indifference |
| `≽*` / `≻*` | `\succcurlyeq^*` / `\succ^*` | revealed preference |
| 花体 `ℬ` | `\mathscr{B}` | 预算集族 |
| `ℝ` | `\mathbb{R}` | 实数集 |
| `∅` | `\emptyset` | 空集 |
| 证毕 `■` | `\blacksquare` | 证明结束符 |
| `p≫0` | `p\gg 0` | 严格正价格向量 |
| 习题难度 `B`/`A`/`C` | `$^{\mathrm{B}}$` | 原书右上角难度标记，不用 `<sup>` |
