---
id: CON-km-median
title: "KM 中位生存时间：定义、NR / NE 与边界情形、为什么不用均值、R / SAS 核对（Kaplan-Meier Median Survival Time）"
categories: [survival, kaplan-meier, median-survival, mos, mpfs, not-reached, censoring, confidence-interval, log-log, proc-lifetest, survfit, tlf]
related: [MTH-kaplan-meier, CON-survival-analysis-overview, CON-km-logrank-cox-example, CON-pfs-vs-os, CON-censoring, MTH-ci-construction, CON-confirmatory-methods-overview, CON-single-arm-oncology]
sources: ["Claude 对话（inbox: KM_median.md）"]
status: draft
updated: 2026-12-23
---

> 出处待补：本卡内容来自 Claude 对话（inbox: KM_median.md），属 AI 生成内容，未引用原始文献（如 Brookmeyer & Crowley 1982、SAS PROC LIFETEST 文档、R `survival` 包文档）。示例数值已由 Claude 在 R 4.5.2（survival 包）中复核。

## 一句话定义

**KM 中位数**（Kaplan-Meier 中位生存时间，median survival time，常写作 mOS / mPFS）：基于 Kaplan-Meier 估计的生存函数 Ŝ(t) **首次下降到 0.5（50%）或以下**时对应的时间点。

它回答的是：**"队列中一半受试者发生目标事件（如死亡、复发或进展）需要多长时间？"**

通俗类比：100 个人一起看一部长片，看谁先睡着；KM 中位数就是**刚好有一半人已经发生事件时，过了多久**。

## 正式定义

设 t₁ < t₂ < … < t_k 为观察到的事件时间点，KM 生存函数为（逐步相乘的手算过程见 [MTH-kaplan-meier](MTH-kaplan-meier.md)）：

$$
\hat{S}(t) = \prod_{t_i \le t} \left(1 - \frac{d_i}{n_i}\right)
$$

其中 dᵢ 为时刻 tᵢ 的事件数，nᵢ 为紧接该时刻前的风险集（at-risk）人数。中位生存时间通常定义为：

$$
\hat{t}_{0.5} = \inf \{ t : \hat{S}(t) \le 0.5 \}
$$

部分软件或讲义中也常见"插值法"或"阶梯左端点"约定，但临床报告与主流统计包默认按阶梯函数取值；当曲线恰好在某事件点**等于 0.5** 时，不同实现对边界的处理可能略有差异，需结合 SAP 约定核对。

### 为什么叫"KM"中位数

它不是把所有人的时间排个队、简单取中间那个数，而是**按时间段一步步算存活率**（KM 阶梯曲线）：

1. 谁中途退出或随访结束（删失），就从后面的"还在场的人数"里移走，不猜他后来会不会出事（删失见 [CON-censoring](CON-censoring.md)）。
2. 每当有人发生事件，存活率就往下掉一截。
3. 曲线**第一次掉到 50% 或更低**对应的时间，就是 KM 中位数。

## 边界情形与报告方式

| 情形 | 现象 | 常见报告方式 |
| --- | --- | --- |
| **正常跨越** | Ŝ(t) 从大于 0.5 降至小于或等于 0.5 | 取对应时间点（如 14.2 months） |
| **未达到（NR / NE）** | 随访结束时 Ŝ(t) 始终大于 0.5 | 记为 **NR**（not reached）或 **NE**（not estimable） |
| **刚好等于 0.5** | 某事件点后 Ŝ(t) = 0.5 | 按阶梯定义取该点，需注意与 SAS / R `survfit` 默认规则一致 |
| **尾部删失影响** | 末段大量删失导致曲线提前停在 0.5 附近 | 结合风险集人数（number at risk）与置信区间解读，警惕估计不稳健 |

NR 的通俗说法：随访到头了，存活率还剩 60% 多，连一半都没掉下去，所以"还没算出来"。

> 整理记录（2026-12-23）：材料"尾部删失影响"一行原文为"警惕过拟合/不稳健"，"过拟合"一词在此处含义不明，正文只保留"不稳健"。

> 补充（Claude）："刚好等于 0.5"的实测（R 4.5.2）：用下一节的 10 人例子（事件 3、5、7、9、11，其余 5 人 12 个月删失），Ŝ 在 11 个月恰好降到 0.5 后一直平到随访结束。
>
> - `print(survfit(...))` 报告 median = **11**；
> - `quantile(fit, 0.5)` 报告 **11.5**（11 与末次随访 12 的中点）；
> - 若再加 1 人在 14 个月发生事件、其余不变，`print` 报告 **12.5**（11 与下一个事件 14 的中点）。
>
> 也就是说 R 在 Ŝ 恰好平在 0.5 时取"中点"约定，且 `print` 与 `quantile` 在曲线末端的处理不同。SAS LIFETEST 的分位数公式据我所知也是取 inf{Ŝ(t) < 0.5} 与 inf{Ŝ(t) ≤ 0.5} 的中点。两者都与本卡的 inf{Ŝ(t) ≤ 0.5}（结果为 11）不同。待 Li 对照 SAS 文档核实。

