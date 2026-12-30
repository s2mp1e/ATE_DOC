---
title: "Boost 原理详解"
tags:
  - pmic
  - boost
  - principle
  - rhpz
  - true-shutdown
created: 2026-12-30
---

# Boost 原理详解

> 基础拓扑和常规测试项见 [[Boost_基本原理与测试]]，本文补原理层面的东西：为什么占空比不能太高、为什么环路带宽上不去、为什么关断了输出还有电、为什么短路保护难做。这些是看 datasheet 规格和判读异常波形时真正用得上的。

## 1. 拓扑与伏秒平衡

同步 Boost 的功率级只有四个元件：电感 L、低边开关 Q1（主开关）、高边开关 Q2（同步整流管，异步方案里是二极管）、输出电容 Cout。

```text
VIN ── L ──┬── Q2 ── VOUT
           │         │
           Q1       Cout
           │         │
          GND       GND
```

一个开关周期分两段：

| 阶段 | Q1 | Q2 | 电感电压 | 电感电流 | 负载由谁供电 |
|---|---|---|---|---|---|
| Ton（占空比 D） | 导通 | 关断 | $V_{IN}$ | 线性上升，斜率 $V_{IN}/L$ | Cout 独自放电 |
| Toff（占空比 $1-D$） | 关断 | 导通 | $V_{IN}-V_{OUT}<0$ | 线性下降，斜率 $(V_{OUT}-V_{IN})/L$ | 电感 + 输入一起供负载并给 Cout 充电 |

稳态时电感电流每个周期回到起点，即伏秒平衡（volt-second balance）：Ton 期间增加的磁通等于 Toff 期间减少的：

$$
V_{IN}\cdot D = (V_{OUT}-V_{IN})\cdot(1-D)
$$

解出升压比：

$$
\frac{V_{OUT}}{V_{IN}}=\frac{1}{1-D},\qquad D=1-\frac{V_{IN}}{V_{OUT}}
$$

两个直接推论，测试时经常用到：

1. **D 只由电压比决定**（理想 CCM 下与负载无关）。VIN=3.0V 升 5V，D=0.4；VIN=2.5V 升 5V，D=0.5。实测 D 比这个值大，差出来的部分就是损耗（开关压降、电感 DCR、二极管 Vf）在"吃"电压，环路靠加大 D 补回来。
2. **电感电流不是输出电流**。输出只在 Toff 期间从电感拿电，所以电感平均电流 $I_L=I_{OUT}/(1-D)$，也等于输入平均电流。升压比越高，电感、开关管、输入走线承受的电流相对输出电流放得越大。这是 Boost 效率和热设计比 Buck 难看的根本原因：同样输出 5V/1A，Buck 的电感电流约 1A，Boost 从 2.5V 升上来电感电流约 2A，导通损耗按 $I^2R$ 算是 4 倍量级。

## 2. CCM / DCM 与临界条件

电感电流纹波（峰峰值）：

$$
\Delta I_L=\frac{V_{IN}\cdot D}{L\cdot f_{SW}}
$$

CCM（continuous conduction mode）下电感电流谷值 $I_L-\Delta I_L/2>0$。谷值降到零就是临界（BCM），再轻载进入 DCM：电感电流每周期有一段时间归零，出现第三个"空闲"阶段，SW 节点会出现 LC 谐振振铃——波形上看到开关管关断后 SW 有一段衰减振荡，就是 DCM 的标志。

临界输出电流：

$$
I_{OUT,crit}=\frac{V_{IN}\cdot D\cdot(1-D)}{2L f_{SW}}
$$

CCM 与 DCM 的关键区别：

| | CCM | DCM |
|---|---|---|
| 升压比 | $1/(1-D)$，只跟 D 有关 | 与负载有关，负载越轻同样 D 升得越高 |
| 峰值电流 | $I_L+\Delta I_L/2$ | 相对平均值更高，RMS/平均比大 |
| 环路特性 | 有右半平面零点（第 4 节） | RHPZ 移到高频，近似一阶系统，好补偿 |
| 轻载效率 | 开关损耗占比大 | 天然适合跳脉冲/PFM |
| EMI | 谐波可预测 | 振铃带来额外高频噪声 |

同步 Boost 在轻载时如果强制 CCM（forced PWM），电感电流可以反向（从输出倒灌回输入），纹波和损耗都大；多数 PMIC 提供自动切 PFM/DCM 的模式，测轻载效率和纹波前先确认芯片处于哪种模式，否则数据对不上 datasheet 曲线。

