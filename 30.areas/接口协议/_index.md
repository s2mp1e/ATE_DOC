---
title: "接口协议知识库"
tags:
  - protocol
  - digital-interface
created: 2026-12-30
---

# 接口协议 / Interface Protocols

> PMIC 与 MCU 共用的数字接口协议：寄存器配置、Trim、调试与测试入口。每篇含协议原理、时序、对比表，末节对应 ATE 测试要点与 loadboard 注意事项。

## 子页面 / Subpages

| 页面 | 内容 |
|------|------|
| [[30.areas/接口协议/SPMI_协议详解\|SPMI 协议详解]] | MIPI SPMI 帧结构、命令集、电源状态命令、PMIC 应用 |
| [[30.areas/接口协议/I2C_协议详解\|I2C 协议详解]] | 开漏上拉选型、时钟拉伸、仲裁、SMBus 差异 |
| [[30.areas/接口协议/SPI_协议详解\|SPI 协议详解]] | CPOL/CPHA 四模式、菊花链、3-wire、Quad SPI |
| [[30.areas/接口协议/JTAG_协议详解\|JTAG 协议详解]] | TAP 状态机、边界扫描、BSDL、与 DFT scan 的关系 |

## 怎么选

| 场景 | 常用协议 |
|------|----------|
| 手机/平板 PMIC 寄存器与电源状态控制 | SPMI |
| 通用传感器、EEPROM、低速外设配置 | I2C |
| 高速配置、Flash、ADC/DAC 数据口 | SPI |
| 板级互连测试、芯片调试、eFuse 编程入口 | JTAG |

## 相关模块

- [[30.areas/PMIC/Digital_Interface/I2C_SPI_测试|I2C/SPI 接口测试]] — PMIC 侧接口测试方法
- [[30.areas/MCU/Comm_Interface/USB_CAN_LIN_测试|MCU 通信接口]] — USB/CAN/LIN
