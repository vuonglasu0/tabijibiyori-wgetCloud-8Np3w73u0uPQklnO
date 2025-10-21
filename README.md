最近在疯狂的玩 n8n，也越来越发现他的强大之处了。

同时也感叹目前的 AI 生态真的很完善，而且 AI 的成果也越来越好了，甚至可以超过很多普通人。

这不，今天刚搭建了一个：**一键生成小红书爆款文章，并自动发布的工作流**。最开始对生成的效果没抱太多希望，但生成之后，我觉得用他来运营小号绰绰有余。

一起来看看他的生成效果，还有具体的实现吧。

## 视频展示

[https://www.bilibili.com/video/BV12TWoz7EDf/](https://github.com)

## 实现核心

1. 通过专业的提示词，通过 DeepSeek 生成文章标题、正文、标签、以及配套图片的描述词。
2. 通过即梦 AI 生成图片。
3. 通过 JS 代码提炼核心参数。
4. 将生成的内容发送给本地 Spring AI Alibaba 服务。
5. Spring AI Alibaba 调用小红书 MCP 一键发布文章。

## 执行效果

最终出现这样的日志就说明发布成功了：

![1](https://img2024.cnblogs.com/blog/172074/202510/172074-20251021221750426-414793971.png)

生成效果：

![2](https://img2024.cnblogs.com/blog/172074/202510/172074-20251021221758279-323385373.png)

> 本文已收录到我的技术小站 [www.javacn.site](https://github.com):[蓝猫加速器](https://lanmaovqn.com)，其中包含的内容有：Spring AI、Spring AI Alibaba、LangChain4j、Dify、Coze、N8N、智能体（AI Agent）、MCP、Function Call、RAG、向量数据库、Prompt、多模态、向量数据库、嵌入模型、AI 常见面试问题等内容。
