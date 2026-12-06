# 03-数据搜集｜阿加莎·克里斯蒂推理小说全景分析

项目编号：P03。用户于 2026 年 12 月 6 日确认导入本阶段资料与表格。核验日期：2026-12-06。

**当前状态：官方来源与书目初表已导入，全部小说的情节数据尚未采集完成。** 下表数量只表示已保存的记录，不表示相同数量的小说已经完成全文核验。沿用[01 前期调研](../01-前期调研/README.md)与[02 主题内容分析](../02-主题内容分析/README.md)确定的三图分工。

**剧透提示：本页第三张图及字段证据初表包含凶手身份与关键情节。**

## 工作卡

| 项目 | 本次内容 |
|---|---|
| 输入 | 02 已确认的创作编年、侦探与犯罪地点、凶手及身份/受害者关系三图；官方来源 S24—S26 与新增官方页面。 |
| 操作 | 逐行核对官方完整书目，筛选 66 部小说；转录写作事件和单字段事实；区分来源事实、研究者计算与待核项；保存书目例外和来源边界。 |
| 输出 | 66 条书目、4 条创作事件、36 条字段证据、6 组年代数量、7 条例外记录、9 项采集进度；共用来源清单新增 S27—S43，复用 S06、S24—S26。 |
| 检查 | work_id 和题名唯一；首版年份与写作时间分开；来源和定位齐全；未知不写零；统计可从书目重算；未完成的正文核验保持待办。 |

## 一、已导入表格与使用顺序

| 文件 | 粒度与内容 | 使用边界 |
|---|---|---|
| [P03-作品书目初表.csv](P03-作品书目初表.csv) | 一部作品一行，66 行；作品编号、英文规范题名、来源题名、首版年份与逐项定位 | 中文版本和情节尚待补齐，不是完整制图主表 |
| [P03-创作事件初表.csv](P03-创作事件初表.csv) | 一条写作事件一行，4 行；事件类型、时间精度、关联作品和来源 | 不代表每部小说都有确定写作年 |
| [P03-字段证据初表.csv](P03-字段证据初表.csv) | 一个来源支持的一项字段事实一行，36 行 | 含剧透；包含范围外数量的口径对照，不能直接全表计数 |
| [P03-年代出版数量初算.csv](P03-年代出版数量初算.csv) | 一个年代一行，6 行；按书目首版年分组的作品数 | 研究者计算，可复算；不是官网直接统计 |
| [P03-例外与争议记录.csv](P03-例外与争议记录.csv) | 一个问题一行，7 行；问题、相关来源、处理与后续核查 | 保留未解决争议，不能以已导入替代已解决 |
| [P03-采集进度与缺项.csv](P03-采集进度与缺项.csv) | 一个采集项目一行，9 行；实际记录量、单位、状态及缺项 | 空白数量表示未形成该项计数，不是零 |
| [项目共用来源清单](../../来源清单.csv) | 每个来源一个稳定 source_id | 同一官方链接复用原 ID，不另造项目来源副本 |

全部表采用 UTF-8 CSV，与仓库既有格式一致。先查书目和编号，再查事件、字段证据，最后查看派生统计和缺项。书目工作编号固定为 P03-W001 至 P03-W066；今后排序或补别名时不重新编号。

## 二、研究范围与书目依据

研究范围保持为阿加莎本人创作的 **66 部犯罪小说**。短篇、作品集、戏剧、Mary Westmacott 作品及其他作者的续作不进入这 66 部的统计。

