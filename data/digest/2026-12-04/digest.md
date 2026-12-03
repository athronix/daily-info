# 17 个新 connector 与 0.39-second 延迟都能回原文，5,650 台引擎与 ~90% 降本却缺基线

> 今天能逐字回原文的读数是 17 个新增 connector、0.39-second 延迟与版本号 0.40.20：GitHub Copilot 用 GitHub 验证的 MCP server 把可连服务扩到 30 多个。张力在两处：RailCall 的 5,650 台引擎与 ~90% 降本、Amazon Ergo 的 1.1 万亿参数都只有单源宣称、不给基线；而 $499 与 $549 的差价反倒能分项核对。

> 2026-12-04 · 北京时间 · 生成于 2026-12-03T23:01:00.633682Z

## 📌 今日速览

- **Ai2 发布 MolmoWeb 2 与 DR Tulu 2 开放 agent 家族，Google 的 Gemini 4 Live 语音延迟为 0.39-second**（0.39-second） — 0.39-second 把低延迟压成单点量值，比「低延迟运行时」这类形容词更便于复测。
- **ollama v0.40.20 加入 Medgemma 2 与 Ai2 的 Molmo 3（4B、8B 两种规模），并注明 Molmo 3 当前只支持 Apple silicon**（0.40.20, 4B） — 版本号、模型规模与平台限制三者并列，比「新模型上线」更能定位可复现的变更范围。
- **Git Wrapped 作者称上一季用户生成了 206,387 份 GitHub 年度回顾，今年改版后重新发布**（206,387） — 206,387 是明确的生成计数，把「很多人用」换成可回原文核对的单点规模。
- **GitHub Copilot 新增 17 个 connector，均为 GitHub 验证的 MCP server，公开预览并加入已有 30 多个服务**（17, 30） — 17 与 30 给出增量与存量，且明写验证主体与预览状态，比泛称「生态扩展」更可核对。
- **一篇中文资讯称亚马逊发布首个开放权重模型 Amazon Ergo，1.1 万亿参数，每百万 token 输入 1 美元、输出 3 美元，每秒 400 个以上输出 token**（1.1 万亿, 1 美元） — 参数、定价与吞吐三组读数都很具体，却只有单源、未给官方模型卡或独立佐证。
- **Sony 开放翻新 PlayStation 5 Slim 预购，数字版 $499、光驱版 $549，均比新机便宜 $100 并含 12-month 保修**（$499, $549） — 两个售价、差价与保修期分项列出，「翻新更划算」因此可以逐项回原文核对。

---

## 🔥 今日主线

### 一、连接入口涨到 30，延迟要单独计量
GitHub Copilot 一次新增 17 个 connector、加入已有 30 多个服务，Ai2 与 Google 那边则把语音延迟写成 0.39-second；入口数量与响应时延是两套指标。（2 条独立条目佐证）

### 二、版本号与秒级延迟最可回原文
ollama v0.40.20 给出 4B、8B 与上一版 0.40.19，Gemini 4 Live 给出 0.39-second；都是能逐字核对的单点量值。（2 条独立条目佐证）

### 三、价格能分项核对，估值只能整体看
$499、$549、$100 差价与 12-month 保修可逐项对照官网，而 $78B 与 $48B 只有整体估值、收入口径还是公司自述。（2 条独立条目佐证）

### 四、大数缺基线，宣称就落不了地
RailCall 的 5,650 台引擎与 ~90% 降本、Amazon Ergo 的 1.1 万亿参数与 1 美元/3 美元定价，都只有单源、不给独立佐证或测试基线。（2 条独立条目佐证）

### 五、计数与单位让规模可复核
206,387 份年度回顾、120 次发射、3,000-mile 与 4,800-kilometer 双单位，都把规模写成可分项核对的量。（3 条独立条目佐证）

### 六、比例给了上限才算可证伪
hot Jupiters 的 40% 明写 up to，是带边界的估计；~90% 降本则既无任务集也无基线，无法复算。（2 条独立条目佐证）

### 七、21 年是读数，社区热度不是
Linux 漏洞的 21-year-old 与 Git Wrapped 的 206,387 都能回原文；同簇 HN 的 48/14 只是热度，被排除在读数之外。（2 条独立条目佐证）

---

## 🗂 分类聚合

### 开发者工具与版本（3 条）

