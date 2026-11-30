# 2026-W49｜AI 算力基础设施：从芯片采购走向系统交付

- 发布与证据截止：2026-11-30（Asia/Shanghai）
- 范围：AI 数据中心的加速器、服务器、网络、电力与散热；数据中心总体用电不等于 AI 专用用电。
- 性质：行业研究，不构成投资建议。

## 一页结论

1. **需求和投资规模正在扩大。** Alphabet 披露 2026 年第三季度资本开支为 514 亿美元，大部分用于技术基础设施；技术基础设施投资中约 65% 用于服务器与网络设备、35% 用于数据中心。资本开支并不等于当季新增可用算力。[Alphabet 财报电话会](https://abc.xyz/investor/events/event-details/2026/2026-Q3-Earnings-Call-2026-Ujou16CTw9/default.aspx)
2. **加速器收入增长与系统上线之间存在交付链。** NVIDIA 披露截至 2026 年 10 月 25 日的 2027 财年第三季度数据中心收入 1,076 亿美元，同比增长 110%；该指标是公司收入，不能视为行业总需求或已投入运行的容量。[NVIDIA 财报](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx)
3. **电力是重要约束。** IEA 估计全球数据中心 2025 年用电 485 TWh，基准情景预计 2030 年约 950 TWh；这是全部数据中心用电的预测，并非 AI 专用用电。[IEA](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
4. **判断：供电、网络与散热决定芯片何时转化为可售算力。** 电网建设、变压器、设备交付与站点许可可能限制投运速度；单台芯片峰值性能不足以衡量集群实际产出。[IEA 电网](https://www.iea.org/reports/electricity-2026/grids)

## 数据快照与口径

| 指标 | 数据 | 边界 |
| --- | --- | --- |
| 全球数据中心用电 | 2025 年估计 485 TWh；2030 年基准预测 950 TWh | 包括传统与 AI 数据中心，2030 年是预测。[IEA](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) |
| 美国数据中心用电 | 2030 年参考情景 649 TWh，占预计美国用电 11.8% | 模型预测，对设备出货、利用率和散热假设敏感。[美国能源部](https://www.energy.gov/documents/united-states-data-center-energy-usage-report-2025-update) |
| 电网建设周期 | 新电网规划、许可和建设可能需 5—15 年，数据中心通常 1—3 年 | 区域和项目差异大，不能用于推算单个项目工期。[IEA](https://www.iea.org/reports/electricity-2026/grids) |
| 设备厂商收入 | NVIDIA 2027 财年第三季度数据中心收入 1,076 亿美元 | 公司报告口径，不是新增装机容量。[NVIDIA](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx) |

## 需求、供给与产业链

训练和推理需求拉动加速器、内存、服务器、网络和机房建设。Alphabet 的实际资本开支显示服务器、网络和数据中心都占有重要份额，但单家公司数据不能代表行业平均。[Alphabet](https://abc.xyz/investor/events/event-details/2026/2026-Q3-Earnings-Call-2026-Ujou16CTw9/default.aspx)

IEA 指出燃气轮机、变压器、先进芯片与 IT 部件供应链趋紧，并网和审批可能延缓项目。推断：具备可确认供电、设备交期和系统集成能力的项目，可能比仅有采购计划的项目更快形成可用容量。[IEA](https://www.iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions)

竞争观察应覆盖集群互联、软件生态、有效利用率、散热、能耗与总拥有成本。高密度机架可能增加液冷需求，但公开资料不足以给出统一渗透率；应跟踪实际投运项目与维护成本，而非仅看产品发布。

## 情景与风险

| 情景 | 可能表现 | 观察指标 |
| --- | --- | --- |
| 基准 | 资本开支持续增长，但并网、设备与机房建设使投运分批兑现。 | 项目投运时间、可用 MW、集群利用率及云服务收入。 |
| 上行 | 并网和供应改善，推理需求带动容量消化。 | 供电合同、设备交期、已交付容量与客户使用量。 |
| 下行 | 电价、融资成本或供电约束上升，需求回报不及预期导致延期。 | 延期公告、资本开支下修、利用率、单位算力成本。 |

## 预测复盘

F-2026-001 至 F-2026-006 均未到首次复盘日，维持观察中；本周无到期项目。新增 F-2026-007、F-2026-008，分别跟踪容量约束披露与高密度项目散热配置，见[预测台账](../forecasts/FORECAST_LEDGER.md)。

## 来源与方法

采用 IEA、美国能源部及公司公开财报；区分历史估计、公司收入、资本开支和情景预测。并网、实际有效算力和项目回报缺少统一公开口径，不作未经证实的量化比较。下期轮动为新能源汽车供应链。
