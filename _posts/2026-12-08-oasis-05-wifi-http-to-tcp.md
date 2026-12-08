---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Part 5: From Missing Hotspot to HTTP Download, and a TCP Failure"
title_zh: "OASIS-ERIS 八通道 IEPE 采集器 · 05 从找不到热点到 HTTP 下载成功，再到 TCP 采集失败"
excerpt: "The Wi-Fi hotspot that refused to appear, the HTTP server that rebooted the board on every browser visit, four screenshots that finally proved HTTP download worked — and the TCP acquisition failure that surfaced next."
excerpt_zh: "找不到的热点、浏览器一访问就重启的 HTTP 服务、终于证明下载可用的四张截图，以及随后浮出的 TCP 采集失败。"
date: 2026-12-08 09:00:00 +0800
categories: [oasis, debugging]
tags: [iepe, oasis, exfat, wifi, http, tcp, oasis-eris]
permalink: /posts/oasis-05-wifi-http-to-tcp/
series: "OASIS-8通道IEPE采集器复刻与改进"
series_no: 5
series_total: 6
---

<span data-zh-title="OASIS-ERIS 八通道 IEPE 采集器 · 05 从找不到热点到 HTTP 下载成功，再到 TCP 采集失败" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ · Replication &amp; Improvement</p>
  <p class="bi-series-nav">Part 5 of 6 · <a href="/posts/oasis-04-connection-verification/">← Previous</a> · <a href="/oasis-series/">Series index</a> · <a href="/projects/oasis-daq/">Project page</a></p>
</div>

> Part 4 ended at an awkward place: after switching the TF card to exFAT, USB-CDC worked and acquisition, USB storage and board renaming all passed — but Wi-Fi was still the loose end. The boot log said Wi-Fi was on, yet no hotspot appeared. This part closes that gap, hits a "browser visit reboots the board" trap along the way, and finally proves HTTP download with four screenshots. Then, just as things settled, a new problem appeared: TCP acquisition from the host failed.

This is a chronological debugging record. Every on-site screenshot is kept with its caption — evidence, not illustration.

## 1. The First Suspect: NVS Residue Left by WLED

The natural first suspicion: I had flashed WLED onto this board earlier to verify the hardware, and WLED writes Wi-Fi configuration into NVS. After flashing the official firmware over it, could leftover NVS state have turned Wi-Fi off?

The official source did contain a suspicious detail: the AP SSID is built by `RebuildApSsid()` as `OASIS-ERIS v.1.0 - <device name>`, with `UNSET` when no name is set, and startup reads a Wi-Fi on/off flag from NVS — on a board that once ran WLED, that state was unknown.

So I changed two things: the SSID prefix became my own `BI4WMS-DAQ-`, keyed by device name so multiple boards would not collide; and Wi-Fi became on by default, stored under a brand-new NVS key `wifi2` to bypass the stale `wifi=0`. Power was set to medium, not maximum.

## 2. Two Builds, Dozens of Reboots, One Hotspot

That did not fix it. I flashed both custom builds and, across two versions and dozens of power cycles, each hotspot appeared exactly once — one of those times it disappeared again right after I connected.

The decisive control experiment: I flashed the stock official firmware with the official factory tool, and the hotspot was still almost impossible to find. But flashing WLED produced `WLED-AP` reliably every single time. The board carries an ESP32-S3FN8; if the RF or power supply were bad, WLED could not be this stable.

The conclusion was clear: the hardware was fine, the problem was in the official firmware's Wi-Fi initialization. Since no reliable cause could be found in that code, I rewrote the whole section following WLED's stable approach, as requested.

## 3. Rewriting Wi-Fi Initialization the WLED Way

The rewrite targeted the root cause — an unstable initialization flow:

- **Persistent netif and driver** — no repeated create/destroy, avoiding a state machine that gets confused after many reboots.
- **Power saving off** — `esp_wifi_set_ps(WIFI_PS_NONE)`; in SoftAP mode, power-save policies tend to starve beacons.
- **Medium power** — `esp_wifi_set_max_tx_power(60)`, i.e. 15 dBm, not maximum.
- **IDF NVS storage off** — `cfg.nvs_enable = 0`; I manage the on/off state myself, cutting off WLED residue entirely.
- **Explicit DHCP** — the AP service is started manually instead of relying on default timing.
- **Startup read-back** — SSID / channel / power / MAC and TX power are logged so the result can be checked directly.

