---
title: "Every Init Returned OK, Yet the USB Device Never Appeared"
title_zh: "所有初始化都返回 OK，USB 设备却永远不出现"
excerpt: "Ten rounds of USB debugging: a missing PLL bit, a wrong endpoint direction, a cold-plug power sequence and a leaking BASEPRI."
excerpt_zh: "初始化全返回 OK，电脑上却什么都没有。十轮排查，踩遍 USB 的经典陷阱，含三个真凶。"
date: 2026-10-17 20:45:00 +0800
categories: [octet, firmware]
tags: [usb, cdc, debugging, stm32h7]
permalink: /posts/octet-03-usb-enumeration/
series: "OCTET DAQ001 八通道 IEPE 采集器"
series_no: 3
series_total: 7
---

<span data-zh-title="所有初始化都返回 OK，USB 设备却永远不出现" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 · 8-Channel IEPE Acquisition Unit</p>
  <p class="bi-series-nav">Design &amp; Debugging Notes · Part 3 of 7 · <a href="/octet-series/">Series index</a> · <a href="/posts/octet-02-architecture/">← Prev</a> · <a href="/posts/octet-04-debugging-adc-sd/">Next →</a> · <a href="https://github.com/bi4wmslabs/octet">Source code</a></p>
</div>


These were the two most absurd days of the whole project: `HAL_PCD_Init()` returned HAL_OK, the clock configuration returned HAL_OK, interrupt enable returned HAL_OK, and the UART log printed line after line—"initialization successful" seven or eight times over. Then we plugged it into a PC and Device Manager showed nothing. Not "unrecognized device"—**nothing at all**, as if the cable weren't plugged in.

## 1. The symptom: all green in the log, all dark on the host

The first pass followed the manual to the letter:

- Clock tree checked item by item; the 48 MHz USB clock was there;
- GPIO alternate functions and AF numbers verified digit by digit against the datasheet;
- Interrupt priorities and NVIC enable bits;
- Descriptor lengths and string indices.

Everything checked out. Every line in the log said success.

The tempting move at this point is to **keep reading the code**—for the tenth time. But the code had no new information left. The problem was that we couldn't see how far the device had actually gotten inside. What the UART can print is only "the progress I think I've made," not "the progress I actually made."

## 2. First step: don't hunt the bug—build a pair of eyes

So we stopped hunting the bug and did two things instead:

**Give the device an "LED EKG."** We inserted an LED on/off after each key point in initialization, with different blink rhythms standing for different stages. Wherever the program reached, the LED pattern stayed; if it ran off the rails, the pattern froze. That turned an "invisible black box" into a progress bar you could read.

**Go bisection.** Load one module at a time: clocks alone first, then PCD initialization, then interrupts, then the class driver. Whatever step makes the device disappear when you add it is where the problem lives—no more guessing.

With those two tools in hand, the remaining problems started showing themselves one by one.

## 3. First real bug: the direction bit in the endpoint address

EP0's configuration looked perfectly normal in the log, but reading the registers back with the debugger showed the endpoint's direction bit was wrong.

A USB endpoint address is 8 bits: the low four are the endpoint number, the top bit is direction (IN/OUT). We'd written the port number out of habit, so the direction bit landed in the wrong place—EP0 ended up configured for a direction that doesn't exist. The host sent a SETUP packet, the device had no usable receive endpoint, and **enumeration never even got to its first step**.

The initialization functions returned OK all the way through because they only checked "did the write go in," not "was the write correct." It's a classic embedded trap: **success returned by a peripheral driver means the register write succeeded, not that the feature works.**

## 4. Second bug: two USB cores, paired the wrong way

The STM32H7 has two USB controllers: OTG_FS (full-speed) and OTG_HS (high-speed). The board uses a full-speed PHY, but the code carried initialization paths for both cores.

The catch: if the clock and PHY configuration went to HS while interrupts and endpoint initialization went to FS (or the other way around), both sides "succeed" but the data path is never actually connected. Nothing in the log reveals this kind of error—both functions return OK.

