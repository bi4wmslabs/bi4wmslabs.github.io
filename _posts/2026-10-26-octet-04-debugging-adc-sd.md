---
title: "Channel Chaos and a Stuck LSB: Three AD7768 Off-Frame Traps"
title_zh: "数据全乱、最低位恒为 0：AD7768 离帧 SPI 踩过的三个坑"
excerpt: "Scrambled channels, a lowest bit that never toggled, and a random crash — all three were boundary errors."
excerpt_zh: "通道错位、最低位恒为 0、随机死机——三次故障背后是同一个问题：边界没对齐。"
date: 2026-10-26 23:05:00 +0800
categories: [octet, firmware]
tags: [spi, sdmmc, dma, debugging, ad7768]
permalink: /posts/octet-04-debugging-adc-sd/
series: "OCTET DAQ001 八通道 IEPE 采集器"
series_no: 4
series_total: 7
---

<span data-zh-title="数据全乱、最低位恒为 0：AD7768 离帧 SPI 踩过的三个坑" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 · 8-Channel IEPE Acquisition Unit</p>
  <p class="bi-series-nav">Design &amp; Debugging Notes · Part 4 of 7 · <a href="/octet-series/">Series index</a> · <a href="/posts/octet-03-usb-enumeration/">← Prev</a> · <a href="/posts/octet-05-protocol-and-product/">Next →</a> · <a href="https://github.com/bi4wmslabs/octet">Source code</a></p>
</div>


The AD7768's output isn't just a standard SPI register read. Each frame is 32 bits wide: the first 8 are a status header and only the last 24 are data—that leading header is what "out-of-frame" refers to. We got burned by this three times in a row, and each time the symptom was completely different, but the root cause was the same: **we never treated the frame as a single, integral thing.**

## 1. Symptom one: eight channels of shuffled data

The first time we got SAI reception working and printed out the eight channels, the data looked like a shuffled deck: CH1's samples showed up in CH5's slot, CH3 and CH7 had swapped, and some channels were simply all zeros.

Our first guess was a bad DMA configuration. We checked the buffer length, the peripheral data width, and the memory increment mode—all correct. Then we suspected the channel mapping table and went through it entry by entry—also correct.

The real problem was in the **frame structure**. The AD7768 has two DOUT lines, each rotating through four channels in time slots, and every slot is 32 bits: an 8-bit status header plus 24 bits of data. If the SAI is set to a 24-bit word width, it swallows part of the status header as data and the whole stream's "word boundary" shifts—**every byte of drift slides all subsequent channels over**, which looks exactly like a shuffled deck.

Switching to a 32-bit word width and then splitting each 32-bit word in software into `status header (8) + data (24)` put every channel back in its place immediately.

A bonus: the channel-number field in the status header gives us a way to **verify** the mapping. If the extracted channel number doesn't match what we expect, the timing has drifted again—something we catch far earlier than staring at a waveform afterward and noticing that "something looks off."

## 2. Symptom two: 570,000 samples, and the LSB is always zero

With the channel mapping fixed, the data looked normal. But dragging a recorded file into the analysis tool turned up something that made no sense:

**Across 570,000 samples, the least significant bit was zero every single time.**

With a healthy 24-bit ADC, the noise floor makes the bottom few bits jitter randomly. An LSB stuck at zero means one of two things: either the signal is being truncated, or we're **not actually capturing the real LSB at all**.

Following that lead into the bit alignment made the problem clear: the SAI was sampling **one DCLK later** than the AD7768's output. The data actually sat in `W[24:1]` of the 32-bit word, but we were reading `W[23:0]`.

The consequences were twofold:

- Every value came out at **2×** the true value (shifted left by one bit);
- The real LSB was discarded, so the bottom bit stayed at zero forever.

This bug is worth calling out because it's almost invisible in the time-domain waveform—the shape is perfectly normal, only the amplitude is doubled. **Without spectrum and noise analysis we'd never have found it.** And if we'd calibrated with it, every sensitivity coefficient would have been off by a factor of two.

