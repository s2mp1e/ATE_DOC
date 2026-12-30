---
title: "Loadboard 硬件设计"
tags:
  - loadboard
  - ate
  - hardware
created: 2026-12-30
---

# Loadboard 硬件设计

> ATE 测试机与 DUT 之间的接口板设计：电源路径、采样与负载、外围选型、读图与故障排查。板子是测试条件的一部分，设计不好测的是板子不是芯片。

## 子页面 / Subpages

| 页面 | 内容 |
|------|------|
| [[30.areas/Loadboard/Loadboard_概览与电源路径设计\|Loadboard 概览与电源路径设计]] | 板上组成、压降预算、远程采样、去耦布局、地平面 |
| Kelvin 采样与负载电路 | 规划中：采样电阻、电子负载、继电器切换 |
| 外围 RCL 选型计算 | 规划中：Buck 电感/电容定量选型、DC bias 降容 |
| Loadboard 读图方法与常见故障 | 规划中：逐页读图清单、故障排查顺序 |

## 相关模块

- [[30.areas/PMIC/Buck/Buck_原理详解|Buck 原理详解]] — 外围器件对纹波/效率/瞬态的影响
- [[30.areas/PMIC/LDO/LDO_原理详解|LDO 原理详解]] — 输出电容与稳定性
