# ADS_SCHEMA_RELEASE_NOTES.md

本文件记录 [`ADS_SCHEMA.md`](ADS_SCHEMA.md) 的版本变化。版本采用 Semantic Versioning：

- MAJOR：不兼容的主体、表、Key 或核心口径变化。
- MINOR：向后兼容地新增表、字段或指标。
- PATCH：不改变接口的说明、约束或索引修正。

## 9.31.0 — 2026-11-26

- `ads_resource_optimization_recommendation`向后兼容新增管理机制枚举、改进方案及模型血缘字段；不修改
  DWD、既有资源短板证据、优先级或原有实施方案。
- 使用`.env`中的DeepSeek配置，为4,625条既有建议各选择一个固定管理机制枚举；模型不生成自由方案文本，
  改进方案由枚举确定性映射，生成支持逐输入Hash缓存、失败恢复和Doris Unique Key部分更新。
- 结果固定标记`MODEL_GENERATED_NOT_HUMAN_VERIFIED`，属于满足展示需求的模拟填充，不代表真实机构诊断、
  专家意见或已验证管理效果。

## 9.30.0 — 2026-11-18

- `ads_technology_disruption_assessment`新增`application_scenario_zh`，为当前92条
  `DISRUPTIVE_CANDIDATE`分别保存一段DeepSeek生成的中文应用场景短语。
- 短语必须包含中文字符、长度4至50个字符、无换行且不以句号、问号、感叹号或分号结尾；
  不得将模型推演表述为已部署产品或已验证市场事实。
- 同步新增Provider、Model、Prompt、输入Hash、审核状态与生成时间字段；原有详情和影响评估
  保持不变，新DWD发布与旧Snapshot分离。

## 9.29.0 — 2026-11-16

- 新增`ads_technology_keyword`逐元素搜索投影，以`technology_node_id, keyword_order`为逻辑Key，保持
  `keywords_original/keywords_zh`数组的稳定顺序与位置对应；重复词和翻译后同词不会被去重丢失。
- `keyword_en`写入全部97,122个英文数组元素；`keyword_zh`只在画像中文数组存在相同位置时写入，首批
  100行非空，其余保持NULL，不以英文冒充中文。
- 为`keyword_zh`建立ICU全文倒排索引，为`keyword_en`建立English全文倒排索引；历史rowset显式构建后
  才允许通过子表按关键词召回技术点。
- 后续技术关键词翻译装载必须同步更新画像数组和本子表，并按技术ID、数组序号、原文和译文逐项对账。

## 9.28.0 — 2026-11-15

- 首页关键词搜索不为`technology_node_id/talent_id`建立倒排索引；ID定位继续使用参数化精确等值条件，
  不开放普通用户通配符ID查询。
- `ads_talent_profile`新增`current_institution_name_zh/current_institution_name_en`稳定投影列，只通过唯一
  `current_institution_ids`关联`ads_institution_profile.name_zh/name_en`回填和持续同步；中文名缺失时保持
  NULL，不从VARIANT、经历自由文本、英文名或机器翻译推断。
- 为技术Domain/Field名称快照、人才当前机构双语名称、人才双语简介和机构简介新增7个倒排全文索引，并
  显式`BUILD INDEX`回填历史rowset；不再对`current_institution VARIANT`整列建立索引。
- 目标Doris 4.1.0-rc03不支持对`ARRAY<STRING>`配置parser，故`keywords_original`不加入全文SEARCH，
  也不通过CAST或拼接绕过；后续须升级验证原生ARRAY分词能力或另行批准稳定STRING投影设计。
- 人才首页查询把姓名、当前机构双语名称和双语简介放入同一个`best_fields`多字段`SEARCH`；技术与机构
  查询同步扩展固定字段白名单。调用方不得自行添加字段或回退到多字段`LIKE`。
- 提供受控前向与回滚SQL草案。实际执行前必须核目标环境、列型、既有列/索引、两份草案SHA-256、执行标识
  和窗口；全部构建任务`FINISHED`且`Msg`为空并通过正反例验收后方可开放业务流量。

### 9.27.3 V1 Serving退役补充 — 2026-11-13

- 研究问题生成、技术阶段内容、技术图谱当前配置和智能推荐技术发布血缘全部切换到
  `technology_insight_mvp_v2_eto_cluster_technology`或`technology_ads_v2_20261026`。
- 增加V1退役工具，删除前强制核对V2各表行数、19,430条阶段展示内容和406条研究问题来源节点的
  V2覆盖及热点结果等价性；按证据子表优先顺序物理删除Doris V1 Serving行并执行删除后零残留校验。
- 历史研究问题内容不重新调用大模型；其原始生成报告和Iceberg V1 namespace作为不可变审计材料保留。

## 9.27.3 — 2026-11-13

- 技术阶段研判当前业务版本统一为`technology_insight_mvp_v2_eto_cluster_technology`；V1保留为历史审计
  版本，不删除其19,430条研判或134,941条证据。
- 经19,430个技术点全部阶段业务字段及134,941条证据逐项等价校验后，将既有DeepSeek典型任务和案例内容
  按`technology_node_id`投影至V2，不重复调用模型，也不把两个版本混入无版本条件的当前查询。
- V2投影使用独立`data_version`，并在`content_evidence.projection`保存来源/目标模型、来源assessment、
  等价投影方法和时间；发布后校验任务、案例、Hash和审核状态全部非空。

## 9.27.2 — 2026-11-12

- `ads_paper_profile.title`发布时移除HTML、XML、MathML标签、隐藏脚本/样式内容及非法控制字符，解码
  HTML字符实体并归一空白；保留标签内可见文字、多语言Unicode字符和数学符号。
- 清洗结果为空时确定性回退到OpenAlex Work ID，继续保证`title`非空；`title_original`保留来源原文，
  不改写只读来源或DWD事实。
- 论文ADS数据版本提升为`202611120275`；使用`./scripts/publish_publication_ads.sh --paper-only`
  可对既有Doris论文画像执行幂等全量修正。

## 9.27.1 — 2026-11-11

- `ads_scientific_update_signal`在智能推荐首版的3条论文信号之外，新增1条可追溯机构信号。
- 机构从排名第1论文的署名机构中，按固定机构Snapshot的`works_count DESC, institution_id ASC`稳定选取；
  当前结果为University of Oxford，信号语义为`INSTITUTION/NEW/NEW_PUBLICATION`。
- 该信号仅表示机构新增一条入选论文关联，不表示机构画像变更；来源固定到署名机构关系与机构DWD
  Snapshot，重复发布保持同一`signal_id`、快照与哈希。

## 9.27.0 — 2026-11-11

- `ads_technology_stage_assessment`向后兼容新增典型任务、代表性案例示意、内容性质及独立模型血缘字段；
  不改变阶段判定、逻辑Key、规则模型版本或既有证据关系。
- 使用`.env`中的DeepSeek配置，按技术画像、八阶段研判和最多5条既有阶段证据生成3至5项任务及一段案例
  示意；每条结果保存Provider、Model、Prompt、输入Hash、生成时间、审核状态和证据快照。
- 案例内容固定为`LLM_DEMONSTRATION`且未经人工事实核验；模型不得虚构企业、产品、客户、收入、融资、
  监管批准、日期、地点、数字或URL，论文、专利及科研项目不得表述为已商业化。
- 发布支持逐输入Hash缓存、失败恢复和Doris分批Unique Key部分更新；完整发布必须覆盖固定阶段模型版本的
  全部研判行，前端不得去掉“AI生成案例示意”标识后展示为真实成功案例。

## 9.26.1 — 2026-11-11

- 不新增物理拼接搜索列；为人才、技术、机构、项目和技术热点信号的10个缺失名称字段新增ICU多语言
  倒排全文索引，并对历史rowset显式执行`BUILD INDEX`。
- 多字段查询固定使用`SEARCH(:escaped_query, :options_json)`和`type='best_fields'`；所有`fields`成员都
  必须已有可执行全文索引。人才别名、姓名规范变体和机构缩写/别名继续使用数组成员精确过滤。
- 新增索引不改变业务字段、逻辑Key、行数据或`data_version`，也不把技术热点信号拼入一对多的技术画像。

## 9.26.0 — 2026-11-10

- 新增`ads_city_domain_resource_yearly`和`ads_institution_domain_resource_yearly`，分别以
  `city_location_id,statistics_year,domain_id`和`institution_id,statistics_year,domain_id`为逻辑Key。
- 两张表从固定论文、年度引用、人才及项目机构关系证据按Domain独立重算；人才、项目重新去重，均值、
  覆盖率和金额来源状态重新计算，不从Field或Subfield事实求和。
- 城市表发布10城×11年×4个Domain完整网格440行；机构表发布64,836行，覆盖2,175家机构，深圳机构
  补齐零值网格。
- Domain表无重复Key、负指标或资金参与遗漏；全部440个城市Domain单元的去重人才数均小于对应Field
  人才数之和，验证不得使用Field简单加总替代Domain重算。

## 9.25.0 — 2026-11-10

- 新增`ads_city_field_resource_yearly`和`ads_institution_field_resource_yearly`，分别以
  `city_location_id,statistics_year,field_id`和`institution_id,statistics_year,field_id`为逻辑Key。
- 两张表直接从固定论文、年度引用、人才及项目机构关系证据按Field独立重算，不从Subfield事实求和；
  人才和项目在Field目标粒度重新去重，均值、覆盖率和金额来源状态重新计算。
- 城市表发布10城×11年×26个Field完整网格2,860行；机构表发布238,289行，覆盖2,175家机构，深圳
  机构补齐零值网格。
- Field表无重复Key、负数或资金参与遗漏；2,442个城市Field单元的人才去重数小于Subfield人才数之和，
  明确验证不得用Subfield简单加总替代Field重算。

## 9.24.1 — 2026-11-09

- 为`ads_paper_profile.title`新增`idx_paper_profile_title_multilingual`倒排全文索引，使用ICU多语言分词，
  支持中文、英文、日文及其他Unicode文字的统一标题检索。
- 索引启用小写归一、空停用词表、短语位置和V3字典压缩，并显式`BUILD INDEX`回填既有4,000,000篇论文。
- 前台查询契约改为传入含显式`title:`字段的已转义DSL并调用`SEARCH(:title_search_dsl)`；调用方必须
  转义SEARCH DSL特殊字符，不得把`LIKE '%关键词%'`误认为可由该倒排全文索引加速。

## 9.24.0 — 2026-11-09

- `ads_talent_profile`新增`impact_description`及内容性质、Provider、Model、Prompt版本、输入Hash、生成时间、
  审核状态和证据快照字段，为15名重点人才提供可直接展示且可审计的中文影响描述。
- 首版输入严格限定为人才主画像职称与论文指标、Top 10代表论文、已关联专利及已核验荣誉；DeepSeek不能
  创建输入外事实，不得把引用量解释为现实社会贡献，也不得把授权专利表述为商业转化。
- 每条描述至少引用3篇代表论文；存在专利或荣誉时必须分别引用至少1条对应ID。证据快照保存支撑ID、
  不确定性说明和置信度，审核状态固定为`MODEL_GENERATED_NOT_HUMAN_VERIFIED`。
- 发布只部分更新固定`perfect_data_v1_20261106`的15名人才，不影响其他画像字段或非重点人才。

## 9.23.0 — 2026-11-09

- `ads_talent_profile`新增社会影响代理分、人才培养代理分、高校教职年限、证据状态、版本、截止日和
  解释字段；不改变人才主键、分类关系或既有学术力公式。
- `social_impact_academic_proxy_v1`覆盖固定100,000人，分数严格等于当前`academic_capability`，明确标记
  `ACADEMIC_IMPACT_PROXY`；期刊质量分尚未接入，不把该结果解释为现实社会贡献。
- `talent_cultivation_teaching_tenure_proxy_v1`覆盖v5固定100名领军人才，基础分50，加经确认高校教职
  日历年并集每年2.5分、20年封顶；结束时间为空且当前状态未知的经历不推断为在任。
- 无可计算教职年限的领军人才保留基础分并标记`BASE_ONLY_UNKNOWN_DURATION`，非领军人才数值保持NULL并
  标记`NOT_APPLICABLE`；发布器执行部分更新、版本固定和全量质量对账。

## 9.22.0 — 2026-11-08

- `ads_technology_dynamic_evidence`职责收敛为关键事件表，仅保留45条`EVENT`，每项动态各一条论文发表、
  专利申请和项目启动事件；删除该发布内的`TREND_POINT/PAPER/PATENT/PROJECT`复制行。
- 趋势改为直接读取`ads_technology_hotspot_yearly`；论文、专利和项目列表分别读取既有技术关系表并联接
  profile表，不再在事件表重复保存。
- 发布器和验收同步改为event-only，确保重复发布不会重新产生非事件行；动态内容引用限定为三条代表事件
  对应的统一实体ID。

## 9.21.0 — 2026-11-08

- 技术动态`EVENT`清理为`PAPER_PUBLICATION`、`PATENT_APPLICATION`、`PROJECT_START`三类；每条动态
  分别使用排名第一的论文、专利和项目形成三条一对一实体事件，不再发布增长加速或论文峰值聚合事件。
- `ads_technology_dynamic_evidence`新增`event_type`、`event_time_point`、`event_time_precision`以及
  `related_paper_id/related_patent_id/related_project_id`；项目缺少日期时以有效开始年份一月一日表示并标记
  `YEAR`精度。
- DeepSeek逐事件输入只包含技术动态标题及三项关联成果的标题与简介，不传实体ID；程序按事件序号确定性
  回填统一ID和证据映射，避免模型生成或误配论文、专利、项目ID。
- 新增事件类型、时间、profile主键联接和同动态证据存在性校验，确保每个事件关联正确实体。

## 9.20.0 — 2026-11-08

- 明确`ads_technology_dynamic.change_rate`为比例值，并新增可直接展示的`change_rate_percent`和固定为
  `RATIO`的`change_rate_unit`；例如`2.6614583`表示`266.14583%`。
- `PAPER/PATENT`证据ID分别统一为`ads_paper_profile.paper_id`和`ads_patent_profile.patent_id`，新增
  `source_entity_id`保留技术关系表原始ID；动态内容引用同步为相同统一ID。
- 发布时清理证据标题中的HTML标签，并增加数据库联接、内容引用一致性和HTML残留验收。
- 新增`ads_technology_dynamic_event_content`，为每个时间线事件分别保存事件具体内容、研究背景和行业影响；
  全部由`.env`配置的DeepSeek生成并保存模型血缘，旧动态级内容仅保留兼容用途。

## 9.19.0 — 2026-11-08

- 新增`ads_technology_dynamic`，从已筛选热点信号、2025年度热度趋势和2021—2025年确定性关键事件中
  发布15条跨领域完整技术动态；变化率固定为热度同比率，提及次数固定为热点支持论文数。
- 新增`ads_technology_dynamic_content`，使用`.env`中的DeepSeek配置生成事件具体内容、研究背景和
  行业影响；15条均保存真实Provider、Model、Prompt、输入Hash、生成时间和逐陈述证据映射。
- 新增`ads_technology_dynamic_evidence`，统一发布66个时间线事件、165个趋势点、75篇论文、60件专利
  和43个项目，共409条可下钻证据。
- 模型只能引用固定证据包内ID；行业影响区分事实支撑、潜在影响和证据不足，科研项目不得冒充商业落地。
- 新增独立配置、发布脚本、运行文档、缓存、报告及单元测试；重复发布使用相同逻辑Key和数据版本。

## 9.18.0 — 2026-11-08

- 新增`ads_technology_graph_edge_paper`，为首条完美技术交叉关联物化25篇组合级代表论文；17篇参与
  18条固定Snapshot跨技术引用，核心论文排名完全由可复算证据决定。
- 为`edge_6dc3fbe131eae3f9fe8b47055ffeb70a`发布3条同时连接两端的科研项目，全部标记
  `related_side='BOTH'`和`RESEARCH_PROJECT_EVIDENCE`；不复制其他edge项目。
- 依据ACS、NSF和NIH官方记录补齐上述3个项目的`name_original/name_en`，以平台中文译名补齐
  `name_zh`并标记`PLATFORM_TRANSLATION`；NIH核心项目编号由误写的`R21DK13266`校正为
  `R21DK132666`，随后重新物化edge项目中文名。
- 共同机构表保持5行不变，edge头部投影`institution_rank=1`的UCLA为核心机构。
- 新增DeepSeek循证协同原理及Provider、Model、Prompt、输入Hash、证据JSON、审核状态和生成时间；
  模型只能总结固定论文、引用、专利、项目和机构证据，不能创建输入外事实。

## 9.17.0 — 2026-11-07

- 启用`ads_talent_yearly_metrics.academic_capability`，为2015—2026已有的全部人才年度键发布三年滚动、
  学科内百分位学术影响力代理分；无当年主学科时退回同年全体人才基准。
- 分数固定使用年度收到引用数50%、论文数20%、第一/通讯作者角色次数20%、合作者数5%、新Topic数5%；
  原始指标为0时对应分项为0。
- 2015和2016标记为短窗口，2017—2025为完整三年窗口，2026为截至2026-09-18的YTD；不得将YTD与
  完整年度直接排名解释。
- 发布只部分更新年度表的评分与版本列，不覆盖论文、引用、项目、专利等既有字段；验收覆盖10万人，
  并单独要求15名重点人才2015—2026共180条分数无空值。

## 9.16.0 — 2026-11-07

- `ads_talent_mobility_yearly_flow`向后兼容新增8个当前单一原因字段；不改变`flow_id`、流向边粒度、
  人才去重口径或既有事件识别规则。
- 当前所有流向边统一写入`reason_code='PERSONAL_DEVELOPMENT'`和
  `reason_label='个人发展原因'`；前台原因标题直接读取`reason_label`，说明读取`reason_description`。
- 当前原因是`BUSINESS_DEFAULT`产品展示分类，不是已核验的个人动机或因果分析；因此分析置信度和证据
  保持空，覆盖状态明确标记为`DEFAULT_ASSIGNED`。
- 既有Doris行通过非空字段默认值原位补齐；旧Iceberg Stage仍可加载公共列，新物化Stage会显式生成
  全部原因字段，来源Snapshot和既有Iceberg对象均不改写。

## 9.15.0 — 2026-11-06

- 新增`ads_institution_report`，一份外部机构报告一行，以`institution_id`连接机构画像、正式履历、
  专家和项目，不使用机构名称反查实体。
- 首版`institution_reports_perfect_v1_20261106`为26家完美机构各发布一条官方报告、官方详情页或
  官方知识库记录；机构覆盖、必填字段、孤儿机构和重复外部ID检查均必须为0。
- 保存外部报告ID、编号、双语题名与摘要、日期精度、团体作者、出版信息、原文链接、关键词、文件、
  正文范围、分类、相关文献/作者/机构ID及完整来源治理字段。
- 26条首版记录均为团体作者。由于没有充分报告署名证据匹配当前15名MVP人才，人才作者ID保持空且
  标记`UNMATCHED`，不以机构任职或主题相关性虚构作者关系。

## 9.14.0 — 2026-11-06

- `ads_paper_profile`向后兼容新增`primary_source_name`、`primary_source_name_zh`、
  `primary_source_type`、`primary_source_issn_l`、`primary_source_publisher`和
  `primary_source_is_core`六个可空便利投影。
- 字段只按论文`primary_source_id`关联固定OpenAlex `dwd_source` Snapshot，不改变400万篇MVP core
  论文范围、主键或论文指标；未匹配或来源本身缺失的属性保持`NULL`。
- Publisher不使用Host Organization兜底；Core只表示CWTS Core Sources覆盖，不表示JCR分区、
  影响因子或期刊等级。
- 新发布使用独立`publication_ads_mvp_v3_stage`保留旧v2 Stage，不覆盖既有Iceberg对象。
- 已向v3 Stage和Doris发布4,000,000篇，唯一`paper_id`均为4,000,000；名称、类型、ISSN-L和Core
  状态分别覆盖3,610,407、3,610,269、3,047,976和3,610,407篇。固定Source Snapshot的中文名和
  Publisher均无值，两个投影保持`NULL`。同版本完整重跑成功，行数和汇总不变。

## 9.13.0 — 2026-11-06

- 新增`ads_technology_milestone_event`，为技术趋势折线图发布起源、论文峰值、论文增长加速、首次专利和
  首次科研项目证据五类确定性关键节点；每技术每类型最多一条。
- 标题与摘要由固定模板生成并保持简短；首版不调用DeepSeek，模型Provider、Model、Prompt、输入Hash
  和生成时间全部为空，事件性质固定为`DETERMINISTIC_DERIVATION`。
- 增长加速要求上一观察年论文数大于0、当前不少于3篇且增长至少50%；峰值并列取最早年份。
- 事件保存当前值、前值、增长率、来源表、来源逻辑记录和覆盖状态；规则节点不得展示为专家认定的重大
  技术突破、产业化成功或因果结论。
- 已向Iceberg `technology_ads_v2_20261026`和Doris发布75,649条：起源19,430、论文峰值19,430、
  增长加速3,944、首次专利19,430、首次科研项目13,415；逻辑Key重复和语义违规均为0。

## 9.12.0 — 2026-11-06

- 在`ads_sz_gkx_industry_cluster`原地补充2021—2025年度发展方案，不建立平行集群表，不修改DWD、
  DWS、来源CSV或既有Iceberg对象。
- 15个集群各发布5个年度；每年固定3项发展目标、5项具体任务和4项保障措施，共75个集群—年度、
  225项目标、375项任务和300项保障措施，所有标题和明细必须有值。
- 年度方案使用结构化大模型生成，保存模型、Prompt版本、输入Hash、发布ID和数据版本；值性质固定为
  `LLM_SYNTHETIC`，不得解释为真实政策、历史事实或实施成效。
- 发布前后对原有17个集群画像、统计和版本字段执行全量Hash保护；只允许新增年度方案字段发生变化。

## 9.11.0 — 2026-11-06

- 从`ads_technology_graph_edge`固定发布30条重点技术交叉关联，矩阵项直接补齐组合中文名、关联强度
  等级与数值、2020—2022/2023—2025论文口径及增长率、全期论文数和证据约束协同说明。
- 新增`ads_technology_graph_edge_institution`，每边发布5家同时覆盖两端技术的核心共同机构，并优先
  展示首版26家重点机构；排名由两端论文、专利和项目证据共同决定。
- 新增`ads_technology_graph_edge_patent`，从固定Iceberg snapshot恢复全部共同专利，不使用单节点
  Top 20代表专利反推；每边明细数强制与`shared_patent_count`对账。
- 新增`ads_technology_graph_edge_project`，只桥接已有`ads_technology_application_case`证据的首版重点
  项目；无证据时允许为空，不按主题名称伪造项目关系。

## 9.10.0 — 2026-11-06

- 发布首版完美数据，覆盖15名人才、26家机构和38个项目；数据直接写入
  `ads_talent_profile`、`ads_institution_profile`、`ads_project_profile`和`ads_talent_project`，
  不创建平行展示表，不改变前端原表读取路径，也不反向更新DWD。
- `ads_institution_profile.description`补齐200至300字中文简介，新增`typical_cases` JSON保存科学突破、
  技术转化、重大科研平台、社会影响四类案例；派生与模拟回退性质在元素内部保留。
- `ads_project_profile`新增研究目标、技术路线、阶段成果、成果摘要与关联专利字段；每项目固定3阶段、
  5族关联专利。首版190条项目—专利关系均为`INFERRED_CANDIDATE`，金额保留来源或模拟性质。
- `ads_talent_project`新增前端角色字段；49条关系前端显示项目成员，原
  `funded_output_author/unverified`事实字段不变。四张原表统一增加完美数据发布与审核标记。
- 原表写入和完整性校验通过后，精确移除历史试运行创建的7张`ads_showcase_*`表。

## 9.9.0 — 2026-11-05

- `ads_talent_honor_detail` 新增 `organization_name_zh`、`honor_name_zh`，保留既有英文字段并为
  `talent_honor_structured_mvp_v1_20261101` 的93条荣誉补齐确定性中文名称。
- 新增两院院士只读 Excel 适配、人才实体匹配、DWD 成员身份发布和 ADS 发布链路。匹配同时使用中文名、
  英文名、官方履历中的机构、学部/学科和候选差值；只有达到固定分数、差值且存在独立身份支持的记录
  才写入正式事实，其余保留在复核报告，不以同名直接落表。
