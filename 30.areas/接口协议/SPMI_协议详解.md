---
title: "SPMI 协议详解"
tags:
  - pmic
  - protocol
  - spmi
  - mipi
  - digital-interface
created: 2026-12-30
---

# SPMI 协议详解（MIPI System Power Management Interface）

SPMI 是 MIPI 联盟为手机/移动 SoC 与 PMIC 之间通信定义的两线串行总线。高通平台的 PMIC 几乎都挂在 SPMI 上，联发科、三星等平台也有类似用途的接口。本文讲清它为什么存在、帧怎么拼、命令有哪些，最后落到 ATE 测试。

> 完整规范是 MIPI 会员文档，公开资料以 Linux 内核 `drivers/spmi/` 驱动、各家 IP 手册（如 Gowin SPMI IP 用户指南）和协议分析厂商的介绍为主。本文的命令编码来自这些公开来源，具体芯片以其 datasheet 为准。

## 一、为什么 PMIC 需要 SPMI，而不是 I2C

手机 SoC 要实时调 PMIC 的几十路电源：CPU 负载一变，DVFS 要在微秒级把核心电压抬上去；系统进睡眠，要依次关掉一串电源轨。用 I2C 有三个问题：

| 问题 | I2C 的情况 | SPMI 的做法 |
|------|-----------|-------------|
| 速度 | 快速+模式 1MHz，开漏上拉决定上升沿，再快就不可靠 | 推挽驱动，时钟最高约 26MHz |
| 谁能发起 | 只有主控能发起，PMIC 有事（过温、按键、充电插入）只能靠额外中断脚通知 | 从设备可申请总线（Request Capable Slave），主动向主控发命令 |
| 电源状态管理 | 协议层没有概念，全靠软件写寄存器模拟 | 内置 SLEEP / WAKEUP / SHUTDOWN / RESET 状态命令，一条命令让从设备进出低功耗状态 |
| 出错检测 | 只有 ACK，数据错了不知道 | 每帧带奇偶校验 parity，错帧能被发现 |
| 多主控 | 仲裁靠线与，慢且容易卡死 | 规范定义了主控仲裁，应用处理器和 modem 可共用一条总线管同一颗 PMIC |

代价是地址空间小：从设备地址只有 4 bit，最多 16 个从设备；电平固定在 1.2V/1.8V CMOS 域。所以 SPMI 只管电源类器件，传感器、EEPROM 这些仍然走 I2C，两条总线在手机里并存。

## 二、总线拓扑与物理层

```
SoC（主控 0）──┬── SCLK ──┬── PMIC（从设备 0）
              │           ├── 充电 IC（从设备 1）
modem（主控 1）┘           └── 电量计（从设备 2）…最多 16 个从设备
              └── SDATA ──┘（双向）
```

- **SCLK**：时钟，由当前总线主控驱动，单向。空闲时为低电平。
- **SDATA**：双向数据。推挽（push-pull）驱动，不是 I2C 那种开漏——这是它能跑到几十 MHz 的根本原因，上升沿不靠上拉电阻充电。
- **电平**：1.2V 或 1.8V 域，具体看芯片的 VIO 供电。ATE 上驱动电平设错（比如按 3.3V 逻辑打）是常见事故。
- **总线保持（bus keeper）**：SDATA 在主从交接的间隙没人驱动，靠弱保持电路维持上一个电平，避免悬空乱跳。loadboard 上不要给 SDATA 加 I2C 式上拉电阻，会和推挽驱动打架、拖慢边沿；若 datasheet 要求弱上拉/下拉，按其数值来。
- **主控数**：最多 4 个主控；从设备分 Request Capable（能申请总线主动发话）和 Non-Request Capable（只能应答）两类。

## 三、帧结构

SPMI 的所有传输都由三种帧拼成，每帧末尾带 1 bit 奇校验（odd parity，整帧 1 的个数为奇数）：

| 帧类型 | 宽度 | 构成 |
|--------|------|------|
| 命令帧 Command Frame | 13 bit | 4 bit 从设备地址（SID）+ 8 bit 命令 + 1 bit parity |
| 数据/地址帧 Data/Address Frame | 9 bit | 8 bit 数据或地址 + 1 bit parity |
| 总线停靠周期 Bus Park Cycle（BPC） | 1 个时钟 | SDATA 释放，交接驱动权 |

一次完整命令序列的顺序是固定的：

```
总线仲裁 → SSC 起始 → 命令帧 → [地址帧] → [数据帧 × N] → ACK/NACK → Bus Park → 空闲
```

### 3.1 SSC（Sequence Start Condition）

起始条件是 SDATA 在 SCLK 保持低电平期间先拉高一个时钟周期、再拉低一个时钟周期。这个波形在正常数据传输中不会出现，所以从设备靠它识别"新命令开始"，相当于 I2C 的 START，但定义完全不同——用 I2C 解码器看 SPMI 波形是解不出来的。

