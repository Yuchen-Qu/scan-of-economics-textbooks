# agent.md — Varian《Intermediate Microeconomics: A Modern Approach》9th ed.（英文原版）

## 先读什么

1. 本文件 §2 红线 → §3 原件测绘 → §4 批次页区间表 → §6 每批流程 → §8 当前批指针。
2. 逐批页区间与包含小节以章开工时现场核定的边界表为准；进度结论只看 `README.md` 两张表；疑误明细只在 `errata.md`。

**规范基准**：scanned-book-to-markdown（2026-12-25 口径）；本文档按该口径编写，口径变更见 §9 变更记录。

> **当前批：90-02 已录（2026-12-27），Mathematical Appendix 后半 A.9–A.15（Absolute Values … Constrained Optimization，PDF p791 中–p795，书页 A6 中–A10）。** 全书 86 批全部收官；Answers、Index 不转录。

## 1. 项目身份

- 书名：*Intermediate Microeconomics: A Modern Approach*, Ninth Edition（Hal R. Varian, W. W. Norton & Company）
- 底本：`D:\Document\textbooks\微观经济学\中级微观经济学\英文教材\(Hal_R._Varian)_Intermediate_Microeconomics_A_Modern_Approach_9th_Edition.pdf`，825 页
- 交付：`markdown/0000-preface.md`、`markdown/NN01-chapterNN.md`（第 1–38 章）、`markdown/9000-math-appendix.md`；`images/chapterNN/`、`images/math-appendix/`
- 本册为单卷本，不设子书级；仓库内另有其中文译本《范里安·微观经济学现代观点》第 9 版，属另一分册，互不共用文件。
- 同目录另有底本 `(Hal_R._Varian)_Intermediate Microeconomics with Calculus_1st_Edition.pdf`，与本书无关，不录入本册。

## 2. 红线（本书专用）

