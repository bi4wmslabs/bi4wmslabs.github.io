---
title: "Why We Passed on a Faster SAR ADC for 8-Channel 24-bit Sampling"
title_zh: "8 通道 24bit 同步采样，为什么最后放弃了更快的 SAR 型 ADC"
excerpt: "SAR is faster and cheaper — so why did the design land on a delta-sigma part? Three constraints decided it."
excerpt_zh: "SAR 更快、更便宜，为什么最后选了 Σ-Δ？把 8 通道同步、抗混叠、可诊断三条约束算清楚，答案就变了。"
date: 2026-10-01 21:30:00 +0800
categories: [octet, firmware]
tags: [requirements, architecture, stm32h7, ad7768]
permalink: /posts/octet-01-requirements/
series: "OCTET DAQ001 八通道 IEPE 采集器"
series_no: 1
series_total: 7
---

<span data-zh-title="8 通道 24bit 同步采样，为什么最后放弃了更快的 SAR 型 ADC" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 · 8-Channel IEPE Acquisition Unit</p>
  <p class="bi-series-nav">Design &amp; Debugging Notes · Part 1 of 7 · <a href="/octet-series/">Series index</a> · <a href="/posts/octet-02-architecture/">Next →</a> · <a href="https://github.com/bi4wmslabs/octet">Source code</a></p>
</div>


By the third selection meeting we had three ADC datasheets spread across the table. Everyone assumed the answer was SAR—fast, cheap, no group delay, the default pick for "high-speed acquisition." We ended up choosing a Σ-Δ instead. This is how that argument talked us out of our intuition.

## 1. The symptom: eight channels at once, and the data rate is the first shock

The requirement was plain enough: eight IEPE channels, 24 bits, up to 256 kSPS per channel, synchronous sampling.

Turning that sentence into a bandwidth number was the first sobering moment:

```
8 channels × 256k SPS × 3 bytes = 6.14 MB/s
```

Add frame headers, timestamps, and status bytes and the real stream comes to about 6.2 MB/s. That number means two things:

- Fast Ethernet tops out at a theoretical 12.5 MB/s and realistically runs 8–9 MB/s, so we'd be **just barely there, with almost no margin**;
- Onboard storage has to keep up with a sustained 6 MB/s write and must never stall for even a millisecond.

Looking at what was available off the shelf, neither end of the market fit:

- **Bench acquisition cards**: plenty of channels and strong specs, but expensive, bulky, and tied to an industrial PC—no way to hang one next to a machine for distributed deployment;
- **Simple loggers**: cheap, but short on sample rate, bit depth, and synchronicity, and usually offline to boot.

The gap in the middle was the slot we wanted. But "we'll take the middle" isn't a selection criterion—the ADC was actually decided by three constraints.

## 2. Investigation: where SAR falls apart

SAR's strengths are well known: fast conversion, low latency, high per-channel throughput. The problem is that those strengths are built on time-division multiplexing, and time division is exactly what we didn't want.

**First cut: synchronicity.**

The usual trick for a fast multichannel SAR is a multiplexer up front, converting one channel in turn. Sampling eight channels in turn means a fixed time offset between channels is baked in—in an eight-channel system at 256 kSPS, the gap between adjacent channels can reach microseconds.

For vibration monitoring that's fatal. Phase measurement, cross-correlation, and transfer functions between channels all rest on the premise that the samples are simultaneous. Time-division data is wrong in the time domain, and no amount of downstream processing brings it back. True simultaneity would mean eight SARs side by side plus eight sample-and-holds, doubling cost and board area on the spot.

**Second cut: anti-alias filtering.**

A SAR needs an analog low-pass filter ahead of it, or high-frequency content folds into the band and becomes indistinguishable once folded. At 256 kSPS the anti-alias corner has to be pushed down near 100 kHz with a steep enough roll-off.

Eight channels means eight filters. Each one at least second order, with precision passives matched across channels—any inconsistency and the channels' amplitude responses no longer line up. Worse, those filters take up more PCB area than the ADC itself, and the slightest carelessness in the analog frontend layout brings noise back in.

**Third cut: status information.**

The scary thing in the field isn't inaccurate data, it's inaccurate data you don't know about. A sensor disconnected, a channel saturating at full scale, a channel wired to the wrong place—if the ADC only emits clean samples, software has to guess at all of it.

In a SAR design that means external circuitry plus the MCU's own ADC to watch for those conditions: another round of channels, another round of calibration.

## 3. Root cause: we didn't want "fast," we wanted synchronous and diagnosable

