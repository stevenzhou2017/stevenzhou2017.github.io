# 工业三维感知每周研究简报｜Industrial 3D Perception Weekly Brief

author： 周均扬

date： 2026.11.27

---

> **结论 / Bottom line:** 本周最值得投入工程资源的是：把 iToF 像素级不确定性转化为可审计质量信号；统一几何基础模型的评测协议；在 Jetson 级平台上验证全景 LiDAR–相机 SLAM 的资源与失效边界。三者均可增强 WONSOR Safety OS 的诊断或验证能力，但都不足以单独承担安全功能。

## Top 3 排名 / Ranking

| 排名 | 工作 / Work | 工业价值 / Industrial value | 建议 / Action |
|---:|---|---|---|
| 1 | Reliable iToF Depth Sensing via Sensor-Intrinsic Uncertainty Modeling and State-Space Restoration | 将传感器内禀噪声转化为逐像素深度置信度；适合质量分级、回归测试与降级触发 / Converts intrinsic sensor noise into per-pixel depth confidence for quality grading, regression tests, and degradation triggers | **复现 + 基准测试 / Reproduce + benchmark** |
| 2 | SpatialArena: Where Do Geometric Foundation Models Stand? | 揭示对齐策略可主导榜单结果 | **集成评测协议 / Integrate evaluation protocol** |
| 3 | GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM | 给出 Orin NX 上的速度、显存和 OOM 证据；贴近多传感器部署约束 / Reports speed, memory, and OOM evidence on Orin NX under multi-sensor deployment constraints | **边缘平台基准 / Benchmark on edge** |

## 1. Reliable iToF Depth Sensing via Sensor-Intrinsic Uncertainty Modeling and State-Space Restoration

