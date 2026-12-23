---
id: CON-single-arm-oncology
title: "肿瘤试验为什么常用单臂设计（Single-Arm Trials in Oncology）"
categories: [design, single-arm, oncology, historical-control, orr, dor, accelerated-approval, basket-trial, simon, regulatory, fda, tlf]
related: [CON-simon-two-stage, CON-non-comparative-design, CON-orr, CON-response-rate, CON-pfs-vs-os, MTH-ci-construction, CON-dose-escalation-design, MTH-kaplan-meier, CON-km-median]
sources: ["Claude 对话（inbox: cancer_clinical.md）"]
status: draft
updated: 2026-12-11
---

> 出处待补：本卡内容来自 Claude 对话（inbox: cancer_clinical.md），属 AI 生成内容，未引用原始文献。监管相关内容建议对照 FDA 原文（见文末"出处"）。

## 一句话定义

肿瘤药，尤其是早期或针对罕见靶点的药，常用**单臂设计**（所有受试者都用试验药，没有同期对照组）。根本原因是这类疾病的一个特点：**不治疗的话，肿瘤基本不会自己缩小。**

## 为什么肿瘤试验可以用单臂

| 原因 | 说明 |
|---|---|
| 1. 没有对照组，ORR 也能看出疗效 | 实体瘤自发缩小的情况极少。单臂试验中 ORR（按 RECIST 评估）明显高于历史数据时，比如二线治疗以往只有 10%、新药做到 40%，基本可以认定是药物的作用。关节炎、抑郁这类疾病不同：安慰剂效应和自然波动都很明显，不随机化就没法判断疗效 |
| 2. 伦理上难以设置对照 | 很多受试者是晚期、已经用完标准治疗的患者，没有有效的对照药。让他们随机进入安慰剂组或疗效很差的对照组，伦理委员会和患者通常都难以接受 |
| 3. 靶点越来越细，入组人数太少 | 精准肿瘤学把患者按分子标志物切得很细，如 NTRK 融合、RET 融合、KRAS G12C。符合条件的人群本来就少，随机对照需要的样本量往往招不齐。篮式试验（basket trial）基本都是单臂的 |
| 4. 监管上有路径支持 | FDA 的加速批准（Accelerated Approval）允许用 ORR 和缓解持续时间（DoR）这类替代终点有条件批准，前提是之后补做验证性试验。不少靶向药和免疫药靠单臂 II 期数据先上市，如拉罗替尼、早期的一些 PD-1 适应症 |
| 5. Simon 两阶段设计本身就是单臂的 | 拿单臂结果和预设的无效缓解率 p₀、目标缓解率 p₁ 比较；第一阶段缓解数不够就提前停止。详见 [CON-simon-two-stage](CON-simon-two-stage.md) |

ORR、DoR 的定义见 [CON-orr](../methods/binary/CON-orr.md)。

## 单臂设计的局限

- **依赖历史对照**：存在人群差异、评估标准变化、选择偏倚等问题。
- **ORR 不等于 OS 获益**：有些加速批准的适应症后来因验证性试验失败被撤回，PD-1 / PD-L1 就撤过好几个（PFS / OS 与替代终点的关系见 [CON-pfs-vs-os](../methods/tte/CON-pfs-vs-os.md)）。
- **安全性没有对照组可比**：很难区分不良事件是药引起的，还是疾病本身导致的。
- **时间相关终点（PFS、OS）基本无法解释**：没有比较对象。

## 监管在收紧

- FDA 推动 **Project FrontRunner**。
- 2023 年发布的指南草案明确表示，加速批准优先考虑随机对照试验。
- **FDORA** 法案允许 FDA 要求在申请批准时验证性试验已经在进行。

单臂试验现在更多只用于**效应量很大、而且确实无法随机**的情况。需要同期参照但又不做正式组间比较时，可以考虑随机非比较设计，见 [CON-non-comparative-design](CON-non-comparative-design.md)。

> 补充（Claude）：
>
> - 2023 年的指南草案应是 FDA《Clinical Trial Considerations to Support Accelerated Approval of Oncology Therapeutics》（2023 年 3 月）。
> - FDORA 即 Food and Drug Omnibus Reform Act of 2022，是 2022 年 12 月通过的法案。
> - Project FrontRunner 是 FDA 肿瘤卓越中心（OCE）的项目，鼓励在更早的治疗线、用随机对照试验支持申报。
> - 拉罗替尼（larotrectinib）于 2018 年获 FDA 加速批准，用于 NTRK 融合实体瘤，属"不限瘤种"（tissue-agnostic）适应症。
>
> 以上年份、名称待 Li 对照 FDA 原文核实。

## 对 TLF 的影响

单臂研究的输出简单很多，没有组间比较。通常包括：

| 输出 | 详见 |
|---|---|
| ORR 及 Clopper-Pearson 精确置信区间 | [MTH-ci-construction](../inference/MTH-ci-construction.md)、[CON-orr](../methods/binary/CON-orr.md#tlf-里怎么呈现) |
| DoR 的 KM 曲线 | [MTH-kaplan-meier](../methods/tte/MTH-kaplan-meier.md) |
| 瀑布图、泳道图 | [CON-orr](../methods/binary/CON-orr.md#tlf-里怎么呈现) |

## 相关卡片

- [CON-simon-two-stage](CON-simon-two-stage.md)：单臂 II 期的两阶段设计
- [CON-non-comparative-design](CON-non-comparative-design.md)：随机但不做组间比较的 II 期设计
- [CON-orr](../methods/binary/CON-orr.md)：ORR、BOR、DoR 与 TLF 呈现
- [CON-pfs-vs-os](../methods/tte/CON-pfs-vs-os.md)：替代终点获益未必转化为 OS
- [CON-dose-escalation-design](CON-dose-escalation-design.md)：一期剂量递增与 Project Optimus

## 出处

- Claude 对话（inbox: cancer_clinical.md；AI 生成，原始出处待补）
- 建议对照：FDA Draft Guidance "Clinical Trial Considerations to Support Accelerated Approval of Oncology Therapeutics"（2023）；FDA Project FrontRunner 页面；Food and Drug Omnibus Reform Act of 2022（FDORA）
