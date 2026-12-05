# vacuum-leak · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251205-20261204-starter-vacuum-leak/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251205-20261204-starter-vacuum-leak/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：帮我查找真空系统设计、检漏的论文
- **覆盖范围**：arXiv 2025-12-05 ~ 2026-12-04；顶会近 24 个月（2024-12-05 ~ 2026-12-04）
- **精选论文**：共 22 篇（精读 9 篇 · 速读 13 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

真空系统设计与检漏是支撑加速器、量子技术、航天与半导体等领域的共性工程方向，核心问题是在特定几何与材料约束下同时实现低漏率、低出气率与目标压强。当前技术脉络大致分为三类：一是以材料出气测量与抑制（烘烤、表面处理）为核心的真空获得与维持技术；二是以氦检漏、升压法、残余气体分析为代表的泄漏与出气诊断方法；三是面向特定应用（冷原子、加速器、低温系统）的腔体、密封与泵组构型优化。关键挑战在于漏率与出气率的定量区分、极高真空下局部压强的可靠测量，以及紧凑化、无磁化与低杂散场等应用约束下的系统级权衡。

**核心代表论文：**

- [Vacuum in Accelerators for Mechanical &amp; Materials Engineering](/20251205-20261204-starter-vacuum-leak/2601.11361v1-vacuum-in-accelerators-for-mechanical--materials-engineering)（`Arxiv2601` · 9.0分） — 面向机械与材料工程的加速器真空
- [A Room-Temperature Extreme High Vacuum System for Trapped-Ion Quantum Information Processing](/20251205-20261204-starter-vacuum-leak/2512.11794v2-a-room-temperature-extreme-high-vacuum-system-for-trapped-ion-quantum-information-processing)（`Arxiv2512` · 9.0分） — 用于囚禁离子量子信息处理的室温极高真空系统
- [Oxygen Outgassing Measurements and Mitigation for the RELICS Liquid Xenon Time Projection Chamber](/20251205-20261204-starter-vacuum-leak/2611.37424v1-oxygen-outgassing-measurements-and-mitigation-for-the-relics-liquid-xenon-time-projection-chamber)（`Arxiv2611` · 9.0分） — RELICS 液氙时间投影室的氧出气测量与抑制
- [Design, assembly, and initial test results of a cryostat for holographic characterization of microwave telescopes](/20251205-20261204-starter-vacuum-leak/2608.19337v1-design-assembly-and-initial-test-results-of-a-cryostat-for-holographic-characterization-of-microwave-telescopes)（`Arxiv2608` · 8.0分） — 用于微波望远镜全息表征的低温恒温器的设计、装配与初步测试结果
- [Voronoi-Based Vacuum Leakage Detection in Composite Manufacturing](/20251205-20261204-starter-vacuum-leak/2603.29980v1-voronoi-based-vacuum-leakage-detection-in-composite-manufacturing)（`Arxiv2603` · 7.0分） — 基于Voronoi图的复合材料制造中真空泄漏检测

## 1. 真空科学基础与系统级设计框架

该子方向提供真空工程的共同语言：气体流动、电导、抽速、出气与束流-真空相互作用。入门讲义将分散概念组织为可操作的设计框架，强调系统级权衡而非单一部件指标。系统级案例则展示如何从应用需求反推腔体几何、泵浦配置与材料工艺，例如通过分子流模拟最大化离子处有效抽速，或通过模块化铝腔设计兼顾大容积、无磁与极高真空。两者的差异在于前者给出通用设计原则，后者提供特定约束下的工程实现与验证路径。

**相关论文：**

- [Vacuum in Accelerators for Mechanical &amp; Materials Engineering](/20251205-20261204-starter-vacuum-leak/2601.11361v1-vacuum-in-accelerators-for-mechanical--materials-engineering)（`Arxiv2601` · 9.0分） — 面向机械与材料工程的加速器真空
- [A Room-Temperature Extreme High Vacuum System for Trapped-Ion Quantum Information Processing](/20251205-20261204-starter-vacuum-leak/2512.11794v2-a-room-temperature-extreme-high-vacuum-system-for-trapped-ion-quantum-information-processing)（`Arxiv2512` · 9.0分） — 用于囚禁离子量子信息处理的室温极高真空系统
- [A large nonmagnetic aluminum-and-Viton vacuum chamber suitable for vacuum pressures down into the extremely-high-vacuum (XHV) regime](/20251205-20261204-starter-vacuum-leak/2610.24262v1-a-large-nonmagnetic-aluminum-and-viton-vacuum-chamber-suitable-for-vacuum-pressures-down-into-the-extremely-high-vacuum-xhv-regime)（`Arxiv2610` · 9.0分） — 一种适用于低至极高真空（XHV）区压力的大型无磁铝与Viton真空腔

