# 网文市场公开榜单数据

这个仓库保存可核验的公开榜单和采集状态，不存私人小说稿、投递信息或收费正文。

| 要找什么 | 路径 |
|---|---|
| 番茄女频长篇新书、番茄短故事、点众女频畅销、知乎盐选和小红书榜单 | `market-intel/YYYY-MM-DD/` 内按来源命名的文件 |
| 九州中文网公开排名 | `data/site_rankings/latest.md`、`latest.json` 及按日期归档 |
| 番茄短故事采集状态 | `market-intel/crawl-status/` |

按平台和文件内容确认实际覆盖范围。榜单日期、抓取日期和作品更新日期不是一回事；只得到搜索摘要或标题时不能当作已读正文。九州榜单与其他平台分别记录，黑岩网长篇不替代黑岩故事会。以实际有内容的快照为准，不用空结果推断平台没有榜单。

自动采集和手动调度见 [.github/workflows/daily.yml](.github/workflows/daily.yml)。可以直接阅读按日期保存的 Markdown、CSV、JSON；需要维护采集器时，在仓库根目录运行 `python -m unittest discover -s tests -v`。
