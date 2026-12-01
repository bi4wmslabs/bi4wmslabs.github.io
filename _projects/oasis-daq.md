---
title: "OASIS - 8-Channel IEPE DAQ (Replication & Improvement)"
title_zh: "OASIS 八通道 IEPE 采集器（复刻与改进）"
short_name: "OASIS"
short_name_zh: "OASIS 采集器"
category: "Open Hardware"
category_zh: "开源硬件"
date: 2026-11-30
featured: true
pinned: true
image: "/assets/images/projects/oasis-daq.jpg"
excerpt: "A locally modified build of the open-source OASIS-ERIS eight-channel IEPE acquisition board: common-part power and reference design, JLCPCB assembly, and a host tool that runs without a Python setup."
excerpt_zh: "基于开源 OASIS-ERIS 八通道 IEPE 采集板的本地改造：通用电源与参考设计、嘉立创贴片，以及无需 Python 环境即可运行的上位机。"
---

<!-- 页面大标题的中文（放在正文第一行，不会显示） -->
<span data-zh-title="OASIS 八通道 IEPE 采集器（复刻与改进）" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

## Overview

**OASIS** (*Open Acquisition System for IEPE Sensors*) is an open-source eight-channel IEPE acquisition system developed at the Institute of Applied Mechanics, TU München (D. J. Rixen group; paper first author Oliver M. Zobel). It was created for teaching and research where commercial modal-testing DAQs are too expensive to give every student a unit. Hardware is **CC-BY 4.0** and software is **MIT** — a combination that permits attributed commercial modification and closed-source integration.

This project is a **replication and improvement** of that design, published as a three-part build log in the [OASIS series](/oasis-series/).

![OASIS revB board during power-up checks](/assets/images/oasis/03-power-check.png)

## What is being changed

- **Hardware:** power and reference-voltage chips replaced with more common parts, interface protection added, and the board reworked into a derivative named **8Ch-IEPE-DAQ-revB** with its own silkscreen.
- **Software:** a standalone host executable was generated with AI assistance, so users can double-click and run it without installing a Python environment. This part has an initial result and will be documented separately.
- **Assembly:** the first version was hand-soldered; the ESP32-S3 QFN failed, so revision B moved to professional SMT assembly with JLCPCB sponsorship.

## Current status

Revision B has arrived. Power rails measure correctly, and WLED flashing confirms the USB download path, flash write and Wi-Fi radio are healthy. The official OASIS firmware flashes successfully, but the host cannot connect — the console stops during ESP-IDF system initialisation. Source-level tracing points to the SD card being required at boot with an **exFAT** file system; the diagnostic is emitted before USB CDC is available and is silently dropped. The card has been reformatted to exFAT; verification is still in progress and will be reported in a follow-up.

2–3 prototype boards were planned for the first revision. A 3D-printed enclosure is a later step.

## Series

1. [Project Overview](/posts/oasis-01-project-intro/) — origin, licence, and the two improvement directions. · 2026-11-01
2. [Preparing Revision B](/posts/oasis-02-revb-preparation/) — sponsorship, a reply from the author, budget trade-offs, and samples. · 2026-11-18
3. [Bring-up and Debugging](/posts/oasis-03-bring-up-debugging/) — power-up, flashing, the silent console, and the exFAT discovery. · 2026-11-30

Original project: [gitlab.com/oasis-acquisition](https://gitlab.com/oasis-acquisition). This is an independent derivative; it is not affiliated with or endorsed by the original authors.

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

## 概述

**OASIS**（*Open Acquisition System for IEPE Sensors*，面向 IEPE 传感器的开源采集系统）是慕尼黑工业大学应用力学教研室（D. J. Rixen 团队，论文一作 Oliver M. Zobel）开发的开源八通道 IEPE 采集系统。它的出发点很明确：商用模态测试 DAQ 太贵，教学和高风险试验场景需要能随便复制、坏了不心疼的采集板。硬件采用 **CC-BY 4.0**，软件采用 **MIT**——可以署名后商用改造，也可以闭源集成。

本项目是在这个设计上做**复刻与改进**，完整过程整理成三篇 [OASIS 系列](/oasis-series/)。

![OASIS revB 板上电检查](/assets/images/oasis/03-power-check.png)

## 改造方向

- **硬件**：调整电源与参考电压芯片，改用更通用的器件，增加接口保护；重新设计为 **8Ch-IEPE-DAQ-revB**，丝印也换成自己的标识。
- **软件**：借助 AI 生成了可执行文件，双击即可运行上位机，不用再配 Python 环境。这部分已有阶段性成果，后面单独写一篇。
- **贴片**：第一版手工焊接，ESP32-S3 的 QFN 封装翻车；第二版改由嘉立创赞助贴片。

## 当前状态

第二版已到手：各路供电电压正常，用 WLED 验证过 USB 下载、Flash 写入和 Wi-Fi 射频都正常。烧录官方 OASIS 固件显示成功，但上位机连不上，串口日志停在 ESP-IDF 系统初始化阶段。源码级排查指向 SD 卡必须在启动时存在且为 **exFAT** 格式；这条报错在 USB CDC 初始化之前就发出，因此被静默丢弃，主机根本看不到。TF 卡已格式化为 exFAT，验证仍在进行中，后续会补上结论。

第一版计划先做 2–3 片 PCBA 调试，3D 打印外壳是后面的步骤。

## 系列文章

1. [项目介绍](/posts/oasis-01-project-intro/) —— 项目缘起、许可与两个改进方向。 · 2026-11-01
2. [第二版准备中](/posts/oasis-02-revb-preparation/) —— 赞助、作者回信、预算取舍与样片。 · 2026-11-18
3. [调试过程](/posts/oasis-03-bring-up-debugging/) —— 上电、烧录、串口静默与 exFAT 的发现。 · 2026-11-30

原项目：[gitlab.com/oasis-acquisition](https://gitlab.com/oasis-acquisition)。本项目是独立改造版本，与原作者无隶属或背书关系。

</div>
