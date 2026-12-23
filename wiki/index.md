---
title: 知识库索引
---

按学习大纲分章列出所有卡片（各类卡片混排：CON 概念、MTH 方法、WF 流程、CODE 代码、TLF 呈现、GOT 坑、REF 文献；左侧边栏则按主题文件夹排列）。新增或删除卡片时同步更新本页。
每章末尾的"待建"是该章还没有卡片的主题，建好后从这里删掉。

- 卡片状态 `draft` = 未核对，`reviewed` = 已对照原始出处核对。
- 新知识：放入 `inbox/`，在 Claude Code 中运行 `/kb-ingest`。
- 中英术语对照见 [术语表](glossary.md)；按终点类型选检验方法见 [检验方法选择树](decision-tree.md)。

## 1. 估计目标（Estimand）框架

先建立"分析到底在回答什么问题"的视角。

- [CON-estimand](cards/estimand/CON-estimand.md) — 估计目标的五个属性与伴发事件的五种策略
- [CON-rescue-medication](cards/estimand/CON-rescue-medication.md) — 救援药物的定义、典型例子及在 SDTM CM / ADaM 中的落地
- [GOT-ice-reason-collection](cards/estimand/GOT-ice-reason-collection.md) — 停药原因收集含糊会让按原因分配 ICE 策略落不了地
- [CON-analysis-sets](cards/estimand/CON-analysis-sets.md) — 分析集：ITT（所有随机化、as randomized）、mITT（预定义剔除，无统一定义、剔除与治疗有关时引入偏倚）、PP、FAS（ICH E9，常即某种 mITT）对比；E9(R1) 先定 estimand 再定分析集；ADSL 人群标志（ITTFL / FASFL / MITTFL / PPROTFL / SAFFL）与安全性集按实际治疗（TRT01A）分组
- [REF-ICH-E9R1](cards/regulatory/REF-ICH-E9R1.md) — ICH E9(R1) estimand 与敏感性分析（同时支撑第 6 章）

## 2. 统计推断核心概念

### 2.1 推断基础与核心假设

- [CON-null-hypothesis](cards/inference/CON-null-hypothesis.md) — H₀ 的四要素（终点、人群、参数、方向）、不同终点的写法、非劣效 H₀、须事先指定
- [CON-degrees-of-freedom](cards/inference/CON-degrees-of-freedom.md) — 自由度的含义、方差分母为何是 n − 1、df 决定零分布形状、常见检验的 df（临界值表见 CON-t-distribution）
- [CON-type-I-II-error](cards/inference/CON-type-I-II-error.md) — 第一类错误（α）与第二类错误（β）、power = 1 − β、影响 β 的因素、多重比较使 α 膨胀、不显著 ≠ 无效

### 2.2 核心统计量与分布族

- [CON-test-statistic](cards/inference/CON-test-statistic.md) — 检验统计量的共同骨架；t、χ²、log-rank 各适用什么数据，以及它们的"亲戚关系"；**统计量与零分布总表**（z / t / F / χ² 各用哪个分布、用于哪些检验、R 求 P 值的函数 pnorm / pt / pf / pchisq）
- [CON-distribution-family](cards/inference/CON-distribution-family.md) — 伯努利 → 二项 → 正态 → Z → t / χ² / F 的演化关系、各分布特点；F = 组间 / 组内变异及其用途（ANOVA、Type III 检验）
- [CON-normal-distribution](cards/inference/CON-normal-distribution.md) — 标准正态 N(0, 1) 只有一条、μ 定位置 σ 定胖瘦、标准化 z = (x − μ) / σ；1.96 是 97.5% 分位数及其数值求法（`qnorm`、`integrate` + `uniroot`）；1.96 vs t 临界值
- [CON-t-distribution](cards/inference/CON-t-distribution.md) — t 分布只由自由度决定、随 df 的形状变化；**各 df 的临界值与 t = 2 时 P 值对照表**；t 与 z 的区别（σ 未知、Gosset）及"n ≥ 30 当 Z 用"的分歧；与正态分布对比
- [CON-chi-square-distribution](cards/inference/CON-chi-square-distribution.md) — 卡方分布 = 独立标准正态的平方和；Z² 的均值 1、95% 分位数 1.96² = 3.84，自由度 = 独立项个数（df 2 → 5.99）；卡方检验每项 (O − E)/√E ≈ Z 的由来、期望值 ≥ 5 的原因、2×2 表 4 项只有 1 个自由度；R 模拟
- [CON-likelihood](cards/inference/CON-likelihood.md) — 似然 vs 概率（果 → 因，数据固定参数未知）；暗箱摸球例子与似然曲线、MLE（最高点，4/5 = 0.8）、对数似然；似然比（模型比较、LRT）、得分与费雪信息（曲线尖锐程度 = 信息量）；为什么重要（logistic、生存、混合模型、贝叶斯 后验 ∝ 先验 × 似然）；似然 ≠ 参数的概率、小样本 MLE 过度顺从数据