Three rounds of discussion boil down to one sentence: **the core metric for this product isn't per-channel speed; it's eight channels captured at the same instant, tagged with status, with no external analog frontend needed to make it work.**

Once that's written down, the selection logic flips. You're no longer comparing conversion times—you're comparing who can make the whole chain shorter.

## 4. The fix: Σ-Δ + built-in anti-alias filtering + direct SAI connection

The AD7768BSTZ we settled on happens to answer all three points.

**Synchronicity**: all eight channels sample genuinely at once, each with its own Σ-Δ modulator sharing one clock. There's no inter-channel time offset to account for, and none of the downstream phase algorithms need correction.

**Anti-alias filtering**: the filters are on-chip. That saves far more than eight sets of passives—layout pressure on the whole analog frontend, channel-matching calibration, and the noise-coupling risk that comes with all of it simply disappear. Suddenly there's plenty of room on the board for IEPE bias and protection.

**Diagnosability**: every channel's data carries its own 8-bit status header with channel number, saturation flag, and error flag. Software gets not a bare sample but "sample plus its state at that moment." A sensor open, a channel miswired, a signal pinned at full scale—firmware knows immediately instead of waiting for the user to notice a weird waveform.

There was one dividend we didn't appreciate at the time and that later saved the project:

The AD7768's data port can hook straight into the STM32H753's **SAI** peripheral for slave-mode DMA reception. Two DOUT lines (four channel slots each) carry all eight channels, with the CPU out of the loop the whole way. When we later fought for 256 kSPS throughput, this hardware path was the only link that never became a bottleneck.

## 5. Two chips we cut in the process

The same logic removed two parts from the original design:

- **AT24C128C (EEPROM)**: parameter storage is only a few KB, and the MCU's internal dual-bank FLASH covers it easily—saving an I2C trace and a component;
- **W25Q128 (NOR Flash)**: originally meant for logs and configuration backup, but the onboard SD NAND already handles the filesystem, so this was a redundant investment.

Selection isn't about adding parts; often it's about daring to delete them. Every chip you remove is one less failure path, one less line on the BOM, one fewer variable to hold in your head when something goes wrong in the field.

## 6. Takeaways: three selection principles worth keeping

1. **Write the one sentence that states your core metric before you open a datasheet.** While the metric is unfrozen, any parameter can find a part to support it; freeze it into a sentence and the wrong parts eliminate themselves.
2. **Price in the cost of external support.** SAR is cheap, but it demands eight analog frontends, eight filters, and extra status-monitoring circuitry—all of it needing area, debug time, and matching calibration. Judge on chip price alone and you'll reach exactly the opposite conclusion.
3. **Prefer parts that solve the problem inside the chip.** Built-in anti-alias filtering and a built-in status header are really about collapsing a system-level problem into one device. For a small or midsize team, that matters far more than saving a few dollars.

*To be continued in the next part.*

</div>
<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 八通道 IEPE 采集器</p>
  <p class="bi-series-nav">设计与调试实录 · 第 1 篇 / 共 7 篇 · <a href="/octet-series/">系列目录</a> · <a href="/posts/octet-02-architecture/">下一篇 →</a> · <a href="https://github.com/bi4wmslabs/octet">源码仓库</a></p>
</div>

选型会开到第三次，桌上摊着三份 ADC 规格书。所有人都觉得应该选 SAR——它快、便宜、没有群延迟，是“高速采集”的默认答案。最后定下来的却是 Σ-Δ。这篇记录那次论证怎么推翻直觉的。

## 一、现象：8 个通道一起采，数据量先把人吓住了

需求很朴素：8 通道 IEPE，24bit，单通道最高 256 kSPS，同步采样。

把这句话翻译成带宽，是第一个让人清醒的时刻：

```
8 通道 × 256k SPS × 3 字节 = 6.14 MB/s
```

加上帧头、时间戳和状态字节，实际推流约 6.2 MB/s。这个数字意味着两件事：

- 百兆以太网的理论上限 12.5 MB/s，实际能跑 8~9 MB/s，**刚刚够，几乎没有余量**；
- 板载存储必须跟得上 6 MB/s 的持续写入，而且不能出现毫秒级的写阻塞。

再看市面上的现成方案，两头都不合适：

- **台式采集卡**：通道多、指标高，但价格贵、体积大、绑死在工控机上，没法挂到设备旁边做分布式部署；
- **简易记录仪**：便宜，但采样率、位深、同步性都不够，通常还不能联网。

中间那块空地，就是我们要占的位置。但“占中间”不构成选型依据——真正决定 ADC 的，是下面三个约束。

## 二、分析：SAR 在这三个地方会塌

