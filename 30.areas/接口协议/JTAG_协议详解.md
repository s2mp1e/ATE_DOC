---
title: "JTAG 协议详解"
tags:
  - protocol
  - jtag
  - boundary-scan
  - dft
created: 2026-12-30
---

# JTAG 协议详解

> JTAG（Joint Test Action Group，IEEE 1149.1）最初是为板级测试发明的：BGA 封装引脚探针够不着，那就把探针做进芯片里。后来它顺带成了 CPU 调试、FPGA 配置、Flash 编程的通用入口。对 ATE 工程师，它是数字测试和 DFT 的地基之一。

## 一、TAP 接口信号

TAP（Test Access Port）四根必需线加一根可选：

| 信号 | 方向 | 作用 |
|------|------|------|
| TCK | 入 | 测试时钟，所有状态转移和移位都跟它走 |
| TMS | 入 | 模式选择，在 TCK 上升沿采样，驱动 TAP 状态机 |
| TDI | 入 | 串行数据输入，移入当前选中的寄存器 |
| TDO | 出 | 串行数据输出，移出当前寄存器；非移位状态下三态 |
| TRST# | 入（可选） | 异步复位 TAP；没有它时靠 TMS 序列复位 |

时序约定容易记反：**TMS、TDI 在 TCK 上升沿被采样，TDO 在 TCK 下降沿变化**。这样主机在上升沿采样 TDO 时数据已稳定半个周期。ATE pattern 写反边沿，读回 IDCODE 会整体错位一位。

## 二、TAP 控制器：16 状态机

TAP 内部是一个只由 TMS 驱动的 16 状态有限状态机。结构分两条对称路径：DR 路径操作数据寄存器，IR 路径操作指令寄存器；每条路径都是 Capture（并行装载）→ Shift（逐位移位）→ Exit/Pause（暂停）→ Update（并行输出）。

```
                    ┌─────────────────┐
          TMS=1     │ Test-Logic-Reset│
        ┌──────────►│                 │◄──┐
        │           └────────┬────────┘   │
        │                TMS=0│           │ TMS=1
        │           ┌────────▼────────┐   │
        │           │  Run-Test/Idle  │   │
        │           └────────┬────────┘   │ TMS=1
        │                TMS=1│           │
        │           ┌────────▼────────┐   │
        │           │  Select-DR-Scan │───┤ TMS=1
        │           └──┬───────────┬──┘   │
        │          TMS=0│       TMS=1│    │
        │     ┌─────────▼──┐  ┌──────▼─────────┐
        │     │ Capture-DR │  │ Select-IR-Scan │── TMS=1 ─► Reset
        │     └─────┬──────┘  └──────┬─────────┘
        │       TMS=0│           TMS=0│
        │     ┌─────▼──────┐  ┌──────▼─────┐
        │     │  Shift-DR  │  │ Capture-IR │
        │     └─────┬──────┘  └──────┬─────┘
        │       TMS=1│           TMS=0│
        │     ┌─────▼──────┐  ┌──────▼─────┐
        │     │  Exit1-DR  │  │  Shift-IR  │
        │     └──┬──────┬──┘  └──────┬─────┘
        │    TMS=0│  TMS=1│      TMS=1│
        │  ┌──────▼─┐ ┌───▼────┐ ┌────▼─────┐
        │  │Pause-DR│ │Update-DR│ │ Exit1-IR │ ... IR 路径与 DR 对称
        │  └──┬───┬─┘ └───┬────┘ └──────────┘
        │ TMS=0│TMS=1│   TMS=0/1
        │     │ ┌───▼───┐  │
        │     │ │Exit2-DR│  │
        │     │ └──┬──┬─┘  │
        └─────┴────┴──┴────┴──► 回到 Run-Test/Idle 或 Select-DR-Scan
```

完整状态转移表（TMS=0 / TMS=1 时的下一状态）：

| 当前状态 | TMS=0 | TMS=1 |
|---------|-------|-------|
| Test-Logic-Reset | Run-Test/Idle | Test-Logic-Reset |
| Run-Test/Idle | Run-Test/Idle | Select-DR-Scan |
| Select-DR-Scan | Capture-DR | Select-IR-Scan |
| Capture-DR | Shift-DR | Exit1-DR |
| Shift-DR | Shift-DR | Exit1-DR |
| Exit1-DR | Pause-DR | Update-DR |
| Pause-DR | Pause-DR | Exit2-DR |
| Exit2-DR | Shift-DR | Update-DR |
| Update-DR | Run-Test/Idle | Select-DR-Scan |
| Select-IR-Scan | Capture-IR | Test-Logic-Reset |
| Capture-IR | Shift-IR | Exit1-IR |
| Shift-IR | Shift-IR | Exit1-IR |
| Exit1-IR | Pause-IR | Update-IR |
| Pause-IR | Pause-IR | Exit2-IR |
| Exit2-IR | Shift-IR | Update-IR |
| Update-IR | Run-Test/Idle | Select-DR-Scan |

