---
title: "AE Sensor Signal Chain: Parameters, Feeding and Filtering"
title_zh: "带前置放大声发射传感器：参数、馈电与滤波设计记录"
excerpt: "A GI35 40 kHz AE sensor with a built-in 40 dB preamp: what the datasheet actually says, why a constant-voltage preamp needs a feed inductor, and how the 20–60 kHz bandpass chain was sized."
excerpt_zh: "GI35 内置 40 dB 前放的 40 kHz 声发射传感器：规格书里那些数到底指什么、恒压前放为什么要馈电电感，以及 20–60 kHz 带通链怎么定下来的。"
date: 2026-12-02 09:00:00 +0800
categories: [projects, acoustics]
tags: [ae-sensor, iepe, analog, filter, gi35, ad4004, ad7606]
permalink: /posts/ae-sensor-design/
image: /assets/images/acoustics/gi35-calibration.png
---

<span data-zh-title="带前置放大声发射传感器：参数、馈电与滤波设计记录" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

> Design note, 2026-12-02. The part is a GI35 acoustic emission sensor with a built-in 40 dB preamp, 40 kHz resonance, 15–70 kHz range. This write-up covers the datasheet readings, the two-wire feeding question, gain sizing against ADC choices, and the 20–60 kHz bandpass chain. The numbers here come from the datasheet, the calibration certificate and a design calculation — not from a bench measurement of my own board.

## 1. What the datasheet actually says

Chinese spec sheet:

![GI35 Chinese specification table](/assets/images/acoustics/gi35-spec-cn.png)

Resonance 40 kHz, range 15–70 kHz, sensitivity peak >75 dB, ceramic face, SMA side connector, 22 × 42.6 mm, 79 g. The last column reads "40dB28V" — integral preamp, 40 dB, 28 V.

The English sheet adds an item the Chinese one leaves out:

![GI35 English specification, output impedance marked](/assets/images/acoustics/gi35-spec-en.png)

**Preamp. Impedance 50 Ω.** This one is easy to misread. It is the Thevenin equivalent output impedance of the preamp at the signal frequency — a source impedance, not a DC load resistor sitting between the core and ground. The 28 V supply current is not 28 V / 50 Ω.

Supply is where the real surprise was. The usual back-of-envelope for these sensors is 24–30 V at 2–10 mA. I asked the manufacturer; the answer was **24–30 V DC, current no less than 70 mA**. That is an order of magnitude above the estimate, so the supply chain has to be re-sized around 70 mA rather than 10 mA.

## 2. Reading the calibration curve

Certificate for serial A010:

![GI35 frequency response calibration certificate, serial A010](/assets/images/acoustics/gi35-calibration.png)

The vertical axis says `Sensitivity dB ref 1 V/(m/s)`. That reference matters — it is a velocity sensitivity, and the definition is:

![Sensitivity dB definition](/assets/images/acoustics/db-definition.png)

`S_dB = 20·log10( S / (1 V/(m/s)) )`

![Sensitivity conversion formula](/assets/images/acoustics/db-conversion.png)

Converting back gives 0 dB = 1 V/(m/s) = 1 mV/(mm/s). So 60 dB is 1000 V/(m/s), 78 dB about 7.9 V/(mm/s), 84 dB about 15.8 V/(mm/s).

Read off the A010 curve:

- 24 kHz and 31 kHz peaks ≈ 84 dB ≈ 15.8 V/(mm/s)
- 40 kHz ≈ 78 dB ≈ 7.9 V/(mm/s)
- 70 kHz ≈ 60 dB ≈ 1 V/(mm/s)
- 100 kHz ≈ 52 dB ≈ 0.4 V/(m/s) — careful, that last one is per metre, i.e. 0.0004 V/(mm/s)

A concrete example: at 40 kHz with 1 µm/s surface velocity (0.001 mm/s), the sensor puts out roughly 7.9 × 0.001 = 7.9 mV. At 10 µm/s it is 79 mV. That is the scale the following stage has to work with.

## 3. Why a constant-voltage preamp needs a feed inductor

The sensor has two wires: coax core and shield. Signal rides on 28 V DC, so it is a two-wire feed. The same core has to present different impedances to DC and to AC — DC goes through a feed inductor into the preamp supply pin, AC goes through a coupling capacitor to the output. The inductor is near a short at DC and high impedance over 20–80 kHz, which is what separates the two.

