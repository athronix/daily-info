# 线上验收 · 2026-11-30

站点 https://athronix.github.io/daily-info · commit `dfc039f` · workflow `46340762607` success

## 14 个 URL

| path | status | content-type | bytes |
| --- | --- | --- | --- |
| / | 200 | text/html; charset=utf-8 | 26833 |
| /data/index.json | 200 | application/json; charset=utf-8 | 28225 |
| /data/latest.json | 200 | application/json; charset=utf-8 | 40298 |
| /data/feeds.json | 200 | application/json; charset=utf-8 | 1115 |
| /data/2026-11-30.json | 200 | application/json; charset=utf-8 | 40298 |
| /data/2026-11-28.json | 200 | application/json; charset=utf-8 | 32106 |
| /data/2026-11-29.json | 200 | application/json; charset=utf-8 | 28370 |
| /feed.json | 200 | application/json; charset=utf-8 | 240719 |
| /feed.atom | 200 | application/atom+xml | 250020 |
| /all.atom | 200 | application/atom+xml | 250020 |
| /high-signal.atom | 200 | application/atom+xml | 250128 |
| /tech.atom | 200 | application/atom+xml | 249050 |
| /invest.atom | 200 | application/atom+xml | 173760 |
| /docs.atom | 200 | application/atom+xml | 76882 |

## 检查项

| 检查项 | 结果 | 说明 |
| --- | --- | --- |
| 14 个 URL 全部 200 | PASS | 14/14 |
| 6 个 .atom = application/atom+xml | PASS | /feed.atom=application/atom+xml /all.atom=application/atom+xml /high-signal.atom=application/atom+xml /tech.atom=application/atom+xml /invest.atom=application/atom+xml /docs.atom=application/atom+xml |
| 2026-11-30.json 与本地等价 | PASS | date=2026-11-30 equal=True |
| index.json 最新为当日 | PASS | 2026-11-30 |
| latest.json 日期为当日 | PASS | 2026-11-30 |
| 占位域名残留 0 | PASS | https://daily-info.local hits=0 |
| 无 localhost/127.0.0.1 占位 | PASS | localhost+127 hits=0 |
| feed.atom 稳定 ID 本地/线上集合一致 | PASS | 本地=100 线上=100 交集=100 线上重复=0 |
| 6 个 Atom profile 均可解析且 ID 唯一 | PASS | /feed.atom:100/100 /all.atom:100/100 /high-signal.atom:100/100 /tech.atom:100/100 /invest.atom:74/74 /docs.atom:32/32 |
| 订阅地址指向公开站点 | PASS | feeds.json len=1073 placeholder=0 |

合计 10/10 通过，violations=0。
