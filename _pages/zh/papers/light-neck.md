---
layout: publication
title: "Light-Neck——面向边缘设备实时目标检测的内存感知特征融合"
lang: zh-CN
permalink: /zh/publications/light-neck/
english_url: /publications/light-neck/
---

我重新设计了 YOLOv8 检测器的特征融合阶段，让两张特征图先并行投影，再逐元素相加。这一设计省去了为拼接后的大型特征图分配内存的步骤，有助于降低推理时的激活内存峰值。