## 为什么用中位数而不是均值

例子：10 个人参加随访，第 12 个月研究结束。

- 5 人已经复发（时间分别是 3、5、7、9、11 个月）；
- 另外 5 人还没复发但研究结束了，只能算"至少撑了 12 个月"。

这时没法直接算"平均复发时间"，因为那 5 个人**真实结局还没发生**。KM 中位数则顺着时间往下走，看生存比例什么时候跌破一半，直接报出那个时间点；哪怕后面还有人没出结果，也不卡壳。

原因归纳：

1. **右删失（right censoring）普遍存在**：部分受试者失访或研究结束时仍未发生事件，算术平均生存时间在没有参数外推时往往无法直接计算或严重偏倚。
2. **分布高度偏态**：生存时间通常右偏且方差大，中位数对极长生存者的敏感度远低于均值。
3. **可与置信区间并列**：通常搭配 Greenwood 方差或对数-对数（log-log）变换给出 95% CI。

> 补充（Claude）：需要"均值"类指标时，常用限制性平均生存时间（RMST，曲线下到某个截断时间的面积），见 [CON-survival-analysis-overview](CON-survival-analysis-overview.md)。

## 中位数 CI 的默认变换：⚠ 存在分歧

- **本材料**：SAS `LIFETEST` / R `survival::survfit` 默认多采用 log-log 区间。
- **本知识库已有卡片**（[CON-confirmatory-methods-overview](../CON-confirmatory-methods-overview.md)、[CON-survival-analysis-overview](CON-survival-analysis-overview.md#6-落到临床编程上)、[MTH-kaplan-meier](MTH-kaplan-meier.md)）：SAS `PROC LIFETEST` 默认 `CONFTYPE=LOGLOG`，R `survfit()` 默认 `conf.type = "log"`，对齐时要在 R 里指定 `conf.type = "log-log"`。

> 数值复核（Claude，R 4.5.2）：`survfit()` 返回对象的 `conf.type` 为 `"log"`，与已有卡片一致。上面 10 人例子中位数的 95% CI：默认（log）为 7 至 NA，指定 `conf.type = "log-log"` 后为 3 至 NA。SAS 默认值未在本机验证。待 Li 核实。

中位数 CI 的构造方法（Brookmeyer-Crowley）见 [MTH-ci-construction](../../inference/MTH-ci-construction.md)。

## R / SAS 中的核对

- **R（`survival`）**：`fit <- survfit(Surv(time, status) ~ group, data = df)`，用 `quantile(fit, probs = 0.5)` 或 `print(fit)` 查看 `median` 与 `0.95LCL` / `0.95UCL`。
- **SAS（`LIFETEST`）**：`PROC LIFETEST` 的 **Quartiles** 表中 50% 分位数即为 KM 中位数；注意核对 `CONFTYPE`、ties 与删失处理是否与 SAP 一致。

```r
library(survival)
time   <- c(3, 5, 7, 9, 11, rep(12, 5))
status <- c(rep(1, 5), rep(0, 5))
fit <- survfit(Surv(time, status) ~ 1)
print(fit)                                     # median 11, 0.95LCL 7, 0.95UCL NA
quantile(fit, probs = 0.5)                     # 11.5（见上文"刚好等于 0.5"）
print(survfit(Surv(time, status) ~ 1, conf.type = "log-log"))   # CI 3 至 NA
```

> 整理记录（2026-12-23）：材料原文写 `CONftype`，SAS 选项名为 `CONFTYPE=`，此处改正拼写。

## 怎么解读与报告

- **mOS / mPFS**：中位总生存期 / 中位无进展生存期，本质都是 KM 中位数，只是"事件"的定义不同（死亡 vs 疾病进展或死亡，见 [CON-pfs-vs-os](CON-pfs-vs-os.md)）。
- **两组对比**：A 组 14 个月、B 组 9 个月，直觉上 A 组把"一半人出事"的时间往后拖了 5 个月；但光看中位数不够，还得看曲线尾巴是不是早早断了、置信区间宽不宽。

> 补充（Claude）：两组中位数之差不是正式的检验或效应量；两组比较仍看 log-rank P 值与 Cox HR，三者一起报告的形式见 [CON-km-logrank-cox-example](CON-km-logrank-cox-example.md)。

## 相关卡片

- [MTH-kaplan-meier](MTH-kaplan-meier.md)：KM 逐步手算、在险集、从曲线上读什么
- [CON-km-logrank-cox-example](CON-km-logrank-cox-example.md)：中位 NR 与 6 个月的算例
- [MTH-ci-construction](../../inference/MTH-ci-construction.md)：中位生存期 CI 的构造方法
- [CON-pfs-vs-os](CON-pfs-vs-os.md)：mPFS 与 mOS
- [CON-censoring](CON-censoring.md)：删失的定义与原因

## 出处

- Claude 对话（inbox: KM_median.md），出处待补
