---
title: "256 kSPS Kept Dropping Blocks, and the Bug Was in Buffer Depth"
title_zh: "256kSPS 一开就丢块，问题不在采样率，在缓冲深度"
excerpt: "Fault code 7 only appeared at full rate. The link was fine; a 12-millisecond number was wrong."
excerpt_zh: "256kSPS 全开就报故障码 7，降速就好。不是带宽不够，是一个 12 毫秒的数字算错了。"
date: 2026-10-08 22:10:00 +0800
categories: [octet, firmware]
tags: [freertos, lwip, architecture, stm32h7]
permalink: /posts/octet-02-architecture/
series: "OCTET DAQ001 八通道 IEPE 采集器"
series_no: 2
series_total: 7
---

<span data-zh-title="256kSPS 一开就丢块，问题不在采样率，在缓冲深度" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 · 8-Channel IEPE Acquisition Unit</p>
  <p class="bi-series-nav">Design &amp; Debugging Notes · Part 2 of 7 · <a href="/octet-series/">Series index</a> · <a href="/posts/octet-01-requirements/">← Prev</a> · <a href="/posts/octet-03-usb-enumeration/">Next →</a> · <a href="https://github.com/bi4wmslabs/octet">Source code</a></p>
</div>


The scope trace looked fine, but the host PC log kept spitting out fault code 7. It only showed up with all eight channels at 256 kSPS; drop to 128 k and everything was clean. The whole system looked like it was "short on bandwidth," but the real accounting error was in a number many people fill in without thinking.

## 1. The symptom: errors only at full speed, and intermittent at that

The reproduction conditions in the field were unambiguous:

- All eight channels on, 256 kSPS, streaming over Ethernet;
- Fault code 7 (OVERRUN) appearing intermittently, every few seconds, sometimes tens of seconds apart;
- Drop the sample rate to 128 k and the fault disappears;
- Run only four channels and 256 k is clean too.

The first guess was that Ethernet couldn't push 6.2 MB/s. But one detail didn't fit—if the link lacked bandwidth, you'd expect continuous, steady loss, not **intermittent** loss, and certainly not improvement when you cut the channel count. Bandwidth is measured in bytes, and four channels use the same mechanism.

Intermittency says the system keeps up most of the time and only occasionally something stalls—and when it does, that hiccup pushes data out of the buffer.

## 2. Investigation: putting a number on the margin

There's a ring buffer in the acquisition chain: the ADC drops data into buffer blocks over SAI DMA and the network task takes it from the other end. The block count is the "reservoir capacity" of that pipe.

Block size first. Eight channels × 4 bytes (24-bit data aligned with the status header) × 256 samples per block:

```
8 × 4 × 256 ≈ 8 KB (about 6 KB with the actual block configuration)
```

Block rate next. At 256 kSPS, every 256 samples is one block:

```
256 000 / 256 = 1000 blocks/s
```

One block per millisecond, in other words. The buffer was originally configured with **12 blocks**—sounds like plenty until you convert it to time:

```
12 blocks ÷ 1000 blocks/s = 12 ms
```

**The whole system had just 12 ms of jitter margin.**

Now look at what happens on the other side:

- lwIP sending a full packet and waiting on an ACK, with an occasional scheduling delay on the PC;
- The host application's read thread on Windows getting preempted for tens of milliseconds;
- FatFs doing an erase/write cycle on the SD NAND and occasionally blocking the write;
- The switch queuing under full load.

All of these are in the tens of milliseconds. If any one of them exceeds 12 ms, the network task can't drain the buffer in time and the DMA overwrites blocks that haven't gone out—OVERRUN.

With four channels the block rate is unchanged but the blocks are smaller, halving the absolute byte count, easing link pressure and reducing jitter naturally. At 128 k the block rate drops to 500 blocks/s, so 12 blocks equal 24 ms—barely enough. **Every symptom lined up.**

## 3. Root cause: the buffer depth was sized for the average case

The problem wasn't the sample rate or Ethernet; it was an easy mistake: **sizing the buffer from average throughput instead of worst-case scheduling latency.**

Twelve milliseconds is the "ideal-case margin." In a real system the margin has to cover the worst hiccup, not the average one.

## 4. The fix: 24 blocks + fault debounce + small-frame rate limiting

**Step one: deepen the buffer.** Twelve blocks → 24, lifting the margin from 12 ms to 24 ms. RAM_D1 usage was 403 KB out of 512 KB—still headroom, but tight enough that we didn't dare go further.

**Step two: debounce the fault.** After deepening the buffer, sporadic block loss essentially vanished, though a single lost block could still happen in extreme cases. The old logic set the fault bit on the first loss, so one transient hiccup left the code latched and the user thought the device was broken. We changed it to assert the bit only if a loss had actually occurred within the last 2 seconds, and clear it automatically when no new loss arrives in that window.

It looked like a small change but made a big difference in practice—from "scary occasional errors" to "alarms only when data is genuinely being lost continuously."

**Step three: rate-limit the digital frames.** The investigation exposed another hidden cost: DI state changes push small frames, and with a chattering signal in the field those frames can get dense, each one going through the whole network send path and competing with the audio data on the same link.

With a 10 ms minimum interval, DI changes report at most every 10 ms. That resolution is more than enough for dry-contact signals, and the pressure on the link dropped immediately.

## 5. Takeaways: three lessons about margin

