# README.md — 曼昆《Macroeconomics》第 10 版（英文）扫描转录

## 原件

- 底本（首次转录）：`(N._Gregory_Mankiw)_Macroeconomics_10th_Edition.pdf`，719 页，原生电子版，有完整文字层，无页脚页码
- 补录底本（二次工程）：`(N._Gregory_Mankiw)_Macroeconomics_10th_Edition_Scan.pdf`，668 页纸质扫描版，偏移 印刷页 = PDF 页 − 38
- 版式：709×879 pt 单栏
- 结构：5 篇 19 章，正文 PDF 44–636；原书无独立篇扉页，已补建 5 个仅含标题的 Part 文件（`PP00-partX-opening.md`）
- 批数：首次转录 42 批（前置 1 + 正文 39 + 后置 2），已收官；Scan 版栏目补录另计 19 批（一章一批，见 `appendix-batches.md`）

## 成品规范（给读结果的人）

- 一节一个 Markdown 标题，标题层级照原书；英文原文照录，不译不删。
- 术语：书内青绿下划线术语用 `**加粗**`；真斜体（强调、书名）用 `*斜体*`。
- 行间公式 `$$` 单行式，式号写 `\tag{}`；行内公式 `$...$`。
- 图：`![](../images/chapterNN/figN-M-slug.png)`，图行单独成段，空一行后写图注 `**Figure N-M …**`，`Note:`／`Data from:` 各占一段。
- 表：Markdown 真表，表题在上，不用截图代替。
- 脚注：`[n]` 就地，注文在该节末尾，`> **[注 n]**　` 起排。

## 单元进度表

| 单元 | PDF 页 | 批数 | 已录 | 状态 |
| --- | --- | --- | --- | --- |
| 前置（Prelude + Preface） | 18–29 | 1 | 1 | 已录（2026-12-23） |
| Part I Introduction | 44–89 | 0 | 1 | 已录（2026-12-29，仅标题） |
| 第 1 章 The Science of Macroeconomics | 44–59 | 1 | 1 | 已录（2026-12-23） |
| 第 2 章 The Data of Macroeconomics | 60–89 | 2 | 2 | 已录（2026-12-23） |
| Part II Classical Theory: The Economy in the Long Run | 90–256 | 0 | 1 | 已录（2026-12-29，仅标题） |
| 第 3 章 National Income | 90–124 | 2 | 2 | 已录（2026-12-23） |
| 第 4 章 The Monetary System | 125–148 | 3 | 3 | 已录（2026-12-23） |
| 第 5 章 Inflation | 149–180 | 2 | 2 | 已完成（2026-12-23） |
| 第 6 章 The Open Economy | 181–229 | 3 | 3 | 已完成（2026-12-23） |
| 第 7 章 Unemployment and the Labor Market | 230–256 | 2 | 2 | 已完成（2026-12-23） |
| Part III Growth Theory: The Economy in the Very Long Run | 257–326 | 0 | 1 | 已录（2026-12-29，仅标题） |
| 第 8 章 Economic Growth I | 257–289 | 3 | 3 | 已完成（2026-12-23） |
| 第 9 章 Economic Growth II | 290–326 | 3 | 3 | 已完成（2026-12-23） |
| Part IV Business Cycle Theory: The Economy in the Short Run | 327–488 | 0 | 1 | 已录（2026-12-29，仅标题） |
| 第 10 章 Introduction to Economic Fluctuations | 327–357 | 2 | 2 | 已完成（2026-12-23） |
| 第 11 章 Aggregate Demand I: Building the IS–LM Model | 358–385 | 2 | 2 | 已完成（2026-12-24） |
| 第 12 章 Aggregate Demand II | 386–415 | 2 | 2 | 已完成（2026-12-24） |
| 第 13 章 The Open Economy Revisited | 416–459 | 2 | 2 | 已完成（2026-12-24） |
| 第 14 章 Aggregate Supply and the Short-Run Tradeoff | 460–488 | 2 | 2 | 已完成（2026-12-24） |
| Part V Topics in Macroeconomic Theory and Policy | 489–636 | 0 | 1 | 已录（2026-12-29，仅标题） |
| 第 15 章 A Dynamic Model of Economic Fluctuations | 489–527 | 2 | 2 | 已录（2026-12-24） |
| 第 16 章 Alternative Perspectives on Stabilization Policy | 528–551 | 1 | 1 | 已录（2026-12-24，第 16 章收官） |
| 第 17 章 Government Debt and Budget Deficits | 552–578 | 1 | 1 | 已录（2026-12-24，第 17 章收官） |
| 第 18 章 The Financial System | 579–603 | 2 | 2 | 已录（2026-12-24，第 18 章收官） |
| 第 19 章 The Microfoundations of Consumption and Investment | 604–636 | 2 | 2 | 已录（2026-12-24，第 19 章收官） |
| 后置（Epilogue / Glossary） | 637–667 | 2 | 2 | 已录（2026-12-24） |

**合计：42 批（前置 1 + 正文 39 + 后置 2），已录 42 批，全书收官。**

## 小节进度表

见 `appendix-batches.md`（逐批表即小节账；每批交付后把该行状态改为「已录（日期）」）。

## 下一批

首次转录 42 批已全部录完（2026-12-24 收官）。

**二次工程：Scan 版栏目补录（已完成，19/19）**——数字版电子书剥离了章末教学栏目，现按纸质 Scan 版全套补录（Quick Quiz / Summary / Key Concepts / Questions for Review / Problems and Applications / Answers to Quick Quiz），回插原书位置。每章开工先核对该章正文有无遗漏，发现缺口即在本章增补批次；5 处已录 More Problems 只核对不重录。1-X（第 1 章）…19-X（第 19 章）全部已录。逐批区间与状态见 `appendix-batches.md`「Scan 版栏目补录」分区。

> 2026-12-24 用户弹窗拍板（第 18 章）：原 18-1（579–603，25 页）超 20 页阈值，拆为 **18-1（579–586，章首导语 + §18-1，含原书空白页 p586）** 与 **18-2（587–603，§18-2 + Conclusion）**，全书批数 41→42（正文 38→39 批）。

> 2026-12-23 用户弹窗拍板（第 9 章）：原 9-1（290–310，21 页）超 20 页阈值，拆为 **9-1（290–296，章首导语 + §9-1）**、**9-2（297–310，§9-2 + §9-3）**、**9-3（311–326，§9-4 + §9-5 + 章附录 + More Problems）**，全书批数 40→41（正文 37→38 批）；章末 APPENDIX（318–325）同批拍板「并入本章最后一批」。

> 2026-12-23 用户弹窗拍板：原 6-2（201–229，29 页）超 20 页阈值，拆为 **6-2（201–216，§6-3）** 与 **6-3（217–229，§6-4 + 章附录 + More Problems）**，全书批数 37→38。
>
> 2026-12-23 用户弹窗拍板（第 8 章）：原 8-1（257–279，23 页）超 20 页阈值，拆为 **8-1（257–270，章首导语 + §8-1）**、**8-2（271–279，§8-2）**、**8-3（280–289，§8-3 + §8-4）**，全书批数 39→40（正文 36→37 批）。
>
> 2026-12-23 用户弹窗拍板（第 7 章）：原 7-1（230–256，27 页）同超 20 页阈值，拆为 **7-1（230–243，章首导语 + §7-1…§7-3）** 与 **7-2（244–256，§7-4…§7-6）**，全书批数 38→39。

## 相关文档

- 施工档案与页区间：`agent.md`
- 逐批表：`appendix-batches.md`
- 照印疑误：`errata.md`