### 2.3 检验方法的选择与计算

- [CON-p-value](cards/inference/CON-p-value.md) — P 值的定义、四个必备要素、零分布的前提假设、非参数 / 置换 / 精确检验；计算四步、z 检验手算示例、标准化不是数学上必须的、怎么解读
- [CON-test-selection](cards/inference/CON-test-selection.md) — t、ANOVA、卡方、Fisher、Mann-Whitney、Kruskal-Wallis 的适用条件、临床例子与 R 代码；怎么判断正态；怎么选见 [检验方法选择树](decision-tree.md)
- [CON-confirmatory-methods-overview](cards/methods/CON-confirmatory-methods-overview.md) — 导航页：确证性试验最常用的十种方法（ANCOVA、MMRM、KM、log-rank、Cox、CMH、logistic、Fisher、卡方、Wilcoxon）、按治疗领域的分布、描述统计占 TLF 大头、SAS / R 对齐重点；终点类型（连续 / 二分类 / 有序 / 计数 / 时间-事件）× 分析目的（描述 / 两组比较 / 调整 / 重复测量）方法矩阵
- [CON-continuity-correction](cards/inference/CON-continuity-correction.md) — 连续性校正：用连续分布近似离散计数时的"半格"修正（|O − E| − 0.5）；抛硬币例子（0.029 vs 0.057 vs 精确 0.0547）、2×2 表 Yates 校正、要不要用的争议（大样本不校正、小样本用 Fisher）；七个使用场景（卡方、CMH、两比率 z、比例 CI、McNemar 减 1、Wilcoxon、样本量 Fleiss）与不需要校正的方法
- [CON-parametric-vs-nonparametric](cards/inference/CON-parametric-vs-nonparametric.md) — 参数方法（假设分布、比较参数）vs 非参数方法（基于秩次、分布无关）：优缺点、秩次为何对离群值稳健、对应关系、秩和检验中英术语对照（rank-sum vs signed-rank、R 的 W 即 U）、"非参数 ≠ 无假设"
- [MTH-t-test](cards/methods/continuous/MTH-t-test.md) — t 检验 / t 值 / t 分布的区别、t 值 = 信噪比（SE 与 n、SD 的关系）、t 检验五步流程、怎么读 t 值、t 与 P 的对应（t 越大 P 越小、df 影响翻译、一一对应的条件）及报告写法 t(df) = …，P = …
- [CODE-ttest-sas-r-python](cards/methods/continuous/CODE-ttest-sas-r-python.md) — t 检验的 SAS / R / Python 代码：同一组数据三种软件的写法及 P 值为何不同（Student vs Welch 默认）、项目数据（ADEFF）写法、SAS PROC TTEST 四张输出表与 ODS 抽取 QC
- [GOT-ttest-student-vs-welch](cards/methods/continuous/GOT-ttest-student-vs-welch.md) — 同一数据 Python / R / SAS 的 t 检验 P 值不同：Student（等方差）vs Welch（不等方差）默认设置；n 不等时差异可达数十倍；为什么不建议先检验方差齐性再选

### 2.4 常见误区与结果解读