## 3. 纹波与 RMS 电流：Cout 为什么比 Buck 辛苦

Buck 的输出电容只承受电感纹波电流；Boost 不一样：Ton 期间 Q2 关断，负载电流全部由 Cout 提供；Toff 期间电感电流减去负载电流给 Cout 充电。Cout 电流是大幅度脉动的，电压纹波近似：

$$
\Delta V_{OUT}\approx\frac{I_{OUT}\cdot D}{C_{OUT}\cdot f_{SW}}+I_{L,pk}\cdot ESR
$$

第一项是电容充放电，第二项是 ESR 上的阶跃。注意 ESR 项乘的是电感峰值电流而不是纹波——这就是 Boost 输出纹波对 Cout 的 ESR 特别敏感的原因，也是陶瓷电容（低 ESR）成为标配的原因。

各器件 RMS 电流（忽略纹波的近似，选型和估损耗够用）：

| 器件 | RMS 电流近似 | 说明 |
|---|---|---|
| 电感 L | $\approx I_L$ | $I_L=I_{OUT}/(1-D)$ |
| Q1（低边） | $I_L\sqrt{D}$ | 只在 Ton 导通 |
| Q2（高边）/二极管 | $I_L\sqrt{1-D}$ | 只在 Toff 导通，平均值恰好是 $I_{OUT}$ |
| Cout | $I_{OUT}\sqrt{\dfrac{D}{1-D}}$ | D 越大越惨，D=0.75 时约 $1.73\,I_{OUT}$ |

最后一行值得记住：高升压比时 Cout 的纹波电流额定值（ripple current rating）往往比容量先成为瓶颈。ATE 板上如果 loadboard 的 Cout 选小了，测出来的纹波和效率都不是芯片的问题。

## 4. 右半平面零点 RHPZ：Boost 环路的硬上限

这是 Boost 和 Buck 动态特性上最大的区别，值得单独讲透。

**成因。** 假设负载突然加重、VOUT 下跌，环路的第一反应是加大占空比 D，让电感多储能。但 D 加大意味着 Toff 变短——而输出只能在 Toff 期间从电感拿到能量。于是加大 D 的瞬间，送到输出的平均电流反而**先减小**，VOUT 先再往下掉一截，等电感电流爬升上来之后才回升。这种"控制量往上、输出先往下"的非最小相位行为，在传递函数里就是一个右半平面零点（right-half-plane zero, RHPZ）。

**位置。** CCM 下：

$$
f_{RHPZ}=\frac{R_{LOAD}(1-D)^2}{2\pi L}=\frac{V_{OUT}(1-D)}{2\pi L\, I_{OUT}}
$$

三个变量的影响方向：负载越重（R 越小、Iout 越大）、D 越大（升压比越高）、L 越大，RHPZ 频率越低。最恶劣点是最低 VIN + 满载。

**后果。** RHPZ 带来相位滞后却不衰减增益，没法用补偿网络抵消。工程上环路交越频率 fc 只能压在 $f_{RHPZ}/5$ 到 $f_{RHPZ}/3$ 以下（TI 的应用笔记给的量级是 1/5~1/10）。举例：5V 升 20V、3A、L=10µH，D=0.75，$f_{RHPZ}\approx6.6\text{kHz}$，fc 只能做到 1~2kHz 量级。同等功率的 Buck 交越频率做到几十 kHz 很常见。所以：

- Boost 的负载瞬态恢复天然比 Buck 慢，VOUT 跌落更深、拖尾更长，这是拓扑决定的，不是芯片没做好；
- 测 load transient 时如果规格给得比 Buck 宽松，先想 RHPZ，不要直接判芯片异常；
- 电流模控制能把内环做快、改善输入扰动抑制，但外环电压环仍然受 RHPZ 限制，带宽上限不变；
- 减小 L 能把 RHPZ 推高，但纹波和峰值电流变大，效率和 EMI 变差，是个交换。

DCM 下 RHPZ 移到远高于交越频率的位置，所以轻载/PFM 时环路反而好稳——这也是很多 Boost 在轻载波形看起来"更乖"的原因。

## 5. 同步 vs 异步

