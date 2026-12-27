# Varian — Intermediate Microeconomics: A Modern Approach（9th ed. 英文原版）扫描稿

Hal R. Varian, *Intermediate Microeconomics: A Modern Approach*, Ninth Edition（W. W. Norton）的逐页精读稿。

**文档分工**（接手先读这三份，职责不重叠）：

- **本文件 `README.md`**：交付说明 ＋ 进度看板（全书总览表、各章状态、下一批指针）
- **[`agent.md`](agent.md)**：施工图：原件测绘、批次页区间表、口径对照、每批流程、风险清单、缺页台账、当前批指针
- **[`errata.md`](errata.md)**：照印疑误台账（处置一律「照印保留」）

## 原件摘要

- 源 PDF：`textbooks\微观经济学\中级微观经济学\英文教材\(Hal_R._Varian)_Intermediate_Microeconomics_A_Modern_Approach_9th_Edition.pdf`（完整路径与幅面见 `agent.md` §3）。
- 全书 **825 页**；正文 **书页 = PDF 页 − 27**；前置用罗马页码，后置数学附录/Answers/Index 用 A1–A40 独立编号。
- 转录范围：**Preface（p20–26）＋ 正文 38 章（p28–785，书页 1–758）＋ Mathematical Appendix（p786–795，A1–A10）**。
- 不转录：封面/书名/版权/题献/空白/目录（p1–19）、Answers（p796–815）、Index（p816–825）。
- 渲染基准 300 dpi 整页 PNG；正文图为矢量线条，按原书 Figure/Table 编号裁回原位。
- **批次总量**：按「每批 3–5 个完整小节」口径（对齐中文版），正文 330 节 ＝ 83 批 ＋ 前言 1 批 ＋ 数学附录 2 批，**全书共 86 批**；章末 Summary、Review Questions、19 个章末附录并入各章末批，不另计批号；章内逐批分组在各章开工细表核定。

## 目录结构

```
markdown/
  0000-preface.md            # Preface（PDF 20–26，罗马 XX–XXV；已完成）
  0101-chapter01.md          # 第 1 章 The Market（PDF 28–46，书页 1–19；已完成）
  0201-chapter02.md          # 第 2 章 Budget Constraint（PDF 47–59，书页 20–32；已完成）
  0301-chapter03.md          # 第 3 章 Preferences（PDF 60–80，书页 33–53；已完成）
  …                          # 第 3–37 章，批号与区间见 agent.md §4
  3801-chapter38.md          # 第 38 章 Asymmetric Information（PDF 764–785，书页 737–758）
  9000-math-appendix.md      # Mathematical Appendix（PDF 786–795，A1–A10）
images/
  chapterNN/                 # 各章正文插图（图号与原书一一对应）
  math-appendix/             # 数学附录插图
```

命名规则：无 PART 篇扉页，章正文 `NN01-chapterNN.md`（NN＝章号）；前言 `0000-`、书末附录 `9000-`。`images/chapterN/` 目录名与正文章号一致，正文 `../images/` 引用不受前缀影响。

## 全书扫描进度总览

全书 = 1 篇前言 ＋ 38 章（330 小节）＋ 数学附录；**共 86 批**（正文 83 ＋ 前言 1 ＋ 附录 2）。已完成 86/86 批，第 37 章 Public Goods 已完成（4/4 批），第 38 章 Asymmetric Information 已完成（5/5 批），数学附录已完成（2/2 批）；全书转录收官。书页 = PDF 页 − 27；后置附录为 A 系列编号。

