---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Part 1: Project Overview"
title_zh: "OASIS-ERIS 八通道 IEPE 采集器 · 01 项目介绍"
excerpt: "Why rebuild an open-source IEPE acquisition board: the TUM original, the licence combination, the gaps for real deployments, and the first hand-soldering attempt."
excerpt_zh: "为什么要复刻一块开源 IEPE 采集板：TUM 原项目、许可组合、面向实际使用的不足，以及第一次手工焊接的经历。"
date: 2026-11-01 20:00:00 +0800
categories: [oasis, open-hardware]
tags: [iepe, oasis, esp32-s3, pcb]
permalink: /posts/oasis-01-project-intro/
series: "OASIS-8通道IEPE采集器复刻与改进"
series_no: 1
series_total: 3
---

<span data-zh-title="OASIS-ERIS 八通道 IEPE 采集器 · 01 项目介绍" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ · Replication &amp; Improvement</p>
  <p class="bi-series-nav">Part 1 of 3 · <a href="/oasis-series/">Series index</a> · <a href="/projects/oasis-daq/">Project page</a> · <a href="/posts/oasis-02-revb-preparation/">Next →</a></p>
</div>

> This is Part 1 of the "OASIS-ERIS Eight-Channel IEPE Acquisition Board" series. These three posts document the complete journey of an acquisition board, from topic selection and board revisions to prototyping and debugging. This post covers the project's origins and the ideas behind the modified build; the second covers what happened while finding someone to assemble the board; and the third is the debugging log after getting the boards in hand.

Recently I came across an open-source acquisition system project called **OASIS**.