| | 异步（二极管整流） | 同步（MOS 管整流） |
|---|---|---|
| 整流压降 | 肖特基 Vf 约 0.3~0.5V | $I\cdot R_{DS(on)}$，大电流下小得多 |
| 效率 | 低压大电流时 Vf 损耗占比明显 | 高，尤其低 VOUT 场景 |
| 轻载 | 电流自然断续，不倒灌 | 需零电流检测关断 Q2 防倒灌，否则强制 CCM 损耗大 |
| 成本/面积 | 外置二极管占板 | 集成在 PMIC 内 |
| 风险 | 二极管反向恢复（肖特基基本没有） | 死区控制不当会直通 shoot-through |

PMIC 内部集成的基本都是同步方案；异步多见于外置开关管的大功率或高压 Boost（升到几十伏给背光、OLED 供电时，集成高边管的耐压和面积不划算）。测试上注意同步方案的死区时间和体二极管导通时间，SW 波形上 Q1 关断到 Q2 导通之间的台阶就是它，台阶越宽损耗越大。

## 6. 控制模式

| 模式 | 原理 | 特点 | 适用 |
|---|---|---|---|
| 电压模 PWM | 误差放大器输出与锯齿波比较定 D | 固定频率、EMI 可预测；补偿难（LC 双极点 + RHPZ），需 Type III | 频率精度要求高的场合 |
| 峰值电流模 | 每周期电感电流峰值由环路给定 | 内环快、限流天然逐周期、补偿简单；D>0.5 需斜坡补偿防次谐波振荡 | PMIC 主流 |
| COT（constant on-time） | 固定 Ton，靠关断时间调制 | 瞬态快、无需补偿；频率随 VIN/VOUT 漂移 | 追求瞬态的场景 |
| PFM / 跳脉冲 | 轻载时整周期跳过或降频 | 轻载效率高；纹波大、频谱不可预测 | 电池供电待机 |

Boost 特有的一点：峰值电流模在 D>0.5（升压比 >2）时如果没有斜坡补偿，会出现次谐波振荡——SW 波形表现为占空比一大一小交替、周期翻倍。ATE 上测到 fsw 异常或纹波出现低频包络，先怀疑这个。斜坡补偿量通常随 D 自适应，规格书里一般不单独给，靠波形判读。

## 7. 启动浪涌、真关断与负载断开

Boost 有个 Buck 没有的通路：**输入经电感、二极管（或 Q2 体二极管）直通到输出**。带来三个问题：

1. **启动浪涌 inrush**：上电瞬间 Cout 是空的，VIN 经 L 和二极管直接给 Cout 充电，电流只受电感和走线电阻限制，可能冲到数安培，拉垮输入电源或触发前端保护。软启动（soft-start）只能控制开关管那部分，对这条直通路无能为力——除非有隔离开关。
2. **关断不干净**：EN 拉低、开关停止后，VOUT 仍然约等于 VIN−Vf，负载还在耗电。对电池设备这是待机漏电的大头。
3. **输出短路时输入直通**：见下一节。

解决办法是在通路里串一个隔离/负载开关（isolation switch / load disconnect）：启动时先关断隔离管，用限流方式给 Cout 预充电，再正常升压；关断时断开隔离管，VOUT 真正降到 0，这叫 true shutdown / true output disconnect。datasheet 里写 "true shutdown"、"output disconnect"、"load disconnect" 的都是这个功能。实现位置有两种：串在电感之前（输入侧）或二极管之后（输出侧），效果相同，输出侧的管子要耐 VOUT 高压，输入侧的只耐 VIN。

测试要点：EN 关断后测 VOUT 是否归零、关断漏电流多少；启动时测输入电流峰值（inrush）是否在规格内；预充电阶段 VOUT 爬升斜率是否受控。这三项在没有隔离开关的 Boost 上测出"异常"是正常的拓扑行为，要先确认芯片有没有这个功能再下判据。

## 8. 输出短路保护为什么难

Buck 输出短路时，开关管一关断，能量通路就断了，逐周期限流很好做。Boost 短路时：VOUT=0，输入经电感和二极管对地短路，**开关管关不关都不影响这条通路**，短路电流由 VIN、L 的 DCR 和二极管决定，控制器无能为力。后果是电感和二极管持续大电流发热，直到前端保险或热保护动作。

所以 Boost 的短路保护必须依赖隔离开关：检测到 VOUT 异常低或电流超限后断开隔离管，或者用 hiccup 模式反复尝试。没有隔离开关的 Boost，datasheet 往往只给过流保护（限开关管峰值电流）而不承诺输出短路耐受——ATE 上做 SCP 测试前务必确认这一点，拿 Buck 的判据套 Boost 会烧板子。测试时用限流电源供电、短路时间受控，先小电流验证保护动作再加码。