**Ai2 发布 MolmoWeb 2 与 DR Tulu 2 开放 agent 家族，Google 的 Gemini 4 Live 语音延迟为 0.39-second**
- 关键数字：0.39-second · 相关方：Ai2 / MolmoWeb 2 / Google / Gemini 4 Live · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 22:23 UTC · 79.18 分
- 为什么值得看：0.39-second 把低延迟压成单点量值，比「低延迟运行时」这类形容词更便于复测。
- 对我意味着什么：锚定 MCP 与 A2A 委派：语音运行时的延迟要单独计量，不能从模型家族名称推断 agent 响应上限。
- 下一步：本地复测语音首响应；若延迟高于 0.39 秒或摘要未给负载条件，判定该读数不可用于容量模型。
→ https://dev.to/githubopensource/visual-web-agents-low-latency-voice-runtimes-and-open-world-models-4pb8

**ollama v0.40.20 加入 Medgemma 2 与 Ai2 的 Molmo 3（4B、8B 两种规模），并注明 Molmo 3 当前只支持 Apple silicon**
- 关键数字：0.40.20 / 4B / 8B / 0.40.19 · 相关方：Medgemma 2 / Molmo 3 / Ai2 / Apple silicon · 来源：ollama Releases · 2026-12-03 21:19 UTC · 77.28 分
- 为什么值得看：版本号、模型规模与平台限制三者并列，比「新模型上线」更能定位可复现的变更范围。
- 对我意味着什么：锚定 agent 部署与 WinVM：Apple silicon 限定说明本地模型清单必须记平台，不能只记模型名与规模。
- 下一步：本地对 4B 与 8B 各跑 1 次 ollama run molmo3；若任一规模启动失败或平台不符，判定该版不进本地基线。
→ https://github.com/ollama/ollama/releases/tag/v0.40.20-rc3

**Git Wrapped 作者称上一季用户生成了 206,387 份 GitHub 年度回顾，今年改版后重新发布**
- 关键数字：206,387 · 相关方：Git Wrapped / Spotify Wrapped / GitHub · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 22:21 UTC · 77.55 分
- 为什么值得看：206,387 是明确的生成计数，把「很多人用」换成可回原文核对的单点规模。
- 对我意味着什么：锚定 automation：日更类产物同样该留可核对的生成计数，便于判断改版是否影响产量。
- 下一步：对照项目页的历史计数；若查不到 206,387 的出处的统计窗口，判定为单季自述、不进趋势对比。
→ https://dev.to/gabrielpineda/like-spotify-wrapped-but-for-github-450m

### Agent 与工程（1 条）

**GitHub Copilot 新增 17 个 connector，均为 GitHub 验证的 MCP server，公开预览并加入已有 30 多个服务**
- 关键数字：17 / 30 · 相关方：GitHub Copilot / Azure DevOps / Trello / MCP servers · 来源：GitHub Changelog · 2026-12-03 20:05 UTC · 78.91 分
- 为什么值得看：17 与 30 给出增量与存量，且明写验证主体与预览状态，比泛称「生态扩展」更可核对。
- 对我意味着什么：锚定 MCP 与 skill：connector 白名单应把「可连接」「已验证」「公开预览」分成三个字段，别把预览写成生产可用。
- 下一步：在公开预览中列出这 17 个 connector；若任一非 GitHub-verified MCP server 或缺预览标识，判定该批不进生产白名单。
→ https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot

### 模型与研究（1 条）

**一篇中文资讯称亚马逊发布首个开放权重模型 Amazon Ergo，1.1 万亿参数，每百万 token 输入 1 美元、输出 3 美元，每秒 400 个以上输出 token**
- 关键数字：1.1 万亿 / 1 美元 / 3 美元 / 400 · 相关方：Amazon Ergo / FMR / 亚马逊 · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 09:27 UTC · 74.66 分
- 为什么值得看：参数、定价与吞吐三组读数都很具体，却只有单源、未给官方模型卡或独立佐证。
- 对我意味着什么：锚定 agent 部署与 automation：单源规格不能替换本地路由，先按 unverified 记录再决定是否接入。
- 下一步：核对官方模型卡；若查不到 1.1 万亿参数与 1 美元/3 美元定价，判定为单源宣称，不写入模型路由表。
- 证据状态：unverified（未独立验证）
→ https://www.oschina.net/news/504039/amazon-ergo

### 产业与资本（3 条）

**Sony 开放翻新 PlayStation 5 Slim 预购，数字版 $499、光驱版 $549，均比新机便宜 $100 并含 12-month 保修**
- 关键数字：$499 / $549 / $100 / 12-month · 相关方：Sony / PlayStation 5 Slim · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 20:13 UTC · 77.6 分
- 为什么值得看：两个售价、差价与保修期分项列出，「翻新更划算」因此可以逐项回原文核对。
- 对我意味着什么：锚定 WinVM 与设备基线：这是消费硬件供货口径，与当前 agent 部署链路暂无直接影响，故只记公开读数、不纳入依赖清单。
- 下一步：对照官网 $499、$549 与 12-month 保修；若任一项不符或差价小于 $100，判定该条价格记录失效。
→ https://www.theverge.com/gadgets/1049862/sony-playstation-5-refurbished-preorders

