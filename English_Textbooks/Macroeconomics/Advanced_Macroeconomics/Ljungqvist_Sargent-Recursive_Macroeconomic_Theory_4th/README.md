# Ljungqvist & Sargent《Recursive Macroeconomic Theory》第 4 版 — 扫描转录

底本：`(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf`（MIT Press, 2018，第四版）
PDF 1477 页 / 印刷 i–xxi + 1–1390（正文 `印刷页 = PDF 页 − 39`，前置罗马页另计）/ 7 篇 31 章 + 附录 A–B
交付物：`markdown/` 正文 ＋ `images/chapterNN/` 插图（不建 `latex/`、不出 `.tex`）

> **开工先读 `agent.md`**（项目记忆入口：红线、原件测绘、每批流程、当前批指针、缺页台账）；逐批页区间见 `appendix-batches.md`；疑误台账见 `errata.md`。

## 一、全书进度总览

| 单元 | PDF 页 | 印刷页 | 页数 | 计划批数 | 状态 |
| --- | --- | --- | --- | --- | --- |
| 前置：Preface to the Fourth Edition | 24–39 | xxiii–xxxviii | 16 | 2（0-1、0-2） | 未开始 |
| Part I Imperialism of Recursive Methods（Ch.1） | 42–64 | 3–25 | 23 | 1 | 已完成（1/1） |
| Part II Tools（Ch.2–6） | 66–261 | 29–222 | 196 | 10 | 已完成（10/10：2-1…2-3、3-1、4-1、5-1、6-1…6-3；Ch.2–Ch.6 全收官） |
| Part III Competitive Equilibria and Applications（Ch.7–16） | 262–797 | 225–758 | 534 | 23 | 已完成（14/23：7-1、8-1、8-2、8-3、9-1、9-2、10-1、11-1、11-2、11-3、11-4、12-1、13-1、13-2；Ch.7–Ch.13 收官，共 298 页） |
| Part IV Savings Problems and Bewley Models（Ch.17–18） | 796–877 | 759–838 | 80 | 3 | 未开始 |
| Part V Recursive Contracts（Ch.19–26） | 876–1161 | 839–1122 | 284 | 13 | 未开始 |
| Part VI Classical Monetary and Labor Economics（Ch.27–31） | 1160–1411 | 1123–1372 | 250 | 11 | 未开始 |
| Part VII Technical Appendices（A、B） | 1410–1429 | 1373–1390 | 18 | 2 | 未开始 |
| References | 1430–1463 | 1391–1424 | 34 | 2（R-1、R-2） | 未开始 |
| Subject / Author / Matlab Index | 1464–1477 | — | 14 | 不转录（原书索引） | — |

