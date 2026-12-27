# 工业三维感知周简报 / Industrial 3D Perception Weekly Brief

author： 周均扬

date： 2026.12.27

---

本期仅 1 项满足日期及证据门槛，不重复 CAB、FP-CVO 或 ARStereo。不对外发布。 /  One item met the date and evidence criteria; CAB, FP-CVO, and ARStereo are not repeated. Nothing was published externally.

## 1. R²: Geometric Regressors Are Effective Point Cloud Registration Learners

**日期与来源 / Date and sources:** 2026-12-22，arXiv v1，作者注明获 ICLR 2027 接收 / arXiv v1; authors report ICLR 2027 acceptance. [论文 / Paper](https://arxiv.org/abs/2612.37025) · [代码与权重 / Code and weights](https://github.com/DengH293/R2)

- **问题与方法 / Problem and method:** 对部分重叠扫描估计刚体位姿。一次前向推理将两帧映射到共享规范坐标，通过互为最近邻确定对应点，再用原始坐标作 Kabsch/SVD 求解，无需 RANSAC。 / Estimates rigid pose between partially overlapping scans. One forward pass maps both scans to a shared canonical frame; mutual nearest neighbors define matches, and Kabsch/SVD fits the transform in the original coordinates without RANSAC.
- **证据与局限 / Evidence and limits:** 原始权重、不使用测试时增强时，作者仓库报告 3DMatch 与 3DLoMatch 配准召回分别为 95.28% 和 81.63%。 / With the original checkpoint and no test-time augmentation, the repository reports 95.28% and 81.63% registration recall on 3DMatch and 3DLoMatch. 
- **成熟度 / Maturity:** 有公开权重与评测脚本的研究原型；参考环境依赖 NVIDIA GPU、CUDA 12.4 和自定义算子。 / Research prototype with public weights and evaluation scripts; the NVIDIA GPU, CUDA 12.4e.

**覆盖缺口 / Coverage gaps:** 未核实到本窗口符合门槛的 ToF/iToF、RGB-D/IR-D 外参标定、深度图处理或独立空间推理新条目。两项邻近结果不凑数：[iToF 传感器内禀不确定性](https://opg.optica.org/ao/abstract.cfm?uri=ao-66-13-C82) 的出版商在线日期为 12 月 16 日；[跨传感器点云表示](https://arxiv.org/abs/2612.30305) 的 v1 提交为 12 月 18 日，未核实是在上期之后首次公开。 / No qualifying in-window item was verified for ToF/iToF, RGB-D/IR-D extrinsics, depth-map processing, or standalone spatial reasoning. The two linked near-window items are unranked: the former was published online Dec 16; the latter was submitted Dec 18 and its first public appearance after the previous brief was not verified.

## 技术趋势 / Trend

趋势：学习式匹配可与显式刚体求解分离，便于记录和复核候选位姿。 / Learned matching can be separated from explicit rigid fitting, making candidate poses easier to log and audit.