- 来源工作簿发布前后核对路径、大小、mtime 和 SHA-256；发布保存来源记录ID、官方链接、证据文本、
  匹配依据及不可变 release，不修改工作簿。

## 9.8.0 — 2026-11-04

- 发布人才—企业合作MVP v1；只有同一项目下的同篇受资助论文证据或人才发明人—企业confirmed assignee
  共同专利证据进入合作画像，同项目不同论文共现不认定为合作。
- 新增合作项目、共同论文和共同专利三张完整下钻表；项目详情保留名称、简介、时间、Topic/Field、金额性质
  与资金使用覆盖状态，专利不伪装成项目产出。
- `cooperation_score`和`cooperation_score_version`改为非空；v1按项目40分、论文30分、专利15分、
  十年内最近度15分计算，并保存完整构成快照。
- 合作项目人民币金额同时纳入`SOURCE_CONVERTED`和明确标记的`SIMULATED_*/LLM_ESTIMATED_*`值，真实与
  估算金额分别统计；无合作项目时金额为空，当前无预算/支出事实时资金使用状态为`NOT_AVAILABLE`。

## 9.7.0 — 2026-11-04

- 新增4张技术/机构/人物推荐演示卡片，逐篇计算实体—证据语义相似度，并以既有关系置信度加权形成
  卡片分；相似度不表示事实概率、实体间相似度或全网影响力。
- 新增完整源文档证据表，保存原文URL、来源、时间线、代表性报道排名、逐篇理由和DWD/DWS/ADS血缘。
- 新增事实三元组表；每条主体—谓语—客体绑定具体文章与证据，并要求支撑片段逐字存在于模型输入。
- 机构发布关系和人物来源确认关系均保留语义边界，首版白名单不宣称全量候选Top 4。

## 9.6.0 — 2026-11-04

- 新增`ads_media_target_network_metric`42行，以目标去重媒体来源数作为当前影响力代理，显式保存
  `MEDIA_SOURCE_COUNT_PROXY`口径；不代表受众规模、转载量或社会影响。
- 新增`ads_media_article_keyword`，按54篇新闻标题与摘要执行确定性词频提取，保存总频次、标题频次、
  摘要频次、语言、输入Hash和规则版本，用于媒体节点及目标节点词云。
- 为73条`ads_media_article_relation`统一增加`MEDIA_WEBSITE_PUBLICATION/媒体官网刊登`路径；该值不表示
  媒体间转载链或传播方向。
- 新增`ads_media_target_region`，只发布机构本身、人才当前机构和技术关联机构的COUNTRY/PROVINCE/CITY
  目标地域桥接；不建设媒体来源地域过滤。
- 情感过滤固定只消费28条新闻—技术情感关系；启用情感条件时排除INSTITUTION和AUTHOR目标。

## 9.5.0 — 2026-11-04

- 新增媒体、论文、专利、项目四指标完整两两相关及-3至+3年滞后结果924行；同期结果形成4×4矩阵。
- 新增媒体与论文、专利、项目双向1—3阶Granger预测关联检验396行，以及10年滚动耦合热力图3,498行。
- 新增66条证据约束机制解读草稿；草稿固定待人工复核，相关和Granger结果均不得解释为真实因果。
- 投融资和政策指标从新相关矩阵、Granger和热力图发布中完全移除；统计输入仅接受`OBSERVED`和
  `OBSERVED_ZERO`，其他状态不填0且不得进入计算。

## 9.4.0 — 2026-11-04

- 为`ads_talent_industry_activity`新增论文科研基础分、小样本收缩产业证据分、门槛前加权分和学术门槛分；
  原专利/项目分项继续保留作为可解释证据。
- 节点级最终分升级为`round(min(94.9,0.40*Q+0.60*I,35+0.60*Q),1)`；论文水平限制最终上限，
  产业候选总体较小时产业证据分向50收缩，最终分不再产生99.x或100。
- `score_version`升级为`talent_industry_activity_mvp_v2`；人才级产业力汇总升级为v2，直接聚合节点
  `industry_evidence_score`，避免对小样本和论文门槛重复计算。

## 9.3.0 — 2026-11-03

- 新增`ads_talent_industrial_capability_result`，按人才和模型版本保存论文科研基础分、二级产业活动证据分、
  论文质量上限、最终产业力分、档位、证据状态和输入版本。
- 全体人才均由论文数、被引、MVP core H指数和CWTS Core来源分计算连续论文基础分；无产业证据时不设
  60分保底，最终分为`0.60*论文基础分`并标记`RESEARCH_ONLY`。
- 有产业证据时只聚合固定分类体系的二级产业，对小样本分数向50收缩，再使用Top 3加权和有界广度奖励；
  最终分同时受`35+0.60*论文基础分`限制，并硬性封顶为94.9。
- 为`ads_talent_profile`新增11个`industrial_capability_*`当前版本便利字段；完整版本、中间分和血缘继续以结果表
  为准，不得从产业节点分临时取最大值。

## 9.2.0 — 2026-11-03

- 新增`ads_media_breaking_event_candidate`，从固定DWD媒体文章Snapshot按发布时间稳定选择最新5篇，
  一篇文章一行发布候选触发原因、关键事实、涉及实体、传播渠道建议和中文应对简报草稿。
- 模型输出保存Provider、Model、Prompt、逐条输入Hash及DWD/DWS血缘；候选统一标记需人工复核，未对齐
  实体不得伪造平台ID。
- 当前选择性样本不具备持续监测基线，短期增长、异常情感和来源集中度均显式标记基线不足；“最新5篇”
  只用于实现候选列表，不解释为已检测到真实突发舆情。

## 9.1.0 — 2026-11-03

- 为`ads_media_source_profile`新增`source_name_zh`，当前36个来源全部写入非空中文展示名称。
- 新增`media_source_name_zh_v1`固定翻译映射；保留`EurekAlert`、`Phys.org`、`Axios`等品牌名，翻译其
  机构或媒体语义部分。映射同时保存`media_source_id`和原始来源名，原始名变化时拒绝静默套用旧翻译。
- 该字段只用于中文界面展示，不替换`source_display_name`，不改变来源身份、域名或边关系口径。

## 9.0.0 — 2026-11-03

- 新增`ads_media_source_profile`，按`release_id + media_source_id`保存36个媒体来源的名称、域名、
  所有者类型、编辑独立性、语言、国家或地区及核验信息；来源列表不再依赖边表去重。
- 从`ads_media_source_target_edge`移除`source_display_name`、`source_domain`、`source_owner_type`、
  `editorial_independence_type`和`target_name`，边表只保留来源ID、目标ID、观察窗口、关系计数及血缘。
- 迁移先从既有边表回填历史来源画像，再移除冗余列；历史回填无法恢复的语言、国家及核验字段保持NULL，
  重新发布时由固定DWD媒体来源补齐。

## 8.10.0 — 2026-11-03

- 为`ads_institution_patent`全部100,358条代表专利记录新增确定性人民币虚拟技术转化额、模拟类型和
  规则版本；金额仅用于演示，不是实际成交、许可收入或专利估值。
- 为`ads_institution_profile`新增代表专利虚拟转化额合计、参与求和的专利数、Top20范围状态和版本；
  有代表专利的11,324家机构逐行对账（含当前非active历史机构），无代表专利机构金额与数量写0。
- 聚合只覆盖`ads_institution_patent`每机构最多20件代表专利，禁止解释为机构全量专利转化额或跨机构
  真实市场规模。

## 8.9.0 — 2026-11-03

- 新增22个有新闻技术点的1965—2026年度趋势表，发布1,364行媒体、情感、论文、专利、项目、投融资
  和政策词指标；投融资当前无事实数据，按需求置0并显式标记未覆盖。
- 新增28条逐新闻—技术情感判断和18条可回链原始新闻/论文/专利的政策关键词证据。
- 新增770条-3至+3年Pearson滞后相关；341条可计算，429条因无方差保持NULL。新增4张表97个字段的
  Column Comment均非空。

## 8.8.0 — 2026-11-03

- 回填旧`media_focus_ads_v2_20261103`热点热度，消除22个历史`heat_value`空值；v2/v3/v4共66条热点
  均满足`heat_value=article_count>=1`。
- 将首月增长率统一修正为1.0（100%）并标记`INITIAL_100_PERCENT`；v3/v4共80条月度记录增长率均非空。
- 发布`media_focus_ads_v4_20261103`，来源DWS为`media_focus_insight_dws_v3_20261103`。

## 8.7.0 — 2026-11-03

- 为`ads_media_hotspot`增加基于去重文章数的热度、排名、等级、口径和最近观察月增长字段。
- 新增`ads_media_hotspot_monthly`40行，增长率为当月新增去重新闻数除以上月末累计去重新闻数；首月
  没有历史基数时保持NULL并标记`NO_BASELINE`。
- ADS发布升级为`media_focus_ads_v3_20261103`；热度和增长仍属于54篇选择性样本，不能解释为全网热度。
- 为全部8张`ads_media%`表共208个字段补齐中文Comment，空字段注释数为0。

## 8.6.0 — 2026-11-03

- 新增`ads_media_hotspot`22行，保存提炼热点名、逐热点情感分/标签/理由、政策相关潜力估算及完整模型
  血缘；热点名均不等于原技术点名称。
- 新增`ads_media_technology_coupling`28行，发布媒体关注、技术产出、项目、规则模拟投融资、模型估算
  政策相关性分项和逐边分析摘要。
- 新增`ads_media_focus_assessment`1行：热点22，正向21、中性0、负向1，总体情感57.86分；总体耦合
  67.67分，等级MEDIUM。
- 全部结果固定为`HYBRID_RULE_LLM_ESTIMATE_NOT_STATISTICAL_CORRELATION`，不表示统计相关或因果。

## 8.5.0 — 2026-11-03

- 新增`ads_media_article_relation`，发布54篇选择性样本中的73条文章—技术/机构/人才关系及逐条证据；
  其中28条新闻—技术关系均保存人工批量审核血缘。
- 新增`ads_media_target_daily`、`ads_media_source_target_edge`和`ads_media_focus_overview`，支持时间线、
  目标日计数、媒体—目标网络和样本总览。
- 当前发布明确为`SELECTIVE_SAMPLE`；不提供热点、情感、传播路径、统计耦合、滞后或因果指标，禁止以0
  或中性值填补未支持能力。

## 8.4.0 — 2026-11-02

- 对`ads_project_profile.amount_cny IS NULL`的全部项目补充确定性模拟人民币金额。
- 复用深圳规则的581,984.8125元冻结中位数和按项目ID的0.8000—1.2000系数，
  新值标记为`SIMULATED_GLOBAL_SHENZHEN_MEDIAN_V1`。
- 不修改来源`amount`、`currency`、汇率和归一状态；来源换算值和原深圳模拟值保持不变。
- 模拟金额只用于可比分析，不是项目真实获批、到账、承担经费或财政投入。

## 8.3.0 — 2026-11-02

- 为`ads_technology_profile`增加全球年度技术投入人民币规则模拟值、上下界、年度、范围、置信度、
  中文依据、不确定性及完整方法血缘字段，覆盖全部19,430个ETO技术点。
- 金额单位固定为人民币元，口径为年度全球研发、工程化和商业化投入；不是市场规模、收入、采购额、
  单纯融资额或已核验市场事实。
- 规则使用论文、专利、企业、项目和产业化潜力全体百分位加权，经阶段系数和对数金额区间映射；
  不调用大模型。ETO技术簇存在语义和证据范围重叠，各技术模拟金额禁止相加。只有显式
  `--publish-existing`才执行Schema迁移和Doris部分列更新。
- 2026-11-02实际发布19,430条且无过滤行，基准模拟金额为1000万元至126.141亿元；全部记录固定为
  `CNY/RULE_SIMULATED/LOW`，模型和Prompt版本为空，方法版本为`technology_investment_rule_v1`。

## 8.2.0 — 2026-11-02

- 为`ads_technology_hotspot_snapshot`增加证据与技术转化不确定性风险分、三级风险、覆盖状态、定义版本
  和展示说明；新增模型版本`technology_insight_mvp_v3_evidence_risk`，不覆盖v1/v2历史行。
- 前沿技术范围固定为`EMERGING/EARLY_EMERGING/WATCH/ESTABLISHED_GROWING`；证据不足和成熟状态
  分别保留`INSUFFICIENT_EVIDENCE`与`NOT_APPLICABLE`，不伪造高、中、低等级。
- 风险分为作者扩散、机构扩散、科研影响和专利信号四项等权支撑分的反向值；80分及以上为高风险，
  60至不足80为中风险，低于60为低风险。
- 该指标只描述现有内部证据与技术转化不确定性，不代表安全、伦理、监管、投资或商业风险。

## 8.1.0 — 2026-11-02

- 为`ads_technology_data_coverage`的MARKET域增加市场热度模型估计字段，覆盖92个
  `DISRUPTIVE_CANDIDATE`，保存0–100分、五档等级、驱动因素、不确定性、置信度和模型审计信息。
- 92条写为`MODEL_ESTIMATED`且`evidence_count=0`；其余19,338条继续保持`NOT_AVAILABLE`。模型估计
  不表示已接入市场规模、收入、融资、采购或客户采用事实。
- 技术ADS加载改为只复制Iceberg源与Doris目标的共有字段，保证新增Doris展示字段不会破坏既有发布加载。

## 8.0.0 — 2026-11-02

- 从 `ads_institution_news` 删除冗余 `talent_ids`、`experience_ids`；新闻按
  `institution_id` 连接 `ads_talent_experience` 获取人才和经历。
- 中国机构展示名统一复用 `ads_institution_profile.name_zh`；英文名复用 `name_en`。
- 全量检查并修正 `ads_talent_experience.institution_name`：已确认中国机构在机构画像有中文名时，
  履历展示名必须与该中文名一致。

## 7.1.0 — 2026-11-02

- 新增 `ads_institution_news`，按重点人才正式履历机构提供官网新闻查询。
- 机构集合只来自 `ads_talent_experience` 中已确认且有机构详情的经历，明确排除
  `dwd_author_experience_candidate`。
- 首批覆盖 5 名重点人才、21 家机构、63 条新闻，每机构最低 3 条；保留人才 ID、经历 ID、
  官网发布日期、来源链接及直达/列表链接质量状态。

## 7.0.0 — 2026-11-02

- 从 Doris ADS 删除 `ads_talent_image_candidate`、`ads_talent_honor_candidate` 和
  `ads_talent_experience_candidate`；候选与审核队列只允许保存在 Iceberg DWD/DWS。
- 删除 ADS 候选表不删除 DWD 候选数据，既有来源、证据与审核血缘继续保留。
- 对15名重点人才纠正弱机构/重复机构绑定；只有已存在于 `ads_institution_profile` 且为
  `full/structured + confirmed*` 的机构履历可直接写入 `ads_talent_experience`，其他履历只留候选层。
- 新增确定性、可幂等重跑的履历发布配置与发布器；本批包含6条新增正式履历和42条既有履历纠正。

## 6.37.0 — 2026-11-02

- 新增15人政治展示分、44条子项和48条证据：每人包含科学精神子项，并按已抽取价值主题生成逐项分数；
  子项点击可展开H-index指标依据或媒体表述上下文和原文链接。
- 科学精神使用`min(H-index,100)`占位；价值主题公开表述归纳基础分95、来源支持主题基础分90，同一主题
  被两篇报道支持增加2分；政治展示分为科学精神和价值观平均分各50%。
- 75分及以上为“合格”。当前14人合格、1人普通，分数范围71.00—96.50；结果同步投影到
  `ads_talent_profile`七个当前字段。
- 全部记录标记`SYNTHETIC_DEMO_NOT_POLITICAL_INFERENCE`。H-index和媒体价值主题不能真实测量政治
  立场或中立性，因此该分数不得用于意识形态、忠诚度、纪律、准入或风险决策。

## 6.36.0 — 2026-11-02

- 使用固定标准词表从30条来源已确认报道中抽取15名人才的热点话题和价值主题；未调用外部大模型，
  抽取版本和规则可复算。
- 新增`ads_talent_topic_value_summary`保存人才—标准项的去重报道提及次数，新增
  `ads_talent_topic_value_evidence`保存逐报道来源上下文、标题、媒体、日期、URL、来源类型和表达依据。
- 向`ads_talent_media_report`追加话题/价值主题代码与中文名数组、来源上下文、抽取方法和版本字段，
  30条报道全部完成处理。
- 共生成78条逐报道证据，其中话题45条、价值主题33条；聚合为59条人才标准项，话题和价值主题均
  覆盖15人。公开表述归纳与来源支持的价值主题分开标记，后者不得冒充学者逐字引语。

## 6.35.0 — 2026-11-02

- 对`talent_media_refresh_mvp_v2_20261101`的30条来源已确认报道执行固定、可复算的词表规则评分，回填
  `ads_talent_media_report.sentiment_label/sentiment_score/risk_level`。
- 新增`ads_talent_media_sentiment_assessment`，按人才聚合2篇报道的平均情感分、正面报道数、初步风险、
  评估理由、输入release和覆盖状态，并向`ads_talent_profile`投影当前结果。
- 页面规则为聚合分不低于85显示“正面”，否则“普通”。当前15人均为正面、初步低风险，分数范围
  91.50—97.50；这是因为当前30条报道均为奖项、任命、科研成果、合作或人物介绍类正面来源。
- 不调用外部大模型；固定规则便于复算和审计。结果统一标记`RULE_BASED_LIMITED_MEDIA_SAMPLE`和
  `LIMITED_2_ARTICLES`，未检出风险词只表示这2篇固定报道中未观察到，不代表完整互联网舆情或事实风险。

## 6.34.0 — 2026-11-02

- 新增`ads_talent_integrity_score_demo`，为15名MVP人才保存固定版本的科研诚信页面演示分、展示等级、
  数据性质、生成说明和参考证据发布ID；同时向`ads_talent_profile`投影当前值。
- 页面规则固定为分数不低于92显示“优秀”，低于92显示“普通”。本版15人中11人为优秀、4人为普通，
  分数范围89—96。
- 本评分未使用撤稿、科研不端调查、纪律处分或可信负面事件数据，不具备事实评价效力；全部记录明确
  标记`SYNTHETIC_DEMO_NOT_EVIDENCE_BASED`，不得用于人员筛选、纪律判断或风险决策。

## 6.33.0 — 2026-11-01

- 新增`ads_talent_honor_detail`，将160条荣誉召回候选复核并拆分为93条正式展示事实：70条奖项、
  13条Fellow、8条科学院/院士身份和2条其他学术成员身份，覆盖15人中的13人。
- 当时在ADS保留160条`ads_talent_honor_candidate`审计记录（7.0.0已移出ADS）；76条证据参与正式事实并标记`verified`，
  84条导航、其他人物或不属于荣誉的误召回标记`rejected`。一段来源包含多项荣誉时不强塞进单行，
  而在详情表拆成一项一行。
- 详情页字段包含授予组织、荣誉名称、年份、来源支持的奖项介绍、获奖理由、证据文本、原文链接和
  来源候选ID。93条均有原文链接；77条有明确年份、7条有来源支持的介绍、11条有明确获奖理由，
  其余保持NULL，不根据奖项名称臆造。
- DWD 1.18.0正式实现`dwd_author_honor_membership`、`dwd_award`和`dwd_author_award`，将组织成员身份、
  奖项定义和个人获奖事实分表治理，并保留候选证据血缘。

## 6.32.0 — 2026-11-01

- 新增`ads_talent_public_enrichment`及六张证据/候选明细表，发布15名MVP人才的公开资料、双语简介、
  字段证据、头像候选、简介底稿、荣誉/经历候选和媒体报道。
- 15份中英文简介基于机构、院校、科学院或专业组织页面作多来源归纳，均保留来源URL、方法版本和
  `PENDING_REVIEW`；不直接大段复制来源文字。
- 向`ads_talent_profile`安全投影15份中英文简介，并只从`source_confirmed`断言投影3人的出生年份
  （4条断言，其中李亚栋的1964年由两个来源一致确认）、
  14个主页和12个当前职称；`gender`和`avatar_url`不推断、不回填。
- 发布46条字段断言、16个头像候选、20段简介底稿、160条荣誉候选、379条经历候选和15条媒体报道；
  候选均保留来源、核验状态和人员匹配依据，不冒充已审核事实。
- 首版没有运行情感或风险模型，`sentiment_label/sentiment_score/risk_level`保持NULL；不生成虚假的
  85%情感分或低风险结论。
- 新增6.32.0 Doris迁移、确定性ADS投影与发布脚本、DWD行数对账、部分更新保护和Schema测试。
- 数据补采发布`talent_media_refresh_mvp_v2_20261101`：替换不适合展示的PDF媒体候选，新增15人各2条、
  共30条来源已确认报道，标题、摘要、发布日期和原文链接完整率均为100%。经数据审核，首批15条
  `superseded`记录已从ADS删除，不可变DWD历史继续保留审计。该补采复用既有表结构，因此Schema
  版本仍为6.32.0。

## 6.31.0 — 2026-10-31

- 新增`ads_talent_observed_citation_metrics`，为MVP全部100,000名人才保存当前已物化引用边中的本人
  自引、他引、不可判定引用及他引率；逻辑Key为`talent_id + metric_version`。
- 首版固定`talent_observed_non_self_citation_mvp_v1`：引用方作者含本人记自引；引用方署名完整且不含
  本人记他引；署名缺失或存在空Author ID且未命中本人时记不可判定。
- 他引率分母只使用可判定引用；分母为0时保持NULL。全部计数、覆盖状态、引用范围、核心论文、引用边和
  署名Snapshot ID均保留，支持复算和审计。
- 当前引用边只覆盖MVP selected Work作为引用方的观察子集，因此有值结果统一标记`PARTIAL`，不得宣称
  OpenAlex或全球完整他引率；同时向`ads_talent_profile`投影当前版本七个便利字段。
- 新增6.31.0 Doris迁移、固定Snapshot物化服务、字段契约、加载与对账、幂等发布脚本、Schema测试及
  查询说明；不修改DWD源表。
- 正式发布100,000行：97,043名人才有可判定部分覆盖结果，37名只观察到不可判定引用，2,920名未观察
  到引用；共观察50,874,939条引用边，其中本人自引7,417,502、他引40,496,047、不可判定2,961,390。
  计数恒等式、比例范围、逻辑Key及画像投影不一致均为0。

## 6.30.0 — 2026-10-31

- 新增`ads_research_outcome_yearly_evidence`、`ads_research_outcome_scope_yearly`、
  `ads_research_outcome_trend_case`和`ads_research_outcome_scope_forecast`，补齐成果理论价值、应用性和学术
  影响力年度轨迹、趋势节点数量/变化/重点案例、学科与机构趋势以及范围预测。
- 发布1,811条成果年度证据、41,153条范围年度趋势、22,881条节点Top案例和10,944条范围预测；覆盖
  GLOBAL、238个Topic、26个Field、4个Domain和643家机构。
- 机构桥接由122篇署名证据成果扩展为342篇功能覆盖：原652条Top 20署名证据保持不变，其余220篇增加
  568条问题候选机构代理。代理显式标记`PROBLEM_CANDIDATE_PROXY`，不得解释为论文署名。
- 理论价值和年度引用历史没有真实时点来源，继续标记模拟；专利公开、授权和项目启动年度连接为确定性
  派生。范围预测是单篇未回测预测的等权聚合，统一标记`AI_ESTIMATED_NOT_BACKTESTED`。
- 发布校验中累计引用2026终值与当前累计引用不一致、重复Key、分数越界、超过Top 5、案例孤儿和预测
  标识异常均为0。

## 6.29.0 — 2026-10-31

- 新增基础研究成果评估演示的10张Doris ADS表，只处理
  `ads_research_problem_paper.evidence_level='DIRECT'`与`ads_paper_profile`交集中的342篇MVP论文；
  1,294条DIRECT候选中的952条来源ID回退论文不进入本次评估。
- 发布科学价值、应用潜力、创新性和学术影响力四维评分、综合分、逐项计算依据、2015—2026演示轨迹、
  2027—2029未回测预测以及投入/转化/跟进建议。