## 2. 材料出气测量与抑制工艺

出气是限制真空度与洁净度的主要源项，其定量表征与抑制是真空系统设计的核心环节。一类工作采用升压速率法结合残余气体分析测量材料氧专属性出气率，并研究温度依赖以估算低温负载；另一类工作从体扩散过程出发，通过高温热处理将不锈钢氢出气率降低到极低水平。两者共同表明，出气控制需要测量方法与工艺处理协同：测量给出源项输入，工艺处理决定可达到的极限。适用边界在于材料体系与温度区间不同，测量结果向实际系统外推时需考虑几何与烘烤历史。

**相关论文：**

- [Oxygen Outgassing Measurements and Mitigation for the RELICS Liquid Xenon Time Projection Chamber](/20251205-20261204-starter-vacuum-leak/2611.37424v1-oxygen-outgassing-measurements-and-mitigation-for-the-relics-liquid-xenon-time-projection-chamber)（`Arxiv2611` · 9.0分） — RELICS 液氙时间投影室的氧出气测量与抑制
- [A Room-Temperature Extreme High Vacuum System for Trapped-Ion Quantum Information Processing](/20251205-20261204-starter-vacuum-leak/2512.11794v2-a-room-temperature-extreme-high-vacuum-system-for-trapped-ion-quantum-information-processing)（`Arxiv2512` · 9.0分） — 用于囚禁离子量子信息处理的室温极高真空系统

## 3. 泄漏检测、定位与真空完整性鉴定

检漏方法按诊断对象可分为漏率定量与漏点定位两类。氦检漏通过迭代检查与焊缝修复可将系统漏率降低数个量级，是大型真空容器完整性鉴定的标准手段；基于Voronoi图的几何分区方法则从真空连接位置出发缩小潜在漏点搜索范围，适用于复合材料制造等人工排查场景。晶圆级微刀密封腔以低于细检漏灵敏度的漏率指标展示了封装级检漏的极限要求。这些工作的思路差异在于：前者依赖示踪气体与质谱定量，后者依赖几何先验与流量数据做概率定位，适用边界分别是大体积可抽空系统与平面构件制造过程。

**相关论文：**

- [Design, assembly, and initial test results of a cryostat for holographic characterization of microwave telescopes](/20251205-20261204-starter-vacuum-leak/2608.19337v1-design-assembly-and-initial-test-results-of-a-cryostat-for-holographic-characterization-of-microwave-telescopes)（`Arxiv2608` · 8.0分） — 用于微波望远镜全息表征的低温恒温器的设计、装配与初步测试结果
- [Voronoi-Based Vacuum Leakage Detection in Composite Manufacturing](/20251205-20261204-starter-vacuum-leak/2603.29980v1-voronoi-based-vacuum-leakage-detection-in-composite-manufacturing)（`Arxiv2603` · 7.0分） — 基于Voronoi图的复合材料制造中真空泄漏检测
- [Wafer-Scale Micro-Knife Sealed Vacuum Cells for Quantum Devices](/20251205-20261204-starter-vacuum-leak/2602.00390v2-wafer-scale-micro-knife-sealed-vacuum-cells-for-quantum-devices)（`Arxiv2602` · 9.0分） — 用于量子器件的晶圆级微刀密封真空腔

## 4. 面向量子与冷原子应用的紧凑真空腔与低杂散场设计

