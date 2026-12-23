---
id: CON-analysis-sets
title: "分析集：ITT、mITT、FAS、PP 与安全性集（Analysis Sets）"
categories: [analysis-set, population, itt, mitt, fas, per-protocol, safety-set, as-randomized, as-treated, adsl, ich-e9, estimand, tlf, qc]
related: [CON-estimand, REF-ICH-E9R1, CON-sensitivity-analysis, CON-null-hypothesis, CON-cdisc-variable-naming, GOT-ni-hypothesis-direction, WF-stratified-cox-data, CON-orr, CON-incidence]
sources: ["inbox: ITT_MITT.md"]
status: draft
updated: 2026-12-08
---

> 出处待补：本卡内容来自 inbox: ITT_MITT.md，属 AI 生成内容，未引用原始文献。ITT / FAS / PP 的定义需对照 ICH E9（1998）原文核实。

## 一句话定义

ITT 和 mITT 的区别在于**纳入哪些人**。两者都按随机分配的组别分析，不按实际接受的治疗分析。

## ITT（Intention-to-Treat，意向性治疗）

- **纳入所有随机化的受试者**，不管后来有没有用药、有没有依从方案、有没有中途退出或换药。
- 按随机分配的组别分析（"as randomized"）。
- 目的是保留随机化带来的组间可比性，避免事后剔除造成选择偏倚。
- 估计的是"给予这个治疗策略"的效果，更接近真实临床使用的情况。结果往往偏保守，效应会被稀释。

## mITT（modified ITT，修正的意向性治疗）

- 在 ITT 的基础上，**按预先规定的标准剔除一部分随机化受试者**。常见的剔除条件有：
  - 随机化后一剂研究药物都没有用
  - 没有基线评估，或没有任何一次基线后的有效评估
  - 随机化后才发现不符合关键入组标准，比如抗感染试验中病原学检测阴性
- 仍然按随机分组分析。

**风险**：mITT 没有统一定义，每个试验在 SAP 里自己规定。如果剔除的原因与治疗有关，比如某一组因为不良反应早期退出而没有基线后评估，就会破坏随机化、引入偏倚。所以监管机构会审查剔除标准是否合理、是否预先规定、两组剔除比例是否平衡。

## 对比

| | ITT | mITT | PP（符合方案集） |
|---|---|---|---|
| 纳入 | 所有随机化 | 随机化 − 预定义剔除 | 依从方案、无重大偏离 |
| 分组依据 | 随机分组 | 随机分组 | 随机分组（通常） |
| 偏倚风险 | 最低 | 取决于剔除标准 | 较高 |
| 典型用途 | 优效性主分析 | 很多试验的实际主分析 | 敏感性分析；非劣效试验中与 ITT/FAS 并列 |

> ⚠ 存在分歧：上表（来源 ITT_MITT.md）把 PP 的典型用途写作"敏感性分析"；[CON-sensitivity-analysis](../missing-data/CON-sensitivity-analysis.md#常见坑) 则写"把 per-protocol 分析叫'敏感性分析'很常见，但按 E9(R1) 的定义，它回答的是另一个问题，严格来说属于补充分析（supplementary analysis）"。两者可能分别对应实际 SAP 中的习惯叫法与 E9(R1) 的严格定义。待 Li 裁定。

> 补充（Claude）：非劣效试验中 PP 与 ITT / FAS 并列，是因为 ITT 的"稀释"会让两组看起来更接近，对非劣效结论反而有利（不再保守）；非劣效假设的方向见 [GOT-ni-hypothesis-direction](../design/GOT-ni-hypothesis-direction.md)。待 Li 对照 ICH E9 / E10 核实。

## 和 FAS 的关系

ICH E9 提出了 **FAS（Full Analysis Set，全分析集）**：尽可能接近 ITT，只允许少量有正当理由的剔除，比如未用药、无任何基线后数据。所以实际工作中 FAS 往往就是某种 mITT，很多 SAP 里这两个名称是同一个意思。

另外 E9(R1) 的 estimand 框架更强调先明确"要估计什么"（例如用 treatment policy 策略处理伴发事件），再决定分析集和缺失数据的处理方式，不再只靠选择 ITT 还是 mITT 来回答这个问题（estimand 的属性与策略见 [CON-estimand](CON-estimand.md)，E9(R1) 要点见 [REF-ICH-E9R1](../regulatory/REF-ICH-E9R1.md)）。

## ADaM 里的对应

ADSL 中常见的分析集标志（变量命名规则见 [CON-cdisc-variable-naming](../cdisc/CON-cdisc-variable-naming.md)）：

- `ITTFL`：意向性治疗集
- `FASFL`：全分析集
- `MITTFL`：修正的意向性治疗集（非标准变量，sponsor 自定义）
- `PPROTFL`：符合方案集
- `SAFFL`：安全性集。注意安全性分析通常按**实际接受的治疗**（as treated）分组，用 `TRT01A` 而不是 `TRT01P`

编 TLF 时，表头的人群（如 "Population: mITT"）和分组变量（`TRT01P` 还是 `TRT01A`）要和 SAP 一致。这类问题在 QC 时经常被查出来。

## 相关卡片

- [CON-estimand](CON-estimand.md)：estimand 的 population 属性与 ICE 策略
- [CON-sensitivity-analysis](../missing-data/CON-sensitivity-analysis.md)：敏感性分析 vs 补充分析
- [CON-null-hypothesis](../inference/CON-null-hypothesis.md)：H₀ 四要素中的"人群"
- [CON-cdisc-variable-naming](../cdisc/CON-cdisc-variable-naming.md)：`FL`、`TRT01P` / `TRT01A` 的命名

## 出处

- inbox: ITT_MITT.md（AI 生成，原始出处待补）