1. **Size margin for the worst case, not the average.** Twelve milliseconds of average margin is zero when a 30 ms scheduling delay comes along. The engineering question is "how long can the worst stall last," not "how long does it usually take."
2. **For intermittent faults, suspect a shared resource before a capacity ceiling.** Insufficient bandwidth presents steadily and scales linearly with load; intermittent failures usually mean some stage is blocking at particular moments.
3. **Distinguish "happened" from "happening" in fault criteria.** Cumulative counts are fine for statistics, but a live status bit needs a time window, or one transient leaves the alarm hanging forever.

*To be continued in the next part.*

</div>
<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 八通道 IEPE 采集器</p>
  <p class="bi-series-nav">设计与调试实录 · 第 2 篇 / 共 7 篇 · <a href="/octet-series/">系列目录</a> · <a href="/posts/octet-01-requirements/">← 上一篇</a> · <a href="/posts/octet-03-usb-enumeration/">下一篇 →</a> · <a href="https://github.com/bi4wmslabs/octet">源码仓库</a></p>
</div>

示波器上波形是好的，上位机日志里却在刷故障码 7。只有在 8 通道 × 256 kSPS 全开时出现，降到 128 k 就干干净净。整个系统看起来“带宽不够”，但真正的账，错在一个很多人会随手填的数字上。

## 一、现象：只有满速才报错，而且是间歇的

现场复现的条件非常明确：

- 8 通道全开、256 kSPS、以太网推流；
- 故障码 7（OVERRUN）间歇出现，几秒一次，有时几十秒才一次；
- 把采样率降到 128 k，故障消失；
- 换成只开 4 个通道，256 k 也不报错。

第一反应是“以太网跑不动 6.2 MB/s”。但这里有个细节不对劲：如果是链路带宽不够，应该是持续、稳定地丢，而不是**间歇**地丢，更不会因为通道数减少就好转——带宽是按字节算的，4 通道也是同样的机制。

间歇性说明：绝大多数时候系统是跟得上的，只是偶尔有某个环节卡了一下，而那一卡，就把数据顶出去了。

## 二、分析：把“余量”算出来

采集链路上有一段环形缓冲：ADC 通过 SAI DMA 把数据丢进缓冲块，网络任务从另一头取走发出去。缓冲块数就是这段管道的“水库容量”。

先算块的大小。8 通道 × 4 字节（24 bit 数据 + 状态头对齐）本轮 256 个采样点：

```
8 × 4 × 256 ≈ 8 KB（实际按块配置约 6 KB）
```

再算块率。256 kSPS 下，每 256 个点就是一块：

```
256 000 / 256 = 1000 块/秒
```

也就是每毫秒一块。缓冲原本配了 **12 块**——听着不少，换算成时间：

```
12 块 ÷ 1000 块/秒 = 12 毫秒
```

**整个系统的抗抖动余量，只有 12 毫秒。**

现在看另一边会发生什么：

- lwIP 发一个满包、等一个 ACK，PC 端偶尔一次调度延迟；
- Windows 上上位机的读线程被系统抢占几十毫秒；
- FatFs 在 SD NAND 上做一次擦写，偶发的写阻塞；
- 交换机在满负荷下的排队。

这些事件的量级都在十几到几十毫秒。只要其中任何一个超过 12 ms，网络任务来不及取走数据，DMA 就会覆盖还没发出去的块——OVERrun。

而 4 通道时块率不变、块变小，绝对字节数减半，链路压力小了，抖动自然减少；128 k 时块率降到 500 块/秒，12 块等于 24 ms，勉强够用。**所有现象都对上了。**

## 三、根因：缓冲深度按“平均情况”配了

问题不在采样率，也不在以太网，而在于一个很容易犯的错：**按平均吞吐去配缓冲，而不是按最坏调度延迟去配。**

12 ms 对应的是“理想情况下的余量”。真实系统里，余量应该覆盖最坏的那一次卡顿，而不是平均的那一次。

## 四、解决：24 块 + 故障去抖 + 小帧限流

**第一步：加深缓冲。** 12 块 → 24 块，余量从 12 ms 提到 24 ms。RAM_D1 占用 403 KB / 512 KB，还有余量，但已经很紧——这也是后来不敢再往上加的原因。

**第二步：故障去抖。** 加深缓冲之后偶发丢块基本消失，但极端情况下仍会有单次丢块。原来的逻辑是一丢就置故障位，结果一个瞬态抖动会让故障码常驻，用户以为设备坏了。改成：只有在最近 2 秒内确实发生过丢块才置位，2 秒内没有新丢块就自动恢复。

这一条改动看着小，实际体验差别很大——从“偶尔报错吓人”变成“只有真持续丢才报警”。

**第三步：给数字量帧限流。** 排查时发现另一个隐性消耗：DI 状态变化时会推小帧，现场有抖动信号时，这些小帧的密度可以很高，每个都要走一遍网络发送流程，和音频数据抢同一条链路。

加上 10 ms 的最小间隔限制后，DI 变化最快每 10 ms 上报一次。对干接点信号来说这个分辨率完全够，链路压力立刻下降。

## 五、复盘：三条关于“余量”的经验

1. **余量要按最坏情况算，不是按平均。** 平均 12 ms 的余量，在遇到一次 30 ms 的调度延迟时等于零。工程上应该问的是“最坏会卡多久”，而不是“通常需要多久”。
2. **间歇性故障优先怀疑共享资源，而不是能力上限。** 如果是带宽不够，表现应该是稳定的、随负载线性变化的；间歇出现往往意味着某个环节在特定时刻阻塞了。
3. **故障判据要区分“发生过”和“正在发生”。** 累计计数适合做统计，实时状态位必须带时间窗口，否则一次瞬态会让告警永久挂在那里。

*未完，见下篇。*

</div>
