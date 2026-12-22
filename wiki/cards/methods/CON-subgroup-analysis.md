---
id: CON-subgroup-analysis
title: "亚组分析与交互作用检验（Subgroup Analysis, Treatment-by-Subgroup Interaction）"
categories: [subgroup-analysis, interaction, treatment-by-subgroup, forest-plot, logistic-regression, likelihood-ratio-test, multiplicity, exploratory, r, tern]
related: [TLF-forest-plot, MTH-breslow-day, CON-prognostic-factor, CON-stratified-randomization, MTH-CMH, CON-type-I-II-error, CON-confidence-interval, CON-orr, CON-sensitivity-analysis, CON-sample-size-power, CON-likelihood]
sources: ["Claude 对话（inbox: Subgroup_Forest_Plot.md）"]
status: draft
updated: 2026-12-09
---

> 出处待补：本卡内容来自 Claude 对话（inbox: Subgroup_Forest_Plot.md），属 AI 生成内容，未引用原始文献。

## 一句话定义

亚组分析要回答的问题是：**治疗效果在不同人群里是否一致？**

- **森林图**把这个问题画出来，图的组成和读法见 [TLF-forest-plot](TLF-forest-plot.md#亚组森林图subgroup-forest-plot)。
- **交互作用检验**给它一个统计判断。

## 交互作用检验（Treatment-by-Subgroup Interaction Test）

它检验的不是"亚组内治疗有没有效"，而是**"治疗效应在各亚组之间是否不同"**。

以二分类终点（如 ORR、ACR20）为例，拟合 logistic 模型：

$$
\operatorname{logit}(p) = \beta_0 + \beta_1\,\text{TRT} + \beta_2\,\text{SUBGRP} + \beta_3\,\text{TRT}\times\text{SUBGRP}
$$

- **β₃ 是交互项**。H₀: β₃ = 0，即各亚组的治疗 OR 相同。
- 亚组有 k 个水平时，交互项有 k − 1 个参数，用**似然比检验（LRT）或 Wald 检验**，自由度为 k − 1。
- 生存终点换成 Cox 模型，连续终点换成 ANCOVA，思路一样。
- 模型里通常还保留其他协变量或分层因子，以 SAP 为准。

### 两类交互

| 类型 | 含义 | 怎么对待 |
|---|---|---|
| 定量交互（quantitative） | 效应方向一致，只是大小不同 | 比较常见，一般问题不大 |
| 定性交互（qualitative） | 某个亚组的效应方向反了：一边获益、一边受害 | 需要认真对待的信号 |

同一组概念在分层 CMH 的语境下（Breslow-Day 检验各层 OR 是否同质）见 [MTH-breslow-day](binary/MTH-breslow-day.md)。从因素的角度看，亚组间效应不同的因素就是预测因素，见 [CON-prognostic-factor](../design/CON-prognostic-factor.md)。

## 常见坑

1. **功效很低**：交互检验需要的样本量大约是主效应的 4 倍，所以交互 P 不显著不能证明"效应一致"。
2. **多重性**：亚组切得越多，越容易靠运气碰出一个 P < 0.05。很多 SAP 会注明亚组分析是探索性的，不做多重校正，也不下确证性结论（I 类错误膨胀见 [CON-type-I-II-error](../inference/CON-type-I-II-error.md)）。
3. **不能拿两个亚组内的 P 值互相比较**："男性 P = 0.01、女性 P = 0.20，所以只对男性有效"是经典错误，要看的是交互 P。
4. **按分层因子定义的亚组**：在这个亚组内做分层分析时，要把该分层因子从分层变量里去掉，否则每层只有一个水平。例：按 X 光分层做亚组时，亚组内的 CMH 只按 prior biologic 分层（CMH 见 [MTH-CMH](binary/MTH-CMH.md)，分层因素见 [CON-stratified-randomization](../design/CON-stratified-randomization.md)）。
5. **连续变量的切点**：如年龄按 65 岁切，切点要在 SAP 里预先规定，不能看了数据再选。
6. **样本太少的亚组**：某臂事件数为 0 时 OR 估计不出来。SAP 一般会规定最小 n，或者这种情况只报描述性统计。

> 补充（Claude）：第 1 条"约 4 倍"的说法常引自 Brookes et al.（J Clin Epidemiol 2004）的模拟研究，前提是交互效应与主效应大小相同；交互效应更小时需要的样本量更多。待 Li 核实原文。

## R 实现

### NEST / tern

用 NEST 生态（rtables 这一套）时，**tern** 包里有现成函数：

| 用途 | 函数 |
|---|---|
| 二分类终点 | `extract_rsp_subgroups()` → `tabulate_rsp_subgroups()` → `g_forest()` |
| 生存终点 | `extract_survival_subgroups()` → `tabulate_survival_subgroups()` → `g_forest()` |
| 交互 P 值 | `extract_rsp_biomarkers()` 这类函数，或自己用 `glm()` 做 LRT（见下） |

> 补充（Claude）：本机 R 4.5.2 未安装 tern，上面的函数名和调用顺序未实测。据 Claude 了解，`extract_rsp_biomarkers()` 主要用于估计各生物标志物（多为连续变量）的效应，未必直接给出 treatment × subgroup 交互 P 值，待 Li 查 tern 文档核实。

### glm 做 LRT

拟合有交互项和没有交互项的两个模型，再比较：

```r
m0 <- glm(y ~ trt + sg, family = binomial)   # 无交互
m1 <- glm(y ~ trt * sg, family = binomial)   # 有交互（trt + sg + trt:sg）
anova(m0, m1, test = "LRT")
```

> 数值复核（Claude，R 4.5.2）：用模拟数据（n = 400，亚组 3 个水平）运行上面的代码，输出 Df = 2，即自由度 k − 1 = 2，与上文一致。

### 其他画图方式

不用 tern 时，可以用 `forestploter`、`forestplot`，或直接用 ggplot2 的 `geom_pointrange()` 加 `scale_x_log10()` 自己画（ggplot2 画森林图的示例代码见 [TLF-forest-plot](TLF-forest-plot.md#r)）。

## 相关卡片

- [TLF-forest-plot](TLF-forest-plot.md)：亚组森林图的组成与读法
- [MTH-breslow-day](binary/MTH-breslow-day.md)：分层分析中的同质性检验、量的 vs 质的交互
- [CON-prognostic-factor](../design/CON-prognostic-factor.md)：预后因素 vs 预测因素（交互作用）
- [CON-confidence-interval](../inference/CON-confidence-interval.md)：CI 跨 1 的解读

## 出处

- Claude 对话（inbox: Subgroup_Forest_Plot.md；AI 生成，原始出处待补）
- 建议对照：EMA Guideline on the investigation of subgroups in confirmatory clinical trials（2019）；ICH E9；Brookes et al., J Clin Epidemiol 2004
