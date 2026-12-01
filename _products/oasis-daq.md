---
title: "OASIS 8-Channel IEPE DAQ - DIY Board"
title_zh: "OASIS 八通道 IEPE 采集器 — DIY 板卡"
short_name: "OASIS DAQ"
short_name_zh: "OASIS 采集器"
category: "diy-kit"
category_zh: "DIY 套件"
summary: "A DIY board for the OASIS-ERIS eight-channel IEPE acquisition design: revB silkscreen, JLCPCB-assembled prototype, and an open firmware base. Verification is still in progress; availability and pricing are being finalised."
summary_zh: "基于 OASIS-ERIS 八通道 IEPE 采集设计的 DIY 板卡：revB 丝印、嘉立创贴片样机、开放固件底座。验证仍在进行中，供货与价格确认中。"
featured: true
pinned: true
image: "/assets/images/products/oasis-daq.jpg"
price: "Price on request"
price_zh: "询价"
---

<!-- 页面大标题的中文（放在正文第一行，不会显示） -->
<span data-zh-title="OASIS 八通道 IEPE 采集器 — DIY 板卡" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

## The board

An eight-channel IEPE acquisition board based on the open-source [OASIS](https://gitlab.com/oasis-acquisition) design from TU München, modified into **8Ch-IEPE-DAQ-revB**: common-part power and reference design, interface protection, and its own silkscreen. Revision B was assembled by JLCPCB after a failed hand-soldering attempt on the first version.

![OASIS revB board during power-up checks](/assets/images/oasis/03-power-check.png)

The firmware base is the upstream OASIS ERIS firmware (ESP32-S3 / ESP-IDF). A standalone host executable is also being prepared so it can run without a Python environment.

## Status and what is included

This is a **prototype, not a validated product**: power rails and the flashing path have been checked, and bring-up is documented in the [OASIS series](/oasis-series/). The final bring-up verification is still in progress, so no shipping configuration or packing list is claimed yet. The published information covers the board design and the build process only.

## Pricing, delivery and support

Pricing and the checkout link are being finalised. Until then, use the enquiry button to ask about availability, lead time and shipping destinations. The full build and debugging record is published free in the [three-part OASIS series](/oasis-series/) and on the [project page](/projects/oasis-daq/).

## License

The upstream OASIS project is **CC-BY 4.0** for hardware and **MIT** for software. This derivative keeps the same licences and credits the original authors; see the [project page](/projects/oasis-daq/) for details.

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

## 板卡介绍

基于慕尼黑工业大学开源 [OASIS](https://gitlab.com/oasis-acquisition) 设计的八通道 IEPE 采集板，改造为 **8Ch-IEPE-DAQ-revB**：电源与参考电压改用通用器件、增加接口保护，并换成自己的丝印。第一版手工焊接 ESP32-S3 失败后，第二版交给嘉立创贴片。

![OASIS revB 板上电检查](/assets/images/oasis/03-power-check.png)

固件基于上游 OASIS ERIS 固件（ESP32-S3 / ESP-IDF），同时在做无需 Python 环境的独立上位机可执行文件。

## 状态与包含内容

目前是**原型样机，不是已验证的产品**：各路电源与烧录链路已检查，调试过程见 [OASIS 系列](/oasis-series/)；最后的验证尚未完成，因此不列出任何出货配置或装箱清单。已公开的是板卡设计改造过程与制作记录。

## 价格、交付与支持

价格与结账链接确认中。在此之前，可通过询价按钮咨询供货情况、交期与可配送地区。完整的制作与调试记录已在[三篇 OASIS 系列文章](/oasis-series/)和[项目页](/projects/oasis-daq/)免费公开。

## 许可

上游 OASIS 项目硬件采用 **CC-BY 4.0**，软件采用 **MIT**。本改造版沿用相同许可并署名原作者；详见[项目页](/projects/oasis-daq/)。

</div>
