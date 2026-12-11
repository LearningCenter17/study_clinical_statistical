---
id: CON-simon-two-stage
title: "Simon 两阶段设计（Simon's Two-Stage Design）"
categories: [phase-2, simon, two-stage, single-arm, futility, optimal-design, minimax-design, binomial, sample-size]
related: [CON-sample-size-power, CON-dose-escalation-design, CON-response-rate, CON-type-I-II-error, CON-distribution-family, CON-non-comparative-design, CON-orr, CON-single-arm-oncology]
sources: ["inbox: Simon.md"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 inbox: Simon.md，属 AI 生成内容，未引用原始文献（Simon 1989 原文待补）。材料以 TASKIN 试验（XB2001 组）为例，方案原文也待补。

## 一句话定义

Simon 两阶段设计（Simon's two-stage design）是 Richard Simon 在 1989 年提出的一种 Phase II 试验设计：**试验分两批入组，看完第一批的结果，如果药明显没用，就提前停掉。**

## 为什么要分两阶段

Phase II 的目的是筛药：这个药值不值得继续做大规模的 Phase III？很多药其实是没用的。如果一口气入组全部病人，最后才发现无效，就浪费了时间、钱，也让很多病人白白接受了一个没用的治疗。所以 Simon 设计在中间加了一个检查点。

## 具体怎么做

1. **第一阶段**：先入组一小批人（n₁），看有多少人"有效"（在 TASKIN 里，有效指 6 个月时还活着）。
   - 有效人数 ≤ 某个门槛（r₁）：药太差了，**停止试验，宣布无效**。
   - 有效人数超过门槛：进入第二阶段。
2. **第二阶段**：再补一批人，凑够总样本量 n。
   - 总的有效人数 ≤ r：**宣布无效**。
   - 总的有效人数 > r：**宣布有效**，值得做下一步。

整个设计由 4 个数字决定：n₁、r₁、n、r。

**打个比方**：就像招聘时先电话面试。电话里就明显不行的，直接淘汰，不用再安排现场面试；电话面试过了，才花时间做完整面试，最后决定要不要录用。

## 这 4 个数字怎么来的

需要先定下 4 个参数：

- p₀：药没用时的有效率（TASKIN 是 55%）
- p₁：药有用时希望达到的有效率（70%）
- α：假阳性率上限（5%）
- β：假阴性率上限（1 − 把握度）

然后用二项分布在所有可能的 (n₁, r₁, n, r) 组合里搜索，找出满足 α 和 β 要求的方案。常见的选法有两种：

- **Optimal 设计**：药无效时，期望的入组人数最少。
- **Minimax 设计**：总样本量 n 最小。

> 补充（Claude）：α、β 的含义见 [CON-type-I-II-error](../inference/CON-type-I-II-error.md)；有效人数服从二项分布，见 [CON-distribution-family](../inference/CON-distribution-family.md)。"药无效时的期望样本量"指在 p = p₀ 下，n₁ + (n − n₁) × P(第一阶段不停)。R 中可用 `clinfun::ph2simon(pu = p0, pa = p1, ep1 = alpha, ep2 = beta)` 同时列出 optimal 与 minimax 方案（本机未安装 clinfun，TASKIN 参数下的具体 n₁、r₁、n、r 未复核；材料未给出 β，待核实）。

## 特点

- 只能"因无效提前停"，不会"因有效提前停"，因为 Phase II 的目的是筛掉没用的药。
- 本质上是**单臂**设计，只看一组人的有效率，跟一个固定的历史数值（p₀）比较。
- TASKIN 虽然有对照组，但 Simon 设计只用在 XB2001 组上。对照组的作用是核对 p₀ = 55% 这个假设在当前人群里准不准，不做正式的组间比较。所以方案称它为"非比较性"随机试验。非比较性设计的一般含义、组间 HR / p 值为何只作参考及 TLF 脚注写法见 [CON-non-comparative-design](CON-non-comparative-design.md)。

## 相关卡片

- [CON-sample-size-power](CON-sample-size-power.md)：确证性试验的样本量与 power 思路
- [CON-dose-escalation-design](CON-dose-escalation-design.md)：Phase I 的剂量递增设计，Simon 设计通常接在其后的 Phase II
- [CON-response-rate](../methods/binary/CON-response-rate.md)：单臂试验中的应答率终点及其 CI
- [CON-type-I-II-error](../inference/CON-type-I-II-error.md)：α、β 与 power
- [CON-non-comparative-design](CON-non-comparative-design.md)：randomized non-comparative phase II

## 出处

- inbox: Simon.md（出处待补；原始文献为 Simon R. 1989，具体文献信息待补）