The test is crude but effective: **keep one core and comment out the other's code completely**, then run again. If the device shows up, the two code paths had been stepping on each other.

## 5. Third bug: a power issue that only shows up on cold plug

With the first two fixed, hot plug—power on first, then connect the cable—enumerated fine. But connect the cable with the power off and then power up, and the device vanished again.

What's different? On a hot plug the host is already ready and the device's PHY is settled. On a cold plug the device powers up before it's connected to the host, so the PHY's supply and reset timing don't line up with the host's detection sequence—the host gives up detecting before the device is ready.

The fix was to reorder the PHY's power-up and reset sequence to the host's timing, making sure reset release happens after VBUS detection. No lab hot-plug test would ever catch this—**only the field habit of connecting the cable before powering on exposes it**.

## 6. Tail end: two "small" bugs, half a day each

**EP0 skipped.** An early return in a class-driver callback left SETUP packets unhandled in some cases. The symptom: the host recognized the device but couldn't fetch its configuration and sat at "Installing device" indefinitely.

**BASEPRI leak.** This was the nastiest one: a critical section raised BASEPRI and failed to restore it on exit. Every interrupt below that priority was then masked permanently—USB included. The device worked for a few seconds and then disappeared, as regularly as thermal shutdown. Reading code would almost never surface this; we finally caught it by watching the BASEPRI register in the debugger and seeing when it went nonzero.

## 7. Takeaways: five hard-won USB debugging lessons

1. **A driver returning OK doesn't mean the feature works.** Read back the actual register values for key peripherals; don't trust the write function's return value.
2. **When you can't see, build eyes first.** An LED heartbeat plus stage indicators costs ten minutes and turns guessing into seeing.
3. **Bisection is the most reliable way to localize a fault.** Add one module at a time and the boundary of the problem shrinks on its own. It's an order of magnitude more efficient than reading through all the code.
4. **If hot plug passes, you still have to test cold plug.** Power habits in the field differ from the lab; connecting the cable before powering on is the most common sequence.
5. **Watch for leftover interrupt-mask bits.** Critical sections must be entered and exited in pairs, and every early return needs a check that restoration wasn't skipped—bugs like this look almost exactly like hardware failures.

*To be continued in the next part.*

</div>
<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 八通道 IEPE 采集器</p>
  <p class="bi-series-nav">设计与调试实录 · 第 3 篇 / 共 7 篇 · <a href="/octet-series/">系列目录</a> · <a href="/posts/octet-02-architecture/">← 上一篇</a> · <a href="/posts/octet-04-debugging-adc-sd/">下一篇 →</a> · <a href="https://github.com/bi4wmslabs/octet">源码仓库</a></p>
</div>

这是整个项目里最荒谬的两天：`HAL_PCD_Init()` 返回 HAL_OK，时钟配置返回 HAL_OK，中断使能也返回 HAL_OK，串口日志一行行打出来，“初始化成功”打了七八遍。然后插上电脑，设备管理器里什么都没有。不是“无法识别”，是**什么都没有**——像这根线根本没插。

## 一、现象：日志全绿，主机全黑

第一轮排查完全是按手册走的：

- 时钟树逐项对，48 MHz USB 时钟存在；
- GPIO 复用、AF 编号，对着数据手册逐个数字核对；
- 中断优先级、NVIC 使能位；
- 描述符的长度、字符串索引。

全部正确。日志里的每一句都写着成功。

这时候最容易做的一件事是**继续读代码**，读第十遍。但代码已经读不出新信息了——问题在于我们看不到设备内部到底执行到哪一步。串口能打印的只是“我以为的进度”，不是“真实的进度”。

## 二、第一步不是找 bug，是造一双眼睛

于是先停下找 bug，做了两件事：