全书 **66 批**（前置 2 + 正文 62 + 参考文献 2）；已完成 **24/66**，还剩 42 批。
**审核状态：第 1 批 1-1 已交付（`markdown/0101-chapter01.md`，PDF 42–64 / 印刷 3–25 / 23 页 / 图 1 幅 / 注 1–16），`audit_md` PASS、`EDGE-CHECK` OK。第 2 批 2-1 已交付（`markdown/0201-chapter02.md`，PDF 68–95 / 印刷 29–56 / 28 页 / 无插图 / 注 1–14），`audit_md` PASS，待验收。第 3 批 2-2 已交付（`markdown/0202-chapter02.md`，PDF 96–122 / 印刷 57–83 / 27 页 / 图 5 幅（2.10.1、2.11.1–2.11.4）/ 注 15–38），`audit_md` PASS、`EDGE-CHECK` OK，待验收。第 4 批 2-3 已交付（`markdown/0203-chapter02.md`，PDF 122–143 / 印刷 83–104 / 22 页，实为 §2.A.2 尾＋章末 Exercises 2.1–2.30 / 无插图 / 注 39），`audit_md` PASS，待验收。第 5 批 3-1 已交付（`markdown/0301-chapter03.md`，PDF 144–153 / 印刷 105–114 / 10 页 / 全章 §3.1–3.3＋Exercise 3.1 / 无插图 / 注 1–9），`audit_md` PASS，待验收。第 6 批 4-1 已交付（`markdown/0401-chapter04.md`，PDF 154–167 / 印刷 115–128 / 14 页 / 全章 §4.1–4.8 / 无插图 / 注 1–7），`audit_md` PASS，待验收。第 7 批 5-1 已交付（`markdown/0501-chapter05.md`，PDF 168–194 / 印刷 129–155 / 27 页，p195 空白页不计 / 全章 §5.1–5.7＋附录 A＋Exercises 5.1–5.14 / 无插图 / 注 1–16），`audit_md` PASS，待验收。第 8 批 6-1 已交付（`markdown/0601-chapter06.md`，PDF 196–220 / 印刷 157–181 / 25 页 / §6.1–6.6 / 图 10 幅（6.2.1、6.3.1–6.3.3、6.4.1、6.5.1–6.5.2、6.6.1–6.6.3）/ 注 1–13），`audit_md` PASS、`EDGE-CHECK` OK、25/25 页词覆盖 1.000，待验收。第 9 批 6-2 已交付（`markdown/0602-chapter06.md`，PDF 221–240 / 印刷 182–201 / 20 页 / §6.7–6.10＋A 开头至 6.A.1 / 图 1 幅（6.8.1）/ 注 14–19），`audit_md` PASS、`EDGE-CHECK` OK、20/20 页词覆盖 1.000，待验收。第 10 批 6-3 已交付（`markdown/0603-chapter06.md`，PDF 241–261 / 印刷 202–222 / 21 页，p262 为 Part III 扉页、p263 空白 / §6.A.2 Example 5＋章末 Exercises 6.1–6.27 / 图 3 幅（6.A.1–6.A.3）/ 注 20），`audit_md` PASS、`EDGE-CHECK` OK（14 张，切字 0）、20/21 页词覆盖 1.000（p242 唯一未命中为页眉 `programming`），待验收。第 11 批 7-1 已交付（`markdown/0701-chapter07.md`，PDF 264–287 / 印刷 225–248 / 24 页，整章一批 / §7.1–7.8＋章末 Exercises 7.1–7.7 / 无插图、无表 / 注 1–13），`audit_md` PASS，24/24 页词覆盖 1.000（未命中项全为页缝断词残片，如 `librium`/`erence`/`cation`，p282 的 `itqiuit` 等为数学串线性化噪声），待验收。第 12 批 8-1 已交付（`markdown/0801-chapter08.md`，PDF 288–312 / 印刷 249–273 / 25 页 / §8.1–8.8（含 8.3.1、8.4.1、8.5.1–8.5.4、8.6.1–8.6.5、8.7.1–8.7.5、8.8.1–8.8.6）/ 图 2 幅（8.3.1、8.3.2）/ 注 1–10），`audit_md` PASS、`EDGE-CHECK` OK，25/25 页词覆盖 1.000（未命中项全为页缝断词残片，如 `ndings`/`erentiable`/`grange`/`ordable`）。第 13 批 8-2 已交付（`markdown/0802-chapter08.md`，PDF 313–339 / 印刷 274–300 / 27 页 / §8.9–8.C.2（含 8.9.4、8.10.1、8.11.1、8.B.1–8.B.5、8.C.1）/ 无插图 / 注 11–21），`audit_md` PASS，27/27 页词覆盖（p313 的 17 处未命中全为已并入 0801 的 §8.8.6 收尾段词），待验收。第 14 批 8-3 已交付（`markdown/0803-chapter08.md`，PDF 340–369 / 印刷 301–330 / 30 页 / §8.C.3 Beneficial market incompleteness ＋ `## Exercises`（Exercise 8.1–8.28）/ 无插图 / 注 22–25），`audit_md` PASS，30/30 页词覆盖（未命中项全为页缝断词残片），待验收。第 15 批 9-1 已交付（`markdown/0901-chapter09.md`，PDF 370–397 / 印刷 331–358 / 28 页 / §9.1–9.7（9.7.1 起头，续 9-2）/ 图 6 幅（9.2.1–9.2.4、9.5.1、9.7.1）/ 注 1–9），`audit_md` PASS，28/28 页词覆盖（未命中项全为页缝断词残片与图内标签），待验收。第 16 批 9-2 已交付（`markdown/0902-chapter09.md`，PDF 398–417 / 印刷 359–378 / 20 页 / §9.8–9.10＋章末 Exercises 9.1–9.13 / 图 1 幅（9.8.1）/ 注 10–11），`audit_md` PASS、`EDGE-CHECK` OK（7 张 0 切字），20/20 页词覆盖（未命中项全为页缝断词残片与图内标签），待验收；第 9 章收官（2/2）。第 17 批 10-1 已交付（`markdown/1001-chapter10.md`，PDF 418–429 / 印刷 379–390 / 12 页，其中 p429 为原书章末空白页 / Ch.10 全章 §10.1–10.5 / 无插图无表 / 注 1–7），`audit_md` PASS，11/12 页有文页词覆盖（未命中项全为页缝断词残片），待验收；第 10 章收官（1/1）。第 18 批 11-1 已交付（`markdown/1101-chapter11.md`，PDF 430–456（另取 p457 页顶图 11.9.6）/ 印刷 391–417（418）/ 27 页 / Ch.11 前半 §11.1–11.9 / 图 6 幅（11.9.1–11.9.6）/ 注 1–13 / 式号 (11.2.1)–(11.6.10) 共 41 式齐备），`audit_md` PASS、`EDGE-CHECK` OK（6 张 0 切字），27/27 页词覆盖（p457 仅取图，正文归 11-2）（未命中项全为页眉、页缝断词残片与数学串线性化噪声），待验收；第 11 章进度 2/4。第 19 批 11-2 已交付（`markdown/1102-chapter11.md`，PDF 457–474 / 印刷 418–435 / 18 页，p457 仅自 `11.10.` 标题起录、页顶图 11.9.6 已归 1101 / §11.10–11.12 / 图 6 幅（11.10.1、11.11.1、11.11.2、11.12.1–11.12.3，全为矢量绘制）/ 注 14–27 / 式号 (11.10.1)–(11.12.15d) 共 46 式），`audit_md` PASS、`EDGE-CHECK` OK（12 张 0 切字）、18 页词覆盖（未命中项全为页缝断词残片），待验收；第 20 批 11-3 已交付（`markdown/1103-chapter11.md`，PDF 475–485 / 印刷 436–446 / 11 页 / §11.12.2 续段＋§11.13 / 图 3 幅（11.13.1–11.13.3）/ 注 28 / 式号 (11.13.1)–(11.13.19)），`audit_md` PASS、`EDGE-CHECK` OK（15 张 0 切字），11/11 页词覆盖（未命中项全为页缝断词残片）；第 11 章进度 3/4。第 21 批 11-4 已交付（`markdown/1104-chapter11.md`，PDF 486–509 / 印刷 447–470 / 24 页 / §11.14＋`A. Log linear approximations`＋Exercises 11.1–11.20 / 图 6 幅（11.1–11.6，习题示意图）/ 注 29、30 / 式号 (11.A.1)–(11.A.3)），`audit_md` PASS、`EDGE-CHECK` OK（21 张 0 切字），24/24 页词覆盖（p447 的 42 处未命中全为页缝断词与页眉）；第 11 章收官（4/4，80 页）。第 22 批 12-1 已交付（`markdown/1201-chapter12.md`，PDF 510–541 / 印刷 471–502 / 32 页，其中 p541（印刷 502）为原书章末空白页 / Ch.12 全章 §12.1–12.A.4 / 无插图、无表 / 注 1–7 / 式号 (12.2.1)–(12.A.17) 共 104 式），`audit_md` PASS，31/31 有文页词覆盖（未命中项全为页缝断词残片与页眉）；第 12 章收官（1/1）。第 23 批 13-1 已交付（`markdown/1301-chapter13.md`，PDF 542–562 / 印刷 503–523 / 21 页 / Ch.13 前半 §13.1–13.9 / 无插图、无表 / 注 1–15 / 式号 (13.2.1)–(13.9.16) 共 58 式），`audit_md` PASS，21/21 页词覆盖（未命中项全为页缝断词与页眉）；Ch.13 进度 1/2。**

