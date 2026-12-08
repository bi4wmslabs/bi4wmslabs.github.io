---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Part 6: Wi-Fi as a Second Serial Port, and the V1.0 Release"
title_zh: "OASIS-ERIS 八通道 IEPE 采集器 · 06 把 Wi-Fi 变成第二根串口，V1.0 固件与上位机发布"
excerpt: "Making TCP fully reuse the serial command handler, parsing the EVERY acquisition parameters exactly, swapping in the real board photo, and packaging firmware, host software, manual and factory image as V1.0."
excerpt_zh: "让 TCP 完整复用串口命令处理器、精确解析 EVERY 采集参数、换上真实电路板照片，并把固件、上位机、手册和工厂镜像打包成 V1.0。"
date: 2026-12-08 12:00:00 +0800
categories: [oasis, release]
tags: [iepe, oasis, wifi, tcp, scpi, oasis-eris, release]
permalink: /posts/oasis-06-tcp-and-v1-release/
series: "OASIS-8通道IEPE采集器复刻与改进"
series_no: 6
series_total: 6
---

<span data-zh-title="OASIS-ERIS 八通道 IEPE 采集器 · 06 把 Wi-Fi 变成第二根串口，V1.0 固件与上位机发布" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ · Replication &amp; Improvement</p>
  <p class="bi-series-nav">Part 6 of 6 · <a href="/posts/oasis-05-wifi-http-to-tcp/">← Previous</a> · <a href="/oasis-series/">Series index</a> · <a href="/projects/oasis-daq/">Project page</a> · <a href="https://github.com/bi4wmslabs/BI4WMS-DAQ" target="_blank" rel="noopener">Source ↗</a></p>
</div>

> Part 5 stopped at a failed TCP acquisition: Wi-Fi worked and HTTP download worked, but over TCP the host could only send an acquisition command and still got `Acquisition failed`. This part closes that out completely — not with a patch, but by making TCP reuse the entire serial command handler, so the host behaves identically over Wi-Fi and over a USB cable. Then acquisition parameters, the host board photo, the manual, the delivery bundle and the factory image are all wrapped up as V1.0.

The end includes a hardware verification checklist for this evening. Firmware and host software are built; the final on-board check is still to come.

## 1. First, Nail Down the Root Cause: Official TCP Is a Half-Product

Before touching code I fixed the diagnosis. `HandleTcpClient()` hard-codes exactly three commands:

```
*IDN?
CONF:SPARAM?
ACQ:SAMPLE?
```

Everything else returns `ERR: Unknown command`. The serial side, `HandleSerialCommand()`, supports about twenty: device info, parameter reads/writes, voltage range, oversampling, buzzer, identify, reboot, Wi-Fi on/off, file deletion and SCPI frames. The "In development: TCP over Wi-Fi" note on the site was literal — the acquisition path worked, device management was never done.

Here is the failure scene from before the fix:

![Before the fix: host in TCP mode reports Acquisition failed](/assets/images/oasis/05-tcp-fail.png)

Figure 1. Before the fix: host in TCP mode reports `Acquisition failed`.

The `ACQ:SAMPLE:EVERY:10000.0,1000.0,1,1,1,1,1,1,1,1` the host sent simply does not exist in the firmware source; TCP returned `ERR: Unknown command` and acquisition failed.

## 2. The Approach: Let TCP Reuse the Serial Command Handler

The idea was clear: do not build a second implementation. Let the TCP server hand received commands straight to `HandleSerialCommand()`, so anything serial can do, TCP can do. Two engineering obstacles stood in the way.

**Obstacle one: output redirection.** Serial output goes through `SerialWriteRaw()`, whose first line is a `HasActiveSerialHost()` check — with no USB host and no port open, command responses are silently dropped. That is exactly the typical TCP case. The fix was a global "current TCP client socket" variable, `g_tcp_active_client_fd`. `SerialWriteRaw()` checks it: if there is an active TCP client, `send()` the data to that socket, while keeping the USB CDC mirror so local debugging still shows logs.

**Obstacle two: acquisition data return.** Serial acquisition relies on USB MSC — the user reads files off the TF card. TCP cannot do that. The existing `HandleTcpSampleQuery()` binary-block return was kept (SCPI binary block: `#<digits><length><data>`): acquisition commands take this path and push data straight to the host; every other command is forwarded to the serial handler.

The rewritten `HandleTcpClient()` flow: acquisition commands → binary-block return; all others including SCPI frames and `OASIS.*` functional commands → `HandleSerialCommand()`; set and clear the global socket on entry and exit so the redirection target stays correct.