```
SCLK : ──────────────────────┐  ┌──┐  ┌──┐  ┌──
                             └──┘  └──┘  └──┘
SDATA: ────┐      ┌────┐  ┌─ SID[3] SID[2] …
           └──────┘    └──┘
           ← SSC →   ← 命令帧开始
           (SCLK 低时 SDATA 高 1 拍、低 1 拍)
```

### 3.2 命令帧与命令集

命令帧的 8 bit 命令字段高位编码命令类型，低位有时兼作地址或字节数。公开资料（Gowin SPMI IP 手册、Linux 内核驱动）给出的命令编码如下：

| 命令字段范围 | 命令 | 说明 |
|-------------|------|------|
| `0x00–0x0F` | Extended Register Write | 8 bit 寄存器地址，后跟地址帧 + 最多 16 字节数据；低 4 bit 是字节数-1 |
| `0x10` | RESET | 从设备复位 |
| `0x11` | SLEEP | 进入睡眠状态 |
| `0x12` | SHUTDOWN | 进入关机状态 |
| `0x13` | WAKEUP | 唤醒 |
| `0x14` | AUTHENTICATE | 认证，主控发 1 字节、从设备回 1 字节，用于器件识别 |
| `0x15 / 0x16` | Master Read / Master Write | 主控间通信 |
| `0x1A` | Transfer Bus Ownership | 总线所有权转移 |
| `0x20–0x2F` | Extended Register Read | 8 bit 地址，最多读 16 字节 |
| `0x30–0x37` | Extended Register Write Long | 16 bit 地址，最多写 8 字节 |
| `0x38–0x3F` | Extended Register Read Long | 16 bit 地址，最多读 8 字节 |
| `0x40–0x5F` | Register Write | 5 bit 地址（命令低 5 bit），写 1 字节 |
| `0x60–0x7F` | Register Read | 5 bit 地址，读 1 字节 |
| `0x80–0xFF` | Register 0 Write | 最短命令：7 bit 数据直接塞进命令字段，写 0 号寄存器，无数据帧 |

四种寄存器访问的取舍：

| 方式 | 地址宽度 | 单次字节数 | 典型用途 |
|------|---------|-----------|---------|
| Register 0 Write | 固定 0 号 | 7 bit 数据 | 高频开关某个使能位，一帧搞定 |
| Register Read/Write | 5 bit（32 个寄存器） | 1 字节 | 小器件、状态寄存器 |
| Extended Read/Write | 8 bit（256 个） | 最多 16 字节 | 主力方式，连续读一串状态 |
| Extended Long | 16 bit（64K） | 最多 8 字节 | 大 PMIC，寄存器按功能块分页 |

### 3.3 Bus Park 与 ACK

数据方向切换时（比如读命令发完、轮到从设备回数据），中间插入一个 Bus Park 周期：主控释放 SDATA，从设备接管。写类命令结束后，从设备回 1 bit ACK/NACK 表示是否接受。漏掉 Bus Park 是手写 pattern 时最常见的 bug——主从同时驱动 SDATA，波形上看是电平打架、数据全错。

### 3.4 时序参数（概念）

规范对时钟频率、建立/保持时间、SSC/Bus Park 持续时间都有规定，数值以芯片 datasheet 为准，ATE 上需要确认的点：

- SCLK 频率范围：下限可低至几十 kHz 量级（方便低速调试），上限约 26MHz。FT 时一般用规格内的中高速率跑，margin 测试再往两边压。
- 数据在时钟边沿的建立/保持：pattern 的边沿放置要留裕量，loadboard 走线长时尤其注意 SDATA 双向切换的往返延迟。
- SSC 与 Bus Park 的拍数是协议固定的，不能为了省时间裁剪。

## 四、在 PMIC 里的实际应用

- **DVS 调压**：SoC 写 PMIC 的电压档位寄存器（Extended Write），Buck/LDO 输出随之升降。SPMI 的高速率让 DVFS 的电压步进延迟主要由电源本身的压摆率决定，而不是总线。
- **电源状态**：整机睡眠时主控发 SLEEP，PMIC 按预设时序关轨；唤醒事件（按键、RTC、充电插入）由 PMIC 申请总线或拉中断通知 SoC。
- **状态与中断**：读中断状态寄存器、故障记录（过温、过流锁存），是量产 debug 时定位掉电原因的主要入口。
- **Trim 与校准**：ATE 上通过 SPMI 写 trim 寄存器、读回验证、再烧 OTP/eFuse——SPMI 是 trim 流程的控制通道。注意很多 PMIC 的 trim 寄存器在正常模式下写保护，需要先发特定解锁序列或进测试模式，流程以 datasheet/测试规范为准。
- **寄存器映射习惯**：大 PMIC 通常把寄存器按功能块分页（每个 Buck、LDO、充电模块一个地址段），16 bit 地址的高字节是模块基址。写测试程序前先把寄存器表按模块整理成基址+偏移，后面维护省很多事。

## 五、与 I2C 对比