## 二、分章进度

| 章 | 标题 | PDF 页 | 印刷页 | 页数 | 批数 | 批号 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Overview | 42–64 | 3–25 | 23 | 1 | 1-1 ✅ |
| 2 | Time Series | 68–143 | 29–104 | 76 | 3 | 2-1 ✅、2-2 ✅、2-3 ✅ |
| 3 | Dynamic Programming | 144–153 | 105–114 | 10 | 1 | 3-1 ✅ |
| 4 | Practical Dynamic Programming | 154–167 | 115–128 | 14 | 1 | 4-1 ✅ |
| 5 | Linear Quadratic Dynamic Programming | 168–194 | 129–155 | 27 | 1 | 5-1 ✅ |
| 6 | Search and Unemployment | 196–261 | 157–222 | 66 | 3 | 6-1 ✅、6-2 ✅、6-3 ✅ |
| 7 | Recursive Competitive Equilibrium: I | 264–287 | 225–248 | 24 | 1 | 7-1 ✅ |
| 8 | Equilibrium with Complete Markets | 288–369 | 249–330 | 82 | 3 | 8-1 ✅、8-2 ✅、8-3 ✅ |
| 9 | Overlapping Generations | 370–417 | 331–378 | 48 | 2 | 9-1 ✅、9-2 ✅ |
| 10 | Ricardian Equivalence | 418–429 | 379–390 | 12 | 1 | 10-1 ✅ |
| 11 | Fiscal Policies in a Growth Model | 430–509 | 391–470 | 80 | 4 | 11-1 ✅、11-2 ✅、11-3 ✅、11-4 ✅（章收官） |
| 12 | Recursive Competitive Equilibrium: II | 510–541 | 471–502 | 32 | 1 | 12-1 ✅（章收官） |
| 13 | Asset Pricing Theory | 542–587 | 503–548 | 46 | 2 | 13-1 ✅、13-2 ✅ |
| 14 | Asset Pricing Empirics | 588–669 | 549–630 | 82 | 3 | 14-1、14-2、14-3 |
| 15 | Economic Growth | 670–699 | 631–660 | 30 | 2 | 15-1、15-2 |
| 16 | Optimal Taxation with Commitment | 700–797 | 661–758 | 98 | 4 | 16-1…16-4 |
| 17 | Self-Insurance | 798–823 | 759–784 | 26 | 1 | 17-1 |
| 18 | Incomplete Markets Models | 824–877 | 785–838 | 54 | 2 | 18-1、18-2 |
| 19 | Dynamic Stackelberg Problems | 878–895 | 839–856 | 18 | 1 | 19-1 |
| 20 | Two Ramsey Problems Revisited | 896–909 | 857–870 | 14 | 1 | 20-1 |
| 21 | Incentives and Insurance | 910–971 | 871–932 | 62 | 3 | 21-1、21-2、21-3 |
| 22 | Equilibrium without Commitment | 972–1025 | 933–986 | 54 | 2 | 22-1、22-2 |
| 23 | Optimal Unemployment Insurance | 1026–1049 | 987–1010 | 24 | 1 | 23-1 |
| 24 | Credible Government Policies: I | 1050–1097 | 1011–1058 | 48 | 2 | 24-1、24-2 |
| 25 | Credible Government Policies: II | 1098–1121 | 1059–1082 | 24 | 1 | 25-1 |
| 26 | Two Topics in International Trade | 1122–1161 | 1083–1122 | 40 | 2 | 26-1、26-2 |
| 27 | Fiscal-Monetary Theories of Inflation | 1162–1209 | 1123–1170 | 48 | 2 | 27-1、27-2 |
| 28 | Credit and Currency | 1210–1245 | 1171–1206 | 36 | 2 | 28-1、28-2 |
| 29 | Equilibrium Search, Matching, and Lotteries | 1246–1307 | 1207–1268 | 62 | 3 | 29-1、29-2、29-3 |
| 30 | Matching Models Mechanics | 1308–1353 | 1269–1314 | 46 | 2 | 30-1、30-2 |
| 31 | Foundations of Aggregate Labor Supply | 1354–1411 | 1315–1372 | 58 | 2 | 31-1、31-2 |
| App. A | Functional Analysis | 1412–1423 | 1373–1384 | 12 | 1 | A-1 |
| App. B | Linear Projections and Hidden Markov Models | 1424–1429 | 1385–1390 | 6 | 1 | B-1 |

