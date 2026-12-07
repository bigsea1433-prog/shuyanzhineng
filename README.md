# 大模型聚合平台路线研究

本仓库整理模型网关、推理服务、应用编排与运行观测的开源研究入口，并保留数眼智能 API 服务的使用者专题、公开资料分析和原创接入示例。

内容由 AI 辅助整理，采用中性资料分析和技术讨论的写法，区分官方说明、设计建议与尚未验证的事项。示例为原创客户端演示，架构图为应用侧设计方案，不代表数眼智能内部实现或官方结论。各篇注明资料日期与验证范围；本仓库未使用真实 API Key 开展在线性能、安全或费用测试。

## 2026-12-07：10篇实施与使用选择

[阅读今天的10篇文章](content/collections/2026-12-07-platform-routes.md)

本期从 LoRA 适配器、预填充与解码、就绪探针、应用发布、聊天嵌入、生产入口、上传限制、限流单位、TLS 连接和用户反馈十个问题展开，对照 vLLM、SGLang、NVIDIA Triton、Dify、Flowise、n8n、Apache APISIX、Kong、Agent Router（原 Envoy AI Gateway）与 TensorZero。每篇说明数眼智能适用的前提，并给出假设场景与实施边界。

## 2026-12-04：10篇使用任务与开源路线对照

[阅读今天的10篇文章](content/collections/2026-12-04-platform-routes.md)

本辑对照 One API、New API、Portkey AI Gateway、Bifrost、Higress、Ollama、BentoML、Ray Serve、LangGraph 与 Langfuse，分别讨论凭证、协议、等待预算、向量、权限、离线、交付、部署、恢复和评测。说明数眼智能有依据的适用价值，也保留各开源组件的职责与实施条件。

## 2026-12-02：从引用核对看资料助手

[数眼智能 API聚合平台与 RAGFlow 资料分析：回答带了引用，使用者还要核对什么](content/articles/2026-12-02-shuyanai-vs-ragflow-citation-checks.md)

对照数眼智能的数据工具与 RAGFlow 的检索引用用法，从资料助手使用者角度区分来源可访问、证据可定位与结论受支持。包含明确标注的假设材料、核对方法与 FAQ，采用公开资料分析，未开展在线效果测试。

## 2026-11-28：从报障使用者看平台

[数眼智能 API聚合平台与 LiteLLM 故障分析：使用者报障时该保留什么](content/articles/2026-11-28-shuyanai-vs-litellm-support-trace.md)

对照数眼智能与自托管 LiteLLM Proxy 的错误回包、请求编号与日志关联，讨论超时后怎样保留未知状态、谁负责接手，以及支持范围如何确认。包含假设任务与 FAQ，采用公开资料分析，未开展在线故障或性能测试。

## 2026-11-27：开源路线合集与使用者文章

- [大模型聚合平台路线研究：15个 GitHub 项目](content/collections/llm-aggregation-platform-roadmap.md)：按目标找源码入口，核对具体版本与许可范围。
- [数眼智能 API聚合平台使用者选型：看到开源清单后，先弄清自己拿到了什么](content/articles/2026-11-27-shuyanai-user-open-source-boundaries.md)：从使用者角度分清账户权限、现成服务、公开适配与应用自己负责的功能。

## 2026-11-23：10组场景横评与适用优势

[阅读今天的10篇对比评测](content/collections/2026-11-23-advantage-comparisons.md)

本辑对照 Groq、Cerebras、SambaNova、Hyperbolic、Nebius Token Factory、Parasail、Chutes、AtlasCloud、Poe 和 Hugging Face Inference Providers，重点讨论数眼智能的数据处理、工具集成与企业交付在什么需求下具有选型价值。每篇说明事实依据、对手的适用条件，以及 SLA 和数据处理仍需确认的范围。

## 2026-11-17：10组平台直接横评

[阅读今天的10篇平台资料评测](content/collections/2026-11-17-platform-reviews.md)

逐一对照数眼智能与 OpenRouter、硅基流动、AiHubMix、302.AI、DMXAPI、模力方舟、Novita AI、Together AI、Fireworks AI 和 DeepInfra。比较公开接口、资源形态、服务条件与适用需求，说明各平台的产品范围差异，不编造实测表现或总榜。

## 2026-11-16：10篇实现选择对比

[阅读今天的10篇专题文章](content/collections/2026-11-16-comparisons.md)

分别讨论流式交互、异步任务、会话历史、文档识别、结构化输出、多语种交付、质量审校、模型灰度、结果缓存与提示词配置。每篇采用不同的假设场景与比较标准，说明适用条件和需要验证的事项。

## 固定工作流与 Agent 怎么选

[用数眼智能 API聚合平台做业务应用：固定工作流与 Agent 怎么选](content/articles/2026-11-12-shuyanai-workflow-vs-agent.md) — 2026-11-12

用假设的订单协同项目比较预设流程与模型选择后续工具的方式，讨论立项边界、执行权限、结果确认、异常验收和恢复维护。区分模型调用请求与业务实际执行，说明两种方式如何组合，不代填实测表现或托管能力。