1. **底本为原生排版电子版 PDF，带完整文字层（非纯扫描件）**：文字层可用于取词、定位标题、核对图注与逐页词覆盖；但公式、上下标、希腊字母、斜体强调、偏好符号（`≻`/`∼`/`≽`）、花体字母一律以渲染页目视为准，不许把 `get_text()` 结果直接当正文落盘。
2. **批次边界落在完整一级小节（§N.M）的完结点**：不按页数整除，不在小节中间截断；一批合并 **3–5 个完整小节**（章内按篇幅/页数在 3–5 内分组，同章各批尽量均衡），短单元（Summary、Review Questions、章末 Appendix）并入本章最后一批，不单独成批；批不跨章。
3. **原文照录**：英文不译、不删节、不改写、不改语序；原书连字符、破折号、弯引号、拼写照印；疑误只记 `errata.md`，正文不"改正"。
4. **公式与式号照原书**：行间式 `$$` 单行式，原书式号写 `\tag{}` 内；不改号、不重排。
5. **脚注就近落位**：正文裸 `[n]`，注块 `> **[Note n]**　…` 紧跟被注段；跨页脚注合并到所在节。
6. **图表分开处置**：曲线图/示意图按 `figN-M-slug.png` 入库（页内嵌原图 1:1 直裁、零增强、不加白边）；规整矩形数据表格转真 Markdown 表，复杂矩阵/支付框整框截图。**裁图口径（2026-12-25 拍板）**：图版外框线与框内图注散文（图号行＋说明句）一律甩出图外，成品只留图体（轴线、箭头、刻度、曲线、图内标签、面板标号）；图注由 md 图下斜体行单独承担，图内不再重复；面板浅蓝底属原书版式保留。
7. **临时件只进 `D:\Document\notes\_scan-tmp\Varian9\chNN\`**（pages/strips/crops/view/snap/misc 六个子目录）；仓库内只留 `markdown/`、`images/`、书级维护文档。
8. **不擅自提交**：只有用户明确说「提交和推送」才执行 git add/commit/push；其他书的未提交改动不纳入本册。

## 3. 原件测绘

| 项 | 实测 |
| --- | --- |
| PDF 页数 | 825 |
| 页面尺寸 | 正文页 612×792 pt（US Letter，单栏）；封面 p1 为 501.6×685.2 pt 整页 JPEG |
| 文字层 | 有，全书可抽取（总字符约 1.59M，仅 p1/p3/p7/p27 四页零文字）；结构清晰，非 OCR 噪声，但仍按红线 1 以像素为准 |
| 页码偏移（正文） | **书页 = PDF 页 − 27**（已抽 p29/51/121/301/501/701/785 复核：页眉数字与 PDF−27 吻合） |
| 前置页码 | 罗马数字：Contents p8–19（VII–XVIII）、Preface p20–26（XX–XXV）；p3/p7/p27 空白 |
| 后置页码 | 独立 A 系列：Mathematical Appendix p786–795（A1–A10）、Answers p796–815（A11–A30）、Index p816–825（A32–A40）；不适用 −27 偏移 |
| 书签 | 44 条，全部 level 1：Cover / Table of Contents / Preface / Chapter 1–38 / Mathematical Appendix / Answers / Index |
| 篇扉页 | 无（全书不分 PART，TOC 无篇条目） |
| 章末单元 | 每章结构：各编号小节 → **Summary** → **Review Questions**；无 References、无 Exercises。**19 个章末 Appendix**（ calculus 补充）：第 4、5、6、8、9、11、12、14、15、20、21、22、23、25、27、32、33、34、37 章；附录随所在章最后一批，不单独成批 |
| 小节总数 | 正文 **330 个编号小节**（Optima-Bold 标题字体逐章复核，与目录页一致）；Summary/Review Questions/附录不计小节号 |
| 图 | 正文图均为矢量线条（内容页无内嵌位图）；Figure/Table 编号与数量待各章开工按页核定 |
| 结构 | 前置 p1–27 ＋ 正文 38 章 p28–785（书页 1–758）＋ 数学附录 p786–795；Answers、Index 不转录 |

### 未编号单元处理口径（2026-12-25 用户拍板）

| 单元 | PDF 页 | 处理 |
| --- | --- | --- |
| 封面 p1、书名页 p2/p4、版权致谢 p5、题献 "To Carol" p6、空白 p3/p7 | 1–7 | 不转录 |
| Contents（目录） | 8–19 | 不转录（原书目录） |
| Preface（前言） | 20–26 | **转录**（`0000-preface.md`，无脚注） |
| Mathematical Appendix（数学附录） | 786–795 | **转录**（`9000-math-appendix.md`，A1–A10） |
| Answers（章末 Review Questions 选答） | 796–815 | 不转录 |
| Index（索引） | 816–825 | 不转录 |

## 4. 批次页区间表

**规则**（2026-12-25 用户拍板：**每批 3–5 个完整小节**，对齐中文版粒度）：一批合并本章内 3–5 个完整编号小节，分组时同章各批篇幅尽量均衡；Summary、Review Questions、章末 Appendix 并入本章最后一批，不单独成批；批不跨章。章内逐节 y 级边界表与逐批小节分组在每章开工时现场清点生成，本表小节数已按目录页＋Optima-Bold 标题字体逐章复核（合计 330 节），章开工仍需目视复核止点。

**总量**：正文 **83 批**（330 小节按 3–5 节/批分组，见下表「预估批数」列；章开工细表按实际篇幅在 3–5 内微调，批数可上下浮动）＋ 前言 **1 批**（00-01）＋ 数学附录 **2 批**（90-01、90-02，按 A.1–A.15 前后两半拆，开工核定）＝ **全书 86 批**。章末附录与小结/复习题已并入各章末批，不再另计批号。

| 批号（章内首批） | 章名 | 书页（印刷） | PDF 页 | 小节数 | 预估批数 | 章末附录 |
| --- | --- | --- | --- | --- | --- | --- |
| 01-01 | The Market | 1–19 | 28–46 | 11 | 3 | — |
| 02-01 | Budget Constraint | 20–32 | 47–59 | 7 | 2 | — |
| 03-01 | Preferences | 33–53 | 60–80 | 8 | 2 | — |
| 04-01 | Utility | 54–72 | 81–99 | 6 | 2 | ✓ |
| 05-01 | Choice | 73–94 | 100–121 | 6 | 2 | ✓ |
| 06-01 | Demand | 95–117 | 122–144 | 8 | 2 | ✓ |
| 07-01 | Revealed Preference | 118–135 | 145–162 | 9 | 2 | — |
| 08-01 | Slutsky Equation | 136–159 | 163–186 | 9 | 2 | ✓ |
| 09-01 | Buying and Selling | 160–181 | 187–208 | 9 | 2 | ✓ |
| 10-01 | Intertemporal Choice | 182–202 | 209–229 | 11 | 3 | ✓ |
| 11-01 | Asset Markets | 203–216 | 230–243 | 8 | 2 | ✓ |
| 12-01 | Uncertainty | 217–235 | 244–262 | 8 | 2 | ✓ |
| 13-01 | Risky Assets | 236–250 | 263–277 | 5 | 1 | — |
| 14-01 | Consumer's Surplus | 251–269 | 278–296 | 11 | 3 | ✓ |
| 15-01 | Market Demand | 270–291 | 297–318 | 11 | 3 | ✓ |
| 16-01 | Equilibrium | 292–314 | 319–341 | 9 | 1 | — |
| 17-01 | Measurement | 315–329 | 342–356 | 8 | 2 | — |
| 18-01 | Auctions | 330–349 | 357–376 | 10 | 2 | — |
| 19-01 | Technology | 350–362 | 377–389 | 10 | 2 | — |
| 20-01 | Profit Maximization | 363–381 | 390–408 | 12 | 3 | ✓ |
| 21-01 | Cost Minimization | 382–395 | 409–422 | 6 | 2 | ✓ |
| 22-01 | Cost Curves | 396–412 | 423–439 | 7 | 2 | ✓ |
| 23-01 | Firm Supply | 413–430 | 440–457 | 9 | 2 | ✓ |
| 24-01 | Industrial Supply | 431–456 | 458–483 | 11 | 3 | ✓ |
| 25-01 | Monopoly | 457–478 | 484–505 | 7 | 2 | ✓ |
| 26-01 | Monopoly Behavior | 479–502 | 506–529 | 8 | 2 | ✓ |
| 27-01 | Factor Markets | 503–514 | 530–541 | 4 | 1 | ✓ |
| 28-01 | Oligopoly | 515–539 | 542–566 | 5 | 3 | ✓ |
| 29-01 | Game Theory | 540–555 | 567–582 | 7 | 3 | — |
| 30-01 | Game Applications | 556–584 | 583–611 | 7 | 2 | — |
| 31-01 | Behavioral Economics | 585–600 | 612–627 | 5 | 1 | ✓ |
| 32-01 | Exchange | 601–609 | 628–636 | 4 | 3 | ✓ |
| 32-02 | Exchange | 609–615 | 636–642 | 5 | 1 | ✓ |
| 32-03 | Exchange | 615–627 | 643–654 | 8 | 4 | ✓ |
| 33-01 | Production | 628–634 | 655–661 | 5 | 4 | ✓ |
| 33-02 | Production | 634–641 | 661–668 | 5 | 4 | ✓ |
| 33-03 | Production | 641–649 | 668–676 | 4 | 2 | ✓ |
| 34-01 | Welfare | 650–654 | 677–682 | 2 | 0 | ✓ |
| 34-02 | Welfare | 655–658 | 682–685 | 3 | 2 | ✓ |
| 34-03 | Welfare | 659–662 | 686–689 | 1 | 1 | ✓ |
| 35-01 | Externalities | 663–668 | 690–696 | 2 | 2 | ✓ |
| 35-02 | Externalities | 669–677 | 696–705 | 3 | 1 | ✓ |
| 35-03 | Externalities | 678–685 | 705–712 | 2 | 1 | ✓ |
| 36-01 | Information Technology | 686–693 | 713–720 | 2 | 0 | ✓ |
| 36-02 | Information Technology | 693–699 | 720–726 | 3 | 1 | ✓ |
| 36-03 | Information Technology | 700–706 | 727–734 | 3 | 4 | ✓ |
| 36-04 | Information Technology | 707–712 | 733–739 | 2 | 0 | ✓ |
| 37-01 | Public Goods | 713–720 | 740–747 | 3 | 1 | ✓ |
| 37-02 | Public Goods | 720–727 | 747–754 | 4 | 2 | ✓ |
| 37-03 | Public Goods | 727–732 | 754–759 | 2 | 1 | ✓ |
| 37-04 | Public Goods | 732–736 | 759–763 | 2 | 0 | ✓ |
| 38-01 | Asymmetric Information | 737–741 | 764–768 | 2 | 1 | ✓ |
| 38-02 | Asymmetric Information | 741–745 | 768–772 | 3 | 0 | ✓ |
| 38-03 | Asymmetric Information | 745–749 | 772–776 | 1 | 0 | ✓ |
| 38-04 | Asymmetric Information | 749–754 | 776–781 | 1 | 0 | ✓ |
| 38-05 | Asymmetric Information | 754–758 | 781–785 | 1 | 0 | ✓ |

补充单元（不在上表连续编号内；编号为罗马/A 系列，不参与正文连续页码对账）：

| 批号 | 单元 | 后置编号 | PDF 页 | 状态 |
| --- | --- | --- | --- | --- |
| 00-01 | Preface | 罗马 XX–XXV | 20–26 | 已录（2026-12-25） |
| 90-01 | Mathematical Appendix（前半：A.1 Functions … A.8 Slopes and Intercepts） | A1–A6（顶） | 786–791（顶） | 已录（2026-12-27） |
| 90-02 | Mathematical Appendix（后半：A.9 Absolute Values … A.15 Constrained Optimization） | A6（中）–A10 | 791（中）–795 | 已录（2026-12-27） |

### 逐批记录

#### 00-01　Preface（PDF p20–26，罗马 XX–XXV）

- **状态**：已完成；成品 `markdown/0000-preface.md`，91 行，0 个 `$$` 块，1 图（`images/chapter00/fig00-1-chapter-map.png`，章节依赖关系图），0 表，0 脚注。
- **内容**：5 个小标题（There Are Many Paths to Economic Enlightenment／Changes for the Ninth Edition／The Test Bank and Workbook／The Production of the Book／Acknowledgments）；末页右对齐署名 Berkeley, California / December 2013。
- **自查**：`page_check.py` 7 页缺 0、白 0；`audit_md.py` PASS（未命中项均为行末断词碎片与裁图内的方框标签，非漏段）；`check_figure_edges.py` EDGE-CHECK OK（切字 0、灰带 0）。
- **备注**：英文本前言无脚注；依赖关系图为矢量绘制，由 p22 渲染窗口裁出；网址按链接形态落盘。

#### 01-01　The Market（导语 ＋ 1.1–1.4，PDF p28–p34 顶部，书页 1–6）

- **状态**：已完成；成品 `markdown/0101-chapter01.md`（本批落首段，后续 01-02/01-03 追加），88 行，0 个 `$$` 块，3 图（`fig1-1-demand-step.png`、`fig1-2-demand-smooth.png`、`fig1-3-short-run-supply.png`，p32/p33/p34 矢量重裁，保留原书浅蓝图版底色），0 表，0 脚注。
- **内容**：章首导语；1.1 Constructing a Model；1.2 Optimization and Equilibrium（The optimization principle／The equilibrium principle 两条加粗原则）；1.3 The Demand Curve；1.4 The Supply Curve。止于 1.5 Market Equilibrium 标题前。
- **强调**：加粗术语 models、exogenous variable、endogenous variable、reservation price（首现）、demand curve（首现）、competitive market、supply curve；斜体 begin、example、almost、equilibrium、willing、third；行内数学 $p$、$p^*$、$p_h$、$p_l$。
- **自查**：`page_check.py` p28–34 缺 0、白 0；`audit_md.py` PASS（未命中项均为行末断词碎片；p34 未命中词属 01-02 范围）；`check_figure_edges.py` EDGE-CHECK OK（切字 0、灰带 0）；三图 1:1 目视坐标轴、轴标签、图内标签齐全，无图注块与右侧 Figure 标签残留。
- **备注**：本章三批划分——01-01 导语＋1.1–1.4（图 1.1–1.3）；01-02 1.5–1.8（p34→p41，图 1.4–1.7）；01-03 1.9–1.11＋Summary＋Review Questions（p42→p46，无图）。

#### 01-02　The Market（1.5–1.8，PDF p34→p42 顶部，书页 7–14）

- **状态**：已完成；成品 `markdown/0101-chapter01.md` 追加至 198 行，本批 4 图（`fig1-4-equilibrium.png`、`fig1-5-increasing-supply.png`、`fig1-6-condominiums.png`、`fig1-7-revenue-box.png`，p35/p36/p37/p40 矢量重裁，保留浅蓝图版底色），0 表，0 脚注，0 个 `$$` 块。
- **内容**：1.5 Market Equilibrium；1.6 Comparative Statics；1.7 Other Ways to Allocate Apartments（三个 ### 子标题：The Discriminating Monopolist／The Ordinary Monopolist／Rent Control）；1.8 Which Way Is Best?（四条项目符号清单）。止于 1.9 Pareto Efficiency 标题前。
- **强调**：加粗术语 equilibrium price、comparative statics、monopoly、discriminating monopolist、excess demand；斜体 equilibrium、demand for apartments、all、exactly the same people will get the apartments as in the case of the market solution、pay、not to rent all of the apartments、who end up getting the apartments、worse off、and、all；行内数学 $p$、$p^*$、$p < p^*$、$D(p)$、$pD(p)$、$\hat p$、$p_{\max}$。
- **自查**：`page_check.py` p34–41 缺 0、白 0；`audit_md.py` PASS（未命中项均为行末断词碎片；p42 未命中词属 01-03 范围）；`check_figure_edges.py` EDGE-CHECK OK（7 张，切字 0、灰带 0）；四图 1:1 目视坐标轴、轴标签、图内标签齐全，无图注块与右侧 Figure 标签残留。
- **备注**：1.8 续文落在 p42 顶部（两条讨论消费者/房东处境的段落），止于 1.9 标题前；p42 脚注 1（Pareto 署名注）挂在 1.9 首段，归 01-03 转录。

#### 01-03　The Market（1.9–1.11 ＋ Summary ＋ Review Questions，PDF p42→p46，书页 15–19）

- **状态**：已完成；成品 `markdown/0101-chapter01.md` 追加至 263 行，本批 0 图，0 表，1 脚注（Note 1，Pareto 署名注），0 个 `$$` 块。
- **内容**：1.9 Pareto Efficiency；1.10 Comparing Ways to Allocate Apartments；1.11 Equilibrium in the Long Run；Summary（5 条）；Review Questions（8 题）。章末无 References/Exercises。
- **强调**：加粗 Pareto improvement、Pareto inefficient、Pareto efficient（1.9）、Pareto improvement（1.10 普通垄断者段）、short run、long run（1.11）；斜体 efficiency、any positive price、$S$（两处）、$p^*$；行内数学 $S$、$p^*$、$D(p) = 100 - 2p$（Q7）。
- **自查**：`page_check.py` p42–46 缺 0、白 0；`audit_md.py` PASS（脚注标记 [1] 与定义 [1] 双向匹配；7 张图引用全解析；未命中项均为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（7 张，切字 0、灰带 0）；抽 p42/p44/p46 页脚 = PDF−27（15/17/19）。
- **备注**：本批无新插图；脚注 1 挂在 1.9 首段 “Pareto efficiency or economic efficiency.” 之后，注块紧跟被注段。

#### 02-01　Budget Constraint（2.1–2.4，PDF p47→p53 顶部，书页 20–26）

- **状态**：已完成；成品 `markdown/0201-chapter02.md`，111 行，3 图（`fig2-1-budget-set.png`、`fig2-2-income-shift.png`、`fig2-3-price-tilt.png`，p49/p51/p52 矢量重裁，保留浅蓝图版底色），1 脚注（Note 1，Δ 读音注），0 表，4 个编号式（2.1–2.4）＋ 7 个无编号式。
- **内容**：章首导语；2.1 The Budget Constraint；2.2 Two Goods Are Often Enough；2.3 Properties of the Budget Set；2.4 How the Budget Line Changes。止于 2.5 The Numeraire 标题前；p53 顶部两段仍属 2.4 续文，已并入本批。
- **强调**：加粗 budget constraint、consumption bundle、budget set、composite good、budget line、opportunity cost；斜体 affordable、parallel shift outward；行内数学 $(x_1,x_2)$、$X$、$(p_1,p_2)$、$m$、$p_1x_1$、$p_2x_2$、$p_2=1$、$m/p_2$、$m/p_1$、$\Delta x_1$、$\Delta x_2$、$\Delta x_2/\Delta x_1$、$p_1/p_2$、$t$。
- **自查**：`page_check.py` p47–59 缺 0、白 0；`audit_md.py` PASS（脚注标记 [1] 与定义 [1] 双向匹配；3 张图引用全解析；公式块单行 `$$…$$`；未命中项均为行末断词碎片，p53 未命中词属 02-02 范围）；`check_figure_edges.py` EDGE-CHECK OK（3 张，切字 0、灰带 0）；抽 p47/p49/p53 页脚 = PDF−27（20/22/26）。
- **备注**：本章 2 批划分已经弹窗拍板：02-01 收 2.1–2.4，02-02 收 2.5–2.7＋Summary＋Review Questions；执行方式手动逐批。
#### 02-02　Budget Constraint（2.5–2.7 ＋ Summary ＋ Review Questions，PDF p53→p59，书页 26–32）

- **状态**：已完成；成品 `markdown/0201-chapter02.md` 追加至 218 行，本批 3 图（`fig2-4-rationing.png`、`fig2-5-two-tier-tax.png`、`fig2-6-food-stamps.png`，p55/p56/p57 矢量重裁；图 2.6 为 A/B 双面板合并一幅），3 脚注（Note 2 τ 读音、Note 3 σ 读音、Note 4 Food Stamps 署名注），0 表，3 个无编号式（2.5 numeraire 三条）。
- **内容**：2.5 The Numeraire；2.6 Taxes, Subsidies, and Rationing（quantity tax／value tax／ad valorem／subsidy／quantity subsidy／lump-sum；rationing 斜体；### EXAMPLE: The Food Stamp Program）；2.7 Budget Line Changes；Summary（4 条）；Review Questions（7 题）。章末无 References/Exercises。
- **强调**：加粗 numeraire、quantity tax、value tax、ad valorem、subsidy、quantity subsidy、lump-sum；斜体 rationing、gives；行内数学 $\bar{x}_1$、$-p_1/p_2$、$-(p_1+t)/p_2$、$\tau$、$\sigma$、$s$、$u$、$t$。
- **自查**：`page_check.py` p53–59 缺 0、白 0；`audit_md.py` PASS（脚注标记 [1, 2, 3, 4] 与定义双向匹配；6 张图引用全解析；公式块单行 `$$…$$`；未命中项均为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0）；抽 p53/p56/p59 页脚 = PDF−27（26/29/32）。
- **备注**：图 2.6 A/B 双面板整图一幅；食品券例数字 $153/$25/$83、$1.84/$6.12、84%、−.16、$200 均照录；脚注 2/3 为希腊字母读音注，注块紧跟被注段。
#### 03-01　Preferences（3.1–3.4，PDF p60→p72 顶部，书页 33–45）

- **状态**：已完成；成品 `markdown/0301-chapter03.md`，163 行，8 图（`fig3-1-weakly-preferred-set.png`、`fig3-2-curves-cannot-cross.png`、`fig3-3-perfect-substitutes.png`、`fig3-4-perfect-complements.png`、`fig3-5-bads.png`、`fig3-6-neutrals.png`、`fig3-7-satiation.png`、`fig3-8-discrete-goods.png`），1 脚注（Note 1，anchovies 设问注），0 表，0 编号式。
- **内容**：章首导语；3.1 Consumer Preferences（$\succ$／$\sim$／$\succeq$ 三种偏好关系）；3.2 Assumptions about Preferences（Complete／Reflexive／Transitive 三公理）；3.3 Indifference Curves；3.4 Examples of Preferences（Perfect Substitutes／Perfect Complements／Bads／Neutrals／Satiation／Discrete Goods 六个子标题）。止于 3.5 Well-Behaved Preferences 标题前；图 3.8 板在 p72 顶部，仍归本批。
- **强调**：加粗 consumption bundles、strictly preferred、strictly prefers、indifferent、weakly prefers、Complete／Reflexive／Transitive、indifference curves、weakly preferred set、indifference curve、perfect substitutes、Perfect complements、bad、neutral good、satiation、bliss、discrete good；斜体 behavior、not、necessarily、change、constant、pairs、pair、choose、less，及 3.3 末句“indifference curves representing distinct levels of preference cannot cross.”；行内数学 $(x_1,x_2)$、$(y_1,y_2)$、$\succ$、$\sim$、$\succeq$、$\Delta x_1$、$\Delta x_2$、$(\bar{x}_1,\bar{x}_2)$。
- **自查**：`page_check.py` p60–80 缺 0、白 0；`audit_md.py` PASS（8 张图引用全解析；脚注 [1] 双向匹配；未命中项为行末断词碎片与图内标签，p72 未命中词属 03-02 范围）；`check_figure_edges.py` EDGE-CHECK OK（8 张，切字 0、灰带 0）；抽 p61/p66/p72 页脚 = PDF−27（34/39/45）。
- **备注**：本章 2 批划分——03-01 收 3.1–3.4，03-02 收 3.5–3.8＋Summary＋Review Questions；执行方式手动逐批。

#### 03-02　Preferences（3.5–3.8 ＋ Summary ＋ Review Questions，PDF p71 底部→p80，书页 45–53）

- **状态**：已完成；成品 `markdown/0301-chapter03.md` 追加至 270 行，本批 4 图（`fig3-9-monotonic-preferences.png`、`fig3-10-various-kinds-of-preferences.png`、`fig3-11-mrs.png`、`fig3-12-trading-exchange-rate.png`，p73/p74/p76/p77 矢量重裁，保留浅蓝图版底色；图 3.10 为 A/B/C 三面板整图一幅），0 表，沿用 03-01 的 Note 1，2 个无编号式。
- **内容**：3.5 Well-Behaved Preferences（monotonicity／convexity／strict convexity）；3.6 The Marginal Rate of Substitution；3.7 Other Interpretations of the MRS；3.8 Behavior of the MRS；Summary（4 条）；Review Questions（11 题）。章末无 References/Exercises。
- **强调**：加粗 well-behaved indifference curves、monotonicity、convex set、strict convexity、marginal rate of substitution (MRS)、marginal willingness to pay、diminishing marginal rate of substitution；斜体 goods、before、still is、negative、indifferent、any、monthly、strictly、rate、marginal、slope、crosses、willing、have；行内数学 $(x_1,x_2)$、$(y_1,y_2)$、$\succ$、$\sim$、$\succeq$、$\Delta x_1$、$\Delta x_2$、$\Delta x_2/\Delta x_1$、$t$、$E$、$-E$、$-1$、$x_1$。
- **自查**：`audit_md.py` PASS（12 张图引用全解析；`$$` 成对单行式；脚注 [1] 双向匹配；未命中项为行末断词碎片与图内标签）；`check_figure_edges.py` EDGE-CHECK OK（12 张，切字 0、灰带 0）；抽 p73/p76/p80 页脚 = PDF−27（46/49/53）。
- **备注**：原书两处疑误登记 `errata.md`——p75 “indifferences curves”、p79 缺连词 as；图 3.8 面板 B “preferrred” 拼写照印（03-01 已裁图，一并登记体例异常组）。第 3 章 12 图全部收官。

#### 04-01　Utility（导语 ＋ 4.1–4.3，PDF p81→p92 顶部，书页 54–65）

- **状态**：已完成；成品 `markdown/0401-chapter04.md` 前半，213 行，5 图（`fig4-1-monotonic-transformation.png`、`fig4-2-labeling-from-indifference-curves.png`、`fig4-3-indifference-curves-x1x2.png`、`fig4-4-quasilinear-preferences.png`、`fig4-5-cobb-douglas.png`，p83/p86/p87/p90/p91 矢量重裁，保留浅蓝图版底色；图 4.1、4.5 为 A/B 双面板整图一幅），1 表（Table 4.1 三种效用赋值，GFM 管道表），2 脚注（Note 1 正/负单调变换术语注、Note 2 Douglas/Cobb 署名注），21 个无编号式。
- **内容**：章首导语（效用从幸福度量改述为偏好排序）；utility function 定义、ordinal utility、monotonic transformation 与三条 numbered statements、原则句斜体；4.1 Cardinal Utility；4.2 Constructing a Utility Function；4.3 Some Examples of Utility Functions（### EXAMPLE: Indifference Curves from Utility／Perfect Substitutes／Perfect Complements／Quasilinear Preferences／Cobb-Douglas Preferences 五个非编号子标题）；p92 顶部 Cobb-Douglas 两种单调变换举例（对数表示、指数归一 $a=c/(c+d)$）并入本批。止于 4.4 Marginal Utility 标题前。
- **强调**：加粗 consumer preferences、utility function、ordinal utility、monotonic transformation、cardinal utility、level set、perfect substitutes 系、perfect complements 系、quasilinear utility、Cobb-Douglas；斜体 way to describe preferences、orders、ranks、any、preferences、square、two、twice、vertical translates、pairs、well-behaved；行内数学 $(x_1,x_2)$、$(y_1,y_2)$、$\succ$、$u(x_1,x_2)$、$f(u)$、$u_1>u_2$、$\Delta f/\Delta u$、$\min\{x_1,x_2\}$、$\sqrt{x_1}$、$\ln x_1$、$x_1^c x_2^d$。
- **自查**：`page_check.py` p81–99 缺 0、白 0；`audit_md.py` PASS（5 张图引用全解析；脚注 [1, 2] 双向匹配；`$$` 成对单行式；未命中项为行末断词碎片与图内标签）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0）；抽 p82 页眉 UTILITY 55 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——04-01 收导语＋4.1–4.3（含 p92 顶部变换举例），04-02 收 4.4 Marginal Utility／4.5 Marginal Utility and MRS／4.6 Utility for Commuting ＋ Summary ＋ Review Questions ＋ Appendix（Cobb-Douglas Preferences 推导）；执行方式手动逐批。

#### 04-02　Utility（4.4–4.6 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p92→p99，书页 65–72）

- **状态**：已完成；成品 `markdown/0401-chapter04.md` 追加至 407 行，本批 0 新图，0 表，2 脚注（Note 3 微积分处理注、Note 4 Domenich-McFadden 书名与诺贝尔奖注），2 个编号式（4.1 MRS、4.2 通勤效用函数）＋ 23 个无编号式。
- **内容**：4.4 Marginal Utility（$MU_1$、$MU_2$ 定义与 $\Delta U=MU_i\Delta x_i$）；4.5 Marginal Utility and MRS（$MU_1\Delta x_1+MU_2\Delta x_2=\Delta U=0$，式 4.1 $MRS=\Delta x_2/\Delta x_1=-MU_1/MU_2$，单调变换下比值不变）；4.6 Utility for Commuting（线性特征效用 $U=\sum\beta_i x_i$，式 4.2 $U(TW,TT,C)=-0.147TW-0.0411TT-2.24C$，93% 样本拟合，通勤时间估值 $0.0183/\$1.10$ 每小时、$\$2.85$ 工资对照、$\$0.37$ 赎 20 分钟）；Summary（3 条）；Review Questions（7 题）；Appendix（偏导边际效用、微分法与隐函数法两种 MRS 推导、链法则下 $\partial f/\partial u$ 约去；### EXAMPLE: Cobb-Douglas Preferences 对数表示与指数表示两种 MRS）。
- **强调**：加粗 marginal utility、ratio；斜体 less、ranks、ratio、value、partial；行内数学 $MU_1$、$MU_2$、$\Delta U$、$\Delta x_i$、$MRS$、$\beta_i$、$TW/TT/C$、$\partial u/\partial x_i$、$dx_i$、$x_2(x_1)$、$v=f(u)$。
- **自查**：`page_check.py` p81–99 缺 0、白 0（19 页）；`audit_md.py` PASS（5 张图引用全解析；脚注 [1, 2, 3, 4] 双向匹配；`$$` 成对单行式；2 个 `\tag`；未命中项为行末断词碎片与图内标签）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0）；抽 p92/p95/p99 页眉 65/68/72 = PDF−27 复核偏移。
- **备注**：原书一处主谓不一致登记 `errata.md`（p92 “that make the exponents sum to 1”，照印）；第 4 章 5 图全部收官，无新插图。

#### 05-01　Choice（导语 ＋ 5.1–5.3，PDF p100→p110 顶部，书页 73–83）

- **状态**：已完成；成品 `markdown/0501-chapter05.md`，147 行，8 图（`fig5-1-optimal-choice.png`、`fig5-2-kinky-tastes.png`、`fig5-3-boundary-optimum.png`、`fig5-4-more-than-one-tangency.png`、`fig5-5-perfect-substitutes.png`、`fig5-6-perfect-complements.png`、`fig5-7-discrete-goods.png`、`fig5-8-concave-preferences.png`，p101/p102/p103/p104/p106/p107/p108/p109 矢量重裁，保留浅蓝图版底色；图 5.7 为 A/B 双面板整图一幅），0 表，2 脚注（Note 1 kinky tastes 设问注、Note 2 互补品玩笑注），18 个无编号式，0 编号式。
- **内容**：章首导语（预算集＋偏好理论合成最优选择）；5.1 Optimal Choice（切点条件、kink 例外、边界/内部最优、凸偏好下切点充分性、MRS＝价格比）；5.2 Consumer Demand（demanded bundle、demand function 定义）；5.3 Some Examples（Perfect Substitutes／Perfect Complements／Neutrals and Bads／Discrete Goods／Concave Preferences／Cobb-Douglas Preferences 六个非编号子标题）。止于 5.4 Estimating Utility Functions 标题前。
- **强调**：加粗 optimal choice、boundary optimum、interior optimum、demanded bundle、demand function；斜体 above、beneath、strictly；行内数学 $(x_1^*,x_2^*)$、$-p_1/p_2$、$\Delta x_2/\Delta x_1$、$x_1(p_1,p_2,m)$、$x_2(p_1,p_2,m)$、$u(x_1,x_2)=x_1^c x_2^d$、$\min\{x_1,x_2\}$ 等。
- **自查**：`page_check.py` p100–121 缺 0、白 0（22 页）；`audit_md.py` PASS（8 张图引用全解析；脚注 [1, 2] 双向匹配；`$$` 成对单行式；未命中项为行末断词碎片，p110 未命中词属 05-02 范围）；`check_figure_edges.py` EDGE-CHECK OK（8 张，切字 0、灰带 0）；抽 p101/p105/p108 页眉 74/78/81 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——05-01 收导语＋5.1–5.3（图 5.1–5.8），05-02 收 5.4 Estimating Utility Functions／5.5 Implications of the MRS Condition／5.6 Choosing Taxes ＋ Summary ＋ Review Questions ＋ Appendix（含 Table 5.1、Fig 5.9、编号式 5.1/5.2、Note 3）；执行方式手动逐批。本批无新疑误登记。

#### 05-02　Choice（5.4–5.6 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p110 底部→p121，书页 83–94）

- **状态**：已完成；成品 `markdown/0501-chapter05.md` 追加至 469 行，本批 1 新图（`fig5-9-income-vs-quantity-tax.png`，p115 矢量重裁，保留浅蓝图版底色），1 表（Table 5.1 七种年份观测，GFM 管道表），1 脚注（Note 3 λ 读音注），8 个编号式（5.1–5.8）＋ 其余无编号式。
- **内容**：5.4 Estimating Utility Functions（支出份额 $s_1=p_1x_1/m$、$s_2=p_2x_2/m$，Cobb-Douglas $x_1^{1/4}x_2^{3/4}$ 拟合，政策改变后需求束 $x_1=25$、$x_2=50$、效用 ≈42）；5.5 Implications of the MRS Condition（同一价格下内部解的消费者 MRS 相同；黄油牛奶机器正反两例）；5.6 Choosing Taxes（quantity tax／income tax 对照，式 5.1/5.2 预算约束与收入 $R^*=tx_1^*$，收入税过 $(x_1^*,x_2^*)$ 且预算线切穿无差异曲线，收入税优于从量税；三条局限）；Summary（4 条）；Review Questions（6 题）；Appendix（MRS 条件＋预算约束两式两未知；消去法与约束最优化；式 5.3–5.8；Lagrange multipliers／Lagrangian；### EXAMPLE: Cobb-Douglas Demand Functions 三种解法：MRS 条件＋预算约束、消去法、Lagrange 法）。
- **强调**：加粗 quantity tax、income tax、Lagrange multipliers、Lagrange multiplier、Cobb-Douglas utility function；斜体 one、total、affordable、uniform（两处）、know、unconstrained、Lagrangian；行内数学 $R^*$、$p_1x_1+p_2x_2=m$、$\lambda$、$\partial u/\partial x_i$、$x_2(x_1)$、$\ln u$ 等。
- **自查**：`page_check.py` p110–121 缺 0、白 0（12 页）；`audit_md.py` PASS（9 张图引用全解析；脚注 [1, 2, 3] 双向匹配；`$$` 成对单行式；8 个 `\tag`；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（9 张，切字 0、灰带 0）；抽 p111/p115/p121 页眉 84/88/94 = PDF−27 复核偏移。
- **备注**：第 5 章 9 图全部收官；Table 5.1 表题在表上方加粗照原书位置；本批无新疑误登记。

#### 06-01　Demand（导语 ＋ 6.1–6.4，PDF p122→p133 顶部，书页 95–106）

- **状态**：已完成；成品 `markdown/0601-chapter06.md`，130 行，10 图（`fig6-1-normal-goods.png`、`fig6-2-inferior-good.png`、`fig6-3-income-offer-engel.png`、`fig6-4-perfect-substitutes.png`、`fig6-5-perfect-complements.png`、`fig6-6-cobb-douglas.png`、`fig6-7-homothetic-preferences.png`、`fig6-8-quasilinear-preferences.png`、`fig6-9-ordinary-good.png`、`fig6-10-giffen-good.png`，p124/p125×2/p126/p127/p128/p129/p130/p131/p132 矢量重裁，保留浅蓝图版底色；图 6.3–6.8 为 A/B 双面板整图一幅），0 表，0 脚注，0 编号式。
- **内容**：章首导语（demand functions、comparative statics 两术语）；6.1 Normal and Inferior Goods（normal goods／inferior good，$\Delta x_1/\Delta m>0$）；6.2 Income Offer Curves and Engel Curves（income offer curve／income expansion path／Engel curve）；6.3 Some Examples（Perfect Substitutes／Perfect Complements／Cobb-Douglas Preferences／Homothetic Preferences／Quasilinear Preferences 五个 ### 子标题；luxury good／necessary good／homothetic preferences）；6.4 Ordinary Goods and Giffen Goods（Giffen good，gruel/milk 例）。止于 6.5 标题前；p133 顶部两段（inferior/Giffen 关联、consumer theory restrictions）归 6.4 收尾。
- **强调**：加粗 demand functions、comparative statics、normal goods、inferior good、income offer curve、income expansion path、Engel curve、luxury good、necessary good、homothetic preferences、Giffen good；斜体 possibility、reduction、linear、ratio、like、money income、any；行内数学 $x_1(p_1,p_2,m)$、$\Delta x_1/\Delta m$、$x_1=m/p_1$、$p_1+p_2$、$p_1/a$、$(x_1^*,x_2^*)$、$t>0$ 等。
- **自查**：`page_check.py` p122–144 缺 0、白 0（23 页）；`audit_md.py` PASS（10 张图引用全解析；`$$` 成对单行式；未命中项为行末断词碎片、图内标签与 06-02 范围词）；`check_figure_edges.py` EDGE-CHECK OK（10 张，切字 0、灰带 0）；抽 p122/p126/p133 页眉 95/99/106 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——06-01 收导语＋6.1–6.4（图 6.1–6.10），06-02 收 6.5–6.8＋Summary＋Review Questions＋Appendix（图 6.11–6.15、Note 1、编号式 6.1–6.4）；执行方式手动逐批。本批无新疑误登记。

#### 06-02　Demand（6.5–6.8 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p133→p144，书页 106–117）

- **状态**：已完成；成品 `markdown/0601-chapter06.md` 追加至 383 行，本批 5 图（`fig6-11-price-offer-demand.png`、`fig6-12-perfect-substitutes.png`、`fig6-13-perfect-complements.png`、`fig6-14-discrete-good.png`、`fig6-15-inverse-demand.png`，p133/p135×2/p136/p140 矢量重裁，保留浅蓝图版底色；图 6.11–6.14 为 A/B 双面板整图一幅），0 表，1 脚注（Note 1，reservation price 拍卖市场由来注），4 个编号式（6.1–6.4）＋ 其余无编号式。
- **内容**：6.5 The Price Offer Curve and the Demand Curve（price offer curve／demand curve，$\Delta x_1/\Delta p_1<0$）；6.6 Some Examples（Perfect Substitutes／Perfect Complements／A Discrete Good 三个 ### 子标题；reservation price、式 6.1/6.2、quasilinear 式 6.3 $r_1=v(1)$、$r_2=v(2)-v(1)$、$r_3=v(3)-v(2)$、$r_6\ge p\ge r_7$ 推导）；6.7 Substitutes and Complements（$\Delta x_1/\Delta p_2>0$ 替代、$<0$ 互补；gross substitutes／gross complements）；6.8 The Inverse Demand Function（$|MRS|=p_1/p_2$，式 6.4 $p_1=p_2|MRS|$，边际支付意愿）；Summary（5 条）；Review Questions（8 题）；Appendix（quasilinear 最优化推导、$\ln x_1+x_2$ 例、$x_2$ 分段函数）。
- **强调**：加粗 price offer curve、demand curve、reservation price、substitute、complement、gross substitutes、gross complements、inverse demand function；斜体 opposite、perfect substitutes、perfect complements、usually、substitutes；行内数学 $p_2^*$、$m/p_1$、$x_1=m/(p_1+p_2)$、$r_1,r_2,r_3,r_6,r_7$、$v(x_1)$、$x_1=am/p_1$、$p_1=am/x_1$、$v'(x_1^*)$、$\ln x_1$、$x_2=m/p_2-1$。
- **自查**：`audit_md.py` PASS（15 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对单行式；4 个 `\tag`；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（15 张，切字 0、灰带 0）；抽 p133/p136/p144 页眉 106/109/117 = PDF−27 复核偏移。
- **备注**：第 6 章 15 图全部收官；本批无新疑误登记。

#### 07-01　Revealed Preference（导语 ＋ 7.1–7.4，PDF p145→p152 顶部，书页 118–125）

- **状态**：已完成；成品 `markdown/0701-chapter07.md`，116 行，4 图（`fig7-1-revealed-preference.png`、`fig7-2-indirect-revealed-preference.png`、`fig7-3-trapping-indifference-curve.png`、`fig7-4-warp-violation.png`，p146/p149/p150/p152 矢量重裁，保留浅蓝图版底色），0 表，1 脚注（Note 1，WARPed 玩笑注），0 编号式。
- **内容**：章首导语（偏好稳定的 maintained hypothesis）；7.1 The Idea of Revealed Preference（directly revealed preferred，预算约束／等式／不等式三式）；7.2 From Revealed Preference to Preference（Principle of Revealed Preference、transitivity、indirectly revealed preferred）；7.3 Recovering Preferences（convex／monotonic 假设下 trapping the indifference curve）；7.4 The Weak Axiom of Revealed Preference（WARP 公理表述、双向不可同时被显示偏好）。止于 7.5 Checking WARP 标题前。
- **强调**：加粗 directly revealed preferred、indirectly revealed preferred、revealed preferred、Weak Axiom of Revealed Preference (WARP)；斜体 unique、optimal、actually、could have been、preference；行内数学 $(x_1,x_2)$、$(y_1,y_2)$、$(z_1,z_2)$、$(p_1,p_2)$、$(q_1,q_2)$、$m$、$\succ$。
- **自查**：`page_check.py` p145–162 缺 0、白 0（18 页）；`audit_md.py` PASS（4 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对单行式；未命中项为行末断词碎片与 07-02 范围标题/词）；`check_figure_edges.py` EDGE-CHECK OK（4 张，切字 0、灰带 0）；抽 p146/p149/p152 页眉 119/122/125 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——07-01 收导语＋7.1–7.4（图 7.1–7.4），07-02 收 7.5–7.9＋Summary＋Review Questions（图 7.5–7.6、Table 7.1–7.3）；执行方式手动逐批。本批无新疑误登记。

#### 07-02　Revealed Preference（7.5–7.9 ＋ Summary ＋ Review Questions，PDF p152 中部→p162，书页 125–135）

- **状态**：已完成；成品 `markdown/0701-chapter07.md` 追加至 314 行，本批 2 图（`fig7-5-satisfying-warp.png`、`fig7-6-social-security.png`，p153/p161 矢量重裁，保留浅蓝图版底色），3 表（Table 7.1 Some consumption data、Table 7.2 Cost of each bundle at each set of prices、Table 7.3 How to check SARP，均为规整矩形网格，走 GFM 管道表），0 脚注，0 编号式。
- **内容**：7.5 Checking WARP (Optional)（$t^{th}$ 观测记号、Table 7.1/7.2 逐对核验、双向星号即 WARP 违规）；7.6 The Strong Axiom of Revealed Preference（SARP 公理表述、传递性、SARP 为最优化行为的必要且充分条件）；7.7 How to Check SARP (Optional)（Table 7.3、直接显示偏好链、括号星号表间接显示偏好、SARP 双向星号检验、家庭/非营利机构类比）；7.8 Index Numbers（数量指数 $I_q$、Paasche $P_q$、Laspeyres $L_q$、指数大小对福利的揭示偏好判定）；7.9 Price Indices（价格指数 $I_p$、Paasche $P_p$、Laspeyres $L_p$、支出指数 $M$，价格指数与支出指数比较判福利）；EXAMPLE: Indexing Social Security Payments（Fig 7.6，基年束被新预算线切穿无差异曲线，退休者通常优于基年）；Summary（4 条）；Review Questions（5 题）。
- **强调**：加粗 Laspeyres、Paasche、Paasche quantity index、Laspeyres quantity index、Paasche price index、Laspeyres price index、indexing；斜体 directly、indirectly、necessary、sufficient、could have；行内数学 $p_1^t,p_2^t,x_1^t,x_2^t,p_1^b,p_2^b,x_1^b,x_2^b$、$w_1,w_2$、$I_q,P_q,L_q,I_p,P_p,L_p,M$、$st$、$\succ$。
- **自查**：`audit_md.py` PASS（6 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对单行式；3 张表结构校验通过；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0）；抽 p153/p156/p161/p162 页眉 126/129/134/135 = PDF−27 复核偏移。
- **备注**：第 7 章 6 图 3 表全部收官；两个 Optional 小节（7.5、7.7）随批转录未跳过；本批无新疑误登记。

#### 08-01　Slutsky Equation（导语 ＋ 8.1–8.5，PDF p163→p173，书页 136–146）

- **状态**：已完成；成品 `markdown/0801-chapter08.md`，234 行，3 图（`fig8-1-pivot-and-shift.png`、`fig8-2-substitution-and-income-effect.png`、`fig8-3-inferior-goods.png`，p165/p167/p172 矢量重裁，保留浅蓝图版底色；Fig 8.3 为 A/B 双面板，保留 Panel A The Giffen case、Panel B Non-Giffen inferior good 标签），0 表，1 脚注（Note 1，Eugen Slutsky 生平注），3 编号式（式 8.1、8.2、8.3）。
- **内容**：章首导语（Giffen good、工资上升减少劳动、卖苹果家庭例子）；8.1 The Substitution Effect（pivot-shift 两步分解、$m'=p_1'x_1+p_2x_2$、$m'-m=x_1[p_1'-p_1]$、式 8.1 $\Delta m=x_1\Delta p_1$、糖果棒 20 支/50 分例子、替代效应 $\Delta x_1^s$、compensated demand；EXAMPLE: Calculating the Substitution Effect，牛奶需求 $x_1=10+m/(10p_1)$，$120/周、$3/夸脱→14 夸脱，降价 $2 后 16，$m'=106$，替代效应 1.3）；8.2 The Income Effect（$\Delta x_1^n=x_1(p_1',m)-x_1(p_1',m')$，正常品/劣等品方向；EXAMPLE: Calculating the Income Effect，收入效应 0.7，牛奶为正常品）；8.3 Sign of the Substitution Effect（替代效应非负、与价格反向，证明由显示偏好给出）；8.4 The Total Change in Demand（$\Delta x_1$、Slutsky identity，脚注 1；正常品两效应同向、劣等品收入效应可压过替代效应成 Giffen good；两组符号行（−)(−)(−) 与 (?)(−)(+)）；8.5 Rates of Change（$\Delta x_1^m=-\Delta x_1^n$、式 8.2、式 8.3 变化率形式 Slutsky identity）。止于 8.6 The Law of Demand 标题前。
- **强调**：加粗 Giffen good、substitution effect、income effect、compensated demand、Slutsky identity；斜体 relative、original、new、decreases、identically、very；行内数学 $(x_1,x_2)$、$(p_1,p_2)$、$(p_1',p_2,m')$、$\Delta p_1$、$\Delta m$、$m'$、$\Delta x_1^s$、$\Delta x_1^n$、$\Delta x_1^m$。
- **自查**：`page_check.py` p163–186 缺 0、白 0（24 页）；`audit_md.py` PASS（3 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对、3 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（3 张，切字 0、灰带 0）；抽 p165/p167/p172 页眉 138/140/145 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——08-01 收导语＋8.1–8.5（图 8.1–8.3），08-02 收 8.6–8.9＋Summary＋Review Questions＋Appendix；执行方式手动逐批。本批无新疑误登记。

#### 08-02　Slutsky Equation（8.6–8.9 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p174→p186，书页 147–159）

- **状态**：已完成；成品 `markdown/0801-chapter08.md` 追加至 455 行，本批 6 图（`fig8-4-perfect-complements.png`、`fig8-5-perfect-substitutes.png`、`fig8-6-quasilinear.png`、`fig8-7-rebating-a-tax.png`、`fig8-8-voluntary-real-time-pricing.png`、`fig8-9-hicks-substitution-effect.png`，p175/p176/p177/p178/p180/p181 矢量重裁，保留浅蓝图版底色），0 表，1 脚注（Note 2，Sir John Hicks 署名注），2 编号式（式 8.4、8.5）＋ 其余无编号式。
- **内容**：8.6 The Law of Demand（加粗定义：需求随收入上升的正常品，价格上升时需求必降）；8.7 Examples of Income and Substitution Effects（完全互补品替代效应为零、完全替代品收入效应为零、拟线性偏好收入效应为零；### EXAMPLE: Rebating a Tax，$R=tx'=(p'-p)x'$，式 8.4 $px+y=m$、式 8.5 $(p+t)x'+y'=m+tx'$，抵消 $tx'$ 后 $px'+y'=m$，退税额按最终消费量计征；### EXAMPLE: Voluntary Real Time Pricing，Georgia Power 1999 年高价日削减 750 兆瓦、大客户降用电 60%、1,600 余名自愿参与者）；8.8 Another Substitution Effect（Slutsky 替代效应 vs Hicks 替代效应，Note 2；显示偏好证明 Hicks 替代效应亦为负）；8.9 Compensated Demand Curves（标准/Slutsky/Hicks 三条需求曲线；compensated demand curve 即 Hicksian demand）；Summary（5 条）；Review Questions（5 题）；Appendix（导数版 Slutsky 等式、Slutsky/Hicks 需求函数记号 $x_1^s$、$x_1^h$、链法则；### EXAMPLE: Rebating a Small Tax，$dx=\frac{\partial x}{\partial p}t+\frac{\partial x}{\partial m}tx=\frac{\partial x^s}{\partial p}t$，收入效应抵消后仅剩纯替代效应）。
- **强调**：加粗 Law of Demand、Slutsky substitution effect、Hicks substitution effect、compensated demand curve、Slutsky demand function、Hicksian demand function；斜体 some、one、pivot、roll、utility、proof、infinitesimal；行内数学 $x'$、$y'$、$R$、$p'=p+t$、$\bar{x}_1,\bar{x}_2$、$\bar{m}$、$\bar{u}$、$x_1^s$、$x_1^h$。
- **自查**：`page_check.py` p163–186 缺 0、白 0（24 页）；`audit_md.py` PASS（9 张图引用全解析；脚注 [1, 2] 双向匹配；`$$` 成对 102 个、5 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（9 张，切字 0、灰带 0）；抽 p174/p180/p186 页眉 147/153/159 = PDF−27 复核偏移。
- **备注**：第 8 章 9 图全部收官；一处主谓/单复数疑误登记 `errata.md`（p185 “second terms tells us”，照印）；Note 1（Slutsky 生平）沿用 08-01，本批新增 Note 2。

#### 09-01　Buying and Selling（导语 ＋ 9.1–9.5，PDF p187→p196 顶部，书页 160–169）

- **状态**：已完成；成品 `markdown/0901-chapter09.md`（本批落首段，09-02 追加），135 行，6 图（`fig9-1-budget-line.png`、`fig9-2-endowment-value.png`、`fig9-3-price-decrease-seller.png`、`fig9-4-price-decrease-buyer.png`、`fig9-5-offer-and-demand.png`、`fig9-6-gross-net-supply.png`，p189/p191/p192/p193/p195/p196 矢量重裁，保留浅蓝图版底色；Fig 9.2/9.5 为 A/B 双面板，Fig 9.6 为 A/B/C 三面板），0 表，1 脚注（Note 1，ω omega 读音注），0 编号式。
- **内容**：章首导语（收入来自出售自有物品）；9.1 Net and Gross Demands（endowment、gross/net demands、net buyer/seller）；9.2 The Budget Constraint（预算约束四式、endowment 恒可支付、MRS＝价格比）；9.3 Changing the Endowment（endowment 价值升降、正常品/劣等品、显示偏好证明高价值 endowment 更优）；9.4 Price Changes（买方/卖方降价与涨价的福利论证、 remain buyer/seller 结论）；9.5 Offer Curves and Demand Curves（offer/demand 曲线、gross/net demand、net supply 分段函数）。止于 9.6 The Slutsky Equation Revisited 标题前；Fig 9.6 虽在 p196 顶部，归属 9.5 讨论，随本批。
- **强调**：加粗 endowment、gross demands、net demands、net buyer/net demander、net seller/net supplier、difference；斜体 before、supply、consumed、declined、increases、decreases、up；行内数学 $(\omega_1,\omega_2)$、$(x_1,x_2)$、$p_1x_1+p_2x_2=p_1\omega_1+p_2\omega_2$、$-p_1/p_2$、$d_1(p_1,p_2)$、$s_1(p_1,p_2)$。
- **自查**：`page_check.py` p187–209 缺 0、白 0；`audit_md.py` PASS（6 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对单行式；0 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0）；抽 p188/p191/p196 页眉 161/164/169 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——09-01 收导语＋9.1–9.5（图 9.1–9.6），09-02 收 9.6–9.9＋Summary＋Review Questions＋Appendix（图 9.7–9.10）；执行方式手动逐批。本批无新疑误登记。

#### 09-02　Buying and Selling（9.6–9.9 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p196 下半→p208，书页 169–181）

- **状态**：已完成；成品 `markdown/0901-chapter09.md` 追加至 371 行，本批 4 图（`fig9-7-slutsky-revisited.png`、`fig9-8-labor-supply.png`、`fig9-9-backward-bending.png`、`fig9-10-overtime.png`，p198/p202/p204/p205 矢量重裁，保留浅蓝图版底色；Fig 9.9 为 A/B 双面板，板下标签 A Indifference curves／B Labor supply curve 保留），0 表，沿用 09-01 的 Note 1，7 个编号式（式 9.1–9.7）＋ 其余无编号式。
- **内容**：9.6 The Slutsky Equation Revisited（ordinary income effect／endowment income effect 两个加粗术语；式 9.1 总效应分解、式 9.2 禀赋收入效应两句、式 9.3 $\frac{\Delta x_1^m}{\Delta m}\omega_1$；正常品买方/卖方符号判定；Fig 9.7 A→B 替代、B→D 普通收入、D→C 禀赋收入）；9.7 Use of the Slutsky Equation（卖苹果/橘子消费者；net supplier 涨价增收可致 perverse result；### EXAMPLE: Calculating the Endowment Income Effect，奶农 40 夸脱/周、$3/夸脱、$x_1=10+m/(10p_1)$、$m=\$120$、$x_1=14$；价降至 $2$，$m'=\$80$、$x_1'=14$；固定收入 $m=\$120$ 时 $x_1=16$，禀赋收入效应 $-2$）；9.8 Labor Supply（### The Budget Constraint；nonlabor income $M$、消费 $C$、价格 $p$、工资 $w$、劳动 $L$，预算 $pC=M+wL$；$\bar L$、$\bar C=M/p$、休闲 $R=\bar L-L$、$\bar R=\bar L$；$pC+wR=p\bar C+w\bar R$；opportunity cost／full income／implicit income／measured income 加粗；最优条件 $MRS=w/p$；Fig 9.8）；9.9 Comparative Statics of Labor Supply（休闲假定正常品；式 9.4 $\Delta R/\Delta w=\text{substitution}+(\bar R-R)\Delta R/\Delta m$；backward-bending labor supply curve 加粗；Fig 9.9 $L_1\to L_2$ 再回 $L_1$；### EXAMPLE: Overtime and the Supply of Labor，超时工资 $w'>w$ 只对超额工时、显示偏好论证不选 $L^*$ 以下、直提全员工资有歧义、超时工资近似纯替代效应；Fig 9.10）；Summary（5 条）；Review Questions（6 题）；Appendix（两段 Slutsky 三段分解式、$\Delta x_1/\Delta p_1=\Delta x_1^s/\Delta p_1-\Delta x_1^m/\Delta m\,x_1+\Delta x_1^w/\Delta m\,\omega_1$；式 9.5 链法则、式 9.6 $\partial m/\partial p_1=\omega_1$、式 9.7 固定收入 Slutsky 式；末式 $dx_1/dp_1=\partial x_1^s/\partial p_1+\partial x/\partial m(\omega_1-x_1)$）。
- **强调**：加粗 ordinary income effect、endowment income effect、nonlabor income、opportunity cost、full income、implicit income、measured income、backward-bending labor supply curve；斜体 overtime wage；行内数学 $x_1^s$、$x_1^m$、$\omega_1$、$w'$、$L^*$、$R^*$、$\bar L$、$\bar R$、$\bar C$、$M$、$w$、$p$。
- **自查**：`page_check.py` p197–208 缺 0、白 0；`audit_md.py` PASS（10 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对 66 个、7 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（10 张，切字 0、灰带 0）；抽 p197/p204/p208 页眉 170/177/181 = PDF−27 复核偏移。
- **备注**：第 9 章 10 图全部收官；Appendix 两段分解式在 md 内用 `\begin{aligned}` 单行排（`\\` 换行），保持每条 `$$…$$` 单行成对；本批无新疑误登记。

#### 10-01　Intertemporal Choice（导语 ＋ 10.1–10.4，PDF p209→p216 上部，书页 182–189）

- **状态**：已完成；成品 `markdown/1001-chapter10.md`，119 行，5 图（`fig10-1-budget-constraint.png`、`fig10-2-present-future-value.png`、`fig10-3-borrower-lender.png`、`fig10-4-lender-rate-rise.png`、`fig10-5-borrower-worse-off.png`，p210/p212/p213/p215/p216 矢量重裁，保留浅蓝图版底色；Fig 10.3 为 A/B 双面板，板下标签 A Borrower／B Lender 保留），0 表，1 脚注（Note 1，Hamlet/Polonius 署名注），3 个编号式（式 10.1–10.3）＋ 1 个无编号 Slutsky 式。
- **内容**：章首导语（intertemporal choices 加粗）；10.1 The Budget Constraint（两期消费 $(c_1,c_2)$、收入 $(m_1,m_2)$；零利息不可借支预算约束；储蓄者/借款人两种预算式合一；式 10.1 $c_2=m_2+(1+r)(m_1-c_1)$；式 10.2 未来价值形、式 10.3 现值形；future value／present value 加粗；禀赋点 $(m_1,m_2)$、预算线斜率 $-(1+r)$）；10.2 Preferences for Consumption（完全互补偏好、well-behaved 偏好、凸性自然）；10.3 Comparative Statics（lender／borrower 加粗；利率上升出借者仍为出借者、利率下降借款人仍为借款人的显示偏好论证；Fig 10.3/10.4/10.5）；10.4 The Slutsky Equation and Intertemporal Choice（未来价值约束下 Slutsky 分解；借款人利率上升 unambiguously 减少当期消费；出借者效应含糊：负替代效应＋正收入效应）。止于 10.5 Inflation 标题前；Fig 10.5 图与 10.4 续文在 p216 顶部，归本批。
- **强调**：加粗 intertemporal choices、future value、present value、lender、borrower；斜体 affordable、Polonius point、average；行内数学 $(c_1,c_2)$、$(m_1,m_2)$、$c_1$、$c_2$、$m_1$、$m_2$、$r$、$p_1=1+r$、$p_2=1/(1+r)$、$\bar c_1$、$\bar c_2$、$c_1^t/c_1^s/c_1^m$。
- **自查**：`page_check.py` p209–229 缺 0、白 0（21 页）；`audit_md.py` PASS（5 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对 12 个、3 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0）；抽 p210/p213/p216 页眉 183/186/189 = PDF−27 复核偏移。
- **备注**：本章 3 批划分——10-01 收导语＋10.1–10.4（图 10.1–10.5），10-02 收 10.5–10.8（图 10.6、Table 10.1），10-03 收 10.9–10.11＋Summary＋Review Questions；执行方式手动逐批。本批无新疑误登记。

#### 10-02　Intertemporal Choice（10.5–10.8 ＋ 三个 EXAMPLE，PDF p216 下半→p225 顶部，书页 189–198）

- **状态**：已完成；成品 `markdown/1001-chapter10.md` 追加至 302 行，本批 1 新图（`fig10-6-present-value.png`，p222 矢量重裁，保留浅蓝图版底色），1 表（Table 10.1 现值系数表，GFM 管道表，4 行利率 × 8 个年份列），1 脚注（Note 2，ρ rho 读音注），1 个编号式（式 10.4）＋ 其余无编号式。
- **内容**：10.5 Inflation（两期价格 $p_1=1$、$p_2$；$p_2c_2=p_2m_2+(1+r)(m_1-c_1)$；通胀率 $\pi$；real interest rate 加粗；$1+\rho=(1+r)/(1+\pi)$；精确式 $\rho=(r-\pi)/(1+\pi)$，近似 $\rho\approx r-\pi$；nominal rate of interest 加粗；expected inflation 斜体）；10.6 Present Value: A Closer Look（future value／present value；$1/(1+r)$；present value of consumption equals present value of income；endowment 高现值 dominates 低现值）；10.7 Analyzing Present Value for Several Periods（三期预算约束；$p_t=1/(1+r)^{t-1}$；可变利率 $r_1,r_2$ 推广；Table 10.1 现值系数）；10.8 Use of Present Value（现值唯一正确换算口径；Fig 10.6；净现金流 $(M_1-P_1,M_2-P_2)$；NPV 式；式 10.4；### EXAMPLE: Valuing a Stream of Payments（A/B 投资，零利率 $PV_A=300$、$PV_B=310$；20% 利率 $PV_A=266.67$、$PV_B=258.33$）；### EXAMPLE: The True Cost of a Credit Card（$2000、1.5%/月、$30 财务费、$1800 还款、average monthly balance、15% 月利率）；### EXAMPLE: Extending Copyright（1790/1831/1909/1962/1978/1967/1998 Sonny Bono Act；7% 利率下 80→100 年版权延展现值增量约 0.33%；retroactively 斜体；Disney/Steamboat Willie）。止于 10.9 Bonds 标题前；Extending Copyright 收尾句在 p225 顶部，归本批。
- **强调**：加粗 real interest rate、nominal、present value、dominates、net present value；斜体 real、expected、present value、if a consumer can freely borrow and lend…、present value is the only correct way…、retroactively、Steamboat Willie；行内数学 $p_2,\pi,\rho,r_1,r_2,\bar c_1,\bar c_2,p_t,NPV,M_1,M_2,P_1,P_2,PV_A,PV_B$。
- **自查**：`page_check.py` p209–229 缺 0、白 0（21 页）；`audit_md.py` PASS（6 张图引用全解析；脚注 [1, 2] 双向匹配；`$$` 成对 52 个、4 个 tag；表结构校验通过；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0）；抽 p217/p221/p224 页眉 190/194/197 = PDF−27 复核偏移。
- **备注**：一处拼写变体登记 `errata.md`（p224 “miniscule”，标准 minuscule，照印）；Table 10.1 为规整矩形网格走 GFM 管道表；本批无其他疑误登记。

#### 10-03　Intertemporal Choice（10.9–10.11 ＋ Summary ＋ Review Questions，PDF p225→p229，书页 198–202）

- **状态**：已完成；成品 `markdown/1001-chapter10.md` 追加至 414 行，本批 0 新图、0 新表，1 脚注（Note 3，Feldstein 文献署名注），全部为无编号式。
- **内容**：10.9 Bonds（**Securities**、**bond**、**coupon**、**maturity date**、**face value** 加粗；支付流 $(x,x,x,\ldots,F)$；债券 PV 式；利率上升债券现值下降；**consols**／**perpetuities** 加粗；永续债无限和、提公因式式；$PV=x/r$；$Vr=x$、$V=x/r$；10% 利率 \$10/年 → \$100、20% → \$50；\$1 30 年后仅 6 美分）；### EXAMPLE: Installment Loans（\$1000、12 个月每月 \$100；支付流 $(1000,-100,-100,\ldots,-100)$；实际利率约 35%）；10.10 Taxes（边际税率 $t$、$\Delta m$；$(1-t)rX$；**after-tax interest rate** 加粗；房贷利息可抵扣、普通消费贷款不可；企业可抵扣多数利息支出；借款成本 $rX-trX=(1-t)rX$；同税级借贷税后利率相同；征税抑制储蓄、补贴借款）；### EXAMPLE: Scholarships and Savings（CEEB、adjusted available income；22–47%；1985 年 \$35,000 税前收入家庭预期供 \$7000；Feldstein NBER/哈佛；6% 利率 \$1 四年后 \$1.26、税后 \$1.19、教育税折算仅 87 美分，等价 150% 所得税；\$40,000 收入双子女家庭储蓄少约 50%）；10.11 Choice of the Interest Rate（nominal/real/before-tax/after-tax/short-term/long-term 利率；按支付流税赋、期限、风险特征选利率；**opportunity cost** 加粗；tax treatment、risk、liquidity）；Summary 4 条；Review Questions 5 题。
- **强调**：加粗 Securities、bond、coupon、maturity date、face value、consols、perpetuities、after-tax interest rate、opportunity cost；斜体 extra；行内数学 $x,T,F,X,rX,trX,\Delta m,(1-t)rX,V,PV$。
- **自查**：`audit_md.py` PASS（6 张图引用全解析；脚注 [1, 2, 3] 双向匹配；`$$` 成对 66 个、4 个 tag；表结构校验通过）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p225/p227/p229 页眉 198/200/202 = PDF−27 复核偏移。
- **备注**：两处登记 `errata.md`——p227 “deductable” 拼写变体（标准 deductible，照印）；p228 10.11 “not taxed … after-tax” 一句语义存疑（疑为 “is taxed” 或 “before-tax” 之误，照印待核）；本章无章末 Appendix。

#### 11-01　Asset Markets（导语 ＋ 11.1–11.3，PDF p230→p233 上部，书页 203–206）

- **状态**：已完成；新建成品 `markdown/1101-chapter11.md`，58 行，0 图、0 表、0 脚注，全部为无编号式。
- **内容**：章首导语（**Assets**、**financial assets** 加粗；金融资产、公司股票、未来服务流完全确定）；11.1 Rates of Return（无不确定性时均衡中所有资产同回报；资产 A 现价 $p_0$、预期价格 $p_1$、投资 B 利率 $r$；$p_0x=1$、$x=1/p_0$、$FV=p_1x=p_1/p_0$；均衡条件 $1+r=p_1/p_0$；套利不等式 $1+r>p_1/p_0$）；11.2 Arbitrage and Present Value（跨乘得 $p_0=p_1/(1+r)$；无套利下资产按现值出售）；11.3 Adjustments for Differences among Assets（**liquid** 流动性；房屋 vs 国库券；风险差异留待第 13 章；另两类调整：消费回报、税赋差异）。止于 11.4 标题前；11.3 尾段延至 p233 顶部，归本批。
- **强调**：加粗 Assets、financial assets、riskless arbitrage、arbitrage、no arbitrage condition、liquid；斜体 *there should be no opportunities for arbitrage*；行内数学 $p_0,p_1,x,r,FV$。
- **自查**：`page_check.py` p230–243 缺 0、白 0（14 页）；`audit_md.py` PASS（0 图；`$$` 成对 12 个、0 个 tag；无脚注）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p230/p232/p233 页眉 203/205/206 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——11-01 收导语＋11.1–11.3（p230→p233 上部），11-02 收 11.4–11.8＋Summary＋Review Questions＋Appendix（p233 中部→p243，含 Fig 11.1、Note 1）；执行方式手动逐批（用户弹窗确认）。本批无新疑误登记。

#### 11-02　Asset Markets（11.4–11.8 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p233 中部→p243，书页 206–216）

- **状态**：已完成；成品 `markdown/1101-chapter11.md` 追加至 254 行，本批 1 图（`fig11-1-forest-harvesting.png`，p239 矢量重裁，A/B 双面板，保留浅蓝图版底色、坐标轴、轴标签、时点 $T$、面板字母 A/B；图注散文块不进图），0 表，1 脚注（Note 1，Uchitelle《纽约时报》俄罗斯石油署名注），0 编号式，26 个无编号式（全章 `$$` 成对 38 个）。
- **内容**：11.4 Assets with Consumption Returns（住房消费回报；*explicit*/*implicitly* 斜体；**implicit rental rate**、**appreciation** 加粗；$T$ 隐含租金、$A$ 年升值、$P$ 购价；$h=(T+A)/P$、$r=(T+A)/P$；$T+A<rP$ 租房存银行、$T+A>rP$ 购房更优；金融回报 $A/P$；house/paintings/jewelry 非纯金融投资）；11.5 Taxation of Asset Returns（**dividend**/**interest** return、**capital gains**、**municipal bonds** 加粗；$r_b$ 税前、$r_e$ 免税；$(1-t)r_b=r_e$；资本利得递延征税、通胀扭曲；owner-occupied housing 部分资本利得免税）；11.6 Market Bubbles（\$220,000 房价、10% 利率对应现值 \$200,000；一年后 \$240,000 涨 20%；**asset bubble** 加粗；2000–01 科技股、2005–06 美国房价泡沫；租售比、中位房价/中位收入历史高位；“This time it’s different” 警示）；11.7 Applications（### Depletable Resources 石油：$p_{t+1}=(1+r)p_t$；需求 $D$ 桶/年、总供给 $S$、$T=S/D$；替代技术 liquefied coal 成本 $C$；$p_0(1+r)^T=C$、$p_0=C/(1+r)^T$；### When to Cut a Forest：$F(t)$、$PV=F(T)/(1+r)^T$、Fig 11.1 A/B；### EXAMPLE: Gasoline Prices during the Gulf War：1990 伊拉克入侵科威特、联合国封锁；\$1/加仑 6 周后 \$1.50；套利推理；俄罗斯油 \$3/桶 vs 世界 \$19/桶；Note 1）；11.8 Financial Institutions（A/B 两人各 \$100 今日/明日禀赋，交换成各 \$50/\$50；利率为零；稳态流↔一次性总额；银行、股票市场；$p=1/(1+r)$；供需失衡利率调整）；Summary（3 条）；Review Questions（4 题）；Appendix（连续复利：年付 $(1+r)^T$、月付 $(1+r/12)^{12T}$、日付 $(1+r/365)^{365T}$、一般 $(1+r/n)^{nT}$；$e^{rT}=\lim_{n\to\infty}(1+r/n)^{nT}$，$e=2.7183\ldots$；林业 $V(T)=F(T)/e^{rT}=e^{-rT}F(T)$；$V'(T)=e^{-rT}F'(T)-re^{-rT}F(T)=0$；$F'(T)-rF(T)=0$；$r=F'(T)/F(T)$）。
- **强调**：加粗 implicit rental rate、appreciation、dividend、interest、capital gains、municipal bonds、asset bubble；斜体 explicit、implicitly、investment、total（多处）、solely、lower、real、dollar、higher、PV、rate、continuously；行内数学 $T,A,P,r,h,r_b,r_e,t,p_{t+1},p_t,D,S,C,p_0,F(t),PV,T,n,e,V(T),F'(T)$。
- **自查**：`page_check.py` p230–243 缺 0、白 0（14 页）；`audit_md.py` PASS（1 张图引用全解析；脚注 [1] 与定义 [1] 双向匹配；`$$` 成对 38 个、0 个 tag；未命中项均为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（1 张，切字 0、灰带 0）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p233/p239/p243 页眉 206/212/216 = PDF−27 复核偏移。
- **备注**：两处疑误登记 `errata.md`——p236 “stablize”（标准 stabilize，照印）；p240 “occured”（标准 occurred，照印）；第 11 章 1 图全部收官。

#### 12-01　Uncertainty（12.1–12.4，PDF p244→p253 上部，书页 217–226）

- **状态**：已完成；新建成品 `markdown/1201-chapter12.md`，152 行，1 图（`fig12-1-insurance.png`，p247 矢量重裁，保留浅蓝图版底色、坐标轴、$C_g/C_b$ 轴标签、Endowment/Choice 面板标签、斜率式；图注散文块不进图），0 表，2 脚注（Note 1 γ gamma 读音注、Note 2 von Neumann/Morgenstern 生平注），0 编号式，10 个无编号式（全章 `$$` 成对 20 个）。
- **内容**：章首导语（Uncertainty is a fact of life；保险/股票市场缓解风险，下一章研究这些市场，本章先研究个人不确定下选择）；12.1 Contingent Consumption（彩票 \$100/号码 13/中奖 \$200/票价 \$5/\$295/\$95；保险例 \$35,000 资产、可能损失 \$10,000、$p=.01$、\$25,000/\$35,000；\$10,000 保险保费 \$100 → \$34,900 两态；买 $K$ 美元保险、保费 $\gamma K$，两态概率式；**states of nature**、**contingent consumption plan**；无差异曲线凸性、切点条件；Fig 12.1 保险预算线、斜率 $-\gamma/(1-\gamma)$；### EXAMPLE: Catastrophe Bonds，**reinsurance market**、Lloyd's of London、**catastrophe bonds**、\$500 million 地震索赔、灾时损失本息、**state contingent security**、Kenneth J. Arrow 1952 论文、期权/衍生品）；12.2 Utility Functions and Probabilities（效用 $u(c_1,c_2,\pi_1,\pi_2)$，$\pi_2=1-\pi_1$；### EXAMPLE: Some Examples of Utility Functions，完美替代 $u=\pi_1c_1+\pi_2c_2$（**expected value**）、Cobb–Douglas $u=c_1^\pi c_2^{1-\pi}$、对数形式 $\ln u=\pi_1\ln c_1+\pi_2\ln c_2$）；12.3 Expected Utility（$u=\pi_1v(c_1)+\pi_2v(c_2)$；$v(c)=c$、$v(c)=\ln c$；**expected utility function**、**von Neumann-Morgenstern utility function**；**positive affine transformation** $v(u)=au+b,\ a>0$；“unique up to an affine transformation”）；12.4 Why Expected Utility Is Reasonable（三态财富 $c_0/c_1/c_2$；**independence assumption**；咖啡/茶/奶油例；三态 $U(c_1,c_2,c_3)=\pi_1u(c_1)+\pi_2u(c_2)+\pi_3u(c_3)$；$\mathrm{MRS}_{12}$ 两式，与第三态无关）。止于 12.5 Risk Aversion 标题前；p253 顶部 12.4 收尾段归本批。
- **强调**：加粗 probability distribution、states of nature、contingent consumption plan、reinsurance market、catastrophe bonds、state contingent security、expected value、expected utility function、von Neumann-Morgenstern utility function、positive affine transformation、independence assumption；斜体 Contingent、plan、probability、assumption、this decision should be independent of how much consumption you will have in the other state of nature…、didn't、does、only one；行内数学 $c_1,c_2,\pi_1,\pi_2,K,\gamma,v(c),u(c),U(c_1,c_2,c_3),\mathrm{MRS}_{12}$。
- **自查**：`page_check.py` p244–262 缺 0、白 0（19 页）；`audit_md.py` PASS（1 张图引用全解析；脚注 [1, 2] 双向匹配；`$$` 成对 20 个、0 个 tag；未命中项为行末断词碎片，p253 未命中词属 12-02 范围）；`check_figure_edges.py` EDGE-CHECK OK（1 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p244/p247/p253 页眉 217/220/226 = PDF−27 复核偏移。
- **备注**：本章 2 批划分——12-01 收 12.1–12.4（图 12.1），12-02 收 12.5 Risk Aversion／12.6 Diversification／12.7 Risk Spreading／12.8 Role of the Stock Market ＋ Summary ＋ Review Questions 6 题 ＋ Appendix（图 12.2/12.3/12.4、编号式 12.3/12.4）；执行方式手动逐批（用户弹窗确认）。本批无新疑误登记。

#### 12-02　Uncertainty（12.5–12.8 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p253 中部→p262，书页 226–235）

- **状态**：已完成；成品 `markdown/1201-chapter12.md` 追加至 359 行，本批 3 图（`fig12-2-risk-aversion.png`、`fig12-3-risk-loving.png`、`fig12-4-investment-risky-asset.png`，p254/p255/p261 矢量重裁，保留浅蓝图版底色；图 12.4 为 A/B 双面板，保留面板字母 A/B、x*=0／x* 标注），0 表，沿用 12-01 的 Note 1/2，6 个编号式（12.1–12.6）＋ 其余无编号式（全章 `$$` 成对 62 个、4 图）。
- **内容**：12.5 Risk Aversion（\$10 财富、50% 赢 \$5／50% 输 \$5，\$5/\$15，期望效用 $\frac12u(15)+\frac12u(5)$；Fig 12.2 凹效用风险厌恶；**risk averse**、**risk lover**、*concave*/*convex*、**risk neutral** 线性；Fig 12.3 凸效用风险偏好；### EXAMPLE: The Demand for Insurance，$\pi$ 损失概率，$c_1=\$35{,}000-\gamma K$、$c_2=\$35{,}000-\$10{,}000+K-\gamma K$，式 12.1 MRS；保险公司期望利润 $P=\gamma K-\pi K$，公平保险 $\gamma=\pi$，式 12.2 两态边际效用相等；风险厌恶 MU 递减 → $c_1=c_2$ → $K=\$10{,}000$ 全额保险）；12.6 Diversification（太阳镜/雨衣公司各 \$10 股，雨/晴 \$20/\$5 反转；单投期望 \$125；各半 \$125 确定；负相关；GM/Ford/Goodrich；非完全正相关仍有分散收益）；12.7 Risk Spreading（1000 人、.01 概率 \$10,000 损失，年均 10 起 \$100,000；独立风险；期望财富 $.99×35{,}000+.01×25{,}000=\$34{,}900$；互保每人分摊 \$10；**risk spreading**；12/8 起波动；现金准备基金；合作保险公司雏形）；12.8 Role of the Stock Market（与保险市场同为风险分散；第 11 章 lump sum；股份把单一企业风险分给众多股东；后续股东再配置风险；保险可把个体风险降为零（总量无风险），股市总量存在风险；风险转移给愿意承担并获补偿者；下一章展开）；Summary（4 条）；Review Questions（6 题，Q2 三种效用式是否具期望效用性质，Q3/Q4 \$325/\$320 对照，Q5 小赌偏好风险/大赌厌恶风险效用曲线，Q6 街区自保洪水 vs 火灾）；Appendix（财富 $w$、风险资产投资 $x$、$r_g/r_b$；$W_g=w+xr_g$、$W_b=w+xr_b$；$EU(x)$；式 12.3 $EU'(x)$、式 12.4 $EU''(x)$；风险厌恶 $u''(w)<0$；$EU'(0)=u'(w)[\pi r_g+(1-\pi)r_b]$ 期望回报；负期望价值 → $x^*=0$，正回报 → 投一点；Fig 12.4 A/B；式 12.5 一阶条件；### EXAMPLE: The Effect of Taxation on Investment in Risky Assets，税率 $t$、税后回报 $(1-t)r_g/(1-t)r_b$，式 12.6；无税解 $x^*$、有税解 $\hat x=x^*/(1-t)$；证明代入成立；税减好状态收益也减坏状态损失，加码投资复制税后回报，正收益征税、负收益补贴）。
- **强调**：加粗 risk averse、risk lover、risk neutral、expected return、risk spreading；斜体 concave、convex、expected value、marginal utility of an extra dollar…、less of a loss、after-tax、perfectly；行内数学 $c_1,c_2,\pi,\gamma,K,r_g,r_b,W_g,W_b,EU(x),x^*,\hat x,t,u',u''$。
- **自查**：`page_check.py` p244–262 缺 0、白 0（19 页）；`audit_md.py` PASS（4 张图引用全解析；脚注 [1, 2] 双向匹配；`$$` 成对 62 个、6 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（4 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p256/p259/p262 页眉 229/232/235 = PDF−27 复核偏移。
- **备注**：第 12 章 4 图全部收官；12.6 段原文 “invest all your money in the sunglasses company” 与前句 sunglasses 重复（照印，不改写）；本批无新疑误登记。

#### 13-01　Risky Assets（13.1–13.5 ＋ Summary ＋ Review Questions，PDF p263→p277，书页 236–250）

- **状态**：已完成；新建成品 `markdown/1301-chapter13.md`，268 行，5 图（`fig13-1-mean-variance.png`、`fig13-2-risk-return.png`、`fig13-3-preferences-risk-return.png`、`fig13-4-market-line.png`、`fig13-5-mutual-funds.png`，p265/p266/p268/p272/p275 矢量重裁，保留浅蓝图版底色、坐标轴、轴标签与图内面板标签；图注散文块不进图），0 表，3 脚注（Note 1 μ/σ 读音注、Note 2 β 读音＋beta 定义注、Note 3 Jensen／Grinblatt-Titman 文献署名注），2 个编号式（13.1、13.2）＋ 其余无编号式（全章 `$$` 成对 46 个）。
- **内容**：章首导语（承接第 12 章保险/股票市场，本章展开股票市场风险配置）；13.1 Mean-Variance Utility（均值/方差/标准差定义；$u(\mu_w,\sigma_w^2)$ 或 $u(\mu_w,\sigma_w)$；风险厌恶假定；无风险资产 $r_f$、风险资产 $r_m/\sigma_m$；组合回报 $r_x=xr_m+(1-x)r_f$、组合方差 $\sigma_x=x\sigma_m$；**price of risk**；式 13.1、式 13.2 MRS；新风险资产 $y$ 与预算集包含关系；Fig 13.1/13.2/13.3）；13.2 Measuring Risk（单资产标准差不适用多资产；负相关两资产各 \$10/−\$5 反转例；组合价值 \$5；**beta** $\beta_i$ 相对市场风险；Fig 13.1 后无新图）；13.3 Counterparty Risk（**counterparty risk**、**financial contagion**、**systemic risk**；A/B/C 三银行连环违约 2008 秋；**lender of last resort**／美联储；净头寸在数千机构间难以核定）；13.4 Equilibrium in a Market for Risky Assets（风险调整后回报相等；市场组合 $r_m/\sigma_m$；总风险 $\beta_i\sigma_m$；**risk adjustment** $=\beta_i(r_m-r_f)$；$r_i-\beta_i(r_m-r_f)=r_j-\beta_j(r_m-r_f)$；$\beta_f=0$；**Capital Asset Pricing Model (CAPM)**；$r_i=r_f+\beta_i(r_m-r_f)$）；13.5 How Returns Adjust（**market line**；偏离市场线资产被 bid up 价格直至回报回落；**value at risk**；### EXAMPLE: Value at Risk（VaR 1 日/2 周、1%/5% 损失概率；Philippe Jorion 引语；正相关、fat tails；2008 秋 VaR 估计失效）；### EXAMPLE: Ranking Mutual Funds（**index fund**；Dow-Jones／Standard and Poor’s 500；指数基金低管理费、β≈1；多数共同基金位于市场线下方；Fig 13.4/13.5）；Summary（6 条）；Review Questions（3 题）。章末无 Appendix、无 References/Exercises。
- **强调**：加粗 mean-variance model、mean、variance、standard deviation、risk-free asset、risky asset、price of risk、beta、counterparty risk、financial contagion、systemic risk、risk adjustment、Capital Asset Pricing Model (CAPM)、market line、value at risk、index fund；斜体 amount、interact、negatively correlated、all；行内数学 $w,w_s,\pi_s,\mu_w,\sigma_w,r_f,r_m,\sigma_m,m_s,r_x,\sigma_x,x,p,\beta_i,\beta_f,r_i,r_j,\sigma_y,r_y,\tilde r_i,\tilde r_m,p_0,p_1$。
- **自查**：`page_check.py` p263–277 缺 0、白 0（15 页）；`audit_md.py` PASS（5 张图引用全解析；脚注 [1, 2, 3] 双向匹配；`$$` 成对 46 个、2 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p264/p269/p277 页眉 237/242/250 = PDF−27 复核偏移。
- **备注**：本章 1 批收官，无章末 Appendix；五图按蓝图版固定矩形裁切（坐标轴全长保留、图注块与右侧 Figure 标签不进图）；本批无新疑误登记。

#### 14-01　Consumer's Surplus（开篇＋14.1–14.4，PDF p278→p282，书页 251–255）

- **状态**：已完成；新建成品 `markdown/1401-chapter14.md`，98 行，1 图（`fig14-1-reservation-prices.png`，p281 A/B 双面板保留价格阶梯图，保留浅蓝图版底色、坐标轴、轴标签与面板标号；图注散文块不进图），0 表，0 脚注，1 个编号式（14.1）＋ 其余无编号式（本批 `$$` 成对 28 个）。
- **内容**：章首导语（由偏好/效用推需求的反问题：从观察到的需求行为估计偏好或效用；第 5 章 Cobb-Douglas 支出份额估参数、第 7 章显示偏好恢复偏好）；14.1 Demand for a Discrete Good（拟线性 $v(x)+y$，y 品价格为 1；保留价格 $r_n=v(n)-v(n-1)$；$r_n\ge p\ge r_{n+1}$；6 单位例推 $r_6\ge p\ge r_7$；阶梯形需求曲线 Fig 14.1）；14.2 Constructing Utility from Demand（保留价格累加得 $v(n)=\sum r_i$，$v(0)=0$；**gross benefit**／**gross consumer's surplus**；总效用 $v(n)+m-pn$；**consumer's surplus**／**net consumer's surplus**；Fig 14.1A/B）；14.3 Other Interpretations of Consumer's Surplus（$CS=\sum r_i-np=v(n)-pn$；补偿放弃全部消费所需 $R=v(n)-pn$）；14.4 From Consumer's Surplus to Consumers' Surplus（个体剩余加总为 **consumers' surplus**，区分单数/复数；贸易利得度量）。
- **强调**：加粗 gross benefit、gross consumer's surplus、consumer's surplus、net consumer's surplus、consumers' surplus；行内数学 $v(x),y,p,r_n,r_{n+1},x,m,n,R,CS$。
- **自查**：`page_check.py` p278–296 缺 0、白 0（19 页，章开工一次渲完）；`audit_md.py` PASS（1 张图引用全解析；无脚注；`$$` 成对 28 个、1 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（本批 1 图，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p279/p281/p282 页眉 252/254/255 = PDF−27 复核偏移。
- **备注**：本章三批分组——14-01 开篇＋14.1–14.4；14-02 14.5–14.8；14-03 14.9–14.11＋Summary＋RQ＋Appendix；本批无新疑误登记。

#### 14-02　Consumer's Surplus（14.5–14.8 ＋ 3 个 EXAMPLE，PDF p282→p289，书页 255–262）

- **状态**：已完成；成品追加进 `markdown/1401-chapter14.md`（累计 228 行），本批 4 图（`fig14-2-continuous-demand.png`、`fig14-3-change-cs.png`、`fig14-4-cv-ev.png`、`fig14-5-quasilinear-preferences.png`，p283/p284/p286/p288 矢量重裁，保留浅蓝图版底色、坐标轴、轴标签与面板标号；图注散文块不进图），0 表，1 脚注（Note 1 消费者剩余变动只是效用变动的一种表示），0 个新编号式（累计 tag 1 个＝14.1；全章 `$$` 成对 50 个）。
- **内容**：14.5 Approximating a Continuous Demand（阶梯需求曲线近似连续需求；附录用微积分算需求曲线下精确面积；Fig 14.2）；14.6 Quasilinear Utility（保留价格一般依赖其他品消费量；拟线性下独立于其他支出、**no income effect**；面积法仅拟线性下 exactly 正确，收入效应小时为合理近似；Note 1）；14.7 Interpreting the Change in Consumer's Surplus（关注政策变动引致的剩余变动；价格 $p'$→$p''$；梯形分解为矩形 $R$＋三角 $T$；Fig 14.3；### EXAMPLE: The Change in Consumer's Surplus（$D(p)=20-2p$，p:2→3，梯形面积＝14＋1＝15））；14.8 Compensating and Equivalent Variation（拟线性下剩余度量整齐；非拟线性下仍可作福利近似；效用估计与货币度量两问题；Cobb-Douglas 支出份额估参数；价格 $(p_1^*,1)$→$\hat p_1$、组合 $(x_1^*,x_2^*)$→$(\hat x_1,\hat x_2)$；**compensating variation** 补回原无差异曲线；**equivalent variation** 相当于新无差异曲线；一般情形 CV≠EV；拟线性下 CV＝EV＝ΔCS；Fig 14.4/14.5；### EXAMPLE: Compensating and Equivalent Variations（$u=x_1^{1/2}x_2^{1/2}$，(1,1)、m=100，good 1 价→2；需求 $x_1=m/2p_1,\ x_2=m/2p_2$；(50,50)→(25,50)；CV≈\$41、EV≈\$30）；### EXAMPLE: Compensating and Equivalent Variation for Quasilinear Preferences（$v(x_1)+x_2$；$C$、$E$ 表达式；拟线性下 $C=E=\Delta CS$）。
- **强调**：加粗 compensating variation、equivalent variation；引号 “no income effect”、“how far apart”、“utility changes”；行内数学 $p',p'',R,T,x'',x',D(p),p_1^*,x_1^*,x_2^*,\hat p_1,\hat x_1,\hat x_2,m,C,E,\Delta CS$。
- **自查**：`audit_md.py` PASS（5 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对 50 个、1 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（7 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p283/p286/p289 页眉 256/259/262 = PDF−27 复核偏移。
- **备注**：新登记 2 条照印疑误——14.2 多排 the；14.8 EXAMPLE 主谓不一致 choose（应 chooses）；14-03 待录 14.9–14.11＋Summary＋RQ＋Appendix。

#### 14-03　Consumer's Surplus（14.9–14.11 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p289→p296，书页 262–269）

- **状态**：已完成；成品追加进 `markdown/1401-chapter14.md`（累计 380 行），本批 2 图（`fig14-6-producer-surplus.png`、`fig14-7-price-ceiling.png`，p290/p292 矢量重裁，保留浅蓝图版底色、坐标轴、轴标签与面板标号；图注散文块不进图），1 表（Table 14.1 Comparison of CV, CS, and EV，规整 5×4 网格，GFM 管道表），沿用 14-02 的 Note 1，1 个新编号式（14.2）＋ 其余无编号式（全章 `$$` 成对 68 个、2 个 tag、7 图）。
- **内容**：14.9 Producer's Surplus（供给曲线以上面积为生产者剩余；**producer's surplus**／**net producer's surplus**；反供给曲线 $p_s(x)$；离散品逐单位保留价格；剩余变动梯形分解 $R$＋$T$；Fig 14.6 A/B；生产者剩余深一层归拥有厂商的消费者）；14.10 Benefit-Cost Analysis（价格上限 $p_c$、数量 $q_c$；**effective price** $p_e$；Fig 14.7 CS/PS 与价格上限得失；### Rationing 子标题：配给券可交易时券价 $p_e-p_c$）；14.11 Calculating Gains and Losses（消费者剩余两缺陷：仅拟线性偏好有效、加总抹掉分配；可逐户算 CV/EV；Mervyn King 英国住房税改例：5,895 户、4,888 户受益、94% 最高收入户 vs 58% 最低收入户，*Journal of Public Economics*, 21 (1983), 183–214）；Summary（6 条）；Review Questions（4 题）；Appendix（拟线性最大化 $\max v(x)+y$、一阶条件 $v'(x)=p$、反需求 $p(x)=v'(x)$ 式 14.2、积分得效用＝需求曲线下面积；### EXAMPLE: A Few Demand Functions（线性 $x=a-bp$、幂函数 $x=Ap^\epsilon$、Cobb-Douglas $x=am/p$ 三种剩余变动积分式）；### EXAMPLE: CV, EV, and Consumer's Surplus（Cobb-Douglas $u=x_1^{1/10}x_2^{9/10}$，表 14.1 三口径对照，CS 恒介于 CV 与 EV 之间；Robert Willig, *American Economic Review*, 66 (1976), 589–597）。
- **强调**：加粗 supply curve、producer's surplus、net producer's surplus、effective price；斜体 inverse、distribution；行内数学 $x^*,p^*,p_s(x),p',p'',R,T,p_0,q_0,p_c,q_c,p_e,q_e$。
- **自查**：`audit_md.py` PASS（7 张图引用全解析；脚注 [1] 双向匹配；`$$` 成对 68 个、2 个 tag；表结构校验通过；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（7 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p290/p292/p296 页眉 263/265/269 = PDF−27 复核偏移。
- **备注**：新登记 3 条照印疑误——14.10 “most situation”（应 situations）、“we we”（重复 we）、RQ1 “consumers are each”（重复 are）；第 14 章 7 图 1 表全部收官。

#### 15-01　Market Demand（15.1–15.4，PDF p297→p301 中部，书页 270–274）

- **状态**：已完成；新建成品 `markdown/1501-chapter15.md`，66 行，3 图（`fig15-1-market-demand.png`、`fig15-2-linear-demand-sum.png`、`fig15-3-discrete-market-demand.png`，p298/p300/p301 矢量重裁，保留浅蓝图版底色、坐标轴、轴标签与面板标号；Fig 15.2/15.3 为 A/B/C 三面板整图一幅；图注散文块不进图），0 表，0 脚注，0 编号式（本批 `$$` 成对 6 个）。
- **内容**：章首导语（个体选择加总为市场需求，考察需求曲线性质与需求—收入关系）；15.1 From Individual to Market Demand（$x_i^1/x_i^2$ 个体需求，$X^1=\sum x_i^1$ 加总；**market demand**／**aggregate demand**；*distribution* 收入分配；representative consumer 假定与总收入 $M$；替代品/互补品价格变动外移/内移；正常品收入增加外移；Fig 15.1）；15.2 The Inverse Demand Function（**inverse demand function** $P(X)$；反需求度量 MRS／边际支付意愿，*every* 购买者；水平加总；### EXAMPLE: Adding Up “Linear” Demand Curves，$D_1=20-p$、$D_2=10-2p$ 取 max{…,0}，$p=5$ 折点；Fig 15.2）；15.3 Discrete Goods（0/1 单位保留价格加总；两消费者 A/B 阶梯市场需求；Fig 15.3）；15.4 The Extensive and the Intensive Margin（**intensive margin** 原有消费者调整量、**extensive margin** 进入/退出市场；两方向共同决定市场需求曲线斜率；p301 尾段两边际均朝“正确”方向，总需求曲线向下倾斜）。
- **强调**：加粗 market demand、aggregate demand、inverse demand function、intensive margin、extensive margin；斜体 distribution、every、horizontally、really；行内数学 $x_i^1,x_i^2,X^1,p_1,p_2,m_i,M,P(X),D_1(p),D_2(p),p=5$。
- **自查**：`page_check.py` p297–318 缺 0、白 0（22 页，章开工一次渲完）；`audit_md.py` PASS（3 张图引用全解析；无脚注；`$$` 成对 6 个、0 个 tag；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（3 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p298/p300/p301 页眉 271/273/274 = PDF−27 复核偏移。
- **备注**：本章三批分组——15-01 收 15.1–15.4；15-02 收 15.5–15.8；15-03 收 15.9–15.11＋Summary＋RQ＋Appendix；本批无新疑误登记。

#### 15-02　Market Demand（15.5–15.8，PDF p301 下部→p308 上部，书页 274–281）

- **状态**：已完成；成品并入同一文件 `markdown/1501-chapter15.md`（累计 230 行），本批新增 3 图（`fig15-4-linear-elasticity.png` p303、`fig15-5-revenue-box.png` p305、`fig15-6-unit-elastic-demand.png` p308，固定矩形裁切；Fig 15.5 底边初裁 CUT+2，y1 由 1900 放宽到 1925 后切字 0），0 表，2 脚注（Note 1 ε 读音；Note 2 Strikes and Profits 引文出处），0 编号式（本批 `$$` 成对 24 个）。
- **内容**：15.5 Elasticity（需求函数斜率 Δq/Δp 依赖计量单位；单位free 的 **elasticity**；**price elasticity of demand** $\epsilon$；$\epsilon=(\Delta q/q)/(\Delta p/p)=p/q\cdot\Delta q/\Delta p$；符号一般为负，口语常省略负号，比较按绝对值；### EXAMPLE: The Elasticity of a Linear Demand Curve，$q=a-bp$，$\epsilon=-bp/(a-bp)$，$p=0$ 为零、$q=0$ 为负无穷、$p=a/2b$ 处为 $-1$；Fig 15.4）；15.6 Elasticity and Demand（**elastic demand**／**inelastic demand**／**unit elastic demand**；弹性看替代品多寡；红/蓝铅笔完全替代品例）；15.7 Elasticity and Revenue（**Revenue** $R=pq$；$R^{\prime}=(p+\Delta p)(q+\Delta q)$；$\Delta R=q\Delta p+p\Delta q+\Delta p\Delta q$，忽略交叉项；$\Delta R/\Delta p=q+p\Delta q/\Delta p$；收入增减条件 $|\epsilon(p)|<1$；三式等价 $q[1+\epsilon(p)]=q[1-|\epsilon(p)|]$；### EXAMPLE: Strikes and Profits，1979 加州莴苣罢工、产量减半价涨近 400%、利润近乎翻倍；短期/长期供给响应；Fig 15.5）；15.8 Constant Elasticity Demands（线性需求弹性由零到无穷非常数；单位弹性 $pq=\bar R$、$q=\bar R/p$；一般常数弹性形式 $q=Ap^\epsilon$；对数式 $\ln q=\ln A+\epsilon\ln p$；Fig 15.6）。
- **强调**：加粗 elasticity、price elasticity of demand、elastic demand、inelastic demand、unit elastic demand、Revenue、doubling；斜体 minus；行内数学 $\epsilon,p,q,\Delta p,\Delta q,R,R^{\prime},A,\bar R$。
- **自查**：`audit_md.py` PASS（6 张图引用全解析；Note 1/2 标记与定义双向匹配；`$$` 成对 50 个、0 个 tag；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p302/p305/p307 页眉 275/278/280 = PDF−27 复核偏移。
- **备注**：errata 新登记 2 条照印疑误——15.7 EXAMPLE “the net result of was almost a doubling producer profits!”（语序/介词残缺）、“would tend reduce the price”（不定式残缺，应为 tend to reduce）；正文照印未改。

#### 15-03　Market Demand（15.9–15.11 ＋ Summary ＋ Review Questions ＋ Appendix，PDF p308 下部→p318，书页 281–291）

- **状态**：已完成；成品并入同一文件 `markdown/1501-chapter15.md`（全章累计 489 行），本批新增 3 图（`fig15-7-marginal-revenue.png` p311、`fig15-8-laffer-curve.png` p315、`fig15-9-labor-market.png` p316；Fig 15.7 为 A/B 双面板整图），0 表，1 脚注（Note 3 Stuart 引文出处），2 编号式（15.1、15.2）。全章 9 图、3 脚注、2 编号式收官。
- **内容**：15.9 Elasticity and Marginal Revenue（ΔR=pΔq+qΔp；**marginal revenue** MR=p+qΔp/Δq；1/ε 为倒数；MR=p(q)[1+1/ε(q)]=p(q)[1−1/|ε(q)|]；### EXAMPLE: Setting a Price，利润最大化不落在非弹性段）；15.10 Marginal Revenue Curves（线性反需求 p(q)=a−bq，MR=a−2bq，同纵截距两倍斜率；常数弹性 MR=p(q)[1−1/|ε|]；Fig 15.7）；15.11 Income Elasticity（收入弹性定义；**normal good**／**inferior good**／**luxury goods**；预算约束两收入水平相减，支出份额 $s_i=p_ix_i/m$，加权平均收入弹性为 1）；Summary 9 条；Review Questions 5 题；Appendix（导数式 ε=(p/q)dq/dp；常数弹性 q=Ap^ε 验证；线性需求弹性；R(p)=pq(p) 求导；### EXAMPLE: The Laffer Curve，劳动市场供需、税后工资 w=(1−t)w̄、税收 T=t w̄S(w)、Laffer 效应条件劳动供给弹性 >(1−t)/t、美欧/瑞典估计对照；Fig 15.8、15.9；### EXAMPLE: Another Expression for Elasticity，对数弹性 d ln Q/d ln P，链式法则验证）。
- **强调**：加粗 marginal revenue、income elasticity of demand、normal good、inferior good、luxury goods、expenditure share、Laffer curve；斜体 inelastic/elastic/unitary、weighted average of the income elasticities、more；行内数学 $\epsilon,p,q,\Delta p,\Delta q,p(q),\epsilon(q),a,b,q,t,w,\bar w,S(w),T,s_i,Q,P$。
- **自查**：`audit_md.py` PASS（9 张图引用全解析；Note 1/2/3 标记与定义双向匹配；`$$` 成对 126 个、2 个 tag（15.1、15.2）；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（9 张，切字 0、灰带 0）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p311/p315/p317 页眉 284/288/290 = PDF−27 复核偏移。
- **备注**：本批无新疑误登记；第 15 章 3/3 全部收官，下一章为第 16 章 Equilibrium（p319–341，书页 292–314）。

#### 16-01　Equilibrium（16.1–16.9 ＋ Summary ＋ Review Questions，PDF p319→p341，书页 292–314）

- **状态**：已完成；成品 `markdown/1601-chapter16.md`，417 行，9 图（`fig16-1-special-cases-equilibrium.png` p322、`fig16-2-shifting-both-curves.png` p325、`fig16-3-imposition-of-tax.png` p328、`fig16-4-tax-line-segment.png` p329、`fig16-5-special-cases-taxation.png` p330、`fig16-6-passing-along-tax.png` p331、`fig16-7-deadweight-loss-tax.png` p332、`fig16-8-loan-market-equilibrium.png` p335、`fig16-9-pareto-efficiency.png` p338；Fig 16.1/16.3/16.5/16.6 为 A/B 双面板整图；图注散文块不进图），0 表，2 脚注（Note 1 “You can’t tax what isn’t there” 自嘲注；Note 2 Allawi 引文出处 New York Times），6 编号式（16.1–16.6）。
- **内容**：章首导语（承接第 15 章市场需求；优化原理＋均衡原理；本章先做均衡分析示例，简述供给侧）；16.1 Supply（公寓垂直供给、净供给者/劳动供给；$S(p)$；暂不追究供给曲线背后的优化行为）；16.2 Market Equilibrium（**market supply curve** 加总；**competitive market**；小麦例；**equilibrium price**，$D(p^*)=S(p^*)$；$p'<p^*$ 需求>供给抬价、$p'>p^*$ 超额供给压价）；16.3 Two Special Cases（垂直供给→均衡量由供给定、均衡价由需求定；水平供给→均衡价由供给定、均衡量由需求定；Fig 16.1）；16.4 Inverse Demand and Supply Curves（反需求/反供给视价格为数量函数；$P_S(q^*)=P_D(q^*)$；### EXAMPLE: Equilibrium with Linear Curves，$D=a-bp$、$S=c+dp$，$p^*=(a-c)/(d+b)$、$q^*=(ad+bc)/(b+d)$，反需求 $P_D=(a-q)/b$、反供给 $P_S=(q-c)/d$）；16.5 Comparative Statics（需求右移价量齐升；供给右移量升价降；两曲线同右移量增价不定；### EXAMPLE: Shifting Both Curves，开发商把 $m$ 套公寓转产权房，供需同左移等量，价不变、销量减 $m$，$D(p)-m=S(p)-m$；Fig 16.2）；16.6 Taxes（**quantity taxes**／**value taxes**／**ad valorem**；$P_D=P_S+t$；从量税与从价税 $P_D=(1+\tau)P_S$；卖方/买方纳税等价，$D(P_D)=S(P_D-t)$；反函数条件 $P_D(q^*)-t=P_S(q^*)$；几何：需求下移 $t$ 或供给上移 $t$；Fig 16.3、16.4；### EXAMPLE: Taxation with Linear Demand and Supply，$a-bp_D=c+dp_S$、$p_D=p_S+t$，$p_S^*=(a-c-bt)/(d+b)$、$p_D^*=(a-c+dt)/(d+b)$）；16.7 Passing Along a Tax（**perfectly elastic**／**perfectly inelastic** 供给；水平供给税负全转嫁给消费者、垂直供给税负全由供给者承担；近水平近乎全转、近垂直几乎不转；Fig 16.5、16.6）；16.8 The Deadweight Loss of a Tax（消费者剩余损失 $A+B$、生产者剩余损失 $C+D$、政府收入 $A+C$；净额 $-(B+D)$，**deadweight loss**／**excess burden**；Fig 16.7；### EXAMPLE: The Market for Loans，$D(r^*)=S(r^*)$（16.1），同税 bracket 下 $D((1-t)r')=S((1-t)r')$（16.2），$r'=r^*/(1-t)$；反函数 $r_b(q^*)=r_l(q^*)$（16.3），异 bracket $t_b/t_l$，$r=r_b(q)/(1-t_b)$（16.4）、$r=r_l(q)/(1-t_l)$（16.5）、$r=r_b(\hat q)/(1-t_b)=r_l(\hat q)/(1-t_l)$（16.6），$t_l>t_b$ 为借款净税、$t_l<t_b$ 为净补贴；Fig 16.8）；### EXAMPLE: Food Subsidies（十九世纪英国灾年富人买粮半价济贫；$D(p^*)+K=S$，$D(\hat p/2)+K=S$，$\hat p=2p^*$，穷人支付价不变）；### EXAMPLE: Subsidies in Iraq（2005 伊拉克燃油/食品补贴近财政预算三分之一；汽油进口 30–35 美分/升、售 1.5 美分/升，黑市走私土耳其；也门取消补贴骚乱；Allawi 引语）；16.9 Pareto Efficiency（**Pareto efficient** 定义；竞争市场产出量帕累托有效，配置上 MRS 等于价格；Fig 16.9；### EXAMPLE: Waiting in Line（排队配给不耗尽交易得益，排队时间是一种 **deadweight loss**）；Summary 8 条；Review Questions 7 题。
- **强调**：加粗 market supply curve、competitive market、equilibrium price、quantity taxes、value taxes、ad valorem、perfectly elastic、perfectly inelastic、deadweight loss、excess burden、Pareto efficient；斜体 two、other、not、between、minus the tax being paid、the amount of the tax、gains、after-tax、same；行内数学 $p,q,D(p),S(p),P_D,P_S,p^*,q^*,a,b,c,d,\tau,t,P_D,P_S,p_D,p_S,r,r^*,r_b,r_l,t_b,t_l,\hat q,\hat p,K,S$。
- **自查**：`page_check.py` p319–341 缺 0、白 0（23 页，章开工一次渲完）；`audit_md.py` PASS（9 张图引用全解析；Note 1/2 标记与定义双向匹配；`$$` 成对 84 个、6 个 tag（16.1–16.6）；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（9 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p322/p329/p338 页眉 295/302/311 = PDF−27 复核偏移。
- **备注**：errata 新登记 1 条照印疑误——16.6 “which one you use will depends on convenience”（主谓不一致，应为 depend）；正文照印未改。本章无数据表格；第 16 章 1/1 全部收官，下一章为第 17 章 Measurement（p342–356，书页 315–329）。

#### 17-01　Measurement（17.1–17.4，PDF p342→p349 上部，书页 315–322）

- **状态**：已完成（章内首半批）；成品 `markdown/1701-chapter17.md`，119 行，3 图（`fig17-1-coffee-consumption-barplot.png` p344、`fig17-2-coffee-consumption-gender.png` p345、`fig17-3-simpsons-paradox.png` p346，固定矩形裁切，图注散文块不进图），4 表（Table 17.1–17.4 均为规整矩形，走 GFM 管道表），1 脚注（Note 1 Bickel/Hammel/O'Connell 引文出处 *Science*），0 编号式、0 行间式（本批无 `$$`）。
- **内容**：章首导语（此前用代数表达式刻画效用/生产/供需函数，实际应用须用统计技术估计，**econometrics**）；五个分析问题 **Summarize**／**Estimate**／**Test**／**Forecast**／**Predict**；17.1 Summarize data（1,000 人在线调查；Table 17.1 咖啡杯数分布；barplot／Figure 17.1；按性别拆分 Table 17.2／Figure 17.2；**summary statistics**、**mean**、**conditional means**；总均值 1.28，男 1.24、女 1.39）；### EXAMPLE: Simpson's paradox（收入—消费分组同向、总方向反转；Figure 17.3；Table 17.3 伯克利 1973 秋研究生申请录取 Men 8442/44%、Women 4321/35%；Table 17.4 分系录取率，多数系小幅偏向女性；Note 1）；17.2 Test（样本男 1.23、女 1.39；$1.39-1.23=0.16$；附加假设下此差异概率约 9.6%，约 10 个样本出现 1 次，不能断定总体成立）；17.3 Estimating demand using experimental data（咖啡 \$15/磅拟降到 \$14；实验降价几周；季节/天气等其他因素；**randomized treatment**；**treatment group**／**control group**；实验应尽量贴近拟议政策）；17.4 Effect of treatment（随机发优惠券；赎回者自选、更价格敏感；**effect of treatment on the treated**；关键看消费者是否选择被处理）。
- **强调**：加粗 econometrics、summary statistics、mean、conditional means、Simpson's paradox、randomized treatment、treatment group、control group；斜体 same、choosing、choose；行内数学 $1.39-1.23=0.16$。
- **自查**：`page_check.py` p342–356 缺 0、白 0（15 页，章开工一次渲完）；`audit_md.py` PASS（3 张图引用全解析；Note 1 标记与定义双向匹配；`$$` 0 个成对；无格式化损伤；4 张表底稿结构校验通过）；`check_figure_edges.py` EDGE-CHECK OK（3 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p343/p346/p348 页眉 316/319/321 = PDF−27 复核偏移。
- **备注**：errata 新登记 3 条照印疑误（17.1 “woman appear”；17.4 “as whole” 缺冠词；男均值 1.24 与 1.23 前后不一致），正文照印未改；本批止于 17.4 尾段（p349 顶部 “will mimic the proposed policy as closely as possible.”），下一批 17-02 收 17.5–17.8 ＋ Summary ＋ Review Questions。

#### 17-02　Measurement（17.5–17.8 ＋ Summary ＋ Review Questions，PDF p349 下部→p356，书页 322–329）

- **状态**：已完成；成品 `markdown/1701-chapter17.md` 追加至 255 行，本批 2 图（`fig17-4-shift-in-supply.png` p352、`fig17-5-estimating-demand.png` p353，固定矩形裁切，图注散文块不进图），0 表，2 脚注（Note 2 Finkelstein 等 Oregon Health Insurance Experiment 出处；Note 3 Klick／Tababrok 恐怖警报警力与犯罪出处），0 编号式，4 个行间无编号式（全章 `$$` 成对 8 个、5 图、3 脚注）。
- **内容**：17.5 Estimating demand using observational data（**regression**／**conditional expectations**／**OLS**；data generation process；咖啡 $x_1$ 与复合商品 $x_2$；效用最大化式、$x_1=D(p_1,p_2,m)$、齐次性 $x_1=D(p_1/p_2,1,m/p_2)$；CPI／PCEPI；聚合 $x=D(p,m)$；### Functional form（Linear／Log-linear／Semi-log 三种需求形式，$b$、$d$ 为价格与收入弹性）；### Statistical model（误差项 $e_t$，对数需求式）；OLS 条件：价格与总支出不与误差项相关；**confounding effect**；世界市场供给年际波动（天气/政治/运输成本），单国视角价格外生；### Estimation（R／Stata；价格弹性 −0.077、收入弹性 0.34；价涨 1% 消费降 0.77%，需求缺乏弹性、估计较不精确））；17.6 Identification（单国供给曲线近乎水平，供给年际移动沿需求曲线留下均衡点，Fig 17.4；世界需求不可视价格外生；供需同时未知方向移动则两曲线都无法估计，Fig 17.5；**identification problem**）；17.7 What can go wrong?（KoffeeTime 公司冷饮 Koffeetino；衰退降价、繁荣提价；历史数据高价高销量同向，观测“需求曲线”向上倾斜；收入为 **confounding variable**；**missing variable bias**；与价格相关的遗漏变量造成偏误；实验为 **gold standard**，观测数据有时也可估因果效应）；17.8 Policy evaluation（policy change；**natural experiment**；2008 俄勒冈州低收入成人 Medicare 抽签，treatment group 获申请资格；处理组医疗利用更高、自付医疗支出与医疗债务更低、自评身心健康更好；提供参保机会≠向全人群扩面，申请者仍自选）；### EXAMPLE: Crime and police（correlation vs causation；高犯罪率辖区配更多警察，因果反向；DC 恐怖警报期增派警力的 natural experiment；犯罪率显著下降，尤其汽车盗窃；Note 3）；Summary（6 条）；Review Questions（3 题，Titanic 存活率悖论、抛硬币 5 次全正面概率、$x=e^{c+bp}$ 函数形式名称）。
- **强调**：加粗 regression、ordinary least squares、OLS、composite commodity、confounding effect、confounding variable、missing variable bias、omitted variables、identification problem、natural experiment、treatment group、control group、gold standard；斜体 “demand curve”、“bad times”、“natural experiment”；行内数学 $x_1,x_2,p_1,p_2,m,e_t,p_t,m_t,x_t,b,c,d,x=D(p,m),1/2,e^{c+bp}$。
- **自查**：`page_check.py` p342–356 缺 0、白 0（15 页，章开工一次渲完）；`audit_md.py` PASS（5 张图引用全解析；Note 1/2/3 标记与定义双向匹配；`$$` 成对 8 个、0 个 tag；4 张表底稿结构校验通过；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p350/p353/p355 页眉 323/326/328 = PDF−27 复核偏移。
- **备注**：errata 新登记 3 条照印疑误——17.5 “since it depend”（应 depends）；17.7 “price elasticity In econometric”（elasticity 后缺句号）；Note 3 作者 “Tababrok”（标准 Tabarrok，照印待核）；正文照印未改。第 17 章 5 图 4 表全部收官，下一章为第 18 章 Auctions（p357–376，书页 330–349）。

#### 18-01　Auctions（章首＋18.1–18.4，PDF p357→p368 上部，书页 330–341 上部）

- **状态**：已完成（章内首半批）；成品 `markdown/1801-chapter18.md`，239 行，0 图，0 表，4 脚注（Note 1 reservation price 见第 6 章脚注；Note 2 Milgrom／Klemperer 各拍卖形式均衡等价收入出处；Note 3 thalers 为 dollars 词源；Note 4 Moldovanu／Tietzel Goethe 二价拍卖出处），4 编号式（18.1–18.4）。
- **内容**：章首导语（拍卖为古老市场；OPEC 后内政部近海钻探权拍卖；FCC 无线电频谱拍卖；澳新私有化；OnSale 1997 年四千一百万美元成交额）；18.1 Classification of Auctions（**private-value auctions**／**common-value auctions**；### Bidding Rules：**English auction**、**reserve price**、**bid increment**；**Dutch auction**；**sealed-bid auction**；**philatelist auction**／**Vickrey auction**，按第二高价支付）；18.2 Auction Design（**economic mechanism design**；**Pareto efficiency**／**Profit maximization** 两目标；信息已知时设计问题 trivial；English 拍卖达效率、价格=次高价值；两投标人 $10/$100 四等概情形，期望收入 $33=\frac{1}{4}(10+11+11+100)$；利润最大化保留价 $100$，期望收入 $75$；该保留价非帕累托有效、类垄断死损；1990 新西兰频谱 Vickrey 拍卖胜出 NZ$100,000、次高仅 NZ$6；Dutch／sealed-bid 依赖信念、不保证有效配置；Vickrey 说真话占优，两人期望支付 $\operatorname{Prob}(b_1\ge b_2)[v_1-b_2]$；### EXAMPLE: Goethe's auction（1797 年《*Hermann and Dorothea*》出版商通信；1,000 塔勒被 Böttiger 泄露，出版商报最低价、获利 2,600 塔勒；36 家出版商竞争拍卖）；18.3 Other Auction Forms（eBay 近 3,000 万注册用户、2000 年 $50 亿成交；**bidding agent**／**proxy bidder**；**escalation auction** 最高与次高都付所报价；**everyone pays auction**；### EXAMPLE: Late Bidding on eBay（37% 末分钟出价、12% 末 10 秒；Bajari／Hortaçsu 不愿抬价、隐藏身份；Roth／Ockenfels 避免出价战；Pez 例 $2 保留价、$10 估值；sniping；implicit collusion）；18.4 Position Auctions（**position auction**；Google／Microsoft／Yahoo 广告位；$x_s$ 点击数、$v_s$ 单次点击价值、$b_s$ 出价；**generalized second price auction**／**GSP**；slot $s$ 利润 $(v_s-b_{s+1})x_s$；### Two Bidders（两位置两投标人；期望支付式；(18.1)；占优出价 $bx_1=v(x_1-x_2)+rx_2$；### More Than Two Bidders（3 位置 3 投标人；(18.2)(18.3)(18.4)；收入下界 $R_L$；4 投标人时 $r$ 换 $v_4$）；### Quality Scores（**quality score**；排序 $b_1q_1>b_2q_s>b_3q_3$；$p_1=b_2q_2/q_1$；历史点击率；按 cost/impressions 排序；用户 vote with their clicks）。
- **强调**：加粗 private-value auctions、common-value auctions、English auction、reserve price、bid increment、Dutch auction、sealed-bid auction、philatelist auction、Vickrey auction、economic mechanism design、Pareto efficiency、Profit maximization、bidding agent、proxy bidder、escalation auction、everyone pays auction、position auction、generalized second price auction、GSP、quality score；行内数学 $n,v_1,\ldots,v_n,p,b_1,b_2,v_1,v_2,v_s,x_s,b_s,r,q_s,p_1,p_2,p_3,R_L$。
- **自查**：`page_check.py` p357–376 缺 0、白 0（20 页，章开工一次渲完）；`audit_md.py` PASS（0 张图引用；Note 1/2/3/4 标记与定义双向匹配；`$$` 成对 24 个、4 个 tag；无格式化损伤；未命中项为行末断词碎片）；本批 0 图，无边检；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p358/p364/p368 页眉 331/337/341 = PDF−27 复核偏移。
- **备注**：errata 新登记 4 条照印疑误——章首 “oldest form of markets”（应为 forms）；18.3 “a way to avoiding bidding wars”（应为 to avoid）；18.4 “a equilibrium in prices”（应为 an）；Quality Scores 排序式第二项 $b_2q_s$ 下标按位次应为 $q_2$；正文照印未改。本批止于 18.4 Quality Scores 尾段，下一批 18-02 收 18.5–18.10 ＋ Summary ＋ Review Questions（含 Fig 18.1）。

#### 18-02　Auctions（18.5–18.10 ＋ Summary ＋ Review Questions，PDF p368 下部→p376，书页 341 下部–349）

- **状态**：已完成；成品 `markdown/1801-chapter18.md` 追加至 386 行，本批 1 图（`fig18-1-auction-revenue.png` p370，固定矩形裁切，图注散文块不进图、右缘 “Figure 18.1” 边注不进图），0 表，4 脚注（Note 5 McMillan 频谱权拍卖出处；Note 6 Feder 珠宝商欺诈和解 *New York Times*；Note 7 Gale／Shapley 稳定婚姻出处；Note 8 2007 诺贝尔机制设计奖 Hurwicz／Myerson／Maskin），编号式仍 4 个（18.1–18.4，本批无新 tag），全章 `$$` 成对 32 个。
- **内容**：18.5 Should you advertise on your brand?（自有品牌自然搜索 vs 付费点击；$v$ 点击价值，$x_a$／$x_{oa}$／$x_{on}$／$c(x_a)$；投放利润式与临界条件式；$x_{on}-x_{oa}$ 蚕食 organic clicks；无私蚕食退化为“价值高于平均成本”）；18.6 Auction revenue and number of bidders（$n$ 投标人随机抽取、保留价 0；期望收入 $\min(v_1,v_2)$；**second order statistic**；Fig 18.1 均匀分布 $[0,1]$ 下收入随人数趋近 1）；18.7 Problems with Auctions（English／Vickrey 达帕累托有效；易合谋，第 25 章 Philadelphia 古董商 pooling；可操纵退出；1993 澳大利亚卫星电视牌照 Ucom 两次违约、A$212M→A$117M、延迟一年开播付费电视；Note 5）；### EXAMPLE: Taking Bids Off the Wall（卖方虚构出价；纽约珠宝商 eBay 无保留价、员工一年 232,000+ 出价抬价 20%，$400,000 和解金；Note 6）；18.8 The Winner's Curse（**common-value auctions**；估计值 $v+\epsilon_i$；报估值则 $\epsilon_{max}>0$ 时赢者高估；**Winner's Curse**；共同价值下应低于估值出价、投标人越多越保守；NextWave 1996 FCC 频谱 $4.2B$ 63 牌照、1998 Chapter 11 破产）；18.9 Stable Marriage Problem（**two-sided matching models**；男女/学生/兄弟会/实习生配对；**deferred acceptance algorithm** 五步提议—拒绝流程；男性最优稳定匹配，角色对调得女性最优；波士顿/纽约学校匹配、住院医、器官捐赠；Note 7）；18.10 Mechanism Design（**economic mechanisms**；效率 vs 期望收入；机制设计是 **game theory** 的逆问题；**voting mechanisms**／**public goods mechanisms**／**externality**；私有信息；中心—消息—结果；**incentive compatibility constraint**；自愿参与约束暂略；不可分物品两人配置 $(x_1,x_2)$、**direct revelation mechanism**；$v_1-p\ge0$、$0\ge v_2-p$，$v_1\ge p\ge v_2$，价格取次高 $v_2$ 即 Vickrey 拍卖；Note 8）；Summary（6 条）；Review Questions（5 题，古董被芯私人/共同价值、$8/$10 保留价、两本书三学生密封投标、Ucom 效率与利润、便士罐共同价值与赢者诅咒）。
- **强调**：加粗 second order statistic、common-value auctions、Winner's Curse、two-sided matching models、deferred acceptance algorithm、economic mechanisms、game theory、voting mechanisms、public goods mechanisms、externality、incentive compatibility constraint、direct revelation mechanism、Vickrey auction；斜体 same、optimal、super；行内数学 $v,x_a,x_{oa},x_{on},c(x_a),n,v_1,\ldots,v_n,\min(v_1,v_2),\epsilon_i,\epsilon_{max},v,p,x_1,x_2$。
- **自查**：`page_check.py` p357–376 缺 0、白 0（20 页，章开工一次渲完）；`audit_md.py` PASS（1 张图引用全解析；Note 1–8 标记与定义双向匹配；`$$` 成对 32 个、4 个 tag；无格式化损伤；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（1 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p369/p373/p376 页眉 342/346/349 = PDF−27 复核偏移。
- **备注**：errata 新登记 2 条照印疑误——18.5 “Note that advertiser gets”（缺 the）；18.9 “always produce a stable matching”（应为 produces）；正文照印未改。第 18 章 1 图 0 表全部收官，下一章为第 19 章 Technology（p377–389，书页 350–362）。

#### 19-01　Technology（章首＋19.1–19.4，PDF p377→p382，书页 350–355）

- **状态**：已完成；成品 `markdown/1901-chapter19.md` 82 行，本批 4 图（`fig19-1-production-set.png` p379 生产集；`fig19-2-fixed-proportions.png` p380 固定比例；`fig19-3-perfect-substitutes.png` p381 完全替代；`fig19-4-convexity.png` p382 凸性），0 表，0 脚注，0 编号式（全行内数学）。
- **内容**：章首（厂商行为约束来自顾客／竞争者／自然；生产理论借消费者理论工具，产出可观测而效用不可直接观测）；19.1 Inputs and Outputs（**factors of production** 土地／劳动／资本／原材料；**Capital goods** 本身被生产出来的投入；**financial capital**／**physical capital**；flow 单位；不细分输入输出种类）；19.2 Describing Technological Constraints（**production set**；**production function** 给定输入下的最大产出；两输入 $f(x_1,x_2)$；**isoquant** 等产量线，与无差异曲线相似但标注的是产量而非效用水平）；19.3 Examples of Technology（Fixed Proportions $f(x_1,x_2)=\min\{x_1,x_2\}$，对应消费者理论完全互补；Perfect Substitutes $f=x_1+x_2$；Cobb-Douglas $Ax_1^a x_2^b$，$A$ 粗测生产规模、$a,b$ 测产出对投入的响应）；19.4 Properties of Technology（**monotonic**／**free disposal**；**convex**；**production techniques**；$(100a_1,100a_2)$ 与 $(100b_1,100b_2)$ 之间的加权平均 $(25a_1+75b_1,25a_2+75b_2)$ 仍可行，等产量线呈凸形）。
- **强调**：加粗 factors of production、Capital goods、financial capital、physical capital、technological constraints、production set、production function、isoquant、Cobb-Douglas production function、monotonic、free disposal、convex、production techniques；斜体 flow、kind、possible、maximum possible output、at least；行内数学 $x,y,f(x_1,x_2),x_1,x_2,\min\{x_1,x_2\},x_1+x_2,Ax_1^a x_2^b,A=1,a+b=1,y,z_1,z_2,a_1,a_2,b_1,b_2,100a_1,25a_1+75b_1$。
- **自查**：`page_check.py` p377–389 缺 0、白 0（13 页，章开工一次渲完）；`audit_md.py` PASS（4 张图引用全解析；无脚注；`$$` 0 个成对；无格式化损伤；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（4 张，切字 0、灰带 0，浅蓝底为原书图版底色 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p378/380/382 页眉 351/353/355 = PDF−27 复核偏移。
- **备注**：本批无新登记照印疑误。止于 19.4 尾段 “convexity is a very natural assumption.”；下一批 19-02 收 19.5–19.10 ＋两 EXAMPLE＋Summary＋Review Questions（含 Fig 19.5）。

#### 19-02　Technology（19.5–19.10 ＋两 EXAMPLE＋Summary＋Review Questions，PDF p383→p389，书页 356–362）

- **状态**：已完成；成品 `markdown/1901-chapter19.md` 追加至 221 行，本批 1 图（`fig19-5-short-run-production-function.png` p386，短期生产函数 $y=f(x_1,\bar{x}_2)$），0 表，0 脚注，6 个行间式（19.5 边际产量差商；19.6 TRS 两式；19.10 规模报酬三式），全章 `$$` 成对 14 个、0 编号 tag。
- **内容**：19.5 The Marginal Product（$MP_1,MP_2$；边际产量是速率；可比边际效用，但产出是可观测的具体数值）；19.6 The Technical Rate of Substitution（**TRS**；$\Delta y=MP_1\Delta x_1+MP_2\Delta x_2=0$，$TRS=-\,MP_1/MP_2$，可比 MRS）；19.7 Diminishing Marginal Product（农耕例子 100→200→90/80/70…；**law of diminishing marginal product**；其他投入固定前提）；19.8 Diminishing Technical Rate of Substitution（**diminishing TRS**；等产量线凸形；与边际产量递减相关但不同）；19.9 The Long Run and the Short Run（**immediately／eventually** 可行；**short run** 至少一要素固定、**long run** 全部可变；$\bar{x}_2$ 固定，短期生产函数 $f(x_1,\bar{x}_2)$；初始递增边际报酬后递减）；19.10 Returns to Scale（**constant／increasing／decreasing returns to scale**；$2f=f(2x_1,2x_2)$、$tf=f(tx_1,tx_2)$、$f(tx_1,tx_2)\gtrless t f$；replication 复制论证；输油管截面 4 倍；规模报酬递减多因遗漏某要素、本质短期现象；不同产量阶段可不同）；### EXAMPLE: Datacenters（机架/主板/可扩展，计算服务近似规模报酬不变）；### EXAMPLE: Copy Exactly!（Intel 晶圆厂“照抄到底”指令，复制既有工序最易扩产）；Summary（7 条）；Review Questions（6 题，$x_1^2x_2^2$、$4x_1^{1/2}x_2^{1/3}$、Cobb-Douglas $a+b$ 判别、TRS=−4 配 3 单位 $x_1$、花盆反证、递减边际产量与递增规模报酬可否并存）。
- **强调**：加粗 marginal product of factor 1、technical rate of substitution (TRS)、law of diminishing marginal product、diminishing technical rate of substitution、constant/increasing/decreasing returns to scale、Returns to scale；斜体 rate、can、other、holding the other factor fixed、ratio、amount、other factor、same isoquant、immediately、eventually、short run、long run、all、replicate、one、more；行内数学 $x_1,x_2,MP_1,MP_2,\Delta x_1,\Delta x_2,\Delta y,TRS,\bar{x}_2,t,f(tx_1,tx_2)$。
- **自查**：`audit_md.py` PASS（5 张图引用全解析；无脚注；`$$` 成对 14 个、0 tag；无格式化损伤；未命中项为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p383/387/389 页眉 356/360/362 = PDF−27 复核偏移。
- **备注**：errata 新登记 1 条照印疑误——Summary 7 “more that $t$”（应为 more than $t$）；正文照印未改。第 19 章 5 图 0 表全部收官，下一章为第 20 章 Profit Maximization（p390–408，书页 363–381）。

#### 20-01　Profit Maximization（章首＋20.1–20.5，PDF p390→p395 上部，书页 363–368）

- **状态**：已完成；成品 `markdown/2001-chapter20.md` 83 行，本批 0 图、0 表、0 脚注，1 个行间求和式（利润 $\pi=\sum p_i y_i-\sum w_i x_i$），0 编号 tag。
- **内容**：章首（承接第 19 章技术选择；本章研究厂商产量与生产方法选择；投入产出价格给定的竞争性市场）；20.1 Profits（收入减成本；机会成本／经济成本 vs 历史成本／会计成本；**rental rate**；流量与要素价格；资本设备隐含租金率）；20.2 The Organization of Firms（**proprietorship**／**partnership**／**corporation**；所有权与经营权分离）；20.3 Profits and Stock Market Value（跨期利润流量现值；**present value of the firm**；**stock market**；最大化利润现值＝最大化股票市值；不确定性下股票市值目标仍良定义）；20.4 The Boundaries of the Firm（“make or buy”；自有食堂／保洁／复印／差旅；垄断 vs 竞争性市场的采购排序；外包专业化）；20.5 Fixed and Variable Factors（**fixed factor**／**variable factor**；短期有固定要素、长期全部可变；长期可停产故最低利润为零；**quasi-fixed factors** 仅正产出才需支付）。
- **强调**：加粗 competitive market、Profits、opportunity costs、rental rate、proprietorship、partnership、corporation、present value of the firm、stock market、fixed factor、variable factor、quasi-fixed factors；斜体 all、would、flows、really；行内数学 $n,m,y_i,x_i,p_i,w_i,\pi,t,\bar{x}_2$。
- **自查**：`page_check.py` p390–408 缺 0、白 0（19 页，章开工一次渲完）；`audit_md.py` PASS（0 图引用；无脚注；`$$` 成对 2 个、0 tag；无格式化损伤；未命中项为行末断词碎片）；编码 LF、UTF8 无 BOM、无控制字符。
- **备注**：本批无新登记照印疑误。止于 20.5 尾段 “analyzing the economic behavior of the firm.”；下一批 20-02 收 20.6–20.9（含 Fig 20.1–20.3）。

#### 20-02　Profit Maximization（20.6–20.9，PDF p395 下部→p400，书页 368–373）

- **状态**：已完成；成品 `markdown/2001-chapter20.md` 追加至 175 行，本批 3 图（`fig20-1-isoprofit-tangency.png` p397 等利润线切点；`fig20-2-comparative-statics.png` p398 双面板 A/B 比较静态；`fig20-3-inverse-factor-demand.png` p400 反要素需求曲线），0 表，0 脚注，编号式 (20.1)。
- **内容**：20.6 Short-Run Profit Maximization（$x_2$ 固定 $\bar{x}_2$；$\max_{x_1} pf(x_1,\bar{x}_2)-w_1x_1-w_2\bar{x}_2$；$pMP_1(x_1^*,\bar{x}_2)=w_1$；边际产品价值等于要素价格；**isoprofit lines** 平行直线、斜率 $w_1/p$、纵截距 $\pi/p+w_2\bar{x}_2/p$；切点条件 $MP_1=w_1/p$）；20.7 Comparative Statics（$w_1$ 上升等利润线变陡、要素 1 需求下降；产出价格下降供给减少、供给曲线向上倾斜；要素 2 为短期固定要素，其价格只影响利润）；20.8 Profit Maximization in the Long Run（$\max_{x_1,x_2}pf(x_1,x_2)-w_1x_1-w_2x_2$；两要素各自 $pMP_i=w_i$；**factor demand curves**）；20.9 Inverse Factor Demand Curves（**inverse factor demand curve**；$pMP_1(x_1,x_2^*)=w_1$；边际产量递减故曲线向下倾斜）。
- **强调**：加粗 isoprofit lines、comparative statics、factor demand curves、inverse factor demand curve；斜体 value of the marginal product、increasing、decreasing、each；行内数学 $x_1,x_2,\bar{x}_2,p,w_1,w_2,MP_1,MP_2,\Delta x_1,\Delta y,\pi,x_1^*,x_2^*,y^*$。
- **自查**：`audit_md.py` PASS（3 张图引用全解析；无脚注；`$$` 成对 20 个、tag 1 个；无格式化损伤；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无控制字符。
- **备注**：本批无新登记照印疑误。止于 20.9 尾段 “holding factor 2 fixed at $x_2^*$.”；下一批 20-03 收 20.10–20.12＋EXAMPLE＋Summary＋RQ＋Appendix（含 Fig 20.4–20.5）。

#### 20-03　Profit Maximization（20.10–20.12＋EXAMPLE＋Summary＋Review Questions＋Appendix，PDF p400 中部→p408，书页 373–381）

- **状态**：已完成；成品 `markdown/2001-chapter20.md` 收官 369 行，本批 2 图（`fig20-4-technology-construction.png` p403 由等利润线构造技术；`fig20-5-tight-estimate.png` p404 观测更多选择收紧生产函数估计），0 表，0 脚注，编号式 (20.2)–(20.7)；全章 `$$` 成对 74 个、tag 7 个。
- **内容**：20.10 Profit Maximization and Returns to Scale（$\pi^*=py^*-w_1x_1^*-w_2x_2^*$；规模报酬不变＋正利润→翻倍投入产出利润翻倍，矛盾；长期竞争企业规模报酬不变时利润为零；扩张受阻三因：协调效率下降／垄断市场势力／其他企业进入压价）；20.11 Revealed Profitability（**feasible** 计划；两期价格与选择；**Weak Axiom of Profit Maximization (WAPM)**；式 (20.2)(20.3) 两条利润不等式；移项 (20.4)、合并 (20.5)、整理 (20.6)、差分 (20.7) $\Delta p\Delta y-\Delta w_1\Delta x_1-\Delta w_2\Delta x_2\ge0$；供给曲线非负斜率、要素需求曲线负斜率；等利润线下方阴影区域即可行技术；WAPM 一致的选择可重构技术估计）；20.12 Cost Minimization（利润最大化必同时成本最小化；问题分两步：先最小化给定产量成本，再选最优产量，下一章展开）；### EXAMPLE: How Do Farmers React to Price Supports?（\$40–60 billion 农业补贴；利润最大化下降价必减供给；大型 agribusiness 更可能是利润最大化者）；Summary（6 条）；Review Questions（8 题）；Appendix（Cobb-Douglas $x_1^a x_2^b$ 一阶条件；$pay=w_1x_1$、$pby=w_2x_2$；$x_1^*=apy/w_1$、$x_2^*=bpy/w_2$；供给函数 $y=(pa/w_1)^{a/(1-a-b)}(pb/w_2)^{b/(1-a-b)}$；$a+b=1$ 时供给函数良定义失效）。
- **强调**：加粗 Weak Axiom of Profit Maximization (WAPM)；斜体 feasible、really、requires、reconstruct；行内数学 $y^*,x_1^*,x_2^*,\pi^*,p^t,p^s,w_i^t,w_i^s,x_i^t,x_i^s,y^t,y^s,\Delta p,\Delta y,\Delta w_i,\Delta x_i,\pi_t,\pi_s,a,b,a+b$。
- **自查**：`audit_md.py` PASS（5 张图引用全解析；无脚注；`$$` 成对 74 个、tag 7 个；无格式化损伤；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（5 张，切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无 ASCII 双引号、无控制字符；抽 p401/405/407 页眉 374/378/380 = PDF−27 复核偏移。
- **备注**：errata 新登记 1 条照印疑误——式 (20.4) 左起第三项印为 $w_2^s x_1^t$，按对称性应为 $x_2^t$，正文照印未改。第 20 章 5 图 0 表全部收官，下一章为第 21 章 Cost Minimization（p409–422，书页 382–395）。

#### 21-01　Cost Minimization（章首＋21.1–21.3，PDF p409→p415，书页 382–388）

- **状态**：已完成；成品 `markdown/2101-chapter21.md` 本批 1 图（`fig21-1-cost-minimization.png` p411 成本最小化切点），0 表，0 脚注，编号式 (21.1)–(21.5)。
- **内容**：21.1 Cost Minimization（成本最小化问题 $\min_{x_1,x_2}w_1x_1+w_2x_2$ s.t. $f(x_1,x_2)=y$；成本函数 $c(w_1,w_2,y)$；等成本线 $w_1x_1+w_2x_2=C$、$x_2=C/w_2-(w_1/w_2)x_1$，斜率 $-w_1/w_2$；切点条件式 (21.1)；边界解／折点例外；式 (21.2) 产出不变、(21.3)(21.4) 双向不可降本、(21.5) 等号；条件要素需求 $x_1(w_1,w_2,y),x_2(w_1,w_2,y)$ 与利润最大化要素需求之别）；### EXAMPLE: Minimizing Costs for Specific Technologies（完全互补 $c=(w_1+w_2)y$；完全替代 $c=\min\{w_1,w_2\}y$；Cobb-Douglas $c=Kw_1^{a/(a+b)}w_2^{b/(a+b)}y^{1/(a+b)}$）；21.2 Revealed Cost Minimization（两期价格与选择；**Weak Axiom of Cost Minimization (WACM)** 两不等式；移项相加整理得 $(w_1^t-w_1^s)(x_1^t-x_1^s)+(w_2^t-w_2^s)(x_2^t-x_2^s)\le0$；差分 $\Delta w_1\Delta x_1+\Delta w_2\Delta x_2\le0$；条件要素需求向下倾斜；要素价格／产量上升成本必升）；21.3 Returns to Scale and the Cost Function（规模报酬与成本函数线性关系；平均成本 $AC(y)=c(w_1,w_2,y)/y$；报酬不变 $AC$ 恒定、递增报酬 $AC$ 递减、递减报酬 $AC$ 递增；此后成本函数简写为 $c(y)$）。
- **强调**：加粗 cost function、isocost lines、conditional factor demand functions／derived factor demands、Weak Axiom of Cost Minimization (WACM)、unit cost function、average cost function；斜体 all、level、price、would、less、per unit；行内数学 $w_i,x_i,y,c,\bar x_i$ 以外见正文。
- **自查**：`audit_md.py` PASS（1 张图引用全解析；无脚注；`$$` 成对；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（1 张，切字 0、灰带 0，浅蓝底 GRAYBG L/R）；编码 LF、UTF8 无 BOM、无控制字符。

#### 21-02　Cost Minimization（21.4–21.6＋Summary＋Review Questions＋Appendix，PDF p416→p422，书页 389–395）

- **状态**：已完成；成品 `markdown/2101-chapter21.md` 收官 353 行，本批 0 图 0 表，0 脚注，编号式 (21.6)(21.7)；全章 `$$` 成对 112 个、tag 7 个。
- **内容**：21.4 Long-Run and Short-Run Costs（短期要素 2 固定于 $\bar x_2$；短期成本函数 $c_s(y,\bar x_2)$；短期要素需求 $x_1^s(w_1,w_2,\bar x_2,y)$；长期成本函数 $c(y)$；长期要素需求 $x_i(w_1,w_2,y)$；$c(y)=c_s(y,x_2(y))$；长期可变要素需求 $x_1(w_1,w_2,y)=x_1^s(w_1,w_2,x_2(y),y)$）；21.5 Fixed and Quasi-Fixed Costs（固定成本 vs 准固定成本；长期无固定成本但可准固定成本）；21.6 Sunk Costs（沉没成本定义；办公室租约例题：借款 \$20,000、预付租金 \$12,000、家具 \$6,000、油漆 \$2,000、利息 \$2,000、家具残值 \$5,000，沉没部分含租金 \$12,000、利息 \$2,000、油漆 \$2,000、家具 \$1,000；五辆轻卡 \$100,000 购／\$80,000 售沉没 \$20,000；定制冲床残值为零全部沉没；支出按流量口径核算）；Summary（4 条）；Review Questions（5 题）；Appendix（Lagrangian $L=w_1x_1+w_2x_2-\lambda(f-y)$；一阶条件；$w_1/w_2$ 比值条件；Cobb-Douglas 代入法 $x_2=(yx_1^{-a})^{1/b}$；Lagrangian 三条件；$w_1x_1=\lambda ay$、$w_2x_2=\lambda by$；式 (21.6) $x_1=\lambda ay/w_1$、(21.7) $x_2=\lambda by/w_2$；$\lambda$ 闭式；条件要素需求两式；成本函数闭式；$a+b$ 与报酬递增／不变／递减对应）。
- **强调**：加粗 short-run cost function、long-run cost function、Fixed costs、Quasi-fixed costs、sunk cost；斜体 all、difference；行内数学 $\bar x_2,x_i^s,c_s,\lambda,a,b,a+b$ 等见正文。
- **自查**：`audit_md.py` PASS（1 张图引用全解析；无脚注；`$$` 成对 112 个、tag 7 个；无格式化损伤；未命中项为断词碎片）；`check_figure_edges.py` 沿用上批 1 图 OK；编码 LF、UTF8 无 BOM、无控制字符；抽 p416/419/422 页眉 389/392/395 = PDF−27 复核偏移。
- **备注**：errata 新登记 1 条照印疑误——21.6 “orginal furniture expenditure” 应为 original，正文照印未改。第 21 章 1 图 0 表全部收官，下一章为第 22 章 Cost Curves（p423–439，书页 396–412）。

#### 22-01　Cost Curves（22.1–22.4＋两个 EXAMPLE，PDF p423→p432 上部，书页 396–405）

- **状态**：已完成；成品 `markdown/2201-chapter22.md` 本批 6 图（`fig22-1-average-cost.png` p424 A/B/C 三面板 AFC/AVC/AC；`fig22-2-cost-curves.png` p427 AC/AVC/MC；`fig22-3-marginal-variable.png` p428 MC 下方面积=可变成本；`fig22-4-specific-costs.png` p429 $c=y^2+1$ 曲线；`fig22-5-two-plants.png` p430 A/B/C 两厂 MC 水平加总；`fig22-6-click-cost.png` p432 点击成本曲线），0 表，0 脚注，无编号式。
- **内容**：22.1 Average Costs（$c(y)=c_v(y)+F$；$AC=AVC+AFC$；AFC 趋零、AVC 最终上升、AC 呈 U 形）；22.2 Marginal Costs（MC 两种定义式；$MC(1)=AVC(1)$；AVC/AC 递减时 MC 在下、递增时 MC 在上，MC 过 AVC 与 AC 最低点；四点小结）；22.3 Marginal Costs and Variable Costs（MC 曲线下方面积=可变成本；离散 telescoping 恒等式；$c_v(y)=\sum MC$）；### EXAMPLE: Specific Cost Curves（$c(y)=y^2+1$：$c_v=y^2$、$c_f=1$、$AVC=y$、$AFC=1/y$、$AC=y+1/y$、$MC=2y$；$y_{\min}=1$、$AC=2$）；### EXAMPLE: Marginal Cost Curves for Two Plants（$\min_{y_1,y_2}c_1(y_1)+c_2(y_2)$ s.t. $y_1+y_2=y$；最优配置 $MC_1(y_1^*)=MC_2(y_2^*)=c$；MC 水平加总）；22.4 Cost Curves for Online Auctions（点击 $x$ 与成本 $c(x)$；$\max_x vx-c(x)$；价值=边际成本决定出价与点击量；竞价实验/引擎估计成本函数）。
- **强调**：加粗 cost curve、average cost/variable cost/fixed cost function、marginal cost curve、lower envelope；斜体 change、rate of change、average、marginal、optimal；行内数学 $c,c_v,F,AVC,AFC,AC,MC,AVC(y),y_{\min},c_i,MC_i,y_i^*,v,x$ 等见正文。
- **自查**：`audit_md.py` PASS（6 张图引用全解析；无脚注；`$$` 成对；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（6 张，切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无控制字符。

#### 22-02　Cost Curves（22.5–22.7＋Summary＋Review Questions＋Appendix，PDF p432 下部→p439，书页 405–412）

- **状态**：已完成；成品 `markdown/2201-chapter22.md` 收官 279 行，本批 5 图（`fig22-7-sac-lac.png` p434 SAC 与 LAC 切点；`fig22-8-envelope.png` p435 连续厂型包络；`fig22-9-discrete.png` p436 离散厂型包络；`fig22-10-lrmc-discrete.png` p437 离散长期 MC 分段；`fig22-11-lrmc-continuous.png` p438 连续长期/短期 MC），0 表，0 脚注，无编号式；全章 `$$` 成对 42 个、tag 0 个。
- **内容**：22.5 Long-Run Costs（长期无固定成本、可退出；$k$ 扮演 $\bar{x}_2$；$k(y)$ 为厂型条件要素需求；$c(y)=c_s(y,k(y))$；$c(y)\le c_s(y,k^*)$、$c(y^*)=c_s(y^*,k^*)$；$AC(y)\le AC_s(y,k^*)$；LAC 与 SAC 相切于 $y^*$；长期平均成本是短期平均成本下包络线）；22.6 Discrete Levels of Plant Size（四个离散厂型 $k_1$–$k_4$；任取 $y$ 选成本最低厂型；离散包络与连续包络定性一致）；22.7 Long-Run Marginal Costs（离散情形长期 MC 由各短期 MC 分段拼成；连续情形长期 MC=最优厂型对应的短期 MC）；Summary（4 条）；Review Questions（3 题）；Appendix（$\lim_{y\to0}c_v(y)/y=\lim c'(y)$，l'Hôpital 法则得 $c'(0)/1$；积分 $\int_0^y dc_v(x)/dx\,dx=c_v(y)$；链导法则 $dc/dy=\partial c_s/\partial y+\partial c_s/\partial k\cdot\partial k/\partial y$；最优厂型 $\partial c_s(y^*,k^*)/\partial k=0$，长期 MC=短期 MC）。
- **强调**：加粗 lower envelope；斜体 optimal；行内数学 $c_s,k,k(y),k^*,y^*,AC_s,SAC,LAC,SMC,SAC,LMC,LAC,MC_1,MC_2,MC_3,SAC_i$ 等见正文。
- **自查**：`audit_md.py` PASS（11 张图引用全解析；无脚注；`$$` 成对 42 个、tag 0 个；无格式化损伤；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（11 张，切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无控制字符；抽 p433/437/439 页眉 406/410/412 = PDF−27 复核偏移。
- **备注**：errata 新登记 2 条照印疑误——22.3 telescoping 恒等式第二项缺右圆括号 $)$；22.4 “How does the advertising discover” 应为 advertiser，正文照印未改。第 22 章 11 图 0 表全部收官，下一章为第 23 章 Firm Supply（p440–457，书页 413–430）。

#### 23-01　Firm Supply（23.1–23.5＋EXAMPLE: Pricing Operating Systems，PDF p440→p447，书页 413–420）

- **状态**：已完成；成品 `markdown/2301-chapter23.md` 本批 3 图（`fig23-1-demand-firm.png` p443 竞争企业面临的需求曲线；`fig23-2-mc-supply.png` p445 两处 $p=MC$ 交点、仅向上倾斜段可选；`fig23-3-avc-supply.png` p447 停业线以上 MC 段），0 表，0 脚注，无编号式。
- **内容**：23.1 Market Environments（技术约束→经济约束→市场约束；企业面临的需求曲线；market environment）；23.2 Pure Competition（价格接受者；企业需求曲线在市场价处水平、高价零销量、低价面对整条市场需求；与市场需求曲线的区别）；23.3 The Supply Decision of a Competitive Firm（$\max_y py-c(y)$；$MR=MC$；$\Delta R=p\Delta y$、$\Delta R/\Delta y=p$；$p=MC(y)$；利润增减双向推导）；23.4 An Exception（向下倾斜 MC 段排除；$p=MC$ 为必要非充分条件）；23.5 Another Exception（停业条件 $AVC(y)=c_v(y)/y>p$；供给曲线=向上倾斜且位于 AVC 以上的 MC 段）；### EXAMPLE: Pricing Operating Systems（MS-DOS 按装机数授权、签约后装机边际成本为零、相对竞争系统 \$50–\$100 优势、渗透率超 90%）。
- **强调**：加粗 technological/economic/market constraint、demand curve facing the firm、market environment、purely competitive、price taker、shutdown condition；斜体 any、necessary、sufficient、precisely；行内数学 $p,x,y,py,c(y),\Delta R,\Delta y,\Delta c,MC(y),c_v(y),F,AVC(y)$ 等见正文。
- **自查**：`audit_md.py` PASS（3 张图引用全解析；无脚注；`$$` 成对；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（3 张，切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无控制字符。

#### 23-02　Firm Supply（23.6–23.9＋EXAMPLE: Specific Cost Function＋Summary＋Review Questions＋Appendix，PDF p448→p457，书页 421–430）

- **状态**：已完成；成品 `markdown/2301-chapter23.md` 收官 297 行，本批 7 图（`fig23-4-profits.png` p449 利润矩形；`fig23-5-producer-surplus.png` p450 A/B/C 三面板生产者剩余三等价度量；`fig23-6-change-ps.png` p451 生产者剩余变动梯形；`fig23-7-specific-example.png` p452 $c=y^2+1$ 供给与剩余；`fig23-8-sr-lr.png` p453 短期/长期供给曲线；`fig23-9-lr-supply.png` p454 长期供给曲线；`fig23-10-constant-ac.png` p455 常数平均成本水平供给线），0 表，0 脚注，无编号式；全章 `$$` 成对 46 个、tag 0 个。
- **内容**：23.6 The Inverse Supply Function（$p=MC(y)$ 反供给函数；行业内各企业边际成本相同、总成本可不同）；23.7 Profits and Producer's Surplus（$yAC(y)=c(y)$；利润=收入−总成本；生产者剩余=收入−可变成本=利润+固定成本；三等价度量：收入盒减可变成本盒、MC 以上面积、盒+MC 以上面积；剩余变动=利润变动）；### EXAMPLE: The Supply Curve for a Specific Cost Function（$c=y^2+1$：$p=2y$、$S(p)=p/2$；$\pi(p)=p^2/4-1$；剩余三角形面积 $p^2/4$，恰为利润+固定成本）；23.8 The Long-Run Supply Curve of a Firm（$p=MC_l(y)=MC(y,k(y))$ 对比 $p=MC(y,k)$；长期可优化 $k$，SR/LR 供给在 $y^*$ 重合；长期更富有弹性；长期退出条件 $py-c(y)\ge0$、$p\ge c(y)/y$；长期供给=LAC 以上向上倾斜的 LMC）；23.9 Long-Run Constant Average Costs（常数规模报酬；长期供给=水平线 $c_{\min}$；$p=c_{\min}$ 供任意量、$p>c_{\min}$ 供任意大量、$p<c_{\min}$ 供零；复制论证）；Summary（4 条）；Review Questions（11 题）；Appendix（$\max_y py-c(y)$ s.t. $y\ge0$；一阶条件 $p-c'(y^*)=0$、二阶条件 $-c''(y^*)\le0$；$y^*>0$ 时 Presuming $p<AVC$ 则停产；比较所有驻点与 $y=0$ 取利润最大者）。
- **强调**：加粗 producer's surplus；斜体 same marginal cost、total、change、total；行内数学 $p^*,y^*,c_v,F,R,T,z,y',y^*,MC_l,k(y),k^*,y_{\min},c_{\min},c'(y^*),c''(y^*)$ 等见正文。
- **自查**：`audit_md.py` PASS（10 张图引用全解析；无脚注；`$$` 成对 46 个、tag 0 个；无格式化损伤；未命中项为断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（10 张，切字 0、灰带 0，浅蓝底 GRAYBG）；编码 LF、UTF8 无 BOM、无控制字符；抽 p450/454/457 页眉 423/427/430 = PDF−27 复核偏移。
- **备注**：errata 新登记 1 条照印疑误——23.7 “consistent with definition of producer's surplus” 缺定冠词 the，应为 with the definition，正文照印未改。第 23 章 10 图 0 表全部收官，下一章为第 24 章 Industrial Supply（p458–483，书页 431–456）。

- **状态**：已完成（章内首半批）；成品 `markdown/2401-chapter24.md` 本批 6 图（`fig24-1-industry-supply.png` p458 行业供给水平加总；`fig24-2-three-firms.png` p459 三企业短期均衡 A 零利润/B 正利润/C 亏损；`fig24-3-free-entry.png` p462 自由进入 1–4 企业供给曲线；`fig24-4-lr-segments.png` p463 长期均衡可行线段；`fig24-5-approx-lr.png` p464 近似长期水平供给；`fig24-6-taxation.png` p466 短期/长期计税归宿），0 表，0 脚注，无编号式。
- **内容**：24.1 Short-Run Industry Supply（$S(p)=\sum S_i(p)$ 水平加总）；24.2 Industry Equilibrium in the Short Run（交点定 $p^*$；$p=c(y)/y$ 零利润、$p>AC$ 正利润、$p<AC$ 亏损；$p>AVC$ 短期仍经营）；24.3 Industry Equilibrium in the Long Run（自由进入/进入壁垒；相同成本函数，$y^*$、$p^*=c(y^*)/y^*$；$p'$ 为最低非负利润交点）；24.4 The Long-Run Supply Curve（剔除 $p^*$ 以下及被更多企业供给曲线相交的段；企业越多供给越平；自由进入利润趋零；常数规模报酬类比）；### EXAMPLE: Taxation in the Long Run and in the Short Run（短期税负分担消费者+企业，长期全部转嫁给消费者；$P'_S=P'_D-t$）。
- **自查**：`audit_md.py` PASS；`check_figure_edges.py` EDGE-CHECK OK（6 张切字 0、灰带 0，浅蓝底 GRAYBG）；LF、UTF8 无 BOM。

- **状态**：已完成（章内第二半批）；成品 `markdown/2401-chapter24.md` 追加至 238 行，本批 1 图（`fig24-7-economic-rent.png` p471 土地经济租盒），0 表，2 脚注（Note 1 Taxi 社论出处；Note 2 Farming 引文出处），1 编号式（24.1）。
- **内容**：24.5 The Meaning of Zero Profits（零利润＝停止增长；各要素按市场价格/机会成本获酬；利润是资源配置信号）；24.6 Fixed Factors and Economic Rent（固定供给要素；土地/石油/人才/许可证；未计土地成本的“利润”即竞争性租，经济利润为零；历史成本无关；买入在位企业也是进入途径）；### EXAMPLE: Taxi Licenses in New York City（1986 牌照 \$100,000、日班 \$55/夜班 \$65、净 \$17,300/年、回报约 17%；提价只抬高牌照价值，司机工资不变）；24.7 Economic Rent（要素支付超出最低供给所需部分；石油/牌照/农地租；个人农户视角地租是成本；AVC 不含地租、AC 含地租；式 24.1 $rent=p^*y^*-c_v(y^*)$；等同生产者剩余）；24.8 Rental Rates and Prices（产出流量单位；出售价＝租金流现值）；### EXAMPLE: Liquor Licenses（密歇根每 1,500 居民一证；Ann Arbor 1983 牌照 \$80,000；现行执照持有者反对发证压价）；24.9 The Politics of Rent（法律限制进入创租；出租车牌照/酒类执照/烟草种植许可；在位者游说；**rent seeking** 纯社会浪费/无谓损失）；### EXAMPLE: Farming the Government（1996 前价格支持；1985 食品安全法限大农场，投资者拆地套补贴、拿补贴不种地；1996 法案拟 2002 退坡、1998 预算又恢复 60 亿补贴）。
- **自查**：`audit_md.py` PASS（7 图引用全解析；`$$` 成对、tag 1；注 [1,2] 双向匹配；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（7 张切字 0、灰带 0，浅蓝底 GRAYBG）；LF、UTF8 无 BOM、无控制字符。
- **备注**：errata 新登记 2 条照印疑误——24.6 EXAMPLE “Limosine”（疑 Limousine）、24.8 EXAMPLE “undoubtably”（疑 undoubtedly），正文照印未改。下一批 24-03（PDF p474–483，书页 447–456）：24.10 Energy Policy、24.11 Carbon Tax Versus Cap and Trade、Summary、Review Questions。

- **状态**：已完成（章末批，第 24 章收官）；成品 `markdown/2401-chapter24.md` 追加至 384 行，本批 4 图（`fig24-8-two-tiered-supply.png` p476 双轨制汽油供给跳段；`fig24-9-entitlement-program.png` p478  entitlement 计划供给曲线介于两条极端供给之间；`fig24-10-cost-emissions.png` p479 减排成本函数；`fig24-11-cap-trade-equilibrium.png` p480 碳税/许可证市场均衡），0 表，0 新脚注，0 新编号式（既有式 24.1 不变）。
- **内容**：24.10 Energy Policy（1974 OPEC 提价；Two-Tiered Oil Pricing 国产油按旧价、进口油按市价，供给曲线在国产油耗尽处跳段；汽油价由边际成本/进口油决定，双轨制只是国内生产者向炼油商的转移，不影响汽油供给与价格；Price Controls 区域价差引发短途贩运，70 年代中期油荒；The Entitlement Program 购进口油配券购国产油、边际油价为加权平均，补贴实际由国产油生产者承担；计划终弃，改征国产油暴利税）；24.11 Carbon Tax Versus Cap and Trade（Optimal Production of Emissions：两企业边际减排成本相等；$\min_{x_1,x_2} c_1(x_1)+c_2(x_2)$ s.t. $x_1+x_2=T$；A Carbon Tax：$t=MC_1(x_1)$，税率 $t^*$ 即达目标 $T$；Cap and Trade：可交易排污许可证 $p=MC_1(x_1)$，均衡许可证价＝最优碳税率 $t^*$；许可证分配方式不影响效率，游说属 **rent seeking** 成本，碳税相对不易被政治操纵）；Summary（4 条）；Review Questions（7 题）。
- **自查**：`audit_md.py` PASS（11 图引用全解析；`$$` 14 成对、tag 1；注 [1,2] 双向匹配；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（11 张切字 0、灰带 0，浅蓝底 GRAYBG）；LF、UTF8 无 BOM、无控制字符。
- **备注**：本批无新照印疑误。第 24 章 11 图 0 表全部收官，下一章为第 25 章 Monopoly（PDF p484–505，书页 457–478）。

- **状态**：已完成（章内首半批）；成品 `markdown/2501-chapter25.md`，本批 3 图（`fig25-1-linear-demand-monopoly.png` p487 线性需求垄断利润盒；`fig25-2-constant-elasticity-demand.png` p489 常数弹性需求；`fig25-3-linear-demand-taxation.png` p490 线性需求计税归宿），0 表，0 脚注，2 编号式（25.1、25.2）。
- **内容**：章引言（垄断＝*one* 企业、**monopoly**）；25.1 Maximizing Profits（$\max_y r(y)-c(y)$；$MR=MC$；$\Delta r/\Delta y=p+(\Delta p/\Delta y)y$；$MR(y)=p(y)[1+1/\epsilon(y)]$；式 25.1；不经营 $|\epsilon|<1$ 的无弹性段）；25.2 Linear Demand Curve and Monopoly（$p(y)=a-by$；$r(y)=ay-by^2$；$MR(y)=a-2by$；纵截距 $a$、MR 两倍陡；图 25.1）；25.3 Markup Pricing（式 25.2 $p(y)=MC(y^*)/(1-1/|\epsilon(y)|)$；加成率 $1/(1-1/|\epsilon(y)|)$；常数弹性常数加成；图 25.2）；### EXAMPLE: The Impact of Taxes on a Monopolist（常数边际成本；线性需求税分担一半：$a-2by=c+t$、$y=(a-c-t)/2b$、$\Delta p/\Delta t=1/2$；常数弹性 $\Delta p/\Delta t=1/(1-1/|\epsilon|)>1$；利润税 $\tau$ 不影响产量选择；图 25.3）。
- **强调**：加粗 monopoly；斜体 one、all、inelastic、constant、more；行内数学 $p(y),c(y),r(y),\Delta y,\Delta p,\Delta r,\epsilon(y),|\epsilon|,y^*,p(y^*),AC(y^*),MC+t,\tau$ 等见正文。
- **自查**：`audit_md.py` PASS（3 图引用全解析；无脚注；`$$` 成对、tag 2；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（3 张切字 0、灰带 0，浅蓝底 GRAYBG）；`page_check.py` 7 页缺 0 白 0；LF、UTF8 无 BOM、无控制字符；抽 p485/488/490 页眉 458/461/463 = PDF−27 复核偏移。
- **备注**：本批无新照印疑误。下一批 25-02（PDF p490–505，书页 463–478）：25.4 Inefficiency of Monopoly、25.5 Deadweight Loss of Monopoly、25.6 Natural Monopoly、25.7 What Causes Monopolies?、Summary、Review Questions、Appendix。

- **状态**：已完成（章末批，第 25 章收官）；成品 `markdown/2501-chapter25.md` 追加，本批 4 图（`fig25-4-inefficiency-monopoly.png` p491 垄断 vs 竞争产出/价格；`fig25-5-deadweight-loss-monopoly.png` p493 消费者/生产者剩余 A/B/C 与无谓损失；`fig25-6-natural-monopoly.png` p497 自然垄断边际成本/平均成本定价亏损区；`fig25-7-demand-minimum-efficient-scale.png` p499 双面板 A/B 需求相对 MES 规模），0 表，4 脚注，0 新编号式。
- **内容**：25.4 Inefficiency of Monopoly（垄断价高于边际成本；垄断产量低、消费者多受损；Pareto 效率判别；图 25.4）；25.5 Deadweight Loss of Monopoly（$p(y)>MC(y)$ 区间存在 Pareto 改进；生产者/消费者剩余 A 转移、B+C 无谓损失；图 25.5；### EXAMPLE: The Optimal Life of a Patent（专利 17 年；Nordhaus 17 年约达 90% 效率；Note 1）；### EXAMPLE: Patent Thickets（专利 length/width/height；Microsoft \$440M 购 InterTrust、\$900M 与 Sun 和解、2003-04 超 1,000 件；交叉授权筹码；初步禁令）；### EXAMPLE: Managing the Supply of Potatoes（Capper-Volstead 1922 豁免；United Potato Growers 2005、60% 面积、6.8M  sacks/100 磅、约 1.3B 份薯条；Note 2）；25.6 Natural Monopoly（固定成本大、边际成本小；$y_{MC}$ 有效但亏损；受规制厂位于 $(p_{AC},y_{AC})$；公共事业；补贴/国营两种方案；图 25.6）；25.7 What Causes Monopolies?（**minimum efficient scale (MES)** 相对需求规模；自由贸易缩小垄断势力；规制成本；合谋 **cartel**；历史偶然/进入阻止；图 25.7）；### EXAMPLE: Diamonds Are Forever（De Beers 1930、80%；库存/配额/混装盒/广告 \$110M；Note 3）；### EXAMPLE: Pooling in Auction Markets（拍卖围标 knockout；11/12 认罪、\$1,000–\$50,000、30 天居家监禁 \$30,000；Note 4）；### EXAMPLE: Price Fixing in Computer Memory Markets（DRAM；Infineon \$160M 罚金、四名高管入狱）；Summary（5 条）；Review Questions（12 题）；Appendix（$r(y)=p(y)y$；一阶 $r'(y)-c'(y)=0$；$p(y)+p'(y)y=c'(y)$；二阶 $r''(y)-c''(y)\le0$、$c''(y)\ge r''(y)$）。
- **强调**：加粗 inframarginal、patent、patent thicket、natural monopoly、minimum efficient scale (MES)、cartel、deadweight loss；斜体 proportion、per se、relative 及书名/报刊名。
- **自查**：`audit_md.py` PASS（7 图引用全解析；`$$` 52 成对、tag 2；注 [1,2,3,4] 双向匹配；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（7 张切字 0、灰带 0，浅蓝底 GRAYBG）；`page_check.py` 16 页缺 0 白 0；LF、UTF8 无 BOM、无控制字符。
- **备注**：errata 新登记 1 条——25.7 EXAMPLE “several mechanism”（疑 mechanisms），正文照印未改。下一章为第 26 章 Monopoly Behavior（PDF p506–529，书页 479–502）。

#### 26-01 Monopoly Behavior（PDF p506–519，书页 479–492）

- **状态**：已完成（章首批，第 26 章 1/2 批）；成品 `markdown/2601-chapter26.md` 新建，本批 4 图（`fig26-1-step-demand-first-degree.png` p481 双面板 A/B 阶梯需求＋MC；`fig26-2-smooth-demand-first-degree.png` p482 双面板 A/B 平滑需求＋MC、$x_1^0/x_2^0$；`fig26-3-second-degree-self-selection.png` p484 三面板 A/B/C 自选择、$x_1^0/x_2^0/x_1^m$；`fig26-4-third-degree-linear-demand.png` p489 双需求 $D_1/D_2$、$p_1^*/p_2^*$、$y_2^*/y_1^*$），1 表（Table 26.1 软件组件支付意愿，GFM 管道表，留档 PNG `table26-1-willingness-pay-software.png` 不入正文），4 脚注（Note 1 Ding 航空；Note 2 Dupuit 翻译；Note 3 期刊定价 Hamaker/Astle；Note 4 Houbeck 密歇根大学图书馆），0 新编号式。
- **内容**：章引言（竞争—垄断两端、垄断势力定价/差异化）；26.1 Price Discrimination（一级/二级/三级价格歧视分类）；26.2 First-Degree Price Discrimination（完全价格歧视＝按保留价出售、无消费者剩余、Pareto 有效；图 26.1/26.2；### EXAMPLE: First-degree Price Discrimination in Practice（Ding 系统、约低 30%；Note 1））；26.3 Second-Degree Price Discrimination（**nonlinear pricing**、批量折扣；自选择、**self select**；图 26.3 三面板；数量/质量歧视；### EXAMPLE: Price Discrimination in Airfares（yield management、unrestricted/restricted fare、头等/coach 舱；Dupuit 铁路定价引文；Note 2）；### EXAMPLE: Prescription Drug Prices（Zoloft 五国价格；支付能力/议价能力；单一价格利弊；Note 3、4））；26.4 Third-Degree Price Discrimination（两组逆需求 $p_1(y_1),p_2(y_2)$；$\max_{y_1,y_2} p_1y_1+p_2y_2-c(y_1+y_2)$；$MR_i=MC$；弹性条件 $p_i[1-1/|\epsilon_i|]=MC$；高价市场弹性更低；### EXAMPLE: Linear Demand Curves（$x_1=a-bp_1,x_2=c-dp_2$；图 26.4；只服务大市场情形）；### EXAMPLE: Calculating Optimal Price Discrimination（$D_1=100-p_1,D_2=100-2p_2,MC=20$；歧视价 $p_1^*=60,p_2^*=35$；统一定价 $y^*=70,p^*=43\frac13$）；### EXAMPLE: Price Discrimination in Academic Journals（图书馆 vs 个人、按地域；1984 北美图书馆高 67%、其他 34%；1986 英镑升值；Note 3、4））；26.5 Bundling（**bundles** 软件套件/杂志订阅；成本节约/互补/消费者行为；Table 26.1；分开卖 \$100 各、总收入 \$400）。
- **强调**：加粗 First/Second/Third-degree price discrimination、perfect price discrimination、nonlinear pricing、self select、bundles；斜体 extra、all、and、pretend、quantity、quality 及书名/报刊名。
- **自查**：`audit_md.py` PASS（4 图引用全解析；`$$` 34 成对、tag 0；注 [1,2,3,4] 双向匹配；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（4 张切字 0、灰带 0，浅蓝底 GRAYBG；留档表 PNG ok）；`page_check.py` 24 章页缺 0 白 0；LF、UTF8 无 BOM、无控制字符。
- **备注**：errata 新登记 3 条——26.3 两处 “willingess”（疑 willingness）；图 26.3 图注 “monpolist”（疑 monopolist）；26.5 “willingess”/“willingesses”（疑 willingness/willingnesses），正文照印未改。下一批 26-02（PDF p520–529，书页 493–502）：26.6 Two-Part Tariffs、26.7 Monopolistic Competition、26.8 A Location Model of Product Differentiation、26.9 Product Differentiation、26.10 More Vendors、Summary、Review Questions（图 26.5–26.8）。

#### 26-02 Monopoly Behavior（PDF p520–529，书页 493–502）

- **状态**：已完成（章末批，第 26 章 2/2 批收官）；成品 `markdown/2601-chapter26.md` 追加，本批 4 图（`fig26-5-two-part-tariff.png` p494 双份票价 Disneyland Dilemma 需求/MC/消费者剩余/骑行利润；`fig26-6-monopolistic-competition.png` p498 垄断竞争零利润均衡需求切 AC；`fig26-7-location-model.png` p499 选址模型双面板 A/B 市场份额；`fig26-8-no-equilibrium.png` p501 三厂商无纯策略均衡），0 表，3 脚注（Note 5 Oi 双份票价；Note 6 $p>c(y)/y$ 代数；Note 7 Hotelling 选址模型），0 新编号式。
- **内容**：26.5 Bundling 续段（捆绑 \$220/份、净收入 \$440；### EXAMPLE: Software Suites（Microsoft Office \$750/ street \$450、分项 \$1,565；Lotus Smart Suite \$1,730；Steve Lohr 1993-10-15 New York Times、50% 捆绑、年超 \$1B；**network externalities** 第 36 章））；26.6 Two-Part Tariffs（**two-part tariff**；Polaroid/剃须刀类比；Disneyland Dilemma 三假设；$p^*$、$x^*$、$(p^*-MC)x^*$；$p=MC$＋入场费收消费者剩余最优；图 26.5）；26.7 Monopolistic Competition（行业＝近似替代品厂商集合；*exactly*/*similar*/*identical*；**product differentiation**、**monopolistic competition**；自由进入；三条件：在需求曲线上／利润最大化／利润为零；需求与 AC 相切；零利润仍 Pareto 无效率；**excess capacity**；图 26.6）；26.8 A Location Model of Product Differentiation（Atlantic City 板道摊商；单点居中；双点 1/4–3/4 社会最优；可向中间移动抢客；L/R 厂商；图 26.7 A/B；电台古典—重金属类比；*inefficient*）；26.9 Product Differentiation（差异化过少；*very* 长板道两端；*excessive* 差异化；品牌身份/广告定位；*and and* 重复照印）；26.10 More Vendors（三厂商无均衡；Shift right/left、Jump right；四厂商及以上有均衡；图 26.8）；Summary（6 条）；Review Questions（4 题，RQ2 弹性 $\epsilon_1/\epsilon_2$、边际成本 $c$）。
- **强调**：加粗 two-part tariff、product differentiation、monopolistic competition、network externalities；斜体 each、lowest、marginal、exactly、similar、identical、positive、inefficient、very、excessive、no、too、its。
- **自查**：`audit_md.py` PASS（8 图引用全解析；`$$` 34 成对、tag 0；注 [1–7] 双向匹配；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（8 张切字 0、灰带 0，浅蓝底 GRAYBG；留档表 PNG ok）；`page_check.py` 10 页缺 0 白 0；LF、UTF8 无 BOM、无控制字符。
- **备注**：errata 新登 4 条——26.5 续段两处 “willingess”（并入 26.5 条）；26.9 “model suggest”（疑 suggests）；26.9 “and and”（连词重复）；26.10 “simpley”（疑 simply），正文照印未改。第 26 章全部 10 小节＋Summary＋RQ 收官，实测 8 图＋1 表留档。

#### 27-01 Factor Markets（PDF p530–541，书页 503–514）

- **状态**：已完成（章末批，第 27 章 1/1 批收官）；成品 `markdown/2701-chapter27.md`，本批 4 图（`fig27-1-factor-demand-monopolist.png` p506 垄断厂商要素需求 MRP 在 pMP 之下；`fig27-2-monopsony.png` p508 买方垄断 MR=MC、w(L)=a+bL 反供给；`fig27-3-minimum-wage.png` p509 最低工资 A 竞争市场／B 买方垄断双面板；`fig27-4-upstream-downstream-monopoly.png` p512 上下游垄断 MR_U/MR_D/D），0 表，0 脚注，5 编号式（27.1–27.5）。
- **内容**：27.1 Monopoly in the Output Market（边际收益=边际成本一般规则；$y=f(x)$、$R(y)=p(y)y$；**marginal product**、**marginal revenue**、**marginal revenue product**；$MRP_x=MR_y\times MP_x$；弹性形式 $p(y)[1-1/|\epsilon|]MP_x\le pMP_x$；垄断厂商 $MRP(x_m)=w$ 比竞争厂商 $pMP(x_c)=w$ 雇得少；图 27.1）；27.2 Monopsony（**monopsony**；**price taker**／**price maker**；$\max_x pf(x)-w(x)x$；$\Delta c=w\Delta x+x\Delta w$；$MC_x=w[1+1/\eta]$；线性供给 $w(x)=a+bx$、$MC_x=a+2bx$；图 27.2；### EXAMPLE: The Minimum Wage（竞争市场最低工资超额供给 $L_{mw}$；买方垄断下提最低工资至 $w_c$ 可增就业；图 27.3 A/B））；27.3 Upstream and Downstream Monopolies（**upstream monopolist**／**downstream monopolist**；$p(y)=a-by$、$y=x$；下游需求 $x=(a-k)/2b$；上游 $k=a-2bx$、$MR=a-4bx$、$y=(a-c)/4b$；集成垄断 $y=(a-c)/2b$，产量两倍；**double markup**；图 27.4）；Summary（7 条）；Review Questions（3 题）；Appendix（链式法则 $dR/dx=[p(y)+p'(y)y]f'(x)=MR\times MP$；买方垄断一阶条件 $pf'(x)=w(x)[1+1/\eta]$）。
- **强调**：加粗 marginal product、marginal revenue、marginal revenue product、value of the marginal product、monopsony、price taker、price maker、upstream monopolist、downstream monopolist、double markup；斜体 given、reduce、increase、supply、perfectly、increase、twice、four。
- **自查**：`audit_md.py` PASS（4 图引用全解析；`$$` 58 成对、tag 5；无脚注；无格式化损伤；多行公式压成单行 aligned）；`check_figure_edges.py` EDGE-CHECK OK（4 张切字 0、灰带 0，浅蓝底 GRAYBG）；`page_check.py` 12 页缺 0 白 0；LF、UTF8 无 BOM、无 CR 污染。
- **备注**：本章无照印疑误，errata 未新增。第 27 章 3 小节＋Example＋Summary＋RQ＋Appendix 收官，实测 4 图。

#### 28-01 Oligopoly（PDF p542–551，书页 515–524；首批 28.1–28.3）

- **状态**：已完成（章内首批，28.1–28.3）；成品 `markdown/2801-chapter28.md`，本批 3 图（`fig28-1-reaction-curve.png` p519 追随者反应曲线 f2(y1)、等利润线；`fig28-2-stackelberg-equilibrium.png` p522 Stackelberg／Cournot 均衡、厂商 1 等利润线；`fig28-3-price-leadership.png` p523 价格领导残余需求、MR、MC），0 表，2 脚注，3 编号式（28.1–28.3）。
- **内容**：章引言（**oligopoly**；垄断竞争属差异化进入特例；寡头关注少数厂商战略互动）；28.1 Choosing a Strategy（**duopoly**；同质产品四变量；**price leader**／**price follower**、**quantity leader**／**quantity follower**、**sequential game**、**simultaneous game**；**collude**、**cooperative game**；### EXAMPLE: Pricing Matching 低价保证削弱降价动机）；28.2 Quantity Leadership（**Stackelberg model**；IBM 主导厂商例；追随者问题 $\max_{y_2}p(y_1+y_2)y_2-c_2(y_2)$；$MR_2=p(y_1+y_2)+\Delta p/\Delta y_2\,y_2=MC_2$；**reaction function** $y_2=f_2(y_1)$；线性需求 $p=a-b(y_1+y_2)$、零成本；**isoprofit lines**；图 28.1；$\pi_2=ay_2-by_1y_2-by_2^2=\bar\pi_2$；$MR_2=a-by_1-2by_2$、$y_2=(a-by_1)/2b$；领导者问题 $\max_{y_1}p[y_1+f_2(y_1)]y_1-c_1(y_1)$；式 28.1／28.2；$\pi_1=(a/2)y_1-(b/2)y_1^2$、$y_1^*=a/2b$、$y_2^*=a/4b$、行业总产出 $3a/4b$；图 28.2）；28.3 Price Leadership（追随者按 $p=MC_2$ 供给 $S(p)$；图 28.3；**residual demand curve** $R(p)=D(p)-S(p)$；$\pi_1(p)=(p-c)R(p)$；代数例 $D(p)=a-bp$、$c_2=y_2^2/2$、$c_1=cy_1$、$S(p)=p$、$R(p)=a-(b+1)p$；式 28.3；$MR_1=a/(b+1)-2/(b+1)y_1=c$、$y_1^*=[a-c(b+1)]/2$）。
- **强调**：加粗 oligopoly、duopoly、price leader、price follower、quantity leader、quantity follower、sequential game、simultaneous game、collude、cooperative game、Stackelberg model、reaction function、isoprofit lines、residual demand curve；斜体 given、plus、lowest、residual。
- **自查**：`audit_md.py` PASS（3 图引用全解析；`$$` 54 成对、tag 3；脚注 [1,2] 双向匹配；无格式化损伤；多行公式压成单行 aligned）；`check_figure_edges.py` EDGE-CHECK OK（3 张切字 0、灰带 0，浅蓝底 GRAYBG）；`page_check.py` 10 页缺 0 白 0；LF、UTF8 无 BOM、无 CR 污染。
- **备注**：本批无照印疑误，errata 未新增。脚注 1（下章详述博弈论）、脚注 2（Stackelberg 生平 *Marktform und Gleichgewicht* 1934）已随段落注。

#### 28-02 Oligopoly（PDF p552–557，书页 525–530；续批 28.4–28.8）

- **状态**：已完成（28.4–28.8）；成品 `markdown/2801-chapter28.md`，本批 1 图（`fig28-4-cournot-equilibrium.png` p527 双反应曲线交点、阶梯调整路径与五个时点标签），0 表，1 脚注（Note 3 Cournot 生平），1 编号式（28.4）。
- **内容**：28.4 Comparing Price/Quantity Leadership（产量设定=产能选择；价格目录情形；模型适用性须看厂商实际决策）；28.5 Simultaneous Quantity Setting（**Cournot model**；期望产出 $y_2^e$；$\max_{y_1}p(y_1+y_2^e)y_1-c(y_1)$；反应函数 $y_1=f_1(y_2^e)$、$y_2=f_2(y_1^e)$；**Cournot equilibrium** 相互信念确认）；28.6 An Example of Cournot Equilibrium（线性需求零成本；$y_2=(a-by_1^e)/2b$、$y_1=(a-by_2^e)/2b$；图 28.4；对称解 $y_1^*=y_2^*=a/3b$、行业总产出 $2a/3b$）；28.7 Adjustment to Equilibrium（$y_1^{t+1}=f_1(y_2^t)$、$y_2^{t+1}=f_2(y_1^t)$；水平/垂直阶梯逼近；**stable equilibrium**；调整过程的预期不一致困难）；28.8 Many Firms in Cournot Equilibrium（$n$ 厂商、$Y=y_1+\cdots+y_n$；$p(Y)+\Delta p/\Delta Y\,y_i=MC(y_i)$；份额 $s_i=y_i/Y$；式 28.4 $p(Y)[1-s_i/|\epsilon(Y)|]=MC(y_i)$；垄断 $s_i=1$、竞争 $s_i\to0$ 退化两端）。
- **强调**：加粗 Cournot model、Cournot equilibrium、stable equilibrium；斜体 simultaneously、expected、optimal、beliefs、assuming、expects、actual。
- **自查**：`audit_md.py` PASS（4 图引用全解析；`$$` 92 成对、tag 4；脚注 [1,2,3] 双向匹配；无格式化损伤；多行公式压成单行 aligned）；`check_figure_edges.py` EDGE-CHECK OK（4 张切字 0、灰带 0，浅蓝底 GRAYBG）；`page_check.py` 6 页缺 0 白 0；LF、UTF8 无 BOM、无 CR 污染。
- **备注**：本批无照印疑误，errata 未新增。脚注 3（Cournot 生平 *Researches into the Mathematical Principles of the Theory of Wealth* 1838）已随段落注。

#### 28-03 Oligopoly（PDF p557–566，书页 530–539；末批 28.9–28.12＋两例＋Summary＋RQ）

- **状态**：已完成（章末批，第 28 章 3/3 批收官）；成品 `markdown/2801-chapter28.md`，本批 1 图（`fig28-5-cartel.png` p534 两厂商等利润线公切点轨迹、作弊诱惑），0 表，2 脚注（Note 4 Bertrand 生平、Note 5 Crandall 汽车配额引文），2 编号式（28.5、28.6）。
- **内容**：28.9 Simultaneous Price Setting（**Bertrand competition**；同质产品压价至边际成本；$\hat p$、$\epsilon$；competitive bidding 逻辑；竞争均衡是唯一均衡）；28.10 Collusion（**cartel**；联合利润最大化 $\max_{y_1,y_2}p(y_1+y_2)[y_1+y_2]-c_1(y_1)-c_2(y_2)$；两最优性条件 $MC_1(y_1^*)=MC_2(y_2^*)$；作弊激励；式 28.5 边际利润 $\Delta\pi_1/\Delta y_1$；式 28.6 整理 $-\Delta p/\Delta Y\,y_2^*>0$；$\Delta\pi_1/\Delta y_1>0$；零成本线性需求卡特尔解 $y_1^*+y_2^*=a/2b$；图 28.5 公切点轨迹）；28.11 Punishment Strategies（**punishment strategy**；$\pi_m$／$\pi_c$／$\pi_d$；卡特尔现值 $\pi_m+\pi_m/r$；作弊现值 $\pi_d+\pi_c/r$；$r<(\pi_m-\pi_c)/(\pi_d-\pi_m)$；永久回归 Cournot 威胁不可信，下章重复博弈）；### EXAMPLE: Price Matching and Competition（beat any price 借顾客刺探对手价格、维持卡特尔；\$700／\$675）；### EXAMPLE: Voluntary Export Restraints（1980s 日本汽车 VER；政府充当卡特尔执法第三方；\$2500／\$1000／\$10 billion／\$160,000／\$2500 tariff；restrict 斜体）；28.12 Comparison of the Solutions（串谋产量最低价格最高、Bertrand 竞争均衡产量最高价格最低，其余模型居中；差异化产品／跨期序贯选择；信息不完全）；Summary（7 条）；Review Questions（6 题）。
- **强调**：加粗 Bertrand competition、cartel、punishment strategy；斜体 restrict。
- **自查**：`audit_md.py` PASS（5 图引用全解析；`$$` 120 成对、tag 6；脚注 [1,2,3,4,5] 双向匹配；无格式化损伤；多行公式压成单行 aligned）；`check_figure_edges.py` EDGE-CHECK OK（5 张切字 0、灰带 0，浅蓝底 GRAYBG）；`page_check.py` 9 页缺 0，p566 墨量 533 为 RQ 末页两题低墨量，目视确认非渲染失败；LF、UTF8 无 BOM、无 CR 污染。
- **备注**：照印两处原文措辞，正文未改、errata 记：p533 引文 "joint industry projects"（疑为 profits 笔误）；p533 句 "firm 1 would want increase its output first"（疑缺 to）。脚注 4（Bertrand 法国数学家、Cournot 书评提出模型）、脚注 5（Robert Crandall, *The Brookings Review*, Summer 1984）已随段落注。

#### 29-01 Game Theory（PDF p567–572，书页 540–545；首批 29.1–29.3＋RPS 例）

- **状态**：已完成（章内首批，29.1–29.3＋RPS 例）；成品 `markdown/2901-chapter29.md`，本批 3 张支付矩阵截图（`table29-1-payoff.png` 表 29.1 占优策略均衡 1,2／0,1／2,1／1,0；`table29-2-nash.png` 表 29.2 纳什均衡 2,1／0,0／0,0／1,2；`table29-3-no-nash.png` 表 29.3 纯策略无纳什均衡 0,0／0,−1／1,0／−1,3），0 编号式，2 脚注（Note 1 Nash 生平、Note 2 Jennifer 8. Lee 引文）。
- **内容**：章引言（**game theory**；策略互动一般分析，可用于博弈/政治/经济行为）；29.1 The Payoff Matrix of a Game（两人有限策略；**payoff matrix**；top/bottom × left/right；**dominant strategy**、equilibrium in dominant strategies）；29.2 Nash Equilibrium（无占优策略例；**Nash equilibrium** 互为最优；Cournot 均衡即纳什均衡；多重纳什均衡；Table 29.2 两均衡 (top, left) 与 (bottom, right)）；29.3 Mixed Strategies（**pure strategy**；*randomize*；**mixed strategy**；各以 1/2 混合时 A 平均利润 0、B 1/2；表 29.3 混合策略均衡 A 顶 3/4 底 1/4、B 左 1/2 右 1/2）；### EXAMPLE: Rock Paper Scissors（RPS 协会；随机出招；人类难完全随机；Jennifer 8. Lee 引文）。
- **强调**：加粗 game theory、payoff matrix、dominant strategy、Nash equilibrium、pure strategy、mixed strategy；斜体 all、optimal、given、randomize。
- **自查**：`audit_md.py` PASS（3 表图引用全解析；无块级公式；脚注 [1,2] 双向匹配；无格式化损伤）；`check_figure_edges.py` EDGE-CHECK OK（3 张切字 0、灰带 0）；`page_check.py` 本章 16 页缺 0 白 0；LF、UTF8 无 BOM、无 CR 污染。
- **备注**：本批无照印疑误，errata 未新增。本章支付矩阵均为 2×2 带蓝底表头复杂矩阵，整框截图入 md 引用；脚注 1（Nash 1951、1994 诺奖、*A Beautiful Mind*）、脚注 2（Jennifer 8. Lee, *New York Times*, 2004-09-05）已随段落注。

#### 29-02 Game Theory（PDF p572–577，书页 545–550；续批 29.4–29.6＋Airline 例）

- **状态**：已完成（章内续批，29.4–29.6＋Airline 例）；成品 `markdown/2901-chapter29.md` 续批追加，本批 1 张支付矩阵截图（`table29-4-prisoner-dilemma.png` 表 29.4 囚徒困境 −3,−3／0,−6／−6,0／−1,−1，Confess/Deny 行 × Confess/Deny 列），0 编号式，3 脚注（Note 3 Axelrod、Note 4 Porter JEC、Note 5 Nomani 航司引文）。
- **内容**：29.4 The Prisoner's Dilemma（**prisoner's dilemma**；两人分室供认/否认；单方供认对方 6 月、双方否认 1 月、双方供认 3 月；支付=刑期负值；双方供认为唯一纳什均衡兼占优策略均衡；(deny,deny) Pareto 有效、(confess,confess) Pareto 无效；军备控制例、卡特尔作弊例；一次博弈 vs 不定次重复）；29.5 Repeated Games（固定次数末轮逆向 unravels；无限次重复可维持合作；Robert Axelrod 锦标赛；**tit for tat** 首轮合作、其后复制上轮对手行为；即时惩罚且宽容）；29.6 Enforcing a Cartel（双寡头定价博弈同囚徒困境结构；无限次重复 tit for tat 威胁维持高价；Joint Executive Committee 1881/1884/1885 价格战惩罚作弊者）；### EXAMPLE: Tit for Tat in Airline Pricing（Northwest 明尼阿波利斯夜航降价、Continental 跟进、Houston 主场反击；短到期票价作为信号；Golden Rule 反击威胁维持高价）。
- **强调**：加粗 prisoner's dilemma；斜体 whatever、fixed、indefinite、do、all。
- **自查**：`audit_md.py` PASS（4 表图引用全解析；无块级公式；脚注 [1,2,3,4,5] 双向匹配；无格式化损伤；p577 未命中词属 29.7 内容，归 29-03 边界）；`check_figure_edges.py` EDGE-CHECK OK（4 张切字 0、灰带 0）；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：本批无照印疑误，errata 未新增；脚注 3（Axelrod, *The Evolution of Cooperation*, Basic Books 1984）、脚注 4（Porter, *The Bell Journal of Economics*, 14, 2, Autumn 1983, 301–25）、脚注 5（Nomani, *Wall Street Journal*, 1990-10-09, B1）已随段落注。

#### 29-03 Game Theory（PDF p577–582，书页 550–555；末批 29.7–29.8＋Summary＋RQ）

- **状态**：已完成（章末批，第 29 章 3/3 批收官）；成品 `markdown/2901-chapter29.md` 续批追加，本批 1 张支付矩阵截图（`table29-5-sequential.png` 表 29.5 序贯博弈 1,9／1,9／0,0／2,1）＋2 张博弈树图（`fig29-1-extensive.png` 图 29.1 扩展式、`fig29-2-entry-deterrence.png` 图 29.2 进入威慑），0 编号式，0 新脚注（本章共 5 脚注已随前两批落）。
- **内容**：29.7 Sequential Games（同时博弈 vs 序贯；Stackelberg 领导者/跟随者；Table 29.5 两纳什均衡 (top,left) 与 (bottom,right)；**extensive form** 博弈树；逆向归纳得 (bottom,right) 均衡 A 得 2、B 得 1；(top,left) 不可信；B 承诺（*commit*／*limiting*）与雇佣律师约束选择）；29.8 A Game of Entry Deterrence（在位者/进入者序贯；Stay Out 1,9；Enter-Fight 0,2、Enter-Don't fight 2,1；均衡进入者进入、在位者不打；威胁不可信；过剩产能投资使反击威胁可信，进入者留在场外）；Summary（6 条）；Review Questions（6 题）。
- **强调**：斜体 commit、limiting、regardless、not。
- **自查**：`audit_md.py` PASS（7 图引用全解析；无块级公式；脚注 [1,2,3,4,5] 双向匹配；无格式化损伤；未命中均为行末断词碎片）；`check_figure_edges.py` EDGE-CHECK OK（7 张切字 0、灰带 0；两博弈树 GRAYBG 为图版自身浅蓝底）；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：照印一处原文缺图号，已记 errata：p581／554 句 "This changes the game tree to the form depicted in ."（按上下文应为 Figure 29.2）。本章 5 个支付矩阵/博弈树均为 2×2 带蓝底表头或浅蓝底图版，整框/整图截图入 md 引用。

#### 30-01 Game Applications（PDF p583–591 上半，书页 556–564；首批 30.1–30.3）

- **状态**：已完成（第 30 章 1/2 批）；成品 `markdown/3001-chapter30.md` 新建，本批 6 张支付矩阵截图（Table 30.1–30.6）＋1 张反应曲线图（Figure 30.1），0 新脚注。
- **内容**：30.1 Best Response Curves（best response 定义；Table 30.1 2,1／0,0／0,0／1,2；两张内嵌 best-response 小表；$c^*=b_c(r^*)$、$r^*=b_r(c^*)$；Nash 均衡＝信念与行动相互一致）；30.2 Mixed Strategies（Table 30.2 同格值；$r$/$c$ 概率记号；概率组合表；Row/Column 期望支付与 Δpayoff 分解；$c=1/3$、$r=2/3$ 临界点；Figure 30.1 三交点 (0,0)、(2/3,1/3)、(1,1)）；30.3 Games of Coordination（coordination games；Battle of the Sexes Table 30.3 2,1／0,0／0,0／1,2，focal point；Prisoner's Dilemma Table 30.4 −3,−3／0,−6／−6,0／−1,−1，重复博弈与签约两条出路；Assurance Games Table 30.5 4,4／1,3／3,1／2,2，先动＋可核查取信；Chicken Table 30.6 0,0／−1,1／1,−1／−2,−2，承诺锁定方向盘；How to Coordinate 五种协调情形对照）。
- **强调**：加粗 best response curves、best response、Nash equilibrium、coordination games、focal point；斜体 and、beliefs、actions、one、any、assurance。
- **自查**：`audit_md.py` PASS（7 图引用全解析；14 条 $$ 成对；无格式化损伤；未命中词均为行末断词碎片，p591 未命中段归 30-02 边界）；`check_figure_edges.py` EDGE-CHECK OK（7 张切字 0；fig30.1 GRAYBG 为图版自身浅蓝底；table30-6 BAND:B 为矩阵黑框下线，目视确认非残留灰带）；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：照印一处原文拼写 "choses"（p586／559 "If column choses c = 0"），已放大像素核实照印，未记 errata；本批无其他疑误。两张内嵌小表（best-response、概率组合）规整 3 列/2 列，走 GFM 管道表。

#### 30-02 Game Applications（PDF p591 中段–611，书页 564–584；末批 30.4–30.7＋例题＋Summary＋RQ）

- **状态**：已完成（第 30 章 2/2 批，本章收官）；成品追加到 `markdown/3001-chapter30.md`，本批 4 张支付矩阵截图（Table 30.7–30.10）＋10 张图（Figure 30.2–30.11），2 条脚注。
- **内容**：30.4 Games of Competition（zero-sum games、mixed strategy；Table 30.7 50,−50／80,−80／90,−90／20,−20；Row 期望 $50p+90(1-p)$、$80p+20(1-p)$ 得 $p=.7$；Column 期望 $50q+80(1-q)$、$90q+20(1-q)$ 得 $q=.6$；均衡期望支付 62；Figure 30.2 Row's strategy、30.3 Column's strategy、30.4 Best response curves）；30.5 Games of Coexistence（hawk-dove game；Table 30.8 −2,−2／4,0／0,4／2,2；$H=-2p+4(1-p)$、$D=2(1-p)$、均衡 $p=1/2$；evolutionarily stable strategy／ESS；Figure 30.5；脚注 1 Maynard Smith）；30.6 Games of Commitment（simultaneous moves、sequential moves、commitment；The Frog and the Scorpion Figure 30.6 末叶 −10,5／5,3／0,0、Figure 30.7 善良版本 −10,2／5,3／0,0；The Kindly Kidnapper Figure 30.8 −5,5／5,3／−3,−10；When Strength Is Weakness Table 30.9 0,0／4,1／0,5／2,3，脚注 2 Baldwin and Meese；Savings and Social Security Table 30.10 2,−1／1,0／3,−1／−2,−2，Figure 30.9 扩展形式博弈树；EXAMPLE: Dynamic inefficiency of price discrimination；Hold Up Figure 30.10 1300,0／0,−100／0,1300）；30.7 Bargaining（Nash bargaining model、Rubinstein bargaining model；Alice/Bob 日折现 α/β，三期议价；Figure 30.11 双面板；无限期解 Payoff to Alice $=(1-\beta)/(1-\alpha\beta)$、Payoff to Bob $=\beta(1-\alpha)/(1-\alpha\beta)$；The Ultimatum Game、social norms）；Summary 8 条；Review Questions 5 题。
- **强调**：加粗 zero-sum games、mixed strategy、hawk-dove game、evolutionarily stable strategy、ESS、simultaneous moves、sequential moves、commitment、Nash bargaining model、Rubinstein bargaining model、social norms；斜体 minimum、maximize、$x_A$、$x_B$。
- **自查**：`audit_md.py` PASS（21 图引用全解析；28 条 $$ 成对；脚注 [1, 2] 双向匹配；无格式化损伤；未命中词均为行末断词碎片与图内轴标签/末叶标签）；`check_figure_edges.py` EDGE-CHECK OK（21 张切字 0；fig 系列 GRAYBG 为图版自身浅蓝底；table30-6 BAND:B 为矩阵黑框下线，目视确认非残留灰带）；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：errata 新登记 3 条照印疑误——30.5 "indispensible"（indispensable）、30.6 Hold Up "buy has to pay"（but）、30.7 Ultimatum "We will the ultimatum game"（漏动词），正文照印未改。表图按表格口径完整保留表号行与表题（与插图"图注不入图"口径相反）；图 30.10/30.11 图版内的图注散文已甩出图外。

#### 31-01 Behavioral Economics（PDF p612–627，书页 585–600；末批 31.1–31.5＋例题＋Summary＋RQ）

- **状态**：已完成（第 31 章 1/1 批，本章收官）；成品 `markdown/3101-chapter31.md` 新建；纯文字章、0 图 0 表，15 条脚注。
- **内容**：31.1 Framing Effects in Consumer Choice（The Disease Dilemma Treatment A/B/C/D；Anchoring Effects；Bracketing；Too Much Choice；Constructed Preferences）；31.2 Uncertainty（Law of Small Numbers；Asset Integration and Loss Aversion）；31.3 Time（Discounting 三期效用 $u(c_1)+\delta u(c_2)+\delta^2 u(c_3)$、$MRS_{12}=\delta MU(c_2)/MU(c_1)$、$MRS_{23}=\delta MU(c_3)/MU(c_2)$、双曲贴现因子 $1/(1+kt)$；Self-control；EXAMPLE: Overconfidence）；31.4 Strategic Interaction and Social Norms（Ultimatum Game；Fairness、punishment games）；31.5 Assessment of Behavioral Economics；Summary 12 条；Review Questions 5 题。
- **强调**：加粗 behavioral economics、framed、framing effects、positive framing、negative framing、anchoring effect、asset integration hypothesis、excess risk aversion、risk averse、loss averse、sunk cost fallacy、exponential discounting、hyperbolic discounting、time inconsistency、self-control、commitment devices、overconfidence、behavioral game theory、ultimatum game、strategy method、fairness norms、punishment games；斜体 were、discovering、explain、same、next、before、do。
- **自查**：`audit_md.py` PASS（0 图引用；6 条 $$ 成对；脚注 [1–15] 双向匹配；无格式化损伤；未命中词均为行末断词碎片）；本章无图，不跑 `check_figure_edges.py`；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：errata 新登记 6 条照印疑误——31.2 "loosing"（losing）；31.3 Self-control "another desert"×2（dessert）；Summary 8 "Peole"（People）；Summary 11 "unfairm"（unfair）；Summary 12 "even if harms themselves"（it harms）；脚注 11 作者 "J. L. Kitsch"（Knetsch，照印待核），正文照印未改。

#### 32-01 Exchange（PDF p628–636，书页 601–609；首批 32.1–32.4）

- **状态**：已完成（第 32 章 1/3 批，本章进行中）；成品 `markdown/3201-chapter32.md` 新建；3 图（Fig 32.1–32.3）、0 表、脚注 1–2。
- **内容**：32.1 The Edgeworth Box（两人两商品、$X_A=(x_A^1,x_A^2)$、$X_B=(x_B^1,x_B^2)$、可行分配两式、初始禀赋分配、final allocation）；32.2 Trade（禀赋点 $W$、透镜状互利区域、移到 $M$、绝对差交换量）；32.3 Pareto Efficient Allocations（四条等价表述、内部相切、Pareto set／contract curve、合同曲线由 A 原点到 B 原点）；32.4 Market Trade（拍卖人、gross/net/excess demand、$e_A^1=x_A^1-\omega_A^1$、disequilibrium、market／competitive／Walrasian equilibrium、两代理人无差异曲线相切）。
- **强调**：加粗 partial equilibrium、general equilibrium、pure exchange、Edgeworth box、allocation、feasible allocation、initial endowment allocation、final allocation、Pareto efficient allocation、Pareto set、contract curve、gross demand、net demand、excess demands、disequilibrium、equilibrium、market equilibrium、competitive equilibrium、Walrasian equilibrium；斜体 will、pair、total、his、our、both、some、all、particular、types、same。
- **自查**：`audit_md.py` PASS（3 图引用解析 0 失败；6 条 $$ 成对；脚注 [1,2] 双向匹配；无格式化损伤；未命中词均为行末断词碎片及 32.5 节边界内容）；`check_figure_edges.py` OK（CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底）；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 32.4 尾段 "the two agents' indifference curves must be tangent to each other."；下一批 32-02 收 32.5 The Algebra of Equilibrium、32.6 Walras' Law、32.7 Relative Prices、EXAMPLE: An Algebraic Example of Equilibrium、32.8 The Existence of Equilibrium（含 Fig 32.4）。

#### 32-02 Exchange（PDF p636–642 中部，书页 609–615；第二批 32.5–32.8＋EXAMPLE）

- **状态**：已完成（第 32 章 2/3 批，本章进行中）；成品 `markdown/3201-chapter32.md` 追加；1 图（Fig 32.4）、0 表、无新脚注。
- **内容**：32.5 The Algebra of Equilibrium（总需求=总供给两式改写为净需求和为零、$e_A^1=x_A^1-\omega_A^1$、aggregate excess demand $z_1=e_A^1+e_B^1$）；32.6 Walras' Law（$p_1z_1+p_2z_2\equiv0$，由两代理人预算约束相加推得，$k$ 商品只需 $k-1$ 个市场出清、第 $k$ 个自动出清，需 $p_2>0$）；32.7 Relative Prices（仅 $k-1$ 个独立价格、价格乘 $t>0$ 预算集不变、numeraire price、$t=1/p_1$）；EXAMPLE: Cobb-Douglas $u_A=(x_A^1)^a(x_A^2)^{1-a}$、B 方参数 $b$、四需求函数、$m_A/m_B$ 由禀赋定值、令 $p_2=1$ 后 $p_1^*=\frac{a\omega_A^2+b\omega_B^2}{(1-a)\omega_A^1+(1-b)\omega_B^1}$；32.8 The Existence of Equilibrium（存在性问题、方程数=未知数数论证被证谬误、关键假设 aggregate excess demand 连续：个人需求连续需凸偏好，或消费者相对市场规模都很小）。
- **强调**：加粗 net demands、aggregate excess demand function、net demand、excess demand、aggregate excess demand、Walras' law、numeraire、existence of a competitive equilibrium、continuous function；斜体 value of aggregate excess demand is identically zero、all、value of agent A's net demand is zero、one、independent、equilibrium、any。
- **自查**：`audit_md.py` PASS（4 图引用解析 0 失败；72 条 $$ 成对；脚注 [1,2] 双向匹配；无格式化损伤；未命中词均为行末断词碎片及 32.9 节边界内容）；`check_figure_edges.py` OK（4 张 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底）；CR=0、UTF8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 32.8 尾段 "the equilibrium theory will have content."；下一批 32-03 收 32.9–32.13、EXAMPLE: Monopoly in the Edgeworth Box、Summary、Review Questions（含 Fig 32.5–32.8）。

#### 32-03 Exchange（PDF p642 下半–654，书页 615–627；收官批 32.9–32.13＋Appendix）

- **状态**：已完成（第 32 章 3/3 批，本章收官）；成品 `markdown/3201-chapter32.md` 追加；4 图（Fig 32.5–32.8）、0 表、无新脚注。
- **内容**：32.9 Equilibrium and Efficiency（竞争均衡是 Pareto 有效、两组偏好集不相交的图示论证）；32.10 The Algebra of Efficiency（反证法、(32.1)–(32.4) 可行与偏好式、两式相加得矛盾，First Theorem of Welfare Economics）；EXAMPLE: Monopoly in the Edgeworth Box（price offer curve、A 取 B offer curve 上效用最高点、相切于 B offer curve 而非 B 无差异曲线，垄断配置 Pareto 无效；完全差别垄断者沿 B 过 W 的无差异曲线压价，抽取全部 B 剩余，配置有效）；32.11 Efficiency and Equilibrium（Second Theorem：凸偏好下 Pareto 有效配置可为某组价格下的均衡，非凸偏好反例 Fig 32.8）；32.12 Implications of the First Welfare Theorem（消费外部性、竞争性行为假设、消费者相对市场足够小；竞争市场信息节约）；32.13 Implications of the Second Welfare Theorem（配置与分配可分离、价格两角色、lump-sum 转移 vs 从价扭曲税、劳动禀赋课税不可观测的现实问题）；Summary 9 条、Review Questions 5 条；Appendix（B 方效用固定下最大化 A 效用的 Lagrangian、四个 FOC、$MRS_A=MRS_B=\mu_1/\mu_2$、与消费者选择条件 $p_1/p_2$ 对照、shadow prices / efficiency prices）。
- **强调**：加粗 First Theorem of Welfare Economics、price offer curve、Second Theorem of Welfare Economics、consumption externality、distortionary tax、shadow prices、efficiency prices；斜体 is、not、y-allocation、x-allocation、X、W、offer curve、allocative、distributive、endowment、choices、could、might、imagine。
- **自查**：`audit_md.py` PASS（8 图引用解析 0 失败；114 条 $$ 成对；tag 8 个；脚注 [1,2] 双向匹配；无格式化损伤；未命中词均为行末断词碎片）；`check_figure_edges.py` OK（8 张 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 Appendix 末句 "the conditions describing individual maximization in a market environment are virtually the same."；第 32 章收官，下一批 33-01 Production（PDF p655 起）。

#### 33-01 Production（PDF p655–661 顶，书页 628–634；首批 33.1–33.5）

- **状态**：已完成（第 33 章 1/3 批）；成品 `markdown/3301-chapter33.md` 新建；4 图（Fig 33.1–33.4）、0 表、无脚注。
- **内容**：章首两段（纯交换一般均衡扩展到生产；最小主体集＝一消费者一厂商两商品，**Robinson Crusoe economy**）；33.1 The Robinson Crusoe Economy（双重角色、闲暇/椰子偏好、劳动横轴、生产函数递减报酬、无差异曲线斜率＝生产函数斜率，MPL＝MRS）；33.2 Crusoe, Inc.（角色轮换、劳动市场与椰子市场、Crusoe, Inc. 唯一股东、工资率待确定、椰子 numeraire、均衡时椰子供需与劳动供需相等）；33.3 The Firm（利润 $\pi=C-wL$、$C=\pi+wL$、isoprofit lines、相切条件 MPL＝$w$、垂直截距＝以椰子计的最大利润 $\pi^*$、派股息给 Robinson）；33.4 Robinson's Problem（收 $\pi^*$ 股息、劳动—消费选择、无差异曲线正斜率、最大劳动量 $\bar L$、禀赋点 $(\pi^*,0)$、最优处消费—闲暇 MRS＝工资率）；33.5 Putting Them Together（叠加 33.2/33.3 得 Fig 33.4；市场结果与直接决策相同；MRS＝MPL；一人经济用市场多余，多人经济分散决策才有意义；价格反映消费者边际评价）。
- **强调**：加粗 Robinson Crusoe economy、production function；斜体 extra。
- **自查**：`audit_md.py` PASS（4 图引用解析 0 失败；4 条 $$ 成对；tag 0；脚注空集；无格式化损伤；未命中词均为行末断词碎片，p661 未命中属 33.6 边界归 33-02）；`check_figure_edges.py` OK（4 张 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 33.5 末句 "the decisions will reflect the marginal values that consumers place on the goods."；下一批 33-02 收 33.6–33.10（Fig 33.5–33.8）。

#### 33-02 Production（PDF p661 末–668 上半，书页 634–641；第二批 33.6–33.10）

- **状态**：已完成（第 33 章 2/3 批）；成品 `markdown/3301-chapter33.md` 追加；4 图（Fig 33.5–33.8，33.8 为 A/B/C 三面板作一张）、0 表、无脚注。
- **内容**：33.6 Different Technologies（递减报酬→递减规模报酬；CRS 单投入生产函数为过原点直线、竞争厂商零利润；IRS 下平均成本>边际成本、负利润、不存在使需求=供给的价格；**nonconvexity** 生产集非凸；凸技术凸偏好下价格已足，非凸需远离当前位置的斜率信息；小范围 IRS 无碍竞争市场）；33.7 Production and the First Welfare Theorem（生产经济 First Theorem：竞争均衡 Pareto 有效；三点保留意见：与分配无关、均衡须存在、排除 **production externalities** 与 **consumption externalities**）；33.8 Production and the Second Welfare Theorem（生产集也须凸，排除 IRS；CRS/DRS 下 Second Theorem 成立，需再分配禀赋与所有权份额）；33.9 Production Possibilities（另商品 fish；**production possibilities set** 与 **production possibilities frontier**；Robinson 10 磅鱼/20 磅椰子每小时，$F=10L_f$、$C=20L_c$、$L_c+L_f=10$，解得 $F/10+C/20=10$；**marginal rate of transformation**，2:1）；33.10 Comparative Advantage（Friday 20 磅鱼/10 磅椰子每小时，$F/20+C/10=10$；Friday MRT $-1/2$、Robinson MR $-2$；Friday 鱼、Robinson 椰子各有 **comparative advantage**；联合生产可能性集先按 Friday 斜率 $-1/2$ 后 Robinson 斜率 $-2$，单一 kink；多种方式呈 rounded 结构）。
- **强调**：加粗 nonconvexity、production externalities、consumption externalities、production possibilities set、production possibilities frontier、marginal rate of transformation、comparative advantage；斜体 no、output、linear、kink、rounded。
- **自查**：`audit_md.py` PASS（8 图引用解析 0 失败；24 条 $$ 成对；tag 0；脚注空集；无格式化损伤；未命中词均为断词碎片，p668 未命中属 33.11 边界归 33-03）；`check_figure_edges.py` OK（8 张 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 33.10 末句 "as depicted in Figure 33.7."；下一批 33-03 收 33.11–33.14＋Summary、Review Questions、Appendix（Fig 33.9–33.10）。

#### 33-03 Production（PDF p668 下半–676，书页 641–649；收官批 33.11–33.14＋Summary/RQ/Appendix）

- **状态**：已完成（第 33 章 3/3 批收官）；成品 `markdown/3301-chapter33.md` 追加；2 图（Fig 33.9–33.10）、0 表、无脚注。
- **内容**：33.11 Pareto Efficiency（总消费束 $(X^1,X^2)$、Edgeworth box 套在生产可能性前沿上；Pareto set＝相互相切轨迹；消费 MRS 相等到 MRT；MRS=1、MRT=2 例；均衡生产点与均衡消费点）；33.12 Castaways, Inc.（Robinson/Friday 两股东、四商品；利润最大化问题 $\max p_C C+p_F F-w_C L_C-w_F L_F$；$L^*=w_C L_C^*+w_F L_F^*$；$\pi=p_C C+p_F F-L^*$；等利润线 $C=(\pi+L^*)/p_C-p_F F/p_C$；相切条件 MRT=$-p_F/p_C$；任意多家厂商同价同条件；价格比衡量 MRT＝机会成本）；33.13 Robinson and Friday as Consumers（工资＋股息回流、Walras' law 变体；MRS＝价格比＝MRT；价格是相对稀缺性信号，含技术稀缺与消费稀缺）；33.14 Decentralized Resource Allocation（私人效用目标与社会效率目标；凸禀赋再分配下 Second Theorem；竞争市场去中心化、利润信号；逐个体决策）；Summary 7 条；Review Questions 5 条（RQ1 椰子 \$6/鱼 \$3 比价）；Appendix（$X^1=x_A^1+x_B^1$、$X^2=x_A^2+x_B^2$；**transformation function** $T(X^1,X^2)=0$；MRT=$dX^2/dX^1=-(\partial T/\partial X^1)/(\partial T/\partial X^2)$；双人效用最大化问题、Lagrangian、四 FOC、两比率式得 MRS=MRT）。
- **强调**：加粗 isoprofit lines、transformation function；斜体 given、transformed、decentralized、private、social。
- **自查**：`audit_md.py` PASS（10 图引用解析 0 失败；62 条 $$ 成对；tag 0；脚注空集；无格式化损伤；未命中词均为断词碎片）；`check_figure_edges.py` 目视复核 OK（CUT 报警经回 orig 顶行确认是蓝外框线残留、非切字，BAND=0；GRAYBG 为图版自身浅蓝底）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 Appendix 末句 "there would be some way to increase that individual's utility while not affecting anyone else's consumption."；第 33 章 Production 三批全部收官，下一批 34-01 Welfare（PDF p677 起）。

> 第 7 章含两个 "Optional" 小节（p152、p156，对应 Checking WARP 与 How to Check SARP）；随所在合并批转录，不单独跳过，章开工目视复核标题归属。附录两半的具体切页在附录开工时按小节边界核定。

## 5. 原书实况 ↔ 落盘口径对照

- 页眉（章名 + 书页号）、页脚：不转录。
- 章首 `CHAPTER N` / 大号章号 / 章名页块：章标题进 md `#` 级，纯装饰不收录。
- 正文段首缩进：普通段落，段间空一行。
- 灰底/边框讨论框：Markdown 引用块 `>`，前后各空一行。
- 编号公式：`\tag{N.M}`，`$$` 独占行。
- 印刷图注（Figure N.M …）：图裁掉印刷图注块，md 内单独写斜体图注，紧跟图片行。
- 一个图号 + (a)(b) 面板：整图一张，面板标号保留；只有两个独立图号才分裁。
- 数据表格：规整矩形表走 GFM 管道表；合并格/阶梯角标/支付矩阵整框截图。

