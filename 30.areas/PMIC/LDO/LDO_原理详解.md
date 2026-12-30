---
title: "LDO 原理详解"
tags:
  - pmic
  - ldo
  - principle
  - psrr
created: 2026-12-30
---

# LDO 原理详解

基础参数和测法见 [[30.areas/PMIC/LDO/LDO_原理与测试|LDO 原理与测试]]，本文讲清背后的环路、器件选择和频率特性。

## 1. 拓扑与环路

LDO 就是一个带反馈的受控电阻：误差放大器比较 FB 分压和 VREF，驱动 Pass FET 的栅极，调节其等效电阻，把多余的电压吃掉。

$$
V_{OUT} = V_{REF}\left(1+\frac{R_1}{R_2}\right)
$$

效率上限由压差决定，没有开关损耗可优化：

$$
\eta_{max} = \frac{V_{OUT}}{V_{IN}} \cdot \frac{I_{OUT}}{I_{OUT}+I_q}
$$

3.3V→1.8V 的 LDO 效率天花板就是 55%，压差越大越热。LDO 的价值不在效率，在噪声、PSRR、瞬态和简单。PMIC 里 LDO 供电的通常是 PLL、ADC、RF、摄像头模拟这类对纹波敏感、电流不大的轨。

环路里三个关键极点（PMOS/PNP 型）：

| 极点 | 位置 | 特点 |
|---|---|---|
| 主极点 P(DOM) | 误差放大器输出（高阻节点驱动 Pass FET 大栅电容） | 设计时定死，决定带宽 |
| 负载极点 P(LOAD) | 输出节点，$f = 1/(2\pi R_{LOAD} C_{OUT})$ | **随负载电流移动**：轻载时 R 大、极点频率低，最容易撞上主极点 |
| Pass 管极点 P(PASS) | Pass FET 寄生电容 | 频率较高，但管子越大越低 |

稳定性要求环路增益过 0dB 时斜率是 -20dB/dec（等效单极点），相位裕度 45°~60°。负载极点到处跑是 LDO 补偿的全部难点。

## 2. Pass FET 类型对比

| 类型 | 接法 | Dropout | Iq | 环路特点 | 适用 |
|---|---|---|---|---|---|
| PMOS | 共源，源接 VIN | 低，$I \cdot R_{DS(on)}$，50~200mV | 低（栅极无直流电流） | 输出阻抗高，负载极点低，补偿要小心 | PMIC 主流 |
| NMOS | 源极跟随器，漏接 VIN | 高，需要 $V_{GS}$ 余量，0.5~1V；加电荷泵抬栅压可降到 ~200mV | 低，电荷泵另耗电流 | 输出阻抗低（1/gm），负载极点高，天然稳定、瞬态快 | 需要快瞬态/低噪声，有更高电压轨给栅极供电时 |
| PNP | 共射，发射极接 VIN | 0.2~0.5V（$V_{CE(sat)}$） | 高，基极电流 $I_{OUT}/\beta$ 全算 Iq，轻载效率差 | 同 PMOS 类问题 | 老式通用 LDO |
| NPN | 射极跟随器 | 高，$V_{BE}$+饱和压降，~1V 以上 | 基极电流 | 输出阻抗低，稳定 | 老式 78xx 类，不是真 LDO |

PMOS 的 dropout 可以做得很小，但管子要做大，栅电容随之变大，主极点被拉低，相位裕度变差——dropout 和稳定性直接打架，这是 LDO 设计的核心权衡。NMOS 面积效率高（同面积电流大），但栅压要比 VOUT 高一个 $V_{GS}$，PMIC 里常用另一路更高电压轨或电荷泵供栅极驱动，测 Iq 时这部分电流算在哪个电源域要分清。

## 3. Dropout 与 Rdson

进入 dropout 区，Pass FET 栅压被误差放大器拉到极限（PMOS 栅极到地），管子进入深线性区，等效成一个电阻：

$$
V_{DO} = I_{OUT} \cdot R_{DS(on),max}
$$

