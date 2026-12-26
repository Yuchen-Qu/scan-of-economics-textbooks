# Nicholson — Microeconomic Theory: Basic Principles and Extensions（12th ed. 英文原版）扫描稿

Walter Nicholson、Christopher M. Snyder，*Microeconomic Theory: Basic Principles and Extensions*, Twelfth Edition（Cengage Learning, 2017）的逐页精读稿。

**进度：全书 56/89 批已录，下一批 13-04（第 13 章末批，13.6–13.7＋Extensions＋Summary＋Problems＋SFR）。**（2026-12-26）

**文档分工**（接手先读这三份，职责不重叠）：

- **本文件 `README.md`**：交付说明 ＋ 进度看板（全书总览表、各章状态、下一批指针）
- **[`agent.md`](agent.md)**：施工图：原件测绘、批次页区间表、口径对照、每批流程、风险清单、缺页台账、当前批指针
- **[`errata.md`](errata.md)**：照印疑误台账（处置一律「照印保留」）

## 原件摘要

- 源 PDF：`textbooks\微观经济学\中级微观经济学\英文教材\(Walter_Nicholson;_Christopher_M._Snyder)_Microeconomic_Theory_Basic_Principles_and_Extensions_12th_Edition.pdf`（完整路径与幅面见 `agent.md` §3）。
- 全书 **786 页**；正文 **书页 = PDF 页 − 24**（后置 Glossary 沿用同一偏移）；前置用罗马页码 `ix–xxi`。
- 转录范围：**Preface（p21–24）＋ 8 个篇扉页（含篇导言）＋ 正文 19 章（p27–740，书页 3–716）＋ Glossary（p765–772，书页 741–748）**。
- 不转录：封面/电子版说明/版权（p1–10）、Brief Contents（p11–12）、Contents（p13–20）、Brief Answers（p741–750）、Solutions to Odd（p751–764）、Index（p773–786）。
- 渲染基准 300 dpi 整页 PNG；图为矢量线条（含内嵌位图的正文页仅 68 页），按原书 Figure/Table 编号裁回原位。
- **批次总量**：按「每批 2–6 个完整小节、8–12 页」口径，正文 165 节 ＝ **79 批**（每批 4–15 页）＋ 篇扉页 **8 批** ＋ 前言 1 批 ＋ 术语表 1 批，**全书共 89 批**；Summary／Problems／Suggestions for Further Reading／Extensions／第 17 章附录并入各章末批，不另计批号。
- **与中文版的关系**：同版次中译本另有已完成项目 [`中文教材/微观经济学/中级微观经济学/尼科尔森_微观经济理论基本原理与扩展_第12版_微观经济学`](../../../../中文教材/微观经济学/中级微观经济学/尼科尔森_微观经济理论基本原理与扩展_第12版_微观经济学/README.md)；本册按英文原版独立转录，不共用文件、不互为对照版。

## 目录结构

```
markdown/
  0000-preface.md              # Preface（PDF 21–24，罗马 xix–xxi）
  0100-part1-opening.md        # 第 1 篇 Introduction（PDF 25–26，书页 1–2）
  0101-chapter01.md            # 第 1 章 Economic Models（PDF 27–44，书页 3–20）
  0102-chapter02.md            # 第 2 章 Mathematics for Microeconomics（PDF 45–110，书页 21–86）
  0200-part2-opening.md        # 第 2 篇 Choice and Demand（PDF 111–112，书页 87–88）
  0203-chapter03.md            # 第 3 章 Preferences and Utility（PDF 113–138，书页 89–114）
  0204-chapter04.md            # 第 4 章 Utility Maximization and Choice（PDF 139–164，书页 115–140）
  0205-chapter05.md            # 第 5 章 Income and Substitution Effects（PDF 165–206，书页 141–182）
  0206-chapter06.md            # 第 6 章 Demand Relationships among Goods（PDF 207–227，书页 183–203）
  0300-part3-opening.md        # 第 3 篇 Uncertainty and Strategy（PDF 229–230，书页 205–206）
  0701-chapter07.md            # 第 7 章 Uncertainty（PDF 231–270，书页 207–246，已完成）
  0801-chapter08.md            # 第 8 章 Game Theory（PDF 271–318，书页 247–294，已完成）
  0400-part4-opening.md        # 第 4 篇 Production And Supply（PDF 319–320，书页 295–296，已完成）
  0901-chapter09.md            # 第 9 章 Production Functions（PDF 321–348，书页 297–324，已完成）
  1001-chapter10.md            # 第 10 章 Cost Functions（PDF 349–386，书页 325–362，已完成）
  1101-chapter11.md            # 第 11 章 Profit Maximization（PDF 387–421，书页 363–397，已完成；p422 装饰照片页不录）
  0500-part5-opening.md        # 第 5 篇 Competitive Markets（PDF 423–424，书页 399–400，已完成；p424 装饰背页不录正文）
  1201-chapter12.md            # 第 12 章 The Partial Equilibrium Competitive Model（PDF 425–471，书页 401–447，5/5；p472 装饰背景页不录）
  1301-chapter13.md            # 第 13 章 General Equilibrium and Welfare（PDF 473–499，书页 449–475，3/4）
  …                            # 第 3–19 章，批号与区间见 agent.md §4
  0819-chapter19.md            # 第 19 章 Externalities and Public Goods（PDF 707–740，书页 683–716）
  9000-glossary.md             # Glossary of Frequently Used Terms（PDF 765–772，书页 741–748）
images/
  chapterNN/                   # 各章正文插图（图号与原书一一对应）
```