![Two-wire sensor DC and AC equivalent circuits](/assets/images/acoustics/bias-tee.png)

This is the same job a bias tee does. The interesting part is why IEPE sensors don't need one:

![IEPE constant-current feed versus AE constant-voltage feed](/assets/images/acoustics/iepe-vs-ae-feed.png)

An IEPE sensor is fed from a current source, and a current source is already high impedance to AC. It plays the inductor's role by itself. The preamp here is constant-voltage fed, and a voltage source has output impedance near zero — it would short the signal to ground. So the inductor has to be added deliberately to fake a high impedance. A 2.2 mH part does that.

Also worth noting: 70 mA through a feed inductor is not the same design problem as 4 mA through one. Check the inductor's DC resistance and current rating before picking the part.

## 4. Gain sizing

Two different dB scales show up in the literature and they are easy to mix up. The ">75 dB" in the sensor table is velocity sensitivity referenced to 1 V/(m/s). The 35–90 dB used in AE monitoring is voltage dB referenced to 1 µV. Similar numbers, different meaning.

![Sensor output and post-amplifier gain window](/assets/images/acoustics/gain-window.png)

Measured partial-discharge data from a PAC DiSP-24 system with an R15I built-in-preamp sensor (same class as this one):

![Transformer partial discharge measurements](/assets/images/acoustics/ae-db-table.png)

| AE dB (ref 1 µV) | Output | Context |
|---|---|---|
| 35–40 dB | 56–100 µV | site threshold / background |
| ≤55 dB | ≤0.56 mV | weak discharge |
| 75 dB | 5.6 mV | pencil-lead break, 0.5 mm HB at 100–140 mm |
| 90 dB | 31.6 mV | strong discharge |

So the sensor output sits in tens of µV to tens of mV. The built-in 40 dB preamp has already multiplied the bare piezo signal by 100; the following stage does not need another few hundred thousand.

With AD4004 (VREF 5 V, bias 2.5 V, ±2.5 V swing):

![Post-amplifier gain options](/assets/images/acoustics/gain-table.png)

×50 (about 34 dB) is the sweet spot:

- Noise is not the limit. The preamp output noise is around 20 µVrms; ×50 gives 1 mVrms. The AD4004's 37 µVrms referred to input is only 0.74 µV — well below the sensor noise. More gain cannot improve SNR, it just saturates sooner.
- Weak discharge still resolves: 0.56 mV × 50 = 28 mV ≈ 370 LSB.
- Strong discharge has headroom: 32 mV × 50 = 1.6 V, leaving 0.9 V to the rail.

With AD7606C-18 on its ±10 V range, ×20 is enough; in some cases no extra gain is needed at all.

For the wide dynamic range (35–90 dB, 55 dB span), a two-step PGA (×10 monitor / ×100 inspect on trigger) is the flexible option. A fixed ×50 also works if the application only needs a present/absent decision and can tolerate clipping on strong discharge. The trigger threshold at 35–40 dB works out to 56–100 µV at the sensor, 2.8–5 mV after ×50.

One thing to settle before fixing any gain: do a pencil-lead break. Snap a 0.5 mm HB lead 100–140 mm from the sensor; output should hit 75 dB (about 5.6 mV) with channel-to-channel error inside ±5 dB. Use that measured number to set the gain — literature values are a starting point only.

Transformer sites are also noisier than the discharge itself. Fans, oil pumps and magnetostriction sit right in the sensor's 15–70 kHz band. PAC puts the analog filter at 100–400 kHz on site; this sensor works below that, in the mechanically busy part of the spectrum. An analog bandpass before the amplifier plus a software criterion combining amplitude, 10 µs–3 ms duration and mains correlation does more for detection rate than piling on gain.

## 5. The 20–60 kHz bandpass chain

The constraint is a low end that rejects mechanical noise and a high end that stays flat to 60 kHz while also providing anti-aliasing at 1 MSPS. Single-pole RC will not do it. The chain is 2-pole high-pass → gain stage → 4-pole low-pass.

Three corner frequencies:

- **High-pass at 15 kHz.** Butterworth is −3 dB at fc; 15 kHz costs only 1.2 dB at 20 kHz, while pushing 5 kHz mechanical noise down 19 dB and 50 Hz down 99 dB.
- **Low-pass at 80 kHz.** At 60 kHz the loss is 0.4 dB, and 500 kHz (Nyquist at 1 MSPS) is already −64 dB — enough to double as the anti-aliasing filter. Setting fc to 60 kHz would drop the signal itself by 3 dB at 60 kHz.
- **Gain in the middle.** Total ×31 = gain stage ×12 × low-pass A's 1.152 × low-pass B's 2.235. For ×50, change the gain stage to ×20 (Rf = 19 kΩ).

| Stage | Topology | Values | Components |
|---|---|---|---|
| High-pass | 2-pole Sallen-Key, Butterworth, unity gain | fc = 15 kHz, Q = 0.707 | C1=C2=10 nF C0G; R1=1.5 kΩ, R2=750 Ω (1%) |
| Gain | non-inverting | ×12 (or ×20) | Rf=11 kΩ, Rg=1 kΩ; ×20 → Rf=19 kΩ |
| Low-pass A | 2-pole Sallen-Key | fc=80 kHz, Q=0.541, K=1.152 | C1=C2=2.2 nF C0G; R1=R2=910 Ω; Rg=10 kΩ, Rf=1.54 kΩ |
| Low-pass B | 2-pole Sallen-Key | fc=80 kHz, Q=1.307, K=2.235 | C1=C2=2.2 nF C0G; R1=R2=910 Ω; Rg=4.7 kΩ, Rf=5.8 kΩ |
| ADC drive | passive RC | charge-kickback filter | 200 Ω + 180 pF |

The easy mistake here is using Q = 0.707 for both low-pass sections. A 4th-order Butterworth needs 0.541 and 1.307. Two 0.707 sections cascade to −6 dB at fc and the passband edge collapses. For Sallen-Key, K = 3 − 1/Q, hence K = 1.152 and 2.235; the two gains multiply to 2.57 and have to be counted in the total.

Expected response:

| Frequency | High-pass | Low-pass | Total |
|---|---|---|---|
| 10 kHz | −7.8 dB | ~0 dB | −7.8 dB |
| 20 kHz | −1.2 dB | ~0 dB | −1.2 dB |
| 24 kHz | −0.6 dB | ~0 dB | −0.6 dB |
| 40 kHz | −0.1 dB | −0.02 dB | −0.1 dB |
| 60 kHz | ~0 dB | −0.42 dB | −0.42 dB |
| 80 kHz | ~0 dB | −3 dB | −3 dB |
| 100 kHz | ~0 dB | −8.4 dB | −8.4 dB |
| 500 kHz | ~0 dB | −63.7 dB | −63.7 dB |

The 24–53 kHz region, where this sensor is most sensitive, stays within 0.6 dB.

Implementation details that matter:

- Bias every op-amp non-inverting input to VREF/2 = 2.5 V, buffered from a divider — not VCC/2 directly. Output common mode is also 2.5 V; AD4004's IN− goes to AGND. Input is AC-coupled, so each stage re-establishes the 2.5 V common mode.
- ADA4807-1/2 is enough (180 MHz, 1 mA). Four active stages fit in two dual op-amps. Keep feedback resistors in the 1–12 kΩ range rather than tens of kΩ.
- Resistors 1%, capacitors C0G/NP0. X7R loses 10–20% capacitance under 2.5 V DC bias, which shifts Q and fc enough to change the passband shape.
- At 20 kHz the high-pass input impedance is about 1.6 kΩ; the sensor's 50 Ω source causes roughly 3% division (−0.15 dB). No extra buffer needed.
- Switchable gain: swap the gain-stage Rf between 11 kΩ and 19 kΩ with an analog switch for ×31 / ×51, or replace the stage with a PGA such as AD8250. Default low, switch high on trigger.
- Keep filter capacitors tight to the op-amp pins and ground, solid analog ground plane, and keep the LT8330 switching node and feed inductor away from this chain.

If four active stages are too many parts, a switched-capacitor filter (LTC1068, MAX297 8th-order elliptic) sets fc from a clock and has a very steep stopband. The cost is clock feedthrough noise — for a few-mV AE signal that needs measuring on the bench. Analog active filtering is the safer default.

