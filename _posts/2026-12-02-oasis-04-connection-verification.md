---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Part 4: Connection Restored and Function Checks"
title_zh: "OASIS-ERIS 八通道 IEPE 采集器 · 04 连接恢复与功能验证"
excerpt: "After the TF card was formatted as exFAT, the USB-CDC port finally connected. Default acquisition, waveform display, USB mass storage and board renaming all worked; Wi-Fi remained the loose end."
excerpt_zh: "TF 卡改成 exFAT 后，USB-CDC 终于连上。默认采集、波形显示、U 盘落盘和板名修改都通过了；Wi-Fi 仍没找到热点。"
date: 2026-12-02 08:00:00 +0800
categories: [oasis, debugging]
tags: [iepe, oasis, exfat, usb-msc, wifi]
permalink: /posts/oasis-04-connection-verification/
series: "OASIS-8通道IEPE采集器复刻与改进"
series_no: 4
series_total: 6
---

<span data-zh-title="OASIS-ERIS 八通道 IEPE 采集器 · 04 连接恢复与功能验证" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ · Replication &amp; Improvement</p>
  <p class="bi-series-nav">Part 4 of 4 · <a href="/posts/oasis-03-bring-up-debugging/">← Previous</a> · <a href="/oasis-series/">Series index</a> · <a href="/projects/oasis-daq/">Project page</a></p>
</div>

> Part 3 ended at the exact moment the TF card had been formatted as exFAT, with verification still pending. This part picks up there: the host connected, the default acquisition path produced data, the capture landed on the board's USB drive, and the board name could be changed. One loose end remained — the boot log said Wi-Fi was up, but no hotspot appeared.
This is a verification record, not a calibration report. I only checked whether the functions that had been blocked before now worked. Where a screenshot or log line is available, I kept it; where the board only reported success internally, I say so explicitly.

## 1. exFAT and the Connection That Finally Worked

The first check was deliberately simple: power-cycle the board, open the host software again, and connect to the runtime CDC port. This time COM17 was accepted and the device information came back immediately.

![OASIS control panel connected on COM17, device information loaded](/assets/images/oasis/04-connect-info.png)

The panel reported:

- Board architecture: `OASIS-ERIS`
- Hardware version: `1.0`
- Firmware version: `v4.3.2`
- Installed ADC: `AD7606C-18 (18-bit resolution)`
- Device name at this point: `UNSET`

That settled the question left open in part 3. With the TF card formatted as exFAT, `InitSdCard()` no longer entered the failure path, `SetupSerial()` was reached, and the host could finally see the CDC port. The "silent serial console" was not a flashing failure and not a dead ADC — it was an SD-format check aborting before USB CDC existed.

## 2. Default Acquisition and the Eight Waveform Traces

I did not change any acquisition parameters for the first pass. The stored defaults were loaded from the device: 1.000 s sampling time, 1000 Hz sample rate, x1 oversampling, and 5 V range on all eight channels.

The acquisition completed without an error. The waveform window opened automatically and drew CH1 through CH8.

![Eight-channel waveform window after a default 1 s acquisition](/assets/images/oasis/04-waveforms.png)

The traces sit around 22.8–23.2 µV on the plot. With no reference signal connected, I would not read anything into the absolute value. What this confirms is narrower but useful: the ADC configuration commands, sampling loop, host transfer, and plotting path are all alive. The data path from the board to the screen works.

## 3. The TF Card Enumerates as a USB Drive

During acquisition the log reported `USB MSC storage now owned by app (stat)`. After the run, the board also appeared in File Explorer as `OASIS-43F0 (J:)`.

![File Explorer showing OASIS-43F0 with OASIS.ID, meta and raw capture files](/assets/images/oasis/04-usb-msc.png)

The capture folder contained:

- `OASIS.ID`
- `2026-12-01-22.06.42.OASISmeta`
- `2026-12-01-22.06.42.OASISraw` (18 KB)

This is the practical reason the exFAT requirement matters. It is not just a boot-time gate invented by the firmware: the acquisition files are written to the TF card and then handed to the PC as a mass-storage device. FAT32's 4 GB single-file ceiling would have become a real problem at higher rates and longer runs.

## 4. What the Debug Log Actually Said

The host debug panel showed the whole sequence in one place. I copied the relevant lines here rather than paraphrasing them:

