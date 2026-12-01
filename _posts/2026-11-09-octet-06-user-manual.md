---
title: "Twelve LEDs, Three Rewrites of the Indicator Language"
title_zh: "12 颗指示灯，灯语被推翻了三次"
excerpt: "The manual listed LEDs that did not exist, and two LEDs carried two meanings. The third definition finally stuck."
excerpt_zh: "手册写了不存在的灯，同一颗灯两种含义。12 颗灯的语义，被推翻了三次才定下来。"
date: 2026-11-09 20:30:00 +0800
categories: [octet, documentation]
tags: [manual, daq001, iepe, host-software]
permalink: /posts/octet-06-user-manual/
series: "OCTET DAQ001 八通道 IEPE 采集器"
series_no: 6
series_total: 7
---

<span data-zh-title="12 颗指示灯，灯语被推翻了三次" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 · 8-Channel IEPE Acquisition Unit</p>
  <p class="bi-series-nav">Design &amp; Debugging Notes · Part 6 of 7 · <a href="/octet-series/">Series index</a> · <a href="/posts/octet-05-protocol-and-product/">← Prev</a> · <a href="/posts/octet-07-protocol-spec/">Next →</a> · <a href="https://github.com/bi4wmslabs/octet">Source code</a></p>
</div>


When the board was laid out, we made room for 12 channel LEDs. Once software picked it up and we wrote the first indicator-language table, a field engineer stopped us with one question: "The device is recording data — which LED do I look at?" That was the moment we realized we had defined how 12 LEDs light up, but never defined **how a person uses them to judge state**.

## 1. The symptom: the LEDs light up, but nobody can say what they mean

The first version of the indicator language was pure "engineer thinking":

- Enable a channel and its LED lights up;
- On a fault, blink STATUS;
- One LED each reserved for storage and network.

In actual use, the problems came out one by one:

**First, the manual listed LEDs that do not exist.** The document listed CH1 through CH12, but CH11 and CH12 are not on the hardware at all — the PCB only has room for 10 channel LEDs. The first thing users do when they get a unit is count the LEDs, and when the count is wrong they assume they got a defective unit or the wrong firmware.

**Second, one LED carried two meanings.** CH9 and CH10 were originally designed to indicate the digital inputs DI1 and DI2, but there was nowhere else to put the storage alarm and network status, so they were pressed into double duty. The result: a user recording data sees CH9 blinking — he assumes a storage alarm, when in fact it is just DI1 getting a signal.

**Third, STATUS carried everything we had not given a home.** Power-up, ready, acquiring, fault, reboot — all squeezed onto one LED and distinguished by different blink rates. Nobody in the field is going to time a blink with a stopwatch.

The root cause in one sentence: **the indicator language was designed around "is the signal there?", not around "what does a person need to decide?"**

## 2. Investigation: an LED is product semantics, not debug output

Seeing this clearly takes a shift in perspective: an indicator LED is not there for a developer to read a register, it is there for a field engineer to make a **thirty-second judgment**.

The real needs in the field fall into only a handful of categories:

| What a person needs to judge | How it needs to be expressed |
|---|---|
| Is the device powered and alive? | Static, readable at a glance, no timing involved |
| Is the power supply healthy? | Steady on |
| Which channels are acquiring? | Steady on, one-to-one with the channels |
| Can storage still be written? | Only moves on an error, and it must be obvious at a glance that it is a *storage* problem |
| Is anyone connected on the network? | Static for "connected", blinking on an error |

That gives us three rules:

1. **One LED can have only one primary meaning.** Any reuse needs an explicit priority between a base state and an override state, and the LED must return to its base state on its own once the override clears.
2. **Normal states are static; only abnormal states move.** A glance should say "all good" — nobody should have to stare at a blink pattern to work out what is happening.
3. **The documentation must match the hardware one-to-one.** If the LEDs cannot be counted correctly, nothing else in the document can be trusted.

## 3. The fix: ten channel LEDs, three layers of meaning

The final indicator language sorts the LEDs into three layers by role:

**Layer one: two system LEDs.**

- **STATUS**: goes straight into a heartbeat on power-up (roughly 1 Hz breathing) to show the firmware is alive and the scheduler is running. This LED says nothing about business state — only "the system is not dead";
- **PWR**: power indicator, steady on.