That build was 1,114,480 bytes, MD5 `626431cf...`. It compiled cleanly, and the binary was checked to contain the TCP fallback logs, `SYST:*`/`OASIS.*`/`EVERY:` handling, HTTP and Wi-Fi diagnostics.

## 3. Does the Host Need Changes? No — the Firmware Aligns to the Host

This was the question that determined the workload. The conclusion splits into two categories:

| Function | Host command | Firmware response | Host change needed |
|---|---|---|---|
| Device info | `OASIS.Info()` / `OASIS.RawInfo()` | multi-line device info | No |
| Device name / parameters | `SYST:INFO ...` / `OASIS.SetSamplingParams()` | `[OASIS] OK` / `OK` | No |
| Buzzer / identify / reboot / Wi-Fi | `OASIS.Mute()` / `SYST:IDENT` / `SYST:REBOOT` | `OK` | No |
| Read sampling params | `CONF:SPARAM?` | `SPARAM,...` | No |
| Acquisition | `ACQ:SAMPLE:EVERY:...` | acquires; parameters need exact parsing | No |

The key point: the host API was designed for a complete command set all along, sending `OASIS.Info()`, `SYST:INFO`, `CONF:SPARAM?` and expecting `OK` / `SPARAM,` responses. It failed before only because firmware TCP accepted three commands and errored on the rest. Now that firmware reuses the serial handler plus output redirection, all those acks line up — the firmware aligns to the host, not the other way around. So device info, parameter reads/writes and control need zero host changes.

## 4. Parsing EVERY Exactly: Interface Settings Actually Take Effect

The only remaining weak spot was acquisition parameters. The host sent ten arguments:

```
ACQ:SAMPLE:EVERY:10000.0,1000.0,1,1,1,1,1,1,1,1
```

Official 4.3.2 uses `ACQ:SAMPLE?<13 arguments>`. The first version of the fix discarded these ten and used the device's stored values — acquisition succeeded without an error, but the duration and sample rate set in the UI might not have applied. That is not "fully equivalent to serial".

With no newer API source available (the exe packages the official 4.3.2 API — confirmed by unpacking the PyInstaller PYZ archive), I inferred the format from the values: `10000.0, 1000.0, 1×8` means sample count 10000, sample rate 1000 Hz, and eight channel range IDs (the API uses 1–5, with 2.5 V = 1). 10000 points ÷ 1000 Hz = 10 seconds, matching the UI setting exactly.

So I extended `ParseTcpSampleQuery()` with a ten-argument branch: when the count exceeds 6000, convert to seconds as count ÷ sample rate, normalize each of the eight range IDs through `NormalizeRangeIndex()`; keep the official 13/14-argument format compatible, and fall back to stored values only when nothing is recognized. During acquisition the CDC log prints the effective parameters for confirmation:

```
[OASIS] TCP: params t=10.000s f=1000Hz ranges=[1,1,1,1,1,1,1,1] ovr=0 trig=0
```

So the 10 seconds, 1000 Hz and eight-channel 2.5 V ranges set in the UI now genuinely apply, with zero host changes. Firmware: 1,115,248 bytes, MD5 `415ab289...`.

## 5. Giving the Host Our Own Board Photo

The hardware is my BI4WMS-DAQ (8Ch-IEPE-DAQ-revB), but the host kept showing the official OASIS-ERIS board photo after connecting. Time to replace it.

![BI4WMS-DAQ revB board photo, now used in the host](/assets/images/oasis/06-board-bi4wms.png)

Figure 2. BI4WMS-DAQ revB board photo, now used in the host.

I scaled this photo to 500×496 and replaced `ui/resources/boards/OASIS-ERIS.png` (original kept as `.bak`). The bilingual UI stayed: the `中文/EN` button in the status bar switches languages. The previous host interface looked like this:

![Previous host interface: serial mode, device info, acquisition configuration](/assets/images/oasis/06-host-ui.png)

Figure 3. Previous host interface: serial mode, device info and acquisition configuration.

Packaging hit one snag: the original build script aborted at "Building single-file exe" because PyInstaller writes INFO lines to stderr and PowerShell's `$ErrorActionPreference="Stop"` treated them as errors. Bypassing the script and calling PyInstaller directly worked. The single-file exe is 105 MB, MD5 `62246cf9...`, and the board image inside verified as the new one.

## 6. Delivery Bundle: Manual, Sources and Factory Image

