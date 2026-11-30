---
title: "关于我"
lang: zh-CN
permalink: /zh/
english_url: /
excerpt: "刘倡言的研究与项目，涵盖多模态模型压缩、边缘设备推理评测和 FPGA 加速。"
---

我是**刘倡言（Changyan Liu）**，就读于电子科技大学格拉斯哥学院，是电子科技大学与格拉斯哥大学联合培养的微电子科学与工程专业本科生。我的研究方向是**高效 AI 系统**。在小型 FPGA 上部署目标检测模型时，我开始逐步测量推理各环节的耗时和内存开销。如今，我用同样的方法研究 GPU 上运行的多模态模型。

{% include affiliations.html %}

## 目前的研究

剪枝之后，视觉语言模型还能读清收据上的小字、在照片中找到指定的物体吗？我用 Qwen2.5-VL 和 Qwen3-VL 做实验，让模型跳过一部分作用于图像 token 的注意力和前馈计算，再比较它在文档阅读、视觉问答和目标定位任务上的表现。我想弄清楚，哪些能力在压缩后仍能保留，哪些可以通过后训练恢复。[训练配置示例](https://github.com/keys2023190905023/MLLM-Comp-Platform_LMU_SKIP/blob/main/configs/train/attn_image_skip/qwen25_vl_7b.yaml) · [评测任务](https://github.com/keys2023190905023/MLLM-Comp-Platform_LMU_SKIP/blob/main/configs/eval/lmms_eval/qwen25_vl_14bench.yaml)

## 代表项目

- **OmniSpeed**　我参与整理图像评测任务，并将算子压缩方法接入这个多模态推理加速框架。[项目与贡献者名单](https://github.com/EIT-NLP/OmniSpeed#community-contributors)
- **TinyEdgeBench**　我开发了这个本地评测工具，用同一组输入比较 NumPy、PyTorch 和 ONNX Runtime 对同一算子的实现。每份报告都会保留实测数据及对应的软硬件配置。[项目主页](https://keys2023190905023.github.io/TinyEdgeBench/) · [RTX 4060 笔记本实测结果](https://github.com/keys2023190905023/TinyEdgeBench/tree/main/docs/results/rtx4060_laptop)
- **PYNQ-Z2 目标检测**　我们把 YOLO 检测器的计算分配到 FPGA 可编程逻辑和 Arm 处理器上，再接入摄像头实测从采集到检测的完整流程。[IEEE 论文](https://doi.org/10.1109/ICET69987.2026.11659266) · [开发板实现](https://github.com/keys2023190905023/pynq-z2-ps-pl-detector-scheme)
