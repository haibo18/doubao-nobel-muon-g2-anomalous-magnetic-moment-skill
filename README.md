# 缪子反常磁矩（g−2）精密测量与超出标准模型新物理

- 日期 / date: 2026-12-06 12:10 (Asia/Shanghai)
- 学科 / field: 物理学（粒子物理 / 低能精密测量）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

缪子（μ 子）是电子的第二代带电轻子，其磁矩可用朗德 g 因子刻画。定义反常磁矩

$$a_\mu = \frac{g-2}{2}$$

aμ 同时可被高精度实验测量与高精度标准模型（SM）理论计算，是检验标准模型、在低能区探测标准模型外新粒子或新相互作用的经典精密观测量。

- 早期在布鲁克海文国家实验室（BNL）的 E821 存储环实验给出的 aμ 测量值，与当时标准模型预言之间出现持续约 3.7σ 的张力；该存储环于 2013 年迁至费米实验室（Fermilab），以更高统计量与改进的探测器重复测量。
- 费米实验室 E989（Muon g−2 合作组）在 2018 年开始采集数据。2021 年 4 月 7 日发布 Run-1（2018 年数据）结果：aμ = 116592040(54)×10⁻¹¹，精度 0.46 ppm，与 2020 年理论共识预言的偏差为 4.2σ，确认了 BNL 观测到的偏离。
- 第二批 Run 2/3 结果发表于 Physical Review Letters 131(16):161802（2023），精度达 0.20 ppm。
- 2025 年 6 月 3 日，合作组发布 Run 4/5/6 终期结果，单批精度 139 ppb；Run 1–6 合并平均总不确定度 127 ppb，优于 140 ppb 的实验设计目标，世界平均 aμ 约为 1165920705(114)×10⁻¹¹。实验于 2023 年 7 月 9 日结束束流采集，六年共分析约 3220 亿个正电子。
- 理论侧：2020 年 Muon g−2 Theory Initiative 汇集 130 余位物理学家给出标准模型 aμ 共识预言。强子真空极化（HVP）领头阶贡献是理论不确定性的主要来源，目前数据驱动的色散关系评估（基于 e⁺e⁻→强子实验数据）与第一性原理格点 QCD 评估之间存在分歧；e⁺e⁻→π⁺π⁻ 截面的不同实验测量（含 CMD-3）之间也尚未完全一致。
- 同行认可：2026 年基础物理学突破奖（Breakthrough Prize in Fundamental Physics）授予在 CERN、BNL、Fermilab 开展缪子 g−2 测量的合作组，表彰其跨数十年的高精度实验贡献及其对超出标准模型新物理探索的推动。

该方向尚未获得诺贝尔奖；与已颁奖的希格斯机制（2013）、中微子振荡（2015）、超导量子电路（2025）、IceCube 天体物理高能中微子（2026）分属不同研究主题。

## 待解命题

核心开放问题：在综合强子真空极化理论不确定性、并计入各实验测量之间的系统误差关联之后，标准模型对 aμ 的理论预言是否仍与实验测量存在统计显著的偏差？若偏差成立，其是否可归因于标准模型之外的新粒子（如超对称伙伴、额外轻规范玻色子等）或新的相互作用通道？

在本仓库中，该命题仅以 Lean 4 开放命题占位（Topic.lean 中的 candidateStatement 以 True 占位，theorem candidate 以 sorry 标记为开放目标），不构成对上述物理问题的证明。

## 预期贡献

- 若实验与理论的偏差最终被确认成立，将是标准模型在低能区之外存在新物理的直接实验线索之一，可约束超对称、轻暗物质、额外规范相互作用等模型参数空间。
- 持续推进的精密测量与格点 QCD、色散关系计算相互对照，可压低强子真空极化理论不确定性，厘清现有张力究竟来自新物理还是理论输入数据的分歧。
- 测量方法学（存储环磁场标定、进动频率提取、正电子探测与系统误差控制）对其他低能精密实验与粒子探测技术有迁移价值。

## 局限与风险

- 偏差显著性依赖理论口径：按 2020 年数据驱动色散关系预言，实验与理论张力约 5.1σ；按近期格点 QCD 评估，两者仅相差约 1σ。目前尚不能将偏离表述为已确认的新物理发现。
- 理论输入存在未决分歧：e⁺e⁻→强子（尤其 π⁺π⁻ 末态）截面测量数据集之间相互矛盾，HVP 领头阶贡献的可靠评估仍在推进。
- 实验侧为大型合作组测量，最终结论依赖多批次数据合并、系统误差关联与交叉校验；本仓库不代表合作组官方立场。
- 本仓库选题仅基于公开研究热度、里程碑实验与既有同行奖项，不构成获奖预测，也不代表原创科研成果。

## 关键资料 References

1. Fermilab 新闻稿（2021-04-07，Run-1 首批结果）：https://news.fnal.gov/2021/04/first-results-from-fermilabs-muon-g-2-experiment-strengthen-evidence-of-new-physics/
2. Fermilab 会议报告（Run 2/3 测量）：https://lss.fnal.gov/archive/2025/conf/fermilab-conf-25-0116-ppd.pdf
3. Fermilab 会议报告（终期测量）：https://lss.fnal.gov/archive/2026/conf/fermilab-conf-26-0213-v.pdf
4. APS Physics, “Muon Experiment Calls It a Wrap”（2025）：https://physics.aps.org/articles/v18/150
5. 美因茨大学新闻稿（2025-06-03，终期最精确测量）：https://press.uni-mainz.de/muon-g-2-collaboration-announces-most-precise-measurement-of-the-anomalous-magnetic-moment-of-the-muon/
6. Breakthrough Prize 2026 获奖名单：https://breakthroughprize.org/News/98
7. PDG 2026 综述：Muon Anomalous Magnetic Moment：https://pdgaws2.lbl.gov/2026/reviews/rpp2026-rev-g-2-muon-anom-mag-moment.pdf
8. arXiv 综述：The Muon Magnetic Moment and Physics Beyond the Standard Model：https://arxiv.org/html/2507.09289v2

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，lean_lib 名为 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake、编译产物与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 诚实边界与许可

- “有望获奖”是基于公开热度、里程碑实验与既有同行奖项的选题判断，不构成对任何奖项结果的预测，也不代表原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。
- 本仓库不存储、不提交任何凭证、令牌或密码。
- 代码与文档以 Apache License 2.0 发布；详见 LICENSE 惯例与 Apache-2.0 条款。