命名规则：有 PART 篇扉页，篇扉页 `PP00-partN-opening.md`（PP＝篇号两位），章正文 `PPCC-chapterNN.md`（CC＝全书章号两位，如 `0203-chapter03.md`）；前言 `0000-`、术语表 `9000-`。`images/chapterNN/` 目录名与正文章号一致，正文 `../images/` 引用不受前缀影响。

## 全书扫描进度总览

全书 = 前言 1 批 ＋ 8 篇扉页 ＋ 19 章（165 节 / 79 批）＋ 术语表 1 批；**共 89 批**，已完成 56/89。书页 = PDF 页 − 24。

| 单元 | PDF 页 | 书页 | 批数 | 状态 |
| --- | --- | --- | --- | --- |
| Preface | 21–24 | xix–xxi | 1 | 未扫描 |
| 第 1 篇 Introduction | 25–26 | 1–2 | 1 | 已完成（2026-12-25） |
| 1. Economic Models | 27–44 | 3–20 | 2 | 已完成（2026-12-25） |
| 2. Mathematics For Microeconomics | 45–110 | 21–86 | 8 | 已完成（8/8，2026-12-25） |
| 第 2 篇 Choice And Demand | 111–112 | 87–88 | 1 | 已完成（2026-12-25） |
| 3. Preferences And Utility | 113–138 | 89–114 | 3 | 已完成（3/3，2026-12-25） |
| 4. Utility Maximization And Choice | 139–164 | 115–140 | 3 | 已完成（3/3，2026-12-25） |
| 5. Income And Substitution Effects | 165–206 | 141–182 | 4 | 已完成（4/4，2026-12-25） |
| 6. Demand Relationships Among Goods | 207–227 | 183–203 | 2 | 已完成（2/2，2026-12-25；p228 空白页不录） |
| 第 3 篇 Uncertainty And Strategy | 229–230 | 205–206 | 1 | 已完成（2026-12-25；p230 装饰照片页不录） |
| 7. Uncertainty | 231–270 | 207–246 | 5 | 已完成（5/5，2026-12-25） |
| 8. Game Theory | 271–318 | 247–294 | 6 | 已完成（6/6，2026-12-25） |
| 第 4 篇 Production And Supply | 319–320 | 295–296 | 1 | 已完成（2026-12-25） |
| 9. Production Functions | 321–348 | 297–324 | 3 | 已完成（3/3，2026-12-25） |
| 10. Cost Functions | 349–386 | 325–362 | 3 | 已完成（3/3，2026-12-25） |
| 11. Profit Maximization | 387–421 | 363–397 | 4 | 已完成（4/4，2026-12-26；p422 装饰照片页不录） |
| 第 5 篇 Competitive Markets | 423–424 | 399–400 | 1 | 已完成（2026-12-26；p424 装饰背页不录正文） |
| 12. The Partial Equilibrium Competitive Model | 425–472 | 401–448 | 5 | 5/5 已完成（2026-12-26；p472 装饰背景页不录） |
| 13. General Equilibrium And Welfare | 473–512 | 449–488 | 4 | 3/4 已录（2026-12-26；13-01 导语＋13.1–13.2，13-02 13.3–13.4，13-03 13.5 Exchange，PDF 473–499／书页 449–475） |
| 第 6 篇 Market Power | 513–514 | 489–490 | 1 | 未扫描 |
| 14. Monopoly | 515–548 | 491–524 | 4 | 未扫描 |
| 15. Imperfect Competition | 549–596 | 525–572 | 6 | 未扫描 |
| 第 7 篇 Pricing In Input Markets | 597–598 | 573–574 | 1 | 未扫描 |
| 16. Labor Markets | 599–622 | 575–598 | 3 | 未扫描 |
| 17. Capital And Time | 623–654 | 599–630 | 4 | 未扫描 |
| 第 8 篇 Market Failure | 655–656 | 631–632 | 1 | 未扫描 |
| 18. Asymmetric Information | 657–706 | 633–682 | 6 | 未扫描 |
| 19. Externalities And Public Goods | 707–740 | 683–716 | 4 | 未扫描 |
| Glossary of Frequently Used Terms | 765–772 | 741–748 | 1 | 未扫描 |

**下一批指针**：13-04 第 13 章 General Equilibrium And Welfare 末批（13.6 A Mathematical Model of Production and Exchange、13.7 Computable General Equilibrium Models＋Extensions＋Summary＋Problems＋SFR，p499 中段→p512 页末）。`13-03` 已录（PDF p488 中段–p499 顶，书页 464–475，12 页；13.5 A Mathematical Model of Exchange，Fig 13.7–13.9，注 9–17，式 13.26–13.55，Example 13.3）。执行方式＝手动逐批（2026-12-26 本章开工重问确认）。第 13 章分节与节界见 `agent.md` §4。

## 成品排版规范（摘要）

完整规范以 skill `references/md-latex-conventions.md` 为准，本书口径要点：

1. **公式**：行内仍行内、行间仍行间；行间式单行成块 `$$…$$`（不拆三行），编号写 `\tag{N.M}`，`\tag` 在块内顶层最后一行。
2. **脚注**：正文裸 `[n]`，注块 `> **[Note n]**　正文`，紧跟被注段；不汇总到文末。
3. **插图**：`![Figure N.M](../images/chapterNN/figN-M-slug.png)`，空一行后写斜体图注，图与注不得同行。
4. **表格**：规整矩形表走 GFM 管道表；合并格/支付矩阵/阶梯角标整框截图。
5. **引号**：正文弯引号 `“ ”`，不用 ASCII `"` 或 LaTeX 式反引号。
6. **front matter**：`source_pdf` 等 Windows 路径在双引号内写双反斜杠或正斜杠，避免 YAML 转义失败。
