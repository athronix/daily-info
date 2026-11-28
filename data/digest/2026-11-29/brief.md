**49,963 台 MCP server 实测只有 28,308 台能跑，10,000mAh 与 285B 都带单位，而日期年份与型号尾数留在门禁之外**

49,963 台 MCP server 的实测拆成 28,308 可用、14,561 需登录、7,094 已失效，四项相加正好回到总数；今日能逐字锁定的读数分三类：可加总的计数、带单位的规格与金额（10,000mAh、$79.95、1,440、285B）、能进台账的版本号（9.5）。对照被挡在门禁外的 31 个高分簇，理由多为周报日期、HN 热度、型号尾数与 listicle 计数——白名单拦的是元数据，不是小数字；。

2026-11-29 · 入报 9 条 · 信源 181/185

今日主线：
• 四个计数能加总，才算一次实测
• 带单位的量值才进得去字段表
• 版本号是台账键，型号尾数是命名符
• 标题价与结算价不一致要单独记
• 安全计数最缺分母

重点条目（含关键数字与下一步动作）：
• [49,963, 28,308] dev.to 作者实测 49,963 台 MCP server，报告 28,308 台可用、14,561 台需登录、7,094 台已失效，并建了逐一测试后上架的 Ping registry。
  → 抽 100 台重跑探测，若可用数与 28,308/49,963 的比值偏差超过 5 个百分点，或 4 类计数加总不等于总数，则判定口径不成立、不进注册表准入。
  https://dev.to/manamaliahmad/i-live-tested-49963-mcp-servers-28308-actually-work-14561-need-sign-in-7094-are-dead-so-i-2iak
• [636,804] dev.to 作者自述用一人加八个 AI vendor 的 agent 集群，建成 636,804 页的伊斯兰历史数字博物馆，并把它写成可复制的百科构建模板。
  → 抽 200 页核对去重与来源标注，若重复页超过 10 页或缺来源标注超过 20 页，则判定 636,804 只是生成量、不进产能台账。
  https://dev.to/amado2k5/one-person-eight-ai-vendors-636804-pages-the-museum-that-became-a-template-for-building-an-1m13
• [$20, 10,000mAh] The Verge 报道 Nimble 的 10,000mAh SharePower 移动电源黑五降 $20，从 $79.95 降到约 $59.96，可拆成两个 5,000mAh 独立半体。
  → 复算 $79.95 减 $59.96 是否等于 $20，若偏差超过 1 美元，或 10,000mAh 与两个 5,000mAh 在 2 份页面不一致 ≥ 1 处，则判定字段错位。
  https://www.theverge.com/gadgets/1044906/nimble-sharepower-portable-charger-black-friday-2026-deal-sale
• [9.5] The Verge 报道 Samsung 在 One UI 9.5 beta 里测试 Recompose，可改动已拍摄照片的透视与角度，扩展 Photo Editor 原有的 Move 功能。
  → 对照 2 个机型核验 One UI 9.5 beta 是否都含 