| 条目 | PDF 页 | 书页 | 状态 |
| --- | --- | --- | --- |
| Preface | 20–26 | XX–XXV | 已完成 |
| 1 The Market | 28–46 | 1–19 | 已完成（3/3 批） |
| 2 Budget Constraint | 47–59 | 20–32 | 已完成（2/2 批） |
| 3 Preferences | 60–80 | 33–53 | 已完成（2/2 批） |
| 4 Utility | 81–99 | 54–72 | 已完成（2/2 批） |
| 5 Choice | 100–121 | 73–94 | 已完成（2/2 批） |
| 6 Demand | 122–144 | 95–117 | 已完成（2/2 批） |
| 7 Revealed Preference | 145–162 | 118–135 | 已完成（2/2 批） |
| 8 Slutsky Equation | 163–186 | 136–159 | 已完成（2/2 批） |
| 9 Buying and Selling | 187–208 | 160–181 | 已完成（2/2 批） |
| 10 Intertemporal Choice | 209–229 | 182–202 | 已完成（3/3 批） |
| 11 Asset Markets | 230–243 | 203–216 | 已完成（2/2 批） |
| 12 Uncertainty | 244–262 | 217–235 | 已完成（2/2 批） |
| 13 Risky Assets | 263–277 | 236–250 | 已完成（1/1 批） |
| 14 Consumer's Surplus | 278–296 | 251–269 | 已完成（3/3 批） |
| 15 Market Demand | 297–318 | 270–291 | 已完成（3/3 批） |
| 16 Equilibrium | 319–341 | 292–314 | 已完成（1/1 批） |
| 17 Measurement | 342–356 | 315–329 | 已完成（2/2 批） |
| 18 Auctions | 357–376 | 330–349 | 已完成（2/2 批） |
| 19 Technology | 377–389 | 350–362 | 已完成（2/2 批） |
| 20 Profit Maximization | 390–408 | 363–381 | 已完成（3/3 批） |
| 21 Cost Minimization | 409–422 | 382–395 | 已完成（2/2 批） |
| 22 Cost Curves | 423–439 | 396–412 | 已完成（2/2 批） |
| 23 Firm Supply | 440–457 | 413–430 | 已完成（2/2 批） |
| 24 Industrial Supply | 458–483 | 431–456 | 已完成（3/3 批） |
| 25 Monopoly | 484–505 | 457–478 | 已完成（2/2 批） |
| 26 Monopoly Behavior | 506–529 | 479–502 | 已完成（2/2 批） |
| 27 Factor Markets | 530–541 | 503–514 | 已完成（1/1 批） |
| 28 Oligopoly | 542–566 | 515–539 | 已完成（3/3 批） |
| 29 Game Theory | 567–582 | 540–555 | 已完成（3/3 批） |
| 30 Game Applications | 583–611 | 556–584 | 已完成（2/2 批） |
| 31 Behavioral Economics | 612–627 | 585–600 | 已完成（1/1 批） |
| 32 Exchange | 628–654 | 601–627 | 已完成（3/3 批） |
| 33 Production | 655–676 | 628–649 | 已完成（3/3 批） |
| 34 Welfare | 677–689 | 650–662 | 已完成（3/3 批） |
| 35 Externalities | 690–712 | 663–685 | 已完成（3/3 批） |
| 36 Information Technology | 713–739 | 686–712 | 已完成（4/4 批） |
| 37 Public Goods | 740–763 | 713–736 | 已完成（4/4 批） |
| 38 Asymmetric Information | 764–785 | 737–758 | 已完成（5/5 批） |
| Mathematical Appendix | 786–795 | A1–A10 | 已完成（2/2 批） |

**下一批指针**：全书 86 批已全部转录完成，无剩余批次。90-02 已录完：A.9 Absolute Values and Logarithms … A.15 Constrained Optimization，0 编号图、0 表、0 脚注，PDF p791 中–p795，书页 A6 中–A10。90-01 已录完：A.1 Functions … A.8 Slopes and Intercepts，Fig A.1/A.2，0 脚注，PDF p786–p791 顶，书页 A1–A6 顶。38-05 已录完：38.8 Asymmetric Information，EXAMPLE Monitoring Costs、The Grameen Bank，注 7，Summary 8 条＋Review Questions 5 题，0 编号图，PDF p781–785，书页 754–758；第 38 章 Asymmetric Information 五批收官。38-04 已录完：38.7 Incentives，EXAMPLE Voting Rights in the Corporation、Chinese Economic Reforms，注 6，0 编号图，PDF p776–781，书页 749–754。38-03 已录完：38.6 Signaling，EXAMPLE Sheepskin Effect，注 3/4/5，0 编号图，PDF p772–776，书页 745–749。38-02 已录完：38.3 Adverse Selection＋38.4 Moral Hazard＋38.5 Moral Hazard and Adverse Selection，0 编号图，0 新脚注，PDF p768–772，书页 741–745。38-01 已录完：章首引言＋38.1 The Market for Lemons＋38.2 Quality Choice，Fig 38.1，注 1/2，PDF p764–768，书页 737–741。37-04 已录完：37.10 Examples of VCG＋37.11 Problems with the VCG＋Summary＋Review Questions＋Appendix，式 (37.2)，0 编号图，PDF p759–763，书页 732–736；第 37 章 Public Goods 四批收官。37-03 已录完：37.8 Voting＋37.9 The Vickrey-Clarke-Groves Mechanism，Fig 37.3，EXAMPLE Agenda Manipulation，注 3，PDF p754–759，书页 727–732。37-02 已录完：37.4 Different Levels of the Public Good＋37.5 Quasilinear Preferences and Public Goods＋37.6 The Free Rider Problem＋37.7 Comparison to Private Goods，Fig 37.1/37.2，EXAMPLE Pollution Revisited，PDF p747–754，书页 720–727。37-01 已录完：章首引言＋37.1 When to Provide a Public Good?＋37.2 Private Provision of the Public Good＋37.3 Free Riding，Table 37.1 博弈矩阵表图，注 1/2，式 (37.1)，PDF p740–747，书页 713–720。

## 成品排版规范（摘要）

完整规范以 skill `references/md-latex-conventions.md` 为准，本书口径要点：

1. **公式**：行内仍行内、行间仍行间；行间式 `$$` 独占行，编号写 `\tag{N.M}`，`\tag` 在块内顶层最后一行。
2. **脚注**：正文裸 `[n]`，注块 `> **[Note n]**　正文`，紧跟被注段；不汇总到文末。
3. **插图**：`![Figure N.M](../images/chapterNN/figN-M-slug.png)`，下一行紧接斜体图注，图与注之间不留空行。
4. **表格**：规整矩形表走 GFM 管道表；合并格/支付矩阵整框截图。
5. **引号**：正文弯引号 `“ ”`，不用 ASCII `"` 或 LaTeX 式反引号。
6. **front matter**：`source_pdf` 等 Windows 路径在双引号内写双反斜杠或正斜杠，避免 YAML 转义失败。