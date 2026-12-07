---
title: 如何为个人AI代理优化网站？
description: 了解如何帮助个人AI代理访问、阅读和使用您的网站，以及如何测试其进度。
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# 如何为个人AI代理优化网站？

作者：**Quentin Yacoub**，SEO/地理专家

为了优化个人人工智能代理的网站，请确保代理可以访问您的页面，阅读您的关键内容（即使他们没有运行JavaScript），并操作您的按钮和表单。 ASO University课程将此工作称为Personal Agent Optimization (PAO)，它是一个新术语，而不是行业标准。 PAO以搜索引擎优化(SEO)和生成引擎优化(GEO)为基础，因为代理仍然必须先找到您的网站。 更改的是您衡量成功的方式：按座席完成的任务（如预订或购买），而不是按点击或引文的方式。

**在此页上**

* [什么是Personal Agent Optimization (PAO)？](#what-is-pao)
* [PAO与SEO和GEO有何不同？](#pao-vs-seo-geo)
* [如何确保代理能够访问您的网站？](#access)
* [如何确保代理可以读取您的内容？](#read)
* [您如何帮助工程师使用您的按钮和表单？](#interact)
* [你该从哪里开始？](#where-to-start)
* [AEM Sites Optimizer如何提供帮助？](#how-sites-optimizer-helps)
* [常见问题解答](#faq)
* [相关文档](#related-documentation)

## 要点

* 个人代理不仅仅读取您的网站。 客户会使用它来完成某个人的任务，因此成功就是完成的任务，例如预订或购买。
* 大多数问题属于三个方面：代理无法访问页面、看不到内容或无法操作按钮和表单。
* 辅助功能工作可帮助代理和人员，但良好的辅助功能得分不能证明代理是成功的。 与真正的代理一起测试您的关键历程。

## 什么是Personal Agent Optimization (PAO)？ {#what-is-pao}

Personal Agent Optimization (PAO)是使您的网站易于个人代理查找、访问、读取和使用的工作，以便他们能够完成他们所要完成的任务。 个人代理是一种AI助手，可从个人那里获得目标（例如预订表格或购买产品），并在网络上为其完成该目标。 这个词来自ASO大学课程的讲者。 这是一项新举措，目前还不是行业标准。

代理人最容易遵循的顺序是PAO：

1. **查找。** 代理在搜索Web时找到您的站点。 这是SEO和GEO的工作。
1. **访问。** 代理到达您的页面时没有阻塞、挑战或死结。
1. **读取。** 工程师会看到您的内容，包括价格和日期。
1. **交互。** 您的搜索、按钮和表单适用于代理。
1. **曲目。** 您可以查看哪些座席访问以及他们在哪里失败。

访问、读取和交互是核心。 重要的是他们带来的结果：预订、注册、回答或购买。

![按顺序排列的个人代理优化图表。 之前：查找，代理在搜索Web时可以从何处找到您的网站，这就是SEO和GEO的工作。 然后是核心的三步：访问，座席可到达站点，没有阻塞、难题或死结；读取，座席可看到内容、价格和日期；以及交互，其中搜索、按钮和表单适用于座席。 核心部分以完成的任务结束：预订、注册、回答或购买。 之后：跟踪，您可在何处查看哪些代理访问何处以及它们在何处失败。](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*首先查找您的网站，但三个核心步骤决定代理是否完成任务。*

## PAO与SEO和GEO有何不同？ {#pao-vs-seo-geo}

PAO不会取代SEO或GEO。 它以这些组件为基础，因为代理必须先找到您的站点并阅读该站点，然后才能执行操作。 不同之处在于使用您网站的人以及使用时您获得的内容。

| | SEO | 地域 | PAO |
|---|---|---|---|
| 谁使用您的网站 | 搜索引擎 | 创成引擎 | 个人代理 |
| 他们做什么 | 抓取、索引和排名页面 | 阅读您的页面并在答案中引用它们 | 使用您的站点完成任务 |
| 依赖的内容 | 可以抓取和编制索引的页面 | 可读、结构化、可报价的内容 | 访问，接口代理可以运行，代理协议可以运行 |
| 您赢了什么 | 点击 | 引文 | 预订、购买或注册 |

您已完成的搜索和内容工作会延续。 新增功能是允许代理通过，并为他们提供一个可以操作的界面。

## 如何确保代理能够访问您的网站？ {#access}

访问首先会决定您要欢迎哪些座席？ 阻止某些代理是一种有效的选择，只要您的设置实际应用您所做的选择即可。

根据演示者的经验，目前最常见的阻止程序不是robots.txt。 它是内容分发网络(CDN)或防火墙。 OpenAI自己的指导意见还指出，防火墙可以[阻止或中断其云浏览器](https://developers.openai.com/commerce/agent-access)。 要检查的三种情况：

| 是什么阻碍了 | 要做什么 |
|---|---|
| **机器人挑战。** CAPTCHA或JavaScript质询会在页面加载之前停止代理的浏览器。 | 让代理欢迎通过CDN和防火墙。 |
| **您未选择的默认值。** 自2026年9月15日起，[个新的Cloudflare域阻止在显示广告](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)的页面上分类为“代理”或“培训”的机器人，而搜索机器人保持允许状态。 客户可以更改设置。 | 检查CDN的AI机器人设置。 |
| **无人发送的名称规则。** 某些个人代理使用普通的Chrome用户代理进行浏览，因此，为代理名称编写的robots.txt规则会忽略它们。 | 不要只依赖robots.txt。 |

### 快速检查：在日志中查找代理

以下是OpenAI的Dots代理发出的真实请求，该请求摘自演示者2026年11月的测试网站日志：

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

用户代理看起来像Linux上的普通Chrome浏览器，因此查找OpenAI机器人名称的规则无法匹配它。 `Signature-Agent`标头提供了以下信息： OpenAI [文档](https://developers.openai.com/commerce/agent-access)，来自ChatGPT云浏览器的请求可以带有此标头的签名。 然后，检查网站返回的状态代码。 200表示特工成功了。 403表示它被封锁了。

## 如何确保代理可以读取您的内容？ {#read}

代理登录后，必须查看您的内容。 某些代理会先读取原始HTML，而不运行JavaScript。 如果您的页面通过JavaScript加载关键内容（例如价格），则HTML可以是一个空外壳：

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

对于仅读取此HTML的代理，该页面没有产品、价格和无按钮。 在演示者测试中，Meta Muse找到由JavaScript加载的价格所花费的时间是原来时间的两倍。

要使内容可读，请执行以下操作：

* **在服务器上渲染密钥页面，或使用静态页面，**，以便内容从一开始就位于HTML中。
* **保持密钥内容可见，无需登录名、Cookie墙或插播式广告**。
* **使用清晰的标题，并将价格和日期写入文本中，**&#x200B;以便查找详细信息。

## 您如何帮助工程师使用您的按钮和表单？ {#interact}

要执行操作，运行浏览器的代理将读取页面的辅助功能树。 这是屏幕阅读器使用的结构：每个元素的角色（如按钮或文本框）及其名称（如“添加到购物车”）。 这让无障碍成为最安全的选择，而且它首先帮助人们。

名称必须匹配每个按钮的功能。 在2026年11月演示者与四名个人代理进行的测试中，每位代理都必须将产品添加到购物车：

* **名称已交换。** 当购物车按钮被命名为“添加到愿望清单”而愿望清单按钮被命名为“添加到购物车”时，工程师在10次运行中的5次中首先点击愿望清单。 这五人都已将产品放入购物车，但是在“付费”或“删除”按钮上，无法撤消错误的单击。
* **没有名字。** 当图标按钮没有任何名称时，工程师在12次运行中的0次中首先单击愿望清单。

这是个小小的考验，但教训是明确的：一个错误的名字可能比没有名字更糟糕。 不过，名字缺失不是解决问题的办法。 代理可以从图标中猜到，但屏幕阅读器无法猜到。

![代码代理读取的三个不同方式命名的两个图标按钮（购物车和心形）的示意图。 交换的名称：购物车按钮命名为Add to wishlist ，心形按钮命名为Add to cart。 在演示者的测试中，工程师在10次运行中的5次中首先单击愿望清单。 无名称：这两个按钮都没有名称，工程师在12次运行中的第0次点击愿望清单，但屏幕阅读器无法从按钮图片猜出按钮的名称。 匹配的名称：购物车按钮命名为Add to cart，心形按钮命名为Add to wishlist，适用于代理和屏幕阅读器。](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*错误的名称可能会误导一个代理而不是一个名称，只有匹配的名称才适用于屏幕阅读器。*

还有三样东西会妨碍我们：

* **仅图标按钮。** 为每个按钮和链接提供一个与其功能匹配的清晰名称。
* **弹出窗口。** 在2026年10月演示者的WebMCP基准中，Cookie横幅阻止了Gemini。 使弹出窗口远离代理所需的按钮。
* **不带标签的Forms。** 没有可见标签的字段让代理猜测要键入的内容。 为每个字段提供一个可见标签。

请牢记一个限制：辅助功能得分检查先决条件，而不是结果。 如果得分较高，则表明基本功能已经具备，而座席无法完成任务。 与真正的代理一起测试您的关键历程。

## 你该从哪里开始？ {#where-to-start}

1. **检查访问权限。** 确保代理可以访问您的网站，而不包含CDN块、机器人挑战或仅限JavaScript的内容。
1. **测试密钥历程。** 通过真正的代理运行您最重要的任务，并查看这些任务在哪里受阻。 辅助功能修复可删除许多拦截器。
1. **试验，然后测量。** 尝试尚未验证的内容，例如页面的Markdown版本、llms.txt或WebMCP，并测量每个版本带来的影响。
1. **跟踪代理。** 将Analytics、仅代理文件和CDN日志结合使用。 他们谁也看不见任何东西。

代理正在快速变化，因此请继续测试在您的网站上工作的内容。

## AEM Sites Optimizer如何提供帮助？ {#how-sites-optimizer-helps}

从修复无障碍问题到测试网站对个人代理的准备情况，AEM Sites Optimizer可帮助完成其中的多个步骤。

### 无障碍问题机会

[辅助功能问题opportunity](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)查找您网站上的辅助功能问题，并将每个问题映射到Web内容辅助功能准则(WCAG)。 对于每个问题，它都会在&#x200B;**如何修复问题**&#x200B;下显示准则、对用户的影响、失败的元素以及它们在页面上的显示位置，并提供人工智能生成的建议。 自动部署修补程序需要Sites Optimizer Ultimate。 否则，**请求审批**&#x200B;会向AEM站点管理员发送一封包含修复详细信息的电子邮件。

### Personal Agent Optimization (beta)

Personal Agent Optimization在Beta版中提供，供合作创新客户使用。 它显示哪些个人代理访问您的网站以及他们在哪里失败，通过让真正的代理测试您的关键任务来评估网站的准备情况，并建议修复它发现的每个问题。 **就绪**&#x200B;选项卡将得分分为本文涵盖的相同领域：访问、读取和交互，以及&#x200B;**代理测试**&#x200B;得分。

![AEM Sites Optimizer中演示站点frescopa.coffee的“准备就绪”选项卡上的“个人代理优化”页面标记了示例数据。 Muse在2026年11月12日进行的5项任务测试得出准备程度得分为51（满分100）。 得分分为Access 14.4（满分为25）、Read 15.5（满分为25）、Interact 6.2（满分为25）和Agent test 15（满分为25）。 一条注释显示，在上一次测试中，Muse完成了5项任务中的2项，并带有指向19个高优先级修复的链接。](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*个人代理优化（测试版）中的“就绪”选项卡。 frescopa.coffee是Adobe的演示站点，数字是示例数据。 [查看全尺寸屏幕快照](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png)。*

要查看您自己的站点为个人代理准备的就绪情况，请在sitesoptimizer.live[&#128279;](https://sitesoptimizer.live/)上运行免费检查。 输入您的域；无需登录。

## 常见问题解答 {#faq}

### 你能让私人经纪人进来而不让每个机器人进来吗？

可以，只要您的CDN或防火墙能够检查谁在询问。 由于某些代理使用普通浏览器用户代理，因此仅基于用户代理的规则无法将其排除。 某些代理使用Web机器人身份验证签署其请求，您的CDN可以验证此签名。 OpenAI，例如[文档](https://developers.openai.com/commerce/agent-access)，可以对ChatGPT云浏览器的请求进行签名，并且Akamai、Cloudflare、HUMAN和Vercel会自动验证这些签名。 Cloudflare还允许您[按类别](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)管理AI流量：搜索、代理和培训。

### 是否需要llms.txt或WebMCP？

不一定。 两者都值得检验，但都尚未得到证实。 [llms.txt](https://llmstxt.org/)是有关Markdown文件的建议，可帮助代理使用网站，它还建议提供网页的Markdown版本。 [WebMCP](https://webmachinelearning.github.io/webmcp/)是来自W3C社区组的草稿JavaScript API，它允许网站向代理提供其功能作为他们可以调用的工具。 将两者都视为试验：添加一个，然后测量更改情况。

## 相关文档 {#related-documentation}

* [开始使用 AEM Sites Optimizer](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [无障碍问题机会](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web 内容无障碍准则（WCAG）2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI开发人员文档：代理访问](https://developers.openai.com/commerce/agent-access)
* [Cloudflare changelog：用于管理AI流量的新选项](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [llms.txt建议](https://llmstxt.org/)
* [WebMCP草稿规范](https://webmachinelearning.github.io/webmcp/)

## 关于作者

**Quentin Yacoub**，SEO/地理专家

Quentin Yacoub是一位SEO和GEO专家，在AEM Sites Optimizer的工程团队中担任领域专家。