- 来源引用、FWCI、Topic、机构和论文—专利/项目连接保持观测或确定性派生语义；固定代理分、演示期刊
  影响因子、历史评分轨迹、预测和建议全部通过`value_nature/is_synthetic/review_status`明确标识。
- 首版不调用大模型，所有模拟项使用公开固定种子和CRC32确定性生成，规则解释文本由模板产生；重复发布
  可复算，不把演示数据冒充专家审核或真实成果转化结论。
- 机构桥接首版复用既有`ads_institution_paper`的机构Top 20代表论文关系，属于部分覆盖；主画像机构数仍
  使用论文级全量计数，缺少桥接行不能解释为无署名机构。
- 新增6.29.0 DDL、发布SQL、固定配置、执行脚本、Schema测试和发布验证报告。

## 6.28.0 — 2026-10-31

- 新增`ads_resource_optimization_recommendation`和
  `ads_resource_optimization_recommendation_evidence`，支持优化建议条目、展开实施方案、确定性优先级、
  预期效果以及按Subfield、机构、Field三个维度切换。
- 首版只使用2025年已评估、`is_critical_shortage=true`且`target_value>0`的真实可行动关键短板；
  7,952条逐指标证据按目标实体和Subfield合并为4,625条建议，不将零观测网格冒充确定短板。
- 优先级由差距严重度40%、指标广度20%、2023—2025持续性20%和覆盖可信度20%确定性计算；当前
  HIGH 909条、MEDIUM 2,664条、LOW 1,052条。方案由固定规则模板生成，不依赖大模型稳定性。
- 首版不处理管理机制改进，不宣称因果效果；预期效果是1—3年规划目标，必须用后续同口径数据验证。
- 建议表显式提供`institution_id`用于机构视图，但短板表继续以`target_type + target_id`表达多态目标，
  避免重复字段不一致。
- 机构建议名称在发布时重新关联`ads_institution_profile.name_zh`，仅在中文名为空时回退来源名称；重发后
  4,406条机构建议名称全部与机构画像中文名一致，建议标题不一致为0。

## 6.27.0 — 2026-10-31

- `ads_city_subfield_resource_yearly`和`ads_institution_subfield_resource_yearly`新增统一资金金额、参与金额
  计算项目数、估算项目数、金额覆盖率、来源构成和方法版本6个字段。产品统一读取
  `funding_amount_cny`，不再区分真实与模拟金额。
- 已有正人民币金额优先使用；缺失金额以固定中位数581,984.8125元乘
  `project_id + resource_funding_v2`确定性CRC32系数估算，系数范围0.8000—1.2000，同一项目幂等重跑
  金额不变。原项目画像金额和类型不改写。
- v2发布中城市表3,058,066个机构项目成员和机构表2,918,101个机构项目成员全部参与金额计算，
  `project_count=funding_amount_project_count`且`funding_amount_coverage_rate=1`，不一致均为0。
- 短板资金指标改为`PROJECT_FUNDING_CNY`；包含估算时明确标记
  `coverage_status='COMPLETE_WITH_ESTIMATION'`。统一金额是项目关联权重分配值，不是实际拨款、到账、
  承担额或地方财政投入。

## 6.26.0 — 2026-10-31

- 完成智能推荐与动态更新的方案评估和7张ADS逻辑表设计：版本化运行、主体更新信号、
  Top论文、人才推荐、Topic资源方向、Technology投资方向和通用证据链。
- 首版口径建议固定为`smart_recommendation_mvp_v1`：高H指数人才为MVP core人才中
  `h_index_score>=99`的前1%；只从这些人才署名的2026年MVP core论文中按截止日
  累计引用稳定选出全局Top 3。
- 每篇论文只推荐高H候选中H指数最高的一人，跨论文去重；资源方向只使用入选论文
  Primary Topic，避免次要Topic扩张。
- Topic到Technology首版只允许使用`ads_technology_profile.leading_topic_id`的
  `LEADING_TOPIC_PROXY_V1`多对多代理，强制披露非投资因果、非专家审核边界；无匹配不猜测。
- `NEW/CHANGED`必须通过前后已发布运行的存在性与规范化业务哈希比较产生，不按当前
  时间猜测；每个推荐必须能追溯模型版本、输入Snapshot、原始指标和计算步骤。
- 新增6.26.0 Doris迁移、固定发布配置、可重跑发布SQL、执行脚本和Schema测试；实际新增
  7张物理表，ADS物理表总数由179增至186。
- 已发布`smart_rec_2026_20260918_v1`：1条运行、3条NEW论文信号、3篇Top论文、
  3名人才、3个Primary Topic资源方向、78个Technology代理投资方向和87条证据。
  发布核验见`reports/smart_recommendation_mvp_v1_20261031/publication_report.json`。
- `ADS_SCHEMA.md`集中记录高H人才池、候选论文、Top 3、人才二次筛选与去重、
  资源Topic聚合与排名、Topic—Technology映射与排名、NEW/CHANGED、input/output/evidence
  哈希全部公式和稳定并列裁决，与已执行发布SQL一致。

## 6.25.0 — 2026-10-31

- 新增`ads_resource_benchmark_city`，冻结北京、上海、深圳、广州、杭州、南京、武汉、成都、西安和苏州
  十城基准；深圳只与排除自身后的九城等权均值比较。
- 新增`ads_city_subfield_resource_yearly`和`ads_institution_subfield_resource_yearly`，按2015—2025
  完整年度发布Subfield论文、年度新增引用、可观测人才、项目和真实/模拟资金。城市表发布完整零值网格，
  深圳机构也补齐完全无学科证据的零值行。
- 新增`ads_research_resource_shortage_yearly`指标长表，保存目标、同行均值/中位数/四分位、资源比例、
  差距率、同比和评估状态；`gap_rate>0.50`自动标记`CRITICAL_SHORTAGE`。
- 论文正式比较使用跨基准城市分数计数；人才按城市/机构、年度、Subfield和人才重新去重；引用使用
  `dwd_work_count_by_year`年度新增引用，不把发表年度累计被引冒充年度引用流。
- 真实资金覆盖率不足50%时标记`NOT_ASSESSABLE`，模拟金额不进入正式短板判定。金额仍为项目关联权重
  分配值，不解释为实际拨款或地方财政投入。

## 6.24.0 — 2026-10-31

- 将`ads_talent_research_problem_discipline_match`严格规范为人才—问题匹配事实表，删除冗余的
  `research_perseverance_score`、`innovation_capability_score`、`political_orientation_score`和
  `overall_score`；前三项及人才级四维综合分只保存在`ads_talent_capability_assessment`。
- 问题级`match_rank`改为按`is_eligible_match DESC, discipline_match_score DESC, talent_id ASC`
  稳定排序，不再混入人才级能力或综合分。
- 删除的三个分项在人才级表完整保留，学科匹配度仍保留人才总分和每个问题独立分，不造成事实损失。
- 新增6.24.0迁移、发布SQL和Schema测试；前端同时展示人才能力与问题匹配时必须按
  `talent_id + model_version`显式连接人才级主表。

## 6.23.0 — 2026-10-31

- 修正人员能力层级：科研毅力、创新能力和政治倾向均只在
  `ads_talent_capability_assessment`保存一名人才一个权威值；问题匹配表中的同名列只是便捷查询快照，
  不按问题重新计算。
- `ads_talent_capability_assessment`新增全部问题总学科匹配度、163个问题总数、候选/合格问题数、覆盖率、
  最佳问题及其分数、人才级四维综合分和稳定排名。
- 人才总学科匹配度固定为163个深圳相关基础研究问题的独立学科匹配度等权平均；未形成候选的问题按0，
  同时保留最佳问题分，避免把整体覆盖和单项专长混为一谈。
- 当前99,996名人才总学科匹配度范围0—55.213683，中位数0.281778；人才级综合分范围
  5.131120—73.887002，稳定排名1—99,996。聚合结果与问题级明细逐人才对账差异为0。
- 新增可重跑6.23.0迁移和发布阶段人才总分回填；前端人员卡片应读取人才级主表，只有选择具体问题后
  才读取问题级学科匹配度。

## 6.22.0 — 2026-10-31

- 新增`ads_talent_capability_model`、`ads_talent_capability_assessment`和
  `ads_talent_capability_dimension_metric`，按2000—2025完整论文窗发布99,996名人才的科研毅力、
  创新能力和政治倾向及599,976条可点击解释指标。
- 政治倾向当前没有来源数据，按业务规则所有人才统一50分并参与综合评分；同时固定保存
  `NO_DATA_DEFAULT_AVERAGE`、原始值NULL和证据数0，禁止冒充事实型个人属性测量。
- 新增`ads_talent_research_problem_discipline_match_topic`和
  `ads_talent_research_problem_discipline_match`，只针对与确认深圳机构有关的163个基础研究问题计算。
  当前范围含642条问题—机构关系、1,695条问题—Topic关系和865个完整映射Topic。
- 人才至少在问题Topic发表3篇论文才进入候选；专业水平按论文量45%、篇均引用30%、第一/通讯作者
  领导力15%、2021—2025近期活跃10%计算。合格Topic还要求论文量百分位不低于50且专业分不低于60；
  强Topic要求至少5篇且专业分不低于75。
- 学科匹配度按问题Topic重要性权重乘合格Topic专业水平分求和；只有强Leading Topic或至少两个合格
  Topic、合格权重覆盖不低于30%、学科匹配度不低于60时才进入正式匹配。
- 实际发布2,059,636条人才—问题—Topic证据和1,142,501条人才—问题候选；7,949条通过全部门槛，
  覆盖148个问题和5,351名人才。15个问题当前无合格人才，保留空结果，不自动降低阈值。
- 新增固定配置、可重跑流式发布入口、Schema/公式/数据质量测试及
  `docs/talent_problem_match_shenzhen_v1.md`完整开发查询与导出说明。

## 6.21.0 — 2026-10-30

- `ads_institution_technology_power`新增可空`institution_name_zh`，按`institution_id`冗余
  `ads_institution_profile.name_zh`，前端无需回连机构画像即可显示中文机构名。
- 当前64,698条技术力记录全部能关联机构画像，其中5,114条具有非空中文名并完成回填；其余59,584条
  因画像本身没有中文名而保持NULL，不使用默认名或机器翻译伪造中文名称。
- 回填采用Doris Unique Key部分列更新，不重算或改变技术力原始指标、四项分数、综合分和排名；原始
  全量技术力发布SQL也已加入中文名，保证后续重发字段不丢失。
- 新增迁移、独立幂等发布脚本、来源一致性门禁和文档说明。

## 6.20.0 — 2026-10-30

- `ads_institution_profile`新增关联项目经费总额、真实/模拟金额、真实/模拟项目数、真实覆盖率、金额构成、
  范围状态和口径版本9个字段；当前仅发布129家有效深圳机构。
- 经费总额按`institution_id, project_id`去重后对关联项目`amount_cny`全额求和，同一项目在一家机构只
  计一次；项目关联多家机构时在每家各计全额，因此机构字段禁止跨机构求和解释为深圳经费总量。
- 114家有项目证据机构按`SOURCE_CONVERTED`与`SIMULATED_SHENZHEN_MEDIAN_V1`拆分金额和项目数；15家
  无项目证据机构写0并标记`NO_PROJECT_EVIDENCE`，非深圳机构保持NULL。
- 范围状态固定为`ASSOCIATED_PROJECT_FULL_AMOUNT_NOT_DISBURSEMENT`，明确金额不是机构实际拨款、到账、
  承担额或深圳财政投入。新增可重跑发布脚本、测试及完整方法文档。
- 当前发布129家机构，其中114家有项目、15家无项目；148,340条机构—项目成员中真实3,061条、模拟
  145,279条。机构行核验合计951.938亿元，仅用于完整性对账且含跨机构重复，不是深圳经费总量。

## 6.19.0 — 2026-10-30

- 新增`ads_shenzhen_institution_field_funding`，按深圳机构×Field物化项目数、Primary Topic数、
  真实/模拟/合计人民币金额、真实覆盖率和模拟金额占比。
- 新增`ads_shenzhen_institution_direction_funding`，按深圳机构×唯一Primary Topic物化研究方向资金，
  同行携带Subfield和Field中英文层级，供前端直接筛选和下钻。
- 对至少关联一家深圳机构的项目先读取全部机构关系，再按`evidence_paper_count`分配机构权重；无证据
  时等分。权重在过滤深圳机构前计算，避免把跨城项目全额归给深圳。
- Field表严格从方向表聚合；当前发布Field表1,645行、方向表22,857行，覆盖114家深圳机构、26个
  Field、226个Subfield和2,507个Primary Topic，两表项目成员计数148,340及三类金额完全一致。
- 分配金额合计11,518,629,513.7712元，其中来源换算629,729,812.2442元、模拟金额
  10,888,899,701.5270元；金额只表示项目关联分配值，不表示机构实际拨款或到账。
- 新增迁移、发布SQL、幂等脚本、测试及
  `docs/shenzhen_institution_funding_ads_v1.md`完整方法说明。

## 6.18.0 — 2026-10-30

- 新增`ads_technology_hotspot_yearly`，按19,430个技术点×2015—2026完整年度网格发布论文数、年度新增
  引用数、热度指数、同比变化和三年移动平均，不修改关键词粒度的`ads_technology_hotspot_signal`。
- `paper_count`固定使用ETO Cluster的top/seed论文并按发表年统计；`new_citation_count`连接固定
  `dwd_work_count_by_year` Snapshot，按论文实际收到引用的年份统计，不再用当年发表论文的当前累计
  被引冒充年度新增引用。
- 论文活跃度和引用关注度在同年同主Subfield内对`ln(1+count)`计算百分位，热度指数固定为前者60%加
  后者40%；主Topic不能连接DWD Topic的技术进入`UNCLASSIFIED`组，不静默丢弃。
- 按操作方明确要求，2026不执行部分年度折算，2015—2026全部标记`coverage_status=COMPLETE`；零命中
  年度保留0，首年同比和上年热度为0时的同比率保留NULL。
- 新增独立固定输入配置`config/technology_hotspot_yearly_v1.json`、发布入口
  `./scripts/publish_technology_hotspot_yearly_v1.sh`和Doris迁移
  `sql/doris/ads_schema_6_18_0_technology_hotspot_yearly.sql`。
- 2026-10-30完成正式发布：Iceberg Snapshot为`3887317550858712591`，Iceberg与Doris均为233,160行、
  19,430个技术点和12个年度；论文总数90,911、年度新增引用总数87,235,893，逐年行数及汇总完全一致，
  重复Key、负计数、越界分数、非法状态和非`COMPLETE`行均为0。
- 增加`ads_technology_hotspot_signal.signal_text_zh`的DeepSeek去重翻译脚本和操作手册；当前97,119行
  信号仅有65,960个唯一原文，脚本以原文哈希缓存，同一原文只提交一次模型，再展开回全部信号Key。
  脚本从项目`.env`读取`DEEPSEEK_API_KEY`和`DEEPSEEK_MODEL`，不要求命令行导出密钥。本项不改变表
  结构。2026-10-31已完成DeepSeek生成和Doris加载：97,119行中文全部非空，全部使用
  `DRAFT_COMPLETE / technology_hotspot_signal_zh_v1 / data_version=202610301951`；重复Key、空Key及同一
  原文多译均为0。译文仍是待审核草稿，来源原文中的页面元数据式噪声不会因翻译而成为真实技术热点。
- 为热点信号增加待执行的DeepSeek技术性筛选脚本：按技术点整体比较2—6个候选，只允许`SELECT_ONE`
  或`REJECT_ALL`，从而保证每个技术点最多保留一个明确技术热点。v2要求技术相似度和与所属技术点的
  主题相关度同时不低于70分，并将每批降为10项；`--max-calls`严格覆盖HTTP重试、并发和拆批请求。
  2026-10-31真实试跑20个技术点，2次请求生成8项保留和12项全拒绝，结构校验及语义抽查通过。
  生成阶段不修改Doris；发布动作要求
  显式确认，并在替换Serving表前保留97,119行完整备份和已校验阶段表。执行手册见
  `docs/technology/TECHNOLOGY_HOTSPOT_SIGNAL_FILTER.md`。2026-10-31已完成全量生成和Doris发布：19,430个
  技术点全部完成决策，9,018个技术点各保留一个热点，10,412个技术点不保留热点；目标表9,018行，
  重复Key、单技术点多热点、非v2版本行均为0。原始97,119行完整保存在
  `ads_technology_hotspot_signal_unfiltered_20261031`，阶段表保留9,018行用于对账和恢复。

## 6.17.0 — 2026-10-30

- 为`ads_project_profile`新增非空`amount_cny_value_type`，使用`SOURCE_CONVERTED`、
  `SIMULATED_SHENZHEN_MEDIAN_V1`和`UNAVAILABLE`明确区分来源换算、深圳项目模拟及不可用金额。
- 从当前深圳机构关联项目中2,063个真实换算金额冻结人民币中位数`581,984.8125`元；对缺失金额项目
  使用`project_id + 固定seed`的CRC32确定性生成±20%浮动，同一项目幂等重跑保持相同金额。
- 模拟只写人民币`amount_cny`和独立策略标识，不修改来源`amount/currency`、汇率字段或归一状态；
  模拟金额不得解释为实际拨款、承担经费或深圳财政投入。
- 新增迁移`sql/doris/ads_schema_6_17_0_project_shenzhen_simulated_amount.sql`，并要求深圳项目金额、
  类型标识、范围、幂等性及非深圳未命中约束全部通过后发布。

## 6.16.0 — 2026-10-29

- 为`ads_technology_disruption_assessment`新增`leading_topic_id`、`leading_topic_name_zh`和
  `leading_topic_name_en`，使列表和详情查询无需回连`ads_technology_profile`及公共Topic维表。
- `leading_topic_id`严格复制固定Snapshot画像中的OpenAlex来源Topic ID；中文名优先使用最新已批准
  `zh-Hans/title`本地化值并回退DWD中文名，英文名优先使用DWD英文名并回退OpenAlex原始名。
- 新版本固定`dwd_topic`和本地化文本Snapshot，要求19,430条评估的Topic ID及中英文名全部非空；
  评分公式、门槛、状态、`assessment_id`和模型版本均不改变，历史Iceberg Snapshot不改写。
- 新主版本加载后，以更高行级`data_version`重新发布既有92条证据约束详情，避免唯一键版本更新覆盖
  `detail_*`字段；详情内容、Prompt及审核状态不改变。
- 新增Doris迁移`sql/doris/ads_schema_6_16_0_technology_disruption_leading_topic.sql`及独立发布配置
  `config/technology_disruption_ads_v1_7.json`。

## 6.15.0 — 2026-10-29

- 使用智谱API为92条`DISRUPTIVE_CANDIDATE`生成中文`detail_content`和`impact_assessment`，输入固定为当前评估
  分项、最多8篇代表论文（含可用摘要）和最多8件代表专利；禁止模型补充未提供的市场、政策、机构或
  产品落地事实。
- 新增生成方法、模型、Prompt、审核状态、生成时间及论文/专利证据计数字段；模型结果首版统一标记
  `PENDING_REVIEW`，不能展示成专家确认结论。
- 原始输入、输入哈希、模型响应和token用量保存在断点续跑缓存；正式结果先写不可变Iceberg
  `technology_disruption_detail_seed`，再以更高`data_version`部分更新Doris评估表。
- 详情生成固定使用`glm-5.3-flash`、`reasoning_effort=low`和单并发；增加单条pilot、180秒整次请求
  硬截止、请求级进度日志、空响应/截断校验、携带校验错误的结构化修复重试及失败后停止继续排队，
  避免思考模型长期占用首条任务或重复返回相同的无效JSON。
- 正式发布以DWD 1.16.0的
  `technology_disruption_dwd_v1_20261030.dwd_technology_disruption_detail`为不可变上游，Doris ADS
  只做92条候选详情冗余；原文长度偏离Prompt目标但按操作方明确指示保留，不执行静默截断。
- 2026-10-30完成正式发布：DWD写入92行、Iceberg Snapshot为`3485583994851802092`，论文与专利
  证据计数分别对账为726；Doris以`data_version=202610290801`部分更新92条候选，正文和影响评估
  均无空值，非候选行未写入详情字段。

## 6.14.0 — 2026-10-29

- 为`ads_technology_disruption_assessment`新增`technology_name_zh`，从已批准、内容哈希固定的翻译
  交付文件发布不可变Iceberg seed后冗余中文技术名称，列表查询不再需要为中文名额外连接画像表。
- Seed由19,420条翻译交付记录和画像中10条此前已有中文名组成；两部分均处于同一操作方批准范围，
  发布前校验合计19,430个唯一技术ID且中文名全部非空。
- 评分公式、门槛、状态、`assessment_id`和模型版本均不改变；新发布只提升数据版本并写入独立
  `technology_disruption_ads_v1_6_20261029` namespace，历史Iceberg Snapshot不改写。
- 新增Doris迁移`sql/doris/ads_schema_6_14_0_technology_disruption_name_zh.sql`，生成和发布校验要求
  19,430条评估的中文名称全部非空。

## 6.13.0 — 2026-10-29

- 为`ads_technology_community`新增`primary_field_*`、`primary_subfield_*`平台ID及中英文发布快照，
  支持技术簇列表按主Field/Subfield直接展示和筛选；字段采用`primary_*`命名，不声称唯一学科归属。
- 主Subfield由簇内成员`leading_topic_id`映射公共学科路径后，依次按`membership_score`之和、成员数和
  `subfield_id`确定性排序；主Field严格继承所选Subfield父级，不使用来源`fields_raw`自由文本。
- 校正`ads_technology_profile.leading_topic_id`的既有说明：物理值为OpenAlex来源Topic ID（`T…`），
  本次通过identity bridge映射成`primary_subfield_id`和`primary_field_id`平台ID；不改写既有画像字段。
- 新增主分类成员数、加权分、成员占比、分类覆盖率、次级Subfield数、跨学科标记和方法版本。
  缺少Topic映射的成员保留在覆盖分母中；主Subfield成员占已分类成员比例低于0.70时标记跨学科。
- 所有identity、OpenAlex分类和中文本地化输入均固定Iceberg Snapshot；新结果写入独立
  `technology_graph_ads_v2_20261029`命名空间，历史v1不改写。Doris迁移为
  `sql/doris/ads_schema_6_13_0_technology_community_discipline.sql`。
- 已发布并完成Iceberg—Doris对账：社区1,731行全部具有主Subfield，跨学科16行，最低覆盖率
  0.999759；中英文名称空值、比例异常、Subfield—Field父级不一致和重复Key均为0。其他五张技术图
  服务表按新数据版本同步发布，六表行数分别为19,430、1,731、19,430、164,354、587,252和47,909。

## 6.12.1 — 2026-10-29

- 修复`ads_technology_stage_assessment.stage_code`与八阶段维表使用两套互不相交枚举的问题；该字段
  现在严格引用`ads_technology_transfer_stage.stage_code`，不再产生`UNCERTAIN`或其他平行阶段代码。
- 确定性规则按现有内部证据保守输出`BASIC_RESEARCH`、`PROOF_OF_CONCEPT`、`ENGINEERING`或
  `INDUSTRIALIZATION`；监管、标准和市场来源尚未接入时，不推断监管或市场规模化阶段。
- 新增Iceberg与Doris引用完整性校验及幂等修复命令`technology-ads align-stage-codes`；既有
  `ENGINEERING_VALIDATION`迁移为`ENGINEERING`，`EARLY_COMMERCIALIZATION`迁移为
  `INDUSTRIALIZATION`。v1、v2每版均发布`ENGINEERING` 9,022条、`INDUSTRIALIZATION`
  10,408条；Iceberg与Doris逐版均为19,430条，空值、维表孤儿代码和重复逻辑Key均为0。
- 本次对齐不调用DeepSeek；阶段只由固定内部证据规则生成，以保证结果可复算。既有Doris物理列受
  Doris 4.1限制仍为nullable，但发布校验将NULL作为关键错误；新建表DDL已声明`NOT NULL`。

## 6.12.0 — 2026-10-29

- 根据操作方明确授权，将`ads_technology_profile`全部19,430条中文技术名称批量标记为人工审核通过；
  `translation_status`与`translation_review_status`统一为`APPROVED`，不再保留`PENDING`。译文内容、
  `DEEPSEEK_LLM`来源和翻译版本均不改变；该批准表示项目工作流审核，不冒充官方术语或逐条领域专家认证。
