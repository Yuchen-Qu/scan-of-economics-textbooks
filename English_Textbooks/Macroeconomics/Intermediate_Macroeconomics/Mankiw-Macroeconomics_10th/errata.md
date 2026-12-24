# errata.md — 曼昆《Macroeconomics》第 10 版 照印疑误台账

处置一律「照印保留（未改）」。一条一节：小节与页并进 `####` 标题，下设 `位置 / 原书原文 / 疑误说明 / 处置` 四条要点。

## 照印疑误

#### Preface · International Editions（p26）

- 位置：International Editions 段，列举 17 种译本的语言名。
- 原书原文：`Chinese (Simplified and Complex)`
- 疑误说明：与 `Simplified` 对举的应是 `Traditional`，`Complex` 疑为排印之误。
- 处置：照印保留（未改）。

#### Chapter 2 · consumer price index (CPIS)（p79）

- 位置：§2-2 第 1 段，粗体术语行 `The most commonly used measure of the level of prices is the consumer price index (CPIS).`（渲染页 1:1 放大核对，括号内确实印作 `CPIS`）
- 原书原文：`consumer price index (CPIS)`
- 疑误说明：全书写法是 `CPI`（`consumer price index (CPI)`），此处多一个 `S`；同段下一句即写 `computing the CPI`，可证 `CPIS` 为排印之误。
- 处置：照印保留（未改）。

#### Chapter 12 · 两处英文笔误照印

- 位置一：p404 §12-3 导语第二段，`These statistics are the battlefield on which debates about the Depression takes place.`（主语 debates 复数，谓语应为 take）。
- 位置二：p411 Case Study 末段，`industrial production declined for only a year and half, fell only 17 percent`（应为 a year and a half）。
- 疑误说明：底本英文原文如此，非转录笔误（两处均 1:1 放大核对）。
- 处置：照印保留（未改）。

## 体例异常（照印不补不删）

#### Chapter 2 · 脚注 1–6 只有标记、页上无注文（p72、p77、p78、p81、p83、p88）

- 位置：p72 `(3 percent).1`、p77 `about 8 percent.2`、p78 `for the explanation.3`、p81 `how quickly prices are rising.4`、p83 `not by as much as it once did.5`、p88 `a healthy dose of caution.6`
- 原书原文：六处上标脚注号后无注文，页面到此结束（p81、p83、p88 页底已按横条逐页目视确认为空白，无注文区）。
- 疑误说明：底本为电子版，脚注号是超链接，注文只存在于出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml#CH02-FN1…FN6`），纸上不印。
- 处置：正文保留 `[1]`–`[6]` 标记，不写注文、不猜补（2026-12-23 用户就 1–3 拍板；4–6 同源同现象，一并照此办理，如需改口径随时可调）；`audit_md.py` 的 `[note] DIFF 仅标记` 属本章已批准例外。

#### Chapter 3 · 脚注 1–7 只有标记、页上无注文（p98、p103、p104、p105、p106、p109）

- 位置：p98 `from the households that own them.1`、p103 `called Euler’s theorem,2`、p104 `the landed classes suffered reduced incomes.3 ■`、p105 `increased by that proportion as well.4`、p105 `The marginal product of labor is5`、p106 `can also be written as6`、p109 `*The Race Between Education and Technology*.7 then` → 实际为 `... Technology.*7 Their bottom line is that ...`
- 原书原文：七处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；p98/p103/p104/p105/p106 页底为正文末行，p109 页底空白，均无注文区。
- 疑误说明：与第 2 章 1–6 同源同现象（脚注号为超链接）。
- 处置：正文保留 `[1]`–`[7]` 标记，不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1..7]` 属已批准例外。

#### Chapter 4 · 脚注 1–6 只有标记、页上无注文（p129、p130、p131、p137、p139、p145）

- 位置：p129 `the medium of exchange.1`（POW 营地案例末段）、p130 `the U.S. dollar.2`（雅浦岛案例末段）、p131 `eventually run its course.3`（比特币 FYI 末段）、p137 `generates $5,000 of money.4`（货币乘数段末）、p139 `higher capital requirements.5`（雷曼段末）、p145 TABLE 4-2 表题末 `… 1929 and 1933⁶`
- 原书原文：六处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底为正文末行、框体末行、表题行，均无注文区；p147 亦无注文区（该页仅一行承接文字）。
- 疑误说明：与第 2 章 1–6、第 3 章 1–7 同源同现象（脚注号是超链接）。
- 处置：正文保留 `[1]`–`[6]` 标记，不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5, 6]` 属已批准例外。

