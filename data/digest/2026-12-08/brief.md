**今日可核验的增量集中在版本与成本：规模宣称仍欠一份可复算的账单**

今日入选条目全带原文实质读数，但分量不同：Cohere 的 Nano 版是 450 million parameters，Ladybird 一周 10,000 日活、3,762 份报告，都能回查工程进度；另一端，Grok 5 的 6万亿与 10万亿参数仍属未发布宣称，agent swarm 被标出 1.23 万～32.8 万美元、调查方反花约 40 万美元。张力在此：叙事越宏大，越缺可复算的账单；能进流水线的反倒是版本号与计数。

2026-12-08 · 入报 10 条 · 信源 181/185

今日主线：
• 成本先于能力被明码标价
• 能落地的只剩版本与参数
• 规模宣称必须配可证伪阈值
• 版本号是工程进度的硬凭据
• 开放权重把部署推回本机

重点条目（含关键数字与下一步动作）：
• [4.0.1] 工程笔记给出 Violin v4.0.1 开源监督式 pentest profile 的评估方法，用于 Hermes Agent 的 agent 化渗透测试工具
  → 跑 1 次本地评估：若 4.0.1 profile 的评估项无法映射到现有 agent 工具的 3 个以上可测字段，则判定该笔记暂不接入。
  https://dev.to/daniel_hayler_ba3a2d46917/how-to-evaluate-an-agentic-pentest-toolsecuritypentestingaiopensource-4d7g
• [26.4] Meta 把 Muse AI 接入 CarPlay，会话从 iPhone 同步，但无法控制车辆或手机功能，源自 Apple iOS 26.4 开放第三方 AI 应用
  → 若 iOS 26.4 后续版本中 Muse 仍无 1 项车辆或手机控制权限，判定其为纯会话入口，不纳入系统级 agent 能力清单。
  https://www.macrumors.com/2026/12/07/meta-muse-carplay
• [6万亿, 10万亿] 智源社区转述马斯克曾宣称 Grok 5 将以 6万亿参数成为最强 AI，现启动 10万亿参数训练并整合 SpaceX 积累 25年的工程数据
  → 若 2 个季度内官方仍未发布 10万亿参数模型或训练日志，判定 6万亿 / 10万亿为营销宣称，从模型能力基线移除。
  https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652747328&idx=2&sn=ff1beac2b8d2a258aca69352842b33f7&chksm=f0386f7d3e633819e6b1cf03d7d60fab4e779ba8a938a4f4c82e153c09e55e5dfe620dc556fb&scene=0&xtrack=1
• [450 million parameters] Cohere 以 Apache 2.0 发布 Transcribe 2 与 Transcribe 2 Nano 开放权重语音识别模型，Nano 版在 450 million parameters 下超过数个商用 API
  → 跑 1 次本机转写：若 450 million parameters 的 Nano 版在无 GPU 机器上处理 1 小时音频超时，则判定本机路径不可行，改走私有云。
  https://cohere.com/blo