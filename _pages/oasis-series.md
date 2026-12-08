---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Replication & Improvement"
title_zh: "OASIS-8通道IEPE采集器复刻与改进"
permalink: /oasis-series/
layout: single
---

<span data-zh-title="OASIS-8通道IEPE采集器复刻与改进" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ</p>
  <p class="bi-series-nav">Replication &amp; improvement · 6 parts · Part 1 published 2026-11-01 · <a href="/projects/oasis-daq/">Project page</a></p>
</div>

![OASIS eight-channel IEPE DAQ revB during power-up checks](/assets/images/oasis/03-power-check.png)

This series follows one board from an open-source design to a modified, locally assembled build: why the project was chosen, what happened while preparing revision B, what the bring-up looked like, how the first functional checks went, and how Wi-Fi, HTTP and TCP were debugged into a V1.0 release. It is written as a work log.

1. **[Project Overview](/posts/oasis-01-project-intro/)** — the TUM original, its CC-BY 4.0 / MIT licences, the two directions for improvement, and a failed hand-soldering attempt. · 2026-11-01
2. **[Preparing Revision B](/posts/oasis-02-revb-preparation/)** — a JLCPCB sponsorship, a reply from Oliver Zobel, hard budget choices, a footprint mismatch, and an AD7606C-18 sample. · 2026-11-18
3. **[Bring-up and Debugging](/posts/oasis-03-bring-up-debugging/)** — power checks, WLED as a flashing smoke test, a silent USB-CDC console, and an exFAT requirement whose error message never reaches the host. · 2026-11-30 · *verification continued in part 4*
4. **[Connection Restored and Function Checks](/posts/oasis-04-connection-verification/)** — exFAT verified, eight-channel acquisition and USB mass storage working, board renamed to `BI4WMS-DAQ`, and a Wi-Fi log that disagrees with the visible hotspot list. · 2026-12-02
5. **[From Missing Hotspot to HTTP Download, and a TCP Failure](/posts/oasis-05-wifi-http-to-tcp/)** — rewriting Wi-Fi the WLED way, fixing an HTTP stack-overflow reboot, four screenshots proving HTTP download, and a TCP acquisition failure. · 2026-12-08
6. **[Wi-Fi as a Second Serial Port, and the V1.0 Release](/posts/oasis-06-tcp-and-v1-release/)** — TCP fully reusing the serial command handler, exact EVERY parameter parsing, the real board photo, and the V1.0 firmware and host release. · 2026-12-08

The original project is [OASIS](https://gitlab.com/oasis-acquisition), *Open Acquisition System for IEPE Sensors*, from the Institute of Applied Mechanics at TU München (D. J. Rixen group; first author Oliver M. Zobel). Hardware is CC-BY 4.0 and software is MIT.

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">复刻与改进记录 · 共 6 篇 · 首篇发布于 2026-11-01 · <a href="/projects/oasis-daq/">项目页</a></p>
</div>

![OASIS 八通道 IEPE 采集器 revB 上电检查](/assets/images/oasis/03-power-check.png)

这个系列记录一块采集板从开源设计到本地改造、贴片组装的全过程：为什么选这个项目、第二版准备期间发生了什么、拿到板子后的调试经过、第一轮功能验证，以及 WiFi、HTTP、TCP 一步步调试到 V1.0 发布的过程。它是一份工作日志。

1. **[项目介绍](/posts/oasis-01-project-intro/)** —— TUM 原项目、CC-BY 4.0 / MIT 许可组合、两个改进方向，以及一次手工焊接翻车。 · 2026-11-01
2. **[第二版准备中](/posts/oasis-02-revb-preparation/)** —— 嘉立创赞助、Oliver Zobel 的回信、预算取舍、封装不匹配，以及一片 AD7606C-18 样片。 · 2026-11-18
3. **[调试过程](/posts/oasis-03-bring-up-debugging/)** —— 电压检查、用 WLED 验证烧录链路、USB 串口静默，以及一条始终没送到主机的 exFAT 报错。 · 2026-11-30 · *验证在第 4 篇继续*
4. **[连接恢复与功能验证](/posts/oasis-04-connection-verification/)** —— exFAT 验证通过、八通道采集与 U 盘落盘正常、板名改为 `BI4WMS-DAQ`，以及 Wi-Fi 日志与热点列表不一致。 · 2026-12-02
5. **[从找不到热点到 HTTP 下载成功，再到 TCP 采集失败](/posts/oasis-05-wifi-http-to-tcp/)** —— 参照 WLED 重写 WiFi、修复 HTTP 栈溢出重启、四张图证明下载可用，以及随后浮出的 TCP 采集失败。 · 2026-12-08
6. **[把 WiFi 变成第二根串口，V1.0 固件与上位机发布](/posts/oasis-06-tcp-and-v1-release/)** —— TCP 完整复用串口命令处理器、EVERY 参数精确解析、换上真实电路板照片，以及 V1.0 固件与上位机发布。 · 2026-12-08

原项目是慕尼黑工业大学应用力学教研室（D. J. Rixen 团队，论文一作 Oliver M. Zobel）的 [OASIS](https://gitlab.com/oasis-acquisition)（*Open Acquisition System for IEPE Sensors*）。硬件采用 CC-BY 4.0，软件采用 MIT 许可。

</div>