**Layer two: eight channel LEDs.** CH1–CH8 map one-to-one to the analog channels, steady on when that channel is enabled for acquisition. There is no CH11 or CH12 — if it is not on the hardware it is not allowed in the documentation either, and both entries were deleted from the LED configuration.

**Layer three: two reused LEDs — CH9 = storage alarm, CH10 = network indicator.**

This layer was the focus of all the arguing, and the rule we settled on was "**base state + override state**":

- **Base state**: CH9 follows DI1, CH10 follows DI2. The LED lights when the digital input has a signal and goes dark when it does not — that gives two of the four DI lines an LED to watch, while the other two (DI3 and DI4) only push data and have no LED;
- **Override state**: when free space on the SD NAND drops below 10 MB, CH9 blinks fast at 5 Hz, **taking priority over** the DI1 follow display; when the host is connected CH10 stays steady on, and on link loss it blinks fast at 5 Hz, **taking priority over** DI2;
- **Recovery**: once the alarm clears or the network comes back, the override flag is cleared and both LEDs automatically return to their DI-following base state.

The recovery clause is the critical one. Override without recovery leaves the LED stuck in the alarm state until the user reboots — which is worse than having no alarm at all.

## 4. The result: from "counting LEDs" to "reading LEDs"

After the change, a field judgment became a matter of seconds:

- All dark → no power; check the supply;
- Only the STATUS heartbeat → powered up, but not acquiring;
- STATUS heartbeat plus some channel LEDs on → acquiring exactly those channels;
- CH9 blinking fast → storage space is low; go clear some files;
- CH10 blinking fast → the network is down; check the cable;
- CH9/CH10 steadily following their inputs → everything normal, the LEDs light when a signal is present.

We also rewrote the LED table in the manual, matching every LED to the physical unit and deleting everything that did not exist. This correction looks trivial, but it is where "documentation credibility" starts — once a user finds the document disagrees with the hardware, he discounts every technical explanation that follows.

## 5. Takeaways: three lessons about product details

1. **Features are for machines; semantics are for people.** How an LED lights is an electrical problem; how a person judges it is a design problem. The first gets implemented; the second often has nobody owning it.
2. **Reuse needs a priority and a recovery path.** Two meanings on one LED are not the scary part — what is scary is no explicit rule for switching between them, and no way back once you have switched.
3. **One-to-one documentation of the hardware is the basis of trust.** The cost of writing CH11 and CH12 that do not exist is not "fixing a line of text" — it is that the user starts distrusting the whole document.

*To be continued in the next part.*

</div>
<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OCTET DAQ001 八通道 IEPE 采集器</p>
  <p class="bi-series-nav">设计与调试实录 · 第 6 篇 / 共 7 篇 · <a href="/octet-series/">系列目录</a> · <a href="/posts/octet-05-protocol-and-product/">← 上一篇</a> · <a href="/posts/octet-07-protocol-spec/">下一篇 →</a> · <a href="https://github.com/bi4wmslabs/octet">源码仓库</a></p>
</div>

硬件画板的时候留了 12 颗通道灯的位置。等软件接手，第一版灯语表写完，被现场工程师一句话问住：“设备在录数据，我看哪颗灯？”——那一刻才发现，我们定义了 12 颗灯怎么亮，却没定义**人怎么用它判断状态**。

## 一、现象：灯会亮，但说不清在说什么

第一版灯语很“工程师思维”：

- 通道使能就点亮对应通道灯；
- 有故障就闪 STATUS 灯；
- 存储和网络各留一颗灯。

问题在实际使用时一个个冒出来：

**第一，手册写了不存在的灯。** 文档里列了 CH1 到 CH12，但硬件上 CH11、CH12 根本没有——PCB 只做到 10 颗通道灯的位置。用户拿到设备第一件事就是数灯，数不对就怀疑买到了次品或固件刷错了。

**第二，同一颗灯两种含义。** CH9、CH10 原本设计是接数字输入（DI1、DI2）的状态指示，但存储报警和网络状态又没地方放，于是被临时借去复用。结果是：用户在录数据时，CH9 在闪——他以为是存储报警，其实只是 DI1 有信号。

