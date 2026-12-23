# agent.md — Ljungqvist & Sargent《Recursive Macroeconomic Theory》第 4 版

## 先读什么

1. 本文件 §2 红线 → §3 原件测绘 → §6 每批流程 → §8 当前批指针。
2. 逐批页区间与包含小节看 `appendix-batches.md`；进度结论只看 `README.md` 两张表；疑误明细只在 `errata.md`。

## 1. 项目身份

- 书名：*Recursive Macroeconomic Theory*, Fourth Edition（Lars Ljungqvist & Thomas J. Sargent, MIT Press, 2018）
- 底本：`D:\Document\textbooks\宏观经济学\高级宏观经济学\(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf`
- 交付：`markdown/0000-preface.md`、`markdown/0N01-chapterNN.md`、`markdown/9000-references.md`、`images/chapterNN/`
- 本册为单卷本，不设子书级。

## 2. 红线（本书专用）

1. **底本是数字排版 PDF（dvips 生成），不是扫描件**：全书有完整文字层，不需要 OCR。文字层可用于取词、定位、核对标题，但**公式、斜体、上下标、希腊字母、花体符号一律以渲染页目视为准**；不允许直接把 `get_text()` 结果当正文落盘。
2. **批次边界落在完整一级小节（§x.y）的完结点**：不按页数整除，不在一级小节中间截断；相邻小节按约 28 页一档合并成一批。本书章附录（§x.A、§x.B、§x.C）随所在章合并，不单拆。
3. **原文照录**：英文不译、不删节、不改写；原书拼写与用词（如 `diﬀerent` 的连字、`et al.`、破折号）照印，疑误只记 `errata.md`。
4. **公式编号照原书**：`(1.3.1)` 这类式号写在行间公式内 `\tag{1.3.1}`；不改号、不重排、不省略。
5. **脚注就近落位**：`[^n]` 标在原文上标处，脚注正文放本节末尾；跨页脚注合并到所在节。
6. **表格必须转真表**：原书表格（税收参数表、校准表、数据表）转 Markdown 表，不用图片代替；跨页表合并。
7. **临时件只进 `<项目根>\_scan-tmp\萨金特RMT4\chNN\`**，仓库内只留 `markdown/`、`images/`、书级维护文档。
8. **不擅自提交**：只有用户说「提交和推送」才执行 git add/commit/push。

## 3. 原件测绘

| 项 | 实测 |
| --- | --- |
| PDF 页数 | 1477 |
| 页面尺寸 | 612×792 pt（正文 6×9 in 版式，单栏） |
| 文字层 | 有，全页可抽取（dvips/TeX 输出）；首页 85 字符、正文页约 2000–4000 字符 |
| 页码偏移 | 正文 `印刷页 = PDF 页 − 39`；前置罗马页另行计算（Preface 起 PDF 24 = xxiii） |
| 书签 | 47 条（Contents、Acknowledgments、Preface、7 篇、31 章、附录 A/B、References、3 个索引） |
| 结构 | 7 篇 31 章，一级小节约 298 个，二级小节约 580 个 |
| 图 | 仅 4 页含位图（PDF 1、213、1326、1347）；其余为 TeX 排版表格与公式，裁图工作量极低 |
| 空白页 | 约 28 页近空白，多为篇扉页背面、章末页（书末清单见 §7） |

## 4. 全书骨架

| 单元 | PDF 页 | 印刷页 | 处理 |
| --- | --- | --- | --- |
| Cover / Title / Copyright / Dedication / Contents | 1–21 | i–xxii | 不转录（用户待确认） |
| Acknowledgments | 22–23 | xxi–xxii | 不转录（默认，待确认） |
| Preface to the Fourth Edition | 24–39 | xxiii–xxxviii | **转录**（0-1、0-2） |
| Part I 扉页 | 40–41 | 1–2 | 不转录（仅篇名，待确认） |
| Chapter 1 Overview | 42–67 | 3–28 | **转录**（1-1） |
| Part II 扉页 | 66–67 | 27–28 | 不转录（待确认） |
| Chapter 2–6（Tools） | 68–261 | 29–222 | **转录**（2-1…6-3，10 批） |
| Chapter 7（RCE I） | 264–287 | 225–248 | **转录**（7-1，1 批，整章） |
| Chapter 8（Complete Markets） | 288–369 | 249–330 | **已转录**（8-1…8-3，3 批；全部 ✅） |
| Chapter 9（Overlapping Generations） | 370–417 | 331–378 | **已完成**（9-1 ✅、9-2 ✅） |
| Chapter 10（Ricardian Equivalence） | 418–429 | 379–390 | **已完成**（10-1 ✅） |
| Chapter 11（Fiscal Policies in a Growth Model） | 430–509 | 391–470 | **完成**（11-1 ✅、11-2 ✅、11-3 ✅、11-4 ✅，4 批，80 页全录） |
| Chapter 12（Recursive Competitive Equilibrium: II） | 510–541 | 471–502 | **完成**（12-1 ✅，1 批，31 内容页＋印刷 502 空白页） |
| Chapter 13（Asset Pricing Theory） | 542–587 | 503–548 | **完成**（13-1 ✅、13-2 ✅，2/2 批，46 页） |
| Part III 扉页 | 262–263 | 223–224 | 不转录（待确认） |
| Chapter 7–16 | 264–797 | 225–758 | **转录**（23 批） |
| Part IV 扉页 | 796–797 | 757–758 | 不转录（待确认） |
| Chapter 17–18 | 798–877 | 759–838 | **转录**（3 批） |
| Part V 扉页 | 876–877 | 837–838 | 不转录（待确认） |
| Chapter 19–26 | 878–1161 | 839–1122 | **转录**（13 批） |
| Part VI 扉页 | 1160–1161 | 1121–1122 | 不转录（待确认） |
| Chapter 27–31 | 1162–1411 | 1123–1372 | **转录**（11 批） |
| Part VII 扉页 | 1410–1411 | 1371–1372 | 不转录（待确认） |
| Appendix A / B | 1412–1429 | 1373–1390 | **转录**（A-1、B-1） |
| References | 1430–1463 | 1391–1424 | **转录**（R-1、R-2） |
| Subject / Author / Matlab Index | 1464–1477 | — | 不转录（原书索引） |

> 未编号单元（前置、篇扉页、索引）的「转录 / 不转录」须用户在开扫前逐项点头，上表为建议口径；改动只改本表与 `README.md`，不动批号。

## 5. 批次规划

**规则**：批 = 若干**完整**一级小节（§x.y），按约 28 页一档合并；章首到第一个一级小节归入首批；章附录随章合并不单拆；>24 页的「重页批」分两段读、仍按一批落盘。批不跨章。

**批号**：`章号-序号`（`1-1`、`16-4`）；前置 `0-1`、`0-2`；附录 `A-1`、`B-1`；参考文献 `R-1`、`R-2`。

**总量**：66 批（前置 2 + 正文 62 + 参考文献 2），平均约 22 页/批，最大 32 页。

**逐批表**：见 `appendix-batches.md`（含 PDF/印刷页区间、页数、包含小节）。此处只列章级汇总：

| 章 | 标题 | 批数 | 批号 |
| --- | --- | --- | --- |
| 1 | Overview | 1 | 1-1 |
| 2 | Time Series | 3 | 2-1…2-3 |
| 3 | Dynamic Programming | 1 | 3-1 |
| 4 | Practical Dynamic Programming | 1 | 4-1 |
| 5 | Linear Quadratic Dynamic Programming | 1 | 5-1 ✅ |
| 6 | Search and Unemployment | 3 | 6-1 ✅、6-2 ✅、6-3 ✅ |
| 7 | Recursive Competitive Equilibrium: I | 1 | 7-1 ✅ |
| 8 | Equilibrium with Complete Markets | 3 | 8-1 ✅、8-2 ✅、8-3 ✅ |
| 9 | Overlapping Generations | 2 | 9-1 ✅、9-2 ✅ |
| 10 | Ricardian Equivalence | 1 | 10-1 ✅ |
| 11 | Fiscal Policies in a Growth Model | 4 | 11-1 ✅、11-2 ✅、11-3 ✅、11-4 ✅ |
| 12 | Recursive Competitive Equilibrium: II | 1 | 12-1 ✅（章收官） |
| 13 | Asset Pricing Theory | 2 | 13-1 ✅、13-2 ✅ |
| 14 | Asset Pricing Empirics | 3 | 14-1…14-3 |
| 15 | Economic Growth | 2 | 15-1…15-2 |
| 16 | Optimal Taxation with Commitment | 4 | 16-1…16-4 |
| 17 | Self-Insurance | 1 | 17-1 |
| 18 | Incomplete Markets Models | 2 | 18-1…18-2 |
| 19 | Dynamic Stackelberg Problems | 1 | 19-1 |
| 20 | Two Ramsey Problems Revisited | 1 | 20-1 |
| 21 | Incentives and Insurance | 3 | 21-1…21-3 |
| 22 | Equilibrium without Commitment | 2 | 22-1…22-2 |
| 23 | Optimal Unemployment Insurance | 1 | 23-1 |
| 24 | Credible Government Policies: I | 2 | 24-1…24-2 |
| 25 | Credible Government Policies: II | 1 | 25-1 |
| 26 | Two Topics in International Trade | 2 | 26-1…26-2 |
| 27 | Fiscal-Monetary Theories of Inflation | 2 | 27-1…27-2 |
| 28 | Credit and Currency | 2 | 28-1…28-2 |
| 29 | Equilibrium Search, Matching, and Lotteries | 3 | 29-1…29-3 |
| 30 | Matching Models Mechanics | 2 | 30-1…30-2 |
| 31 | Foundations of Aggregate Labor Supply | 2 | 31-1…31-2 |
| A | Functional Analysis | 1 | A-1 |
| B | Linear Projections and Hidden Markov Models | 1 | B-1 |

**分阶段推进顺序**（按篇，不跨篇跳跃）：
1. 前置 + Part I（0-1…1-1，3 批，42 页）
2. Part II Tools（2-1…6-3，10 批，196 页）——全书数学工具底座，优先
3. Part III（7-1…16-4，23 批，534 页）——竞争均衡与主要应用
4. Part IV（17-1…18-2，3 批）→ Part V（19-1…26-2，13 批）→ Part VI（27-1…31-2，11 批）
5. Part VII 附录 + References（A-1、B-1、R-1、R-2，4 批）

## 6. 每批流程

1. **开批**：读 `appendix-batches.md` 对应行 → 在 `<项目根>\_scan-tmp\萨金特RMT4\chNN\pages` 渲该批页（300 dpi）→ `page_check.py --pages ... --start --end --offset 39 --quiet` 得一行 OK。
2. **节界核对**：用字号 12 pt 的标题行核对批内一级小节是否齐全；起页页顶若为上一节续文，说明止点错，回报并改本批区间（不改批号）。
3. **精读转录**：以渲染页为准逐段写 `_chN_MM.txt`；公式逐式 LaTeX 化，式号照原书；表格转真表；脚注就地。重页批按小节分成两三次坐读，片段存 `snap\`，最后合并落盘。
4. **逐字复核**：回原页核对换行断字、连字（ﬁ/ﬂ/ﬀ）、上下标、希腊字母；分「漏读 / 多读 / 照印」三类记录。
5. **落盘**：片段合并为 `markdown/0N01-chapterNN.md`，字节复制，不用格式化器重排。
6. **自查**：小节齐全、式号连续、表格无丢行、脚注有落点、`git status --short -- <书目录>` 无 `.py/.txt/.bak`。
7. **汇报**：本批双清单（已录/未录小节 + 本章小节状态表）→ 进度行 → 缺页行；更新 `README.md`、`appendix-batches.md` 状态、`agent.md` 指针。

## 7. 缺页台账

| 页号 | 现象 | 判定 | 处置 | 状态 |
| --- | --- | --- | --- | --- |
| — | 开工期全书体检未做（尚未开扫） | — | 开扫前跑 `page_check.py --pages bookcheck\all --start 1 --end 1477 --offset 39 --dup --quiet` | 待做 |
| 429 / 印刷 390 | 整页全白（`dark px 0`，墨量 0） | 原书章末空白页（p428 为 Concluding remarks 正文尾，p430 为 Ch.11 首页） | 照印不录，交付汇报中点明 | 已闭环 |
| 541 / 印刷 502 | 整页全白（`dark px 0`，墨量 0；chars=0、draw=0、img=0） | 原书章末空白页（p540 为 §12.A.4 正文尾，p542 为 Ch.13 首页） | 照印不录，交付汇报中点明 | 已闭环 |

近空白页实测清单（多为篇扉页背面与章末页，非缺页）：21、23、39、41、65、66、67、195、263、429、541、699、795、797、823、875、877、895、909、1025、1049、1121、1159、1161、1353、1411、1429、1477。

## 8. 当前批指针

- 当前批：**已完成 13-2**（PDF 563–587 / 印刷 524–548，Ch.13 后半 §13.10＋附录 A/B＋Exercises 13.1–13.5，25 页；图 1 幅、表 1 张，注 16–26），**Ch.13 收官 2/2**；**下一批 14-1**（Ch.14 Asset Pricing Empirics，PDF 588 起）
- 已完成：24/66（还剩 42 批）
- 执行方式：**待每章开工前确认**（手动逐批 / 子智能体并行 / 单线程接力），默认手动逐批；第 1、2 章均为手动逐批。

## 9. 风险清单

1. **公式密度极高**：RMT 以动态规划与递归均衡推导为主，一步多式；必须逐式核对，不能跳步概括。
2. **符号体系特殊**：花体 `ℬ`、`ℰ`、`≽`、`\mathbb{E}`、带上下标的期望算子易被文字层吞掉或错码，一律以像素为准。
3. **重页批 36 个**（≥24 页，最大 32 页：12-1）：单批要分两三次坐读，片段先落 `snap\`，不要一次硬啃完整批。
4. **章附录多**：第 2、6、8、12、13、14、21 章带 §x.A/B/C 附录，随章合并后容易漏掉尾巴；每批收尾核对是否已到下一章首页。
5. **文字层连字**：dvips 输出含 ﬁ/ﬂ/ﬀ 连字与软连字符，复制会带隐形字符，落盘前统一还原为 `fi/fl/ff`。
6. **索引页不转录**：Subject/Author/Matlab Index 共 14 页，不得混入 References。
7. **批止页普遍比计划少 1–3 页**（2026-12-23 第 1 章实测）：批次区间按「下一章首页 −1」算，会带上章末空白页或下一篇扉页（第 1 章实际止于 PDF 64，65/67 空白、66 为 Part II 扉页）。开批后必用 `page_check` 墨量行确认真实止页，只改 `appendix-batches.md` 的页区间，批号不变。
8. **front matter 的 `source_pdf` 用正斜杠写法**：本书 PDF 文件名含 `(Thomas_J.Sargent)`，双反斜杠写法里的 `\(` 会被 `audit_md` 的 `paren_math` 判为行内公式定界而 FAIL；改 `"D:/Document/…/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"` 即通过，且仍是规范允许的三种写法之一。

## 10. 变更记录

### 2026-12-23 · 第 24 批 13-2（PDF 563–587 / 印刷 524–548，Ch.13 后半）· 第 13 章收官

- 产出 `markdown/1302-chapter13.md`（52,775 字节 / 481 行；`$$` 134 标记即 67 块全单行、tag 35 个（(13.10.1)–(13.10.20)、(13.A.1)–(13.A.4)、(13.B.1)–(13.B.11)）、注 16–26；`audit_md.py` PASS，cover 未命中 54 处全为页缝断词残片与页眉；`EDGE-CHECK` OK）。
- 开篇为无标题续段「to the underlying asset. …」（接 13-1 末句 as compared），仿 9-2 先例不加章标题与小节标题。
- 结构：`### 13.10. Government debt`＋`#### 13.10.1.–13.10.2.`；`### A. Harrison-Kreps (1978) heterogeneous beliefs`＋`#### 13.A.1.–13.A.6.`；`### B. Gaussian asset-pricing model`；`### Exercises`＋`#### Exercise 13.1–13.5`，小问 `**a.**　`–`**e.**　`。§13.10.1 的 Ricardian 命题用 `**Ricardian Proposition:**　`＋正文。
- 图 1 幅：Figure 13.10.1（风险-free 利率曲面，p573/印刷 534）裁为 `images/chapter13/fig13-10-1-interest-rate.png`（904×694），已 1:1 目视轴标签/刻度齐全、图注未入图；表 1 张：Table 13.A.1（p578/印刷 539）。
- 符号按像素为准：附录 A 的异质信念价 $\bar p$、$\hat p_a$、$\hat p_b$、pessimistic 价 $\check p$；13.B 的 $\tilde y_t$、$d^d$→$b^d_t$、书中正体 $\mathrm{IR}$ 写作 $\mathbb{R}^2$。
- 跨页式合并：(13.10.8) 跨 p565–p566、(13.10.12) 五行、(13.10.15) 三行带右对齐协方差项、(13.10.19)(13.10.20) 带 cases，均压为单块 `aligned`。
- errata 新增 2 条：p544（印刷 544）Exercise 13.1c「an equilbrium pricing function」拼写误（应为 equilibrium）；p546（印刷 546）Exercise 13.3a「what you are assuming about what the representative investor-consumer takes as given, and what she assumes about what she takes as given」句尾疑重复（疑应为 …takes as given）。均照印录入。
- 未做 git 操作。
### 2026-12-23 · 第 23 批 13-1（PDF 542–562 / 印刷 503–523，Ch.13 前半）

- 产出 `markdown/1301-chapter13.md`（44,495 字节 / 436 行；`$$` 152 标记即 76 块全单行、tag 58 个（(13.2.1)–(13.9.16)）、注 1–15；`audit_md.py` PASS，cover 未命中 43 处全为页缝断词残片与页眉）。
- 结构：章首 `## Chapter 13 Asset Pricing Theory`；`###` 级 13.1–13.9；`####` 级 13.7.1–13.7.3、13.9.1–13.9.3。§13.5 的求解步骤用 `**1.**　`–`**3.**　`；§13.9.3 的欧拉式统一写法 $m_{t+1}$、`（13.9.11）` 照印。
- §13.4.6 的三段式（13.4.6a/6b/6c）分三块落盘，`$\vdots$` 单独成段（原书为竖排省略点）。
- 全批**无插图、无表、无二维码**（逐页 `draw=0 img=0`），故无裁图与 `EDGE-CHECK`。
- 本批止于 p562（印刷 523），13.9.3 末句「as compared」跨到 p563，由 13-2 接续；批界不跨章。
- 体例：`$\tilde\pi$`、`$\tilde E$`、`$\mathrm{cov}_t$`、`$\mathrm{prob}$` 正体；`*equivalent martingale measure*`、`*stochastic matrix*`、`*martingale*` 斜体；“twisted”“crop insurance”“actuarially fair” 用弯引号。
- errata 新增 2 条：p549（印刷 510）注 9 的求和下标印作 $\sum_{s_{t+1}\in S}$ 而求和项为 $\tilde\pi(s_t\mid s_{t-1})/\pi(s_t\mid s_{t-1})$（下标应为 $s_t$）；p554（印刷 515）注 13「the eigenvalue of maximum modulus P has modulus unity」疑脱 of（应为 maximum modulus of $P$）。
- 未做 git 操作。
### 2026-12-23 · 第 22 批 12-1（PDF 510–541 / 印刷 471–502，Ch.12 全章）· 第 12 章收官

- 产出 `markdown/1201-chapter12.md`（58,051 字节 / 614 行；`$$` 118 块全单行、tag 104 个（(12.2.1)–(12.A.17)）、注 1–7；`audit_md.py` PASS，cover 未命中 47 处全为页缝断词残片与页眉）。
- 结构：章首 `## Chapter 12 Recursive Competitive Equilibrium: II`；`###` 级 12.1–12.10＋`### A. The permanent income model revisited`；`####` 级 12.4.1–12.4.5、12.5.1–12.5.5、12.6.1–12.6.2、12.8.1–12.8.5、12.9.1–12.9.2、12.A.1–12.A.4；`#####` 级 12.A.2.1、12.A.2.2。定义块用 `**Definition:**`＋`**a.**　` 五项，定义内 (12.8.11) 式的展示式独立成块。
- 全批**无插图、无表、无二维码**（文字层 draw=0、img=0 逐页核实），故本批无裁图与 `EDGE-CHECK`。
- p541（印刷 502）为原书章末空白页（chars=0、draw=0、img=0，p542 已是 Ch.13），`page_check` 报 BLANK 后目视确认，照印不录，已登记 §7 台账并闭环。
- 体例细节：章内无 Exercises（§12.A.4 即章末）；§12.4.5 的财富式跨印张 p480–p481，合并为一块 `aligned`、tag 挂 (12.4.16) 于末行；§12.9.2 的 (12.9.7a)(12.9.7b) 后接注 7。
- errata 新增 6 条：p474「This follows immediately from fact that」；p474 (12.5.3b) 右端概率印作 $\pi_t(s^{t+1}|s^t)$（与 (12.3.1c) 的 $\pi_{t+1}$ 不一）；p528/p532 多处 $F_k(s^t)$、$F_K(X')$ 未写自变量或大小写不一；p534 定义项 b 的 $\sigma^n(a,x)$ 用小写 $x$；p501「representation (12.A.4) (12.A.5)」两处引用间无连接符。均照印录入。
- 未做 git 操作。
### 2026-12-23 · 第 21 批 11-4（PDF 486–509 / 印刷 447–470，§11.14＋§A＋Exercises）· 第 11 章收官

- 产出 `markdown/1104-chapter11.md`（46,539 字节 / 528 行；`$$` 56 块全单行、tag 3 个（11.A.1–11.A.3）、注 29/30；`audit_md.py` PASS，cover 未命中 42 处全为页缝断词与页眉）。
- 结构：11.14 Concluding remarks（p486–p487 上）／`A. Log linear approximations`（末位字母附录，(11.A.1)–(11.A.3)）／Exercises 11.1–11.20（p488 末–p509），习题一律 `#### Exercise 11.N 题名`、小问 `**a.**　`。
- 插图 6 幅（全部为习题示意图，编号 11.1–11.6，均矢量绘制）：11.1（p502）、11.2（p503）、11.3（p505 页顶，置于 11.14 的 d 与 e 之间）、11.4（p506 页顶，置于 11.16 前）、11.5（p507 页顶，置于 11.17 前）、11.6（p508 页顶，置于 11.17 内、11.18 前）。文件名 `fig11-{1..6}-*.png`，与 11.9.x／11.13.x 不冲突。`EDGE-CHECK: OK (21 张，切字 0)`。
- 原书用下划线的强调词（*lend*／*sells*／*zero*／*shapes*）以斜体呈现，正文用词未改。习题中的 `Part I`／`Part II` 印刷为粗体小标题，按 `Part I` 独立成段。
- errata 新增 6 条：p447 “more highly that the United States”（than）；p448 “it's log”；p449 “endowed wtih”；p459 “it's budget”；p462 11.10 的 $\bar R_{t+1}$ 式漏 `)`（`(f'(k_{t+1}-\delta)`）；p470 11.19 d “you would could a shooting algorithm”。
- 未做 git 操作。

### 2026-12-23 · 第 20 批 11-3（PDF 475–485 / 印刷 436–446，§11.13）

- 产出 `markdown/1103-chapter11.md`（22,074 字节 / 154 行；`$$` 40、tag 19、注 28；`audit_md.py` PASS，cover 未命中 14 处全为页缝断词与页眉）；插图 3 幅（11.13.1–11.13.3，`EDGE-CHECK` 15 张 0 切字）。
- 批界：p475 页顶无标题，直接续 §11.12.2 末段（"These equations teach us that…"），故成稿不重复 `## Chapter 11`，首段即续段；`11.13.` 为 `###`，其下 11.13.1–11.13.5 为 `####`，11.13.5.1–11.13.5.3 为 `#####`。
- 结构：§11.13 A two-country model（(11.13.1)–(11.13.11)）／11.13.1 Initial conditions／11.13.2 Equilibrium steady state values（(11.13.12)–(11.13.15)）／11.13.3 Initial equilibrium values（(11.13.16)–(11.13.19)）／11.13.4 Shooting algorithm／11.13.5 Transition exercises（11.13.5.1 Opening International Flows、11.13.5.2 Foreseen Increase in g、11.13.5.3 Foreseen increase in τk）。
- errata 新增 3 条：p436 正文 "periods before $t = 0$" 应为 $t = 10$；p442 §11.13.5.1 "Figure 11.13.2 presents the transitional dynamics" 应为图 11.13.1；p440 §11.13.4 列式 (11.13.18) 重复出现（成稿照印）。
- 未做 git 操作。

- 2026-12-23：完成第 19 批 **11-2**（PDF 457–474 / 印刷 418–435 / 18 页，第 11 章 2/4）。批界：p457 页顶为图 11.9.6（已归 11-1），本批自 `11.10. Linear approximation` 标题起读，YAML 仍记 `pdf_pages: 457-474`。结构：11.10（p457）Linear approximation（步骤 1.–3. ＋(11.10.1)–(11.10.5)，注 14–18）；11.10.1（p460）Relationship between the λi's（λ1=1/(βλ2)，注 23、24）；11.10.2（p461）Conditions for existence and uniqueness；11.10.3（p461）Once-and-for-all jumps（(11.10.9)–(11.10.11) 与分段 kt+1 式）；11.10.4（p462）Simplification of formulas（(11.10.12a)(11.10.12b)、(11.10.13a–c)）；11.10.5（p463）A one-time pulse（(11.10.15)）；11.10.6（p463–464）Convergence rates and anticipation rates（(11.10.16)，a1=.975 等五参数，图 11.10.1）；11.10.7（p465）Euler equation errors（注 26、27）；11.11（p465）Growth（(11.11.1)–(11.11.4)）；p466 (11.11.5)–(11.11.9)；p467 图 11.11.1＋foreseen µ jump；p468 图 11.11.2＋unforeseen µ jump；11.12（p469）Elastic labor supply（(11.12.1)–(11.12.4)）；11.12.1（p470）Steady-state calculations（(11.12.5)–(11.12.9)，ˇτc/ˇτk 楔子）；11.12.2（p471–474）Some experiments（(11.12.10)–(11.12.14)、图 11.12.1–11.12.3、(11.12.15a–d)）。图 6 幅全为矢量绘制（`draw>0 / img 0`），逐幅目视标题与轴标签完整、`EDGE-CHECK` 12 张 0 切字；注 14–27；式号 46 个。errata 新增 3 条（照印未改）：p428 小标题 `at t = 1` 与正文 `at t = 0` 不合、p470 (11.12.5) 括号失衡、p465 注 27 `oﬀtheir` 缺空格。
- 2026-12-23：完成第 18 批 **11-1**（PDF 430–456 / 印刷 391–417 / 27 页，第 11 章 1/4）。结构：p430 章首页（`Chapter 11` / `Fiscal Policies in a Growth Model`，两段导言，下半空白）＋11.1 Introduction（注 1 在页底）；11.2（p431）Economy／11.2.1 Preferences, technology, information（(11.2.1)、(11.2.2a)(11.2.2b)，注 2–4）；11.2.2（p432）Components of a competitive equilibrium（(11.2.3)、(11.2.4)、(11.2.5)）；11.3（p433）The term structure of interest rates（$q_t$ 连乘展开、(11.3.1)–(11.3.3)）；11.4（p434）Digression: sequential version of government budget constraint；p435 (11.4.1)、$g_0-T_0$ 式、$B_0q_0/q_1$ 式、(11.4.2)、(11.4.3)，注 5；p436 (11.4.4)、$B_t$ 三种展开、$\lim q_TB_{T+1}=0$；11.4.1（p437）Irrelevance of maturity structure of government debt（(11.4.5)、(11.4.6)、期限结构两例＋$\xi_s^t$ cases 式、consols 式，注 6 长注）；11.5（p438）Competitive equilibria with distorting taxes＋Definition＋11.5.1（(11.5.1) 三行式，注 7）；11.5.2（p440）User cost of capital formula（(11.5.4)＋$\eta_{t+1}=\delta+r/(1-\tau_k)$ 式）；11.5.3（p441）Household first-order conditions（(11.5.5a)(11.5.5b)）、11.5.4 A theory of the term structure（(11.5.6a)(11.5.6b)，注 8）；11.5.5（p442）Firm（利润现值两式、(11.5.7)）＋11.6 Computing equilibria；11.6.1（p443）Inelastic labor supply（(11.6.1)–(11.6.3)）；11.6.2（p444）The equilibrium steady state（(11.6.4)–(11.6.6)、稳态式、(11.6.7)）；11.6.3（p445）Shooting algorithm 步骤 1–9（注 9 含 dynare 与网址、注 10）；11.6.4（p446）Other equilibrium quantities（(11.6.8a)–(11.6.8h)、$\bar R^{-1}$ 式、(11.6.9)）；11.6.5（p447）Steady-state $\bar R$（(11.6.10)）、11.6.6 Lump-sum taxes available、11.6.7 No lump-sum taxes available（注 11）；11.7（p448）A digression on back-solving（Step 1–3，注 12、13）；11.8（p449）Effects of taxes on equilibrium allocations and prices（四条 1.–4.）；11.9（p450–456）Transition experiments with inelastic labor supply（参数 α=.33、δ=.2、β=.95、g=.2、γ=2）。`PAGE-CHECK: OK (27 页, 缺 0, 白 0)`；全批 `draw 0 / img 0`，**无位图插图**，5 幅图全为矢量路径绘制、只能从 300dpi 页面裁。插图 6 幅（按墨迹行块定位整图区域、1:1 不增强不加白边）：Figure 11.9.1／11.9.4（p451 上、下两图）、11.9.2（p452）、11.9.3（p453）、11.9.5（p454）、11.9.6（p457 页顶），落盘 `images/chapter11/fig11-9-{1,2,3,4,5,6}-*.png`（1095×738、906×738、906×737、906×727、906×720、1300×745）；`EDGE-CHECK: OK（6 张，切字 0）`，逐张 1:1 目视确认面板标题 k/c/$\bar R$/η/政策变量、坐标刻度与虚/点划/实三种线型完整。成品 `markdown/1101-chapter11.md`（52,961 字节 / 442 行，`$$` 114 即成对 57 块，`\tag` 41 个＝(11.2.1)–(11.2.5)、(11.3.1)–(11.3.3)、(11.4.1)–(11.4.6)、(11.5.1)–(11.5.7)、(11.6.1)–(11.6.10)、(11.6.8a–h)，注 1–13 双向匹配），`audit_md` PASS（图引用 6 张全解析、paren_math 0、无裸网址）；双向词频对差复核：PDF 7746 / MD 6446 词的差额全部由页眉（`Fiscal Policies in a Growth Model`×13、`Transition experiments…`×4、`Digression: sequential version…`×3、`Computing equilibria`×3 等）、连字断行残片（`crease`/`consump`/`ference`/`isp` 类）与数学串线性化 token（`qt`/`kt`/`ct`/`limt`…）构成，无缺句。体例：`Definition:` 顶格；注块含展示式者并入同一 blockquote；`*Step 1:*　` 用于回解法三步；`**1. Lump-sum taxes and Ricardian equivalence.**　` 体例用于 11.8 四条；注 9 的裸网址改为有界链接 `[http://www.dynare.org](http://www.dynare.org)`。跨页/图序处理：p452 末句 `This leads to a gradual` 与 p453 页顶 `build-up of capital…` 合成一段（图 11.9.3 排在段后）；p453 末 `This shows up in the equilibrium` 与 p454 页顶 `outcomes in figure 11.9.2…` 合成一段（图 11.9.5 排在段后）；图 11.9.1／11.9.4 按原页顺序排在 p450 两段之后。**批界说明**：§11.9 的 Figure 11.9.6 排在第 418 印刷页（PDF 457）页顶，正文讨论在 p456；按「内容随小节」先例（同 8-2 把 §8.8.6 收尾段并入 0801），本批补渲 p457 裁出该图并入 `1101-chapter11.md` 末尾，YAML `pdf_pages` 记 `430-457`；11-2 自 p457 的 `11.10.` 标题起读，不再重复取图。新增 errata 3 条（均照印未改）：p437/398 注 6 `than we does this chapter`（疑为 `than does this chapter`）、p447/408 `would have have a deficit`（衍字 `have`）、p449/410 `payments of a *distorting* by altering a decision`（疑脱 `tax`）。拼版 `view/ch11-1101-pages-1…7.jpg`（990×5240×6＋990×3925，per=4）已出；未做任何 git 操作。
- 2026-12-23：完成第 17 批 **10-1**（PDF 418–429 / 印刷 379–390 / 12 页，第 10 章 1/1 收官）。结构：p418 章首页（`Chapter 10` / `Ricardian Equivalence`，仅两段导言，下半空白），y441 起 10.1 Borrowing limits and Ricardian equivalence（注 1 在页底）；10.2（p419）Infinitely lived agent economy（(10.2.1)–(10.2.5)，注 2、3）；10.2.1（p420）Optimal consumption/savings decision when $b_{t+1}\geq0$（(10.2.6a)(10.2.6b)、Example 1、Example 2，注 4、5）；10.2.2（p421）Optimal consumption/savings decision when $b_{t+1}\geq\tilde b_{t+1}$（Example 3 在 p421 页顶、Example 4、(10.2.7)、Example 5）；10.3（p422）Government finance（(10.3.1)(10.3.2)＋横截性条件）；10.3.1（p422）Effect on household（(10.3.3)–(10.3.5)）；p423 Definition＋Proposition 1（(10.3.6)(10.3.7)）；p424 Proof 收尾＋(10.3.8)＋注 6（含 $b_k$、$\bar b_k-\hat b_k$、$R^{1-k}$ 三式）；p425 Proposition 2（含 $\hat b_t\geq0$ 式）＋「We leave the proof of this proposition to the reader.」；10.4（p426）Linked generations interpretation（Bellman (10.4.1)、(10.4.2)）；10.5（p427–p428）Concluding remarks（注 7 Seater 1993 在 p427 页底）；p429 整页全白＝原书章末空白页（照印不录，已入 §7 台账）。全章 `draw 0 / img 0`，**无插图、无表**，故 `images/chapter10/` 未建。式号 (10.2.1)–(10.2.7)、(10.3.1)–(10.3.8)、(10.4.1)(10.4.2) 共 18 个齐备，注 1–7 齐备。成品 `markdown/1001-chapter10.md`（21,544 字节 / 210 行，`$$` 60 即 30 块），`audit_md` PASS（fig 0、`$$` 成对、tag 18、note 标记＝定义 1–7、无裸网址/无 `\(`），逐页词覆盖 11/12 有文页（未命中项全为页缝断词残片）。另记两处原书排印：p418「Chapters 11 **amd** 13」、p423「…affect $\tilde b_t$」句末缺句点，均照印未改（后者入 errata）。
- 2026-12-23：完成第 16 批 **9-2**（PDF 398–417 / 印刷 359–378 / 20 页，第 9 章 2/2 收官）。结构：p398 页顶为 9.7.1 收尾（Balasko-Shell 判据 (9.7.18) 与 low-interest-rate 讨论），y441 起 9.8 Within-generation heterogeneity；9.8.1（p399）Nonmonetary equilibrium；9.8.2（p399）Monetary equilibrium；9.8.3（p401）Nonstationary equilibria；9.8.4（p401）The real bills doctrine（含 IRRELEVANCE OF OPEN MARKET OPERATIONS 命题与证明 (9.8.2)–(9.8.6)）；9.9（p403）Gift-giving equilibrium（(9.9.1)、(9.9.2a) 在 p403，(9.9.2b) 在 p404）；9.10（p405）Concluding remarks；p405 起 `## Exercises`（Exercise 9.1–9.13，至 p417 章末）。`PAGE-CHECK: OK (20 页, 缺 0, 白 0)`。插图 1 幅：Figure 9.8.1（p400，aggregate savings function 与 R=1 横线交点定平稳价格水平），矢量 draw、`img 0`；按窗口 x180–422 / y248–478 pt 300dpi 重裁、按 ImageChops 去白边（margin 12px）落盘 `images/chapter9/fig9-8-1-aggregate-savings-stationary-price.png`（914×876）；`EDGE-CHECK: OK（7 张，切字 0）`，1:1 目视确认纵轴标 R＋箭头、`1`、`R_1`、`0`、`H/p`、横轴名 `s` 与曲线标 `ΣN_j f(R_t,j)` 全在、末次裁改补回被切掉的 `s`。20 个逐页片段（k398…k417）拼成 `markdown/0902-chapter09.md`（42,025 字节 / 392 行，`$$` 64 即成对 32 块，`\tag` 10 个＝9.7.18、9.8.1–9.8.6、9.9.1、9.9.2a/b），`audit_md` PASS（图引用 1 张全解析、注 10–11 双向匹配、paren_math 0）；20/20 页词覆盖（未命中项全为页缝断词残片，如 `nances`/`librium`/`ationary`；`Seignorage` 为文字层拼写，像素核对实为 `Seigniorage`，正文照像素）。词频双向对差复核抓出并修掉一处漏读：p398「show that an allocation **is Pareto optimal** if and only if」曾漏 `is Pareto optimal`。拼版 `view/ch9-0902-pages-1…5.jpg`（5 张，990×5240，per=4）与整章 `view/ch9-all-pages-1…12.jpg`（12 张，PDF 370–417 共 48 页）已出。书级文档回填：README（Part III 6/23、全书 16/66 剩 50、Ch.9 9-2 ✅、审核行加 9-2、第四节 9-2 段＋下一批改 10-1）、agent.md（§5 两处表、§8 指针、本行）、appendix-batches（9-2 行标完成）、errata（新增 1 条）。
- 2026-12-23：完成第 15 批 **9-1**（PDF 370–397 / 印刷 331–358 / 28 页，第 9 章 1/2）。结构：p370 章首页（`Chapter 9` / `Overlapping Generations`，仅 3 段导言、下半空白）；9.1（p371）Endowments and preferences；9.2（p371）Time 0 trading；9.2.1（p372）Example equilibria；9.2.2（p373）Relation to welfare theorems；9.2.3（p374）Nonstationary equilibria；9.2.4（p376）Computing equilibria（Example 1–5）；9.3（p381）Sequential trading；9.4（p381）Money；9.4.1（p382）；9.4.2（p383）Equivalence of equilibria；9.5（p384）Deficit finance；9.5.1（p386）Steady states and the Laffer curve；9.6（p387）Equivalent setups；9.6.1（p387）The economy；9.6.2（p389）Growth；9.7（p390）Optimality and the existence of monetary equilibria；9.7.1（p397）Balasko-Shell criterion（本节只起头，**续到 9-2**）。`PAGE-CHECK: OK (28 页, 缺 0, 白 0)`。插图 6 幅，全为矢量 draw、`img 0`：Figure 9.2.1（p375，offer curve 与 feasibility line）、9.2.2（p377，非平稳均衡路径）、9.2.3（p378，fixed-dividend asset 的唯一均衡）、9.2.4（p380，debt-/money-financed 赤字两均衡）、9.5.1（p386，通胀税 Laffer 曲线）、9.7.1（p397，feasibility line 与 budget line）；按文本块定位 + 300dpi 重裁、去白边落盘 `images/chapter9/`，图注与图片各空一行。28 个逐页片段（k370…k397）拼成 `markdown/0901-chapter09.md`（52,433 字节 / 538 行，`$$` 166 即成对，`\tag` 55 个＝9.1.1a/b、9.2.1–9.2.9、9.4.1–9.4.8、9.5.1–9.5.5b、9.6.1a–9.6.5、9.7.1–9.7.17，注 1–9 双向匹配）。体例：`PROPOSITION:`／`DEFINITION:`／`PROOF:` 顶格，证明末用 `\blacksquare`；Example 1–5 用 `*Example N:*　` 全角空格起；`**1.**　`／`**2.**　` 列两均衡；多行式单物理行 `aligned` 带 tag（9.2.4、9.7.12）。跨页处理：① p376→p377 的 Example 2 句被 Figure 9.2.2 打断（前段末尾的 `The` 与次页 `reason is that…` 本是一句），改为前段止于句号、次段起 `The reason is that…`，避免 `join_seams` 把续文粘进图注；② p378 图 9.2.3 横跨 a/b 两段读件，按整图区域一次裁出。`audit_md` PASS；逐页词覆盖 28/28（未命中项全为页缝断词残片 `erence`/`librium`/`nanced`/`ciency` 与图内标签 `Seigneuriage`/`spendings`）。原书疑误 2 条记入 `errata.md`：p380 两处引 `Figure 9.2.2`（讨论 example 5 的 α 序列与稳定性，应为 `Figure 9.2.4`）、p396 印 `the stationary rate or return`（`of` 误作 `or`）。

- 2026-12-23：完成第 14 批 **8-3**（PDF 340–369 / 印刷 301–330 / 30 页，第 8 章 3/3 收官）。结构：p340 页顶三段是 §8.C.2 结尾（整段起头，无跨页切句）；`8.C.3. Beneficial market incompleteness`（p340–343 上半）；`Exercises`（p343–369），Exercise 8.1–8.28 一路到底，p369 下半空白、章末无 References。全批 `draw 0 img 0`，**无插图、无裁图、无 `check_figure_edges` 可跑**。p343 起习题版式：`*Exercise 8.N*　**标题**`（无短题的 8.7 只留 `*Exercise 8.7*`；8.5/8.6 的粗体题名本身是长句，整句入标题），小问 `**a.**　` 全角空格起，`**Part I**`／`**Part II**` 顶格粗体，(1) 类无编号式照排 `\tag{1}`。`PAGE-CHECK: OK (30 页, 缺 0, 白 0)`；30 个逐页片段（k340…k369）拼成 `markdown/0803-chapter08.md`（58,973 字节 / 709 行，`$$` 172 即成对，`\tag` 7 个＝8.C.15、8.C.16、8.C.17＋习题内的 (1)×4，注 22–25 双向匹配）。`audit_md` PASS；逐页词覆盖 30/30（未命中项全为页缝断词残片 `sumers`/`cation`/`erentiable`/`petitive`/`nitions`/`nitely` 一类）。工艺修正两处（已写进 `misc\assemble_0803.py`）：① 注块在片段末尾会把跨页续段顶掉——注 22 原排在本页最后一段之后、注 23 原排在继段之后，改为紧跟含 `[22]`／`[23]` 标记的段落；② 新增 `join_dollar()` 后处理，把以 `$` 起头的续段（如 p349→p350 的 `$s_t=0$ and when $s_t=1$…`）并回前段，`join_seams()` 只认小写起头故抓不到。原书疑误 4 条记入 `errata.md`：p341 注 22 印 `an consumer`（应为 `a consumer`）、p344 Exercise 8.2 引 `exercise 8.25`（应为 `8.1`）、p350 印 `The p value of its expenditures`（`present` 被截成 `p`）、p363 贝尔曼式求和下标印 `\sum_{i=s}^{S}`（应为 `\sum_{s=1}^{S}`）；另 p355 印 `booms $y_t(1)=\bar{y}^0$`（应为 `\bar{y}^1`）一并记入。
- 2026-12-23：完成第 13 批 **8-2**（PDF 313–339 / 印刷 274–300 / 27 页，第 8 章 2/3）。**批界修订**：§8.8.6 的收尾三段（p313 页顶至 `8.9.` 标题之前）原属 8-1 却落在 8-1 区间外，已写 `snap\k313a.md` 并入 `0801-chapter08.md` 末尾（YAML `pdf_pages` 改 `288-313`，0801 现 53,177 字节 / 468 行，`audit_md` 仍 PASS），故 8-2 自 p313 的 `8.9.` 标题起读。结构：8.9（p313）＋8.9.1（p314）＋8.9.2（p315）＋8.9.3（p316）＋8.9.4（p318）＋8.10/8.10.1（p319–321）＋8.11/8.11.1（p322–323）＋8.12（p324–326）＋8.13（p326–327，正文止于 p327 首段、其后空白）＋Appendices（p328）＋A（p328–329）＋B（p329–334，含 8.B.1–8.B.5）＋C（p334–339，8.C.1、8.C.2；8.C.3 起于 p340，属下批）。`PAGE-CHECK: OK (27 页, 缺 0, 白 0)`，p313–339 全批 `draw 0 img 0`，**本批无插图、无裁图**。25 个逐页片段（k327 无内容不建）拼成 `markdown/0802-chapter08.md`（54,908 字节 / 490 行，`$$` 154 即成对、`\tag` 54 个＝8.9.1–8.9.13＋8.10.1–8.10.6b＋8.11.1–8.11.3＋8.12.1–8.12.4＋8.A.1＋8.B.1–8.B.4＋8.C.1–8.C.14＋注 21 的 `(\star)`，注 11–21 双向匹配）。体例：附录 A/B/C 用 `###`、8.B.1–8.B.5 与 8.C.1/C.2 用 `####`（与正文二级小节同级）；`PROPOSITION 4:`／`DEFINITION:` 顶格；算法 1–5 用 `**1.**　` 体例；多行式一律单物理行 `\begin{aligned}…\end{aligned} \tag{}`（8.10.4b、8.10.5、8.C.6、8.C.11、8.C.13）。跨页处理：① p313 页顶三段与 8-2 无关，已入 0801；② p314→p315 的 π_t(s^t|s^τ) 段、p315→p316 的 wealth-levels 段、p319→p320 的 "Together with first-order condition (8.9.12)…" 句、p335→p336 的 "entire aggregate endowment…" 段，均整段缝在前页片段；③ 注 21 跨 p336–p337（含 Bellman 猜测式、`(\star)` 展示式与后半段验证），合为一条注块排在 (8.C.5a) 之后。`audit_md` PASS；逐页词覆盖 27/27 页（p313 的 17 处未命中全是已并入 0801 的 §8.8.6 收尾段词如 `adhere`/`commitment`/`jeopardize`，其余未命中为页缝断词残片 `cision`/`alloca`/`striction`/`ferent`/`Chattopad` 一类）。原书疑误 3 条（p318 第二类消费者交易量印作 `a_2^1` 应为 `a_2^2`、p318 价格系统 `Q_1(s_2 = 0|s_1 = 0) = .5\beta` 疑应为 `|s_1 = 1`、p324 式 `v = \sum_{s=1}^{S}[u_1(c_s) + \beta w_s]\Pi_i` 末下标印作 `i` 应为 `s`）记入 `errata.md`；另 p321 印 `z_{t,1}(s_t)` 与同段 `z_{t,1}(s^{t+1})` 不同，一并记入。
- 2026-12-23：完成第 12 批 **8-1**（PDF 288–312 / 印刷 249–273 / 25 页，第 8 章 1/3）。节界探测：8.1（p288）与章标题同页、8.2（p288 下半）、8.3＋8.3.1（p290–291）、8.4＋8.4.1（p292–293）、8.5＋8.5.1–8.5.4（p294–297）、8.6＋8.6.1–8.6.5（p298–301）、8.7＋8.7.1–8.7.5（p302–304）、8.8＋8.8.1–8.8.6（p305–312）；**8.9 起于 p313**，故 8-1 恰止于 8.8 末，8-2 从 §8.9 起。`page_check` 一次 `PAGE-CHECK: OK (25 页, 缺 0, 白 0)`；25 个逐页片段拼成 `markdown/0801-chapter08.md`（51.8KB / 458 行，`$$` 114、`\tag` 40 个＝8.2.1–8.2.2／8.4.1–8.4.5／8.5.1–8.5.7／8.6.1–8.6.4＋8.6.5a/b／8.7.1–8.7.9／8.8.1–8.8.4＋8.8.5a/b／8.8.6–8.8.10，注 1–10 双向匹配）。图仅两处：p290 Figure 8.3.1（两态 Markov 链的 Arrow-Debreu 商品空间树）、p291 Figure 8.3.2（Arrow securities 商品空间），按墨迹带定窗裁出 1:1（980×965、985×370），`EDGE-CHECK: OK (2 张，切字 0)`。页缝与体例两处处理：① p290 长段被图 8.3.2 打断（"In that economy, at time 0," → 图 → "consumers trade claims…"），整段在 `k290.md` 内缝合、图与图注移入 `k291.md` 开头，避免 `join_seams` 把续文粘到图注；② 注 9 原在 p306 页脚、段落续到 p307，移入 `k307.md` 式 (8.8.1) 之后。注 3（带展示式）与注 7（带 `\bar{c}^i` 式）的公式与续句统一并入引用块（`> $$…$$`、`> 续句`），避免长注被读成正文。`audit_md` PASS，25/25 页词覆盖 1.000（未命中项全为页缝断词残片 `ndings`/`erentiable`/`grange`/`ordable`/`rowing` 等）。踩坑：`audit` 打印中文/数学字符时若接了 `| Select-Object -First N` 截断 stdout，会在 `[cover]` 处抛 `OSError: [Errno 22]`，且默认控制台编码也会，需 `$env:PYTHONIOENCODING='utf-8'` 且不截断。原书疑误 1 条（p312 式 `= y_t^i(s_0) + 0.` 右端下标印作 `t`，应为 `0`）记入 `errata.md`。
- 2026-12-23：完成第 11 批 **7-1**（PDF 264–287 / 印刷 225–248 / 24 页），**第 7 章整章一批收官（1/1）**。结构探测确认 Ch.7 Recursive Competitive Equilibrium: I 无 Figure/Table、无可提取矢量图密集页，全章按一批（重页批：分两段读×24 页、合并一次落盘）。`page_check` 一次 `PAGE-CHECK: OK (24 页, 缺 0, 白 0)`；24 个逐页片段拼成 `markdown/0701-chapter07.md`（47.3KB / 592 行，`$$` 172、`\tag` 60 个＝7.2.1–7.2.16／7.3.1–7.3.6／7.4.1–7.4.6／7.5.1–7.5.11／7.6.1–7.6.7／7.7.1–7.7.7＋习题 (1)–(5)，注 1–13 双向匹配）。首轮 `audit_md` FAIL 两处，均为写入侧事故而非读错：① p267 式 (7.2.5) 的 `\right` 在 Python 三引号里被当成 `\r` 回车，公式断成两行并吞掉 `r`，修复后重排为单行 `$$…\tag{7.2.5}$$`；② 注 12 网址在反引号内仍被判裸网址，改为有界链接 `[www.tomsargent.com/source_code/mitbook.zip](http://www.tomsargent.com/source_code/mitbook.zip)`。复跑 `audit_md` PASS。逐页词覆盖 24/24 页 = 1.000（未命中项全为页缝断词残片 `librium`/`erence`/`cation`/`nition`/`petitive`/`acquir`/`tributed`/`semide`/`regula`/`erentiable`/`unemploy`/`timization`/`uences`/`igately`，以及 p282 数学串线性化噪声 `itqiuit`/`jtmiuit`/`jtsiujt`/`pitSit`/`twiuit`）。本批无编号插图，无 `images\chapter7\` 产物；p276 式 (7.5.9) 印作 `w_{st}S_t`（小写 s，与前后 `w_{St}` 不一致）照印并入 `errata.md`。
- 2026-12-23：建立项目与全书扫描计划。初版 113 批（12–15 页/批），按用户「批次少一点」改为 **66 批**（约 28 页/批，批不跨章），章节边界与页区间全部重算；未开扫。
- 2026-12-23：完成第 1 批 **1-1**（PDF 42–64 / 印刷 3–25 / 23 页）。渲 300dpi 26 页（42–67）→ `page_check` FAIL（p65/p67 墨量 0、p66 仅 217）→ 确认真实止页 64，其后的 65 空白 / 66 Part II 扉页 / 67 空白，批区间改为 42–64（批号不变，`appendix-batches.md` 已改）。交付 `markdown/0101-chapter01.md`（35 式、注 1–16、图 1.3.1）+ `images/chapter1/fig1-3-1-mean-asset-holdings.png`；`audit_md` PASS、`EDGE-CHECK OK`、逐页词覆盖 23/23 页 ≈1.000。原书疑误 1 条（p44「financial wealth, A)t.」）记入 `errata.md`。
- 2026-12-23：完成第 2 批 **2-1**（PDF 68–95 / 印刷 29–56 / 28 页）。`page_check` 一次 `PAGE-CHECK: OK（28 页, 缺 0, 白 0）`；pymupdf 核对书签（Ch2→68、Ch3→144）与接缝：p95 收 §2.6 + 注 13/14，p96 页顶为 `2.7. The Kalman filter`，确认 68–95 覆盖 §2.1–2.6 完整小节。17 个片段拼成 `markdown/0201-chapter02.md`（53.9KB，`$$` 块 99、`\tag` 58 个、注 1–14），`audit_md` PASS（`paren_math` 0）；逐页词覆盖 28/28 页 = 1.000（仅 `P_{ij}\overline{y}_j` 的 overline、`E\text{trace}` 语义化拆分两类假缺）。本批无编号插图，无 `images\chapter2\` 产物；表格 2.4.2 转 Markdown 表。原书疑误 4 条记入 `errata.md`。
- 2026-12-23：补读脚注 6（p85）原页放大图，确认印作 `\mu_{t+1}^* = \Lambda\mu_t^*`（非 `A`），已改正片段。

- 2026-12-23：完成第 3 批 **2-2**（PDF 96–122 / 印刷 57–83 / 27 页）。开工核对小节结构后发现原定 96–121 会把 §2.A.1 从中截断（p121 = §2.12 尾＋§2.13＋「A. Linear difference equations」＋§2.A.1 前半；p122 = §2.A.1 后半＋§2.A.2 开头），按「批界落完整小节」改为 96–122，2-3 改 122–143 并接受一页重叠。`page_check` OK（26 页）＋补渲 p122；14 个片段拼成 `markdown/0202-chapter02.md`（52.6KB，`$$` 212、`\tag` 78、注 15–38 双向匹配），`audit_md` PASS；逐页词覆盖 27 页中 26 页 = 1.000（p96 `regresse` 为文字层笔误，印刷作 `regress`）。裁出 5 张 1:1 编号插图（2.10.1、2.11.1–2.11.4），`EDGE-CHECK: OK`。注 24、注 30 跨页续文并入同一条注块。原书疑误 3 条（`We want seek`、图 2.11.3 图注 `L^1` vs 正文 `L^4`、式 (2.12.26) 斜体 `I` 应为 `1`）记入 `errata.md`。
- 2026-12-23：完成第 4 批 **2-3**（PDF 122–143 / 印刷 83–104 / 22 页），**第 2 章收官**。开工核结构：本章附录止于 §2.A.2（无 2.A.3/2.A.4），p123 为 §2.A.2 尾段，p124–143 连续 20 页为章末 Exercises（Exercise 2.1–2.30），故计划表的「§2.A.2–2.A.4」已在 ppendix-batches.md 与 README 改为「2.A.2 尾＋Exercises」。PAGE-CHECK: OK (22 页, 缺 0, 白 0)；20 个片段拼成 markdown/0203-chapter02.md（39.6KB，$$ 132、\tag 27、注 39、习题 2.1–2.30 齐全），udit_md PASS（裸网址 2 处已改为有界链接）；逐页词覆盖 p123–143 共 21 页全 1.000，p122 由 2-2 覆盖 1.000。本批无编号插图。原书疑误 3 条（p142 第二个子问重复印作 .、p143 两式同编 (2)、p123 引语内括号不配对）记入 rrata.md。
- 2026-12-23：完成第 5 批 **3-1**（PDF 144–153 / 印刷 105–114 / 10 页），**第 3 章收官**。PAGE-CHECK: OK (10 页, 缺 0, 白 0)；10 页逐页转录拼成 markdown/0301-chapter03.md（21.9KB、245 行，$$ 72、\tag 21 个＝3.1.1–3.1.17 与 3.2.1–3.2.4 连号无缺、注 1–9 双向匹配），udit_md PASS；逐页词覆盖 10 页中 9 页 = 1.000（p150 唯一假缺 limct 是 \lim_{c \searrow 0} 的文字层拆分）。全章无编号插图。原书疑误 2 条（式 (3.1.17) 第二个括号内 \hat{k} 与前文 \tilde{k} 不一致、p109「methods that can applied」漏 e）记入 rrata.md。注：原文把 Appendices 印作 Appendixes，正文照印。
- 2026-12-23：完成第 6 批 **4-1**（PDF 154–167 / 印刷 115–128 / 14 页），**第 4 章收官**。PAGE-CHECK: OK (14 页, 缺 0, 白 0)；14 页逐页转录拼成 markdown/0401-chapter04.md（26.3KB，$$ 82、\tag 28 个＝4.2.1–4.2.3／4.3.1–4.3.2／4.4.1–4.4.6／4.5.1–4.5.2／4.6.1–4.6.8／4.7.1–4.7.7 连号无缺、注 1–7 双向匹配），udit_md PASS；逐页词覆盖 14/14 页 = 1.000（先按原书拼写把 Puterman 改为 **Putterman** 才归零，属原书人名多写一个 t）。全章无编号插图、无习题（§4.8 结语后直接接第 5 章）。原书疑误 3 条（Putterman 姓氏排印、(4.7) 前后 V^u 与 V_u 混用、p127 算法步骤 5/8 的 c_j=0,\ldots,n 与 C_{j+1}(V_\ell^u) 下标不成序）记入 rrata.md。
- 2026-12-23：完成第 7 批 **5-1**（PDF 168–194 / 印刷 129–155 / 27 页），**第 5 章收官**。PAGE-CHECK 报 p195 墨量 0，核对 p195 无文字层、p196 起为 Ch.6，故原定 168–195 改为 168–194。27 页逐页转录拼成 markdown/0501-chapter05.md（51.1KB、727 行、$$ 232、\tag 40 个＝5.2.1–5.2.11／5.3.1–5.3.6／5.4.1／5.5.1–5.5.13／5.6.1a–5.6.5 连号无缺、注 1–16 双向匹配），audit_md PASS；逐页词覆盖 27/27 页 = 1.000。全章无编号插图；习题 5.1–5.14 齐备（书内局部编号式 (1)(2)…按前几章口径不另设 \tag，正文引用保留原样）。原书疑误 5 条（(5.3.6) 式中 B'P'B、(5.3.3) 被当作目标函数编号、"system (5.5.1)" 应为 (5.5.2)、Exercise 5.14 差分式印作 y_{t-3}、Exercise 5.13 题末 \epsilon_{t+1} 排作 \epsilon_{t+1}|）记入 errata.md。

- 2026-12-23：完成第 8 批 **6-1**（PDF 196–220 / 印刷 157–181 / 25 页，第 6 章 1/3）。PAGE-CHECK: OK (25 页, 缺 0, 白 0)；25 页逐页转录拼成 markdown/0601-chapter06.md（48.8KB、398 行，$$ 110、\tag 22 个＝6.2.1–6.2.5／6.3.1–6.3.8／6.4.1／6.5.1–6.5.5／6.6.1–6.6.3 连号无缺、注 1–13 双向匹配），audit_md PASS（初检 10 处三行式 $$ 块 FAIL，已在拼合脚本加 collapse_blocks 压单行）；逐页词覆盖 25/25 页 = 1.000（p215 先补回漏读的 match 才归零）。裁出 10 张 1:1 编号插图（6.2.1、6.3.1–6.3.3、6.4.1、6.5.1–6.5.2、6.6.1–6.6.3），EDGE-CHECK: OK（切字 0）；图注沿用斜体 *Figure x: …* 口径。跨页断段已缝合：p207/208「while in the second / case, the worker…」、p209/210「no possible firings / can mimic…」、p218/219「for sure which / of the two densities…」（续句归入注块之前的同一段），另在拼合脚本加 join_seams 兜「小写起头且上段无终止标点」的页缝。原书疑误 4 条（p210 would facing 漏 be、p212 and or job、p215 「Figure 6.5.1 At the boundary」漏句点、p219/220 图 6.6.3 前后「lower line / lower panel」自相矛盾）记入 errata.md。
- 2026-12-23：完成第 9 批 **6-2**（PDF 221–240 / 印刷 182–201 / 20 页，第 6 章 2/3）。PAGE-CHECK: OK (20 页, 缺 0, 白 0)；20 页逐页转录拼成 `markdown/0602-chapter06.md`（46.2KB、328 行，`$$` 98、`\tag` 35 个＝6.7.1–6.7.8／6.8.1–6.8.19／6.9.1a–6.9.1c／6.9.2–6.9.6 连号无缺、注 14–19 双向匹配），`audit_md` PASS；逐页词覆盖 20/20 页 = 1.000。裁出 1 张 1:1 编号插图（图 6.8.1 J(θ) 值函数图，928×1033），`EDGE-CHECK: OK`（切字 0，章内 11 张全绿）；首裁漏掉轴下「Reject the offer / Accept the offer」两行，按墨迹行带重取窗口（y 635–1668）后补齐。p221 首句「probability on their having actually sampled from G…」为 6-1 末句续文，已接在 0602 开头。原书疑误 4 条（p224 两句同义重复、p224「We have assume」漏 d、p225 定义 (ii) 印作 `\int dH(p)` 漏 `H(p)`、p226 §6.7.5 第 3 条编号「3」缺句点）记入 errata.md。
- 2026-12-23：完成第 10 批 **6-3**（PDF 241–261 / 印刷 202–222 / 21 页），**第 6 章收官（3/3）**。PAGE-CHECK 首跑 FAIL：p263 墨量 0（全白，章末空白页），p262 为 **Part III 扉页**（`Part III / Competitive Equilibria and Applications`），故原定 241–263 收窄为 241–261，扉页与空白页均不入转录（同第 1 章 p66 Part II 扉页前例），复跑 `PAGE-CHECK: OK (21 页, 缺 0, 白 0)`。21 页逐页转录拼成 `markdown/0603-chapter06.md`（45.6KB、398 行，`$$` 54、`\tag` 3 个＝6.A.1／6.A.2a／6.A.2b、注 20 与标记双向匹配），`audit_md` PASS。逐页词覆盖 20/21 页 = 1.000，唯一未命中 p242 为页眉 `programming`（跑头，非正文）。裁出 3 张 1:1 编号插图 6.A.1／6.A.2／6.A.3（均为 TeX 矢量排版、无内嵌位图，只能从 300dpi 页面裁；首裁贴边 0 px 余量，改留 16 px 纸白重裁为 762×618／762×617／762×617，逐张 1:1 目视四边刻度、轴标签、半框线完整），`check_figure_edges.py` 14 张 `EDGE-CHECK: OK`。逐字复核改一处实读错误：p251 式 (6.13) 下标 `a_{t+1}`（首录误作 `a_{t-1}`）；另 p251 印刷 `chooses n_{t+1}, c_{t+1}` 疑为 `a_{t+1}`，照印并入 errata。拼版 `ch6-0603-pages-1…6` 与本批整章拼版 `ch6-all-pages-1…17` 已出。两处页缝断段（`$l_t = 1$ …`、`$w'$ and who …`）已手工缝合；注 20 移至含标记段落之后。