OASIS stands for *Open Acquisition System for IEPE Sensors*, that is, "an open-source acquisition system for IEPE sensors." It was developed by the Chair of Applied Mechanics at the Technical University of Munich (TUM) (D. J. Rixen's team, with Oliver M. Zobel as first author of the paper), with the code and design files hosted on GitLab (gitlab.com/oasis-acquisition). The hardware is licensed under CC-BY 4.0 and the software under MIT—this combination of licenses is key: the hardware can be modified for commercial use with attribution, and the software can be integrated into closed-source products, leaving plenty of room for derivative works.

Its starting point is clear: commercial modal testing DAQs are expensive, so teachers and students can only share a limited number of channels. In teaching settings (dozens of people running experiments at the same time) or high-risk settings (drones, race cars, test benches that can damage hardware), low-cost acquisition boards that can be freely copied are actually more valuable—if one breaks, no big deal, and every student can have their own.

The board connects to IEPE-interface sensors for vibration, sound, and so on, capturing the raw vibration or abnormal-noise data of a device, then saving it or streaming it in real time to a platform for analysis. My own work involves building hardware for related monitoring systems, so when I saw this project, some ideas for optimization naturally came to mind.

## Shortcomings of the Original Project

The project's hardware is mainly geared toward experimental research. For real industrial or commercial applications, there is still room to optimize reliability, stability, and the hardware design. This isn't to say it's poorly made—it was positioned as a research tool from the start; it just doesn't fully overlap with the scenario I want to use it in.

## Directions for Optimization

For the original project, I mainly wanted to do two things:

**First, optimize the hardware design.** Adjust the design of the power supply and reference voltage chips, switch to more commonly used chips, add interface protection, and so on. Research projects often use specific components that are hard to source for mass production and repair; switching to common parts makes later maintenance much easier.

**Second, make the software easier to use.** The official software is inconvenient to use and rather cumbersome to install. I used AI assistance to generate an executable file that users can run with a double-click, without having to set up a Python environment. This part has already reached a milestone, and I'll write a separate post about it later.

## Current Status of the Project

The first version of the hardware design is essentially complete. I plan to make 2–3 boards first and debug the PCBA. Later I'll consider designing and making a 3D-printed enclosure.

In the image below, the modified version is on the left and the official OASIS-ERIS is on the right. You can see that the overall layout follows the same lineage, but the power supply, reference, and interface sections have all been changed, and the silkscreen has been swapped for my own markings.

![The optimized version on the left, the official OASIS-ERIS on the right](/assets/images/oasis/01-board-compare.jpeg)

After getting the first version of the board, I first placed the resistors and capacitors, planning to solder the chips and other large components myself.

![The first-version board with the SMD resistors and capacitors placed](/assets/images/oasis/01-first-pcb.jpeg)

As it turned out, I ran into trouble soldering the ESP32-S3 chip, and both the chip and the PCB ended up ruined.

![Failed hand soldering of the ESP32-S3](/assets/images/oasis/01-esp32-fail.jpeg)

Hand soldering a QFN-packaged ESP32-S3 is genuinely difficult—the pads are on the underside of the chip, and without a hot air gun and stencil it's hard to ensure every solder joint is reliable. The lesson from this step: either use a stencil and hot air gun, or just hand it off to an assembly house.

So I'm planning to start over—the next version has to get the ESP32-S3 chip soldered properly. Since hand soldering is difficult, I'll find a professional assembly service—and that's the start of the story in Part 2.

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">第 1 篇 / 共 3 篇 · <a href="/oasis-series/">系列目录</a> · <a href="/projects/oasis-daq/">项目页</a> · <a href="/posts/oasis-02-revb-preparation/">下一篇 →</a></p>
</div>

> 这是「OASIS-ERIS 八通道 IEPE 采集器」系列的第 1 篇。三篇记录一块采集板从选题、改版、打样到调试的完整过程：本篇讲项目缘起和改造思路，第二篇讲找人贴片过程中发生的一些事，第三篇是拿到板子之后的调试记录。

最近看到一个开源的采集系统项目，叫 **OASIS**。

OASIS 的全称是 *Open Acquisition System for IEPE Sensors*，即「面向 IEPE 传感器的开源采集系统」。它由慕尼黑工业大学（TUM）应用力学教研室（D. J. Rixen 团队，论文一作 Oliver M. Zobel）开发，代码与设计文件托管在 GitLab（gitlab.com/oasis-acquisition）。硬件采用 CC-BY 4.0 许可，软件采用 MIT 许可——这两个许可证组合很关键：硬件可以署名后商用改造，软件可以闭源集成，给二次开发留了很大的空间。

它的出发点很明确：商用模态测试 DAQ 价格昂贵，师生只能共用有限的通道。而在教学场景（几十人同时做实验）或者高风险场景（无人机、赛车、可能损坏硬件的试验台）里，低成本、可随意复制的采集板反而更有价值——坏了不心疼，学生可以人手一块。

采集器连接的是 IEPE 接口的振动、声音等传感器，采集设备的振动或异响原始数据，保存下来或者实时传输到平台做分析。我本身的工作就是做相关监控系统硬件的，所以看到这个项目时，很自然地冒出了一些优化的想法。

## 原项目不足

项目硬件主要偏向实验研究。如果面向实际工业或者商业应用，可靠性、稳定性和硬件设计还有优化空间。这不是说它做得不好——它的定位本来就是研究工具，只是和我想用的场景不完全重合。

## 优化方向

针对原项目，我主要想做两件事：

**一是优化硬件设计。** 调整电源和参考电压芯片的设计，改用更常用的芯片，增加接口保护等等。研究项目常用一些特定器件，量产和维修时不好买；改成通用料，后续维护会轻松很多。

**二是把软件做得更好用。** 官方的软件使用起来不方便，安装比较繁琐。我利用 AI 协助生成了可执行文件，用户可以直接双击运行，不用再配 Python 环境。这部分已经有阶段性成果，后面会单独写一篇。

## 项目当前状态

当前第一版硬件设计基本完成，计划先做 2–3 片，PCBA 调试。后面会考虑 3D 打印外壳设计制作。

下图左边是调整修改后的版本，右边是官方的 OASIS-ERIS。可以看到整体布局一脉相承，但电源、参考和接口部分都做了改动，丝印也换成了自己的标识。

![左为优化版，右为官方 OASIS-ERIS](/assets/images/oasis/01-board-compare.jpeg)

第一版电路板到手后，我先贴了阻容，准备自己焊接芯片等大元器件。

![第一版电路板，贴片阻容完成](/assets/images/oasis/01-first-pcb.jpeg)

结果 ESP32-S3 芯片焊接遇到了麻烦，芯片和 PCB 直接都焊废了。

![ESP32-S3 手工焊接失败](/assets/images/oasis/01-esp32-fail.jpeg)

手工焊接 QFN 封装的 ESP32-S3 确实有难度——焊盘在芯片底部，没有热风枪和钢网很难保证每个焊点都可靠。这一步的教训是：要么上钢网和热风枪，要么直接交给贴片厂。

所以准备重新来，下一版必须把 ESP32-S3 这个芯片焊接好。手工焊接有困难，那就找专业贴片——这也是第二篇故事的开始。

</div>
