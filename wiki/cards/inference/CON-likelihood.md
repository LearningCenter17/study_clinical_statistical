---
id: CON-likelihood
title: "似然与最大似然估计（Likelihood and Maximum Likelihood Estimation）"
categories: [inference, likelihood, mle, log-likelihood, likelihood-ratio, score, fisher-information, bayesian, estimation]
related: [CON-survival-analysis-overview, CON-regression, MTH-GLMM, CON-subgroup-analysis, CON-credible-interval, CON-test-statistic, CON-chi-square-distribution, CON-logrank-vs-cox]
sources: ["Claude 对话（inbox: Likelihood.md）"]
status: draft
updated: 2026-12-16
---

> 出处待补：本卡内容来自 Claude 对话（inbox: Likelihood.md），属 AI 生成内容，未引用原始文献。示例数值已由 Claude 在 R 4.5.2 中复核。

## 一句话定义

似然理论（likelihood theory）的核心思想：**数据已经到手了，反推哪个"参数 / 假设"最有可能把这批数据生出来。**

它和日常习惯的"概率"刚好是**倒着看**的：

| | 已知 | 未知 | 方向 | 例子 |
|---|---|---|---|---|
| 概率（probability） | 参数固定 | 数据 | 因 → 果 | 假设硬币正面概率 p = 0.5，扔 10 次出现 7 次正面的概率有多大？ |
| 似然（likelihood） | 数据已发生 | 参数 | 果 → 因 | 扔 10 次出现了 7 次正面，p = 0.7 还是 p = 0.5 更合理？ |

> 补充（Claude）：硬币例子的数值：L(p = 0.7) = C(10, 7) × 0.7⁷ × 0.3³ = 0.267，L(p = 0.5) = 0.117，所以数据更支持 p = 0.7。

## 例子：猜暗箱里的球

不透明的箱子里有 10 个球，只有红球和蓝球，红球占比 θ 未知。有放回地摸 5 次，摸出 **4 红 1 蓝**。

- 如果箱子里是 **8 红 2 蓝**（θ = 0.8），摸出"5 次 4 红"的几率比较高；
- 如果是 **2 红 8 蓝**（θ = 0.2），这个几率就极低。

**似然函数 L(θ)** 做的事，就是把每一个可能的 θ（从 0 到 1）都算一遍："如果真实情况是这个 θ，出现眼前这批数据的可能性是多少？"把这些可能性连成一条曲线，**曲线最高点对应的 θ** 就是最"靠谱"的估计，即**最大似然估计（MLE，maximum likelihood estimation）**。

> 补充（Claude）：L(θ) = C(5, 4) θ⁴ (1 − θ)。L(0.8) = 0.4096，L(0.2) = 0.0064，相差 64 倍；最高点在 θ̂ = 4/5 = 0.8，即样本比例。L(θ) 在 0–1 上的积分是 1/6，不等于 1，正好说明下一节"似然不是参数的概率分布"。
>
> ```r
> L <- function(theta) dbinom(4, size = 5, prob = theta)
> L(c(0.8, 0.2))                                   # 0.4096 0.0064
> optimize(L, c(0, 1), maximum = TRUE)$maximum     # 0.8
> integrate(L, 0, 1)$value                         # 0.1667，不是 1
> curve(L, 0, 1, xlab = expression(theta), ylab = "L(theta)")
> ```

## 核心概念

- **似然函数（likelihood function）**：把"看到当前数据的概率"看作未知参数的函数。似然不是参数的概率分布，不同参数下的似然值加起来也不一定等于 1。
- **最大似然估计（MLE）**：找让似然函数达到最大的参数值。连乘容易下溢、求导麻烦，实际计算时通常先取自然对数变成加法，再求导找最大值，即**对数似然（log-likelihood）**。
- **似然比（likelihood ratio）**：拿两个假设比一比，比如"模型 A（简单模型）"和"模型 B（复杂模型）"，看数据在哪个假设下更容易出现。如果复杂模型并没有让似然显著变大，就说明没必要加那么多参数（和 AIC / BIC 等模型选择思路一脉相承）。
- **得分函数与费雪信息（score function & Fisher information）**：
    - 似然曲线在某一点的**斜率**（导数）叫**得分**，斜率为 0 的地方往往就是极值点；
    - 曲线最高点附近**有多尖锐 / 弯曲**，反映对参数估计的把握有多大：越尖锐，数据提供的信息越足，估计越准。