## 6. 每批流程（施工顺序，不许跳步）

1. **确认计划**：本文件 §4 批次表即全书计划；只做某章优化时回写本表与 README，不改批号。
2. **章开工细表**：按 TOC ＋边界页目视核一遍各小节起止，列本章六列细表（批号／完整小节／PDF 与书页区间／页数／止点依据／备注）给用户过目，再问执行方式。
3. **节界**：边界页条带逐块数，把"标题上方块数"改成目视实数；脚本值普遍偏大 1–4，含书眉行带。
4. **渲染**：300 dpi 整页 PNG，范围 = 本章整页区间（含章末 Summary、Review Questions），一次渲完再 `page_check`。
5. **精读转录**：像素为唯一依据，一段一块，图注/脚注就地，先写暂存 txt。
6. **逐字复核**：换行断字处裁条带放大，先读上一行行尾、再读下一行行首；漏读/多读/照印三类分清。
7. **裁图**：整页 300dpi 上量窗口，避开页眉；四边留白按既有口径；目视四边元素齐全。
8. **合并落盘**：过边界闸门（声明实数）＋片段自查，txt → md 字节复制通道；合并只发一次。
9. **自查**：`audit_md.py`、`check_figure_edges.py`、`page_check.py` 全绿；页脚抽 3 页核对 = PDF − 27；回填当前批指针、批次表、疑误登记，再改 README 两张表。
10. **等口令**：用户说「扫描下一批 / 继续」再开下一批；说「提交和推送」才 commit/push。

