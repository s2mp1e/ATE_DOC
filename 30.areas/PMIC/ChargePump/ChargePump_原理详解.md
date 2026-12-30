---
title: "Charge Pump 原理详解"
tags:
  - pmic
  - charge-pump
  - switched-capacitor
  - principle
created: 2026-12-30
---

# Charge Pump 原理详解

> 本文是 [[ChargePump_原理与测试]] 的深化：那篇给测试参数清单，这篇讲清楚为什么电荷泵的输出会随负载下垂、为什么效率曲线是锯齿形、变比为什么要切换。

## 一、开关电容的本质：用电容搬运电荷

Charge Pump（电荷泵）也叫 switched-capacitor converter（开关电容变换器）。它没有电感，靠开关网络周期性地改变飞跨电容（flying capacitor, CFLY）的连接方式，把电荷从输入端一包一包搬到输出端。

以 2x 倍压（voltage doubler）为例，一个周期分两个相位：

| 相位 | CFLY 连接 | 发生什么 |
|------|-----------|----------|
| Phase 1（充电） | 并联在 VIN 与 GND 之间 | CFLY 充到接近 VIN，COUT 独自向负载供电 |
| Phase 2（泵升） | 下极板抬到 VIN，上极板接 VOUT | CFLY 与 VIN 串联叠加，VOUT 被推向 2×VIN，同时给 COUT 补电 |

稳态时每个周期搬运的电荷量决定了输出电流：

$$
I_{OUT} = f_{SW} \cdot \Delta Q
$$

其中 $\Delta Q$ 是每个周期 CFLY 净转移的电荷。这一条式子是理解电荷泵所有特性的钥匙：**输出电流本质上是"每周期电荷包 × 频率"**，所以频率、电容、允许的电压摆幅三者共同决定带载能力。

反压（inverting）是同一套动作的变体：Phase 1 把 CFLY 充到 VIN，Phase 2 把 CFLY 正极接地、负极接输出，得到约 −VIN。倍压、反压、降压（1/2 分压）只是开关连接方式不同，搬运电荷的原理完全一样。

### 电荷守恒给出的硬约束

理想开关电容变换器的变比 $M = V_{OUT}/V_{IN}$ 是由拓扑固定的有理数（2、1.5、1、1/2、−1……），而且输入电流与输出电流之比被电荷守恒锁死：

$$
I_{IN} = M \cdot I_{OUT}
$$

2x 倍压时输入电流恒为输出电流的 2 倍，1.5x 时为 1.5 倍。这不是损耗，是拓扑决定的。由此直接得到效率上限（见第五节）。

## 二、变比模式：1x / 1.5x / 2x / 3x 与 fractional charge pump

用两只飞跨电容的不同串并联组合，可以得到分数变比，这类器件叫 fractional charge pump。典型模式：

| 模式 | 变比 M | CFLY 连接方式（概念） | 典型用途 |
|------|--------|------------------------|----------|
| 1x | 1 | 开关直通（bypass），电容不参与 | VIN 已足够高时直供，效率最高 |
| 1.5x | 3/2 | 两只 CFLY 先串联充电、再并联放电（或反之） | 白光 LED 驱动的主力模式 |
| 2x | 2 | 单电容倍压，或两电容并联充电串联放电 | VIN 较低时升压 |
| 3x | 3 | 两电容串联叠加 | 低 VIN 驱动高 Vf LED、LCD 偏压 |
| −1x | −1 | 反压连接 | 负压轨（运放、音频、栅极关断） |
| 1/2x（2:1） | 1/2 | 串联充电、并联放电 | 快充直充（见 Charger 篇） |

### 为什么要切换模式

电荷泵的效率上限是 $V_{OUT}/(M \cdot V_{IN})$（推导见第五节）。M 越大，同样输出下效率上限越低。所以最优策略永远是：**选能满足输出电压的最小变比**。

以白光 LED 驱动为例（Vf ≈ 3.7V）：

- 电池 4.0V：1x 直通就够，效率上限 3.7/4.0 ≈ 92%
- 电池降到 3.6V：1x 不够了，切 1.5x，效率上限 3.7/(1.5×3.6) ≈ 69%；如果还停留在 2x，上限只有 3.7/(2×3.6) ≈ 51%
- 电池继续下降到 1.5x 也撑不住（计入输出阻抗压降），切 2x

