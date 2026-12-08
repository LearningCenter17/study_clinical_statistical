---
id: TLF-forest-plot
title: "森林图（Forest Plot）：怎么看 CI 是否跨 1"
categories: [tlf, forest-plot, confidence-interval, hazard-ratio, log-scale, subgroup-analysis, r, ggplot2]
related: [CON-confidence-interval, CON-hazard-ratio, CON-odds-ratio, GOT-ni-hypothesis-direction]
sources: ["Claude 对话（inbox: CI_cross_1.md，附图 image.png）"]
status: draft
updated: 2026-12-08
---

> 出处待补：本卡内容来自 Claude 对话（inbox: CI_cross_1.md，附图 image.png），属 AI 生成内容，未引用原始文献。

## 一句话定义

森林图（forest plot）里，判断 CI 是否跨 1 就看**横线有没有碰到中间那条竖虚线**。

示意图（四种情形的解读见 [CON-confidence-interval](../inference/CON-confidence-interval.md#例hr-07795-ci-052114区间跨过-1)；图中"你的结果"即该例 HR 0.77，95% CI 0.52–1.14）：

![森林图示意：CI 是否跨过 HR = 1](../../images/forest-plot-ci-cross-1.png)

## 怎么读

看图时注意四点：

- **方块**是点估计，**横线**是 95% CI。横线碰到或穿过 HR = 1 的竖虚线，就是跨 1，对应 p > 0.05。
- 横轴用**对数刻度**。在对数刻度上 0.5 和 2 到 1 的距离相同，获益和有害是对称显示的。你那组 CI 在图上左长右短，原因也在这里：0.77 距 0.52 比距 1.14 近，但换算到 log 尺度后两边是对称的（原理见 [CON-hazard-ratio](tte/CON-hazard-ratio.md#为什么在-log-尺度上分析)）。
- 横线越长，估计越不精确。该例的横线最长，说明信息量不够，不是说明没效果。
- 正式的 TLF 里，方块大小通常按权重或事件数缩放，亚组分析的森林图也是同样的读法。

> 待核实（Claude）：上面第二点"左长右短"按原文收录，但与数字对不上。"你那组 CI"指 HR 0.77（0.52–1.14）。在普通（线性）刻度上，0.77 − 0.52 = 0.25，1.14 − 0.77 = 0.37，是**左短右长**；在对数刻度上（森林图通常用对数刻度，附图也是），ln 0.77 − ln 0.52 ≈ ln 1.14 − ln 0.77 ≈ 0.39，**两边等长**（附图中这条横线也是对称的）。所以"左长右短"在两种刻度下都不成立，可能是笔误。要表达的意思应当是：在普通刻度上看 CI 不对称，在对数刻度上对称。

## 实现

### R

R 里可以用 `forestploter`，也可以自己用 `ggplot2` 画：

```r
library(ggplot2)
df <- data.frame(lab = c("显著获益","你的结果","无差异","显著有害"),
                 hr = c(0.75,0.77,1.00,1.40),
                 lo = c(0.60,0.52,0.95,1.10),
                 hi = c(0.90,1.14,1.05,1.80))
ggplot(df, aes(hr, factor(lab, rev(lab)))) +
  geom_vline(xintercept = 1, linetype = "dashed") +
  geom_errorbarh(aes(xmin = lo, xmax = hi), height = 0) +
  geom_point(shape = 15, size = 3) +
  scale_x_log10(breaks = c(0.25, 0.5, 1, 2, 4)) +
  labs(x = "Hazard ratio (95% CI)", y = NULL) +
  theme_minimal()
```

> 补充（Claude）：在 R 4.5.2 + ggplot2 4.0.1 中实测可以出图，但会提示 `geom_errorbarh()` 在 ggplot2 4.0.0 起已弃用，建议改用 `geom_errorbar(aes(xmin = lo, xmax = hi), width = 0, orientation = "y")`。上面的代码保留材料原文。上方示意图是材料附带的图，不是这段代码的输出（附图另有 HR (95% CI) 文字列和"治疗组更好 / 对照组更好"标注）。

## 相关卡片

- [CON-confidence-interval](../inference/CON-confidence-interval.md)：CI 跨 1 的解读与四种情形
- [CON-hazard-ratio](tte/CON-hazard-ratio.md)：HR 的含义与 log 尺度
- [CON-odds-ratio](binary/CON-odds-ratio.md)：OR 同样以 1 为无效值
- [GOT-ni-hypothesis-direction](../design/GOT-ni-hypothesis-direction.md)：非劣效森林图要把 CI 和 Δ 画在一起

## 出处

- Claude 对话（inbox: CI_cross_1.md，附图 image.png；AI 生成，原始出处待补）