## 7. 风险清单（待踩坑回填）

1. 边界页顶部漏段：节止点取下一节标题墨迹起点，覆盖自查 range 必须含标题页。
2. 矢量图按渲染页裁切：坐标轴按轴线端点定边界，不按轴交点或刻度标签；图注栏与图内标签可能同 x 区间，逐图目视定图注起点。
3. 文字层可读但不可信：个别句在文字层"读得通但是错的"，放大后以像素为准。
4. Optional 小节、章末 Summary/Review Questions 的归属批次，章开工细表逐条点明。

## 8. 缺页台账

#### 全书 1–825（计划期对账，2026-12-25）

- **现象**：PDF 共 825 页；不转录 p1–19（封面/书名/版权/题献/空白/目录）＋转录 p20–26（Preface）＋空白 p27＋转录 p28–795（正文 38 章 ＋ 数学附录）＋不转录 p796–825（Answers ＋ Index）。正文书页 1–758 首尾相接（Ch1 起 1，Ch38 止 758 = 785−27），无断号。
- **判定**：0 项（计划期算术对账）。00-01 Preface p20–26 已渲染，`page_check.py` 缺 0、白 0。
- **状态**：部分闭环；Ch1 p28–46 已逐批渲染，`page_check.py` 缺 0、白 0；全书低 dpi 渲染＋`--dup` 白页/重复页体检仍待后续补做。