- [CON-confidence-interval](cards/inference/CON-confidence-interval.md) — CI 的定义与三个组成部分（估计值 ± 临界值 × SE）；"95%"的正确含义（重复试验的覆盖率，套圈类比）；95% CI 与双侧 α = 0.05 检验的等价关系、0（或 1）在不在 CI 内、不显著 ≠ 没差别（HR 0.77，CI 0.52–1.14 跨 1 的例子：由 CI 倒推 SE 与 p、CI 宽窄与是否跨 1 的四种情形）、结果报告示例
- [MTH-ci-construction](cards/inference/MTH-ci-construction.md) — CI 怎么构造：1.96 vs t 临界值（小样本用 1.96 覆盖率不足）；不同统计量的方法（均值用 t、比例用 Clopper-Pearson / Wilson / Newcombe、HR / OR 在 log 尺度用 z）及 HR 算例
- [CON-credible-interval](cards/inference/CON-credible-interval.md) — 置信区间 vs 贝叶斯可信区间（CrI）：两派对"概率"的理解、先验与后验、27/60 应答率的两种区间（`binom.test` vs `qbeta`）、临床试验中何时用 CrI 及 CSR 的规范写法
- [CON-ci-width](cards/inference/CON-ci-width.md) — CI 宽度由什么决定（SD、n、置信水平、分析方法、率的大小、事件数）；生存终点看事件数 SE(log HR) ≈ 2/√D；窄 CI ≠ 结论可靠（偏倚、临床意义）
- [TLF-forest-plot](cards/methods/TLF-forest-plot.md) — 森林图怎么读：方块 = 点估计、横线 = 95% CI，碰到 HR = 1 竖虚线即跨 1（p > 0.05）；对数刻度使获益与有害对称显示；横线长 = 估计不精确；方块按权重 / 事件数缩放；ggplot2 画法；亚组森林图的组成（亚组行、无效线 1 / 0、总体菱形、n / 事件数 / 交互 P 列）与读法（看是否围绕总体效应，不看单个亚组 CI 是否跨 1）
- [GOT-skewed-small-sample](cards/methods/continuous/GOT-skewed-small-sample.md) — 小样本偏态（CRP 例子）：均值本身不可靠，Welch 也救不了；log 转换（几何均数比）或 Mann-Whitney；方法须预先指定

待建：P 值的常见误解（2.4）、单侧 vs 双侧检验辨析（2.4）

## 3. 连续型终点：ANCOVA → MMRM

- [CON-regression](cards/methods/CON-regression.md) — 回归是什么：回归系数与预测、因变量 / 自变量；临床试验中 β₁ = 校正后的治疗效应（ANCOVA、MMRM 本质都是回归）；名字来自 Galton 的回归均值；按结局分家族（线性 → 均值差、logistic → OR、泊松 / 负二项 → 率比、Cox → HR）；普通回归 = OLS 线性回归
- [CON-covariate](cards/methods/continuous/CON-covariate.md) — 协变量是什么、为什么调整（降低噪音提高功效、校正组间不平衡）、ANOVA → ANCOVA、常见协变量（基线值、分层因素）、须预先指定
- [MTH-MMRM](cards/methods/continuous/MTH-MMRM.md) — 重复测量混合模型：设定、SAS/R 实现、TLF 呈现
- [GOT-mmrm-convergence](cards/methods/continuous/GOT-mmrm-convergence.md) — UN 协方差不收敛时的预设备选顺序

待建：ANCOVA 独立卡片（LS mean、模型假设、SAS / R 实现）、ANCOVA 与 MMRM 的关系

## 4. 二分类终点：CMH、logistic、率差置信区间

### 4.1 基本概念

- [CON-response-rate](cards/methods/binary/CON-response-rate.md) — 应答的定义与各领域标准（RECIST、ACR20、PASI 75）；应答概率 p（真值）vs 应答率 p̂（估计）、ORR 与 CI 示例；RECIST 1.1 判定 PR / CR 的三个条件与确认（confirmation）；抛硬币 / `rbinom` 类比；同样适用于 AE 发生率；中英术语（response rate、responder analysis）、ASAS40 定义；ADRS 参数（OVRLRESP / BOR / CBOR）与 ORR 算法
- [CON-orr](cards/methods/binary/CON-orr.md) — 肿瘤 ORR = (CR + PR) / 分析人群；评估标准（RECIST 1.1、Lugano、iRECIST）；BOR 推导规则（确认、SD 最短持续时间、PD / 新治疗后截断、无基线后评估 = NE 仍在分母）；SDTM TU / TR / RS → ADTR → ADRS → ADSL；Clopper-Pearson、分层 CMH、率差 CI；BOR 疗效表、瀑布图、泳道图；DCR、DoR、CBR；与 ACR20 等非肿瘤 response rate 的区别
- [CON-ordinal-data](cards/methods/ordinal/CON-ordinal-data.md) — 有序分类数据：能排序但不能做算术；临床例子（CTCAE、RECIST、mRS、CGI）；描述用 n (%)，比较用 CMH（row mean scores）/ Wilcoxon / proportional odds model；多级总分量表常当连续处理
- [CON-odds-ratio](cards/methods/binary/CON-odds-ratio.md) — odds 与概率的换算；OR = 两组 odds 之比 = ad / bc（交叉乘积比）、怎么解读；与率差 RD、相对危险度 RR 的区别（80% vs 70%：RD 10%、RR 1.14、OR 1.71，OR ≠ "可能性是几倍"，罕见事件时 OR ≈ RR）；为什么常用 OR（logistic、对称性、CMH）；TLF 报告与 R / SAS 代码

### 4.2 检验方法