三条要背下来的规则：

1. **任意状态下连发 5 个 TMS=1 的 TCK，必回 Test-Logic-Reset**。工具上电、链路失步时都靠它找回同步。
2. **复位后默认选中的是 IDCODE 寄存器**（器件有 IDCODE 时），没有则选 BYPASS。所以工具不预先知道链上有什么，也能先读 ID 认器件。
3. **Pause 状态**允许中途停移位去干别的（如等内部操作完成），再经 Exit2 回 Shift 继续，数据不丢。

一次完整操作 = 先 IR scan 装指令，再 DR scan 移数据：

```
装指令: Idle → Select-DR → Select-IR → Capture-IR → Shift-IR(移入指令码)
        → Exit1-IR → Update-IR(指令生效) → Idle
移数据: Idle → Select-DR → Capture-DR(并行装载) → Shift-DR(逐位移出/移入)
        → Exit1-DR → Update-DR(并行输出) → Idle
```

## 三、IR 与 DR：指令选寄存器

指令寄存器 IR 的长度由器件定义（BSDL 里声明）。移入的指令码决定哪个数据寄存器 DR 接在 TDI 与 TDO 之间。标准指令：

| 指令 | 选中寄存器 | 作用 |
|------|-----------|------|
| BYPASS | 1 bit 旁路寄存器 | 数据直通，链上跳过本器件；指令码全 1 |
| IDCODE | 32 bit ID 寄存器 | 读器件身份；复位默认选中 |
| SAMPLE/PRELOAD | 边界扫描寄存器 BSR | SAMPLE：不干扰运行地抓拍引脚状态；PRELOAD：预装 BSR 为 EXTEST 做准备 |
| EXTEST | 边界扫描寄存器 BSR | 芯片逻辑与引脚断开，引脚由 BSR 驱动/采样，做板级互连测试；指令码通常全 0 |
| INTEST | 边界扫描寄存器 BSR | 用 BSR 向芯片内部逻辑施加激励、捕获响应，测内部逻辑（实际用得少） |
| 厂商自定义 | 各种 | 调试访问、eFuse 编程、内部扫描链选择等，不在标准内 |

IDCODE 32 bit 字段：bit31–28 版本，bit27–12 器件编号，bit11–1 JEDEC 厂商码（JEP106），bit0 恒为 1。bit0=1 是区分 IDCODE 与 BYPASS 的标志：链上移位时先出来的 bit 是 0，说明那颗器件没有 IDCODE、处于 BYPASS。

Capture-IR 时 IR 移出的低两位固定为 `01`（bit0=1、bit1=0），这是标准规定的，ATE 上可用来验证 IR 链路完整性：移出的图案对不上，先查链路连接和 IR 长度配置。

## 四、边界扫描原理与 BSDL

边界扫描的想法：在每个 I/O 引脚和内部逻辑之间插入一个扫描单元（boundary scan cell），所有单元串成一条长链，就是边界扫描寄存器 BSR。

```
内部逻辑 ──► [扫描单元] ──► 引脚        每个单元含:
                ▲  │                   - Capture: 抓拍引脚/逻辑侧电平
   TDI ─► 单元1 ─► 单元2 ─► ... ─► TDO  - Shift: 串行移位
                                       - Update: 把移入值锁存并驱动引脚
```

- **EXTEST**：Update 锁存的值驱动输出引脚，Capture 抓输入引脚。芯片 A 的输出脚经 PCB 走线到芯片 B 的输入脚，A 驱动、B 抓拍，焊点开路/短路当场现形，不需要探针碰到 BGA 焊球。
- **SAMPLE**：芯片正常工作时抓拍所有引脚快照，调试板级信号问题。
- 代价：每个引脚多一个单元的面积和延迟，高速引脚（SerDes、DDR）通常不做边界扫描或只做部分。

**BSDL 文件**（Boundary Scan Description Language，VHDL 子集）是器件厂商提供的"JTAG 说明书"，ATE/板测工具靠它自动生成向量。主要内容：IR 长度与各指令码、IDCODE 期望值、BSR 长度、每个扫描单元对应哪个引脚/方向/安全值。没有 BSDL，边界扫描无从下手；BSDL 与实际硅片版本对不上（IDCODE 版本位不同）是板测调不通的常见原因。

## 五、多器件菊花链

板上多颗 JTAG 器件串成一条链：TCK/TMS 并联广播，TDI→TDO 逐颗串联。

```
主机 TDI ─► [器件1] TDO ─► [器件2] TDO ─► [器件3] TDO ─► 主机 TDO
             TCK、TMS 三颗并联
```

所有器件的 TAP 状态机同步推进，但每颗的 IR/DR 长度不同，移位总长 = 各器件当前寄存器长度之和。不关心的器件装 BYPASS（只占 1 bit），把链缩到最短。链路完整性检查的标准动作：复位后移位读 IDCODE 串，按 bit0=1 的分界切分，数出器件个数与各自 ID，与板卡 BOM 对照。

## 六、JTAG 与 SWD 对比

