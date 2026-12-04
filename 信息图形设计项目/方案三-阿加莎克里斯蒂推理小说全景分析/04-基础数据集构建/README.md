# 04-基础数据集构建 · P03-阿加莎·克里斯蒂推理小说全景

## 工作卡

| 项目 | 执行要求 |
|---|---|
| 输入 | 03 核对后的 66 部作品清单、出版来源、选定版本与证据卡。 |
| 操作 | 先建立一书一行的作品主表；侦探、地点、主题/谜案类型按多对多关系分表，保留证据 ID。把官网转录、正文观察、研究者编码和统计派生分开。 |
| 输出 | 数据字典、作品主表、作品别名表、侦探关联表、地点表、主题标签表、证据表和覆盖率报告。 |
| 检查 | work_id 唯一；不同译名、再版、丛书装帧链接同一作品；多标签不重复计作多本；所有代码字段有代码本、source_id 与定位；空值写原因，不能用 0 代表未知。 |

## 建议基础结构

- **作品表**：work_id、original_title、first_publication_date/year、official_work_type、source_id。
- **别名表**：work_id、语言/市场、title_variant、edition_note、source_id。
- **侦探关联表**：work_id、detective_id、role、evidence_id；允许多名侦探与“无固定系列侦探”状态。
- **地点表**：work_id、place_id、place_name、place_type、real_or_fictional、main_or_mentioned、evidence_id。
- **主题标签表**：work_id、tag_id、coding_rule、evidence_id、spoiler_level；计数须标明允许多标签。
- **证据表**：evidence_id、work_id、source_id、edition_id、chapter、page_or_locator、field、evidence_type、coder_note。

表结构是方案，不是已填完的 66 行事实。出版日期或各维度没有可靠依据时留空并列出覆盖率。

**方法对照**：[数据字典模板](../../../00-信息图形设计链路/模板/数据字典.csv) · [统计数据结构与口径](../../../05-统计图形分析/02-Terra案例的数据结构与统计图形.md) · [核验与录入规范](../../../02-信息图形类型案例/核验与录入规范.md)

[项目档案](../README.md) · [上一步](../03-数据搜集/README.md) · [下一步](../05-叙事框架搭建/README.md)