Verification: sweep 5 kHz to 100 kHz and check that 20 kHz and 60 kHz are within about 0.8 dB of each other, 10 kHz is down 8 dB, 100 kHz down 8 dB and 500 kHz down more than 60 dB. Then do the pencil-lead break and work backwards from the measured amplitude to confirm the gain. A correct sweep curve alone does not mean the gain is right.

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

> 设计记录，2026-12-02。对象是 GI35 声发射传感器，内置 40 dB 前放，谐振 40 kHz，频率范围 15–70 kHz。这篇把规格书怎么读、两线制馈电为什么要电感、增益按什么定，以及 20–60 kHz 带通链怎么算的整理在一起。数据来自规格书、校准证书和设计计算，不是我自己板子的实测。

## 一、规格书里的几个数

中文规格书：

![GI35 中文规格参数表](/assets/images/acoustics/gi35-spec-cn.png)

谐振 40 kHz，范围 15–70 kHz，灵敏度峰值 >75 dB，陶瓷接收面，SMA 侧面接口，22 × 42.6 mm，79 g。最后一栏写的是 40dB28V——内置前放、40 dB、28 V。

英文规格书多了一条中文版没写的：

![GI35 英文规格，输出阻抗已标注](/assets/images/acoustics/gi35-spec-en.png)

**Preamp. Impedance 50 Ω。** 这个数容易被误读。它是前放在信号频率下的戴维南等效输出阻抗，是源内阻，不是跨接在芯线与地之间的直流负载电阻。28 V 供电电流不是 28 V / 50 Ω。

供电才是意外的地方。这类传感器通常按 24–30 V、2–10 mA 估算。我问了厂家，答复是 **24–30 V 直流，电流建议不小于 70 mA**。比经验值大一个数量级，电源链得按 70 mA 重新核算，不能按 10 mA 留余量。

## 二、校准曲线怎么读

序列号 A010 的校准证书：

![GI35 频响校准曲线，序列号 A010](/assets/images/acoustics/gi35-calibration.png)

纵轴写的是 `Sensitivity dB ref 1 V/(m/s)`。这个参考基准要留意——它是振动速度灵敏度，定义是：

![灵敏度分贝定义](/assets/images/acoustics/db-definition.png)

`S_dB = 20·log10( S / (1 V/(m/s)) )`

![灵敏度换算公式](/assets/images/acoustics/db-conversion.png)

反推过来：0 dB = 1 V/(m/s) = 1 mV/(mm/s)。60 dB 是 1000 V/(m/s)，78 dB 约 7.9 V/(mm/s)，84 dB 约 15.8 V/(mm/s)。

A010 这条曲线的读数：

- 24 kHz 和 31 kHz 峰值约 84 dB ≈ 15.8 V/(mm/s)
- 40 kHz 约 78 dB ≈ 7.9 V/(mm/s)
- 70 kHz 约 60 dB ≈ 1 V/(mm/s)
- 100 kHz 约 52 dB ≈ 0.4 V/(m/s)，注意这里是每米，换成每毫米是 0.0004 V/(mm/s)

举个具体例子：40 kHz 处表面速度 1 µm/s（0.001 mm/s），传感器输出大概 7.9 × 0.001 = 7.9 mV；10 µm/s 时是 79 mV。后级要处理的就是这个量级。

## 三、恒压前放为什么要馈电电感

传感器只有两根线：同轴芯线和屏蔽层。信号叠加在 28 V 直流上，是两线制供电。同一根芯线，直流回路和交流回路看到的阻抗必须不同——直流经馈电电感进前放供电脚，交流经隔直电容耦合输出。电感对直流近似短路，对 20–80 kHz 呈高阻抗，靠这个做频率分离。

![两线制传感器的直流与交流等效回路](/assets/images/acoustics/bias-tee.png)

这就是偏置三通干的活。有意思的是 IEPE 传感器为什么不需要：

![IEPE 恒流源与 AE 恒压源馈电对比](/assets/images/acoustics/iepe-vs-ae-feed.png)

IEPE 用恒流源供电，恒流源本身对交流就是高阻抗，电感那一步它自己就做了。这里的前放是恒压供电，恒压源输出阻抗接近 0，信号会被直接短路到地，所以得人为加电感造出高阻抗，用 2.2 mH 来扮演这个角色。