#### Chapter 4 · TABLE 4-1 只有 C 行带美元号（p133）

- 位置：TABLE 4-1「Amount in July 2017 (billions of dollars)」列。
- 原书原文：`$ 1,486` / `  3,528` / ` 13,602`（M1、M2 两行无 `$`，且原文用不换行空格起排）
- 疑误说明：同列金额单位一致却只在首行印美元号，疑为排版省略。
- 处置：照印保留（首行 `\$ 1,486`，后两行 `3,528`、`13,602` 不加 `$`）。

#### Chapter 4 · p134、p136 公式被压成回退串（底本排版丢失）

- 位置：p134「we can write」之后的货币供给恒等式；p136 末「the amount of money that the original $1,000 creates is」之后的货币乘数推导。
- 原书原文：p134 页上同时印出回退串 `Money Supply=Currency+Demand DepositsM=C+D` 与正确的两行排版式；p136 只印出回退串 `Original Deposit=$1,000Firstbank Lending=(1−rr)×$1,000Secondbank Lending=(1−rr)2×$1,000Thirdbank` + `[ 1+(1−rr)+(1−rr)2+(1−rr)3+. . . ]×$1,000=(1/rr)×$1,000.`，正确的完整式子（含 `Total Money Supply` 标签与上标）被排到 p137 顶部、以小图形式呈现。
- 疑误说明：电子版把多行公式错误地压平成一行串，上标变普通数字、`Total Money Supply` 标签串行丢失，属印制/转换缺陷，不是作者的写法。
- 处置：正文一律按 p137 小图上的正确排版式转录（含 `Total Money Supply` 标签、`(1-rr)^2`、`(1-rr)^3` 上标），回退串不照录；式子按语义接在 p136 引出句之后。

#### Chapter 4 · p140–p142 公式在页上叠印「回退串 + 排版式」（底本转换缺陷）

- 位置：p140 末两式（`M = C + D`、`B = C + R`）、p141 四式（`M/B=(C+D)/(C+R)`、`M/B=(C/D+1)/(C/D+R/D)`、`M=(cr+1)/(cr+rr)×B`、`M=m×B`、`m=(0.8+1)/(0.8+0.1)=2.0`）、p142 首式（`M=2.0×$800 billion=$1,600 billion`）。
- 原书原文：每式在一行里同时排出左侧压平的回退串（如 `MB=C+DC+R.`、`M=cr+1cr+rr×B.`）与右侧正确排版的分数式小图，二者并列叠印；`cr`、`rr` 的下标化与分数线只在右侧小图里正确。
- 疑误说明：与 p134/p136 同源（电子版把排版数学与文字层回退串一起印出），属转换缺陷，不是作者写法。
- 处置：正文一律取右侧正确排版式写成 LaTeX（分数用 `\frac`、多行用 `aligned`），回退串不照录；词级对齐的剩余差异即来于此。

#### Chapter 5 · 脚注 1–4 只有标记、页上无注文（p156、p159、p161、p164）

- 位置：p156 `changes in the quantity of money over the past century.1`（通胀与货币增长案例）、p159 `less than 3 percent of government revenue.2`（铸币税段末）、p161 `the rate of inflation.3`（实际利率段末）、p164 `inflation "caught merchants napping."4`（Fisher 段末）
- 原书原文：四处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；四页页底为正文末行/图注区，均无注文区。
- 疑误说明：与第 2 章 1–6、第 3 章 1–7、第 4 章 1–6 同源同现象（脚注号是超链接）。
- 处置：正文保留 `[1]`–`[4]` 标记，不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4]` 属已批准例外。

#### Chapter 5 · p151–p156 公式叠印「回退串 + 排版式」、且并排重复（底本转换缺陷）

- 位置：p151 数量方程式、p152 `PT` 与 `V` 两式、p153 数量方程式（收入版）与货币需求函数、p154 三式、p155 `MV̄=PY`、p156 增长率式。
- 原书原文：每式在一行里同时印出左侧压平的回退串（如 `Money×Velocity=Price×TransactionsM×V=P×T.`、`MB=C/D+1C/D+R/D.` 式样）与右侧正确排版式，两套并列；`M/P` 的 `d` 上标只在右侧正确版里。
- 疑误说明：与 p134/p136、p140–p142 同源（电子版把排版数学与文字层回退串一起印出），属转换缺陷。
- 处置：正文一律取右侧正确排版式写成 LaTeX（分数、上标、两级文字标签式均按原排版复刻），回退串不照录。

#### Chapter 5 · 脚注 5–10 只有标记、页上无注文（p168、p169、p172、p173、p176）

- 位置：p168 `most countries have experienced in recent years.5`、p169 `causes one's shoes to wear out more quickly.6`、p172 `the price level rose 35 percent.7`、p173 `reductions in real wages are impossible with zero inflation.8`、p176 `the end of hyperinflation is often a fiscal phenomenon as well.9` 与 `money supply and prices abruptly stabilized.10`
- 原书原文：六处上标脚注号后无注文，注文只在出版社网页，页上不印；各页页底无注文区。
- 疑误说明：与第 2 章 1–6、第 3 章 1–7、第 4 章 1–6、本章 1–4 同源同现象（脚注号是超链接）。
- 处置：正文保留 `[5]`–`[10]` 标记，不写注文、不猜补；第 5 章累计 `[1]`–`[10]` 均只有标记，`audit_md.py` 的 `[note] DIFF 仅标记=[1..10]` 属已批准例外。