- dropout 正比于负载电流，规格书给的都是满载值；测的时候必须在额定电流下测
- $R_{DS(on)}$ 随温度上升，高温 dropout 更大
- 临界点附近环路增益已经开始塌：PSRR、负载调整率在进入 dropout 前就先恶化（可差 20~30dB）。所以"还能稳压"和"性能达标"是两回事，应用上要留 headroom，一般 VIN ≥ VOUT + dropout + 100~200mV 才谈得上 PSRR 指标
- dropout 的定义：VOUT 跌到标称值 -2%（或 -100mV，依规格）时的 VIN-VOUT。不同定义测出的数不一样，对规格时先确认定义

## 4. Iq 与地电流

$$
I_q = I_{IN} - I_{OUT}
$$

Iq 包含：参考源、误差放大器偏置、FB 分压电流、保护电路。注意几个口径问题：

- **地电流（Ground Current）**在双极型 LDO 里等于 Iq（基极电流从地走）；CMOS LDO 两者基本同义
- Iq 随负载变：有些设计偏置电流随负载自适应（轻载降偏置省电、重载升偏置保瞬态），规格书 Iq 一般给空载或轻载值
- 关断电流（Shutdown Current）和 Iq 不是一回事，前者是 EN=0 时的漏电，nA~µA 级
- 低 Iq 与性能互斥：偏置小 → 放大器 gm 小、带宽低 → PSRR、噪声、瞬态都差。nA 级 Iq 的 LDO 响应是 ms 级的，只适合常开 RTC 轨
- 电流效率 $I_{OUT}/(I_{OUT}+I_q)$ 在轻载时决定整机待机功耗，PMIC 待机轨的 Iq 是硬指标

## 5. PSRR 为什么随频率掉

PSRR 定义 $20\log(\Delta V_{IN}/\Delta V_{OUT})$，它本质上是环路增益随频率变化的镜像，分三段：

| 频段 | 主导因素 | 典型值 |
|---|---|---|
| 低频（DC~1~10kHz） | 环路增益高，输入扰动被反馈纠正 | 60~80dB |
| 中频（10kHz~1MHz） | 放大器增益以 -20dB/dec 下降，PSRR 跟着掉，在环路交越频率附近最低 | 20~50dB |
| 高频（>1MHz） | 环路已无能为力，靠 Pass FET 寄生电容与 Cout 的分压；Cout 阻抗越低 PSRR 越好，直到 Cout 的 ESL 谐振后反弹 | 0~30dB，甚至为负 |

几个实际推论：

- 规格书的 PSRR 是某个频点（常 1kHz）、某个负载、某个 headroom（常 1V）下的数。Buck 在 2MHz 开关，喂给 LDO 的纹波在 2MHz，要看 2MHz 处的 PSRR，那里可能只有 20~30dB
- headroom 越小 PSRR 越差：接近 dropout 时 Pass 管进入线性区，环路增益塌，100kHz 处可差 10~20dB
- Cout 越大、ESR/ESL 越低，高频 PSRR 越好；但 Cout 也在环路里，改大要确认稳定性
- 前馈电容 Cff（跨在 FB 上分压电阻上）在中频段抬升 PSRR 和瞬态，代价是启动变慢
- 测 PSRR 时注入的 AC 幅度不能把 LDO 推进 dropout 或限流，注入网络（隔直电容+偏置）本身的频响要先校准扣除

## 6. 噪声来源与降噪

LDO 输出噪声（µVrms，10Hz~100kHz 积分）的主要来源：

1. **参考源（bandgap）噪声**，被闭环增益 $1+R_1/R_2 = V_{OUT}/V_{REF}$ 放大。输出电压越高的 LDO 噪声越大，根源在此
2. **误差放大器**的输入噪声，同样被增益放大
3. FB 分压电阻的热噪声
4. Pass FET 的沟道噪声，一般不是主项

降噪手段：

- **NR/BYP 引脚电容**：在参考源输出对地加电容，低通滤掉参考噪声。代价是启动时间变长（电容充电），µF 级电容可让启动到几十 ms
- **Cff 前馈电容**：高频时 FB 分压被短路，噪声增益降到 1，同时改善 PSRR 中频段和负载瞬态
- 增大 Cout 压低高频噪声密度，但对 1/f 噪声（低频段）帮助有限
- 低噪声 LDO（<10µVrms）靠的是低噪声参考 + 大偏置电流，Iq 必然不低

噪声和 PSRR 是两件事：PSRR 是对输入纹波的抑制，噪声是 LDO 自己产生的。给 PLL 供电两个都要看。

## 7. 稳定性、ESR 窗口、极点零点

