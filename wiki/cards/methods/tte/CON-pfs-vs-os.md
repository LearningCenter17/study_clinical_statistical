---
id: CON-pfs-vs-os
title: "PFS 与 OS：肿瘤试验的两个生存终点及 PFS 获益未转化为 OS（Progression-Free Survival vs Overall Survival）"
categories: [oncology, survival, time-to-event, pfs, os, endpoint, kaplan-meier, censoring, informative-censoring, subsequent-therapy, crossover, bicr, pseudoprogression, recist, post-progression-survival, toxicity, power, benefit-risk]
related: [CON-survival-analysis-overview, CON-censoring, MTH-kaplan-meier, CON-hazard-ratio, CON-orr, CON-estimand, CON-sensitivity-analysis, CON-ci-width, CON-type-I-II-error, CON-p-value, CON-single-arm-oncology, CON-km-median]
sources: ["Claude 对话（inbox: PFS.md）", "Claude 对话（inbox: PFS_OS.md）"]
status: draft
updated: 2026-12-11
---

> 出处待补：本卡内容来自 Claude 对话（inbox: PFS.md；"PFS 获益而 OS 无差异"一节来自 PFS_OS.md），属 AI 生成内容，未引用原始文献。建议对照 FDA Guidance "Clinical Trial Endpoints for the Approval of Cancer Drugs and Biologics"（2018）。

## 一句话定义

- **OS（总生存期）**：随机化至任何原因死亡。衡量临床获益的"金标准"，但周期长、易受后续治疗干扰。
- **PFS（无进展生存期）**：随机化至首次影像学 / 临床进展或全因死亡（先发生者为准）。从"开始恶化 / 进展"这一更早的事件节点切入，能更快、更直接地反映试验药物对肿瘤的控制能力。

两者都用 Kaplan-Meier 曲线展示（KM 方法见 [MTH-kaplan-meier](MTH-kaplan-meier.md)）：OS 看"活得久不久"，PFS 看"病情稳不稳"。

## 为什么要看 PFS

| 原因 | 说明 |
|---|---|
| 缩短随访与研发周期 | 晚期实体瘤或惰性肿瘤的 OS 可能要数年才能积累足够事件数。PFS 的事件出现更早，有助于更快完成期中 / 主分析，加速药物上市 |
| 减少后续治疗（subsequent therapy）的混杂 | 患者进展后往往换用其他抗肿瘤药物或交叉治疗（crossover）。后续疗法直接影响 OS，使组间 OS 差异被稀释或掩盖；PFS 在进展时就有了结局，更能隔离当前方案的直接疗效 |
| 疾病控制与生活质量 | 推迟进展意味着更长时间维持现有症状控制、减少换药带来的新毒性，也常与症状恶化时间相关 |

