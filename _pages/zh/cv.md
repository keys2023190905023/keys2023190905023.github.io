---
title: "个人简历"
lang: zh-CN
permalink: /zh/cv/
english_url: /cv/
excerpt: "刘倡言的教育背景、科研经历与工程实践。"
---

## 教育背景

**电子科技大学与格拉斯哥大学 · 联合培养本科生**  
2023 年至今，就读于电子科技大学格拉斯哥学院（成都），专业为微电子科学与工程。

## 科研与开源经历

**宁波东方理工大学 · 科研助理**  
我研究视觉语言模型的高效推理，设计和评估剪枝实验，测量减少视觉计算对模型能力的影响。我参与 OmniSpeed 的算子压缩方法集成和图像评测任务选取，也搭建训练与评测流程。[OmniSpeed 贡献者名单](https://github.com/EIT-NLP/OmniSpeed#community-contributors)

**西湖大学 · 国际暑校生，2025 年**  
我研究了 YOLOv8 的特征融合方式如何影响推理时的激活内存占用，并据此设计了 Light-Neck，通过逐元素相加融合投影后的特征图。[Light-Neck 论文](https://doi.org/10.1109/EMC68537.2026.11441943)

**BitSculptor · 学生科研小组**  
我在电子科技大学发起了这个小组，邀请对 AI 加速器感兴趣的同学一起研究，并联系教师指导。我们把目标检测模型部署到 PYNQ-Z2 上，我以第一作者发表了相关会议论文。[ICET 论文](https://doi.org/10.1109/ICET69987.2026.11659266)

**TinyEdgeBench · 开源项目**  
我开发并维护这套评测工具，用于在本地 CPU 和 GPU 上测量边缘 AI 算子及模型模块的表现。[代码仓库](https://github.com/keys2023190905023/TinyEdgeBench)

## 工程技能

- **模型压缩与评测**　使用 PyTorch 进行 LoRA 后训练和视觉 token 剪枝，使用 lmms-eval 评测多模态模型。
- **推理与性能测量**　使用 NumPy 和 ONNX Runtime 对比 CPU 与 CUDA 后端，分析延迟分布与数值误差。
- **数字硬件**　RTL 设计、Vivado 实现、PYNQ-Z2 部署与软硬件任务划分。

[代表论文]({{ '/zh/publications/' | relative_url }}) · [项目与实现]({{ '/zh/projects/' | relative_url }})