#### Chapter 6 · 脚注 1–4 只有标记、页上无注文（p198、p199、p212、p214）

- 位置：p198 `the trade balance) to change over time.1`（美国贸易赤字案例末）、p199 `would help the poor of the world escape poverty.2`（资本为何不流向穷国案例末）、p212 `you can buy with a U.S. dollar has been falling over time.3`（通胀与名义汇率案例末）、p214 `fluctuations in the real exchange rate will typically be small or temporary.4`（购买力平价讨论末）
- 原书原文：两处上标脚注号后无注文，注文只在出版社网页，页上不印。
- 疑误说明：与第 2 章 1–6、第 3 章 1–7、第 4 章 1–6、第 5 章 1–10 同源同现象（脚注号是超链接）。
- 处置：正文保留 `[1]`–`[4]` 标记，不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2]`（第 6 章尚只扫到 6-2，`[3]`、`[4]` 已在正文出现）属已批准例外。

#### Chapter 6 · p183–p211 公式叠印「回退串 + 排版式」（底本转换缺陷）

- 位置：p183 `Y=C+I+G+X−IM`、`NX=X−IM`、`Y=C+I+G+NX`；p184 `NX=Y−(C+I+G)` 与 `Net Exports=Output−Domestic Spending`、`Y−C−G=I+NX`、`S=I+NX`、`S−I=NX`；p185 `Net Capital Outflow=Trade Balance` 与 `S−I=NX`；p189 `r=r*`；p191 三式与两处两行推导；p199 `F(K,L)=AK^α L^{1−α}`、`MPK=αA(K/L)^{α−1}`；p202 行内式 `100×30,000` 与 `P*` 各双印一遍（`100×30,000,100 × 30,000`、`P*P*`）；p210 实际汇率式与 p211 百分比式整块重复印出（先回退串、再正确排版）。
- 原书原文：每式在行内先印压平的回退串、再印正确排版式，两套并列（`Y=C+IX+…` 式样），字号与位置略有错位。
- 疑误说明：与第 4 章 p134/p136/p140–142、第 5 章 p151–156 同源，属电子版转换缺陷。
- 处置：正文一律取右侧正确排版式写 LaTeX，回退串不照录。

#### Chapter 6 · p200 为原书整页空白

- 位置：PDF p200（§6-2 末 FYI 收尾 ■ 之后、§6-3 起首 p201 之前）。
- 原书原文：整页无墨迹，属原书排版空页（让下一节从右页起）。
- 处置：不重渲、不补内容；`page_check` 报 `白 1 页` 属已判定项，已录 agent.md §7 缺页台账。

#### Chapter 6 · 附录标题为版式横幅，不是内嵌图

- 位置：p219 页顶 `APPENDIX / The Large Open Economy`。
- 原书原文：蓝底矩形 + 矢量文字（Black/Regular Arial 25.5 pt）+ 一条彩带插图（内嵌图 `19272`，731×35）拼成，非单一图片。
- 疑误说明：非缺陷，仅提示——若按内嵌图取图只能拿到 35 px 高的彩带条，会丢标题。
- 处置：按页 300 dpi 1:1 裁横幅整框（(69.2,69.5)–(661.8,184.2) pt）落盘 `fig6-appendix-opener.png`，md 下另起 `## Appendix: The Large Open Economy` 标题。

#### Chapter 7 · 脚注 1–8 只有标记、页上无注文（p232、p237、p239、p240、p243）

