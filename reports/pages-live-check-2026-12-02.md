# 线上验收 · 2026-12-02

站点 https://athronix.github.io/daily-info · commit `24a8dd3` · workflow `46765218289` success

## 14 个 URL

| path | status | content-type | bytes |
| --- | --- | --- | --- |
| / | 200 | text/html; charset=utf-8 | 26833 |
| /data/index.json | 200 | application/json; charset=utf-8 | 30740 |
| /data/latest.json | 200 | application/json; charset=utf-8 | 24504 |
| /data/feeds.json | 200 | application/json; charset=utf-8 | 1115 |
| /data/2026-12-02.json | 200 | application/json; charset=utf-8 | 24504 |
| /data/2026-11-30.json | 200 | application/json; charset=utf-8 | 40298 |
| /data/2026-12-01.json | 200 | application/json; charset=utf-8 | 27811 |
| /feed.json | 200 | application/json; charset=utf-8 | 237076 |
| /feed.atom | 200 | application/atom+xml | 247623 |
| /all.atom | 200 | application/atom+xml | 247623 |
| /high-signal.atom | 200 | application/atom+xml | 248578 |
| /tech.atom | 200 | application/atom+xml | 249529 |
| /invest.atom | 200 | application/atom+xml | 178133 |
| /docs.atom | 200 | application/atom+xml | 81513 |

## 检查项

| 检查项 | 结果 | 说明 |
| --- | --- | --- |
| 14 个 URL 全部 200 | PASS | 14/14 |
| 6 个 .atom = application/atom+xml | PASS | /feed.atom=application/atom+xml /all.atom=application/atom+xml /high-signal.atom=application/atom+xml /tech.atom=application/atom+xml /invest.atom=application/atom+xml /docs.atom=application/atom+xml |
| 2026-12-02.json 与本地等价 | PASS | date=2026-12-02 equal=True |
| index.json 最新为当日 | PASS | 2026-12-02 |
| latest.json 日期为当日 | PASS | 2026-12-02 |
| 占位域名残留 0 | PASS | https://daily-info.local hits=0 |
| 无 localhost/127.0.0.1 占位 | PASS | localhost+127 hits=0 |
| feed.atom 稳定 ID 本地/线上集合一致 | PASS | 本地=100 线上=100 交集=100 线上重复=0 |
| 6 个 Atom profile 均可解析且 ID 唯一 | PASS | /feed.atom:100/100 /all.atom:100/100 /high-signal.atom:100/100 /tech.atom:100/100 /invest.atom:76/76 /docs.atom:34/34 |
| 订阅地址指向公开站点 | PASS | feeds.json len=1073 placeholder=0 |

合计 10/10 通过，violations=0。