The rewrite was based on the previous build that already had the HTTP file server, so Wi-Fi and HTTP were one line of changes. After recompiling and flashing, the hotspot finally came up reliably. Here is the boot log:

![Serial log: WiFi AP verify, AP started, TCP server 5025, HTTP server, Finished booting](/assets/images/oasis/05-wifi-ap-started.png)

Figure 1. Serial log with WiFi AP verify, AP started, TCP server 5025, HTTP server, Finished booting.

The key lines read:

```
[OASIS] WiFi AP verify: SSID='BI4WMS-DAQ-NO.1', ch=1, auth=4
[OASIS] WiFi AP MAC: 90:DA:72:66:43:F1
[OASIS] WiFi TX power: 60 (x0.25dBm)
[OASIS] WiFi AP started. IP: 192.168.4.1
[OASIS] TCP Server listening on port 5025
[OASIS] HTTP file server listening on http://192.168.4.1/
[OASIS] Finished booting.
```

The SSID became `BI4WMS-DAQ-NO.1` from the device name, power was 60 (15 dBm), and all three services — AP, TCP and HTTP — were up. This time it was really running.

## 4. Hotspot Connects, Ping Works, Browser Visit Reboots the Board

Just as I thought it was done, a new trap appeared: the hotspot connected, ping worked, the board booted normally — but typing `192.168.4.1` into a browser rebooted it immediately.

The reasoning was direct: ping stayed healthy, so Wi-Fi and the TCP/IP stack were fine; a browser visit rebooted it, so the crash had to be inside HTTP request handling. Looking through `oasis_http.ipp`, several high-risk factors stacked up:

- the HTTP task stack was only **8192 bytes**;
- `HttpHandleClient` put a 2048-byte request buffer on the stack, plus a 4096-byte transmit buffer on the send path;
- `HttpFormatSize` used floating-point `snprintf` — newlib float formatting is extremely stack-hungry on ESP32;
- plus `std::string` concatenation.

Listing the directory in a single task could easily push peak stack usage beyond 8 KB. With `CANARY=y` in sdkconfig, a stack overflow means an immediate panic reboot — exactly matching "browser visit reboots the board".

So I hardened it: HTTP task stack **8 KB → 20 KB**; request and transmit buffers moved off the stack into static storage (safe for a single serial task); file sizes formatted with integer math instead of float; `snprintf` return values clamped in `HttpSendHeader` to prevent a potential overrun; and diagnostic logs added (`HTTP request:` / `build index` / `index built` / `index sent`) to pinpoint the exact step next time.

That build was 1,114,176 bytes, MD5 `5c87620f...`. Before flashing it was still a theoretical fix, unverified on hardware — the diagnostic logs were there precisely so verification would be unambiguous.

## 5. Four Screenshots This Morning: HTTP Download Finally Works

The four screenshots reported this morning settled every inference above at once.

First the overall scene: the hotspot list shows `BI4WMS-DAQ-NO.1`, the browser at `192.168.4.1` lists files from the TF card root, and on the left the host connects over COM17 serial and reads device information.

![Hotspot BI4WMS-DAQ-NO.1, browser file list and host serial connection together](/assets/images/oasis/05-http-browser.png)

Figure 2. Hotspot BI4WMS-DAQ-NO.1, browser file list and host serial connection on one screen.

In Figure 2 the browser lists 9 files, 1.1 MB total, including `OASIS.ID`, `firmware.applied.bin`, `man_Sample_0.OASISraw/.OASISmeta` and `123.h5`, each with a Download link. The HTTP file server genuinely worked.

Then the serial-side evidence:

![Serial log: HTTP request GET /, index built, index sent, then Finished booting](/assets/images/oasis/05-http-log.png)

Figure 3. Serial log showing HTTP request GET /, index built, index sent, then Finished booting.

In Figure 3 the diagnostic logs appear in the expected order:

```
[OASIS] HTTP request: GET /
[OASIS] HTTP: build index (mount SD)...
[OASIS] HTTP: index built, sending.
[OASIS] HTTP: index sent.
[OASIS] Finished booting.
```