老式 PMOS/PNP LDO 靠 Cout 的 ESR 提供一个零点来补偿负载极点：

$$
f_{Z(ESR)} = \frac{1}{2\pi \cdot ESR \cdot C_{OUT}}
$$

ESR 太小（MLCC 只有几 mΩ）零点频率太高，来不及补偿 → 振荡；ESR 太大零点太低，增益在高频还撑着，撞上 Pass 管极点 → 也振荡。所以规格书给一个 **ESR 窗口**（如 0.1Ω~20Ω 的钽电容时代参数）。现代"陶瓷稳定"（ceramic-stable）LDO 用内部 Miller/Ahuja 补偿，不需要 ESR 零点，MLCC 直接可用，但仍有最小有效容量要求。

实际应用注意：

- MLCC 直流偏压衰减后有效容量可能只有标称的 40%~70%，按标称值选型可能踩到最小容量以下
- 轻载是稳定性最差的点（负载极点最低），只在满载测不振不代表轻载不振
- 振荡的表现：VOUT 上有几十 kHz~几 MHz 的持续振铃/正弦，DC 电压看着还"对"，纹波和 Iq 异常。ATE 上靠纹波峰峰值或 AC 耦合采样抓
- Cout 放在芯片引脚边，走线电感会改变等效 ESR/ESL，loadboard 和应用板不一致时结论不能互推

## 8. Capless LDO

SoC 内部的 LDO 没有外接电容的引脚和面积，靠片上 pF~nF 级负载电容工作。难点是输出极点频率高且随负载大幅移动。常见结构：

- **FVF（Flipped Voltage Follower）**：Pass 管栅极由一个低阻抗的跟随器节点驱动，局部反馈环带宽大，瞬态快；外环负责 DC 精度。双环补偿用片上电容
- **NMOS 源极跟随**：输出阻抗天然低，输出极点推高，补偿容易；需要栅压抬升（电荷泵或高电压轨）
- **自适应偏置**：负载大时自动加大偏置电流抬带宽，轻载降偏置省 Iq
- **瞬态增强电路**：检测 VOUT 下陷，临时大电流拉栅极，补上没有大 Cout 的电荷缺口

Capless 的代价：负载瞬态下陷比外接 µF 电容的大一个量级，PSRR 高频段也弱。它适合给数字核、PLL 这种片上负载供电，负载电容本身就是去耦的一部分。测试时负载电容要用片上等效值（pF~nF），loadboard 上随手并一个 µF 会把问题掩盖掉。

## 9. Bypass 模式与防倒灌

- **Bypass 模式**：VIN 降到接近 VOUT 时，Pass FET 全开，LDO 退化成一个开关（压降 = $I \cdot R_{DS(on)}$），不再稳压但保持供电。电池供电设备靠它把放电末端榨干。有些 PMIC 的 bypass 是独立开关管，导通电阻比 Pass FET 小
- **反向电流 / 防倒灌（Reverse Current Protection）**：VOUT > VIN 时（输出电容没放完、别的轨反灌、VIN 掉电），PMOS 的体二极管会形成 VOUT→VIN 的通路。防倒灌电路检测反向电流后关 Pass 管（或切换体电位），保护输入源不被反充。测法：VIN 断开或拉低，输出端加压，测反向漏电流
- 关断放电（Output Discharge）：EN=0 时内部开关把 Cout 放掉，保证下次启动时序干净；放电电阻大小决定放电时间，测关断波形时看

## 10. 并联 LDO

单个 LDO 电流不够时并联两个，难点和多相 Buck 一样是均流，但 LDO 没有电感帮忙：两个电压源直接并联，设定值差 5mV 就可能一个满载一个空载。做法：

- 输出串小电阻（ballast）做下垂均流，牺牲调整率和 dropout
- 专用并联设计：主 LDO 定电压，从 LDO 电流环跟随，或共用参考和误差放大器只并 Pass 管
- PMIC 内部并联通常是设计好的（共用环路），外部把两个独立 LDO 直接并输出一般不允许，先查手册

## 11. LDO 与 Buck 级联

PMIC 里最常见的组合：Buck 先降到接近目标的电压，LDO 再精修。