- [MTH-chi-square](cards/methods/binary/MTH-chi-square.md) — 卡方检验（Pearson χ²）：名字由来、独立性检验与拟合优度检验、2×2 表逐格手算 (O − E)² / E（χ² = 9.09，df = 1，p = 0.0026）、为什么要除以 E、R 复核与 Yates 校正
- [GOT-continuity-correction-r-vs-sas](cards/methods/binary/GOT-continuity-correction-r-vs-sas.md) — 双编程 P 值对不上：R 的 `chisq.test` / `mantelhaen.test` / `prop.test` / `mcnemar.test` / `wilcox.test` 默认校正，SAS PROC FREQ 大多不校正（CHISQ 两种都输出、CMH / AGREE / BINOMIAL / RISKDIFF 不校正），NPAR1WAY 例外；R 用 `correct = FALSE` 对齐
- [MTH-CMH](cards/methods/binary/MTH-CMH.md) — 二分类：分层比较应答率的思路、辛普森悖论算例（不分层 OR 0.57 vs CMH 合并 OR 1.63）、各层效应一致的前提与 Breslow-Day、SAS / R 写法（`correct = FALSE`）；有序：PROC FREQ 的 CMH 三个统计量怎么选（Nonzero Correlation / Row Mean Scores / General Association）、`SCORES=` 选项（table、rank ≈ Kruskal-Wallis / Wilcoxon、modridit = van Elteren）、行列顺序与排序注意事项
- [MTH-breslow-day](cards/methods/binary/MTH-breslow-day.md) — 各层 OR 同质（homogeneity）是 CMH 合并的前提；正例（OR 1.71 / 1.56）vs 反例（OR 4.0 / 0.29 → CMH = 0、OR_MH = 1，效应互相抵消）；BD 统计量（实际 vs 按 OR_MH 倒推的期望 aₖ，χ²(K − 1)）、量的 vs 质的交互、效能低常用 α = 0.10、不作门槛、Tarone 校正（SAS `BDT`、R DescTools）
- [MTH-GLMM](cards/methods/MTH-GLMM.md) — 广义线性混合模型 = GLM（非正态结局）+ 混合模型（相关数据）；模型结构 g(E[Y|b]) = Xβ + Zb；典型用法（重复测量二分类如 ACR20、中心随机效应、计数终点）；条件 OR（GLMM）vs 边际 OR（GEE），主分析常用 GEE / g-computation、GLMM 多作敏感性分析；lme4 `glmer` 与 SAS GLIMMIX；估计方法（Laplace / AGQ / PQL）、收敛、MAR 下优于 GEE
- [MTH-proportional-odds-model](cards/methods/ordinal/MTH-proportional-odds-model.md) — 比例优势模型（有序 logistic）：累积 logit、共同 OR；比例优势假设的 score test 及其局限、partial PO（`UNEQUALSLOPES` / `nominal =`）；R（polr / clm）与 SAS 实现
- [GOT-ordinal-or-direction](cards/methods/ordinal/GOT-ordinal-or-direction.md) — SAS 默认对 P(Y ≤ k) 建模、R polr / clm 参数化带减号，OR 互为倒数；看 "Probabilities modeled…" 那行；加不加 `DESCENDING` 取决于哪端是好结局

待建：CMH 的 MH 率差与 RR、logistic 回归、率差（risk difference）置信区间方法（Wald、Newcombe、Miettinen-Nurminen）、单组率的 Clopper-Pearson 精确 CI（单臂试验 ORR）、非应答者填补（NRI）

## 5. 生存分析：KM、log-rank、Cox