冷原子与量子器件对真空系统提出紧凑、无磁、低杂散场与长寿命的复合要求。MACOR玻璃陶瓷腔以低成本实现CF接口与高数值孔径视窗，并保持长期超高真空；增材制造钛腔将芯片化原子炉、光栅磁光阱芯片与微型泵集成于小体积封装；低杂散场离子泵构型则通过辅助永磁体与软磁挡场结构降低端口磁场，同时量化抽速损失。三者的共同挑战是部件功能集成与性能折中：密封材料、腔体几何与泵组磁场相互耦合，设计需在压强、磁场与体积之间做系统权衡。

**相关论文：**

- [MACOR glass-ceramic based UHV cell for quantum technology applications](/20251205-20261204-starter-vacuum-leak/2603.15444v1-macor-glass-ceramic-based-uhv-cell-for-quantum-technology-applications)（`Arxiv2603` · 8.0分） — 基于MACOR玻璃陶瓷的用于量子技术应用的超高真空腔
- [Miniaturized vacuum package for magneto-optical trapping of strontium](/20251205-20261204-starter-vacuum-leak/2609.09846v1-miniaturized-vacuum-package-for-magneto-optical-trapping-of-strontium)（`Arxiv2609` · 8.0分） — 用于锶磁光囚禁的小型化真空封装
- [Low stray-field ion pump configuration for cold atom experiments](/20251205-20261204-starter-vacuum-leak/2609.03570v1-low-stray-field-ion-pump-configuration-for-cold-atom-experiments)（`Arxiv2609` · 7.0分） — 用于冷原子实验的低杂散场离子泵构型

## 5. 专用真空腔体、窗口与馈通的部件级工程

部件级设计决定系统在极端条件下的可靠性。高压真空馈通的电场优化表明，商用部件中心导体直径偏小导致真空侧场强过高，通过解析与有限元分析可在不损害出气性能的前提下改装；大直径超薄氮化硅窗口兼顾软X射线透射与1 bar以上压差，需经真空与超压双重测试；兼容TEM样品杆的超高真空腔则解决无空气暴露传输与多手段联用的工程难题。这些工作共同说明，部件设计需在电、力、真空与光学等多物理约束下协同优化，验证手段（耐压测试、检漏、定位精度）与设计同等重要。

**相关论文：**

- [Electric Field Optimization of High-Voltage Vacuum Feedthroughs](/20251205-20261204-starter-vacuum-leak/2606.10232v2-electric-field-optimization-of-high-voltage-vacuum-feedthroughs)（`Arxiv2606` · 7.0分） — 高压真空馈通的电场优化
- [Characterization of large diameter ultra-thin vacuum windows for soft X-ray applications](/20251205-20261204-starter-vacuum-leak/2605.12234v2-characterization-of-large-diameter-ultra-thin-vacuum-windows-for-soft-x-ray-applications)（`Arxiv2605` · 6.0分） — 用于软X射线应用的大直径超薄真空窗的表征
- [Correlating electron microscopy and synchrotron X-ray measurements: design and implementation of a TEM-holder-compatible vacuum chamber at the Advanced Light Source](/20251205-20261204-starter-vacuum-leak/2611.35293v2-correlating-electron-microscopy-and-synchrotron-x-ray-measurements-design-and-implementation-of-a-tem-holder-compatible-vacuum-chamber-at-the-advanced-light-source)（`Arxiv2611` · 8.0分） — 关联电子显微术与同步辐射X射线测量：先进光源中兼容TEM样品杆的真空腔设计与实现

## 6. 真空失效传播与稀薄气体输运建模

真空系统安全设计与检漏策略需要预测失效后的气体传播行为。超导加速器真空破坏研究建立耦合可压缩气体动力学、凝结与低温传热的多维框架，揭示重复胞结构导致的阶梯状气体前沿与遍历时间标度律，并指出马赫盘声发射可能用于快速定位。机器学习视角则系统梳理稀薄气体输运建模的方法族与验证缺口，强调多区制、随机标签与实验锚点稀缺下的可信部署问题。两者分别从确定性仿真与数据驱动建模切入，共同构成真空系统预测性诊断的方法学基础。

**相关论文：**