`index sent` was followed by a healthy board and page — no more reboot. The stack-overflow trap was confirmed fixed. At this point the two problems that had haunted me for days — Wi-Fi hotspot and HTTP download — were both closed.

## 6. But TCP Acquisition from the Host Failed

No sooner had I relaxed than the fourth screenshot put a new problem on the table.

![Host in TCP mode reports Acquisition failed while the serial console writes ADC registers normally](/assets/images/oasis/05-tcp-fail.png)

Figure 4. Host in TCP mode reports Acquisition failed while the serial console writes ADC registers normally.

Figure 4 contains a striking contradiction: the host log shows it sent the acquisition command

```
Sent ACQ:SAMPLE:EVERY:10000.0,1000.0,1,1,1,1,1,1,1,1
[GUI] Acquisition failed.
```

yet the serial console shows ADC registers being written successfully — sample rate 1000, range 0x03, oversampling x1 all went in. So the pre-acquisition parameter setup ran, but the acquisition command itself was not recognized.

Reading the source again exposed two causes:

1. **Official TCP only accepts three commands.** `HandleTcpClient()` in `oasis_network_runtime.ipp` hard-codes `*IDN?`, `CONF:SPARAM?` and `ACQ:SAMPLE?`; everything else returns `ERR: Unknown command`. The serial handler `HandleSerialCommand()` supports about twenty — device info, parameter reads/writes, voltage range, oversampling, buzzer, identify, reboot, Wi-Fi on/off, file deletion, SCPI frames. The site's "In development: TCP over Wi-Fi" note was literal: the main acquisition path worked, device management did not.
2. **`ACQ:SAMPLE:EVERY:` does not exist anywhere in the firmware source.** In other words, the host/API version is newer than the firmware and the protocol has evolved. The ADC register writes in the screenshot were only setup steps, not proof that the acquisition command was recognized.

So Part 5 stops here: Wi-Fi and HTTP are working, and the cause of the TCP acquisition failure is pinned down. How TCP becomes fully equivalent to serial, how the 10-second / 1000 Hz settings actually take effect, how the host gets my own board photo, and how everything is packaged as a V1.0 release — that is Part 6.

*To be continued in Part 6.*

## Prototyping Support

This board was prototyped and assembled with support from JLCPCB. If you also want to prototype your own project, register through [https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS).

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">第 5 篇 / 共 6 篇 · <a href="/posts/oasis-04-connection-verification/">← 上一篇</a> · <a href="/oasis-series/">系列目录</a> · <a href="/projects/oasis-daq/">项目页</a></p>
</div>

> 上一篇（记录四）停在一个尴尬的地方：TF 卡改成 exFAT 后，USB-CDC 通了，采集、U 盘、改名都正常，唯独 WiFi——串口日志明明打印"WiFi 已开启"，电脑和手机就是搜不到热点。这一篇把这个尾巴收掉。中间又踩了一个"浏览器一访问就重启"的坑，最后终于在早上用四张图确认 HTTP 下载正常。但刚松一口气，新的问题又冒出来：TCP 连上上位机后，采集失败了。

这篇按时间顺序还原，每一张现场图都保留，做到有图有真相。

## 一、热点的第一个疑点：WLED 留下的 NVS 残留

最开始的怀疑很自然：这块板子我先用 WLED 烧录验证过硬件，WLED 会把 WiFi 配置写进 NVS。后来直接覆盖烧了官方固件，会不会是 NVS 里的残留状态把 WiFi 关掉了？

翻官方源码，确实有个可疑点：热点名字由 `RebuildApSsid()` 拼出来，格式是 `OASIS-ERIS v.1.0 - <设备名>`，设备名没设就是 `UNSET`。而且启动时会读 NVS 里的 WiFi 开关——烧过 WLED 的板子这里状态不明。

于是做了两处改动：SSID 前缀换成自己的 `BI4WMS-DAQ-`，并且按设备名区分（多块板不会撞名）；WiFi 改成默认开启，同时换一个全新的 NVS 键 `wifi2` 来存开关，绕开历史遗留的 `wifi=0`。改成中等功率，不用最大功率。