> 说明：后置 Answers/Index 用 A 系列编号，不适用正文 −27 偏移；`page_check.py --plan` 末页对账提示的差值来自这段不转录后置页，非缺页。

## 9. 变更记录

- **2026-12-25**：新建本册计划。结构探测：825 页、正文偏移 −27、38 章 ＋ 前言 ＋ 数学附录转录；前置封面/书名/版权/题献/目录、Answers、Index 不转录（用户拍板）。执行方式默认手动分批。
- **2026-12-25**：按目录页＋Optima-Bold 标题字体复核骨架：正文 **330 个编号小节**、**19 个章末 Appendix**（第 4、5、6、8、9、11、12、14、15、20、21、22、23、25、27、32、33、34、37 章）；订正先前"无章末附录"的误判。批次粒度初拍板为**一小节一批**（正文 330 批）；附录两半切页开工核定。
- **2026-12-25**：批次粒度改拍板为**每批 3–5 个完整小节**（对齐中文版粒度）：正文按 3–5 节/批分组为 **83 批** ＋ 前言 1 批 ＋ 数学附录 2 批 ＝ **全书 86 批**；章内逐批小节分组留待各章开工细表在 3–5 内核定。
- **2026-12-25**：前 23 章插图按新裁图口径返工重裁（图注散文＋外框线不入图，只留图体；面板标号/轴标签/曲线保留；面板浅蓝底保留）。ch23 先完成：10 张重裁落盘，边检切字 0、audit PASS，新窗口 `ch23\misc\wins23_rework.json`；ch13–22 有 wins 与渲染页照同法，ch10–12 有页无 wins 需反推窗口，ch01–09 需先重渲染。md 正文与斜体图注行不动。
- **2026-12-25**：ch22 Cost Curves 返工完成：11 张重裁落盘，边检切字 0、audit PASS，新窗口 `ch22\misc\wins22_rework.json`。多面板图（22-1/22-5/22-10）面板标号与两栏底部标签保留；底边/右侧标签以页内墨迹行/列探测定位干净白带，避免带入图注散文。
- **2026-12-27**：图/表编号返工补齐。**Figure**：全书斜体图注行开头补回 `Figure N.M` 编号（原书编号在右外侧蓝色栏，转录时只进了图片 alt、渲染不可见），223 条新补＋13 条句点式归一为编号＋半角空格无句点；表格图、附录 Fig A.1/A.2 除外。**Table**：GFM 管道表标题行对齐 `**Table N.N**　标题` 体例，补齐 9 条漏编号表（4.1、5.1、7.1/7.2/7.3、14.1、26.1、34.1/34.2），26.1 原缺标题行一并补回；29/30/37 章支付矩阵为表格图、编号在斜体图注行不动；30 章内联小矩阵原书无号不补。audit 全书 40 文件 PASS、FAIL 0。改动未提交，等「提交和推送」口令。
- **2026-12-27**：表格全裁图返工（铁律 58／pitfalls 61，用户拍板全裁图单路线）：不再走 GFM 管道表／HTML／array／ASCII 任一代码路线，所有原书表格整框裁成表格图 PNG 进正文。① 现存 GFM 管道表 14 张编号表全部裁图替换：4.1、5.1、7.1/7.2/7.3、10.1、14.1、17.1–17.4、26.1、34.1/34.2，md 管道表改为图行＋斜体图注行，图内保留表标题句＋蓝色 Table 编号栏＋完整表头/表体/外框；② 30 章三张原书无框、无号、无标题的多列对齐文字（两张 best-response 框架＋概率 payoff array）经弹窗拍板同样裁图，落 `table30-best-response-column.png`、`table30-best-response-row.png`、`table30-payoff-array.png`，不单列图注行；③ 37.1 回源 p746 重裁，补回右上蓝色 Table 37.1 编号栏（旧留档把编号栏甩掉了）；④ 既有 29/30 章 15 张编号表格图图注句点归一：`Table N.N. 标题` → `Table N.N 标题`（编号后无句点，标题句末句点照原书保留）。⑤ 既有 29/30/37 章表格图逐张 1:1 复核编号栏与四边：30.6 甩掉顶部残留通栏装饰线，30.7/30.8 回源重裁补回被切的右上编号栏 Table 行；图注句点按原书标题末有无句点二次归一——30.1、17.1–17.4 原书标题末无句点，图注末尾句点一并去掉（共 5 条），其余标题带句点者照留。audit 全书 40 文件 PASS、FAIL 0；图引用孤儿 0、缺失 0。改动未提交，等「提交和推送」口令。