```text
[GUI] Connecting to device and reading info...
[GUI] Connected and fetched device info.
[GUI] Loaded default parameters stored on device.
[GUI] WiFi off.
[GUI] WiFi on.
[GUI] Start sampling...
OASIS.SetVoltageRange(2,2,2,2,2,2,2,2)
[OASIS] Voltage ranges set.
OASIS.SetOversampling(0)
[OASIS] Oversampling factor set.
OASIS.Sample(1.0,1000,0,0,2026-12-01-22.06.42)
[OASIS] USB MSC storage now owned by app (stat).
[OASIS] Sampling for 1.000 second(s) with 1000.000Hz.
[OASIS] 采样完成。
[OASIS] 样本已存至 SD：2026-12-01-22.06.42
[OASIS] Retrieve capture files via USB MSC.
[OASIS] 正常
[进度] 100%
数据采集完成。
[GUI] Acquisition finished.
```

![Host debug log showing connection, parameter setup, sampling and SD storage](/assets/images/oasis/04-debug-log.png)

Two details are worth separating. The `[进度]` lines are GUI progress; the `[OASIS]` lines are device-side responses. The device-side `正常` after `Sample(...)` is the firmware saying its own procedure completed. The visible waveform and the `.OASISraw` file on the USB drive are the external evidence that the data really moved.

## 5. Renaming the Board and Reading the Boot Log

The next small function was the device name. I changed it from `UNSET` to `BI4WMS-DAQ` through "Set Device Info" and reconnected. The new name appeared in the control panel.

![OASIS control panel showing board name BI4WMS-DAQ](/assets/images/oasis/04-rename-board.png)

The serial boot log confirmed the same value and added more state:

![Tera Term boot log showing device info, WiFi AP start and TCP server](/assets/images/oasis/04-serial-boot.png)

The relevant lines are:

```text
[OASIS] Device name: BI4WMS-DAQ
[OASIS] Current device configuration: MUTE: 0, WIFI_EN: 1
[OASIS] Loaded sampling parameters.
[OASIS] Setting ADC data out format to 8 lines...
[OASIS] WiFi AP started. IP: 192.168.4.1
[OASIS] TCP Server listening on port 5025
[OASIS] Finished booting.
```

So the firmware believes the Wi-Fi AP is running and the TCP server is listening. On the host side, however, I could not find the `192.168.4.1` hotspot. That mismatch is still open: the log is positive, the observed wireless list is not. I have not changed the conclusion into "Wi-Fi works" just because the log says so.

## 6. Where This Verification Stops

At this point the functions that were blocked in part 3 are usable:

- exFAT TF card → host connects over CDC;
- default parameters → 8-channel acquisition completes;
- waveform window → traces render;
- USB MSC → `.OASISmeta` and `.OASISraw` files appear on the PC;
- Set Device Info → board name persists as `BI4WMS-DAQ`.

Still open: a comparison against a standard signal source and a reference DAQ, plus the Wi-Fi mismatch above. This record stops there.

## Prototyping Support

This board was prototyped and assembled with support from JLCPCB. If you also want to prototype your own project, you can register with JLCPCB and place an order through this link: [https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS).

*To be continued in the next part.*

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">第 4 篇 / 共 4 篇 · <a href="/posts/oasis-03-bring-up-debugging/">← 上一篇</a> · <a href="/oasis-series/">系列目录</a> · <a href="/projects/oasis-daq/">项目页</a></p>
</div>

> 第三篇停在「TF 卡已格式化为 exFAT、验证结果尚未回填」的位置。这一篇就从这里接着写：上位机连上了，默认采集跑通了，数据落到了板子的 U 盘里，板名也能改了。还剩一个没对齐的地方——启动日志说 Wi-Fi 已经起来，但实际没有找到热点。
这是一份功能验证记录，不是标定报告。我只检查此前被卡住的功能现在能不能用；有截图和日志的地方就保留原始证据，只有板子自己报成功的地方，我会明确说明。

## 一、exFAT 之后，连接终于正常了

第一步验证故意做得很简单：断电重启，再打开上位机连运行态 CDC 口。这次 COM17 正常连上，设备信息立刻读回来了。

![OASIS 采集控制台连接 COM17，已读取设备信息](/assets/images/oasis/04-connect-info.png)

界面显示：

- 板卡架构：`OASIS-ERIS`
- 硬件版本：`1.0`
- 固件版本：`v4.3.2`
- 已装 ADC：`AD7606C-18（18 位分辨率）`
- 此时设备名：`UNSET`

第三篇留下的疑问到这里有了答案。TF 卡格式化为 exFAT 后，`InitSdCard()` 不再进入失败分支，程序走到了 `SetupSerial()`，上位机终于能看到 CDC 口。之前的「串口静默」不是烧录失败，也不是 ADC 坏了，而是 SD 格式检查在 CDC 初始化之前就把流程截断了。

## 二、默认参数采集与八通道波形

第一轮没有改任何采集参数，直接载入设备里保存的默认值：采样时长 1.000 s、采样率 1000 Hz、过采样 x1、八通道量程均为 5 V。

采集正常完成，波形窗口自动弹出，CH1～CH8 都画出了曲线。