- [Scaling laws for contamination traversal times during vacuum breaks in superconducting accelerators](/20251205-20261204-starter-vacuum-leak/2610.24876v1-scaling-laws-for-contamination-traversal-times-during-vacuum-breaks-in-superconducting-accelerators)（`Arxiv2610` · 6.0分） — 超导加速器真空破坏期间污染穿越时间的标度律
- [Machine learning for rarefied gas transport in vacuum and micro/nano systems: promise, pitfalls, and a verification agenda](/20251205-20261204-starter-vacuum-leak/2606.14039v1-machine-learning-for-rarefied-gas-transport-in-vacuum-and-micronano-systems-promise-pitfalls-and-a-verification-agenda)（`Arxiv2606` · 6.0分） — 真空与微/纳系统中稀薄气体输运的机器学习：前景、陷阱与验证议程

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [Vacuum in Accelerators for Mechanical &amp; Materials Engineering](/20251205-20261204-starter-vacuum-leak/2601.11361v1-vacuum-in-accelerators-for-mechanical--materials-engineering)（面向机械与材料工程的加速器真空）
   - **推荐理由**：以讲义形式系统梳理真空科学基本概念与加速器真空设计要点，是建立共同语言的最佳起点。
   - **信息与链接**：`Arxiv2601` · 2026-01-16 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2601.11361v1)

2. [A Room-Temperature Extreme High Vacuum System for Trapped-Ion Quantum Information Processing](/20251205-20261204-starter-vacuum-leak/2512.11794v2-a-room-temperature-extreme-high-vacuum-system-for-trapped-ion-quantum-information-processing)（用于囚禁离子量子信息处理的室温极高真空系统）
   - **推荐理由**：展示从应用需求出发进行腔体几何、泵浦配置与烘烤工艺的系统级设计，可学习完整的真空工程推理链。
   - **信息与链接**：`Arxiv2512` · 2025-12-12 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2512.11794v2)