| 官方来源 | 已核实信息 | 用途及限制 |
|---|---|---|
| [S24：The Mary Westmacott Reading List](https://www.agathachristie.com/en/news/2023/the-mary-westmacott-reading-list) | 开头说明 66 部犯罪小说，另有 6 部 Mary Westmacott 作品 | 支持研究总量与排除范围，不提供逐部情节数据 |
| [S25：官网小说目录](https://www.agathachristie.com/en/stories?format=novel) | 作品题名、年份、部分角色标签及作品详情入口 | 用于查找和交叉核验；目录含范围外条目，不能按总条数统计 |
| [S26：官方完整书目 PDF](https://agathachristie.imgix.net/image-store/Read-Christie-2024/ACL_CompleteList_2024.pdf) | 第 2—4 页提供出版编年；英美出版日期不同时采用较早记录 | 本项目书目初表的主依据；已逐页检查题名、年份和类别对应 |

统一出版口径：沿用 S26 的英美较早出版记录。同一作品的不同译名、再版、装帧和改编不增加作品数；杂志连载如需记录，另设字段。

本次先保存英文规范题名。未取得版本依据的中文题名不批量补造；中文显示名称、译者、出版社、ISBN 与正文页码留待版本采集时填写。

## 三、第一张图：创作编年

### 已核写作与出版记录

| 对象 | 已核数据 | 来源及定位 | 使用方法 |
|---|---|---|---|
| The Mysterious Affair at Styles（《斯泰尔斯庄园奇案》） | 1916 年开始创作；美国版 1920 年 10 月、英国版 1921 年 1 月出版 | [S27：Book of the Month: The Mysterious Affair at Styles](https://www.agathachristie.com/en/news/2016/book-of-the-month-the-mysterious-affair-at-styles)；正文创作与英美出版段落 | 写作轨道标 1916；首版计数用 1920；英美版本差异另记 |
| The Mystery of the Blue Train（《蓝色列车之谜》） | 1927 年赴加那利群岛期间完成大部分写作；1928 年出版 | [S28：Read Christie 2024](https://www.agathachristie.com/en/news/2024/read-christie-2024)；March / Exploring the 1920s；出版年见 S26 | 记录主要写作，不改成精确完稿日期 |
| Curtain（《帷幕》） | 二战期间写成；1975 年出版 | [S29：Curtain: Poirot's Last Case](https://www.agathachristie.com/en/stories/curtain-poirots-last-case)；More about this story | 保留历史时期精度，不补造具体写作年份 |
| Dead Man's Folly（《弄假成真》）的早期稿 | 1954 年写作早期中篇，后扩成长篇；长篇 1956 年出版 | [S30：Dead Man's Folly](https://www.agathachristie.com/en/stories/dead-mans-folly)；More about this story | 可展示早期稿、扩写、出版过程；早期稿不另计入 66 部 |

Sleeping Murder（《沉睡的谋杀》）已确认于 **1976 年出版**，写作年代则存在不同说明。[S31：Sleeping Murder](https://www.agathachristie.com/en/stories/sleeping-murder)的 More about this story 介绍了相关争论。因此写作年留空并记为有争议；S26 脚注也不能单独消除这一争议。

### 年代数量初算

| 首版年代 | 小说数量 |
|---|---:|
| 1920—1929 | 9 |
| 1930—1939 | 17 |
| 1940—1949 | 13 |
| 1950—1959 | 12 |
| 1960—1969 | 9 |
| 1970—1979 | 6 |
| 合计 | 66 |

来源为 S26 筛选后的 66 行书目。计算方法：以 first_publication_year 划分整十年区间，对 work_id 去重计数，每部作品只计一次。结果见[年代初算表](P03-年代出版数量初算.csv)。

这是研究者整理计算的结果，不是官网直接发布的统计表。书目修订后必须重新生成该表。出版数量不能直接解释为写作速度或创作质量，也不与官网文章采用其他作品范围的年代总量混用。

## 四、第二张图：侦探与犯罪地点

### 侦探官方数量及多角色证据

| 官方来源 | 已核信息 | 使用边界 |
|---|---|---|
| [S32：Hercule Poirot](https://www.agathachristie.com/characters/hercule-poirot) | 波洛涉及 33 部原创小说 | 用于相关作品总量核对，逐部调查角色仍需记录 |
| [S33：Miss Marple](https://www.agathachristie.com/en/characters/miss-marple) | 马普尔涉及 12 部小说；1927 年先在短篇登场，1930 年首次进入长篇 | 全部作品首次出现与本项目小说首次出现分开 |
| [S34：Tommy & Tuppence](https://www.agathachristie.com/en/characters/tommy-and-tuppence) | 汤米与塔彭丝涉及 4 部小说及 1 部短篇集；首次冒险发表于 1922 年 | 小说数量使用 4；短篇集排除 |
| [S35：The Ariadne Oliver Reading List](https://www.agathachristie.com/en/news/2021/the-ariadne-oliver-reading-list) | 奥利弗夫人出现于 7 部小说；Cards on the Table 中波洛、巴特尔、雷斯和奥利弗共同调查 | 出现与实际调查分别记录；多调查者已拆为每人一行 |

上述数字是官方相关作品数量，不能直接当作互斥的侦探构成比例。不同调查者可能涉及同一部作品。

### 地点与场所样本

| 作品与来源 | 直接支持的信息 | 尚需补证 |
|---|---|---|
| [S36：Murder on the Orient Express](https://www.agathachristie.com/en/stories/murder-on-the-orient-express) | 1934 年；波洛调查；死者在列车包厢中被发现 | 实际犯罪与发现地点对应、地理位置 |
| [S37：Death On The Nile](https://www.agathachristie.com/en/stories/death-on-the-nile) | 1937 年；波洛；尼罗河游船旅程与命案 | 每起案件的具体位置及先后关系 |
| [S38：The Murder at the Vicarage](https://www.agathachristie.com/en/stories/the-murder-at-the-vicarage) | 1930 年；马普尔；死者在牧师书房被发现 | 是否与实际犯罪地点一致 |
| [S39：Sparkling Cyanide](https://www.agathachristie.com/stories/sparkling-cyanide) | 1945 年；雷斯上校；伦敦西区餐厅中的毒杀 | 其他关联案件与人物关系 |
| [S06：And Then There Were None](https://www.agathachristie.com/en/stories/and-then-there-were-none) | 1939 年；德文海岸附近的 Soldier Island；多人陆续死亡 | 每次死亡的具体地点、责任角色及调查行为 |

“岛屿”记为空间环境，“住宅”“列车”“餐厅”记为具体场所。犯罪发生地、发现现场和故事背景分别保存。虚构或定位不明的地点不补造坐标。交通工具、住宅等分类属于研究者编码，不标为官网原有分类。

## 五、第三张图：凶手、身份与关系

**以下内容及字段证据初表涉及结局剧透。**

[S40：Playing by the Rules: Christie's Unconventional Crimes](https://www.agathachristie.com/en/news/2019/playing-by-the-rules-christies-unconventional-crimes)，Caroline Crampton 撰写，2019-04-12 发布，提供以下直接结局证据：

| 作品 | 官方文章支持的事实 | 已保存字段 | 尚缺 |
|---|---|---|---|
| The Murder of Roger Ackroyd（《罗杰疑案》） | 叙述者 Dr Sheppard 实施犯罪 | 凶手姓名、第一人称叙述者角色分别记录 | 职业编码、与受害者关系及正文定位 |
| Murder on the Orient Express（《东方快车谋杀案》） | 多人共同作案并具有复仇性质 | 多人作案状态、动机原始描述分别记录 | 完整责任人物名单、人数、身份及逐对关系 |
| Death on the Nile（《尼罗河上的惨案》） | 涉及多人作案及爱情关系 | 多人作案状态、三角恋情节描述分别记录 | 完整凶手名单及与受害者逐对关系 |

这篇文章不能代替 66 部小说的完整凶手资料表。“叙述者”是叙事角色，不归入职业；三角恋描述不能替代逐对人物关系。

### 条件加入的作案方式

[S41：Agatha Christie's Methods of Murder](https://www.agathachristie.com/en/news/2012/agatha-christies-methods-of-murder)，Claire Reynolds 撰写，2012-11-30 发布，可用于检验作案方式维度。文中“超过 80 名受害者中毒”指阿加莎全部作品的受害者，单位为人。证据表保留该事实是为了记录口径边界，**不得用作 66 部小说的案件数、作品数或比例分子**。

取证顺序：查找明确结局的官方文章；核对选定正版小说；分别记录姓名、身份和责任；按凶手—受害者逐对记录关系；最后归类统计。购买链接只用于寻找版本，不证明已经阅读或核实正文。

## 六、例外、版本差异与来源边界

详见[例外与争议记录](P03-例外与争议记录.csv)。

- **Sleeping Murder 写作年**：S26 与 S31 的说明不能合并成确定年份，保留争议。
- **目录混入其他类别**：Novel 标签不等于本项目的阿加莎本人 66 部犯罪小说范围。
- **Greenshore Folly**：[S42：Hercule Poirot And The Greenshore Folly](https://www.agathachristie.com/en/stories/hercule-poirot-and-the-greenshore-folly)正文说明为早期中篇；页面 Novel 标签和 1954 不能直接决定作品纳入或首版年。S26 列出的出版记录与写作时间分开；中篇不另作第 67 部小说。
- **Sparkling Cyanide 题名**：S26 误拼 Sparking Cyanide，按 S39 修正 original_title，source_title 保留原拼写。版本别名 Remembered Death 仍关联同一作品。
- **改写改变情节**：S39 说明 Sparkling Cyanide 与早期短篇 Yellow Iris 的调查者和凶手有差异，不能混用小说、短篇及影视数据。
- **官方域名下的论坛**：Community Forum Archive 是读者讨论，不能因域名相同就视为官方编辑结论。
- **Murder in the Mews**：[S43：Murder in the Mews](https://www.agathachristie.com/en/stories/murder-in-the-mews)说明同名中篇后收入四篇故事集；故事与集子均不进入长篇主表。PDF 的 NC 标记不自行扩写解释。

## 七、表结构与下一轮采集

### 已保存字段

| 表 | 键与主要字段 | 空值与证据规则 |
|---|---|---|
| 作品书目 | work_id、original_title、source_title、first_publication_year、source_id、source_page、source_locator | source_title 保留源题名及脚注标记；标准题名修正写 note；标点转写差异不新增作品 |
| 创作事件 | event_id、work_id、event_type、time_raw、event_year、date_precision、source_id、source_locator | 二战期间等时期保留原文时间描述，event_year 留空 |
| 字段证据 | evidence_id、work_id、subject、field、value、unit、source_id、locator、evidence_type、verification_status、spoiler_level | 每行一项事实；角色级数量和范围外对照无单一本书，work_id 留空；不能当作缺失书目 |
| 年代初算 | decade_start、decade_end、work_count、unit、scope、source_table、calculation_rule | 必须随书目重算；CSV 保存本次计算结果，不是可自动重算的工作簿 |
| 例外 | exception_id、work_id、field、source_id_a、source_id_b、issue、decision、status、next_action | 第二来源确实无须填写时留空；未解决保持可见 |
| 采集进度 | field、record_count、count_unit、status、remaining、as_of | 不同单位不可相加；未形成计数的单元格留空并说明原因 |

所有原始证据使用来源 ID，逐行保留可回查位置。共用来源表记录标题、发布者或作者、链接、发布日期、访问日、版本与定位。网页未说明发布日期时留空；访问日不当发布日期。

### 后续数据对象

| 待建立或完善的表 | 一行代表什么 | 必需内容 |
|---|---|---|
| 版本与译名 | 一个版本或译名 | 作品编号、中文题名、译者、出版社、出版年、ISBN 或版本标识 |
| 调查者关联 | 某人物在某作品中的一项调查角色 | 人物编号、作品编号、角色与证据 |
| 案件地点 | 某案件与某地点的一项关联 | 案件编号、地点、地理层级、场所类型、地点用途、真实性 |
| 犯罪责任 | 某人物对某案件的一项责任 | 人物编号、案件编号、实施/策划/协助角色及结局证据 |
| 身份与关系 | 一项身份或一对人物的一种关系 | 原始描述、标签、关系双方、证据及分类理由 |

这些表结构是采集交接要求，尚未建立完整已填数据，不用空模板冒充实际采集结果。

### 执行顺序与检查

1. **固定书目初表**：保留 66 个稳定编号，逐项补充官方作品页与排除依据。
2. **补齐版本信息**：选定合法可访问的正文版本，统一中文显示题名并保留其他译名。
3. **试填情节字段**：覆盖多调查者、多地点、多人作案与版本差异，不用小样本推断全集分布。
4. **修正分类定义**：检查地点层级、身份与关系是否混类，明确责任角色。
5. **扩展采集**：逐部记录章节、页码或电子定位；不从简介猜结局；不公开大段受版权保护原文。
6. **移交 04**：清洗、去重、关联和覆盖率核算，形成可复算的制图数据集。

完成检查标准：每个核心字段可回查；“未采集、来源未说明、有争议、不适用、经核实没有”分别保存；分类图按作品编号去重，多重归属不强行加总为 100%；比例注明该字段已核且适用的分母，交叉比较使用共同有效样本。

## 八、阶段状态与方法对应

本次完成官方来源整理、书目初表和样本证据的导入。正版小说版本、全量犯罪地点、凶手身份与逐对关系、全文核验覆盖率仍待补充。详见[采集进度与缺项](P03-采集进度与缺项.csv)。不得把“资料已导入”写成“全部情节采集完成”。

第一张采用编年型，第二、三张采用编目型初判。03 保存原始证据，04 构建与核算数据集，05 提炼有证据的叙事，06 确定视觉编码，07 与 08 在真实线框和成稿上执行信息轮盘测试。尺寸、横竖版、平台与期限沿用 01 的待定状态。

**方法对照**：[来源清单模板](../../../00-信息图形设计链路/模板/来源清单.csv) · [核验与录入规范](../../../02-信息图形类型案例/核验与录入规范.md) · [统计数据结构与口径](../../../05-统计图形分析/02-Terra案例的数据结构与统计图形.md)

[项目档案](../README.md) · [上一步](../02-主题内容分析/README.md) · [下一步](../04-基础数据集构建/README.md)
