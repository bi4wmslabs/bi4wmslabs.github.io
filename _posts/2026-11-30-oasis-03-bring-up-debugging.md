---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Part 3: Bring-up and Debugging"
title_zh: "OASIS-ERIS 八通道 IEPE 采集器 · 03 调试过程"
excerpt: "From unboxing to a silent serial console: flashing works, but the host cannot connect. The cause turns out to be an exFAT check whose error message never reaches the host."
excerpt_zh: "从开箱到串口静默：烧录成功，上位机却连不上。根因是 exFAT 检查——而报错根本没走到主机。"
date: 2026-11-30 20:00:00 +0800
categories: [oasis, debugging]
tags: [iepe, oasis, exfat, esp-idf]
permalink: /posts/oasis-03-bring-up-debugging/
series: "OASIS-8通道IEPE采集器复刻与改进"
series_no: 3
series_total: 6
---

<span data-zh-title="OASIS-ERIS 八通道 IEPE 采集器 · 03 调试过程" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ · Replication &amp; Improvement</p>
  <p class="bi-series-nav">Part 3 of 4 · <a href="/posts/oasis-02-revb-preparation/">← Previous</a> · <a href="/oasis-series/">Series index</a> · <a href="/projects/oasis-daq/">Project page</a> · <a href="/posts/oasis-04-connection-verification/">Next →</a></p>
</div>

> This is part 3 of the series. The second article ended with the boards shipped out and waiting for bring-up; this one covers the whole process after I got my hands on the board — from unboxing to power-on, from successful flashing to the host software refusing to connect, and finally all the way down into the firmware source code. The article follows a chronological reconstruction, and the photos are all on-site shots taken at the time. **The record ends at "TF card formatted as exFAT"; verification results have not yet been filled in, and troubleshooting is still ongoing.**
This is a complete debugging record, from unboxing to power-on and from flashing to fault localization. The board is a release sample of the OASIS ERIS eight-channel IEPE acquisition board, and the symptom was: the official firmware flashed successfully, but the host software simply could not connect. What follows reconstructs the troubleshooting process in chronological order and preserves every on-site photo. The record ends at "TF card formatted as exFAT"; **verification results have not yet been filled in, and troubleshooting is still ongoing**.

## 1. Unboxing and Hardware Inspection

I finally got the board, in premium blue packaging.

![Blue outer packaging, the board in hand](/assets/images/oasis/03-box-blue.png)

The board inside was packaged very carefully.

![Inner cushioning packaging, the board well protected](/assets/images/oasis/03-box-inner.png)

The actual board: buttons, ADC, WS2812, sync BNC connector — the buzzer wasn't populated. When confirming by email, I asked them to handle the buzzer manually, but they didn't, and didn't ship it along either. That deserves a complaint.

![The board itself: buttons, ADC footprint, WS2812, sync BNC connector](/assets/images/oasis/03-board-overview.png)

## 2. Power-On and Flashing Chain Verification

I powered it on and checked all the supply rails — the voltages were normal. I soldered on the boot and reset buttons, ready to flash firmware.

![Measuring the supply voltages after power-on, soldering the boot and reset buttons](/assets/images/oasis/03-power-check.png)

The usual approach: test with WLED first, to see whether firmware could be flashed and booted normally.

![Verifying the flashing chain with the WLED Web Installer](/assets/images/oasis/03-wled-install.png)

Flashing completed, it booted normally, and WLED-AP showed up over wireless.

![WLED flashing complete, WLED-AP appears in the Wi-Fi list](/assets/images/oasis/03-wled-ap.png)

This round showed the hardware foundation was sound: the USB download chain, Flash writes, and Wi-Fi RF all worked normally. The problem lay in the official firmware layer.

## 3. Flashing the Official Firmware — the Failure Appears

I tried flashing the official firmware.

![OASIS Factory Flasher selecting OASIS_ERIS_Firmware_v4.3.2.zip](/assets/images/oasis/03-flasher-select.png)

It reported a successful flash.

![Factory Flasher reports "Flash complete", 638652 bytes written](/assets/images/oasis/03-flash-complete.png)

I connected the host software to the board.

![Opening the OASIS acquisition console and attempting to connect](/assets/images/oasis/03-gui-connect.png)