SWD（Serial Wire Debug）是 Arm 为 Cortex-M 设计的两线调试口：SWCLK + 双向 SWDIO（可选 SWO 输出 trace）。两者进的是同一套 Arm 调试逻辑，区别在通道：

| | JTAG | SWD |
|---|------|-----|
| 标准 | IEEE 1149.1 | Arm Debug Interface |
| 信号 | TCK/TMS/TDI/TDO（+TRST#） | SWCLK/SWDIO（+SWO） |
| 协议形态 | TAP 状态机 + 扫描链 | 包协议：8 bit 请求 + 3 bit 应答 + 32 bit 数据 |
| 边界扫描 | 支持 | 不支持 |
| 多器件 | 菊花链天然支持 | 基本单器件（v2 多点寻址有限） |
| 适用 | 板级测试、非 Arm 芯片、FPGA、多芯片链 | Arm MCU 调试/烧录，省引脚 |

很多 Cortex-M 的调试口是 SWJ-DP，同一组引脚 JTAG/SWD 复用，上电发特定序列切换。ATE 上测 MCU 时先确认器件当前处于哪种模式，模式不对怎么发都无应答。

## 七、JTAG 在芯片测试中的角色

- **CP/FT 数字测试入口**：很多 SoC/MCU 的测试模式通过 JTAG 指令进入——选内部扫描链、配置 BIST、读测试状态。JTAG 不通，后面所有数字测试免谈，所以 IDCODE/链路检查通常是测试程序第一个数字测试项。
- **DFT scan 与 JTAG 的关系**：内部逻辑的 scan chain（stuck-at/transition 测试用）和边界扫描是两回事。JTAG 只是"门"，厂商自定义指令把内部 scan chain 接到 TDI/TDO 上，ATE 通过它灌 ATPG 向量。向量量大时 TCK 速率决定测试时间，压缩扫描（codec）就是为此。
- **eFuse/OTP 编程**：Trim 值、校准数据、密钥常经 JTAG 自定义指令写入。编程后读回校验、再烧锁定 bit，顺序错了芯片报废，测试程序要做防呆。
- **调试与失效分析**：FA 时通过 JTAG 读内部寄存器、停 CPU、抓状态，是定位失效的第一手手段；但量产芯片常熔断 JTAG 访问权限（安全），FA 前先确认。
- **PMIC 的情况**：纯模拟 PMIC 多数没有 JTAG，寄存器走 I2C/SPI/SPMI；带数字核的 PMIC/SoC 类电源芯片才可能有。别默认每颗 PMIC 都有 TAP。

## 八、ATE 测试要点

| 测试项 | 做法 | 判据/注意 |
|--------|------|----------|
| IDCODE 读取 | 5 个 TMS=1 复位 → DR scan 移 32 bit | 与期望 IDCODE 对比，版本位按硅片版本放宽；bit0 必须为 1 |
| 链路完整性 | Capture-IR 移出图案查低两位 `01`；BYPASS 链移位查延迟 bit 数 | 延迟 bit 数 = 链上器件数（全 BYPASS 时） |
| EXTEST 互连 | 按 BSDL 生成向量，驱动/抓拍引脚对 | 板测场景；芯片级 FT 一般只验 BSR 通断（移位图案比对） |
| TCK 频率 | 阶梯上扫至规格上限跑 IDCODE/移位 | 注意 TDO 输出延迟随负载变化，高速时采样边沿要留 margin |
| TMS/TDI 建立保持 | 扫相对 TCK 上升沿的偏移找失效边界 | 与规格对比；TDO 在下降沿变化，采样点别放错 |
| TRST# 行为 | 拉低 TRST# 后查 TAP 回复位、IDCODE 重新可选 | 无 TRST# 的器件用 5×TMS=1 等效验证 |
| TDO 三态 | 非 Shift 状态测 TDO 高阻漏电 | 链上多器件 TDO 串联，三态不良污染整链 |
| 指令译码 | 逐条装标准指令并验证选中寄存器长度 | BYPASS 应只延迟 1 bit；非法指令码行为按 datasheet |

loadboard 注意：TCK 是时钟线，串联端接、走线短、远离模拟敏感线；TMS/TDI/TDO 与 TCK 的相对延迟在高 TCK 频率下要算进 pattern；socket 接触不良时 IDCODE 先变花，FA 顺序先查接触和电平（VTref 域），再怀疑芯片。

## 参考资料

- JTAG 基础、IDCODE 字段与 BSDL：https://hwdojo.com/paths/debugging-firmware/jtag-boundary-scan
- TAP 状态机与 IDCODE 读取时序：https://calculator-toolbox.com/apps/learn/chip-fabrication-packaging/boundary-scan-jtag/
- 边界扫描单元与指令表：https://ecrionix.org/protocols/jtag/
- JTAG 与 SWD 对比：https://www.mikroe.com/blog/jtag-vs-swd
- SWD 包协议与引脚复用：https://www.embeddedshiksha.com/blog/jtag-vs-swd
