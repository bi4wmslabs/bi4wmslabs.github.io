---
title: "OASIS-ERIS 8-Channel IEPE DAQ - Part 2: Preparing Revision B"
title_zh: "OASIS-ERIS 八通道 IEPE 采集器 · 02 第二版准备中"
excerpt: "A JLCPCB sponsorship, a reply from the original author, two budget cuts, a footprint mismatch, and an AD7606C-18 sample - the story behind revision B."
excerpt_zh: "嘉立创赞助、原作者回信、两处预算取舍、一次封装不匹配，还有一片 AD7606C-18 样片——第二版背后的故事。"
date: 2026-11-18 20:00:00 +0800
categories: [oasis, open-hardware]
tags: [iepe, oasis, jlcpcb, revb]
permalink: /posts/oasis-02-revb-preparation/
series: "OASIS-8通道IEPE采集器复刻与改进"
series_no: 2
series_total: 6
---

<span data-zh-title="OASIS-ERIS 八通道 IEPE 采集器 · 02 第二版准备中" hidden></span>

<div class="bi-lang-en" markdown="1">

<span class="bi-lang-mark" data-lang="en" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-ERIS 8-Channel IEPE DAQ · Replication &amp; Improvement</p>
  <p class="bi-series-nav">Part 2 of 4 · <a href="/posts/oasis-01-project-intro/">← Previous</a> · <a href="/oasis-series/">Series index</a> · <a href="/projects/oasis-daq/">Project page</a> · <a href="/posts/oasis-03-bring-up-debugging/">Next →</a></p>
</div>

> This is part 2 of the series. The previous post covered how this project came about and the thinking behind the derivative, ending with my failed attempt to hand-solder the ESP32-S3. This one is about some of the people and things I encountered while preparing the second version—sponsorship, cross-border emails, and the frustration of a tight budget.

The previous post briefly introduced OASIS, the open-source 8-channel data acquisition board (see [01 Project Introduction](/posts/oasis-01-project-intro/)). Then I found the ESP32 difficult to solder, so I decided to go straight to an assembly house this time.

That's where things started to get interesting.

## JLCPCB Reaches Out

Right at that moment, JLCPCB contacted me, offering to sponsor the project with a payment coupon of up to USD 140 for a single order.

The timing couldn't have been better—I was worrying about the soldering problem, and money just fell from the sky. I contacted them without hesitation, explained the project, and uploaded the production files. I also did one more thing: removed the relevant OASIS silkscreen logo. Since this version is my own derivative, with a modified design, I renamed it **8Ch-IEPE-DAQ-revB**.

![revB 3D render with the silkscreen changed to 8Ch-IEPE-DAQ-revB](/assets/images/oasis/02-revb-3d.png)

## Writing to the Original Author

I also reached out to the OASIS author. After all, my work builds on his open-source design, so saying hello is basic courtesy—and I wanted to hear his take on it as well.

I got a reply soon, from Oliver Maximilian Zobel himself. Translated from the original email, it said:

> Dear BI4WMS,
> It's great to hear that you find our open-source hardware project useful. We don't have any plans for mass production at the moment; we only make one or two boards on request for customers. That said, I'm really looking forward to seeing what you've done with our board. Please feel free to keep in touch.

![Reply from OASIS author Oliver Zobel](/assets/images/oasis/02-author-reply.png)

It's heartening to get that kind of response from the author of an open-source project. Instead of saying "don't touch my design," he said "I'm looking forward to your derivative"—that's the open-source community at its best.

## Two Real Problems: Money

The plan looked great on paper, and a USD 140 coupon seemed like a generous amount—but as soon as I pulled up the assembly list, two problems surfaced.

**First: the ADC7606C-18 is too expensive.** Including this chip in the assembly alone pushes the cost past USD 140. There was no choice—I had to drop the chip from the assembly and figure something else out.

**Second: the WS2812 LED issue.** This LED can only be used with standard double-sided assembly, and even with standard double-sided assembly the cost still exceeds USD 140 after removing the ADC7606C-18. So I dropped this LED too; it doesn't affect the overall functionality.