No response for a long time, and eventually it reported that the connection had not been established properly.

![Host software error: could not open port COM15, PermissionError(13, access denied)](/assets/images/oasis/03-com15-error.png)

I checked the output with a serial tool — abnormal; it looked like it hadn't booted properly.

![Tera Term serial output stalls at sleep_gpio: Enable automatic switching of GPIO sleep configuration](/assets/images/oasis/03-term-stall.png)

Key point: the log stops at ESP-IDF system initialization, and no application banner starting with `[OASIS]` appears. The image had loaded successfully, so flashing itself was most likely fine; the stall was in the application initialization phase.

## 4. First Round of Troubleshooting: Suspecting the ADC

First I suspected that ADC initialization was failing and causing the fault, so I soldered on the AD7606C-18. ADI's sample packaging was very proper — anti-static bag, desiccant, humidity indicator card, everything was there.

![ADI AD7606C-18 sample packaging and the soldered ADC](/assets/images/oasis/03-adi-sample-solder.png)

After soldering the ADC, the problem remained — no progress.

After inserting the TF card, the problem was still there.

## 5. Source-Level Localization: The exFAT Requirement and the "Vanishing Error Message"

### 5.1 First Question: Was There a Problem with the Flashing Procedure?

Original question:

> After flashing OASIS_ERIS_Firmware_v4.3.2.zip with the official oasis-factory-flasher tool, I can't connect the host software, and usbcdc only shows this output: e18e41a62c8566b499d2e72818a1c8a0.png. Please check against the official documentation whether the flashing steps are wrong, and then help locate where the problem might be by comparing against the firmware source code. All official materials are in this folder: D:\bi4wms\projects\amateur\oasis\官方源文件。

![Boot stall localization diagram: the screenshot shows the stages and the internal application initialization order](/assets/images/oasis/03-boot-flow.png)

Conclusion: the most likely cause was a missing SD card / one that was not exFAT. Official v4 lists the SD card as a requirement for normal operation, not something needed only during acquisition.

### 5.2 Second Question: Will FAT32 Work at All?

Original question:

> The TF card is currently formatted as FAT32 — is exFAT really required? Please check the code; it shouldn't be a format issue — shouldn't usbcdc report that the TF card format is wrong?

Key answer (code level):

- **Too early.** `InitSdCard()` is at `main.cpp:510`, while `SetupSerial()` is at `:527` — the latter is where `tinyusb_driver_install()` and `tinyusb_cdcacm_init()` actually run (`:460`, `:473`). When the SD check fails, CDC doesn't exist at all.
- **Output swallowed.** The first line of `SerialWriteRaw()` (`oasis_usb.ipp:243`) is `if (!HasActiveSerialHost()) return;`, and `HasActiveSerialHost()` (`:69-72`) requires that the host has opened the port and asserted DTR. If those conditions aren't met, the output is silently dropped — not buffered, not retried.
- **Straight into an infinite loop.** `HaltWithBootFailure()` (`oasis_ui.ipp:99-108`) only blinks the LED and sounds the buzzer; `SetupSerial()` further down is never reached.
- **FAT32 has a 4 GB single-file limit.** 30 kHz × 8 channels is about 4.32 MB/s, which hits the wall in 15 minutes; 1 kHz low-speed operation is fine, but high-speed acquisition is not.
- The official choice of exFAT is mainly to support large acquisition files, not something decided arbitrarily.

In other words: the firmware does call `SerialPrintln("[OASIS] ERROR - SD card must be formatted as exFAT.")`, but because CDC hasn't been initialized and no host has opened the port, that error message is silently dropped. "Nothing reported" in the terminal does not mean "the format is fine" — it is actually the typical symptom of a format failure.

## 6. Current Progress and Items Pending Verification

The TF card has been formatted as exFAT.

Troubleshooting isn't over at this point. The items to verify next:

1. After power cycling, does Device Manager show an `OASIS-xxxx` USB drive letter and a new USB Serial Device (the runtime CDC port, whose COM number usually differs from the flashing port's COM15)?
2. Use this new CDC port to connect the host software at baud rate 1000000 and see whether device information can be read.
3. If there's still no response, watch the LED and buzzer: a 250 ms on/off cycle plus an alarm tone points to `HaltWithBootFailure()`; you'll need to further check the `SD_CD` detection pin (which requires a low level to indicate a card inserted).
4. If it turns out to be custom / modified hardware, also check whether the SDMMC four lines and the LED and buzzer pins match the ERIS firmware's hard-coded assignments.

> Note: This section is a pending-verification checklist; verification results have not yet been filled in.

## Prototyping Support

This board was prototyped and assembled with support from JLCPCB. If you also want to prototype your own project, you can register with JLCPCB and place an order through this link: [https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS).

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">第 3 篇 / 共 4 篇 · <a href="/posts/oasis-02-revb-preparation/">← 上一篇</a> · <a href="/oasis-series/">系列目录</a> · <a href="/projects/oasis-daq/">项目页</a> · <a href="/posts/oasis-04-connection-verification/">下一篇 →</a></p>
</div>

> 这是系列的第 3 篇。第二篇结尾说到板子发出、坐等调试，这一篇就是拿到板子之后的完整过程——从开箱到上电，从烧录成功到上位机连不上，最后一路查到固件源码里。文章按时间顺序还原，配图都是当时的现场照片。**记录截至「TF 卡已格式化为 exFAT」，验证结果尚未回填，排查仍在进行中。**
这是一份从开箱到上电、从烧录到故障定位的完整调试记录。板子是 OASIS ERIS 八通道 IEPE 采集板的发板样机，问题现象是：官方固件烧录成功，但上位机始终连不上。以下按时间顺序还原排查过程，并保留每一张现场照片。记录截至「TF 卡格式化为 exFAT」，**验证结果尚未回填，排查仍在进行中**。

## 一、开箱与硬件检查

终于拿到电路板，高端的蓝色包装。

![蓝色外包装，板卡到手](/assets/images/oasis/03-box-blue.png)

内部电路板包装的很仔细。

![内部缓冲包装，板卡保护到位](/assets/images/oasis/03-box-inner.png)

实物，按键、ADC、WS2812、同步 BNC 座，蜂鸣器没贴。蜂鸣器邮件确认时，让手工处理下的，没有帮处理，也没有一起寄出来，这个差评。

![板卡实物：按键、ADC 位、WS2812、同步 BNC 座](/assets/images/oasis/03-board-overview.png)

## 二、上电与烧录链路验证

上电，测试电源各路供电电压都正常，焊接上 boot 和复位按键，准备烧录固件。

![上电测量各路电压，焊接 boot 与复位按键](/assets/images/oasis/03-power-check.png)

老方法，先用 WLED 来测试，看能不能正常烧录固件，正常启动。

![用 WLED Web Installer 验证烧录链路](/assets/images/oasis/03-wled-install.png)

烧录完成，可以正常启动，无线能发现 WLED-AP。

![WLED 烧录完成，Wi-Fi 列表出现 WLED-AP](/assets/images/oasis/03-wled-ap.png)

这一轮说明硬件底子没问题：USB 下载链路、Flash 写入、Wi-Fi 射频都正常工作。问题出在官方固件这一层。

## 三、烧录官方固件，故障出现

尝试烧录官方固件。

![OASIS Factory Flasher 选择 OASIS_ERIS_Firmware_v4.3.2.zip](/assets/images/oasis/03-flasher-select.png)

显示烧录成功。

![Factory Flasher 提示 Flash complete，写入 638652 字节](/assets/images/oasis/03-flash-complete.png)

上位机连接电路板。

![打开 OASIS 采集控制台，尝试连接](/assets/images/oasis/03-gui-connect.png)

长时间没有响应，最终显示没有正确连接。

![上位机报错：could not open port COM15，PermissionError(13, 拒绝访问)](/assets/images/oasis/03-com15-error.png)

串口工具看输出，不正常，应该是没有正常启动。

![Tera Term 串口输出停在 sleep_gpio: Enable automatic switching of GPIO sleep configuration](/assets/images/oasis/03-term-stall.png)

关键点：日志走到 ESP-IDF 系统初始化就停住了，没有出现 `[OASIS]` 开头的应用横幅。镜像已经加载成功，所以烧录本身大概率没问题，卡点在应用初始化阶段。

## 四、第一轮排查：怀疑 ADC

首先怀疑是不是初始化 ADC 不通过，导致异常，焊接 AD7606C-18。ADI 的样品包装很正规，防静电袋、干燥剂、干燥环境检测卡，样样齐全。

![ADI AD7606C-18 样品包装与焊接后的 ADC](/assets/images/oasis/03-adi-sample-solder.png)

焊接 ADC 后，问题依旧，没有进展。

插上 TF 卡后，问题还在。

## 五、源码级定位：exFAT 要求与「消失的报错」

### 5.1 第一次提问：烧录流程有没有问题

提问原文：

> 官方的 oasis-factory-flasher 工具烧录 OASIS_ERIS_Firmware_v4.3.2.zip 后，不能连接上位机，然后 usbcdc 只有这个输出 e18e41a62c8566b499d2e72818a1c8a0.png，对照官方资料，核实烧录步骤有没有问题，然后对照固件源码，帮忙定位问题可能是在哪边，所有官方资料在这个文件夹 D:\bi4wms\projects\amateur\oasis\官方源文件。

![启动卡点定位图：截图可见阶段与应用内部初始化顺序](/assets/images/oasis/03-boot-flow.png)

结论：最高概率是 SD 卡缺失 / 不是 exFAT。官方 v4 把 SD 卡列为正常运行必需条件，不是只有采集时才需要。

### 5.2 第二次提问：FAT32 到底行不行

提问原文：

> 现在的 TF 卡是 FAT32 格式的，一定要 exFAT 么，确认下代码，不应该是格式不对，usbcdc 提示 TF 卡格式不对么。

关键回答（代码级）：

- **时机太早**。`InitSdCard()` 在 `main.cpp:510`，而 `SetupSerial()` 在 `:527`——后者才执行 `tinyusb_driver_install()` 和 `tinyusb_cdcacm_init()`（`:460`、`:473`）。SD 检查失败时 CDC 根本不存在。
- **输出被吞**。`SerialWriteRaw()` 第一行（`oasis_usb.ipp:243`）是 `if (!HasActiveSerialHost()) return;`，而 `HasActiveSerialHost()`（`:69-72`）要求主机已打开端口且 DTR 置位。不满足就静默丢弃，不缓存、不重发。
- **直接死循环**。`HaltWithBootFailure()`（`oasis_ui.ipp:99-108`）只做 LED 闪烁和蜂鸣器报警，往后的 `SetupSerial()` 永远走不到。
- **FAT32 单文件上限 4 GB**。30 kHz × 8 通道约 4.32 MB/s，15 分钟就撞墙；1 kHz 低速没问题，高速采集不行。
- 官方选 exFAT 主要是为了支持大体积采集文件，不是随便定的。

也就是说：固件确实调用了 `SerialPrintln("[OASIS] ERROR - SD card must be formatted as exFAT.")`，但因为 CDC 尚未初始化、且没有主机打开端口，这条报错被静默丢弃了。终端上「什么都没报」并不等于「格式没问题」，恰恰是格式失败的典型表现。

## 六、当前进展与待验证项

TF 卡已格式化为 exFAT。

到这里排查还没有结束。下一步要验证的事项：

1. 重新上电后，设备管理器是否出现 `OASIS-xxxx` 的 U 盘盘符和一个新的 USB Serial Device（运行态 CDC 端口，COM 号通常与烧录口的 COM15 不同）。
2. 用这个新的 CDC 端口连接上位机，波特率 1000000，看是否能读到设备信息。
3. 若仍无反应，观察 LED 与蜂鸣器：250 ms 亮灭循环 + 报警音指向 `HaltWithBootFailure()`，需进一步检查 `SD_CD` 检测脚（要求低电平表示插卡）。
4. 若确认是自制 / 改版硬件，还要核对 SDMMC 四线、LED 和蜂鸣器引脚是否与 ERIS 固件的硬编码一致。

> 备注：本节为待验证清单，验证结果尚未回填。

## 打样支持

这块板子的打样与贴片由 JLCPCB 嘉立创提供支持。如果你也想给自己的项目打样，可以通过这个链接注册 JLCPCB 并下单：[https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS)。

</div>