- 位置：p232 `natural rate of unemployment.1`、p237 `fewer alternative explanations.2` 与 `affect the rate of job finding.3`、p239 `reduces teenage employment by 1 to 3 percent.4`、p240 `without a discernible effect on employment.5` 与 `as a result of the minimum wage hike.6`、p243 `greater unemployment.7` 与 `raised their personal efficiency.8`
- 原书原文：上标脚注号后无注文，注文只在出版社网页，页上不印。
- 疑误说明：与第 2 章 1–6、第 3 章 1–7、第 4 章 1–6、第 5 章 1–10、第 6 章 1–4 同源同现象（脚注号是超链接）。
- 处置：正文保留 `[1]`–`[8]` 标记，不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1..8]` 属已批准例外。

#### Chapter 7 · p232–p234 公式叠印「回退串 + 排版式」（底本转换缺陷）

- 位置：p232 `L=E+U`；p233 `fU=sE`、`fU=s(L−U)`、`f(U/L)=s(1−U/L)`、`U/L=s/(s+f)`、`U/L=1/(1+f/s)`；p234 数值例 `U/L=0.01/(0.01+0.20)=0.0476`。文字层里分数被压平成 `f UL=s(1−UL)`、`UL=ss+f` 一类串。
- 原书原文：每式先说印压平的回退串、再印正确排版式，两套并列。
- 疑误说明：与第 4–6 章同源，属电子版转换缺陷。
- 处置：正文一律取右侧正确排版式写 LaTeX，回退串不照录。

#### Chapter 7 · 两处英文笔误照印

- 位置一：p232 `To see what determine the unemployment rate, we assume…`（主谓不一致，应为 determines）。
- 位置二：p234 `so that the average spell of unemployment last 5 months`（应为 lasts）。
- 疑误说明：底本英文原文如此，非转录笔误。
- 处置：照印保留（未改）。

#### Chapter 7 · 表 7-4 的 `Data from` 把 Fujita 印成 Fugita（p250）

- 位置：p250 表 7-4 下 `Data from: Shigeru Fugita, "On the Causes of Declines in the Labor Force Participation Rate,"…`；同页正文与 p249 正文均作 `Shigeru Fujita`。
- 原书原文：同一作者在同一页两处拼法不同，表注作 `Fugita`。
- 疑误说明：底本英文原文如此，非转录笔误。
- 处置：照印（表注保留 `Fugita`，正文保留 `Fujita`），未统一。

#### Chapter 7 · p244 把同句再单独排一行斜体（pull quote，非重复漏删）

- 位置：p244 页底，正文 `The data show that most spells of unemployment are short but that most weeks of unemployment are attributable to the long-term unemployed.` 之后，原书又单独排一行整句斜体，文字与正文末句一字不差。
- 原书原文：属版式上的强调引文（pull quote），非印刷重复。
- 处置：两处都照排——正文句留在段内，斜体句另起一段用 `*…*`。

#### Chapter 7 · 表 7-3／7-4 百分号的印法不统一（照印）

- 位置：p248 TABLE 7-3 首行 `1.7%` 带百分号，U-2…U-6 各行只印数字（`2.1`、`4.3`、`4.7`、`5.3`、`8.6`）；p249–p250 TABLE 7-4 首行 `33.9%`…带百分号，`2017: Q1` 与 `Change` 两行只印数字。
- 原书原文：同一表内百分号只印在首行，其余行省略。
- 处置：照印，不补百分号。

#### Chapter 8 · 脚注 1–7 只有标记、页上无注文（p258、p271、p273、p276、p281、p287、p288）

- 位置：p258 `…technological progress.1`；p271 `…is denoted kgold*.2`；p273 `…for an economy.3`；p276 `…the marginal product is4`；p281 `…among a larger population of workers.5`；p287 `…doom mankind to poverty.6`；p288 `…prerequisite for technological advance.7`
- 原书原文：上标脚注号后无注文，注文只在出版社网页，页上不印。
- 疑误说明：与第 2–7 章同源同现象（脚注号是超链接）。
- 处置：正文保留 `[1]`–`[7]` 标记，不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1,2,3,4,5,6,7]` 属已批准例外。

#### Chapter 9 · 脚注 1–20 只有标记、页上无注文；p296 为跨页收尾的近空白页

