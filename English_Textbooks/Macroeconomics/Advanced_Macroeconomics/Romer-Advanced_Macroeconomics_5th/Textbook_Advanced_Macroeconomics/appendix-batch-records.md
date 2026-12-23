# 逐批实测记录（罗默《高级宏观经济学》第5版）

> 作用域：本书全部批次的施工实测细节（字符数、图/式/注计数、QA 结论、照印疑误）。
> 页区间与止点以 `appendix-batches.md` 为唯一权威；本表只记实测，不重复页区间结论。
> 入口与当前批指针见 `agent.md` §4。

**已录批次记录（逐批回填；页区间仍以 `appendix-batches.md` 为唯一权威）**

#### 14-1 已录（2026-12-01）

- **PDF 页**：p734–p770（印刷 715–751，37 页）
- **内容**：REFERENCES 全批，A–Z 共 24 个字母段（无 Q、X），758 条书目；0 编号式、0 图 0 表 0 注
- **md**：`markdown/14-references.md` 127,740 B／1,575 行；止于 p770 页末
- **排版**：作者＋年份粗体、期刊/书名斜体、卷号正体、弯引号、页码 en dash；1 处网址改有界链接
- **文字层坑**：`‘‘`/`’’` 换回 `“`/`”`；页码与年份区间空格代 en dash（补 666 处）；行末断字 153 处（保留 `Consumption-Based` 1 处复合连字符）；`ﬂ` 连字 5 处归一；`˜`（Obstfeld URL）还原 `~`
- **照印疑误**：1 条（p747 / 728 Eberly-Rebelo-Vincent 2012 缺闭合引号）
- **QA**：`audit_md --pages 734-770 → PASS`；`PAGE-CHECK: OK (37 页, 缺 0, 白 0)`；页脚抽 p734/750/770 与 `PDF−19` 吻合
- **拼版**：`view\ref-01-pages-s.jpg`、`view\ref-02-pages-s.jpg`

#### 0-1

- **完成日**：2026-11-29
- **PDF 页**：p18–p19
- **实测细节**
  - Preface to the Fifth Edition，2 页 8 段，正文 5 578 字符（含 `#` 标题）
  - 图 0、编号式 0、脚注 0
  - `PAGE-CHECK: OK (2 页, 缺 0, 白 0)`
  - 页脚核 xvii / xviii（**前置罗马数字 = PDF − 1**，与正文的 −19 不是同一套偏移）
  - 照印疑误 2 条进 `errata.md`（`numeral methods`、`Obtsfeld`）
  - `audit_md.py` PASS（`[front]` 通过、`paren_math` 0、`[link]` 有界链接正常）
- 词覆盖 p18 未命中 3、p19 未命中 4，全为行尾断词残片（`bilization`/`pirical`/`portance`/`cerning`/`invalu`/`limita`/`sistencies`）

#### 0-2

- **完成日**：2026-11-29
- **PDF 页**：p20–p24
- **实测细节**
  - Introduction，5 页 23 段，正文 12 419 字符（含 `#` 标题）
  - 图 0、编号式 0、脚注 0
  - `PAGE-CHECK: OK (5 页, 缺 0, 白 0)`
  - 页脚核 1 / 5（= PDF − 19）与全书体检一致
  - 斜体 `*advanced*`、行内 `$q$`（q theory）照印
  - 3 处 em dash（`fluctuations—the year-to-year`、`stickiness—that is`、`probability—random variables…independence—is`）
- `audit_md.py` PASS（`$$` 0、`[link]` 正常）；词覆盖未命中 3+5+3+6+0，全为行尾断词残片；本批无新增照印疑误

#### 1-1

- **完成日**：2026-11-29
- **PDF 页**：p25–p28
- **实测细节**
  - 1.1 Some Basic Facts about Economic Growth（章题页同批），4 页 18 段，正文 11 728 字符
  - 图 0、编号式 0（本章编号式从 1.2 的 `(1.1)` 起）、脚注 3（Note 1 注 Maddison Project 与价格指数偏差；Note 2 注 Penn World Tables 与 `[www.rug.nl/ggdc/productivity/pwt](http://www.rug.nl/ggdc/productivity/pwt)`；Note 3 注 Solow–Swan 双源）
- `PAGE-CHECK: OK (4 页, 缺 0, 白 0)`
- 页脚核 6 / 9 / 10（= PDF − 19）
- **边界实核：p29 标题上方 0 块正文**（条带仅页眉，`crops\p29_top.jpg` 确认 1.2 标题紧接页码 10 之下），故 1-1 真正止于 p28 页末，p29 全属 1.2
- 斜体 `*growth miracles*`／`*growth disasters*`／`*endogenous technological progress*`
- 2 处成对 em dash（`moderate—with a brief but severe interruption in the mid-1990s—since then`）
- `1960–2014` 用 en dash、`Solow-Swan` 用 ASCII 连字符（均按像素）
- Lucas 引文弯引号 `“…”`
- `audit_md.py` PASS（`paren_math` 0、`[link]` 有界链接正常）
- 词覆盖 p25–p28 未命中 1/1/3/4，全为行尾断词残片（`parisons`/`distribu`/`differ`/`erwise`/`sequences`/`investi`/`nology`/`quires`/`technologi`）；
- 本批无新增照印疑误

#### 1-2

- **完成日**：2026-11-29
- **PDF 页**：p29–p34（上部）
- **实测细节**
  - 1.2 Assumptions 全节，6 页（末页止于 1.3 标题 y≈544pt 上方），34 段、正文 11 532 字符
  - 图 1（FIGURE 1.1，p31，600dpi 矢量 clip 600→2138×2080，`EDGE-CHECK: OK` + 四角 1:1 目视）、编号式 16 条（(1.1)–(1.16)）、脚注 5（Note 4 资本/希克斯中性、Note 5 `f'(·)` 记号、Note 6 Cobb–Douglas 下三种技术进步等价与 `Ã = A^{1−α}`、Note 7 离散时间、Note 8 指向 Problems 1.1/1.2）
- `PAGE-CHECK: OK (5 页, 缺 0, 白 0)`；三小标题 `Inputs and Output` / `Assumptions Concerning the Production Function` / `The Evolution of the Inputs into Production`；
- 破折号：`Cobb–Douglas`(3)、`Ramsey–Cass–Koopmans`(2)、`Solow–Swan` 为 en dash，`sub-Saharan`/`capital-augmenting`/`labor-augmenting`/`Hicks-neutral`/`mid-1990s` 为 ASCII 连字符；
- 6 处 em dash（`over time—there is…progress—only if`、`realistic—the world itself`、`a defect.（Even then, the simplification—by…setting—may be`、`model—that the saving rate`、`proportion directly—even though`）；
- 斜体 `*effective labor*`/`*labor-augmenting*`/`*Harrod-neutral*`/`*capital-augmenting*`/`*Hicks-neutral*`/`*intensive form*`/`*Inada conditions*`/`*growth rate*`/`*proportional rate of change*`/`*the growth rate of X*`/`*to the questions it is being used to address*`；
- `audit_md.py` PASS（tag 16、note 1–8 配对、fig 1 解析成功）
- 词覆盖 p29–p34 未命中 3/1/0/0/2/4 全为断词残片与 1.3 标题/running head（`Dynamics`、`characterize`）
- **顺带改正 1-1 已落盘 Note 3 的 `Solow-Swan` → `Solow–Swan`（像素核为 en dash）**

#### 1-3

- **完成日**：2026-11-29
- **PDF 页**：p34（下）–p37（上部）
- **实测细节**
  - 1.3 The Dynamics of the Model 全节，4 页（p34 自标题起、p37 止于 1.4 标题 y≈379pt），11 段、正文 4 464 字符
  - **两个黑体小标题** `The Dynamics of $k$`（p35）/ `The Balanced Growth Path`（p36 y≈466pt）
  - 图 2（FIGURE 1.2 p36 实际投资与持平投资、FIGURE 1.3 p37 相位图，均 600dpi 矢量 clip：1 780×1 096 / 2 144×1 556，`EDGE-CHECK: OK` + 1:1 半幅目视）
- 编号式 3 条（(1.17) 两行 aligned、(1.18) 两行 aligned、(1.19) 单行）
- 脚注 3（Note 9 AL 增长率、Note 10 k 初值为零、Note 11 平衡增长路径经验证据与 Jones 2002）
- `PAGE-CHECK: OK (4 页, 缺 0, 白 0)`
- 页脚核 16/17/18 == PDF−19
- 斜体 `*break-even investment*`/`*phase diagram*`/`*balanced growth path*`
- em dash 1 处（`balanced growth path—a situation`）
- 缩进实核：标题后首段顶格，图后首段（`Figure 1.2 plots…`、`Thus the Solow model implies…`）缩进
- `audit_md.py` PASS（tag 19、note 1–11 配对、fig 3）
- 词覆盖 p34–p37 未命中 2/1/3/8 全为断词残片与 1.4 正文

#### 1-4

- **完成日**：2026-11-29
- **PDF 页**：p37（下部）–p42
- **实测细节**：1.4 The Impact of a Change in the Saving Rate 全节，6 页（p37 y≈379pt 起–p42 页末）。14 段（含 2 个黑体小标题 `The Impact on Output`、`The Impact on Consumption`）、正文 8 596 字符、2 条编号式 (1.20)(1.21)、脚注 Note 12–13、3 幅图 FIGURE 1.4（p38 页顶）/1.5（p39 页顶，6 面板）/1.6（p42 页顶，3 面板）。
- **插图原版压住 1.4 首段**（FIGURE 1.4 在 p38 页顶、把首段切成两半），落盘把该段收成一整段、图紧随其后（已当面点明）。斜体实核：`*permanent*`、`*temporary*`、`*growth rate*`、`*level effect*`、`*growth effect*`（后两者是整短语斜体、不是单词斜体，初稿写错已改）、`*golden-rule*`（仅首次斜体，后文同词正体）。em dash 5 处（`break-even investment—more resources`、`capital—is more or less`、`δ—that is` 等）。
- 页眉页码实核 18/19/20/21/22/23 = PDF−19
- `PAGE-CHECK: OK (6 页, 缺 0, 白 0)`
- `audit_md.py` PASS（tag 21、note 1–13 配对、fig 6）
- 词覆盖 p37–p42 未命中均为断词残片

#### 1-5

- **完成日**：2026-11-29
- **PDF 页**：p43（标题下）–p46
- **实测细节**：1.5 Quantitative Implications 全节，4 页（书页 24–27）。13 段（含 2 个节内黑体小标题 `The Effect on Output in the Long Run`、`The Speed of Convergence`）、正文 10 315 字符、11 条编号式 (1.22)–(1.32)（(1.27) 三行 aligned、(1.32) 五行 aligned）、脚注 Note 14–18、**无插图**。斜体：`*implicit differentiation*`（注 14）、`*half-life*`（注 17）。
- 关键实核：p43 “are equal:”后挂 14 是**冒号**
- p43 “to obtain”后挂 15 无标点
- p45 “(see [1.19])”原书用方括号引用
- p46 数值句 0.04(5%)=0.2%、0.5(5%)=2.5% 逐字核
- (1.32) 首行带竖线取值、第三行复用 sf(k*)=(n+g+δ)k* 代换。页眉页码实核 24/27/28 = PDF−19
- `PAGE-CHECK: OK (4 页, 缺 0, 白 0)`
- `audit_md.py` PASS（tag 32、note 1–18 配对、fig 6、`$$` 64 成对）
- 词覆盖 p43–p46 未命中仅 deriva/stitute/totically 三处断词残片

#### 1-6

- **完成日**：2026-11-29
- **PDF 页**：p47（标题下）–p49（上部）
- **实测细节**
  - 1.6 The Solow Model and the Central Questions of Growth Theory 全节，3 页（书页 28–30，p49 与 1-7 共享）。14 段、8 660 字符、1 条编号式 (1.33)（两行 aligned）、脚注 Note 19、**无插图**。关键实核：正文两处“only”／“effectiveness of labor”按原书用弯引号 “ ”，与前批一致（全章 6 对）
  - `$e^{(\ln X)/\alpha_K}$`、`$X^{1/\alpha_K}$`、`$10^{1/\alpha_K}$` 三层上标嵌套逐字核
- Cobb–Douglas 用 en dash
- p49 末段止于 y462.7，其上 5 段全属 1.6（bounds 第 6 行已记实数 5）。页眉页码实核 28/29/30 = PDF−19
- `PAGE-CHECK: OK (2 页, 缺 0, 白 0)`
- `audit_md.py` PASS（tag 33、note 1–19 配对、fig 6、`$$` 66 成对）
- 词覆盖 p47 0 未命中、p48/p49 未命中均为断词残片（bution/contri/depreci/ferences/fectiveness/external）或 1.7 起始段词汇

#### 1-7

- **完成日**：2026-11-29
- **PDF 页**：p49（标题下）–p56（图注末）
- **实测细节**：1.7 Empirical Applications 全节，8 页（书页 30–37；p49 与 1-6 共享、p56 与 1-8 共享）。26 段（含 2 个黑体小标题 `Growth Accounting`、`Convergence`）、16 153 字符、7 条编号式 (1.34)–(1.40)、脚注 Note 20–21、3 幅图 FIGURE 1.7（p53 页顶，Baumol 原样本 16 国）/1.8（p54 页顶，DeLong 扩样本）/1.9（p56 页顶，1970–2014 全世界）。
- **边界修订**：1.7 正文止于 p55 页末 `Section 3.12`，而它引用的 FIGURE 1.9 排在 p56 页顶、1.8 标题 y0=305.5pt 之上（上方无正文段），故本节须延到 p56 图注末；1-8 自 p56 y≈305pt 起。
- 图版 600dpi 矢量 clip：fig1-7 (63.0,66.0,385.8,254.0)→2690×1567、fig1-8 (94.7,61.8,379.3,230.0)→2372×1402、fig1-9 (66.2,60.2,406.9,264.0)→2840×1699，`EDGE-CHECK: OK (9 张，切字 0)` + 四边 1:1 条带目视（纵轴名两行、末位刻度 7.6/11、横轴名括号年份齐全）。
- 式形实核：(1.35) 三段分式两行 aligned（第二行 `≡`）、(1.37)/(1.39)/(1.40) 大括号 `\left[\left(\frac{Y}{N}\right)_{i,1979}\right]` 带 `i,1979` 双下标与上标 `^{*}`、(1.38) 两行同号且第二行 `R^2=0.87,\qquad\text{s.e.e.}=0.15`、标准误用 `\underset{(0.094)}{0.995}` 排在系数下方。
- 斜体 `*Growth accounting*`（首现）、`*Solow residual*`（首现）、`*sample selection*`、`*measurement error*`、`*not identified*`、`*convergence scatterplot*`。
- **新增照印疑误 1 条**（p32 `has also been extensively to study` 脱 `used`，放大逐词核属原书，已进 `errata.md`）。页眉页码实核 30/31/32/33/34/35/36/37 = PDF−19
- `PAGE-CHECK: OK (8 页, 缺 0, 白 0)`
- `audit_md.py` PASS（tag 40、note 1–21 配对、fig 9、`$$` 80 成对）
- 目录批量 `BATCH: 3 个文件，FAIL 0`
- 词覆盖 p49–p56 未命中多为断词残片，p53 多出 12 项为图内国名（图内文字不入 md）、p56 32 项全为未录的 1.8 正文

#### 1-8

- **完成日**：2026-11-29
- **PDF 页**：p56（y≈305 起）–p64（上部）
- **实测细节**：1.8 The Environment and Economic Growth 全节，9 页（书页 37–45；p56 与 1-7 共享、p64 与 1-9 共享）。42 段（含 4 个黑体小标题 `Natural Resources and Land: A Baseline Case`、`An Illustrative Calculation`、`A Complication`、`Pollution`）、22 414 字符、11 条编号式 (1.41)–(1.51)、脚注 Note 22–25、**无插图**。
- **边界修订**：正文越过 p63 页末续到 p64 y199.6（`…types of pollution.`），原估 8 页 → 实为 9 页（印刷 37–45），1-8 止于 p64 的 `Problems` 标题墨迹 y≈231.0pt 上方，p64 与 1-9 共享。式形实核：(1.41) 两行（生产函数行＋`α>0, β>0, γ>0, α+β+γ<1.` 行）、(1.45) 两行（`lnY` 行＋
- `\quad+(1-α-β-γ)[lnA+lnL]` 行）、(1.49) 三行 aligned、(1.51) 三行 aligned（首行 `Drag ≡`、末行 `=\frac{βb+(β+γ)n}{1-α}.`）、(1.50) 单行 `\tilde{g}_{Y/L}^{bgp}=\frac{1}{1-α}(1-α-β-γ)g.`。
- **缩进实核（像素行左沿测量，正文左沿 ≈58.8–59.0pt、缩进首行 ≈69.6–71.0pt）**
  - 新建段首行缩进、式后接续句（`Here R denotes…`／`where $g_X$ denotes…`／`where $g_{Y/L}^{bgp}$ denotes…`／`Thus for the growth rate of $K$…`／`Thus, the growth drag is increasing…`）顶格
  - p60 `The “growth drag”…` 首行左沿 81.6pt（疑悬挂缩进，按普通段首缩进处理，不作 errata）。
- 弯引号仅 `“growth drag”` 1 对
- 金额按英文书口径留正文 `\$20 per ton`、`\$0.20`
- `Cobb–Douglas`／`Solow–Swan` 用 en dash、`policy-makers`／`slowest-growing` 用 ASCII 连字符
- em dash 14 处。页眉页码实核 37/38/39/40/41/42/43/44/45 = PDF−19
- `PAGE-CHECK: OK (9 页, 缺 0, 白 0)`
- `audit_md.py` PASS（tag 51、note 1–25 配对、fig 9、`$$` 102 成对）
- 目录批量 `BATCH: 3 个文件，FAIL 0`
- 词覆盖 p56–p64 未命中均为断词残片，p53 仍为图内国名 12 项，p64 未命中 `Describe`/`Sketch`/`Workers` 属未录的 Problems 1.2/1.3
- 本批无新增照印疑误

#### 1-9

- **完成日**：2026-11-29
- **PDF 页**：p64（y≈231 起）–p68
- **实测细节**：Problems 全节，5 页（书页 45–49；p64 与 1-8 共享）。17 题 **1.1–1.17**、小问 39 条（1.1 三、1.2 两、1.3 四、1.4 三、1.5 三、1.6 两、1.8 三、1.9 四、1.10 四、1.11 两、1.14 五、1.15 两、1.16 两；1.7/1.12/1.13/1.17 无小问）、正文 11 876 字符、**编号式 0、脚注 0、插图 0**。版式实核：题号与题名加粗 `**1.1. Basic properties of growth rates.**`（1.1/1.9/1.14 三题带题名，其余无）；
- 小问一律 `　(a) ` 行首全角空格、各自成段
- 1.14 (a)(b) 各有第二段（`　Show that…`、`　Show that…`）缩进
- 1.16 首小问 `(a)` 与题号同行照印。行内数学：`\dot{Z}(t)/Z(t)`、`\dot{X}(t)`、`\dot{A}(t)=\mu A(t)`、`\dot{J}(t)=sA(t)Y(t)-\delta J(t)` 全带点号照印
- `k^{*}`/`y^{*}`/`c^{*}` 上标星号、`\frac{1}{3}` 行内分式、`\overline{J}(t)`、`A^{\phi}`（`\phi=\alpha/(1-\alpha)`）、`F(\bullet)`。
- **体例异常新增 1 条**（p66 `Cobb-Douglas` 用 ASCII 连字符，全书其余为 `Cobb–Douglas` en dash，已 3× 放大核，进 `errata.md` §2）。页码实核 45/46/47/48/49 = PDF−19
- `PAGE-CHECK: OK (5 页, 缺 0, 白 0)`
- `audit_md.py` PASS（tag 51、note 1–25、fig 9、`$$` 102）
- 目录批量 `BATCH: 3 个文件，FAIL 0`
- 词覆盖 p64–p68 未命中均为断词残片（nently/simplic/itively/logical/produc/techno/tribute）

#### 2-1

- **完成日**：2026-11-29
- **PDF 页**：p69–p72（上部）
- **实测细节**：Chapter 2 章题页 + 章引言 3 段 + `Part A　The Ramsey–Cass–Koopmans Model` + `2.1 Assumptions`（黑体小标题 `Technology`/`Firms`/`Households`），4 页（书页 50–53；p72 与 2-2 共享）。
- 13 段（含 2 处承上式引句）、正文 5 725 字符（连标题/公式/注释合计 7 917 字符）、**编号式 3 条 (2.1)(2.2)(2.3)**、(2.2) 为积分式、(2.3) 为 CRRA 式（一条物理行内 `\quad` 并列三条件）、脚注 Note 1–4（Note 4 六行，位于 p72 页底）、**无插图**。
- 关键实核：p72 的 2.2 标题上方仅 1 段（2 行，末尾挂注 4），故 2-1 实为 4 页（原估 3 页）
- 页眉作 `INFINITE HORIZONS AND OVERLAPPING GENERATIONS`（与章题 `INFINITE-HORIZON AND OVERLAPPING-GENERATIONS` 不同形态，页眉不录）
- 注 4 中 `Equations (2.2)–(2.3) imply` 经 3× 放大确认为 en dash（文字层丢该字符，非脱字，不入 errata）
- 批号后新建 `02-chapter02.md` 并写入 YAML（pdf_pages 69-117 / printed_pages 50-98）

#### 2-2

- **完成日**：2026-11-29
- **PDF 页**：p72（y≈114）–p78（上部）
- **实测细节**：2.2 The Behavior of Households and Firms 全节，7 页（书页 53–59；p72 与 2-1 共享、p78 与 2-3 共享）。33 段、正文 9 600 字符、**编号式 21 条 (2.4)–(2.24)**、脚注 Note 5–9（Note 6 八行讲 no-Ponzi 条件的严格性、Note 7 十行讲 [2.18] 里“消去 dt”的非正式性、Note 9 三行给出 c(0) 的积分定式）、**无插图**。
- 4 个黑体小标题 `Firms`（MOS 与 (2.4)–(2.6)）、`Households' Budget Constraint`（(2.7)–(2.11) 含 no-Ponzi-game condition）、`Households' Maximization Problem`（(2.12)–(2.17) 含 (2.12)(2.13) 四行 aligned、Lagrangian）、`Household Behavior`（(2.18)–(2.24) Euler equation 与其离散化推导）。
- 关键实核：Note 5 作 `See Problem 1.9.`，与第 1 章 Problems 1.9（Factor payments in the Solow model）吻合，**不是**笔误；p78 页顶 running head 与真节标题同名不同位置

#### 2-3

- **完成日**：2026-11-29
- **PDF 页**：p78（y≈211）–p84（上部）
- **实测细节**：2.3 The Dynamics of the Economy 全节，7 页（书页 59–65；p78 与 2-2 共享、p84 与 2-4 共享）。18 段、正文 9 425 字符、2 式 (2.25)(2.26)、脚注 Note 10–11、**插图 5 幅**。
- 5 个黑体小标题 `The Dynamics of $c$`（(2.25) 与 FIG 2.1）、`The Dynamics of $k$`（(2.26) 与 FIG 2.2）、`The Phase Diagram`（FIG 2.3，含 k* < k_GR 的等价条件推导）、`The Initial Value of $c$`（FIG 2.4，轨迹 A/B/C/D/E/F）、`The Saddle Path`（FIG 2.5 + 用 (2.16) 排除上下两条发散路径）。
- 5 幅图均 `page.get_pixmap(clip=…, Matrix(600/72))` 直渲矢量（零增强、无白边、图注不入图），`EDGE-CHECK: OK (5 张，切字 0)`

#### 2-4

