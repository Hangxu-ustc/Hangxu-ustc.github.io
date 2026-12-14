---
layout: page
title: 基于 IoT 的智能停车场系统
description: 本科毕业设计 · 树莓派 + YOLOv8 + ESP32
importance: 2
img: /assets/img/projects/iot.svg
category: 科研
---

毕业设计课题，融合深度学习视觉算法与物联网技术，实现车辆停车的完整业务闭环。

- **系统架构**：树莓派 5（ARM）作为边缘计算核心，运行 Raspberry Pi OS，负责车牌识别与车辆检测；ESP32 作为下位机，负责车位数据采集与道闸电机实时控制。
- **算法部署**：基于 PyTorch 训练 YOLOv8 目标检测模型识别车牌位置，结合 OpenCV 图像预处理，再用 CRNN（CNN+RNN+CTC）识别车牌文字。
- **核心功能**：高精度车牌识别、智能车位监测与控制。

这个项目让我把「算法」真正落到了「硬件」上，也是我从嵌入式走向计算机视觉研究的起点。