![默认 1 秒采集后的八通道波形窗口](/assets/images/oasis/04-waveforms.png)

没有接标准信号，曲线在 22.8～23.2 µV 附近，绝对值我不做解读。这里能确认的范围更窄，但很关键：ADC 配置命令、采样循环、上位机传输和绘图链路都活着，板子到屏幕的数据通路是通的。

## 三、TF 卡被枚举成 U 盘

采集过程中，日志提示 `USB MSC storage now owned by app (stat)`。采集结束后，电脑里也出现了 `OASIS-43F0 (J:)` 盘符。

![文件管理器显示 OASIS-43F0，包含 OASIS.ID、meta 和 raw 文件](/assets/images/oasis/04-usb-msc.png)

采集目录里有：

- `OASIS.ID`
- `2026-12-01-22.06.42.OASISmeta`
- `2026-12-01-22.06.42.OASISraw`（18 KB）

这就是 exFAT 要求的实际意义：它不只是固件启动时的门槛，采集文件本来就要写进 TF 卡，再把卡交给 PC 当 U 盘读。FAT32 的 4 GB 单文件上限，在更高速率、更长时间采集时是真的会撞上的。

## 四、调试日志里的完整链路

上位机调试面板把整个过程放在同一个窗口里。我把关键行原样留在这里，不做转述：

```text
[界面] 正在连接设备并读取信息…
[界面] 已连接并读取到设备信息。
[界面] 已载入设备中保存的默认参数。
[界面] WiFi 已关闭。
[界面] WiFi 已开启。
[界面] 开始采集…
OASIS.SetVoltageRange(2,2,2,2,2,2,2,2)
[OASIS] Voltage ranges set.
OASIS.SetOversampling(0)
[OASIS] Oversampling factor set.
OASIS.Sample(1.0,1000,0,0,2026-12-01-22.06.42)
[OASIS] USB MSC storage now owned by app (stat).
[OASIS] Sampling for 1.000 second(s) with 1000.000Hz.
[OASIS] 采样完成。
[OASIS] 样本已存至 SD：2026-12-01-22.06.42
[OASIS] Retrieve capture files via USB MSC.
[OASIS] 正常
[进度] 100%
数据采集完成。
[界面] 采集完成。
```

![上位机调试日志：连接、参数设置、采集与 SD 存储](/assets/images/oasis/04-debug-log.png)

这里要把两类信息分开看：`[进度]` 是上位机界面自己的进度，`[OASIS]` 才是板子返回的状态。`Sample(...)` 后面的 `正常`，含义是固件认为自己的流程跑完了。真正能证明数据走过来的外部证据，是波形窗口里的曲线，以及 U 盘里那个 `.OASISraw` 文件。

## 五、改板名，再看上电日志

接着试了一个小功能：设备名。通过「设置设备信息」把 `UNSET` 改成 `BI4WMS-DAQ`，重新连接后，控制面板里显示的就是新名字。

![OASIS 采集控制台显示板名 BI4WMS-DAQ](/assets/images/oasis/04-rename-board.png)

串口上电日志也确认了同样的名字，还带出更多状态：

![Tera Term 上电日志：设备信息、Wi-Fi AP 启动与 TCP 服务](/assets/images/oasis/04-serial-boot.png)

关键几行是：

```text
[OASIS] Device name: BI4WMS-DAQ
[OASIS] Current device configuration: MUTE: 0, WIFI_EN: 1
[OASIS] Loaded sampling parameters.
[OASIS] Setting ADC data out format to 8 lines...
[OASIS] WiFi AP started. IP: 192.168.4.1
[OASIS] TCP Server listening on port 5025
[OASIS] Finished booting.
```

也就是说，固件认为自己已经把 Wi-Fi AP 起起来、TCP 服务也监听上了。但我在主机侧没有找到 `192.168.4.1` 这个热点。这个不一致还没有结论：日志是正的，实际无线列表是反的。我没有因为日志写了成功，就把「Wi-Fi 正常」写进结论。

## 六、这次验证停在哪里

第三篇被卡住的功能，到这里都能用了：

- exFAT 的 TF 卡 → 上位机通过 CDC 连上；
- 默认参数 → 八通道采集完成；
- 波形窗口 → 曲线正常绘出；
- USB MSC → `.OASISmeta` 和 `.OASISraw` 出现在电脑里；
- 设置设备信息 → 板名保持为 `BI4WMS-DAQ`。

还没做完的，是用标准信号源和标准采集器做对比测试，以及上面那个 Wi-Fi 不一致。记录就停在这里。

## 打样支持

这块板子的打样与贴片由 JLCPCB 嘉立创提供支持。如果你也想给自己的项目打样，可以通过这个链接注册 JLCPCB 并下单：[https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS)。

*未完，见下篇。*

</div>