- **日期与来源 / Date & source:** 2026-11-24，*Applied Optics* 正式接收并上线早期版本；[DOI 10.1364/AO.619818](https://doi.org/10.1364/AO.619818)；[arXiv:2609.05507](https://arxiv.org/abs/2609.05507)（初稿 2026-08-29）。本周的实质更新是同行评审接收 / Formally accepted and posted by *Applied Optics*; peer-reviewed acceptance is the material update this week.
- **问题 / Problem:** iToF 深度恢复通常把噪声当作同方差残差，无法表达不同像素、信号强度和 tap 响应导致的测距可靠性差异 / iToF restoration often assumes homoscedastic residuals and misses pixel-, signal-, and tap-dependent ranging reliability.
- **方法 / Method:** 由标定后的 tap 响应、回波强度与传感器噪声统计推导面向深度的加权最小二乘不确定性；用该不确定性进行异方差数据合成与监督；DVSS 网络结合状态空间全局建模和局部卷积 / Derives depth-oriented WLS uncertainty from calibrated tap responses, returned signal levels, and sensor noise; uses it for heteroscedastic synthesis/supervision; DVSS combines state-space global modeling with local convolution.
- **证据 / Evidence:** 报告合成数据 **40.85 dB PSNR、2.54 mm MAE**，真实 iToF **35.42 dB、4.87 mm MAE**；内部原型的不确定性模型报告 **MAPE 7.7%、R² 0.93**，真实集约 200 个场景 / Reports 40.85 dB/2.54 mm on synthetic and 35.42 dB/4.87 mm on real iToF; uncertainty-model MAPE 7.7%, R² 0.93 on an in-house prototype, with about 200 real scenes.
- **局限 / Limitations:** 未系统覆盖多径、运动伪影、温漂、不同调制频率/曝光组合和嵌入式吞吐；数据与原型域较窄 / Does not systematically address multipath, motion artifacts, thermal drift, modulation/exposure combinations, or embedded throughput; dataset and prototype domain are narrow.
- **工程成熟度 / Maturity:** **TRL 3–4（研究原型）/ research prototype**。已有真实传感器证据和正式论文，但尚无公开跨设备校准包、SDK 或安全论证 / Real-sensor evidence and peer review exist, but no public cross-device calibration package, SDK, or safety case.

## 2. SpatialArena: Where Do Geometric Foundation Models Stand?

- **日期与来源 / Date & source:** 2026-11-24；[arXiv:2611.32816](https://arxiv.org/abs/2611.32816) / Published 2026-11-24.
- **问题 / Problem:** 单目深度、位姿、重建和 SLAM 论文使用不同对齐、有效像素和数据划分，导致模型排名不可比，甚至掩盖失败 / Inconsistent alignment, valid-pixel rules, and splits make depth/pose/reconstruction/SLAM rankings incomparable and can hide failures.
- **方法 / Method:** 统一 5 类任务、23 个公开数据集、418,929 张图像和 52 个模型；在模型原生输出空间采用确定性的 Huber-IRLS 对齐，非有限预测计为失败，并审计训练数据重叠 / Unifies five tasks, 23 public datasets, 418,929 images, and 52 models; uses deterministic Huber-IRLS in each model's native output space, counts non-finite predictions as failures, and audits training overlap.
- **证据 / Evidence:** 错误的输出空间拟合可使深度误差接近 **3×**；常用轨迹对齐可把失败模型的误差低估最多 **2.6×**。没有模型在所有数据集领先，长序列仍明显困难 / Fitting in the wrong output space can nearly triple depth error; standard trajectory alignment can understate failing-model error by up to 2.6×. No model leads everywhere, and long recordings remain difficult.
- **局限 / Limitations:** 部分任务只比较少量模型；商业 VLM 仅以稀疏查询评估单目深度；公开工具箱/榜单在论文中仍表述为“将发布” / Some tasks include few models; commercial VLMs are tested only on sparse monocular-depth queries; the toolbox/leaderboard is described as forthcoming.
- **工程成熟度 / Maturity:** **TRL 4（评测框架）/ evaluation framework**。方法定义较完整，但工具可用性和持续维护仍待确认 / Methodology is detailed, but tool availability and maintenance remain to be confirmed.

## 3. GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM

- **日期与来源 / Date & source:** v1 2026-11-24，v2 2026-11-25；[arXiv:2611.32335](https://arxiv.org/abs/2611.32335) / v1 published Nov 24, revised Nov 25.
- **问题 / Problem:** 全景相机在畸变、弱光和动态场景中难以与稀疏 LiDAR 深度稳定融合；稠密高斯地图又容易超出边缘平台资源 / Stable fusion of panoramic imagery and sparse LiDAR depth is difficult under distortion, low light, and dynamics; dense Gaussian maps can exceed edge resources.
- **方法 / Method:** 在球面域融合 LiDAR、IMU 与全景图像；用视觉特征补充 LiDAR 盲区，引入 Patch Brightness Uncertainty，以及深度感知地图扩展与裁剪（DAEP）/ Fuses LiDAR, IMU, and panoramic imagery in the spherical domain; adds visual features in LiDAR blind zones, Patch Brightness Uncertainty, and depth-aware map extension/pruning.
- **证据 / Evidence:** 相对全景基线，平均 PSNR 提升 **5.56–9.10 dB**，Depth-L1 降低 **71.9–83.9%**。Jetson Orin NX 16 GB、FP16、512×256 下，WHOLE 前端约 **6.40 Hz**、后端 **0.51 keyframes/s**、RSS **7.85 GiB**；37 条序列中 **4 条 OOM**，峰值物理内存 **14.82 GiB** / Reports large rendering/depth gains; on Orin NX, frontend 6.40 Hz, backend 0.51 keyframes/s, RSS 7.85 GiB, with 4/37 sequences OOM and 14.82 GiB peak physical memory.
- **局限 / Limitations:** 几何只在有 LiDAR 参考深度处验证；全景拼接和时间对齐误差仍存在；边缘配置图像质量明显下降，且未形成安全证据 / Geometry is evaluated only where LiDAR reference exists; stitching and temporal-alignment errors remain; edge settings reduce quality and do not constitute safety evidence.
- **工程成熟度 / Maturity:** **TRL 3–4（可运行研究系统）/ runnable research system**。有公开数据与嵌入式报告，但资源余量、确定性和故障恢复不足 / Public data and embedded results exist, but resource headroom, determinism, and recovery are insufficient.

## 值得跟踪 / Watch item

### An Image Detectability Field as a Viewpoint Utility for 2D–3D Localization in Sparse Maps

- **日期与来源 / Date & source:** 2026-11-25；[arXiv:2611.34139](https://arxiv.org/abs/2611.34139).
- **摘要 / Summary:** 从局部地图几何预测 SuperPoint 可检测概率，用于稀疏地标选择和主动视点规划；合成集定位成功率约提升 2.0–2.2 个百分点，真实 SceneFun3D 规划提升约 0.8–1.8 个百分点 / Predicts SuperPoint detectability from local geometry for landmark selection and active viewpoints; gains are about 2 points synthetic and 0.8–1.8 points on SceneFun3D.
- **限制与成熟度 / Limits & maturity:** 增益较小、只验证固定 SuperPoint + EPnP-RANSAC，未报告运行时；真实数据深度较理想。**TRL 2–3** / Small gains, fixed detector/localizer, no runtime, and relatively ideal depth.
- **建议 / Recommendation:** **跟踪、暂缓集成 / Track, defer integration.** 可用于“下一最佳视点”辅助恢复，但不能替代定位置信度或安全停机逻辑 / Useful for next-best-view recovery, not as a substitute for localization confidence or safe-stop logic.

## 技术趋势 / Technology trends

1. **不确定性正从网络附加输出转向传感器物理量 / Uncertainty is moving from an auxiliary network head toward sensor-grounded quantities.** 工业价值在于可校准、可分桶验证和可追溯，而不只是平均误差更低 / Industrial value comes from calibration, coverage tests, and traceability—not just lower mean error.
2. **评测协议本身成为关键技术 / Evaluation protocol is becoming a core technology.** 对齐自由度、无效输出处理和训练重叠足以改变结论；安全相关评测必须冻结这些选择 / Alignment freedom, invalid-output handling, and training overlap can change conclusions; safety-related evaluations must freeze them.
3. **“可在边缘设备运行”不等于“可部署” / Running on edge hardware is not deployment readiness.** OOM、p99 延迟、后台滞后和长时漂移需要作为产品指标 / OOM, p99 latency, backend lag, and long-duration drift must be product metrics.


## 选择说明 / Selection note
本期仅纳入具有本周新发布、修订或正式接收记录且能提供可核查工程证据的工作；未发现达到同等门槛的新 RGB-D/IR-D 标定论文，因此不以旧条目补位。iToF 条目虽有更早预印本，但本周的同行评审接收构成实质更新 / Items require a new publication, revision, or formal acceptance this week plus checkable engineering evidence. No new RGB-D/IR-D calibration work met the same bar. The iToF preprint is older, but this week's peer-reviewed acceptance is a material update.