## 三、成品规范

- 英文原文照录，不译、不删节、不改语序；连字符断行还原为原词，行末公式编号照排。
- 公式一律 LaTeX：行内 `$...$`（**不用 `\(...\)`**，平台不渲染），行间 `$$内容$$` **单物理行**成块、前后各空一行；编号用 `\tag{1.3.1}` 留在块内末尾。
- 小节标题层级：`##` 章、`###` 一级小节（`1.3.`）、`####` 二级小节（`1.3.1.`）。
- 脚注标记裸 `[n]`（不用上标），注块 `> **[Note n]**　…` 紧跟含标记的段落（含其展示式）之后，不汇总到章末。
- 图：图片行单独成段 → 空一行 → 斜体图注 `*Figure 1.3.1: …*`；图注照印（原书措辞不作修正）。
- 表格转 Markdown 表。
- 正文引号用弯引号 “ ”，不用 ASCII 直引号。

## 四、下一批

**已完成：1-1（PDF 42–64 / 印刷 3–25，全章 §1.1–§1.4，23 页，图 1.3.1）；2-1（PDF 68–95 / 印刷 29–56，§2.1–2.6，28 页，无插图，注 1–14）；2-2（PDF 96–122 / 印刷 57–83，§2.7–2.13＋附录 A 开头＋2.A.1，27 页，图 5 幅，注 15–38）；2-3（PDF 122–143 / 印刷 83–104，§2.A.2 尾＋章末 Exercises 2.1–2.30，22 页，无插图，注 39）。**
**3-1（PDF 144–153 / 印刷 105–114，Ch.3 Dynamic Programming 全章，10 页，无插图，注 1–9）。第 3 章已收官（1/1）。**
**4-1（PDF 154–167 / 印刷 115–128，Ch.4 Practical Dynamic Programming 全章，14 页，无插图，注 1–7）。第 4 章已收官（1/1）。**
**5-1（PDF 168–194 / 印刷 129–155，Ch.5 Linear Quadratic Dynamic Programming 全章，27 页，无插图，注 1–16）。第 5 章已收官（1/1）。**
**6-1（PDF 196–220 / 印刷 157–181，Ch.6 Search and Unemployment，§6.1–6.6，25 页，图 10 幅，注 1–13）。**
**6-2（PDF 221–240 / 印刷 182–201，§6.7–6.10＋附录 A 开头至 6.A.1，20 页，图 1 幅，注 14–19）。**
**6-3（PDF 241–261 / 印刷 202–222，§6.A.2 Example 5＋章末 Exercises 6.1–6.27，21 页，图 3 幅（6.A.1–6.A.3），注 20）。第 6 章已收官（3/3）。**