SAR 型的优势是公认的：转换快、延迟低、单通道吞吐高。问题是它的优势建立在“分时复用”上，而我们恰恰不要分时。

**第一刀：同步性。**

高速多通道 SAR 的常规做法是前面挂多路复用器，逐通道轮流转换。8 个通道分时采样，意味着通道之间天然存在固定时差——一个 256 kSPS 的 8 通道系统，相邻通道最大时间差可以到微秒级。

对振动监测来说这是致命的。测相位、做互相关、算通道间的传递函数，全都建立在“同一时刻”这个前提上。分时采样的数据在时域上就是错的，后期怎么补都补不回来。要真同步，就得 8 片 SAR 并排 + 8 套采样保持，成本和布板面积立刻翻倍。

**第二刀：抗混叠。**

SAR 前面必须有模拟低通滤波器，否则高频分量会折叠进带内，而且折叠后无法区分。256 kSPS 的采样率，抗混叠截止点要压到 100 kHz 附近，还得有足够陡的滚降。

8 个通道就是 8 套滤波器。每套至少二阶、精密阻容、通道间要匹配——一致性稍有差异，通道间的幅频响应就对不齐。更麻烦的是，这些滤波器占的 PCB 面积比 ADC 本身还大，而模拟前端的布局稍有不慎，噪声就上来了。

**第三刀：状态信息。**

工业现场最怕的不是“数据不准”，而是“数据不准但你不知道”。传感器断线、超量程饱和、通道接错，如果 ADC 只吐纯净样本，这些异常只能靠软件猜。

SAR 方案里，这些都得靠外部电路加 MCU 的 ADC 去监测，又是一轮通道、又一轮校准。

## 三、根因：我们要的不是“快”，是“同步且可诊断”

把三轮讨论压成一句话：**这个产品的核心指标不是单通道速度，而是 8 个通道在同一时刻的、带状态标记的、不需要外部模拟前端配合的数据。**

这句话一写下来，选型逻辑就变了。不是在比谁的转换时间短，而是在比谁能让整条链路更短。

## 四、解决：Σ-Δ + 内置抗混叠 + 直连 SAI

最终选的 AD7768BSTZ，恰好把这三点都接住了。

**同步性**：8 通道真正同时采样，每个通道独立的 Σ-Δ 调制器，共享同一时钟。通道间没有时差这个变量，后面所有相位相关的算法都不需要修正。

**抗混叠**：滤波器内置。这一条省掉的不只是 8 套阻容——整块模拟前端的布局压力、通道一致性校准、以及由此带来的噪声耦合风险，全部消失了。板上留给 IEPE 偏置和保护的面积一下子宽裕起来。

**可诊断**：每通道数据自带 8 bit 状态头，包含通道号、饱和标志、错误标志。软件拿到的不是一个裸样本，而是“样本 + 它当时的状态”。传感器断了、通道接错了、信号顶到满量程了，固件立刻知道，不用等用户发现波形不对。

还有一个当时没意识到、后来救了整个项目的红利：

AD7768 的数据口可以直接接 STM32H753 的 **SAI** 外设做从机 DMA 接收。两条 DOUT 线（每线 4 个通道时隙）就能把 8 通道数据搬完，CPU 全程不参与。等到后面攻 256 kSPS 吞吐时，这条硬件通路是唯一没有成为瓶颈的环节。

## 五、顺带砍掉的两颗芯片

同一个逻辑还砍掉了两个原有设计：

- **AT24C128C（EEPROM）**：参数存储只有几 KB，MCU 内部 FLASH 的双 bank 完全够用，还能省掉 I2C 走线和一颗器件；
- **W25Q128（NOR Flash）**：原计划用来存日志和配置备份，但板载 SD NAND 已经把文件系统包了，再加一颗纯属重复投资。

选型不是“往上加”，很多时候是“敢删”。每删一颗器件，就少一条失效路径、少一份 BOM 成本、少一个现场排查时要想的变量。

## 六、复盘：三条能带走的选型原则

1. **先写清楚“核心指标是哪一句话”，再去看规格书。** 指标没冻结时，任何参数都能找到支持它的器件；一旦写成一句话，不合适的会自己出局。
2. **把“外部配合成本”算进选型。** SAR 便宜，但它要求 8 套模拟前端、8 套滤波器、额外的状态监测电路——这些都要面积、要调试、要一致性校准。单看芯片价格会得出完全相反的结论。
3. **优先选“把问题在芯片内解决”的方案。** 内置抗混叠、内置状态头，本质是把系统级难题收敛到一颗器件里。对中小团队，这比省几块钱重要得多。

*未完，见下篇。*

</div>