The fix was to move the sample edge one DCLK earlier and realign the frame boundary. Verification was straightforward: check that the LSB starts jittering randomly and that a full-scale input reads back at its nominal value.

## 3. Symptom three: a crash after a few minutes, caused by an 8 KB stack

With the first two fixed, the system could finally stream data continuously. But after a few minutes of acquisition it would suddenly reset or lock up, at random points with no discernible pattern.

We chased it for a long time, and eventually put canary values at the edges of each task's stack and checked them after a run—only to find that one task's stack had been blown through long before.

The cause was mundane: **an 8 KB buffer had been declared on a task's stack.**

In FreeRTOS, a task stack is statically allocated, fixed-size memory. Putting a large buffer on it is like building a house at the edge of a cliff: fine most of the time, but as local variables pile up and interrupts nest deeper, the stack pointer runs past the boundary and scribbles over adjacent memory—possibly another task's stack, possibly the heap. That shows up as a "random crash," and the symptoms change when you change the compiler optimization level.

We switched to static allocation (into `.bss` or a designated RAM section) and wrote "no large buffers on task stacks" into the coding standard. That rule was broken once more later, at the cost of another half day of debugging.

## 4. Root cause: all three failures were boundary bugs

In hindsight, the three bugs were three faces of the same problem:

| Bug | Surface symptom | Real cause |
|---|---|---|
| 1 | Channel data out of order | Word width didn't match the frame structure; boundary shifted |
| 2 | LSB stuck at zero | Sample edge off by one DCLK; bit boundary shifted |
| 3 | Random crashes | Buffer overran the stack boundary |

None of them was a case of "the feature wasn't implemented"—all of them were cases of "the boundaries weren't aligned."

## 5. Takeaways: three concrete ways to avoid these traps

1. **Draw the frame structure before writing code.** Sketch out who owns each of the 32 bits on paper—mark the status header, the data, and any padding—then make the code unpack the word strictly according to that drawing. What you save isn't coding time; it's the time spent hunting down a boundary shift.
2. **Use verifiable signature bits for self-checks.** The status header carries a channel number, the LSB should jitter, and a full-scale reading should match the nominal value—these are cheap assertions to run at startup, far earlier than waiting for a user to notice a bad waveform.
3. **Never put large buffers on the stack.** Allocate them statically and place canaries at stack boundaries for periodic checks. The worst thing about a stack overflow is that it doesn't report an error—it just lets the system fail at some random moment in some random way.

*To be continued in the next part.*

</div>
<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 八通道 IEPE 采集器</p>
  <p class="bi-series-nav">设计与调试实录 · 第 4 篇 / 共 7 篇 · <a href="/octet-series/">系列目录</a> · <a href="/posts/octet-03-usb-enumeration/">← 上一篇</a> · <a href="/posts/octet-05-protocol-and-product/">下一篇 →</a> · <a href="https://github.com/bi4wmslabs/octet">源码仓库</a></p>
</div>

AD7768 的输出不是“标准 SPI 读一个寄存器”那么简单。它每帧 32 位，前 8 位是状态头，后 24 位才是数据——这叫“离帧”。我们在这上面连栽三次，每一次的现象都完全不同，但根子都在同一个地方：**没有把“帧”当成一个整体去理解。**

## 一、现象一：8 个通道的数据像洗过牌

第一次跑通 SAI 接收，把 8 通道数据打出来一看：CH1 的数据出现在 CH5 的位置，CH3 和 CH7 互换，还有些通道干脆全零。

第一反应是 DMA 配置错了。查了缓冲区长度、外设数据宽度、内存增量模式，都对。又怀疑是通道映射表写错，把映射表逐项核对，也对。

真正的原因在**帧结构**上。AD7768 的两条 DOUT 线，每条按时隙轮转 4 个通道，每个时隙是 32 位：8 位状态头 + 24 位数据。而 SAI 如果按 24 位字宽去接收，就会把状态头当成数据的一部分吞掉，导致整条流的“字边界”错位——**每错一个字节，所有后续通道全部平移**，看起来就像洗过牌。