> 补充（Claude）：材料原文写"PFS 在疾病进展时即截尾或计入事件"。按常规定义，进展本身是 PFS 的**事件**；进展前开始新抗肿瘤治疗时，常见 SAP 规则是在新治疗前最后一次充分评估处**删失**（见 [CON-censoring](CON-censoring.md#常见的删失原因)，第 4 条"按 SAP 规则主动删失"）。"截尾"指的应该是后一种情况。待 Li 核实。

### KM 曲线上各看什么

| | 重点看 | 反映 |
|---|---|---|
| **PFS KM 曲线** | 曲线分离的时间点、中位 PFS（mPFS）、特定时间点（如 6、12 个月）的无进展率 | 早期 / 中期抗肿瘤活性与耐药出现速度 |
| **OS KM 曲线** | 长期尾部平台（如免疫治疗常见的"长拖尾"）及最终生存获益 | 对患者最终生存结局的影响 |

## PFS 与 OS 对比

| 维度 | PFS | OS |
|---|---|---|
| 定义终点 | 随机化至首次影像学 / 临床进展或全因死亡 | 随机化至任何原因死亡 |
| 观察周期 | 相对较短，事件出现更早 | 相对较长，随访时间久 |
| 后续治疗影响 | 进展前受影响较小（主要受评估频率 / 偏倚影响） | 受后续线数治疗、交叉用药影响大 |
| 测量偏倚风险 | 需关注访视间隔、中心阅片与评估偏倚（BICR） | 死亡是客观硬终点，几乎无评估偏倚 |
| 统计与监管角色 | 常见主要或关键次要终点；部分瘤种可作为加速 / 常规审批依据 | 传统金标准终点，验证最终生存获益 |

> 补充（Claude）：BICR = blinded independent central review（盲态独立中心评审），由不知道分组的独立阅片者统一判定进展，用来减少研究者评估偏倚。材料只给了缩写，全称由 Claude 补充。

## 解读时的注意事项

1. **评估频率与删失**：PFS 高度依赖 CT / MRI 等影像评估计划。两组评估时间不一致，或某组因毒性提前退出且没做后续影像评估，容易产生评估偏倚或 informative censoring（信息性删失，非信息性删失假设见 [CON-survival-analysis-overview](CON-survival-analysis-overview.md#5-进阶话题)）。PFS 删失日期取最后一次充分肿瘤评估，见 [CON-censoring](CON-censoring.md#删失日期取哪一天)。
2. **进展定义标准**：不同瘤种和方案可能采用 RECIST 1.1、iRECIST（免疫相关）或血液学 / 临床标准（各标准的适用范围见 [CON-orr](../binary/CON-orr.md#评估标准)）。免疫治疗中的**假性进展（pseudoprogression）**如果没有正确处理，可能过早判定为进展。
3. **PFS 获益未必转化为 OS 获益**：
    - 进展后有高效挽救治疗，或药物毒性大、影响后续治疗耐受性时，可能出现"PFS 显著延长，但 OS 无显著差异"。
    - 反过来，某些免疫或靶向治疗可能出现"PFS 差异不大，但 OS 长期获益"。

    第一种情况的原因拆解与解读见下一节 [PFS 获益而 OS 无差异](#pfs-获益而-os-无差异原因与解读)。

> 补充（Claude）：后续治疗、交叉用药对 OS 的影响，在 estimand 框架下是 intercurrent event 的处理问题：treatment policy 策略下 OS 包含后续治疗的效果；若想估计"没有交叉时"的效应，需要 hypothetical 策略和相应方法（如 RPSFT、IPCW），见 [CON-estimand](../../estimand/CON-estimand.md)。待 Li 核实。

## PFS 获益而 OS 无差异：原因与解读

来源：PFS_OS.md。

"PFS 显著延长但 OS 没差异"在肿瘤试验里很常见。PFS 只管到"病情开始进展或人不在了"这一步，OS 要看"最终什么时候离世"。从进展到死亡之间隔着**后续治疗、药物毒性、疾病生物学特点以及随访 / 样本量**等多种变量，中间任何一环把组间差距拉平或抵消，OS 就会趋同。

### 常见原因

| 原因 | 说明 |
|---|---|
| 后续治疗与交叉用药（crossover）的"追赶效应" | 对照组进展后往往换用高效挽救方案，或获准交叉转用试验药。对照组的生存期被"拉起来"，稀释甚至抹平原本的 OS 优势 |
| 治疗相关毒性或耐受性 | 试验药能压住肿瘤生长（延长 PFS），但累积毒性较大，导致体能状态（PS）下降或无法耐受后续治疗，可能削弱甚至抵消早期控瘤带来的 OS 获益 |
| 进展后病程较长，干扰因素多 | 某些瘤种（如部分惰性淋巴瘤、激素受体阳性乳腺癌或特定靶向治疗人群）进展后仍能存活很久。时间越长，后续多线治疗、合并症、非肿瘤死亡的影响越多，OS 的"信噪比"越低 |
| 统计学与试验设计因素 | **样本量与事件数不足**：OS 事件发生较晚，主分析时 OS 事件数不够，检验效能（power）可能不足（事件数决定 HR 的精度，见 [CON-ci-width](../../inference/CON-ci-width.md#生存终点看事件数)）。**删失与失访**：随访越长删失比例越高，也会影响 OS 估计的精确度 |
| 评估偏倚或终点定义差异 | PFS 存在评估频率不均、开放标签下的评估偏倚，或进展定义较宽泛时，看似漂亮的 PFS 获益可能并不对应真正的生物学获益 |

### 典型场景对照

| 情景特征 | 常见解释 | 临床与审评关注点 |
|---|---|---|
| 对照组高比例交叉 / 后续强效治疗 | 对照组进展后"补救"成功，OS 曲线后段靠拢 | PFS 获益幅度、安全性及 RPFS / PPS 等补充信息 |
| 试验组毒性高、停药多 | 控瘤有效但长期耐受差，影响后续治疗或生存 | Grade 3/4 AE、因不良事件停药率及生活质量 |
| 进展后生存期（PPS）很长 | 后续线数多、干扰因素多，OS 被稀释 | 结合疾病阶段、现有标准疗法及风险获益比综合评估 |
| OS 随访尚不成熟 | 死亡事件数少，统计效力未充分释放 | 区分"尚无差异"与"确认无获益"，关注后续更新分析 |

> 补充（Claude）：PPS = post-progression survival（进展后生存期），即从进展到死亡的时间。"RPFS"材料未给全称，可能指 rPFS（radiographic PFS，影像学 PFS），也可能是 PFS2（至二次进展时间）的误写，待 Li 核实。"尚无差异 ≠ 确认无获益"即 P 值不显著不能证明没有效应，见 [CON-p-value](../../inference/CON-p-value.md#怎么解读) 和 [CON-type-I-II-error](../../inference/CON-type-I-II-error.md)。

### 临床与监管上怎么看

这并不必然说明药物"没用"。在特定瘤种和治疗线数下：

- **PFS 获益明确且幅度大、安全性可控、且存在合理的后续治疗解释**时，PFS 仍可具有重要的临床价值；
- 反之，**PFS 提升很小但毒性明显增加，甚至 OS 点估计出现不利趋势**时，会引发对整体风险获益比的审慎评估。

## 相关卡片

- [CON-survival-analysis-overview](CON-survival-analysis-overview.md)：生存分析导航、常见事件定义
- [CON-censoring](CON-censoring.md)：PFS / OS 的删失规则与删失日期
- [MTH-kaplan-meier](MTH-kaplan-meier.md)：KM 曲线、中位时间、时间点生存率
- [CON-hazard-ratio](CON-hazard-ratio.md)：PFS / OS 的组间效应量 HR
- [CON-orr](../binary/CON-orr.md)：肿瘤缓解终点与评估标准
- [CON-ci-width](../../inference/CON-ci-width.md)：事件数决定 HR 的精度

## 出处

- Claude 对话（inbox: PFS.md；AI 生成，原始出处待补）
- Claude 对话（inbox: PFS_OS.md；AI 生成，原始出处待补）
- 建议对照：FDA Guidance for Industry: Clinical Trial Endpoints for the Approval of Cancer Drugs and Biologics（2018）；EMA Guideline on the evaluation of anticancer medicinal products
