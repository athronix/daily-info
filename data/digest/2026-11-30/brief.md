**今日只收可核验读数：版本、参数量、配额倍数与资金规模都有原文出处，而账号信任与部署许可正成为 agent 落地的显性约束**

今日入选簇里，只有带实质读数的条目进入日报：sqlite-utils 4.2.2 是一次纯修复发布，InternLM 放出 35B 医疗模型权重却未列许可证，Google Antigravity 的 custom-agent 被报告每 token 消耗 4x 配额。数字越具体，边界越清楚——参数规模不等于可部署，配额与账号风险正成为 agent 接入主链路前的硬约束。

2026-11-30 · 入报 17 条 · 信源 127/185

今日主线：
• 工具越强，账号与配额越像瓶颈
• 同一个数字，读法可以是相反的
• 可自洽的数字才值得进日报
• 规模上去了，可用性没跟上
• 传闻越热，越需要复核流程

重点条目（含关键数字与下一步动作）：
• [4.2.2] sqlite-utils 发布 4.2.2 版本，集中修复一批缺陷并合并多位外部贡献者提交
  → 对照 4.2.2 变更清单复现一条现有 SQL 查询，若 0 报错且耗时不高于旧版 5% 再灰度升级。
  https://simonwillison.net/2026/Nov/29/sqlite-utils
• [300k, 21k] rediwm 公开自带 compositor 与 GUI toolkit 的桌面环境，含 300k 行 Zig、21k 行 C、61k 行 Python
  → 在 VM 内编译 rediwm，若 300k 行主实现能启动并完成 1 次窗口切换，判定具备 GUI 接入条件。
  https://github.com/oxydizer/rediwm
• [35B, 35 billion] InternLM 团队放出 Sage-Med-Preview 权重与论文，为 35B 参数医疗多模态模型且未列许可证
  → 查权重仓库 LICENSE 文件；若 7 日内仍无明确许可，判定为不可商用并从候选模型清单移除。
  https://pandaily.com/internlm-sage-med-preview-medical-multimodal-model
• [1.28亿, 915] ProDiT 蛋白质扩散 Transformer 统一建模序列与结构，基于 1.28 亿蛋白质训练、在 915 个 GO 术语测试中表现优异
  → 查论文评测表；若 915 个 GO 术语之外无独立湿实验验证，判定为计算指标而非功能实证。
  https://mp.weixin.qq.com/s?__biz=MzU2ODU3Mzc4Nw%3D%3D&mid=2247515079&idx=2&sn=06047286267107f71d277ce6ab627676&chksm=fd7b74a7282f4d2613eeb0ca354e4a1ac9e321cd0395449b146e2970b2fac6a88871d498f6a1&scene=0&xtrack=1
• [4x] Google Antigravity 的 custom-agent 被报告每 token 消耗 4x 配额
  → 跑一次 1000 token 对照；若 custom-agent 配额扣减 ≥ 标准 agent 的 3.5 倍，判定 4x 成立并禁用该路径。
  https://github.com/google-antigravity/antigravity-cli/issu