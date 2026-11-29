# Lin-chpin

> 工程要落地，人也要找到自己的落点。

**Agent 工程师 / Harness 工程师**，擅长从 0 到 1 把方案落成，也能从 1 到 ∞ 持续迭代、维护复杂系统。

目前求职中。世有伯乐，然后有千里马；期待遇见愿意一起把事情做成的团队。

## 技术博客与内容

- [技术博客]：30+篇原创技术内容，10k+点赞收藏
- **小红书**：`5383107178` · [访问主页](https://www.xiaohongshu.com/user/profile/62bb22a6000000001902b6f4)
  - Harness 实战：Agent 如何测试、诊断、回归和安全演进
  - 上下文工程：长对话、上下文压缩、信息组织与模型缓存
  - 提示词工程：Prompt 设计、验证与迭代
  - 大型 Android 项目的 AI Native 演进实战：RikkaHub Jude 的长期维护、功能踩坑与工程取舍
  - ............未完待续

## 项目作品

### [RikkaHub Jude](https://github.com/Lin-chpin/rikkahub-Jude)

持续维护中的 Android AI 应用：**1000+ 下载、5 个月持续维护、20+ 次版本迭代**。

我把上下文工程、工具调用和成本优化做进了应用的实际功能，并持续随版本维护。这些是已经进入产品、被用户下载使用的能力。

- **动态 Prompt 与上下文装配**：根据任务、会话状态和模型能力动态构造请求内容，减少冗余上下文，显著降低输入 Token 消耗。
- **规模感知的 Agent 工具发现与上下文编排**：根据工具集规模动态切换加载路径——小规模直接装配，大规模结合本地 SQL 索引与 Embedding 语义检索发现候选，再依任务上下文注入所需能力。采用与 Codex、Claude Code 等 Coding Agent 相近的工具发现范式，避免全量 Schema 常驻提示词，把上下文与 Token 预算留给当前任务。
- **多模型缓存命中优化**：研究不同模型供应商的 Prompt Cache 规则、请求字段与字段顺序，优化稳定前缀和会话标识，提升缓存复用率，减少重复输入 Token 与成本。
- [查看 Releases](https://github.com/Lin-chpin/rikkahub-Jude/releases)

### [Agent Evaluation Framework](https://github.com/Lin-chpin/agent-evaluation-framework)

面向 Agent 与 Skill 的自动评测、失败诊断、回归验证和受控演化框架。

与美团后来公开的 Agent 评测实践在 Case/Trace、失败归因、回归资产和发布门禁等方面相互印证。项目已被 AI Agent 大赛收录展示。

- [项目证据与测试结果](https://github.com/Lin-chpin/agent-evaluation-framework/blob/main/BENCHMARK_RESULTS.md)
- [与美团公开方法的时间线与工程对照](https://github.com/Lin-chpin/agent-evaluation-framework/blob/main/docs/agent-evaluation-practice-comparison/README.md)
- **许可说明**：源码公开，采用 PolyForm Noncommercial 许可；商业使用须取得书面授权，详见 [LICENSE](https://github.com/Lin-chpin/agent-evaluation-framework/blob/main/LICENSE)。

### [General-purpose-RAG](https://github.com/Lin-chpin/General-purpose-RAG)

面向企业内部知识咨询与效率提升的白盒 RAG 项目，探索如何把文档知识组织成可检索、可追溯、能辅助回答的知识系统。

涵盖混合检索、语义图谱增强、重排、回答证据检查与可视化检索过程，适合作为企业知识问答和智能咨询的技术框架。