模式切换的判据通常是电流源（LED 通道）两端的余量电压（headroom）：余量低于门限说明当前变比撑不住了，升一档；VIN 回升、余量过大时降一档。切换点必须带迟滞，否则 VIN 在门限附近抖动时会来回跳档，输出出现周期性毛刺。

模式切换瞬间，飞跨电容的连接方式突变，输出端会有一次电荷再分配，表现为 VOUT 的台阶或毛刺。这是 fractional charge pump 固有的，ATE 测试要专门抓这个点（见第七节）。

## 三、等效输出阻抗模型：SSL 与 FSL

电荷泵不是理想电压源。它的等效电路是：**理想变比电压源 $M \cdot V_{IN}$ 串联一个等效输出电阻 $R_{OUT}$**：

$$
V_{OUT} = M \cdot V_{IN} - I_{OUT} \cdot R_{OUT}
$$

$R_{OUT}$ 有两个极限区间，取决于开关周期与 RC 时间常数的关系。

### 慢开关极限 SSL（slow-switching limit）

频率较低时，每个相位内 CFLY 都能充分充放电到接近稳态，转移电荷量由电容和电压差决定。此时：

$$
R_{SSL} \approx \frac{k}{f_{SW} \cdot C_{FLY}}
$$

$k$ 是与拓扑有关的系数（单电容倍压时约为 1）。注意这个"电阻"在电路里并不存在——它来自电荷包的离散搬运：负载电流越大，每周期需要搬的电荷越多，CFLY 两端的电压摆幅就越大，等效为输出电压随电流线性下垂。频率翻倍或电容翻倍，$R_{SSL}$ 减半。

### 快开关极限 FSL（fast-switching limit）

频率升高到每个相位来不及充放电完全时，电荷转移被开关导通电阻 $R_{ON}$ 和电容 ESR 卡住。此时 $R_{OUT}$ 趋近一个与频率无关的下限：

$$
R_{FSL} \approx 2 \sum_i R_i \cdot a_i^2
$$

其中 $R_i$ 是各开关的导通电阻，$a_i$ 是该开关流过的电荷与输出电荷之比（charge multiplier）。直观理解：开关电阻越小、并联通路越多，FSL 下限越低。

### 合成模型

工程上常用均方根合成近似真实输出阻抗：

$$
R_{OUT} \approx \sqrt{R_{SSL}^2 + R_{FSL}^2}
$$

| | SSL | FSL |
|---|---|---|
| 出现条件 | $f_{SW}$ 低，相位内充分 settling | $f_{SW}$ 高，相位内充放电不完全 |
| $R_{OUT}$ 由什么决定 | $f_{SW}$、$C_{FLY}$ | 开关 $R_{ON}$、电容 ESR |
| 提频的效果 | $R_{OUT}$ 线性下降 | 几乎无效，只增加开关损耗 |
| 降阻手段 | 加大 CFLY、提高频率 | 加大开关管尺寸、降低 ESR |

**算例**：2x 倍压，$f_{SW}$ = 1MHz，CFLY = 1µF，则 $R_{SSL}$ ≈ 1/(10⁶×10⁻⁶) = 1Ω。带 100mA 负载，输出下垂 100mV。若开关 $R_{ON}$ 合成 $R_{FSL}$ = 0.6Ω，总 $R_{OUT}$ ≈ √(1²+0.6²) ≈ 1.17Ω。此时再把频率提到 2MHz，$R_{SSL}$ 降到 0.5Ω，总阻抗约 0.78Ω，收益已经明显递减——这就是很多电荷泵把频率定在几百 kHz 到 1MHz 量级的原因。

这个模型对 ATE 的意义：测 $R_{OUT}$ 不用测阻抗，测两个负载点下的 $\Delta V_{OUT}/\Delta I_{OUT}$ 即可；而且由 $R_{OUT}$ 随频率的变化能判断器件工作在哪个区间、飞跨电容是否接对。

## 四、纹波

输出纹波来自两个部分：

1. **COUT 放电纹波**：Phase 1 期间 CFLY 在充电、与输出断开，负载电流全靠 COUT 供，COUT 电压线性下降。近似：