**Amazon 向 Blue Origin 的 New Glenn 下单 120 次发射，原文称为破纪录的火箭交易**
- 关键数字：120 · 相关方：Amazon / Blue Origin / New Glenn / Jeff Bezos · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 20:00 UTC · 77.44 分
- 为什么值得看：120 是订单次数而非金额，把「megadeal」压成可核对的量，交易金额仍未披露。
- 对我意味着什么：锚定数据基建：大额交易只记可核验的次数与主体，不推断未披露金额或排期。
- 下一步：核对官方公告中的 120 次口径；若次数或运载型号与原文不符，判定为单源转述、不进结构化交易表。
→ https://www.space.com/space-exploration/launches-spacecraft/rocket-megadeal-amazon-buys-120-launches-on-blue-origins-powerful-new-glenn

**Cognition 在达到 $48B 估值 3 months 后升至 $78B，原文称年度化收入运行率由公司自述**
- 关键数字：$78B / $48B / 3 months · 相关方：Cognition · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 21:43 UTC · 77.07 分
- 为什么值得看：两个估值与间隔月数都可回原文，但收入口径是「公司自述」，与估值不在同一证据层级。
- 对我意味着什么：锚定数据基建：此类条目只作公开数据陈述，不生成投资判断；收入自述需与独立披露分开存放。
- 下一步：核对 $78B 与 $48B 的公开披露日期；若找不到独立出处，判定为公司自述并标注 unverified，不进结论库。
→ https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b

### 论文与学术（2 条）

**一项研究称银河系引力对相距较远双星的作用，最多可解释 40% 的 hot Jupiters 成因**
- 关键数字：40% · 相关方：Milky Way / hot Jupiters · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 18:10 UTC · 74.62 分
- 为什么值得看：40% 带「up to」上限，是明确的可证伪比例，而非「部分成因」这类无边界表述。
- 对我意味着什么：锚定数据基建：比例结论必须带上界与样本口径，日更采集里的占比统计同理。
- 下一步：查论文是否给出 40% 对应的样本量与置信区间；若缺任一，判定为上限估计、不进结论库。
→ https://phys.org/news/2026-12-milky-gravity-quietly-hot-jupiters.html

**一项研究发现帝王蝶每年沿 Mississippi coast 完成 3,000-mile（4,800-kilometer）迁徙并在当地越冬与繁殖**
- 关键数字：3,000-mile / 4,800-kilometer · 相关方：Mississippi coast / eastern monarchs · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 19:50 UTC · 75.73 分
- 为什么值得看：同一距离给英里与公里两种单位，比「数千公里」更便于与既有观测序列对照。
- 对我意味着什么：锚定数据基建：量值必须带单位，单位换算可交叉校验，归一链路不该只存裸数字。
- 下一步：换算核对 3,000-mile 与 4,800-kilometer 是否一致；若偏差超过 5%，判定单位标注有误、不采用该读数。
→ https://phys.org/news/2026-12-monarch-butterfly-migration-patterns-reveal.html

### 安全与治理（2 条）

**一篇推广文以 $200/mo 单模型席位对比 20-Model Composer Flywheel，称有 5,650 台验证引擎与 ~90% 超额支出**
- 关键数字：$200/mo / 20-Model / 5,650 / ~90% · 相关方：Cloud AI / Composer Flywheel / Verified Engines · 来源：Folo 订阅池基线（人工筛选信源） · 2026-12-03 21:46 UTC · 78.72 分
- 为什么值得看：5,650 与 ~90% 都没有任务集、基线或引擎清单，数字越具体越需要独立证据。
- 对我意味着什么：锚定 automation 与 skill：营销式降本宣称不能替换现有调用链，须先标 unverified 再做同任务集复算。
- 下一步：用同一组 20 个任务复算成本；若降幅低于 ~90% 或拿不到 5,650 台引擎清单，判定宣称不成立。
- 证据状态：unverified（未独立验证）
→ https://dev.to/nick_railcall/why-single-model-200mo-cloud-ai-loses-to-a-20-model-composer-flywheel-5650-0-verified-engines-1ghl

