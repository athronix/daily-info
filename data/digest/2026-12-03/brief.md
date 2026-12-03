**入口在扩、隔离在缩：16 个 agent 仅 5 个默认独占沙箱，v2.1.335 仍把远程 MCP 接进 claude.ai**

今天能逐字回原文的读数是版本号、样本量与阈值：v2.1.335 给 claude mcp add --web 与 110 列宽条件，沙箱矩阵在 16 个 agent 里只找到 5 个默认独占隔离，另一边 74,000 份野生动物报告与 6-tesla 级磁体都带单位。张力在两处：Nemotron 4 的 5 倍吞吐只在标题、1M 上下文只是规格，RailCall 的 90% 被荷兰语与意大利语各写一次；

2026-12-03 · 入报 11 条 · 信源 179/185

今日主线：
• 入口在扩，隔离仍非默认
• 同一个 90% 不算两处佐证
• 倍数与窗口都缺对照条件
• 样本量与场强最可回原文
• 交付口径比缺货二字更实

重点条目（含关键数字与下一步动作）：
• [2.1.335, 110] v2.1.335 版新增 claude mcp add --web，可从终端把远程 MCP server 加为 claude.ai connector，并给 110 列宽窗口加点击看文件
  → 在 110 列宽终端复现 claude mcp add --web；若远程 MCP server 未注册为 claude.ai connector 或 hook 越界未被拦截，判定该版不满足接入条件。
  https://github.com/anthropics/claude-code/releases/tag/v2.1.335
• [16, 5] 一份 AI Agent Safety & Sandboxing Matrix 审计 16 个 agent，称仅 5 个默认把每个 agent 隔离进独立沙箱计算机
  → 下载 Open JSON 逐项核对 16 条记录；若默认独占沙箱的条数不等于 5，则判定矩阵口径不一致、不据此改委派策略。
  https://dev.to/nemoryoliver/2026-ai-agent-safety-sandboxing-matrix-16-agents-audited-open-json-l0f
• [5倍] 英伟达在华盛顿 GTC DC 由副总裁团队发布开源旗舰模型 Nemotron 4，标题称 Super 版 Token 吞吐量最高达 5 倍
  → 核对 Nemotron 4 的 Super 版吞吐测试报告；若找不到 5 倍对应的基线与负载条件，判定为无基线宣称、不写入容量模型。
  https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247957922&idx=1&sn=2273c3f89b70a463078019c864b5c8bd&chksm=e932c2e1d276f4da71be8839b97785e3590967d11069230f4e422aa950899d12c32b32e6ae8c&scene=0&xtrack=1
• [90%] RailCall 荷兰语版参数与模型路由基准宣称，思考、写作与 live builds 的成本低 90%
  → 用同一组 20 个任务对照默认路由；若成本降幅低于 90% 或输出质量下降，判定宣称不成立、不接入路由层。
  https://dev.to/nick_railcall/railcall-nl-parameter-model-routing-benc