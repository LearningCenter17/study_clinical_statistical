---
id: MTH-stratified-logrank
title: "分层 log-rank 检验（Stratified Log-rank Test）"
categories: [survival, log-rank, stratified-analysis, stratification, cox, analyze-as-randomized, sas, r, adtte]
related: [CON-logrank-vs-cox, CON-stratified-randomization, CON-survival-analysis-overview, CON-km-logrank-cox-example, CON-hazard-ratio, MTH-CMH, CON-chi-square-distribution, CON-prognostic-factor, MTH-kaplan-meier, CON-sensitivity-analysis, CON-hr-non-collapsibility, WF-stratified-cox-data, CON-non-comparative-design, CON-confirmatory-methods-overview]
sources: ["Claude 对话（inbox: KM_log_rank_stratification.md）"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 Claude 对话（inbox: KM_log_rank_stratification.md），属 AI 生成内容，未引用原始文献。公式需对照生存分析教材（如 Collett、Klein & Moeschberger）及 SAS PROC LIFETEST 文档核实。

## 核心思想

普通 log-rank 把所有受试者放在一起。在每个事件时间点，它比较两组的"观察事件数 O"和"期望事件数 E"（普通 log-rank 的思路和手算见 [CON-logrank-vs-cox](CON-logrank-vs-cox.md#临床试验中的常见做法)、[CON-km-logrank-cox-example](CON-km-logrank-cox-example.md#第二步log-rank检验)）。

分层 log-rank 先按分层因素（如 X 线分级、既往生物制剂使用）把受试者分成若干层。每一层内部单独计算 O − E 和方差，然后把各层结果加总，得到一个总的检验统计量。

可以这样理解：**治疗组和对照组只在同一层内比较，不同层的人不直接比较。**

## 公式

对第 *s* 层、第 *j* 个事件时间点：

- 风险集人数为 n_sj，其中治疗组 n_1sj，对照组 n_2sj
- 事件数为 d_sj，其中治疗组 d_1sj

期望值：E_1sj = d_sj · n_1sj / n_sj

方差：V_sj = d_sj · n_1sj · n_2sj · (n_sj − d_sj) / [n_sj² · (n_sj − 1)]

先在层内、再跨层加总：

- U = Σₛ Σⱼ (d_1sj − E_1sj)
- V = Σₛ Σⱼ V_sj
- χ² = U² / V ~ χ²(1)

和普通 log-rank 唯一的区别是：**风险集在每一层内单独构建**。

> 补充（Claude）：V_sj 是超几何分布的方差，与 CMH 检验对每层 2×2 表的做法同一思路（见 [MTH-CMH](../binary/MTH-CMH.md)）；χ²(1) 见 [CON-chi-square-distribution](../../inference/CON-chi-square-distribution.md)。

## 为什么要分层

- **控制混杂、提高效能**：分层因素往往对预后影响很大，各层的基线风险可能差别悬殊。分层后不需要假设各层基线 hazard 相同，层间差异不会混进治疗效应的估计里，检验更精确。（什么样的因素算预后因素见 [CON-prognostic-factor](../../design/CON-prognostic-factor.md)。）
- **与随机化设计一致**：随机化按某些因素分层，主分析通常也按这些因素分层（"analyze as you randomize"，ICH E9 的思路）。如果随机化分层了而分析不分层，检验往往偏保守，名义 α 下实际的 I 类错误率偏低，效能也有损失。这条原则的一般讨论见 [CON-stratified-randomization](../../design/CON-stratified-randomization.md#分层主要在什么时候有用)。

## 假设与局限

- 层间的**基线风险可以完全不同**，但检验默认各层的治疗效应**方向一致**。如果各层的 HR 接近，即近似共同的 HR，效能最高。
- 如果某层 HR < 1、另一层 HR > 1，层内的 O − E 会正负相抵，检验可能失去效能。这种情况需要另外检查交互作用。
- **层太多、每层太小**时，很多层里只有一组有人或者没有事件，这些层几乎不贡献信息，效能反而下降。这也是实际工作中常讨论合并分层或取消分层的原因。一般会在 SAP 里预先规定：如果某层例数或事件数过少，就把相邻层合并。（过度分层的一般问题与对策见 [CON-stratified-randomization](../../design/CON-stratified-randomization.md#分层太多的真正问题)。）
- 它只给出 p 值，不给效应量。配套的效应估计通常用**分层 Cox 模型**，即 `strata()`，得到共同的 HR，两者在逻辑上对应（score 检验 ≈ 分层 log-rank）。log-rank 与 Cox 的分工见 [CON-logrank-vs-cox](CON-logrank-vs-cox.md)。

## 实现

### R（survival 包）

```r
library(survival)

# 分层 log-rank
survdiff(Surv(AVAL, 1 - CNSR) ~ TRT01P + strata(XRAY, PRIORBIO), data = adtte)

# 对应的分层 Cox，取 HR 和 95% CI
fit <- coxph(Surv(AVAL, 1 - CNSR) ~ TRT01P + strata(XRAY, PRIORBIO),
             data = adtte, ties = "efron")
summary(fit)
```

注意 ADaM 的 `CNSR` 中 1 表示删失，所以事件指示要写成 `1 - CNSR`。

### SAS

```sas
proc lifetest data=adtte;
  time aval*cnsr(1);
  strata xray priorbio / group=trt01p test=logrank;
run;
```

关键是 `GROUP=`：`STRATA` 后面的变量作为分层，`GROUP=` 指定的才是比较组，这样输出的就是分层检验。如果把 `trt01p` 直接写进 `STRATA`，得到的是不分层的组间比较。

> 补充（Claude）：`strata xray priorbio` 按两个变量的所有组合分层（X 线分级 × 既往生物制剂）；R 的 `strata(XRAY, PRIORBIO)` 同样是交叉组合。待 Li 对照 SAS 文档核实。

## 不分层和分层的结果怎么看

两者结果接近，说明分层因素的影响不大或者在组间是平衡的。如果差异明显，说明分层因素和预后关系很强，这时应以 SAP 规定的那个为主分析，另一个通常作为敏感性分析报告（见 [CON-sensitivity-analysis](../../missing-data/CON-sensitivity-analysis.md)）。

> 补充（Claude）：分层与不分层的 HR 本来就估计不同的量（条件 HR vs 边际 HR），即使分层因素在组间完全平衡，不分层的 HR 也会更接近 1，见 [CON-hr-non-collapsibility](CON-hr-non-collapsibility.md)。

如果考虑取消分层，可以先把分层和不分层两种分析都跑一遍，比较 p 值、HR 和各层的事件分布，用这些结果判断分层到底贡献了多少。

## 相关卡片

- [CON-logrank-vs-cox](CON-logrank-vs-cox.md)：log-rank 与 Cox 的分工
- [CON-stratified-randomization](../../design/CON-stratified-randomization.md)：分层随机化、analyze as randomized、过度分层
- [CON-survival-analysis-overview](CON-survival-analysis-overview.md)：生存分析导航
- [MTH-CMH](../binary/MTH-CMH.md)：二分类终点的分层检验，同样是"层内比较、跨层加总"
- [CON-hr-non-collapsibility](CON-hr-non-collapsibility.md)：分层与不分层 HR 为什么不同
- [WF-stratified-cox-data](WF-stratified-cox-data.md)：分层 Cox 的数据准备与拟合前检查

## 出处

- Claude 对话（inbox: KM_log_rank_stratification.md；AI 生成，原始出处待补）