## 二、两个版本反复升级，热点只出现过一次

改完烧上去，问题没解决。两个版本来回 OTA 升级、反复断电重启几十次，电脑无线列表里只各看到过一次热点，其中一次连上后还自己消失了。

关键对照实验来了：我用官方工厂烧录工具烧回官方原始固件，一样极难出现热点；但我直接烧 WLED，热点 `WLED-AP` 每次都稳定出现。板子贴的是 ESP32-S3FN8，射频和供电如果是坏的，WLED 不可能这么稳。

结论很清楚：硬件底子没问题，问题在官方固件的 WiFi 初始化流程。既然官方代码里找不到可靠的原因，就按用户的要求，参照 WLED 的稳定做法把这部分整个重写。

## 三、参照 WLED 重写 WiFi 初始化

重写针对的是"初始化流程不稳"这个病根，具体做了几件事：

- **netif 和 driver 常驻**：不再反复创建/销毁，避免状态机在多次重启后错乱。
- **关掉省电**：`esp_wifi_set_ps(WIFI_PS_NONE)`，SoftAP 模式下省电策略容易让 beacon 断流。
- **中等功率**：`esp_wifi_set_max_tx_power(60)`，也就是 15 dBm，不用最大功率。
- **关掉 IDF 自带的 NVS 存取**：`cfg.nvs_enable = 0`，自己管开关状态，彻底甩掉 WLED 残留的干扰。
- **显式配置 DHCP**：AP 起来后手动拉起 DHCP 服务，不依赖默认时机。
- **加启动回读验证**：打印 SSID / 信道 / 功率 / MAC，以及 TX power，启动后能直接核对。

重写基于的正是上一篇加了 HTTP 文件服务器的版本，所以 WiFi 和 HTTP 是一条线上的改动。重新编译烧录后，热点终于能稳定出现了。来看现场日志：

![串口日志：WiFi AP verify、AP started、TCP server 5025、HTTP 服务器监听、Finished booting](/assets/images/oasis/05-wifi-ap-started.png)

图 1：串口日志，可见 WiFi AP verify、AP started、TCP server 5025、HTTP 服务器监听、Finished booting。

图 1 里能读到关键信息：

```
[OASIS] WiFi AP verify: SSID='BI4WMS-DAQ-NO.1', ch=1, auth=4
[OASIS] WiFi AP MAC: 90:DA:72:66:43:F1
[OASIS] WiFi TX power: 60 (x0.25dBm)
[OASIS] WiFi AP started. IP: 192.168.4.1
[OASIS] TCP Server listening on port 5025
[OASIS] HTTP file server listening on http://192.168.4.1/
[OASIS] Finished booting.
```

SSID 按设备名拼成了 `BI4WMS-DAQ-NO.1`，功率 60（15 dBm），AP、TCP、HTTP 三个服务全部就位。这次是真的起来了。

## 四、热点能连、ping 正常，但浏览器一访问就重启

以为可以收工的时候，新坑来了：热点能连、能 ping 通，设备也正常启动，但只要在浏览器里输入 `192.168.4.1`，设备立刻重启。

排查思路很直接：ping 一直正常，说明 WiFi 和 TCP/IP 栈没问题；一访问就重启，崩溃点一定在 HTTP 请求处理内部。翻 `oasis_http.ipp`，看到几个高危点叠在一起：

- HTTP 任务栈只有 **8192 字节**；
- `HttpHandleClient` 在栈上放了 2048 字节请求缓冲，发送路径还有 4096 字节缓冲；
- `HttpFormatSize` 用了浮点 `snprintf`——newlib 的浮点格式化在 ESP32 上非常吃栈；
- 再加 `std::string` 拼接。

单任务列目录时峰值栈轻松越过 8 KB。而 sdkconfig 里 `CANARY=y`，栈一溢出就是 panic reboot——和"一访问就重启"完全吻合。

于是做了针对性加固：HTTP 任务栈 **8 KB → 20 KB**；请求缓冲和发送缓冲移出栈、放到静态区（单任务串行处理，安全）；文件大小显示改成整数运算、去掉浮点；`HttpSendHeader` 里 `snprintf` 返回值做 clamp，防止潜在越界；同时加了 `HTTP request:` / `build index` / `index built` / `index sent` 这样的诊断日志，方便下一次定位到具体步骤。