3. [A large nonmagnetic aluminum-and-Viton vacuum chamber suitable for vacuum pressures down into the extremely-high-vacuum (XHV) regime](/20251205-20261204-starter-vacuum-leak/2610.24262v1-a-large-nonmagnetic-aluminum-and-viton-vacuum-chamber-suitable-for-vacuum-pressures-down-into-the-extremely-high-vacuum-xhv-regime)（一种适用于低至极高真空（XHV）区压力的大型无磁铝与Viton真空腔）
   - **推荐理由**：提供模块化铝腔与双O圈密封的实用设计案例，理解大容积、无磁与极高真空如何兼顾。
   - **信息与链接**：`Arxiv2610` · 2026-10-16 · 评分 9.0 · [原文](https://arxiv.org/pdf/2610.24262v1)

### 第二阶段 · 进阶精读

4. [Oxygen Outgassing Measurements and Mitigation for the RELICS Liquid Xenon Time Projection Chamber](/20251205-20261204-starter-vacuum-leak/2611.37424v1-oxygen-outgassing-measurements-and-mitigation-for-the-relics-liquid-xenon-time-projection-chamber)（RELICS 液氙时间投影室的氧出气测量与抑制）
   - **推荐理由**：学习升压速率法结合残余气体分析测量材料出气率的实验方法及其温度依赖分析。
   - **信息与链接**：`Arxiv2611` · 2026-11-27 · 评分 9.0 · [原文](https://arxiv.org/pdf/2611.37424v1)

5. [Design, assembly, and initial test results of a cryostat for holographic characterization of microwave telescopes](/20251205-20261204-starter-vacuum-leak/2608.19337v1-design-assembly-and-initial-test-results-of-a-cryostat-for-holographic-characterization-of-microwave-telescopes)（用于微波望远镜全息表征的低温恒温器的设计、装配与初步测试结果）
   - **推荐理由**：通过大型低温恒温器的氦检漏与焊缝修复案例，理解漏率定量与完整性鉴定的工程流程。
   - **信息与链接**：`Arxiv2608` · 2026-08-19 · 评分 8.0 · [原文](https://arxiv.org/pdf/2608.19337v1)

6. [Voronoi-Based Vacuum Leakage Detection in Composite Manufacturing](/20251205-20261204-starter-vacuum-leak/2603.29980v1-voronoi-based-vacuum-leakage-detection-in-composite-manufacturing)（基于Voronoi图的复合材料制造中真空泄漏检测）
   - **推荐理由**：了解基于几何先验与流量数据的漏点定位思路，补充检漏中概率定位这一技术路线。
   - **信息与链接**：`Arxiv2603` · 2026-03-31 · 评分 7.0 · [PDF](https://arxiv.org/pdf/2603.29980v1)

7. [Wafer-Scale Micro-Knife Sealed Vacuum Cells for Quantum Devices](/20251205-20261204-starter-vacuum-leak/2602.00390v2-wafer-scale-micro-knife-sealed-vacuum-cells-for-quantum-devices)（用于量子器件的晶圆级微刀密封真空腔）
   - **推荐理由**：以晶圆级微刀密封展示封装级低漏率指标与检漏灵敏度极限，理解检漏要求的尺度差异。
   - **信息与链接**：`Arxiv2602` · 2026-01-30 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2602.00390v2)

8. [MACOR glass-ceramic based UHV cell for quantum technology applications](/20251205-20261204-starter-vacuum-leak/2603.15444v1-macor-glass-ceramic-based-uhv-cell-for-quantum-technology-applications)（基于MACOR玻璃陶瓷的用于量子技术应用的超高真空腔）
   - **推荐理由**：学习MACOR玻璃陶瓷腔的低成本设计与长期超高真空验证，适合作为紧凑腔体设计的入门案例。
   - **信息与链接**：`Arxiv2603` · 2026-03-16 · 评分 8.0 · [PDF](https://arxiv.org/pdf/2603.15444v1)

### 第三阶段 · 专题拓展

9. [Miniaturized vacuum package for magneto-optical trapping of strontium](/20251205-20261204-starter-vacuum-leak/2609.09846v1-miniaturized-vacuum-package-for-magneto-optical-trapping-of-strontium)（用于锶磁光囚禁的小型化真空封装）
   - **推荐理由**：展示增材制造钛腔与芯片化部件的系统集成，理解真空系统小型化的部件协同设计。
   - **信息与链接**：`Arxiv2609` · 2026-09-09 · 评分 8.0 · [原文](https://arxiv.org/pdf/2609.09846v1)

10. [Low stray-field ion pump configuration for cold atom experiments](/20251205-20261204-starter-vacuum-leak/2609.03570v1-low-stray-field-ion-pump-configuration-for-cold-atom-experiments)（用于冷原子实验的低杂散场离子泵构型）
   - **推荐理由**：深入低杂散场离子泵的磁补偿与挡场结构设计，掌握真空泵组与冷原子实验的磁场兼容性权衡。
   - **信息与链接**：`Arxiv2609` · 2026-09-03 · 评分 7.0 · [原文](https://arxiv.org/pdf/2609.03570v1)

11. [Electric Field Optimization of High-Voltage Vacuum Feedthroughs](/20251205-20261204-starter-vacuum-leak/2606.10232v2-electric-field-optimization-of-high-voltage-vacuum-feedthroughs)（高压真空馈通的电场优化）
   - **推荐理由**：以高压馈通为例学习电场有限元优化与出气性能协同的部件级设计流程。
   - **信息与链接**：`Arxiv2606` · 2026-06-08 · 评分 7.0 · [PDF](https://arxiv.org/pdf/2606.10232v2)

12. [Characterization of large diameter ultra-thin vacuum windows for soft X-ray applications](/20251205-20261204-starter-vacuum-leak/2605.12234v2-characterization-of-large-diameter-ultra-thin-vacuum-windows-for-soft-x-ray-applications)（用于软X射线应用的大直径超薄真空窗的表征）
   - **推荐理由**：了解大直径超薄真空窗的耐压与透射表征方法，补充窗口类部件的验证思路。
   - **信息与链接**：`Arxiv2605` · 2026-05-12 · 评分 6.0 · [PDF](https://arxiv.org/pdf/2605.12234v2)

13. [Correlating electron microscopy and synchrotron X-ray measurements: design and implementation of a TEM-holder-compatible vacuum chamber at the Advanced Light Source](/20251205-20261204-starter-vacuum-leak/2611.35293v2-correlating-electron-microscopy-and-synchrotron-x-ray-measurements-design-and-implementation-of-a-tem-holder-compatible-vacuum-chamber-at-the-advanced-light-source)（关联电子显微术与同步辐射X射线测量：先进光源中兼容TEM样品杆的真空腔设计与实现）
   - **推荐理由**：学习兼容TEM样品杆的超高真空腔设计，理解无空气暴露传输与多手段联用的工程实现。
   - **信息与链接**：`Arxiv2611` · 2026-11-25 · 评分 8.0 · [原文](https://arxiv.org/pdf/2611.35293v2) / [原文](https://arxiv.org/pdf/2611.35293v1)

14. [Scaling laws for contamination traversal times during vacuum breaks in superconducting accelerators](/20251205-20261204-starter-vacuum-leak/2610.24876v1-scaling-laws-for-contamination-traversal-times-during-vacuum-breaks-in-superconducting-accelerators)（超导加速器真空破坏期间污染穿越时间的标度律）
   - **推荐理由**：从失效传播角度理解真空破坏后的气体动力学与标度律，为安全设计与快速定位提供预测工具。
   - **信息与链接**：`Arxiv2610` · 2026-10-17 · 评分 6.0 · [原文](https://arxiv.org/pdf/2610.24876v1)

15. [Machine learning for rarefied gas transport in vacuum and micro/nano systems: promise, pitfalls, and a verification agenda](/20251205-20261204-starter-vacuum-leak/2606.14039v1-machine-learning-for-rarefied-gas-transport-in-vacuum-and-micronano-systems-promise-pitfalls-and-a-verification-agenda)（真空与微/纳系统中稀薄气体输运的机器学习：前景、陷阱与验证议程）
   - **推荐理由**：以方法学视角审视稀薄气体输运建模的验证缺口，适合在掌握仿真工具后反思可信度边界。
   - **信息与链接**：`Arxiv2606` · 2026-06-12 · 评分 6.0 · [PDF](https://arxiv.org/pdf/2606.14039v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（9 篇）

1. [Oxygen Outgassing Measurements and Mitigation for the RELICS Liquid Xenon Time Projection Chamber](/20251205-20261204-starter-vacuum-leak/2611.37424v1-oxygen-outgassing-measurements-and-mitigation-for-the-relics-liquid-xenon-time-projection-chamber)（`Arxiv2611` · 9.0分）
   - RELICS 液氙时间投影室的氧出气测量与抑制
   - 升压速率法结合残余气体分析测量氧出气率
2. [A large nonmagnetic aluminum-and-Viton vacuum chamber suitable for vacuum pressures down into the extremely-high-vacuum (XHV) regime](/20251205-20261204-starter-vacuum-leak/2610.24262v1-a-large-nonmagnetic-aluminum-and-viton-vacuum-chamber-suitable-for-vacuum-pressures-down-into-the-extremely-high-vacuum-xhv-regime)（`Arxiv2610` · 9.0分）
   - 一种适用于低至极高真空（XHV）区压力的大型无磁铝与Viton真空腔
   - 采用双Viton O圈密封、可进入极高真空区的大型铝真空腔室
3. [Wafer-Scale Micro-Knife Sealed Vacuum Cells for Quantum Devices](/20251205-20261204-starter-vacuum-leak/2602.00390v2-wafer-scale-micro-knife-sealed-vacuum-cells-for-quantum-devices)（`Arxiv2602` · 9.0分）
   - 用于量子器件的晶圆级微刀密封真空腔
   - 晶圆级低漏率低渗透密封真空腔
4. [Vacuum in Accelerators for Mechanical &amp; Materials Engineering](/20251205-20261204-starter-vacuum-leak/2601.11361v1-vacuum-in-accelerators-for-mechanical--materials-engineering)（`Arxiv2601` · 9.0分）
   - 面向机械与材料工程的加速器真空
   - 系统讲解真空科学基础、出气、抽气及加速器真空系统设计与调试
5. [A Room-Temperature Extreme High Vacuum System for Trapped-Ion Quantum Information Processing](/20251205-20261204-starter-vacuum-leak/2512.11794v2-a-room-temperature-extreme-high-vacuum-system-for-trapped-ion-quantum-information-processing)（`Arxiv2512` · 9.0分）
   - 用于囚禁离子量子信息处理的室温极高真空系统
   - 极高真空腔体几何与泵浦优化及烘烤降低出气
6. [Correlating electron microscopy and synchrotron X-ray measurements: design and implementation of a TEM-holder-compatible vacuum chamber at the Advanced Light Source](/20251205-20261204-starter-vacuum-leak/2611.35293v2-correlating-electron-microscopy-and-synchrotron-x-ray-measurements-design-and-implementation-of-a-tem-holder-compatible-vacuum-chamber-at-the-advanced-light-source)（`Arxiv2611` · 8.0分）
   - 关联电子显微术与同步辐射X射线测量：先进光源中兼容TEM样品杆的真空腔设计与实现
   - 兼容TEM样品杆的超高真空腔设计与实现
7. [Miniaturized vacuum package for magneto-optical trapping of strontium](/20251205-20261204-starter-vacuum-leak/2609.09846v1-miniaturized-vacuum-package-for-magneto-optical-trapping-of-strontium)（`Arxiv2609` · 8.0分）
   - 用于锶磁光囚禁的小型化真空封装
   - 增材制造钛真空腔、定制法兰与微型真空泵的紧凑真空封装设计
8. [Design, assembly, and initial test results of a cryostat for holographic characterization of microwave telescopes](/20251205-20261204-starter-vacuum-leak/2608.19337v1-design-assembly-and-initial-test-results-of-a-cryostat-for-holographic-characterization-of-microwave-telescopes)（`Arxiv2608` · 8.0分）
   - 用于微波望远镜全息表征的低温恒温器的设计、装配与初步测试结果
   - 焊接铝真空腔低温恒温器的室温真空鉴定
9. [MACOR glass-ceramic based UHV cell for quantum technology applications](/20251205-20261204-starter-vacuum-leak/2603.15444v1-macor-glass-ceramic-based-uhv-cell-for-quantum-technology-applications)（`Arxiv2603` · 8.0分）
   - 基于MACOR玻璃陶瓷的用于量子技术应用的超高真空腔
   - 紧凑超高真空兼容腔室的设计与搭建

### 速读区（13 篇）

1. [A transfer-rod-mounted rotatable sample holder enabling a compact modular vacuum system for ion-beam milling, oblique magnetron sputtering, and co-sputtering](/20251205-20261204-starter-vacuum-leak/2609.17220v1-a-transfer-rod-mounted-rotatable-sample-holder-enabling-a-compact-modular-vacuum-system-for-ion-beam-milling-oblique-magnetron-sputtering-and-co-sputtering)（`Arxiv2609` · 7.0分）
   - 一种安装在传样杆上的可旋转样品架，使紧凑型模块化真空系统能够进行离子束铣削、倾斜磁控溅射与共溅射
   - 实现紧凑模块化真空系统的多功能样品架
2. [Design and commissioning of a windowless gas-target system for high-current beams at JUNA](/20251205-20261204-starter-vacuum-leak/2609.08782v1-design-and-commissioning-of-a-windowless-gas-target-system-for-high-current-beams-at-juna)（`Arxiv2609` · 7.0分）
   - 用于JUNA高流强束流的无窗气体靶系统的设计与调试
   - 采用三级差分抽气与稳定气压控制的无窗气体靶系统
3. [Low stray-field ion pump configuration for cold atom experiments](/20251205-20261204-starter-vacuum-leak/2609.03570v1-low-stray-field-ion-pump-configuration-for-cold-atom-experiments)（`Arxiv2609` · 7.0分）
   - 用于冷原子实验的低杂散场离子泵构型
   - 面向超高真空端口的低杂散磁场离子泵构型设计
4. [A low-temperature ultra-high-vacuum scanning probe microscope with in situ electronic transport capabilities: from macro to nano in 10 minutes](/20251205-20261204-starter-vacuum-leak/2607.29099v1-a-low-temperature-ultra-high-vacuum-scanning-probe-microscope-with-in-situ-electronic-transport-capabilities-from-macro-to-nano-in-10-minutes)（`Arxiv2607` · 7.0分）
   - 具有原位电子输运能力的低温超高真空扫描探针显微镜：10分钟内从宏观到纳米
   - 低温超高真空系统平台的设计与工程实现
5. [Quantum Transport and Apparent Work Function Distributions of Atomic Contacts via a 3D-Printed High-Vacuum Platform](/20251205-20261204-starter-vacuum-leak/2607.14074v1-quantum-transport-and-apparent-work-function-distributions-of-atomic-contacts-via-a-3d-printed-high-vacuum-platform)（`Arxiv2607` · 7.0分）
   - 基于3D打印高真空平台的原子接触量子输运与表观功函数分布
   - 低成本3D打印高真空平台的设计
6. [An integrated ultrahigh vacuum cluster tool for diamond surface science and single nitrogen-vacancy center measurements](/20251205-20261204-starter-vacuum-leak/2606.13961v1-an-integrated-ultrahigh-vacuum-cluster-tool-for-diamond-surface-science-and-single-nitrogen-vacancy-center-measurements)（`Arxiv2606` · 7.0分）
   - 用于金刚石表面科学与单个氮-空位中心测量的集成超高真空集群工具
   - 自主设计的多腔室超高真空集成系统
7. [Electric Field Optimization of High-Voltage Vacuum Feedthroughs](/20251205-20261204-starter-vacuum-leak/2606.10232v2-electric-field-optimization-of-high-voltage-vacuum-feedthroughs)（`Arxiv2606` · 7.0分）
   - 高压真空馈通的电场优化
   - 在不损害放气性能的前提下优化高压真空馈通部件
8. [Preparation of quasi-two-dimensional Bose mixture of ultracold &#36;^{23}&#36;Na and &#36;^{87}&#36;Rb atoms](/20251205-20261204-starter-vacuum-leak/2604.18072v2-preparation-of-quasi-two-dimensional-bose-mixture-of-ultracold-23na-and-87rb-atoms)（`Arxiv2604` · 7.0分）
   - 超冷&#36;^{23}&#36;Na和&#36;^{87}&#36;Rb原子准二维玻色混合物的制备
   - 描述冷原子实验真空系统与装置的设计
9. [Voronoi-Based Vacuum Leakage Detection in Composite Manufacturing](/20251205-20261204-starter-vacuum-leak/2603.29980v1-voronoi-based-vacuum-leakage-detection-in-composite-manufacturing)（`Arxiv2603` · 7.0分）
   - 基于Voronoi图的复合材料制造中真空泄漏检测
   - 基于Voronoi图定位真空泄漏位置
10. [Scaling laws for contamination traversal times during vacuum breaks in superconducting accelerators](/20251205-20261204-starter-vacuum-leak/2610.24876v1-scaling-laws-for-contamination-traversal-times-during-vacuum-breaks-in-superconducting-accelerators)（`Arxiv2610` · 6.0分）
   - 超导加速器真空破坏期间污染穿越时间的标度律
   - 加速器真空系统失真空的气体动力学与污染传播
11. [Machine learning for rarefied gas transport in vacuum and micro/nano systems: promise, pitfalls, and a verification agenda](/20251205-20261204-starter-vacuum-leak/2606.14039v1-machine-learning-for-rarefied-gas-transport-in-vacuum-and-micronano-systems-promise-pitfalls-and-a-verification-agenda)（`Arxiv2606` · 6.0分）
   - 真空与微/纳系统中稀薄气体输运的机器学习：前景、陷阱与验证议程
   - 面向真空系统稀薄气体输运的机器学习建模与验证
12. [Characterization of large diameter ultra-thin vacuum windows for soft X-ray applications](/20251205-20261204-starter-vacuum-leak/2605.12234v2-characterization-of-large-diameter-ultra-thin-vacuum-windows-for-soft-x-ray-applications)（`Arxiv2605` · 6.0分）
   - 用于软X射线应用的大直径超薄真空窗的表征
   - 超薄真空窗口经真空与超压测试验证其完整性
13. [Venting and Outgassing Simulations of Pressurized Lunar Modules: Contamination of the Lunar Environment](/20251205-20261204-starter-vacuum-leak/2602.15046v1-venting-and-outgassing-simulations-of-pressurized-lunar-modules-contamination-of-the-lunar-environment)（`Arxiv2602` · 6.0分）
   - 加压月球舱的排气与出气模拟：月球环境污染
   - 用DSMC模拟气闸排气与出气造成的月表污染