> 补充（Claude）：这几个概念在临床试验输出里的落点（待 Li 核实）：
>
> - **似然比检验（LRT）**：统计量 = 2 × (复杂模型对数似然 − 简单模型对数似然)，H₀ 下近似服从 χ² 分布，自由度 = 两模型参数个数之差（[卡方分布](CON-chi-square-distribution.md)）。亚组交互检验就是一例，见 [CON-subgroup-analysis](../methods/CON-subgroup-analysis.md)。SAS 输出里的 −2 Log L、AIC、BIC 都由对数似然算出。
> - **费雪信息与 SE**：MLE 的方差 ≈ 1 / 费雪信息，曲线越尖、信息越大、SE 越小。二项比例的费雪信息为 n / [θ(1 − θ)]，倒数开方正是熟悉的 SE = √[θ(1 − θ)/n]。
> - **三种检验**：同一个似然曲线可以派生出 Wald 检验（看估计值离 H₀ 多远，用 SE 标准化）、score 检验（看 H₀ 处的斜率）和似然比检验（看两处高度差）。Cox 模型的 `summary()` 同时给出这三种，见 [CON-logrank-vs-cox](../methods/tte/CON-logrank-vs-cox.md)；只有一个组别协变量时，log-rank 检验就是 Cox 模型的 score 检验（结点的影响见同一卡片）。

## 为什么重要

现代统计学、机器学习、生物统计和临床试验里，很多方法底层都在用似然：

1. **回归与分类**：逻辑回归（logistic regression）本质上就是在最大化观测标签的对数似然（回归家族见 [CON-regression](../methods/CON-regression.md)）。
2. **生存分析与统计建模**：参数生存模型、广义线性模型、混合效应模型等，参数拟合几乎都离不开似然。删失数据怎么写进似然，见 [CON-survival-analysis-overview](../methods/tte/CON-survival-analysis-overview.md)；GLMM 的似然近似见 [MTH-GLMM](../methods/MTH-GLMM.md)。
3. **贝叶斯统计的桥梁**：贝叶斯公式里，`后验 ∝ 先验 × 似然`。似然正是把新数据注入原有先验认知的核心引擎（先验与后验见 [CON-credible-interval](CON-credible-interval.md)）。

## 常见坑

- **似然 ≠ 参数的概率**：p = 0.8 的似然比 p = 0.5 高，不代表"真实参数是 0.8 的概率有 80%"；它只代表在 p = 0.8 的假设下，当前数据更容易出现。
- **样本太小时容易"过度顺从数据"**：只扔 2 次硬币都是正面，MLE 会告诉你"正面概率是 100%"。这很符合眼前的小样本，但现实中往往太极端，所以实践中常需要结合领域常识、正则化或先验信息来稳住估计。

> 补充（Claude）：临床试验中的对应现象是 logistic 回归的**完全分离**（某组应答率 0% 或 100%），MLE 发散到无穷、SE 极大；常用 Firth 惩罚似然处理。待 Li 核实。

## 相关卡片

- [CON-survival-analysis-overview](../methods/tte/CON-survival-analysis-overview.md)：删失者和事件者在似然里各贡献什么
- [CON-subgroup-analysis](../methods/CON-subgroup-analysis.md)：交互作用的似然比检验
- [MTH-GLMM](../methods/MTH-GLMM.md)：GLMM 的似然没有闭式解，需要数值近似
- [CON-credible-interval](CON-credible-interval.md)：先验、后验与贝叶斯区间
- [CON-chi-square-distribution](CON-chi-square-distribution.md)：似然比统计量的参考分布

## 出处

- Claude 对话（inbox: Likelihood.md），出处待补