#### 34-01 Welfare（PDF p677–682 顶，书页 650–654；首批 章首＋34.1＋34.2）

- **状态**：已完成（第 34 章 1/3 批）；成品 `markdown/3401-chapter34.md` 新建；0 图、2 表（Table 34.1、34.2）、脚注 1–3。
- **内容**：章首两段（Pareto 效率不涉及福利分配、多解间如何选择；welfare function 给不同效用分布排序）；34.1 Aggregation of Preferences（分配 x/y、社会偏好；多数投票悖论 Table 34.1 三人三方案 x≻y≻z≻x、投票顺序操纵；排序投票 Table 34.2 引入 z 后 x/y 排序翻转；两种投票都可被操纵；Arrow 不可能定理：满足一致性、全员一致、无关方案独立性三条即独裁）；34.2 Social Welfare Functions（效用 u_i(x)、效用加总 sum u_i；社会福利函数 W(u_1,...,u_n) 关于各效用递增；classical utilitarian/Benthamite、weighted-sum-of-utilities、minimax/Rawlsian min{u_1,...,u_n}）。
- **强调**：加粗 welfare function、social preference、Arrow's Impossibility Theorem、social welfare function、classical utilitarian、Benthamite、weighted-sum-of-utilities welfare function、minimax、Rawlsian；斜体 unique。
- **自查**：`audit_md.py` PASS（0 图引用；8 条 $$ 成对；tag 0；脚注标记与定义双向匹配 [1,2,3]；无格式化损伤；未命中词均为断词碎片；p682 的 34.3 段归 34-02，属边界误报）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 34.2 末句 "increasing in each consumer's utility."；下一批 34-02 收 34.3 Welfare Maximization、34.4 Individualistic Social Welfare Functions、34.5 Fair Allocations（Fig 34.1–34.2）。