- **完成日**：2026-11-29
- **PDF 页**：p84（y≈155）–p85（上部）
- **实测细节**：2.4 Welfare 全节，2 页（书页 65–66；p84 与 2-3 共享、p85 与 2-5 共享）。4 段、正文约 3 000 字符、**0 编号式**（仅行内 `e^{f'(k(t))\Delta t}e^{-(n+g)\Delta t}\Delta c` 一处）、脚注 Note 12–13、**无插图**。正文脉络：first welfare theorem → 社会计划者问题（与个体家庭只差 w、r 由 k 的路径决定）→ 用「Δc 省下来投资再回报」的直观论证得计划者也须满足 (2.25)、且 (2.26) 反映技术必须遵守 → 排除负资本与 c→0 → 结论「均衡沿鞍道即最大化福利」。
- Note 12 讲 r、w 的变动在总量上相抵（*pecuniary externalities*）；Note 13 排在 **p85 页底**（marker 在 p85 页顶那一段），指向 calculus of variations 与 Blanchard–Fischer (1989)、Barro–Sala-i-Martin (2003)、Obstfeld (1992)、Acemoglu (2009 Ch.7）。**页数修订**：原估 1 页 → 实为 2 页

#### 2-5

- **完成日**：2026-11-29
- **PDF 页**：p85（y≈138）–p86（y≈355 上方）
- **实测细节**：2.5 The Balanced Growth Path 全节，2 页（书页 66–67；p85 与 2-4 共享、p86 与 2-6 共享）。5 段、正文约 3 800 字符、**0 编号式**、0 插图、无新脚注。
- 3 段块：`Properties of the Balanced Growth Path`（2 段：均衡态与 Solow 同构、增长动力结论不依赖储蓄率外生）、`The Social Optimum and the Golden-Rule Level of Capital`（3 段：为何 RCK 不可能停在黄金律之上、用 FIG 2.5 的相图看、g=0 时 ρ>n 的直观解释与 *modified golden-rule* 命名）。
- 关键实核：p86 页顶 running head 又印成下一节同名 `2.6 … 67`（真标题在 y≈355pt）；2.5 标题下紧跟黑体小标题，起读时勿丢。**页数修订**：原估 1 页 → 实为 2 页

#### 2-6

- **完成日**：2026-11-29
- **PDF 页**：p86（y≈355）–p91（y≈508 上方）
- **实测细节**：2.6 The Effects of a Fall in the Discount Rate 全节，6 页（书页 67–72；p86 与 2-5 共享、p91 与 2-7 共享）。8 段 + 14 式 (2.27)–(2.40)、注 14–17、**插图 2 幅**。3 个黑体小标题：`Qualitative Effects`（(2.25) 中 ρ 只进 ċ 不进 k̇ → ċ=0 右移、k* 上升；k 存量不可跳、c 可跳 → 跳到新鞍道 A 点；
- 与 Solow 储蓄率上升同构但储蓄率非常数）、`The Rate of Adjustment and the Slope of the Saddle Path`（在 (k*,c*) 附近一阶 Taylor：(2.27)(2.28) → 定义 c̃、k̃ → (2.29)(2.30) → (2.31) 因 ∂ċ/∂c=0 → (2.32) 三行 aligned 用 β≡ρ−n−(1−θ)g → 相除得增长率 (2.33)(2.34) → 令 μ=ċ̃/c̃ 得 (2.35)(2.36) → 二次式 (2.37) → 两根 (2.38)；
- 只有 μ₁<0 收敛，AA 正斜率、BB 负斜率；k(t)、c(t) 以 e^{μ₁t} 收敛）、`The Speed of Adjustment`（Cobb–Douglas 下 (2.39)(2.40) 给出 μ₁ 的参数表达式；α=1/3、ρ=4%、n=2%、g=1%、θ=1 时 μ₁≃−5.4%，而同样参数的 Solow 模型只有 2%/年，差别来自这里储蓄率随 k 变）。
- 2 图：FIGURE 2.6（ċ=0 右移、E→E′、A 点）与 FIGURE 2.7（线性化相图 AA/BB）。**页数修订**：原估 5 页 → 实为 6 页

#### 2-7

- **完成日**：2026-11-29
- **PDF 页**：p91（y=508.1）–p95（y≈519.5 上方）
- **实测细节**：2.7 The Effects of Government Purchases 全节，5 页（书页 72–76；p91 与 2-6 共享、p95 与 2-8 共享）。**13 段**（含 3 处跨页合并：p92 末段+p93 图后首句、p93 末段+p94 首句、p94 末段+p95 图后 3 行）、正文 8 614 字符、**2 式 (2.41)(2.42)**、注 18–19、**插图 2 幅**。
- 2 个黑体小标题：`Adding Government to the Model`（政府按每单位有效劳动 G(t) 购买产出 → 不影响私消费效用（可理解为纯公共消费或效用可加）、不影响未来产出（公共消费而非公共投资）→ 等额一次性税收、预算平衡，赤字融资推后第 13 章且不影响重要变量；投资=产出−私消费−政府购买 → **(2.41)** 运动方程（G 上升使 k̇=0 下移）；
- 家庭偏好不变、Euler 方程不依赖终身预算约束故仍成立，税进预算约束 → (2.15) 变为 **(2.42)** → 仍得 [2.16] 的 k 极限式）、`The Effects of Permanent and Temporary Changes in Government Purchases`（永久上升：ċ=0 不动、k̇=0 下移（FIG 2.8），c 跳降恰等于 ΔG、立即落到新 BGP，资本存量与实际利率不变；
- 直觉=永久增税永久降财富、且因永久而无重排消费时序的空间；对照「消费只随当期可支配收入」的旧做法（如 Solow 的 fraction 1−s）会挤出投资、利率上升；
- 临时上升：c 不跌满 ΔG（否则 G 回归时消费不连续上跳、边际效用不连续，可被预期即非最优），高 G 期由 (2.41)(G=G_H) 支配、回归后由 (2.41)(G=G_L)，Euler (2.25) 全程定 c 且 c 不可跳 → c 跳到使经济恰在 G 回归时落回旧鞍道的值（FIG 2.9：Panel (a) 长期、Panel (b) r(t) 与 t₀/t₁、Panel (c) 短命上升）；末段重申前瞻行为与机械规则的差别）。
- **页数修订**：原估 4 页 → 实为 5 页；**结构实核**：p93 页顶为 FIGURE 2.8（跨页段被图隔开须并段）、p95 页顶为 FIGURE 2.9（三面板 + 图注）+ 本节末段 3 行，Part B 扉页与 2.8 标题归 2-8

#### 2-8

- **完成日**：2026-11-29
- **PDF 页**：p95（y≈519.5）–p97（y≈223.9 上方）
- **实测细节**
  - 2.8 Assumptions 全节（含 `Part B　The Diamond Model` 篇扉页标题），3 页（书页 76–78；p95 与 2-7 共享、p97 与 2-9 共享）。**9 段**、正文 4 197 字符、**2 式 (2.43)(2.44)**、注 20、**0 插图**
  - **内容脉络**
    - ①为何转离散时间（人口有更替时离散更简单；两期寿命只是简化，真正关键的是「人口有 turnover」）→
    - ②$L_{t}$ 按 $L_{t}=(1+n)L_{t-1}$ 出生、每期两代人并存（$L_{t-1}=L_{t}/(1+n)$）、年轻时供给 1 单位劳动并在消费与储蓄间分配、年老只消费储蓄与利息 →
    - ③$C_{1t}$/$C_{2t}$ 与 $U_{t}$（依赖 $C_{1t}$ 与 $C_{2t+1}$）→ CRRA 效用 **(2.43)**（$\theta>0$、$\rho>-1$）→
    - ④因寿命有限，均衡增长不再需要 $\rho>n+(1-\theta)g$；$\rho>0$ 偏重第一期、$\rho<0$ 反转、$\rho>-1$ 保证第二期权重为正 →
    - ⑤生产侧与本篇前文同构（$Y_{t}=F(K_{t},A_{t}L_{t})$、Inada、$A_{t}=[1+g]A_{t-1}$、竞争市场、无折旧、$r_{t}=f'(k_{t})$、$w_{t}=f(k_{t})-k_{t}f'(k_{t})$、$K_{0}$ 由老人均分）→
    - ⑥第 0 期老人资本与年轻人劳动结合生产、老人消费资本收入与财富后退出、年轻人把 $w_{t}A_{t}$ 分作消费与储蓄、储蓄前移成下期资本 → **(2.44)** $K_{t+1}=(w_{t}A_{t}-C_{1t})L_{t}$ →
    - ⑦$t+1$ 期资本与下一代年轻人劳动结合，过程延续。
- **版式实核**
  - `Part B`（y≈519.5）与 `2.8`（y≈543.9）均为 15.9 加粗、两者之间无正文
  - 2.8 正文自 y≈572.1 起
  - 式后接续句顶格成段（`As before, this functional form…`、`The period t+1 capital stock…`）
  - Note 20（7 行）挂在 p96 首段末。**页数修订**：原估 2 页 → 实为 3 页

#### 2-9

- **完成日**：2026-11-29
- **PDF 页**：p97（y≈223.9）–p99（y≈442.9 上方）
- **实测细节**：2.9 Household Behavior 全节，3 页（书页 78–80；p97 与 2-8 共享、p99 与 2-10 共享）。**18 段**、正文 5 647 字符、**13 式 (2.45)–(2.57)**、注 0（Note 号仍止于 20）、**0 插图**。
- **内容脉络**
  - ①第二期消费 **(2.45)** $C_{2t+1}=(1+r_{t+1})(w_{t}A_{t}-C_{1t})$ →
  - ②移项得预算约束 **(2.46)**（终生消费现值 = 初始财富 0 + 终生劳动收入现值 $A_{t}w_{t}$）→
  - ③两种解法之一直觉法：把 $C_{1t}$ 减 $\Delta C$、多出的储蓄与利息使 $C_{2t+1}$ 增 $(1+r_{t+1})\Delta C$，现值不变，最优时成本与收益相等 →
  - ④边际效用 $C_{1t}^{-\theta}$、$[1/(1+\rho)]C_{2t+1}^{-\theta}$ → **(2.47)** → 消 $\Delta C$、乘 $C_{2t+1}^{\theta}$ 得 **(2.48)**，开 $1/\theta$ 次方得欧拉方程 **(2.49)**（对应 Ramsey 的 (2.22)）→
  - ⑤解法之二 Lagrangian **(2.50)** → 一阶条件 **(2.51)(2.52)** → 代入得 **(2.53)**，重排即 (2.49) →
  - ⑥用 (2.49)+(2.46) 求 $C_{1t}$：**(2.54)** → **(2.55)** → 定义储蓄率 $s(r)$ **(2.56)** → **(2.57)** $C_{1t}=[1-s(r_{t+1})]A_{t}w_{t}$ →
  - ⑦储蓄对 $r$ 的单调性：导数为 $[(1-\theta)/\theta](1+r)^{(1-2\theta)/\theta}$，$\theta<1$ 递增、$\theta>1$ 递减（替代效应 vs 收入效应），$\theta=1$（对数效用）时两效应抵消、储蓄率与 $r$ 无关。
- **版式实核**：偶数页左边距 69.5pt、奇数页 58.7pt，段首缩进 +12pt；`or`、`This implies`、`We can therefore rewrite (2.55) as` 均独立成段且顶格（式后接续语）。**页数修订**：原估 2 页 → 实为 3 页

#### 2-10

- **完成日**：2026-11-29
- **PDF 页**：p99（y≈442.9）–p106（y≈503.3 上方）
- **实测细节**：2.10 The Dynamics of the Economy 全节，8 页（书页 80–87；p99 与 2-9 共享、p106 与 2-11 共享）。
- **5 个黑体小标题**（`The Equation of Motion of k`、`The Evolution of k`、`Logarithmic Utility and Cobb–Douglas Production`、`The Speed of Convergence`、`The General Case`）、**35 段**、追加正文 15 199 字符、**11 式 (2.58)–(2.68)**、注 21–23、**插图 3 幅**（fig2-10 动力学 45°线、fig2-11 贴现率下降、fig2-12 四面板多 k\* / 趋零 / 双稳态 / 不确定）。
- **内容脉络**
  - (2.58) K\_{t+1}=s(r\_{t+1})A\_{t}w\_{t}L\_{t} →
  - (2.59)(2.60) 化为 k\_{t+1} 隐函数 →
  - 唯一的 k\* 且全局稳定（k\_0>k\* 逐步下移） →
  - 对数效用+Cobb–Douglas 得 (2.61) 线性化型动态 →
  - 贴现率下降使 k\_{t+1} 上移、k\* 单调升至新值 →
  - (2.62)(2.63)(2.64) 闭式 k\*、y\* →
  - (2.65)(2.66) 一阶线性化与 λ\^{t} 收敛 →
  - (2.67) λ=α（三行 aligned，tag 在块末） →
  - α=1/3 时每期走完 2/3 →
  - 一般情形 (2.68) 四因子分解 →
  - 图 2.12 (a)(b)(c)(d) 四种可能（多重 k\*、趋零、双稳态、k\_{a}–k\_{b} 区间三值即不确定性、self-fulfilling prophecies 与 sunspots） →
  - OLG 的代价：Inada 条件下 k\_{t+1}<k\_{t} 终将成立，故无界增长不可能，长期增长仍只能来自劳动效率。
- 版式实核：2.10 标题 p99 y≈442.9（15.9 加粗）
- p100 页顶 running head 仍印 2.10 同名标题，勿作节界
- p101 页顶 FIGURE 2.10、p102 页顶 FIGURE 2.11、p105 页顶 FIGURE 2.12（四面板整图不拆）
- 注 21/22 印在 p103 页底与 p104 页底，注 23 在 p106 页底
- `Cobb–Douglas` 用 en dash、`Cobb-Douglas` 无 ASCII 变体（与 p66 例外不同）

#### 2-11

- **完成日**：2026-11-29
- **PDF 页**：p106（y≈503.3）–p109（y≈120.0 上方）
- **实测细节**
  - 2.11 The Possibility of Dynamic Inefficiency 全节，4 页（书页 87–90；p106 与 2-10 共享、p109 与 2-12 共享）
  - **8 段**、追加 5 734 字符、**2 式 (2.69)(2.70)**、注 24、**插图 1 幅**（fig2-13 理论家的两条消费路径）。内容脉络：Diamond 与 Ramsey–Cass–Koopmans 平衡增长路径的唯一大差别在福利——后代效用不同、社会福利用什么权重是任意的，故分散均衡最大化福利无从谈起 → 最低标准是 Pareto 有效，而 Diamond 均衡未必满足：g=0、对数效用＋
- Cobb–Douglas 时 **(2.69)** 化简、(2.70) 得 f'(k\*)=α(1+n)(2+ρ)/(1−α)，α 足够小时 f'(k\*)<f'(k_GR)=n，即 k\* 超过黄金律水平 →
- 思想实验：社会计划者某期 t\_0 把 k 降到 k\_GR 并维持，当期消费 f(k\*)+(k\*−k\_GR)−nk\_GR 高于维持 k\* 的 f(k\*)−nk\*，其后每期 f(k\_GR)−nk\_GR 也更高（X 与 ⊙ 两条线） →
- 为何竞争市场也可能 Pareto 无效：标准结论要求**有限个主体**，而世代无穷让计划者能用「向年轻人征 1 单位转移给老年人」（每老年人得 1+n）的链条改善每一代，只要 MPK<n（资本超过黄金律）就比储蓄更有效 →
- 定名 *dynamic inefficiency*（Note 24 指向 Problem 2.20）。
- 版式实核：2.11 标题 p106 y≈503.3（15.9 加粗，其上 0 段）
- p107 起页顶即 2-10 末段续文
- p108 页顶即 FIGURE 2.13（含图内两行图例 X／⊙，图注 `FIGURE 2.13　How reducing k to the golden-rule level affects the path of consumption per worker` 在框外，图内图例不拆）
- p109 页顶 2.11 末段 3 行、其下 2.12 标题 y≈120.0
- 注 24 印在 p109 页底

#### 2-12

- **完成日**：2026-11-29
- **PDF 页**：p109（y≈120.0）–p110（y≈372.1 上方）
- **实测细节**：2.12 Government in the Diamond Model 全节，2 页（书页 90–91；p109 与 2-11 共享、p110 与 2-13 共享）。**6 段**（含式后顶格接续句 1 段）、追加 3 090 字符、**1 式 (2.71)**、注 25、**插图 1 幅**（fig2-14 政府购买永久增加的相图）。
- **内容脉络**
  - 在 Diamond 模型里引入政府——$G_t$ 为每单位有效劳动的政府购买、由对年轻人的一次性税融资 →
  - 税后劳动收入变为 $(1-\alpha)k_t^{\alpha}-G_t$，运动方程 (2.61) 改成 **(2.71)**，同一 $k_t$ 下 $k_{t+1}$ 下移 →
  - 永久增加 $G$ 使 $k_{t+1}$ 函数下移（图 2.14 实线 →
  - 虚线），$k^{*}$ 变小、$r$ 变高，与无限期模型方向相反（个体只活两期、第一期消费减少不到 1:1，而税只在第一期征，故储蓄下降） →
  - 暂时性 $G_L\to G_H$ 时，税后劳动收入只看当期 $k$ 与当期 $G$，知道 $G$ 会回落也不改变当期行为：$G$ 高时 $k$ 渐降、$r$ 渐升，$G$ 回到 $G_L$ 后 $k$ 渐回原水平（注 25 说明此结论不依赖对数效用）。
- 版式实核：2.12 标题 p109 y≈120.0（15.9 加粗，上方 1 段 3 行属 2.11）
- 式 (2.71) 在 p109 y≈273–289、tag 在 x368.2
- p110 页顶即 FIGURE 2.14（图注 `FIGURE 2.14　The effects of a permanent increase in government purchases` 在 y293.4；图内 $k_{t+1}$／$k_t$ 轴名、45°线、实线／虚线、$k^{*}_{NEW}$／$k^{*}_{OLD}$ 虚线竖线与三处箭头齐全）
- 2.12 末段跨 p109→p110 页断（`Thus during the time that government / purchases are high…`），为不拆段落，图版排在该段与注 25 之后
- 注 25 印在 p110 页底（5 行）
- Problems 标题 p110 y≈372.1

#### 2-13

- **完成日**：2026-11-29
- **PDF 页**：p110（y≈372.1）–p117 页末
- **实测细节**
  - Problems 章末习题全节，8 页（书页 91–98；p110 与 2-12 共享；p118 = 第 3 章章题页）。**21 题（2.1–2.21；原注「2.1–2.20」已改正）**、追加 19 745 字符、**0 编号式**、注 26（p115 页底，Diamond 与 Samuelson 模型对照说明）、**0 插图**（文字层与像素均无 FIGURE 2.15）。体例：题号加粗 `**2.N.**`、题名与题号一并加粗
  - 一级小问 `　(a)`
- 二级小问 `　　　(i)`（2.9d、2.10d、2.15d、2.17a/b、2.20a 共 14 项）；2.18 与 2.20 题内含多段正文（段首 `　`）。校验：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 142 成对 / tag 71 / 图 14 / 注 1–26）、目录批量 FAIL 0

#### 3-1

- **完成日**：2026-11-29
- **PDF 页**：p118–p121（y≈370）
- **实测细节**
  - 第 3 章章题页 + 章引言 + 3.1 Framework and Assumptions 全节，4 页（书页 99–102；p121 与 3-2 共享；**原估 3 页 p118–p120，3.1 末段延伸到 p121 故修正为 4 页**）。**章引言 5 段**（4 段在 p118，第 4 段跨页接 p119 首 3 行，第 5 段只在 p119）
  - `## 3.1` 标题 p119 y≈213.4
- **2 个黑体小标题** `Overview`（知识积累需独立 R&D 部门、为何取确定性生产函数、为何不建模随机性、turn to empirical work 并引入 shift parameter、两处简化：generalized Cobb–Douglas 与 s / a_L / a_K 外生且恒定）与 `Specifics`（四变量、连续时间、两个部门、a_L 与 a_K 严格在 0 与 1 之间、知识非竞争故两部门共用全 A、模型脱胎于 P. Romer 1990 / Grossman–Helpman 1991 / Aghion–Howitt 1992）；
- **编号式 4 条 (3.1)–(3.4)**（(3.1) 产出 `Y(t)=[(1-a_K)K(t)]^{\alpha}[A(t)(1-a_L)L(t)]^{1-\alpha}`、(3.2) 知识生产 `\dot{A}(t)=B[a_KK(t)]^{\beta}[a_LL(t)]^{\gamma}A(t)^{\theta}`（B>0、β≥0、γ≥0，θ 无限制）、(3.3) `\dot{K}(t)=sY(t)`、(3.4) `\dot{L}(t)=nL(t)`）；
- **注 1–2**（注 1 = Uzawa 1965 / Shell 1966,1967 / Phelps 1966b，p120 页底；注 2 = Solow 是参数空间边界——β、γ、a_K、a_L 全为 0 且 θ=1 时知识方程化为 `\dot{A}=BA`，p121 页底）；
- **0 插图**（本章 9 幅自 FIG 3.1 p122 起）。追加 9 664 字符。校验：`PAGE-CHECK: OK (4 页, 缺 0, 白 0)`、`audit_md` **PASS**（`$$` 8 成对 / tag 4 / 注 1–2 / 图 0；`[cover]` 未命中 6 词（continues、described、eliminate、equals、proportional、worker）经核全属 p121 的 3.2 标题下方内容，非漏段）、目录批量 FAIL 0

#### 3-2

- **完成日**：2026-11-29
- **PDF 页**：p121（y≈370.4）–p128（y≈176.6）
- **实测细节**
  - 3.2 The Model without Capital 全节，8 页（书页 102–109；p121 与 3-1 共享、p128 与 3-3 共享；**原估 7 页 p121–p127，3.2 末段跨到 p128 故修正为 8 页**）
  - **6 个黑体小标题**（`The Dynamics of Knowledge Accumulation`／`Case 1: $\theta<1$`／`Case 2: $\theta>1$`／`Case 3: $\theta=1$`／`The Importance of Returns to Scale to Produced Factors`／`The Importance of Population Growth`）
  - 追加 14 560 字符
  - **编号式 8 条 (3.5)–(3.12)**（(3.5) 产出、(3.6) 知识生产、(3.7) 两行 aligned（$g_A\equiv\dot{A}/A$ 与 $=Ba_L^{\gamma}L^{\gamma}A^{\theta-1}$，tag 在顶层末）、(3.8) $\dot{g}_A/g_A$、(3.9) $\dot{g}_A$ 的二次式、(3.10) $g_A^{*}=\gamma n/(1-\theta)$、(3.11)(3.12) $\theta=1$ 化简）
  - **注 3–4**（注 3 = Problem 3.1 指向，p124 页底；
- 注 4 = θ>1 与 θ=1,n>0 时 A 在有限时间爆炸（附 $A(t)=c_1/(c_2-t)^{1/(\theta-1)}$），p126 页底，按「注紧跟含标记段落」排在 (3.12) 后的「If population growth is positive…」段之后）、**插图 4 幅**（fig3-1/3-2/3-3/3-4，均取各页页顶矢量相图，600dpi 灰度 clip、零增强零加边，图注不入图）。
- 版式实核：**本章图一律排在页顶、图注在图下**，故图 3.1 排在 `Case 1` 小标题与「Figure 3.1 shows…」段之间、图 3.2 排在其被讨论的「To see why it does not…dotted arrow in Figure 3.2」段之后、图 3.3 排在注 3 之后、图 3.4 排在其被讨论的「The phase diagram is shown in Figure 3.4」段之后；4 幅均 1:1 分块目视（「$\dot{g}_A$／0／$g_A$／$g_A^{*}$／ln A／t／$t_0$」标签齐全）。
- **照印疑误 1 条**：p124 行内重复 (3.9) 时把括号内写成 `$[\dot{g}_A(t)]^{2}$`（印为 ġ，应为 g，照印待入 errata）。校验：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`、`EDGE-CHECK: OK (4 张，切字 0)`、单章 `audit_md` **PASS**（`$$` 24 成对 / tag 12 / 图 4 / 注 1–4；`[cover]` 未命中为断词碎片与 p128 的 3.3 未录正文，非漏段）、目录批量 FAIL 0、`PLAN: OK (128 行)`（3-1/3-2@102 共享页；新增 3-2/3-3@109）

#### 3-3

- **完成日**：2026-11-29
- **PDF 页**：p128（y≈176.6）–p133（y≈182.8）
- **实测细节**：3.3 The General Case 全节，6 页（书页 109–114；p128 与 3-2 共享、p133 与 3-4 共享；**原估 5 页 p128–p132，本节正文一直延伸到 p133 顶部故修正为 6 页**）。
- **黑体小标题 1 个**（`The Dynamics of Knowledge and Capital`）
- + **12pt 小节标题 2 个**（`Case 1: $\beta+\theta<1$`、`Case 2: $\beta+\theta=1$ and $n=0$`）
- 追加 8 339 字符
- **编号式 9 条 (3.13)–(3.21)**（(3.13) 资本积累 $\dot{K}$ 展开、(3.14) 两行 aligned（$g_K\equiv\dot{K}/K$ 与 $=c_K[A(t)L(t)/K(t)]^{1-\alpha}$）、(3.15)(3.17) 增长率之增长率、(3.16) $g_A=c_AK^{\beta}L^{\gamma}A^{\theta-1}$、(3.18)(3.19) 点 E 的两条件、(3.20) 代入消元、(3.21) $g_A^{*}=\frac{\beta+\gamma}{1-(\theta+\beta)}n$）
- **注 5–7**（注 5 = 图 3.6 按 $\theta<1$ 画故斜率为正（p129 页底）；
- 注 6 = Problem 3.4 详析储蓄率变动的影响（两行，p131 页底）；注 7 = Problem 3.5，p133 页底）、**插图 4 幅**（fig3-5/3-6/3-7/3-8，均取各页页顶矢量相图，600dpi 灰度 clip、零增强零加边，图注不入图）。
- 版式实核：**图一律排在页顶、图注在图下**，故图 3.5 排在「From (3.13)…it is rising.」段之后、图 3.6 排在注 5 之后（原书 p130 页顶，正文跨页被图隔开故收成一整段）、图 3.7 排在「…as shown in the figure.」段之后、图 3.8 排在注 6 之后
- `(g_A,g_K)` 原书两符号间无空格照印
- `45-degree line` 为 ASCII 连字符
- `semi-endogenous growth models`／`fully endogenous growth models` 整短语斜体
- 本批无新增照印疑误
- 校验：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`
- `EDGE-CHECK: OK (8 张，切字 0)`
- 单章 `audit_md` **PASS**（`$$` 42 成对 / tag 21 / 图 8 / 注 1–7；`[cover]` p133 未命中 41 词全属未录的 3.4 正文，p128 的 `genous`／`informa` 与 p129 `tially`、p130 `implica`、p132 `duction` 均为行尾断词残片）
- 目录批量 `BATCH: 5 文件 FAIL 0`
- `PLAN: OK (128 行)`（新增 3-3/3-4@114、3-4/3-5@121、3-5/3-6@132、3-6/3-7@137、3-7/3-8@142、3-8/3-9@144 六处共享页）

#### 3-4

- **完成日**：2026-11-29
- **PDF 页**：p133（y≈182.8）–p140（y≈115.7）
- **实测细节**
  - 3.4 The Nature of Knowledge and the Determinants of the Allocation of Resources to R&D 全节，8 页（书页 114–121；p133 与 3-3 共享、p140 与 3-5 共享；**原估 7 页 p133–p139，止点按 3.5 标题实测 y≈115.7 修正为 8 页**）
  - **12pt 小节标题 5 个**（`Overview`／`Support for Basic Scientific Research`／`Private Incentives for R&D and Innovation`／`Alternative Opportunities for Talented Individuals`／`Learning-by-Doing`）
  - 追加 20 382 字符
  - **编号式 6 条 (3.22)–(3.27)**（(3.22) $Y=K^{\alpha}[AL]^{1-\alpha}$、(3.23) $A=BK^{\phi}$ 含 $B>0,\phi>0$、(3.24) 代入后产量、(3.25) $\dot{K}=sB^{1-\alpha}K^{\alpha}K^{\phi(1-\alpha)}L^{1-\alpha}$、(3.26) $Y=bK$ 含 $b\equiv B^{1-\alpha}L^{1-\alpha}$、(3.27) $\dot{K}=sbK$）
  - **注 8–11**（注 9 为 6 行 pecuniary externalities 长注、注 11 为 8 行 Romer 1986 对照长注，均按「紧跟含标记段落」就近排，注 11 从 p140 页底移到 3.4 末段之后、3.5 标题之前）
  - **本节 0 插图**（p133–p140 `get_images()`=0、无 FIGURE 图注行）；
- 校验：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`、单章 audit PASS（`$$` 54 成对 / tag 27 / 图 8 / 注 1–11）、目录批量 `BATCH: 5 文件 FAIL 0`、`PLAN: OK (128 行，印刷 1–782)`；`[cover]` p140 未命中 29 词全属未录的 3.5 正文，p135–p139 余下未命中均为行尾断词残片（`Scienti`／`amples`／`equilib`／`erally`／`portant`／`expropria`／`accumula` 等）；
- 拼版缩览 `view/ch3-04-pages.jpg`（1480×1044，4×2）

#### 3-5

- **完成日**：2026-11-29
- **PDF 页**：p140（y≈115.7）–p151（y≈233.9）
- **实测细节**
  - 3.5 The Romer Model 全节，12 页（书页 121–132；p140 与 3-4 共享、p151 与 3-6 共享；**原估 11 页 p140–p150，止点按 3.6 标题实测 y≈233.9 修正为 12 页**）。**12pt 小节标题 6 个**（`Overview`／`The Ethier Production Function and the Returns to Knowledge Creation`／`The Rest of the Model`／`Solving the Model`／`Implications`／`Extensions`）
  - 追加 29 408 字符
  - **编号式 23 条 (3.28)–(3.50)**（(3.28) Ethier 生产函数
  - (3.29) 两行 aligned 化为 $A^{(1-\phi)/\phi}L_Y$
  - (3.30) 拉格朗日 $\mathcal{L}$（两处积分、大括号、指数 1/φ）
  - (3.31)(3.32) 一阶条件与需求曲线
  - (3.33) $L_A+L_Y=\bar{L}$
  - (3.34) $\dot{A}=BL_AA$
  - (3.35)(3.36) 效用与预算约束
  - (3.37) 自由进入条件
  - (3.38) $C\bar{L}=Y$
  - (3.39)(3.40) 利润与利率两式
  - (3.41)(3.42) R&D 现值与均衡条件（**三层分式，内层用 dfrac**）
  - (3.43)(3.44) $L_A$ 及其 max 截断
  - (3.45) 增长率 max 式
  - (3.46)–(3.48) $C(0)$／$U$ 积分／$U$ 解
  - (3.49)(3.50) 最优 $L_A^{OPT}$ 与 $L_A^{EQ}=(1-\phi)L_A^{OPT}$）
  - **注 12–22 共 11 条**（注 12 = 离散化替代式与 n.7 of Chapter 2（p142 页底）；注 14 按「段末接展示式」排在 (3.35) 之后；注 20、21 分别排在 (3.48)、(3.49) 之后；
- 注 17 含两处 $\lim_{t\to\infty}$ 行内式）、**本节 0 插图**（p140–p151 `get_images()`=0、无 FIGURE 图注行；`get_drawings` 偏高页 p147=32／p149=25 均为积分号/分式/大括号等数学绘图）；
- **照印疑误 1 条**：p147「right-hand side of (3.40)」按上下文应为 (3.44)，照印待入 errata。校验：`PAGE-CHECK: OK (12 页, 缺 0, 白 0)`、单章 audit **PASS**（`$$` 100 成对 / tag 50 / 图 8 / 注 1–22）、目录批量 `BATCH: 5 文件 FAIL 0`、`PLAN: OK (128 行，印刷 1–782)`；
- `[cover]` p151 未命中 23 词全属未录的 3.6 正文，p140–p150 余下未命中均为行尾断词残片（`havior`／`sources`／`bodying`／`ducing`／`rithmic`／`differentia`／`macroeco` 等）；
- 拼版缩览 `view/ch3-05-pages.jpg`（1500×1578，4×3）

#### 3-6

- **完成日**：2026-11-29
- **PDF 页**：p151（y≈233.9）–p156（y≈127.4）
- **实测细节**
  - 3.6 Empirical Application: Time-Series Tests of Endogenous Growth Models 全节，6 页（书页 132–137；p151 与 3-5 共享、p156 与 3-7 共享；**原计划 5 页，止点按 3.7 三行标题实测 y≈127.4 修正为 6 页**）。**12pt 小节标题 3 个**（`Are Growth Rates Stationary?`／`The Magnitudes and Correlates of Changes in Long-Run Growth`（两行）／`Discussion`）
  - 追加 13 385 字符
  - **编号式 6 条 (3.51)–(3.56)**（(3.51) $X_t=\alpha+\rho X_{t-1}+\varepsilon_t$、(3.52) $g_t=a+bt+e_t$、(3.53) 带 $\Delta g$ 滞后的 augmented Dickey-Fuller 回归（单行长式）、(3.54) $Y(t)/L(t)=b\,K(t)/L(t)$（两个分式）、(3.55) $g_{Y/L}(t)=g_K(t)-g_L(t)$、(3.56) $\dot{K}(t)/K(t)=sY(t)/K(t)-\delta$（两个分式））
  - **注 23–24 共 2 条**（注 23 p152 页底，说明 lagged $\Delta g_t$ 之有无即「augmented」与否；
- 注 24 p153 页底，$t$ 统计量/置信区间讨论，含「Section 4.4」）、**本节 0 插图**（p151–p156 `get_images()`=0、无 FIGURE 图注行；`get_drawings` p151=10／p152=10／p153=11／p154=13／p155=8／p156=8 均为积分号/分式/向量箭头类数学绘图）。
- 校验：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`
- 单章 audit **PASS**（`$$` 112 成对 / tag 56 / 图 8 / 注 1–24）
- 目录批量 `BATCH: 5 文件 FAIL 0`
- `PLAN: OK (128 行，印刷 1–782)`
- `[cover]` 未命中词全属行尾断词残片（`endoge`／`novations`／`plication`／`tionary`／`nonsta`／`pothesis`／`station`／`ternatively`／`tionarity`／`idence`／`terminants`／`dogenous`）与未录的 3.7 正文（p156 未命中 27 词，属正常）；
- 拼版缩览 `view/ch3-06-pages.jpg`（1112×1044，3×2）

#### 3-7

- **完成日**：2026-11-29
- **PDF 页**：p156（y≈127.4）–p161（y≈163.2）
- **实测细节**
  - 3.7 Empirical Application: Population Growth and Technological Change since 1 Million B.C. 全节，6 页（书页 137–142；p156 与 3-6 共享、p161 与 3-8 共享；**原计划 5 页，止点按 3.8 标题实测 y≈163.2 修正为 6 页**）
  - **12pt 小节标题 4 个**（`A Simple Model`／`Results`／`Discussion`／`Population Growth versus Growth in Income per Person over the Very Long Run`（两行））
  - 追加正文 13709 字符
  - **编号式 7 条 (3.57)–(3.63)**（(3.57) $Y(t)=T^{\alpha}[A(t)L(t)]^{1-\alpha}$、(3.58) $\dot{A}(t)=BL(t)A(t)^{\theta}$、(3.59) $\frac{Y(t)}{L(t)}=\bar{y}$、(3.60) 分式 $T^{\alpha}[A(t)L(t)]^{1-\alpha}/L(t)=\bar{y}$、(3.61) $L(t)=\left(\frac{1}{\bar{y}}\right)^{1/\alpha}A(t)^{(1-\alpha)/\alpha}T$（内层分式＋
- 上标指数）、(3.62) 两个分式 $\dot{L}(t)/L(t)=((1-\alpha)/\alpha)\dot{A}(t)/A(t)$、(3.63) 回归式两行 array（系数行＋括号标准误行，$R^2$／$D.W.$ 齐右））、**注 25–28 共 4 条**（注 25 p157 页底（$\psi=1-[(1-\theta)\alpha/(1-\alpha)]$ 的推导提示）；
- 注 26 p159 页底（Kremer 论澳大利亚为沙漠、Flinders Island 680 km²、3000 B.C. 人口灭绝）
- 注 27 p161 页底（图 3.9 最后两点在 1970 后偏离）
- 注 28 p161 页底（*unified growth theory* 文献：Robson and Kaplan 2003／Voigtländer and Voth 2013／Ashraf and Galor 2013／Galor 2005））、**插图 1 幅**（fig3-9-population-growth，p158 页顶人口规模-增长率散点图，600dpi 灰度 clip，窗口 100.3/64.4/373.0/237.7pt，2274×1445）。
- 版式实核：图 3.9 在 p158 页顶、图注在其下
- 正文被图隔开的「…improvements in technology lead / to higher population…」按不拆段原则收成一整段，图与图注排在该段之后（`### Results` 之前）
- $\bar{y}$ 经像素核为带横线（文字层丢失）
- `Eurasia-Africa`、`time-series`、`cross-section`、`one-third`、`one-half` 均 ASCII 连字符
- $n'(\bullet)$ 用 `\bullet`。校验：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`、`EDGE-CHECK: OK (9 张，切字 0；灰带告警 0 张)`、单章 `audit_md` **PASS**（`$$` 126 成对 / tag 63 / 图 9 / 注 1–28）、目录批量 `BATCH: 5 文件 FAIL 0`、`PLAN: OK (128 行，印刷 1–782)`（新增 3-6/3-7@137、3-7/3-8@142 共享页）；
- `[cover]` p161 未命中 16 词全属未录的 3.8 正文，p156–p160 余下未命中均为行尾断词残片（`dogenous`／`simplic`／`decreas`／`propor`／`subsis`／`extend`／`nology`／`tistically`／`continental`／`itively`／`technolog`／`atively`／`mographic`／`namics`／`ulation`）；拼版缩览 `view/ch3-07-pages.jpg`（1120×1050，3×2）

#### 3-8

- **完成日**：2026-11-29
- **PDF 页**：p161（y≈163.2）–p163（y≈253.5）
- **实测细节**：3.8 Models of Knowledge Accumulation and the Central Questions of Growth Theory 全节，3 页（书页 142–144；p161 与 3-7 共享、p163 与 3-9 共享；**原计划 2 页，止点按 Problems 标题实测 y≈253.5 修正为 3 页**）。
- **全节无 12pt 小节标题、0 插图、0 编号式**（p161–p163 `get_images()`=0、无 FIGURE 图注行、无 `(3.x)` 编号式；`get_drawings` p161=9／p162=10／p163=14 均为积分号/分式类数学绘图）、追加正文 5544 字符、**7 段**（第 1 段起于 p161 标题下、第 3 段跨 p161→p162、第 7 段跨 p162→p163）、**注 29 共 1 条**（p162 页底，Section 1.7 与 Problem 1.15 的 growth accounting 说明）。
- **内容脉络**
  - ①增长分析两个动机（生活水平随时间提高、各国差距）→
  - ②早期希望：知识积累模型可统一解释世界增长与跨国收入差 →
  - ③非竞争性反驳：知识可被他国使用，穷国只需读文献或建立尊重外资产权的可信制度，外资即会设厂雇廉价劳动、工资迅速追平 →
  - ④但产权保障不足不足以解释贫困（大量殖民地/当代国家外资可安心设厂仍未追平）→
  - ⑤「扩散非瞬时」也不成立：按 Solow 型估算所需扩散滞后「extremely long—on the order of a century or more」（破折号经像素核为 em dash）→
  - ⑥「不会用技术」这一反驳实则把差异归到别的要素，下一章处理 →
  - ⑦对世界增长而言知识积累相关性更强（增长核算的 residual 与内生增长研究的贡献），末段呼吁量化细化。
- 校验：`PAGE-CHECK: OK (3 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 126 成对 / tag 63 / 图 9 / 注 1–29）、目录批量 `BATCH: 5 文件 FAIL 0`、`PLAN: OK (128 行，印刷 1–782)`
- `[cover]` p163 未命中 11 词全属未录的 Problems 正文，p162 的 `endoge` 为行尾断词残片
- 拼版缩览 `view/ch3-08-pages.jpg`（1120×530，3×1）

#### 3-9

- **完成日**：2026-11-29
- **PDF 页**：p163（y≈253.5）–p167（页末）
- **实测细节**：Problems 章末习题全节，5 页（书页 144–148；p163 与 3-8 共享；Problems 15.9pt 标题起于 p163 y≈253.5，止于 p167 页末，p168 为第 4 章章题页不录）。**习题 3.1–3.15 共 15 题、0 编号式、0 插图、注 30 共 1 条**（p163–p167 `get_images()`=0；`get_drawings` p163=14／p164=12／p165=12／p166=12／p167=11 均为积分号/分式类数学绘图）、追加 12 620 字符。
- **体例实核**
  - 题号 `3.N.` 与题名同为加粗（pymupdf span 字体 `That-Bold` + 像素双核），题名**非斜体**
  - 一级小问行首 `　(a)`、二级小问 `　　(i)`（3.12 的 (a)(i) 同行排；3.12(c)(i)(ii)(iii)、3.13(b)(i)(ii)(iii)、3.14(b)(i)(ii) 独立成行）
  - 3.10 无题名、题号与 `(a)` 同行。**照印要点**：3.9 用 `$\delta w(t)/\phi$` 与 `$\phi\le\delta\le1$`
- 3.11 方程括号式 `[2.2]`／`[3.6]`／`[3.7]`、`$u(\bullet)$` 对数效用、`$a_L$` 劳动份额，末问 `$\rho$`／`$B$`／`$\phi$`／`$n$`／`$\theta$`
- 3.12 `equations (3.22)–(3.25)`、`(2.2)–(2.3)` 用 en dash，题内 `private` 斜体
- 3.13 两部门（消费/资本品）＋资本与土地，`$(B+g_P-\rho)/\theta\equiv g_C$` 用全等号，注 30 按「紧跟含标记段落」排在 (b) 主段之后、(b)(i) 之前
- 3.14 南北两区，`$y_i(t)\equiv Y_i(t)/[A_i(t)L_i(t)]$`、`($i=N,S$)`、`$k^{*}$`，末问 `$g=3\%$`；3.15 四组回归结果 (1)–(4) 连排、`$-2$` 负号入式，末句 `$t$-statistics` 斜体 t
- **照印疑误 0 条**。校验：`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 126 成对 / tag 63 / 图 9 / 注 1–30）、目录批量 `BATCH: 5 文件 FAIL 0`、`PLAN: OK (128 行，印刷 1–782)`；
- `[cover]` 未命中 8 词（`alyzed`／`lowing`／`search`／`titative`／`itively`／`ogenous`／`librium`／`produc`）全属行尾断词残片；拼版缩览 `view/ch3-09-pages.jpg`（1112×1044，3×2）

#### 4-1

- **完成日**：2026-11-29
- **PDF 页**：p168（章题页）–p174（y≈325.9）
- **实测细节**
  - 4.1 Extending the Solow Model to Include Human Capital 全节（含章题页与章引言 3 段），7 页（书页 149–155；p174 与 4-2 共享；**原计划 6 页 p168–p173，4.1 正文溢到 p174 修正为 7 页**）。**12pt 小节标题 3 个**（`Assumptions`／`Analyzing the Model`／`Students and Workers`）
  - **编号式 11 条 (4.1)–(4.11)**（(4.1) $Y=K^{\alpha}[AH]^{1-\alpha}$
  - (4.2) $\dot{K}=sY-\delta K$
  - (4.3) $\dot{A}=gA$
  - (4.4) $H=LG(E)$
  - (4.5) $\dot{L}=nL$
  - (4.6) $G(E)=e^{\phi E},\ \phi>0$
  - (4.7) 两行 aligned $\dot{k}$
  - (4.8)(4.9) 各三行 aligned 含 $\int_{\tau=0}^{T}$／$\int_{\tau=E}^{T}$ 与 $\frac{}{}$ 末行
  - (4.10) 双分式
  - (4.11) $\left(\frac{Y}{N}\right)^{*}$ 加三大因子分式）
  - **注 1–3**（注 1 Jones–Vollrath 2013 Ch.3（p169 页底）；注 2 (4.4) 的 raw labor／human capital 拆分（p170 页底）；
- 注 3 Problem 4.1 的 golden-rule 教育水平（p173 页底，紧跟含标记段落「We saw above …in the long run.[3]」之后；注 2 因所在段落以冒号引 (4.5)，按「段末接展示式」排在 (4.5) 之后、下一段之前；注 1 排在 4.1 首段之后、`### Assumptions` 之前）、**0 插图**（p168–p174 `get_images()`=0、无 FIGURE 行；
- `get_drawings` 为积分号/分式类数学绘图）。版式实核：`Ramsey–Cass–Koopmans` 为 en dash（像素核，`cross-country` 为 ASCII 连字符）；`Cobb–Douglas` 为 **en dash**（4-1 曾 6× 目视判为 ASCII 连字符，属误判；
- 4-2 以「字间空隙内墨迹宽度」复核更正：Cobb 与 Douglas 之间墨迹 17px，而同页 `cross-country` 的连字符墨迹仅 ~9px，8× 三联对比 p169/p171/p174 三处完全一致）
- p171 页顶首行 x0=58.7 为 p170 段落续行（照印不拆段）、p173 页顶首行同为续行、p174 页顶为 p173 段末续句
- `$\dot{K}$`／`$\dot{k}$` 等 dot 均由像素补（文字层丢失）
- `$G(\bullet)$`、`$G'(\bullet)>0$`、`$G''(\bullet)<0$` 用 `\bullet`
- `E=E_0`／`t_0+E_1` 下标照印。校验：`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 22 成对 / tag 11 / 图 0 / 注 1–3）、`[cover]` p174 未命中 18 词属未录的 4.2 正文、余为行尾断词残片（`fidence`／`immedi`／`proaches`／`infrastruc`／`location`／`portance`／`cation`／`selves`／`ferent`／`sumptions`／`individ`）
- 拼版缩览 `view/ch4-01-pages.jpg`（1112×1562，3×3）

#### 4-2

- **完成日**：2026-11-29
- **PDF 页**：p174（y≈325.9）–p181（y≈146.3）
- **实测细节**：4.2 Empirical Application: Accounting for Cross-Country Income Differences 全节（含 `Procedure`／`Data and Basic Results`／`More Detailed Examinations of Human Capital`／`More Detailed Examinations of Physical Capital` 四个 12pt 小节），8 页（书页 155–162；p174 与 4-1 共享、p181 与 4-3 共享）。
- **编号式 5 条 (4.12)–(4.16)**（(4.12) $Y_i=K_i^{\alpha}(A_iH_i)^{1-\alpha}$（式末带逗号）、(4.13) 三个 $\ln\frac{}{}$、(4.14) 两行 aligned（$\left(\alpha\ln\frac{K_i}{L_i}-\alpha\ln\frac{Y_i}{L_i}\right)$ 折行）、(4.15) 单行、(4.16) 三分式连乘且第三因子含 $\dfrac{P_N}{P_T}Q_N+Q_T$ 嵌套）
- **注 4（p177 页底，紧跟 4.2 第 4 小节首段末「importance of the residual.[4]」之后）、注 5（p180 页底，紧跟「$P_T$ and $P_T^*$ are equal.[5]」段末）**
- **0 插图**。
- 版式实核：p174 页底 `Cobb–Douglas` 为 **en dash**（Cobb 与 Douglas 之间空隙内墨迹 17px、字距 3.97pt，与 p169/p171 三处完全一致；同页 `cross-country` 的连字符墨迹仅 ~9px 作对照）
- `Balassa-Samuelson effect` 斜体 + ASCII 连字符（文字层保留连字符字符，与 `cross-country` 同类）
- 「countries—which」「and—since … small—almost」为 **em dash**
- `[4.13]` 方括号照印
- p176／p178 页顶首行 x0=69.5 但语义是上页句子的续句 → 按不拆段处理（同 4-1 对 p174 页顶的判法）
- p181 页顶为 4.2 末段续句，止于 4.3 标题 y≈146.3。**新增 errata 3 条**（p174「Two leading examples accounting-style …」脱 `of`；p177「It turns out, however, the treatment …」脱 `that`；p178「systemically lower」应为 systematically）。
- 校验：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 32 成对 / tag 16 / 图 0 / 注 1–5）、`[cover]` 未命中均为行尾断词残片 + p181 未录的 4.3 正文（44 词，属正常）
- 目录批量 `BATCH: 6 个文件，FAIL 0`
- 拼版缩览 `view/ch4-02-pages.jpg`（1112×1610，3×3）

#### 4-3

- **完成日**：2026-11-29
- **PDF 页**：p181（y≈146.3）–p183（y≈68.7）
- **实测细节**
  - 4.3 Social Infrastructure 全节，3 页（书页 162–164；p181 与 4-2 共享、p183 与 4-4 共享）
  - **8 段、0 编号式、0 插图**、注 6–7、无 12pt 小节标题。内容：前节只交代了物质/人力资本与残差三项，本节追问其**决定因素**——Hall and Jones 的 `social infrastructure`（使私人回报与社会回报一致化的制度与政策）；两类活动（投资类：储蓄、教育、R&D 因税负/征收/犯罪/外部性而私人回报低于社会回报；当期受益类：production 与 diversion=rent-seeking，后者社会回报按定义为零）；
- 寻租远不止犯罪/游说/滥诉——价格歧视、绩效文档、剪优惠券、锁车、赶早买票都含租金攫取，故发达国家的寻租占比也不小、欠发达国家更高
- 社会基础设施三组（财政政策／私人决策所处的环境（治安、合同执行、竞争与自由贸易）／政府自身的寻租（征收、索贿、按游说派发好处））
- 「坏的社会基础设施」形态（斯大林式计划、`“kleptocracy”`、近无政府）。版式实核：p181 页顶首行 x0=58.7 是 4.2 末段续句（已录，未重复）
- p182 页顶首行 x0=69.5 但语义接 p181 的 `Indeed, such everyday` → 按不拆段处理
- `*social infrastructure*`、`*rent-seeking*` 斜体
- `“kleptocracy”—an economy` 的破折号为 **em dash**（文字层丢失，逐字核像素确认）
- `R&D` 照印
- 本批无新增照印疑误。校验：`PAGE-CHECK: OK (3 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 32 成对 / tag 16 / 图 0 / 注 1–7）
- `[cover]` p183 未命中 41 词全属未录的 4.4 正文、p181/p182 余下为行尾断词残片（`produc`／`activi`／`govern`／`structure`）
- 目录批量 `BATCH: 6 个文件，FAIL 0`；拼版缩览 `view/ch4-03-pages.jpg`（1112×542，3×1）

#### 4-4

- **完成日**：2026-11-29
- **PDF 页**：p183（y≈68.7）–p188（y≈396.2）
- **实测细节**：4.4 Empirical Application: Social Infrastructure and Cross-Country Income Differences 全节（含 `A Regression Framework`／`Implementation and Results`／`Natural Experiments` 三个 12pt 小节），6 页（书页 164–169；p183 与 4-3 共享、p188 与 4-5 共享）。
- **编号式 4 条 (4.17)–(4.20)**（(4.17)(4.19) 单行带大括号、(4.18)(4.20) 两行 aligned 且第二行以 `≡` 起）、**注 8（p184 页底）、9（p185 页底）、10（p186 页底）、11（p187 页底）、12（p188 页底，排在 4.4 末段之后、4.5 标题之前）**、**0 插图**。
- 记号实核（4× 逐字母）：拟合值尖帽 `\hat{SI}`、测量值波浪号 `\widetilde{SI}`、真值星号 `SI^*`
- (4.18) 的拟合值下标印作斜体 `l`（他处为 `i`），已入 errata
- p185「the second problem—how to estimate (4.17)—is…」两处破折号经像素实测为 **em dash**（字符间隙 6.96pt，与 p182 em dash 的 7.0pt 一致；en dash 为 3.9pt、ASCII 连字符 ~2.2pt）
- p188「about 2½ times larger」印为上标分数，录作 `$2^{\frac{1}{2}}$`。校验：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 40 成对 / tag 20 / 图 0 / 注 1–12）、`[cover]` p188 未命中 18 词全属未录的 4.5 开头（余为行尾断词残片）
- 目录批量 `BATCH: 6 个文件，FAIL 0`
- `PLAN: OK（128 行，印刷 1–782）`
- 拼版缩览 `view/ch4-04-pages.jpg`（1112×1044，3×2）

#### 4-5

- **完成日**：2026-11-29
- **PDF 页**：p188（y≈396.2）–p197（y≈366.4）
- **实测细节**
  - 4.5 Beyond Social Infrastructure 全节（含 `Looking within Social Infrastructure`／`The Determinants of Social Infrastructure`／`Other Sources of Cross-Country Income Differences`／`Empirical Application: Geography, Colonialism, and Economic Development`／`Conclusion: “Five Papers in Fifteen Minutes”` 五个 12pt 小节
  - ），10 页（书页 169–178；p188 与 4-4 共享、p197 与 4-6 共享）。
- **0 编号式、1 插图**（FIGURE 4.1 `Geography and income`，Bloom and Sachs 1998 授权，柱状图：纬度带 vs GDP per capita，含 North/South 分区虚线）、**注 13–16**（13 p190 页底 Shleifer-Vishny／Parente-Prescott；14 p196 页底 AJR 2012 回应；15 p196 页底 geography vs institutions 四篇；16 p197 页底「five papers」自嘲注，排在 4.5 结论之后、4.6 标题之前）。
- 裁图实核：矢量 clip 600dpi 灰度，窗口 x99–374.5 / y64.65–298.65pt（左含竖排 `GDP per capita`、下含 `Latitude`，图注 `FIGURE 4.1` 不入图），四边留白 6.1 / 3.5 / 6.8 / 6.0pt，`EDGE-CHECK: OK`（切字 0、灰带 0）。破折号四组（“policies”—defined、power—are、important—and、differences—Klenow、on—whether）经空格跨度实测 6.9–7.0pt，与 p182／p185 em dash 一致
- `*only*` 为斜体（pymupdf flags 核）。校验：`PAGE-CHECK: OK (10 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 40 成对 / tag 20 / 图 1 解析 0 失败 / 注 1–16）、`[cover]` p197 未命中词全属未录的 4.6 正文，其余为行尾断词残片
- 目录批量 `BATCH: 6 个文件，FAIL 0`
- 拼版缩览 `view/ch4-05-pages.jpg`（1112×2080，3×4）

#### 4-6

- **完成日**：2026-11-29
- **PDF 页**：p197（y≈366.4）–p202（y≈360.7）
- **实测细节**：4.6 Differences in Growth Rates 全节（含 `Convergence to Balanced Growth Paths`／`Changes in Fundamentals`／`Growth Miracles and Disasters` 三个 12pt 小节），6 页（书页 178–183；p197 与 4.5 共享、p202 与 Problems 共享）。
- **0 插图、编号式 (4.21)–(4.26) 六条**（(4.21) 分式；(4.22)(4.23)(4.24) 单行；(4.25) 三行 `aligned` 且原页 tag 落在第 2 行；(4.26) 两行 `aligned`，第 2 行以 `+` 起、含 `\int_{\tau=0}^{T}` 与 `\dot{k}_i^*(\tau)`）、**注 16–17**（16 在 p197 页底、已在 4-5 入账；17 在 p201 页底，东德对照）。
- 斜体仅三处 prose：`*unconditional convergence*`、`*conditional convergence:*`（原页冒号在斜体内）、`*only*`（4-5 已录）。破折号四组（fundamentals—saving／diversion—are／1800—mainly／Canada—are）经词间距实测 6.96–6.98pt，判 em dash；`rent-seeking`／`well-being`／`cross-country` 为 ASCII 连字符。
- 缩进按行首 x0 实测校正：`(As in our earlier models…` 与 `To interpret this expression…` 两段为**式后续句**（x0=69.5，顶格），其余新段 x0=81.4/70.7（加 `　`）。校验：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 52 成对 / tag 26 / 图 1 / 注 1–17）、目录批量 `FAIL 0`、`PLAN: OK`；拼版缩览 `view/ch4-06-pages.jpg`（1112×1044，3×2）

#### 4-7

- **完成日**：2026-11-29
- **PDF 页**：p202（y≈360.7）–p206（页末 y≈557.3）
- **实测细节**
  - Problems 章末习题（4.1–4.12，12 题），5 页（书页 183–187）
  - p202 与 4.6 共享（Problems 15.9pt 标题在 y=360.7）。**0 插图、0 编号式、1 个无编号五行展示式**（4.8 的模型五式原书各占一行居中，落盘用 `gathered` 归一个 `$$` 块，行间双反斜杠、条件列以 `\quad` 起）。题名加粗分布：4.1／4.2／4.9／4.12 有加粗题名（4.2 题名内 E 为粗斜体，落盘作 `**…of $E$.**`）
- 4.3–4.8、4.10、4.11 仅题号加粗。层级：题面顶格、一级小问 `　(a)`、二级小问 `　　(i)`
- 4.9 的 `(a)` 紧跟注块之后
- 4.12 的 `(a)`／`(b)` 以加粗小标签起（`　(a) **Convergence.**`、`　(b) **Conditional convergence.**`，与第 2 章同款先例）。**注 18**（p205 页底，Lucas 模型与本文表述的三点差异），标记挂 4.9 末句句号后
- 无新增 errata（题号 4.1–4.12 连号无缺）。
- 校验：`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`、单章 `audit_md` **PASS**（`$$` 54 成对 / tag 26 / 图 1 / 注 1–18）、目录批量 `FAIL 0`、`PLAN: OK`；拼版缩览 `view/ch4-07-pages.jpg`（1120×1050，3×2）

#### 5-1

- **完成日**：2026-11-29
- **PDF 页**：p207–p212（上部 y<451.6）
- **实测细节**
  - 5.1 Introduction: An Overview of Economic Fluctuations（章题页后直接 5.1，无章引言段），6 页（书页 188–193；计划 5 页修正为 6 页，正文溢到 p212 的 5.2 标题上方）
  - **16 段、表格 3 张（TABLE 5.1 Recessions…／TABLE 5.2 Behavior of the components…／TABLE 5.3 Behavior of some important macroeconomic variables…，本书首次出现表格：表题 `**TABLE N.M**　标题` 独占一段照印大写，表体 Markdown 两行表头、TABLE 5.2 的 Consumption／Investment 分组行留空单元格、子项以全角空格 `　` 表缩进）**
  - **1 插图 FIGURE 5.1**（U.S. real GDP per person, 1947:1–2016:4；矢量 clip x72.5–400.5／y258–467.5、600dpi 灰度 2734×1746、四边留白 3.1/3.0/3.0/2.9pt、`EDGE-CHECK: OK`）
  - **0 编号式**
  - 注 1–5（注 5 文字在 p212 页底、位于 5.2 标题之下，按「注跟段落」排在其标记段之后）
  - 12pt 小节标题 2 个（`Some Business-Cycle Facts`、`An Overview of U.S. Business-Cycle History`）；
- TABLE 5.3 的 ∗／† 上标记写 `$^{\ast}$`／`$^{\ast\dagger}$`，表下两行注照印斜体冠 `*$^{\ast}$…*`
- `PAGE-CHECK: OK`、audit PASS（`$$` 0／tag 0／图 1／注 1–5／裸网址 0）、目录批量 `FAIL 0`
- 词覆盖 p212 未命中 18 属 5.2 首段（归 5-2），非漏段
- 文件 14 525 字节 / 113 行

#### 5-2

- **完成日**：2026-11-29
- **PDF 页**：p212（y=451.6 起）–p214（上部 y<448.3）
- **实测细节**
  - 5.2 An Overview of Business-Cycle Research，3 页（书页 193–195；计划 2 页修正为 3 页，正文跨 p213–p214 到 5.3 标题上方）。**7 段、0 表、0 图、0 编号式、注 6**（末段 `Although a purely Walrasian model…` 自 p213 末跨 p214 首，按一整段合写；p212 页底注 5 属 5.1 已在前批入账）
  - 本章口径首见的斜体术语 *real-business-cycle*／*dynamic stochastic general-equilibrium*／*calibrated* 照印斜体
  - `PAGE-CHECK: OK`、audit PASS（词覆盖 p213 未命中 5 处均为断词残片、p214 未命中 22 处全属 5.3 正文，均非漏段）、目录批量 `FAIL 0`
  - 追加 5 660 字节 / 18 行

#### 5-3

- **完成日**：2026-11-29
- **PDF 页**：p214（y=448.3 起）–p216（上部 y<520.0）
- **实测细节**
  - 5.3 A Baseline Real-Business-Cycle Model，3 页（书页 195–197；计划 2 页修正为 3 页）。**13 段（含 4 处无缩进续句）、0 表 0 图、编号式 (5.1)–(5.11) 十一条**（`$$` 22 / 块 11；对齐式 (5.2)(5.3) 用 `aligned` 单行式，`\tag` 在块内顶层末）、注 7–8（p215 页底）
  - 记号口径：$\overline{N}$／$\overline{A}$／$\overline{G}$ 表趋势，$\widetilde{A}_t$／$\widetilde{G}_t$ 表偏离，$\varepsilon_{A,t}$／$\varepsilon_{G,t}$，休闲 $\ell$、$u(\bullet)$
  - audit PASS（词覆盖 p215 未命中 2 处为断词残片 `govern`／`expositional`、p216 未命中 8 处多属 5.4）、目录批量 `FAIL 0`
  - 追加 5 483 字节 / 56 行

#### 5-4

- **完成日**：2026-11-29
- **PDF 页**：p216（y=520.0 起）–p220（上部 y<506.4）
- **实测细节**：5.4 Household Behavior，5 页（书页 197–201；计划 4 页修正为 5 页，正文溢到 p220 的 5.5 标题上方）。**16 段、3 个无编号粗体小标题用 `###`**（Intertemporal Substitution in Labor Supply／Household Optimization under Uncertainty／The Tradeoff between Consumption and Labor Supply）、**编号式 (5.12)–(5.26) 十五条**（`$$` 26 → 全章 52／块 26）；
- (5.13)(5.14) 与 (5.18)(5.19)(5.20)(5.21)(5.25)(5.26) 各为独立单行块（原书两式分排即分块），(5.17) 为两行式 `aligned`（第二行 `&\quad+\lambda\left[…\right]`，`\tag` 顶层末）
- `\mathcal{L}` 拉格朗日、`\mathrm{Cov}` 正体、`\Delta c`／`\Delta\ell`
- 注 9（p219 页底，`*dynamic programming*`、`Ljungqvist and Sargent, 2004`，文字层核实拼作 Ljungqvist 故不入 errata）
- 0 表 0 图；audit PASS（词覆盖未命中均为断词残片，p220 13 处属 5.5 正文）、目录批量 `FAIL 0`；追加 9 844 字节 / 91 行（全章 35 564 字节 / 278 行）

#### 5-5

- **完成日**：2026-11-29
- **PDF 页**：p220（y=506.4 起）–p226（上部 y<211.4）
- **实测细节**：5.5 A Special Case of the Model，7 页（书页 201–207；计划 6 页修正为 7 页，正文跨到 p226 的 5.6 标题上方）。**22 段、3 个 12pt 粗体小标题用 `###`**（Simplifying Assumptions／Solving the Model／Discussion）、**编号式 (5.27)–(5.42) 十六条**（全章 `$$` 84／块 42）；
- 单行块 (5.27)(5.28)(5.29)(5.31)(5.32)(5.33)(5.34)(5.36)(5.38)(5.40)(5.41)，多行 `aligned`：(5.30) 三行（首行无 `&`、后两行 `&=`）、(5.35) 两行、(5.37) 两行（`&\equiv\hat{\ell}`，原书 tag 印在 ≡ 行右）、(5.39) 三行、(5.42) 三行；
- `\hat{s}`／`\hat{\ell}`／`\overline{A}`／`\overline{N}`／`\widetilde{A}_t`／`\widetilde{Y}_t`
- 注 10–13（均 p221 页底/p224 页底，注 13 为 lag operator 长注）
- 0 表 0 图
- audit PASS（词覆盖 p226 未命中 22 处全属 5.6 正文）、目录批量 `FAIL 0`
- 追加 15 302 字节 / 117 行（全章 51 024 字节 / 395 行）

#### 5-6

- **完成日**：2026-11-29
- **PDF 页**：p226（y=211.4 起）–p230（上部 y<295.0）
- **实测细节**：5.6 Solving the Model in the General Case，5 页（书页 207–211；计划 4 页修正为 5 页，正文跨到 p230 的 5.7 标题上方）。**15 段、3 个 12pt 粗体小标题用 `###`**（Log-Linearization／The Intratemporal First-Order Condition／The Intertemporal First-Order Condition）、**编号式 (5.43)–(5.54) 十二条**（全章 `$$` 108／块 54）；
- 单行块 (5.43)(5.44)(5.45)(5.46)(5.48)(5.49)(5.50)(5.51)(5.52)(5.53)，多行 `aligned`：(5.47) 两行（首行 `a_{CK}…`，第二行 `&=\alpha\widetilde{K}_t+(1-\alpha)\widetilde{A}_t.`）、(5.54) 三行（首行 `&=\alpha\widetilde{K}_t+(1-\alpha)(\widetilde{L}_t+\widetilde{A}_t)`）；
- 记号 `\widetilde{C}_t`／`\widetilde{L}_t`／`\widetilde{Z}_{t+1}`／`\widetilde{Y}_t`、系数 `a_{CK}`／`a_{CA}`／`a_{CG}`／`a_{LK}`／`a_{LA}`／`a_{LG}`／`b_{KK}`／`b_{KA}`／`b_{KG}`、`\ell^{\ast}`、`\simeq`
- 斜体术语 `*log-linearize*`／`*method of undetermined coefficients*`／`*lognormal*`
- 注 14、15（p226 页底）、16、17（p229 页底，注 17 为 Campbell 对数正态长注，含 `\ln E_t[e^{\widetilde{Z}_{t+1}}]`）
- 0 表 0 图
- audit PASS（词覆盖未命中均为断词残片）、目录批量 `FAIL 0`
- 追加 13 041 字节 / 79 行（全章 64 238 字节 / 474 行）

#### 5-7

- **完成日**：2026-11-29
- **PDF 页**：p230（y=295.0 起）–p236（上部 y<430.9）
- **实测细节**
  - 5.7 Implications，7 页（书页 211–217；计划 6 页修正为 7 页，正文跨到 p236 的 5.8 两行标题首行上方）
  - **14 段、2 个 12pt 粗体小标题用 `###`**（The Effects of Technology Shocks／The Effects of Changes in Government Purchases）
  - **0 编号式**
  - 注 18–21
  - 0 表
  - **6 插图**（FIGURE 5.2 技术冲击·技术/资本/劳动、5.3 技术冲击·产出/消费、5.4 技术冲击·工资/利率 在 p231–p232；5.5 政府购买冲击·资本/劳动、5.6 政府购买冲击·产出/消费 在 p235；5.7 政府购买冲击·工资/利率 在 p236）；
- 图注整行不入图、矢量 clip 600dpi 灰度零增强。追加 12 313 字节 / 66 行。

#### 5-8

- **完成日**：2026-11-29
- **PDF 页**：p236（y=430.9 起）–p239（上部 y<352.6）
- **实测细节**：5.8 Empirical Application: Calibrating a Real-Business-Cycle Model，4 页（书页 217–220；计划 3 页修正为 4 页，正文延到 p239 的 5.9 标题上方）。
- **12 段、0 个 `###`、0 编号式、0 插图**、注 22–24（p237 页底 22/23、p238 页底 24）、**TABLE 5.4**（p238，表题两行「A calibrated real-business-cycle model versus actual data」，五行：σ_Y 1.92/1.30、σ_C/σ_Y 0.45/0.31、σ_I/σ_Y 2.78/3.15、σ_L/σ_Y 0.96/0.49、Corr(L,Y/L) −0.14/0.93，表下 *Source: Hansen and Wright (1992).*）。
- 追加 8 302 字节 / 44 行。

#### 5-9

- **完成日**：2026-11-29
- **PDF 页**：p239（y=352.6 起）–p246（上部 y<68.2）
- **实测细节**：5.9 Empirical Application: Money and Output，7 页（书页 220–226）。**23 段、3 个 `###`、1 编号式 (5.55)、0 插图、0 表**、注 25–28（25–27 在 p242 页底、28 在 p245 页底）。(5.55) 两行式，标准误以括注压在系数下；另有 R²／D.W.／s.e.e. 一行无编号展示式。追加 20 108 字节 / 66 行。

#### 5-10

- **完成日**：2026-11-29
- **PDF 页**：p246（y=68.2 起）–p252（上部 y<409.2）
- **实测细节**：5.10 Assessing the Baseline Real-Business-Cycle Model，6 页（书页 227–232）。**25 段、3 个 `###`、1 编号式 (5.56)、0 插图、0 表**、注 29–32（29 在 p246 页底、30 在 p247 页底、31 在 p249 页底、32 在 p250 页底）。追加 20 139 字节 / 70 行。

#### 5-11

- **完成日**：2026-11-29
- **PDF 页**：p252（y=409.2 起）–p256（页末）
- **实测细节**：Problems 章末习题全节（5.1–5.16 共 16 题），5 页（书页 233–237；p252 与 5-10 共享，15.9pt `Problems` 标题在 y=409.2；p257 = 第 6 章章题页不录）。**16 题、3 条无编号展示式**（5.11 两条 Bellman 式、5.15(b) 资本递推式）、**0 插图、0 表**、注 33–35（33／34 在 p254 页底、35 在 p255 页底）。追加 12 036 字节 / 151 行。

#### 6-1

- **完成日**：2026-11-29
- **PDF 页**：p257–p263（y=413.4 止）
- **实测细节**
  - 第 6 章章题页（4 段章导言，页码印页脚 238）+ `Part A　Exogenous Nominal Rigidity` 篇扉页与 6.1 同页（p258 y69.1/y95.5）+ 6.1 A Baseline Case: Fixed Prices 全节，7 页（书页 238–244；**计划 6 页修正为 7 页**）
  - 3 个 `###`、编号式 (6.1)–(6.12)、插图 2 幅（FIGURE 6.1–6.2，矢量 600dpi clip 2095×2053 / 2190×2052）、0 表、注 1–4
- 货币效用记 `\Gamma(\bullet)`、总目标函数记 `\mathcal{U}`；FIGURE 6.2 原书在 p263 页顶打断跨页段落，按 ch05 先例整段合写、图移至段后；15 272 字节 / 121 行

#### 6-2

- **完成日**：2026-11-29
- **PDF 页**：p263（y=413.4 起）–p272（y=170.0 止）
- **实测细节**
  - 6.2 Price Rigidity, Wage Rigidity, and Departures from Perfect Competition in the Goods and Labor Markets 全节，10 页（书页 244–253）
  - **4 个 12pt `###`**（Case 1: Keynes's Model／Case 2: Sticky Prices, Flexible Wages, and a Competitive Labor Market／Case 3: Sticky Prices, Flexible Wages, and Real Labor Market Imperfections／Case 4: Sticky Wages, Flexible Prices, and Imperfect Competition）
  - **7 个编号式 (6.13)–(6.19)**
  - **4 幅插图**（FIGURE 6.3–6.6，矢量 600dpi clip 2098×2053 / 2124×2073 / 2124×2072 / 1881×3943）
  - 0 表
  - 注 5–7。
- 追加 16 782 字节 / 114 行。**两处图位断句**按 ch05 先例合写整段、图移至段末（FIGURE 6.5 断 p268→p269、FIGURE 6.6 独占 p271 断 p270→p272）。

#### 6-3

- **完成日**：2026-11-29
- **PDF 页**：p272（y=170.0 起）–p274（y=466.7 止）
- **实测细节**
  - 6.3 Empirical Application: The Cyclical Behavior of the Real Wage 全节，3 页（书页 253–255）。**12 段、1 编号式 (6.20)、注 8、0 图 0 表**
  - 追加 7717 字节 / 29 行。**s.v. 体例一条**：(6.20) 首项为 `\Delta\ln w_{it}`，正文层丢了 `\Delta`（实测图像 `a^{\prime}X_{it}+b\Delta u_{t}+e_{it}`），故按像素复原两处差值符号。

#### 6-4

- **完成日**：2026-11-29
- **PDF 页**：p274（y=466.7 起）–p286（页末）
- **实测细节**：6.4 Toward a Usable Model with Exogenous Nominal Rigidity 全节，13 页（书页 255–267；p274 与 6-3 共享，6.4 两行标题在 y=466.7；p287 = Part B 扉页归 6-5）。
- **22 段（含 1 段跨 p274–p275、1 段跨 p281–p282）、5 个 12pt 粗体小标题用 `###`**（A Permanent Output-Inflation Tradeoff?／The Natural Rate／The Expectations-Augmented Phillips Curve／Aggregate Demand, Aggregate Supply, and the AS-AD Diagram／Some Useful Cases）
- **编号式 (6.21)–(6.38) 十八条**（(6.22)(6.33)(6.36) 多行 aligned）
- **插图 3 幅**（FIGURE 6.7 散点图 p277、FIGURE 6.8 IS-MP 图 p283 上、FIGURE 6.9 AS-AD 图 p283 下；矢量 clip 600dpi，`EDGE-CHECK: OK (9 张，切字 0)`）
- 0 表
- 注 9–13；
- 追加 31 351 字节 / 189 行。

#### 6-5

- **完成日**：2026-11-29
- **PDF 页**：p287–p294（印刷 268–275），8 页
- **实测细节**：Part B 篇扉页 + 导言（p287，5 段、注 14，两行 15.9pt 标题 y=69.0／86.9）＋ 6.5 A Model of Imperfect Competition and Price-Setting（p288 两行标题 y=69.0／86.4）
- 5 个 12pt 粗体 `###`：Assumptions／Household Behavior／Firm Behavior／Equilibrium／Implications
- **编号式 (6.39)–(6.63) 二十五条全落**（(6.48)(6.50)(6.60)(6.62) 为多行 aligned）；0 图 0 表；注 14
- 追加 18 155 字节 / 167 行
- `audit_md --pages 287-294 → PASS`；`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`；页脚核 268／275（= PDF − 19）
- 体例：p287「a *menu cost* of price adjustment—a small fixed cost…」与「printing new menus—hence the name」两处 em dash 照印
- p289 *cash-in-advance constraint*、p294 *aggregate demand externality* 斜体
- p293 三处 `\overline{L}` 经 1:1 像素核（`crops\p293_Lbar2.jpg`）
- 本批无新增照印疑误

#### 6-6

- **完成日**：2026-11-29
- **PDF 页**：p295–p298 上部（印刷 276–279），4 页
- **实测细节**：6.6 Are Small Frictions Enough?（p295 15.9pt 标题 y=70.2）＋ 两个 12pt 粗体 `###`：General Considerations（p295 y=99.0）／A Quantitative Example（p296 y=535.1）；止于 6.7 Real Rigidity 标题上方（p298 y=266.7）
- **边界实核更正**
  - 计划原估 3 页（p295–p297）
  - 实核 6.6 末 3 段溢到 p298 页顶（y=69.6 起），故本批 4 页
  - 6-7 起页由「p298 整页」改为「p298 y≈266.7 起」
- **编号式 (6.64)–(6.66) 三条全落**（(6.64)(6.66) 多行 aligned）
- FIGURE 6.10 一幅（p296，600dpi 矢量 clip，窗口 x465–1500 / y285–1228 px，2071×1887）
- 0 表
- 注 15–18
- 追加 9 471 字节 / 52 行；md 89 978 → 99 594 字节 / 623 → 675 行
- `audit_md --pages 295-298 → PASS`（`$$` 132、tag 66、图 10、注 1–18、`[front]`/`[link]`/`[block]` 全过）
- `PAGE-CHECK: OK (4 页, 缺 0, 白 0)`
- 页脚核 276／278／279（= PDF − 19）
- `EDGE-CHECK: OK (10 张，切字 0)`
- **体例**
  - ①p295「marginal revenue–marginal cost」en dash、「left—at a given price」em dash 照印
  - ②`\pi_{\text{ADJ}}`／`\pi_{\text{FIXED}}`／`Y^{\text{EQ}}` 用 `\text{}`（原书小体大写）
  - ③`\simeq 0.978`／`\simeq 0.253` 按原书 ≃ 后留空
  - ④FIGURE 6.10 排段后（图把段落断开处未断成两段，同 6-1…6-4 做法）
- 本批无新增照印疑误

#### 6-7

- **完成日**：2026-11-29
- **PDF 页**：p298（y≈266.7 起）–p305 上部（印刷 279–286），8 页
- **实测细节**
  - 6.7 Real Rigidity（p298 15.9pt 标题 y=266.7）＋ 3 个 12pt 粗体 `###`：General Considerations（p298 y=294.4）／Specific Sources of Real Rigidity（p301 y=70.4）／A Second Quantitative Example（p304 y=116.9）
  - 止于 6.8 两行标题上方（p305 y=467.0）
- **边界实核更正**
  - 计划原估 7 页（p298–p304）
  - 实核 6.7 末 2 段（“If the firm changes its price…”起至“…making desired markups countercyclical.”）溢到 p305 页顶 y=67.1 起，故本批 8 页
  - 6-8 起页由「p305 整页」改为「p305 y≈467 起」
- **编号式 (6.67)–(6.70) 四条全落**（(6.70) 三行 aligned，(6.68)(6.69) 单行）
- FIGURE 6.11 一幅（p299，600dpi 矢量 clip，窗口 x495–1392 / y272–1112 px，1795×1681）
- 0 表
- 注 19–24
- 追加 20 551 字节 / 87 行；md 99 594 → 120 152 字节 / 675 → 761 行
- `audit_md --pages 298-305 → PASS`（`$$` 140（70 块）、tag 70、图 11、注 1–24 双向齐、`[front]`/`[link]`/`[block]`/`[format]` 全过）
- `PAGE-CHECK: OK (8 页, 缺 0, 白 0)`
- 页脚核 279／281／283／286（= PDF − 19）
- `EDGE-CHECK: OK (11 张，切字 0)`
- **本批最大发现（文字层丢标点）**：三处 em dash 在文字层被吞，须按像素补——p300「purely nominal change—it simply alters」、p300「real schedules—that is, the times of various activities」、p301「profit-maximizing price—that is, it corresponds to greater real rigidity」
- **体例**
  - ①`greater *real rigidity*`（p299 首现）、`*search and matching frictions*`（p303 首现）、注 22 `*desired* markups` 斜体照印
  - ②「immense “real flexibility”」为一对弯双引号、非斜体（正体字库实测）
  - ③`\pi_{\text{FIXED}}`／`\pi_{\text{ADJ}}` 承接 6-6 的 `\text{}` 口径
  - ④`(compare [6.64])` 段、`If $\beta$…` 段按原书顶格（display 公式后未缩进）
  - ⑤FIGURE 6.11 排在引用它的第 1 段与注 19 之后（图把该段在 p298/p299 断开处未断成两段）
- 本批无新增照印疑误

#### 6-8

- **完成日**：2026-11-29
- **PDF 页**：p305（y≈467 起）–p311（印刷 286–292），7 页
- **实测细节**
  - 6.8 两行 15.9pt 标题（p305 y=467.0／467.0＋第二行）＋ 3 个 12pt 粗体 `###`：Coordination-Failure Models（p305 y=511.2）／Empirical Application: Experimental Evidence on Coordination-Failure Games（p308 y=533.5，两行）／Real Non-Walrasian Theories（p310 y=312.5）
  - 止于 6.9 标题上方（p312 y=68.6）
- **页数与计划一致**：7 页（p305 局部 + p306–p311 整页），无边界更正；6-9 起页仍为 p312 整页
- **编号式 (6.71)–(6.73) 三条全落**（(6.71) 单行含 `\quad\alpha>\beta>0`，(6.72)(6.73) 各单行）
- FIGURE 6.12／6.13／6.14 三幅（p306／p307／p311，600dpi 矢量 clip，2101×1741 / 2105×1757 / 2095×1743）
- 0 表
- 注 25–26
- 追加 15 056 字节 / 82 行；md 120 303 → 135 359 字节 / 761 → 843 行
- `audit_md --pages 305-311 → PASS`（`$$` 146（73 块）、tag 73、图 14、注 1–26 双向齐、`[front]`/`[link]`/`[block]`/`[format]` 全过）
- `PAGE-CHECK: OK (7 页, 缺 0, 白 0)`
- 页脚核 287／289／291（= PDF − 19）
- `EDGE-CHECK: OK (14 张，切字 0)`
- **文字层再吞 em dash 一处**：p307「increasing in $y$—that is, that a typical individual…」须按像素补
- **照印疑误（原文重复）**：p306「present a framework for analyzing…in a framework that is considerably more general」——原书两句同用 framework，照印不改，记入 `errata.md`
- **体例**
  - ①`$V(\bullet)$`、`$\overline{y}$`、`$\overline{e}$`、`$\hat{e}$`、`$\hat{y}(x)$`、`$y_i^{\ast}(y)$` 全部经 1:1 像素核（`crops\p306_ybar.png`、`p309_eq671.png`）
  - ②金额出公式、按 ch01 先例写 `\$0.20`／`\$0.10`／`\$0.60`
  - ③(6.72) 与 (6.73) 之间的「or」按原书顶格单独成段
  - ④段落缩进按 x0：p308「Coordination-failure models have more…」、p310「Substantial real rigidity…」为偶数页 flush=69.5 顶格，p309「The best Nash equilibrium…」为奇数页 flush=58.7 顶格（均在 display 公式/小标题后）
- 图位：FIGURE 6.12 排 § 引用段之后、FIGURE 6.13 排其引用段之后、FIGURE 6.14 排「Equation (6.73)…」段之后

#### 6-9

- **完成日**：2026-11-29
- **PDF 页**：p312（y=68.6 起）–p322 上部（y≈178 止）（印刷 293–303 上部），11 页
- **实测细节**
  - 6.9 15.9pt 标题（p312 y=68.6）＋ 7 个 12pt 粗体 `###`：The Model（p312 y=547.1）
  - The Lucas Supply Curve（p315 y=111.3）
  - Equilibrium（p316 y=249.4）
  - The Phillips Curve and the Lucas Critique（p318 y=70.0）
  - Stabilization Policy（p319 y=212.1）
  - Discussion（p319 y=559.0）
  - Another Candidate Nominal Imperfection: Nominal Frictions in Debt Markets（p320 y=497.6，两行）
  - 止于 Problems 标题上方（p322 y=224.2）
- **页数修订**
  - 原估 10 页（p312–p321）→ 11 页
  - 6.9 末 2 段（「But this inference would be mistaken…」与「We must therefore look elsewhere…」）溢到 p322 页顶 y≈69.6–178，注 29 亦印在 p322 页底（y=514.8）
  - 6-10 起页改为「p322 y≈224.2」
- **编号式 (6.74)–(6.98) 二十五条全落**
  - (6.74)/(6.82)/(6.84)/(6.85)/(6.98) 五条为两行 `aligned`，其余单行
  - (6.78) 行末 `\quad\eta>0` 同行
  - (6.93) 为方括号内分数，分母含二级分式 `\frac{(\eta+b)^2}{(1+b)^2}V_m`
- 0 图 0 表；注 27（p314 底，含「producer」「shopper」弯引号）、28（p321 底）、29（p322 底）
- 追加 27 442 字节 / 190 行；md 现为 162 997 字节 / 1 033 行（本章行尾已统一 LF，6-8 轮混入的 CRLF 843 处已修）
- `audit_md --pages 258-322 → PASS`（`$$` 196（98 块）、tag 98、图 14、注 1–29 双向齐）
- `PAGE-CHECK: OK (11 页, 缺 0, 白 0)`
- 页脚核 293／297／301（= PDF − 19）
- **文字层吞 em dash 六行十枚，全部按像素补**（词间距 gap≈7.0 pt 定位后 1:1 复核）：p314「observes—the price of its good—equals」两枚／p315「one source—but not the only one—of」两枚／p317「increase in $m$—that is」一枚／p318「inflation—a Phillips curve」一枚／p319「information—such as … indicators—is」两枚／p320「assumptions—a high … price level—is」两枚
- **斜体（按字库 span 实测）**：*certainty-equivalence*（p314）／*rational expectations*（p314）／*signal extraction*、*signal*、*noise*、*signal-to-noise ratio*（p315）／*Lucas supply curve*（p316 首现）／*Lucas critique*（p319）／*debt-deflation*（p321 首现）
- **体例**
  - ①`$\overline{p_i}$`、`$\overline{y_i}$`（(6.80)(6.81) 及 p314「the assumption that $p=\overline{p_i}$」均经 1:1 核）
  - ②`$m^{\ast}$` 承接第 6 章星号记法
  - ③`E[r_i\mid p_i]` 用 `\mid`
  - ④段落缩进按 x0：p313 flush=58.7／缩进=70.7，p314 与 p316 flush=69.5／缩进=81.4，p317 与 p319 flush=58.7／缩进=70.7，p318 与 p322 flush=69.5／缩进=81.4，p320 缩进=81.4，p321 缩进=70.7
  - 公式后首段照原书顶格的有 p313「where $C_i$」「Letting lowercase letters…」「where $z_i$」「Note that aside from…」「Similarly, we define」
  - p314「Using the more theoretically…」「where $r_i\equiv$」「As Problem 6.15 shows…」
  - p315「where $V_r$ and $V_p$」
  - p316「Averaging (6.85)」「Equation (6.86) is」「We can use (6.87)」「Solving for $E[p]$」
  - p317「Equation (6.93) implicitly…」
  - p318「where $u$ is white noise」「Equation (6.96) implies…」
  - p316「Using (6.90)…」为缩进
- 无插图，本批无裁件；缩览 `view\ch6-09-pages-s.jpg`（1400×1474，11 页）

#### 6-10

- **完成日**：2026-11-29
- **PDF 页**：p322（y=224.2 起）–p327 页底（印刷 303–308），6 页
- **实测细节**：`Problems` 15.9pt 标题在 p322 y=224.2，标题上方为 6.9 末 2 段（y≈69.6–178）与注 29（p322 页底 y=514.8）；止于 p327 末行 6.17(c)(ii)（y≈579.8），p328 即第 7 章章题页
- **题量**
  - 6.1–6.17 共 17 题
  - 小问 (a)–(d) 与嵌套 (i)(ii)(iii) 照印
  - 6.17(c) 的 `(c)` 与 `(i)` 原书同行印，落盘同一行「　(c)　(i) …」，`(ii)` 另起 `　　(ii)`
- 0 图 0 表 0 编号式；注 30（p324 页底）、注 31（p326 页底）就地落盘（承接 ch05 Note 35 的「题内注随段落」先例，不堆到章末）
- 追加 17 999 字节 / 154 行；md 162 997 → 180 996 字节 / 1 033 → 1 188 行（LF，CR 0）
- `audit_md --pages 322-327 → PASS`（`$$` 196（98 块，本批 0）、tag 98、图 14、注 1–31 双向齐、`[front]`/`[link]`/`[block]`/`[format]` 全过）
- `PAGE-CHECK: OK (6 页, 缺 0, 白 0)`
- 页脚核 303／306／308（= PDF − 19）
- **文字层吞字符（本批 4 类，全部按像素补回）**
  - ①6.1(c) 的 `$\Gamma$` 被吞（文字层只剩 `B(M_t/P_t)`）→ `B\Gamma(M_t/P_t)`
  - ②6.3(b) 的 `\overline{G}` 被吞成裸 `G`（`G is equal to G+1`）→ 三处 `\overline{G}`
  - ③6.14 的 `\overline{u}` 被吞成 `u`（`this yields u units`）→ `\overline{u}`
  - ④6.5、6.7、6.13 的 `\overline{u}`／`\overline{y}`／`\hat{g}`／`\widetilde{y}`／`\widetilde{\pi}` 均按 1:1 复核后落盘
- **体例**
  - ①`\Gamma(\bullet)`／`\chi` 承接章内 (6.2)(6.4) 写法
  - ②`p^{\ast}`、`Kp^{\ast 2}`、`r^{\ast\prime}(y_0)` 承接第 6 章星号记法（`^{\ast}`，不用 `^*`）
  - ③`u_t^{\text{MP}}`、`\rho_{\text{MP}}`、`u_t^{\text{IS}}` 用 `\text{}` 承接 (6.65) `\pi_{\text{ADJ}}` 一类
  - ④`\pi_t^w` 的上标 `w` 按原书斜体小写
  - ⑤`dr/dm`、`dp/dm`、`d\pi^e/dm` 为行内斜体比值，走 `$…$`
  - ⑥标题沿用第 5 章体例：题号与题名同在加粗内（`**6.2. The Baumol-Tobin model.**`）
  - ⑦斜体判定：6.4 的 *short-side rule*、6.6／6.7／6.8／6.9／6.10 的 *IS*／*MP*（承章内 *IS* 写法）、6.5 四小题的括注题名（*The price-price Phillips curve.* 等）为斜体；6.15 的 `certainty-equivalence rule` 原页为正体，故不斜
- **照印疑误 1 条**：p327 6.16(b) `distubances`（少 `r`，应为 `disturbances`），已放大 2× 逐字母核，登记 `errata.md` §1
- 无插图，本批无裁件；缩览 `view\ch6-10-pages-s.jpg`（1412×1370，6 页 3×2 拼版）

#### 7-1

- **完成日**：2026-11-29
- **PDF 页**：p328（章题页）–p335 上部（止 7.2 标题 y=510.1）/ 印刷 309–316 上部，8 页（计划原估 7 页，实测多 1 页）
- **实测细节**
  - 章题页 17.9pt `Chapter 7` + 20.9pt 三行标题（y=101.8／254.1／300.5 一带），导言首段 p328 y=248.8
  - 11 段章引言止于 p331 页顶（y≈186.9）
  - 7.1 标题 15.9pt 两行在 p331 y=110.6／128.0
  - 4 个 `###`：Overview（p331 y=156.7）／Households（p331 y=374.2）／Firms（p332 y=436.5）／The Central Bank（p335 y=249.7）
- **式与注**
  - 编号式 (7.1)–(7.18) 十八条（(7.8)(7.9)(7.12) 为两行 `aligned`，(7.1) 用方括号）
  - 注 1（p331 页底 y=594.5）、注 2（p333 页底）、注 3（p335 页底 y=594.5）
  - 0 图 0 表
- **落盘**：新建 `markdown/07-chapter07.md`（front matter + 本批正文），20 698 字节 / 141 行（LF，CR 0）
- `audit_md --pages 328-335 → PASS`（`$$` 36（18 块）、tag 18 号连续、注 1–3 双向齐、图 0、`[front]`/`[link]`/`[block]`/`[format]` 全过；`[cover]` 报 18 个 WARN 全为连字符断词碎片，非漏段）
- `PAGE-CHECK: OK (59 页, 缺 0, 白 0)`；`DUP: OK（59 页，0 组近似重复）`；页脚抽核 p328→309、p335→316、p384→365、p386→367
- **文字层**：本批公式全为展示式，逐条按像素核；唯一缺字为 p330 的破折号（文字层 `nominal rigidity the canonical`，原页为 `nominal rigidity—the canonical`），按 400dpi 1:1 补 `—`
- **体例**
  - ①`\operatorname{Var}`（原书 Var 正体）为本章新记法
  - ②`p_t^{\ast}`／`P_t^{\ast}` 承第 6 章 `^{\ast}` 写法
  - ③`\widetilde{\omega}_t` 承 (7.15)
  - ④`U(\bullet)`／`V(\bullet)`／`F(\bullet)` 用 `\bullet`，承章内 6.1 起写法
  - ⑤斜体照印：*dynamic stochastic general-equilibrium*、*DSGE*、*state dependent*、*time dependent*、*predetermined*、*fixed*、*IS*（两处）、*nominal*
  - ⑥“best practice” 用弯引号
  - ⑦撇号用 ASCII（`household's`／`firms'`／`models'`／`Researchers'`）
- 无插图，本批无裁件；缩览 `view\ch7-01-pages-s.jpg`（1412×1985，8 页 3×3 拼版，末格空）

#### 7-2

- **完成日**：2026-11-30
- **PDF 页**：p335（y=510.1 起）–p339 上部（止 7.3 标题 y=113.7）/ 印刷 316–320 上部，5 页
- **实测细节**：7.2 标题 15.9pt 在 p335 y=510.1，其上为 7.1 末段「This approach allows us to suppress…」；3 个 `###`：Framework and Assumptions（p336 y=217.6）／Solving the Model（p336 y=463.2）／Implications（p338 y=186.2）；p339 标题上方仅 2 行（末段续文「not provide an explanation…Section 7.7」）
- **式与注**：编号式 (7.19)–(7.28) 十条（(7.20)(7.21) 为两行 `aligned`）；注 4（p336 页底）随标记段落落盘；0 图 0 表
- **落盘**：追加 7 997 字节 → md 20 698 → 28 695 字节 / 141 → 206 行（LF，CR 0）
- `audit_md --pages 328-339 → PASS`（`$$` 56（28 块）、tag 28 号连续 7.1–7.28、注 1–4 双向齐、`[front]`/`[link]`/`[block]`/`[format]` 全过）；`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`
- **文字层吞字（2 处）**：p335「many reasons—involving」与 p336「and so on—that prices and wages」两处破折号被文字层吞掉，按像素补 `—`
- **体例**：①分数统一 `\frac{a}{b}`（(7.19)(7.20)(7.21)(7.24) 的 `1/2` 与各行分式）；②期望算子 `E_{t-1}`／`E_{t-2}`／`E_{t-\tau}` 上标方括号随原书 `E_{t-1}[…]`；③`p_t^1`／`p_t^2` 以上标数字区分（不用 `p_{t,1}`）；④斜体照印：*nominal*（两处，p335 段内）；⑤`¥`-类符号无；撇号 ASCII
- 无插图，本批无裁件；缩览 `view\ch7-02-pages-s.jpg`（1412×1326，5 页 3×2 拼版）

#### 7-3

- **完成日**：2026-11-30
- **PDF 页**：p339（y=113.7 起）–p345 上部（止 7.4 标题 y=454.9）/ 印刷 320–326 上部，7 页（计划原估 6 页，实测多 1 页）
- **实测细节**
  - 7.3 标题 15.9pt 在 p339 y=113.7，其上仅 2 行属 7.2 末段续文（「not provide an explanation…Section 7.7」）
  - 4 个 `###`：The Model（p339 y=142.4）／The Method of Undetermined Coefficients（p340 y=70.6）／Implications（p342 y=200.4）／Lag Operators（p343 y=285.9）
  - p345 页顶为 (7.50) 后续正文，7.4 标题两行在 p345 y=454.9／472.3，Overview 起 y=501.0（归 7-4）
- **式与注**
  - 编号式 (7.29)–(7.52) 二十四条（(7.30)(7.36)(7.37)(7.43)(7.44)(7.50) 为两行以上 `aligned`）
  - 注 5（p343 页底 y≈527 起，随 (7.46) 后落盘）、注 6（p344 页底，随 (7.49) 后）、注 7（p345 页底，随 (7.52) 收尾段后）
  - 0 图 0 表
- **落盘**：追加 17 611 字节 → md 28 851 → 46 438 字节 / 206 → 360 行（LF，CR 0）
- `audit_md --pages 328-345 → PASS`（`$$` 104（52 块）、tag 7.1–7.52 连续、注 1–7 双向齐、`[block]` 三行式 0／单行内不成对 0、`[format]` 全 0、`[link]` 正常）；`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`
- **自查发现并改正**
  - ①首版 6 个 `aligned` 块写成三行物理式 → `audit` 报 `单行内 $$ 不成对 12 处` FAIL，改为单行式（`$$…\end{aligned}\tag{…}$$` 一条物理行）
  - ②p339「not just predetermined, but fixed」原书为**正体**（`italics.py` 无该 span ＋ 400dpi 放大复核），已去掉斜体照印；注意 p330 同名表述在原书是斜体，两处不同
- **体例**：①`\frac{1}{2}\frac{1-\phi}{1+\phi}` 按原书两级分式（(7.32) 的 A）；②`(I-\lambda L^{-1})(I-\lambda L)(A/\lambda)` 逐字照印；③弯引号 “factor”／“multiplying”／“divide” 由原书 `‘‘ ’’` 转写；④撇号 ASCII（`firms'`／`setters'`／`E_t m_{t+i}'s`）；⑤`k\ge 0` 用 `\ge`
- **文字层**：本批全部展示式逐条按像素核，未见吞字（`—` 与 `−` 均由像素判定）
- 无插图，本批无裁件；缩览 `view\ch7-03-pages-s.jpg`（1412×2054，7 页 3×3 拼版，末两格空）
#### 7-4

- **页**：p345 y=454.9–p348 y=392.6（止于 7.5 标题）/ 印刷 326–329，4 页（计划原估 3 页，实测 4 页）
- **实测细节**
  - 7.4 标题两行 15.9pt 在 p345 y=454.9／472.3，Overview 起 y=501.0；p345 其上为 7.3 末段收尾（(7.52) 说明段）
  - 3 个 `###`：Overview（p345 y=501.0）／Deriving the New Keynesian Phillips Curve（p346 y=352.2）／Discussion（p348 y=70.2）
  - 7.5 标题在 p348 y=392.6，其下「frequency effect／selection effect」段归 7-5
- **式与注**
  - 编号式 (7.53)–(7.61) 九条；(7.57)(7.60) 为两行 `aligned`，写成单条物理行
  - 注 8（p346 页底 606.4「See Problem 7.6.」，随含标记段末落盘）、注 9（p348 页底 594.5「…Roberts (1995).」，随 Discussion 首段末落盘）
  - 0 图 0 表
- **落盘**：追加 7 382 字节 → md 46 438 → 53 820 字节 / 360 → 423 行（LF，CR 0）
- `audit_md --pages 328-348 → PASS`（`$$` 122（61 块）、tag 7.1–7.61 连续、注 1–9 双向齐、`[block]`/`[format]` 全 0）；`PAGE-CHECK: OK (4 页, 缺 0, 白 0)`
- **自查发现并改正**
  - ①片段与 md 拼接处缺空行（`> **[Note 7]**` 与 `## 7.4` 直连）→ 补一空行
  - ②p348 `pricing-setting` 两度放大确证原书即印此形（应为 `price-setting`）→ 照印，登记 errata §1
  - ③斜体按 `italics.py` 实测：*Poisson process*、*new Keynesian Phillips curve* 照印；p347 仅 (7.55)–(7.60) 记号无斜体
- **体例**：①`\widetilde{\omega}_j` 逐字照印；②`p_t^{\ast}` 星号用 `^{\ast}`；③`\pi_t^x`／`\pi_{t+1}^x` 上标 x；④`\kappa\equiv\frac{\alpha[1-(1-\alpha)\beta]\phi}{1-\alpha}` 按原书括号层；⑤弯引号 “new.” 由原书 `‘‘ ’’` 转写；⑥注 9 段落中的 `7.6` 指小节号照印
- 无插图，本批无裁件；缩览 `view\ch7-04-pages-s.jpg`（1264×1824，4 页 2×2 拼版）

#### 7-5 已录（2026-11-30）

- **范围**：7.5 State-Dependent Pricing，p348 y=392.6–p354 y=315.1（止于 7.6 标题）/ 印刷 329–335 上部，7 页（计划原估 6 页，实核 7 页）
- **边界实核**
  - p354 15.9pt span 确认 7.6 真标题 `7.6 Empirical Applications` 在 y=315.1；其下 12pt `###` 副题 `Microeconomic Evidence on Price Adjustment` 在 y=343.8，归 7-6
  - p354 页顶另有 7.5 末段续文 3 行（y=69.6–81.6）
- **结构**：3 个 `###`
  - The Frequency Effect: The Caplin-Spulber Model（p349 y=70.0）
  - The Selection Effect: The Danziger-Golosov-Lucas Model（p350 y=230.6）
  - Discussion（p353 y=297.6）
- **式与注**
  - 编号式 (7.62) 一条，两行 `aligned`（第二行末带句点），写成单条物理行
  - 注 10（p350 页底 554.6，随「…no impact on aggregate output.[10]」段末落盘）、注 11（p351 页底 606.4「An unexpected decrease that is less than S −K…」，随「…shown in Figure 7.2.」段末）、注 12（p353 页底 566.6，随「…initial price response.」段末）
  - 0 表
- **插图**：FIGURE 7.1、7.2 同在 p352，分别 600dpi 灰度矢量 clip（零增强、无白边、图注不入图）
  - fig7-1 窗 (94,58,378,286) pt（墨迹 x≈96.9–376.3／y≈70.3–282.3，caption 在 y=288.1–297.5 已排除）→ 2367×1901
  - fig7-2 窗 (94,333,378,557) pt（墨迹 x≈96.9–376.0／y≈342.2–554.9，caption 在 y=560.7–570.2 已排除）→ 2367×1867
  - 四边末列/末行全白（min=255、dark 0）；四角 1:1 目视（Density／1/(B−A)／Mass of probability 分式、s/K/S、K−Δm／S−Δm 刻度、`p_i−p_i^{\ast}` 轴名完整）
  - `check_figure_edges.py --dir images/chapter7 → EDGE-CHECK: OK (2 张，切字 0；灰带告警 0)`
- **落盘**：追加 15 244 字节 + 1 空行 → md 54 127 → 69 372 字节 / 424 → 495 行（LF，CR 0）
- `audit_md --pages 328-354 → PASS`（`$$` 124（62 块）、tag 7.1–7.62 连续、注 1–12 双向齐、`[block]`/`[format]`/`[link]` 全 0，`[fig]` 2 张解析 0 失败）
- `PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页脚抽核 p348=329／p350=331／p352=333／p354=335（== PDF −19）
- **自查发现并改正**
  - ①末句原写成「than in a comparable time-dependent economy with time-dependent pricing」→ 原文为「than in a comparable economy with time-dependent pricing」，已改
  - ②`[s,S]` 逗号两处 5× 放大确证原书带逗号 → 统一 `$[s,S]$`
  - ③注 12「the sign of magnitude of Δm」疑为 `sign or magnitude` 误印，放大确证原书即此形 → 照印，登记 errata §1
- **体例**：①`*Ss policy*`／`*two-sided Ss policy*` 整短语斜体；`Such an *Ss* policy`／`one-sided *Ss* policy`／`two-sided *Ss* rule`／`*Ss* bands` 仅 `Ss` 斜体；②`p_{it}^{\ast}=m_t+\omega_{it}`；③`\Delta m<K-s` 与他处 `\Delta m<S-s` 分别照印；④普通 ASCII 连字符 `Caplin-Spulber`、`Danziger-Golosov-Lucas`（2.4× 放大核，非 en dash）；⑤p348 破折号 `important—a point` 为 em dash；⑥弯引号/撇号按原书
- 缩览 `view\ch7-05-pages-s.jpg`（1290×1875，7 页 3×3）、`view\ch7-05-figs-s.jpg`（1240×513，两图 2×1）

#### 7-6 已录（2026-11-30）

- **范围**：7.6 Empirical Applications，p354 y=315.1–p360 y=425.4（止于 7.7 两行标题）/ 印刷 335–341 上部，7 页
- **结构**：2 个 `###`（Microeconomic Evidence on Price Adjustment 354/343.8、Inflation Inertia 357/321.8）；编号式 (7.63)–(7.67)；0 表；注 13–15
  - (7.63) 单行：`E_t[\pi_{t+1}]-\pi_t=\left(\frac{1-\beta}{\beta}\right)\pi_t-\frac{\kappa}{\beta}(y_t-\overline{y}_t)`（两处 `\frac`、右括号分包）
  - (7.64)(7.65) 各单行；(7.66) 单行、系数下三处 `\underset{(0.020)}{0.378}`／`\underset{(0.016)}{0.591}`／`\underset{(0.004)}{0.015}` 标标准误
  - (7.67) 四行 `aligned` 写成单条物理行（`&=\cdots` 第三行、末行 `\kappa\sum_{i=0}^{\infty}\beta^i E_t mc_{t+i}.`），`\tag{7.67}` 在 `\end{aligned}` 之后
  - 注 13（p358 页底 554.6）随「where $S_t$ is labor's share.[13]」段末；注 14（p359 页底 574.5）因该段直连 (7.66) 展示式，按体例排到展示式之后、`where the numbers in parentheses are standard errors…` 段之前；注 15（p360 页底 544.6）随「…new Keynesian Phillips curve.[15]」段末
- **插图**：FIGURE 7.3 在 p355（Triscuit 价格序列），600dpi 灰度矢量 clip、零增强、无白边、图注两行不入图
  - fig7-3 窗 (52,62,400,297) pt（墨迹 x≈58.1–394.3／y≈71.0–293.5；caption `FIGURE 7.3` 起 y=298.6 已排除）→ 2901×1959
  - 四角 1:1 目视：`$2.65` 与竖轴顶端刻度、`$1.14` 与 `1` 刻度、`399` 与横轴右端、`Week` 轴名完整；曲线右端未切
  - `check_figure_edges.py --dir images/chapter7 → EDGE-CHECK: OK (3 张，切字 0；灰带告警 0)`
- **落盘**：追加 17 771 字节 + 1 空行 → md 68 946 → 86 717 字节 / 496 → 575 行（LF，CR 0）
- `audit_md --pages 328-360 → PASS`（`$$` 134（67 块）、tag 7.1–7.67 连续、注 1–15 双向齐、`[block]`/`[format]`/`[link]` 全 0，`[fig]` 3 张解析 0 失败）
- `PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页脚抽核 p354=335／p356=337／p360=341（== PDF −19）
- **自查要点**：①p360 首句「Rudd and Whelan (2005) show, however, that the evidence for this hypothesis is minimal.」为 p359 段落跨页续文（x0=69.5 无缩进，非新段），已并入「Thus the model implies…」同段；②p355 图在页顶、正文跨页续接，按本书惯例把图排在引用它的段落之后（段界处），不拆段；③`Inﬂation Inertia` 文本层带 ﬂ 连字，标题落盘为 `Inflation Inertia`；④斜体仅 *boom*、*inflation inertia*（逐 span 核），`ex post` 正体
- **体例**：①年份区间 en dash（1960–1990／1960–1997／1991–1992，5× 放大实证）；②`[6.23]-[6.24]` 为 ASCII 连字符（与年份 dash 并列放大比对）；③`Cobb-Douglas` 正体＋ASCII 连字符；④弯引号“sale”“regular”“clearance”“inflation inertia”“anti-inertia”，撇号 ASCII；⑤`$[(1-\beta)/\beta]\pi_t$` 行内写法照印
- 缩览 `view\ch7-06-pages-s.jpg`（1442×2093，7 页 3×3）、`view\ch7-06-figs-s.jpg`（1066×725，单图）

#### 7-7 已录（2026-11-30）

- **范围**：7.7 Models of Staggered Price Adjustment with Inflation Inertia，p360 y=425.4（两行标题 15.9pt，第二行 y=442.8）–p369 y=125.4（止于 7.8 标题）；印刷 341–350 上部；**实测 10 页**（计划原估 9 页 p360–p368，起点下移＋止点落在 p369 后为 10 页）
- **结构**：4 个 `###`（CEE Model: The NKPC with Indexation 361/284.3＋297.9／The Model's Implications for the Costs of Disinflation 363/355.8／The Mankiw–Reis Model 364/391.6／Implications 366/347.2）；引言 2 段＋CEE 小节＋成本小节＋Mankiw–Reis 小节＋Implications 小节
- **公式**：(7.68)–(7.83) 十六条全部逐幅核对；(7.69) 四行、(7.76) 两行、(7.81) 两行、(7.83) 两行 `aligned` 各压成单条物理行；(7.73)(7.74) 书分两行（编号在首行右端）合并为单行；(7.77) 尾带 `\quad 0\le\gamma\le1.`；(7.81) 第二行末带逗号照印
- **注**：注 16（p366 页底 586.5，指向 Problem 7.9）、注 17（p367 页底 564.6，连续时间版 `a(i)` 与 `i\simeq8.8`）；`[16]` 紧随「rises by $(1-a_i)\Delta m$.」段末、`[17]` 紧随「occurs with a lag.」段末，两条均按「段末标记＋空行＋引用块」落盘
- **图/表**：本批 **0 图 0 表**（p360–p369 无 figure/table）；FIGURE 7.4 在 p377 属 7-9，故未裁图、未跑 `check_figure_edges`
- **体例实证**：①`Christiano–Eichenbaum–Evans`、`Mankiw–Reis` 为 en dash（8× 放大：p364 标题、p365 正文、p368 正文与注 16 内；文本层吞成空格，唯注 16 残留 ASCII 连字符，统一按 en dash 落盘）；②em dash 三处（p364「unrealistic—we do not observe」、p366「a small fraction—7.5 percent—that」、p367「always negative—that is」）；③斜体照印 *new Keynesian Phillips curve with indexation*（p363）、*path*（p364）、*not*（p365）、$IS$（p369 两处仅 IS 斜体）、*forward-looking interest-rate rule*（p369 跨行断词）；④“sticky information.”为弯引号，撇号 ASCII（Calvo's／Fischer's／firms'／Mankiw and Reis's）；⑤段首缩进用于判「展示式后续段 vs 新段」：x0≈81.4（奇数页）／70.7（偶数页）为缩进，≈69.5／58.7 为续段，全批 29 个缩进段，首轮落盘有 9 处误缩进已按 x0 修正
- **页面**：`pages\p360…p369.png` 10 页齐；`PAGE-CHECK: OK 区间 360–369（10 页，缺 —，白 0）`
- **自查**：`audit_md --pages 328-369 → PASS`（`$$` 166＝83 块、tag 7.1–7.83、注 1–17 双向齐、图引 3 张解析失败 0）；`[cover]` 未命中集中在连字符断词碎片与 p369 上 7.8 正文（本批不录，属正常）
- **落盘**：md 追加 23 972 字符（86 840→110 812 字符；575→709 行；字节 87 559 → 111 827（含 front matter progress 更新））
- **缩览**：`view\ch7-07-pages-s.jpg`（1760×1919，10 页 4×3）
- **遗留**：README/agent.md 原「7-7 含 FIGURE 7.4 在 p377」系误记，本轮已改为「7-7 无插图」，FIGURE 7.4 归 7-9

#### 7-8 已录（2026-11-30）

- **范围**：7.8 The Canonical New Keynesian Model，p369 y=125.4–p373 y=412.4（止于 7.9 标题）；印刷 350–354 上部；**实测 5 页**（计划原估 4 页，实核 p369–p373 共 5 页，末页仅上部）
- **结构**：3 个 `###`（Assumptions 369/272.1／The Case of White-Noise Disturbances 370/483.7／The General Case 371/535.1）；引言 1 段＋Assumptions 2 段＋白噪声特例小节＋一般情形小节＋三段数值讨论
- **公式**：(7.84)–(7.98) 十五条逐幅核对；(7.84)(7.85)(7.86)(7.87)(7.88)(7.89)(7.90)(7.91)(7.92)(7.93)(7.94)(7.95)(7.96) 单行；(7.97)(7.98) 书内两行（编号排两行之间），落盘为 `aligned` 单条物理行、两行均以 `&` 起首使两行齐左；(7.90)(7.91)(7.97)(7.98) 的括号分式为 `\left(1-\frac{\varphi_y}{\theta}\right)` 式；
- **参数条件**：三条核心式条件排式右同一行（`\theta>0`／`0<\beta<1,\quad \kappa>0`／`\varphi_\pi>0,\quad \varphi_y\ge0.`），AR-1 三式统一 `-1<\rho<1`；
- **图/表/注**：本批 **0 图 0 表 0 注**（p369–p373 无 figure/table/footnote 标记），故未裁图、未跑 `check_figure_edges`
- **体例实证**：①en dash 三处（(7.84)–(7.85)、(7.87)–(7.89)、(7.92)–(7.94)，2× 放大实证）；②em dash 三处（p371「of the model—such as those」「Section 7.10—is」、p372「three equations—one involving」）；③斜体照印 $IS$（p369 两处新 Keynesian *IS* curve、p370 一处 Equation (7.84) is、p371 一处 The *IS* shock、p373 两处）、*forward-looking interest-rate rule*（p369 跨行断词，italic 覆盖整短语）、`AR-1`、`white-noise`、`non-sunspot`、`one-for-one` 连字符；④`Galí` 重音照印（p369、p372 各一处）；⑤数值照印 θ=1、κ=0.172、β=0.99、φπ=0.5、φy=0.125 与 −0.17／−1.54／−0.53／0.77／0.17／1.54／0.53／0.23／−0.76／1.72／0.38；⑥`Section 3.4.1.1` 点号层级照印；⑦段首缩进全批 21 段按 x0 判（x0≈81.4／70.7 为缩进，≈69.5／58.7 为展示式后续段或跨页续段，不缩进）
- **页面**：`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`；页脚抽核 p369=350／p373=354（== PDF −19）
- **自查**：`audit_md --pages 328-373 → PASS`（`$$` 196＝98 块、tag 7.1–7.98 连续无缺号、注 1–17 双向齐、`[block]`/`[format]`/`[link]` 全 0、图引 3 张解析失败 0）；`[cover]` 未命中集中在连字符断词碎片与 p373 下 7.9 正文（本批不录，属正常）
- **返工点**：首轮落盘漏写「An important and instructive special case…」整段与 (7.92)–(7.94) 三式（只把后文「If (7.92)–(7.94)」留在正文），比对 dump 段数与式号后补入，块数由 12 恢复为 15
- **落盘**：md 追加 12 891 字节（111 827 → 124 718，含 front matter progress 更新）、709 → 787 行（LF，CR 0）
- **缩览**：`view\ch7-08-pages-s.jpg`（1960×1842，5 页 3×2）


#### 7-9 已录（2026-11-30）

- **小节**：7.9 The Forward Guidance Puzzle
- **页区间**：p373 y=412.4–p379 y=70.7 / 印刷 354–360 上部，**实测 7 页**（p373 仅下部 7.9 标题与引言，p379 仅上部至 7.10 两行标题）
- **结构**：4 个 `###`——The Experiment（p374 y=69.9）／Forward Guidance about the Real Interest Rate（p375 y=331.1）／Forward Guidance about the Real Interest Rate（p377 y=403.6）／Discussion（p378 y=201.2）；p377 副题与 p375 同名（各 5× 放大实证，均作「Real」），而其下正文「Now return to our focal experiment … departure of the *nominal* interest rate」，属原文重复，照印不改，已记 `errata.md`
- **式**：(7.99)–(7.104) 六条；(7.99) `\dot{y}(t)=\frac{1}{\theta}[i(t)-\pi(t)]`、(7.100) `\dot{\pi}(t)=\rho\pi(t)-\kappa y(t)`、(7.101) 四行 `aligned`（y_t=／=−1/θ r_t−1/θ E_t[r_{t+1}]+…／=···／=−1/θ(r_t+…+E_t[r_{t+N}])+…）书内编号在 `=\cdots` 行右端、(7.102) `\frac{1-e^{\rho t}}{\rho}\frac{\kappa}{\theta}+e^{\rho t}\frac{\kappa}{\theta},\quad -T\le t\le 0`、(7.103)(7.104) `\frac{\kappa}{2\theta\gamma}`／`\frac{-1}{2\theta\gamma}` × `e^{\rho t/2}` × 方括号两括号项（括号内 ρ/2±γ∓1、γ+1−ρ/2、ρ/2+κ/θ−γ、ρ/2+γ+κ/θ）
- **图/表/注**：本批 **1 图 0 表 3 注**——FIGURE 7.4 在 p377；注 18（p374 页底 534.7）、注 19（p375 页底 564.6）、注 20（p378 页底 574.5）
- **裁图**：窗 (96,69,356,257) pt，600dpi 灰度矢量 clip，按墨迹收边得 2109×1521，图注两行不入图；四角 1:1（`q_fig7-4_TL/TR/BL/BR`）复核轴标、刻度、双曲线与末端「rate」完整；`check_figure_edges.py --dir images\chapter7 → EDGE-CHECK: OK (4 张，切字 0)`
- **体例实证**：①en dash（(7.84)–(7.86)、(7.99)–(7.100)、Chapters 24–25）；②em dash 一处（p377「is enormous—inflation rises」）；③斜体照印 *forward guidance puzzle*、*forward guidance*（p374 跨行断字 forward guid-ance，italic 覆盖整短语）、*real*（p375）、*nominal*（p377）、*cumulative*（p376）、$IS$（p373、p375×2、p376、p378）；④`Werning (2012)`、`Carlstrom, Fuerst, and Paustian, 2015`、`Del Negro, Giannoni, and Patterson, 2015`、`Haberis, Harrison, and Waldron (2014)`、`Kiley (2016)`、`McKay, Nakamura, and Steinsson (2016)` 照印；⑤图轴标 `Reduction in nominal interest rate`（实线，陡升）／`Reduction in real interest rate`（虚线，近线性）
- **页面**：`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页眉抽核 p374=355／p379=360（== PDF −19）
- **自查**：`audit_md --pages 328-379 → PASS`（`$$` 208＝104 块、tag 7.1–7.104 连续无缺号、注 1–20 双向齐、`[block]`/`[format]`/`[link]` 全 0、图引 4 张解析失败 0）；`[cover]` 未命中仍为连字符断词碎片，p379 25 处属 7.10 正文（本批不录，正常）
- **落盘**：md 追加 14 223 字节（124 718 → 138 941，含 front matter progress 更新）、787 → 858 行（LF，CR 0）
- **缩览**：`view\ch7-09-pages-s.jpg`（3272×2316，7 页 4×2）

#### 7-10 已录（2026-11-30）

- **小节**：7.10 Other Elements of Modern New Keynesian DSGE Models of Fluctuations
- **页区间**：p379 y=70.7–p384 y=295.9（止于 `## Problems` 标题）/ 印刷 360–365 上部，**实测 6 页**（p379 仅上部至 7.10 两行标题与 Aggregate Supply 首两段，p384 仅上部至 Problems 标题）
- **结构**：5 个 `###`——Aggregate Supply（p379 y=334.7）／Aggregate Demand（p380 y=142.2）／Credit-Market Imperfections（p381 y=68.9）／Policy（p382 y=140.6）／Discussion（p383 y=68.9）；全节 22 段（首段顶格、其余缩进；跨页续段 p382/69.6 与 p384/69.6 两处不缩进）
- **式**：仅 (7.105) 一条——工资型新凯恩斯菲利普斯曲线 `\pi_t^w=\beta E_t\left[\pi^w_{t+1}\right]+\kappa_w y_t`，书内两行（第二行仅 `+\kappa_w y_t,`），编号在右 x=362.5，落盘单行 `tag` 在 `$$` 前
- **图/表/注**：本批 **0 图 0 表 1 注**——注 21（p380 页底 542.6，三句，讲模型一般不给现金流投资角色、rule-of-thumb 假设为何可替代这一复杂化、信用市场不完美模型的自然含义）
- **体例实证**：①en dash 一处（p381「The crisis of 2008–2009」，3× 放大核，非 hyphen）；②em dash 两处（p379「new Keynesian Phillips curve—notably its implication that an anticipated disinflation is associated with an output boom—is weak」、p384「But another possibility—and the one that in fact occurred—was」，各 3–4× 放大核）；③斜体照印 *IS*（p380 三处，均作「new Keynesian *IS* curve」）、*habit formation*（p380 跨行断字 habit forma-tion，italic 覆盖整短语）；④连字符词照印 non-Walrasian、profit-maximizing、open-economy、rule-of-thumb、liquidity-constrained、credit-market、financial-market、micro-founded、welfare-based、short-term、real-time；⑤人名重音照印 `Galí (2015, Chapter 8)`、`Cúrdia and Woodford (2015)`、`Edge and Gürkaynak, 2010`；⑥文献串照印 `Christiano, Eichenbaum, and Evans (2005)`、`Erceg, Henderson, and Levin (2000)`、`Smets and Wouters (2003)`、`Christiano, Motto, and Rostagno (2010)`／`(2003)`、`Gertler and Karadi (2011)`、`Obstfeld and Rogoff (2002)`、`Corsetti and Pesenti (2005)`、`Benigno and Benigno (2006)`
- **页面**：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；页眉抽核 p380=361／p384=365（== PDF −19）；p384 页眉左栏为小节名「Problems」（章名在右），勿与下方 `## Problems` 标题混
- **自查**：`audit_md --pages 328-384 → PASS`（`$$` 210＝105 块、tag 7.1–7.105 连续无缺号、注 1–21 双向齐、`[block]`/`[format]`/`[link]` 全 0、图引 4 张解析失败 0）；`[cover]` 未命中全为连字符断词碎片（p384 另含 7.11 Problems 未录词，属预期）
- **落盘**：md 追加 15 606 字节（139 111 → 154 717），前 matter `progress` 改写后 154 926 字节；857 → 917 行（LF，CR 0）
- **缩览**：`view\ch7-10-pages-s.jpg`（2456×2316，6 页 3×2）

#### 7-11 已录（2026-11-30，第 7 章闭环）

- **小节**：Problems（章末）
- **页区间**：p384 y=295.9–p386 章末 / 印刷 365–367，**3 页**（p387 为 Chapter 8 章题页，故本章止于 p386 末行）
- **结构**：`## Problems`（p384 y=295.9，15.9pt）；12 题 7.1–7.12（题干 9.0pt、题号 x0≈69.1、题目正文 x0≈90.2）；含小问者 7 题——7.3(a)(b)(c)、7.6(a)(b)(c)、7.7(a)(b)、7.8(a)(b)(i)(ii)、7.9(a)(b)、7.11(a)(b)(i)(ii)(iii)、7.12(a)(b)；7.1、7.2、7.4、7.5、7.10 为整段题干（7.6、7.7 内含缩进续段）
- **式**：无编号式；行内数学为主——7.1 `fp_t^1+(1-f)p_t^2`／`(1-f)p_t^1+fp_t^2`；7.2 损失 `(p_{it}-p_t^{\ast})^2+(p_{it+1}-p_{t+1}^{\ast})^2`；7.6 `p_t=(1-\lambda^t)m_1`；7.8 两处定积分 `(1/T)\int_{\tau=0}^{T}x(t-\tau)d\tau` 与 `(1/T)\int_{\tau=0}^{T}E_t m(t+\tau)d\tau`，及 `m(t)=t[1-(t/2T)]g`；7.11(a) 分式 `\frac{\phi(1-e^{-\alpha i})}{[1-(1-\phi)(1-e^{-\alpha i})]}`；7.11(b)(ii) 通胀 `\dot{p}(t)`；7.12 `r_t=\phi_{\pi}\pi_t+\phi_y y_t+u_t^{MP}`
- **图/表/注**：本批 **0 图 0 表 0 注**
- **体例实证**：①`Caplin–Spulber`（7.7 两处）、`Mankiw–Reis`（7.11）en dash；②7.3(c) em dash 对「Taylor model—that nominal disturbances continue to have real effects after all prices have been changed—still hold」；③7.12(a)「(7.92)–(7.94)」为区间 en dash（1200dpi 放大核，非 hyphen）；④7.7「simple two-sided Ss policy」的 `Ss` 为**正体**（1600dpi 放大核，与 7-5 的 `Ss` 记载口径一致：正体、非斜体）；⑤人名照印 `Caplin and Leahy, 1991`、`Ball, 1994a`
- **原书疑误**：p385（印刷 366）7.7 第二段「that is, `p_t-p_t^{\ast}` is distributed uniformly on `[X,X+S]`」——同段前句与 7.7(a) 均以 `p_i-p_t^{\ast}` 为对象，此处下标 `i→t` 疑为笔误；照印不改，已记 `errata.md`
- **页面**：`PAGE-CHECK: OK (3 页, 缺 0, 白 0)`；页眉抽核 p385=366／p386=367（== PDF −19）；p384 页眉左栏为小节名「Problems」、p386 同
- **自查**：`audit_md --pages 328-386 → PASS`（`$$` 210＝105 块、tag 7.1–7.105 连续无缺号、注 1–21 双向齐、`[block]`/`[format]`/`[link]` 全 0、图引 4 张解析失败 0）；`[cover]` 未命中仅 p376/p385/p386 三处断词碎片（mathemat、mization、pected、gregate），属本书常态
- **落盘**：md 追加 8 214 字节（154 926 → 163 141）、917 → 989 行（LF，CR 0）
- **缩览**：`view\ch7-11-pages-s.jpg`（3217×1520，3 页 3×1）
- **章级结论**：第 7 章 11 批（7-1…7-11）自此全部落盘，全章闭环（p328–p386 / 印刷 309–367；编号式 (7.1)–(7.105)、注 1–21、图 4 幅、题 7.1–7.12）

#### 8-1 已录（2026-11-30，第 8 章开工）

- **小节**：章题页 + 章引言 + 8.1 Consumption under Certainty: The Permanent-Income Hypothesis
- **页区间**：p387–p394 页末 / 印刷 368–375，**8 页**（止于 p395 y=70.0 的 8.2 标题；该页顶无上一节续文）
- **结构**：p387 章题页（`Chapter 8` 33.9pt / `CONSUMPTION` 20.9pt，正文首段 y=195.9、页脚 368）；`## 8.1` 两行标题（p388 y=68.8／86.2）；5 个 `###`——Assumptions（388/115.0）、Behavior（388/382.8）、Implications（389/194.7）、What Is Saving?（389/559.0）、Empirical Application: Understanding Estimated Consumption Functions（390/379.8 两行）
- **式**：(8.1)–(8.12) 十二条连续无缺号；(8.6)、(8.11)、(8.12) 原书为两／三行右侧单号式，落盘 `aligned`＋tag 置块末；`Y^{P}` 无下标写法照印
- **图/表/注**：FIGURE 8.1 一幅（p391，三面板 (a)(b)(c) 上下排＋共用图注两行 y=548.0–568.0），已裁入库；**0 表**；注 1（p388 页底）／注 2（p390）／注 3（p392）／注 4（p393）／注 5（p394）
- **体例实证**：①章引言首段 em dash 对「investment—in physical capital … research and development—is」；②正文 en dash「pp. 96–97」（区间）；③斜体照印 *permanent income*、*transitory income*、*proportion*、*Keynesian* 语境词；④**方括号交叉引用**「(see [8.1])」（注 1）、「(see [8.12])」（p394 正文），与本章 `(8.x)` 式号并存，照印不改；⑤`Cov(Y_i^{P}+Y_i^{T},Y_i^{P}+e_{it})` 下标照印
- **照印不改**：p393 第三段「permanent and temporary income」（同段前文及全章均作 transitory）；p394 末句「as shown in panel (b)」小写 p（同段前文作「Panel (b)」）
- **页面**：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`；页眉抽核 p387=368／p394=375（== PDF −19）；章级 `PAGE-CHECK: OK (52 页, 缺 0, 白 0)`／`DUP: OK（52 页，0 组近似重复）`
- **自查**：`audit_md --pages 387-394 → PASS`（`$$` 24＝12 块、tag 8.1–8.12 连续、注 1–5 双向齐、图引 1 张解析失败 0、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`[cover]` 未命中仅连字符断词碎片；`EDGE-CHECK: OK (1 张，切字 0；L0.01 T0.00 R0.00 B0.00)`
- **落盘**：新建 `markdown\08-chapter08.md`（front matter + 章引言 + 8.1），18,157 字节 / 128 行（LF，CR 0）
- **缩览**：`view\ch8-01-pages-s.jpg`（3040×2152，8 页 4×2）

#### 8-2 已录（2026-11-30）

- **小节**：8.2 Consumption under Uncertainty: The Random-Walk Hypothesis
- **页区间**：p395 y=70.0–p397 页末 / 印刷 376–378，**3 页**（止于 p398 y=69 的 8.3 标题；该页顶仅页眉行带，0 段续文）
- **结构**：`## 8.2` 两行标题（p395 y=70.0／87.5，15.9pt）；2 个 `###`——Individual Behavior（395/116.2）、Implications（396 页内）
- **式**：(8.13)–(8.24) 十二条连续无缺号；(8.20)(8.22) 原书为双行右侧单号式，落盘 `aligned` 单条物理行；`$e_t$`、`$E_1[\bullet]$`、`$u(\bullet)$`、`$Y_t'$`（撇号＋下标）照印
- **图/表/注**：**0 图 0 表**；注 6（p396 页底，注 *martingale* 斜体）、注 7（p397 页底）
- **体例实证**：①段首缩进按原书实况分两种——紧接展示式的段落**顶格**（p395「We will assume…」、p396「That is…」「This is Hall's famous result…」、p397「where the second line…」「From (8.17)…」「Equation (8.22) states…」），接正文段者用 `　`；②(8.14)(8.15)「for t = 2,3,…,T」用 `\quad\text{for }t=2,3,\ldots,T.`；③(8.18) 句末逗号照印；④注 7 内「(equation [8.19])」**方括号**式互引照印
- **照印不改**：p395「(the $Y_t'$s)」撇号写法；p396「$TC_1$」中 T 斜体；p397「$A_1=A_0+Y_1-C_1$」无下标修饰
- **页面**：`PAGE-CHECK: OK (3 页, 缺 0, 白 0)`；页眉抽核 p395=376／p397=378（== PDF −19）
- **自查**：`audit_md --pages 387-397 → PASS`（`$$` 48＝24 块、tag 8.1–8.24 连续、注 1–7 双向齐、图引 1 张解析失败 0、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`[cover]` 未命中仅断词碎片（individ／vidual／consump／pected）
- **落盘**：md 追加 7,083 字节（18,157 → 25,203），128 → 200 行（LF，CR 0）
- **缩览**：`view\ch8-02-pages-s.jpg`（2280×1076，3 页 3×1）

#### 8-3 已录（2026-11-30）

- **小节**：8.3 Empirical Application: Two Tests of the Random-Walk Hypothesis
- **页区间**：p398 y=69–p404 y=433 / 印刷 379–385，**7 页**（止于 8.4 标题；p398 页顶仅页眉行带「8.3 Two Tests…」＋页码 379）
- **结构**：`## 8.3` 两行标题（p398 y=69／86，「8.3 Empirical Application: Two Tests of the」＋「Random-Walk Hypothesis」）；3 个 `###`——Campbell and Mankiw's Test Using Aggregate Data（398）、Hsieh's Test Using Household Data（400）、Discussion（403）
- **式**：仅 (8.25)(8.26) 两条；(8.25) 双行式落 `aligned` 单条物理行（`\equiv` 续行），tag 置块末（原书 tag 印首行右端、末行 `\equiv` 无号）；(8.26) 一行式含 `\ln\left(\frac{…}{…}\right)`、两个内层 `\frac`、`a'_2X_{hy}`
- **图/表/注**：**0 图 0 表**；注 8（p398 页底）、注 9（p398 页底，长注，含 *excess smoothness* 定义＋「(8.22)／Flavin (1993)／Problem 8.6」）、注 10（p400 页底两段，含 *overidentifying restrictions*、`R^2`、`\chi^2`、`a_1`）
- **体例实证**：①段首缩进——紧接展示式者顶格（p399「where $e_t$…」、p401「Here $h$ indexes…」、p403「Hsieh's finding is unusual…」），接正文段者 `　`；②正文内方括号互引「(see [8.1])」式在注 1／注 9 并存，照印；③页眉页码在页顶外角，`get_text` 抓不到，须裁右角条带目视
- **照印不改**：`1953–1986`（en dash，文字层丢空格）、`\$1000`（币种留正文）、`(−0.064, 0.065)`（U+2212 负号）、`a'_2` 撇号＋下标、*Q3*/*Q4*/*PFD*/*FamilySize* 斜体、`That is—in contrast to … Section 3.6—this is a case` 双 em dash、`Hsieh's and Kueng's work demonstrate` 复数动词、`approxi-mately`／`litera-ture` 类断词已并回整词
- **页面**：`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页眉抽核 p398=379／p404=385（== PDF −19；p403=384 由算术）
- **自查**：`audit_md --pages 387-404 → PASS`（`$$` 52＝26 块、tag 8.1–8.26 连续、注 1–10 双向齐、图引 1 张解析失败 0、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`[cover]` 未命中为断词碎片（p404 的 15 处多属未录的 8.4 正文，属预期）
- **落盘**：md 追加字节（25,203 → 45,702 / 200 → 270 行，LF，CR 0）；front matter `progress` 改 8-3
- **安全审核**：p403 下带整条 `r403_2.jpg` 被内容安全审核拦截，拆 7 条窄带（470–560／555–600／595–652／430–490／395–440／340–400／300–345）逐个读通过
- **缩览**：`view\ch8-03-pages-s.jpg`（2800×1982，4+3）

#### 8-4 已录（2026-11-30）

- **小节**：8.4 The Interest Rate and Saving
- **页区间**：p404 y=432.7–p408 y=479.9 / 印刷 385–388，**5 页**（8.4 标题与 8.3 末段同页；止于 8.5 标题上方 0 段）
- **结构**：3 个 `###`——The Interest Rate and Consumption Growth（p404）、The Interest Rate and Saving in the Two-Period Case（p406）、Complications（p406）
- **式**：(8.27)–(8.30) 四条连续；(8.27)（预算约束现值式）与 (8.28)（CRRA 效用）均含 `\sum_{t=1}^{T}\frac{1}{(1+r)^t}` 形式；(8.29) 含 `C_t^{-\theta}` 与 `C_{t+1}^{-\theta}`；(8.30) 含 `\left(\frac{1+r}{1+\rho}\right)^{1/\theta}`，句末句点置 tag 前
- **图**：FIGURE 8.2（p407 整页，三面板 (a)(b)(c) 纵向；合裁一张，图注行不入图）
- **注**：注 11（p408 页底，原文排在 8.5 标题之下，但注释对象是 8.4 末句，故排在 8.4 正文末、8.5 标题之前）
- **体例实证**：①「接展示式者顶格」本批三例（p405 两处 `where` 句、p405 `We can rearrange…`）；②图位置按阅读序落在 `Complications` 首段之后（原书 p407 在 p406 与 p408 之间），故图块夹在「…limited.」与「　First, …」之间；③`-(1+r)` 用 ASCII 连字符负号照印
- **照印不改**：`(C_1,C_2)`／`(Y_1,Y_2)` 元组式无空格、`Hall (1988b)` 年份带 b、`Summers, 1981a` 年份带 a、`constant-relative-risk-aversion` 连字符
- **页面**：`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`；页眉抽核 p404=385／p408=389（均 == PDF −19）
- **自查**：`audit_md --pages 387-408 → PASS`（`$$` 60＝30 块、tag 8.1–8.30、注 1–11 双向齐、图引 2 张解析 0 失败）；`[cover]` p408 未命中 7 处多为未录的 8.5 首段词
- **落盘**：md 45,702 → 54,465 字节 / 270 → 330 行（LF，CR 0）；front matter `progress` 改 8-4
- **裁图**：`images/chapter8/fig8-2-interest-rate-two-period-case.png`（1906×3967，L 灰度；源=600dpi 矢量页直裁 / 增强=无 / 加边=无；`EDGE-CHECK: OK (2 张，切字 0)`）
- **缩览**：`view\ch8-04-pages-s.jpg`（3500×991，5×1）

#### 8-5 已录（2026-11-30）

- **小节**：8.5 Consumption and Risky Assets
- **页区间**：p408 y=479.9–p417 y=234.5 / 印刷 389–398，**10 页**（8.5 标题与 8.4 末段同页；止于 8.6 标题上方 0 段）
- **结构**：5 个 `###`——The Conditions for Individual Optimization（p409 y=69.5）、Example: Asset Holdings with a Mean-Variance Objective Function（p410 y=281.8，原书断两行）、The Mutual Fund Separation Theorem（p413 y=200.4）、The Consumption CAPM（p414 y=157.4）、Empirical Application: The Equity-Premium Puzzle（p415 y=225.4）
- **式**：(8.31)–(8.59) 二十九条；(8.31)(8.49) 为 `E_t\left[\sum_{k=1}^{\infty}\frac{1}{(1+\rho)^k}…\right]` 期望求和式；(8.33)(8.57)(8.59) 大括号/续行落 `aligned`；(8.45) 含 `\left.\frac{\partial X_1}{\partial\sigma_{12}}\right|_{\sigma_{12}=0}`；(8.46)–(8.48) 撇号转置 `X'\Sigma X`、`2X'\Sigma=\lambda\mu`、`X=\frac{\lambda}{2}\Sigma^{-1}\mu`；(8.56) 用 `\simeq` 与 `\frac{1}{2}`
- **图/表/注**：**0 图 0 表**；注 12（p410 页底：`u(\bullet)` 二次型、`\operatorname{Var}(C)`、Problem 8.14）、注 13（p415 页底：*market betas*）、注 14（p416 页底：连续时间情形可无近似推导 (8.58)）、注 15（p417 页底：六类解释清单，原文在 8.6 标题之前，注释对象为 8.5 末句）
- **体例实证**：①段首缩进——接展示式者顶格（p409「where $\operatorname{Cov}_t(\bullet)$…」、p411「where the $\sigma_i^2$'s…」、p411「The first-order conditions…」、p413「which implies」、p416 三处），接正文段者 `　`；②`## 8.5` 为单行标题（原书未断行）；③`###` 标题断行照原书（Example 那条 `Function` 另起一行）
- **照印不改**：`To see the implications (8.31)` 原书漏 `of`（已登记 errata）、`(see equation [8.33])` 方括号互引、`0.40(0.036)(0.167)`、`0.08/[0.33(0.013)(0.168)]` 连写、`1890–1979` en dash、`standard deviation—mean plane` 双 em dash、`avoid—or better yet, sell short—assets` 双 em dash、`Tobin, 1958` 无年份字母
- **页面**：`PAGE-CHECK: OK (10 页, 缺 0, 白 0)`；页眉抽核 p409=390／p413=394／p417=398（均 == PDF −19）
- **自查**：`audit_md --pages 387-417 → PASS`（`$$` 118＝59 块、tag 8.1–8.59、注 1–15 双向齐、图引 2 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`[cover]` p417 未命中 12 处全属未录的 8.6 正文（预期）
- **落盘**：md 54,465 → 77,954 字节 / 330 → 505 行（LF，CR 0）；front matter `progress` 改 8-5
- **缩览**：`view\ch8-05-pages-s.jpg`（3548×2006，5×2）

#### 8-6 已录（2026-11-30）

- **小节**：8.6 Beyond the Permanent-Income Hypothesis
- **页区间**：p417 y=234.5–p426 y=526.5 / 印刷 398–407，**10 页**（8.6 标题与 8.5 末注同页；止于 8.7 标题上方 0 段）
- **结构**：6 个 `###`——Background: Buffer-Stock Saving（p417 y=280.7）、Precautionary Saving（p418 y=351.8）、Liquidity Constraints（p421 y=333.7）、Empirical Application: Credit Limits and Borrowing（p424 y=68.9 单行）、Departures from Complete Optimization（p425 y=331.9）、Conclusion（p426 y=382.7）
- **段落**：正文 14 段，跨页续段 4 处（p418→p421「relative risk aversion…2.5 percentage points」、p421→p422「sharp fall in consumption…」、p422→p423「strictly less than…」、p425→p426「…Weinberg, 2001)」）
- **式**：(8.60)–(8.67) 八条；(8.60) `\rho\simeq\rho+\theta E[g^c]-\frac{1}{2}\theta(\theta+1)\operatorname{Var}(g^c)`；(8.61) 解出 `E[g^c]`；(8.62)(8.63) `aligned` 双行（(8.62) 的 `\Big[`…`\Big]` 跨行配对）；(8.64) `\min\left\{…\right\}`；(8.65)(8.66) 不等式大分式；(8.67) 信用卡限额回归，`+\cdots+` 与 `b_{12}` 由 1200dpi 放大确认
- **图/表/注**：FIGURE 8.3（p420，双面板 (a)(b) 合一张）；**0 表**；注 16–20 逐页页底（16 p418、17 p420、18 p421、19 p423、20 p424）
- **体例实证**：①「接展示式者顶格」本批六例、接正文段者 `　`；②FIGURE 8.3 按讲解顺序插在「Panel (b) …raises the incentive to save.」段后（非页面实物位置）；③`###` 标题行数与断行照原书（Empirical Application 那条单行）
- **照印不改**：`assume $\bar{r}=\rho$`（text layer 抽不到横杠）、`households'`／`individual's`／`consumers'`／`$b$'s`／`$D^{jn}$'s` ASCII 撇号、`Gross and Souleles's`、`one-dollar`／`11-cent` 连字符、`t-13`、`future—when it is a year away, for instance—` 与 `Other factors—…—appear` 双 em dash
- **页面**：`PAGE-CHECK: OK (10 页, 缺 0, 白 0)`；页眉抽核 p417=398／p421=402／p426=407（均 == PDF −19）
- **自查**：`audit_md --pages 387-426 → PASS`（`$$` 134＝67 块、tag 8.1–8.67、注 1–20 双向齐、图引 3 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`[cover]` p426 未命中 12 处含 8.7 词（Dynamic／Programming／delves／deeper 等），属未录下节，预期
- **落盘**：md 77,958 → 103,152 字节（追加 25,194）；front matter `progress` 改 8-6
- **裁图**：`images/chapter8/fig8-3-third-derivative-marginal-utility.png`（2667×3684，L 灰度；源=600dpi 矢量页直裁 / 增强=无 / 加边=无；`EDGE-CHECK: OK (3 张，切字 0)`）；旧宽窗件移出交付目录至 `crops\fig8-3-wider-window-old.png`
- **缩览**：`view\ch8-06-pages-s.jpg`（4899×2838，5×2）

#### 8-7 已录（2026-11-30）

- **小节**：8.7 A Dynamic-Programming Analysis of Precautionary Saving
- **页区间**：p426 y=526.5–p432 y=288.9 / 印刷 407–413，**7 页**（8.7 标题两行起于 p426 页内；止于 p432 `Problems` 15.9pt 标题上方）
- **结构**：3 个 `###`——Assumptions（p427 y=217.1）、The Bellman Equation and the Solution of the Model（p428 y=147.9）、Discussion and Implications（p430 y=325.4）
- **段落**：正文 16 段，跨页续段 4 处（p426→p427 导语段、p428→p429「future labor incomes…」、p429→p430「has approximately converged…」、p430→p431「…the household's」→「target level of wealth…」）
- **式**：(8.68)–(8.75) 八条；(8.68) 单条展示行内含 `U=\sum_{t=0}^{\infty}\beta^{t}u(C_t)` 与四条约束（`0<\beta<1`、`u'(\bullet)>0`、`u''(\bullet)<0`、`u'''(\bullet)>0`）；(8.71) `C_t\le A_t+Y_t\quad\text{for all }t.`（`for all t.` 12pt 与 9pt 混排、由 1400dpi 放大确认）；(8.72)(8.73) `\max_{0\le C_t\le X_t}` 上下堆叠；(8.75) `\max\{…\}`；全部 8 条为单条物理行 `$$…\tag{}$$`
- **图/表/注**：FIGURE 8.4（p431 上半，C(X) 决策规则 + 45° 线，坐标 0–200、`X^{*}` 刻度 ≈169）；**0 表**；注 21（p427 页底）、22（p428 页底）、23（p430 页底）——注 21、22 同一段落挂两条，段末接 (8.71)，故两条注块排在 (8.71) 之后
- **体例实证**：①「接展示式者顶格」本批 7 例（p427「$C_t$ is…」「Notice…」「This assumption implies…」、p429「Equation (8.72) is…」「Proving…」、p430「But if $u'(X_t)…$」「Equation (8.72) implicitly defines…」），接正文段者 `　` 13 例（逐条见 `appendix-batches.md` 8-7 块）；②FIGURE 8.4 按讲解顺序插在「Figure 8.4 shows the decision rule…typical of models like this one.」段后（原书图版在 p431 版面上半、续文在其下）；③两行 `## 8.7` 标题照原书断行（第二行 `Precautionary Saving` 独立一行）
- **照印不改**：`$V^{0}(\bullet)$`／`$V(\bullet)$` 用 `\bullet`、`“the future,”`／`“initial”` 弯引号、`45-degree`／`one-for-one`／`hand-to-mouth`／`nitty-gritty` 连字符、`Carroll (2012)` 与 `Carroll shows` 同指不同写法
- **页面**：`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页眉抽核 p426=407／p428=409／p430=411／p432=413（均 == PDF −19）
- **自查**：`audit_md --pages 387-432 → PASS`（`$$` 150＝75 块、tag 8.1–8.75、注 1–23 双向齐、图引 4 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`[cover]` p432 未命中 16 处全属未录的 Problems 8.1–8.3 题干（预期）
- **落盘**：md 103,183 → 118,028 字节（追加 14,845）；front matter `progress` 改 8-7；`_ch8_07.txt` 14,844 B／89 行
- **裁图**：`images/chapter8/fig8-4-consumption-decision-rule.png`（2167×2076，L 灰度；源=600dpi 矢量页直裁 / 增强=无 / 加边=无；窗口 x=96–356／y=64–313 pt，墨迹余量 T66/B33/L47/R39 px；`EDGE-CHECK: OK (4 张，切字 0；灰带告警 0)`）
- **缩览**：`view\ch8-07-pages-s.jpg`（3922×2838，4×2，带页号标注）

#### 8-8 已录（2026-11-30）

- **小节**：Problems（第 8 章末批，全章闭环）
- **页区间**：p432 y=318.1–p438 页末 / 印刷 413–419，**7 页**（`Problems` 15.9pt 粗体标题在 p432 y=288.9，题 8.1 题干自 y=318.1 起；章末止于 p438，p439 为 Chapter 9 章题页）
- **结构**：仅 1 个 `###`（Problems），无更深小标题；20 题 8.1–8.20 无断号；小问一级 `　(a)`（x0≈89.3）、二级 `　　(i)`（x0≈106–110）；8.3／8.10／8.11／8.17／8.18 题内含一条另起缩进段（x0≈90–96，无小问字母）
- **题内小标题**：8.9(a)(b)(c) `**Deterministic bubbles.**`／`**Bursting bubbles.**`／`**Intrinsic bubbles.**`；8.13(a)(b) `**External habits.**`／`**Internal habits.**`；8.15(a)(i)–(iii) 三个标签为**斜体**（`*Commitment:*`／`*No commitment, naivete:*`／`*No commitment, sophistication:*`）；8.15(b) 印作 `(b)` 与 `(i)` 同行，落盘 `　(b)(i)`
- **式**：**全为行内公式，0 条编号展示式**（`$$` 增量 0、tag 仍止于 8.75）；要点：税式 `C_1+C_2/[1+(1-\tau)r]\le Y_1+Y_2/[1+(1-\tau)r]` 照印斜线、`C_1^{0}` 上标为零（非字母 o，放大件按字形核）、`[r/(1+r)]\{A_t+\sum_{s=0}^{\infty}E_t[Y_{t+s}]/(1+r)^s\}` 花括号照印（1200dpi 核）、`u(C_t)=C_t^{1-\theta}/(1-\theta)`（CRRA 斜线式，1400dpi 核）、`E[e^{x}]=e^{\mu}e^{V/2}`、`\lim_{s\to\infty}`、`\overline{Y}_2`、`e\equiv100/N`／`e\equiv200/N`、`(1-\delta)^{2}dX_t`、`g_t\equiv(C_t/C_{t-1})-1`、`\partial p/\partial\lambda`、`V^{0}(X)` 上标零、`V(X)=-\infty`、`\{10,100,100,100,\dots\}`
- **图/表/注**：**0 图**（本批 `drawings` 8–11 全为页眉线等、`get_images()`=0；全章图仍 FIGURE 8.1–8.4 四张）、**0 表**；注 24（p438 页底，接 8.17 第二段 `(Hint: If you get stuck, try it with N = 2, B = 300.)` 后的 `[24]`；900dpi 核末句 “completely different answers.”）
- **体例实证**：①题号与题名加粗（`**8.1. Life-cycle saving.**`；只带题号者 `**8.2.**`）；②`Problems` 后 0 段、`8.1` 前无空块；③段首缩进照原书——8.3／8.10／8.11／8.17 的第二段接正文者 `　`，8.18 题末句以 `:` 收尾后直接接 (a) 小问
- **照印不改**：`naivete`（8.15 与小问 (ii) 两次，原书无 é）、`MATLAB` 全大写、`one-half`／`one-time`／`constant-absolute-risk-aversion`／`constant-relative-risk-aversion`／`no-bubbles`／`time-inconsistent`／`value-function` 连字符、`(a)(i)`／`(a)(ii)`／`(b)(i)` 交叉引用、`“reference”` 弯引号、`individuals'`／`consumers'`／`household's` ASCII 撇号、`$dC$` 微分记号、正文 `Figure 8.4` 小写 Figure
- **页面**：`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页眉抽核 p432=413／p434=415／p436=417／p438=419（均 == PDF −19，拼条 `crops\head432_434_436_438.jpg`）
- **自查**：`audit_md --pages 387-438 → PASS`（`$$` 150＝75 块、tag 75 个、注 1–24 双向齐、图引 4 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0，三行式残留 0）；`[cover]` 未命中全属连字符断词碎片（Specif／dition／consump／sumption 等，本书常态）；结构复核：`**8.N.` 恰 20 条（1–20）、`##` 7 条（8.1–8.7）、`###` 28 条、`![]` 4 条对 `*FIGURE` 4 条、三连空行 0、正文 ASCII 双引号 0、`\tag` 出块 0
- **落盘**：md 118,017 → 139,033 字节（追加 21,078；`_ch8_08.txt` 21,077 B／180 行、597 个 `$` 每行成对）；front matter `progress` 改为第 8 章完成（7 个 `##`／28 个 `###`／式 8.1–8.75／注 1–24）
- **裁图**：本批 0 图；既有 4 张复核 `EDGE-CHECK: OK (4 张，切字 0；灰带告警 0)`
- **缩览**：`view\ch8-08-pages-s.jpg`（3922×2838，4×2，带页号标注）

#### 9-1 已录（2026-11-30）

- **小节**：章题页 + 章引言 + 9.1 Investment and the Cost of Capital（第 9 章开工批）
- **页区间**：p439 y=68.5–p442 页末 / 印刷 420–423，**4 页**（`Chapter 9` 17.9pt 粗体在 p439 y=68.5，`INVESTMENT` 次行；章引言 5 段 y=195.9／291.5／375.2／470.9／518.7）
- **结构**：`#` 1 个（章题）；`##` 1 个（9.1，15.9pt，p440 y=69.0 单行）；`###` 3 个（The Desired Capital Stock p440 y=97.8／The User Cost of Capital p440 y=499.2／Difficulties with the Baseline Model p441 y=443.8，均 12pt 粗）
- **式**：(9.1)–(9.5) 五条，全为单条物理行 `$$…\tag{}$$`；(9.1) `R_K(K,X_1,\dots,X_n)=r_K`（原书行内式、提为展示块）；(9.2) `R_{KK}(…)\frac{\partial K(…)}{\partial r_K}=1`；(9.3) `\frac{\partial K(…)}{\partial r_K}=\frac{1}{R_{KK}(…)}`；(9.4) 两行 `aligned`（分式 `\dot p_K(t)/p_K(t)`、外层 `\left[…\right]`）；(9.5) 单行长式 `\left[r(t)+\delta-\frac{\dot p_K(t)}{p_K(t)}\right](1-f\tau)p_K(t)`
- **图/表/注**：**0 图**（`get_images(full=True)`=0，drawings 8–15 全为页眉线与分式横线）、**0 表**；注 1（p441 页底，接 “…desired capital stocks.[1]”，公司所得税影响税后边际产品 `1-\tau`）／注 2（p442 页底，接 “…does not become infinite.[2]”，指 Section 7.10 调整投资成本 vs 调整资本存量；末句 “(Groth and Khan, 2010; Eberly, Rebelo, and Vincent, 2012).”）
- **体例实证**：①接小节标题的段顶格（「Consider a firm that can rent capital…」「Most capital is not rented…」「This simple model…」）；②接展示式而句意未尽者顶格（「That is, the firm rents…」「Solving this expression…」「Since $R_{KK}$ is negative…」「Thus the investment tax credit…」）；③接展示式而另起段落者 `　`（「This analysis ignores taxes…」，p441 y=220.0 x0=70.7＝奇数页页边 58.7+12）；④接正文段者 `　` 7 例；⑤斜体照印 `*q theory*`（p439 两处：首处整词组斜、次处仅 `q` 斜）、`*user cost of capital*`、`*Internal adjustment costs*`、`*External adjustment costs*`
- **边界实证**：p440 页面自带 running head「9.1 Investment and the Cost of Capital」(9.5pt，y=44)，正文标题 15.9pt 在 y=69.0，**标题上方 0 块**；p443 页眉 y=44、9.2 两行标题 y=69.3，**上方 0 块** → 9-1 止于 p442 页末、无溢块
- **照印不改**：`$X$'s` 用 ASCII 撇号、`R(\bullet)` 圆点作自变量占位、`profit-maximizing`／`financial-market`／`business-cycle` 连字符、`$-(1-\tau)$` 用 ASCII 减号
- **页面**：`PAGE-CHECK: OK (4 页, 缺 0, 白 0)`；页眉抽核 p440=421／p441=422／p442=423（均 == PDF −19）
- **自查**：`audit_md --pages 439-442 → PASS`（`$$` 10＝5 块、tag 9.1–9.5、注 1–2 双向齐、图引 0、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；结构复核 `#`1／`##`1／`###`3、三连空行 0、正文 ASCII 双引号 0；`[cover]` p439 未命中 3（justing／lyzing／vironments）、p440 2（Differ／entiating）、p441 7、p442 0，全属连字符断词碎片
- **落盘**：新建 `markdown/09-chapter09.md` 11,485 字节／74 行（含 front matter；正文片段 `_ch9_01.txt` 10,996 B）；front matter `progress` 写「第 9 章进行中：9-1 已录…9-2…9-9 待录」
- **缩览**：`view\ch9-01-pages-s.jpg`（1900×2692，2×2，带页号标注）

#### 9-2 已录（2026-11-30）

- **小节**：9.2 A Model of Investment with Adjustment Costs（Assumptions／A Discrete-Time Version of the Firm's Problem／The Continuous-Time Case 三个 `###`）
- **页区间**：p443 y=69.3–p448 y=353.5 / 印刷 424–429，**6 页（末页仅上部）**；原估值 p443–p447、实核 p448 上部 5 段＋(9.21)–(9.23) 仍属 9.2（9.3 标题在 p448 y=353.5，15.9pt 粗）
- **结构**：`##` 1 个（p443 y=69.3，原书两行标题「9.2 A Model of Investment with Adjustment」／「Costs」，落盘单行）；`###` 3 个（Assumptions p443 y=182.4／A Discrete-Time Version of the Firm's Problem p444 y=214.8／The Continuous-Time Case p447 y=259.6，均 12pt 粗）；正文 21 段（p448 页顶 y=44 的 running head「9.3 Tobin's q」不参与定界）
- **式**：(9.6)–(9.23) 十八条，全为单条物理行 `$$…\tag{}$$`；(9.6) `\Pi` 连续时间目标函数、(9.7) `\tilde\Pi` 离散时间目标函数（两符号文字层全丢，读件定形）；(9.8)(9.9) `\mathcal{L}`／`\mathcal{L}'`（引入 `q_t`）；(9.10)(9.11) 投资一阶条件；(9.12)(9.13)(9.14) 资本一阶条件与 `\Delta q_t` 化简；(9.15) 跨期一致性；(9.16) `MB` 极限式；(9.17) 四行链式 `aligned`（tag 排块末，原书排在第 2 行右侧）；(9.18)(9.19) 横截性两版本；(9.20) 现值哈密顿；(9.21)(9.22)(9.23) 连续时间三条件（(9.22) 右端 `-\dot q(t)`）
- **图/表/注**：**0 图**（p443–p448 `get_images(full=True)`=0，drawings 11–16 条全为页眉线/分式横线/大括号）、**0 表**；注 3、4（p443 页底）／注 5、6（p444 页底）／注 7（p447 页底）／注 8（p448 页底，印在 9.3 标题下方，随其标记段「…characterize the firm's behavior.[8]」归 9.2）
- **体例实证**：①`\kappa` 为厂商资本存量、`K` 为总量资本（9.1 中两者均用 `K`）；②`\dot\kappa` 与 `\dot q`、`\dot\lambda` 均照印；③接小节标题者顶格、接展示式另起段者 `　`（21 段中 16 段 `　`、9 段顶格）；④斜体照印 `*calculus of variations*`（跨行断词 `calcu-/lus`）、`*transversality condition*`、`*current-value Hamiltonian*`（跨行 `Hamil-/tonian`）、`*control variable*`、`*state variable*`、`*costate variable*`、`*present-value Hamiltonian*`；⑤互引括号照印混用（圆括号 (9.x) 与方括号 [9.x]）；⑥注块集中排在本节末
- **照印不改**：`time-$t$ dollars`／`period-$(t+1)$ dollars` 中斜体 `t`、`$\pi'(\bullet)<0$`／`C''(\bullet)>0` 圆点占位、`firm's`／`other's`／`q$'s` ASCII 撇号、`upward-sloping`／`profit-maximizing`／`present-value`／`discrete-time`／`continuous-time` 连字符
- **页面**：`PAGE-CHECK: OK (10 页, 缺 0, 白 0)`；页脚抽核 p443=424／p445=426／p447=428（均 == PDF −19）
- **自查**：`audit_md --pages 439-448 → PASS`（`$$` 46＝23 块、tag 9.1–9.23 连号无缺、注 1–8 双向齐、图引 0、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；结构复核 `## 9.2` 1／三个 `###` 各 1、三连空行 0、正文 ASCII 双引号 0；`[cover]` p443–p447 未命中 0–1（断词碎片）、p448 未命中 11 属 9.3 未录正文（下批范围），非漏段
- **落盘**：md 11,485 → 26,139 字节／199 行（追加片段 `_ch9_02.txt` 14,510 B）；front matter `progress` 改为「9-1、9-2 已录…9-3…9-9 待录」
- **缩览**：`view\ch9-02-pages-s.jpg`（2280×2152，3×2，带页号标注）

#### 9-3 已录（2026-11-30）

- **范围**：9.3 Tobin's q 全节，p448 y=353.5（15.9pt 粗标题）–p450 y=211.6（9.4 Analyzing the Model 标题上方）/ 印刷 429–431，3 页（首页仅标题以下、末页仅上部）
- **结构**：`##` 1 个；`###` 0 个；正文 7 段（p448 y=381.6 顶格／465.3；p449 y=69.6／201.1／308.7／404.4；p450 上部 y=69.6／93.5，第 6 段跨页续接）；(9.24) 一条；注 9 一条；**0 图 0 表**
- **边界修正**：原估值 9-3 = p448–p449，实核 p450 y=69.6／93.5 两段（“when it chooses the path of its capital stock optimally—is proportional…are equal.”＋“In other models…”）仍属 9.3 → 止点改 p450 y=211.6，9-4 起点同改，**批号不变**
- **文字层丢符（读件定形）**：p449 两处 `\Pi`（y=380「lifetime profits, Π, rise less than proportionally」／y=499.5「the value of Π when it chooses…」）；注 9 的 `C(\dot\kappa/\kappa)\kappa` 丢成 `C(\kappa/\kappa)\kappa`、`\dot\kappa` 丢成 `\kappa`
- **斜体照印**：`*sufficient statistic*`（p448 跨行断词 `suffici-/ent` 跨行）、`*Tobin's q*`、`*marginal q*`、`*average q*`；变量 `$q$` 全篇斜体数学
- **自查**：`audit_md --pages 439-450 → PASS`（`$$` 48＝24 块、tag 9.1–9.24 连号无缺、注 1–9 双向齐、图引 0、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`PAGE-CHECK: OK (3 页, 缺 0, 白 0)`；`[cover]` p448–p449 未命中 0–1（断词碎片）、p450 未命中 10 属 9.4 未录正文（下批范围），非漏段
- **落盘**：md 26,243 → 31,074 字节／220 行（追加片段 `_ch9_03.txt` 4,830 B）；front matter `progress` 改为「9-1、9-2、9-3 已录…9-4…9-9 待录」
- **缩览**：`view\ch9-03-pages-s.jpg`（1916×906，3×1）

#### 9-4 已录（2026-11-30）

- **范围**：9.4 Analyzing the Model 全节，p450 y=211.6（15.9pt 粗标题）–p454 y=151.1（9.5 Implications 标题上方）/ 印刷 431–435，5 页（首页仅标题以下、末页仅上部）
- **结构**：`##` 1 个；`###` 1 个（The Phase Diagram，p452 y=369.8）；正文 9 段（p450 y=239.8／323.5／428.1／477.7／535.8；p452 y=394.8／478.5；p453 y=345.3／381.2／416.6，其中 p452 y=478.5 段跨页续到 p453 y=345.3）；(9.25)(9.26) 两条；注 10–11 两条；**4 图 0 表**
- **边界修正**：原批次表 9-4 = p450–p453／431–434／4 页，实核 p454 上部 y=69.6–116.0（“to increase or decrease their capital stocks…losses.[11]”）仍属 9.4 → 止点改 p454 y=151.1，9-5 起点同改，**批号不变**
- **插图**：FIGURE 9.1–9.4，全为矢量图（`get_images(full=True)`=0），600dpi 页重渲裁、灰度、零增强、不加白边；成品 `images\chapter9\fig9-1-dynamics-of-capital-stock.png`（2173×2093）、`fig9-2-dynamics-of-q.png`（2157×2071）、`fig9-3-phase-diagram.png`（2205×2071）、`fig9-4-saddle-path.png`（2179×2073）；四边余量 51/49/52/32，`EDGE-CHECK: OK (4 张，切字 0)`
- **图位取舍**：9.1–9.3 按原书印刷顺序集排于 p450 正文之后、`### The Phase Diagram` 之前；9.4 原印 p453 页顶（跨页段之前），为避免切断同一段，置于引用句「This saddle path is shown in Figure 9.4.」所在段之后
- **文字层丢符（读件定形）**：`\dot K`／`\dot q` 全篇丢点（文字层作 `K`／`q`，p450 与 p452 共 6 处）；p452 y=478.5 段两破折号插入语 “the other variable—consumption in the Ramsey model, the market value of capital in this model—is free to adjust” 文字层吞掉第二个破折号；注 10 各行行尾被截断（属渲染/层缺陷，非原书疑误）
- **照印项**：`(9.25)` 单行三截用 `\quad` 分隔；`q=1`／`\dot K=0`／`\dot q=0` 数学斜体；图注无句号、无资料来源行；`Figure 9.1` 正文小写 Figure
- **自查**：`audit_md --pages 439-454 → PASS`（`$$` 52＝26 块、tag 9.1–9.26 连号无缺、注 1–11 双向齐、图引 4 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；`[cover]` p450–p453 未命中 0–1（断词碎片），p454 未命中 26 属 9.5 未录正文（下批范围），非漏段
- **落盘**：md 31,074 → 37,700 字节／268 行（追加片段 `_ch9_04.txt` 6,452 B）；front matter `progress` 改为「9-1…9-4 已录…9-5…9-9 待录」
- **缩览**：`view\ch9-04-pages-s.jpg`（1900×1786，3×2）

#### 9-5 已录（2026-11-30）

- **范围**：9.5 Implications 全节，p454 y=151.1（15.9pt 粗标题）–p460 y=482.5（9.6 Empirical Application: q and Investment 标题上方）/ 印刷 435–441，7 页（首页仅标题以下、末页仅上部）
- **结构**：`##` 1 个；`###` 3 个（The Effects of Changes in Profitability p454 y=239.9／The Effects of Interest-Rate Movements p457 y=236.2／The Effects of Taxes: An Example p458 y=426.6）；正文 20 段（p454 3；p455 4；p456 3，含跨页续段；p457 4；p458 4；p459 3，末段跨页续到 p460）；(9.27) 一条；注 12 一条；**5 图 0 表**
- **边界修正**：原批次表 9-5 = p454 y=151.1–p459／435–440／6 页，实核 9.6 标题在 p460 y=482.5、p460 上部约 7 行（“effect on investment than the permanent credit does…long-run equilibrium.”）仍属 9.5 → 止点改 p460 y=482.5，页数 7，9-6 起点同改，**批号不变**
- **插图**：FIGURE 9.5–9.9，全为矢量图（`get_images(full=True)`=0），600dpi 页重渲裁、灰度、零增强、不加白边；成品 `fig9-5-permanent-increase-profitability.png`（2168×2109）、`fig9-6-temporary-increase-profitability.png`（2184×2109）、`fig9-7-permanent-decrease-interest-rate.png`（2193×2109）、`fig9-8-permanent-investment-tax-credit.png`（2185×2109）、`fig9-9-temporary-investment-tax-credit.png`（2192×2076）；四边余量 43/36/56/32、44/47/56/32、49/44/58/24、39/52/60/32、40/47/55/33，`EDGE-CHECK: OK (9 张，切字 0)`
- **图位取舍**：五图原印均在各页页顶、跨页段之前，为不切断同一段而各置于首次引用它的段落之后（图 9.5 在「…temporary increase in investment.」段后；9.6 在「…move up the old saddle path to $E$.」段后；9.7 在「…important to investment.」段后；9.8 在「…is unchanged.」段后；9.9 在「…its new long-run equilibrium.」段后），口径同 9-4 的图 9.4
- **文字层丢符（读件定形）**：`\dot q`／`\dot K` 多处丢点（p454「shifts the q̇=0 locus up」「K̇ jumps」各 1；p456「crosses the K̇=0 line」1；p457「q̇=rq−π(K)」「equation for q̇」2；p459「K̇=0 locus」「the change in the capital stock, K̇」2）；p454 小标题文字层 “Proﬁtability” 为 fi 连字，按字形作 Profitability；`capital's` 原为弯撇号，落 ASCII 撇号
- **照印项**：`\pi(\bullet)` 全文用 `\bullet`；(9.27) 单行、tag 在块末；`Point $E'$`／`Point $A$`／`Point $B$`／`Point $E$` 数学斜体；破折号 `—that is, before time $T$.` 紧接；图注无句号、无资料来源行；正文小写 Figure
- **自查**：`audit_md --pages 439-460 → PASS`（`$$` 54＝27 块、tag 9.1–9.27 连号无缺、注 1–12 双向齐、图引 9 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`PAGE-CHECK: OK (22 页, 缺 0, 白 0)`；`[cover]` p454–p459 未命中 1–3（断词碎片），p460 未命中 9 属 9.6 未录正文（下批范围），非漏段
- **落盘**：md 37,700 → 50,012 字节／339 行（追加片段 `_ch9_05.txt` 12,312 B）；front matter `progress` 改为「9-1…9-5 已录…9-6…9-9 待录」
- **缩览**：`view\ch9-05-pages-s.jpg`（1880×1338，4×2，7 页）

#### 9-6 已录（2026-11-30）

- **范围**：9.6 Empirical Application: q and Investment 全节，p460 y=482.5（15.9pt 粗标题）–p463 y=460.1（9.7 The Effects of Uncertainty 标题上方）/ 印刷 441–444，4 页（首页仅标题以下、末页仅上部）
- **结构**：`##` 1 个；`###` 2 个（Summers's Test p460 y=511.2／Cummins, Hassett, and Hubbard's Test p462 y=376.1）；正文 14 段（p460 1 段跨页；p461 7 段；p462 3 段，第 3 段跨页；p463 3 段）；(9.28)–(9.31) 四条；注 13–14 两条；**0 图 0 表**
- **边界修正（第 5 处）**：原批次表 9-6 = p460–p462／441–443／3 页，实核 p463 y=69.6–416.3（Cummins 段续文＋两段限制）仍属 9.6 → 止点改 p463 y=460.1，页数 4，9-7 起点同改，**批号不变**
- **式**：(9.28) 分式带方括号平方 `C(I(t),\kappa(t))=\frac{1}{2}a\left[\frac{I(t)}{\kappa(t)}\right]^{2}\kappa(t),\quad a>0,`（文字层碎裂成 1／2／a／上标 2／`I (t)`／`κ(t)` 碎片，靠读件 `b461_1` 定形）；(9.29) `1+a\frac{I(t)}{\kappa(t)}=q(t),`；(9.30) `\frac{I(t)}{\kappa(t)}=\frac{1}{a}[q(t)-1].`；(9.31) `\frac{I_t}{K_t}=c+b[q_t-1]+e_t.`
- **注**：注 13（p461 页底，接 “seem implausible.[13]”，一段，含斜体 `*some*`，末句 “the results from that specification.”）／注 14（p462 页底，接 “toward zero.[14]”，一段，含 `q_t^{*}`、`\hat q_t`、`q^{*}`、`u_t`，末句 “is biased toward zero.”）；两条文字层右侧均被截，靠读件 `b461_n13`／`b462_n14` 定形，末行另裁 `b461_n13tail_s`／`b462_n14tail_s` 复核
- **文字层误读（读件定形）**：p462 “simply added”→`appended`；p462 “differential effects of a reform”→“of tax reform”；p461 “1931 1978”→`1931–1978`
- **照印项**：`Summers's`／`industries'`／`reforms'` 印刷用弯撇号、落 ASCII 撇号；破折号插入语 `0.2—a high but not exceptional figure—are`、`however—and not because`、`(9.31)—which captures…—is high`；互引 `[9.21]`／`[9.24]`／`[9.28]`／`[9.30]` 方括号与 (9.28)(9.31) 圆括号并存
- **自查**：`audit_md --pages 439-463 → PASS`（`$$` 62＝31 块、tag 9.1–9.31 连号无缺、注 1–14 双向齐、图引 9 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`PAGE-CHECK: OK (25 页, 缺 0, 白 0)`；`[cover]` p460 未命中 1、p461 3（断词碎片），p463 未命中 7 属 9.7 未录正文（下批范围），非漏段
- **落盘**：md 50,262 → 59,062 字节／385 行（追加片段 `_ch9_06.txt` 8,585 B）；front matter `progress` 改为「9-1…9-6 已录…9-7…9-9 待录」
- **缩览**：`view\ch9-06-pages-s.jpg`（1880×2664，2×2，4 页）

#### 9-7 已录（2026-11-30）

- **范围**：9.7 The Effects of Uncertainty 全节，p463 y=460.1（15.9pt 粗标题）–p468 y=187.6（9.8 Kinked and Fixed Adjustment Costs 标题上方）/ 印刷 444–449，6 页（首页仅标题以下、末页仅上部）
- **结构**：`##` 1 个；`###` 4 个（Uncertainty about Future Profitability p463 y=559.0／An Example p465 y=355.4／Irreversible Investment p466 y=176.4／Uncertainty about Discount Factors p467 y=392.9）；正文 18 段（p463 2；p464 7（另 1 段自 p463 跨页续来），含 `(see [9.24]).` 独立续句；p465 2；p466 5；p467 2，末段跨页续至 p468）；(9.32)–(9.35) 四条；**2 图 0 表 0 注**
- **边界**：原批次表 9-7 = p463 y=460.1–p467／444–448／5 页，实核 p468 y=69.6–163.7（“that determine the impact of assets' riskiness…raises investment.”）仍属 9.7 → 止点改 p468 y=187.6，页数 6，9-8 起点同改，**批号不变**
- **式**：(9.32) `q(t)=\int_{\tau=t}^{\infty}e^{-r(\tau-t)}E_t[\pi(K(\tau))]\,d\tau.`；(9.33) `aligned` 两行（第一行 `E_t[q(t+\Delta t)]=E_t\left[\int_{\tau=t+\Delta t}^{\infty}e^{-r[\tau-(t+\Delta t)]}E_{t+\Delta t}[\pi(K(\tau))]\,d\tau\right]`，第二行 `=\int_{\tau=t+\Delta t}^{\infty}e^{-r[\tau-(t+\Delta t)]}E_t[\pi(K(\tau))]\,d\tau,`，tag 原件居中、落盘置块末）；(9.34) `E_t[\dot q(t)]=rq(t)-\pi(K(t)).`；(9.35) `q(t)=\int_{\tau=t}^{\infty}e^{-\rho(\tau-t)}E_t\left[\frac{u'(C(\tau))}{u'(C(t))}\pi(K(\tau))\right]\,d\tau.`
- **文字层丢符（读件定形）**：`\Delta t` 全数被吞成制表符（p464 “E_t[q(t + 	 t)]” 等 6 处）；(9.34) 丢失导数点作 “Et[q (t)]”；(9.35) 分子分母碎片化、`dτ.` 与 tag 粘连；两图图注标题被截（“FIGURE 9.10The effects of uncertainty about future tax policy when adjustment costs …”），读件补全 symmetric／asymmetric；图内 `q̇=0`／`K̇=0` 文字层作 `q = 0`／`K = 0`
- **插图**：FIGURE 9.10（p465 页顶，图注 y=316.1）／FIGURE 9.11（p467 页顶，图注 y=347.6），全为矢量图（`get_images(full=True)`=0），600dpi 页重渲裁、灰度、零增强、不加白边；成品 `fig9-10-uncertainty-symmetric-costs.png`（2397×2010）、`fig9-11-uncertainty-asymmetric-costs.png`（2548×2262）；`check_figure_edges` 四边 0.00–0.01，`EDGE-CHECK: OK (11 张，切字 0)`；四角 1:1 目视（`q`／`1`／`K̇ = 0`／`K` 均完整）
- **图位取舍**：两图原印均在下一页页顶、跨页段之前，各置于首次引用它的段落之后（图 9.10 接 “The effects of this development are shown in Figure 9.10…” 段；图 9.11 接 “To see the effects of irreversibility…” 段），口径同 9-4／9-5
- **照印项**：`Craine's`／`consumer's`／`assets'`／`firms'`／`project's` 印刷用弯撇号、落 ASCII 撇号；破折号插入语 `Idiosyncratic risk—that is…—has`、`aggregate risk—that is…—lowers`；斜体 `*irreversible*`、`*option value*`；`Point E′` 用 prime 符号；正文小写 Figure
- **自查**：`audit_md --pages 439-468 → PASS`（`$$` 70＝35 块、tag 9.1–9.35 连号无缺、注 1–14 双向齐、图引 11 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`PAGE-CHECK: OK (30 页, 缺 0, 白 0)`；`[cover]` p463 4／p464 2／p465 2／p466 1／p467 0（断词碎片），p468 15 属 9.8 未录正文（下批范围），非漏段
- **落盘**：md 59,062 → 69,173 字节／448 行（追加片段 `_ch9_07.txt` 9,846 B）；front matter `progress` 改为「9-1…9-7 已录…9-8…9-9 待录」
- **缩览**：`view\ch9-07-pages-s.jpg`（2490×2352，3×2，6 页）

#### 9-8 已录（2026-11-30）

- **范围**：9.8 Kinked and Fixed Adjustment Costs 全节，p468 y=187.6（15.9pt 粗标题）–p472 y=205.4（Problems 标题上方）/ 印刷 449–453，5 页（首页仅下部、末页仅上部）
- **结构**：`##` 1 个；`###` 2 个（Kinked Costs p468 y=343.8／Fixed Costs p470 y=137.2）；正文 14 段（p468 5；p469 3 续／新；p470 6；p471 3；p472 1 续段）；(9.36)–(9.37) 两条；注 15 一条；**3 图 0 表**
- **边界**：原批次表 9-8 = p468–p471／449–452／4 页，实核 p472 y=69.6–187.7（“firms matters for outcomes…behavior of investment.[15]”）仍属 9.8 → 止点改 p472 y=205.4，页数 5，9-9 起点同改，**批号不变**
- **式**：(9.36) `cases` 环境两条分支（`F+\frac{1}{2}a(\frac{I}{\kappa})^{2}` if $I\neq 0$；`0` if $I=0,$），tag 置块末；(9.37) `\frac{C(I,\kappa)/\kappa}{I/\kappa}=\frac{F}{I/\kappa}+\frac{1}{2}a(\frac{I}{\kappa})\quad\text{if }I\neq 0.`
- **文字层残缺（读件定形）**：`\begin{cases}` 的左右花括号被碎成 `⎧⎪⎨`／`⎪⎩`；(9.37) 整体碎片化（`C(I,κ)/κ`／`I/κ`／`F`／`+ 1`／`2a`／上标 2）；p470 首段两个文字块在 y=69.1／79.8 处重叠（“q, q̇(t)=…” 实为同一段）；p469 图注与轴标签 “I”“0” 在文字层合并成 `IFIGURE 9.12Kinked adjustment costs`
- **插图**：FIGURE 9.12（p469 页顶）／9.13（p469 下半）／9.14（p471 页顶），全为矢量图（`get_images(full=True)`=0），600dpi 页重渲裁、灰度、零增强、不加白边；成品 1929×1450／2324×1732／2257×2177；9.13 图版自带浅灰带原样保留；`EDGE-CHECK: OK (14 张，切字 0)`；四角 1:1 目视（`C(I)`／`I`／`q`／`K`／`C(I,κ)/κ`／`(I/κ)₀` 均完整）
- **图位取舍**：三图原印均在页顶／跨页段之前，各置于首次引用它的段落之后（口径同 9-4…9-7）
- **照印项**：`c^{+}`／`c^{-}` 上标正负号与 `1-c^{-}\le q(t)\le 1+c^{+}` 连写；`(I/\kappa)_0` 下标 0 落在括号外；`C_0`；破折号 `…—and` 无；`firms'`／`firm's` 印刷弯撇号、落 ASCII
- **自查**：`audit_md --pages 439-472 → PASS`（`$$` 74＝37 块、tag 9.1–9.37 连号无缺、注 1–15 双向齐、图引 14 张解析 0 失败、`[block]`/`[format]`/`[link]`/`[front]` 全 0）；`PAGE-CHECK: OK (34 页, 缺 0, 白 0)`；`[cover]` p468 5／p469 1／p470 4／p471 2（断词碎片），p472 13 属 Problems 正文（9-9 范围），非漏段
- **落盘**：md 69,173 → 77,497 字节／500 行（追加片段 `_ch9_08.txt` 8,137 B）；front matter `progress` 改为「9-1…9-8 已录…9-9 待录」
- **缩览**：`view\ch9-08-pages-s.jpg`（2490×2352，3×2，5 页）

#### 9-9 已录（2026-11-30）

- **范围**：Problems 9.1–9.15 全节，p472 y=205.4（15.9pt 粗标题）–p476 页末 y=488.1 / 印刷 453–457，5 页（首页上半仍属 9.8）
- **结构**：15 题连号无缺；44 小问；**0 编号式、0 图、0 表、0 注**；`##` 1 个（`## Problems`）
- **题量与小问**：9.1 四问／9.2 二问／9.3 无／9.4 五问／9.5 四问／9.6 无／9.7 三问／9.8 无／9.9 六问／9.10 五问／9.11 二问／9.12 二问／9.13 四问／9.14 三问／9.15 四问
- **黑体题名**：9.4／9.5／9.6／9.9／9.15 五题印黑体题名并进加粗段首（`**9.9. A model of the housing market.**`），其余十题为 `**9.x.**` 直起；题名跨行时题干首句接排不另起段
- **文字层残缺（读件定形）**：导数点全丢（`\dot{T}`／`\dot{k}`／`\dot{\mu}`／`\dot{K}`／`\dot{q}`／`\dot{H}`／`\dot{p}_H`／`\dot{\kappa}`）；9.12 的帽号 `\hat{q}`／`\hat{K}` 被吞成普通字符；9.10 首句「constant returns in κ and κ」实为 `\dot{\kappa}` 与 `\kappa`（1:1 放大确认）；9.2 的 `s ϵ [0,T]` 为 ∈ 的抽取，落 `\in`；9.7／9.8 的「Sections 9.2 9.5」实为 `9.2–9.5`（en dash 被吞）
- **照印疑误（进 errata）**：9.9(d)「a permanent increase in $r$ time $T$ in the future」缺介词 `at`，2× 放大复核确认原书如此 → 照印保留
- **体例**：小问 `　(a)` 全角缩进＋项间空行；`part (a)`／`in (c)` 依前章口径不斜体；9.9 末问印作「(f )」带一空格，落 `(f)`；`Modigliani-Miller` 原书单连字符照印；`Cobb–Douglas` 短横照印
- **自查**：`audit_md --pages 439-476 → PASS`（`$$` 74＝37 块、tag 9.1–9.37 连号、注 1–15 双向齐、图引 14 张解析 0 失败）；`PAGE-CHECK: OK (38 页, 缺 0, 白 0)`；`[cover]` p472 未命中由 13 降为 1
- **落盘**：md 77,497 → 91,997 字节／620 行（追加片段 `_ch9_09.txt` 14,376 B）；front matter `progress` 改为「第 9 章已完成（9/9 批）」
- **缩览**：`view\ch9-09-pages-s.jpg`（2490×2352，3×2，5 页）
- **章级收口**：第 9 章 9-1…9-9 全录，含 14 图（FIGURE 9.1–9.14）、编号式 (9.1)–(9.37)、注 1–15、Problems 9.1–9.15；下一章 10-1 自 p477 起

#### 10-1 已录（2026-11-30）

- **范围**：章题页＋章引言＋10.1 A Model of Perfect Financial Markets，p477–p482 y=498.9 / 印刷 458–463，6 页（建章首读）
- **结构**：`#` 1（`# Chapter 10　FINANCIAL MARKETS AND FINANCIAL CRISES`）、`##` 1（`## 10.1　A Model of Perfect Financial Markets`）、`###` 2（Assumptions and Equilibrium Conditions／Discussion）；31 段
- **式**：7 条编号式 (10.1)–(10.7)，全单行 `$$…$$`；tag 全部落块末；(10.5) 用 `cases` 两行式；(10.3)(10.4)(10.5)(10.7) 带 `for all s.`／`for all i.` 尾注
- **图／表／注**：0 图（p477–p482 内嵌图为 0）、0 表、0 注
- **边界修正（第 8 处）**：原表 10-1 止于 p481（458–462，5 页）；10.2 标题实核在 p482 y=498.9，其上方 4 段仍属 10.1 → 10-1 止点改 p482 y=498.9、6 页 458–463；10-2 起点同改，批号不变
- **文字层残缺**：p480 (10.1)–(10.4) 碎成十余块（分式上下行分离、Σ 上下限单列）、p481 (10.5) 花括号碎成 `⎧⎨⎩`、`•` 与 `′` 被并成普通字符 —— 全按读件定形；`U'(\bullet)` 沿用第 9 章 `\pi'(\bullet)` 口径
- **照印项（进 errata 2 条）**：p477「the distribution of their rates of returns as given」；p479「the set of possible investments determine what investment projects are undertaken」
- **自查**：`audit_md --pages 477-482 → PASS`（`$$` 14＝7 块、tag 10.1–10.7）；`PAGE-CHECK: OK (62 页, 缺 0, 白 0)`；`DUP: OK（62 页，0 组近似重复）`
- **落盘**：新建 `markdown\10-chapter10.md`，16,401 字节／92 行；front matter `pdf_pages` 477-538、`printed_pages` 458-519
- **缩览**：`view\ch10-01-pages-s.jpg`（2490×2352，3×2，6 页）

#### 10-2 已录（2026-11-30）

- **范围**：10.2 Agency Costs and the Financial Accelerator 全节，p482 y=498.9–p494 y=526.5 / 印刷 463–475，13 页（首页自 10.2 标题起，末页只到 10.3 标题上方）
- **结构**：`###` 9 个（Introduction／Assumptions／The Equilibrium under Symmetric Information／The Form of the Contract under Asymmetric Information／The Equilibrium Value of $D$／Equilibrium Investment／Discussion／The Financial Accelerator／Other Implications）；47 段；0 表
- **式**：5 条编号式 (10.8)–(10.12)，全单行 `$$…$$`；(10.8) `cases` 两支；(10.9)(10.10) 作两行 `aligned`（(10.9) 第二行为条件 `for (1+r)(1-W)\le R^{\mathrm{MAX}}.`；(10.10) 次行起 `=\left[\cdots\right]c.`）；(10.11) 单行四偏导；(10.12) 投资条件
- **图／注**：4 图（FIGURE 10.1–10.4；10.4 为 (a)(b) 双面板合一张）；3 注（Note 1 p486 论确定性验证与再谈判、Note 2 p489 论根号非负条件、Note 3 p492 论「financial accelerator」命名）
- **边界修正（第 9 处）**：原表 10-2 止于 p493（463–474，12 页）；10.3 标题实核在 p494 y=526.5，其上方 4 段仍属 10.2 → 止点改 p494 y=526.5、13 页 463–475；10-3 起点同改，批号不变
- **文字层残缺**：p487 (10.8) 花括号碎成 `⎧⎪⎨⎪⎩`、分式上下行分离；p489 (10.10) 方括号碎成 `⎡⎣`／`⎤⎦`＋十余碎片；`R MAX` 上标拆成两块；p489 首段 `D_2^A`／`D_2^B` 上下标被拆成 `D A`＋`2`、`D B`＋`2` 独立块 —— 全按 600dpi 读件定形
- **照印项（进 errata 2 条）**：p491「financial-markets are imperfect」多一连字符（放大读件 `ch10\crops\z491_fmkt3.jpg` 确认）；p492「Here we discuss four.」后仅列 First／Second／Fourth，Third 整段原书缺失（p492 底部直接跳 Fourth，照印不补）
- **体例**：正文段首缩进按原书实测 `x0` 回填（奇数页基 58.7pt、偶数页基 69.5pt，缩进 +12pt 者加全角空格 `　`）——本批同时把 10-1 缺的 20 处段首缩进回填（10-1 原全部按顶格落盘）
- **自查**：`audit_md --pages 482-494 → PASS`（`$$` 24＝12 块、tag 10.1–10.12 连号、注 1–3 双向齐、图引 4 张解析 0 失败）；`PAGE-CHECK: OK (13 页, 缺 0, 白 0)`；`DUP: OK（13 页，0 组近似重复）`；`EDGE-CHECK: OK (4 张，切字 0；灰带 0)`
- **落盘**：md 16,401 → 47,374 字节／237 行（10-1 缩进回填＋追加 10-2 片段 `_ch10_02.txt` 30,624 B）；front matter `progress` 改为「10-1、10-2 已录…10-3…10-8、Problems 待扫」
- **缩览**：`view\ch10-02-pages-s.jpg`（2520×3552，4×4，13 页）

#### 10-3 已录（2026-11-30）

- **范围**：10.3 Empirical Application: Cash Flow and Investment 全节，p494 y=526.5–p498 y=231.6 / 印刷 475–479，5 页
- **结构**：无 `###` 小节标题；15 段（含两处跨页续段）；0 图、0 表
- **式**：2 条编号式 (10.13)(10.14)，单行 `$$…$$`；(10.13) `I_i=a+bD_i^{\mathrm{HighCashFlow}}+e_i`；(10.14) `b_1`–`b_3` 四解释变量式，交乘项 `b_3D_i^{\mathrm{HighCashFlow}}D_i^{\mathrm{LowDividends}}`
- **注**：3 条（Note 4 p495 论减红利的代价；Note 5 p496 论均差法的识别前提；Note 6 p498 引 Kaplan–Zingales 之争）
- **边界修正（第 10 处）**：原表 10-3 记 p494–p497 / 475–478 / 4 页；实核 10.4 标题在 p498 y=231.6，p498 上部 2 段属 10.3 → 5 页 475–479，10-4 起点不变
- **文字层残缺**：p496 两式全碎（(10.13) 三块、(10.14) 十余块，`i` 下标单列、tag 另起一行）；按 600dpi 读件定形
- **照印项（进 errata 2 条）**：p495「no difference in relationship」缺冠词；p498「and so increase its investment」谓语未加 -s
- **体例**：段首缩进按 PDF 首行 `x0` 判定（偶数页基 69.5pt、奇数页基 58.7pt，+12pt 者缩进；节首段、页顶续段、紧跟展示式的 `where` 段一律顶格）
- **自查**：`audit_md --pages 494-498 → PASS`（`$$` 28＝14 块、tag 连号 10.1–10.14、注 1–6 双向齐、图引 4 张 0 失败）；`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`；`DUP: OK`；无新图未跑 EDGE-CHECK
- **落盘**：md 47,374 → 58,456 字节／237 → 279 行（追加片段 `_ch10_03.txt`；备份 `_ch10_02.bak.md`）
- **缩览**：`view\ch10-03-pages-s.jpg`（1892×1780，3×2，5 页）

#### 10-4 已录（2026-11-30）

- **范围**：10.4 Mispricing and Excess Volatility 全节，p498 y=231.6–p506 页末 / 印刷 479–487，9 页（p507 页顶即 10.5 标题，无本节余文）
- **结构**：`###` 5 个（Assumptions／Analyzing the Model／Discussion／Other Factors Limiting Arbitrageurs' Willingness to Trade to Correct Mispricing／Macroeconomic Implications）；36 段（含单行引出句）；0 图、0 表
- **式**：9 条编号式 (10.15)–(10.23)，全单行 `$$…$$`；(10.15)(10.21) 两行 `aligned`；(10.17)(10.18)(10.20)(10.22) 单分式；(10.23) 两并列分式接 $V_\eta$
- **注**：5 条（Note 7 p502 论 $V$ 的方差假设与另一路径；Note 8 p503 论为何没有价格恒为 1 的第二均衡；Note 9 p505 Keynes「irrational longer than you can remain solvent」；Note 10 p505 论 *model-based risk*；Note 11 p506 论内生信息获取）
- **跨页续段**：p498→p499（「failures of financial」／「intermediaries.」）、p499→p500（「which for」／「simplicity we normalize to 1.」）、p504→p505（「the fact that」／「sophisticated traders…」）、p505→p506（「assets whose」／「excess return has a standard deviation…」）各并作一段
- **止点写法**：批次表原记「至 p507 y=70」为哨兵；实核 p507 页顶 y=70.5–103.8 即 10.5 两行标题，10.4 止于 p506 页末，页数 9、印刷 479–487 不变，非边界修正
- **文字层残缺**：p501 (10.15) 两行式碎成 `C a`＋单列 `2t`＋三段乘积；p501 (10.16)–(10.19) 上下标全部单列成块；p502 (10.21) 大方括号与 `(r-2\gamma V)` 分离、`\lim_{n\to\infty}` 与分式分离 —— 全按 600dpi 读件定形
- **照印项（进 errata 1 条）**：p500–p501 正文两处用大写 $P_t$，同页公式用小写 $p_t$（同一资产价格两种写法并存）
- **体例**：段首缩进按 PDF 首行 `x0` 判定（偶数页基 69.5pt、奇数页基 58.7pt，+12pt 者缩进；节首段、页顶续段、紧跟展示式的「Equation (10.15) implies…」「Substituting…」「Applying…」「The fact that…」「Note that the price…」一律顶格）
- **自查**：`audit_md --pages 498-506 → PASS`（`$$` 46＝23 块、tag 连号 10.1–10.23、注 1–11 双向齐、图引 4 张 0 失败）；`PAGE-CHECK: OK (9 页, 缺 0, 白 0)`；`DUP: OK`；无新图未跑 EDGE-CHECK
- **落盘**：md 58,456 → 84,665 字节／279 → 391 行（追加片段 `_ch10_04.txt`；备份 `_ch10_03.bak.md`）
- **缩览**：`view\ch10-04-pages-s.jpg`（1916×2690，3×3，9 页）
#### 10-5 已录（2026-11-30）

- **范围**：10.5 Empirical Application: Evidence on Excess Volatility 全节，p507 y=70–p510 y=496.1 / 印刷 488–490，3 页（p507 页顶即本节两行标题；p510 上部 3 段仍属本节）
- **结构**：10 段、0 编号式、0 表；本节无 `###` 子标题
- **图**：1 张 FIGURE 10.5（p509 顶部 y=71–215，全矢量、`get_images()`=0 → 600dpi 页重渲裁；窗口 pt 左 62／上 69／右 390／下 217.2，四边纸白 22／27／19／36 px；零增强、无加边）
- **注**：3 条（Note 12 p507 论「bubble」无明确定义、Note 13 p509 图 10.5 的 JPE 版权说明、Note 14 p509 封闭式基金不可赎回）
- **跨页续段**：p507→p508（「In well-functioning」／「financial markets…」）、p508→p509（「its fundamental value is」／「the same as the sum…」，被图 10.5 隔断）、p509→p510（「These authors therefore ask whether」／「to current dividends…」）各并作一段
- **止点写法（第 11 处修正）**：批次表原记「PDF 页 p507–p509」；实核 10.6 标题在 p510 y=496.1、p510 上部 3 段（y=69.6–474.6）属 10.5 → PDF 页改 p507–p510 上部；印刷页数不变 3
- **照印项（进 errata 1 条）**：p507「those prices then fall sharply」用现在时，同句并列的 `rose`／`plummeted` 为过去时
- **体例**：图注 `*FIGURE 10.5　…*` 后挂 `[13]`（原书图注自带角标）；正文式号引用用方括号 `[10.23]`；图内轴名与日期刻度为矢量字，已 1:1 四角目视（`−70` 刻度、`3/2`…`9/14`、`Dollars per share` 齐全）
- **自查**：`audit_md --pages 507-510 → PASS`（`$$` 46 不变、注 1–14 双向齐、图引 5 张 0 失败）；`PAGE-CHECK: OK (4 页, 缺 0, 白 0)`；`EDGE-CHECK: OK (5 张，切字 0)`；`[cover]` 未命中均为跨行断词碎片与图内文字
- **落盘**：md 84,665 → 95,745 字节／391 → 423 行（追加片段 `_ch10_05.txt`；备份 `_ch10_04.bak.md`）
- **缩览**：`view\ch10-05-pages-s.jpg`（1812×2562，2×2，4 页）
#### 10-6 已录（2026-11-30）

- **范围**：10.6 The Diamond–Dybvig Model 全节，p510 y=496.1–p520 y=486 / 印刷 491–500，10 页（首段起于 p510 标题下 y=524.3；末页正文止于 y≈464，10.7 标题自 y=485.6 起）
- **结构**：49 段、6 个 `###`（Assumptions／Two Baseline Cases／A Bank／The Possibility of a Run／Discussion／Policies to Prevent Runs）、0 图、0 表
- **式**：11 条 (10.24)–(10.34)，全部带 `\tag`；(10.24)(10.25) 单行 `$$…$$`；(10.26)(10.31)(10.32)(10.33)(10.34) 两行 `aligned`；(10.29) 四行 `aligned`（含两条 `\left.\frac{\partial E[U]}{\partial c_1^a}\right|` 求值竖线与 `c_1^{a,AUTARCHY}` 下标）；(10.30) 两分式相加
- **注**：4 条（Note 15 p514 自由进入与零利润、Note 16 p515 分两段：对数效用下 run 均衡期望效用为负无穷、两条补正路径、Note 17 p518 Richardson–Troost 2009 自然实验、Note 18 p520 利润的另一种写法）
- **跨页续段**：p510→p511（「…at both the microeconomic and」／「macroeconomic levels…」）、p512→p513（「…marginally from the autarchy」／「outcome. As shown earlier…」）、p513→p514（「…The bank pays the depositors」／「by investing its deposits…」）、p514→p515（「…Depositors value liquidity」／「because of their uncertainty…」）、p516→p517（「…did not try to withdraw in period 1, the」／「bank would have enough funds…」）、p518→p519（「…offer to lend resources to the」／「bank in the event of excess withdrawals…」）、p519→p520（「…rather than by liquidating」／「projects. If only the type $a$'s…」）各并作一段
- **照印项（进 errata 3 条）**：p511 效用函数后的约束行印 `ρR>0`（与 p513 所依赖的 `ρR>1` 不一致）；p517 `a decision by some type-b agents try to withdraw early`（`try` 应为 `trying`）；p516 同一人名 `Holmström`／`Holmstrom's` 拼写不统一
- **体例**：Note 16 为原书首次出现的两段注，md 以 `>` 空行 + `> 　` 续段；正文式号引用圆括号照印（`(10.27)`／`(10.28)`），Note 16 内用方括号 `[10.24]`／`[10.25]`；段首全角缩进 `　`，英文撇号用 ASCII
- **自查**：`audit_md --pages 510-520 → PASS`（`$$` 68＝34 块、tag 连号 10.1–10.34、注 1–18 双向齐、图引 5 张 0 失败）；`PAGE-CHECK: OK (11 页, 缺 0, 白 0)`；`DUP: OK（11 页，0 组近似重复）`；无新图，`EDGE-CHECK: OK (5 张，切字 0)`；`[cover]` 未命中均为跨行断词碎片与 10.7 标题下首段
- **落盘**：md 95,745 → 125,796 字节／423 → 567 行（追加片段 `_ch10_06.txt`；追加前备份 `snap\bak1006\10-chapter10.md`）
- **缩览**：`view\ch10-06-pages-s.jpg`（1884×3542，3×4，11 页，末页 p520 只到 10.7 标题上方）

#### 10-7 完成落盘（2026-11-30）

- **范围**：10.7 Contagion and Financial Crises，p520 y=486–p527 y=330 / 印刷 501–507，7 页（首段自 p520 标题下 y=513.8 起；p527 页顶两段仍属 10.7，10.8 三行标题自 y=329.8 起）
- **结构**：`###` 3 个（Contagion／Some Issues in Understanding Financial Crises／A Whirlwind Tour of Some of Current Research）；23 段；0 编号式、0 图 0 表
- **斜体 5 处**：`*contagion*`、`*counterparty contagion*`、`*confidence contagion*`、`*fire-sale contagion*`、`*macroeconomic contagion*`
- **注**：Note 19 一条（p522；counterparty contagion 亦可由出资方反向传导，引 Glasserman–Young 2016）
- **标点**：弯双引号 4 对（`“systemically important”`、`“stress tests”`、`“run-like”`、`“rater pays”`）；em dash 13 处、`Diamond–Dybvig` en dash 5 处；撇号用 ASCII
- **跨页续段**：6 处各并作一段：p520→p521、p521→p522、p522→p523、p523→p524、p524→p525、p525→p526
- **照印项（进 errata 1 条）**：p526 同段先「ratings that were systematically too generous」后「caused buyers to systemically underestimate」，两处副词不一致（后者疑为 `systematically`）
- **自查**：`audit_md --pages 520-527 → PASS`（`$$` 68 不变＝34 块、tag 仍连号 10.1–10.34、注 1–19 双向齐、图引 5 张 0 失败）；`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`；本批无新图，`EDGE-CHECK: OK (5 张，切字 0)` 沿用
- **落盘**：md 125,796 → 146,479 字节／567 → 623 行（追加片段 `_ch10_07.txt`；追加前 md 与六文档备份到 `snap\bak1007\`）
- **缩览**：`view\ch10-07-pages-s.jpg`（1832×2639，3×3，8 页，页眉页码 501–508）

#### 10-8 已录（2026-11-30）

- **范围**：10.8 Empirical Application: Microeconomic Evidence on the Macroeconomic Effects of Financial Crises 全节；p527 中部（标题 y=329.8）–p533 上部（Problems 标题 y=406.2 之前）／印刷 508–513，7 个 PDF 页、6 个印刷页
- **结构**：1 个 `##` ＋ 3 个 `###`（Ivashina and Scharfstein's Evidence on Lending／Chodorow-Reich's Evidence on Employment Effects／Discussion）＋ 23 段 ＋ 2 注
- **跨页续段**：6 处各并作一段：p527→p528、p528→p529、p529→p530、p530→p531、p531→p532、p532→p533
- **斜体 4 处**：`*rose*`（p528，「loans … *rose* sharply」）、`*cosyndicated*`（p529 首处；同段后两处 `cosyndicated` 正体照印为正文词）、`*because*`（p530）、`*external validity*`（Note 21 内）
- **标点**：em dash 5 处（`credit—that is`、`Step three—…—is`、`key variable—employment—he` 各组合）；日期区间用 en dash 2 处（`August 2006–July 2007`、`August 2008–November 2008`）；撇号 ASCII、弯双引号 0
- **注**：Note 20（p531，BLS 数据保密与访问限制，Chodorow-Reich 亲赴劳工部地下室清点）；Note 21（p533 页脚，危机因果效应研究清单，评 Jalil 2015 的 external validity）
- **边界修正**：原表 10-8 记 PDF p527–p532、止点「Problems 标题上方」；实核 10.8 末段与注 21 落在 p533（正文止 y=390.9、Problems 标题自 y=406.2 起、注 21 排页脚 y=502.8）→ PDF 页改 p527 中部–p533 上部，印刷页数不变（6）
- **文字层残缺**：破折号在 text layer 全缺（p528 `credit—that is`、p529 两处日期区间、p531 两处插入语）；按 600dpi 放大件 `z528_creditline.jpg`／`z529_dates.jpg`／`z531_step3.jpg`／`z531_keyvar.jpg`／`z533_extval.jpg` 定形
- **自查**：`audit_md --pages 527-533 → PASS`（`$$` 68 不变＝34 块、tag 仍连号 10.1–10.34、注 1–21 双向齐、图引 5 张 0 失败）；`PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；`DUP: OK（7 页，0 组近似重复）`；无新图，`EDGE-CHECK: OK (5 张，切字 0)` 沿用
- **落盘**：md 146,479 → 166,289 字节／623 → 681 行（追加片段 `_ch10_08.txt`；追加前六文档＋md 备份到 `snap\bak1008\`）
- **缩览**：`view\ch10-08-pages-s.jpg`（1832×2639，3×3，7 页，页眉页码 508–514）

#### 10-9 已录（2026-11-30，第 10 章闭环）

- **范围**：Problems 全节（题 10.1–10.12 ＋ Note 22）；p533 y=406.2（Problems 标题墨迹起点）–p538 页末（末行 y≈254）／印刷 514–519，6 个印刷页／6 个 PDF 页
- **结构**：1 个 `##`（Problems）＋ 12 题 ＋ 1 注；0 图、0 表、0 编号式
- **体例**：每题 `**10.x.**` 题头＋正文接排；斜体题名 4 题（10.4 A simpler approach to agency costs: limited pledgeability.／10.6 Fundamental risk and noise-trader risk.／10.7 A simple model of agency risk.／10.10 Prices versus quantities in the DeLong–Shleifer–Summers–Waldmann model.）；子问题 `　(a)`、子子问题 `　　(i)`；10.1(c) 与 10.4(c) 各 3 小问，10.6 的 (a)(b) 各 4 小问，10.7 为 (a)＋(b)(i)–(v)；本章题号无难度上标（9pt 题号、无 6pt 字母标记）
- **行内数学**：154 处（`$…$` 共 308 个 `$`，全成对）；0 编号式、0 个 `$$`；关键式：`$V_j=U(C_1)+\beta_j^sU(C_2)$`（10.2）、`$U(C)=-e^{-2\gamma C}$`（10.6／10.7）、`$A_1=\bar A+b(P_1-E_0[P_1])X_0^a$`（10.9(b)，`A` 带上横线）、`$X_t^a+\omega_t$`（10.10）、`$\operatorname{Var}(P_1)$`（10.6(b)(i)，沿用全书 `\operatorname{Var}` 口径）；词下标注解用 `\mathrm`：`$R_{\mathrm{NEW}}$`、`$K_{\mathrm{NEW}}$`、`$R^{\mathrm{MAX}}$`
- **注**：Note 22（p537 页脚，标记落在 10.10 题名后 `[22]`；明言该题不提供分步引导、较难，意在让读者体会处理含义未知的模型）
- **标点**：弯双引号 4 对（`“good”`／`“bad”`（10.1 两处）、`“noisier”`（10.10））；em dash 2 处（10.6(b)(iv) `interactions—that is`、10.10 `this—but note`）；en dash 8 处（`(10.15)–(10.23)` 三处、`DeLong–Shleifer–Summers–Waldmann` 三处、`Diamond–Dybvig` 两处）；撇号用 ASCII
- **跨页续段**：10.1 正文续 p534 上部（含 (c) 与 (i)–(iii)）；10.4 续 p535 上部（(b)(c)）；10.6 续 p536 上部（(b)(i)–(iv)）；10.7 续 p537 上部（(v)）；10.11 续 p538 上部（(b)(c)）—— 均按题内层次就地排，不另并段
- **照印项（进 errata 1 条）**：10.10 把噪声交易者的需求写作 `X_t^a+\omega_t`，同句又称 `X_t^a` 为「a representative arbitrageur」的需求；两处均为上标 a，原书如此（`z537_p1010x.jpg` 600dpi 确认）
- **文字层残缺**：破折号在 text layer 全缺（`(10.15)–(10.23)` 区间、`DeLong–Shleifer–Summers–Waldmann`、`Diamond–Dybvig`）；上下标多为 6pt span、正负号与 `\ge` 偶需读件校形 —— 均由整页读件＋600dpi 放大件定形
- **自查**：`audit_md --pages 533-538 → PASS`（`$$` 68 不变＝34 块、tag 仍 10.1–10.34 连号、注 1–22 双向齐、图引 5 张 0 失败；`[cover]` 未命中全为断词碎片 `idence`／`individ`／`rectly`／`trepreneur`／`mental`／`ogenous`／`partures`／`simplic`／`represen`／`tative`／`tuitively`）；`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；`DUP: OK（6 页，0 组近似重复）`；无新图，`EDGE-CHECK: OK (5 张，切字 0)` 沿用
- **落盘**：md 166,289 → 180,087 字节／681 → 799 行（追加片段 `_ch10_09.txt`；追加前六文档＋md 备份到 `snap\bak1009\`）
- **缩览**：`view\ch10-09-pages-s.jpg`（1892×1818，3×2，6 页，页眉页码 514–519）
- **章级**：第 10 章 9 批（10-1…10-9）全部落盘，全章闭环（p477–p538 / 印刷 458–519）

#### 11-1 已录（2026-11-30，第 11 章开工）

- **范围**：章题页（Chapter 11 UNEMPLOYMENT）＋章引言＋11.1 A Generic Efficiency-Wage Model 全节；p539 y=195.9（首段）–p551 y=162（11.2 标题墨迹起点）／印刷 520–532，13 个 PDF 页
- **结构**：1 个 `#`＋1 个 `##`＋7 个 `###`（末两个同名 `Implications`，各录一条）＋19 条编号式＋图 1 幅＋注 1–7
- **跨页续段**：p540→p541（「…very similar challenge to the modern approach」续句）、p542→p543（「…which are given by」）、p546→p547（「…Suppose, for example, that the wage / affects effort…」）、p547→p548（「…where 0<β<1 and b>0…」）、p548→p549（「…depends only on the parameters of the effort / function…」）、p549→p550（「…cost per unit of effective labor, w/e, is」接 (11.18)）、p550→p551（「…mainly affect / employment in the short run…」）
- **编号式**：19 条 (11.1)–(11.19) 连号；`$$` 38 个＝19 块；算式已在 600dpi 放大件 `z547_a`／`z547_b`／`z548_eq`／`z549_eq18`／`z550_eq19.jpg` 定形
- **体例**：`$\bar L$`、`$w_a$`、`$u$`；正体下标 `u_{\mathrm{EQ}}`／`C_{\mathrm{FIXED}}`／`C_{\mathrm{ADJ}}`；(11.4) 为 `\max_{L,w}`；`$e(\bullet)$` 用 `\bullet`；`\simeq` 一处
- **图**：FIGURE 11.1（p545 页顶，两面板 (a)(b)）；源=矢量 clip 600dpi 1:1 / 增强=无 / 加边=无；成品 2168×3818；四边暗像素自检 0（`fig11a.py`），图注未入图
- **注**：Note 1（p541 页脚，最低工资法）、Note 2（p542，能力可观测时不构成偏离）、Note 3（p542，Problem 11.5 及另三项好处）、Note 4（p543，厂商数由资本量决定）、Note 5（p544，二阶条件成立）、Note 6（p550，不调价时调价激励亦小）、Note 7（p550，竞争市场个体厂商激励更大）
- **标点**：em dash 6 处、en dash 1 处（`(11.10)–(11.11)`）、弯双引号 0、撇号 ASCII
- **照印项（进 errata 2 条）**：p541「reservation wages of unemployment workers」（`z541_top.jpg` 600dpi 复核，原书确印 unemployment）；p541「…agreements with their workers prevents them from doing so」（`z541_c.jpg` 复核，主语复数配单数动词）
- **文字层残缺**：小标题 `Efﬁciency` 为 fi 连字（写成 Efficiency）；无其他缺字
- **自查**：`audit_md --pages 539-551 → PASS`（`$$` 38＝19 块、tag 11.1–11.19 连号、注 1–7 双向齐、图引 1 张 0 失败；p551 未命中 38 条属 11.2 未录部分）；`PAGE-CHECK: OK (58 页, 缺 0, 白 0)` 与 `DUP: OK（58 页，0 组近似重复）` 沿用章体检；13 页页脚页码 520–532 逐一核对＝PDF−19
- **落盘**：md 新建 29,483 字节／196 行（片段 `_ch11_01.txt`；落盘前六文档备份到 `snap\bak1101\`）
- **缩览**：`view\ch11-01-pages-s.jpg`（2540×3572，4×4，13 页，页眉页码 520–532）
- **章级**：第 11 章 7 批中 1 批已录，剩 6 批

#### 11-2 已录（2026-11-30）

- **范围**：11.2 The Shapiro–Stiglitz Model 全节；p551 y=162（11.2 标题墨迹起点）–p562 y=294（11.3 标题墨迹起点）／印刷 532–543，12 个 PDF 页
- **结构**：1 个 `##`＋6 个 `###`＋19 条编号式＋图 4 幅＋注 8–12＋54 段
- **跨页续段**：p551→p552（「A key ingredient…」新段起于 p552 顶）、p552→p553（「The final assumption…」新段）、p554→p555（「employed workers exert effort) is a(V_E−V_U)…」续句）、p555→p556（「(the number of firms) times L…」续句，被 FIGURE 11.2 版面隔开）、p557→p558（图 11.3／11.4 独占 p558）、p559→p560（「Unfortunately, however…」新段）、p560→p561（「of workers with different job attachments…」续句）、p561→p562（「general. For example…」续句）
- **编号式**：19 条 (11.20)–(11.38) 连号；`$$` 38 个＝19 块；(11.24)(11.25) 为 `aligned` 双行、编号置块末；(11.21) 用 `cases`
- **体例**：`$V_E$`／`$V_U$`／`$V_S$`（状态字母作斜体单字母下标）、`$\bar e$`／`$\bar L$`、`$E^{\mathrm{W}}$`（W 正体）；`Poisson process`／`hazard rate`／`no-shirking condition`／`primary`／`secondary`／`dual labor markets`／`bonding`／`job selling` 斜体照印
- **图**：4 幅（FIGURE 11.2 p556 页顶、11.3 p558 上半、11.4 p558 下半、11.5 p559 页顶）；源=矢量 clip 600dpi 1:1 / 增强=无 / 加边=无；成品 2218×2127、2209×2110、2250×2130、2184×2103；四边暗像素 0，`EDGE-CHECK: OK（5 张，切字 0）`
- **注**：Note 8（p553 页脚，稳态下最优努力不变）、Note 9（p555，V_U／V_S 的 Δt 式可由同法推得）、Note 10（p555，各厂商相同故同工资）、Note 11（p559，技术进步使失业呈下行趋势及其消除法）、Note 12（p560，两文分析的是需求变动的动态效应而非稳态比较）
- **标点**：em dash 3 处（`degenerate—the`、`q—an increase…—shifts`）；en dash 8 处（节标题与四条图注的 `Shapiro–Stiglitz`、正文两处）；弯双引号 3 对（`“value”`／`“functions”`／`“dividend”`）；撇号 ASCII
- **照印项（进 errata 1 条）**：p554「(Similarly, `$V_U$` equals the limit of `$V_U(\Delta t)$` as `$t$` approaches zero.)」——应为 `$\Delta t$` approaches zero，原书印 `$t$`
- **文字层残缺**：p553 小标题被拆成 `The Values of`／`E`／`,`／`U`／`, and`／`S` 多个 span，已并回一行
- **自查**：`audit_md --pages 539-562 → PASS`（`$$` 76＝38 块、tag 38、注 1–12 双向齐、图引 5 张 0 失败；p562 未命中 19 条属 11.3 未录部分）；`PAGE-CHECK: OK (12 页, 缺 0, 白 0)`；页脚 532–543 逐页核＝PDF−19
- **落盘**：md 29,483 → 55,010 字节／196 → 382 行（追加片段 `_ch11_02.txt`；落盘前 md 备份到 `snap\bak1102\`）
- **缩览**：`view\ch11-02-pages-s.jpg`（2400×2550，4×3，12 页，页眉页码 532–543）；图拼版 `view\ch11-figs-02.jpg`（1520×1514，2×2）
- **章级**：第 11 章 7 批中 2 批已录，剩 5 批

#### 11-3 已录（2026-11-30）

- **范围**：11.3 Contracting Models 全节；p562 y=294（11.3 标题墨迹起点）–p569 y=354（11.4 标题墨迹起点）／印刷 543–550，8 个 PDF 页
- **结构**：1 个 `##`＋5 个 `###`＋9 条编号式＋注 13–18＋36 段＋0 图 0 表
- **跨页续段**：p564→p565（Implications 首段跨页）、p567→p568（hysteresis 段续）、p568→p569（「labor-force attachment.」续段并入）；p562 顶部 2 段属 11-2，未重复
- **编号式**：9 条 (11.39)–(11.47) 连号；`$$` 18 个＝9 块；(11.43) 双层括号 `\left(\left\{\sum_{i}p_i\left[A_iF(L_i)-C_i\right]\right\}-u_0\right)`
- **体例**：`$p_iV'(L_i)/U'(C)$`、`$F''(\bullet)$`／`$U''(\bullet)$`（二阶导带 `(\bullet)`）、`$C/L_i$`、`$\mathcal{L}$` 作拉格朗日量；注 14 用 `$\tilde U$`／`$\tilde V$`，主文本用 `$U$`／`$V$`；斜体 `*wage contract*`／`*implicit contracts*`／`*if*`／`*hysteresis*`
- **图**：0 幅（p562–p569 `get_images()` 为空、无 FIGURE 图注）；0 表
- **注**：Note 13（p563，隐含合约＝非书面约定＋实际工资指数化）、Note 14（p563，truncated 效用式与 `\bar L` 归一）、Note 15（p564，最优合约的效用与工资权衡）、Note 16（p567，hysteresis 的长期失业者退出劳动市场机制）、Note 17（p567，欧洲失业率结构性上行的文献）、Note 18（p569，欧洲劳动力市场制度与长期失业的文献）——注 16 曾误排到含 [17] 段后，已改回紧跟「…constant real wage.[16]」段
- **标点**：em dash 4 处（p566 两组同句插入语 `the insiders`／`the outsiders`）；en dash 0；弯双引号 0；撇号 ASCII 60
- **文字层坑**：p562/563/565 的 tag 可用 `get_text("words")` 直接定位（`(11.39)` y=539、(11.40) y=194、(11.41) y=280、(11.42) y=436、(11.43) y=509、(11.44) y=560、(11.45) y=94、(11.46) y=172、(11.47) y=240）；p565 的 tag 出现三次（含跨行互引），须按 y 排序取首现
- **照印项**：本批 0 条（p565「this type of a contract」、p569「would have otherwise been」属原文措辞，未改）
- **自查**：`audit_md --md 11-chapter11.md --pdf … --pages 539-569 → PASS`（`$$` 94＝47 块、tag 47、注 1–18 双向齐、图引 5 张 0 失败；p569 未命中 16 条属 11.4 未录部分）；`page_check.py --pages --start 562 --end 569 --offset 19 → PAGE-CHECK: OK (8 页, 缺 0, 白 0)`；页脚 543–550 逐页核＝PDF−19
- **落盘**：md 55,010 → 75,111 字节／382 → 495 行（追加片段 `_ch11_03.txt` 19,721 字符；落盘前 md 备份到 `snap\bak1103\`）
- **缩览**：`view\ch11-03-pages-s.jpg`（2460×1756，4×2，8 页，页眉页码 543–550）；公式定形件 10 个（`z562_eq39b`、`z563_eq40/41/42`、`z563_note14`、`z564_eq43/44`、`z565_eq45/46/47b`，600dpi，宽 ≤1000）
- **章级**：第 11 章 7 批中 3 批已录，剩 4 批

#### 11-4 已录（2026-11-30）

- **范围**：11.4 Search and Matching Models 全节；p569 y=354（11.4 标题墨迹起点）–p577 y=69（11.5 标题墨迹起点）／印刷 550–558，9 个 PDF 页
- **结构**：1 个 `##`＋5 个 `###`＋23 条编号式＋注 19＋0 表；正文实际止于 p576 页末（p577 上方仅书眉行、0 段）
- **跨页续段**：p569→p570、p573→p574、p574→p575、p575→p576 各有 1 处跨页续段，均已并入同一段；p569 顶部 2 段属 11-3，未重复
- **编号式**：23 条 (11.48)–(11.70) 连号；`$$` 46 个＝23 块；(11.50)(11.51)(11.52) 用 `aligned` 双行、`\tag` 置块末
- **体例**：`$\dot E(t)$`／`$\dot V_E(t)$`、`$\left[y-w(t)-c\right]$`、`$\theta(t)=V(t)/U(t)$`、`$m(\theta)\equiv M(1,\theta)$`、`$k^{-1/\gamma}(\lambda E)^{1/\gamma}(1-E)^{-(1-\gamma)/\gamma}$`、`$\frac{\phi}{1-\phi}$`、`$M(\bullet)$`（原文实心圆点）、`\text{for all }t`；斜体 `*matching function*`／`*thick-market effects*`／`*crowding*`／`*Nash bargaining*`／`*job-finding rate*`／`*vacancy-filling rate*`／`*directed*`／`*posted*`／`*competitive search models*`／`*Diamond–Mortensen–Pissarides model*`
- **图**：1 幅——FIGURE 11.6（p575 页顶，全矢量、`get_images()` 为空，故 600dpi 页重渲后按窗口 (82,63,369,253) 裁切，成品 2392×1584，四边余量 L50/R44/T60/B27 px）
- **注**：Note 19（p576 页底，模型扩展文献：Berger–Bing–Shaw 等）
- **标点**：em dash 4 处（p570 `labor demand—changes in $y$—lead`、p572 `*job-finding rate*—the probability…` 与 `…finds a job—is`）；en dash 5 处（`Diamond–Mortensen–Pissarides` 2、`Shapiro–Stiglitz` 2、`Cobb–Douglas` 1）；弯双引号 4 对（`“return”`／`“dividend”`／`“capital gain”`／`“capital loss”`）；撇号 ASCII 14
- **文字层坑**：`Paralleling` 易误读为 `Parallelling`（600dpi 放大确认单 l）；`M(\bullet)` 原书印实心圆点；p576 `One major set of extensions are ones` 照印
- **照印项**：1 条——p573（印刷 554）(11.58) `$\dot E(t)=U(t)^{1-\gamma}V(t)^{\gamma}-\lambda E(t)$` 右端首项缺系数 `$k$`，与 (11.53)(11.68)(11.69) 的 `$M(U,V)=kU^{1-\gamma}V^{\gamma}$` 不自洽（12 倍放大确认无 `k`）；已入 `errata.md` §11.4
- **自查**：`audit_md --md 11-chapter11.md --pdf … --pages 539-577 → PASS`（`$$` 140＝70 块、tag 70、注 1–19 双向齐、图引 6 张 0 失败；p577 未命中 39 条属 11.5 未录部分）；`page_check.py --pages --start 569 --end 577 --offset 19 → PAGE-CHECK: OK (9 页, 缺 0, 白 0)`；页脚 550–558 逐页核＝PDF−19；`check_figure_edges.py --dir images/chapter11 → EDGE-CHECK: OK (6 张，切字 0，灰带告警 0)`；fig11-6 四角 1:1 目视通过
- **落盘**：md 75,111 → 93,056 字节／495 → 651 行（追加片段 `_ch11_04.txt` 17,681 字符／156 行；落盘前 md 与六文档备份到 `snap\bak1104\`）
- **缩览**：`view\ch11-04-pages-s.jpg`（2372×3347，3×3，9 页，页眉页码 550–558）
- **章级**：第 11 章 7 批中 4 批已录，剩 3 批
#### 11-5 已录（2026-11-30）

- **范围**：11.5 Implications 全节；p577 y=69（11.5 标题墨迹起点）–p583 y=177（11.6 Empirical Applications 标题墨迹起点）／印刷 558–564，7 个 PDF 页
- **结构**：1 个 `##`＋3 个 `###`＋5 条编号式＋注 4 条＋0 表；3 个 `###` 为 Unemployment（p577 y=99.7）／The Impact of a Shift in Labor Demand（p578 y=482.7）／Welfare（p581 y=267.4）
- **边界**：p577 顶部只有 11.5 标题与书眉，无 11.4 残留；p583 顶部 1 段（「This analysis implies that there is no reason to suppose that the natural rate of unemployment is optimal. …」）属本节，已录；标题下方 y=206.2 的 `### Contracting Effects on Employment` 归 11-6。已录 p577–p583；边界页 p583 顶部至下一节标题已分段清点，共 1 段
- **编号式**：5 条 (11.71)–(11.75) 连号；`$$` 10 个＝5 块；短导引句（`The number of vacancies created is therefore given by`／`or`／`which implies`）按本章既有 `Substituting … yields` 同例不缩进；(11.71)(11.74) 句末照印逗号
- **体例**：`$rV_V$`、`$\phi$`、`$\gamma$`、`$\alpha$`、`$w=\phi y$`、`$k^{-1/\gamma}(\lambda E)^{1/\gamma}(1-E)^{-(1-\gamma)/\gamma}$`、`$k\left(\frac{U}{V}\right)^{1-\gamma}$`、`$\left[k(1-\phi)y/c\right]^{1/(1-\gamma)}U$`；斜体 `*frictional unemployment*`／`*job creation*`／`*job destruction*`／`*Beveridge curve*`；互引 `[11.64]` 方括号式照印
- **图**：1 幅——FIGURE 11.7（p579 页顶，全矢量、`get_images()` 为空，600dpi 页重渲后按窗口 (80,63,372,251.6) 裁切，成品 2434×1572，四边余量 L50/R53/T57/B12 px；图右侧贯穿全高的竖直虚线已核对完在框内）
- **注**：Note 20（p578 页底）／21（p579 页底）／22（p580 页底）／23（p582 页底），四条
- **标点**：em dash 13 处；en dash 0；弯双引号 0 对；撇号 ASCII
- **文字层坑**：`inflows into and outflows from unemployment` 首读误作 `into and out of`，600dpi 放大后改正；`Michaillat (2012)` 单 t 双 l；`$k^{-1/\gamma}$` 与 `$1/(1-\gamma)$` 的负号/分数线易漏
- **照印项**：0 条
- **自查**：`audit_md --md 11-chapter11.md --pdf … --pages 539-583 → PASS`（`$$` 150＝75 块、tag 75、注 1–23 双向齐、图引 7 张 0 失败；p583 未命中 14 条属 11.6 未录部分）；`page_check.py --pages --start 577 --end 583 --offset 19 → PAGE-CHECK: OK (7 页, 缺 0, 白 0)`；页脚 558–564 逐页核＝PDF−19；`check_figure_edges.py --dir images/chapter11 → EDGE-CHECK: OK (7 张，切字 0；灰带告警 0)`；fig11-7 四角 1:1 目视通过
- **落盘**：md 93,056 → 110,322 字节／651 → 737 行（追加片段 `_ch11_05.txt` 17,011 字符／85 行；落盘前 md 与六文档备份到 `snap\bak1105\`）
- **缩览**：`view\ch11-05-pages-s.jpg`（2840×2006，4×2，7 页，页眉页码 558–564）
- **章级**：第 11 章 7 批中 5 批已录，剩 2 批


#### 11-6 已录（2026-11-30）

- **范围**：11.6 Empirical Applications 全节；p583 y=177.5（11.6 标题墨迹起点）–p590 页末（印刷 564–571），9 页区间（p591 上部 0 段）
- **结构**：1 个 `##`＋3 个 `###`＋2 条编号式＋注 1 条＋0 表；3 个 `###` 为 Contracting Effects on Employment（p583 y=206.2）／Interindustry Wage Differences（p585 y=487.3）／Survey Evidence on Wage Rigidity（p588 y=260.1）
- **边界**：p583 顶部 1 段（「This analysis implies … open question.」）属 11.5，本批从标题下行读；p591 顶部仅书眉、0 段，「Problems」标题 y=69.4 起归 11-7。已录 p583–p591；边界页 p591 顶部至下一节标题已分段清点，共 0 段
- **编号式**：2 条 (11.76)(11.77)；`$$` 4 个＝2 块；(11.76) 以 $\Delta\ln L_{i,t}$ 起、(11.77) 含两级求和
- **体例**：`$\Gamma$`（Bils 估计式的 $D_{i,t}$ 系数，文本层该字形丢失，600dpi 放大定形）、`$\phi$`、`$\theta$`、`$\gamma_k$`、`$\varepsilon$`、`$L_A$`／`$L_B$`／`$L_C$`；Blinder–Choi 提问按原书缩排排成引用块（`> `，无引号）
- **图**：1 幅——FIGURE 11.8（p584 页顶，全矢量、`get_images()` 为空，600dpi 页重渲后按窗口 (98,64,372,319.5) 裁切，成品 2284×2130，四边余量 L100/R69/T67/B28 px；图注 y=321.1 在窗口外）
- **注**：Note 24（p583 页底）
- **标点**：em dash 4 处（p583 `contracts—for example` 与 `next—would`、p587 `for—age, experience, and so on—he or she`）；en dash 3 处（`Shapiro–Stiglitz`）；弯双引号 6 对；撇号 ASCII
- **文字层坑**：(11.76) 行首 `Δ` 未提取（文字层作 `ln Li,t = …`），`D_{i,t}` 前的 `Γ` 亦丢失（文字层作不可见控制符）；均以 600dpi 像素定形
- **照印项**：0 条
- **自查**：`audit_md --md 11-chapter11.md --pdf … --pages 539-591 → PASS`（`$$` 154＝77 块、tag 77、注 1–24 双向齐、图引 8 张 0 失败；p591 未命中 14 条属 11-7 未录部分）；`page_check.py --pages --start 583 --end 591 --offset 19 → PAGE-CHECK: OK (9 页, 缺 0, 白 0)`；页脚 564–572 逐页核＝PDF−19；`check_figure_edges.py --dir images/chapter11 → EDGE-CHECK: OK (8 张，切字 0；灰带告警 0)`；fig11-8 四角 1:1 与上/下边带目视通过
- **落盘**：md 110,322 → 133,124 字节／737 → 833 行（追加片段 `_ch11_06.txt` 22,802 字符；落盘前 md 与六文档备份到 `snap\bak1106\`）
- **缩览**：`view\ch11-06-pages-s.jpg`（2222×3134，3×3，9 页，页眉页码 564–572）
- **章级**：第 11 章 7 批中 6 批已录，剩 1 批


#### 11-7 已录（2026-11-30）

- **范围**：11.7 Problems 全节（章末习题）；p591 y=69.4（Problems 标题墨迹起点）–p596 页末（印刷 572–577），6 页
- **结构**：`## 11.7　Problems`＋17 题（11.1–11.17）＋1 条注；无 `###`、无编号式、无图、无表
- **边界**：p591 页顶只有书眉（y=44.0），Problems 标题以上 0 段，起点即标题；止点 p596 页末（末行 `if $\gamma<1-\phi$.`），其后 p597 为第 12 章章题页，不属本章。已录 p591–p596；章末节，无下一节标题需清点
- **题号尾**：11.17 题在 p596（印刷 577），下接章末，无第 12 章正文混入
- **注**：Note 25（p593 页底，尾注区起于分隔线）挂在 11.6(a) 末句 `$u_0$` 后；注体三行，含 `$\bar{L}$` 两处
- **体例**：题号 `**11.1. Union wage premiums and efficiency wages.**`（小数题号＋标题并进加粗，裸加粗结束于句点）；小问 `　(a)`、`　　(i)`（全角空格起段、段间空一行）；行内数学 `$\bar{L}$`／`$\bar{w}$`／`$\bar{N}$`／`$\bar{L}_I$`／`$C_i^E$`／`$C_i^U$`／`$N_{\mathrm{EQ}}$`／`$V^{\mathrm{EQ}}$`／`$F'(\bullet)$`／`$\frac{1}{2}$`
- **标点**：en dash 12 处（`Shapiro–Stiglitz` 2、`Diamond–Mortensen–Pissarides` 4、`fair wage–effort`、`Harris–Todaro`、`Cobb–Douglas`、式区间 3）；em dash 2 处（p594 `bad state—that is`、`good state—that is`）；弯双引号 3 对（p591 Summers 引语、p592 `“fair wage”`、p594 `“overemployment”`）；撇号 ASCII 45 处
- **文字层坑**：行间上下标被拆成独立 span（`C E`／`i`、`w∗`／`i`），`w` 与 `N` 的上划线（bar）全部丢失（作 `w`、`N`、`L` 裸字），`½` 作 `1 2`；均以 600dpi 像素定形
- **照印项**：0 条
- **自查**：`audit_md --md 11-chapter11.md --pdf … --pages 539-596 → PASS`（`$$` 154＝77 块、tag 77、注 1–25 双向齐、图引 8 张 0 失败）；`page_check.py --pages --start 591 --end 596 --offset 19 → PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；页脚 572–577 逐页核＝PDF−19
- **落盘**：md 133,124 → 150,715 字节／833 → 1,001 行（追加片段 `_ch11_07.txt` 17,528 字符；落盘前 md 与六文档备份到 `snap\bak1107\`）
- **缩览**：`view\ch11-07-pages-s.jpg`（3×2，6 页，页眉页码 572–577）
- **章级**：第 11 章 7 批全部落盘，全章闭环


#### 12-1 已录（2026-11-30）

- **范围**：章题＋章引言＋12.1 Inflation, Money Growth, and Interest Rates 全节；p597–p602 y=342（印刷 578–583），6 页
- **结构**：`# Chapter 12　MONETARY POLICY` ＋章引言 4 段；`## 12.1　Inflation, Money Growth, and Interest Rates` ＋3 个 `###`（Inflation and Money Growth／Money Growth and Interest Rates／The Case of Incomplete Price Flexibility）
- **边界**：章题页 p597（无上一节）；12.1 标题 p598 y=114，其上方 2 行为章引言末段续文，已录；止点 12.2 标题 p602 y=342，其上方为 12.1 末段（3 段）与 `###` 标题，已录；12.2 正文（2 段＋注 3 之后的正文）留 12-2
- **校正**：全书表原估值「止于 p601」，实核 12.2 标题在 p602 y=342
- **编号式**：4——(12.1) `M/P=L(i,Y)`、(12.2) `P=M/L(i,Y)`、(12.3) `i≡r+π^e`、(12.4) `P=M/L(\bar r+\pi^e,\bar Y)`
- **插图**：2 幅，矢量（全书 `get_images()`=0）→ 600dpi 页渲 clip 直裁：fig12-1（2267×1609，窗口 pt 90/65–362/258）、fig12-2（2192×3392，窗口 105/68–368/475）；`EDGE-CHECK: OK (2 张，切字 0；灰带告警 0)`，四角 1:1 目视（图 12.1 底轴名、图 12.2 顶右与底轴 `t_0`/`Time` 均在）
- **注**：1–3（p601 页底两条、p602 页底一条），标记集合＝注块集合
- **标点**：em dash 6 处（`models—a backward-looking`、`seignorage—the revenue`、`growth—from large`、`that—since…jump—`（1 处段内两连）、`inflation—the ends of hyperinflations—`（1 处两连）、`bond—that is`）；en dash 1 处（`1980–2006`）；斜体术语 `inflation bias`／`deficit bias`／`seignorage`／`Fisher identity`／`Fisher effect`／`nominal`／`real`／`liquidity effect`／`bubble paths`／`IS`
- **照印项**：0 条
- **自查**：`audit_md --md 12-chapter12.md --pdf … --pages 597-602 → PASS`（`$$` 8＝4 块、tag 4、图引 2 张 0 失败、注 1–3 双向齐；p602 未命中 25 项全属未录的 12.2 正文）
- **落盘**：新建 `markdown/12-chapter12.md`（12,610 B / 91 行），YAML `pdf_pages` p597–p678、`printed_pages` 578–659
- **缩览**：`view\ch12-01-pages-s.jpg`（3×2，6 页，578–583）

#### 12-2 已录（2026-11-30）

- **范围**：12.2 Monetary Policy and the Term Structure of Interest Rates 全节；p602 y=342–p606（印刷 583–587），5 页
- **结构**：`## 12.2　Monetary Policy and the Term Structure of Interest Rates`（全角空格）＋2 个 `###`（The Expectations Theory of the Term Structure／Empirical Application: The Term Structure and Changes in the Federal Reserve's Funds-Rate Target）；正文 24 段（开篇 1＋首个 `###` 下 7＋应用节 16，含 3 段贴式说明「That is, …」「where $E_t$ …」「where $\Delta R_t^i$ …」等）
- **边界**：起页 p602 取 y=342 以下（其上方 y≈44 页眉「12.2 Monetary Policy…583」为同名页眉，勿与标题混；12.2 标题墨迹 y=342 起，其下 2 段＋`###` 标题＋1 段续文，已录）；止点 12.3 标题 p607 y=69，p607 页顶仅页眉「588」，12.2 以 p606 页底注 4 收尾，无跨页残段（故 12-2 恰 5 页，原表估值正确）
- **编号式**：5——(12.5) `i_t^n=(i_t^1+i_{t+1}^1+\cdots+i_{t+n-1}^1)/n`；(12.6) 同前式右端加 `E_t` 与 `+\theta_{nt}`（原文尾带逗号）；(12.7) `\Delta R_t^i=b_1^i+b_2^i\Delta FF_t+u_t^i`；(12.8) `\pi_t=a+b_C\hat{\pi}_t^C+b_F\hat{\pi}_t^F+e_t`；(12.9) `\hat{\pi}_t^F=\alpha+\beta\Delta FF_t+\gamma\hat{\pi}_t^C+\varepsilon_t`（(12.7)(12.8)(12.9) 尾均带逗号）
- **插图**：0 幅；0 表；注 4（1 条，p606 页底：1997 后美国通胀指数化债券、英国 1981 起，附 Gürkaynak–Sack–Swanson 等三组文献）
- **文字层坑**：`Federal Reserve's` 撇号在文字层与视觉均为 ASCII，标题同名处亦用 ASCII；`1974–1979` 为 en dash；`1 percentage point` 后接 `1/4` 为**堆叠分数**（600dpi 复核确认为 `$\frac{1}{4}$`，非 `1 1/4` 混排）；`\hat{\pi}` 上线帽、`\varepsilon`（非 `e`）须按式 (12.8)(12.9) 复核；1400px 读件曾把 p606「the Federal Reserve ha**s** useful information」误读为 `have`，600dpi 定形为 `has`
- **照印项**：0 条
- **自查**：`audit_md --md 12-chapter12.md --pdf … --pages 597-606 → PASS`（`$$` 18＝9 块、tag 9、图引 2 张 0 失败、注 1–4 双向齐；残差 p602 3／p603 2／p604 1／p605 3／p606 3 项全为行尾断词碎片（`cations`/`pansions`/`terest`/`ically`/`strate`/`informa`/`assump`/`flation`/`partici`/`develop`/`overwhelm`/`predict`））
- **落盘**：`markdown/12-chapter12.md` 12,610 → 25,765 B／91 → 157 行（追加片段 `_ch12_02.md`）；YAML `progress` 改为「12-1、12-2 已录，12-3…12-11 未录」
- **缩览**：`view\ch12-02-pages-s.jpg`（3×2，5 页，578–583 之后的 583–587）

#### 12-3 已录（2026-11-30）

- **范围**：12.3 The Microeconomic Foundations of Stabilization Policy 全节；p607 y=69–p615 y=515（印刷 588–596），9 页
- **结构**：`## 12.3　The Microeconomic Foundations of Stabilization Policy`（全角空格）＋5 个 `###`；正文 40 段（含 6 处跨页续段：p609「long-term relationships…」、p610「terms, increased uncertainty…」、p611「Thus economists…」、p612「cause output…」、p613「is straightforward…」、p615「output do not appear…」）
- **边界**：12.3 标题 p607 y=68.6；原估值止于 p614，实核 p615 y=515 以上仍是 12.3（末段续文＋`### Concluding Comments` 及其整段），12.4 标题墨迹 y=514.5 → 本批 9 页（p615 半页）；12.4 起页补 y=515，其止点仍为 p620 页末（12.5 标题在 p621 页顶 y=68.4，无残段）
- **编号式**：5——(12.10) `y_t=y_t^n+b(\pi_t-\pi_t^e)+u_t`；(12.11) `\pi_t=\pi_{t-1}+\lambda(y_t-y_t^n)+v_t`；(12.12) `W_t=-c[y_t^*-y_t]-f(\pi_t),\ c>0`；(12.13) `U(C)=C^{1-\theta}/(1-\theta),\ \theta>0`；(12.14) `E[U(C)]\simeq \bar{C}^{1-\theta}/(1-\theta)-(\theta/2)\bar{C}^{-\theta-1}\sigma_C^2`（(12.10)–(12.12) 尾带标点，右端附条件 `c>0`／`\theta>0` 用 `\qquad` 隔开）
- **插图**：0 幅；0 表；注 5–9（p607 «Friedman 1969 / Tolley 1957»、p609 公众厌恶的通胀误读、p610 «通缩合约与通胀险市场» 与 «Akerlof…Elsby 文献»、p614 «不确定性对投资净效应复杂»）
- **文字层坑**：11 页内负号一律 U+2212（本批 (12.12) 即 `−`），落盘统一 ASCII `-`；(12.14) 用 `\simeq`（非 `\approx`）；`f(\bullet)` 为实心圆点占位；`\hat`／`\bar` 未见丢符，`\sigma_C^2` 的平方在 `\sigma` 上而非 `C` 上须按式复核；p614「episodes like Great Depression」印刷**无定冠词**，照印（非 12.4 段的「in the Great Depression」）
- **照印项**：0 条
- **自查**：`audit_md --md 12-chapter12.md --pdf … --pages 607-615 → PASS`（`$$` 28＝14 块、tag 14、注 1–9 双向齐、图引 2 张 0 失败；残差 p607 3／p608 5／p609 3／p610 3／p611 2／p612 2／p613 3／p614 6 项全为行尾断词碎片；p615 6 项中 `private`／`proach`／`statements` 属未录的 12.4 正文，`founda`／`lization` 属 12.3 断词）
- **落盘**：`markdown/12-chapter12.md` 25,765 → 52,422 B／157 → 267 行（追加片段 `_ch12_03.md`）；YAML `progress` 改为「12-1…12-3 已录，12-4…12-11 未录」
- **缩览**：`view\ch12-03-pages-s.jpg`（3×3，9 页，页眉页码 588–596）

#### 12-4 已录（2026-11-30）

- **范围**：12.4 Optimal Monetary Policy in a Simple Backward-Looking Model 全节；p615 y=515–p620 页末（印刷 596–601），6 页
- **结构**：`## 12.4　Optimal Monetary Policy in a Simple Backward-Looking Model`（全角空格）＋3 个 `###`（Assumptions／Analyzing the Model／Discussion）；正文 28 段（含「where…」「or」「It follows that」「with φ…」「(The reason…」贴式短引导 7 段；跨页续段 3 处：p615→p616 开篇段、p616→p617 的 white-noise 句、p618→p619 的 `q^*` 段）
- **边界**：12.4 标题墨迹 p615 y=514.5（正文起 y≈530）；止于 p621 页顶 12.5 标题 y=68.4，p620 页末无残段 → 6 页；与批表估值一致（本批未出「少一页」偏差）
- **编号式**：19——(12.15)–(12.33)。(12.15)–(12.19) 五行纵排、每行各自 tag（右端条件用 `\qquad` 与主式隔开）；(12.23)(12.24)(12.25) 各两行、两行共用 1 个 tag；(12.20)–(12.22)、(12.26)–(12.33) 单行式
- **插图**：0 幅；0 表；注 10–12（p617 两条：ε^π 第三类冲击、线性与贴现和式；p619 一条：t 期动作不影响 π_t、π_{t+1}）
- **文字层坑**：p615 (12.19) 的 Δ 与 p616「driving processes—shocks」的 em dash 文字层均丢；(12.16) 括号内 `y_{t-1}-y_{t-1}^n` 被拆成多块；`q^*` 星号、(12.29) 分母 η、(12.25) 两处分母 600dpi 定形；负号 U+2212 统一落盘 ASCII `-`
- **照印项**：1 条——p619（印刷 600）「As, Svensson and Ball point out」`As` 后多一逗号，已进 `errata.md`，md 照印
- **自查**：`audit_md --md 12-chapter12.md --pdf … --pages 615-620 → PASS`（`$$` 66＝33 块、tag 33、注 1–12 双向齐、图引 2 张 0 失败；残差 p615 3／p616 2／p618 2／p619 2／p620 4 项全为行尾断词碎片）
- **页核**：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；书眉页码抽核 p615=596、p616=597、p620=601、p621=602（PDF−19 全吻合；本书页码在书眉，不在页脚）
- **落盘**：`markdown/12-chapter12.md` 52,689 → 66,397 B（追加片段 `_ch12_04.md`）；YAML progress 改为「12-1…12-4 已录」
- **缩览**：`view\ch12-04-pages-s.jpg`（3×2，6 页，书眉页码 596–601）

#### 12-5 已录（2026-11-30）

- **范围**：12.5 Optimal Monetary Policy in a Simple Forward-Looking Model 全节；p621 y=68–p626 y=405（印刷 602–607），6 页
- **结构**：`## 12.5　Optimal Monetary Policy in a Simple Forward-Looking Model`（全角空格）＋4 个 `###`（Assumptions／The “Divine Coincidence”／Implementing the Optimal Policy／Breaking the Divine Coincidence）；正文 32 段（贴式短引导 8 段；跨页续段 3 处：p621→p622 的 conflict 段、p623→p624 的 and that the possible values 段、p625→p626 的 E_t[y_{t+1}] 段）
- **边界**：起点即 p621 页顶 12.5 标题墨迹 y=68.4（12.4 已于 p620 页末收尾）；止点 p626 y=405.3 处 12.6 标题，该标题以下（Interest-Rate Rules versus Money-Stock Rules 等）归 12-6 → 6 页；批表原估「p621–p625、5 页」，实核多一页
- **编号式**：10——(12.34)–(12.43)。(12.38) 两行 `aligned`、tag 落块末（原书 tag 印在首行右侧）；(12.41) 两个 `bmatrix`，矩阵内分数用 `\dfrac`；(12.42) 大根式一行为一条
- **插图**：0 幅；0 表；注 13–14（p622：负利率约束；p624：unit circle 名称由来）
- **文字层坑**：p623「sunspot equilibria—that is」的 em dash、p626「(see [12.34]–[12.35])」与「Chapters 7–8」的 en dash 均丢，须 600dpi 补；`\bar{x}`（p623 末行、p624 首两行）、`\tilde{y}`、`y^*`、`y^n` 上下标在文字层被拆散；「|A| ≥ 1」的 ≥ 须放大核
- **人名重音**：`Galí` 全书带重音符（p622「Blanchard and Galí」、p623 两处、p624 一处、p626 两处），1400px 读件会看成 `Gali`，须 2400dpi 定形——本批已按带重音符落盘
- **照印项**：2 条——①p623（印刷 604）「when the central just sets $i_t=r_t^n$」漏 `bank`；②p625（印刷 606）「$y-y^n$ is steady at $(1-\beta)\pi$」按 (12.35) 稳态解应为 $(1-\beta)\pi/\kappa$，疑脱 `/κ`。两条均照印，已进 `errata.md`
- **自查**：`audit_md --md 12-chapter12.md --pdf … --pages 621-626 → PASS`（`$$`/`\tag` 配对、注 1–14 双向齐、图引 2 张 0 失败；p626 未命中 12 词全属 12.6 未录部分，属预期）
- **页核**：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；书眉页码 602／603／604／605／606／607 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 66,517 → 83,096 B（追加片段 `_ch12_05.md`）；YAML progress 改为「12-1…12-5 已录」
- **缩览**：`view\ch12-05-pages-s.jpg`（3×2，6 页，书眉页码 602–607）

#### 12-6 已录（2026-11-30）

- **范围**：12.6 Some Additional Issues Concerning Interest-Rate Rules 全节；p626 y=405–p634 y=175（印刷 607–615），9 页
- **结构**：`## 12.6　Some Additional Issues Concerning Interest-Rate Rules`（标题原书两行居中，全角空格）＋3 个 `###`（Interest-Rate Rules versus Money-Stock Rules／Some Issues in the Design of Interest-Rate Rules／Empirical Application: Estimating Interest-Rate Rules）；正文 35 段
- **边界**：起点 p626 y=405.3 的 12.6 标题（其上 0 段，12.5 已止于 p626 y=368）；止点 p634 y=174.7 的 12.7 标题（其上仅 p634 页顶一段续文，属 12.6 末段）→ 9 页；批表原估「p626–p633 / 607–614 / 8 页」，实核多一页
- **编号式**：9——(12.44)–(12.52)。(12.51)(12.52) 各三行 `aligned`、tag 落块末（原书 tag 印在第二行右侧）；其余 7 条单行式
- **插图**：0 幅；0 表；注 15–17（p629 Rudebusch/Orphanides、p630 Bernanke and Woodford、p633 参数反推）
- **照印项**：1 条——p631「One set of financial variable that may be particularly important」印单数 `variable`（应为复数），600dpi 确认
- **文字层坑**：`\bar{\pi}^*`（p633 三处）文字层丢上划线，须 600dpi 补；`1960Q1–1979Q2`、`1979Q3–1996Q4` 的 en dash 丢失；「pre-Volcker」「Volcker-Greenspan」为弯引号；`i_t^*`、`y_{t+k}^n`、`\phi_\pi` 下标在文字层被拆块
- **人名**：全篇 `Galí` 带重音符（p630、p632 三处、p633 六处），`Cúrdia`（p631）带重音；2400dpi 抽样确认
- **自查**：`audit_md --pages 626-634 → PASS`（`$$` 104／tag 52 配对、注 1–17 双向齐、图引 2 张 0 失败；p634 的 25 处未命中全属 12.7 未录区）
- **页核**：`PAGE-CHECK: OK (9 页, 缺 0, 白 0)`；书眉页码 607–615 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 83,215 → 106,130 B（追加 `_ch12_06.md`）；YAML progress 改为「12-1…12-6 已录」
- **缩览**：`view\ch12-06-pages-s.jpg`（3×3，9 页，标签 p626/607 … p634/615）

#### 12-7 已录（2026-11-30）

- **范围**：12.7 The Zero Lower Bound on the Nominal Interest Rate 全节（含 Concluding Remarks）；p634 y=175–p649 y=69（印刷 615–630），16 页
- **结构**：`## 12.7　` 全角空格＋原书两行标题；7 个 `###`（The Assumptions of the Krugman Model／Preliminaries／The Liquidity Trap in the Krugman Model／Addressing a Liquidity Trap in the Krugman Model／Policies to Raise Expected Inflation in a Liquidity Trap／Other Policies to Stimulate the Economy in a Liquidity Trap／Concluding Remarks）；正文约 52 段
- **边界**：起点 p634 y=174.7 的 12.7 标题（其上 0 段，12.6 末段止于 p634 y=151.8）；止点 p649 y=68.7 的 12.8 标题（其上 0 段，12.7 正文止于 p648 页末「This is clearly a pressing area for research.」）→ 16 页；批表原估「p634–p648 / 615–629 / 12 页」
- **编号式**：10——(12.53)–(12.62)。(12.55)、(12.61) 各两行 `cases`（`=\dfrac{M_t}{P_t}`／`\le\dfrac{M_t}{P_t}`，`if i_t>0`／`if i_t=0.`）；(12.58)、(12.62) 各两行 `aligned` 共用 1 个 tag（原书 tag 分别印在两行之间右侧、次行右侧）；(12.53) 带 `\text{for all }t`
- **插图**：4 幅（12.3 p638、12.4 p640、12.5 p641、12.6 p643）；均为矢量图页（`get_images`＝0），改 600dpi 渲染直裁、零增强零加边；12.4、12.6 双面板各共用一条图注不拆；1:1 四角抽检＋`EDGE-CHECK: OK (6 张，切字 0；灰带告警 0)`
- **图移置**：12.3／12.4／12.6 印刷位置落在句中断处，按「保段落完整、图随段后」处理（12.3 置「Thus when $M$ and $a$ are constant…」段后；12.4 置「Panel (b) of the figure…」段后；12.6 置「$P_1$ no longer enters the equation…」段后；12.5 置「Krugman's second central experiment…」段后）——同 9-5 五图移置体例，待用户拍板
- **注**：18（p634）、19–20（p635）、21–22（p642）、23–24（p645）、25–26（p647）；注 22 排在 (12.62) 块之后；注 24 含行内式 `i_t=r^n+\phi_\pi(\pi_t-\pi^*)+\phi_y(\ln Y_t-\ln Y_t^n)`
- **文字层坑**：p637「Equation (12.55)」跨句、p644「(see [12.34]–[12.35])」类 en dash 与 `2009–2012` 的 en dash 均丢；`y^*`、`i_t`、`a_t` 上下标拆块；负号为 U+2212，落盘统一 ASCII `-`
- **人名**：`Cúrdia`（p647）带重音，1300dpi 确认；`Vissing-Jorgenson`（p647 两处）原书缺 `e`，文字层与 2400dpi 一致，照印并进 `errata.md`
- **自查**：`audit_md --pages 634-649 → PASS`（`$$` 124＝62 块、tag 62、图引 6 张 0 失败、注 1–26 双向齐、`[link]/[format]` 全 0；p649 未命中 16 词全属 12.8 未录区）
- **页核**：`PAGE-CHECK: OK (16 页, 缺 0, 白 0)`；书眉页码 615–630 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 106,130 → 142,650 B（追加 `_ch12_07.md`，快照 `_ch12_stage7.txt`）；YAML progress 改为「12-1…12-7 已录」
- **缩览**：`view\ch12-07-pages-s.jpg`（4×4，16 页，标签 p634/615 … p649/630）＋`view\ch12-figs-02.jpg`（12.3–12.6 四图 2×2）
#### 12-8 已录（2026-11-30）

- **范围**：12.8 The Dynamic Inconsistency of Low-Inflation Monetary Policy 全节（含 Addressing the Dynamic-Inconsistency Problem）；p649 y=68.7–p656 y=505.6（印刷 630–637），8 页
- **结构**：`## 12.8　` 全角空格＋原书两行标题（The Dynamic Inconsistency of Low-／Inflation Monetary Policy）；4 个 `###`（Assumptions／Analyzing the Model／Discussion／Addressing the Dynamic-Inconsistency Problem）；正文 33 段
- **边界**：起点 p649 y=68.7 的 12.8 标题（其上仅书眉行带 y=44–53.9，0 段）；止点 p656 y=505.6 的 12.9 标题（其上为 12.8 末段「…for central bankers.[31]」一段）→ 8 页；批表原估「p649–p655 / 630–636 / 7 页」
- **编号式**：9——(12.63)–(12.71)。(12.63) 带 `\quad b>0,`、(12.64) 带 `\quad y^*>y^n,\quad a>0.`；(12.65) 为 `\min_{\pi}` 的目标函数；(12.67)、(12.68) 各两行 `aligned`、共用 1 个 tag（原书 tag 印在两行之间右侧）；其余 7 条单行式
- **插图**：2 幅（12.7 p651、12.8 p655）；均矢量图页（`get_images`＝0），600dpi 渲染直裁、零增强零加边；12.7 图注单行、12.8 图注两行不拆；1:1 顶部/底部抽检＋`EDGE-CHECK: OK (8 张，切字 0；灰带告警 0)`
- **图移置**：12.7 置于 (12.67) 之后、「Figure 12.7 plots…」段之前；12.8 置于 (12.70) 之后、「Figure 12.8 shows…」段之前（紧贴引用段落之前，非句中断处）——待用户拍板
- **注**：27（p649）、28（p652）、29（p653）、30（p654，长注 punishment equilibria／incentive contracts）、31（p656，排于 12.9 标题之下）
- **文字层坑**：p656「(at least over the range where $\pi^e\ge\pi^*$)」的 `≥` 经 600dpi 确认写作 `\ge`；`nondistortionary`（p653 连写）、`postwar`、`one-day crash`、`lump-sum tax` 均照印；`y^n`／`y^*`／`a'` 上下标文字层拆块
- **人名**：`Backus and Driffill (1985)`、`Barro (1986)`、`Barro and Gordon (1983)`、`Persson and Tabellini, 1993; Walsh, 1995`、`Rogoff (1985)` 均照印；无重音争议项
- **自查**：`audit_md --pages 649-656 → PASS`（`$$` 142＝71 块、tag 71、图引 8 张 0 失败、注 1–31 双向齐、`[link]/[format]` 全 0；p656 未命中 5 词含 `Independence` 属 12.9 未录区）
- **页核**：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`；书眉页码 630–637 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 142,650 → 162,606 B（追加 `_ch12_08.md`）；YAML progress 改为「12-1…12-8 已录」
- **缩览**：`view\ch12-08-pages-s.jpg`（3×3，8 页，标签 p649/630 … p656/637）＋`view\ch12-figs-03.jpg`（12.7–12.8 两图）

#### 12-9 已录（2026-11-30）

- **范围**：12.9 Empirical Applications 全节（2 个 `###`：Central Bank Independence and Inflation／The Great Inflation）；p656 y=505.6–p661 y=462.3（印刷 637–642），6 页
- **结构**：`## 12.9　Empirical Applications`＋原书两行子标题；正文 18 段（2 个 `###` 各首段不缩进、其余 15 段缩进）；跨页续段 5 处（p656→p657、p657→p658、p658→p659、p659→p660、p660→p661）
- **边界**：起点 p656 y=505.6 的 12.9 标题（其上为 12.8 末段「…for central bankers.[31]」与注 31）；止点 p661 y=462.3 的 12.10 标题（其上为 12.9 末段「…leaves an important part of the Great Inflation unexplained.」）→ 6 页；批表原估「p656–p660 / 637–641 / 5 页」
- **编号式**：0 条（本站唯一无编号式的正文小节）；0 表；全节纯文字＋两幅图
- **插图**：2 幅——12.9（p657，Alesina–Summers 十四国散点，纵轴 Average inflation (percent)、横轴 Index of central bank independence）、12.10（p659，US/UK/AU/JP 四条折线 1961–2000）；均矢量页（`get_images`＝0），600dpi 渲染直裁、零增强零加边；1:1 四边抽检＋`EDGE-CHECK: OK (10 张，切字 0；灰带告警 0)`
- **图注**：12.9 图注单行、末尾挂注 32；12.10 图注原书两行（「…Australia, and／Japan, 1961–2000」）合为一行，1961–2000 用 en dash（600dpi 确认）
- **图移置**：12.9 置于第 3 段（末句「Figure 12.9 is representative of the results.」）之后、注 32 紧随图注；12.10 置于「The Great Inflation」首段（末句「…referred to as the *Great Inflation*.」）之后——同 10-5 体例（引图段落整段之后），待用户拍板
- **注**：32（p657，图 12.9 出处：Alesina and Summers, *Journal of Money, Credit, and Banking*, Vol. 25, No. 2）、33（p661，beliefs 视角；注块印在 12.10 标题之下，标记在 12.9 末段引文末）
- **文字层坑**：`Kydland–Prescott model`（p660）文字层丢 en dash，600dpi 确认为 en dash；`1961–2000`（图注）同；p658「four countries—the United States…Japan—from 1961 to 2000」两处 em dash 丢失；`World War I`（罗马数字）文字层正常
- **人名/年份**：Alesina (1988)、Grilli, Masciandaro, and Tabellini (1991)、Cukierman, Webb, and Neyapti (1992)、Posen (1993)、Campillo and Miron (1997)、Pollard (1993)、Sargent (1999)、Cho, Williams, and Sargent (2002)、DeLong (1997)、Weise (2009)、Orphanides (2003b)、Primiceri (2006)、Samuelson and Solow (1960)、C. Romer and D. Romer (2002)、Nelson (2005) 均照印
- **自查**：`audit_md --pages 656-661 → PASS`（`$$` 142＝71 块（本节 0 块，全章累计）、tag 71、图引 10 张 0 失败、注 1–33 双向齐、`[link]/[format]` 全 0；p661 未命中 6 词含 `extraordinarily`／`reaches` 属 12.10 未录区）
- **页核**：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；书眉页码 637–642 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 162,606 → 176,003 B（追加 `_ch12_09.md`）；YAML progress 改为「12-1…12-9 已录」
- **缩览**：`view\ch12-09-pages-s.jpg`（3×2，6 页，标签 p656/637 … p661/642）＋`view\ch12-figs-04.jpg`（12.9–12.10 两图）

#### 12-10 已录（2026-11-30）

- **范围**：12.10 Seignorage and Inflation 全节（2 个 `###`：The Inflation Rate and Seignorage／Seignorage and Hyperinflation）；p661 y=462.3–p671 y=68（印刷 642–651），10 页
- **结构**：`## 12.10　Seignorage and Inflation`＋两个 `###`；正文 63 段（两个 `###` 首段不缩进）；跨页续段 3 处（p665→p666、p667→p668、p670 续段）
- **边界**：起点 p661 y=462.3 的 12.10 标题墨迹（`search_for` 命中）；止点 p671 y=68.3 的 Problems 标题墨迹 → 10 页，与批表「p661–p670 / 642–651 / 10 页」完全一致，无需改页数
- **编号式**：14 条（(12.72)–(12.85)）；0 表
- **插图**：4 幅——12.11（p664，通胀税拉弗曲线）、12.12（p665，铸币税需求如何决定通胀，含 `S^{MAX}`／`G` 虚线）、12.13（p669，不可持续铸币税下的 `ṁ/m`–`ln m` 相位图）、12.14（p670，可持续情形，曲线跨 0 线）；均矢量页（`get_images`＝0），600dpi 直裁、零增强零加边
- **裁图返工**：fig12-12 首裁 `y1=262.8` 把 x 轴 `g₁／1b／g₂／g_M` 整行切掉，改窗 `y1=275.6` 重裁并 1:1 复核通过；fig12-11 同步重裁；终检 `EDGE-CHECK: OK (14 张，切字 0；灰带告警 0)`
- **图注**：12.11 单行；12.12 单行；12.13／12.14 原书各两行（「…when seignorage needs／are unsustainable」「…／are sustainable」）合为一行；四图图注均不挂注
- **图移置**：12.11 置「The first term of (12.76)…shown in Figure 12.11.」段后；12.12 置「Now consider…given by $g_1$.」段＋注 36 之后；12.13 置「Thus, since $b\beta$…explosive inflation.」段＋注 38 之后；12.14 置「…is unstable.[39]」段＋注 39 之后（注块紧贴含标记段落，图不插在两者之间）——同 10-5／12-9 体例，待用户拍板
- **注**：34（p662，政治过程为何需要巨额铸币税，指向 §13.6）、35（p663，Phelps 1973 名义利率作税率）、36（p666，*Tanzi*（*Olivera-Tanzi*）效应）、37（p667，非前瞻假设与第 9 章 $q$ 模型）、38（p668，二次求导判相图形状）、39（p669，$\beta<1/b$ 失效后的稳定性，两段脚注）、40（p670，临时性货币增长的严格处理，指向 n. 37）
- **文字层坑**：`2007–2009`、`1922–1923`、`$g_1$／$g_2$／$g_M$` 下标、`10^{27}` 上标均经 400–600dpi 条带确认；em dash 三处（`seignorage—that is`、`money growth—and hence the rate of inflation—is`、`some level—empirically, in the triple-digit range—`）文字层丢失，照印补齐；`Bresciani-Turroni, 1937` 连字符照印
- **体例**：`L_i<0`／`L_Y>0` 行内分写；`S^{\mathrm{MAX}}` 用 `\mathrm` 正体（同 ch10 七处体例）；注 39 两段用 `>` 空行 + `> 　` 起段（同 ch10 510–511 行体例）
- **自查**：`audit_md --pages 661-670 → PASS`（`$$` 170＝85 块、tag 85、图引 14 张 0 失败、注 1–40 双向齐、`[link]/[format]` 全 0；p661–p670 未命中词均为跨行断词碎片）
- **页核**：`PAGE-CHECK: OK (10 页, 缺 0, 白 0)`；书眉页码 642–651 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 176,003 → 196,437 B／1,061 行（追加 `_ch12_10.md`）；YAML progress 改为「12-1…12-10 已录」
- **缩览**：`view\ch12-10-pages-s.jpg`（4×3，10 页，标签 p661/642 … p670/651）＋`view\ch12-figs-05.jpg`（12.11–12.14 2×2）

#### 13-4 已录（2026-12-01）

- **范围**：13.4 Political-Economy Theories of Budget Deficits 全节；p697 y=251.5–p700 y=114.8（印刷 678–681 上），4 页
- **结构**：`## 13.4　Political-Economy Theories of Budget Deficits`＋13 段（首段不缩进、其余段首 `　` 缩进）；本节无 `###`；跨页续段 2 处（p697 末段→p698 首段「legislatures and／officials dole out…」、p699 末段→p700 首段「…it is to show what／is needed for…」）
- **边界**：起点 p697 y=251.5 的 13.4 标题墨迹；止点 p700 y=114.8 的 13.5 标题墨迹（`heads13.txt` 实测 15.9pt）→ 4 页；批表原估「p697–p699 / 678–680 / 3 页」，实测本节末段落到 p700 上半（y=92.0 结束），页数校正为 4
- **编号式**：0 条；0 表 0 图
- **注**：16（p698，长注：经济学家的研究／教学／建言通过「观念」改变政策；若结果都是完全知情者的均衡则只能观察不能改变）、17（p699，美国证据显示减税与债务累积对未来支出影响不大，C. Romer and D. Romer 2009）、18（p700，本节聚焦 deficit bias 而省略的其他低效来源：Shleifer and Vishny 1992/1993/1994、Coate and Morris 1995、Acemoglu and Robinson 2000/2002）
- **文字层坑**：`A second strand—and the one we will focus on—is concerned`（p697）与 `the costs—the lower future purchases and higher future taxes that are needed to satisfy the government's budget constraint—are indirect`（p698）两对 em dash 丢失；斜体仅首见处（`*deficit bias*`、`*new political economy*`，p697），后文同词正体照印
- **公式口径**：无公式
- **照印疑误**：0 条
- **自查**：`audit_md --pages 697-700 → PASS`（`$$` 40＝20 块不变、tag 20 不变、图引 0、注 1–18 双向齐、`[link]/[format]` 全 0；p700 未命中 18 词全属 13.5 未录区）
- **页核**：`PAGE-CHECK: OK (4 页, 缺 0, 白 0)`；书眉页码 678–681 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 52,234 → 61,397 B／319 行（追加 `_ch13_04.md`）；YAML progress 改为「13-1…13-4 已录」
- **缩览**：`view\ch13-04-pages-s.jpg`（2×2，4 页，标签 p697/678 … p700/681）

#### 13-3 已录（2026-12-01）

- **范围**：13.3 Tax-Smoothing 全节（4 个 `###`：Tax-Smoothing under Certainty／Tax-Smoothing under Uncertainty／Implications／Extensions）；p692 y=163.0–p697 y=251.5（印刷 673–678 上），6 页
- **结构**：`## 13.3　Tax-Smoothing`＋4 个 `###`；正文 12 段（`###` 首段不缩进、式后接续段落不缩进、`###` 内第 2 段起缩进）；跨页续段 3 处（p692 末段→p693 首段、p694 末段→p695 首段、p696 末段→p697 首段）
- **边界**：起点 p692 y=163.0 的 13.3 标题墨迹；止点 p697 y=251.5 的 13.4 标题墨迹（`heads13.txt` 实测 15.9pt）→ 6 页；批表原估「p692–p696 / 673–677 / 5 页」，实测 p697 上部的 Extensions 第三条续段仍属本节，页数校正为 6
- **编号式**：9 条（(13.12)–(13.20)）；(13.13) 为三行块（首行 `\min_{T_0,T_1,\ldots}` 目标＋`\qquad\text{subject to}`、次行前置 `&` 承接预算约束、一个 tag 落在约束行）；(13.14)(13.15) 为两行 `aligned` 推导链（首行取 `\Delta T` 一次项、次行化简），各一个 tag；0 表
- **注**：11（p692，其他偏离存在但可用货币／税收政策对冲）、12（p693，$G$ 在本章多数模型取净额口径、本模型取购买＋转移支付，$T$ 取总额）、13（p694，税率水平＝所需收入现值／产出现值）、14（p696，转移支付逆周期，故衰退期亦偏高）、15（p696，含资本的最优税收文献：Chari and Kehoe 1999／Golosov, Kocherlakota, and Tsyvinski 2003／Diamond and Saez 2011／Farhi and Werning 2012）
- **文字层坑**：`f(\bullet)`／`f''(\bullet)`／`E_t[\bullet]` 的间隔号 bullet 在文字层为空；`taxes as a share of output—the tax rate—must be constant`（p694）两处 em dash 丢失；$\Delta T$ 的 Δ 在文字层整体缺失（p694 四段、p695 一段，600dpi 条带复核为大写 Delta）
- **公式口径**：`\mathrm{MB}`／`\mathrm{MC}` 正体；`f'\left(\frac{T_t}{Y_t}\right)` 统一 `\left(…\right)` 自适应括号；`\bullet` 表 $\bullet$；`\min_{T_0,T_1,\ldots}` 下标不带花括号省略
- **照印疑误**：1 条（p696「In natural baseline cases, the government can commit to its policies, a policy of no capital taxation is likely to be optimal or nearly so.」逗号粘连，疑缺连接词或破折号，按原样保留）
- **自查**：`audit_md --pages 692-697 → PASS`（`$$` 40＝20 块、tag 20、图引 0、注 1–15 双向齐、`[link]/[format]` 全 0；p697 未命中 43 词全属 13.4 未录区）
- **页核**：`PAGE-CHECK: OK (6 页, 缺 0, 白 0)`；书眉页码 673–678 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 38,284 → 52,208 B／285 行（追加 `_ch13_03.md`）；YAML progress 改为「13-1、13-2、13-3 已录」
- **缩览**：`view\ch13-03-pages-s.jpg`（3×2，6 页，标签 p692/673 … p697/678）

#### 13-2 已录（2026-12-01）

- **范围**：13.2 Ricardian Equivalence 全节（2 个 `###`：The Ricardian Equivalence Result／Ricardian Equivalence in Practice）；p688 y=138.8–p692 y=163.0（印刷 669–672 上），5 页
- **结构**：`## 13.2　Ricardian Equivalence`＋2 个 `###`；正文 13 段（`###` 首段不缩进、式后接续段落不缩进）；跨页续段 3 处（p690→p691 末段、p691 末段→p692 首段）
- **边界**：起点 p688 y=138.8 的 13.2 标题墨迹；止点 p692 y=163.0 的 13.3 标题墨迹（`heads13.txt` 实测 15.9pt）→ 5 页；批表原估「p688–p691 / 669–672 / 4 页」，实测 p688 下半与 p692 上半均属本节，页数校正为 5
- **编号式**：3 条（(13.9)(13.10)(13.11)）；(13.10) 为两行 `aligned`（首行积分、次行 `&\leq K(0)+…` 承接不等式），一个 tag；0 表
- **注**：7（p688，把代表性家庭预算约束按户数 $H$ 归一）、8（p688，债务以实际计价的均衡存在性，Woodford 1995）、9（p689，Ricardo 提出后被否定，O'Driscoll 1977）、10（p690，最优个体不会把意外财富平均摊到余生，见 Problem 2.5）；注 11 的标记落在 13.3 首段（p692），归 13-3
- **文字层坑**：`Ramsey–Cass–Koopmans`（p688）两处 en dash 丢失；em dash 三处丢失（`asset—the bond—that has present value`、`liability—the future tax obligation—that also has`、`more prosaically—but also more importantly—lifetimes are long enough`）；弯引号 “net wealth”（p689，文字层为直引号）
- **公式口径**：`e^{R(t_2)-R(t_1)}D` 上标照印；三段积分均 `\int_{t=0}^{\infty}`；行内积分也带上下限（`$\int_{t=0}^{\infty}e^{-R(t)}T(t)dt$`）
- **照印疑误**：0 条
- **自查**：`audit_md --pages 688-692 → PASS`（`$$` 22＝11 块、tag 11、图引 0、注 1–10 双向齐、`[link]/[format]` 全 0；p692 未命中 36 词属 13.3 未录区）
- **页核**：`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`；书眉页码 669–672 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 26,368 → 38,284 B／196 行（追加 `_ch13_02.md`）；YAML progress 改为「13-1、13-2 已录」
- **缩览**：`view\ch13-02-pages-s.jpg`（3×2，5 页，标签 p688/669 … p692/673）

#### 13-1 已录（2026-12-01）

- **范围**：章题页 p679＋章引言 p679–p688 上＋13.1 The Government Budget Constraint 全节（4 个 `###`：The Basic Budget Constraint／Some Measurement Issues／Ponzi Games／Empirical Application: Is U.S. Fiscal Policy on a Sustainable Path?）；p679 y=68.5–p688 y=138.8（印刷 660–669 上），10 页
- **结构**：`# Chapter 13　BUDGET DEFICITS AND FISCAL POLICY`＋章引言 8 段（跨 p679/p680/p681/p688）＋`## 13.1　The Government Budget Constraint`＋4 个 `###`；13.1 正文 24 段（`###` 首段不缩进，式后接续段落不缩进）
- **边界**：起点 p679 y=68.5 章题墨迹；止点 p688 y=138.8 的 13.2 标题墨迹（`heads13.txt` 实测 15.9pt）→ 10 页；批表原估「p679–p687 / 660–668 / 9 页」，实测 p688 上半仍属 13.1 末段，页数校正为 10
- **编号式**：8 条（(13.1)–(13.8)）；(13.1)(13.4) 双积分、(13.2) `\lim` 下标、(13.3)(13.5)(13.7) 带点导数、(13.6) 两行 `aligned` 共用 1 个 tag、(13.8) 分式＋Δ 方括号；0 表
- **注**：1（p680，短期财政政策实证文献串，9 组）／2（p683，名义利率＝实际利率＋通胀，无不确定性假设）／3（p684，美国州级赤字规则证据，Poterba 1994）／4（p685，不确定性下庞氏游戏可以概率成功，Bohn 1995／Ball, Elmendorf, and Mankiw 1998／Blanchard and Weil 2001）／5（p686，Δ 的路径依赖：改变收支会改变 $Y$ 与 $R$）／6（p687，各国财政失衡同构）；注 7、8 排 p688 页脚但标记在 13.2 正文，归 13-2
- **文字层坑**：em dash 四处丢失（`deficits—that is` p680、`of D—so the government never pays off its debt—satisfies` p682、`debt outstanding—that is, the conventionally measured budget deficit—equals` p682、`estimates—demographics and technological progress in medicine—are` p687）；`\Delta`（Auerbach 度量）文字层只剩空白，600dpi 确认为大写 Delta；弯引号 “off-budget”（p683）、“current”（p686）文字层为直引号
- **公式口径**：`\int_{t=0}^{\infty}` 下限写在积分号下（照印）；(13.8) 的 `T^{\mathrm{PROJ}}`／`G^{\mathrm{PROJ}}`／`Y^{\mathrm{PROJ}}`／`R^{\mathrm{PROJ}}` 用 `\mathrm` 正体上标；`\dot{B}`／`\dot{D}` 用点导数
- **照印疑误**：(13.8) 积分号内无 `dt`（`…\right]Y^{\mathrm{PROJ}}(t)=D(0).`），600dpi 1:1 复核原书确无 `dt`，照印并登记 errata
- **自查**：`audit_md --pages 679-688 → PASS`（`$$` 16＝8 块、tag 8、图引 0、注 1–6 双向齐、`[link]/[format]` 全 0；p688 未命中 24 词属 13.2 未录区）
- **页核**：`PAGE-CHECK: OK (10 页, 缺 0, 白 0)`；书眉页码 660–669 全吻合 `PDF−19`
- **落盘**：新建 `markdown/13-chapter13.md` 26,368 B／143 行（YAML `pdf_pages: "679-733"`、`printed_pages: "660-714"`）
- **缩览**：`view\ch13-01-pages-s.jpg`（4×3，10 页，标签 p679/660 … p688/669）

#### 12-11 已录（2026-11-30）

- **范围**：Problems 全节（`## Problems` 无 `###` 子标题）；p671 y=68.3–p678 页末（印刷 652–659），8 页
- **结构**：25 题连续排版（12.1–12.25）；每题题干一段，小问各占一段（`　(a)`），小问内小项再缩进（`　　(i)`）；跨页处 5 处（12.3→p672、12.6→p673、12.11→p675、12.19→p677、12.23→p678）
- **边界**：起点 p671 y=68.3 的 Problems 标题墨迹（`search_for` 命中）；止点 p678 正文末段（12.25(c)，y≈284），其下留白；与批表「p671–p678 / 652–659 / 8 页」一致
- **编号式**：0；0 图 0 表（本章唯一无图的正文批）
- **题量**：25 题（12.1–12.25）；小问 64 个、小项 10 个（12.6 四项＋三项、12.14 三项）；12.5／12.6／12.9／12.10／12.11／12.16／12.17／12.19／12.20／12.22／12.23 共 11 题带黑体斜体题名
- **注**：41（p675，挂 12.13 末句）；正文照印 “paradox of toil”、`Barro–Gordon` 用 en dash
- **文字层坑**：`Δm` 三角在文字层丢失（p672「πt = mt」实为 `π_t=Δm_t`，600dpi 确认）；上下标全被压平（`π^e_t`、`i^1_t`／`i^2_t`、`σ^2_1`、`\hat\pi`、`\tilde y` 均需按 600dpi 条带复原）；`ε^{IS}` 为斜体上标
- **公式口径**：全部行内 `$…$`（本批 0 个 `$$` 块）；`\lim_{i\to\infty}E_t[\{b/(1+b)\}^i p_{t+i}]=0`、`\sum_{t=0}^{\infty}\beta^t(y_t-a\pi^2_t/2)`、`$\frac{1}{2}$`（12.16 两处）照印处理
- **自查**：`audit_md --pages 671-678 → PASS`（`$$` 170＝85 块（本批 0）、tag 85、图引 14 张 0 失败、注 1–41 双向齐、`[link]/[format]` 全 0；未命中词均为跨行断词碎片）
- **页核**：`PAGE-CHECK: OK (8 页, 缺 0, 白 0)`；书眉页码 652–659 全吻合 `PDF−19`
- **落盘**：`markdown/12-chapter12.md` 196,437 → 219,690 B／1,265 行（追加 `_ch12_11.md`）；YAML progress 改为「12-1…12-11 已录…全章 11 批录毕」
- **缩览**：`view\ch12-11-pages-s.jpg`（3×3，8 页，标签 p671/652 … p678/659）

#### 13-5 已录（2026-12-01）

- **范围**：13.5 Strategic Debt Accumulation 全节（5 个 `###`）；p700 y=114.8–p710 y=113.5（印刷 681–690 上），11 页
- **结构**：`## 13.5　Strategic Debt Accumulation`＋5 个 `###`（Economic Assumptions／Political Assumptions／Extreme Preferences／Discussion／Logarithmic Utility）；跨页续段 6 处（p700→p701、p702→p703（被 FIGURE 13.1 隔断）、p705→p706、p706→p707、p707→p708、p708→p709、p709→p710）
- **边界**：起点 p700 y=114.8 的 13.5 标题墨迹；止点 p710 y=113.5 的 13.6 标题墨迹 → 11 页；批表原估「p700–p709 / 681–690 / 10 页」，页数校正为 11
- **编号式**：13 条（(13.21)–(13.33)）
- **插图**：1 幅（FIGURE 13.1 p703，(a)(b) 两面板共用一条图注故整图一张不拆；PDF pt 窗口 `(114.0, 68.9, 339.0, 374.0)`，600dpi 直裁 1875×2543，零增强不加边）；0 表
- **注**：19（p700，Problem 13.10）、20（p705，内点解／$D$ 不超过 $W$）、21（p707，Problem 13.8 赤字限制）、22（p707，Green and Shapiro 1994）
- **文字层坑**：本节整页块全返回 IMG 形态（`get_images`＝0、`get_text("dict")` 无文本块），正文须走 `get_text("text")`；4 对 em dash 丢失（p702 `policymakers` 段、p704 `$M_2^*$ is a monotonic function of $\alpha$—…—this is equivalent`、p707 两处）；斜体 `*level*`／`*composition*`（p700）、`*single-peaked*`（p702）、`*median-voter theorem*`（p703）、`*level*`（p709）、`*war of attrition*`（p710）仅首见处
- **公式口径**：MED 上标 `\mathrm{MED}`；$V_i^2$／$M_{2i}^{*}$／$M_2^{*\mathrm{MED}}$ 星号在指数位；(13.23) 用 `aligned` 把期望式与下行 `0\le\alpha_i\le1, U'(\bullet)>0, U''(\bullet)<0` 共用一个 tag
- **照印疑误**：2 条（(13.32) 两处权重印 `\alpha_2^{\mathrm{MED}}`；(13.33) 第二行末项印 `(1-\alpha_2^{\mathrm{MED}})\ln(W-D)`）
- **自查**：`audit_md --pages 700-710 → PASS`（`$$` 66＝33 块、tag 33、图引 1 解析 0 失败、注标记/定义 1–22 双向齐、`[link]/[format]` 全 0；p710 未命中 37 词全属 13.6 未录区）
- **页核**：`PAGE-CHECK: OK  区间 700–710（11 页）  缺 —  白 0`；书眉 681–690 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 61,053 → 88,385 B／467 行（字节追加 `_ch13_05.md`）；YAML progress 改为「13-1…13-5 已录」
- **缩览**：`view\ch13-05-pages-s.jpg`（4×3，11 页，标签 p700/681 … p710/690）

#### 13-6 已录（2026-12-01）

- **范围**：13.6 Delayed Stabilization 全节（3 个 `###`）；p710 y=113.5–p715 y=257.4（印刷 691–696 上），6 页
- **结构**：`## 13.6　Delayed Stabilization`＋5 段引言＋3 个 `###`；跨页续段 2 处（p711 末段→p712 首段「…therefore／equals P(X)[(W−T)+X]」、p714 末段→p715 首段「…too high to／start with」）
- **边界**：起点 p710 y=113.5 的 13.6 标题墨迹；止点 p715 y=257.4 的 13.7 标题墨迹 → 6 页；批表原估「p710–p714 / 691–695 / 5 页」，页数校正为 6
- **编号式**：5 条（(13.34)–(13.38)）
- **插图**：1 幅（FIGURE 13.2 p713，(a)(b) 两面板共用一条图注故整图一张不拆；PDF pt 窗口 `(124.3, 67.7, 329.2, 375.5)`，600dpi 直裁 1709×2566，零增强不加边，`EDGE-CHECK: OK`）；0 表
- **注**：23（p711）、24（p714）、25（p715，长注：美国 1990 年代末的盈余与政策僵持）
- **文字层坑**：`cases` 大括号在文字层被拆成 `⎧ ⎪ ⎨ ⎩` 单字符块，须按印刷重排为 `cases`；4 处 em dash 丢失（p712 `a proposal of $X=0$—so the workers bear the entire burden of the reform—has`、p714 `$X=A$—the highest value…will accept—and`、p715 `a crisis—specifically, a situation…very harmful—can`）；斜体 `*war of attrition*`（p710）
- **公式口径**：分段式统一 `\begin{cases}…&\text{if }…\\ … \end{cases}`，与第 9–12 章既有写法一致；(13.36) 用 `\frac{…}{B-A}\qquad\text{if }A<X<B.`
- **照印疑误**：0 条（逐式复核 (13.34)–(13.38) 的导数与化简均自洽）
- **自查**：`audit_md --pages 710-715 → PASS`（`$$` 76＝38 块、tag 38、图引 2 张解析 0 失败、注标记/定义 1–25 双向齐、`[link]/[format]` 全 0；p715 未命中 24 词全属 13.7 未录区）
- **页核**：`PAGE-CHECK: OK  区间 710–715（6 页）  缺 —  白 0`；书眉 691–696 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 88,385 → 101,523 B／541 行（字节追加 `_ch13_06.md`）；YAML progress 改为「13-1…13-6 已录」
- **缩览**：`view\ch13-06-pages-s.jpg`（3×2，6 页，标签 p710/691 … p715/696）

#### 13-7 已录（2026-12-01）

- **范围**：13.7 Empirical Application: Politics and Deficits in Industrialized Countries 全节（4 个 `###`）；p715 y=257.4–p719 y=495.8（印刷 696–700 上），5 页
- **结构**：`## 13.7　Empirical Application: Politics and Deficits in Industrialized Countries`＋1 段引言＋4 个 `###`；跨页续段 3 处（p715→p716「were falling in／most countries until…」、p718→p719「weak government and high／deficits in the Fourth Republic…」）
- **边界**：起点 p715 y=257.4 的 13.7 标题墨迹；止点 p719 y=495.8 的 13.8 标题墨迹 → 5 页；批表原估「p715–p718 / 696–699 / 4 页」，页数校正为 5
- **编号式**：2 条（(13.39)(13.40)）
- **插图**：0 幅；0 表
- **注**：26（p717，交互项与平均效应 $b_1+b_3\bar D_{i,t-1}$）、27（p719，Pettersson-Lidbom 2001）
- **文字层坑**：`WEAK` 在印刷中为正体大写、文字层按斜体字样返回（md 统一 `\mathrm{WEAK}_{it}`）；`c′X` 的 prime 与 `e_{it}` 下标需按印刷重排；两处 en dash 丢失（p716 `1960–1986`、p718 `1958–1959`）；斜体 `*case study*`（p718 首见处）、`*result*`（p719）
- **公式口径**：回归式单行、`\tag` 落末；`b\,\mathrm{WEAK}_{it}` 保留乘号后细空格，与印刷 `b WEAK` 一致
- **照印疑误**：0 条
- **自查**：`audit_md --pages 715-719 → PASS`（`$$` 80＝40 块、tag 40、图引 2 张解析 0 失败、注标记/定义 1–27 双向齐、`[link]/[format]` 全 0；p719 未命中 7 词中 4 词属 13.8 未录区）
- **页核**：`PAGE-CHECK: OK  区间 715–719（5 页）  缺 —  白 0`；书眉 696–700 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 101,523 → 114,509 B／593 行（字节追加 `_ch13_07.md`）；YAML progress 改为「13-1…13-7 已录」
- **缩览**：`view\ch13-07-pages-s.jpg`（3×2，5 页，标签 p715/696 … p719/700）

#### 13-8 已录（2026-12-01）

- **范围**：13.8 The Costs of Deficits 全节（2 个 `###`）；p719 y=495.8–p723 y=377.1（印刷 700–704 上），5 页
- **结构**：`## 13.8　The Costs of Deficits`＋3 段引言＋`### The Effects of Sustainable Deficits`（4 段）＋`### The Effects of Unsustainable Deficits`（6 段）；跨页续段 4 处（p719→p720 引言段、p721→p722、p722→p723、p723 内两段接 13.9 前的收尾）
- **边界**：起点 p719 y=495.8 的 13.8 标题墨迹；止点 p723 y=377.1 的 13.9 标题墨迹 → 5 页；批表原估「p719–p722 / 700–703 / 4 页」，页数校正为 5
- **编号式**：0 条；行内数学仅 `$D$`（13.9 首段，属下批）
- **插图**：0 幅；0 表（FIGURE 13.3 在 p724，属 13.9）
- **注**：28（p720）、29（p723）
- **文字层坑**：两处 em dash 丢失（p720 `World War II—which corresponded … tax-smoothing—had large welfare costs`）；两处 en dash 丢失（p722 `1994–1995`、`1997–1998`）；两处弯引号（p720 `“hard landing.”`、p721 Stein 定律引语）；续行断字 20 余处按印刷重拼
- **照印项**：p720 `a policy of inefficiently *low* deficits` 的 `low` 印刷为单字斜体，照印保留
- **照印疑误**：0 条
- **自查**：`audit_md --pages 719-723 → PASS`（`$$` 80＝40 块、tag 40、图引 2 张 0 失败、注 1–29 双向齐；p723 未命中 13 词中 7 词属 13.9 未录区、余为断字残片）
- **页核**：`PAGE-CHECK: OK  区间 719–723（5 页）  缺 —  白 0`；书眉 700–704 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` 114,509 → 126,401 B／635 行（字节追加 `_ch13_08.md`）；YAML progress 改为「13-1…13-8 已录」
- **缩览**：`view\ch13-08-pages-s.jpg`（3×2，5 页，标签 p719/700 … p723/704）

#### 13-9 已录（2026-12-01）

- **范围**：13.9 A Model of Sovereign Debt Crises 全节（4 个 `###`）；p723 y=377.1–p729 y=422.2（印刷 704–709 上），7 页
- **结构**：`## 13.9　A Model of Sovereign Debt Crises`＋1 段引言＋注 30＋`### Assumptions`（1 段）＋FIGURE 13.3＋2 段＋`### Analyzing the Model`（3 段＋3 式）＋FIGURE 13.4＋1 段＋注 31＋FIGURE 13.5＋`### Implications`（6 段＋注 32＋FIGURE 13.6）＋`### Multiple Periods`（5 段）
- **边界**：起点 p723 y=377.1 的 13.9 标题墨迹；止点 p729 y=422.2 的 Problems 标题墨迹 → 7 页；批表原估「p723–p728 / 704–709 / 6 页」，页数校正为 7
- **编号式**：3 条（(13.41)–(13.43)）；行内数学密集（`\bar R`、`\pi_B`、`\bar R_0…\bar R_2`、`$A'$`）
- **插图**：4 幅（13.3–13.6），每张均 600dpi、零增强、按墨迹窗 +2.6pt 直裁，`EDGE-CHECK: OK (6 张，切字 0；灰带 0)`
- **注**：30（p723）、31（p725）、32（p726）
- **文字层坑**：**上划线/下划线全部丢失**——`\bar R`（无风险利率因子）与 `\underline{T}` 在文字层均作裸字母，须按印刷逐处补（本批共补 `\bar R` 十余处、`\bar R_0/\bar R_1/\bar R_2` 各若干、`\underline{T}` 与 `\bar T` 各一处）；两处 em dash 丢失（p727 `sufficiently large—if it rises to \bar R_2, for example—the two curves`）；斜体 `*interest factor*`（p724 首见处）；`$S$`（p725 数学斜体）
- **图落位**：随印刷浮图位置就近落在整段之后，不拆段（13.3 在 Assumptions 首段后／13.4 在 (13.43)+图释段后／13.5 在 `### Implications` 标题前／13.6 在「plausible dynamics」段后）
- **照印疑误**：0 条（(13.41)–(13.43) 与正文 `R` 等于 `\bar R`、`R` 趋于无穷三处口径一致；图 13.4 的 `T/D` 两刻度与正文「0 for R<T̲/D、1 for R>T̄/D」一致）
- **自查**：`audit_md --pages 723-729 → PASS`（`$$` 86＝43 块、tag 43、图引 6 张 0 失败、注 1–32 双向齐；p729 未命中 3 词属 Problems 未录区）
- **页核**：`PAGE-CHECK: OK  区间 723–729（7 页）  缺 —  白 0`；书眉 704–709 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` → 142,384 B／715 行（字节追加 `_ch13_09.md`；补写 Note 30）；YAML progress 改为「13-1…13-9 已录」
- **图片**：`images/chapter13/fig13-3-holding-debt.png`（1881×1018）、`fig13-4-default-probability.png`（1881×1014）、`fig13-5-interest-factor-default.png`（1819×1019）、`fig13-6-safe-factor-increase.png`（2251×1025）
- **缩览**：`view\ch13-09-pages-s.jpg`（4×2，7 页，标签 p723/704 … p729/710）

#### 13-10 已录（2026-12-01）

- **范围**：Problems 全节（题 13.1–13.16）；p729 y=422.2–p733 页末（印刷 710–714），5 页
- **结构**：`## Problems`＋16 题，题干一律 `**13.N.** ` 或 `**13.N. 标题.** ` 起段；小问 `　(a) `、嵌套 `　　(i) `（与第 8／10 章体例一致）
- **边界**：起点 p729 y=422.2（`Problems` 标题墨迹）；止点 p733 页末（13.16(b) 末行）；p734 为 `REFERENCES` 标题页，归批 14-1 → 5 页，与批表估一致
- **编号式**：0；**插图**：0；**表**：0；**注**：0（本章注 1–32 已在 13-9 收口）
- **小问**：17 个（明细见 `appendix-batches.md` 的 `#### 13-10` 块）
- **文字层坑**：**变量过点（上点）全部丢失**——`\dot D(t)`、`\dot d(t)` 在文字层一律作裸 `D`／`d`，13.1 题干「budget deficit equals the rate of change of the amount of debt outstanding」与 (a)(i)(ii)、(b)(i)(ii) 全靠像素判点；`\sum_{i=1}^{M}G_i` 被拆成「M | i=1」（13.14／13.15 共三处）；`α_1^{MED}`／`α_2^{MED}` 上标离散（13.8）；Tabellini–Alesina／Alesina–Drazen／Persson–Svensson 连字符作 `--`
- **照印疑误**：0 条（13.1 的 `δ(t)≡Ḋ(t)` 与 (b) 的 `δ(t)=aY(t)+r(t)D(t)` 口径自洽；13.12 引用 (13.37)(13.38) 与 13.6 一致）
- **自查**：`audit_md --pages 729-733 → PASS`（`$$` 86＝43 块、tag 43、图引 6 张 0 失败、注 1–32 双向齐；词覆盖未命中 9 词均属断字残片 `equiva-／ex-ogenous／im-plicitly／indi-vidual／uni-formly／rep-resentatives／dis-tricts／addi-tional`）
- **页核**：`PAGE-CHECK: OK (5 页, 缺 0, 白 0)`；全章 `PAGE-CHECK: OK (55 页, 缺 0, 白 0)`；书眉 710–714 全吻合 `PDF−19`
- **落盘**：`markdown/13-chapter13.md` → 155,291 B／827 行（字节追加 `_ch13_10.md`）；YAML progress 改为「13-1…13-10 已录，第 13 章完成」
- **缩览**：`view\ch13-10-pages-s.jpg`（3×2，5 页，标签 p729/710 … p733/714）