- 审核使用版本化、可重复执行的
  `sql/doris/ads_technology_profile_translation_approval_20261029.sql`，行级`data_version`提升为
  `202610290430`；执行后总行数仍为19,430，空中文名和非`APPROVED`状态均要求为0。
- 新增`ads_institution_collaboration_subfield_yearly`，按目标机构、合作机构、自然年和平台Subfield发布
  有向合作领域关系，支持合作分析列表按真实合作成果所属Subfield过滤。
- 论文领域只使用双方共同论文的Primary Topic；专利领域只使用双方均为`confirmed` assignee的共同
  Patent publication及其引用科学Primary Topic。禁止使用双方机构学科画像交集冒充合作领域。
- 分别保存Subfield内共同论文/共同专利数、机构对年度总数、已分类数、覆盖率和覆盖状态；无Topic
  映射的成果保持在覆盖分母中，不写入任意领域，也不以0冒充完整覆盖。
- 新增按年度有界物化、断点续跑、Iceberg—Doris逐年对账和重复Key/自环/计数/覆盖率校验；执行入口
  为`./scripts/publish_institution_collaboration_subfield_ads.sh`。
- 已物化并发布2015—2026年23,363,790行，覆盖252个Subfield和14,353,022个有可分类证据的有向
  机构对年度；Iceberg与Doris逐年及总行数一致，重复Key、自环和计数/覆盖率异常均为0。
- 合作论文机构对出现31,151,628次，其中31,065,722次可映射Subfield，覆盖99.7242%；confirmed共同
  受让专利出现1,432次，其中526次具有引用科学Subfield，覆盖36.7318%。专利覆盖必须标记为部分，
  不得解释为IPC/CPC或专利正文领域。

## 6.11.0 — 2026-10-29

- 为`ads_patent_analysis_cross_metric`新增对照期专利数、近期专利数、专利数变化、增长率、趋势方向及
  两个窗口起止年共9个字段；全部3,484个Topic × 4个辖区的13,936个单元格均已回填。
- 固定2020—2022为对照期、2023—2025为近期窗口；趋势结果为UP 2,361、DOWN 5,208、STABLE 551、
  INSUFFICIENT_EVIDENCE 5,816。对照期为0时`growth_rate`为NULL；两期合计少于5件时趋势方向标记为
  `INSUFFICIENT_EVIDENCE`。
- 新增`ads_patent_analysis_cross_year`，发布3,484个Topic × 4个辖区 × 1990—2025共501,696行完整
  年度网格；334,362个零命中年度显式保留，160,715行具有可计算的同比增长率。
- Iceberg与Doris行数一致；组合级和年度表逻辑Key重复、负计数、变化量公式、增长率公式、年份窗口和
  趋势枚举异常均为0，阶段校验`critical_errors=0`。

## 6.10.0 — 2026-10-28

- 新增并发布`ads_patent_analysis_patent_institution`，不再以`confirmed`作为关系入表条件；固定分析
  范围内所有有规范申请人Key的专利—申请人关系均物化为机构节点关系。
- 写入2,767,360条关系，覆盖1,664,521/1,752,444件专利，覆盖率94.9828%；共有548,053个实际
  机构节点。Iceberg与Doris行数一致。
- 34,115条关系标记`is_confirmed=true`并保存平台机构ID；2,733,245条关系标记false，使用
  `assignee:<assignee_key>`稳定节点ID。所有关系保留`resolution_status`、匹配方法和置信度。
- 逻辑Key重复、申请人孤儿关系、确认标识冲突、机构ID状态冲突和非法关系权重均为0。

## 6.9.0 — 2026-10-28

- 新增并发布`ads_patent_analysis_assignee`，以`run_id, assignee_key`为逻辑Key，直接从固定专利范围
  和固定申请人事实聚合全局节点，不再从Topic×申请人结果跨Topic求和，因此不会因一件专利关联多个
  Topic而重复计数。
- 表内写入548,274个申请人节点：546,566个`unmatched`、33个`ambiguous`、1,675个`confirmed`；
  confirmed节点连接1,454个平台机构。申请人名称覆盖1,664,521/1,752,444件专利（94.9828%）。
- 同时保存去重专利数、专利族数、按单件专利申请人数等权分摊的专利数、全局占比、稳定排名，以及
  `platform_institution_id`、ROR、解析状态、匹配方法、置信度和候选数。未确认名称不得冒充平台机构。
- Topic×申请人表同步改用DWD规范`assignee_key`；531,094个Topic申请人Key全部命中全局申请人表，
  解析状态和平台机构ID不一致为0。
- Iceberg与Doris均为548,274行，逻辑Key重复、解析状态与机构ID矛盾、非法指标均为0；通过16个
  稳定哈希桶幂等导入Doris。

## 6.8.0 — 2026-10-28

- 新增并发布10张专利分析ADS表：分类字典快照、Topic×CPC、Topic×来源申请人、Topic×确认机构、
  辖区×确认机构、机构×IPC/CPC、机构年度、机构×来源发明人、IPC×Topic和实体代表专利。
- 正式运行5使用`run_id=e4dcc585-a9e4-458e-a646-0c441c3eda76`、Iceberg namespace
  `patent_analysis_v1_20261028_r7`、`data_version=202610280301`和指标版本
  `patent_analysis_cited_science_classification_v3`；PostgreSQL状态为`SUCCESS/COMPLETE`。
- Topic×CPC写入5,236,443行，覆盖3,480个有CPC证据的Topic；Topic×来源申请人写入2,400,215行，
  覆盖3,473个Topic；IPC×Topic写入2,482,356行。三者均保留完整分布，
  `is_topn_truncated=false`。
- 来源申请人名称覆盖1,664,521/1,752,444件分析专利（94.9828%），解决主要申请人名称排行的数据
  覆盖问题；严格的平台机构解析仍只接受确认映射，覆盖33,807件（1.9291%），二者不得混为一谈。
- IPC 2026.01的79,722条官方中文候选由操作方批量确认为正式名称，采用新增revision、
  `review_status=approved`和`locked=true`保留审计历史；分析所用53,085个IPC代码中51,121个取得正式
  中文名称。423个分类节点没有中文来源记录，1,280个既有提取冲突按本次操作方策略显式接受。
- CPC中文翻译本版本明确排除：未调用DeepSeek，未新增、修改或批准CPC中文名称；分析相关的161,825
  个CPC节点中文名称均为空。
- 10张新增表及既有10张分析表均完成Iceberg—Doris逐表行数对账，阶段校验
  `critical_errors=0`；百万级事实采用确定性哈希分桶幂等导入，避免Doris BE内存峰值。

## 6.7.0 — 2026-10-28

- 为 `ads_paper_profile` 新增 `abstract_original`、`abstract_en` 和 `abstract_zh`，只发布固定
  4,000,000 篇 MVP core 中能够从 OpenAlex 来源倒排索引确定性重建的摘要。
- 摘要先进入 DWD 1.15.0 的稀疏扩展表 `dwd_work_abstract`；选择集合和来源 Snapshot 均固定版本，
  未命中或来源没有摘要的论文保留画像行并将摘要字段置为 `NULL`。
- 不执行摘要生成或自动翻译，ADS 发布任务不直接读取受保护的原始 Snapshot。
- 2026-10-29 已完成 Doris 迁移和正式发布：`ads_paper_profile` 保持 4,000,000 行且主键唯一，
  2,621,227 篇具有来源摘要，其中英文 2,518,259 篇、中文 3,616 篇、其他或未标明为中英文
  99,352 篇；全部行使用 `data_version=202610280670`，语言错位、空主键和新旧版本混合均为 0。

## 6.6.0 — 2026-10-28

- 为`ads_sz_gkx_industry_cluster_topic`新增非空字段`industry_chain_stage`，标记Topic在对应集群中的
  `UPSTREAM/MIDSTREAM/DOWNSTREAM`产业链位置。
- 首版按现有关系类型确定性回填：`SUPPORTING→UPSTREAM`、`CORE→MIDSTREAM`、
  `APPLICATION→DOWNSTREAM`；全部3,098条关系均可赋值，不引入人工审核或模型调用。
- 标签是`cluster_code + topic_id`关系属性，不是Topic全局属性；其他既有表结构和数据不修改。

## 6.5.0 — 2026-10-27

- 新增`ads_sz_gkx_industry_cluster`、`ads_sz_gkx_industry_cluster_subfield`和
  `ads_sz_gkx_industry_cluster_topic`，全部使用独立前缀，不修改任何既有表结构或数据。
- Cluster—Subfield固定规则与Subfield—Topic继承关系按操作方授权自动批准；完整成果关系保留在
  Iceberg DWS，Doris集群画像发布去重数与分数计数。
- 专利指标只使用`CITED_SCIENCE_TOPIC`科学引用语义，不冒充专利正文、IPC或主营产业分类。

## 6.4.0 — 2026-10-27

- 为`ads_project_profile`新增人民币名义金额`amount_cny`及汇率、汇率日期、来源、归一状态和策略字段，
  保留原始`amount/currency`不变。
- USD、EUR、JPY、CHF、CAD、AUD沿用2026-10-23固定汇率；GBP、DKK、SEK、CZK、CLP使用操作方提供的
  2026-10-27固定汇率。金额小于等于0时`amount_cny`保持NULL并标记`INVALID_AMOUNT`。
- 为`amount_cny`新增数值倒排索引`idx_project_amount_cny`，用于等值和范围过滤；`ORDER BY`仍由Doris
  执行TopN/排序，不宣称倒排索引可以替代物理排序。
- 已回填63,061条正金额项目，61条非正金额项目保持`amount_cny=NULL`；正金额缺失换算、非正金额误写、
  换算公式不一致均为0。索引构建状态为`FINISHED`，核验见
  [`reports/project_amount_cny_v1/post_run_verification.md`](reports/project_amount_cny_v1/post_run_verification.md)。

## 6.3.3 — 2026-10-27

- 将`ads_project_profile.name`既有倒排索引从`unicode`分词重建为ICU多语言分词，并为
  `ads_project_profile.description`新增ICU多语言全文索引`idx_project_description_multilingual`。
- `name_zh`继续使用6.3.2建立的中文细粒度索引；三项索引均支持`MATCH_ANY`、`MATCH_ALL`和
  `MATCH_PHRASE`，不修改项目字段值、项目身份、逻辑Key或`data_version`。

## 6.3.2 — 2026-10-27

- 为`ads_project_profile.name_zh`新增中文细粒度分词倒排全文索引`idx_project_name_zh`，供后续中文
  项目名称回填后使用。
- 迁移显式构建既有行索引，支持Doris `MATCH_ANY`、`MATCH_ALL`和`MATCH_PHRASE`；不修改项目名称、
  项目身份、逻辑Key或`data_version`。

## 6.3.1 — 2026-10-27

- 将`ads_patent_analysis_cross_metric`从Top 100 Topic扩展为正式Topic全集。当前可审计Topic总数为
  3,484，而不是3,483；全部纳入发布，不人为丢弃一个有效Topic。
- 正式运行4使用`run_id=bdaf2431-7300-43ae-a055-d8985b84baaa`、Iceberg namespace
  `patent_analysis_v1_20261027_r6`、`data_version=202610270301`和指标版本
  `patent_analysis_cited_science_topic_full_matrix_v2`。
- 交叉矩阵发布3,484 Topic × 4公开辖区，共13,936行；其中2,131个零命中组合显式保留为0，避免矩阵
  缺格。覆盖3,484个Topic和4个辖区，`is_topn_truncated=false`，名称缺失、重复Key和非法指标均为0。
- Iceberg与Doris交叉表均为13,936行；任务`current_run_id`已切换到运行4，旧运行继续保留用于审计。

## 6.3.0 — 2026-10-27

- 新增并发布`ads_patent_analysis_topic_patent`，把Iceberg专利—Topic关系完整物化到Doris；逻辑Key为
  `run_id, topic_id, patent_id`，Topic点击后的专利列表不再需要在线连接Iceberg DWS。
- 正式运行3使用`run_id=c2307342-4ca0-496f-b31e-c6a1058f0f4e`、Iceberg namespace
  `patent_analysis_v1_20261027_r5`和`data_version=202610270201`。写入4,135,575条关系，覆盖3,484个
  Topic和1,707,255件专利；与`ads_patent_profile`连接的孤儿专利ID为0。
- 为每个Topic按被引论文证据数、Primary证据数、Topic最高分、关系权重、公开年和稳定专利ID生成
  `core_patent_rank`，前100标记`is_core_patent=true`；共239,178条核心专利关系。该排名是被引科学
  证据强度代理，不代表专利法律、商业或技术价值。
- Iceberg与Doris明细行数一致，逻辑Key重复、中文名缺失、无效排名和核心标记不一致均为0；任务
  `current_run_id`已切换到运行3，旧运行继续保留用于审计。

## 6.2.1 — 2026-10-27

- 将治理视图`iceberg.technology_v2.v_openalex_topic_bilingual`中的已批准Topic中文名称物化到
  `ads_patent_analysis_topic.topic_name_zh`，不使用英文名机器翻译或猜测值。
- 发布运行2：`run_id=a4bf7fc3-a4e7-4ff3-8206-52ec739e4f25`、Iceberg namespace
  `patent_analysis_v1_20261027_r4`、`data_version=202610270101`；运行1及其案例继续保留用于审计。
- 3,484个分析Topic全部取得中文名；Doris Topic表本版本73,122行、中文名空值0，Iceberg
  `dws_patent_topic`的4,135,575条关系中文名空值同样为0。Iceberg—Doris行数一致，逻辑Key重复为0。
- 任务控制面新增独立运行2和案例，任务`current_run_id`已切换到运行2；Schema字段和Topic指标口径不变。

## 6.2.0 — 2026-10-26

- 新增并发布9张专利分析ADS表，覆盖总览、Topic、公开辖区、机构、机构共同受让边、IPC、发明人、
  Topic×辖区交叉指标和数据覆盖率；逻辑Key均包含`run_id`，公共版本为`data_version=202610260403`。
- 建立PostgreSQL控制表`patent_analysis_task`、`patent_analysis_run`、`patent_analysis_task_relation`、
  `patent_analysis_case`和`patent_analysis_artifact`，支持任务状态、重跑/合并关系、案例发布和下载物登记。
- Topic固定为`CITED_SCIENCE_TOPIC`：专利引用的MVP论文所关联的OpenAlex Primary Topic，不是专利
  摘要、权利要求或全文的内容分类。新增Iceberg DWS关系表`dws_patent_topic`，实际写入4,135,575条
  专利—Topic关系，覆盖1,707,255/1,752,444件分析专利（97.4214%）。
- 分析窗口固定为1990—2025公开年，计数单位为publication；2020—2022为对照期、2023—2025为
  近期窗口。CN/US是国家，EP是区域局，WO是国际申请体系，不将后二者伪装成国家。
- 正式Doris结果共138,395行：总览1、Topic 73,122、辖区135、机构1,454、机构边183、IPC
  53,093、发明人10,000、交叉指标400、覆盖率7。Iceberg与Doris逐表行数一致，逻辑Key重复为0。
- 机构仅统计已确认的平台机构解析，覆盖33,807件专利（1.9291%）；IPC覆盖99.8141%；发明人来源
  姓名覆盖95.0851%，但尚未完成人才身份解析。当前法律状态不可用，明确发布为`NOT_AVAILABLE`。
- 新增Doris迁移、Alembic 0038、固定配置、可恢复发布程序、测试、操作说明和运行后验证报告；不修改
  任何来源DWD数据或既有Iceberg对象。

## 6.1.0 — 2026-10-26

- 新增并发布`ads_topic_country_snapshot`，一行表示一个Primary Topic在一个国家或地区的当前完整年度论文
  全球分布快照，逻辑Key为`topic_id, country_location_id`。
- 固定使用2015—2025完整年度；2020—2022为对照期，2023—2025为近期窗口，不把2026部分年度
  混入总量、排名或趋势。
- 同时发布国家参与论文数和按一篇论文命中国家数等权分摊的`paper_fractional_count`；地图正式占比
  使用`paper_fractional_share`，同一Topic合计为1。`paper_coverage_ratio`只表示国家参与覆盖率，
  跨国家之和允许大于1。
- 发布研究产出稳定排名、增长率、趋势方向、国家解析覆盖率、固定窗口和口径版本；证据不足不伪造
  增长率，使用`INSUFFICIENT_EVIDENCE`。
- 新增Doris迁移`sql/doris/ads_schema_6_1_0_topic_country_snapshot.sql`、固定配置
  `config/topic_country_snapshot_v1.json`、发布入口`./scripts/publish_topic_country_snapshot_v1.sh`及
  使用说明`docs/topic_country_snapshot_v1.md`。实际发布209,517行，覆盖4,467个Topic和224个国家/
  地区，结果见`reports/topic_country_snapshot_v1/post_run_verification.md`。

## 6.0.2 — 2026-10-26

- 为`ads_talent_profile.name_zh_candidate`新增中文细粒度分词倒排全文索引
  `idx_talent_profile_name_zh_candidate`，索引参数与既有`name_zh`中文索引一致。
- 显式构建已有100,000行候选姓名数据，支持Doris `MATCH_ANY`、`MATCH_ALL`和`MATCH_PHRASE`；不修改
  候选姓名、来源标识、逻辑Key或`data_version`。

## 6.0.1 — 2026-10-26

- 为`ads_technology_profile.technology_name_en`新增英文分词倒排全文索引
  `idx_technology_profile_name_en`。
- 为`ads_technology_profile.technology_name_zh`新增中文细粒度分词倒排全文索引
  `idx_technology_profile_name_zh`。
- 两个索引均显式构建历史数据，支持Doris `MATCH_ANY`、`MATCH_ALL`和`MATCH_PHRASE`；不修改行数据、
  技术点身份、逻辑Key或`data_version`。

## 6.0.0 — 2026-10-26

- 根据产品方确认，将入选的19,430个ETO Research Cluster直接认定为当前技术分析模块的技术点；
  `technology_node_id`成为唯一技术点主键，`research_cluster_id`仅保留来源血缘。
- `ads_technology_profile.node_identity_type`固定为`ETO_RESEARCH_CLUSTER_TECHNOLOGY`。
- 删除上一版本正式Technology目录遗留的`tech_id`和`mapping_status`字段；本模块不再等待Cluster到
  `dwd_technology`映射。该字段删除属于不兼容变更，因此提升主版本号。
- 新增独立Iceberg发布配置`config/technology_ads_v2.json`；固定输入Snapshot与原19,430技术点范围
  不变，只修订身份口径和输出契约，不修改ETO或DWS来源数据。
- 技术ADS中的论文、专利、机构、年度和证据年份字段由Doris `SMALLINT`扩为`INT`，与Iceberg
  `INTEGER`一致，规避Doris 4.1在nullable Iceberg整数写入SMALLINT时的错误转换；业务值不变。
- 既有颠覆性结果继续以`technology_node_id`关联技术点；92条
  `DISRUPTIVE_CANDIDATE`是论文证据代理候选，不因此升级为市场颠覆或专家确认结论。
- 颠覆性模型发布`paper_disruption_proxy_v1_5_eto_technology_identity`固定读取6.0.0 Technology ADS
  Snapshot；公式和70分业务门槛不变，只将来源身份口径切换为当前技术点清单。

## 5.18.1 — 2026-10-26

- 根据操作方明确要求，新发布`paper_disruption_proxy_v1_4_operator_promoted`将v1.3中的2条
  `DISRUPTIVE_CANDIDATE`和90条`HIGH_IMPACT_WATCH`统一标记为`DISRUPTIVE_CANDIDATE`。
- 最低证据门槛、五维公式、NULL最低排序和固定输入Snapshot均不改变；业务候选综合门槛统一为70，
  不再在当前发布中保留独立`HIGH_IMPACT_WATCH`层级。
- 本次是经操作方批准的业务标签提升，不代表取得新论文、市场、产业替代、技术新颖性或专家审核
  证据。`assessment_method`和`interpretation_note`继续明确这是论文证据代理判断。
- 新结果写入独立Iceberg `technology_disruption_ads_v1_4_20261026`，Doris使用
  `model_version='paper_disruption_proxy_v1_4_operator_promoted'`区分历史模型；旧版本不覆盖、不删除。

## 5.18.0 — 2026-10-26

- 新增`ads_technology_disruption_assessment`，对19,430个候选技术节点建立可复算的论文证据颠覆性
  代理基线；正式发布模型为`paper_disruption_proxy_v1_3`，不得解释为颠覆概率、市场替代或专家结论。
- 综合分使用代表论文对数引用影响25%、平均FWCI 25%、高FWCI论文占比20%、论文—专利连接15%和
  2020—2022对照期至2023—2025近期论文份额增长15%。所有分项先在固定候选总体中转换为百分位。
- 最低证据门槛为至少5篇代表论文、近期至少3篇论文，并至少具有一篇引用计数和一篇FWCI记录；不满足
  时固定标记`INSUFFICIENT_EVIDENCE`，不得因缺失值被识别为颠覆性候选。
- 首轮预检模型以85为综合门槛且未产生候选；v1.2修正百分位NULL排序后真实总体最高分81.100160，仍
  未产生候选。两版均保留独立Iceberg发布用于审计。正式v1.3将综合门槛校准为80，同时把专利连接或
  科研增长辅助门槛提高到80；两个论文影响分项仍须不低于70。满足全部门槛时标记
  `DISRUPTIVE_CANDIDATE`；综合分不低于70的其余合格节点标记`HIGH_IMPACT_WATCH`。
- 新增`ads_technology_disruption_paper_evidence`，只为颠覆性候选和高影响观察节点保存逐篇代表论文、
  被引、FWCI、论文—专利连接、节点内排名与证据角色，支持详情页解释和复核。
- 固定输入为Iceberg `technology_ads_v1_20261016`的Profile、Paper和Hotspot Snapshot；正式结果写入
  独立`technology_disruption_ads_v1_3_20261026`，不修改预检发布、既有Technology ADS或来源数据。
- v1.3实际发布19,430条评估和1,026条逐篇论文证据：颠覆性候选2条、高影响观察90条、未标记3,179条、
  证据不足16,159条；Iceberg与Doris逐表行数一致，重复Key和语义异常均为0。两个候选的对照期论文数
  均为0，必须披露低基期限制并进入人工复核，不得直接作为确定性产业结论。

## 5.17.0 — 2026-10-24

- `ads_talent_profile`新增可空`name_zh_candidate`，专门保存英文名或拼音逆推的当前中文候选名；
  `name_zh`继续只表示有确切来源的标准中文姓名。
- 复用既有`name_zh_source`记录来源：拼音逆推固定使用`PINYIN_INFERENCE`，未来确切来源填写具体来源
  类型。候选名不自动进入默认`name`，也不得用于身份合并或事实关系确认。
- 新增可恢复的DeepSeek批量逆推链路：相同规范化姓名只调用一次，默认每请求25个唯一姓名、16线程，
  逐姓名原子缓存并校验输入hash、返回Key及汉字格式；模型分数强制封顶0.65。
- 候选发布采用Doris partial-column UPSERT，只更新候选名、来源、候选排序分和版本字段，不修改
  `name_zh`、来源数据或既有Iceberg Snapshot。
- 2026-10-25完成100,000名人才、73,804个唯一规范化姓名的推断和发布；DeepSeek截断或漏回Key的
  批次自动递归二分至单姓名重试。最终候选、`PINYIN_INFERENCE`来源和唯一人才均为100,000行，
  `name_zh`仍为0行，候选排序分范围0.0300—0.6500，`data_version=202610240201`。

## 5.16.0 — 2026-10-24

- `ads_research_problem_monthly_metrics`由空契约表升级为真实直接证据月度事实表，从每个问题的首个直接
  事件月生成到统计截止日前最后一个完整月的连续月份网格。
- 月度事实按直接论文发布日期、直接专利公开日期和有日期的直接项目启动日期聚合；人才和机构按其在
  问题直接论文中的首次观察月份计数。LLM月度分布继续仅保存在`monthly_estimate`，不进入真实字段。
- 月度活动分对论文、专利、项目、新增人才和新增机构进行同月截面`log1p`最大值归一，基础权重分别为
  30%、25%、10%、20%、15%；项目维度按真实开始日期覆盖率降低贡献与有效权重。