- [CON-survival-analysis-overview](cards/methods/tte/CON-survival-analysis-overview.md) — 导航页：生存分析的别名、常见事件定义（OS、PFS、TTAE、至起效时间等，事件不一定是坏事）、删失（右 / 左 / 区间）、S(t) / h(t) / H(t) / 中位生存 / 在险人数；KM、log-rank、Cox 各管什么；PH 不成立时（RMST、分段 / 时变 Cox、加权 log-rank、MaxCombo、参数模型）；竞争风险（CIF、Gray、Fine–Gray）、非信息性删失、estimand；普通回归为什么处理不了删失、用似然（事件者贡献密度、删失者贡献 S(t)）改造；ADTTE 变量与 CNSR 方向、R `survival` / `tern` 代码、SAS vs R 的 CI 变换与 ties 默认
- [MTH-kaplan-meier](cards/methods/tte/MTH-kaplan-meier.md) — 6 人算例逐步手算 KM（在险 6 / 4 / 2、S = 0.833 / 0.625 / 0.313）；在险集规则（观测时间 ≥ t，事件 / 删失那一刻仍计入）；删失不让曲线下降但减少分母、在险少时 1 个事件让曲线减半；在险人数决定曲线可信度、暴露两组随访是否均衡、是 log-rank / Cox 的计算基础；number at risk 表（`tern::g_km`、`add_risktable`、`n.risk` QC）；闯关相乘与公式 ∏(1 − dᵢ/nᵢ)；含并列死亡的第二个算例（3, 5+, 6, 6, 9+, 12 → S = 0.833 / 0.417 / 0）；中位生存与 NR、Greenwood 方差、非信息性删失前提
- [CON-km-median](cards/methods/tte/CON-km-median.md) — KM 中位生存时间 = Ŝ(t) 首次 ≤ 0.5 的时间（mOS / mPFS）；NR / NE、恰好等于 0.5 时 R 取中点（`print` 11 vs `quantile` 11.5）、尾部删失；为什么用中位数不用均值（删失、偏态）；中位数 CI 默认变换的分歧（R log vs SAS log-log）；R `survfit` / SAS LIFETEST Quartiles 核对
- [CON-km-logrank-cox-example](cards/methods/tte/CON-km-logrank-cox-example.md) — 三件套各答什么问题（KM 描述 / log-rank 检验 / Cox 估计，类比均值 / t 检验 / 回归），TLF 生存表 = KM 中位 + log-rank p + Cox HR；两组 10 人串算：KM（A 组中位 NR、B 组 6 个月）、log-rank 逐时刻实际 vs 预期（A 实际 2、预期 3.93，χ² 3.35，p 0.067）、Cox HR 0.17（0.02–1.53）、Wald p 0.11
- [CON-censoring](cards/methods/tte/CON-censoring.md) — 删失的定义；常见原因（行政删失、失访、撤回同意、按 SAP 规则主动删失，如 PFS 中开始新抗肿瘤治疗）；删失日期取"最后一次能确认事件未发生"的日期（OS 最后确认存活、PFS 最后一次充分肿瘤评估）；ADTTE 中 CNSR（1 及以上区分删失原因）/ ADT / EVNTDESC / CNSDTDSC，先把 SAP 规则整理成表；右 / 区间 / 左删失，KM 只能处理右删失
- [CON-pfs-vs-os](cards/methods/tte/CON-pfs-vs-os.md) — 肿瘤试验 PFS（至进展或死亡）vs OS（至任何原因死亡）：为什么看 PFS（周期短、少受后续治疗 / crossover 混杂、疾病控制）；KM 曲线各看什么（mPFS、时间点无进展率 vs 长拖尾）；对比表（观察周期、偏倚、BICR、监管角色）；注意事项（评估频率与 informative censoring、RECIST / iRECIST 与假性进展、PFS 获益未必转化为 OS）；PFS 获益而 OS 无差异的原因（crossover / 后续治疗追赶、毒性与耐受性、进展后生存期长、OS 事件数不足、PFS 评估偏倚）、典型场景对照与风险获益评估
- [CON-hazard-ratio](cards/methods/tte/CON-hazard-ratio.md) — HR 的含义（瞬时速率之比）、HR = 1 作为 H₀；为什么在 log 尺度分析；CI 与 Wald P 值算例、CI 不对称及 TLF QC（log 尺度等距、四舍五入导致的偏差、用全精度 β / SE 反算比对）；报告怎么读、HR ≠ 事件人数比例；R `summary(coxph)` 输出列对照
- [CON-logrank-vs-cox](cards/methods/tte/CON-logrank-vs-cox.md) — log-rank（曲线相同、给 P 值）与 Cox（HR = 1、给 HR 和 CI）的 H₀、分工、P 值与 CI 偶尔不一致的原因；SAS / R（分层 coxph、survdiff）代码
- [MTH-stratified-logrank](cards/methods/tte/MTH-stratified-logrank.md) — 分层 log-rank：层内算 O − E 与方差再跨层加总（风险集按层构建）、公式；为什么分层（基线风险不同、analyze as you randomize，不分层偏保守）；各层效应方向不一致时正负相抵、层太多太小时效能下降；配套分层 Cox 估 HR；R `strata()`、SAS `strata … / group=`；分层与不分层结果的比较
- [CON-hr-non-collapsibility](cards/methods/tte/CON-hr-non-collapsibility.md) — HR 的不可压缩性：分层（条件）与不分层（边际）HR 估计的是不同的量，不是混杂；高风险者先出局使不分层 HR 被冲淡向 1（层内 0.6 → 约 0.65～0.69）；两者是不同 estimand；对效能、主分析预先规定、跨研究 / meta 比较的影响；偏离程度取决于分层因素的预后作用
- [WF-stratified-cox-data](cards/methods/tte/WF-stratified-cox-data.md) — 分层 Cox 的数据准备：4 类变量（AVAL、CNSR、TRT01P / TRT01A、分层因素）及人群标志、PARAMCD、协变量；ADTTE + ADSL 组装与 `coxph` 代码；拟合前检查：分层因素用 IRT 值还是 CRF 值（误分层、STRATxR / STRATxV、不一致 listing）、AVAL 与起点 / 删失规则一致、各层各组事件数与合并层、ties（R efron vs SAS breslow）

