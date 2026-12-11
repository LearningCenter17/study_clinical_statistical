---
id: CON-orr
title: "客观缓解率（ORR, Objective Response Rate）"
categories: [oncology, orr, bor, recist, binary-endpoint, response-rate, adam, adrs, adtr, dcr, dor, cbr, waterfall-plot, swimmer-plot]
related: [CON-response-rate, CON-ordinal-data, MTH-ci-construction, MTH-CMH, CON-stratified-randomization, CON-analysis-sets, CON-simon-two-stage, CON-non-comparative-design, CON-survival-analysis-overview, CON-odds-ratio, CON-subgroup-analysis, CON-pfs-vs-os, CON-single-arm-oncology]
sources: ["Claude 对话（inbox: ORR.md）"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 Claude 对话（inbox: ORR.md），属 AI 生成内容，未引用原始文献。建议对照 RECIST 1.1（Eisenhauer et al., Eur J Cancer 2009）和项目 SAP 核实。

## 一句话定义

**ORR（Objective Response Rate，客观缓解率）**：肿瘤缩小到一定程度的受试者占分析人群的比例，是肿瘤试验里最常见的疗效终点之一。

$$
\text{ORR} = \frac{\text{CR 人数} + \text{PR 人数}}{\text{分析人群人数}}
$$

SD 和 PD 不计入 ORR。ORR 是二分类终点。应答、应答率的一般概念，以及 RECIST 1.1 下 CR / PR / SD / PD 的判定和确认规则，见 [CON-response-rate](CON-response-rate.md#recist-11pr-和-cr-不只看靶病灶)，本卡不重复。

### 评估标准

| 适用范围 | 评估标准 |
|---|---|
| 实体瘤（一般） | RECIST 1.1 |
| 淋巴瘤 | Lugano |
| 实体瘤免疫治疗 | iRECIST |

## BOR：ORR 是从 BOR 算出来的

每个受试者每次影像评估都会得到一个 **timepoint response**（CR / PR / SD / PD / NE）。在所有访视中取最好的那个，就是 **BOR（Best Overall Response，最佳总体疗效）**。ORR 按 BOR 计算。

推导 BOR 时要注意几条规则（具体以 SAP 为准）：

| 规则 | 内容 |
|---|---|
| 确认（confirmation） | 单臂试验通常要求 CR / PR 在 ≥ 4 周后的下一次评估中被确认，才算 confirmed response。随机对照试验有时不要求确认，看 SAP。确认规则详见 [CON-response-rate](CON-response-rate.md#确认confirmation) |
| SD 的最短持续时间 | 例如要求基线后 ≥ 6 周（以 SAP 为准）；不满足就算 NE |
| 截断 | PD 之后、开始新的抗肿瘤治疗之后、手术之后的评估，一般不纳入 BOR 计算 |
| 没有基线后评估 | BOR = NE，但**仍留在分母里**，算作非缓解者 |

最后一条和 [CON-response-rate](CON-response-rate.md#adam-中的存储) 中 Claude 补充的分母规则一致：分母是分析人群的全部受试者，见 [CON-analysis-sets](../../estimand/CON-analysis-sets.md)。

## 从编程角度看

### 数据流

| 层 | 数据集 | 内容 |
|---|---|---|
| SDTM | TU / TR | 肿瘤识别（TU）和测量（TR） |
| SDTM | RS | 疗效评估 |
| ADaM | ADTR | 病灶测量、sum of diameters、相对基线和 nadir 的变化 |
| ADaM | ADRS | PARAMCD = `OVRLRESP`（每次访视的疗效）、`BOR`、`CBOR`（确认后的 BOR） |
| ADaM | ADSL | 相应的标志变量 |

ADRS 参数结构和 ORR 的 R 计数写法见 [CON-response-rate](CON-response-rate.md#adam-中的存储)。

### 统计方法

| 目的 | 方法 | 详见 |
|---|---|---|
| 每组的 ORR 及 95% CI | **Clopper-Pearson 精确 CI** | [MTH-ci-construction](../../inference/MTH-ci-construction.md) |
| 组间比较 | **分层 CMH 检验**，分层因子与随机化分层一致 | [MTH-CMH](MTH-CMH.md)、[CON-stratified-randomization](../../design/CON-stratified-randomization.md) |
| 率差的 CI | Miettinen-Nurminen 或分层 Wald | [MTH-ci-construction](../../inference/MTH-ci-construction.md) |

单臂 phase II 中 ORR 与历史对照值比较时，常用 [Simon 两阶段设计](../../design/CON-simon-two-stage.md)；随机但不做组间比较的设计见 [CON-non-comparative-design](../../design/CON-non-comparative-design.md)。

## TLF 里怎么呈现

- **疗效表**：列出 BOR 各类别（CR / PR / SD / PD / NE）的 n (%)，再加一行 ORR 及其 CI。
- **瀑布图（waterfall plot）**：每个受试者一根柱子，表示靶病灶的最大缩小百分比。
- **泳道图（swimmer plot）**：展示每个受试者的缓解持续时间。

示意表：

| | Drug (N = xx) | Placebo (N = xx) |
|---|---|---|
| CR | n (%) | n (%) |
| PR | n (%) | n (%) |
| SD | n (%) | n (%) |
| PD | n (%) | n (%) |
| NE | n (%) | n (%) |
| ORR (CR + PR) | n (%) | n (%) |
| 95% CI（Clopper-Pearson） | (xx.x, xx.x) | (xx.x, xx.x) |

> 补充（Claude）：示意表的行布局是根据材料中的文字描述整理的，具体格式以项目 TLF shell 为准。

## 相关终点

| 终点 | 定义 | 说明 |
|---|---|---|
| **DCR**（Disease Control Rate，疾病控制率） | CR + PR + SD | |
| **DoR**（Duration of Response，缓解持续时间） | 只针对缓解者：从首次 CR / PR 开始，到 PD 或死亡为止 | 用 KM 方法分析，见 [CON-survival-analysis-overview](../tte/CON-survival-analysis-overview.md) |
| **CBR**（Clinical Benefit Rate，临床获益率） | 通常是 CR + PR + SD ≥ 24 周 | |

> 补充（Claude）：DCR 中的 SD 通常也要满足上面"SD 的最短持续时间"规则；DoR 只在缓解者中计算，不是随机化比较，组间解读需谨慎。待 Li 结合 SAP 核实。

## 常见坑：别和非肿瘤的 response rate 混淆

关节炎等非肿瘤试验里说的 "response rate"（如 ACR20 / 50 / 70）是另一套定义。它也是二分类的缓解率，但计算规则完全不同，不要和 ORR 搞混。分析方法相似，也是比例 + CMH。各领域的应答标准见 [CON-response-rate](CON-response-rate.md#应答标准因疾病而异)。

## 相关卡片

- [CON-response-rate](CON-response-rate.md)：应答的一般概念、RECIST 1.1 判定与确认、ADRS 参数
- [CON-ordinal-data](../ordinal/CON-ordinal-data.md)：CR / PR / SD / PD 本身是有序分类
- [MTH-CMH](MTH-CMH.md)：分层比较两组 ORR
- [MTH-ci-construction](../../inference/MTH-ci-construction.md)：Clopper-Pearson、率差 CI

## 出处

- Claude 对话（inbox: ORR.md；AI 生成，原始出处待补）
- 建议对照：RECIST 1.1（Eisenhauer et al., Eur J Cancer 2009）；iRECIST（Seymour et al., Lancet Oncol 2017）；Lugano 分类（Cheson et al., J Clin Oncol 2014）；CDISC ADaM 肿瘤示例