Everything below is published at **[github.com/bi4wmslabs/BI4WMS-DAQ](https://github.com/bi4wmslabs/BI4WMS-DAQ)** — firmware source, host software source, the compiled `firmware.bin`, the factory flashing image and the manuals. The README uses the BI4WMS-DAQ board photo as its header; that repository is the canonical home for the release.

A 13-chapter product and host manual (Markdown + Word) was written alongside, covering hardware interfaces, both connection modes, acquisition parameters, HTTP download, OTA upgrade, SCPI command reference, data formats and WAV conversion, and troubleshooting. Another conversion trap: angle-bracket text like `<device name>` and `<points>` was eaten by the XML parser as tags; rewriting those with plain wording cleared verification.

The delivery folder ended up with firmware binary, bilingual host exe, product manual, source archives, factory package, release notes and an MD5 checksum table. The factory package uses the official layout: `bootloader@0x0`, `partition-table@0x8000`, `ota_data_initial@0xf000`, `app@0x20000`. The release notes describe two upgrade paths: use the full factory package for a blank board or recovery; for a board already running OASIS, copy `firmware.bin` to the root of an exFAT TF card, eject safely, and it upgrades by OTA on reboot.

All three firmware builds are traceable by size and MD5: stack-overflow fix 1,114,176 (`5c87620f...`) → full TCP 1,114,480 (`626431cf...`) → exact EVERY parsing 1,115,248 (`415ab289...`).

## 7. What to Verify on the Board Tonight

The firmware and host software are built, but the final hardware verification is not done — that waits until this evening when the board is connected, upgraded to V1.0 and driven by the latest host. Checklist:

1. **OTA upgrade** — put `firmware.bin` in the TF card root, eject safely, reboot; the version becomes `v4.3.2-http` and the file becomes `firmware.applied`.
2. **Wi-Fi hotspot** — `BI4WMS-DAQ-<device name>` appears automatically on boot, password `Vibration`, 15 dBm.
3. **HTTP download** — open `http://192.168.4.1/`, list files and download one without a reboot.
4. **TCP host** — connect to `192.168.4.1:5025`; device info, parameter edits and buzzer/identify/reboot all work as over serial.
5. **TCP acquisition** — acquire 10 s / 1000 Hz / 8 channels at 2.5 V; check the CDC log shows `TCP: params t=10.000s f=1000Hz ranges=[1,1,1,1,1,1,1,1]`, confirming parameters applied and data returned.
6. **Board photo** — after connecting, the board image area shows the BI4WMS-DAQ photo.

Results will be filled in after tonight's check. If any item fails, the manual's troubleshooting chapter maps each key path to a diagnostic log line.

This closes the OASIS-ERIS replication series. *End.*

## Prototyping Support

This board was prototyped and assembled with support from JLCPCB. If you also want to prototype your own project, register through [https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS).

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">第 6 篇 / 共 6 篇 · <a href="/posts/oasis-05-wifi-http-to-tcp/">← 上一篇</a> · <a href="/oasis-series/">系列目录</a> · <a href="/projects/oasis-daq/">项目页</a> · <a href="https://github.com/bi4wmslabs/BI4WMS-DAQ" target="_blank" rel="noopener">源码 ↗</a></p>
</div>

> 上一篇停在 TCP 采集失败：WiFi 通了、HTTP 下载正常，但上位机走 TCP 时只发得出采集命令，还报 `Acquisition failed`。这一篇把这件事彻底解决——不是打补丁，而是让 TCP 完整复用串口那套命令处理器，做到"上位机在 WiFi 下和插 USB 线一模一样"。然后把采集参数、上位机板图、使用手册、交付包、工厂烧录包一并收口，形成可以发布的 V1.0。

结尾会给出一份晚上真机升级的验证清单——固件和上位机都打好了，但最后一步的上板验证还要等晚上接上设备来做。

## 一、先确认病灶：官方 TCP 是个半成品

动手前先把问题钉死。`HandleTcpClient()` 里只硬编码了三条命令：

```
*IDN?
CONF:SPARAM?
ACQ:SAMPLE?
```

其余一律 `ERR: Unknown command`。而串口那边 `HandleSerialCommand()` 支持约 20 条：设备信息、参数读写、电压量程、过采样、蜂鸣器、识别、重启、WiFi 开关、删文件、SCPI 帧协议。官网标注的 "In development: TCP over Wi-Fi" 说的就是这事——只打通了采集主链路，设备管理没做。

再对照上一篇图里的失败现场：

![改造前：上位机 TCP 模式报 Acquisition failed](/assets/images/oasis/05-tcp-fail.png)

图 1：改造前，上位机 TCP 模式报 `Acquisition failed`。

上位机发的 `ACQ:SAMPLE:EVERY:10000.0,1000.0,1,1,1,1,1,1,1,1` 在固件源码里根本不存在，TCP 回 `ERR: Unknown command`，于是采集失败。

## 二、方案：让 TCP 复用串口命令处理器

思路很清楚：不另起炉灶，让 TCP server 把收到的命令原样交给 `HandleSerialCommand()`，串口能做的 TCP 都能做。要跨过两个工程坎：

**坎一：输出重定向。** 串口输出走 `SerialWriteRaw()`，第一行是 `HasActiveSerialHost()` 检查——没插 USB、没有主机打开端口时，所有命令响应会被直接丢弃。TCP 模式下往往正是没插 USB 的场景。解决办法是在全局加一个"当前 TCP 客户端 socket"变量 `g_tcp_active_client_fd`，在 `SerialWriteRaw()` 里判断：如果当前有活动 TCP 客户端，就把数据 `send()` 回 socket；同时保留 USB CDC 镜像，本地调试照样看得到日志。

**坎二：采集数据回传。** 串口采集靠 USB MSC 让用户去 TF 卡取文件，TCP 不能这么干。保留原有的 `HandleTcpSampleQuery()` 二进制块回传逻辑（SCPI binary block：`#<位数><长度><数据>`），采集命令走这条路直接把数据推给上位机；其余所有命令转给串口处理器。

重写后的 `HandleTcpClient()` 流程：采集类命令 → binary block 回传；其余命令（含 SCPI 帧、`OASIS.*` 函数式命令）→ `HandleSerialCommand()`；进出时设置/清除全局 socket，保证重定向目标正确。

这一版固件 1,114,480 字节，MD5 `626431cf...`，编译通过，二进制里确认了 TCP 降级日志、`SYST:*`/`OASIS.*`/`EVERY:` 处理、HTTP、WiFi 诊断日志全部存在。

## 三、上位机到底要不要改？——不用，是固件向上位机对齐

这是当时最关心的问题，直接决定工作量。结论分两类：

| 功能 | 上位机发的命令 | 固件响应 | 要不要改上位机 |
|---|---|---|---|
| 看设备信息 | `OASIS.Info()` / `OASIS.RawInfo()` | 多行设备信息 | 不用 |
| 改设备名/参数 | `SYST:INFO ...` / `OASIS.SetSamplingParams()` | `[OASIS] OK` / `OK` | 不用 |
| 蜂鸣器/识别/重启/WiFi | `OASIS.Mute()` / `SYST:IDENT` / `SYST:REBOOT` | `OK` | 不用 |
| 读采样参数 | `CONF:SPARAM?` | `SPARAM,...` | 不用 |
| 采集 | `ACQ:SAMPLE:EVERY:...` | 能采集，参数需精确解析 | 不用 |

关键点：上位机的 API 本来就是按"完整命令集"设计的，一直发 `OASIS.Info()`、`SYST:INFO`、`CONF:SPARAM?`，期待 `OK` / `SPARAM,` 响应。以前失败是固件 TCP 只认 3 条命令、其余回错，现在固件复用串口处理器 + 输出重定向，这些 ack 全部对得上——是固件向上位机对齐，不是反过来。所以设备信息、参数读写、控制类，上位机零改动。

## 四、把 EVERY 参数吃透：界面设的时长、采样率真正生效

唯一剩下的隐患是采集参数。截图里上位机发的是 10 个参数：

```
ACQ:SAMPLE:EVERY:10000.0,1000.0,1,1,1,1,1,1,1,1
```

而官方 4.3.2 的采集格式是 `ACQ:SAMPLE?<13 个参数>`。第一版改造的做法是丢弃这 10 个参数、改用设备里已存的值——采集能成功、不报失败，但界面上设的时长和采样率可能没生效。这不满足"完全等价串口"。

没有新版 API 源码可查（exe 里打包的是官方 4.3.2 API，PyInstaller 的 PYZ 归档解出来确认过），那就从数值反推：`10000.0, 1000.0, 1×8` ——采样点数 10000、采样率 1000 Hz、8 个通道量程 ID（API 用 1-5，2.5 V 对应 1）。10000 点 ÷ 1000 Hz = 10 秒，正好对上界面上的设置。

于是扩展 `ParseTcpSampleQuery()`，增加 10 参数分支：点数 > 6000 时按 `点数 ÷ 采样率` 换算成秒，8 个量程 ID 逐个走 `NormalizeRangeIndex()` 归一化；官方 13/14 参数格式保持兼容，只有完全无法识别时才回退存储值。采集时 CDC 日志会打印实际生效参数，方便核对：

```
[OASIS] TCP: params t=10.000s f=1000Hz ranges=[1,1,1,1,1,1,1,1] ovr=0 trig=0
```

这样界面设的 10 秒、1000 Hz、8 通道 2.5 V 量程就真正生效了，上位机一个字都不用改。固件 1,115,248 字节，MD5 `415ab289...`。

## 五、给上位机换上"自己的电路板"

硬件是自己的 BI4WMS-DAQ（8Ch-IEPE-DAQ-revB），但上位机连上设备后板卡图片区一直显示官方那张 OASIS-ERIS 图。这次一并换掉。

![BI4WMS-DAQ revB 实物板图，已替换进上位机](/assets/images/oasis/06-board-bi4wms.png)

图 2：BI4WMS-DAQ revB 实物板图，已替换进上位机。

把这张实物图缩放到 500×496，替换 `ui/resources/boards/OASIS-ERIS.png`（原图留了 `.bak` 备份）。双语功能保留，状态栏 `中文/EN` 一键切换。原有的上位机界面长这样：

![改造前的上位机界面：串口模式、设备信息、采样配置](/assets/images/oasis/06-host-ui.png)

图 3：改造前的上位机界面，串口模式、设备信息与采样配置。

打包时踩了个坑：原打包脚本在 PyInstaller 向 stderr 写 INFO 时，被 PowerShell 的 `$ErrorActionPreference="Stop"` 当成错误中断，卡在"Building single-file exe"。绕过脚本、直接用命令行调用 PyInstaller 后成功。成品单文件 exe 105 MB，MD5 `62246cf9...`，内部板图已验证是替换后的新图。

## 六、配套交付：手册、源码、工厂烧录包

下面这些交付物统一发布在 **[github.com/bi4wmslabs/BI4WMS-DAQ](https://github.com/bi4wmslabs/BI4WMS-DAQ)**：固件源码、上位机源码、编译好的 `firmware.bin`、工厂工具烧录镜像和使用手册。仓库 README 用 BI4WMS-DAQ 实物板图作封面，这个仓库就是本次发布的正式入口。

一份 13 章的产品与上位机使用手册同步写好（Markdown + Word 两版），覆盖硬件接口、两种连接方式、采集参数、HTTP 下载、OTA 升级、SCPI 命令参考、数据格式与 WAV 转换、常见问题。交付目录包含固件 bin、双语上位机 exe、产品手册、源码压缩包、工厂烧录包、发布说明与 MD5 校验表。

工厂包按官方布局放了四个镜像：`bootloader@0x0`、`partition-table@0x8000`、`ota_data_initial@0xf000`、`app@0x20000`。两种升级路径写进发布说明：空板首烧或救砖用完整工厂包；已经跑着 OASIS 的板子，把 `firmware.bin` 复制到 exFAT TF 卡根目录、安全弹出后自动 OTA 升级。

固件三个关键版本的字节数和 MD5 都记在校验表里：栈溢出加固版 1,114,176（`5c87620f...`）→ TCP 全功能版 1,114,480（`626431cf...`）→ EVERY 精确解析版 1,115,248（`415ab289...`），一路可追溯。

## 七、晚上回去要验证什么

固件和上位机都打好了，但**最后一环的真机验证还没做**——等晚上接上设备、升级到 V1.0、用最新上位机跑一遍。清单如下：

1. **OTA 升级**：`firmware.bin` 放 TF 卡根目录、安全弹出，重启后版本号变成 `v4.3.2-http`，卡上文件为 `firmware.applied`。
2. **WiFi 热点**：上电自动出现 `BI4WMS-DAQ-<设备名>`，密码 `Vibration`，15 dBm。
3. **HTTP 下载**：浏览器打开 `http://192.168.4.1/`，能列出文件、能点下载，不重启。
4. **TCP 连上位机**：填 `192.168.4.1:5025`，能看到设备信息、能改参数、能控制蜂鸣器/识别/重启——和串口一致。
5. **TCP 采集**：设 10 秒 / 1000 Hz / 8 通道 2.5 V 采集，看 CDC 日志 `TCP: params t=10.000s f=1000Hz ranges=[1,1,1,1,1,1,1,1]`，确认参数生效、数据正常回传。
6. **板图显示**：连接设备后板卡图片区显示 BI4WMS-DAQ 实物照。

验证结果晚上回填。如果哪一项不符，按手册"常见问题排查"章节对日志定位——每条关键路径都留了诊断输出。

OASIS-ERIS 复刻系列到此收官。*完。*

## 打样支持

这块板子的打样与贴片由 JLCPCB 嘉立创提供支持。如果你也想给自己的项目打样，可以通过这个链接注册 JLCPCB 并下单：[https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS)。

</div>