改成 32 位字宽接收，再在软件里把每个 32 位字拆成 `状态头(8) + 数据(24)`，通道立刻各归各位。

顺带一个红利：状态头里的通道号字段可以用来**校验**映射对不对。如果拆出来的通道号和预期不符，说明时序又歪了——这比事后看波形发现“数据好像不对”要早得多。

## 二、现象二：57 万个样本，最低位恒为 0

通道映射修好之后，数据看起来正常了。但把一段录制文件拖进分析工具，发现一个说不通的现象：

**57 万个样本，最低位全部是 0。**

一个正常的 24 bit ADC，噪声底会让最低几位随机跳动。最低位恒为 0 只有两种可能：要么信号被截断，要么……**根本没能采到真正的最低位**。

沿着这个线索去看位对齐，问题清楚了：SAI 采样比 AD7768 的输出**晚了 1 个 DCLK**。数据在 32 位字里的实际位置是 `W[24:1]`，而我们按 `W[23:0]` 去取。

后果是双重的：

- 数值整体变成真实值的 **2 倍**（左移了一位）；
- 真正的 LSB 被丢掉了，所以最低位永远是 0。

这个 bug 特别值得说，因为它在时域波形上几乎看不出来——波形形状完全正常，只是幅度大了一倍。**如果不是去做频谱和噪声分析，根本发现不了。** 而一旦用它做标定，所有灵敏度系数都会错一倍。

修复方式是把采样沿往前挪一个 DCLK，重新对齐帧边界。验证方法也很直接：看最低位是否开始随机跳动，以及满量程输入的读数是否回到标称值。

## 三、现象三：跑几分钟就死机，死因是 8 KB 栈

前两个修完，系统能连续出数了。但连续采集几分钟后，系统会突然复位或者卡死，位置随机，看不出规律。

抓了很久，最后是在任务栈的边界上放了哨兵值（canary），跑一段时间后检查哨兵是否被改写——结果发现某个任务的栈早被写穿了。

原因很朴素：**一个 8 KB 的缓冲被定义在了任务栈上。**

在 FreeRTOS 里，任务栈是静态分配的固定大小内存。往栈上放一个大缓冲，等于在悬崖边上盖房子：平时没事，一旦局部变量叠加、中断嵌套加深，栈指针就越界了，踩到相邻内存——可能踩到别的任务的栈，也可能踩到堆。表现就是“随机死机”，而且换个编译优化等级，现象就变。

改成静态分配（放到 `.bss` 或指定的 RAM 段），并且把“禁止在任务栈上分配大缓冲”写进编码规范。这条规范后来又被违反过一次，代价是又排查了半天。

## 四、根因：三次都栽在“边界”上

回头看，三个 bug 是同一个问题的三种表现：

| 坑 | 表面现象 | 真实原因 |
|---|---|---|
| 一 | 通道数据错位 | 字宽与帧结构不匹配，边界错位 |
| 二 | 最低位恒为 0 | 采样沿偏 1 个 DCLK，位边界错位 |
| 三 | 随机死机 | 缓冲越过栈边界 |

都不是“功能没实现”，而是“边界没对齐”。

## 五、复盘：三条防坑的具体做法

1. **先画出帧结构，再写代码。** 把 32 位里每一位属于谁画在纸上，标注状态头、数据、填充，然后让代码严格按这张图去拆。省下的不是写代码的时间，是排查错位的时间。
2. **用可验证的特征位做自检。** 状态头里有通道号，最低位应该随机跳动，满量程读数应该对得上标称值——这些都是廉价的断言，启动自检时跑一遍，比等用户发现波形不对要早得多。
3. **大缓冲永远不要放栈上。** 静态分配，并在栈边界放哨兵值做定期检查。栈溢出最恶劣的地方在于它不报错，只是让系统在某个随机时刻以一个随机的方式坏掉。

*未完，见下篇。*

</div>