**给设备装“LED 心电图”。** 在初始化的每个关键节点后插一句点灯/灭灯，用不同的闪烁节奏代表不同的阶段。程序跑到哪个阶段灯就停在哪，跑飞了灯就卡住。这一招把一个“看不见的黑盒”变成了能读的进度条。

**上二分法。** 每次只加载一个模块：先只跑时钟，再只跑 PCD 初始化，再加中断，再加类驱动。哪一步加上去之后设备消失了，问题就在那一步里——不再靠猜。

有了这两件工具，后面的问题才逐个现形。

## 三、第一个真 bug：端点号的方向位

日志里 EP0 的配置看起来完全正常，但用调试器读回寄存器实际值，发现端点的方向位是错的。

USB 的端点地址是 8 位：低 4 位是端点号，最高位是方向（IN/OUT）。我们按习惯写了端口号，方向位落在了错误的位置——结果 EP0 被配置成了一个不存在的方向。主机发 SETUP 包过来，设备侧没有可用的接收端点，**连枚举的第一步都没能开始**。

初始化函数一路返回 OK，因为它只检查了“写进去了没有”，没有人检查“写对没写对”。这是嵌入式里非常典型的坑：**外设驱动返回的成功，只代表寄存器写成功，不代表功能正确。**

## 四、第二个：两个 USB 核，选错了方向

STM32H7 有两个 USB 控制器：OTG_FS（全速）和 OTG_HS（高速）。板上用的是全速 PHY，但代码里同时包含了两个核的初始化路径。

问题在于：如果时钟和 PHY 配置给了 HS，而中断和端点初始化给了 FS（或者反过来），两边都能“成功”，但数据通路根本没接上。这类错误在日志里完全看不出来——两个函数都返回 OK。

判断方法很土但有效：**只保留一个核，把另一个的代码彻底注释掉**，再跑一次。如果设备出现了，就说明之前是两套代码在互相干扰。

## 五、第三个：冷插拔时才暴露的供电问题

前两个修完，热插拔（先上电，后插线）能枚举了。但断电后插上线再上电——设备又不见了。

区别在哪？热插拔时主机已经就绪，设备的 PHY 也已经稳定；冷插拔时设备先上电、后接主机，PHY 的供电和复位时序跟主机检测信号的时序对不上，主机在设备就绪前就已经放弃了检测。

修正办法是把 PHY 的上电与复位顺序按主机侧时序重排，确保复位释放发生在 VBUS 检测之后。这个问题在实验室的热插拔测试里永远测不出来，**只有现场那种“先接线再上电”的习惯才会踩到**。

## 六、尾声：两个“小”bug，各花了半天

**EP0 被跳过。** 类驱动的回调里有一处提前返回，导致 SETUP 包在某些情况下没有被处理。表现是主机能识别设备，但拿不到配置，一直停在“正在安装设备”。

**BASEPRI 泄漏。** 这是最阴的一个：某段临界区把 BASEPRI 抬高了，退出时没有恢复。此后所有低于该优先级的中断被永久屏蔽——包括 USB 中断。表现是设备工作几秒后突然消失，像“过热保护”一样规律。这种问题靠读代码几乎不可能发现，最后是在调试器里盯着 BASEPRI 寄存器值，看它什么时候变成非零才抓到。

## 七、复盘：五条 USB 调试的硬经验

1. **驱动返回 OK 不代表功能正常。** 关键外设要回读寄存器实际值，而不是信任写入函数的返回值。
2. **看不见的时候先造眼睛。** LED 心跳 + 阶段指示的成本是十分钟，价值是把“猜”变成“看”。
3. **二分法是最可靠的定位手段。** 每次只加一个模块，问题边界会自己收缩。比起通读代码，这是效率高一个数量级的办法。
4. **热插拔能过，必须测冷插拔。** 现场的用电习惯和实验室不一样，先接线后上电是最常见的操作。
5. **注意中断屏蔽位的残留。** 临界区进出必须成对，任何提前 return 都要检查是否漏了恢复——这类 bug 的表现和硬件故障极其相似。

*未完，见下篇。*

</div>
