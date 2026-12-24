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
2. **批次边界落在完整一级小节（§x.y）的完结点**：不按页数整除，不在一级小节中间截断；已完成批次按约 28 页一档合并，23-1 起未开工批次按约 14 页一档（12–16 页）细化。本书章附录（§x.A、§x.B、§x.C）随所在章合并，不单拆。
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
| Chapter 14（Asset Pricing Empirics） | 588–669 | 549–630 | **完成**（14-1 ✅、14-2 ✅、14-3 ✅，3/3 批，82 页） |
| Chapter 15（Economic Growth） | 670–699 | 631–660 | **完成**（15-1 ✅、15-2 ✅，2/2 批；p699 为章末空白页） |
| Chapter 16（Optimal Taxation with Commitment） | 700–797 | 661–758 | **已完成**（16-1 ✅、16-2 ✅、16-3 ✅、16-4 ✅，4/4 收官） |
| Part III 扉页 | 262–263 | 223–224 | 不转录（待确认） |
| Chapter 7–16 | 264–797 | 225–758 | **转录**（23 批） |
| Part IV 扉页 | 796–797 | 757–758 | 不转录（待确认） |
| Chapter 17–18 | 798–877 | 759–838 | **转录**（3 批；17-1 ✅、18-1 ✅、18-2 ✅；Ch.17、Ch.18 全收官） |
| Part V 扉页 | 876–877 | 837–838 | 不转录（待确认） |
| Chapter 19–26 | 878–1161 | 839–1122 | **转录**（19 批；19-1…24-4 已完成 13 批，Ch25–26 未开工 6 批） |
| Part VI 扉页 | 1160–1161 | 1121–1122 | 不转录（待确认） |
| Chapter 27–31 | 1162–1411 | 1123–1372 | **转录**（22 批） |
| Part VII 扉页 | 1410–1411 | 1371–1372 | 不转录（待确认） |
| Appendix A / B | 1412–1429 | 1373–1390 | **转录**（A-1、B-1） |
| References | 1430–1463 | 1391–1424 | **转录**（R-1、R-2） |
| Subject / Author / Matlab Index | 1464–1477 | — | 不转录（原书索引） |

> 未编号单元（前置、篇扉页、索引）的「转录 / 不转录」须用户在开扫前逐项点头，上表为建议口径；改动只改本表与 `README.md`，不动批号。

## 5. 批次规划

**规则**：批 = 若干**完整**一级小节（§x.y），边界落在完整小节完结点、不拆小节；章首到第一个一级小节归入首批；章附录随章合并不单拆；>24 页的「重页批」分两段读、仍按一批落盘。批不跨章。已完成的前 43 批保持旧约 28 页口径不回拆；23-1 起未开工批次按约 14 页一档（12–16 页）细化。

**批号**：`章号-序号`（`1-1`、`16-4`）；前置 `0-1`、`0-2`；附录 `A-1`、`B-1`；参考文献 `R-1`、`R-2`。

**总量**：83 批（前置 2 + 正文 79 + 参考文献 2）；已完成 49 批（前 43 批旧约 28 页口径、23-1 起 14 页一档），未开工 34 批按约 14 页一档（12–16 页）。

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
| 14 | Asset Pricing Empirics | 3 | 14-1 ✅、14-2 ✅、14-3 ✅（章收官） |
| 15 | Economic Growth | 2 | 15-1 ✅、15-2 ✅（章收官） |
| 16 | Optimal Taxation with Commitment | 4 | 16-1 ✅、16-2 ✅、16-3 ✅、16-4 ✅（章收官） |
| 17 | Self-Insurance | 1 | 17-1 ✅（章收官） |
| 18 | Incomplete Markets Models | 2 | 18-1 ✅、18-2 ✅（章收官） |
| 19 | Dynamic Stackelberg Problems | 1 | 19-1 ✅（章收官） |
| 20 | Two Ramsey Problems Revisited | 1 | 20-1 ✅（章收官） |
| 21 | Incentives and Insurance | 3 | 21-1 ✅、21-2 ✅、21-3 ✅（章收官） |
| 22 | Equilibrium without Commitment | 2 | 22-1 ✅、22-2 ✅（章收官） |
| 23 | Optimal Unemployment Insurance | 2 | 23-1 ✅、23-2 ✅（章收官） |
| 24 | Credible Government Policies: I | 4 | 24-1 ✅、24-2 ✅、24-3 ✅、24-4 ✅（章收官） |
| 25 | Credible Government Policies: II | 2 | 25-1、25-2 |
| 26 | Two Topics in International Trade | 4 | 26-1…26-4 |
| 27 | Fiscal-Monetary Theories of Inflation | 5 | 27-1…27-5 |
| 28 | Credit and Currency | 4 | 28-1…28-4 |
| 29 | Equilibrium Search, Matching, and Lotteries | 5 | 29-1…29-5 |
| 30 | Matching Models Mechanics | 4 | 30-1…30-4 |
| 31 | Foundations of Aggregate Labor Supply | 4 | 31-1…31-4 |
| A | Functional Analysis | 1 | A-1 |
| B | Linear Projections and Hidden Markov Models | 1 | B-1 |

**分阶段推进顺序**（按篇，不跨篇跳跃）：
1. 前置 + Part I（0-1…1-1，3 批，42 页）
2. Part II Tools（2-1…6-3，10 批，196 页）——全书数学工具底座，优先
3. Part III（7-1…16-4，23 批，534 页）——竞争均衡与主要应用
4. Part IV（17-1…18-2，3 批）→ Part V（19-1…26-4，19 批）→ Part VI（27-1…31-4，22 批）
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
| 699 / 印刷 660 | 整页全白（chars=0、draw=0、img=0） | 原书章末空白页（p698 为 Exercise 15.6 正文尾，p700 为 Ch.16 首页） | 照印不录，交付汇报中点明 | 已闭环 |
| 795 / 印刷 756 | 整页全白（墨量 0） | 原书章末空白页（p794 为 Exercise 16.13 正文尾，p796 为 Part IV 扉页） | 照印不录，交付汇报中点明 | 已闭环 |
| 796 / 印刷 757 | Part IV 扉页（`Part IV / Savings Problems and Bewley Models`） | 篇扉页，无正文 | 本批不转录；篇扉页处置沿用既定口径，待用户拍板 | 悬置 |
| 797 / 印刷 758 | 整页全白（墨量 0） | 原书页末空白页（p796 扉页背面，p798 为 Ch.17 首页） | 照印不录，交付汇报中点明 | 已闭环 |
| 823 / 印刷 784 | 整页全白（`dark px 0`，墨量 0） | 原书章末空白页（p822 为 Exercise 17.5 正文尾，p824 为 Ch.18 首页） | 照印不录，交付汇报中点明 | 已闭环 |
| 1025 / 印刷 986 | 整页全白（墨量 0、文字层空） | 原书章末空白页（p1024 为 Exercise 22.5 正文尾，p1026 为 Ch.23 首页） | 照印不录，交付汇报中点明 | 已闭环 |

近空白页实测清单（多为篇扉页背面与章末页，非缺页）：21、23、39、41、65、66、67、195、263、429、541、699、795、797、823、875、877、895、909、1025、1049、1121、1159、1161、1353、1411、1429、1477。

## 8. 当前批指针

- 当前批：**已完成 24-4**（PDF 1088–1097 / 印刷 1049–1058，Ch.24 收官 §24.14–24.16＋Exercises 24.1–24.3；图 2 幅（24.14.1、24.14.2）；表 3 张（Exercise 24.1 两表、24.2 一表）；注 17–18；正文无章号式 tag，习题局部式 (1)–(4)；自 p1088 中部 §24.14 标题起，页顶 §24.13.1 续段已归 24-3）；**Ch.24 收官（4/4）**；**下一批 25-1**（Ch.25 Credible Government Policies: II，PDF 1098–1106 / 印刷 1059–1067，§25.1–25.3）
- 已完成：49/83（还剩 34 批；未开工批次按约 14 页一档细化）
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

### 2026-12-24 · 计划重排：剩余未开工批次由约 28 页/批细化为约 14 页/批（12–16 页）

- 已完成 43 批（0-1…22-2）保持旧约 28 页口径不回拆；23-1 起未开工的 38 批按约 14 页一档重切，边界落在完整一级/二级小节完结点。
- 全书批次 66 → **83**（前置 2 + 正文 79 + 参考文献 2）；已完成 43/83，剩 38 批。章级批数：Ch23 2、Ch24 4、Ch25 2、Ch26 4、Ch27 5、Ch28 4、Ch29 5、Ch30 4、Ch31 4；附录 A/B 各 1、References 2 不变。
- 重排区间经墨量复核：1049、1121、1159、1161、1353、1411、1429 为章末空白页（照印不录）；新切批在 23-1→23-2 之间于 p1036 一页重叠（23.2.9 属 23-1、23.3 标题起属 23-2，内容不重），其余批次首尾相接无断号。
- 同步更新：`appendix-batches.md` 剩余 38 行区间与小节、README Part V 19 批 / Part VI 22 批 / 章表 / 总批数 / 下一批指针、本文件 §5 章表、§8 指针、§10 记录。未做任何 git 操作。

### 2026-12-24 · 第 49 批 24-4（PDF 1088–1097 / 印刷 1049–1058，Ch.24 收官 §24.14–24.16＋Exercises 24.1–24.3）· 第 24 章 4/4