#### 34-02 Welfare（PDF p682 中段–686 顶，书页 655–658；34.3＋34.4＋34.5）

- **状态**：已完成（第 34 章 2/3 批）；成品 `markdown/3401-chapter34.md` 追加；2 图（Fig 34.1、34.2）、0 表、脚注 4。
- **内容**：34.3 Welfare Maximization（记号 $x_i^j$、分配向量 **x**；福利最大问题 $\max W(u_1(\mathbf{x}),\dots,u_n(\mathbf{x}))$ 受各商品总量约束；福利最大必为 Pareto 有效；效用可能性集/前沿、isowelfare curves、Welfare maximum；凸集下前沿每点都是加权和福利最大）；34.4 Individualistic Social Welfare Functions（$W=W(u_1(x_1),\dots,u_n(x_n))$，个体主义/Bergson–Samuelson 福利函数；无消费外部性、竞争均衡与 Pareto 有效相互对应；福利最大与竞争均衡相互对应）；34.5 Fair Allocations（平等分割、对称性；平等分割未必 Pareto 有效；A/B/C 交易例中 B 嫉妒 A，交易破坏原对称；寻求既 Pareto 有效又公平的分配）。
- **强调**：加粗 utility possibilities set、utility possibilities frontier、isowelfare curves、individualistic welfare function、Bergson-Samuelson welfare function、fair allocations、envy；斜体 any、symmetric。
- **自查**：`audit_md.py` PASS（图引用 2；18 条 $$ 成对；tag 0；脚注标记与定义双向匹配 [1,2,3,4]；无格式化损伤；p683/685/686 未命中词为断词碎片，p686 下半 34.6 内容归 34-03 属边界误报）；边检 CUT=0、BAND=0（GRAYBG 为图版自身浅蓝底，提示项）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 34.5 末句 "Is there any way to get an allocation that is both Pareto efficient and equitable at the same time?"；下一批 34-03 收 34.6 Envy and Equity、Summary、Review Questions、Appendix（Fig 34.3）。

#### 34-03 Welfare（PDF p686 中段–689，书页 659–662；收官批 34.6＋Summary＋RQ＋Appendix）

- **状态**：已完成（第 34 章 3/3 批，本章收官）；成品 `markdown/3401-chapter34.md` 收官；1 图（Fig 34.3）、0 表、无新脚注。
- **内容**：34.6 Envy and Equity（equitable/envies/fair allocation 定义；Edgeworth box 中 swapped allocation 判定公平；竞争均衡从平等分割出发必为公平分配，偏好公式与预算不等式反证矛盾）；Summary 5 条；Review Questions 5 条；Appendix（个体主义福利最大化问题、Lagrangian、四 FOC、两比率式得 MRS=MRT，与 Pareto 有效一阶条件一致）。
- **强调**：加粗 equitable、envies、fair allocation；斜体 everyone、best off。
- **自查**：`audit_md.py` PASS（图引用 3；40 条 $$ 成对；tag 0；脚注标记与定义双向匹配 [1,2,3,4]；无格式化损伤；p686/688/689 未命中词为断词碎片）；边检 CUT=0、BAND=0（GRAYBG 为图版自身浅蓝底，提示项）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 Appendix 末句 "welfare maxima and Pareto efficient allocations have to satisfy the same first-order conditions."；下一批 35-01 Externalities（PDF p690 起）。

#### 35-01 Externalities（PDF p690–696 顶，书页 663–668；首批 章首＋35.1＋35.2）

- **状态**：已完成（第 35 章 1/3 批）；成品 `markdown/3501-chapter35.md` 新建；2 图（Fig 35.1、35.2）、0 表、脚注 1（Coase）。
- **内容**：章首外部性定义（consumption/production externality、negative/positive；市场缺失导致问题）；35.1 Smokers and Nonsmokers（Edgeworth box 烟民/不吸烟者模型，money 横轴、smoke 纵轴；禀赋 E/E′、均衡 X/X′、契约曲线；产权界定不清导致外部性低效）；35.2 Quasilinear Preferences and the Coase Theorem（拟线性偏好无收入效应，外部性有效量独立于产权分配）。
- **强调**：加粗 consumption externality、production externality、quasilinear、Coase Theorem；斜体 negative、positive、not，以及整句 "The practical problems with externalities generally arise because of poorly defined property rights."。
- **自查**：`audit_md.py` PASS（图引用 2；$$ 0 对；tag 0；脚注标记与定义双向匹配 [1]；无格式化损伤；p690–695 未命中词为断词碎片，p696 未命中词均属 35.3 归 35-02 边界误报）；边检两张 CUT 为图版浅蓝底外沿灰度触发的误报，1:1 目视标签与框线完整、无切字（GRAYBG 为图版自身浅蓝底，提示项）；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。止于 35.2 末句 "the amount of the externality—the amount of smoke—will be independent of the distribution of wealth."；下一批 35-02 Externalities（35.3 Production Externalities＋35.4 Interpretation of the Conditions＋35.5 Market Signals，Fig 35.3，脚注 2–3）。

#### 35-02 Externalities（PDF p696 中段–705 顶，书页 669–677；35.3＋35.4＋35.5）

- **状态**：已完成（第 35 章 2/3 批）；成品 `markdown/3501-chapter35.md` 追加；1 图（Fig 35.3）、0 表、脚注 2/3/4。
- **内容**：35.3 Production Externalities（钢铁厂 S 与渔业 F 成本函数；独立厂 FOC；合并厂内部化、社会成本条件；式 35.1–35.3，私人边际成本为零 vs 社会边际成本合计为零；Fig 35.3 私人/社会最优污染量）；EXAMPLE: Pollution Vouchers（排污配额交易、两企业边际减排成本均等化）；35.4 Interpretation of the Conditions（征税即 Pigouvian tax；缺失市场；产权双向配置等价，式 35.4–35.11）；35.5 Market Signals（兼并激励内化外部性，市场信号自发纠正）；EXAMPLE: Bees and Almonds（杏仁授粉市场跨州引入蜂群）。
- **强调**：加粗 social cost、internalized、sum、private costs、Pigouvian tax；斜体 less、negative、same、more than、already、would，以及整句 "The objective of profit maximization itself should encourage the internalization of production externalities."。
- **自查**：`audit_md.py` PASS（图引用 3；66 条 $$ 成对；tag 11 个 = 式 35.1–35.11；脚注标记与定义双向匹配 [1,2,3,4]；无格式化损伤；p697/p703 未命中 0；p699 未命中为图内标签；p705 未命中词均属 35.6 归 35-03 边界误报）；边检 Fig 35.3 无 CUT/BAND（GRAYBG 为图版自身浅蓝底）；Fig 35.1/35.2 顶部 CUT 仍为浅蓝底灰度误报，1:1 目视完整；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。脚注 4（Anna Oberthur, AP）随 Bees and Almonds 例归本批；止于 35.5 末句 "in 2004, bee pollination services sold for $54 per hive."；下一批 35-03 Externalities（35.6 The Tragedy of the Commons＋35.7 Automobile Pollution＋Summary＋Review Questions，Fig 35.4，脚注 5–8）。

#### 35-03 Externalities（PDF p705 顶–712，书页 678–685；35.6＋35.7＋Summary＋RQ，收官批）

- **状态**：已完成（第 35 章 3/3 批收官）；成品 `markdown/3501-chapter35.md` 追加；1 图（Fig 35.4）、0 表、脚注 5/6/7/8。
- **内容**：35.6 The Tragedy of the Commons（村庄公共牧场两机制对比：私有最优 $\max_c f(c)-ac$，条件 $MP(c^*)=a$；公共自由进入直到平均产品等于 $a$，牛数 $\hat c$ 满足 $f(\hat c)/\hat c=a$；自由进入零利润条件 $f(\hat c)-a\hat c=0$；Fig 35.4 AP/MP 曲线、Efficient/Equilibrium output）；EXAMPLE: Overfishing（国际水域过度捕捞、新英格兰渔业管理委员会限额）；EXAMPLE: New England Lobsters（龙虾产卵雌虾/规格回捕、缅因丰收与南部衰退、海胆/变暖水温）；35.7 Automobile Pollution（White 控污成本 $600 设备＋$180 维护＋$670 油耗/无铅汽油＝$1450（1981 美元）；现行标准两问题：一刀切、责任在厂商不在使用者；替代方案 effluent fees，年检＋里程表＋排放检测按里程收费）；Summary 7 条、Review Questions 4 条。
- **强调**：加粗 social cost；斜体 other、everyone、effluent fees；刊名/书名斜体（Science、New York Times、The Economist、White 专著）。
- **自查**：`audit_md.py` PASS（图引用 4；74 条 $$ 成对；tag 11 个 = 式 35.1–35.11；脚注标记与定义双向匹配 [1,2,3,4,5,6,7,8]；无格式化损伤；p706/p712 未命中 0，其余未命中词均为换行断词碎片）；边检 Fig 35.4 无 CUT/BAND（GRAYBG 为图版自身浅蓝底，提示项）；Fig 35.1/35.2 顶部 CUT 仍为前批浅蓝底灰度误报，1:1 目视完整；CR=0、UTF-8 无 BOM、LF 行尾。
- **备注**：本批无新登记照印疑误。脚注 5（G. Hardin, *Science*）、6（NYT "Plenty of Fish in the Sea?"）、7（*The Economist* "Claws!"＋Cornelia Dean, NYT）、8（Lawrence White 专著）；止于 RQ 4 "what methods exist for achieving the efficient level of use?"；第 36 章 Information Technology 起于 p713 不录；下一批 36-01 Information Technology（PDF p713 起，开工细表待核定）。

#### 36-01 Information Technology（PDF p713–720 中部，书页 686–693；章首＋36.1＋36.2）

- **状态**：已完成（第 36 章 1/4 批）；成品 `markdown/3601-chapter36.md` 新建；0 图、0 表、脚注 1/2/3/4。
- **内容**：章首导语（信息经济／信息革命／技术革命；bits 与 atoms 之辩；经济学仍以 people/goods 为核心，网络、转换成本、权利管理三模型）；36.1 Systems Competition（**complements**；IT 系统多组件互补；left/right shoes 类比；与 complementors 竞争同样重要；Apple 软件开发者关系）；36.2 The Problem of Complements（CPU＋OS 互补品定价；Intel/Motorola、IBM/Motorola/Apple PowerPC、Apple OS/IBM AIX、BSD/GNU-Linux；需求 $D(p_1+p_2)$；两厂商利润最大化问题 $\max_{p_1}(p_1-c_1)D(p_1+p_2)-F_1$、$\max_{p_2}(p_2-c_2)D(p_1+p_2)-F_2$；线性需求 $D(p)=a-bp$；忽略边际成本；反应函数 $p_1=(a-bp_2)/2b$、$p_2=(a-bp_1)/2b$；Nash 均衡 $p_1=p_2=a/3b$，系统价 $p_1+p_2=2a/3b$；合并一体化厂商 $\max_p p(a-bp)$，定价 $p=a/2b$；合并后价更低、联合利润更高；互补品垄断合并降本增利的 Cournot 结果；### Relationships among Complementors（捆绑销售 Apple；收入分成 Boeing/GE；DVD Sony/Philips 广泛授权；"commoditize the complement"；标准化推高硬件竞争）；### EXAMPLE: Apple's iPod and iTunes（60 亿首歌、70%/88% 份额；剃须刀—刀片模型反转；iTunes 99 美分→2009-03 部分新歌 $1.29；versioning 差异定价）；### EXAMPLE: Who Makes an iPod?（451 零件；30GB 视频 iPod $299；东芝硬盘 $73、显示屏 $20、多媒体芯片 $8、控制芯片 $5、中国组装 $4；$163 由美国公司/工人获取：分销零售 $75、Apple $80、本土元件商 $8；日本 $26、韩国 <$1；中国组装仅 1% 却计 $150 双边贸易逆差；比较优势）；### EXAMPLE: AdWords and AdSense（**complementarity**；搜索定向／上下文定向广告；按点击拍卖定价；收入分成；AdSense 激励内容生产反哺搜索）。
- **强调**：加粗 information economy／technological revolution／economic、complements、Nash equilibrium、complementarity；斜体 goods、information、kind、people、these、systems、either、both、less、and、independent、always；书名/刊名斜体（*Information Rules: A Strategic Guide to the Network Economy*、*Co-opetition*、*Communications of the ACM*）。
- **自查**：`page_check.py` p713–719 缺 0、白 0（7 页；p720 补渲 1 页核定 36.2/36.3 边界）；`audit_md.py` PASS（图引用 0；30 条 $$ 成对；tag 0 个；脚注标记与定义双向匹配 [1,2,3,4]；无格式化损伤；未命中项为行末断词碎片，p720 未命中词均属 36.3 归 36-02 边界误报）；本批 0 图，无边检；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记照印疑误。脚注 1（Shapiro & Varian, *Information Rules*）、2（Cournot，见 Ch 28）、3（Brandenburger & Nalebuff, *Co-opetition*）、4（Linden/Kraemer/Dedrick, *Communications of the ACM* 52(3), 140–144）；止于 AdWords/AdSense 末句 "Google makes its search service more valuable."；下一批 36-02（36.3 Lock-In＋36.4 Network Externalities＋36.5 Markets with Network Externalities，Fig 36.1，脚注 5–7）。
#### 36-02 Information Technology（PDF p720 下部–726，书页 693–699；36.3＋36.4＋36.5）

- **状态**：已完成（第 36 章 2/4 批）；成品 `markdown/3601-chapter36.md` 追加；1 图（Fig 36.1）、0 表、脚注 5/6/7。
- **内容**：36.3 Lock-In（**lock-in**；Macintosh→Windows 转换成本；锁定用户需求无弹性、卖方抬价；买方议价＋卖方前期竞争折扣；ISP 例；### A Model of Competition with Switching Costs：服务成本 $c$、转换成本 $s$、首月折扣 $d$、月利率 $r$；切换条件 $(p-d)+p/r+s<p+p/r$； indifferent 条件 $(p-d)+s=p$，故 $d=s$；零利润条件 (36.1) $(p-s)-c+(p-c)/r=0$；整理 (36.2) $p-c+(p-c)/r=s$；(36.3) $p=c+\frac{r}{1+r}s$； markup 与转换成本成比例；AOL 广告收入；含广告的零利润 (36.4) $(p-s)+a-c+(p+a-c)/r=0$；解 $p=c-a+\frac{r}{1+r}s$；净服务成本 $c-a$）；### EXAMPLE: Online Bill Payment（银行免费/付费吸引网银；Bank of America 研究转换率降 80%；脚注 5）；### EXAMPLE: Number Portability on Cell Phones（携号前限制转换成本；免费手机/免费分钟/rollover/cell-to-cell 折扣；行业游说；FCC 施压；2003-06 Verizon 转向，满意度领先最终获益；服务质量才是留存关键）；36.4 Network Externalities（**externalities**／**Network externalities**；fax/modem 互通互补；VCR/录像带间接互补；脚注 6 utility 可依赖其他用户身份）；36.5 Markets with Network Externalities（1000 人按 $v=1,\ldots,1000$ 索引，**reservation price**；标准需求 $1000-p$；网络外部性下估值 $vn$；边际 indifferent 者 $\hat v$，(36.5) $p=\hat v n$；(36.6) $n=1000-\hat v$；均衡条件 $p=n(1000-n)$；需求驼峰；CRS 供给为水平平均成本线；三交点：低水平均衡 $n^*=0$（pessimistic expectations）、中间小网络均衡、高水平均衡 $n_H$；Fig 36.1 需求驼峰＋水平供给＋三黑点；脚注 7 $n$ 应理解为预期消费人数）。
- **强调**：加粗 lock-in、externalities、Network externalities、reservation price；斜体 inelastic、initial、monthly、net、number、identity、each、higher、expected；刊名斜体（*Wall Street Journal*）。
- **自查**：`page_check.py` p721–726 缺 0、白 0（6 页；p720 已在 36-01 渲染，核定 36.2/36.3 边界）；`audit_md.py` PASS（图引用 1 全解析；50 条 $$ 成对；tag 6 个 = 式 36.1–36.6；脚注标记与定义双向匹配 [1,2,3,4,5,6,7]；无格式化损伤；未命中项为行末断词碎片，p726 未命中词均属 36.6 归 36-03 边界误报）；边检 Fig 36.1：CUT top/left/right 经回源三边放大目视确认为浅蓝底抗锯齿误报，无切字；GRAYBG 为图版自身浅蓝底；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记照印疑误。注意式 (36.3) 与广告解式分母为 $1+r$（文字层误识为 $1+rs$，以渲染像素为准）。脚注 5（Michelle Higgins, *Wall Street Journal*, 2002-09-04）、6（utility 依赖身份）、7（$n$ 为预期消费人数）；止于高水平均衡 $n_H$ 段 "even though the market is very large."；下一批 36-03（36.6 Market Dynamics＋36.7 Implications＋36.8 Two-sided Markets，Fig 36.2/36.3/36.4/36.5）。

#### 36-03 Information Technology（PDF p727–734，书页 700–706；36.6＋36.7＋36.8）

- **状态**：已完成（第 36 章 3/4 批）；成品 `markdown/3601-chapter36.md` 追加；4 图（Fig 36.2/36.3/36.4/36.5）、0 表、脚注 8。
- **内容**：36.6 Market Dynamics（低水平/高水平均衡稳定、中间均衡不稳定；成本随技术进步下降；扰动越过不稳定均衡后升至高水平均衡；critical mass；传真机 12 年价格与出货量折线 Fig 36.4；### EXAMPLE: Computer Software（Adobe PostScript 允许竞品 clone 成行业标准、保留高利润专有技术；Acrobat Reader 免费；Netscape 免费浏览器 "lost money on every sale, but made up for it in volume"）；脚注 8 Economides & Himmelberg 传真市场 critical mass，另引 Katz & Shapiro 网络效应综述）；36.7 Implications of Network Externalities（critical mass 早期培育；政府政策：Internet 由 NSF 连 12 台超算起步，网络外部性致邮件互通；Yellow Pages $14 billion 行业、电话公司份额 95%→85%、Yellow Book 降价抢发；Radio Ads 1910 ship-to-shore、David Sarnoff "radio music box"、*Wireless World* 刊名斜体；五种融资方式 bullet：general taxation／public donations／hardware makers subsidize content／advertising-supported／vacuum tube tax；真空管税胜出；BBC 电视税、NPR 捐赠；1922 年 30 家电台/10 万收音机，1923 年 556 台/50 万接收机）；36.8 Two-sided Markets（**two-sided market**；*indirect* 斜体；Blu-ray／信用卡／PDF Reader/Distiller 例；razor-blade 类比；Apple iPod+iTunes 送 blades 卖 razors；模型：$U_1=v_1n_2$、$U_2=v_2n_1$；边际采用者 $\hat v_1 n_2=p_1$、$\hat v_2 n_1=p_2$；$n_1=1000-\hat v_1$、$n_2=1000-\hat v_2$；联立 $(1000-n_1)n_2=p_1$、$(1000-n_2)n_1=p_2$；恒等均衡 $n_1=n_2=0$；一般情形三均衡，Fig 36.5 相图向量场＋三黑点）。
- **强调**：加粗 two-sided market；斜体 indirect；刊名斜体（*Wireless World*、*Journal of Economic Perspectives*）。
- **自查**：`page_check.py` p727–734 缺 0、白 0；`audit_md.py` PASS（图引用 5 全解析；62 条 $$ 成对；tag 6 个 = 式 36.1–36.6；脚注标记与定义双向匹配 [1,2,3,4,5,6,7,8]；无格式化损伤；未命中项为行末断词碎片，p733/p734 未命中词均属 36.9/36.10 归 36-04 边界误报）；边检 Fig 36.2–36.5：CUT=0、BAND=0；GRAYBG 为图版自身浅蓝底；浅墨轴标签（TIME、年份、轴名）经手定窗口 PIL 直裁补回；Fig 36.4 右窗初裁出头横线被切，放宽至 x1=1945 重裁 CUT 清零；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 1 条（errata.md）：p732（印刷页 705）"Let us generalize the model used in section 34.5 to apply to two-sided markets." 像素 1:1 确认原书印 34.5；本章承接模型出自 36.5，34 章为 Welfare，"34.5" 疑为 "36.5" 之误；正文照印保留。脚注 8（Nicholas Economides and Charles Himmelberg, "Critical Mass and Network Size with Applications to the US Fax Market," Discussion Paper no. EC-95-11, Stern School of Business, N.Y.U., 1995；另引 Michael L. Katz and Carl Shapiro, "Systems Competition and Network Effects," *Journal of Economic Perspectives*, 8 (1994), 93–116）；止于 36.8 末句 "more profits for other goods you sell."；下一批 36-04（36.9 Rights Management＋36.10 Sharing Intellectual Property＋Summary＋RQ，0 图）。

#### 36-04 Information Technology（PDF p733 下部–739，书页 707–712；36.9＋36.10＋Summary＋RQ，本章收官批）

- **状态**：已完成（第 36 章 4/4 批，本章收官）；成品 `markdown/3601-chapter36.md` 追加；0 图、0 表、本批无新增脚注（累计 [1–8]）。
- **内容**：36.9 Rights Management（IP 交易形式：卖断/图书馆借阅/售卖或出租/特许使用/shareware 自愿付费；版权保护、与朋友分享、站点许可等决策；纯数字品无生产成本；(36.7) $\max_y p(y)y$；最优 $(p^*, y^*)$；trial period 由 1 周延到 1 月两效应：抬升需求、也可能减少售出；$Y=by$（$b>1$）、$P(Y)=ap(Y)$（$a>1$）；新问题 $\max_Y P(Y)y$（乘售出量 $y$ 非消费量 $Y$）；换算 $\max_Y ap(Y)\frac{Y}{b}=\max_Y \frac{a}{b}p(Y)Y$，常数 $a/b$ 不改变最优选择，故 $Y^*=y^*$；三结论 bullet：消费量 $Y^*$ 与条款无关、产量 $y^*/b<y^*$、利润升降取决于 $a/b$ 与 1 的大小；### EXAMPLE: Video Rental（租期越长对消费者越有价值、对店方越不利；新片短租、老片长租的产品差别化）；36.10 Sharing Intellectual Property（图书馆、录像店、馆际互借、二手教材；“rule of five” 馆际互借最多五次后须付版税；数字信息可完美复制；乡村歌手反对二手 CD；(36.8) $\max_y p(y)y-cy-F$，无共享产量 $y_n$；开放租赁后观看数 $x=ky$；消费者按高低价值分组进入 clubs；边际个人 $p(x)=p(ky)$，交易成本 $t$ 使意愿支付 $p(x)-t$；(36.9) $P(y)=k[p(ky)-t]$；两效应：观看多于售出压低意愿支付、成本多人分摊抬升意愿支付；换算 $\max_y k[p(ky)-t]y-cy-F$、$\max_y p(ky)ky-(\frac{c}{k}+t)ky-F$、$\max_x p(x)x-(\frac{c}{k}+t)x-F$；边际成本由 $c$ 变为 $c/k+t$；租赁更盈利 iff $\frac{c}{k}+t<c$，整理 $\frac{k}{k+1}t<c$；生产成本大而租赁成本小则少产 copies 高价出租，反之禁止租赁更有利；### EXAMPLE: Online Two-sided Markets（eBay 集散交易；Facebook/MySpace/LinkedIn 社交网络；Facebook 2004-02 上线、当年 12 月 100 万活跃用户、2009-09 全球超 3 亿））；## Summary 9 条；## REVIEW QUESTIONS 3 条。
- **强调**：斜体 viewed、all、down、up；“profits will be larger when rental is possible than when it is not if and only if” 整句斜体；Summary 3 的 and 斜体。
- **自查**：`page_check.py` p733–739 缺 0、白 0（7 页）；`audit_md.py` PASS（图引用 5 全解析；84 条 $$ 成对；tag 9 个 = 式 36.1–36.9；脚注标记与定义双向匹配 [1,2,3,4,5,6,7,8]；无格式化损伤；未命中项为行末断词碎片 differentiation/definitions/tradeoff，正文已录）；本批 0 图无边检；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 4 条（errata.md）：① 36.9 Video Rental “since the the profits” 重复 the；② 36.10 clubs 段 “low-values” 连字符与 “high values” 不对称；③ Online Two-sided Markets “mechandise”（标准 merchandise）；④ Summary 2 “lower than they would than if” 重复 than。止于 RQ 3 “Does a producer make more money by selling the video or by renting it?”；第 37 章 Public Goods 起于 p740 不录；下一批 37-01（Public Goods 首批，PDF p740 起，开工细表待核定）。

#### 37-01 Public Goods（PDF p740–747，书页 713–720；章首＋37.1＋37.2＋37.3）

- **状态**：已完成（第 37 章 1/4 批）；成品 `markdown/3701-chapter37.md` 新建；1 张博弈矩阵表图 `table37-1-free-riding.png`；累计脚注 [1,2]。
- **内容**：章首引言（承接第 35 章外部性：两人消费外部性可清晰界定产权后交易解决，生产外部性由市场利润信号梳理，共有产权可消除无效；三人以上则难达成一致；三室友烟的负外部性；公共 good 定义——须向所有受影响消费者提供同一数量；街道/人行道、国防等政府提供例；公共品是特殊消费外部性，分散市场解失效）；37.1 When to Provide a Public Good?（两室友买电视，电视置客厅、两人共享；预算约束 $x_1+g_1=w_1$、$x_2+g_2=w_2$，贡献和 $g_1+g_2\ge c$；效用 $u_i(x_i,G)$，$G=0/1$；**reservation price** 定义：愿为电视支付的最高金额，$u_1(w_1-r_1,1)=u_1(w_1,0)$；Pareto 改进判据；$r_1>g_1$、$r_2>g_2$ 为必要条件；(37.1) $r_1+r_2>g_1+g_2=c$ 为充分条件；条件只依赖各自意愿支付与总成本；一般随财富分布而变，拟线性偏好 $u_i=x_i+v_i(G)$ 下 reservation price 独立于财富，$r_i=v_i(1)$）；37.2 Private Provision of the Public Good（合作并如实披露估值方可达成一致；隐瞒价值有激励；**free ride** 搭便车）；37.3 Free Riding（与第 29 章囚徒困境相似但不等同；每人财富 $500、估值 $100、电视成本 $150；Table 37.1 支付矩阵：Buy/Buy $(-50,-50)$、Buy/Don't buy $(-50,100)$、Don't buy/Buy $(100,-50)$、Don't buy/Don't buy $(0,0)$；占优策略均衡为两人都不买；若 A 买、B 给 sidepayment $\$51$ 双方改善，$\$50$–$\$100$ 间任意支付均构成 Pareto 改进；清洁客厅例；多人搭便车从个体视角最优、社会视角无效）。
- **强调**：斜体 three、services、willing、able、inefficient、necessary、sum、sufficient、willingness、exist、not、same、individual、首个 right；加粗 **public good**、**reservation price**、**Pareto improvement**、**free ride**。
- **自查**：`page_check.py` p740–747 缺 0、白 0（8 页）；`audit_md.py` PASS（图引用 1 全解析；42 条 $$ 成对；tag 1 个 = 式 37.1；脚注标记与定义双向匹配 [1,2]；无格式化损伤）；边检 Table 37.1：CUT=0、BAND=0，GRAYBG 为图内浅灰策略格；甩出上下版式装饰线，保留标题句＋右上蓝色 Table 37.1 编号栏＋矩阵本体（编号栏为 2026-12-27 表格裁图返工回源补回，见 §9）；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 1 条（errata.md）：37.1 财富分布段 “It perfectly possible that for some distributions of wealth $r_1+r_2>c$…” 缺系动词 is，应为 “It is perfectly possible”，正文照印保留。注 1（watching TV 或应记负效用）随 37.1 拟线性段；注 2（意愿支付须 ≤ 能力支付，$r_i\le w_i$）随 37.1 尾段。止于 37.3 末句 “Pareto inefficient from the viewpoint of society as a whole.”；下一批 37-02（37.4＋37.5＋37.6＋37.7，Fig 37.1/37.2，EXAMPLE Pollution Revisited，PDF p747–754）。

#### 37-02 Public Goods（PDF p747–754，书页 720–727；37.4＋37.5＋37.6＋37.7）