- 位置：p294 `…created by technological progress.1`；p298 `…human capital.2`；p299 `…efficiently.3`；p300 `…historical traditions.4`；p302 `…this concern.5`；p304 `…physical capital.6`、`…Solow model suggests.7`；p307 `…nation's capital.8`、`…economic growth.9`；p308 `…long reach of history.10`；p310 `…good for economic growth.11`；p311 `…taste of this modern research.12`；p315 `…subsidies to research.13`；p316 `…retailing has been lower.14`、`…innovation and creative destruction.15`；p319 `…approximately MPK×ΔK.16`；p320 `…amount of output (ΔY/Y=0.07).17`；p322 `…who first showed how to compute it.18`；p324 `…a feature of the contemporary economy.19`；p326 `…Figure 9-2 persist.20`（上标号后均无注文）。
- 原书原文：注文只在出版社网页，页上不印；p296 整页仅一行 `would at the Golden Rule steady state.`，其余留白。
- 疑误说明：脚注与第 2–8 章同源同现象（上标号是超链接）；p296 属 p295 末句跨页收尾的正常排版（`page_check` 墨量 302 会报 BLANK，已 1:1 目视排除渲染失败）。
- 处置：正文保留 `[1]`–`[20]` 标记、不写注文；p296 该行照印接在 §9-1 末段句末。`audit_md.py` 的 `[note] DIFF 仅标记=[1..20]` 属已批准例外。

#### Chapter 9 · 附录 p319 例题式中 `ΔK` 应为 `ΔL`（原书笔误）

- 位置：p319 劳动增量例题的展示式 `ΔY=MPL×ΔK=2 units of output/unit of labor×10 units of labor=20 units of output.`，第一行写的是 `MPL×ΔK`，同一式第三行与上文（`MPL×ΔL`）都表明此处应为 `ΔL`。
- 疑误说明：同页上一例题（资本增量）确为 `MPK×ΔK`，此处应为排印时误抄 `Δ` 的下标。
- 处置：照印原书 `MPL×\Delta K`，不改字；本条登记备查。

#### Chapter 9 · p319／p321 的 `outputunit`、`AAGrowth` 合字属 PDF 文字层叠印

- 位置：p319 例题三行式中「units of output」与「unit of capital」两段排版叠印，`get_text` 输出连成 `outputunit`；p321 增长核算双行式中 `ΔA/A` 与下行说明 `Growth in Output` 叠印，输出连成 `AAGrowth`。
- 疑误说明：`audit_md.py` 的 `[cover]` 按行内词比对，会把这两个连字算作「PDF 有、md 无」的未命中；渲染页与成稿均无缺字。
- 处置：不改成稿；本条登记为本书已批准的 `[cover]` 例外（第 9 章两处；第 11 章另有两条，见对应条）。

#### Chapter 10 · 脚注 1–5 只有上标标记、页上无注文

- 位置：p330 末段 `…even more substantial.[1]`、p332 末句 `…year-to-year changes in real GDP.[2]`、p339 Blinder 引语末 `…activist monetary policy to cure recessions.[3]`、p351 末段 `…lessons from mainstream macroeconomic theory.[4]`、p356 末段 `…fluctuations in oil prices now have a smaller impact on the economy.[5]`。
- 疑误说明：与第 2–9 章同源同现象（上标号是指向出版社 `footnotes.xhtml` 的超链接），注文不印在页上；三页页底均已 1:1 目视确认为空白。
- 处置：正文保留 `[1]`–`[7]` 标记、不写注文；`audit_md.py` 的 `[note] DIFF 仅标记=[1..7]` 属本书已批准例外。

#### Chapter 11 · 脚注 1–7 只有上标标记、页上无注文

- 位置：p360 末段 `…the level of national income in the short run.[1]`、p367 `…a result from algebra allows us to write the multiplier as[2]`、p367 `…raises equilibrium income by \$2.50.[3]`、p368 `…raises equilibrium income by \$1.50.[4]`、p371 末段 `…looked at the impact of defense spending on state economies.[5]`、p372 末段 `…national level remains open to debate.[6]`、p379 `…quantity of real money balances demanded.[7]`。
- 疑误说明：与第 2–10 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接），注文不印在页上；各页页底已 1:1 目视确认为空白。
- 处置：正文保留 `[1]`–`[7]` 标记、不写注文；`audit_md.py` 的 `[note] DIFF 仅标记=[1..7]` 属本书已批准例外。

#### Chapter 11 · p363 `ExpenditureY`、p367 `GFirst`／`GSecond` 合字属 PDF 文字层连排

