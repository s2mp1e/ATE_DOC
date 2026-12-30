# ATE_DOC 知识库总索引

> PMIC / MCU ATE 测试知识库：体系化原理与测试方法、FT / Trim 深度资料，以及现场调试经验。

## 怎么用这个仓库

| 你想找什么 | 从哪里开始 |
|---|---|
| 某个模块的原理和测试方法 | [30.areas 体系化知识库](<30.areas/PMIC/_index.md>)（PMIC / MCU / AEC-Q100 / 接口协议） |
| PMIC 的 FT 或 Trim 细节 | [PMIC/PMIC知识库](<PMIC/PMIC知识库/FT测试知识库/_index.md>) |
| 现场问题、平台限制、排查经验 | [40.debug 调试经验库](<40.debug/_index.md>) |
| 车规可靠性与认证 | [AEC-Q100](<30.areas/AEC-Q100/_index.md>) |

> 说明：具体 API、数值和限值应以对应设备手册、项目代码及受控规格为准。

## 1. 体系化知识库 `30.areas/`

按领域和模块组织，讲原理、测试方法与判据。

### PMIC（[总览](<30.areas/PMIC/_index.md>)）

核心参考：[PMIC Trim 完整指南](<30.areas/PMIC/Common/Trim.md>) · [FT 测试完整指南](<30.areas/PMIC/Common/FT.md>) · [ATE 测试基础](<30.areas/PMIC/Common/ATE测试基础.md>) · [时序测试](<30.areas/PMIC/Common/时序测试.md>)

模块：[Analog_Core](<30.areas/PMIC/Analog_Core/_index.md>) · [Boost](<30.areas/PMIC/Boost/_index.md>) · [Buck](<30.areas/PMIC/Buck/_index.md>) · [Buck-Boost](<30.areas/PMIC/Buck-Boost/_index.md>) · [ChargePump](<30.areas/PMIC/ChargePump/_index.md>) · [Charger](<30.areas/PMIC/Charger/_index.md>) · [Common](<30.areas/PMIC/Common/_index.md>) · [Digital_Interface](<30.areas/PMIC/Digital_Interface/_index.md>) · [LDO](<30.areas/PMIC/LDO/_index.md>) · [LED_Driver](<30.areas/PMIC/LED_Driver/_index.md>) · [LoadSwitch](<30.areas/PMIC/LoadSwitch/_index.md>) · [PMU](<30.areas/PMIC/PMU/_index.md>) · [Power_Sequencer](<30.areas/PMIC/Power_Sequencer/_index.md>) · [Protection](<30.areas/PMIC/Protection/_index.md>) · [Thermal](<30.areas/PMIC/Thermal/_index.md>)

### MCU（[总览](<30.areas/MCU/_index.md>)）

核心参考：[MCU ATE 测试基础](<30.areas/MCU/Common/MCU_ATE测试基础.md>) · [MCU Trim](<30.areas/MCU/Common/MCU_Trim.md>) · [MCU FT](<30.areas/MCU/Common/MCU_FT.md>)

模块：[ADC](<30.areas/MCU/ADC/_index.md>) · [BLE_RF](<30.areas/MCU/BLE_RF/_index.md>) · [Boot_ROM](<30.areas/MCU/Boot_ROM/_index.md>) · [Clock](<30.areas/MCU/Clock/_index.md>) · [Comm_Interface](<30.areas/MCU/Comm_Interface/_index.md>) · [DAC](<30.areas/MCU/DAC/_index.md>) · [DFT](<30.areas/MCU/DFT/_index.md>) · [DMA_NVIC](<30.areas/MCU/DMA_NVIC/_index.md>) · [Digital_Peripheral](<30.areas/MCU/Digital_Peripheral/_index.md>) · [LCD_Driver](<30.areas/MCU/LCD_Driver/_index.md>) · [Memory](<30.areas/MCU/Memory/_index.md>) · [Motor_Control](<30.areas/MCU/Motor_Control/_index.md>) · [PGA_OpAmp](<30.areas/MCU/PGA_OpAmp/_index.md>) · [Security](<30.areas/MCU/Security/_index.md>) · [System](<30.areas/MCU/System/_index.md>) · [Touch](<30.areas/MCU/Touch/_index.md>) · [VREF_Sensor](<30.areas/MCU/VREF_Sensor/_index.md>)

### AEC-Q100 汽车可靠性（[总览](<30.areas/AEC-Q100/_index.md>)）

- [01_AECQ100_概述](<30.areas/AEC-Q100/01_AECQ100_概述.md>)
- [02_环境应力测试](<30.areas/AEC-Q100/02_环境应力测试.md>)
- [03_寿命测试](<30.areas/AEC-Q100/03_寿命测试.md>)
- [04_封装完整性](<30.areas/AEC-Q100/04_封装完整性.md>)
- [05_ESD与Latchup](<30.areas/AEC-Q100/05_ESD与Latchup.md>)
- [06_BurnIn与筛片](<30.areas/AEC-Q100/06_BurnIn与筛片.md>)
- [07_ATE量产车规测试](<30.areas/AEC-Q100/07_ATE量产车规测试.md>)
- [08_车规认证流程](<30.areas/AEC-Q100/08_车规认证流程.md>)

### 接口协议（[总览](<30.areas/接口协议/_index.md>)）

