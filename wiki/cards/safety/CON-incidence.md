---
id: CON-incidence
title: "发生率：累积发生率、人时发生率、患病率、事件率与 EAIR，及 Grade ≥ 3 AE 发生率（Incidence）"
categories: [safety, incidence, cumulative-incidence, incidence-rate, person-time, prevalence, event-rate, eair, adverse-event, adae, ctcae, tlf, epidemiology]
related: [CON-ae-severity-asev, CON-analysis-sets, CON-response-rate, CON-survival-analysis-overview, CON-ordinal-data, CON-meddra-hierarchy, CON-sae-criteria]
sources: ["Claude 对话（inbox: incidence.md）"]
status: draft
updated: 2026-12-22
---

> 出处待补：本卡内容来自 Claude 对话（inbox: incidence.md），属 AI 生成内容，未引用原始文献（如 ICH E3、FDA 安全性汇总相关指南）。

## 一句话定义

**incidence（发生率 / 发病率）**：在流行病学和临床试验中，衡量**特定时间窗口内**、处于风险的人群中**新发**某事件（疾病、不良事件或终点）的频率。核心关键词是**"新发"**和**"时间窗"**。

## 两种核心表达形式

**1. 累积发生率 / 发生比例（cumulative incidence / incidence proportion）**

$$
\text{累积发生率} = \frac{\text{观察期内新发事件的人数}}{\text{期初处于风险且无该事件的人群总数}}
$$

- 取值范围通常为 0 到 1（或 0%–100%），依赖固定的随访周期（如 1 年、24 周或整个治疗期）。

**2. 发生率密度 / 人时发生率（incidence rate / person-time rate）**

$$
\text{IR} = \frac{\text{观察期内新发事件数（或首发事件人数）}}{\text{各受试者累计风险人时（person-time at risk）}}
$$

- 常见单位如 per 100 person-years；当各组暴露时长差异明显时，比单纯百分比更具可比性。

> 整理记录（2026-12-22）：材料把累积发生率缩写为 CI，本卡公式里改写为中文名，以免与置信区间（confidence interval，CI）混淆。
>
> 补充（Claude）：一个说明"为什么暴露时长不同要用人时"的假想例子：两组各 100 人、各有 10 人发生某 AE，比例都是 10%；但 A 组因提前停药累计只有 50 人年，B 组有 100 人年，人时发生率分别为 20 和 10 per 100 person-years。只看百分比会掩盖 A 组单位时间风险更高。
>
> 补充（Claude）：生存分析里的**累积发生率函数（CIF）**是另一回事：它是随时间变化的曲线，用于存在竞争风险时估计"到时间 t 为止发生事件的概率"，见 [CON-survival-analysis-overview](../methods/tte/CON-survival-analysis-overview.md)。本卡的"累积发生率"是固定观察期内的简单比例，有删失或竞争风险时两者不相等。待 Li 核实。

## 易混概念对比

| 指标 | 核心含义 | 典型应用场景 |
| --- | --- | --- |
| **incidence** | 观察期内**新发**事件的速度或比例 | 病因推断、AE 汇总、临床终点评估 |
| **prevalence** | 某一时点或时期内**现存**病例占比 | 疾病负担、资源配置、基线患病水平 |
| **event rate（事件率）** | 单位时间内发生的总事件次数（含复发 / 多次） | 反复发作类指标（如住院次数、多次 AE） |
| **EAIR（暴露校正发生率）** | 按实际暴露时长调整后的发生率 | 跨臂暴露时间不对称的肿瘤 / 长期安全性分析 |

> 补充（Claude）：EAIR 常写作 exposure-adjusted incidence rate，通常分子是"发生过该事件的受试者数"（每人只计一次），分母是暴露时间：常见做法是算到首次事件发生时为止，未发生者算到暴露结束。与之相对，exposure-adjusted event rate（EAER）分子计所有事件次数，对应上表的 event rate。分母截止规则各项目 SAP 不尽相同，以 SAP 为准。待 Li 核实。

## 临床编程与统计中的落地

- **分子去重**：在 `ADAE` 汇总表中，若按受试者统计发生率，同一受试者出现多次事件只计入分子 1 次（常按最大严重程度分级归类，取最严重一条的做法见 [CON-ae-severity-asev](../cdisc/CON-ae-severity-asev.md)）。
- **分母界定**：通常为安全性分析集（safety population，如 ≥ 1 次给药，见 [CON-analysis-sets](../estimand/CON-analysis-sets.md)）；若存在竞争风险或提前删失，需明确风险集排除规则。

> 补充（Claude）：发生比例的置信区间与应答率的算法相同，见 [CON-response-rate](../methods/binary/CON-response-rate.md)。

## 例子：Grade ≥ 3 AE 发生率

"Incidence of Grade ≥ 3 events" 指：**试验期间发生过至少一次 3 级或以上（重度或更严重）不良事件的患者百分比**，即衡量有多少患者经历了严重及以上的不良事件。

- Grade 3：重度（severe）
- Grade 4：危及生命（life-threatening）
- Grade 5：死亡（death）

$$
\frac{\text{发生 Grade} \geq 3 \text{ 事件的患者数}}{\text{患者总数}} \times 100\%
$$

每位患者只计一次，即使发生了多次 Grade ≥ 3 事件。

> 补充（Claude）：分级按 CTCAE（SDTM 变量 `AETOXGR`），Grade 1 = 轻度、Grade 2 = 中度；CTCAE 分级是有序分类数据，见 [CON-ordinal-data](../methods/ordinal/CON-ordinal-data.md)。这里的"severe"是严重程度（severity），与 SAE 的"严重性"（seriousness）不是一回事：Grade 3 不一定是 SAE，SAE 也不一定 ≥ Grade 3，见 [CON-ae-severity-asev](../cdisc/CON-ae-severity-asev.md) 和 [CON-sae-criteria](../cdisc/CON-sae-criteria.md)。材料公式的分母写作"患者总数"，实际一般指安全性分析集。

## 相关卡片

- [CON-ae-severity-asev](../cdisc/CON-ae-severity-asev.md)：按最严重程度汇总、severity ≠ seriousness
- [CON-analysis-sets](../estimand/CON-analysis-sets.md)：安全性分析集
- [CON-response-rate](../methods/binary/CON-response-rate.md)：比例及其 CI 的算法（AE 发生率同理）
- [CON-survival-analysis-overview](../methods/tte/CON-survival-analysis-overview.md)：竞争风险与累积发生率函数（CIF）
- [CON-meddra-hierarchy](../cdisc/CON-meddra-hierarchy.md)：按 SOC / PT 汇总 AE

## 出处

- Claude 对话（inbox: incidence.md），出处待补