- 位置：p363 均衡条件的两个展示式「Actual Expenditure=Planned Expenditure」与「Y=PE.」在文字层连成 `…Planned ExpenditureY=PE.`；p367 乘数逐轮表的标签行「…=ΔG」与「First Change in Consumption」连成 `ΔGFirst`，第二条同型连成 `GSecond`。
- 疑误说明：`audit_md.py` 的 `[cover]` 按词比对，会把这类跨行、跨式连排算作「PDF 有、md 无」的未命中；渲染页与成稿（对齐式逐行拆开）均无缺字。
- 处置：不改成稿；本条登记为本书已批准的 `[cover]` 例外（第 11 章两处；连同第 9 章两处，全书共四处）。

#### Chapter 12 · 脚注 1–5 只有上标标记、页上无注文

- 位置：p404 §12-3 导语末 `…analyze economic fluctuations.[1]`、p405 银行倒闭段末 `…further contraction in investment spending.[2]`、p405 财政政策段 `…lower- and middle-income consumers.[3]`、p406 money hypothesis 首段 `…fall by such a large amount.[4]`、p413 通胀目标段末 `…fall into a liquidity trap.[5]`。
- 疑误说明：与第 2–11 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接），注文不印在页上；各页页底已目视确认为空白、无注文区。
- 处置：正文保留 `[1]`–`[5]` 标记、不写注文；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5]` 属本书已批准例外。

#### Chapter 13 · 脚注 1–5 只有上标标记、页上无注文

- 位置：p416 章首导语第二段末 `…including this model.[1]`、p417 模型段末 `…tractable and illuminating model.[2]`、p431 国际金本位案例末段 `…large and persistent movements in exchange rates.[3]`、p434 罗斯福案例末段 `…most significant policy action that President Roosevelt took to end the Great Depression.[4]`、p445 dollarization 段末 `…growth in the money supply.[5]`。
- 疑误说明：与第 2–12 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接），注文不印在页上；各页页底已目视确认为空白、无注文区。
- 处置：正文保留 `[1]`–`[5]` 标记、不写注文；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5]` 属本书已批准例外。

#### Chapter 14 · 脚注 1–13 只有上标标记、页上无注文

- 位置：p463 黏性价格模型参数段末 `…aggregate output.[1]`；p465 黏性模型结论段末 `…expected price level.[2]`；p466 不完全信息模型末段 `…somewhat different.[3]`；p467 Lucas 结论段末 `…imperfect-information model.[4]`；p467 国际数据段末 `…prices to be sticky.[5]`；p471 菲利普斯曲线推导段句中 `…which is inflation π.[6]`；p472 现代菲利普斯曲线史 FYI 首段句中 `…United Kingdom.[7]`；p476 美国通胀失业史案例末段 `…always easy to predict.[8]`；p478 牺牲率定义段末 `…one year's GDP must be sacrificed.[10]`；p479 自然率估计精度段末 `…what that natural rate is.[9]`；p480 Sargent 引文块末 `…government's commitment was.[11]`；p482 65 国研究段末 `…policies and institutions can affect its magnitude.[12]`；p483 滞后作用段末 `…greatly increases the cost of recessions.[13]`。
- 原书原文：十三处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底已目视确认为正文末行、图注区或空白，无注文区。注号按原书照录（[9] 位于 [10] 之前一页，编号不按页序）。
- 疑误说明：与第 2–13 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[1]`–`[13]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]` 属本书已批准例外。

#### Chapter 15 · 脚注 1–3 只有上标标记、页上无注文

- 位置：p497 Case Study「The Taylor Rule」引入段末 `…the following rule for the federal funds rate:[1]`；p525 Case Study「What Caused the Great Inflation?」第二段末 `…pre-Volcker era from 1960 to 1978.[2]`；p527 §15-5 Conclusion 第二段末 `…more advanced course.[3]`。
- 原书原文：三处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；p497、p525、p527 页底已 1:1 目视确认为空白、无注文区。
- 疑误说明：与第 2–14 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[1]`–`[3]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3]` 属本书已批准例外。

#### Chapter 15 · p505 DAD 括号句符号疑误（照印）

- 位置：§15-2 Solving the Model，DAD 曲线第三段，括号句 `(There are two negative signs in front of π_t, π_t^*, so the effect is positive.)`。
- 原书原文：8–12 倍放大目视，括号内先印无星号的 $\pi_t$、再印带星号的 $\pi_t^*$，两个符号逗号分隔。
- 疑误说明：语义上"两个负号相消为正"对应 DAD 式 $-\frac{\alpha\theta_\pi}{1+\alpha\theta_Y}(\pi_t-\pi_t^*)$ 中 $\pi_t^*$ 的系数（括号内减号 × 括号外负号），疑只应指 $\pi_t^*$；底本先列无星 $\pi_t$ 疑为排印重复或星号脱漏。
- 处置：照印底本两符号 `$\pi_t$, $\pi_t^*$`，未擅删、未补星号；本条登记备查。