**7-1（PDF 264–287 / 印刷 225–248，Ch.7 Recursive Competitive Equilibrium: I 全章，24 页，无插图，注 1–13）。第 7 章已收官（1/1）。**

**8-1（PDF 288–312 / 印刷 249–273，Ch.8 Equilibrium with Complete Markets 前半，§8.1–8.8，25 页，图 2 幅（8.3.1、8.3.2），注 1–10）。第 8 章进度 1/3。**

**8-2（PDF 313–339 / 印刷 274–300，§8.9 Recursive competitive equilibrium 起至 §8.C.2，27 页，无插图，注 11–21）。第 8 章进度 2/3。**

**8-3（PDF 340–369 / 印刷 301–330，§8.C.3 Beneficial market incompleteness ＋ ## Exercises（Exercise 8.1–8.28），30 页，无插图，注 22–25）。第 8 章已收官（3/3）。**

**9-1（PDF 370–397 / 印刷 331–358，Ch.9 Overlapping Generations 前半，§9.1–9.7（9.7.1 Balasko-Shell criterion 只起头），28 页，图 6 幅（9.2.1–9.2.4、9.5.1、9.7.1），注 1–9）。第 9 章进度 1/2。**

**9-2（PDF 398–417 / 印刷 359–378，§9.8 Within-generation heterogeneity 起至 §9.10 Concluding remarks ＋ ## Exercises（Exercise 9.1–9.13），20 页，图 1 幅（9.8.1），注 10–11）。第 9 章已收官（2/2）。**