- 月度热度使用当前月、前1月、前2月活动分的50%/30%/20%平滑；缺少历史月份时仅对已有权重归一。
  环比和三个月增长仅在基期活动分不低于1时计算，避免接近零基数产生极端增长率。
- 已发布Iceberg `research_problem_ads_v14_20261024`和Doris `data_version=202610240101`：月度事实
  91,520行，覆盖406个问题、1929-03至2026-09；论文1,294、专利10,135、项目228条事件对账一致。
  Iceberg与Doris逐表行数一致，月度逻辑Key重复和字段边界异常均为0。

## 5.15.0 — 2026-10-23

- 新增`ads_research_problem_scope_potential_dimension`，把406个问题的五维潜力按问题等权、可用值参与的
  口径聚合到Topic、Field和Domain，并显式记录问题数、有效问题数、覆盖率、中位数及来源问题ID。
- 新增`ads_research_problem_scope_strategy`，物化学科层级的潜力、热点、政策契合、布局缺口、综合战略
  优先级、同层排名、Top问题和推荐机构。综合分按35%潜力、30%热点、20%政策、15%布局缺口计算；
  缺失分项剔除后对可用权重归一，未知政策不按0处理。
- 实际发布1,523个学科范围：1,493个Topic、26个Field、4个Domain；五维明细7,615行。除政策维度外
  四维覆盖100%；政策有值范围为254个Topic、21个Field和4个Domain。
- `ads_research_problem_strategic_advice`新增480条正式范围建议（Topic 450、Field 26、Domain 4），
  使用确定性规则模板并标记`APPROVED_RULE_BASED`；原406条问题级模型建议保持不变，总计886条。
- 仅含1至2个问题的1,043个Topic保留指标但标记`INSUFFICIENT_SCOPE_SUPPORT`，不生成正式建议。
- 新发布使用Iceberg `research_problem_ads_v13_20261023`和Doris
  `data_version=202610231201`，由48张扩展为50张基础问题ADS表；逐表行数一致，重复Key和语义非法项均为0。

## 5.14.0 — 2026-10-23

- 为`ads_research_problem_institution_match`补充事实型`talent_count`，只统计问题证据论文中作者与目标
  机构在同一论文上的署名关系，并按问题、机构、人才去重。
- 新增`direct_talent_count`、`proxy_talent_count`和`talent_evidence_type`；未命中明确写0，四个字段均
  无NULL。
- 417个原全局回退机构—问题对取得同论文人才署名证据，改标
  `candidate_source='EXISTING_SHENZHEN_TALENT_EVIDENCE'`；原全局成果计数仍保留在`global_candidate_*`，
  不冒充问题级成果计数。
- 人才数不进入主导单位贡献排名；主导单位规则继续只使用论文、专利、项目贡献，避免人才与论文重复计权。
- 实际2,586个机构—问题对中725个人才数大于0，机构—问题人才计数合计2,673、单对最大52；覆盖406个
  问题和65家机构，348个问题有多家机构可比较。
- Doris旧版本`data_version=202610200201`的642条记录已精确删除并核验剩余0条。
- 新发布使用Iceberg `research_problem_ads_v12_20261023`和Doris
  `data_version=202610231101`，仍为48张基础问题ADS表。

## 5.13.0 — 2026-10-23

- 新增`ads_research_problem_institution_achievement`，通过论文署名机构、confirmed专利受让机构和
  项目机构关系，物化问题—机构—具体成果证据，禁止仅按问题ID把成果批量归属给所有相关机构。
- 新增`ads_research_problem_institution_discipline_metrics`，按机构和Topic聚合去重问题、论文、专利、
  项目数量、成果年份、明细ID与机构内部重点学科排名。
- 只将`candidate_source='EXISTING_SHENZHEN_EVIDENCE'`计作机构实际参与；全局深圳回退候选继续只用于
  推荐，不进入参与问题数、重点学科或代表成果。
- 专利只使用固定Snapshot中`resolution_status='confirmed'`的关系，并明确不解释为当前专利所有权；
  项目关系区分直接机构关系与受资助论文作者机构兜底。
- 实际发布成果关系4,586条，覆盖65家机构、163个问题和642个已有深圳证据的机构—问题对：论文2,877条、
  项目1,709条；当前固定confirmed专利机构Snapshot与这些机构—问题对无交集，因此专利成果为0条，
  不使用问题级专利计数伪造机构专利归属。机构—Topic聚合5,492条，覆盖865个Topic。
- 新发布使用Iceberg `research_problem_ads_v11_20261023`和Doris
  `data_version=202610231001`，由46张扩展为48张基础问题ADS表。

## 5.12.4 — 2026-10-23

- 使用操作方提供的USD、EUR、JPY、CHF、CAD、AUD固定最新中间价，将252条有效项目金额换算为人民币；
  JPY按`100 JPY = 4.2793 CNY`规范化为`1 JPY = 0.042793 CNY`。
- 回填`ads_research_problem_funding_evidence.funding_amount_cny`、
  `ads_research_problem_yearly_metrics.funding_amount_cny`和
  `ads_research_problem_profile.funding_amount_cny`，并记录汇率、基准日期与归一化状态。
- 汇率日期暂按操作日`2026-10-23`记录，来源标识为`OPERATOR_PROVIDED_LATEST_MID_RATE`；这是固定快照
  名义金额换算，不是逐项目年份历史汇率或购买力折算。
- 区域年度资金仍不回填，避免在没有项目—机构金额分摊证据时把项目总额重复归属多个地区。
- 新发布使用Iceberg `research_problem_ads_v10_20261023`和Doris
  `data_version=202610230401`，旧发布保持不变。

## 5.12.3 — 2026-10-23

- 为`ads_research_problem_profile`的中文标题、问题陈述、知识缺口、研究背景和研究摘要建立中文细粒度
  分词倒排索引，启用短语查询支持。
- 为`ads_research_problem_keyword.keyword_zh`建立中文分词倒排索引，并为`keyword_key`、
  `keyword_type`建立不分词倒排索引，支持规范关键词和类型过滤。
- 对已有历史数据显式执行`BUILD INDEX`；本次只改变Doris物理索引，不改变Iceberg数据、表字段、逻辑Key
  或`data_version=202610230301`。
- 全文查询使用`MATCH_ANY/MATCH_ALL/MATCH_PHRASE`；普通`LIKE`不等同于分词索引检索。

## 5.12.2 — 2026-10-23

- `ads_research_problem_institution_match.institution_type_id`从固定机构画像Snapshot补齐，2,586条记录均有
  稳定机构类型代码。
- 每个问题按论文、专利、项目计数之和选择唯一主导单位；单机构问题直接主导，多机构问题按贡献降序，
  最高值并列时使用带规则版本的稳定哈希抽取，保证幂等重跑结果一致。
- 问题直接证据字段与全局回退候选字段继续隔离。原模型`LEAD`若未被贡献规则选中则改为
  `CORE_PARTNER`，其余角色和所有模型能力评分保持不变。
- 合作领域推荐优先把正式主导单位纳入前三家推荐机构。新发布使用Iceberg
  `research_problem_ads_v9_20261023`和Doris `data_version=202610230301`，旧发布保持不变。

## 5.12.1 — 2026-10-23

- 根据操作方明确批准，将`ads_research_problem_direction`的1,556条研究方向全部发布为
  `review_status='APPROVED'`、`is_official=true`；原DeepSeek的885条APPROVED、660条REVISED和
  11条REJECTED判断继续保存在固定AI Seed中，并写入方向审核理由供追溯，不改写原始模型输出。
- 部署清单的`approved_direction_ids`、潜在方向推荐和合作领域推荐不再排除原REJECTED方向；每个问题
  仍保留3至6条独立方向，表粒度保持“一问题的一方向”，不是“一问题一行”。
- 新发布使用Iceberg `research_problem_ads_v8_20261023`和更高Doris
  `data_version=202610230201`；旧发布保持不变。

## 5.12.0 — 2026-10-23

- 新增国家、广东省、深圳市官方政策基础数据DWD，并以固定Snapshot接入基础问题ADS。政策来源文件
  全程只读，保留来源URL、发布机构、文号、有效状态、日期、核验状态及条款原文。
- `ads_research_problem_policy_evidence`由5.5.0的AI合成政策语境改为官方政策证据：候选召回后由
  DeepSeek进行受约束判定，只允许返回候选政策和候选条款ID，置信度低于0.65的结果不发布。
- 新增`ads_research_problem_policy_yearly_metrics`，按问题、统计年份、政策层级和支持类型聚合政策数、
  有效/被替代政策数、直接支持数、发布机构数、置信度、契合分和日期范围。
- 政策导向维度改用`OFFICIAL_POLICY_EVIDENCE_COMPOSITE_V1`，综合政策数量、层级权威性、时效、
  年份连续性和问题契合度。无官方匹配证据的问题保持NULL并标记`NO_MATCHED_OFFICIAL_POLICY`，
  不以AI生成语料填充。
- 已发布Iceberg `research_problem_ads_v7_20261023`和Doris `data_version=202610230101`：官方政策证据
  39条，覆盖35/406个问题和8份政策；年度聚合39条。Iceberg与Doris逐表行数一致，46张问题ADS表
  重复Key和27项语义边界校验均为0。

## 5.11.0 — 2026-10-22

- 新增`ads_research_problem_collaboration_recommendation`，把已正式发布的DeepSeek研究方向审核结果与
  深圳机构匹配结果组合为问题—潜在合作领域—推荐机构明细，逻辑Key为`recommendation_id`。
- 每个问题选取正式方向前3名和机构匹配前3名，生成合作领域中英文名、牵头机构、候选机构数组、
  合作模式、综合推荐分、方向匹配分、机构能力分、协作准备度、推荐理由和排序。
- 本版本不重新调用大模型；`inference_*`与`source_inference_input_hashes`保留两个上游模型判断的完整
  溯源，`recommendation_method=EVIDENCE_CONSTRAINED_DIRECTION_INSTITUTION_COMPOSITE_V1`明确说明
  当前记录是确定性组合结果。
- 没有问题级直接机构证据的候选固定标记
  `GLOBAL_SHENZHEN_FALLBACK_NO_DIRECT_PROBLEM_EVIDENCE`。尚无机构两两互补性证据，
  `complementarity_score`保持NULL，并由`complementarity_score_status`披露原因。
- 已发布Iceberg `research_problem_ads_v6_20261022`及Doris `data_version=202610220301`：新增表
  1,218行，覆盖406/406个问题，每个问题3个合作领域；Iceberg与Doris行数一致，重复Key和26项
  语义边界校验均为0。

## 5.10.0 — 2026-10-22

- `ads_research_problem_development_snapshot`新增`decline_end_year`、`continuous_decline_years`、
  `decline_rate_avg`、`decline_rate_cagr`、`decline_metric`、`decline_status`和
  `decline_calculation_method`，形成可供时间序列视图直接使用的年度连续衰减周期。
- `decline_start_year`改为当前连续衰减段首年；`observed_decline_years`改为全部相邻年度中观察到的下降
  次数。只有连续自然年份形成同比判断，不跨年度缺口计算。
- 年度生命周期统一只使用截至2025年的完整年度数据，排除可能不完整的2026年度，避免年内数据不足被
  误判为衰减。该计算完全来自年度论文数量，不使用月度模型估算或LLM判断。
- 已发布Iceberg `research_problem_ads_v5_20261022`及Doris `data_version=202610220201`：406个问题中
  `DECLINING`96、`RECOVERING`48、`GROWING`14、`STABLE`123、证据不足125；连续衰减1年82个、
  连续衰减2年14个。两端结果一致。

## 5.9.0 — 2026-10-22

- `ads_research_problem_overview_snapshot`新增`median_relative_growth_rate`，对有效问题的
  `relative_growth - 1`取中位数，使结果可以直接格式化为增长百分比，避免低基期极端倍数扭曲算术平均。
- 新增`relative_growth_sample_count`、`relative_growth_total_problem_count`、
  `relative_growth_coverage_rate`和`relative_growth_statistic_method`，前端可同时披露样本数、总体和覆盖率。
- 保留`avg_relative_growth`以维持向后兼容，但不推荐将其作为总览增长率直接展示。
- 已发布Iceberg `research_problem_ads_v4_20261022`及Doris `data_version=202610220101`。中位增长率为
  `-0.02900810`（即`-2.900810%`），有效样本345/406、覆盖率`0.849754`；两端结果一致。

## 5.8.0 — 2026-10-20

- `ads_institution_profile` 新增去重合作机构数、合作论文数和合作专利数，并增加论文、专利覆盖状态
  与独立合作总量版本。
- 合作机构对论文、直接项目和共同确认受让人专利形成的机构 ID 取并集并跨年份去重；合作论文按
  `institution_id, work_id` 去重，合作专利按 `institution_id, publication_id` 去重，禁止累加机构对
  边指标造成多机构成果重复。
- 论文沿用每篇2至10家机构的已发布合作网络范围；共同专利只接受 confirmed assignee，专利覆盖
  标记为 `PARTIAL`。固定 MVP 总体以外的扩展机构保持 NULL/NOT_AVAILABLE。
- 迁移和可恢复发布入口为 `./scripts/publish_institution_profile_collaboration_totals.sh`。
- 已发布全部 83,745 条机构画像：68,010 家固定 MVP 机构为 `COMPLETE/PARTIAL` 并写入非空计数，
  15,735 家扩展机构为 `NOT_AVAILABLE/NOT_AVAILABLE` 且计数保持 NULL。59,206 家机构有合作机构、
  59,203 家有合作论文、465 家有共同确认受让人专利；负数、合作论文超过总论文数、不可用状态带值、
  数据版本与口径版本异常均为0。核验见
  `reports/institution_collaboration_ads_v1/profile_totals_5_8_0_verification.md`。

## 5.7.0 — 2026-10-20

- `ads_institution_discipline_profile` 新增论文、累计被引、人才三项分项分，以及机构—Topic
  综合科研实力分、Topic 内排名、基准机构数和独立评分版本。
- 每个 Topic 独立建立固定基准总体，三项原始计数使用可处理并列值的平均排名百分位归一化；
  首版按论文 40%、累计被引 35%、人才 25% 加权，避免直接混加不同量纲。
- 评分只解释固定 MVP 论文集合内机构在同一 Topic 的相对科研实力；累计被引尚未按论文年龄或
  FWCI 校正，不得解释为同行评审、投入、专利所有权或产业化能力。
- 使用 Doris Unique Key 部分列更新，保留既有 `project_count` 和基础指标口径版本。迁移与发布入口为
  `./scripts/publish_institution_discipline_strength.sh`。
- 已发布全部 7,232,894 个机构—Topic Key，覆盖 4,512 个 Topic，数据版本为 `202610200701`；
  综合分范围 12.249237—100.000000，Topic 基准人数不一致和排名缺口均为 0。发布改为按 Topic
  CRC32 确定性拆分 32 个分片，以适配当前 Doris BE 内存上限；核验记录见
  `reports/institution_ads_mvp_v1/discipline_strength_5_7_0_verification.md`。

## 5.6.0 — 2026-10-20

- `ads_institution_collaboration_yearly` 新增 `co_project_count`、`project_coverage_status` 和
  `project_source_snapshot_id`，支持按机构对和项目来源开始年查询去重联合项目数。
- 联合项目只接受双方均有合法非空角色的直接 `ads_project_institution` 事实；明确排除
  `funded_output_affiliation`，避免把受资助论文机构共现认定为共同承担。
- 论文机构对与直接项目机构对取并集；项目合作即使没有共同论文也能形成双向合作边。
- 当前直接项目机构覆盖有限：有直接事实的双方为 `PARTIAL`，任一方无直接事实为
  `NOT_AVAILABLE` 且计数保持 NULL。迁移脚本为
  `sql/doris/ads_schema_5_6_0_institution_collaboration_project.sql`。
- 已发布 Iceberg `institution_collaboration_ads_v3_project_20261020` 与 Doris
  `data_version=202610201700`：14,380,246 行逐年一致，严格项目合作正值有向边 270 条、
  有向项目出现 276 次，其中 66 条为无共同论文的纯项目合作边；重复 Key、自环、计数异常和
  缺失反向边均为 0。

## 5.5.0 — 2026-10-20

- 新增`ads_research_problem_monthly_estimate`，使用
  `problem_id, statistics_month, metric_name`长表保存2023—2025月度估算；固定保留
  `estimated_value`、`estimate_method=LLM_TEMPORAL_DISTRIBUTION`、`confidence`和上下界。
  原`ads_research_problem_monthly_metrics`真实事实表继续保持0行，估算不得写入真实计数字段。
- 新增DeepSeek证据约束推理链路，读取`.env`中的`DEEPSEEK_API_KEY/DEEPSEEK_MODEL`，按问题原子缓存、
  16并发运行并严格校验方向ID、机构ID、相似问题候选及预测网格。
- 战略优先级、推荐/牵头机构、机构五维匹配、布局缺口、方向审核、新问题与热度信号均正式写入；
  不设人工审核门槛，但统一标记`AUTO_APPROVED_LLM`并保存模型、提示词、输入hash与生成时间。
- `ads_research_problem_policy_evidence`写入AI生成的政策语境，固定标记
  `is_synthetic=true/source_type=LLM_GENERATED_POLICY_CONTEXT`，不生成或冒充真实政策文号、日期和URL；
  潜力政策维度据此形成明确的AI估算分。
- `ads_research_problem_forecast_yearly`写入2026—2028情景预测和区间，但回测误差保持NULL并标记
  `AI_ESTIMATED_NOT_BACKTESTED`；语义相似度使用`LLM_PAIRWISE_SEMANTIC_JUDGE`，不冒充embedding余弦分。
- 缺少来源金额的真实项目金额、CNY汇率换算、真实政策文件、真实月度事实、预测回测和向量embedding
  继续保持NULL或空表。完整治理口径见`docs/research_problem_deepseek_inference_v1.md`。
- 已发布Iceberg `research_problem_ads_v3_20261020`与Doris `data_version=202610200301`。44张表逐表
  行数一致，逻辑Key重复和23项边界校验均为0；关键行数为月度估算39,024、合成政策语境1,213、
  三年预测4,872、语义相似2,747、机构匹配2,586。核验见
  `reports/research_problem_ads_v3_20261020/deepseek_inference_verification.md`。

## 5.4.0 — 2026-10-20

- 新增`ads_research_problem_deployment`，为406个问题建立部署清单骨架，保存正式优先级、推荐/牵头
  机构、审核、有效期、责任部门和建议投入等级；未补录字段保持NULL并标记`PENDING_DEPLOYMENT_DATA`。
- 新增`ads_research_problem_direction`，承接1,556条现有研究路径作为候选方向；全部保留原模型、提示词、
  证据和审核状态，`is_official=false`，未经人工审核不得作为正式部署方向。
- 新增`ads_research_problem_institution_match`，预置642条深圳区级已有科研证据候选。论文、专利、项目数
  可直接使用；机构类型、人才数、能力分、综合匹配分、角色和推荐理由等待补录，不把关联证据冒充推荐。
- 新增`ads_research_problem_strategic_advice`，为406个问题建立战略建议骨架并带入现有热点分和潜力分；
  战略优先级、政策契合、布局缺口、建议文本、周期和推荐机构保持待补录。
- 新增零行契约表`ads_research_problem_update_signal`，用于后续写入新增问题、热度变化、成果增加、
  优先级变化等跨发布信号；当前未进行增量比较，不生成虚假“新”标签。
- 基础问题ADS由38张扩展为43张。新Iceberg发布为`research_problem_ads_v2_20261020`，Doris使用
  `data_version=202610200201`发布；43张表行数对账一致、逻辑Key重复为0。
- 新表物理DDL为`sql/doris/ads_schema_5_4_0_research_problem.generated.sql`，填数规则和发布结果见
  `docs/research_problem_deployment_ads_v1.md`。

## 5.3.2 — 2026-10-20

- 修正基础研究问题学科名称来源：`ads_research_problem_discipline.topic_name_zh` 不再读取全空的
  `dwd_topic.display_name_zh`，改为连接固定 Snapshot 的
  `technology_v2.dwd_classification_localized_text`，且只接受 OpenAlex Topic 的已审核中文标题最新修订。
- `topic_name_en` 在 `display_name_en` 缺失时回退 OpenAlex `display_name_original`；学科汇总表继续从
  问题—Topic关系聚合名称。学科关联3,584行和学科汇总1,493行的中英文名称缺失均降为0。
- 新Iceberg发布为`research_problem_ads_v1_20261020`，旧发布不覆盖；Doris使用更高
  `data_version=202610200101`完成38表逐表对账与Unique Key更新。
- 新增发布校验，若问题学科表或学科汇总表存在空Topic中英文名则发布失败；并完成全部38张表的
  全空列和高空值列审计。保留的空值均有来源或粒度限制，不使用其他语言、0值或年度数据伪造。
- 核验与剩余数据缺口见
  `reports/research_problem_ads_v1_20261020/topic_localization_verification.md`。

## 5.3.1 — 2026-10-19

- 回填 `ads_institution_industry.project_count`，只更新已由专利证据建立的机构—产业 Key，项目证据
  不得新增机构—产业关系行；完成发布后无命中项目的既有 Key 写0，不再保留NULL。
- Project–Industry 证据固定为 Project/Grant → funded Work → 已发布RoS派生Patent–Work关系 →
  已发布MVP Google Patent exact publication → IPC → 国家知识产权局 IPC–GB/T 4754映射，并保留
  全部输入Snapshot。
- 每个机构—产业 Key 对 `project_id` 去重。一个项目可映射多个产业和四个产业层级，因此产业行
  `project_count` 不要求与 `ads_institution_profile.project_count` 求和相等。
- 指标版本提升为 `institution_industry_cn_gb4754_ipc_2018_project_v1`，数据版本为
  `202610190401`；使用32个互斥分片进行Doris Unique Key局部列更新。发布入口为
  `./scripts/publish_institution_industry_project_count.sh run`。
- 已发布1,354,245个既有机构—产业Key：NULL为0行、零值350,047行、正值1,004,198行，
  `project_count` 合计188,741,198；Project–Industry证据12,603,996行，覆盖303,476个去重项目。
  Stage与Doris对账一致，重复Key为0；核验报告见
  `reports/institution_industry_project_count_v1/post_run_verification.md`。

## 5.3.0 — 2026-10-19

- 在基础研究问题 ADS 上新增16张竞争、生命周期、热度分项、区域、资金、政策、潜力、预测、相似度
  和推荐表，基础问题发布表总数由22张增加到38张。
- `ads_research_problem_project` 保留关联项目的原始金额、币种和金额状态；问题画像和年度表增加项目数、
  有金额项目数、同币种金额汇总和资金覆盖率。没有项目或金额缺失时保持0计数与NULL金额；跨币种不直接
  相加，未接入汇率前 `funding_amount_cny` 和资金可比得分保持NULL。
- 区域年度、当前竞争和机构排名使用固定研究簇机构年度Snapshot，并连接
  `location_v1_4_20261019`。COUNTRY、PROVINCE、CITY可统计；深圳124家机构使用已确认的DISTRICT
  映射。区级历史统计是当前确认位置对历史科研证据的归属，不冒充机构历史地址。
- 热点增加项目活跃分并发布逐分项贡献；资金分因币种不可比不进入总分。发展阶段、活跃跨度、年度连续
  活跃期、峰值和衰减信号可由年度事实计算；月度表保持零行，近3月指标保持NULL并声明年粒度限制。
- 发布五维潜力启发式基线：学术影响、技术转化、资金投入和协作广度可计算，政策导向为空。总分按可用
  维度权重重新归一，明确标记不是机器学习预测；未来三年预测表在模型训练和回测前保持零行。
- 相似问题使用已有问题图的Topic、专利和关系置信特征形成基线，语义向量分保持NULL；推荐表发布Top 5
  图特征相似问题和待复核未来方向，并保留图边或研究路径证据。
- Schema版本提升为5.3.0，指标版本为`research_problem_competition_v1`。执行入口和恢复方法继续使用
  `./scripts/publish_research_problem_ads.sh`，详细口径见`docs/research_problem_ads_v1.md`。