待建：KM 置信区间（Greenwood 方差、log / log-log 变换）、RMST 实现、竞争风险、Cox 模型细节（分层、协变量、ties）、比例风险假设检验方法

## 6. 缺失数据与敏感性分析

- [CON-missing-data](cards/missing-data/CON-missing-data.md) — MCAR/MAR/MNAR 定义与例子、因 AE 停药的归类、策略与插补方法（J2R、retrieved dropout）
- [CON-sensitivity-analysis](cards/missing-data/CON-sensitivity-analysis.md) — 敏感性分析的定义、典型组合与各方法说明（J2R / CR、tipping point、模式混合模型），及与补充分析（per-protocol、完成者分析）的区别
- [CON-locf-nocb](cards/missing-data/CON-locf-nocb.md) — LOCF（以前的值填以后的缺失）与 NOCB（以后的值填以前的缺失）的方向；中文"前 / 后"容易看混

待建：multiple imputation 实现细节、reference-based MI（J2R、CR）独立卡片、tipping point 实现、模式混合模型（pattern mixture model）、retrieved dropout 插补

## 7. 多重性

（暂无卡片）

待建：Bonferroni、Holm、Hochberg、gatekeeping、graphical approach

## 8. 样本量与成组序贯设计

- [CON-sample-size-power](cards/design/CON-sample-size-power.md) — power 与样本量计算的概念：两个钟形曲线、需要哪些输入及从哪来、术语（sample size determination / justification）；δ（假设的治疗差值）的选择与 MCID、δ 减半 n 变 4 倍；post-hoc power 等常见误区；多重性、期中分析、分层对样本量的影响
- [WF-sample-size-calc](cards/design/WF-sample-size-calc.md) — 样本量计算的步骤；连续终点手算例子与 84 / 85 / 86 人的来源（向上取整、精确分位数、t 分布）；脱落调整；二分类公式、Schoenfeld 事件数公式；R（power.t.test、power.prop.test、gsDesign::nSurv）、SAS PROC POWER
- [CON-ni-sample-size](cards/design/CON-ni-sample-size.md) — 非劣效样本量：Δ = 真实差异到 H₀ 边界的距离（越高越好时 δ + M）；符号写反人数差好几倍且 δ = 0 时不暴露；SAS nullmeandiff / sides、R 写法
- [CON-unequal-allocation](cards/design/CON-unequal-allocation.md) — 不等分配 k:1：连续终点公式与 2:1 共 192 人例子；总人数是 1:1 的 (1 + k)² / 4k 倍；生存终点系数；二分类 ASAS40 1:2 算例、Fleiss 连续性校正、脱落调整与方案写法
- [GOT-ni-hypothesis-direction](cards/design/GOT-ni-hypothesis-direction.md) — 非劣效 H₀ 的 ≤ / ≥ 取决于终点"好"的方向；CI 上限 / 下限与 Δ 的比较
- [CON-stratified-randomization](cards/design/CON-stratified-randomization.md) — 分层随机化不增加样本量（样本量为合并后的整体比较而算）；分层什么时候真正有用（大样本下大不均衡本就罕见；小样本、亚组、analyze as randomized、提高精确度）；过度分层的三个真正问题（不完整区组致均衡变差、稀疏单元格、误分层）；限制层数、合并类别、minimization、协变量调整；总层数 ≪ N / 区组大小；亚组须单独证明疗效时才加人
- [CON-prognostic-factor](cards/design/CON-prognostic-factor.md) — 预后因素（不论治疗都影响结局的基线特征）的例子与判断依据；强预后因素为何要分层（分期不均衡扭曲疗效的例子）；预后因素 vs 预测因素（HER2）及各自在设计中的用途
- [CON-simon-two-stage](cards/design/CON-simon-two-stage.md) — Simon 两阶段设计（Phase II 单臂）：第一阶段有效人数 ≤ r₁ 即因无效停止，总有效人数 > r 才宣布有效；由 p₀、p₁、α、β 经二项分布搜索 (n₁, r₁, n, r)；optimal（H₀ 下期望样本量最小）vs minimax（n 最小）；只因无效停、不因有效停；TASKIN 例子中对照组只用于核对 p₀
- [CON-non-comparative-design](cards/design/CON-non-comparative-design.md) — 非比较性设计：有多组甚至随机分组，但每组单独与预设标准比较（如 H₀: ORR ≤ 20%）；与比较性设计对比；randomized non-comparative phase II 中随机化的作用（减少选择偏倚、同期参照）；组间 HR / p 值为何只是名义的、探索性的；TLF 脚注写法、不做多重性校正、不用 "significant"
- [CON-single-arm-oncology](cards/design/CON-single-arm-oncology.md) — 肿瘤试验为什么常用单臂设计：肿瘤不会自发缩小（ORR vs 历史对照）、伦理、分子靶点人群小（篮式试验）、FDA 加速批准（ORR / DoR 替代终点）、Simon 两阶段；局限（历史对照偏倚、ORR ≠ OS、安全性无对照、PFS / OS 难解释）；监管收紧（Project FrontRunner、2023 指南草案、FDORA）；单臂 TLF（ORR + Clopper-Pearson、DoR KM、瀑布图 / 泳道图）

