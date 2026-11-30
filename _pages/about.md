---
title: "About me"
permalink: /
redirect_from:
  - /about/
  - /about.html
excerpt: "Changyan Liu's research on multimodal model compression, edge benchmarking, and FPGA acceleration."
---

I’m **Changyan Liu (刘倡言)**, a microelectronics undergraduate at Glasgow College in Chengdu, a joint institute of the University of Glasgow and the University of Electronic Science and Technology of China. I work on **efficient AI systems**. Building object detectors for small FPGAs taught me to measure what a device spends time and memory on. I now bring that question to multimodal models running on GPUs.

{% include affiliations.html %}

## Current research

Can a vision–language model still read the small print on a receipt or locate a named object in a photo after pruning? I test this in Qwen2.5-VL and Qwen3-VL by selectively skipping attention and feed-forward operations on image tokens. I compare document reading, visual question answering, and grounding to see which abilities survive compression and which recover with post-training. [Example training configuration](https://github.com/keys2023190905023/MLLM-Comp-Platform_LMU_SKIP/blob/main/configs/train/attn_image_skip/qwen25_vl_7b.yaml) · [Evaluation tasks](https://github.com/keys2023190905023/MLLM-Comp-Platform_LMU_SKIP/blob/main/configs/eval/lmms_eval/qwen25_vl_14bench.yaml)

## Selected work

- **OmniSpeed.** I contribute image evaluation workloads and work on integrating operation compression into the multimodal acceleration framework. [Project and contributor list](https://github.com/EIT-NLP/OmniSpeed#community-contributors)
- **TinyEdgeBench.** I built a local benchmarking tool to compare the same operator across NumPy, PyTorch, and ONNX Runtime. The reports keep the measurements together with the hardware and software configuration that produced them. [Project site](https://keys2023190905023.github.io/TinyEdgeBench/) · [RTX 4060 Laptop results](https://github.com/keys2023190905023/TinyEdgeBench/tree/main/docs/results/rtx4060_laptop)
- **PYNQ-Z2 object detection.** We split a YOLO detector between programmable logic and an Arm processor, then tested the complete pipeline with a live camera. [IEEE paper](https://doi.org/10.1109/ICET69987.2026.11659266) · [Board implementation](https://github.com/keys2023190905023/pynq-z2-ps-pl-detector-scheme)