- 已完成正式发布：GLM增强406/406；Iceberg与Doris各38张表逐表对账一致，问题画像406行、论文关联
  313,027行、人才关联241,236行。生成链路强制API并发为1，4问题批次不合规时自动拆为单问题串行补偿。
- 修正关联完整性：论文identity缺失时保留带`openalex:`前缀的来源ID并记录映射状态；人才identity实体
  类型使用`talent`；提出时间直接取DWD最早直接证据论文。详细核验见
  `reports/research_problem_ads_v1_20261019/publication_verification.md`。

## 5.2.1 — 2026-10-19

- 发布 `location_v1_4_20261019`，在 `ads_location` 增加深圳市 9 个 DISTRICT 行，并在
  `ads_location_external_id` 增加 9 条 `AMAP_ADCODE` 映射；既有国家、省、市平台位置 ID 不变。
- 固定选择 `country_code='CN' AND city_name='深圳' AND paper_count>0`、已有中文名且有效的
  124 家 MVP 机构，以中文名调用高德深圳限域 POI API。按操作方明确授权完全采信首条返回，
  不进入人工审核；124 家均由 POI 首条结果解析，无输入提示或地理编码回退。
- `ads_institution_profile` 回填 `district_location_id`、`district_name`、位置 release、解析方法、
  置信度和数据版本；不覆盖名称、论文指标、人才指标或既有城市位置 ID。
- 执行入口为 `./scripts/publish_amap_shenzhen_district.sh ... --execute`，缓存、checkpoint、
  Iceberg/Doris 对账和区分布报告位于 `reports/amap_shenzhen_district_v1_20261019/`。

## 5.2.0 — 2026-10-19

- 新增 22 张基础研究问题 ADS 表，覆盖总览、画像、学科、关键词、年度趋势、热点、知识网络、
  时间轴、溯源和变更记录，以及问题与平台论文、专利、项目、人才、机构的可查询关联。
- 406 个已人工审核问题来自固定 `research_problem_dwd_v1_20261019` Snapshot；关联关系只读取 DWD，
  不使用大模型重新匹配。提出时间定义为最早直接支持论文发表时间，来源机构为该论文全部可映射机构。
- 新增智谱 OpenAI-compatible 增强链路，从 `.env` 读取 `ZHIPU_API_KEY` 和 `ZHIPU_MODEL`，生成研究背景、
  研究现状、语义关系词、规范关键词、技术路线和未来方向。缓存按问题断点续跑并校验输入 hash；
  模型新增内容统一为 `PENDING_REVIEW`。
- 年度热点、关键词和学科趋势沿用研究簇代理指标，并通过 `metric_scope` 明确披露；不把簇级证据冒充
  问题的直接证据。问题证据等级使用 A/B/C 确定性规则。
- AI seed 写入独立 `research_problem_ads_ai_v1_20261019` namespace，业务 ADS 写入独立
  `research_problem_ads_v1_20261019` namespace；所有输入固定 Snapshot，Doris 表使用 Unique Key、
  Merge-on-Write 与 `data_version` sequence column。
- 发布入口为 `./scripts/publish_research_problem_ads.sh`，完整运行及恢复说明见
  `docs/research_problem_ads_v1.md`。

## 5.1.0 — 2026-10-17

- 补齐 4.6.0 的22张候选技术分析表和 4.7.0 的6张技术图谱演进表字段字典；共28张表、543个物理列
  均在 `ADS_SCHEMA.md` 中明确 Doris 类型、含义、逻辑 Key、算法口径和不可过度解释边界。
- 同步为 `ads_schema_4_6_0_technology.sql` 与 `ads_schema_4_7_0_technology_graph.sql` 增加逐列
  `COMMENT` 和表级 `COMMENT`；已有环境分别执行同版本的 `*_comments.sql` 元数据回填脚本。
  本次只补充说明，不改变列名、类型、Key、数据版本、行数或已发布数据。Doris 禁止原位修改 Key、
  HASH distribution 和 sequence column，故既有表回填459个普通列和28个表注释；新建表的543列
  均有注释。
- 新增 `ads_institution_paper`，从固定400万篇MVP core的12,621,620条机构—论文关系中，按机构以
  当前累计被引数、FWCI、发表年份和OpenAlex Work ID稳定排序取Top 20。发布707,290行，覆盖
  64,698家具有论文证据的机构；全量关系不复制到ADS。
- 新增 `ads_institution_patent`，合并confirmed assignee与inventor affiliation两类关系后先按
  机构—Patent publication去重，再按确认受让人优先、授权状态、科学引用论文数、公开年份和
  publication ID稳定排序取Top 20。只发布已存在平台`patent_id`且可关联`ads_patent_profile`的
  记录，共100,358行，覆盖11,324家机构。
- 专利关系分布为ASSIGNEE_ONLY 7,805行、BOTH 98行、INVENTOR_AFFILIATION_ONLY 92,455行。
  inventor affiliation只表示发明人任职/署名关联，不表示机构申请、持有或拥有专利。
- 两张表使用`UNIQUE KEY(institution_id, paper_id/patent_id)`、Merge-on-Write和Key级
  `data_version`；指标版本为`institution_representative_achievement_top20_v1`，数据版本为
  `202610170501`。全部输入固定Iceberg Snapshot，输出写入独立namespace
  `institution_achievement_ads_v1_20261017`。
- Iceberg与Doris逐表行数一致；重复Key、NULL Key、Top 20排名断档、机构孤儿、论文/专利画像孤儿、
  专利关系状态异常均为0。5,000行Stream Load使用确定性label、瞬时BE不可用重试和整表行数
  对账跳过，已验证幂等重跑。
- 迁移为`sql/doris/ads_schema_5_1_0_institution_achievement.sql`；运行入口为
  `./scripts/publish_institution_achievement_ads.sh`；完整口径、固定Snapshot、查询示例和限制见
  `docs/institution_achievement_ads_v1.md`，机器报告见`reports/institution_achievement_ads_v1/`。

## 5.0.0 — 2026-10-17

- `ads_institution_industry` 的关系存在性升级为 confirmed assignee 与 inventor affiliation 两类
  可追溯证据的去重并集。发明人任职证据来自可靠 Author–Inventor 映射，以及专利申请年前后两年内
  的论文署名机构；它表示机构产业技术活动关联，不表示专利所有权。
- 新增 `relationship_evidence_types`、`has_confirmed_assignee_evidence`、
  `has_inventor_affiliation_evidence`、`relationship_evidence_status`、
  `minimum_affiliation_year_distance`、`total_inventor_affiliation_patent_count`、
  `total_linked_patent_count`、`mapped_linked_patent_count` 和发明人任职关系版本字段。
- `patent_count`、分数计数、产业份额、排名和百分位改为两类关系证据按机构—专利组合—产业去重后的
  并集口径；`confirmed_assignee_patent_count` 与 `inventor_affiliation_patent_count` 分开披露。
  同一组合单元同时具有两类证据时总数只计一次，两个证据分项均可计入。
- `mapping_coverage_rate` v2 改为 `mapped_linked_patent_count / total_linked_patent_count`；
  `evidence_quality_status` 继续只表示 IPC–产业映射质量，关系来源读取
  `relationship_evidence_status`，两者不得混用。
- 新增迁移 `sql/doris/ads_schema_5_0_0_institution_industry_affiliation.sql`、固定输入配置
  `config/institution_industry_ads_v2.json`，输出写入新 Iceberg namespace
  `institution_industry_ads_v2_20261017`，不重写 v1 Snapshot。指标版本为
  `institution_industry_cn_gb4754_ipc_2018_v2`，数据版本为 `202610170401`。
- 已发布 DWS 6,017,245 行、ADS 1,354,245 行，覆盖12,701家机构；其中二级产业143,908行。
  限定82,906家有效机构后覆盖12,533家，较v1的3,713家新增8,820家，未覆盖降至70,373家。
  二级产业证据分布为ASSIGNEE_ONLY 28,697行、BOTH 9,109行、
  INVENTOR_AFFILIATION_ONLY 106,102行。Iceberg与Doris行数一致，业务Key重复、关系/产业孤儿、
  分数权重、层级份额和证据状态异常均为0。核验报告见
  `reports/institution_industry_ads_v2/post_run_verification.md`。

## 4.9.1 — 2026-10-17

- 回填 `ads_institution_discipline_profile.project_count`，连接已发布的
  `ads_project_institution` 与 `ads_project_topic`，按机构、Topic 对 `project_id` 去重计数。
- 统计项目的全部关联 Topic，不只统计 Primary Topic；既有机构—Topic Key 无关联项目时明确写 0，
  不再保留 NULL。Grant-Topic 仍是由受资助论文 Topic 推导的关系，不冒充旧 Awards Snapshot
  的来源原生分类。
- 指标版本提升为 `institution_mvp_core_4m_project_topic_v2`，数据版本为 `202610170301`；采用
  Unique Key 局部列更新，仅修改 `project_count`、指标版本、数据版本和更新时间。
- 定向执行入口为 `./scripts/publish_institution_discipline_project_count.sh`，不会重发其他 Project
  ADS 表。物化按 `topic_id` 的xxHash64低5位拆分为32个互斥分片，控制项目关系连接的内存峰值；每个分片
  同时发布正数和零值；Doris批次使用确定性label并带瞬时连接重试，可安全中断和续跑。
  已知完成分片时可用 `--start-bucket N` 从指定分片继续。
- 已发布7,232,894个既有机构—Topic Key：NULL为0行、零值1,809,916行、正值5,422,978行，
  `project_count` 合计268,729,884；重复Key和负数均为0，Stage与Doris对账一致。核验报告见
  `reports/institution_ads_mvp_v1/project_count_4_9_1_verification.md`。

## 4.9.0 — 2026-10-17

- 新增 `ads_talent_research_to_patent_metrics`，以人才固定MVP core去重论文数为分母，以被本人可靠
  关联专利引用的本人去重论文数为分子，保存原始0至1比例、分子、分母、证据计数、覆盖状态和固定
  输入版本；首版不做平滑、百分位或0至100归一化。
- `ads_talent_patent_cited_paper` 新增 `is_paper_authored_by_talent` 与
  `authorship_evidence_status`，在既有人才—专利—被引论文关系上记录固定Authorship核验结果。
- `ads_talent_profile` 冗余当前版本的比例、分子、指标版本和覆盖状态。比例仅表示本人论文进入本人
  关联专利引用链的范围内代理信号，不表示许可、转让、产品化、收入或商业成果转化率。
- 首版固定结果为100,000名人才、579名正向命中人才、1,108个去重人才—论文分子和1,875条
  人才—论文—专利证据关系；来源覆盖不完整，当前有论文分母的人才统一标记`PARTIAL`。
- 迁移为 `sql/doris/ads_schema_4_9_0_talent_research_to_patent.sql`；执行说明见
  `docs/talent_research_to_patent_mvp_v1.md`。

## 4.8.0 — 2026-10-17

- 在 `ads_talent_profile` 向后兼容新增 `country_location_id`、`province_location_id`、
  `city_location_id` 和 `district_location_id`，用于按人才唯一、已解析的当前机构稳定位置 ID 筛选。
- 四级 ID 仅从唯一关联的 `ads_institution_profile` 同名字段复制，不从机构经历自由文本、位置名称或
  代码推断；省级和区县级证据不足时保持 NULL。这些字段表示当前机构位置，不表示人才居住地。
- `profile-location-sync` 已同步扩展部分列写入和空安全对账；可执行迁移为
  `sql/doris/ads_schema_4_8_0_talent_current_institution_location.sql`，既有表和 Key 均不改变。
- 已以 `data_version=202610170201` 回填38,467名具有唯一、已解析当前机构的人才：国家ID 38,467、
  省级ID 36,789、城市ID 38,467、区县ID 0。区县来源当前未覆盖，保持NULL；来源—画像字段不一致为0。
  核验报告见 `reports/talent_ads/profile_location_id_sync_20261017.md`。

## 4.7.0 — 2026-10-16

- 修正4.6.0静态 `ads_technology_profile + ads_technology_graph_edge` 无法独立支撑技术发展播放和
  技术簇群识别的问题。新增6张ADS表，表总数由75张增至81张。
- 新增 `ads_technology_graph_node` 19,430行，将技术名称、主簇群、簇内角色、首次/最近论文年、
  当前论文轨迹阶段和链角色合并为前端首屏节点；完整详情继续回查4.6.0画像及证据表。
- 新增 `ads_technology_community` 1,731行和 `ads_technology_community_member` 19,430行。
  簇群使用固定加权关系、Louvain seed 42和resolution 1.0；1,708个无高/中证据邻边的节点保留
  单节点簇，不为减少簇数而伪造关系。
- 新增 `ads_technology_evolution_yearly` 164,354行，以论文发表年发布累计论文/专利、年度变化、
  起源/峰值里程碑和六类推测阶段。阶段标记为 `PUBLICATION_TIMELINE_INFERENCE`，不是TRL或市场周期。
- 新增 `ads_technology_evolution_edge` 587,252行，保存关系首次/最近证据年、两端首次论文年、起源
  时滞、时间对齐状态和路径资格；`last_evidence_year`不是关系终止时间。
- 新增 `ads_technology_evolution_path_step` 47,909行，提供12,891条最多8步的代表路径。每个目标只
  保留一个确定性最佳前驱链；完整分支必须查询evolution edge，代表路径不能解释为唯一历史因果。
- 六张Iceberg Stage表逻辑键重复和语义异常均为0，且与Doris逐表行数一致。执行入口为
  `./scripts/publish_technology_graph_ads_v1.sh`，DDL为
  `sql/doris/ads_schema_4_7_0_technology_graph.sql`，报告位于
  `reports/technology_graph_ads_v1_20261016/`。

## 4.6.0 — 2026-10-16

- 新增候选技术分析 ADS 完整发布链路，不再只建设首期优先表。固定读取
  `eto_mvp_cluster_dws_enrichment_v1_20261016` 与既有技术链关系 Snapshot，在独立 Iceberg
  namespace `technology_ads_v1_20261016` 物化后，幂等发布到 Doris
  `gkx_technology_analysis_dev`；来源 DWD/DWS 与外部文件保持只读。
- 新增22张 ADS 表，覆盖候选技术画像、图谱边、代表论文/专利、关联机构与企业、科研项目案例、
  年度指标、热点信号与快照、产业化潜力分项/总评/证据、阶段研判/证据、区域年度/机构/评估、
  政策证据、八阶段转化流程、堵点评估/证据和十域数据覆盖。ADS 表总数由53张增至75张。
- 当前发布19,430个候选技术节点、587,252条图谱边、108,337条代表论文、172,644条代表专利、
  2,528,802条技术—机构关系和181,735条科研项目案例。关联企业以论文署名机构、已确认专利机构
  和项目机构中的 `company` 类型识别，共99,821条技术—企业关系，覆盖12,018个候选节点；项目案例
  覆盖13,415个节点，明确标记为 `RESEARCH_PROJECT`，不得解释为已验证市场应用。
- 热点模型固定使用2020—2022对照窗与2023—2025近期窗，按增长40%、新增作者扩散15%、新增机构
  扩散15%、同期影响15%和专利信号15%加权。发布状态为证据不足15,976、持续增长2,539、成熟766、
  观察146和早期新兴3；当前没有达到 `EMERGING` 阈值的节点。
- 产业化潜力采用科学规模20%、科学增长20%、科学影响15%、专利转化20%、企业参与15%和项目证据
  10%的同批百分位模型；同时发布134,941条可追溯论文、专利与项目证据。阶段研判为可解释规则基线，
  发布工程验证9,022条、早期商业化10,408条，不冒充大语言模型联网研判。
- 发布2,711,376条技术—城市—年度指标、2,528,579条技术—城市—机构关系和1,354,081条区域评估。
  深圳稳定位置ID为 `loc_E16782C21F18EBF8A59C1E98F9C9860B`，当前有15,630条年度区域事实，覆盖
  6,233个候选节点；区域分数仅比较论文、专利、项目和企业内部证据。
- `ads_technology_policy_evidence` 与 `ads_technology_bottleneck_evidence` 当前为空表；市场、政策、
  专家因果知识和审核中文翻译尚无注册来源。十域覆盖表以 `NOT_AVAILABLE`/`PENDING` 明确表达缺失，
  技术名称、说明和关键词的中文字段保留NULL或空数组，禁止自动填造。
- 22张 Iceberg Stage 表与22张 Doris 表行数逐表一致，逻辑键重复和语义异常均为0；项目案例年份在
  Doris 使用 `INT` 以兼容 Iceberg Connector，业务语义仍为年份。构建、迁移、加载入口为
  `./scripts/publish_technology_ads_v1.sh`，配置为 `config/technology_ads_v1.json`，Doris DDL 为
  `sql/doris/ads_schema_4_6_0_technology.sql`；物化、Stage校验和加载报告位于
  `reports/technology_ads_v1_20261016/`。

## 4.5.0 — 2026-10-15

- 将 `ads_talent_yearly_location` 从空表预留升级为可发布年度观察事实：固定读取 ORCID 教育/工作
  经历与机构位置 Snapshot；已知结束年的经历按闭区间展开，结束时间未知时只保留开始年，禁止把
  空结束时间推断为持续在任。新增 `primary_experience_type` 和 `orcid_education_count`。
- 新增 `ads_talent_yearly_discipline`，从发布 MVP core 论文按人才、年份、Field 聚合，并以论文数、
  累计被引和 Field ID 确定唯一年度 Primary Field；同一论文同一 Field 先去重。
- 新增 `ads_talent_mobility_event`，严格区分 `EDUCATION_TO_WORK`、`WORK_TO_WORK` 和
  `RESEARCH_FIELD_CHANGE`。工作迁移要求前序结束年不晚于后序开始年；重叠任职、同年多机构、年度
  学科缺口以及2026部分年度均不生成正式迁移事件。
- 新增 `ads_talent_mobility_yearly_flow`，预聚合国家、省、城市、机构和 Field 年度有向边；新增
  `ads_talent_mobility_flow_detail`，为流向详情提供Top 10代表机构对和主要Field。
- `ads_geo_yearly_metrics` 新增独立的 `mobility_coverage_status`，避免用人才存量覆盖状态表达流动
  覆盖。流入、流出人数从事件端点按位置和年份重新去重，不能直接相加边级人数；无已观察严格事件
  的已发布Key写0并标记`PARTIAL`，未运行本版本时保持NULL和`NOT_READY`。
- 首版指标版本为 `talent_observed_mobility_mvp_v1`，数据版本为 `202610150301`。所有输入固定到
  Iceberg Snapshot，物化到独立 namespace 后校验并幂等写入；不修改 ORCID、OpenAlex 或机构来源事实。
- 已发布211,678条年度位置（28,809人）、3,790,547条年度Field（99,998人）、298,384条迁移事件、
  51,489条年度流向边和65,105条TopN明细。事件包括教育到工作7,991条、工作到工作9,276条、
  相邻完整年度Primary Field变化281,117条；2026领域变化0条。
- 地区年度表171,736行已全部回填非空流入、流出和事件数并标记`PARTIAL`。全部新表Key重复、人才/
  机构/Field孤儿、年度位置权重、唯一Primary位置/Field、流向自环、TopN排名异常均为0。
- 迁移、配置、执行入口和说明分别为
  `sql/doris/ads_schema_4_5_0_talent_mobility.sql`、
  `config/talent_mobility_mvp_v1.json`、
  `./scripts/publish_talent_mobility_mvp_v1.sh` 和
  `docs/talent_mobility_mvp_v1.md`；发布核验见
  `reports/talent_mobility_mvp_v1/post_run_verification.md`。

## 4.4.0 — 2026-10-15

- 新增 `ads_emerging_topic_yearly_metrics`、`ads_emerging_topic_snapshot` 和
  `ads_emerging_topic_key_talent`，分别承载Topic年度趋势、当前新兴度判定和关键MVP人才。
- 首版固定使用400万篇MVP core的Primary Topic；正式评分使用2017—2025，2020—2022为对照窗，
  2023—2025为近期窗。2015固定为左截断，2026固定为部分年度且不进入评分。
- 新兴度只在通过近期论文50、活跃年份5、近期作者20和近期机构5四项规模门槛后计算；相对增长、
  加速度、作者扩散、机构扩散、同年同Subfield影响和持续性的权重依次为30%、20%、15%、15%、
  10%和10%。累计引用不进入新兴度。
- 固定发布 `EMERGING/EARLY_EMERGING/WATCH/ESTABLISHED_GROWING/TRANSIENT_SPIKE/MATURE/`
  `INSUFFICIENT_EVIDENCE` 七种状态，区分快速增长的成熟方向、短期尖峰和证据不足。
- 关键人才只从已发布MVP人才中选择，要求近期至少2篇Primary Topic论文，每个入选Topic最多20人；
  FWCI缺失时不写0，使用75%可用权重归一并显式发布覆盖率。
- 已发布53,952条年度趋势、4,496条Topic快照和20,235条关键人才关系；状态分布为
  `EMERGING=133`、`EARLY_EMERGING=219`、`WATCH=806`、`TRANSIENT_SPIKE=53`、
  `MATURE=2,032`、`INSUFFICIENT_EVIDENCE=1,253`，本批`ESTABLISHED_GROWING=0`。
- 三张表Key重复、Topic/人才孤儿、覆盖状态、数值范围和Top 20排名异常均为0；676条关键人才因
  FWCI不可用以0.75覆盖权重归一，19,559条覆盖完整。相同版本重跑源目标行数不变。
- 迁移、配置、执行入口和说明分别为
  `sql/doris/ads_schema_4_4_0_emerging_topic.sql`、
  `config/emerging_topic_mvp_v1.json`、
  `./scripts/publish_emerging_topic_mvp_v1.sh` 和
  `docs/emerging_topic_mvp_v1.md`；核验报告为
  `reports/emerging_topic_mvp_v1/post_run_verification.md`。

## 4.3.0 — 2026-10-15

- 发布 `ads_talent_similarity` 的 `research_topic_single_anchor_v1`：每名人才只选择论文数最高的
  Primary Topic，围绕该 Topic 做一次倒排召回并保留 Top 3。
- Primary Topic 并列依次按2021—2025 Primary论文数、最近年份和Topic ID裁决；没有Primary但有
  普通Topic时使用固定种子哈希作确定性伪随机兜底，禁止真随机破坏幂等。
- 新增 `similarity_topic_id`、`topic_selection_method`、`topic_primary_paper_count`、
  `topic_paper_count` 和 `similar_talent_topic_paper_count` 五个可空业务字段。`research_topic` 必填，
  其他相似类型保持NULL。
- 相似度为双方在主体锚点Topic上的有界聚焦度几何平均；聚焦度只使用论文覆盖率和
  `1-exp(-paper_count/3)`证据系数，不混入引用、学术力、潜力、合作、机构、专利或产业指标。
- 新增只读 `ads_talent_similarity_card`，实时关联候选人才主画像与公共Topic维表，向前端提供姓名、
  头像、当前/最后已解析机构及Topic中英文名；这些展示属性不复制到相似度事实表。
- 固定五个输入Snapshot，物化99,998个锚点和299,994条Top 3结果；当前全部锚点均来自Primary
  Topic，随机兜底0人，另有2人无Topic证据。Primary冲突、关系不一致、重复键、自环、公式、排名、
  人才孤儿和Topic孤儿异常均为0；幂等重跑未重复写入。
- 迁移、配置、发布入口、运行说明和核验报告分别为
  `sql/doris/ads_schema_4_3_0_talent_similarity.sql`、
  `config/talent_similarity_topic_mvp_v1.json`、
  `./scripts/publish_talent_similarity_topic_mvp_v1.sh`、
  `docs/talent_similarity_topic_mvp_v1.md` 和
  `reports/talent_similarity_topic_mvp_v1/post_run_verification.md`。

## 2026-10-24 地区年度人才数发布（无物理 Schema 变更）

- 为 `ads_geo_yearly_metrics.talent_count` 发布 `geo_yearly_observed_talent_mvp_v1`：限定已发布
  100,000 名 MVP 人才，以固定 MVP core 论文的发表年和署名机构已解析位置为同期证据，在
  `location_id, statistics_year` 内按人才去重。
- 本指标直接从人才—论文—署名机构事实重新去重，禁止把
  `ads_geo_yearly_discipline_metrics.talent_count` 跨 Topic 相加；同一人才跨 Topic 会重复。