## 9. 效率与损耗构成

| 损耗 | 表达式量级 | 随什么变大 |
|---|---|---|
| Q1/Q2 导通 | $I_{RMS}^2 R_{DS(on)}$ | 升压比（电流放大）、温度 |
| 开关损耗 | $\propto V_{OUT}\cdot I_L\cdot f_{SW}$ | VOUT 高、fsw 高 |
| 电感铜损 | $I_L^2 \cdot DCR$ | 升压比 |
| 电感磁芯损 | 与 $\Delta I_L$、fsw 相关 | 纹波大、频率高 |
| 死区体二极管 | $V_f\cdot I_L\cdot t_{dead}\cdot f_{SW}$ | 死区长、频率高 |
| 栅极驱动 + 静态 | $Q_g V_{drive} f_{SW}+I_q V_{IN}$ | 轻载时占比主导 |

两个规律：升压比越高效率越低（电流放大 + D 大导致 Q2 导通时间短、RMS 电流高）；轻载效率由静态电流和 PFM 策略决定，和满载效率是两回事，测的时候分开看。

## 10. 升压比极限

理想公式 D→1 时升压比趋于无穷，实际做不到，原因叠加：

- 损耗随 D 增大急剧上升，实际升压比曲线在 D 约 0.85~0.95 处掉头向下，再加大 D 输出反而降；
- Toff 太短，Q2 导通时间不足以把能量送出去，峰值电流失控；
- RHPZ 频率随 $(1-D)^2$ 塌陷，环路根本稳不住；
- 开关管最小关断时间、电流采样 blanking 时间给出硬上限。

PMIC 里单级 Boost 实用升压比一般不超过 4~6 倍（如 3V 升 12~18V 给背光）。需要更高时用两级级联、耦合电感（coupled inductor）或电荷泵倍压。测试最低 VIN 时注意：VIN 越低 D 越大，芯片可能先撞上最大占空比限制（max duty cycle clamp），表现为 VOUT 跟不住、随 VIN 下跌而下跌，这和 UVLO 关断是两种不同行为，波形上要分清。

## 11. ATE 测试要点汇总

| 测试项 | 关键条件 | 判读要点 |
|---|---|---|
| VOUT 精度 | VIN 取低/中/高三点，满载与轻载 | 低 VIN 点 D 最大，最容易暴露驱动/限流问题 |
| 效率 | VIN 最低点满载最恶劣 | 与 datasheet 曲线比对前确认 PFM/强制 PWM 模式 |
| 负载瞬态 | 满载阶跃 | 跌落深、恢复慢是 RHPZ 固有特性，按规格判 |
| 启动 inrush | Cout 放空后上电/使能 | 有隔离开关的测预充电限流；没有的测峰值是否伤前端 |
| 关断漏电 / VOUT 残压 | EN=0 | true shutdown 的应归零；无此功能的 VOUT≈VIN−Vf 属正常 |
| OCP | 逐步加负载 | 限的是开关峰值电流，换算到输出电流要除以升压比 |
| SCP | 输出短路，限流电源 | 先确认芯片是否承诺短路耐受，控制短路时长 |
| OVP | 空载/轻载、负载突卸 | Boost 空载易过冲，OVP 阈值与恢复方式都要测 |
| fsw / 占空比 | D>0.5 区域 | 占空比交替大小 = 次谐波振荡，查斜坡补偿 |
| 纹波 | 满载、低 VIN | ESR 项主导时纹波波形是阶跃形，先查 loadboard 的 Cout |

## 参考资料

- TI, Practical Feedback Loop Analysis for Voltage-Mode Boost Converter (SLVA633)：https://www.ti.com/lit/pdf/slva633
- TI, How to Approach a Power-Supply Design Part 3 (SLVAFJ5)：https://www.ti.com/lit/an/slvafj5/slvafj5.pdf
- TI TPS61046 datasheet（isolation switch 与 true disconnection 的说明）：https://www.mouser.ca/pdfDocs/tps61046.pdf
- ADI, Micropower SOT-23 Boost with Output Disconnect and Short Circuit Protection：https://www.analog.com/en/resources/technical-articles/micropower-sot23-boost-integrated-schottky-diode.html
- [[Boost_基本原理与测试]]、[[Buck-Boost_原理详解]]