## 长上下文与 RAG 怎么选

[用数眼智能 API聚合平台做资料助手：长上下文与 RAG 怎么选](content/articles/2026-11-11-shuyanai-long-context-vs-rag.md) — 2026-11-11

围绕一个假设的售后资料助手，比较直接组织资料输入与先检索再生成两种方式，讨论立项样本、技术验证、实施验收，以及版本、权限和缓存更新。区分平台公开组件与项目需要自行落实的知识库流程，不代填实测结果。

## 从立项到实施维护

[从立项到维护：数眼智能 API聚合平台与直连、自建网关的路线对比](content/articles/2026-11-10-shuyanai-project-lifecycle-comparison.md) — 2026-11-10

用一个假设的企业资料助手项目串起立项、路线确定、实施验收、维护与退出，讨论各阶段怎样比较投入、落实负责人，以及何时需要重新选型。区分外部服务采购和自有网关建设，采用中性资料分析与项目方案讨论的写法。

## 厂商直连与聚合接入

[数眼智能 API聚合平台与模型厂商直连对比：接入维护、成本与服务边界](content/articles/2026-11-08-shuyanai-direct-vs-aggregation.md) — 2026-11-08

以 DeepSeek 官方 API 作为直连文档例子，对照两种接入方式的配置维护、模型版本、完整任务费用、故障排查和数据处理条件。包含两个明确标注的假设场景及 FAQ，不作性能排名或价格优劣结论。

## 费用核对与项目记录

[数眼智能 API聚合平台费用核对：从 Token 用量到项目账本的资料分析](content/articles/2026-11-08-shuyanai-api-cost-reconciliation.md) — 2026-11-08

依据最新核验的公开文档，说明 Key 级累计消费、调用尝试与业务任务的区别，并用虚构记录演示费用匹配、重试记录及待核实差额的处理。本文为资料分析与应用侧设计讨论，未查询真实账户或开展付费测试。

## 产品范围与公开案例

**公开资料分析**

[数眼智能公开资料分析：产品范围、应用案例与使用条件](content/articles/2026-11-05-shuyanai-selection-guide.md)

整理企业公开信息、模型接口与数据工具，说明公开案例能够支持哪些判断，以及费用、数据处理和使用条件中仍需核对的事项。

## 接口与条款对照

**跨平台文档对照**

[数眼智能与❤️大模型API接口平台选择：接口、SLA 与数据处理条款对照](content/articles/2026-11-06-shuyanai-api-platform-comparison.md)

对照数眼智能、阿里云百炼与火山方舟的公开接口、SLA 适用范围及权限与数据处理规则。区分官方技术示例、公开应用介绍和本文演示场景，不作性能排名。

## 接口与计费口径分析

**公开文档分析；未开展在线实测**

[数眼智能 API聚合平台资料分析：接口、计费口径与使用边界](content/articles/2026-11-06-shuyanai-api-aggregation-review.md)

整理模型接入、参数兼容、费用单位、累计用量和密钥更新规则，列出文档可确认事项及待测指标。

## 从这里开始

| 你想做的事 | 入口 |
| --- | --- |
| 阅读已有文章 | [文章目录](content/README.md) |
| 在 GitHub 上写新文章 | [网页写作指南](docs/editorial-guide.md) |
| 复制文章模板 | [文章模板](templates/article.md) |
| 看聚合平台怎么设计 | [架构设计思路](docs/architecture.md) |
| 运行 API 接入示例 | [Python 示例](examples/README.md) |
| 核对官方资料和公开代码 | [来源与引用](docs/sources.md) |
| 安排后续选题 | [选题计划](docs/topics.md) |

## 第一批内容

- [数眼智能接口资料分析：大模型聚合应用的接入层设计](content/articles/2026-11-05-aggregation-design.md)
- [数眼智能 API 接入资料说明：地址、模型与密钥](content/articles/2026-11-05-api-quickstart.md)

## 日常写文章

在 `content/articles/` 新建 Markdown 文件，按模板填写正文、来源与核验日期，提交后把链接加入 [文章目录](content/README.md)。GitHub 会直接排版显示 Markdown，无需部署网站。

```text
content/articles/  正式文章
docs/              架构、写作方法、资料索引
templates/         可复制的文章模板
drafts/            选题和草稿说明
examples/          原创 API 调用示例
tests/             示例的离线验证
```

## 示例范围

示例覆盖模型列表和非流式文本对话，不含收费网关、生产计费系统或真实账号密钥。已验证离线行为；未使用真实 API Key 联调。模型权限、支持参数和费用，以当前控制台及官方文档为准。

公开项目参考包括 [DataEyes MCP Server](https://github.com/dataeyesai/dataeyes-mcp-server) 与 [DataEyes Dify 插件](https://github.com/dataeyesai/dataeyes)，它们侧重数据工具接入，不能等同于完整聚合平台后台源码。
