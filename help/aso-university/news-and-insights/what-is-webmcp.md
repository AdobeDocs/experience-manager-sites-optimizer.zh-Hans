---
title: 什么是WebMCP
description: 了解WebMCP如何允许个人AI代理直接使用网站工具、它与MCP有何不同以及如何为代理驱动的交互做好准备。
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# 什么是WebMCP

作者：**Quentin Yacoub**，SEO/地理专家

>[!VIDEO](https://video.tv.adobe.com/v/3509212/?captions=chi_hans&learn=on&enablevpops)

WebMCP是建议的Web标准，它允许个人代理可以直接调用网页发布工具，而不是
像用户那样在页面中点击。 它正在W3C Web机器学习社区中孵化
和仍在试验中。 现在，它通过源试用和ChatGPT在基于Chromium的浏览器中工作
桌面应用程序的内置浏览器。 对于大多数站点，最佳起点是可访问的站点和一个只读工具
您最有用的搜索或过滤器的列表。 在AEM Sites Optimizer中
[WebMCP集成](https://sitesoptimizer.live/opportunities/webmcp-integration)机会，在测试版中，建议
个人代理最有可能登陆的页面的WebMCP工具。

## 要点

* WebMCP允许页面告知个人代理它提供了哪些操作，以便代理可以调用工具，而不是猜测其方式
通过接口。
* WebMCP在访客的浏览器中运行，并补充将AI平台连接到服务器的MCP。
* 只读工具是最安全的起点。 任何变更的工具都应要求用户确认。
* WebMCP是实验性的，并且首先支持的是Chromium，因此可访问的站点仍然更加重要。

## 为什么现在个人代理与网站抗衡？

个人代理不再只是回答问题。 他们搜索、比较产品，并为使用它们的人预订商品，
专门为人类设计的网站。 要使用页面，代理通常会查看屏幕截图，读取页面
代码或读取辅助功能树，屏幕阅读器使用的页面的结构化版本。 然后它就解决了
单击、滚动、再次检查页面并重复显示的控件。

每一个步骤都需要时间，并且需要花费资金来运行，而每一个步骤都是一个出错的机会。 误读
筛选器或隐藏菜单足以导致整个任务失败。

## 什么是WebMCP？

WebMCP允许个人代理可以直接调用的网页发布工具。 工具是网站已经知道的功能
如何运行（例如产品搜索），以人工智能模型可以理解的方式进行描述。

WebMCP是一个已提出的标准，而不是一个完成的标准。 W3C Web机器学习社区组正在将其培养为
开放的Web标准。 实际上，它让您的界面可以像个人代理API一样工作，而无需构建和
保持一个单独的。

## 页面提供工具后会发生什么变化？

举个例子：某个人代理商购买了42号不到120美元的跑鞋。

| 不使用WebMCP | 使用WebMCP |
|---|---|
| 个人代理加载页面，查找过滤器，单击大小，然后定价，滚动结果并再次检查页面。 | 页面告诉代理它有一个名为`search_products`的工具。 座席通过查询、大小和最高价格调用一次。 |
| 每一步都取决于个人代理能否解读为人们打造的界面。 | 代理程序会返回结构化结果：产品名称、价格和库存。 |

任务相同。 不同之处在于，个人代理会要求网站提供其所需的确切内容，而不是工作内容
在页面中一次单击一次。

## WebMCP工具告诉个人代理什么？

WebMCP工具为个人代理提供了三种信息：

* **名称和描述。** 该描述是针对模型编写的，而不是针对人员编写的。 它的工作方式与元一样
人工智能描述：个人代理读取它以确定工具是否适合任务。
* **参数。** 个人代理可请求内容的结构化定义，如搜索查询、大小或最大值
价格。
* **安全提示。** 工具可以声明它只读取数据，因此个人代理可以在不询问用户的情况下调用它
首先。 如果某个工具用于预订、购买或发送某些内容，则应将其标记为有意义并询问用户进行确认。
特工把这些提示视为网站所做的声明，而不是证据，他们仍然会应用自己的确认
规则。

开发人员在JavaScript中声明工具。 Chrome还支持用于转换现有HTML表单的声明性选项
转换为工具；W3C解释器仍会像正在探索中那样描述基于表单的方法。

## WebMCP与MCP有何不同？

模型上下文协议MCP将AI平台连接到服务的后端。 WebMCP将工具引入网页
本身。

| | MCP | WebMCP |
|---|---|---|
| 运行位置 | 在您的服务器上，连接到AI平台 | 在您的网页中，在访客的浏览器中 |
| 可重复使用的内容 | 您构建和维护的独立集成 | 您的网站已运行的代码 |
| 登录和用户状态 | 由集成本身处理 | 访客已登录的会话 |
| 人员看到的内容 | 与AI应用程序的对话 | 个人代理工作时的页面更新 |

两人不是对手。 WebMCP旨在补充MCP，而不是取代它，并且站点可以同时支持这两者。

## WebMCP有何用途？

从读取数据到采取行动，以及从简单到复杂，这有助于从两个方向进行思考。

| 级别 | 示例 | 示例工具 | 需要什么 |
|---|---|---|---|
| 从此处开始：内容搜索 | 博客、新闻网站、帮助文档 | `search_news(query)` | 只读。 内容的静态索引就足够了。 |
| 轻量级操作 | 潜在客户或联系人表单、报价请求 | `request_quote(name, email, need)` | 发送信息，但不发送购买或预订信息。 |
| 实时数据 | 包含筛选器、库存水平和打开日期的产品搜索 | `search_products(query, size, maxPrice)` | 只读，但需要您的实时API。 |
| 高风险的资金流 | 购物车，预订，帐户操作，结账 | `checkout(cartId)` | 登录会话和明确确认。 付款通常会返还给个人或专用商业协议。 |

在操作、登录用户和支付方面，您迁移得越远，工具所需的关怀就越多。

## WebMCP对个人代理的帮助有多大？

Adobe Experience Manager (AEM) Forms团队在2026年10月对一项示例权益运行了一个受控基准
应用程序。 与脚本式点击和键入相比，通过WebMCP工具完成表单所花费的时间：

* 执行时间减少&#x200B;**85%：**&#x200B;中间值为4.25秒，而不是28.09秒。
* **减少71%的步骤：** 5次交互而非17次。

该测试涵盖了6种场景，每种场景3次运行，使用了合成数据，并排除了模型花在思考上的时间。 It
是控制测试中的一种样本形式，而不是对实时网站上结果的测量。 它确实显示了方向：
对于个人代理来说，结构化工具比为人类眼睛构建的页面更易于使用。

## WebMCP目前处于什么地位？

大约一年后，WebMCP已从一项提议转为实际使用：

* **2025年8月： Microsoft和Google的**&#x200B;工程师发布了第一个WebMCP解释程序。
* **2025年9月：** W3C Web机器学习社区组将WebMCP添加到其章程中，以便将其开发为
打开web standard。
* **2026年8月25日：** OpenAI在ChatGPT桌面应用程序中宣布WebMCP支持。

截至2026年11月的支持：

| 浏览器或个人代理 | 状态 |
|---|---|
| Google Chrome | Chrome149的原产地审判。 开发人员还可以使用Chrome标记在本地启用WebMCP。 |
| Microsoft Edge | Edge150的原产地审判。 |
| ChatGPT桌面应用程序 | 在该应用的内置浏览器中，ChatGPT Work和Codex可以发现和使用页面的WebMCP工具，OpenAI称之为“网站工具”。 |
| Firefox | Mozilla的[位置](https://github.com/mozilla/standards-positions/issues/1412)是中立的。 |
| Safari | WebKit [反对](https://github.com/WebKit/standards-positions/issues/670)建议。 |

## 在采用WebMCP之前，您应该牢记什么？

* **WebMCP是实验性的。** 草稿规范仍在修订中，API可以再次更改。
* **支持受限。** 目前，它主要在基于Chromium的浏览器和ChatGPT桌面应用程序的内置浏览器中工作
浏览器。
* **它是多个协议中的一个协议。** 个人代理还使用MCP、通用Commerce协议(UCP)和代理
Commerce协议(ACP)，目前尚不清楚哪些代理将最依赖这些协议。
* **操作需要小心。** 触摸购物车、预订或帐户需要登录会话的工具、确认步骤以及
适当的安全审查。
* **工具调用不会在服务器日志中显示。** 工具在访客的浏览器中运行。 您的服务器可能会看到
工具向API发出的请求，但没有任何内容将其标记为个人代理的工具调用。 要测量使用情况，请记录每个
将调用作为Analytics事件。
* **辅助功能优先。** 大多数个人代理仍然像用户那样浏览页面。 WebMCP是除
坚固、易于访问的站点，不能替代其中一个站点。

## 你该从哪里开始？

1. **使您的网站便于个人代理读取。** 干净的可访问页面是每个代理所依赖的基础，
使用或不使用WebMCP。 [免费检查](https://sitesoptimizer.live/agent-ready)代理可以访问的范围
并阅读您的网站。
1. 针对您最有用的搜索或筛选条件试用1个只读工具&#x200B;**。**&#x200B;风险很低，你会很快学会的
个人代理是否使用它。
1. **衡量个人代理活动，**&#x200B;包括工具调用，以便您查看哪些活动有效。

## AEM Sites Optimizer如何提供帮助？

[AEM Sites Optimizer](https://sitesoptimizer.live/)有两个测试版机会，可用于个人代理使用您页面的两种方式：
调用工具并读取辅助功能树。 提供两种服务的页面是唯一可供每个代理可靠使用的页面，
所以Sites Optimizer把他们当作一份工作。

### WebMCP集成（测试版）

WebMCP集成机会建议个人代理最有可能登陆的页面（组）使用WebMCP工具
将它们移入流中，并显示哪些页面已注册它们。 您可以在自己的网站上预览推荐的工具
然后再部署。 这些工具是为您托管的：要发布它们，您需要为每个页面添加一个脚本标记，通常情况下
一次将调用添加到共享的head模板中。 [了解WebMCP集成](https://sitesoptimizer.live/opportunities/webmcp-integration)

### 以代理为中心的辅助功能（测试版）

许多个人座席依靠辅助功能树来了解页面。 以Agent为中心的辅助功能机会检查
无论该树是否可在您的页面上读取，以便代理能够命名、查找您的元素并对其执行操作。 修复它有帮助
每个代理，包括不能调用WebMCP工具的代理。
[了解以代理为中心的辅助功能](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer还为共同创新客户提供了一个新的测试版选项卡，向您的展示个人代理流量
站点，以便您可以测量结果。

## 常见问题解答

### WebMCP是否帮助SEO或AI 搜索可见性？

不能直接使用。 W3C解释器和Chrome的文档都不会将WebMCP显示为排名或引用信号。
WebMCP可帮助个人座席在已到达的页面上完成任务。 被发现仍取决于可爬网，
可访问的内容和常用的SEO基础知识。

### 能否在不影响访客的情况下测试WebMCP？

是。 在Chrome中，`chrome://flags/#enable-webmcp-testing`标记仅在您自己的浏览器中启用WebMCP，因此您可以
首先在本地尝试工具。 Chrome的团队还提供测试扩展，例如模型上下文工具检查器、
它可让您使用纯语言提示来尝试使用个人代理的页面工具。 Chrome访客仅获取WebMCP
在注册您的网站以进行origin试用并将其令牌添加到您的页面后。

### WebMCP工具是否会为人类访客更改任何内容？

不会。 注册工具不会更改用户看到的页面。 在不支持WebMCP的浏览器中，注册脚本
那个检查API的就什么也不用做了。 用户界面仍然是使用站点和工具的主要方式
与个人代理一起工作。

### 内容站点是否需要WebMCP？

不一定。 内容搜索是最简单的起点，只需文章的静态索引即可。
最大的收益来自行动密集型网站，如电子商务、旅行预订、软件仪表板和复杂网站
表单，其中工具可让个人代理省下许多步骤并避免代价高昂的错误。 对于任何站点，辅助功能都是第一位。

## 相关文档

* [WebMCP解释器， W3C Web机器学习社区组](https://github.com/webmachinelearning/webmcp)
* [WebMCP、面向开发人员的Chrome](https://developer.chrome.com/docs/ai/webmcp)
* [站点工具， ChatGPT学习](https://learn.chatgpt.com/docs/webmcp)
* [无障碍问题opportunity， AEM Sites Optimizer](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## 关于作者

**Quentin Yacoub**，Adobe的SEO/地理专家

昆廷于2021年加入SEO。 他利用AEM构建工具，优化传统搜索中的自然表现
Sites Optimizer和AI驱动的Adobe Brand Visibility发现功能。

[在LinkedIn上连接](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