**10-1（PDF 418–429 / 印刷 379–390，Ch.10 Ricardian Equivalence 全章，§10.1–10.5，12 页，无插图，注 1–7；p429 为原书章末空白页，照印不录）**。第 10 章已收官（1/1）。

**11-2（PDF 457–474 / 印刷 418–435，§11.10 Linear approximation–§11.12 Elastic labor supply，18 页，图 6 幅（11.10.1、11.11.1、11.11.2、11.12.1–11.12.3），注 14–27，式号 (11.10.1)–(11.12.15d) 共 46 式）**。p457 页顶为上一批已取的图 11.9.6，本批自 `11.10.` 标题起读；第 11 章进度 2/4。

**11-1（PDF 430–456 / 印刷 391–417，Ch.11 Fiscal Policies in a Growth Model 前半，§11.1–11.9，27 页，图 6 幅（11.9.1–11.9.6；图 11.9.6 原印 p457 页顶，随 §11.9 归入本批），注 1–13，无表）**。第 11 章进度 1/4；11-2 自 §11.10（p457 标题起）读，不重复取图。

**11-3（PDF 475–485 / 印刷 436–446，§11.12.2 续段＋§11.13 A two-country model，11 页，图 3 幅（11.13.1–11.13.3），注 28，式号 (11.13.1)–(11.13.19)，无表）**（全书口径第 20/66 批）。

**11-4（PDF 486–509 / 印刷 447–470，§11.14 Concluding remarks＋§A Log linear approximations＋Exercises 11.1–11.20，24 页，图 6 幅（11.1–11.6，均为习题插图），注 29、30，式号 (11.A.1)–(11.A.3)，无表）**（全书口径第 21/66 批）。第 11 章收官（4/4）。

**12-1（PDF 510–541 / 印刷 471–502，Ch.12 Recursive Competitive Equilibrium: II 全章，§12.1–12.A.4，32 页（p541/印刷 502 为原书章末空白页，照印不录），无插图、无表，注 1–7，式号 (12.2.1)–(12.A.17) 共 104 式）**（全书口径第 22/66 批）。第 12 章收官（1/1）。

**13-1（PDF 542–562 / 印刷 503–523，Ch.13 Asset Pricing Theory 前半，§13.1–13.9，21 页，无插图、无表，注 1–15，式号 (13.2.1)–(13.9.16) 共 58 式）**（全书口径第 23/66 批）。

**13-2（PDF 563–587 / 印刷 524–548，Ch.13 Asset Pricing Theory 后半，§13.10 Government debt＋附录 A Harrison-Kreps＋附录 B Gaussian asset-pricing model＋Exercises 13.1–13.5，25 页，图 1 幅（13.10.1），表 1 张（13.A.1），注 16–26，式号 (13.10.1)–(13.10.20)、(13.A.1)–(13.A.4)、(13.B.1)–(13.B.11)）**（全书口径第 24/66 批）。**第 13 章收官（2/2）**。

**下一批：14-1（Ch.14 Asset Pricing Empirics，PDF 588 起；三段划分见 `appendix-batches.md`）**；等用户说「扫描下一批」再开工。