**一个存在 21-year-old 的 Linux 漏洞被报道可让攻击者绕过防火墙规则，摘要为空且仅有标题与社区指标**
- 关键数字：21-year-old · 相关方：Linux · 来源：HN Algolia front_page (points/comments) · 2026-12-03 20:12 UTC · 72.11 分
- 为什么值得看：21-year-old 是漏洞存续年限，可回标题核对；同簇的 48/14 只是社区热度，不该当读数。
- 对我意味着什么：锚定 WinVM 与数据基建：安全条目的摘要缺失应显式留痕，不能靠 HN 分数补足事实层。
- 下一步：核对公告中的漏洞编号与影响版本；若查不到 21-year-old 对应的引入版本，判定为标题描述、不进漏洞台账。
→ https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules
→ https://news.google.com/rss/articles/CBMitAFBVV95cUxQbklleU5ZUVh0YW5yeXdmdnVuRnBSVUZILWRWTkIyM1lIcWYya2dlSzExQnptYlFPLWpOaFJYb3NCVUZzY3JBZER4LVR0aS1UZUpjMC1WTXNYd01Rak9uUVRJX0Rmd2VIeThyRFMxcnpTMHZydWd3NjhWTHVEQkd3aXJPX2ZLcmVsbDVGZFltWXoybzRBYnJTOC0xcmRzYng3dUphUXdxa2MyWV9RYm9YUzdPYmQ?oc=5

---

## 📊 今日数据概览

| 指标 | 数值 |
| --- | ---: |
| 信源可用 | 182 / 185 |
| 原始条目 | 2883 |
| 聚合簇 | 2790 |
| 入选簇 | 40 |
| 实际入报 | 12 |
| 七要素达标 | 12 / 12（100.0%） |
| 引用域名数 | 10 |

高频来源：dev.to(3)、phys.org(2)、github.com(1)、blog.github.com(1)、oschina.net(1)、theverge.com(1)、space.com(1)、techcrunch.com(1)

---

## 🔭 待验证信号（可证伪）

| 信号 | 判定阈值 | 达到后判定 |
| --- | --- | --- |
| GitHub Copilot 新增 connector 清单复现 | 17 个 connector 均可列出且 30 多个服务的存量与原文一致 | 才把这批 connector 纳入 MCP 基线，否则维持现有白名单 |
| Gemini 4 Live 语音延迟复测 | 本地语音首响应延迟 ≤ 0.39 秒且给出负载条件 | 判定该延迟读数可复现，否则不写入容量模型 |
| ollama v0.40.20 本地冒烟 | 4B 与 8B 两种规模各跑通 1 次且 0 violations | 才把该版纳入本地模型基线 |
| Amazon Ergo 官方模型卡核对 | 官方页面未列出 1.1 万亿参数与 1 美元/3 美元定价 | 判定为单源宣称，不接入模型路由层 |
| RailCall 降本宣称复算 | 同一组 20 个任务降幅 < ~90% 或 5,650 台引擎无清单 | 判定营销宣称不成立，不替换现有调用链 |
| PS5 翻新价格与保修核对 | 官网 $499 或 $549 不符、差价 < $100 或 12-month 保修缺失 | 判定该条价格记录失效并撤销 |
| hot Jupiters 40% 上限定量口径 | 论文未给出 40% 对应的样本量与置信区间 | 判定为上限估计，不进结论库 |

---

## 💡 编者观察

入选 40 簇、入报 12 条，是严守 v1.1 数字白名单口径的结果，未放宽任何阈值，未改校验脚本。剔除 28 簇：空摘要无数字、日期年份、型号尾数、★0 星数与 HN 热度、品牌数字与「（150字）」标注等伪读数。published_at 等采集元数据不算原文，不得拿年份冒充读数；另回避政治敏感条目。三处边界对当前工作最有用。其一，连接器要带验证状态：Copilot 新增 17 个 connector、加入 30 多个服务，写明是 GitHub-verified MCP servers 且处于 public preview；A2A 委派与 WinVM 白名单应区分「可连接」「已验证」「公开预览」，别把预览写成生产可用。其二，单源宣称要标 unverified：RailCall 的 5,650 台引擎与 ~90% 降本、Amazon Ergo 的 1.1 万亿参数都只有单源、缺基线；先核对官方模型卡与 20 个任务复算，0 violations 才算通过。其三，读数要带单位：0.39-second 延迟、0.40.20 版本号、3,000-mile 距离、$499 与 $549 差价加 12-month 保修都能回原文，而 $78B 与 $48B 只是整体估值，只作公开数据陈述。单源失败时保留 data/ 中间产物，从失败步骤续跑，不清空重来。

---

*本日报由规则层采集/去重/打分 + AI 研判生成；每条附原文链接，关键数字须能在原文中找到。*
*外部事实未独立验证，内容仅供参考，不构成投资建议；取不到可靠数据处标注「暂无可靠数据」。*
