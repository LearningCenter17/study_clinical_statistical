---
id: CON-hr-non-collapsibility
title: "HR 的不可压缩性：分层与不分层 HR 为什么不同（Non-collapsibility of the Hazard Ratio）"
categories: [survival, hazard-ratio, cox, non-collapsibility, stratified-analysis, marginal-vs-conditional, estimand, sap, meta-analysis]
related: [CON-hazard-ratio, MTH-stratified-logrank, CON-logrank-vs-cox, CON-estimand, CON-stratified-randomization, CON-prognostic-factor, CON-odds-ratio, CON-covariate, CON-sensitivity-analysis, WF-stratified-cox-data, MTH-GLMM]
sources: ["Claude 对话（inbox: HR_2.md）"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 Claude 对话（inbox: HR_2.md），属 AI 生成内容，未引用原始文献。材料是一段对话的后续：开头引用的问题、"前面的关节炎例子"和"上一张图"（OS / PFS 在不同分层方式下的 HR 森林图）都不在材料里，未收录。

## 一句话定义

**不分层和分层估计的其实是两个不同的 HR**，不是哪个算错了。这个现象叫**不可压缩性（non-collapsibility）**，是 HR 这个指标本身的数学性质。

## 先排除一个误解：这不是混杂

随机化之后，分层因素在两组间是平衡的，不存在混杂。所以不分层时 HR 偏向 1，**不是因为两组不可比**。就算两组完全平衡，这个现象照样会出现。

## 直观解释：高风险的人先"出局"

用关节炎的例子，假设两层病人混在一起：

- **高风险层**（用过生物制剂）：容易复发
- **低风险层**（没用过）：不容易复发
- 药物在两层的效果都一样：**层内 HR = 0.6**

随访开始后会发生这样的事情：

1. **安慰剂组**的高风险病人复发得特别快，很快就"出局"了（发生事件后不再留在风险集里）
2. **药物组**的高风险病人也在复发，但慢一些，留在风险集里的时间更长
3. 一段时间以后，安慰剂组**剩下的**大多是低风险病人，药物组剩下的人里仍有不少高风险病人
4. 这时比较两组剩下的人，药物组的"人群构成"更差，抵消了一部分药效

所以，不分层时看到的两组风险之比会**越来越接近 1**，整体平均下来，HR 就从 0.6 被"冲淡"到比如 0.65。

分层之后，比较只在同一层内进行，高风险病人只和高风险病人比，这个"人群构成"的差异就消失了，得到的是层内的 0.6。（风险集的概念见 [MTH-kaplan-meier](MTH-kaplan-meier.md)，分层 log-rank 中风险集按层构建见 [MTH-stratified-logrank](MTH-stratified-logrank.md#公式)。）

> 数值复核（Claude，R 4.5.2 模拟）：两层各占 50%，高风险层基线 hazard 是低风险层的 5 倍，两层内真实 HR 均为 0.6，1:1 随机，随访 24 个月（n = 200 000）。分层 Cox HR = 0.599，把分层因素作为协变量的 Cox HR = 0.599，**不分层 Cox HR = 0.690**。方向与材料一致；被"冲淡"的幅度取决于层间基线风险差多少和随访多长，材料中的 0.65 只是示意。

## 两个 HR 回答的是不同问题

| | 不分层 HR（边际 HR） | 分层 HR（条件 HR） |
|---|---|---|
| 回答的问题 | 把整个人群当成一个整体，药物平均降低多少风险 | 对**同一类**病人（相同分层因素），药物降低多少风险 |
| 数值 | 更接近 1 | 离 1 更远 |

两个都是"正确"的，只是**估计目标（estimand）不同**。这也是 ICH E9(R1) 强调要事先定义 estimand 的原因之一（见 [CON-estimand](../../estimand/CON-estimand.md)）。

> 补充（Claude）：不可压缩性不是 HR 独有的，**OR 也不可压缩**（logistic 回归调整预后协变量后 OR 会离 1 更远，见 [CON-odds-ratio](../binary/CON-odds-ratio.md)）；而**均值差、率差是可压缩的**，在随机化试验中调整与不调整估计的是同一个量，调整只缩小 SE（见 [CON-covariate](../continuous/CON-covariate.md)）。待 Li 核实。

## 实际意义

**1. 分层能稍微提高检验效能**

效应估计离 1 更远，而且层间差异不再算作"噪声"，所以更容易检测出真实的疗效。这也是方案通常规定按随机化分层因素做分层分析的原因之一（另见 [MTH-stratified-logrank](MTH-stratified-logrank.md#为什么要分层)）。

**2. 主分析必须事先规定**

既然不同分层方式会得到不同的 HR，就不能先跑好几个模型、再挑最好看的那个报告。所以 SAP 要预先写明主分析怎么分层，其他方式只能作为敏感性分析。材料中的例子（森林图）是这样安排的：按方案（protocol）规定的分层方式是主分析，其余行用来证明结论稳定。

> 补充（Claude）：按 E9(R1) 的严格定义，换分层方式若改变了被估计的量（边际 vs 条件 HR），更接近补充分析（supplementary analysis）而不是敏感性分析，区别见 [CON-sensitivity-analysis](../../missing-data/CON-sensitivity-analysis.md)。实际 SAP 中常统称为敏感性分析。待 Li 核实。

**3. 不同模型的 HR 不能直接比较**

一个试验报告分层 HR 0.77，另一个报告不分层 HR 0.83，不能直接说前者效果更好，因为它们估计的东西本来就不一样。做 meta 分析或者和文献比较时要注意这一点。

**4. 偏离程度取决于分层因素的预后作用有多强**

分层因素对结局影响越大，两个 HR 差得越多（什么是预后因素见 [CON-prognostic-factor](../../design/CON-prognostic-factor.md)）。材料中的例子：OS 从不分层的 0.83 变到分层的 0.77，说明分层因素 ECOG、RAS、Bev 对生存确实有一定预后作用；PFS 只从 0.91 变到 0.90，说明这些因素对 PFS 的预后作用比较弱。

> 整理记录（2026-12-09）：材料第 2、4 点原文引用"上一张图"（橙色 protocol 行为主分析）。图不在 inbox 中，收录时改写为"材料中的例子"，数值按原文保留。哪个试验、0.83 / 0.77 分别对应哪种模型以原图为准，待补。

## 相关卡片

- [CON-hazard-ratio](CON-hazard-ratio.md)：HR 的含义与 log 尺度
- [MTH-stratified-logrank](MTH-stratified-logrank.md)：分层 log-rank 与分层 Cox
- [CON-estimand](../../estimand/CON-estimand.md)：边际 vs 条件 HR 是不同的估计目标
- [CON-prognostic-factor](../../design/CON-prognostic-factor.md)：预后作用越强，两个 HR 差得越多

## 出处

- Claude 对话（inbox: HR_2.md；AI 生成，原始出处待补）
