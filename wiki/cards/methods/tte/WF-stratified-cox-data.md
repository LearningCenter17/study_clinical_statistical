---
id: WF-stratified-cox-data
title: "分层 Cox 的数据准备与检查（Preparing Data for a Stratified Cox Model）"
categories: [survival, cox, stratified-analysis, adtte, adsl, mis-stratification, irt, ties, efron, breslow, double-programming, qc, r]
related: [MTH-stratified-logrank, CON-logrank-vs-cox, CON-hazard-ratio, CON-censoring, CON-survival-analysis-overview, CON-analysis-sets, CON-stratified-randomization, CON-cdisc-variable-naming, CON-hr-non-collapsibility, CON-km-logrank-cox-example, CON-confirmatory-methods-overview]
sources: ["Claude 对话（inbox: Cox_strat.md）"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 Claude 对话（inbox: Cox_strat.md），属 AI 生成内容，未引用原始文献。变量名（如 `STRAT1R` / `STRAT1V`、`TTFLARE`）为示例，以项目 ADaM 规格书为准。

分层 Cox 方法本身（与分层 log-rank 的对应、为什么分层）见 [MTH-stratified-logrank](MTH-stratified-logrank.md)；分层与不分层 HR 为什么不同见 [CON-hr-non-collapsibility](CON-hr-non-collapsibility.md)。本卡讲**拟合之前数据要准备什么、检查什么**。

## 第一步：准备 4 类变量

做分层 Cox，每个受试者一行，最少需要 **4 类变量**：

| 需要什么 | 作用 | ADaM 里通常对应 |
|---|---|---|
| **生存时间** | 从起点到事件或删失的时间 | ADTTE `AVAL`（单位看 `AVALU`） |
| **事件 / 删失指示** | 这个时间是真正发生了事件，还是被删失 | ADTTE `CNSR`（0 = 事件，1 = 删失） |
| **治疗组** | 要估计 HR 的变量 | ADSL `TRT01P`（ITT 分析）或 `TRT01A` |
| **分层因素** | 放进 `strata()` | ADSL 的 `STRATxR` / `STRATxV` 之类（各公司命名不同） |

另外还需要：

- **分析人群标志**：如 `ITTFL = "Y"` / `FASFL = "Y"`，用来筛选分析对象（各分析集见 [CON-analysis-sets](../../estimand/CON-analysis-sets.md)）
- **终点参数**：ADTTE 一个终点一个 `PARAMCD`，要先筛出目标终点，比如 `PARAMCD == "TTFLARE"`
- **协变量**（可选）：SAP 规定要额外调整的基线变量，比如年龄、基线 DAS28

> 补充（Claude）：`CNSR` 也可能用 1 以上的正整数区分不同删失原因（见 [CON-censoring](CON-censoring.md#在-adtte-里怎么体现)），这时 `1 - CNSR` 会得到负数。更稳妥的写法是 `CNSR == 0`。待 Li 核实。

## 第二步：组装分析数据集

数据结构示例：

```
USUBJID   TRT01P    PRIORBIO  XRAY   AVAL  CNSR
001-001   Drug      Y         Pos    120   0     ← 第120天复发
001-002   Placebo   N         Neg    365   1     ← 随访到365天未复发，删失
001-003   Drug      N         Pos    200   1     ← 第200天脱落，删失
...
```

```r
library(dplyr)
library(survival)

ana <- adtte %>%
  filter(PARAMCD == "TTFLARE") %>%
  inner_join(adsl %>% filter(ITTFL == "Y") %>%
               select(USUBJID, TRT01P, STRAT1R, STRAT2R),
             by = "USUBJID") %>%
  mutate(TRT01P = relevel(factor(TRT01P), ref = "Placebo"))  # 安慰剂做参照

fit <- coxph(Surv(AVAL, 1 - CNSR) ~ TRT01P + strata(STRAT1R, STRAT2R),
             data = ana, ties = "efron")
```

> 补充（Claude）：如果 ADTTE 里已经带有 `TRT01P` 等 ADSL 变量，`inner_join` 会产生 `TRT01P.x` / `TRT01P.y`，需要先从 ADTTE 中去掉这些列再合并。待 Li 核实。

## 第三步：拟合前的检查（容易出问题的地方）

### 1. 分层因素用哪个来源的值

这一点最关键。同一个分层因素经常有两个值：

- **随机化系统（IRT）里录入的值**：随机化当时实际使用的分层
- **EDC / CRF 里收集的真实值**：事后核实的值

如果研究中心随机化时选错了层（mis-stratification），两个值就会对不上。按 "analyze as randomized" 的原则，主分析一般用 **IRT 的值**，用 CRF 的值做敏感性分析，但最终以 **SAP 规定为准**。ADSL 里最好两个都保留（比如 `STRAT1R` 和 `STRAT1V`），再做一个两者不一致的 listing。

（分层因素越多误分层机会越多，见 [CON-stratified-randomization](../../design/CON-stratified-randomization.md#3-误分层的机会增加)。）

### 2. 生存时间要和起点、删失规则一致

`AVAL` 背后是 `STARTDT`（通常是随机化日期）、`ADT`（事件日期或删失日期）和 SAP 里的删失规则（失访、开始救援治疗、数据截止日期等）。这部分通常在 ADTTE 推导时就已经处理好了，分析时直接用（删失规则与 ADTTE 变量见 [CON-censoring](CON-censoring.md)）。

### 3. 分层后每层都要有足够的事件

拟合前先交叉看一下各层各组的事件数：

```r
ana %>% count(STRAT1R, STRAT2R, TRT01P, event = 1 - CNSR)
```

某一层的事件如果只有零星几个，SAP 里通常会预先规定合并层（pooling）的规则（层太多太小为什么损失效能见 [MTH-stratified-logrank](MTH-stratified-logrank.md#假设与局限)）。

### 4. ties 的处理方法

很多受试者在同一天发生事件时，R 默认用 `efron`，SAS `PROC PHREG` 默认用 `breslow`。做双编程 QC 时要统一，否则 HR 会有细微差别，对不上。

（ties 方法对 score 检验与 log-rank 是否一致的影响见 [CON-logrank-vs-cox](CON-logrank-vs-cox.md#二者的关系)；10 人算例中 Efron 与 Breslow 的数值差别见 [CON-km-logrank-cox-example](CON-km-logrank-cox-example.md)。）

## 相关卡片

- [MTH-stratified-logrank](MTH-stratified-logrank.md)：分层 log-rank 与分层 Cox 的方法
- [CON-censoring](CON-censoring.md)：ADTTE 中的删失变量与规则
- [CON-analysis-sets](../../estimand/CON-analysis-sets.md)：`ITTFL` / `FASFL`、`TRT01P` vs `TRT01A`
- [CON-stratified-randomization](../../design/CON-stratified-randomization.md)：误分层
- [CON-logrank-vs-cox](CON-logrank-vs-cox.md)：SAS / R 代码与 ties 默认值

## 出处

- Claude 对话（inbox: Cox_strat.md；AI 生成，原始出处待补）