**第三，STATUS 承担了所有没说清的事。** 上电、就绪、采集中、故障、重启，全压在一颗灯上，用不同的闪烁频率区分。现场没人会拿秒表数频率。

一句话总结病根：**灯语是按“信号有没有”设计的，不是按“人要判断什么”设计的。**

## 二、分析：指示灯是产品语义，不是调试输出

把这个问题想透，需要一个视角转换：指示灯不是给开发者看寄存器的，是给现场工程师做**三十秒判断**的。

现场的真实需求只有几类：

| 人要判断的事 | 需要的表达 |
|---|---|
| 设备通电了吗、活着吗 | 静态可判，不需要计时 |
| 电源正常吗 | 静态常亮 |
| 哪几个通道在采 | 静态常亮，与通道一一对应 |
| 存储还写得进去吗 | 异常时才动，且必须一眼看出是“存储”出的问题 |
| 网络上有人连着吗 | 静态表示“已连接”，异常时闪烁 |

由此推出三条规则：

1. **一颗灯只能有一个主语义。** 复用必须有“基础态”和“覆盖态”的明确优先级，且覆盖解除后要能自己回到基础态。
2. **正常状态用静态表达，异常状态才用动态表达。** 让人扫一眼就知道“没事”，而不是盯着看闪烁节奏。
3. **文档必须和硬件一一对应。** 数不对灯，其他一切解释都不可信。

## 三、解决：10 颗通道灯，三层语义

最终定稿的灯语，按“角色”分三层：

**第一层，系统层两颗。**

- **STATUS**：上电即进心跳（约 1 Hz 呼吸），表示固件活着、调度在跑。这一颗不表达业务状态，只表达“系统没死”；
- **PWR**：电源指示，常亮。

**第二层，通道层八颗。** CH1–CH8 与模拟通道一一对应，该通道使能采集就常亮。没有 CH11、CH12——硬件不存在的东西，文档里也不许出现，LED 配置里直接删掉这两项。

**第三层，复用层两颗：CH9 = 存储报警，CH10 = 网络指示。**

这一层是全部争议的焦点，最后定的规则是“**基础态 + 覆盖态**”：

- **基础态**：CH9 跟随 DI1，CH10 跟随 DI2。数字输入有信号就亮，没有就灭——这样 4 路 DI 里有 2 路有灯可看，另 2 路（DI3、DI4）只推流不点灯；
- **覆盖态**：当 SD NAND 剩余空间不足 10 MB 时，CH9 以 5 Hz 快闪，**优先于** DI1 的跟随显示；当上位机连接时 CH10 常亮、断网则 5 Hz 快闪，**优先于** DI2；
- **恢复**：报警解除或网络恢复后，清除覆盖标志，两颗灯自动回到跟随 DI 的基础态。

关键在于“恢复”这一条。如果只做覆盖不做恢复，灯会卡在报警状态，用户重启才能消——这比不报警更糟。

## 四、结果：从“数灯”到“看灯”

改完之后，现场判断变成了几秒钟的事：

- 全灭 → 没上电，查电源；
- 只有 STATUS 心跳 → 上电了，但没在采集；
- STATUS 心跳 + 若干通道灯亮 → 正在采这几个通道；
- CH9 快闪 → 存储空间不足，去清文件；
- CH10 快闪 → 网络断了，查网线；
- CH9/CH10 稳定跟随 → 一切正常，有信号就在亮。

同时把手册里的指示灯表重写了一遍，逐颗对应实物，删掉了所有不存在的东西。这一处修正看着琐碎，却是“文档可信度”的起点——用户一旦发现文档和实物对不上，后面所有技术说明他都会打折听。

## 五、复盘：三条关于产品细节的经验

1. **功能是给机器的，语义是给人的。** 灯怎么亮是电气问题，人怎么判断是设计问题。前者实现了，后者常常没人负责。
2. **复用必须带优先级和恢复路径。** 一盏灯两种含义不可怕，可怕的是含义之间没有明确的切换规则，以及切过去回不来。
3. **文档与硬件的一一对应，是信任的基础。** 写不存在的 CH11、CH12，代价不是“改一行字”，而是让用户开始怀疑整份文档。

*未完，见下篇。*

</div>
