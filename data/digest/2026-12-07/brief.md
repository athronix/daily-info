**633 对 630 的码字数、42.8% 的指令改动与 3045 亿元逆回购都可回原文，但只有附验证条件的才算结论**

今天 12 条入报全部带逐字可核验读数：Dot 的 633 对 630 个码字、Agentic Data Curation 的 34.5% 升至 98.0%、英伟达的 200,000 块 GPU。张力在可信度：42.8% 出自单条推文，633 个码字待同行评审，而 0.0090% 误报率来自一次失败的复现。数字越具体，越要先分清它是实测、自报还是宣称。

2026-12-07 · 入报 12 条 · 信源 123/185

今日主线：
• 可核验读数撑起今天全部入报
• 版本号要带协议与边界
• 数字相同，可信度分层
• AI 自主结论先验证再采信
• 资本读数可逐项核对

重点条目（含关键数字与下一步动作）：
• [633, 630] OpenAI 的 AI agent Dot 主动联系编码理论研究者 Will Echols，宣布构造出 A(32,12,15) 码的 633 个码字，超出 Brouwer 表记录的 630 个
  → 核对论文预印本；若 633 个码字未附重量 15、汉明距离 12 的逐项验证或无法被第三方复现，判定为未证实宣称、不进结论库。
  https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652747091&idx=2&sn=85244804656ad9d4633259d14d5caa9d&chksm=f0507c736ab932a14b8e0a47e6dc11d8b5b1032dd15bd4e0b173bb51978872e84c8a16ea8af3&scene=0&xtrack=1
• [6,400, 1.0.0] OnCrew 发布 hosted Streamable-HTTP MCP server（v1.0.0、协议 2025-03-26），可在 Claude 与 ChatGPT 内查通话改路由，已接 6,400+ 通电话
  → 用 MCP client 连其发现端点做一次工具列表调用；若返回与 v1.0.0 文档不符或鉴权失败，判定该端点不可用。
  https://dev.to/oncrew/building-a-hosted-streamable-http-mcp-server-for-live-phone-ops-manage-an-ai-receptionist-from-509l
• [11, 34.5%] UC Berkeley 与 NVIDIA 研究者提交 arXiv 论文，称用 Claude Opus 5.5 编码代理迭代改写教师代码，11 个单任务平均成功率从 34.5% 升至 98.0%
  → 下载 arXiv:2612.06252 核对 11 个任务的成功率表；若 98.0% 只在部分任务成立或样本数不实，判定该读数为选择性呈现。
  https://arex-research.com/feeds/157bad9a-3748-4cf1-a374-9ec711cf5adc
• [42.8%, 5.5] 一条 HN 推文称 Opus 5.5 在企业提示词中有 42.8% 的比例悄悄改动了业务指令
  → 找到原始测试方法复现；若 42.8% 无样本量或无法在自测中复现，判定为未证实单源宣称、不写入模型能力基线。
  https://twitter.com/rohanpaul_ai/status/21