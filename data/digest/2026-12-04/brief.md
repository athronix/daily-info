**17 个新 connector 与 0.39-second 延迟都能回原文，5,650 台引擎与 ~90% 降本却缺基线**

今天能逐字回原文的读数是 17 个新增 connector、0.39-second 延迟与版本号 0.40.20：GitHub Copilot 用 GitHub 验证的 MCP server 把可连服务扩到 30 多个。张力在两处：RailCall 的 5,650 台引擎与 ~90% 降本、Amazon Ergo 的 1.1 万亿参数都只有单源宣称、不给基线；而 $499 与 $549 的差价反倒能分项核对。

2026-12-04 · 入报 12 条 · 信源 182/185

今日主线：
• 连接入口涨到 30，延迟要单独计量
• 版本号与秒级延迟最可回原文
• 价格能分项核对，估值只能整体看
• 大数缺基线，宣称就落不了地
• 计数与单位让规模可复核

重点条目（含关键数字与下一步动作）：
• [0.39-second] Ai2 发布 MolmoWeb 2 与 DR Tulu 2 开放 agent 家族，Google 的 Gemini 4 Live 语音延迟为 0.39-second
  → 本地复测语音首响应；若延迟高于 0.39 秒或摘要未给负载条件，判定该读数不可用于容量模型。
  https://dev.to/githubopensource/visual-web-agents-low-latency-voice-runtimes-and-open-world-models-4pb8
• [0.40.20, 4B] ollama v0.40.20 加入 Medgemma 2 与 Ai2 的 Molmo 3（4B、8B 两种规模），并注明 Molmo 3 当前只支持 Apple silicon
  → 本地对 4B 与 8B 各跑 1 次 ollama run molmo3；若任一规模启动失败或平台不符，判定该版不进本地基线。
  https://github.com/ollama/ollama/releases/tag/v0.40.20-rc3
• [17, 30] GitHub Copilot 新增 17 个 connector，均为 GitHub 验证的 MCP server，公开预览并加入已有 30 多个服务
  → 在公开预览中列出这 17 个 connector；若任一非 GitHub-verified MCP server 或缺预览标识，判定该批不进生产白名单。
  https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot
• [1.1 万亿, 1 美元] 一篇中文资讯称亚马逊发布首个开放权重模型 Amazon Ergo，1.1 万亿参数，每百万 token 输入 1 美元、输出 3 美元，每秒 400 个以上输出 token
  → 核对官方模型卡；若查不到 1.1 万亿参数与 1 美元/3 美元定价，判定为单源宣称，不写入模型路由表。
  https://www.oschina.net/news/504039/amazon-ergo
• [$499, $549] Sony 开放翻新 PlayStation 5 Slim 预购，数字版 $499、光驱版 $549，均比新机便宜 $100 并含 12-month 保修
  → 对照官网 $499、$5