#### Chapter 15 · p515/p516 下标合字属 PDF 文字层连排

- 位置：p515 §15-3 A Shift in Monetary Policy 段内与 Fig15-10 图注的 `$DAS_{final}$`；p516 承接段内的 `$Y_{final}$`、`$\pi_{final}$`。
- 疑误说明：PDF 文字层把下标与主体连成无下标的 `DASfinal`、`Yfinal` 一类串；`audit_md.py` 的 `[cover]` 按词比对，会把这两处连字算作「PDF 有、md 无」的未命中；渲染页与成稿（下标用 LaTeX 复刻）均无缺字。
- 处置：不改成稿；本条登记为本书已批准的 `[cover]` 例外。

#### Chapter 16 · 脚注 1–10 只有上标标记、页上无注文

- 位置：p533 Case Study「Mistakes in Forecasting」Irving Fisher 段末 `…rest of the decade.[1]`；p535 Lucas critique 段末 `…called the Lucas critique.[2]`；p536 Romer 段末 `…before.[3]`；p538 Case Study「Policy Uncertainty」末段 `…economic effects.[4]`；p540 political business cycle 段末 `…political scientists.[5]`；p544 Case Study「Inflation Targeting」段末 `…more accountable.[6]`；p546 Case Study「Central-Bank Independence」段末 `…independence.[7]`；p548 Appendix 导语段末 `…calculus.[8]`；p549 导数段末 `…derivative equals zero.[9]`；p550 Appendix 末段 `…about inflation.[10]`。
- 原书原文：十处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底已目视确认为正文末行、图注区或空白，无注文区。
- 疑误说明：与第 2–15 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[1]`–`[10]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]` 属本书已批准例外。

#### Chapter 16 · p548–p551 附录公式下标/希腊字母合字属 PDF 文字层叠印

- 位置：p548–p551 附录各公式（$u^n$、$E\pi$、$\alpha$、$\gamma$、$L(u,\pi)$、$\pi=\alpha/(2\gamma)$）与习题 1-b 二次损失式旁，文字层叠印出 `un`、`π`、`Eπ`、`α`、`γ`、`L(u,π)`、`π=α/(2γ)` 一类无下标、无分数的回退串。
- 疑误说明：与第 4–15 章公式叠印同源（电子版把排版数学与文字层回退串一起印出），属转换缺陷；正文一律取排版后的数学写 LaTeX，回退串不照录。
- 处置：不改成稿；本条登记备查（本批 `[cover]` 词比对 528–551 共 24 页未命中全 0，未触发未命中告警）。

#### Chapter 17 · 脚注 1–5 只有上标标记、页上无注文

- 位置：p565 FYI「Taxes and Incentives」末句 `…most circumstances.[1]`；p567 §17-4 Consumers and Future Taxes 段末 `…their arguments.[2]`；p569 Case Study「George H. W. Bush's Withholding Experiment」末句 `…tax bill would be higher.[3]`；p571 zero-bequest 段末 `…among generations.[4]`；p576 §17-5 Fiscal Effects on Monetary Policy 末句 `…fiscal problems.[5]`。
- 原书原文：五处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底已目视确认为正文末行或空白，无注文区。
- 疑误说明：与第 2–16 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[1]`–`[5]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5]` 属本书已批准例外。

#### Chapter 17 · p558 为原书整页空白

- 位置：PDF p558（§17-1 Case Study 收尾 p557 之后、§17-2 起首 p559 之前）。
- 原书原文：整页墨量 0（TEXTLEN 0、IMAGES 0、DRAWINGS 1），1:1 目视整页纯白，属原书排版空页（让下一节从右页起），非渲染失败、非丢页。
- 处置：不重渲、不补内容；`page_check` 报 `BLANK 1 页` 属已判定项，已录 agent.md §7 缺页台账。

#### Chapter 18 · 脚注 1–5 只有上标标记、页上无注文（18-1 批 [1]；18-2 批 [2]–[5]）

