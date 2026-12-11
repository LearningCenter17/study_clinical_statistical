---
id: CON-non-comparative-design
title: "非比较性设计（Non-comparative Design）与 randomized non-comparative phase II"
categories: [design, phase-2, non-comparative, randomization, single-arm, nominal-p-value, exploratory, multiplicity, tlf, footnote]
related: [CON-simon-two-stage, CON-null-hypothesis, CON-type-I-II-error, CON-sample-size-power, MTH-stratified-logrank, CON-hazard-ratio, CON-confidence-interval, CON-response-rate, CON-p-value, CON-orr, CON-single-arm-oncology]
sources: ["Claude 对话（inbox: non-comparative.md）"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 Claude 对话（inbox: non-comparative.md），属 AI 生成内容，未引用原始文献。材料是对某方案中一句话的解释（"你看到的那句话"），原句不在材料里。

## 一句话定义

**非比较性设计（non-comparative design）**指的是：试验虽然可能有多个组（甚至是随机分组），但**统计设计和样本量并不是为了比较组间差异而设定的**。每个组都单独和一个预先设定的标准比较，而不是和另一组比较。

## 和比较性设计的区别

| | 比较性设计（如 Phase III RCT） | 非比较性设计（很多 Phase II） |
|---|---|---|
| 主要问题 | A 组是否优于 B 组？ | A 组本身是否值得继续开发？ |
| 假设检验 | H0: HR = 1（组间无差异） | 每组单独检验，如 H0: ORR ≤ 20%（历史对照值） |
| 样本量依据 | 按检测组间差异的把握度计算 | 按每组单独达到目标的把握度计算（常用 Simon two-stage） |
| 组间 p 值 | 确证性的，有 α 控制 | 只是名义上的，没有 α 控制 |

Simon 两阶段设计见 [CON-simon-two-stage](CON-simon-two-stage.md)（其中 TASKIN 试验就是"有对照组但不做正式组间比较"的例子）；单组率的 H₀ 与 CI 见 [CON-response-rate](../methods/binary/CON-response-rate.md)。

## 那为什么还要随机分组？

这类设计通常叫 **randomized non-comparative phase II**，随机化主要有两个作用：

1. **减少选择偏倚**：避免研究者把预后好的病人都分到试验药组；
2. **提供同期参照**：对照组让人知道当前人群在标准治疗下的大致表现，方便解读单组结果，避免仅依赖可能已经过时的历史对照。

但它**不是为了正式证明 A 优于 B**。

## 为什么 HR 和 p 值"只作参考"

- **样本量不够**：每组可能只有几十例，用来检测组间差异的把握度很低，置信区间很宽（CI 宽说明什么见 [CON-confidence-interval](../inference/CON-confidence-interval.md#不显著--没差别)）；
- **没有 α 分配**：没有预先设定组间比较的 I 类错误控制，也没有多重性校正，所以 p < 0.05 不能作为"有效"的结论（I 类错误见 [CON-type-I-II-error](../inference/CON-type-I-II-error.md)）；
- **没有正式的组间假设**：方案里的主要终点检验是单组的，组间分析属于事后补充，所以归为 exploratory。

所以方案里"组间比较仅供参考"一类的话可以理解为：分层 log-rank 检验（见 [MTH-stratified-logrank](../methods/tte/MTH-stratified-logrank.md)）会照常做、照常报告 HR 和 p 值，但它们是**描述性 / 探索性**的，用来给 Phase III 的设计提供线索，不能据此下疗效结论。

> 补充（Claude）："组间分析属于事后补充"指的是它不在确证性假设检验体系内；方案 / SAP 中通常仍会**预先写明**要做哪些组间描述性分析。待 Li 核实。

## 对 TLF 的实际影响

- 统计方法和普通的分层 log-rank 完全一样，代码不用改；
- 表格标题或脚注里一般要注明，例如 *"P-values are nominal and descriptive; the study was not powered for between-arm comparisons"*；
- 不需要做多重性校正，也不要在表里用"significant"之类的措辞。

## 相关卡片

- [CON-simon-two-stage](CON-simon-two-stage.md)：非比较性设计中常用的单组样本量设计
- [MTH-stratified-logrank](../methods/tte/MTH-stratified-logrank.md)：组间分析的方法本身不变
- [CON-type-I-II-error](../inference/CON-type-I-II-error.md)：没有 α 控制时 p 值不能作为确证结论
- [CON-null-hypothesis](../inference/CON-null-hypothesis.md)：组间 H₀（HR = 1）与单组 H₀（ORR ≤ p₀）

## 出处

- Claude 对话（inbox: non-comparative.md；AI 生成，原始出处待补）