- [SPMI 协议详解](<30.areas/接口协议/SPMI_协议详解.md>) — MIPI SPMI 帧结构与命令集，PMIC 寄存器/DVS/Trim 通道
- [I2C 协议详解](<30.areas/接口协议/I2C_协议详解.md>) — 开漏上拉、时钟拉伸、仲裁、SMBus
- [SPI 协议详解](<30.areas/接口协议/SPI_协议详解.md>) — CPOL/CPHA 四模式、菊花链、Quad SPI
- [JTAG 协议详解](<30.areas/接口协议/JTAG_协议详解.md>) — TAP 状态机、边界扫描、BSDL

## 2. PMIC 深度资料 `PMIC/PMIC知识库/`

篇数不多但内容最深，专注 FT 与 Trim 的模块级细节。与 `30.areas/PMIC` 的关系是：那里看原理与方法总览，这里查 FT / Trim 的具体做法。

### FT 测试知识库（[索引](<PMIC/PMIC知识库/FT测试知识库/_index.md>)）

- [01_系统测试项](<PMIC/PMIC知识库/FT测试知识库/01_系统测试项.md>)
- [02_基准FT测试](<PMIC/PMIC知识库/FT测试知识库/02_基准FT测试.md>)
- [03_LDO测试](<PMIC/PMIC知识库/FT测试知识库/03_LDO测试.md>)
- [04_时钟测试](<PMIC/PMIC知识库/FT测试知识库/04_时钟测试.md>)
- [05_BuckBoost测试](<PMIC/PMIC知识库/FT测试知识库/05_BuckBoost测试.md>)
- [06_迟滞Buck测试](<PMIC/PMIC知识库/FT测试知识库/06_迟滞Buck测试.md>)
- [07_电压模Buck测试](<PMIC/PMIC知识库/FT测试知识库/07_电压模Buck测试.md>)
- [08_SOH_EIS_库仑计](<PMIC/PMIC知识库/FT测试知识库/08_SOH_EIS_库仑计.md>)
- [09_HKADC_XOADC](<PMIC/PMIC知识库/FT测试知识库/09_HKADC_XOADC.md>)
- [10_其他模块](<PMIC/PMIC知识库/FT测试知识库/10_其他模块.md>)

### Trim 测试知识库（[索引](<PMIC/PMIC知识库/Trim测试知识库/_index.md>)）

- [01_基准与参考源修调](<PMIC/PMIC知识库/Trim测试知识库/01_基准与参考源修调.md>)
- [02_BuckBoost变换器修调](<PMIC/PMIC知识库/Trim测试知识库/02_BuckBoost变换器修调.md>)
- [03_LDO低压差线性稳压器修调](<PMIC/PMIC知识库/Trim测试知识库/03_LDO低压差线性稳压器修调.md>)
- [04_迟滞Buck变换器修调](<PMIC/PMIC知识库/Trim测试知识库/04_迟滞Buck变换器修调.md>)
- [05_多相Buck变换器修调](<PMIC/PMIC知识库/Trim测试知识库/05_多相Buck变换器修调.md>)
- [06_其他辅助模块修调](<PMIC/PMIC知识库/Trim测试知识库/06_其他辅助模块修调.md>)

## 3. 调试经验库 `40.debug/`

按调试对象归档，单篇较短，偏现场排查。入口：[ATE 调试经验知识库](<40.debug/_index.md>)

- [ATE平台与仪器](<40.debug/ATE平台与仪器/_index.md>)（8 篇）— V93000、DPS、功率曲线、量测与资源限制
- [PMIC与Buck](<40.debug/PMIC与Buck/_index.md>)（9 篇）— 电源架构、Trim、波形与参数测试
- [案例](<40.debug/案例/_index.md>)（2 篇）— 来自实际测试现象的独立案例
- [模板](<40.debug/模板/_index.md>)（1 篇）— 新增案例时使用的简洁模板
- [测试方法与数字接口](<40.debug/测试方法与数字接口/_index.md>)（11 篇）— Pattern、OS、PPMU、接口与错误处理
- [项目与制程](<40.debug/项目与制程/_index.md>)（4 篇）— 项目计划、量产评审与 FAB 监控

## PMIC 内容的三条线

| 位置 | 定位 | 什么时候看 |
|---|---|---|
| [30.areas/PMIC](<30.areas/PMIC/_index.md>) | 原理与测试方法总览 | 学模块、查测试项目 |
| [PMIC/PMIC知识库](<PMIC/PMIC知识库/FT测试知识库/_index.md>) | FT / Trim 模块级深度细节 | 做 FT、定 Trim 方案 |
| [40.debug/PMIC与Buck](<40.debug/PMIC与Buck/_index.md>) | 现场调试与排查经验 | 遇到异常现象时 |

## 维护约定（建议）

- 新增体系化内容放 `30.areas/<领域>/<模块>/`，并更新该模块的 `_index.md`。
- 新增现场经验放 `40.debug/<分类>/`；独立案例用 `40.debug/模板/` 的模板，并更新分类索引。
- 临时剪藏整理后移入对应分类，不要长期留在根目录。
- 本文件只做总入口，不复制各分类索引的细节；结构变化时同步更新这里的链接。
- 标签规则：全小写、英文用连字符分隔（如 `buck-boost`、`final-test`），层级标签用 `/`（如 `ate调试/波形`）；不要用 `index`、`ate` 这类无区分度的标签；同一概念只保留一个写法。
- 索引文件统一命名为 `_index.md`。