- 2015–2026 的已发布 Key 无匹配证据时写 0，状态为 `PARTIAL`；2000–2014 写 NULL，状态为
  `NOT_AVAILABLE`。`talent_participation_count` 和 `new_talent_count` 继续保持 NULL。
- 采用 2015–2026 分年 Iceberg CTAS，固定所有输入 Snapshot；Doris 以局部列 Stream Load 和
  `data_version=202610240102` 更新，保留既有论文、项目、机构和流动字段，并对发布前后非目标指标
  汇总执行一致性门禁。
- 没有新增、删除或改型字段，ADS Schema version 不因本次数据发布提升。执行入口为
  `./scripts/publish_geo_yearly_talent_v1.sh`，口径与校验见
  `docs/geo_ads_yearly_talent_v1.md`，实际结果见
  `reports/geo_ads_yearly_talent_v1/post_run_verification.md`。

## 2026-10-14 地区年度 Primary Topic 人才数发布（无物理 Schema 变更）

- 为 `ads_geo_yearly_discipline_metrics.talent_count` 发布
  `geo_yearly_primary_talent_mvp_v1`：限定已发布 100,000 名 MVP 人才，以固定 MVP core 论文的
  发表年、Primary Topic 和署名机构已解析位置为同期证据，在
  `location_id, statistics_year, topic_id` 内按人才去重。
- 2015–2026 的已发布 Key 无匹配证据时写 0，`talent_coverage_status='PARTIAL'`；2000–2014
  继续写 NULL，状态改为 `NOT_AVAILABLE`。2026 按 `2026-09-18` 截止日解释为部分年度。
- `PARTIAL` 明确表示：`associated_talent_count` 仍为 NULL、部分论文无 Primary Topic、少量署名
  机构无位置映射，且 ORCID 年度任职和 `ads_talent_yearly_location` 尚未进入本指标。不得将该指标
  解释为居住人口、当前任职、实际入职或人才流动。
- 采用 2015–2026 分年 Iceberg CTAS，控制 `COUNT(DISTINCT talent)` 聚合内存；固定所有输入
  Snapshot，生成独立 `geo_ads_primary_talent_v1_stage`，再以
  `data_version=202610140401` 幂等发布。执行入口为
  `./scripts/publish_geo_primary_talent_v1.sh`，详细口径与校验见
  `docs/geo_ads_primary_talent_v1.md`，实际发布结果见
  `reports/geo_ads_primary_talent_v1/post_run_verification.md`。
- 本次没有新增、删除或改型字段，ADS Schema version 保持 4.2.0。

## 2026-10-14 Talent Potential 推荐理由中文化（无 Schema 变更）

- 将 `ads_talent_potential_result.potential_reason` 及主画像投影中的展示短语“同主Field”统一改为
  “同主学科”；仅调整中文展示，不改变主 Field ID、比较组、评分、排名、阈值或入选结果。
- 结果数据版本提升为 `202610140304`，主画像投影版本提升为 `202610140305`；发布模板同步修改，
  后续确定性重跑不会恢复旧文案。

## 4.2.0 — 2026-10-14

- 新增 `ads_talent_potential_result`，以 `talent_id, model_version` 保存人才潜力的原始指标、同组
  分项百分位、比较组、覆盖状态、最终分数、入选结果、确定性解释和固定来源版本。
- `talent_potential_mvp_v1` 只使用 2021—2025 五个完整自然年及固定 MVP core Work Snapshot
  `4292018784001736547`。比较组为主 Field × 科研年限段，基础合格组至少 200 人。
- 综合模型固定为 35% 近期 Field-发表年归一化影响力、25% 引用增长、20% 产出增长、15% 第一/通讯
  作者领导力和 5% 新 Topic 拓展；综合分再次转为同组0—100平均并列百分位。
- 近五年论文不少于5篇、至少3个活跃年份、科研年限不少于3年且覆盖完整者才进入评估；潜力百分位
  不低于90时 `is_potential_talent=1`。未评估保持 NULL，不写成0或“非潜力人才”。
- `ads_talent_profile` 增加 `potential_score_version`、`potential_metric_coverage` 和
  `potential_metrics_as_of_date`；原有三个业务字段只投影当前发布结果，`score_version` 继续只表示
  学术力模型版本。
- 当前以结果 `data_version=202610140304`、主画像投影 `data_version=202610140305` 发布100,000行：
  80,170人合格并获得分数，8,038人为潜力人才，
  72,132人已评估未入选，19,830人因证据或比较组不足未评估。Key、分数范围、阈值、NULL语义和
  主画像逐行投影异常均为0。
- 迁移、发布、分片投影和运行说明分别为
  `sql/doris/ads_schema_4_2_0_talent_potential.sql`、
  `sql/doris/publish_talent_potential_mvp_v1.sql`、
  `sql/doris/sync_talent_potential_profile_mvp_v1.sql` 和
  `docs/talent_potential_mvp_v1.md`。本次只读固定 Iceberg/ADS 输入，未修改任何来源数据。

## 2026-10-14 Talent Profile 当前机构位置回填（无 Schema 变更）

- 使用 `ads_talent_profile.current_institution_ids` 唯一机构 ID 关联
  `ads_institution_profile`，只对 `location_resolution_status='resolved'` 的机构回填人才主画像
  `country_code/country_name/province/city/location_display`。
- `location_display` 按国家、省州、城市顺序去空、去重后使用 ` / ` 连接。这些字段明确表示当前机构
  所在地代理，不表示已经核验的人才居住地。
- 未解析位置不使用 `ads_talent_experience` 或 `current_institution` 中的自由文本兜底；没有可靠机构
  位置的人才继续保持 NULL。
- 本次不新增字段或表，ADS Schema 保持 4.1.0；发布入口为
  `uv run --frozen python -m app.cli.main talent-ads profile-location-sync --config
  config/talent_ads_mvp_core_v1.json`。
- 已以 `data_version=202610140201` 发布 38,467 名人才能够；国家、城市和展示文案均为 38,467 条，
  省州为 36,789 条，来源—目标字段差异、未解析位置误填和展示格式异常均为 0。核验报告为
  `reports/talent_ads/profile_location_sync_20261014.md`。

## 4.1.0 — 2026-10-14

- 将 `ads_talent_industry_capability_simulation` 的技术映射模拟与无映射兜底模拟合并为一个全量覆盖
  方案。仍命中正式 IPC/CPC 技术映射的行继续按去重技术—专利组合单元数加权；未命中的行使用
  `SHA256(simulation_seed|talent_id|taxonomy_id|industry_id)` 前 60 bit 映射到 0–100。
- `simulation_coverage_status` 统一为 `TECHNOLOGY_WEIGHTED` 或
  `DETERMINISTIC_HASH_FALLBACK`。后者只生成可复算的情景值，不伪造技术关系，技术命中计数保持 0。
- 全部人才—产业行现在都有 `synthetic_commercial_value_score`、综合模拟分、稳定排名及百分位；同产业
  基准人数与正式 `ads_talent_industry_activity` 行数对账。
- 为满足单一模拟方案要求，继续使用
  `simulation_version='talent_industry_commercial_value_simulation_v1'`，以更高的
  `data_version=202610140101` 原 Key 覆盖旧模拟行，而不并存第二套 v2。发布报告保留本次算法、固定种子、
  技术加权数和兜底数以供审计。
- 正式 `ads_talent_industry_activity` 不修改；所有值继续明确标记为 `SYNTHETIC_SIMULATION`，不得解释为
  许可、转让、收入、估值或人才真实产业能力。

## 4.0.0 — 2026-10-14

- 将 `ads_talent_patent.patent_type` 重命名为 `application_kind`，与
  `ads_patent_profile.application_kind` 保持同名同义。已发布字段重命名不向后兼容，因此主版本
  升至 4.0.0。
- `application_kind` 保留 Google Patents 原始大写代码，不写入本地化文本，不用
  `unknown` 覆盖未识别的原始值。已确认 `A=Patent`；`V` / `D` 的展示分类为
  `unknown`。
- 标准中文展示名称为 `W=PCT 国际申请（《专利合作条约》国际申请）`、
  `T=Translation（译文文献）`。展示字典与原始事实字段分离。
- 迁移先重命名并扩容字段，再从 `ads_patent_profile.application_kind` 按
  `patent_id` 回填人才专利关系；回填使用部分列 Stream Load、新 `data_version`、严格行数
  及空值对账，不修改 Google 来源数据。
- 迁移与运行说明分别为
  `sql/doris/ads_schema_4_0_0_talent_patent_application_kind.sql` 和
  `docs/ads_schema_4_0_0_talent_patent_application_kind.md`。
- 已完成当前 Doris 迁移与回填：85,069 行全部匹配 Patent Profile，非空
  `application_kind` 85,069 行，回读差异 0；原始代码分布为 `A=84,913`、`F=119`、
  `V=28`、`D=9`。核验报告为
  `reports/talent_ads/ads_schema_4_0_0_application_kind_20261014.md`。

## 3.0.0 — 2026-10-14

### 人才分类 MVP v2 修正发布

- 新增可执行发布脚本 `sql/doris/ads_talent_classification_mvp_v2_publish.sql`，向统一 taxonomy 模型发布
  `talent_classification_mvp_v2_2026-09-18`；遗漏 rank 101–200 的 v1 release 标记为 `SUPERSEDED`。
- 领军人才为学术力前 0.1%；专家修正为排名区间 `(0.1%, 1%]`，即当前 rank 101–1,000；青年人才为 MVP 首篇论文位于最近
  5 个自然年且 MVP 全部论文累计被引不少于 10。青年人才与前两类不互斥。
- 当前固定 100,000 人发布产生领军 100、专家 900、青年 6,918，共 7,918 条分类关系；
  `ads_talent_taxonomy_metrics` 按节点保存去重人数，并可对三个节点的 `direct_talent_count` 求和。

- 从 `ads_talent_profile` 删除未定义、未发布计算结果的单值
  `industrial_capability`，并删除无权威来源、无发布逻辑且现有 100,000 行均为 NULL 的
  `talent_type_id` / `talent_type_name` 及无效索引 `idx_talent_type_id`。这是不兼容 Schema 变更，
  因此 ADS Schema 主版本升至 3.0.0。
- `ads_talent_industry_activity.industry_activity_score` 继续作为“人才 × taxonomy × 产业节点”
  粒度的产业技术活动分，不回填主画像，不冒充完整产业力，也不在未定义聚合规则时压缩为人才级单值。
- `ads_talent_yearly_metrics.industrial_capability` 是独立的年度预留字段，本次不删除，不改变年度表结构或口径。
- 保留并扩展 `ads_talent_taxonomy`，以 `taxonomy_kind` 区分产品派生分类、成员身份、人才计划和奖项；
  新建 `ads_talent_taxonomy_node`、`ads_talent_taxonomy_relation`、`ads_talent_taxonomy_closure`
  和 `ads_talent_taxonomy_metrics`，同时支持任意深度树与扁平独立称谓。
- 删除未发布数据的 `ads_talent_classification_node`、`ads_talent_classification`、
  `ads_talent_classification_closure`、`ads_talent_classification_metrics`、
  `ads_talent_label_dictionary` 和 `ads_talent_label`。节点表即统一称谓字典，关系表即唯一 ADS 人才—节点投影，
  不再同时维护 classification 与 label 两套事实。逻辑 ADS 表数由 47 降至 45。
- DWD 权威事实仍分别保存在分类、成员身份、人才计划和奖项表；ADS 只统一检索投影，
  `source_fact_type + source_fact_id` 必须可回溯到 DWD 来源事实。
- 在执行迁移前，下游必须停止选取三个待删列并确认其非 NULL 行数均为 0；迁移后通过
  `information_schema.columns` 确认字段已删除，确认废弃索引不存在，并核对主画像总行数和 `talent_id` 唯一性不变。
- 迁移为 `sql/doris/ads_schema_3_0_0_talent_profile_cleanup.sql`，执行手册为
  `docs/ads_schema_3_0_0_talent_profile_cleanup.md`；本次不重算、不重发布、不修改
  `ads_talent_industry_activity` 或任何来源数据。
- Taxonomy 重构迁移为 `sql/doris/ads_schema_3_0_0_talent_taxonomy_unification.sql`，执行、核验和最终人才
  分类方案见 `docs/ads_schema_3_0_0_talent_taxonomy.md`。已完成当前 Doris 结构迁移：五张新表已创建且
  均为 0 行，旧 classification/label 表不存在，人才主画像仍为 100,000 个唯一 `talent_id`。
  本次未发布 taxonomy 节点或人才关系，核验报告为
  `reports/talent_taxonomy_v3/schema_migration_report.md`。

## 2026-10-13 Talent Profile 当前机构回填（无 Schema 变更）

- 从 `ads_talent_experience` 为每名人才确定性选择最后一段已解析机构的经历，回填
  `ads_talent_profile.current_institution` 与 `current_institution_ids`。
- 排序优先使用可靠的 `is_current=1`，随后按开始时间、结束时间、工作经历和稳定
  `experience_id` 裁决；`is_current=NULL` 不等同于当前在任。
- `current_institution` 同时保留展示名称、类型、地理、档案质量和来源经历信息；没有已解析经历的
  人才保持 NULL，不根据自由文本猜测统一机构 ID。
- 本次不新增字段或表，ADS Schema 保持 2.3.0；发布入口为
  `python -m app.cli.main talent-ads orcid-experience-profile-sync --config
  config/talent_ads_mvp_core_v1.json`。
- 已以 `data_version=202610130001` 回填 49,279 名具备已解析经历的人才；来源经历、VARIANT 内机构
  ID、机构 ID 数组、机构引用完整性和行数对账异常均为 0。其余 50,721 名人才能够没有可用经历，
  两字段按契约保持 NULL。核验报告：
  `reports/orcid_experience_v1/talent_profile_current_institution_sync_20261013.md`。

## 2.3.0 — 2026-10-13

- 新增 `ads_technology_commercial_value_simulation`：对固定目录内每个稳定 `tech_id` 使用固定种子
  和 SHA-256 生成可复现的0–100情景值。全部行强制标记 `SYNTHETIC_SIMULATION`，不表示真实许可、
  转让、收入或估值。
- 新增 `ads_talent_industry_capability_simulation`：仅通过已发布 IPC/CPC `RELATED` 映射及同一件专利
  的产业命中建立人才—技术—产业聚合，按去重专利组合单元数加权技术模拟分；不随机伪造关系。
- 模拟产业力公式为 `0.75 * official_industry_activity_score + 0.25 *
  synthetic_commercial_value_score`。无正式技术命中的行保持模拟分与排名为 NULL，并显式记录覆盖状态。
- 两张模拟表与正式 `ads_talent_industry_activity` 物理隔离；正式商业价值预留、活动分和正式排名均不
  覆盖。ADS 表数由45增至47。
- 迁移、发布入口与运行说明分别为
  `sql/doris/ads_schema_2_3_0_talent_industry_simulation.sql`、
  `./scripts/publish_talent_industry_commercial_value_simulation_v1.sh` 和
  `docs/talent_industry_commercial_value_simulation_v1.md`。
- 已以 `data_version=202610130101` 发布8条技术模拟记录和397,964条人才—产业模拟记录；其中
  1,777条存在正式技术映射并生成模拟产业力，覆盖6,398名人才和1,129个产业节点。业务Key重复、
  分数范围、公式、排名、行数对账、未知状态及正式商业价值字段误填异常均为0。核验报告：
  `reports/talent_industry_commercial_value_simulation_v1/publication_report.json`。

## 2.2.1 — 2026-10-13

- 在平台主体命名表补充 `talent`：ADS 对外统一使用 `talent` / `talent_id`，DWD `author_id`
  仅通过 identity bridge 映射，不作为 ADS 平台主键。
- 将 `ads_talent_industry_activity` 的字段组摘要展开为逐字段契约，逐项明确 Doris 类型、业务语义、
  NULL/0 边界、评分与排名口径、项目归因状态、商业化预留及版本来源。
- 本次仅修正文档完整性，不改变 2.2.0 已发布表结构、数据、评分公式或 `data_version`。

## 2.2.0 — 2026-10-12

- 新增 `ads_talent_industry_activity`，按人才、产业 taxonomy 和产业节点保存专利活动、成熟授权率、
  已确认项目角色背景、可解释分项分、固定产业基准排名与数据覆盖状态。
- 专利优先按 Google family 去重，缺失时回退 publication；多产业和多名已发布关联人才采用分数
  计数。成熟授权率仅使用申请日至少满三年的组合单元，并使用强度为 10 的产业总体先验平滑；
  授权率明确不解释为专利转化率。
- 项目只统计 `is_lead` 和 `is_direct_investigator` 直接事实，排除仅由受资助论文署名推导的关系。
  因当前没有可靠 Project–Industry 事实，项目指标只作为同产业候选人的全局执行背景，显式标记
  `project_attribution_status=TALENT_GLOBAL_CONTEXT`。若发布中完全没有直接项目关系，项目计数和
  分数保持 NULL、覆盖状态为 `NOT_AVAILABLE`，不把未知写成 0。
- `talent_industry_activity_mvp_v1` 的目标权重为 60% 专利活动与 40% 项目执行背景；缺少直接项目
  覆盖时只对可用专利分归一并记录 `activity_metric_weight_coverage=0.6000`。该名称和结果不表示
  完整产业力；完整商业化能力不从专利数量推断。
- 预留已转化专利族数、转化率、转化分、已实现商业价值、币种和商业价值分；本版全部保持 NULL，
  覆盖状态为 `NOT_AVAILABLE`，不填 0，也不把商业化权重重分配到当前分数。
- 迁移为 `sql/doris/ads_schema_2_2_0_talent_industry_activity.sql`，发布模板为
  `sql/doris/publish_talent_industry_activity_mvp_v1.sql`，入口为
  `./scripts/publish_talent_industry_activity_mvp_v1.sh`。ADS 表数由 44 增至 45。
- 已以 `data_version=202610120102` 发布 397,964 行，覆盖 6,398 名人才和 1,129 个产业节点，
  其中四位小类 209,924 行。当前 7,702,366 条人才—项目关系全部是
  `funded_output_author`，因此全部行的项目与商业化维度均保持 `NOT_AVAILABLE`；业务 Key、分数、
  排名、基准人数、版本覆盖、人才/产业孤儿和空位约束异常均为 0。核验报告：
  `reports/talent_industry_activity_mvp_v1/publication_report.json`。

## 2.1.0 — 2026-10-12

- 在 `ads_talent_profile` 增加学术力可解释分项：论文、被引、H 指数、合作广度和
  CWTS Core 来源覆盖分，同时增加 Core 可评价论文数、Core 论文数、占比、默认
  权重覆盖率、固定基准总体人数和稳定排名。
- `talent_academic_mvp_v1` 默认公式为
  `0.20*paper + 0.30*citation + 0.30*h_index + 0.15*collaboration + 0.05*core`；
  前四项使用固定 MVP 人才总体的平均并列排名百分位，Core 分为 Core 论文占
  `is_core` 状态已知论文的比例乘 100。
- Core 分缺失时不当作 0，而是从分子和分母同时剔除 0.05 权重；
  `academic_metric_weight_coverage=0.9500`。页面自定义权重同样只对非 NULL 分项分重新归一。
- 发布只能读取 MVP bundle 固定的、包含 `dwd_source.is_core` 的 Iceberg Snapshot。
  旧 Source Dataset 不原地回填；缺列时 Pipeline 必须失败。
- Doris 增量建表迁移为
  `sql/doris/ads_schema_2_1_0_talent_academic_capability.sql`。当前提交交付 Schema、可重算 SQL
  和校验契约；在新 DWD Source 与新 MVP bundle 发布前，不伪称已回填生产分数。

## 2.0.0 — 2026-10-12

- 新增 `ads_talent_taxonomy`、`ads_talent_classification_node`、
  `ads_talent_classification_closure`、`ads_talent_classification` 和
  `ads_talent_classification_metrics`，以不可变 taxonomy release、任意深度节点树、多对多人才关系
  和可重建节点卡片聚合替代固定三级分类数组。
- 新增 `ads_talent_label_dictionary` 与 `ads_talent_label`，统一提供分类、院士/Fellow 等成员身份、
  人才计划和奖项称谓的检索投影；DWD 各领域事实仍是权威来源，不把不同语义压成单一标签事实。
- 从 `ads_talent_profile` 移除 `classifications`、`classification_l1_ids`、
  `classification_l2_ids`、`classification_l3_ids`、`honor_titles`、`honor_title_ids`、
  `talent_plans` 和 `talent_plan_ids`。保留 `is_academician` 作为定义明确的高频派生兼容字段，
  不新增单值 `level` 或不断增长的 `is_*` 列。
- 人才主分类通过 `ads_talent_classification` 的 `is_primary` 表达，且只在同一人才、同一
  `taxonomy_id + release_id` 内唯一；名称通过节点维表 JOIN 获取。Doris 不强制外键但支持 JOIN，
  所有节点、人才、label 和来源事实引用完整性由发布 Pipeline 的 LEFT JOIN 孤儿校验保证。
- 迁移分两阶段：
  `sql/doris/ads_schema_2_0_0_talent_taxonomy.sql` 只创建新表；完成回填、关系完整性校验、下游切换
  和可恢复备份后，才允许执行
  `sql/doris/ads_schema_2_0_0_talent_taxonomy_finalize.sql` 删除旧列及其倒排索引。禁止直接运行
  finalize 丢弃尚未迁移的称谓数据。
- 这是不兼容主版本升级。ADS 表数由 37 增至 44；本提交只交付结构、契约和迁移顺序，未伪称已向
  Doris 发布 taxonomy、称谓或人才关系数据。

## 1.13.0 — 2026-10-11

- 新增 `ads_institution_technology_power`，按 `institution_id` 保存论文数、累计被引、人才数、
  机构学科画像 Topic 数以及四项标准化分、固定权重、综合技术力分和稳定排名。
- 只有 `paper_count > 0` 的机构进入固定基准总体；每项原始指标使用全体合格机构的平均并列排名
  转换为 0–100 分，不随前端临时选择的对比机构变化。
- `institution_technology_power_mvp_v1` 的综合公式固定为
  `0.35 * paper_score + 0.30 * citation_score + 0.25 * talent_score + 0.10 * topic_score`。
- 该结果只表示固定 MVP core 观察集合内的相对科研技术力，不表示科研投入、专利所有权或产业化
  能力；无论文证据的机构不发布零分行。
- 建表迁移：`sql/doris/ads_schema_1_13_0_institution_technology_power.sql`；发布 SQL：
  `sql/doris/publish_institution_technology_power_mvp_v1.sql`；运行说明：
  `docs/institution_technology_power_mvp_v1.md`。ADS 表数由 36 增至 37。
- 首次发布 64,698 家 `paper_count > 0` 的机构，业务 Key 与排名均无重复，分数越界、权重和
  公式对账异常均为 0；143 家机构因没有已发布机构 Topic 关系而以 `topic_count=0` 参与计算。
  核验报告：`reports/institution_technology_power_mvp_v1/post_run_verification.md`。

## 1.12.0 — 2026-10-11

- 新增 `ads_institution_topic_entry`，按 `institution_id, topic_id` 保存机构在固定 MVP core 的
  Primary Topic 中首次被观察到的论文年份。
- 口径只接受发布的 400 万篇 MVP core 和 `dwd_work_topic.is_primary=true`；同一论文同一机构
  多署名先去重，不把 Associated Topic 的弱关联作为进入证据。
- 2015 年标记为 `BASELINE_LEFT_CENSORED`，2016–2025 为 `COMPLETE`，2026 为
  `PARTIAL_YEAR`。该事实不表示机构成立或真实历史首次进入领域。
- 多 Topic 统计先按机构取所选 Topic 的最早年份再去重，禁止直接相加各 Topic 新增量。
- 迁移脚本：`sql/doris/ads_schema_1_12_0_institution_topic_entry.sql`；发布入口：
  `./scripts/publish_institution_topic_entry_ads.sh`；运行说明：
  `docs/institution_topic_entry_ads_v1.md`。ADS 表数由 35 增至 36。