还有一点：70 mA 流过馈电电感，和 4 mA 流过是两回事。选电感前要看直流电阻和额定电流，不能只看感值。

## 四、增益定多少

文献里有两套 dB 标度，很容易混。参数表里的 >75 dB 是以 1 V/(m/s) 为参考的振动速度灵敏度；声发射里说的 35–90 dB 是以 1 µV 为参考的电压 dB。数值接近，含义完全不同。

![传感器输出与后级增益窗口](/assets/images/acoustics/gain-window.png)

变压器局放实测数据来自 PAC DiSP-24 系统，配 R15I 内置前放传感器，和本次这类同级别：

![变压器局放实测数据表](/assets/images/acoustics/ae-db-table.png)

| 声发射 dB (ref 1 µV) | 输出电压 | 场景 |
|---|---|---|
| 35–40 dB | 56–100 µV | 现场阈值 / 背景噪声 |
| ≤55 dB | ≤0.56 mV | 弱放电 |
| 75 dB | 5.6 mV | 断铅标定，0.5 mm HB，距 100–140 mm |
| 90 dB | 31.6 mV | 强放电 |

传感器输出就在几十 µV 到几十 mV。内置 40 dB 前放已经把裸压电片信号放大 100 倍，后级不需要再做几十万倍放大。

以 AD4004 为例（VREF 5 V，偏置 2.5 V，有效摆幅 ±2.5 V）：

![后级增益选项](/assets/images/acoustics/gain-table.png)

×50（约 34 dB）比较合适：

- 噪声不是瓶颈。前放输出噪声约 20 µVrms，×50 后 1 mVrms。AD4004 的 37 µVrms 折算到输入只有 0.74 µV，远低于传感器噪声。增益再大也改善不了信噪比，只会提前饱和。
- 弱放电还看得见：0.56 mV × 50 = 28 mV，约 370 LSB。
- 强放电有余量：32 mV × 50 = 1.6 V，离 2.5 V 满量程还有 0.9 V。

如果用 AD7606C-18 的 ±10 V 量程，×20 就够，某些场景甚至可以不加。

动态范围有 55 dB（35–90 dB），单一固定增益两头难兼顾。PGA 两档（×10 监测 / 触发后 ×100 细看）最灵活；只判断有无局放、能接受强放电削顶的话，固定 ×50 也行。35–40 dB 对应传感器端 56–100 µV，×50 后 2.8–5 mV，可以作为触发门限。

定增益前有件事得先做：断铅标定。0.5 mm HB 笔芯在距传感器 100–140 mm 处折断，输出应到 75 dB（约 5.6 mV），各通道误差 ±5 dB 内。用这个实测值反推增益，文献数据只能当起点。

变压器现场噪声比局放大得多。风扇、油泵、铁芯磁致伸缩都在传感器 15–70 kHz 这个频段里。PAC 现场把模拟滤波设在 100–400 kHz，这支传感器工作在更低、也就是机械噪声更密集的位置。放大前加带通，软件上用「幅度 + 持续时间 10 µs–3 ms + 工频相关性」联合判据，比单纯堆增益更能提高检出率。

## 五、20–60 kHz 带通链

矛盾在低端和高端：低端要挡住机械噪声（风扇、磁致伸缩、工频谐波），高端要 60 kHz 通带平坦，同时在 1 MSPS 下兼顾抗混叠。单靠一阶 RC 做不到，用「2 阶高通 + 增益级 + 4 阶低通」。

三个拐点这么定：

- **高通 15 kHz**。Butterworth 在 fc 处 −3 dB，取 15 kHz 时 20 kHz 只损失 1.2 dB，同时 5 kHz 机械噪声压低 19 dB，50 Hz 压低 99 dB。
- **低通 80 kHz**。60 kHz 处只掉 0.4 dB，500 kHz（1 MSPS 时的 Nyquist）已经 −64 dB，可以兼作抗混叠。要是把 fc 设成 60 kHz，信号自己在 60 kHz 就掉 3 dB 了。
- **增益放中间**。总增益 ×31 = 增益级 ×12 × 低通 A 的 1.152 × 低通 B 的 2.235。要 ×50 时把增益级改成 ×20（Rf = 19 kΩ）。