待建：事件数换算成总人数（入组 / 随访 / 脱落假设）、非劣效界值 Δ 的确定、期中分析与 alpha spending（O'Brien-Fleming、Pocock、Lan-DeMets）

## 大纲外主题

暂不属于以上 8 章的主题先放这里，后续再决定归属。

- [CON-dose-escalation-design](cards/design/CON-dose-escalation-design.md) — 一期剂量递增设计：MTD 与目标毒性率；3+3（规则）、CRM / BLRM / EWOC（模型）、BOIN（模型辅助，查表执行）对比；Project Optimus；一期其他统计分析与 R 包
- [WF-pregnancy-reporting](cards/safety/WF-pregnancy-reporting.md) — 妊娠报告与随访：24 小时内填妊娠报告表、随访到妊娠结局、伴侣怀孕需单独知情同意；试验结束 / 锁库后改走药物警戒（安全数据库、快速报告、DSUR / PSUR），EDC 与 SDTM 中可能看不到；报告期（约 5 个半衰期，男性加约 90 天，生物制剂更长）与超出报告期的处理
- [CON-incidence](cards/safety/CON-incidence.md) — 发生率 = 时间窗内新发事件的频率；累积发生率（比例）vs 人时发生率（per 100 person-years，暴露时长不等时更可比）；与 prevalence、event rate、EAIR 的区别；ADAE 汇总分子去重（每人计一次、取最严重）、分母为安全性集；Grade ≥ 3 AE 发生率的定义与公式
- [CON-subgroup-analysis](cards/methods/CON-subgroup-analysis.md) — 亚组分析问的是治疗效应在不同人群是否一致；treatment × subgroup 交互检验（logistic / Cox / ANCOVA 加交互项，LRT 或 Wald，df = k − 1）；定量 vs 定性交互；常见坑（功效低约需 4 倍样本、多重性 / 探索性、不比较亚组内 P 值、按分层因子定义的亚组要去掉该分层、切点预设、小亚组）；tern 函数与 `glm` + `anova(test = "LRT")`

待建：计数终点的负二项回归（如呼吸领域急性加重率）、一期 PK 统计（NCA、剂量比例性 power model、浓度-QTc）

## CDISC 数据标准

SDTM / ADaM 的结构、变量命名规则，以及各分析数据集里与统计分析直接相关的约定。