$$
\Delta V_{OUT} \approx \frac{I_{OUT}}{f_{SW} \cdot C_{OUT}}
$$

2. **电荷注入台阶**：Phase 2 开始时 CFLY 接入输出，电荷再分配造成电压跳变，幅度与 CFLY/COUT 比值有关。

减小纹波的手段就是公式里的三项：提高频率、加大 COUT、减小负载。注意 CFLY 加大主要降 $R_{OUT}$，对纹波的帮助不如 COUT 直接。

与电感型 DC-DC 相比，电荷泵纹波通常大一个量级（几十 mV 常见），且纹波频率就是开关频率本身（或其倍频，取决于相位交错设计）。多相交错（interleaving，两组 CFLY 反相工作）可以把纹波频率翻倍、幅度减半，是大电流电荷泵的常用手法。

## 五、效率：锯齿曲线从哪来

由第一节的电荷守恒 $I_{IN} = M \cdot I_{OUT}$，理想效率上限为：

$$
\eta_{max} = \frac{V_{OUT} \cdot I_{OUT}}{V_{IN} \cdot I_{IN}} = \frac{V_{OUT}}{M \cdot V_{IN}}
$$

这条式子解释了电荷泵效率的全部特征：

- **效率由变比与电压比决定，与负载电流无关（理想情况）**。2x 倍压把 3.6V 升到 5V，上限 = 5/(2×3.6) = 69%，开关做得再好也超不过。
- **VIN 变化时效率是锯齿形**：固定 M 时，VIN 越高分母越大、效率越低；VIN 降到撑不住、切换到更小 M 的瞬间，效率跳升。TI 的白皮书把这条曲线称为 charge pump 的标志性 sawtooth 效率曲线，电感型变换器则是近似平坦。
- 实际效率还要扣掉：开关导通损耗（FSL 项）、栅极驱动与开关损耗（随频率上升）、静态电流 $I_Q$（轻载时占比大，所以轻载效率掉得快）、电容 ESR 损耗。

变比选择的原则因此很明确：**在能维持输出的前提下用最小 M**，这正是 fractional charge pump 做 1x/1.5x/2x 自动切换的全部理由。反过来说，如果应用的 VIN 范围很宽、VOUT 又固定，电荷泵必然在某些 VIN 段效率难看，这时电感型方案更合适。

## 六、与电感型 DC-DC 对比

| 维度 | Charge Pump | 电感型 Buck/Boost |
|------|-------------|-------------------|
| 储能元件 | 陶瓷电容（小、薄、便宜） | 电感（体积和高度的主要来源） |
| 变比 | 固定有理数，靠模式切换逼近 | 占空比连续调节，任意变比 |
| 效率 | 上限 $V_{OUT}/(M V_{IN})$，随 VIN 锯齿变化；变比贴合时可达 95%+ | 全范围 85–95%，曲线平坦 |
| 输出电流 | 传统型几十到几百 mA；2:1 直充型可达数 A（靠大开关+多相） | mA 到数十 A |
| 纹波 | 较大（几十 mV），频率=开关频率 | 较小（mV 级），可滤波 |
| EMI | 无电感磁场辐射，但开关电流脉冲尖锐，输入端需注意 | 开关节点 dv/dt、电感漏磁是主要源 |
| 布局敏感度 | 低，无大电流环路电感问题 | 高，SW 节点、功率环路要仔细处理 |
| 负压产生 | 天然支持（反压模式） | 需要反相 Buck-Boost 或耦合电感 |
| 成本 | 外围只有电容，BOM 低 | 电感成本和面积 |

一句话选型：**电流不大、变比能贴合、空间紧张、或需要负压时用电荷泵；宽输入范围、大电流、效率全程都要高时用电感型。**

## 七、典型应用