| 级 | 拓扑 | 参数 | 元件 |
|---|---|---|---|
| 高通 | 2 阶 Sallen-Key，Butterworth，单位增益 | fc = 15 kHz，Q = 0.707 | C1=C2=10 nF C0G；R1=1.5 kΩ，R2=750 Ω（1%） |
| 增益 | 同相放大 | ×12（可切 ×20） | Rf=11 kΩ，Rg=1 kΩ；×20 时 Rf=19 kΩ |
| 低通 A | 2 阶 Sallen-Key | fc=80 kHz，Q=0.541，K=1.152 | C1=C2=2.2 nF C0G；R1=R2=910 Ω；Rg=10 kΩ，Rf=1.54 kΩ |
| 低通 B | 2 阶 Sallen-Key | fc=80 kHz，Q=1.307，K=2.235 | C1=C2=2.2 nF C0G；R1=R2=910 Ω；Rg=4.7 kΩ，Rf=5.8 kΩ |
| ADC 驱动 | 无源 RC | 电荷反冲滤波 | 200 Ω + 180 pF |

这里最容易错的是两个低通节都用 Q = 0.707。4 阶 Butterworth 必须一个 0.541、一个 1.307；两节都按 0.707 做，级联后在 fc 处掉 6 dB，通带边缘直接塌掉。Sallen-Key 里 K = 3 − 1/Q，所以低通 A 的 K = 1.152、低通 B 的 K = 2.235，两级增益相乘 2.57，分配总增益时要算进去。

预期频响：

| 频率 | 高通 | 低通 | 合成 |
|---|---|---|---|
| 10 kHz | −7.8 dB | ~0 dB | −7.8 dB |
| 20 kHz | −1.2 dB | ~0 dB | −1.2 dB |
| 24 kHz | −0.6 dB | ~0 dB | −0.6 dB |
| 40 kHz | −0.1 dB | −0.02 dB | −0.1 dB |
| 60 kHz | ~0 dB | −0.42 dB | −0.42 dB |
| 80 kHz | ~0 dB | −3 dB | −3 dB |
| 100 kHz | ~0 dB | −8.4 dB | −8.4 dB |
| 500 kHz | ~0 dB | −63.7 dB | −63.7 dB |

24–53 kHz 是这支传感器灵敏度最高的区域，总起伏不到 0.6 dB。

几个实现细节：

- 所有运放同相端接 VREF/2 = 2.5 V，从基准分压后再缓冲，不要直接用 VCC/2。输出共模也是 2.5 V，AD4004 的 IN− 接 AGND。输入已经隔直，所以每级都要重新建立 2.5 V 共模。
- ADA4807-1/2 足够（180 MHz、1 mA），4 个有源级用两片双运放。反馈电阻控制在 1–12 kΩ，别用几十 kΩ。
- 电阻 1%，电容必须 C0G/NP0。X7R 在 2.5 V 直流偏压下容量掉 10–20%，Q 和 fc 跟着漂，带通形状就变了。
- 20 kHz 时高通输入阻抗约 1.6 kΩ，传感器 50 Ω 输出阻抗造成的分压约 3%（−0.15 dB），不用额外缓冲。
- 可切换增益用模拟开关切增益级 Rf（11 kΩ / 19 kΩ）得到 ×31 / ×51，或者直接用 PGA（如 AD8250）替掉这一级。默认低增益监测，触发后切高增益。
- 滤波电容紧贴运放引脚接地，模拟地平面完整；LT8330 的开关节点和馈电电感远离这条链路。

如果四级有源滤波元件太多，可以考虑开关电容滤波器（LTC1068、MAX297 八阶椭圆低通），时钟频率定 fc，带外抑制很陡。代价是时钟馈通噪声——对几 mV 级的声发射信号得实测评估，通常还是模拟有源滤波更稳妥。

验证时从 5 kHz 扫到 100 kHz：20 kHz 和 60 kHz 应基本等幅（差约 0.8 dB），10 kHz 衰减约 8 dB，100 kHz 衰减约 8 dB，500 kHz 衰减 60 dB 以上。然后再做断铅标定，用实测输出幅度反推增益够不够——扫频曲线对，不等于增益就落对了。

</div>