- 首次发布 Iceberg 与 Doris 均为 3,358,401 行，覆盖 64,555 家机构和 4,468 个具有
  Primary Topic 论文证据的 Topic；业务 Key 重复、机构/Topic 孤儿、状态年份错误和论文计数
  异常均为 0。核验报告：`reports/institution_topic_entry_ads_v1/post_run_verification.md`。

## 1.11.0 — 2026-10-11

- 新增 `ads_industry` 和 `ads_institution_industry`，首版使用国家知识产权局
  《国际专利分类与国民经济行业分类参照关系表（2018）》和 GB/T 4754—2017。
- 产业维表发布门类、大类、中类、小类四级路径；机构产业表按
  `institution_id, taxonomy_id, industry_id` 唯一。
- 机构专利仅使用不可变 `google_patents_institution_v1_20261011` 中的 confirmed
  assignee 关系；不混入发明人任职推导关系。
- 专利优先按 Google family ID 去重，无 family 时回退 publication ID；多产业使用
  `1/N` 分数计数，同机构同层级 `industry_share` 之和对账为 1。
- 完全对应（官方 `*`）与非完全对应参照关系分开计数；首版通过固定
  IPC 2026.01 节点的真实父链展开，不用字符串前缀猜测跨版本归属。
- `project_count` 与 `inventor_affiliation_patent_count` 首版为 NULL，不写 0 冒充确认没有。
- 迁移脚本：`sql/doris/ads_schema_1_11_0_institution_industry.sql`；发布入口：
  `./scripts/publish_institution_industry_ads.sh`。ADS 表数由 33 增至 35。
- 首次正式发布产业节点 1,971 行、机构产业事实 343,429 行，覆盖 3,756 家机构；
  Iceberg 与 Doris 行数一致，机构/产业孤儿、业务 Key 重复、分数权重及层级份额异常均为 0。
- 当前 2018.1 参照表的 7,477 个去重 IPC 映射代码中，224 个历史代码无法在
  IPC 2026.01 真实父链中找到，已保留于质量报告，未使用字符串前缀猜测。
- 运行和口径说明：`docs/institution_industry_ads_v1.md`；核验报告：
  `reports/institution_industry_ads_v1/quality_report.json` 和
  `reports/institution_industry_ads_v1/load_report.json`。

## 1.10.0 — 2026-10-11

- 新增 `ads_institution_collaboration_yearly`，按
  `institution_id, collaborator_institution_id, statistics_year` 发布机构年度有向合作边，支持目标
  机构、合作机构类型、论文/专利来源和时间范围筛选。
- 论文合作固定使用 MVP core、Authorship–Institution 与 Institution Profile Iceberg Snapshot；
  同时发布共同论文数、跨作者合作论文数、同一作者多机构署名论文数、被引、FWCI、OA、地域分类
  和有向合作强度。
- 为避免大型联盟论文的完全图膨胀，只有关联 2–10 家机构的论文进入合作计算；关联 11 家及以上
  机构的论文整篇排除，不截取前 10 家机构。此前按无限制机构共现物化的 63,890,658 行不是正式
  发布口径，必须重建且不得继续下游使用。
- A—B 关系同时发布两个方向；发布校验覆盖业务 Key 唯一、自环为 0、正反边完整以及论文分类计数
  对账。网络排名和中心性按用户选择的来源与时间范围动态计算，不固化年度排名。
- Google Patents Assignee 全量展开当前因 Trino 8 GB 单节点内存限制尚未成功，且本次无人工 confirmed
  映射。为避免将自动候选冒充机构合作，首版专利计数及强度保持 NULL，覆盖状态明确写为
  `NOT_AVAILABLE`；后续只允许使用 confirmed assignee 关系增量发布。
- 新增迁移 `sql/doris/ads_schema_1_10_0_institution_collaboration.sql`、发布入口
  `./scripts/publish_institution_collaboration_ads.sh` 和运行说明
  `docs/institution_collaboration_ads_v1.md`。ADS 表数由 32 增至 33。
- max-10 正式口径已发布到 Doris：14,380,180 条年度有向边、59,203 家参与机构，2015–2026
  年逐年与 Iceberg 对账一致；自环、论文分类计数异常和反向边缺失均为 0。错误口径曾写入 Doris
  的 250,000 行已清空，旧 63,890,658 行 Iceberg 派生表与 namespace 已删除，源 Snapshot 未改动。

## 2026-10-10 地区年度 ADS 字段文档补全（无 Schema 变更）

- 为 `ads_talent_yearly_location`、`ads_geo_yearly_metrics`、
  `ads_geo_yearly_discipline_metrics`、`ads_geo_yearly_institution_type_metrics` 和
  `ads_geo_yearly_index` 补充逐字段 Doris 类型、可空性和业务说明。
- 本次仅修复 1.6.0 逻辑文档遗漏；表结构、逻辑主键、指标口径、数据版本和已发布数据均未变化，
  Schema version 继续为 1.9.0。

## 2026-10-10 中国位置中文名发布（无 Schema 变更）

- 新建不可变 DIM `location_v1_3_20261010`，为中国 1 个国家、31 个省级和 604 个城市位置发布
  中文名称治理补丁；634 个位置有可追溯中文名，2 个歧义城市保持 NULL 等待人工审核。
- 同步更新 Doris `ads_location` 和 `ads_location_external_id` 的 `location_release_id`；位置
  `data_version=202610100301`，不改变既有 `location_id`、层级、坐标或外部 ID 映射。
- 按稳定位置 ID 同步 `ads_institution_profile.country_name/province_name/city_name`，再将已关联
  中国机构的位置展示同步到 `ads_talent_experience.country_name/city`；数据版本分别为
  `202610100302` 和 `202610100304`。其中经历同步只接受同国家机构画像，避免将来源国家冲突的
  机构城市误写入中国经历。
- `ads_talent_profile` 当前没有可用的中国位置 ID 关联，因此不凭自由文本覆盖；地理年度宽表
  只保存 `location_id`，无需冗余名称更新。
- 没有修改 ADS 表结构，因此 Schema 保持 1.9.0；发布入口为
  `./scripts/publish_location_zh_cn.sh`。

## 2026-10-09 Talent Experience 中国机构中文名同步（无 Schema 变更）

- 以 `ads_institution_profile.name_zh` 为权威值，将 48,606 条已关联中国机构的
  `ads_talent_experience.institution_name` 同步为中文名。
- `institution_name_en` 优先使用机构画像英文名，再回退经历原英文名称；48,478 条具有英文名，
  其余 128 条因机构画像和来源均无可靠英文名而保持 NULL。
- 同步数据版本为 `202610090201`，高于基础 ORCID 经历版本，旧批次不能覆盖。
- 同步后 Talent Experience 仍为 140,887 行，业务键重复、机构孤儿和中文名不一致均为 0。
- 无需新增字段或修改表结构，因此 ADS Schema 保持 1.9.0，不创建 1.9.1 migration。
- 核验报告：`reports/orcid_experience_v1/institution_name_sync_verification_20261009.md`。

## 1.9.0 — 2026-10-09

- 新增 `ads_talent_project`，以 `talent_id, project_id` 为唯一键，支持人才查项目和项目反查人才。
- 关系严格区分已对齐的 `dwd_author_grant` Investigator 事实与由 MVP 受资助论文署名推导的
  `funded_output_author`；后者不声明项目负责人或正式成员身份。
- 同步回填 `ads_talent_profile.project_ids`、Top 20 `projects`、`project_count`，并为
  `ads_project_profile` 新增、回填 `talent_count`。
- 按项目 `effective_start_year` 同步 `ads_talent_yearly_metrics.project_count`；缺失开始年的项目
  不进入年度指标。
- 发布口径版本为 `project_mvp_talent_relation_v1`，数据版本为 `202610090200`。
- 迁移脚本：`sql/doris/ads_schema_1_9_0_talent_project.sql`。
- 已发布 7,702,366 条关系，覆盖 93,675 名人才和 1,693,858 个项目；四处关系计数对账一致，
  关系重复键及主体孤儿均为 0。核验报告：
  `reports/project_ads_mvp_v1/ads_schema_1_9_0_verification.md`。

## 1.8.0 — 2026-10-09

- 发布 ORCID employment/education 人才经历，并为 Institution Profile 与 Talent Experience
  增加机构档案等级、解析状态、匹配方法和详情可用性。
- `ads_institution_type` 增加 `funder` 和 `unknown`；后者仅用于来源不足、无法确定类型的名称候选。
- `ads_institution_profile` 增加 `profile_level`、`resolution_status`、`primary_source`。
- `ads_talent_experience` 增加 `institution_profile_level`、
  `institution_resolution_status`、`institution_match_method`、
  `institution_match_confidence`、`institution_detail_available`。
- 为完整保留 ORCID 来源角色原文，将 `degree`/`degree_en` 扩至 512 字符，将
  `position`/`position_en` 扩至 1024 字符。
- OpenAlex full 非 MVP、ROR-only、其他来源 ID 候选及 ORCID 名称候选通过版本化 Institution
  extension 发布；固定 MVP `dwd_institution` 不追加、不覆盖。
- 名称唯一但国家冲突时复用现有 Institution Profile，现有 DWD/ADS 属性优先，并将冲突状态
  保存在 Talent Experience，不用 ORCID 自报位置覆盖机构主数据。

## 2026-10-08 机构人工补录数据发布（无 Schema 变更）

- 审核中国机构补录 CSV，并以 `data_version=202610080201` 发布 828 条机构中文名更新。
- ROR `03xgzn792` 的平台位置校正为中国北京；ROR `04nsks563` 校正为香港。
- 人工值先写入新的 Iceberg DWD Snapshot，再更新 Doris `ads_institution_profile`；旧 DWD
  Snapshot 保留，来源 OpenAlex/ROR 原始事实不改写。
- 后续机构 ADS 重建优先使用已审核 DWD `display_name_zh`，再回退到 ROR 确定性中文名。
- DWD 名称 Snapshot 为 `2417438296715994414`，位置 Snapshot 为
  `2529846747918947389`；机构 ADS 配置已固定到这两个版本。
- Doris 实际影响 829 个唯一机构行（828 条名称更新、2 条位置更新，重叠 1 条）。

## 1.7.0 — 2026-10-08

- 新增 `ads_paper_profile`，严格发布固定 MVP core 的 4,000,000 篇论文；平台 `paper_id`
  复用既有 identity bridge，未把 1,000,000 篇上下文论文带入 ADS。
- 新增 `ads_patent_profile`，按 Google Patent publication 发布 1,768,955 件专利。保留既有
  70,496 个 `pat_` ID，并为剩余 1,698,459 件来源 publication 分配持久平台 ID。
- 新增全局 `ads_patent_cited_paper` 322,951 行，覆盖 228,110 件专利和 120,160 篇发布
  MVP core 论文；该关系不受人才专利子集限制。
- 论文 Profile 保存平台 Topic、当前被引、FWCI、署名/机构数和获取状态；专利 Profile 保存
  发明人、权利人、IPC/CPC、日期及人才/机构/被引论文关系指标。
- 专利 `inventors`、`assignees`、`ipc_classifications`、`cpc_classifications` 均按对象数组发布；
  最终校正版本 `202610080173` 已验证所有非空数组首项为对象，不使用位置数组。
- `is_granted` 统一改为由 `grant_date IS NOT NULL` 决定；同步修正旧人才专利逻辑和 85,069
  条现有关系，其中 1 条原固定为 1 的记录被校正，新旧 Profile 状态不再冲突。
- 兼容性验证通过：现有代表论文、人才专利、人才—专利—论文关系对新主体表的孤儿数均为 0；
  全局关系对两张 Profile 的孤儿数也为 0。
- DDL：`sql/doris/ads_schema_1_7_0_publication_profiles.sql`；发布入口：
  `./scripts/publish_publication_ads.sh`。
- 核验报告：`reports/publication_ads_v1/post_run_verification.md`。

## 1.6.0 — 2026-10-08

- `ads_location` 增加洲级层级、`continent_location_id` 和 `continent_code`；基于 ROR 地址发布
  7 个洲节点，既有国家、省、市平台 ID 保持不变。
- 新增 `ads_talent_yearly_location`、`ads_geo_yearly_metrics`、
  `ads_geo_yearly_discipline_metrics`、`ads_geo_yearly_institution_type_metrics`、
  `ads_geo_yearly_index`。
- `ads_geo_yearly_discipline_metrics` 为宽表，直接包含 Domain/Field/Subfield/Topic 的平台 ID、
  中文名和英文名。
- 已发布：位置 22,220 行、地区年度总指标 171,736 行、地区年度学科指标 10,151,653 行、
  地区年度机构类型指标 349,396 行。
- ORCID Activities 完成前，人才年度位置表和指数表保持空表，所有人才与流动字段保持 NULL；
  2000–2014 年论文字段保持 NULL，不能解释为 0。
- 当前学科表发布 Primary Topic 的论文和项目指标；全 Topic 的 `associated_*` 指标因单节点
  分组资源限制保持 NULL，未以 Primary 指标替代。
- 893,169 条 2000–2014 学科行已用更高数据版本校正为论文数和被引数 NULL，明确表示年度
  论文来源不可用，而不是确认值为 0。
- DDL：`sql/doris/ads_schema_1_6_0_geo_yearly.sql`；发布入口：
  `./scripts/publish_geo_ads.sh`。
- 核验报告：`reports/geo_ads_v1/post_run_verification.md`。

## 1.5.0 — 2026-10-08

- 新增 `ads_discipline_domain`、`ads_discipline_field`、`ads_discipline_subfield`、
  `ads_discipline_topic` 四张公共双语学科维表。
- 所有主键使用公共 identity bridge 中与来源解耦的平台 ID；OpenAlex ID 只作为外部映射。
- Field 保存 Domain，Subfield 保存 Field/Domain，Topic 保存 Subfield/Field/Domain 的完整平台
  ID 路径，并为父级 ID 建立倒排索引，支持从任一级反查 Topic。
- 名称来自 `technology_v2.v_openalex_*_bilingual` 已批准双语视图；完整发布公共分类字典，
  不按 MVP 论文使用情况裁剪。
- 已发布到 Doris：Domain 4 行、Field 26 行、Subfield 252 行、Topic 4,516 行；中英文名称、
  平台 ID 和父级关系完整性核验均通过。
- DDL：`sql/doris/ads_schema_1_5_0_discipline_dimensions.sql`；发布入口：
  `./scripts/publish_discipline_ads.sh`。
- 核验报告：`reports/discipline_ads_v1/post_run_verification.md`。

## 1.4.0 — 2026-10-08

- 新增 `ads_project_profile`、`ads_project_institution`、`ads_project_topic`。
- `ads_institution_profile` 新增 `project_count`，从发布项目–机构关系去重计算。
- 项目平台 ID 使用 `prj_<uuid32>`，通过公共 identity bridge 映射 OpenAlex Grant ID。
- 项目 Topic 由 MVP 受资助论文推测，按论文出现次数、平均 Topic score、稳定哈希确定排名和
  Primary Topic；`topic_id` 倒排索引支持反查项目。
- 项目机构关系直接证据优先；只有完全没有直接匹配的项目才使用论文作者机构兜底。
- OpenAlex 未提供开始年时，使用最早 MVP 受资助论文发表年并明确标记为 inferred。
- 迁移脚本：`sql/doris/ads_schema_1_4_0_project.sql`。

已发布到 Doris：`ads_project_profile` 1,838,841 行、
`ads_project_institution` 22,571,355 行、`ads_project_topic` 11,374,389 行。
1,838,800 个存在 Topic 证据的项目均且仅有一个 Primary Topic；`topic_id` 已建立倒排索引，
支持 Topic 反查 Project。`ads_institution_profile.project_count` 已覆盖全部 68,010 个机构，
其中 20,028 个无关联项目的机构明确写入 0。

核验报告：`reports/project_ads_mvp_v1/post_run_verification.md`。

## 1.3.1 — 2026-10-07

明确机构年度指标口径并发布首批 MVP Institution ADS 数据：

- `new_talent_count`：首次在发布 MVP core 中观察到与机构关联的人才数；
- `fwci`：忽略 NULL、按论文等权 `AVG(fwci)`、不设置最低覆盖率；
- `patent_count`：按申请年统计 `inventor_affiliation` 发明人任职关联专利数，不代表专利权属；
- `project_count` 和机构 Topic `project_count` 因 Grant–Institution/Topic 尚未解析而保持 NULL。

机构平台 ID 使用 `ins_<uuid32>`，并在公共 identity bridge 持久保存 OpenAlex、ROR、Wikidata
映射。论文指标严格过滤固定的 4,000,000 篇发布 MVP core，不包含 1,000,000 篇上下文论文。

已发布到 Doris：`ads_institution_profile` 68,010 行、
`ads_institution_discipline_profile` 7,232,894 行、
`ads_institution_yearly_metrics` 816,120 行；三张表业务 Key 均无重复。
3 个同时指向多个机构的 Wikidata ID 被判定为歧义映射并排除，不影响 OpenAlex/ROR 主映射。

## 1.3.0 — 2026-10-07

发布平台公共位置维度，并使机构画像使用稳定的平台位置 ID。

### 新增表

- `ads_location`：COUNTRY → PROVINCE → CITY → DISTRICT 公共位置层级。
- `ads_location_external_id`：ISO、ROR subdivision、GeoNames 及未来区划来源到平台位置 ID 的
  持久 bridge。

### 机构画像调整

- 增加 `location_id`、国家/省/市/区四级平台位置 ID。
- `region_name` 改为语义明确的 `province_name`，并增加 `district_name`。
- 增加位置解析状态、方法、置信度、位置质量与 release 字段。
- 为国家、省、市、区位置 ID 增加过滤索引。
- 区级字段当前为空；未来独立区划数据必须先进入公共位置维表，再关联机构画像。

### 数据发布

- 正式来源固定为 Iceberg `location_v1_1_20261007`。
- 发布 22,213 个位置和 22,213 个外部 ID 映射。
- `ads_institution_profile` 迁移前为 0 行，因此字段改名和新增没有业务数据转换。
- 迁移脚本：`sql/doris/ads_schema_1_3_0_location.sql`。
- 核验报告：`reports/talent_ads/ads_schema_1_3_0_location_verification_20261007.md`。

## 1.2.0 — 2026-10-07

根据机构产品口径精简机构画像并重构机构学科画像。

### 结构变化

- 从 `ads_institution_profile` 删除 `h_index`；机构主画像不发布机构 H 指数。
- `ads_institution_discipline_profile` 的粒度由
  `institution_id, discipline_type, discipline_id` 改为 `institution_id, topic_id`。
- 删除 `discipline_type`、`discipline_id`、`parent_discipline_id` 及通用名称字段。
- 每条 Topic 记录直接增加 Field、Subfield、Topic 的 ID、中文名和英文名。
- 增加 `project_count`，表示该机构在该 Topic 下关联的去重科研项目数；项目对应 DWD Grant。
- `discipline_rank` 改为 `topic_rank`。
- 删除 `ads_institution_collaboration`，当前版本不提供独立机构合作画像表。

### 数据影响与执行状态

- 变更前 `ads_institution_profile`、`ads_institution_discipline_profile`、
  `ads_institution_collaboration` 均为 0 行。
- 旧学科表已删除并按新 Topic 粒度重建，没有业务数据需要转换。
- 机构合作表已从 Doris 删除；该表迁移前为 0 行，无业务数据可恢复。
- 迁移脚本：`sql/doris/ads_schema_1_2_0_institution_refinement.sql`。
- 核验报告：`reports/talent_ads/ads_schema_1_2_0_institution_verification_20261007.md`。

## 1.1.0 — 2026-10-07

新增机构 ADS 服务结构，并统一人才 ADS 与机构 ADS 的机构类型编码。

### 新增表

- `ads_institution_type`：机构类型维表，初始化 8 个稳定英文类型代码。
- `ads_institution_profile`：机构主画像。
- `ads_institution_discipline_profile`：机构 Domain/Field/Subfield/Topic 画像。
- `ads_institution_yearly_metrics`：机构年度指标。
- `ads_institution_collaboration`：机构间有向合作画像。

### 审核修正

- 将原机构草案中的 `works_count`、`works_share`、`international_works_count`、
  `open_access_works_count`、`collaborative_works_count` 和 `avg_citations_per_work`
  统一改为 `paper_*` 命名；DWD `work` 只保留在上游边界。
- 所有新表增加 `data_version`、`update_time`，并使用 `data_version` 作为 Doris Sequence 列。
- 移除业务表的 `ON UPDATE CURRENT_TIMESTAMP`，避免数据库时间绕过发布批次版本。
- 未计算计数改为可空，维持 `NULL=未知/未计算，0=确认没有` 的统一约定。
- 单 BE 基线统一为 4 桶（低基数类型维表为 1 桶）、ZSTD、存储格式 V2、倒排索引 V3。
- ARRAY 别名索引改为成员过滤，不对数组错误配置全文 parser。

### 机构类型兼容性

- `ads_talent_experience.institution_type TINYINT` 改为
  `institution_type_id VARCHAR(32)`。
- `ads_talent_institution_cooperation.institution_type TINYINT` 改为
  `institution_type_id VARCHAR(32) NOT NULL DEFAULT 'other'`。
- 企业筛选由 `institution_type=2` 改为 `institution_type_id='company'`。
- 两张人才关系表迁移前均为 0 行，因此类型列调整没有转换或丢失业务数据。

### 执行状态

- 5 张机构表已在 `gkx_technology_analysis_dev` 创建。
- `ads_institution_type` 已写入 8 条初始化记录；其余 4 张表仅建结构，尚未写入业务数据。
- 建表文件：`sql/doris/institution_ads_doris_4_1.sql`。
- 人才机构类型迁移：`sql/doris/ads_schema_1_1_0_institution_alignment.sql`。
- 核验报告：`reports/talent_ads/ads_schema_1_1_0_institution_verification_20261007.md`。

## 1.0.0 — 2026-10-07

首个正式受治理的 Doris ADS Schema，从此前未版本化的 Talent ADS DDL 收敛而来。

### 主体命名

- 明确 `paper` 是论文，对应上游 DWD `work`；ADS 不再暴露 `work_id` 字段。
- 明确 `project` 是科研项目，对应上游 DWD `grant`。
- 明确 `institution` 统一承载科研机构、大学、科研院所、企业、医院和政府机构。
- 取消 `enterprise` 独立主体；企业通过 `institution_type=2` 表示。

### 不兼容字段与表名变更

| 旧名称 | 新名称/处理 |
|---|---|
| `ads_talent_research_achievement.work_id` | `paper_id` |
| `ads_talent_patent_cited_paper.work_id` | `paper_id`；UNIQUE KEY 同步变为 `talent_id, patent_id, paper_id` |
| `ads_talent_enterprise_cooperation` | `ads_talent_institution_cooperation` |
| `enterprise_id` | `institution_id` |
| — | 新增 `institution_type TINYINT NOT NULL DEFAULT 9` |
| `ads_talent_profile.current_enterprise_ids` | 删除；统一使用 `current_institution_ids` 与机构类型 |
| `enterprise_cooperation_project_count` | `institution_cooperation_project_count` |
| `co_enterprise_index` | `institution_cooperation_index` |
| `co_enterprise_index_version` | `institution_cooperation_index_version` |
| `co_enterprise_index_annotation` | `institution_cooperation_index_annotation` |
| `ads_talent_yearly_metrics.enterprise_cooperation_count` | `institution_cooperation_count` |

### ID 兼容性

- 字段改名不改变 ID 值，不重建 identity bridge。
- 历史论文平台 ID 的 `wrk_` 前缀继续有效；它是持久 ID 值，不代表 ADS 字段仍使用 `work` 命名。
- OpenAlex、Google Patents 及未来来源 ID 仍通过独立 bridge 映射到平台 ID。

### 在线迁移与数据影响

- 迁移前 `ads_talent_enterprise_cooperation` 为 0 行。
- `current_enterprise_ids` 非空数组为 0 行；其余被改名的 enterprise 指标非 NULL 行为 0。
- 两个 `work_id` 列采用 Doris `RENAME COLUMN`，已发布数据原位保留。
- 删除的 `current_enterprise_ids` 在 Doris 中没有业务值可恢复；旧字段定义可从 Git 历史和本版本说明追溯。
- 迁移脚本：
  [`sql/doris/talent_ads_schema_1_0_0_migration.sql`](sql/doris/talent_ads_schema_1_0_0_migration.sql)。
