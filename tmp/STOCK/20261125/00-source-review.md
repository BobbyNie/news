# 股市来源重检 — 2026-11-25

- 数据窗口：2026-11-23 07:00 ~ 2026-11-25 07:00（澳门时间 UTC+8）。
- 日期依据：触发时间 `2026-11-24T23:00:00Z`，由 `scripts/report_date.py` 换算。

## 新增或升权建议

1. 升权 AP Markets 和 Reuters Markets。窗口内美国指数、AI 股票和 Anthropic 价格出现明显反向波动。
2. 升权 HKEXnews、SEC EDGAR、Nasdaq IPO Calendar 和 NYSE IPO Center。IPO 专栏继续使用原始文件核验。
3. 保留 NVIDIA Newsroom。Jensen Huang 恢复 CEO 的公司公告是窗口内的事件驱动来源。
4. 保留香港交易所公告与公司 IR。窗口内未发现可以替代原始披露的新重点公司。

## 失效或降权建议

- 不删除来源清单。
- 不把单一社媒帖子或匿名交易观点作为股票重点。
- CLB/HK 市场报道只作市场交叉线索。公司披露仍需回到 HKEXnews。

## 今日访问缺口

- 2026-11-25 港股早盘数据不属于 07:00 澳门生成窗口，报告只使用 2026-11-24 收市数据。
- IPO secondary radar 列出多个普通 S-1/F-1 文件，但未发现同时具备完整条款、明确时间表和 AI 主题的高可信候选。
- 近期上市 Anthropic 的完整财务、锁定期和流通股资料仍应以 SEC 最终文件核对。

## 需要人工确认的来源

- Xiantong Pharmaceutical 上市首日表现需要 HKEX 公告或正式交易所资料确认。
- Anthropic 后续财务披露、客户集中和算力成本需要继续读取 SEC 文件。