这一版固件 1,114,176 字节，MD5 `5c87620f...`。烧上去之前它还是"推断修复"，没有真机验证——诊断日志就是为验证准备的。

## 五、早上的四张图：HTTP 下载终于成了

今天早上反馈的四张图，把上面所有推断一次性做实了。

先看整体现场：热点列表里出现了 `BI4WMS-DAQ-NO.1`，浏览器打开 `192.168.4.1` 直接列出 TF 卡根目录文件，左侧上位机用 COM17 串口连着、读到了设备信息。

![热点 BI4WMS-DAQ-NO.1、浏览器文件列表、上位机串口连接同屏](/assets/images/oasis/05-http-browser.png)

图 2：热点 BI4WMS-DAQ-NO.1、浏览器文件列表、上位机串口连接同屏。

图 2 里浏览器列出了 9 个文件、共 1.1 MB，包括 `OASIS.ID`、`firmware.applied.bin`、`man_Sample_0.OASISraw/.OASISmeta`、`123.h5` 等，每个文件右侧都有"下载"链接。HTTP 文件服务器真的能用了。

再看串口侧的证据：

![串口日志：HTTP request GET /、index built、index sent，随后 Finished booting](/assets/images/oasis/05-http-log.png)

图 3：串口日志，可见 HTTP request GET /、index built、index sent，随后 Finished booting。

图 3 里诊断日志按预期依次出现：

```
[OASIS] HTTP request: GET /
[OASIS] HTTP: build index (mount SD)...
[OASIS] HTTP: index built, sending.
[OASIS] HTTP: index sent.
[OASIS] Finished booting.
```

`index sent` 之后设备和页面都正常，没有再重启——栈溢出的坑确认填上了。到这里，WiFi 热点、HTTP 下载这两个折磨了好几天的问题，全部闭环。

## 六、但 TCP 连上位机，采集失败了

刚松一口气，第四张图又把新问题摆到台面上。

![上位机 TCP 模式采集失败，串口却在正常写 ADC 寄存器](/assets/images/oasis/05-tcp-fail.png)

图 4：上位机 TCP 模式报 Acquisition failed，串口却在正常写 ADC 寄存器。

图 4 有个很刺眼的矛盾：上位机日志显示发了采集命令

```
Sent ACQ:SAMPLE:EVERY:10000.0,1000.0,1,1,1,1,1,1,1,1
[GUI] Acquisition failed.
```

但旁边的串口日志显示 ADC 寄存器一路写入成功——采样率 1000、量程 0x03、过采样 x1 全都写进去了。这说明"采集前的参数配置"执行了，但"采集命令本身"没被识别。

回头精读源码，两个原因浮出水面：

1. **官方 TCP 只认 3 条命令**。`oasis_network_runtime.ipp` 的 `HandleTcpClient()` 里硬编码了 `*IDN?`、`CONF:SPARAM?`、`ACQ:SAMPLE?`，其余一律回 `ERR: Unknown command`。而串口处理器 `HandleSerialCommand()` 支持约 20 条——设备信息、参数读写、电压量程、过采样、蜂鸣器、识别、重启、WiFi 开关、删文件、SCPI 帧协议。官网那句 "In development: TCP over Wi-Fi" 不是装饰，TCP 采集主链路打通了，设备管理根本没做。
2. **`ACQ:SAMPLE:EVERY:` 这条命令在所有固件源码里都不存在**。也就是说，上位机/API 的版本比固件新，协议升级过。图里 ADC 寄存器写入成功只是采集前的配置步骤，不代表采集命令被识别。

所以这一篇停在这里：WiFi 和 HTTP 都通了，TCP 采集失败的原因也定位清楚了。怎么把 TCP 补成"和串口一模一样"、让界面设的 10 秒 / 1000 Hz 真正生效、顺带给上位机换上自己的电路板、最后打成 V1.0 发布——那是下一篇的事。

*未完，见下篇。*

## 打样支持

这块板子的打样与贴片由 JLCPCB 嘉立创提供支持。如果你也想给自己的项目打样，可以通过这个链接注册 JLCPCB 并下单：[https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS)。

</div>