- 位置：p582 §18-1 Financial intermediaries 段末 `Commercial banks are the best-known type of financial intermediary.[1]`；p589 FYI「Efficient Markets Hypothesis Versus Keynes's Beauty Contest」末段 `…changes in stock prices are a source of short-run fluctuations in output and employment.[2]`；p594 Case Study「Who Should Be Blamed for the Financial Crisis of 2008–2009?」末段 `…given our current knowledge.[3] ■`；p601 §18-2 Taking a Macro View of Regulation 末段 `…How active policymakers should be in using this tool, however, remains open to debate.[4]`；p602 Case Study「The European Sovereign Debt Crisis」末段 `…In short, the European economies appeared to be heading in the right direction.[5] ■`。
- 原书原文：五处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底已目视确认为正文末行或空白，无注文区。
- 疑误说明：与第 2–17 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[1]`–`[5]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5]` 属本书已批准例外。

#### Chapter 18 · p586 为原书整页空白

- 位置：PDF p586（§18-1 收尾 p585 之后、§18-2 起首 p587 之前）。
- 原书原文：整页墨量 0（TEXTLEN 0、IMAGES 0、DRAWINGS 1），1:1 目视整页纯白，属原书排版空页（让下一节从右页起），非渲染失败、非丢页。
- 处置：不重渲、不补内容；`page_check` 报 `BLANK 1 页` 属已判定项，已录 agent.md §7 缺页台账。

#### Chapter 19 · 脚注 1–8 只有上标标记、页上无注文（19-1 批）

- 位置：p610 §19-1 Modigliani 段末 `…formed the basis for his life-cycle hypothesis.[1]`；p614 老年储蓄段末 `…Providing for retirement is one motive for saving, but other motives appear to be important as well.[2]`；p614 Friedman permanent-income 段末 `…the permanent-income hypothesis emphasizes that people experience random changes in their incomes from year to year.[3]`；p618 Case Study「The Tax Rebates of 2008」研究引语段末 `…bringing the average response of total consumption expenditures to about 50 to 90 percent of the payments during the three-month period of receipt.[4]`；p619 Hall reasoned 段末 `…Therefore, changes in their consumption should be unpredictable as well.[5]`；p620 Case Study「Do Predictable Changes…」末段 `…current income has a larger role in determining consumer spending than the random-walk hypothesis suggests.[6] ■`；p621 time-inconsistent 段末 `…exhibit time-inconsistent behavior is potentially important for designing public policies, as the following Case Study discusses.[7]`；p622 Case Study「How to Get People to Save More」末段 `…many economists believe these proposals are worth a try.[8] ■`。
- 原书原文：八处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底已目视确认为正文末行、图注区或空白，无注文区。
- 疑误说明：与第 2–18 章同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[1]`–`[8]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1, 2, 3, 4, 5, 6, 7, 8]` 属本书已批准例外。

#### Chapter 19 · 脚注 9–12 只有上标标记、页上无注文（19-2 批）

- 位置：p630 稳态段末 `…The speed of adjustment toward the steady state depends on how quickly firms adjust their capital stock, which in turn depends on how costly it is to build, deliver, and install new capital.[9]`；p631 bonus depreciation 段末 `…In 2011, as the economy was in the midst of the next recession, President Obama signed into law a similar measure for temporary bonus depreciation.[10]`；p632 Tobin's q 优势段末 `…investment decisions depend not only on current economic policies but also on expected future policies.[11]`；p634 Financing Constraints 段末 `…Thus, financing constraints make investment more sensitive to current economic conditions.[12]`。
- 原书原文：四处上标脚注号后无注文，注文只在出版社网页（`jigsaw.vitalsource.com/books/9781319106058/.../man_9781319105990_footnotes.xhtml`），页上不印；各页页底已目视确认为正文末行、图注区或空白，无注文区。
- 疑误说明：与第 2–18 章及第 19 章 19-1 批同源同现象（上标号指向出版社 `footnotes.xhtml` 的超链接）。
- 处置：正文保留 `[9]`–`[12]` 标记、不写注文、不猜补；`audit_md.py` 的 `[note] DIFF 仅标记=[1…12]` 属本书已批准例外。

#### Chapter 19 · p605 为原书整页空白

- 位置：PDF p605（章首导语 p604 之后、§19-1 起首 p606 之前）。
- 原书原文：整页墨量 0（TEXTLEN 0、IMAGES 0、DRAWINGS 1），1:1 目视整页纯白，属原书排版空页（让下一节从右页起），非渲染失败、非丢页。
- 处置：不重渲、不补内容；`page_check` 报 `BLANK 1 页` 属已判定项，已录 agent.md §7 缺页台账。