- Buck 输出设为 VOUT + dropout + 余量（如 1.8V 轨用 Buck 出 2.0V 再 LDO 到 1.8V），LDO 损耗只有 0.2V×I，效率损失小，纹波被 PSRR 压掉
- 余量留多少是权衡：留少了 LDO 接近 dropout、PSRR 塌；留多了效率差、发热
- Buck 的开关频率决定 LDO 要抑制的纹波频率，选 LDO 时看该频点的 PSRR，不是 1kHz 的数
- 级联稳定性：Buck 的输出阻抗峰值和 LDO 的输入特性相互作用，中间电容既是 Buck 的 Cout 又是 LDO 的 Cin，取值要同时满足两边
- 启动时序：Buck 先起来 LDO 再使能，或 LDO 使能跟随 Buck 的 PG 信号；测整机时序时这一段要覆盖

## 12. ATE 测试要点

| 原理点 | 测试项 | 测法/判据要点 |
|---|---|---|
| 环路 DC 精度 | 输出精度、线/负载调整率 | 多 VIN、多负载测 VOUT；精度含 VREF、失调、分压比误差，trim 后复测 |
| Dropout=$I \cdot R_{DS(on)}$ | Dropout 电压 | 满载下扫 VIN，VOUT 跌 2% 处读数；先确认规格定义（-2% 还是 -100mV） |
| Iq 构成 | Iq、关断电流 | 空载测 IIN；µA/nA 级要 SMU 高精度档，注意 loadboard 漏电和电容充电等待时间 |
| PSRR 随频率掉 | PSRR spot 点 | 在规格频点（常含 Buck 开关频率附近）注入 AC 测衰减；headroom 按规格条件给，注入幅度别推进 dropout |
| 噪声来源 | 输出噪声 | ATE 上一般不测全带宽噪声（需低噪声放大+频谱），量产靠设计保证+抽测；测时注意环境噪声底 |
| 稳定性/ESR 窗口 | 振荡筛查 | 轻载+满载、最小 Cout 条件下测纹波峰峰值；振荡时 DC 还"对"，必须测 AC |
| 瞬态（环路带宽+Cout） | 负载瞬态 | 电流阶跃测下陷/过冲和恢复时间；电子负载 di/dt 和线缆电感要控制 |
| Capless | 无外接电容下精度/瞬态 | loadboard 不并大电容，负载电容按片上等效值模拟 |
| Bypass | bypass 导通压降 | VIN 拉低进 bypass，测 $V_{IN}-V_{OUT}$ 随电流的斜率 |
| 防倒灌 | 反向漏电流 | 输出加压、输入断开或拉低，测反向电流 |
| 并联均流 | 每路电流分配 | 表征时串采样电阻测；量产看总限流点是否达标 |
| Buck 级联 | 级联效率、纹波抑制 | Buck+LDO 一起测输出纹波和总效率；单独测 LDO 时 VIN 纹波条件要复现 Buck 的 |

loadboard 注意事项：

- Cout 用规格推荐的容量和类型，MLCC 注意偏压衰减后的有效值；测稳定性时用最小有效容量那一档
- Iq 测试的漏电路径：loadboard 上的 TVS、指示灯、上拉电阻都可能吃掉 µA 级电流，低 Iq 测试要专用通道或先测空板底噪
- PSRR 注入网络的隔直电容和偏置电感在板上实现，其频响要校准；注入点尽量靠近 VIN 引脚
- 噪声/纹波测量走线远离开关节点，Buck 和 LDO 同板时 SW 铜皮不要从 LDO 输出下方过
- 热：满载 dropout 测试时 LDO 功耗 $(V_{IN}-V_{OUT})I$ 不小，结温上升会让 dropout 和精度漂移，测试时长和散热条件要一致

## 参考资料

- LDO PSRR 三频段与环路增益关系：https://eeprimers.com/ldo-and-converters/
- LDO PSRR/噪声/dropout 与布局：https://fosterpcba.com/blog/a65
- ESR 零点与稳定性窗口（TI SLVA115 解读）：https://100nf.com/articles/ldo-stability-and-noise/
- Pass 管类型与 dropout 对比：https://coursetron.com/analog/ldo-regulator-design
- Capless FVF LDO 结构：https://arxiv.org/pdf/2310.18998
- 内部：[[30.areas/PMIC/LDO/LDO_原理与测试|LDO 原理与测试]]、[[30.areas/PMIC/Buck/Buck_原理详解|Buck 原理详解]]