| 对比项 | SPMI | I2C |
|--------|------|-----|
| 线数 | 2（SCLK + SDATA） | 2（SCL + SDA） |
| 驱动方式 | 推挽 | 开漏 + 上拉 |
| 最高速率 | 约 26MHz | 快速+ 1MHz，高速模式 3.4MHz |
| 空闲电平 | SCLK/SDATA 低 | SCL/SDA 高 |
| 从设备数 | 最多 16（4 bit 地址） | 7 bit 地址上百个 |
| 主控数 | 最多 4，规范内仲裁 | 多主，靠线与仲裁 |
| 从设备发起 | 可以（Request Capable） | 不可以，靠额外中断脚 |
| 错误检测 | 每帧奇校验 + ACK | 只有 ACK |
| 电源状态命令 | 内置 SLEEP/WAKEUP/SHUTDOWN/RESET | 无 |
| 电平 | 1.2V / 1.8V 域 | 1.8–5V 常见 |
| 典型场景 | SoC ↔ PMIC | 传感器、EEPROM、通用外设 |

## 六、ATE 测试要点

| 测试项 | 做法 | 注意 |
|--------|------|------|
| 寄存器读写验证 | Extended Write 后 Read 回读比对，遍历可写寄存器 | 只读位、状态位要掩码；写保护寄存器先解锁 |
| 地址验证 | 对正确 SID 发命令应 ACK，错误 SID 应无应答 | 多颗 PMIC 同板时逐个验证，避免地址 strap 焊错 |
| Parity 错误处理 | 故意发错 parity 的帧，确认从设备拒绝执行且不改寄存器 | 这是协议健壮性测试，量产可抽测 |
| 时序 margin | 扫 SCLK 频率、建立/保持时间，找通信失效边界 | 边界应明显宽于规格，否则 loadboard 信号完整性有问题 |
| 状态命令 | 发 SLEEP/WAKEUP/SHUTDOWN，测电源轨关断/恢复时序 | 与整机时序规格对齐，测电流是否进睡眠档 |
| DVS 功能 | 逐档写电压寄存器，测各档输出精度与压摆 | 档位表以 datasheet 为准，测升压和降压两个方向 |
| Trim 通道 | trim 写入→回读→烧录→复位后复测 | 烧录是不可逆操作，流程里加二次确认和回读校验 |
| 中断/状态上报 | 制造过温/过流条件，读状态寄存器确认置位 | 清除中断后确认状态位复位 |

loadboard 与 pattern 注意事项：

- **电平**：ATE 数字通道的 VIH/VIL 和驱动电平按芯片 VIO 域（1.2V/1.8V）设置，不要沿用 3.3V 逻辑的默认配置。
- **不要加上拉**：SDATA 是推挽双向，loadboard 上加 I2C 式上拉会造成电平冲突和边沿变差；总线保持靠芯片内部电路。
- **双向切换时序**：pattern 里 Bus Park 周期内 ATE 通道要及时切到接收（高阻），切晚了会和从设备驱动打架，表现为读回数据偶发错误。
- **信号完整性**：26MHz 推挽边沿快，长走线要考虑串联端接和回流路径；FT 夹具接触电阻变化会先在高速率下暴露，margin 测试能提前发现。
- **上电顺序**：VIO 没起来之前不要驱动 SCLK/SDATA，避免通过 ESD 二极管给芯片倒灌电，影响 Iq 和上电状态测试。

常见失败模式速查：

| 现象 | 先查什么 |
|------|---------|
| 完全无应答 | SID 地址错、VIO 未上电、SSC 波形不对（SCLK 低时 SDATA 没打出高-低） |
| 写不进去、读回旧值 | parity 算错被拒、寄存器写保护未解锁、命令类型选错（地址超出 5 bit 还用 Register Write） |
| 读回数据偶发错位 | Bus Park 缺失或 ATE 通道切换太慢、SCLK 速率下建立时间不够 |
| 睡眠电流下不去 | SLEEP 命令发给了错误 SID，或 PMIC 侧唤醒源未清 |
| trim 后复位丢失 | 只写了影子寄存器没烧 OTP，或烧录后没等完成标志 |

## 参考资料

- MIPI SPMI 概述与帧格式：https://www.8bit7.com/story/mipi-spmi-interface
- SPMI 协议介绍（帧类型、SSC、主从数）：https://www.prodigytechno.com/page/6/?__wpdm_view_count=2212034e71&id=35002
- Gowin SPMI IP 用户指南（命令编码表）：https://cdn.gowinsemi.com.cn/IPUG529E.pdf
- Linux 内核 SPMI 驱动（寄存器访问方式与字节数上限）：https://gitshaman.com/linux-kernel/file/drivers/spmi/spmi.c/
- SPMI 与 RFFE 对比、调试要点：https://thedebugstore.com/pages/protocols/mipi-rffe-spmi
- 已有文章：[[30.areas/PMIC/Digital_Interface/I2C_SPI_测试|I2C/SPI 接口测试]]
