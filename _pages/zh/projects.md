---
title: "项目"
lang: zh-CN
permalink: /zh/projects/
english_url: /projects/
excerpt: "高效推理项目的实现代码、性能测量与开发板实测结果。"
---

## 多模态模型压缩与 OmniSpeed

文档阅读和视觉定位各需要多少视觉计算？我在模型的语言骨干网络中，分别对处理图像 token 的注意力和前馈计算做选择性剪枝，比较两种剪枝对任务表现的影响，再通过后训练检验模型能恢复多少能力。公开的配置记录了训练方法和各项评测任务。我也参与 OmniSpeed 的图像评测与算子压缩工作。[实验配置](https://github.com/keys2023190905023/MLLM-Comp-Platform_LMU_SKIP/tree/main/configs) · [OmniSpeed](https://github.com/EIT-NLP/OmniSpeed#community-contributors)

## TinyEdgeBench

张量形状和数值精度相同时，哪种实现能在手边的设备上跑得最快？为了回答这个问题，我开发了 TinyEdgeBench。它在本机运行，记录每次测试的延迟、数值误差、内存占用和机器配置。

在一台配备 RTX 4060 的笔记本上，我用 ONNX Runtime 运行 256 × 256 的 FP32 矩阵乘法，两个后端各测量 20 次。CPU 后端的延迟中位数为 **0.074 毫秒**，CUDA 后端为 **0.517 毫秒**。原始 CSV 保留了每组测试的输入形状和延迟分布。[源代码](https://github.com/keys2023190905023/TinyEdgeBench) · [项目主页](https://keys2023190905023.github.io/TinyEdgeBench/) · [原始测量数据](https://github.com/keys2023190905023/TinyEdgeBench/blob/main/docs/results/rtx4060_laptop/summary.csv)

<figure>
  <a href="{{ '/images/tinyedgebench-latency.png' | relative_url }}"><img src="{{ '/images/tinyedgebench-latency.png' | relative_url }}" alt="五种 CPU 和 CUDA 后端运行 FP32 矩阵乘法与卷积的延迟中位数。完整数值见上方原始测量数据。" loading="lazy"></a>
  <figcaption>在 RTX 4060 笔记本上，每个后端测量 20 次，图中显示延迟中位数。两个子图的横轴刻度不同。</figcaption>
</figure>

## PYNQ-Z2 目标检测

我们在 Zynq-7020 开发板上实现了从摄像头采集到目标检测的完整流程。FPGA 的可编程逻辑负责特征提取和检测头计算，Arm 处理器负责采集图像、解码输出和执行非极大值抑制。在已公开的板级测试中，硬件输出与参考结果完全一致。仓库提供了 Vivado 源文件、可部署的 PYNQ overlay 和实测结果。[开发板部署说明](https://github.com/keys2023190905023/pynq-z2-ps-pl-detector-scheme/blob/main/README.en.md) · [测试与时序报告](https://github.com/keys2023190905023/pynq-z2-ps-pl-detector-scheme/blob/main/RESULTS_AND_TIMING.md) · [IEEE 论文](https://doi.org/10.1109/ICET69987.2026.11659266)

## Light-Neck

YOLOv8 在融合两张特征图时会先将它们拼接，产生一个较大的中间张量。我改用两个并行分支分别投影，再将结果逐元素相加，并跟踪推理时的内存占用，观察改动对激活内存峰值的影响。[项目实现](https://github.com/keys2023190905023/Light-Neck-Memory-Aware-Feature-Fusion-for-Real-Time-Object-Detection-on-Edge-Devices) · [内存占用记录](https://github.com/keys2023190905023/Light-Neck-Memory-Aware-Feature-Fusion-for-Real-Time-Object-Detection-on-Edge-Devices/blob/main/memory_trace.png) · [IEEE 论文](https://doi.org/10.1109/EMC68537.2026.11441943)
