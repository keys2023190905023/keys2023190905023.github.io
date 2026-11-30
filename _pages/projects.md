---
title: "Projects"
permalink: /projects/
redirect_from:
  - /portfolio/
excerpt: "Code, measurements, and board-level results from my work on efficient inference."
---

## Multimodal compression and OmniSpeed

I study how much visual computation is needed for document reading and visual grounding. My experiments compare selective attention and feed-forward pruning in the language backbone, then test recovery with post-training. The public configurations show the training changes and the individual evaluation tasks. I also contribute to OmniSpeed’s image benchmarks and operation-compression work. [Experiment configurations](https://github.com/keys2023190905023/MLLM-Comp-Platform_LMU_SKIP/tree/main/configs) · [OmniSpeed](https://github.com/EIT-NLP/OmniSpeed#community-contributors)

## TinyEdgeBench

I built TinyEdgeBench to answer a question that comes up when choosing an inference backend. For a given tensor shape and precision, which implementation actually runs fastest on this device? Its local runner records latency, numerical error, memory use, and the machine configuration.

In one laptop run, a 256 × 256 FP32 matrix multiply had a median latency of **0.074 ms** on ONNX Runtime CPU and **0.517 ms** on ONNX Runtime CUDA across 20 measurements per backend. The CSV includes the input shape and timing distribution for every row. [Source code](https://github.com/keys2023190905023/TinyEdgeBench) · [Project site](https://keys2023190905023.github.io/TinyEdgeBench/) · [Raw measurements](https://github.com/keys2023190905023/TinyEdgeBench/blob/main/docs/results/rtx4060_laptop/summary.csv)

<figure>
  <a href="{{ '/images/tinyedgebench-latency.png' | relative_url }}"><img src="{{ '/images/tinyedgebench-latency.png' | relative_url }}" alt="Median FP32 latency for matrix multiplication and convolution across five CPU and CUDA backends. The source CSV above lists the exact values." loading="lazy"></a>
  <figcaption>Median latency over 20 measurements per backend on the RTX 4060 laptop. Each panel has its own horizontal scale.</figcaption>
</figure>

## PYNQ-Z2 object detector

We built a camera-to-detection pipeline for a Zynq-7020 board. The FPGA fabric handles feature extraction and the detection head. The Arm processor captures frames, decodes the outputs, and applies non-maximum suppression. On the published board smoke test, the output matched the reference exactly. The repository includes Vivado sources, a deployable overlay, and the test results. [Board setup](https://github.com/keys2023190905023/pynq-z2-ps-pl-detector-scheme/blob/main/README.en.md) · [Test and timing report](https://github.com/keys2023190905023/pynq-z2-ps-pl-detector-scheme/blob/main/RESULTS_AND_TIMING.md) · [IEEE paper](https://doi.org/10.1109/ICET69987.2026.11659266)

## Light-Neck

Concatenating two feature maps in YOLOv8 creates a large intermediate tensor. I replaced that step with parallel projections and elementwise addition, and traced memory use during inference to see how the change behaved in practice. [Implementation](https://github.com/keys2023190905023/Light-Neck-Memory-Aware-Feature-Fusion-for-Real-Time-Object-Detection-on-Edge-Devices) · [Memory trace](https://github.com/keys2023190905023/Light-Neck-Memory-Aware-Feature-Fusion-for-Real-Time-Object-Detection-on-Edge-Devices/blob/main/memory_trace.png) · [IEEE paper](https://doi.org/10.1109/EMC68537.2026.11441943)