| 应用 | 用法 | 为什么用电荷泵 |
|------|------|---------------|
| 高侧栅极驱动供电 | 倍压产生高于 VIN 的栅压，驱动 N-MOS 高侧开关 | 栅极电流极小（只在开关瞬间），电荷泵的弱带载完全够用；很多 Charger/Buck 芯片内部集成一路给外置 FET 供电（如 ACDRV 输出高于 VBUS 约 6V） |
| 负压轨 | 反压模式产生 −VIN | 运放双电源、音频功放（输出静态点为 0，省隔直电容）、LCD 偏压、栅极关断负压 |
| 白光 LED 驱动 | 1x/1.5x/2x fractional + 电流源 | LED Vf 与电池电压接近，分数变比效率好；无电感省面积 |
| 音频 | 正负双轨供电（Class-G/H 功放升压或负压） | 避免输出耦合电容，改善低频响应 |
| USB OTG VBUS | 电池升压到 5V 给外设 | 早期小电流 OTG 常用；现在大电流多用 Boost，电荷泵版胜在体积 |
| 快充直充 | 2:1 分压，输入 2×VBAT、电流减半 | 变比恰好贴合时效率 97% 以上，详见 [[Charger_原理详解]] |
| Flash/EEPROM 高压 | 多级倍压（Dickson 结构）产生 10V+ | 电流需求 µA 级，多级串联即可 |

## 八、ATE 测试要点

在 [[ChargePump_原理与测试]] 的参数表基础上，原理层面要盯住这几项：

| 测试项 | 方法 | 判据/备注 |
|--------|------|-----------|
| 变比模式与切换点 | 固定 IOUT，VIN 从高到低扫，记录模式切换的 VIN 与切换时 VOUT 毛刺幅度 | 切换点带迟滞：升档与降档门限不同，两个方向都要扫 |
| 等效输出阻抗 $R_{OUT}$ | 两个负载点测 $\Delta V_{OUT}/\Delta I_{OUT}$ | 与 $1/(f C_{FLY})$ 量级比对，可反推 CFLY 是否接对、频率是否正常 |
| 效率 | 测 VIN/IIN 与 VOUT/IOUT，$\eta = P_{OUT}/P_{IN}$ | 先算上限 $V_{OUT}/(M V_{IN})$，实测与上限的差距才是器件损耗；不要拿电感型的效率标准卡电荷泵 |
| 纹波 | AC 耦合测 VOUT，带宽按规格；同时测纹波频率反推 $f_{SW}$ | 纹波与 IOUT 成正比、与 COUT 成反比，测试条件必须写明负载和电容 |
| 启动与软启动 | EN 拉高，测 VOUT 爬升时间与输入浪涌电流 | CFLY 初始无电荷，浪涌取决于软启动设计 |
| 轻载行为 | 小 IOUT 下测效率与纹波 | 有些器件轻载降频或跳周期（burst），纹波频谱会变，判据要分开定 |
| 负压模式 | 测 −VOUT 精度、带载下垂、纹波 | 负压轨常给模拟电路供电，纹波判据比正压严 |
| 短路/过流保护 | VOUT 短路测限流值与恢复 | 电荷泵短路电流由 $R_{OUT}$ 天然限制，量级约 $M V_{IN}/R_{OUT}$ |

测试环境注意：飞跨电容和输出电容的容值、ESR 直接决定 $R_{OUT}$ 和纹波，loadboard 上电容选型要与 datasheet 推荐一致，并记录在测试条件里；陶瓷电容的直流偏压降容（DC bias derating）会让有效容值明显小于标称，测得的 $R_{OUT}$ 偏大时先排查这一项。

## 参考资料

- Analog Devices, Negative Charge Pumps Achieve Inductor-Like Efficiency for WLED Backlights（fractional 变比效率推导）: https://www.analog.com/en/resources/technical-articles/negative-charge-pumps-achieve-inductorlike-efficiency-for-wled-backlights.html
- TI 白皮书 The Forgotten Converter（电荷泵与电感型对比、锯齿效率曲线）: https://www.ti.com.cn/cn/lit/wp/slpy005/slpy005.pdf?ts=1764310763374
- Charge Pump Calculator（SSL/FSL 输出阻抗模型）: https://calcengines.com/electronics/dc-dc-converters/charge-pump-calculator/
- Zupan, Design of an Integrated Switched Capacitor DC-DC Converter for Negative Supply Voltage Generation（SSL/FSL 推导）: https://repository.tugraz.at/publications/marc21/mvh3t-vfm65/files/704036_zupan_dominik_2018.pdf?download=1
- TI, Ultra-Fast USB Battery Charging With Power Dense Switched-Cap Converters: https://www.ti.com/lit/an/slyt819/slyt819.pdf?ts=1725138729962
- [[ChargePump_原理与测试]]
- [[Charger_原理详解]]
