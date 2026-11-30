**今天能逐字核验的只剩版本号与百分比：两个 98% 级降本仍是单方基准，而未分流率与泄露率反倒给出了能写进验收的硬边界**

今天真正能逐字回原文的读数集中在版本号与比率：Claude Code 2.1.333、iOS 与 watchOS 27.3、GitHub 私有漏洞报告 85,520 份且为上年 8.4 倍、遗忘压测 72.8%–84.3% 的泄露率。张力在两处：98% 与 98.9% 两个降本主张都出自单方基准，缺独立复现；而 28.5% 升到 37.6% 的未分流比例、15 seconds 的端侧转录窗口，反倒是能直接写进验收条件的硬边界。

2026-12-01 · 入报 10 条 · 信源 179/185

今日主线：
• 98% 与 98.9% 不是同一种证据
• 版本号比功能描述更可复核
• 配额用量被做成了可视化基础设施
• 高遗忘得分挡不住对抗提示
• 上报量暴涨，未分流比例反升

重点条目（含关键数字与下一步动作）：
• [2.1.333, 429] Claude Code 发布 v2.1.333，为 /code-review 增加 REVIEW.md 支持，并在 429 响应里补上 spend_limit_reached 错误码
  → 构造 1 次 spend_limit_reached 响应；若重试 3 次仍返回同一错误码则判定配额耗尽并停止本轮调度。
  https://github.com/anthropics/claude-code/releases/tag/v2.1.333
• [98.9%] Gortex 宣称在自家基准中把 AI 编码代理读取代码所需 token 最多削减 98.9%
  → 在同一仓库跑 10 次对照查询；若 token 降幅低于 50% 或任务失败率上升，判定厂商基准不成立。
  https://www.geeky-gadgets.com/gortex-codebase-graph-review
• [72.8%, 84.3%] 一项统一框架压测评估六种主流遗忘方法，表现最优者在对抗提示下仍泄露目标信息 72.8%–84.3%
  → 对目标模型跑一组权威宣称式提示；若泄露率超过 5% 则判定遗忘不合格并退回重新训练。
  https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn
• [98%] DoorDash 发文称把 LLM 搜索成本降低 98% 且未损失准确率
  → 取原文博客的成本口径；若 2 周内拿不到与 98% 对应的前后对照数据则判定该读数不可采用。
  https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy
• [27.3] Apple 向开发者放出 iOS 27.3 与 iPadOS 27.3 的第三个测试版，距上一版两周
  → 比对 2 条产品线的 beta 构建号；若 27.3 对应构建号不一致则判定为分叉版本，不做同版假设。
  https://www.macrumors.com/2026/11/30/apple-releases-ios-27-3-beta-3
• [27.3, 15 seconds] Apple 发布 watchOS 27.3 等第