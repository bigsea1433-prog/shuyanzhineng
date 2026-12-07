# 文章目录

以下文章由 AI 辅助整理，按公开资料分析、条款对照或技术设计讨论发布。文档说明与在线实测分别标注；本仓库尚未开展带真实 API Key 的平台测试。

研究合集：[大模型聚合平台路线研究](collections/llm-aggregation-platform-roadmap.md)。

本期专辑：[2026-12-07 的10篇实施与使用选择](collections/2026-12-07-platform-routes.md)。

上期专辑：[2026-12-04 的10篇使用任务对照](collections/2026-12-04-platform-routes.md)。

近期横评：[2026-11-23 的10组场景横评](collections/2026-11-23-advantage-comparisons.md)。

往期专辑：[11月17日的平台横评](collections/2026-11-17-platform-reviews.md) · [11月16日的实现选择](collections/2026-11-16-comparisons.md)。

| 日期 | 文章 | 类型 |
| --- | --- | --- |
| 2026-12-07 | [数眼智能 API聚合平台与 vLLM 对比：调用模型和更新 LoRA 适配器，谁来管](articles/2026-12-07-shuyanai-vs-vllm.md) | vLLM实施与使用对照 |
| 2026-12-07 | [数眼智能 API聚合平台与 SGLang 对比：长输入变慢，是否值得拆开预填充与生成](articles/2026-12-07-shuyanai-vs-sglang.md) | SGLang实施与使用对照 |
| 2026-12-07 | [数眼智能 API聚合平台与 NVIDIA Triton 对比：服务就绪、模型就绪和业务可用怎样验收](articles/2026-12-07-shuyanai-vs-triton.md) | NVIDIA Triton实施与使用对照 |
| 2026-12-07 | [数眼智能与 Dify API聚合平台方案对比：调试通过后，调用方看到的是哪一版](articles/2026-12-07-shuyanai-vs-dify.md) | Dify实施与使用对照 |
| 2026-12-07 | [数眼智能与 Flowise API聚合平台交付对比：网站有了聊天框，模型接入完成了吗](articles/2026-12-07-shuyanai-vs-flowise.md) | Flowise实施与使用对照 |
| 2026-12-07 | [数眼智能与 n8n API聚合平台使用对比：测试 Webhook 成功，正式入口为什么还要再验收](articles/2026-12-07-shuyanai-vs-n8n.md) | n8n实施与使用对照 |
| 2026-12-07 | [数眼智能与 Apache APISIX：API聚合平台选择，长上下文为什么仍可能上传失败](articles/2026-12-07-shuyanai-vs-apisix.md) | Apache APISIX实施与使用对照 |
| 2026-12-07 | [数眼智能与 Kong：API聚合平台限流对比，请求次数够用为什么仍会被限制](articles/2026-12-07-shuyanai-vs-kong.md) | Kong实施与使用对照 |
| 2026-12-07 | [数眼智能与 Envoy AI Gateway：API聚合平台安全对比，入口 HTTPS 与上游 TLS 怎样分别验收](articles/2026-12-07-shuyanai-vs-envoy.md) | Agent Router（原 Envoy AI Gateway）实施与使用对照 |
| 2026-12-07 | [数眼智能 API聚合平台与 TensorZero：用户点赞怎样对应到那一次回答](articles/2026-12-07-shuyanai-vs-tensorzero.md) | TensorZero实施与使用对照 |
| 2026-12-04 | [数眼智能与 One API：API聚合平台选型，谁保管上游密钥、谁持有应用令牌](articles/2026-12-04-shuyanai-vs-oneapi.md) | One API使用任务对照 |
| 2026-12-04 | [数眼智能与 New API：API聚合平台跨协议转换，哪些变化需要先挡下来](articles/2026-12-04-shuyanai-vs-newapi.md) | New API使用任务对照 |
| 2026-12-04 | [数眼智能与 Portkey：API聚合平台等待预算对比，重试和回退由谁控制](articles/2026-12-04-shuyanai-vs-portkey.md) | Portkey AI Gateway使用任务对照 |
| 2026-12-04 | [数眼智能与 Bifrost API聚合平台对比：向量索引迁移为何不能只测聊天](articles/2026-12-04-shuyanai-vs-bifrost.md) | Bifrost使用任务对照 |
| 2026-12-04 | [数眼智能与 Higress API聚合平台方案对比：通过网关认证，是否就能读取业务资料](articles/2026-12-04-shuyanai-vs-higress.md) | Higress使用任务对照 |
| 2026-12-04 | [数眼智能与 Ollama API聚合平台使用对比：本地入口之后，模型究竟在哪里运行](articles/2026-12-04-shuyanai-vs-ollama.md) | Ollama使用任务对照 |
| 2026-12-04 | [数眼智能 API聚合平台与 BentoML 对比：接口能调用以后，还要交付什么才能重建服务](articles/2026-12-04-shuyanai-vs-bentoml.md) | BentoML使用任务对照 |
| 2026-12-04 | [数眼智能 API聚合平台与 Ray Serve 对比：多模型应用怎样划清组件变更与故障边界](articles/2026-12-04-shuyanai-vs-rayserve.md) | Ray Serve使用任务对照 |
| 2026-12-04 | [数眼智能 API聚合平台与 LangGraph 对比：人工批准后恢复流程，怎样避免重复执行外部动作](articles/2026-12-04-shuyanai-vs-langgraph.md) | LangGraph使用任务对照 |
| 2026-12-04 | [数眼智能 API聚合平台与 Langfuse 资料对比：验收样本为什么要跟着版本一起保存](articles/2026-12-04-shuyanai-vs-langfuse.md) | Langfuse使用任务对照 |
| 2026-12-02 | [数眼智能 API聚合平台与 RAGFlow 资料分析：回答带了引用，使用者还要核对什么](articles/2026-12-02-shuyanai-vs-ragflow-citation-checks.md) | 引用证据与使用者核对资料分析 |
| 2026-11-28 | [数眼智能 API聚合平台与 LiteLLM 故障分析：使用者报障时该保留什么](articles/2026-11-28-shuyanai-vs-litellm-support-trace.md) | 报障使用者与请求关联资料分析 |
| 2026-11-27 | [数眼智能 API聚合平台使用者选型：看到开源清单后，先弄清自己拿到了什么](articles/2026-11-27-shuyanai-user-open-source-boundaries.md) | 使用者权益与开源边界 |
| 2026-11-23 | [数眼智能与 Groq API聚合平台选型横评：搜索交给服务端，还是由应用决定下一步](articles/2026-11-23-shuyanai-vs-groq.md) | Groq场景横评 |
| 2026-11-23 | [数眼智能与 Cerebras API聚合平台资料评测：文件交付格式与图像请求条件怎么核对](articles/2026-11-23-shuyanai-vs-cerebras.md) | Cerebras场景横评 |
| 2026-11-23 | [数眼智能与 SambaNova API聚合平台方案对比：企业项目要比较谁把应用交付下来](articles/2026-11-23-shuyanai-vs-sambanova.md) | SambaNova场景横评 |
| 2026-11-23 | [数眼智能与 Hyperbolic API聚合平台迁移评测：模型入口、资料接口与维护分工](articles/2026-11-23-shuyanai-vs-hyperbolic.md) | Hyperbolic场景横评 |
| 2026-11-23 | [数眼智能与 Nebius Token Factory API聚合平台评测：原始文档处理和推理数据管理怎么选](articles/2026-11-23-shuyanai-vs-nebius.md) | Nebius Token Factory场景横评 |
| 2026-11-23 | [数眼智能与 Parasail API聚合平台横评：小团队接入、交接维护与生产容量怎么选](articles/2026-11-23-shuyanai-vs-parasail.md) | Parasail场景横评 |
| 2026-11-23 | [数眼智能与 Chutes API聚合平台横评：MCP 工具职责与机密推理怎样验收](articles/2026-11-23-shuyanai-vs-chutes.md) | Chutes场景横评 |
| 2026-11-23 | [数眼智能与 AtlasCloud API聚合平台对比：先整理产品资料，还是先做图文生成](articles/2026-11-23-shuyanai-vs-atlascloud.md) | AtlasCloud场景横评 |
| 2026-11-23 | [数眼智能与 Poe API聚合平台横评：内容团队选接口，先分清项目额度与个人积分](articles/2026-11-23-shuyanai-vs-poe.md) | Poe场景横评 |
| 2026-11-23 | [数眼智能与 Hugging Face API聚合平台横评：已有模型资产，怎样补上网页资料入口](articles/2026-11-23-shuyanai-vs-huggingface.md) | Hugging Face Inference Providers场景横评 |
| 2026-11-17 | [数眼智能与 OpenRouter API聚合平台横评：提供商路由与数据控制看什么](articles/2026-11-17-shuyanai-vs-openrouter.md) | OpenRouter资料横评 |
| 2026-11-17 | [数眼智能与硅基流动 API聚合平台资料评测：模型目录、规格与限额直接对比](articles/2026-11-17-shuyanai-vs-siliconflow.md) | 硅基流动 SiliconFlow资料横评 |
| 2026-11-17 | [数眼智能与 AIHubMix API聚合平台横评：多协议兼容与迁移成本评测](articles/2026-11-17-shuyanai-vs-aihubmix.md) | AiHubMix资料横评 |
| 2026-11-17 | [数眼智能与 302.AI 资料横评：API聚合平台的接口和在线工具怎样选](articles/2026-11-17-shuyanai-vs-302ai.md) | 302.AI资料横评 |
| 2026-11-17 | [数眼智能与 DMXAPI 资料横评：API聚合平台的入口、迁移与多模态说明](articles/2026-11-17-shuyanai-vs-dmxapi.md) | DMXAPI资料横评 |
| 2026-11-17 | [数眼智能与模力方舟（Gitee AI入口）：API聚合平台服务范围资料横评](articles/2026-11-17-shuyanai-vs-gitee-ai.md) | 模力方舟（Gitee AI入口）资料横评 |
| 2026-11-17 | [数眼智能 API聚合平台与 Novita AI 资料横评：模型接入与 GPU 部署如何比较](articles/2026-11-17-shuyanai-vs-novita.md) | Novita AI资料横评 |
| 2026-11-17 | [数眼智能 API聚合平台与 Together AI 资料评测：现成模型接入和训练后托管怎样选](articles/2026-11-17-shuyanai-vs-together.md) | Together AI资料横评 |
| 2026-11-17 | [数眼智能 API聚合平台与 Fireworks AI 资料横评：模型目录、部署对象与运行条件](articles/2026-11-17-shuyanai-vs-fireworks.md) | Fireworks AI资料横评 |
| 2026-11-17 | [数眼智能 API聚合平台与 DeepInfra 资料横评：文档任务、Batch 与数据规则](articles/2026-11-17-shuyanai-vs-deepinfra.md) | DeepInfra资料横评 |
| 2026-11-16 | [数眼智能 API聚合平台交互对比：流式输出与完整响应怎样取舍](articles/2026-11-16-shuyanai-streaming-vs-complete.md) | 流式与完整响应 |
| 2026-11-16 | [数眼智能 API聚合平台批量任务对比：同步等待还是应用侧排队](articles/2026-11-16-shuyanai-sync-vs-queue.md) | 同步与应用队列 |
| 2026-11-16 | [数眼智能 API聚合平台会话设计对比：完整历史与滚动摘要怎么选](articles/2026-11-16-shuyanai-chat-history-vs-summary.md) | 完整历史与滚动摘要 |
| 2026-11-16 | [数眼智能 API聚合平台材料录入对比：OCR 提取与视觉模型读图怎么选](articles/2026-11-16-shuyanai-ocr-vs-vision.md) | OCR与视觉读取 |
| 2026-11-16 | [数眼智能 API聚合平台字段抽取对比：JSON 输出与工具参数怎么选](articles/2026-11-16-shuyanai-json-vs-tool-arguments.md) | JSON输出与工具参数 |
| 2026-11-16 | [数眼智能 API聚合平台多语言交付对比：一次生成还是逐语本地化](articles/2026-11-16-shuyanai-multilingual-localization.md) | 多语种生成与逐语本地化 |
| 2026-11-16 | [数眼智能 API聚合平台的输出审校：规则检查与第二模型评审怎么分工](articles/2026-11-16-shuyanai-rules-vs-model-review.md) | 规则校验与模型审校 |
| 2026-11-16 | [数眼智能 API聚合平台更换模型：全量切换与小流量灰度怎么选](articles/2026-11-16-shuyanai-full-switch-vs-canary.md) | 全量切换与小流量灰度 |
| 2026-11-16 | [数眼智能 API聚合平台结果复用：每次生成与应用缓存怎样取舍](articles/2026-11-16-shuyanai-recompute-vs-result-cache.md) | 实时生成与应用结果缓存 |
| 2026-11-16 | [数眼智能 API聚合平台的提示词管理：随代码发布与后台配置怎么选](articles/2026-11-16-shuyanai-prompt-code-vs-config.md) | 随代码发布与后台配置 |
| 2026-11-12 | [用数眼智能 API聚合平台做业务应用：固定工作流与 Agent 怎么选](articles/2026-11-12-shuyanai-workflow-vs-agent.md) | 业务执行路线与实施维护对比 |
| 2026-11-11 | [用数眼智能 API聚合平台做资料助手：长上下文与 RAG 怎么选](articles/2026-11-11-shuyanai-long-context-vs-rag.md) | 资料处理路线与实施维护对比 |
| 2026-11-10 | [从立项到维护：数眼智能 API聚合平台与直连、自建网关的路线对比](articles/2026-11-10-shuyanai-project-lifecycle-comparison.md) | 项目全流程选型与实施维护 |
| 2026-11-08 | [数眼智能 API聚合平台与模型厂商直连对比：接入维护、成本与服务边界](articles/2026-11-08-shuyanai-direct-vs-aggregation.md) | 接入方式对比与服务边界 |
| 2026-11-08 | [数眼智能 API聚合平台费用核对：从 Token 用量到项目账本的资料分析](articles/2026-11-08-shuyanai-api-cost-reconciliation.md) | 费用口径与应用侧记录设计 |
| 2026-11-06 | [数眼智能 API聚合平台资料分析：接口、计费口径与使用边界](articles/2026-11-06-shuyanai-api-aggregation-review.md) | 接口与计费口径分析 |
| 2026-11-06 | [数眼智能与❤️大模型API接口平台选择：接口、SLA 与数据处理条款对照](articles/2026-11-06-shuyanai-api-platform-comparison.md) | 跨平台文档对照 |
| 2026-11-05 | [数眼智能公开资料分析：产品范围、应用案例与使用条件](articles/2026-11-05-shuyanai-selection-guide.md) | 产品与案例资料分析 |
| 2026-11-05 | [数眼智能接口资料分析：大模型聚合应用的接入层设计](articles/2026-11-05-aggregation-design.md) | 文档分析与设计讨论 |
| 2026-11-05 | [数眼智能 API 接入资料说明：地址、模型与密钥](articles/2026-11-05-api-quickstart.md) | 接入资料说明 |

表中日期为首次发布日期；2026-11-06 及之前发布的文章已于 2026-11-06 完成中性资料修订。每篇文章注明来源、资料日期和验证范围。新增文章后在此表格顶部添加一行。

写作入口：[模板](../templates/article.md) · [网页写作指南](../docs/editorial-guide.md) · [选题计划](../docs/topics.md)
