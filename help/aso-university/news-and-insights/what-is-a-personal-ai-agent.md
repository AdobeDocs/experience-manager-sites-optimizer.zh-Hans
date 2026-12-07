---
title: 什么是个人人工智能代理？
description: 了解个人AI代理如何查找、阅读网页并在网页上执行操作，以及如何为他们准备您的网站。
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 1%
---
# 什么是个人人工智能代理？ {#personal-ai-agent-overview}

作者：**Quentin Yacoub**，SEO/地理专家

>[!VIDEO](https://video.tv.adobe.com/v/3509221/?captions=chi_hans&learn=on&enablevpops)

个人AI代理是一个AI助手，它从人员那里获得目标并在网络上为其完成目标。 它使用自己的浏览器搜索、单击和填写表单，并在用户关闭应用程序后继续工作。 与读取您的页面以回答问题的聊天机器人不同，代理操作您的网站，因此它需要一个可使用的界面。 使您的页面易于访问是最实用的准备方法，相同的修复方法也会帮助人员。

**在此页上**

* [什么是个人人工智能代理？](#what-is-a-personal-ai-agent)
* [人们采用个人代理的速度有多快？](#adoption)
* [个人代理与人工智能聊天机器人有何不同？](#agent-vs-chatbot)
* [个人代理如何使用您的网站？](#how-agents-use-your-site)
* [为什么辅助功能对AI代理很重要？](#why-accessibility-matters)
* [如何判断代理何时访问您的网站？](#detecting-agents)
* [AEM Sites Optimizer如何提供帮助？](#how-sites-optimizer-helps)
* [常见问题解答](#faq)
* [相关文档](#related-documentation)

## 要点

* 个人代理人代表个人行事。 他们不仅回答问题，还搜索、单击并填写您网站上的表格。
* 运行浏览器的代理依赖于页面的结构，与屏幕阅读器使用的辅助功能树相同。 清晰的名称、标记的表单和稳定的布局使代理和人员更容易执行任务。
* 没有单个信号显示每次代理访问。 结合CDN日志、已签名的请求、用户代理、页面信标和仅代理文件可提供更好的估计。

## 什么是个人人工智能代理？ {#what-is-a-personal-ai-agent}

个人人工智能代理是为一个人服务的助手。 你给它一个目标，比如“找到一台价格不到300美元、评论不错的浓缩咖啡机，然后买它”，它在网上一步一步地工作，直到工作完成。

四个特征将个人代理与其他人工智能工具区分开来：

* **它需要目标，而不仅仅是一个问题。** 人员描述的是结果，而不是搜索。
* **它使用真正的浏览器。** 该代理在云中在其自己的计算机上运行，在该计算机上搜索、单击和填写表单。
* **它始终打开。** 在人员关闭应用程序后，它可继续工作，并可按计划运行任务。
* **它在操作之前询问。** 预订、支付和报文均等待相关人员的批准。

著名的例子包括Meta的Muse、OpenAI的Dots和Grok Bot。

## 人们采用个人代理的速度有多快？ {#adoption}

直到最近，这些代理还主要是技术用户的工具。 2026年秋季，消费者版本迅速触及了大量受众：

* **Muse：** Meta首席执行官马克·扎克伯格在该公司10月21日的[业绩电话会议](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html)上说，2026年9月8日Muse推出后，美国和加拿大有超过1000万人建立了Muse。 大概是六周。
* **点：** OpenAI [于2026年9月29日引入了点](https://openai.com/index/introducing-dots/)。 10月11日，OpenAI的Thibault Sottiaux发布消息称，有100万个点正在为其用户运行。 这个数字只计算代理人的数量，而非独特人员的数量。
* **Grok Bot：** Grok Bot在10月20日的SpaceX 2026年第三季度收益电话会议上显示，10月份每周付费用户已达到80万，比一个月增加了一倍多。

## 个人代理与人工智能聊天机器人有何不同？ {#agent-vs-chatbot}

聊天机器人会在您与它交谈时回答问题。 个人座席在后台完成任务。 这种差异会改变网站中每个人的需求。

| | 人工智能聊天机器人 | 个人代理 |
|---|---|---|
| 你给它的东西 | 问题 | 目标或固定工作 |
| 何时起作用 | 当您与它聊天时 | 在后台，即使应用程序已关闭 |
| 对您的网站有何影响 | 阅读页面并在答案中引用它们 | 搜索、点击和填写表单 |
| 从您的网站获取所需的内容 | 可读取的内容 | 一个可以操作的接口 |

某些聊天机器人已可以浏览网页，例如ChatGPT代理模式或Perplexity Comet。 新的情况是，个人代理在后台独立行动，无需个人监督每一步骤。

## 个人代理如何使用您的网站？ {#how-agents-use-your-site}

典型的代理访问包含四个步骤，每个步骤都可能会中断。

1. **查找。** 代理通常通过AI 搜索引擎找到您的网站，然后才会访问您的页面。
1. **读取。** 它通常像人一样将页面加载到浏览器中。 某些代理还可以仅获取原始HTML。
1. **操作** 它使用页面的结构来查找正确的按钮或字段，然后单击和键入。
1. **确认。** 对于任何敏感事件（如付款），它都会将控制权交还给个人。

常见故障点：

* **已阻止访问。** 防火墙或机器人质询可在页面加载之前停止代理。
* **隐藏的内容。** 仅获取原始HTML的代理看不到仅在JavaScript运行之后显示的内容。
* **结构不清楚。** 没有可访问名称的图标按钮（如缺少`aria-label`属性）使代理无法告知该按钮的功能。 它可能会单击错误的一个。

![个人代理的访问图表，分为四个步骤。 查找：它通常通过AI 搜索引擎查找您的站点。 阅读：它在其浏览器中加载页面，或获取原始HTML。 操作：它使用页面结构查找正确的按钮或字段。 确认：将敏感步骤（如付款）交还给人员。 当防火墙或机器人质询阻止代理，或内容仅在JavaScript运行后出现时，读取步骤可能会失败。 当图标按钮没有可访问名称时，Act步骤可能会失败。](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*代理访问包含四个步骤。 大多数失败发生在读取页面或尝试对其执行操作时。*

[查看全尺寸图表](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## 为什么辅助功能对AI代理很重要？ {#why-accessibility-matters}

当人员看到页面时，运行浏览器的代理将读取辅助功能树。 这是屏幕阅读器使用的页面的结构化版本：每个元素的角色（如标题、文本框或按钮）及其名称（如“电子邮件”或“预约通话”）。 如果这些名字缺失或含糊不清，经纪人必须猜测。

![一个表单的示意图显示两种方式。 用户看到的内容：标题为“预订演示”、“电子邮件”字段和“预订呼叫”按钮的表单。 代理显示的内容是：同一表单的辅助功能树，其中列出了主区域、名为“预订演示”的标题、名为“电子邮件”的文本框以及名为“预订呼叫”的按钮。](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*与用户看到它并且代理读取它时相同的表单。*

[查看全尺寸图表](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

四个领域最为重要：

| 优先级 | 它的含义 |
|---|---|
| 清除名称 | 使用实际链接和按钮，按实际操作进行标记。 |
| 没有阻碍 | 避免弹出窗口和隐藏内容的Cookie壁。 |
| 稳定的布局 | 加载时转换的内容可能会使代理单击错误内容。 |
| 已标记的表单 | 为每个字段提供一个可见标签，以便代理知道要键入的内容。 |

这项工作不仅适用于座席。 相同的修复方法使您的网站更易于被用户使用，包括使用屏幕阅读器和其他辅助技术的用户。

## 如何判断代理何时访问您的网站？ {#detecting-agents}

探查个人间谍比听着更困难。 大多数不会识别自己，他们从看起来像普通访客的云计算机中浏览，分析标记可能会错过他们或将他们计为人。

没有单个信号可看到每个代理，因此请组合多个：

| 信号 | 可以显示的内容 |
|---|---|
| CDN日志 | 每个请求，包括从未运行JavaScript的AI爬虫 |
| 已签名的请求 | 使用Web机器人身份验证签署其请求的代理。 对于来自ChatGPT云浏览器的某些请求，OpenAI [文档](https://developers.openai.com/commerce/agent-access)此内容。 |
| 用户代理 | 在用户代理字符串中自行命名的代理 |
| 页面信标 | 在浏览器中加载页面并运行标记的代理，例如Adobe Analytics |
| 仅代理文件 | 请求代理的文件，例如`llms.txt`或页面的Markdown版本。 人们很少要求这些，所以这是一个强烈的信号。 |

每个信号都有盲点。 它们一起为您提供了每个代理的估计活动量。

![将五种检测代理访问的方法组合成图表，每种方法都观察该访问。 在请求本身中：代理自我命名时的用户代理字符串，以及一些代理添加的Web机器人身份验证签名。 在您的服务器和CDN上： CDN日志，用于记录每个请求，包括从不运行JavaScript的人工智能爬虫，以及仅代理文件的请求，例如llms.txt或Markdown版本的页面。 在浏览器中：页面信标，例如Adobe Analytics，用于查看仅加载页面并运行其标记的访客。 一条注释说每个信号都有盲点，它们一起估计每个代理的访问。](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*每个信号会看到来自不同位置的代理访问。 他们看不到每个代理。*

[查看全尺寸图表](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## AEM Sites Optimizer如何提供帮助？ {#how-sites-optimizer-helps}

AEM Sites Optimizer可以检测您网站中的辅助功能问题，并根据Web内容辅助功能准则(WCAG)提出修复建议。 ASO University课程还指出，Sites Optimizer提供了一个仪表板，用于跟踪访问您站点的个人代理及其执行的任务。

### 无障碍问题机会

[辅助功能问题机会](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)在其WCAG准则中列出了每个问题、其对用户的影响、失败的元素以及它们在页面上的显示位置。 AI生成的建议显示在&#x200B;**如何修复问题**&#x200B;下。 自动部署修补程序需要Sites Optimizer Ultimate；否则，**请求审批**&#x200B;会通知您的AEM站点管理员。 在应用更改之前，请查看当前文档以了解您网站的要求。

## 常见问题解答 {#faq}

### 您应该阻止个人代理吗？

这是一个商业决定，但请仔细审视。 为不需要的机器人设置的防火墙或机器人质询也可在页面加载之前阻止代理为真实客户完成任务。

### 可访问的站点能否保证座席完成其任务？

不会。 辅助功能可消除常见障碍，例如未命名的按钮和未标记的字段，但代理仍可在网络级别被阻止，或错过仅随JavaScript加载的内容。 代理商还会将敏感步骤（如付款）交还给个人。

## 相关文档 {#related-documentation}

* [开始使用 AEM Sites Optimizer](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [无障碍问题机会](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web 内容无障碍准则（WCAG）2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI开发人员文档：代理访问](https://developers.openai.com/commerce/agent-access)
* [什么是Poppy：个人代理协议？](what-is-poppy-the-personal-agent-protocol.md)
* [什么是WebMCP](what-is-webmcp.md)

## 关于作者

**Quentin Yacoub**，SEO/地理专家

Quentin Yacoub是一位SEO和GEO专家，在AEM Sites Optimizer的工程团队中担任领域专家。