- [CON-cdisc-variable-naming](cards/cdisc/CON-cdisc-variable-naming.md) — 把 ADaM / SDTM 变量名拆成零件：主体词根（TRT、AE、PARAM、BASE、CHG、DCS / DCT、NR、CRIT、OCC、CNSR…）、时间零件（S / E、DT / TM / DTM / DTC、DY、DTF）、类型后缀（FL、N、C、CD、GR、CAT）、前缀（A、B、P、RF、`--`）、计划 / 实际与编号（P / A、xx、y、zz）、SDTM 结果类变量（ORRES、STRESC / STRESN、STNRLO…）、11 个拆解示例；同一字母在不同位置含义不同，最终以 define.xml 为准；易混片段 REL / RF / REAS / RES
- [CON-reference-date-study-day](cards/cdisc/CON-reference-date-study-day.md) — 参考日期是什么；SDTM `--DY` 相对 `RFSTDTC` 的算法（≥ 时 +1、< 时不加，没有 Day 0）与例子；DM 中 RFICDTC / RFXSTDTC / RFXENDTC / RFPENDTC 时间轴，RFSTDTC 由 sponsor 定义（多为首次用药日，也有随机化日）；ADaM 中 ADY 相对 `TRTSDT`
- [CON-partial-date-imputation](cards/cdisc/CON-partial-date-imputation.md) — `AESTDTC`（SDTM 字符型，可不完整）→ `ASTDT`（ADaM 数值型，按 SAP 填补）→ `ASTDTF`（填补标识：空 / D / M / Y）；为什么要分开；填补例子与保守原则（同月 / 同年时补成首次用药日，以免漏算 TEAE）；结束日期一般补最晚、`ASTDTM` / `ASTTMF`、listing 显示原始日期
- [CON-sdtm-epoch](cards/cdisc/CON-sdtm-epoch.md) — EPOCH 是记录所处的研究大阶段（词源、常见受控术语取值）；由试验设计域 TA / TE 与 SE 域的日期推出，不在 CRF 收集；Epoch / Element / Arm / Visit 的区别；ADaM 中改用 `APERIOD` / `APHASE` 与 `TRxxSDT` / `TRxxEDT` 按 SAP 规则划分；与 Unix epoch、训练轮次无关
- [CON-meddra-hierarchy](cards/cdisc/CON-meddra-hierarchy.md) — MedDRA 五层（LLT → PT → HLT → HLGT → SOC）与 "feeling sick" 编码示例；SDTM AE 的 12 个编码变量（PT 名称是 `AEDECOD` 而非 AEPT）；多轴与两个 SOC（`AESOC` 主 SOC、`AEBODSYS` 分析用 SOC）；TLF 中 SOC + PT 汇总；每年 3 月 / 9 月更新版本
- [CON-ae-severity-asev](cards/cdisc/CON-ae-severity-asev.md) — `AESEV`（SDTM 原始值）与 `ASEV`（ADAE 分析值）的区别；两者不同的情形（缺失按 SEVERE 填补、CTCAE 映射、数据清理）；`ASEVN` 与"按最严重程度汇总"每人每 PT 取最大值；severity（轻 / 中 / 重）≠ seriousness（`AESER`，SAE）
- [CON-ae-causality-arel](cards/cdisc/CON-ae-causality-arel.md) — `AEREL`（研究者判断的因果关系）与 `AREL`（分析值）；五级 / 二级取值与归并（UNLIKELY RELATED 归哪边看 SAP）、缺失按 RELATED 填补；药物相关 TEAE（ADR）表；`AERELNST`、多药时放 SUPPAE；研究者判断 ≠ 统计结论
- [CON-sae-criteria](cards/cdisc/CON-sae-criteria.md) — SAE 的六条标准（ICH E2A）与 SDTM 变量 `AESDTH` / `AESLIFE` / `AESHOSP` / `AESDISAB` / `AESCONG` / `AESMIE`，任一为 Y 则 `AESER = Y`；先天异常或出生缺陷的含义（男女受试者均适用）；实际中 `AESCONG` 极少为 Y、SAE listing 的呈现；`AESDISAB`（21 CFR 312.32 的"对正常生活能力的实质性破坏"，persistent vs significant，例子对照）；`AESMIE` 兜底条款（E2A 经典例子、EMA IME 列表、方案预设如 Hy's Law / AESI）

> ADTTE 的关键变量与 CNSR 方向目前写在 [CON-survival-analysis-overview](cards/methods/tte/CON-survival-analysis-overview.md#6-落到临床编程上)，删失相关的 CNSR / ADT / EVNTDESC / CNSDTDSC 写在 [CON-censoring](cards/methods/tte/CON-censoring.md#在-adtte-里怎么体现)。

## 非临床应用

统计方法在临床试验以外的领域（工程、互联网、金融等）怎么用，帮助理解方法本身。

- [CON-survival-analysis-non-clinical](cards/non-clinical/CON-survival-analysis-non-clinical.md) — 生存分析在工程、互联网、金融、保险、人力资源等 10 个领域的起点 / 事件 / 删失举例；可靠性分析、持续时间分析、事件史分析等别名；客户流失率直接相除为何有偏
- [CON-reliability-engineering](cards/non-clinical/CON-reliability-engineering.md) — 可靠性工程：制造业为何需要生存分析（大量删失）；寿命测试（B10、MTTF / MTBF、可靠度）、加速寿命试验与 AFT、保修数据分析（里程作时间轴）、预测性维护（时间依赖协变量 Cox）、供应商比较；与临床试验的区别（Weibull 参数模型、外推）；Weibull 形状参数与浴盆曲线
