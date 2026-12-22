**Incidence（发生率 / 发病率）**在流行病学和临床试验中，衡量的是在**特定时间窗口内**，处于风险人群中**新发**某事件（疾病、不良事件或终点）的频率。它的核心关键词是“新发”**和**“时间窗”。

### 两种核心表达形式

1. **累积发生率 / 发生比例（Cumulative Incidence / Incidence Proportion）**

$$\text{CI} = \frac{\text{观察期内新发事件的人数}}{\text{期初处于风险且无该事件的人群总数}}$$


* 取值范围通常为 `0` 到 `1`（或 `0%–100%`），依赖固定的随访周期（如 1 年、24 周或整个治疗期）。


2. **发生率密度 / 人时发生率（Incidence Rate / Person-Time Rate）**

$$\text{IR} = \frac{\text{观察期内新发事件数（或首发事件人数）}}{\text{各受试者累计风险人时（Person-Time at Risk）}}$$


* 常见单位如 `per 100 person-years`；当各组暴露时长差异明显时，比单纯百分比更具可比性。



### 常见易混概念对比

| 指标 | 核心含义 | 典型应用场景 |
| --- | --- | --- |
| **Incidence** | 观察期内**新发**事件的速度或比例 | 病因推断、AE 汇总、临床终点评估 |
| **Prevalence** | 某一时点或时期内**现存**病例占比 | 疾病负担、资源配置、基线患病水平 |
| **Event Rate（事件率）** | 单位时间内发生的总事件次数（含复发/多次） | 反复发作类指标（如住院次数、多次 AE） |
| **EAIR（暴露校正发生率）** | 按实际暴露时长调整后的发生率 | 跨臂暴露时间不对称的肿瘤/长期安全性分析 |

### 临床编程与统计中的落地提醒

* **分子去重**：在 `ADAE` 汇总表中，若按受试者统计发生率，同一受试者出现多次事件只计入分子 `1` 次（常按最大严重程度分级归类）。
* **分母界定**：通常为安全性分析集（Safety Population，如 ≥1 次给药）；若存在竞争风险或提前删失，需明确风险集排除规则。

“Incidence of Grade ≥3 events” means:

**The percentage of patients who experience at least one adverse event of Grade 3 or higher (severe or worse) during a clinical trial.**

In simpler terms, it measures how many patients experience severe or more serious adverse events.

- Grade 3: Severe
- Grade 4: Life-threatening
- Grade 5: Death

**Formula:**

\\[ \frac{\text{Number of patients with Grade ≥3 events}} {\text{Total number of patients}}\times100\\% \\]

Note: Each patient is counted only once, even if they experience multiple Grade ≥3 events.