- 产出 `markdown/2404-chapter24.md`（17,160 字节 / 203 行；`$$` 12 标记成对即 6 块全单行、`\tag` 0 个＝正文无章号式，习题局部式 (1)–(4) 前置；注 17–18；图 2 幅、表 3 张；`audit_md.py` PASS，覆盖 1088–1097，`EDGE-CHECK` OK）。
- 结构：`###` 24.14 Examples: alternative ways to achieve the worst、24.15 Interpretations、24.16 Extensions；`####` 24.14.1 Attaining the worst, method 1、24.14.2 method 2、24.14.3 method 3、24.14.4 Numerical example；`## Exercises` Exercise 24.1、24.2、24.3（Finding worst and best SPEs）。
- 图：Fig 24.14.1 continuation values（p1090）、Fig 24.14.2 tax rates（p1091），裁入 `images/chapter24/`；表：Exercise 24.1 两张支付矩阵（2×2、3×3）、Exercise 24.2 一张（2×2），均 GFM 管道表，星号标 $(\cdot,\cdot)\in C$。
- 记号（照印刷像素）：method 2 双星 $v^{**}$、$x^{**}$、$y^{**}$、$v'$；method 3 $\tilde{y}$；数值例 $\bar{\tau}$、$v_{abreu}$；$\delta$ 折现因子；习题局部式号 (1)–(4)。
- 页界：自 p1088 中部 §24.14 标题起录，页顶 §24.13.1 续段（式 24.13.5–8＋Exercise 24.3 提示）已归 24-3，页重、内容不重；p1097 末 Exercise 24.3 小问 m 收官，p1098 起 Ch.25 归 25-1。

### 2026-12-24 · 第 48 批 24-3（PDF 1078–1088 / 印刷 1039–1049，Ch.24 §24.10–24.13）· 第 24 章 3/4

- 产出 `markdown/2403-chapter24.md`（21,208 字节 / 251 行；`$$` 92 标记成对即 46 块全单行、`\tag` 21 个＝(24.10.1)–(24.10.4)、(24.11.1)–(24.11.5)、(24.12.1)–(24.12.4)、(24.13.1)–(24.13.8)；注 13–16；`audit_md.py` PASS，覆盖 1078–1087）。
- 结构：`###` 24.10 Self-enforcing SPE、24.10.1 The quest for something worse than repetition of Nash outcome、24.11 Recursive strategies、24.12 Examples of SPE with recursive strategies、24.13 Best and worst SPE values；`####` 24.12.1 Infinite repetition of Nash outcome、24.12.2 Infinite repetition of a better-than-Nash outcome、24.12.3 Something worse: a stick-and-carrot strategy、24.13.1 When $v_1$ is outside the candidate set。
- 标签：Definition 10–12；Proposition 2（worst value $\underline{v}=\min\{v:v\in V\}$ 的 SPE 自执行）。
- 记号（照印刷像素）：$\underline{v}$、$\bar{v}$、worst action $\underline{y}$、best action $\bar{y}$；$\tilde{v}$、$(\tilde{x},\tilde{y})$；递归策略三元组 $\phi=(z^h,z^g,\mathcal{V})$；$\mathbb{R}$；折现因子 $\delta$；集合 $X,Y,C,V$。
- 批界：§24.10 起于 p1078 页顶（24-2 止于 p1077）；p1088 页顶 §24.13.1 续段（式 24.13.5–8）归入本批，§24.14 标题起于 p1088 中部，归 24-4（页重、内容不重）。10 整页＋页顶续段，全有文、无空白页、无插图、无表、无习题。
- 自查：图引用解析失败 0；`$$` 成对；注 13–16 双向匹配；CR=0、纯 LF、无 BOM；无三行式、无 `\[`、无 `&#x20;`、无 `***`、无 paren_math；词覆盖各页未命中项均为页缝断词残片。
- errata：本批无新增照印疑误。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 47 批 24-2（PDF 1065–1077 / 印刷 1026–1038，Ch.24 §24.5–24.9）· 第 24 章 2/4

- 产出 `markdown/2402-chapter24.md`（28,406 字节 / 310 行；`$$` 86 标记成对即 43 块全单行、`\tag` 11 个＝(24.5.1)–(24.5.3)、(24.6.1)–(24.6.2)、(24.7.1)–(24.7.3)、(24.8.1)–(24.8.3)；注 9–12；`audit_md.py` PASS，覆盖 1065–1077）。
- 结构：`###` 24.5 The infinitely repeated economy、24.6 Subgame perfect equilibrium (SPE)、24.7 Examples of SPE、24.8 Values of all SPEs、24.9 APS machinery；`####` 24.5.1 A strategy profile implies a history and a value、24.5.2 Recursive formulation、24.7.1 Infinite repetition of one-period Nash equilibrium、24.7.2 Supporting better outcomes with trigger strategies、24.7.3 When reversion to Nash is not bad enough、24.8.1 Basic idea of dynamic programming squared。
- 标签：Definition 6–9；Proposition 1（SPE 的续值策略仍为 SPE）＋Proof；Lemma（SPE 充要条件）＋Proof；Property（monotonicity of $B$）＋Proof；Theorem 1（self-generating set 是 $V$ 子集）＋Proof；证明收尾 `■`。
- 记号（照印刷像素）：私人行动 $\xi\in X$、政府行动 $y\in Y$、平均 $x\in X$，历史 $(x^{t-1},y^{t-1})$；策略 $\sigma=(\sigma^h,\sigma^g)$；续值 $w_1,w_2$；可行 4-tuple $(x,y,w_1,w_2)$；APS 算子 $B(W)$；自生成集 $W\subseteq B(W)$；SPE 价值集 $V$；折现因子 $\delta$；实数集 $\mathbb{R}$。
- 批界：§24.5 起于 p1065 页顶（24-1 止于 p1064）；§24.10 起于 p1078，归 24-3；13 页全有文、无空白页、无插图、无表、无习题。
- 自查：图引用解析失败 0；`$$` 成对；注 9–12 双向匹配；CR=0、纯 LF、无 BOM；无三行式、无 `\[`、无 `&#x20;`、无 `***`、无 paren_math；词覆盖各页未命中项均为页缝断词残片。
- errata 新增 3 条（照印未改，§24.7.3 / p1072 / 印刷 1033）：`its is` 应为 `it is`；`version to repetition` 应为 `reversion`；`than can be supported` 应为 `that can be supported`；均 1:1 目视确认原书排印，已入 `errata.md`。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 46 批 24-1（PDF 1050–1064 / 印刷 1011–1025，Ch.24 前半）· 第 24 章 1/4

- 产出 `markdown/2401-chapter24.md`（28,873 字节 / 211 行；`$$` 26 标记成对即 13 块全单行、`\tag` 2 个（24.4.1a/b）；注 1–8；`audit_md.py` PASS，覆盖 1050–1064）。
- 结构：`###` 24.1 Introduction、24.2 One-period economy、24.3 Nash and Ramsey outcomes、24.4 Reputational mechanisms: general idea；`####` 24.1.1 Diverse sources of history dependence、24.2.1 Competitive equilibrium、24.2.2 Ramsey problem、24.2.3 Nash equilibrium、24.3.1 Taxation example、24.3.2 Black-box example with discrete choice sets、24.4.1 Dynamic programming squared、24.4.2 Etymology of ‘dynamic programming squared’。
- 记号（照印刷像素）：私有行动 $\xi\in X$、政府行动 $y\in Y$、平均 $x\in X$，支付 $u(\xi,x,y)$；竞争均衡 $x=h(y)$、最优响应 $y=H(x)=\arg\max_y u(x,x,y)$；Ramsey 结果 $(y^R,x^R)$、Nash 均衡 $(x^N,y^N)$；税收例 $\ell(\tau)$、$W^c(\tau)$、$W^d$；APS 续值 $v_1$（确认）、$v_2$（偏离），Bellman 式 (24.4.1a)(24.4.1b)；Definition 1–5。
- 图 4 幅落盘 `images/chapter24/`：fig24-3-1-taxation-welfare.png（p1057 税收福利曲线）、fig24-3-2-ramsey-timing-tree.png（p1059 Ramsey 先动博弈树）、fig24-3-3-nash-timing-tree.png（p1060 Nash 后动博弈树）、fig24-4-1-continuation-mapping.png（p1063 续值映射曲线）；表 1 张（Table 24.3.1 支付矩阵，GFM 管道表）；`check_figure_edges.py` OK（4 张 0 切字）。
- 批界：§24.5 The infinitely repeated economy 起于 p1065 页顶，归 24-2；1050–1064 共 15 页全有文、无空白页。
- 自查：图引用解析失败 0；`$$` 成对；注 1–8 双向匹配；CR=0、纯 LF、无 BOM；无三行式、无 `\[`、无 `&#x20;`、无 `***`、无 paren_math；词覆盖各页未命中项均为页缝断词残片。
- 登记疑误：Figure 24.4.1 横轴标签原书印为 “Tax rate”，按续值映射图语境应为 promised value 横轴；照印不改，已记 errata。

### 2026-12-24 · 第 45 批 23-2（PDF 1036–1049 / 印刷 997–1010，Ch.23 收官）· 第 23 章 2/2

