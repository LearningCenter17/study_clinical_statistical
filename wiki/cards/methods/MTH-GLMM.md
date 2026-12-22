---
id: MTH-GLMM
title: "广义线性混合模型（GLMM, Generalized Linear Mixed Model）"
categories: [glmm, mixed-model, random-effects, glm, logistic-regression, repeated-measures, binary-endpoint, count-endpoint, conditional-effect, marginal-effect, gee, estimand, lme4, glimmix, r, sas]
related: [MTH-MMRM, CON-regression, CON-odds-ratio, CON-hr-non-collapsibility, CON-estimand, CON-missing-data, CON-sensitivity-analysis, CON-response-rate, MTH-CMH, CON-covariate, CON-confirmatory-methods-overview, CON-likelihood]
sources: ["Claude 对话（inbox: GLMM.md）"]
status: draft
updated: 2026-12-11
---

> 出处待补：本卡内容来自 Claude 对话（inbox: GLMM.md），属 AI 生成内容，未引用原始文献。建议对照 lme4 文档（Bates et al., J Stat Softw 2015）、SAS PROC GLIMMIX 文档。

## 一句话定义

**广义线性混合模型（GLMM）是两种模型的结合：GLM 能处理非正态的结局变量，混合模型能处理数据之间的相关性。**

| 模型 | 能做什么 | 做不到什么 |
|---|---|---|
| **GLM**（广义线性模型，如 logistic、Poisson 回归） | 结局可以是二分类、计数等非正态数据 | 默认每个观测相互独立 |
| **LMM**（线性混合模型，如 [MMRM](continuous/MTH-MMRM.md)、随机截距模型） | 能处理重复测量、中心聚集等相关数据 | 结局需要是连续变量且近似正态 |
| **GLMM** | 两样都能处理 | — |

回归模型的一般概念见 [CON-regression](CON-regression.md)。

## 模型结构

$$
g\big(E[Y_{ij} \mid b_i]\big) = X_{ij}\beta + Z_{ij} b_i, \quad b_i \sim N(0, G)
$$

- **g(·)**：连接函数。二分类用 logit，计数用 log。
- **Xβ**：固定效应，即关心的处理组、访视、基线协变量等。
- **Z bᵢ**：随机效应，表示受试者或中心层面的个体差异。同一个受试者的多次观测共享同一个 bᵢ，相关性就是这样体现出来的。

> 补充（Claude）：下标 i 表示受试者（或中心），j 表示该受试者的第 j 次观测；G 是随机效应的协方差矩阵。

## 临床试验里的典型用法

- **重复测量的二分类终点**：如关节炎试验里每次访视的 ACR20 应答（是 / 否）。同一受试者的多次结果相关，所以加受试者随机截距（应答终点见 [CON-response-rate](binary/CON-response-rate.md)）。
- **多中心试验**：把中心作为随机效应，不作为固定效应。
- **计数终点**：如发作次数、病灶数，用 Poisson 或负二项分布再加随机效应。

## 条件效应 vs 边际效应

GLMM 给出的 OR 是**条件效应**（subject-specific）：对同一个受试者来说处理的效应是多少。GEE 给出的是**边际效应**（population-averaged）：整个人群平均下来的效应。

在 logistic 模型里，随机效应方差越大，条件 OR 离边际 OR 越远，条件 OR 的数值也越大。

监管机构关注的通常是人群层面的处理效应（这也和 ICH E9(R1) 的 estimand 框架有关，见 [CON-estimand](../estimand/CON-estimand.md)），所以二分类主分析常用 GEE 或标准化 / g-computation。GLMM 更多用作敏感性分析，或在需要个体层面解释时使用。

> 数值复核（Claude，R 4.5.2 + lme4）：模拟 1000 名受试者、每人 4 次二分类观测，真实条件 log OR = 1（OR 2.72），随机截距 SD = 2。`glmer` 估计的条件 OR = 2.58；忽略相关性的普通 `glm`（点估计等于独立工作相关的 GEE）给出的边际 OR = 1.83。常用近似：边际 β ≈ 条件 β / √(1 + 0.346σ²)（Zeger et al., Biometrics 1988），此例约 1.91，与模拟一致。近似公式出处待 Li 核实。
>
> 补充（Claude）：这和 HR 的"不可压缩性"是同一类现象——OR 在加入预后因素（这里是随机效应）后会离 1 更远，见 [CON-hr-non-collapsibility](tte/CON-hr-non-collapsibility.md) 和 [CON-odds-ratio](binary/CON-odds-ratio.md)。

## 实现

### R

```r
library(lme4)

# 重复测量二分类终点：受试者随机截距
fit <- glmer(
  RESP ~ TRT01P * AVISIT + BASE + STRATA + (1 | USUBJID),
  data   = adeff,
  family = binomial(link = "logit")
)
summary(fit)
exp(fixef(fit))   # 条件 OR
```

> 补充（Claude）：`exp(fixef(fit))` 对所有固定效应取指数；模型含 `TRT01P * AVISIT` 交互时，`TRT01P` 的主效应系数只是参考访视下的处理 OR，各访视的处理 OR 需要结合交互项计算（如用 emmeans）。

### SAS

对应 `PROC GLIMMIX`，用 `RANDOM intercept / SUBJECT=USUBJID` 指定随机效应。

## 常见坑

- **估计方法**：GLMM 没有闭式似然，需要数值近似，如 Laplace 近似、自适应高斯积分（AGQ）或 PQL。不同方法的结果可能有差异，SAP 里最好写明用哪一种。
- **收敛**：随机效应结构复杂或样本量小时，容易出现收敛警告或奇异拟合。
- **缺失数据**：GLMM 基于似然，在 MAR 假设下能利用不完整的数据，这一点比 GEE 好（GEE 需要 MCAR，或者要加 IPW 才能放宽）。缺失机制见 [CON-missing-data](../missing-data/CON-missing-data.md)。

> 补充（Claude）：lme4 `glmer` 默认用 Laplace 近似（`nAGQ = 1`），只有单个标量随机效应时可设 `nAGQ > 1` 用 AGQ；SAS GLIMMIX 默认是伪似然法（`METHOD=RSPL`，属 PQL 一类），要用 `METHOD=LAPLACE` 或 `METHOD=QUAD` 才是基于真实似然的近似。所以 R 和 SAS 默认设置下结果可能对不上。另外 GLIMMIX 的伪似然法不是真实似然，"MAR 下有效"的性质是否同样成立需另作判断。待 Li 对照文档核实。

## 相关卡片

- [MTH-MMRM](continuous/MTH-MMRM.md)：连续终点重复测量的混合模型
- [CON-odds-ratio](binary/CON-odds-ratio.md)：OR 的含义
- [CON-hr-non-collapsibility](tte/CON-hr-non-collapsibility.md)：条件效应与边际效应的不可压缩性
- [CON-estimand](../estimand/CON-estimand.md)：人群层面的处理效应
- [CON-missing-data](../missing-data/CON-missing-data.md)：MAR 与 MCAR

## 出处

- Claude 对话（inbox: GLMM.md；AI 生成，原始出处待补）
- 建议对照：Bates et al.（J Stat Softw 2015, lme4）；SAS/STAT PROC GLIMMIX 文档；Zeger, Liang & Albert（Biometrics 1988）