- **状态**：已完成（第 37 章 2/4 批）；成品 `markdown/3701-chapter37.md` 追加；2 张编号图 `fig37-1-efficient-public-good.png`、`fig37-2-free-rider.png`；本批无新脚注、无新 errata。
- **内容**：37.4 Different Levels of the Public Good（由 either/or 决策转为公共品数量选择；预算 $x_1+x_2+c(G)=w_1+w_2$；固定 person 2 效用 $\bar u_2$ 后 $\max u_1(x_1,G)$；效率条件 $|MRS_1|+|MRS_2|=MC(G)$，展开 $|\Delta x_1/\Delta G|+|\Delta x_2/\Delta G|=MU_G/MU_{x_1}+MU_G/MU_{x_2}=MC(G)$；两例：MRS 和 < MC（$MC=1$、$|MRS_1|=1/4$、$|MRS_2|=1/2$）与 MRS 和 > MC（$2/3$、$1/2$）；MRS 即边际意愿支付；私人品各人 MRS=MC，公共品 MRS 之和=MC；私人品各人消费量不同但边际估值相同，公共品消费量相同但边际估值可不同；Fig 37.1 MRS 垂直加总曲线与 MC 交于 $G^*$）；37.5 Quasilinear Preferences and Public Goods（拟线性 $u_i(x_i,G)=x_i+v_i(G)$，私人品边际效用恒为 1，$|MRS_i|=\Delta v_i(G)/\Delta G$，条件化为 $\Delta v_1(G)/\Delta G+\Delta v_2(G)/\Delta G=MC(G)$；$G$ 唯一高效、与 $x_1/x_2$ 无关；无差异曲线互为平移，再分配私人品不改变 MRS 和，所有 Pareto 高效配置仅私人品再分配、公共品量固定）；EXAMPLE: Pollution Revisited（第 35 章钢厂＋两渔场，污染是公共品／公共 bad；最大化三厂商利润和，最优条件为三厂商边际污染成本之和=0）；37.6 The Free Rider Problem（禀赋 $w_i$、私人消费 $x_i$、贡献 $g_i$，$c(G)\equiv G$，$G=g_1+g_2$；Nash 均衡 $\max_{x_1,g_1} u_1(x_1,g_1+\bar g_2)$ s.t. $x_1+g_1=w_1$；两人都购买时 $|MRS_1|=|MRS_2|=1$；约束 $g_1\ge 0$、$g_2\ge 0$，只能正向贡献；Fig 37.2 两面板：A 仅 person 1 贡献 $g_1=G$，B person 2 预算约束粗折线、偏好搭便车；自愿均衡公共品供给偏少）；37.7 Comparison to Private Goods（私人品竞争市场达高效，公共品市场解难达高效；社会机构分 **command mechanism** 与 **voting system**）。
- **强调**：斜体 either/or、how much、sum、marginal、increase、other、public goods、different；加粗 **command mechanism**、**voting system**。
- **自查**：`audit_md.py` PASS（图引用 3 张全解析；68 条 $$ 成对；tag 1 个 = 式 37.1；脚注标记与定义双向匹配 [1,2]；无格式化损伤；p747–753 未命中词均为断词碎片，p754 未命中词属 37.8 下一批）；边检两编号图 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底（提示非缺陷）；两图已甩出图注散文、竖排 Figure 号与上下版式装饰线，只留坐标轴/曲线/图内标签/面板标号；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记疑误。止于 37.7 末句 “how some methods work below.”；下一批 37-03（37.8 Voting＋37.9 The VCG Mechanism，Fig 37.3，EXAMPLE Agenda Manipulation，注 3，PDF p754–759）。

#### 37-03 Public Goods（PDF p754–759，书页 727–732；37.8＋37.9）

- **状态**：已完成（第 37 章 3/4 批）；成品 `markdown/3701-chapter37.md` 追加；1 张编号图 `fig37-3-preference-shapes.png`；新增脚注 [3]。
- **内容**：37.8 Voting（私人品由市场有效、公共品市场解存疑；$n$ 个消费者、$n$ 取奇数避免平票；投票决定公共品规模；三人对 A/B/C 开支档位多数偏好 A>B、B>C、C>A，社会偏好非传递、可能 cycle；单次投票结果取决于备选呈现顺序；“paradox of voting”；single-peaked 偏好，Fig 37.3 A 单峰、B 多峰，net utility 随开支先升后降；单峰偏好下多数投票不循环，结果为 **median expenditure**；中位结果一般不高效（只知一半要多一半要少，不知多多少）；即便真实偏好单峰，个人也可能误报以操纵结果）；EXAMPLE: Agenda Manipulation（投票序列结果取决于投票顺序；美国国会修正案先于法案表决；1956 众议院联邦学校援助法案，修正案要求仅援助整合学校的州；Republicans／Northern Democrats／Southern Democrats 三派等规模，各自排序 no bill–amended–original、amended–original–no bill、original–no bill–amended；修正案表决 Rep＋Northern 多数通过，再表决修正案 Rep＋Southern 多数否决，而原案被修正前曾有多数票）；37.9 The Vickrey-Clarke-Groves Mechanism（一般框架：选 outcome 最大化各方效用和，难点是不知真实效用函数、消费者无激励披露真实值；最简单 0–1 决策 $x=1$ 建路灯、$x=0$ 不建，$u_i(x)$，目标 $\max_x \sum_i u_i(x)$；**economic mechanism** 即 **Vickrey-Clarke-Groves mechanism**／**VCG mechanism**；Groves Mechanism 三步：中心问询报告效用 $r_i(x)$、选最大化报告效用和的 $x^*$（$R=\sum_{i=1}^n r_i(x)$）、每人拿侧付 $R_i=\sum_{j\neq i}r_j(x^*)$；如实披露是 **dominant strategy**，总支付 $u_i(x)+\sum_{j\neq i}r_j(x)$，令 $r_i(x)=u_i(x)$ 即可；Groves 本质 “internalizes the externality”；The VCG Mechanism：Groves 成本高，可征独立于 $i$ 选择的税；便利税＝排除 $i$ 的报告效用最大和；净税 $W_i-R_i=\sum_{j\neq i}r_j(x)-\max_z\sum_{j\neq i}r_j(z)$，非负，度量 $i$ 在场相对缺席给他人造成的净成本；VCG 步骤 3 算无 $i$ 时最大报告效用和 $W_i$，步骤 4 每人缴税 $W_i-R_i$）。
- **强调**：斜体 how much、true、reported、maximum；加粗 **voting**、**single-peaked**、**median expenditure**、**economic mechanism**、**Vickrey-Clarke-Groves mechanism**、**VCG mechanism**、**Groves mechanism**、**dominant strategy**。
- **自查**：`audit_md.py` PASS（图引用 4 张全解析；76 条 $$ 成对；tag 1 个 = 式 37.1；脚注标记与定义双向匹配 [1,2,3]；无格式化损伤；p754/756/757 未命中词均为断词碎片，p759 未命中词全属 37.10 下一批）；边检 Fig 37.3 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底（提示非缺陷）；图已甩出图注散文、竖排 Figure 号与上下版式装饰线，只留坐标轴/曲线/图内标签/面板标号 A、B；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记疑误。止于 37.9 步骤 4 “Each agent $i$ pays a tax equal to $W_i-R_i$.”；37.10 Examples of VCG 及其 Vickrey Auction、Clarke-Groves Mechanism 子标题段全部归下批；下一批 37-04（37.10＋37.11＋Summary＋RQ＋Appendix，式 (37.2)，PDF p759–763）。

#### 37-04 Public Goods（PDF p759–763，书页 732–736；37.10＋37.11＋Summary＋RQ＋Appendix）

- **状态**：已完成（第 37 章 4/4 批，收官）；成品 `markdown/3701-chapter37.md` 追加；0 编号图；无新增脚注。
- **内容**：37.10 Examples of VCG（上一节偏抽象，看具体案例；**Vickrey Auction** 子标题：第 18 章已述；$v_1>v_2$ 为两人真实价值、$r_1>r_2$ 为报告价值；agent 1 在场得效用 $v_1$，缺席则标的给对方，总支付 $v_1-r_2$，agent 2 支付恒为 0；每人有激励如实报告，达最优结果；**Clarke-Groves Mechanism** 子标题：沿 Table 37.1 买电视博弈，两室友决定买不买；$c_i$ 为成交后 agent $i$ 应付份额，电视总价 \$150，$c_1+c_2=150$；每人报告价值 $r_i$，$r_1+r_2>150$ 则购买并按机制付款，$x=1$ 购买、$x=0$ 不买；朴素机制：各自报告价值、和超成本就买；$v_1-c_1>0$ 则 person 1 报一百万确保买到，$v_1<c_1$ 则报负一百万，各自无理由顾及对方价值，有强烈激励夸大报告值；VCG 支付 $(v_1-c_1)x+(r_2-c_2)x-\max_y(r_2-c_2)y$：首项电视净效用（价值减所付成本）、次项室友报告净效用、末项 agent 1 缺席时室友最大效用（无法影响，暂忽略）；前两项整理为 $[(v_1+r_2)-(c_1+c_2)]x$；如实报告 $r_1=v_1$ 可确保购买或不买，如实报告最优，agent 2 同理；两人如实时仅当 $v_1+v_2>150$ 才买，即最优；agent $i$ 仅在改变社会决策时须付款，称 **pivotal**，付款额即他强加给他人的成本）；37.11 Problems with the VCG（VCG 引致如实披露与最优公共品量，但非无问题：① 只适用拟线性偏好，支付额不能影响公共品需求，公共品须有唯一最优水平；② 不真正产生 Pareto 高效结果：公共品量最优但私人消费本可更高，源于税收征管；pivotal 者须缴税反映对他人伤害，税收不能转给决策过程中任何人（否则影响其决策），必须从系统消失；税实际须缴则私人消费低于可能水平、Pareto 低效；仅 pivotal 者缴税，参与者多时任一 pivotal 概率不大，税收通常较小；③ 易受合谋：三人参与电视拍卖、两人合谋，合谋者各声称从电视得 \$1 million 净收益确保购买，两合谋者均非 pivotal、均不必缴税；④ 内在公平与效率权衡：支付方案须事先固定，常有部分人因提供公共品变差，即便提供的是 Pareto 高效量；Pareto 高效指存在某支付方案使人人变好，不意味任意方案下人人变好；VCG 保证「若人人本可因提供而变好则提供」，不保证人人实际变好；理想方案须同时定是否提供并以 Pareto 高效方式付款，但此类一般方案不可得）；Summary 5 条；REVIEW QUESTIONS 1 题（10 人住一条街，每人愿为每多一盏路灯付 \$2，与路灯数无关，$c(x)=x^2$，求 Pareto 高效路灯数）；Appendix（拉格朗日推导：$\max_{x_1,x_2,G}u_1(x_1,G)$，s.t. $u_2(x_2,G)=\bar u_2$、$x_1+x_2+c(G)=w_1+w_2$；Lagrangian；对 $x_1,x_2,G$ 求三偏导；第三式除以 $\mu$ 整理得式 (37.2)；由第一式解出 $\mu=\partial u_1/\partial x_1$、第二式解出 $\mu/\lambda=-\partial u_2/\partial x_2$；代入 (37.2) 得比值式，即 $MRS_1+MRS_2=MC(G)$，与正文一致）。
- **强调**：斜体 reported、amount、some、arbitrary、could；加粗 **Vickrey auction**、**pivotal**。
- **自查**：`audit_md.py` PASS（图引用 4 张全解析；102 条 $$ 成对；tag 2 个 = 式 37.1、37.2；脚注标记与定义双向匹配 [1,2,3]；无格式化损伤；p759/761/762 未命中词均为连字/断词碎片，p760/763 未命中 0）；本批 0 编号图，无边检；`page_check.py` p759–763 五页缺 0、白 0；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记疑误。止于 Appendix 末句 “as given in the text.”；第 37 章 Public Goods 四批全部收官；下一批 38-01 Asymmetric Information（PDF p764 起，开工细表待核定）。

#### 38-01 Asymmetric Information（PDF p764–768，书页 737–741；章首＋38.1＋38.2）
- **状态**：已完成（第 38 章 1/5 批）；成品 `markdown/3801-chapter38.md` 新建；1 张编号图 `fig38-1-equilibrium-quality.png`；累计脚注 [1,2]。
- **内容**：章首引言（此前市场模型假设买卖双方对商品质量完全信息；质量易验证则价格反映质量差异；质量信息 costly 则买卖双方信息不再对称；劳动力市场例：劳动同质是 drastic simplification，厂商难判员工生产率；消费品市场例：二手车难判好坏，卖家较清楚车况，**asymmetric information** 可能损害市场有效运行）；38.1 The Market for Lemons（100 人卖、100 人买，50 plum 50 lemon；车主知质量、买家不知；lemon 车主愿 \$1000、plum 车主愿 \$2000 出手；买家愿付 plum \$2400、lemon \$1200；质量可验证则分别成交；买家 **can’t** 观察质量时按期望价值出价 $\frac{1}{2}1200+\frac{1}{2}2400=\$1800$；plum 车主需 ≥\$2000 不愿售，\$1800 仅 lemon 挂牌；若确知 lemon 买家不愿付 \$1800，均衡价介于 \$1000–\$1200，只有 lemon 成交，plum 全无交易；市场失灵源于好车坏车卖家间外部性：卖坏车影响买家对平均质量的感知，压低平均车价格，伤害好车卖家；最想脱手的车最可能挂牌，出售行为本身向潜在买家发送质量信号；低质品过多使高质品难卖）；38.2 Quality Choice（固定车数模型的变体，质量由生产者决定；每人买一把伞，高质估值 \$14、低质 \$8；店内无法判别质量，几场雨后才知；两类伞生产成本均 \$11.50，行业完全竞争；消费者按市场 *average* 质量判断，高质比例 $q$ 时愿付 $p=14q+8(1-q)$；三情形：*Only low-quality manufacturers produce.* 仅愿付 \$8，成本 \$11.50，无一售出；*Only high-quality manufacturers produce.* 价格压到边际成本 \$11.50，消费者愿付 \$14，有消费者剩余；*Both qualities are produced.* 价格 \$11.50，平均质量价值须 ≥\$11.50，$14q+8(1-q)\geq11.50$，最低 $q=7/12$；Fig 38.1 横轴 $q$、纵轴意愿支付，供给条件为 \$11.50 水平线；消费者仅 $14q+8(1-q)\geq11.50$ 时购买，虚线为边界，$q\in[7/12,1]$ 为均衡；均衡价 \$11.50，平均伞价值介于 \$11.50–\$14，视高质比例；各均衡社会视角不等价，纯竞争＋常边际成本下生产者剩余为 0，只看消费者剩余，平均质量越高消费者越好，最佳均衡为只生产高质品）；Choosing the Quality 子标题（改模型：生产者自选质量，高质成本 \$11.50、低质 \$11；高质生产者比例 $q$，$0<q<1$；单个生产者竞争性行事、自认对市价影响可忽略，总愿只产低质伞；人人如此推理则只产低质；消费者仅愿为低质付 \$8，无均衡——或唯一均衡为 *either* 质量零产量！低质生产的可能性摧毁了 *both* 质量的市场）。
- **自查**：`page_check.py` p764–768 缺 0、白 0（5 页）；`audit_md.py` PASS（图引用 1 张全解析；2 条 $$ 成对；脚注标记与定义双向匹配 [1,2]；无格式化损伤；p764/765 未命中为断词碎片，p768 未命中属 38.3 下一批与图注散文）；边检 Fig 38.1 CUT=0、BAND=0，GRAYBG 为图版自身浅蓝底（提示非缺陷）；图已甩出图注散文、竖排 Figure 号与上下版式装饰线，只留坐标轴/斜线/横线/虚线/刻度/图内标签；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 1 条（errata.md）：38.2 均衡区间段后句 “Any value of q between 1 and 7/12 is an equilibrium.” 语序颠倒，按模型应为 between 7/12 and 1（前句已正确），正文照印保留。注 1（Akerlof《The Market for Lemons》QJE 84, 1970, pp.488-500，2001 Nobel）随 38.1 首段；注 2（plum／lemon 俚语）随 38.1 第二段。止于 38.2 末句 “destroyed the market for both qualities of the good!”；下一批 38-02（38.3 Adverse Selection＋38.4 Moral Hazard＋38.5 Moral Hazard and Adverse Selection，PDF p768–772）。
#### 38-02 Asymmetric Information（PDF p768–772，书页 741–745；38.3＋38.4＋38.5）

- **状态**：已完成（第 38 章 2/5 批）；追加到 `markdown/3801-chapter38.md`；0 编号图、0 新脚注（累计脚注仍 [1,2]）。
- **内容**：38.3 Adverse Selection（上节所述现象即 **adverse selection** 实例：高信息获取成本下低质品挤出高质品；问题严重到可摧毁市场；自行车盗窃险例：按平均失窃率定价，安全社区不需要保险、高失窃社区最想买，理赔多来自高风险区，平均概率定价误导，公司得到的是 *adverse selection* 而非无偏客户群；“adverse selection”一词最早用于保险业；保本须按“worst-case”预测定价，低风险但非可忽略者不愿买高价保险；健康险类似：不能按人口平均发病率、只能按潜在购买者群体平均定价，最想买者最需要；强制购买反映人口平均风险的保险可使人人变好：高风险者以低于实际风险的费率投保受益，低风险者得到比 *only* 高风险者投保时更有利的保险；强制购买计划主导均衡对多数经济学家反直觉——通常“more choice is better”，限制选择反成 Pareto 改进，悖论源于低风险与高风险人群间外部性；社会机构缓解：雇主把健康险作为 fringe benefit 包的一部分，公司按全体雇员平均定价且必须 *all* 员参保，消除 adverse selection）；38.4 Moral Hazard（保险业另一问题 **moral hazard**；盗抢险再设例：简化为所有人居住失窃概率相同、无逆向选择；但失窃概率受车主 *actions* 影响：不锁车／薄锁更易被盗；健康生活方式则较少需要保险；影响事件发生概率的行为称 *taking care*；定价须考虑消费者适当 care 激励：无保险时有激励采取最大 care，买不到盗抢险则都用大贵锁，个人承担行为全部成本，“invest”care 直到边际收益＝边际成本；买保险后个人承担的被盗成本大减，丢车报案领保险金替换，完全赔付时毫无 care 激励，这种激励缺失即 **moral hazard**；权衡：保险太少承担大量风险，保险太多 care 不足；care 可观察则无问题：公司按 care 量定价，现实中对装喷淋系统的企业、吸烟者／非吸烟者差别定价；公司无法观察被保者全部相关行为，权衡：全额保险 care 太少；合同类型：公司不愿提供“complete”保险，总要消费者承担部分风险，故保单含“deductible”免赔额；让消费者付部分索赔以保持其采取 *some* care 的激励；即使能核实 care 量愿全额承保，但消费者可 *choose* care 量，公司无法观察 care 水平时不允许想买多少买多少；与标准市场分析的悖论：竞争市场交易量由需求＝供给决定（边际意愿支付＝边际意愿出售），moral hazard 均衡下每个消费者想买更多保险、公司也愿提供更多（若保持同 care 量），但交易不会发生——能买更多就会理性选择更少 care）；38.5 Moral Hazard and Adverse Selection（moral hazard：一方无法观察另一方行为，又称 **hidden action** problem；adverse selection：一方无法观察另一方商品“type”或质量，又称 **hidden information** problem；hidden action 市场均衡通常含某种 rationing：公司想多提供但不愿，因会改变客户激励；hidden information 均衡通常因“good”/“bad”类型间外部性而交易过少；均衡结果看似无效，须谨慎：“inefficient relative to what?”相对完全信息均衡总是无效，但对政策帮助不大；真正问题：即便政府与公司信息问题相同，政府干预能否改善效率；hidden action 情形答案通常“no”：政府不能观察 care 则不比保险公司好；政府或有公司没有的工具——强制特定 care、对未尽责设刑事惩罚；但若只能定价格数量，不比私人市场好；hidden information 类似：政府 *compel* 各风险等级人群投保可使人人变好，表面是干预好例；但干预也有成本，政府法令决策未必比私人公司成本有效；有政府行动能改善社会福利不代表会被采取；adverse selection 也可有纯私人解：健康险作 fringe benefit 有助消除问题）。
- **自查**：`page_check.py` p768–772 缺 0、白 0（5 页）；`audit_md.py` PASS（图引用 1 张全解析；2 条 $$ 成对；脚注标记与定义双向匹配 [1,2]；无格式化损伤；p768/769/770/771 未命中为断词碎片，p772 未命中全属 38.6 Signaling 下一批）；本批 0 编号图、0 表，无图版边检；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记疑误。止于 38.5 末句 “help to eliminate the adverse selection problem.”；下一批 38-03（38.6 Signaling，EXAMPLE Sheepskin Effect，注 3/4/5，PDF p772–776）。
#### 38-03 Asymmetric Information（PDF p772–776，书页 745–749；38.6 Signaling）

- **状态**：已完成（第 38 章 3/5 批）；追加到 `markdown/3801-chapter38.md`；0 编号图、0 表；新增脚注 [3,4,5]（累计 [1,2,3,4,5]）。
- **内容**：38.6 Signaling（二手车市场回顾：车主知质量、买家猜测，信息不对称致交易过少；好车车主有激励向潜在买家 **signal** 车况；一个合理信号是提供 **warranty**——承诺在车成 lemon 时赔付约定金额，好车车主负担得起、lemon 车主负担不起；信号可改善市场，但也可能使市场表现变差；Spence 教育市场模型：两类工人 able/unable，边际产品 $a_2$/$a_1$（$a_2>a_1$），比例 $b$ able、$1-b$ unable；线性生产函数总产出 $a_1L_1+a_2L_2$；竞争劳动市场；质量可观察则 $w_2=a_2$、$w_1=a_1$，付边际产品，有效均衡；不可观察边际产品则给平均工资 $w=(1-b)a_1+ba_2$，好坏工人都接受则无 adverse selection，产出利润同可观察；信号为教育：$e_1$/$e_2$ 教育量，成本 $c_2e_2$/$c_1e_1$（含学费、机会成本、努力成本）；工人选教育量、厂商按教育量定工资；极端假设教育完全不影响生产率；均衡取决于教育成本：$c_2<c_1$（able 边际教育成本更低），$e^*$ 满足 $(a_2-a_1)/c_1<e^*<(a_2-a_1)/c_2$；able 选 $e^*$、unable 选 0，厂商付 $e^*$ 者 $a_2$、以下 $a_1$；unable 买教育收益 $a_2-a_1$、成本 $c_1e^*$，$a_2-a_1<c_1e^*$ 故选 0 最优；able 条件 $a_2-a_1>c_2e^*$ 成立；工资模式确为均衡，教育水平在均衡中作为生产率信号，称 **separating equilibrium**；另一可能 **pooling equilibrium**，两类工人做 *same* 选择；若 $c_2>c_1$，able 教育成本更高，唯一均衡为按平均能力付工资、无信号发生；分离均衡社会视角无效：able 为获取信号付费但不改变生产率，产出与无信号时相同，信号获取社会视角是纯浪费；无效性源于外部性：都按平均产品付则 able 工资被 unable 拖累，故有激励投资信号区别于较不能者，投资有私人收益无社会收益；信号不总致无效，二手车质保类促进交易，有信号均衡优于无信号，信号可好可坏逐案评判）；EXAMPLE: The Sheepskin Effect（极端信号模型教育不影响生产率，在校年限仅信号固定能力；夸张：11 年比 10 年更有生产率；回报部分信号、部分技能；劳动经济学家观察：高中毕业者收入远高于仅完成 3 年高中者；高中毕业带来收入提升是完成一年未毕业高中的 5–6 倍；大学毕业同样跳跃；第 16 年教育回报约为第 15 年的 3 倍；意外是高中毕业收入巨大跳跃，称 **sheepskin effect**（文凭写羊皮）；毕业是某种信号，信号什么？前述模型教育水平是能力信号；Andrew Weiss 研究设备装配工人首月产出：教育对产出影响很小，每多一年中学教育产出增约 1.3%，毕业生与非毕业生产出基本相同；另一数据集：毕业生辞职率、缺勤率显著更低；高工资因更有生产率，更有生产率是因留任更久、缺勤更少；信号模型洞见真实劳动市场，但教育成就发出的实际信号比最简模型复杂）。
- **自查**：`page_check.py` p772–776 缺 0、白 0（5 页）；`audit_md.py` PASS（图引用 1 张全解析；4 条 $$ 成对；脚注标记与定义双向匹配 [1,2,3,4,5]；无格式化损伤；p772–775 未命中为断词碎片，p776 未命中多属 38.7 Incentives 下一批）；本批 0 编号图、0 表，无图版边检；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 1 条（errata.md）：38.6 EXAMPLE Sheepskin 段 “the economic return to the 16th year of schooling are about three times…” 主谓不一致，return 单数应为 is，像素确认原书印 are。注 3（Spence, *Market Signaling*, Harvard UP, 1974）随 Spence 模型段；注 4（Hungerford & Solon, *Review of Economics and Statistics*, 69, 1987, 175–77）随第 16 年回报句；注 5（Weiss, *JPE* 96, 4, 1988, 785–820）随 Andrew Weiss 段。止于 38.6 末句 “the simplest version of the signaling model suggests.”；下一批 38-04（38.7 Incentives，EXAMPLE Voting Rights in the Corporation、Chinese Economic Reforms，注 6，PDF p776–781）。

#### 38-04 Asymmetric Information（PDF p776–781，书页 749–754；38.7 Incentives）

- **状态**：已完成（第 38 章 4/5 批）；追加到 `markdown/3801-chapter38.md`；0 编号图、0 表；新增脚注 [6]（累计 [1,2,3,4,5,6]）。
- **内容**：38.7 Incentives（激励系统设计问题；自拥土地雇人耕种，定何种报酬体系；一次性定额报酬无激励，好计划须使报酬依赖产出，设计核心是报酬对产出的敏感度；模型：$x$ 努力量、$y=f(x)$ 产出、产出价格 1、$s(y)$ 付酬，选 $s(y)$ 最大化利润 $y-s(y)$；工人视角：$c(x)$ 努力成本，效用 $s(y)-c(x)=s(f(x))-c(x)$，备选效用 $\bar u$；**participation constraint** 参与约束 $s(f(x))-c(x)\geq\bar u$；诱导工人选使剩余最大的努力 $\max_x f(x)-s(f(x))$ s.t. 参与约束；约束取等后代入得无约束最大化 $\max_x f(x)-c(x)-\bar u$，选 $x^*$ 使边际产品＝边际成本 $MP(x^*)=MC(x^*)$；激励相容约束 $s(f(x^*))-c(x^*)\geq s(f(x))-c(x)$ for all $x$，**incentive compatibility constraint**；两条件：给工人总效用 $\bar u$、$x^*$ 处边际产品＝边际成本；三种等价最优方案：*Rent* 租地 $s(f(x))=f(x)-R$，$R=f(x^*)-c(x^*)-\bar u$；*Wage labor* 雇佣劳动 $s(x)=wx+K$，$w=MP(x^*)$，$K$ 满足参与约束；*Take-it-or-leave-it* 要么接受要么走人，干 $x^*$ 付 $B^*$、否则 0，$B^*=\bar u+c(x^*)$；三方案都给工人效用 $\bar u$、激励最优 $x^*$，一般层面无理由择一；非最优例 *Sharecropping* 分成制 $s(x)=\alpha f(x)+F$、$\alpha<1$，低效，工人选 $\hat x$ 使 $\alpha MP(\hat x)=MC(\hat x)$，不满足 $MP(x)=MC(x)$ 效率条件；小结：高效激励须使努力决策者成为产出的 **residual claimant** 剩余索取者，激励计划须给工人等于边际产品的边际收益）；EXAMPLE: Voting Rights in the Corporation（股东有投票权、债权人没有；公司利润 $X$，债权人优先索取 $B$，股东得 $X-B$，股东为剩余索取者，有激励做大 $X$；债权人只须确保 $X\geq B$；给股东决策权一般带来更大利润）；EXAMPLE: Chinese Economic Reforms（1979 前公社体制按贡献粗估付酬，5% 自留地、不许进城卖私人农场产出，交易经政府管制市场；1978 末推行 responsibility system 责任制度，超定额产量归农户、可私人市场出售，取消自留地限制、增加私耕土地；1984 末 97% 农户实行；结构近似最优激励机制：付公社一次性定额、超额自留，*marginal* 激励经济上恰当；1978–1984 农业产出增超 61%，但同期政府也改农产品管制价格；三位经济学家分解增长：超四分之三归功激励改善、仅四分之一归功价格改革，注 6）。
- **自查**：`page_check.py` p776–781 缺 0、白 0（6 页）；`audit_md.py` PASS（图引用 1 张全解析；$$ 成对 30 个；脚注标记与定义双向匹配 [1,2,3,4,5,6]；无格式化损伤；p776 未命中为 38.6 尾段断词碎片，p779/780 未命中为行末断词碎片，p781 未命中全属 38.8 下一批）；本批 0 编号图、0 表，无图版边检；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 1 条（errata.md）：38.7 EXAMPLE Voting Rights 段 “in a given years”（应为 given year），像素确认原书印 years。注 6（McMillan, Whalley & Zhu, *JPE* 97, 4, 1989, 781–807）随 Chinese Economic Reforms 增长分解句。止于 Chinese 例末句 “only one-fourth was due to the price reforms.”；下一批 38-05（38.8 Asymmetric Information，EXAMPLE Monitoring Costs、The Grameen Bank，注 7，Summary＋Review Questions，PDF p781–785）。

#### 38-05 Asymmetric Information（PDF p781–785，书页 754–758；38.8 Asymmetric Information＋Summary＋Review Questions）

- **状态**：已完成（第 38 章 5/5 批，章收官）；追加到 `markdown/3801-chapter38.md`；0 编号图、0 表；新增脚注 [7]（累计 [1,2,3,4,5,6,7]）。
- **内容**：38.8 Asymmetric Information（前述分析过度：若努力可完全观察，地租/工资劳动优于分成制，但现实中分成制沿用千年，模型遗漏不完全信息；努力难观察，产出只是努力的 *signal*，受天气、投入质量等 “noise” 影响，按产出付酬不等于按努力付酬；工人可选努力、业主无法完全观察，须从产出推断努力，最优激励方案须反映这一推断问题；四方案在努力与产出非完全相关时的缺陷：*Rent* 工人承担全部随机风险，工人更厌恶风险时低效；*Wage labor* 须观察劳动投入量，只看工时不够，无法观察投入则方案不可行；*Take-it-or-leave-it* 按劳动投入则同 wage labor 问题，按产出则工人承担全部风险，略欠目标产出即零报酬；*Sharecropping* 折中：部分按产出、风险共担；不对称信息使激励评价大变：wage labor 不可行，Rent 与 take-it-or-leave-it 风险过重，分成制是两极端间折中）；EXAMPLE: Monitoring Costs（便利店员努力难观察，货架/销量可见、礼貌难观察；东欧前共产主义国家服务恶劣；匈牙利企业家 Gabor Varszegi 布达佩斯照相馆高质服务致富；不招共产党时期雇员、付四倍市场工资，单店人少、监督成本高，被解雇代价高可减少偷懒、显著降低监督成本，注 7）；EXAMPLE: The Grameen Bank（孟加拉乡村放债人年息超 150%，Citibank 不如放债人；放债人三点比较优势：适应小规模放贷、优劣信用风险信息更全、更能监督还款；三问题——规模报酬、adverse selection、moral hazard——使其维持地方垄断；欠发达国家地方垄断有害，150% 利息下许多盈利项目无人做；Muhammad Yunus 创立 Grameen Bank（乡村银行）：多人组贷，先放两名成员，成功还款再放两名，最后放组长；组内成员相互挑选、互助共享专长，选人与监督由农民自己完成；月放 47.5 万笔、均额 $70，回收率约 98%（孟加拉传统放债人 30–40%），已推广到南北美其他贫困地区）；Summary 8 条（不对称信息致市场均衡迥异；adverse selection 类型不可观察；逆向选择市场交易过少、强制交易可使人人变好；moral hazard 一方无法观察另一方行动；signaling 投资者投资信号区分彼此；信号投资私人有益但公共浪费、也有助解决信息不对称；完全可观察努力下剩余索取者 equate 边际收益与边际成本；信息不完全时须风险共担兼提供激励的方案）；Review Questions 5 题。
- **自查**：`page_check.py` p781–785 缺 0、白 0（5 页）；`audit_md.py` PASS（图引用 1 张全解析；$$ 成对 30 个；脚注标记与定义双向匹配 [1,2,3,4,5,6,7]；无格式化损伤；未命中全为行末断词碎片）；本批 0 编号图、0 表，无图版边检；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：登记照印疑误 3 条（errata.md）：Summary 1 “equilbrium”（应为 equilibrium）；Summary 6 “publically”（标准拼法 publicly）；Grameen Bank bullet 3 “insure repayment”（ensure/insure 混用，待核）。注 7（Greenhouse, *New York Times*, June 5, 1990, A1）随 Monitoring Costs 段。第 38 章 Asymmetric Information 五批全部收官；下一批为 Mathematical Appendix（PDF p786–795，A1–A10，拆 90-01/90-02）。

#### 90-01　Mathematical Appendix（PDF p786–p791 顶，书页 A1–A6 顶；A.1 Functions … A.8 Slopes and Intercepts）

- **状态**：已完成（附录 1/2 批）；新建 `markdown/9000-math-appendix.md`；2 张编号图（Fig A.1/A.2）；0 表；0 脚注。
- **内容**：A.1 Functions（**function**、**transformations**、**independent variable**、**dependent variable**，*unique*，$y=f(x)$）；A.2 Graphs（**graph**，Figure A.1 两面板 $y=2x$／$y=x^2$；数学与经济学坐标轴习惯相反）；A.3 Properties of Functions（**continuous function**、**smooth**、**monotonic function**、**positive/negative monotonic function**）；A.4 Inverse Functions（**inverse function**；$y=2x$ 反函数 $x=y/2$；$y=x^2$ 无反函数 $\pm\sqrt y$）；A.5 Equations and Identities（**equation**、**solution**、**identity**、**satisfies**；三式 $2x=8$、$x^2=9$、$f(x)=0$；恒等式 $(x+y)^2\equiv x^2+2xy+y^2$、$2(x+1)\equiv 2x+2$；$\equiv$ 记号）；A.6 Linear Functions（**linear function**、**affine function**；$y=ax+b$；$y=2x+3$、$y=x-99$；隐式 $ax+by=c$ 标准化 $y=c/b-a/b\,x$）；A.7 Changes and Rates of Change（$\Delta x$；**marginal change**、**rate of change**；$\Delta y/\Delta x$ 定义；线性函数变化率恒为 $b$；非线性 $y=x^2$ 变化率 $2x+\Delta x$，小变化近似 $2x$）；A.8 Slopes and Intercepts（**slope**、**vertical intercept**、**horizontal intercept**、**tangent**；Fig A.2 两面板 $y=-2x+4$ 与 $y=x^2$ 切线；通式截距 $y^*=b$、$x^*=-b/a$；隐式 $a_1x_1+a_2x_2=c$ 的 $x_1^*=c/a_1$、$x_2^*=c/a_2$、斜率 $-a_1/a_2$；切线定义；正负斜率判据）。
- **自查**：`page_check.py` p786–791 缺 0、白 0（6 页）；`audit_md.py` PASS（图引用 2 张全解析；$$ 成对 30 个；无脚注；无格式化损伤；p786–789 未命中为断词/连字碎片，p791 未命中全属 A.9/A.10 下一批）；图版边检 EDGE-CHECK OK（2 张，切字 0、灰带 0，四边 GRAYBG 为浅蓝图版底）；CR=0、UTF-8 无 BOM、LF 行尾、无连续空行。
- **备注**：本批无新登记照印疑误。批次边界按「不切断小节」微调：90-01 收 A.1–A.8 完整小节，止于 p791 顶末句 “be negative.”；A.9 Absolute Values and Logarithms 标题起归 90-02。两张图甩掉图注散文与装饰外框线，保留坐标轴/刻度/曲线/面板标号/图内标签。

#### 90-02　Mathematical Appendix（PDF p791 中–p795，书页 A6 中–A10；A.9 Absolute Values and Logarithms … A.15 Constrained Optimization）

- **状态**：已完成（附录 2/2 批，全书收官）；并入 `markdown/9000-math-appendix.md`；0 编号图、0 表、0 脚注。
- **内容**：A.9 Absolute Values and Logarithms（**absolute value** 分段定义、**logarithm**/**log**、$\ln(xy)=\ln x+\ln y$、$\ln e=1$、$\ln(x^y)=y\ln x$）；A.10 Derivatives（**derivative** 极限定义、$f'(x)$、线性 $y=ax+b$ 导数 $a$、$x^2$ 导数 $2x$、$\ln x$ 导数 $1/x$）；A.11 Second Derivatives（**second derivative**、凹/凸/平判据）；A.12 The Product Rule and the Chain Rule（乘积法则、**composite function**、**chain rule**、$2\times 2x=4x$ 例）；A.13 Partial Derivatives（**partial derivative** 两式、holding $x_2$ fixed、全导数链式法则）；A.14 Optimization（**maximum**/**minimum**、**first-order**/**second-order condition**、二元偏导一阶条件）；A.15 Constrained Optimization（$\max$ 记号、**objective function**、**constraint**，指向 Chapter 5 Appendix）。
- **自查**：`page_check.py` p791–795 缺 0、白 0（5 页）；`audit_md.py` PASS（图引用 2 张全解析；$$ 成对 84 个；无脚注；无格式化损伤；词覆盖仅 p792 断词碎片 1 个）；编码 UTF-8 无 BOM、LF、无连续空行。
- **备注**：本批无新登记照印疑误。附录 A.1–A.15 全部转录完成；Answers（p796–815）、Index（p816–825）按既定拍板不转录。