- 产出 `markdown/2302-chapter23.md`（23,938 字节 / 266 行；`$$` 72 标记成对即 36 块全单行、`\tag` 25 个；注 6–7；无编号插图；`audit_md.py` PASS，覆盖 1036–1049）。
- 结构：`###` 23.3 A multiple-spell model with lifetime contracts、23.4 Concluding remarks；`####` 23.3.1 The setup、23.3.2 A recursive lifetime contract、23.3.3 Compensation dynamics when unemployed、23.3.4 Compensation dynamics while employed、23.3.5 Summary；`## Exercises`＋Exercise 23.1–23.6。
- 记号（照印刷像素）：$\Psi(v,s,a)$ 给定努力的成本、$C(v,s)$ 成本函数；乘数 $\lambda$（承诺约束）、$\nu$（激励约束）；$\pi_z$ 产出分布、$\pi_s$ 状态转移；$\pi_{ue}$ 求职率、$\pi_{eu}$ 离职率；$p(y;a)$ 产出概率；续值 $w(z,s')$；Assumption 1–3、Definition（feasible contract）、Proposition 3 条（失业期救济递减 / 在岗工资续值随产出递增 / 替代率 100% vs 低于 100%）及 Proof。
- 式号清单：23.3.1–23.3.3；23.3.4；23.3.5；23.3.6a/b；23.3.7a/b；23.3.8a/b；23.3.9a/b/c；23.3.10；23.3.11；23.3.12；23.3.13a/b/b（末行编号重复，照印）；23.3.14a/b/c；23.3.15；23.3.16。
- 批界：p1036 一页重叠——23.2.9 收尾段归 23-1，本批自 23.3 标题起录（内容不重）；p1049/1010 整页全白（墨量 0、文字层空），章末空白页照印不录。
- 照印未改并登记 errata 四条：p1042 (23.3.13b) 编号重复；p1042 (23.3.15) 末多一右括号；p1043 中部无编号式右项疑漏 $u'$；p1048 Exercise 23.6 末句赘余 `period`；均 1:1 目视确认原书排印，已入 `errata.md`。
- 自查：图引用解析失败 0；`$$` 成对；注 6–7 双向匹配；CR=0、纯 LF；无三行式、无 `\[`、无 `&#x20;`、无 `***`、无 paren_math；词覆盖各页未命中项均为页缝断词残片，p1036 未命中 6 词全归 23-1 的 23.2.9 边界段（预期）。

### 2026-12-24 · 第 44 批 23-1（PDF 1026–1036 / 印刷 987–997，Ch.23 前半）· 第 23 章进度 1/2

- 产出 `markdown/2301-chapter23.md`（20,862 字节 / 148 行；`$$` 38 标记成对即 19 块全单行、`\tag` 15 个；注 1–5；图 1 幅；`audit_md.py` PASS，覆盖 1026–1036）。
- 结构：`##` 章题；`###` 23.1 History-dependent unemployment insurance、23.2 A one-spell model；`####` 23.2.1–23.2.9（autarky problem / full information / incentive problem / asymmetric information / computed example / computational details / interpretations / on-the-job tax / intermittent unemployment spells）。
- 图 1 幅落盘 `images/chapter23/fig23-2-1-replacement-effort-duration.png`（p1033 上下双面板：替换比率 c/w、努力 a 对 duration）；`check_figure_edges.py` OK，图引用解析成功。
- 批界：p1036 一页重叠——23.2.9 收尾段归本批，23.3 A multiple-spell model 标题起归 23-2（内容不重）；p1049/1010 为章末空白页（照印不录，归 23-2）。
- 式号清单：23.2.1–23.2.6；23.2.7a/b/c；23.2.8a/b/c；23.2.9、23.2.10、23.2.11。
- 记号（照印刷像素）：$V^e$ 就业值、$V^u$ 失业值、$V_{\mathrm{aut}}$ 自给自足值；$C(V)$ 成本函数；乘数 $\theta$、$\eta$；$p(a)$ 求职成功概率；$u(c)$ 效用；承诺值 $V$；续值 $V^u$。
- 照印未改并登记 errata 两条：p1034 `numerically.In` 漏空格；p1036 `are not multiple spells` 文法略别扭（按文意应为 `are no multiple spells`）；均 1:1 目视确认原书排印，已入 `errata.md`。
- 自查：图引用解析失败 0；`$$` 成对；注 1–5 双向匹配；CR=0、纯 LF；无三行式、无 `\[`、无 `&#x20;`、无 `***`、无 paren_math；词覆盖各页未命中项均为页缝断词残片，p1036 未命中 24 词全属下一批 §23.3（预期）。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 43 批 22-2（PDF 998–1025 / 印刷 959–986，Ch.22 收官）· 第 22 章收官（2/2）

- 产出 `markdown/2202-chapter22.md`（55,948 字节 / 393 行；`$$` 84 标记成对即 42 块全单行、`\tag` 25 个；注 9–15；图 7 幅；`audit_md.py` PASS，覆盖 998–1025）。
- 结构：开篇两段为 §22.9.2 收尾续段（22-1 未录、归入本批开头，不加小节标题）；`###` 级 22.10–22.16；章末 `### Exercises`，Exercise 22.1 Lagrangian method with two-sided no commitment、22.2 Dixit-Grossman-Gul (2000)、22.3 Two-state numerical example of social insurance、22.4 Kehoe-Levine without risk、22.5 The kink；小问 `**a.**　`–`**i.**　`，22.5 分 Part I / Part II 顶格粗体；习题内式无章号。
- 图 7 幅落盘 `images/chapter22/`：fig22-10-1-welfare-low-endowment、fig22-10-2-participation-constraint-gap、fig22-10-3-kink-pareto-frontier、fig22-11-1-participation-set-panels、fig22-11-2-sustainable-set-circle、fig22-11-3-consumption-continuation-panels、fig22-11-4-pareto-frontier-three-state；`check_figure_edges.py` 6 张 OK，fig22-11-3 两面板间隙残留逗号为框外残点，人工放行；7 图引用全部解析成功。
- 批界：p998 顶部两段为 §22.9.2 续段；p1025 / 印刷 986 整页全白（墨量 0、文字层空），原书章末空白页照印不录，已登 §7 台账闭环；p1026 已渲并目视确认为 Ch.23 首页；本批 27 个正文页（998–1024）。
- 式号清单：22.10.1；22.10.2a/b；22.10.3a/b；22.10.4a/b；22.10.5；22.10.6；22.10.7；22.11.1；22.11.2；22.11.3；22.11.4a/b；22.11.5a/b；22.11.6a/b/c；22.14.1a/b；22.15.1；22.15.2；22.15.3。
- 记号（照印刷像素）：禀赋 $\bar y_s$；$\underline c_s/\bar c_s$；对称常数 $\bar c$（$\underline c_2=1-\bar c_1\equiv\bar c$）；$\hat c$；$\bar w^+,\bar w^-,\hat w^+,\hat w^-$，合并后 $w^+,w^-$；$\hat v$；$v_{\mathrm{aut}}$；$v_{\max}$；$c_\triangle$；$\kappa=[1-(1-\Pi/2)\beta]^{-1}$；三态禀赋 $\{\bar y_1,\bar y_2,\bar y_3\}=\{1-\bar y,0.5,\bar y\}$，概率 $\{\Pi_1,\Pi_2,\Pi_3\}=\{\Pi/2,1-\Pi,\Pi/2\}$。
- 写入侧复核修正两处：22.10.2b、22.11.6b 的 `subject to` 约束式被内联重复写一遍（内联式＋展示式重复），按原书页改为纯文字 "subject to" 引导独立展示式；另把 "a infinitesimally more" 冠词改为原图的 "an infinitesimally more"。
- 自查：7 图引用解析失败 0；`$$` 成对；注 9–15 双向匹配；CR=0、纯 LF；无三行式、无 `\[`、无 `&#x20;`、无 `***`、无 paren_math；词覆盖各页未命中项均为页缝断词残片，无整词缺失。
- 照印未改并登记 errata 两条：p1007 "Figure shows the sets" 图号脱落（原书即缺 22.11.1，按文意应为 Figure 22.11.1）；p1009 "would indeed by equalized" 的 `by` 应为 `be`；两条均 1:1 目视确认原书排印，已入 `errata.md`。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 42 批 22-1（PDF 972–997 / 印刷 933–958，Ch.22 前半）· 第 22 章进度 1/2

- 产出 `markdown/2201-chapter22.md`（57,101 字节 / 496 行；`$$` 194 标记成对即 97 块全单行、tag 60 个＝(22.2.1a/b)、(22.2.2a/b/c)、(22.3.1a–f)、(22.3.2)、(22.3.3a/b)、(22.3.4)、(22.3.5a/b)、(22.4.1)–(22.4.10)、(22.6.1a/b)、(22.6.2a/b)、(22.6.3a/b)、(22.6.4)、(22.7.1a–f)、(22.8.1a/b)、(22.8.2a/b/c)、(22.8.3)–(22.8.9)、(22.9.1a–d)、(22.9.2)–(22.9.5)；注 1–8；`audit_md.py` PASS，覆盖 972–997）。
- 结构：章首 `## Chapter 22 Equilibrium without Commitment`；`###` 级 22.1 Two-sided lack of commitment、22.2 A closed system、22.3 Recursive formulation、22.4 Equilibrium consumption、22.5 Pareto frontier and ex ante division of the gains、22.6 Consumption distribution、22.7 Alternative recursive formulation、22.8 Pareto frontier revisited、22.9 Continuation values à la Kocherlakota；`####` 级 22.4.1–22.4.4、22.6.1–22.6.3、22.8.1–22.8.2、22.9.1–22.9.2。
- 全批**无插图、无表、无习题**（习题随 22-2），`images/chapter22/` 未建，故无裁图与 `EDGE-CHECK`。
- 批界：§22.1 起于 p972 章首页标题；p997 为 §22.9.2 收尾，§22.10 起于 p998 归 22-2；26 页全有文、无空白页。
- 体例：禀赋 $\bar y_s$；消费区间下界 $\underline c_s$、上界 $\bar c_s$，承诺值上界 $\bar x_j$；全集 $\mathbf S$ 与三划分 $\mathbf S^o(c_\triangle)$、$\mathbf S^-(c_\triangle)$、$\mathbf S^+(c_\triangle)$；隐含消费 $c_\triangle$；遍历集 $\hat c_i$；$v_{\mathrm{aut}}$；弯引号 “ ”、撇号直 `'`；注 1–8 就近跟段（注 3、4 同挂 §22.3 首段并列）。
- 自查：注 1–8 双向匹配、tag 60 个连续、图引用 0 张失败 0、`$$` 成对、CR=0、无三行式/无 `\[`/无 `&#x20;`/无 `***`；(22.6.1a/b) 的 $\bar c_{\min}=\bar c_1$、$\underline c_{\max}=\underline c_S$，(22.9.3) $\hat c_i=\min\{\bar c_i,\underline c_S\}$，(22.9.4) 左端三括号，及 (22.4.1) 区间界经 300dpi 横条放大 1:1 复核下标与括号一致。
- errata：通读未发现需登记的新疑误。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 41 批 21-3（PDF 963–971 / 印刷 924–932，Ch.21 收官）· 第 21 章收官（3/3）

- 产出 `markdown/2103-chapter21.md`（17,433 字节 / 175 行；`$$` 50 标记即 25 块全单行、tag 11 个＝章号式 (21.A.4a)–(21.A.4c)、(21.A.5)–(21.A.7) 共 6 个＋习题局部式 (1)–(5) 共 5 个；无注；`audit_md.py` PASS，覆盖 963–971）。
- 结构：`#### 21.A.3. Use of lotteries`；`### Exercises`，习题 Exercise 21.1 Thomas and Worrall meet Markov、21.2 Wealth dynamics in moneylender model、21.3 Thomas and Worrall (1988)、21.4 Thomas-Worrall meet Phelan-Townsend、21.5 The IMF；小问 `**a.**　`–`**e.**　`；习题局部式号照印 `\tag{(1)}` 形态，不补章号。
- 全批**无插图、无表、无二维码**（p963–971 逐页 draw=0 img=0），故无裁图与 `EDGE-CHECK`；`images/chapter21/` 无新增图。页面拼版 `view/ch21-2103-pages-1…3.jpg`（990 宽竖排、per=4，3 张）已出，9 页逐页目视无漏段。
- 批界：§21.A.3 起于 p963 标题；p971 为章末 Exercise 21.5 d 收尾，其后 p972 起为 Ch.22；9 页全有文、无空白页。
- 体例：习题题头 `#### *Exercise 21.N* **题名**`（Exercise 号数学斜体、题名粗体，照 p965 题头）；`*Hint:*` 斜体；$\bar y_s,\bar w_s,\bar g_s,\bar C,\bar b$ 等带横杠变量照印刷；$\Pi^v(b,w|y)$ 上标 v；弯引号 “ ”、撇号直 `'`。
- 自查：tag 11 个、图引用 0 张失败 0、`$$` 成对、CR=0、无三行式/无 `\[`/无 `&#x20;`/无 `***`；(21.A.4a) 左右求和下标、(21.A.6) 激励不等式、Ex 21.4 式 (1)–(5)、Ex 21.5 损失式与 $v_{\mathrm{aut}}$ 经 300dpi 横条放大 1:1 复核下标与括号一致。p964 末句 "few 1." 为正文数字 1（非注号），本批无新增注。
- errata：通读未发现需登记的新疑误。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 40 批 21-2（PDF 936–962 / 印刷 897–923，Ch.21 中段）· 第 21 章进度 2/3

- 产出 `markdown/2102-chapter21.md`（53,928 字节 / 437 行；`$$` 134 标记即 67 块全单行、tag 33 个＝(21.5.1)–(21.5.14)、(21.6.1)–(21.6.16)、(21.A.1)–(21.A.3)；注 6–11；`audit_md.py` PASS，覆盖 936–962）。
- 结构：`###` 级 21.5 Insurance with asymmetric information、21.6 Insurance with unobservable storage、21.7 Concluding remarks、`### A. Historical development`；`####` 级 21.5.1–21.5.11、21.6.1–21.6.6、21.A.1 Spear and Srivastava、21.A.2 Timing。Proposition 1（§21.6.2，无私储等价性）、Proposition 2（§21.6.3，消费解同自然债务限制借贷经济）、Lemma（§21.6.4，储蓄问题比较）；Proof 收尾 `\blacksquare`；Condition A、Assumption 标签。
- 图 1 幅：Figure 21.5.1（p939/900，值函数 $P(v)$ 实线＋两条虚线界＋$v_{\max}$ 竖线），矢量绘制无内嵌位图，行列投影定框后 PIL 直裁，落 `images/chapter21/fig21-5-1-value-function-bounds.png`（935×714）；`EDGE-CHECK: OK`（chapter21 全 7 张，切字 0、灰带 0）。
- 批界：§21.A.3 Use of lotteries 起于 p963，归 21-3；27 页全有文、无空白页、无表、无习题。跨批回填：2101 末段 §21.4 收尾两段＋注 5 已回填（快照 `snap\2101-before-214-fillback.md`），2101 复跑 audit PASS、注 1–5 双向匹配。
- 体例：`**Proposition 1/2:**`／`**Proof:**`／`**Lemma:**` 粗体标签；受限集 $\Omega^T/\Omega_R^2$；值函数 $P(v),w_s,b_s,C_{s,k}$；$\Pi_s,\mu_s,\lambda,\phi,v^o$；$R=1+r$；$\mathbf S$；弯引号 “ ”、撇号直 `'`；注 6–11 就近跟段。
- 自查：注 6–11 双向匹配、tag 33 个连续、图引用 1 张全解析、`$$` 成对、CR=0、无三行式/无 `\[`/无 `&#x20;`/无 `***`；(21.5.11)(21.5.12)(21.6.3)、(21.A.1)(21.A.2)(21.A.3)、条件 (ii) 式与 Ψ 段经 300dpi 横条放大 1:1 复核下标与方/圆括号一致。
- errata：通读未发现需登记的新疑误；p937 偏好表达式引号照印为 (21.2.1)（与 §21.2 出现处一致，不登台账）。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 39 批 21-1（PDF 910–935 / 印刷 871–896，Ch.21 前半）· 第 21 章进度 1/3

- 产出 `markdown/2101-chapter21.md`（49,940 字节 / 441 行；`$$` 152 标记即 76 块全单行、tag 63 个＝(21.2.1)–(21.2.2)、(21.3.1)–(21.3.42)、(21.4.1a)–(21.4.6c)；注 1–5；`audit_md.py` PASS，覆盖 910–935）。
- 结构：章首 `## Chapter 21 Incentives and Insurance`；`###` 级 21.1 Insurance with recursive contracts、21.2 Basic environment、21.3 One-sided no commitment、21.4 A Lagrangian method；`####` 级 21.3.1 Self-enforcing contract、21.3.2 Recursive formulation and solution、21.3.3 Recursive computation of contract、21.3.4 Profits、21.3.5 P(v) is strictly concave and continuously differentiable、21.3.6 Many households、21.3.7 An example；粗体小标题 6 条（States where λ_s>0、States where λ_s=0、Contracts when v_0>w̄_1=v_aut、Summary of optimal contract、Strictly positive profits for v_0=v_aut、Contracts with P(v_0)=0）。
- 图 6 幅（均矢量绘制、无内嵌位图）：Figure 21.2.1（p913 双面板 a/b，环境 a/b 典型消费路径）、21.2.2（p913 单图 c，环境 c 典型消费路径）、21.3.1（p919，(c,w) 消费—承诺效用决定曲线）、21.3.2（p921，消费—禀赋折线）、21.3.3（p933，四面板 a/b/c/d 最优合约）、21.3.4（p934，多期 CDF 曲线）；`EDGE-CHECK: OK`（6 张，切字 0、灰带 0）。
- 批界：§21.5 起于 p936，归 21-2；p935 末段末句 "Thus, equations (21.4.4) and (21.4.6a) immediately show us that $c_t$" 在页底截断、续 p936，按铁律不录入本批成品；本批止于完整句 "$\alpha_t>0$ and $c_t>c_{t-1}$."。26 页全有文、无空白页、无表、无习题。
- 体例：粗体小标题段首 `**…**`；Lagrange 乘子 $\lambda_s,\mu,\alpha_t,\phi$；值函数 $P(v),P(w_s)$；状态集 $\mathcal S$；$R=\beta^{-1}=1+r$；$v_{\mathrm{aut}}$、$v_{\mathrm{pool}}$、$\bar y_s,\bar c_s,\bar w_s,\tilde c$；弯引号 “ ”、撇号直 `'`；注 1–5 就近跟段（注 1 含 ex ante 斜体）。
- 自查：注 1–5 双向匹配、tag 63 个、图引用 6 张全解析、`$$` 成对、CR=0、无三行式/无 `\[`/无 `&#x20;`/无 `***`；(21.3.25) 四行展开、(21.3.35b)、(21.4.2) Lagrangian、(21.3.28a/b)、(21.4.5) 经 300dpi 横条放大 1:1 复核下标与横杠一致。
- errata：通读未发现需登记的新疑误；p913 末段句首 "of consumption outcomes" 原书小写起头（疑漏词），照印保留、正文按句首大写处理，未单列台账条目。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 38 批 20-1（PDF 896–909 / 印刷 857–870，Ch.20 全章）· 第 20 章收官（1/1）

- 产出 `markdown/2001-chapter20.md`（22,233 字节 / 251 行；`$$` 80 标记即 40 块全单行、tag 33 个＝(20.2.1)–(20.2.20) 20 个＋(20.3.1)–(20.3.13) 13 个；注 1–5；`audit_md.py` PASS，覆盖 896–908）。
- 结构：章首 `## Chapter 20 Two Ramsey Problems Revisited`；`###` 级 20.1 Introduction、20.2 The Lucas-Stokey economy、20.3 Recursive formulation of AMSS model、20.4 Concluding remarks；`####` 级 20.2.1–20.2.8、20.3.1–20.3.4；Subproblem 1（Continuation Ramsey problem）、Subproblem 2（Ramsey problem）；Remark 5 条。
- 全批**无插图、无表、无习题**（p896–908 逐页 draw=0 img=0），故无裁图与 `EDGE-CHECK`；`images/chapter20/` 未建。
- 批界：§20.1 起于 p896 标题；p909/870 整页全白（墨量 0、文字层空），原书章末空白页照印不录；正文止于 p908/869；p910 起为 Ch.21。
- 体例：`**Remark:**` 粗体标签；序列向量箭头 $\vec x$；状态集 $\mathcal S$；twisted transition matrix $\check\Pi$；Lagrange 乘子 $\Phi_0,\Phi_1,\mu(s)$；弯引号 “ ”、撇号直 `'`；注 1–5 就近跟段；斜体 *same*、*ex ante* 照原书。
- 自查：13 个正文页词覆盖未命中项全为页缝断词残片；注 1–5 双向匹配、tag 33 个、`$$` 成对、无三行式/无 `\[`/无 `&#x20;`/无 `***`；(20.2.19) 两行式压单块、(20.3.8)(20.3.12) 分母 β 求和、(20.3.13) 分母无 β、twisted matrix 式经 300dpi 横条复核。
- errata 新增 2 条（照印未改）：§20.3.4 `V_x(x(s),x)` 第二自变量印作 $x$，对照 (20.3.11) 应为 $s$；§20.1 `Lucas Stokey` 缺连字符。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 37 批 19-1（PDF 878–895 / 印刷 839–856，Ch.19 全章）· 第 19 章收官（1/1）

- 产出 `markdown/1901-chapter19.md`（30,873 字节 / 404 行；`$$` 106 标记即 53 块全单行、tag 34 个＝章号式 27 个（(19.2.1)–(19.2.7)、(19.4.1)–(19.4.11)、(19.5.1)–(19.5.9)）＋习题局部式 7 个（Ex 19.1 (1)(2)(3)、Ex 19.2 (1)(2)(3)、Ex 19.3 (19.1)）；注 1–16；`audit_md.py` PASS，覆盖 878–894）。
- 结构：章首 `## Chapter 19 Dynamic Stackelberg Problems`；`###` 级 19.1 History dependence、19.2 The Stackelberg problem、19.3 Timing protocol、19.4 Recursive formulation、19.5 Large firm facing a competitive fringe、19.6 Concluding remarks、`### Exercises`；`####` 级 19.4.1 Two Bellman equations、19.4.2 Subproblem 1、19.4.3 Subproblem 2、19.4.4 Timing protocol、19.4.5 Time inconsistency、19.5.1 The competitive fringe、19.5.2 The large firm's problem、19.5.3 Numerical example；习题 Exercise 19.1、19.2 Markov perfect policy makers、19.3 Duopoly。标签：Definition、Remark（三段）、Subproblem 1/2、Condition A、Time inconsistency。
- 全批**无插图、无表、无二维码**（p878–894 逐页 draw=0 img=0），故无裁图与 `EDGE-CHECK`；`images/chapter19/` 未建。
- 批界：§19.1 起于 p878 标题；p895/856 整页全白（chars=0、draw=0、img=0），为原书章末空白页，照印不录；正文止于 p894/855；p896 起为 Ch.20。
- 体例：`**Definition:**`／`**Remark:**`／`**Subproblem 1:**`／`**Subproblem 2:**`／`**Condition A:**`／`**Time inconsistency:**` 粗体标签；序列向量箭头 $\vec a_t,\vec u_0,\vec x_0,\vec z_1$；习题题头 `#### Exercise 19.n 标题`（19.1 无题名只留编号）；小问 `**a.**　`；习题局部式号照印 `\tag{(n)}` 形态；弯引号 “ ”、撇号直 `'`；注 1–16 就近跟段；斜体术语 *forecasts*/*history*/*future*/*forward-looking*/*backward-looking*/*implementability constraints*/*time inconsistent* 等照原书。
- 自查：17 个正文页词覆盖未命中项全为页缝断词残片；注 1–16 双向匹配、tag 34 个、`$$` 成对、无三行式/无 `\[`/无 `&#x20;`/无 `***`；(19.5.6) 5×5 左右两矩阵＋$B$ 向量、p889 的 5×5 $R$ 矩阵、(19.5.1) 的 $\bar q_t$、(19.5.2) 的 $C_\epsilon\check\epsilon_{t+1}$ 下标抑音符均经 300dpi 横条放大 1:1 复核；首版误给 Ex 19.1 加副标题 "Random"，放大 p891 题头确认原书仅印 "Exercise 19.1" 无题名，已删除。
- errata 新增 2 条（照印未改）：§19.4.3 p845/PDF 884「costly to firm the followers' expectations」`firm` 疑为 `confirm`；Ex 19.3 c p855/PDF 894「ability to ac a monopolist」`ac` 疑为 `act as` 漏排。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 30 批 16-1（PDF 700–727 / 印刷 661–688，Ch.16 前半）· 第 16 章进度 1/4

- 产出 `markdown/1601-chapter16.md`（54,651 字节 / 595 行；`$$` 220 标记即 110 块全单行、tag 85 个（(16.2.1)–(16.2.18b)、(16.4.1)–(16.4.5)、(16.5.1)–(16.5.12)、(16.6.1)、(16.7.1)–(16.7.4)、(16.8.1)–(16.8.11b)、(16.9.1)–(16.9.5)、(16.10.1)–(16.10.4b)、(16.11.1)–(16.11.8c)）、注 1–6；`audit_md.py` PASS）。
- 结构：章首 `## Chapter 16 Optimal Taxation with Commitment`；`###` 级 16.1–16.11；`####` 级 16.2.1–16.2.3、16.5.1、16.5.2、16.8.1–16.8.3、16.11.1；Definition 四条（feasible allocation / price system / government policy / competitive equilibrium）＋Ramsey problem 定义；Proposition 1（稳态零资本税）、Proposition 2（ex ante 资本税围绕零波动）；Step 1–4 主元法流程；§16.11.1 证明梗概 Step 1–4 式 (16.11.2)–(16.11.8c)。
- 全批**无插图、无表、无二维码**（p700–727 逐页 `draw=0 img=0`），故无裁图与 `EDGE-CHECK`。
- 批界：§16.12 A stochastic economy without capital 起于 p728，归 16-2；本批止于 p727（印刷 688），28 页全有文、无空白页。
- 体例：`**Definition:**`／`**Proposition 1:**`／`**Proposition 2:**` 粗体标签；`*Step 1.*` 斜体；斜体术语 `*feasible allocation*`、`*price system*`、`*government policy*`、`*competitive equilibrium*`、`*Ramsey plan*`、`*Ramsey problem*`、`*ex ante*` 等照原书；$\mathbf S$ 状态集合作 `\mathbf S`；弯引号 “ ”、撇号直 `'`；注 1–6 就近跟段（注 6 带展示式，并入同一 blockquote）。
- 自查：28 页词覆盖未命中项全为页缝断词残片；Definition/Proposition/Step/注 1–6 双向匹配；f722 散文 $\bar\tau_{t+1}(s^t)$ 经 300dpi 横条复核确无 $k$ 上标，与式 (16.9.5) 的 $\bar\tau_{t+1}^k$ 区分照印。
- errata 新增 1 条（照印未改）：§16.1 p663/PDF 702「the model of Chari el al. delivers…」`el al.` 疑为 `et al.` 脱字母。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 31 批 16-2（PDF 728–755 / 印刷 689–716，Ch.16 中段）· 第 16 章进度 2/4

- 产出 `markdown/1602-chapter16.md`（63,377 字节 / 408 行；`$$` 118 标记即 59 块全单行、tag 44 个（(16.12.1)–(16.12.16)、(16.13.1a)(16.13.1b)、(16.14.1)–(16.14.3)、(16.15.1)–(16.15.15)）、注 7–19；`audit_md.py` PASS）。
- 结构：`###` 级 §16.12 A stochastic economy without capital、§16.13 Examples of labor tax smoothing、§16.14 Lessons for optimal debt policy、§16.15 Taxation without state-contingent debt；`####` 级 16.12.1 Computational strategy、16.12.2 More specialized computations、16.12.3 Time consistency、16.13.1–16.13.4、16.15.1–16.15.3；Definition 两条（time-consistent Ramsey plan / commitment 下 Ramsey plan 对照）＋Key outcome 一条；§16.13 三个税收平滑算例＋$b_0\neq0$ 的时间 0 特例；§16.15 无状态或有债务下的确定性偏好、随机偏好特例与 Example 3 重访。
- 全批**无插图、无表、无二维码**（p728–755 逐页 `draw=0 img=0`），故无裁图与 `EDGE-CHECK`。
- 批界：§16.16 Nominal debt as state-contingent real debt 起于 p756，归 16-3；本批止于 p755（印刷 716），28 页全有文、无空白页。
- 补录：首版漏录 p754 两段（两条 state-contingent-debt 经济对照、$\Phi=\Psi_0+\gamma_T$ 段）与 p755 一段（welfare and commitment 反思、credible government policy 定义），回 f754/f755 原页补齐后 audit 复跑 PASS；p755 未命中 7 词为页缝断词残片（distor/lections/ernment/liabili/nancial/representa/tionary），无漏段。
- 体例：沿用 16-1；`**Definition:**`／`**Key outcome:**` 粗体标签；弯引号 “ ”、撇号直 `'`；注 7–19 就近跟段（注 8 含 complete square 展示式，并入同一 blockquote）。
- errata 新增 2 条（照印未改）：§16.12.5 p691/PDF 730「invokation」疑为 `invocation`（k/c，300dpi 横条确认）；§16.15.4 p706/PDF 745「into the the net-of-interest」`the the` 衍字（300dpi 横条确认）。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 32 批 16-3（PDF 756–778 / 印刷 717–739，Ch.16 后段）· 第 16 章进度 3/4

- 产出 `markdown/1603-chapter16.md`（47,637 字节 / 411 行；`$$` 162 标记即 81 块全单行、tag 68 个（(16.16.1)–(16.16.20)、(16.17.1)–(16.17.5)、(16.18.1)–(16.18.17)、(16.19.1)–(16.19.4)）、注 20–26；`audit_md.py` PASS）。
- 结构：`###` 级 §16.16 Nominal debt as state-contingent real debt、§16.17 Relation to fiscal theories of the price level、§16.18 Zero tax on human capital、§16.19 Should all taxes be zero?；`####` 级 16.16.1 Setup and main ideas、16.16.2 Optimal taxation in a nonmonetary economy、16.16.3 Optimal policy in a corresponding monetary economy、16.16.4 Sticky prices、16.17.1 Budget constraint versus asset pricing equation、16.17.2 Disappearance of quantity theory?、16.17.3 Price level indeterminacy under interest rate peg、16.17.4 Monetary or fiscal theory of the price level?；Assumption 1（homothetic 偏好）／Assumption 2（非货币经济严格正负债）。
- 全批**无插图、无表、无二维码**（p756–777 逐页 `draw=0 img=0`），故无裁图与 `EDGE-CHECK`。
- 批界：§16.19 尾巴（`b=β/(β−1)g<0` 一段）溢到 p778 页顶，本批吸收；§16.20 Concluding remarks 起于 p778 标题，归 16-4。audit 覆盖按 756–777 跑，p778 的 §16.20 正文不在本批。
- 体例：aligned／cases 块整块收成一个物理行（audit 单行 $$ 成对）；`**Assumption 1/2:**` 粗体标签；*斜体* 用于 valuation equation、ad hoc、nominal、sign；弯引号 “ ”、撇号直 `'`；注 20–26 就近跟段（注 22 含两条同质性展示式，并入同一 blockquote）。
- errata 新增 1 条（照印未改）：注 20 p717/PDF 756「straightjacket」标准拼作 `straitjacket`，像素 1:1 横条确认原书印 `straightjacket`。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 33 批 16-4（PDF 778–797 / 印刷 739–758，Ch.16 收官）· 第 16 章收官（4/4）

- 产出 `markdown/1604-chapter16.md`（34,862 字节 / 351 行；`$$` 72 标记即 36 块全单行、tag 17 个（习题局部式号 (0)–(5)）、注 27；`audit_md.py` PASS，覆盖 778–794 有文页）。
- 结构：`###` 级 §16.20 Concluding remarks（五段散文：Chari-Christiano-Kehoe 1994、Domeij-Heathcote 2000、Aiyagari 1995、Golosov-Kocherlakota-Tsyvinski 2003、commitment/reputation 引向 chapter 27）＋`### Exercises` Exercise 16.1–16.13（13 题齐备）。
- 全批**无插图、无表、无二维码**，故无裁图与 `EDGE-CHECK`。
- 批界：§16.20 起于 p778 标题；p795/756、p797/758 为原书空白页（照印不录），p796/757 为 Part IV 扉页（不转录，篇扉页处置悬置待拍板）；p798 起为 Ch.17 Self-Insurance。
- 体例：习题题头 `#### Exercise 16.n 题名（出处）`；小问 `**a.**　`；习题局部式号照印保留 `\tag{(n)}`，不补章号；弯引号 “ ”、撇号直 `'`；注 27 就近跟段（blockquote，内含两条同质性展示式并入同一 blockquote）。
- 自查：三处易误读经 PIL 横条放大复核——Ex.16.7 资本税基为 $\tau_t^a(r_t+1-\delta)k_t$（“1” 为独立项，非 $r_{t+1}$）；Ex.16.8/16.9 预算约束方括号为 $[r_0(1-\tau_t^k)+1-\delta]k_0+b_0$；Ex.16.11 c、16.12 c 原书印 `equilbrium`（缺 i），16.12 另有 `wage rate rate` 衍字，均照印未改。
- errata 新增 5 行（照印未改）：Ex.16.11 c、16.12 c `equilbrium` 缺 i（2 行）；Ex.16.12 `rate rate` 衍字；Ex.16.11 e/f、16.12 e/f `budget budget` 衍字（4 处合并 1 行）；Ex.16.12 a 状态列举括号缺失/多出。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 34 批 17-1（PDF 798–823 / 印刷 759–784，Ch.17 Self-Insurance 收官）· 第 17 章收官（1/1）

- 产出 `markdown/1701-chapter17.md`（52,626 字节 / 505 行；`$$` 128 标记即 64 块全单行、tag 49 个＝章号式 41 个（(17.2.1)–(17.8.12)）＋习题局部式 8 个（Ex 17.4 (1)–(5)、Ex 17.5 (1)–(3)）、注 1–11；`audit_md.py` PASS，覆盖 798–822 有文页）。
- 结构：章首 `## Chapter 17 Self-Insurance`；`###` 级 17.1 Introduction、17.2 The consumer's environment、17.3 Nonstochastic endowment、17.4 Quadratic preferences、17.5 Stochastic endowment process: i.i.d. case、17.6 Stochastic endowment process: general case、17.7 Intuition、17.8 Endogenous labor supply、17.9 Concluding remarks；`####` 级 17.3.1 An ad hoc borrowing constraint: nonnegative assets、17.3.2 Example: periodic endowment process；`### A. Supermartingale convergence theorem`；`### Exercises` Exercise 17.1–17.5。Proposition 1（§17.3，带 Proof 收尾 `\blacksquare`）、Proposition 2（§17.6）、§17.8 裸 Proposition；Assumption A1–A4、A4′ 以散文表述（无独立 Assumption 标签块）。
- 全批**无插图、无表、无二维码**（p798–822 逐页 `draw=0 img=0`），故无裁图与 `EDGE-CHECK`；`images/chapter17/` 未建。
- 批界：§17.1 起于 p798 标题；p823/784 整页全白（墨量 0），为原书章末空白页，照印不录，已登 §7 台账闭环；p824 起为 Ch.18。
- 体例：习题题头 `#### Exercise 17.n 题名`（无题名的 17.1/17.2/17.3 只留编号）；小问 `**a.**　`；习题局部式号照印保留 `\tag{(n)}`，不补章号；弯引号 “ ”、撇号直 `'`；注 1–11 就近跟段（blockquote，段接展示式者注排展示式之后）；`**Proposition 1/2:**`／裸 `**Proposition:**`／`**Proof:**` 粗体标签；状态集 `\mathbf S`。
- 自查与写入侧纠错：首版漏写注 3、注 4 注块（回 p802 crops 核对原文后补齐）；脚注标记由上标 `$^{n}$` 改为裸方括号 `[n]`（audit 才认到标记）；注 5 移至 (17.4.1) 后、注 6 移至 (17.4.6) 尾巴段后、注 11 移回 §17.8 尾段（Chamberlain and Wilson 段）后、§17.9 标题前；(17.8.4) 连写 `c+hew=Y` 改为 `c+h e w=Y`；CR=0、`$$` 成对、tag/注双向匹配、无三行式残留。
- errata：本批未新增疑误条目；p815/776 式 (17.8.11) 左端 `V_1(A,h)` 经 300dpi 目视确认，其 h 与下文 $h_t$（劳动供给）一致，非排印错误，不登台账。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 35 批 18-1（PDF 824–851 / 印刷 785–812，Ch.18 前半）· 第 18 章进度 1/2

- 产出 `markdown/1801-chapter18.md`（51,424 字节 / 488 行；`$$` 110 标记即 55 块全单行、tag 30 个（(18.2.1)–(18.2.5)、(18.3.1a)–(18.3.1c)、(18.4.1)–(18.4.6)、(18.5.1)–(18.5.9)、(18.8.1)、(18.9.1)、(18.10.1)、(18.10.2)、(18.11.1)、(18.11.2)）、注 1–14；`audit_md.py` PASS，覆盖 824–851）。
- 结构：章首 `## Chapter 18 Incomplete Markets Models`；`###` 级 18.1 Introduction、18.2 A savings problem、18.3 Unification and further analysis、18.4 The nonstochastic savings problem when β(1+r)<1、18.5 Borrowing limits: natural and ad hoc、18.6 Average assets as a function of r、18.7 Computed examples、18.8 Several Bewley models、18.9 A model with capital and private IOUs、18.10 Private IOUs only、18.11 A model of seigniorage；`####` 级 18.2.1–18.2.6、18.5.1、18.5.2、18.8.1、18.10.1–18.10.4；Definition（Huggett 稳态均衡）＋Definition of Equilibrium（Aiyagari 稳态均衡）；Proposition 1（r=0 时最优规则独立于 φ，Proof 收尾 `\blacksquare`）、Proposition 2（含信贷均衡次优性）。
- 图 6 幅（均矢量绘制、无内嵌位图）：Figure 18.6.1（p840/801，需求资本与利率决定，$Ea(r)$、$F_K-\delta$ 曲线）、18.6.2（p841/802，φ 移动对 $Ea(r)$ 曲线影响）、18.6.3（p842/803，b=6/b=3 两条 $Ea(r)$，w=1）、18.7.1（p844/805，b=0、禀赋冲击不同方差的两条 $Ea(r)$，圆圈线高方差）、18.7.2（p844/805，b=3 时资本不变分布）、18.11.1（p851/812，为固定赤字 G 融资的两条稳态货币回报率）；数值图细刻度/细标签易漏检，放宽阈值或 PIL 直裁，逐张 1:1 目视四边；`EDGE-CHECK: OK`（6 张，切字 0、灰带 0）。
- 批界：§18.12 Exchange rate indeterminacy 起于 p852/813，归 18-2；本批止于 p851（印刷 812），28 页全有文、无空白页、无表、无习题。
- 体例：`**Definition:**`／`**Definition of Equilibrium:**`／`**Proposition 1/2:**`／`**Proof:**` 粗体标签；状态集 $\mathcal A$、转移矩阵 $\mathcal P$（1403 用 $\mathcal A$）；实数集 $\mathbb R$；弯引号 “ ”、撇号直 `'`；注 1–14 就近跟段（含标记段后、其展示式之后）；斜体术语 *ex ante*／*ex post*／*stationary distribution*／*natural debt limit*／*ad hoc*（仅 §18.4、§18.5.4 两处原书斜体，其余带引号/裸用为罗马体，已逐页目视区分）等照原书；注 9 的 Matlab 程序清单与 URL 写有界链接（`source_code` 下划线，已放大 p843 复核）；土耳其人名 `İmrohoroğlu` 三处照印。
- 自查：28 页词覆盖未命中项全为页缝断词残片与图内标签（最高 5 词/页，均 <10 告警线）；注 1–14 双向匹配、tag 30 个、图引用 6 张全解析、`$$` 成对、无三行式/无 `\(`；回渲染页目视复核 (18.5.4) 为方括号 `\min[b,\cdot]`、Proposition 1 的 $Ea(0;\phi)=Ea(0;0)-\phi$、(18.11.2) $\bar a=G/(-r)$ 等关键式。

### 2026-12-24 · 第 36 批 18-2（PDF 852–877 / 印刷 813–838，Ch.18 收官）· 第 18 章收官（2/2）

- 产出 `markdown/1802-chapter18.md`（48,837 字节 / 415 行；`$$` 96 标记即 48 块全单行、tag 23 个＝章号式 (18.12.1)–(18.15.9) 共 19 个＋习题局部式 (1)–(3) 共 6 个；注 15–25 共 11 条；`audit_md.py` PASS，覆盖 852–874）。
- 结构：章首 `## Chapter 18 Incomplete Markets Models`；`###` 级 18.12 Exchange rate indeterminacy、18.13 Interest on currency、18.14 Precautionary savings、18.15 Models with fluctuating aggregate variables、18.16 Concluding remarks、`### Exercises`；`####` 级 18.13.1 Explicit interest、18.13.2 The upper bound on $M/p$、18.13.3 A very special case、18.13.4 Implicit interest through deflation、18.15.1 Aiyagari's model again、18.15.2 Krusell and Smith's extension；Proposition 3（含息稳态均衡）、Proposition 4（利率上界）、Definition（递归竞争均衡）；习题 Exercise 18.1 Random discount factor (Bewley-Krusell-Smith)、18.2 Mobility costs (Bertola)、18.3 Unemployment、18.4 Asset insurance、18.5 Matching and job quality、18.6 Gluing stationary equilibria、18.7 Real bills。
- 批界：p852/813 页顶三段为 §18.11 未被 18-1 吸收的收尾尾巴（quantity theory／multiple stationary inflation rates／debt limit φ，含 Marcet-Sargent 1989、Bruno-Fischer 1990、Marimon-Sunder 1993、Bryant-Wallace 1984、Sargent-Velde 1995），按页顶吸收口径补入成品开头、无小节标题；§18.12 标题在 p852 页中下部。p875/836、p877/838 整页全白（墨量 0）照印不录；p876/837 为 Part V 扉页「Recursive Contracts」（墨量 457，目视确认）不录；正文止于 p874/835。
- 图：本批无新插图（仅 §18.13.2 引用既有 Figure 18.6.1）；`images/chapter18/` 6 张为 18-1 既有图，本批 md 图引用 0。
- 体例：习题题头 `#### Exercise 18.n 标题`；小问 `**a.**　正文`（粗体序号＋全角空格）；习题局部式号照印 `\tag{(1)}` 形态；注块 `> **[Note n]**　正文`、正文裸 `[n]` 就近归位，注 22、23 同挂一段两注块并列；行内 $\mathcal P$、$\mathcal A(r)$、$\tilde r$、$\bar a_i$、$Ea(r)$；弯引号 “ ”、撇号直 `'`。
- 自查：23 页词覆盖未命中项全为页缝断词残片（最高 6 词/页，p863，均 <10 告警线）；注 15–25 双向匹配、tag 23 个、图引用 0 张失败 0、`$$` 成对、无三行式/无 `\[`/无 `&#x20;`/无 `***`；纯 LF、无 CRCR、无临时路径/占位残留。回渲染页目视复核 p859 双 Euler 方程（$a_1^n$、$a_1^s$、$\bar w_1$、$E_0$）、(18.15.7a–d)（$z\alpha$、$z(1-\alpha)$ 前缀、$\lambda'=H(\lambda,z)$）。
- errata：`errata.md` 追加 10 条（均像素 1:1 确认、照印未改）：Note 15 `Fitgerald`（应 Fitzgerald）；Ex.18.6 题面 `consumer`（缺 s）、`supress`（suppress）、`where where` 叠词；c 问 `Hugget`（缺末 t，同题他处作 Huggett）、`funtion`（function）；e 问两处 `equilbrium`（缺 i）；f 问 `equliibrium`（i/e 错位）；Ex.18.7 b 问 `sp` 疑噪声/误排。转录中复核抓出两处照印偏差并已回改：c 问 `Hugget`、e 问第二处 `equilbrium`。
- errata：本批通读未发现需登记的原书疑误，照印保留。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 29 批 15-2（PDF 691 中段–698 / 印刷 652–659，Ch.15 收官）· 第 15 章收官

- 产出 `markdown/1502-chapter15.md`（15,993 字节 / 154 行；`$$` 32 标记即 16 块全单行、tag 0 个（习题内局部式不设编号）、无注；`audit_md.py` PASS）。
- 结构：§15.8 Concluding remarks（p691 中段–p693 顶部）＋`### Exercises`＋`#### Exercise 15.1–15.6`（p693–p698，题名均 `…, donated by Rodolfo Manuelli`；小问 `**a.**　` 全角空格；15.5 小问内 (i)(ii)(iii) 独立成段、段间空行）。
- 全批**无插图、无表、无二维码**（p691–698 逐页 `draw=0 img=0`），故无裁图与 `EDGE-CHECK`。
- 批界：15-1 已吸收 p691 页顶 §15.7.2 收尾段（式 15.7.13 收尾句），本批自 p691 的 `15.8. Concluding remarks` 标题起（页重、内容不重）；p699（印刷 660）整页全白（chars=0、draw=0、img=0），为原书章末空白页，照印不录，已登记 §7 台账闭环；p700 起为 Ch.16。
- 体例：两段 Romer (1990) 引语用弯引号 “ ”；`*business-stealing*` 斜体照原书；撇号直 `'`；习题内偏好/约束式为无编号展示式，不另设 `\tag`。
- 自查：6 道习题标题与 a–d 小问、15.5 的 (i)(ii)(iii) 逐项回 300dpi 页目视核对；8 个正文页词覆盖未命中项全为页缝断词残片（`erentiable`/`cation`/`erence` 类）与 15-1 已录的 §15.7.2 收尾段词，无漏句。
- errata：本批未新增疑误条目；`Benassy (1998)` 按文字层与渲染页同为 `Benassy`（无重音符号），照印不改。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 28 批 15-1（PDF 670–691 / 印刷 631–652，Ch.15 前半）

- 产出 `markdown/1501-chapter15.md`（43,319 字节 / 438 行；`$$` 158 标记即 79 块全单行、tag 61 个（(15.2.1)–(15.2.10)、(15.3.1)–(15.3.2)、(15.4.1)–(15.4.3)、(15.5.1)–(15.5.9)、(15.6.1)–(15.6.16)、(15.7.1a)–(15.7.13)）、注 1–7；`audit_md.py` PASS，`EDGE-CHECK` OK（1 张，切字 0、灰带 0））。
- 结构：章首 `## Chapter 15 Economic Growth`；`###` 级 15.1–15.7；`####` 级 15.2.1、15.5.1、15.5.2、15.6.1、15.6.2、15.7.1、15.7.2。
- 图 1 幅：Figure 15.6.1（p685/印刷 646，R–Ω 曲线图：点线 κR、实线 Ω_m(R)、虚线 Ω_s(R)；α=0.9, κ=0.3, L=1），矢量绘制无内嵌位图，行列投影测框线后 PIL 直裁，落 `images/chapter15/fig15-6-1-interest-rates.png`（922×734），1:1 复核轴标签/刻度/横轴标题完整、图注未入图。本批无表、无习题。
- 批界：计划 670–690 / 631–651 / 21 页；实测 §15.7.2 收尾段（式 15.7.13 收尾句）在 p691 页顶，§15.8 Concluding remarks 起于 p691 中段，按铁律把 p691 页顶尾巴并入 15-1，YAML `pdf_pages: 670-691`、`printed_pages: 631-652`；15-2 自 p691 的 15.8 标题起（页重、内容不重），p699 为章末空白页随 15-2。
- 体例：注 1–7 就近跟段（注 5 跨 p678–679 底，合并为一条）；Inada 条件首行 $F_1$ 极限下标按原书作 $K\to0$（15.2.4 下方 f' 两式仍用 $\hat K\to0$/$\hat K\to\infty$）；弯引号 “ ”、撇号直 `'`。
- 自查：22 页词覆盖未命中项全为页缝断词残片；p691 未命中 28 词全属下一批 §15.8 边界内容（预期）。
- errata 新增 1 条（照印未改）：§15.1 末段 `growth must asymptotically come to an halt`，冠词 `an` 疑应为 `a`。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 27 批 14-3（PDF 645–669 / 印刷 606–630，Ch.14 收官）

- 产出 `markdown/1403-chapter14.md`（44,309 字节 / 644 行；`$$` 168 标记即 84 块全单行；习题内局部编号式 (0)–(5)、(14.10)(14.11) 按 1104 口径写在式首、不设 `\tag`；注 52 与标题标记双向匹配；`audit_md.py` PASS，`EDGE-CHECK` OK（chapter14 全 11 张，切字 0、灰带 0））。
- 结构：§14.C.3 Reverse engineering a stochastic discount factor（p645 的 14.C.3 标题起，与 14-2 在 p645 一页重叠、内容不重）＋章末 Exercises 14.1–14.24（p649–669）。图 5 幅（14.C.1–14.C.5，全为矢量绘制、无内嵌位图；crop_figure.py 对灰框/横轴失灵，改用行列投影＋PIL 直裁，先出 1000 宽整页 view 估框、再出第一版裁切 view 目视、收紧后落成品，两张难点裁图 1:1 复核）。
- 批界：Ch.15 Economic Growth 起于 PDF p670，故 Ch.14 止于 p669（印刷 630）；p645 页顶 14.C.2 尾巴（(14.C.9a/b)、$A_z,C_z,e_z$、Note 51）已归 14-2，本批不重复录。
- 自查：24 道习题标题、5 张图引用、注 52 双向匹配；25 页词覆盖未命中项全为 p645 已并入 14-2 的 14.C.2 尾巴词、页缝断词残片与图内标签（`sample path` 等），无缺句。
- 工艺：14.21 b 文字层作 `desribed`，放大 1:1 目视实为 `described`，不登 errata；14.22 f/g 的 `given known and C_0` 照印。新增 errata 8 条（照印未改）：§14.C.3 衍 `variable`、Ex14.6 `autoregresssion`、Ex14.21 `conistent`、Ex14.21 式号跳号 (1)(3) 无 (2)、Ex14.21 b `would he` 语序、Ex14.22 f/g `given known and` 残缺、Ex14.24 $\eta_t(j)$ 第二项矩阵误作 $\alpha_z(j)$、Ex14.24 式 (14.11) 末项 $u_{t+j}$ 疑应为 $u_{t+1}$。
- 未做任何 git add/commit/push。

### 2026-12-24 · 第 26 批 14-2（PDF 614–645 / 印刷 575–606，Ch.14 中段）

- 产出 `markdown/1402-chapter14.md`（67,047 字节 / 686 行；`$$` 232 标记即 116 块全单行、tag 66 个（(14.8.1)–(14.8.11)、(14.9.1)–(14.9.3)、(14.10.1)–(14.10.10a/b)、(14.11.1)–(14.11.17)、(14.12.1)(14.12.2)、(14.13.1)–(14.13.4)、(14.A.1)–(14.A.4)、(14.C.1a/b)–(14.C.9a/b)）、注 24–51；`audit_md.py` PASS，`EDGE-CHECK` OK（6 张，切字 0、灰带 0））。
- 结构：`###` 级 14.8、14.9、14.10、14.11、14.12、14.13、14.14、附录 A Riesz representation theorem、附录 B Computing stochastic discount factors、附录 C A log normal bond pricing model；`####` 级 14.8.1–14.8.7、14.11.1 An application、14.11.2 Affine term structure of yields、14.12.1 Asset pricing in a nutshell、14.C.1 Slope of yield curve、14.C.2 Backus and Zin's stochastic discount factor。
- 图 2 幅（均矢量绘制、无内嵌位图）：Figure 14.8.1（p622，detection error pairs，空心圆/实线/虚线）、14.9.1（p625，costs of risk vs uncertainty）；裁框先行列投影测灰框线坐标再 PIL 直裁（连通域脚本对灰框失灵，首裁切边后改直裁）。本批无表；Figure 14.C.5（spectrum of log SDF）落在 14-3 区间。
- 批界：计划 614–644 / 575–605；实测 §14.C.2（Backus and Zin's SDF）跨到 p645 页顶，续 (14.C.9a)(14.C.9b)、$A_z$ 5×5 矩阵、$C_z$、$e_z$ 参数后才出现 14.C.3 标题；按铁律 3 把 p645 页顶尾巴并入 14-2，14-3 自 14.C.3 标题起（沿用 2-2/2-3 一页重叠先例，只改页区间、批号不变）。YAML `pdf_pages: 614-645`、`printed_pages: 575-606`。
- 体例：Lucas “Macroeconomic Priorities,” 2003 引语块独立斜体 blockquote，末行 `— “Macroeconomic Priorities,” 2003`；斜体术语按原书（risk/known/uncertainty/model misspecification/unknown/ex post/ex ante/robust/model uncertainty/deterministic/multiplier preferences/back-solving/exposures/expectations theory of the term structure 等）；正体 IR 作 `\mathbb{R}`，$\mathcal{N}(0,1)$。
- errata 新增 3 条：注 39 首词 `Constantindes` 缺 t（应为 Constantinides）；14.10 特征 1 `security j have given return processes`（have 疑为 having）；14.11.2 `functions functions` 衍字一个。均照印未改。
- 未做 git 操作。

### 2026-12-24 · 第 25 批 14-1（PDF 588–613 / 印刷 549–574，Ch.14 前半）

- 产出 `markdown/1401-chapter14.md`（54,136 字节 / 517 行；`$$` 156 标记即 78 块全单行、tag 60 个（(14.1.1)–(14.7.25)）、注 1–23；`audit_md.py` PASS，`EDGE-CHECK` OK（4 张，切字 0））。
- 结构：章首 `## Chapter 14 Asset Pricing Empirics`；`###` 级 14.1–14.7；`####` 级 14.5.1、14.5.2、14.7.1–14.7.3。
- 图 4 幅：Figure 14.6.1（p603，HJ 抛物线＋CRRA 叉号，轴 $E(m)/\sigma(m)$）、14.7.1（p609 上半，Plan A/B 早期/晚期不确定性树）、14.7.2（p609 下半，Plan C/D iid 与持久风险树）、14.7.3（p611，HJ 抛物线＋Epstein-Zin 圆圈＋CRRA 叉号）；表 3 张：Table 14.2.1（p591 风险溢价）、14.3.1（p591 收益均值/方差/协方差）、14.6.1（p605，$\mu=0.004952$、$\sigma_c=0.005050$）。
- 三处书页顺序纠正（对照 p602–p605 实物）：注 14 从 (14.6.7) 段后移到式 (14.6.9) 之后；Figure 14.6.1 从「plots」段后移到式 (14.6.9)＋注 14 之后（书页顶图先于说明段）；Table 14.6.1 从 (14.6.9) 后移到注 15 之后、「In conclusion」段之前。
- 体例：14.5.1/14.5.2/14.7.1–14.7.3 标题原书斜体；书中正体 IR 一律写作 `\mathbb{R}`；§14.6 的 `**Property:**` 块沿用先例粗体；编号清单两条 `**Effects of γ on …**`；正文弯引号 “ ”、撇号直 `'`。
- errata 新增 2 条：p594（印刷 555）注 4「high values of γ are unreasonable **is is** based on…」衍字一个 `is`；p612（印刷 573）注 22 首词「**Tallerini** interpreted…」疑为 Tallarini 拼写误（注 17 与 §14.7 正文的 `Tallarini` 拼写正确）。
- 未做 git 操作。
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
