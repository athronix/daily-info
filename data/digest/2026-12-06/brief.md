**0.2a0 与 0.40.22 的版本号、166 Tokens/Second 的吞吐都能逐字回原文，25bp 与 100万美元却各自附条件**

今天能逐字回原文的读数是 16-Tool MCP Server、0.2a0、0.40.22 与 22 到 166 Tokens/Second：工具数、版本号、吞吐单位都有边界。张力在两处：华泰证券的 25bp 至 4.00%—4.25% 是研报「预计」，克雷研究所的 100万美元奖金附「先验证正确性与归属权」；而 $199、4.5-inch 与 3.8 反倒能分项核对。数字越具体，越要先看清它是实测、规则还是预测。

2026-12-06 · 入报 7 条 · 信源 182/185

今日主线：
• 版本号能回原文，路径要单记
• 吞吐读数带单位才可比
• 工具数量与规范版本是两类读数
• 规格能分项核对，预测只能整体看
• 规则声明比结果宣称更可核验

重点条目（含关键数字与下一步动作）：
• [16-Tool, 2.2] synthux 开源 AI UX 与 WCAG 2.2 审计方案，在 Chrome 里以本地 AI 搭配 16-Tool MCP Server 检查 Lighthouse 与 axe-core 抓不到的 UX 阻断
  → 列出这 16 个 MCP 工具并各跑 1 次审计；若任一工具无法调用或 WCAG 2.2 条款对不上，判定该方案不进本地基线。
  https://dev.to/synthux/open-sourcing-synthux-ai-ux-wcag-22-audits-in-chrome-local-ai-16-tool-mcp-server-1hci
• [0.2a0] datasette-llm 0.2a0 发布，新增 datasette llm 子命令把标准 LLM 命令带进 Datasette，并说明 Homebrew 或 uv 安装时原先不在 $PATH 的问题
  → 用 uv tool install 装好后跑 datasette llm --help；若 0.2a0 下命令不在 $PATH 或返回非 0，判定该安装方式不进自动化脚本。
  https://simonwillison.net/2026/Dec/5/datasette-llm
• [22, 166] 一篇实践文称把本地 AI 引擎在特定硬件上从 22 提到 166 Tokens/Second，对象是 125B 编码模型
  → 在同一 125B 模型上复测；若吞吐低于 166 Tokens/Second 或摘要未给硬件与量化配置，判定该读数不可用于容量模型。
  https://dev.to/illusiondev/optimizing-local-ai-engines-for-your-hardware-from-22-to-166-tokenssecond-on-a-125b-coding-model-5ei4
• [0.40.22, 0.40.21] v0.40.22-rc0 的变更清单列出 renderers 只暴露 Qwen4 推理档位、Inkling 2 Mini 在 Metal 提速、EmbeddingGemma 2 图像给 280-token 预算
  → 对照 v0.40.21...v0.40.22-rc0 的 Full Changelog；若 280-token 预算或 Inkling 2 Mini 改动查不到，判定该清单为单源转述。
  https://githu