That's what hardware is like—the budget is a hard constraint. It's not that I didn't want to assemble them; the money just wasn't enough. Everything I removed can be added back later; get the board running first.

## JLCPCB's Confirmation Email

JLCPCB was quite responsible about production and assembly, and emailed to confirm engineering issues before proceeding. This is the English email I received:

> Hi there,
> Sorry to bother you, but before we proceed with your SMT order, there are a few things we'd like to confirm with you.
> As shown below, it seems that the package of the part (LS1) does not match the corresponding pads on the PCB, so we are unable to assemble it.
> We have three options for you to choose from, as follows:
> A — We enable the "replace part" button for you so that you can re-select the correct part.
> B — We leave this part unpopulated and refund the cost of the mismatched part so that we can proceed. Please note that we cannot ship the unsoldered part together with the PCB due to customs clearance issues.
> C — Cancel this PCB order and the SMT order, and place a new one.
> Please consider and advise which option suits you best: A, B, or C?
> Your early reply will be highly appreciated. Thank you very much!
> Best regards,
> Doris

![Footprint mismatch marked in JLCPCB's email (3D view)](/assets/images/oasis/02-buzzer-footprint.png)

In other words, one component's footprint doesn't match the PCB pads, so it can't be assembled. They gave me three choices—A: re-select the part; B: leave it unpopulated and refund; C: cancel the order and place a new one.

## Choosing None of Them

The buzzer on the board was physically a bit oversized, and JLCPCB offered three solutions, but I picked none of them and simply asked them to handle it by hand ^-^.

Some problems can't be solved by engineering options; doing it by hand is more direct.

## Where the ADC Ended Up

The ADC7606C-18 is just too expensive—over RMB 300. I managed to request a sample from ADI, and they only sent one—it really is that pricey, so getting even one was more than generous.

![AD7606C-18 sample sent by ADI (anti-static bag)](/assets/images/oasis/02-adi-sample.png)

With the chip in hand, I'll deal with soldering later.

## The Boards Are on Their Way

I received the email notification that the boards had been assembled and shipped.

![JLCPCB shipping notification email](/assets/images/oasis/02-jlcpcb-ship.png)

Now I just wait for the boards so I can debug them.

## Prototyping Support

This board was prototyped and assembled with support from JLCPCB. If you also want to prototype your own project, you can register with JLCPCB and place an order through this link: [https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS).

*To be continued in the next part.*

</div>

<div class="bi-lang-zh" markdown="1">

<span class="bi-lang-mark" data-lang="zh" hidden></span>

<div class="bi-series">
  <p class="bi-series-name">OASIS-8通道IEPE采集器复刻与改进</p>
  <p class="bi-series-nav">第 2 篇 / 共 4 篇 · <a href="/posts/oasis-01-project-intro/">← 上一篇</a> · <a href="/oasis-series/">系列目录</a> · <a href="/projects/oasis-daq/">项目页</a> · <a href="/posts/oasis-03-bring-up-debugging/">下一篇 →</a></p>
</div>

> 这是系列的第 2 篇。上一篇讲了这个项目的缘起和改造思路，结尾停在 ESP32-S3 手工焊接翻车。这一篇讲第二版准备过程中遇到的一些人和事——有赞助，有跨国邮件，也有预算的无奈。

上一篇简单介绍了 OASIS 这个开源的 8 通道采集器（见 [01 项目介绍](/posts/oasis-01-project-intro/)）。然后发现 ESP32 很难焊接，于是决定这次直接找贴片厂。

事情就是在这里开始变得有意思的。

## 嘉立创找上门

正好嘉立创联系到我，说可以赞助，最高单次支持 140 美金的支付优惠券。

这个时机堪称完美——我正发愁焊接的问题，钱就从天上掉下来了。果断联系，说明项目情况，上传生产资料。顺便做了一件事：把 OASIS 的相关丝印 logo 去掉。因为这一版是我的二次创作，修改设计了，名字也改成 **8Ch-IEPE-DAQ-revB**。

![revB 3D 效果图，丝印改为 8Ch-IEPE-DAQ-revB](/assets/images/oasis/02-revb-3d.png)

## 给原作者写了封信

然后还顺带联系了下 OASIS 作者。毕竟是站在人家的开源设计上改造，打个招呼是基本礼貌，也想听听他的看法。

很快收到了回信，是 Oliver Maximilian Zobel 本人。邮件经过翻译，大意是：

> 尊敬的 BI4WMS：
> 很高兴听到您觉得我们的开源硬件项目有用。我们目前没有大规模生产计划，只应客户要求生产一两块电路板。不过，我很期待您对我们电路板的改造。请随时与我保持联系。

![OASIS 作者 Oliver Zobel 的回信](/assets/images/oasis/02-author-reply.png)

开源项目作者能这样回应，挺暖的。没有说"别碰我的设计"，而是"期待你的改造"——这就是开源社区最好的样子。

## 两个现实问题：钱

理想很丰满，140 美金的优惠券看着不少，但贴片清单一拉出来，两个问题立刻冒出来。

**第一个：ADC7606C-18 太贵了。** 贴上这个芯片直接就超过 140 美金了。没办法，贴片时只能删掉这个芯片，然后另想办法。

**第二个：WS2812 灯的问题。** 这个灯只有标准双面贴片才能使用，而如果使用标准双面贴，即使去掉 ADC7606C-18 也超出 140 美金了。这个灯也删掉，不影响整体功能。

做硬件就是这样，预算是硬约束。不是不想贴，是钱不够。删掉的都是可以后补的，板子先跑起来再说。

## 嘉立创的确认邮件

嘉立创生产贴片挺负责，会邮件确认工程问题。收到的是这样一封英文邮件：

> Hi there,
> Sorry to bother you, but there are some things that we want to confirm with you about your SMT order before proceeding.
> As shown below, seems the packages of the parts (ls1) cannot match the corresponding pads on the PCB board, so we are unable to assemble them.
> For this case there are 3 options for your choose as follows:
> A- we enable the replace part button for you that you can re-select the corrected part
> B- we leave this parts unpopulated and refund cost of the mismatch parts back to you to proceed and can't ship the unsoldered parts with PCB due to the customs clearance issue,
> C- cancel this PCB order and SMT order to place new order
> Pls consider and advise which case suits you, A or B or C?
> Your early reply will be highly appreciated, thank you so much!
> Best regards
> Doris

![嘉立创邮件中标注的封装不匹配位置（3D 视图）](/assets/images/oasis/02-buzzer-footprint.png)

翻译过来就是：某个元件的封装和 PCB 焊盘对不上，没法贴，给你三个选择——A 重新选料，B 不贴这个件并退款，C 取消订单重下。

## 一个都没选

电路板上的蜂鸣器实物偏大，嘉立创给了 3 种解决方案，不过我一个都没选，直接要求他们帮手工处理下 ^-^。

有些问题，工程方案解决不了，手工反而更直接。

## ADC 的着落

ADC7606C-18 这个芯片也太贵了，300 多。想办法从 ADI 申请了样片，ADI 也只给了一片——确实太贵重，能拿到一片已经很够意思了。

![ADI 寄来的 AD7606C-18 样片（防静电袋）](/assets/images/oasis/02-adi-sample.png)

芯片到手，焊接的事后面再说。

## 板子出发了

收到电路板生产贴片好寄出的邮件提示了。

![JLCPCB 发货通知邮件](/assets/images/oasis/02-jlcpcb-ship.png)

坐等电路板调试。

## 打样支持

这块板子的打样与贴片由 JLCPCB 嘉立创提供支持。如果你也想给自己的项目打样，可以通过这个链接注册 JLCPCB 并下单：[https://jlcpcb.com/hk?from=BI4WMS](https://jlcpcb.com/hk?from=BI4WMS)。

*未完，见下篇。*

</div>
