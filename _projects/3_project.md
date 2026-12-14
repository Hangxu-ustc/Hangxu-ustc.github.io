---
layout: page
title: 基于 STM32 的智能镜系统
description: ican 省级二等奖 · 程序编写与 PCB 焊接调试
importance: 3
img: /assets/img/projects/mirror.svg
category: 工程
---

一款集环境监测、信息交互与智能控制功能的简易智能镜，探索嵌入式与物联网技术在智能家居场景中的应用。

- **系统集成与 PCB 设计**：STM32F103ZET6 为主控，完成温湿度传感（DHT11）、蓝牙通信（HC-05）、1.8 寸 TFT 屏幕及语音模块的原理图设计与 PCB 焊接调试。
- **智能交互逻辑**：集成离线语音识别模块，实现「打开灯光」「查询天气」「切换模式」等 10 条常用指令的识别与执行；通过 AT 指令集驱动 Wi-Fi 模块调用第三方 API 获取实时天气与时间。