# 回忆录重要数据结构、来源、展示与编辑指南

## 文档定位

本文基于当前仓库中的数据库模型、API schema、领域服务和小程序页面，回答四个问题：

1. 回忆录目前有哪些重要数据结构；
2. 这些数据从哪里来，经过怎样的流转；
3. 这些数据在产品中怎样使用和展示；
4. 用户修改不同数据时，应该修改哪一层，以及会影响什么。

本文描述的是当前实现，不是脱离代码的目标模型。更上层的不变量以主架构文档为准：

本次核对基线为 `7f545793`，重点覆盖分享、回执、编辑同步和导出。

- `MEMOIR_INTERVIEW_AND_BOOK_ARCHITECTURE.md`：事实来源、素材归属、主题讲述、成书、缓存和请求边界；
- `MEMOIR_VOICE_CHAT_ARCHITECTURE.md`：实时录音、ASR、对话和 TTS；

主要实现入口：

- 数据库模型：`backend/app/models/memoir.py`、`backend/app/models/memoir_narrative/`
- API schema：`backend/app/schemas/` 下的 `memoir_*.py`
- 素材与小节：`backend/app/services/memoir/material_organization.py`、`sections.py`
- 章节与正文：`backend/app/services/memoir/book_plan_write_workflow.py`、`chapter_generation.py`
- 全书组装：`backend/app/services/memoir/narrative/book_output_assembly.py`
- 小程序页面：`miniprogram/pages/transcripts/`、`transcript-detail/`、`book/`、`chapter-workspace/`、`book-reader/`

---

## 一、先建立一个统一心智模型

### 1.1 主数据链

```mermaid
flowchart LR
    Project["Project<br/>一本回忆录项目"]
    Session["VoiceSession<br/>一次访谈"]
    Audio["AudioFile<br/>原始录音"]
    Message["ChatMessage<br/>对话消息"]
    Material["VoiceUtterance<br/>一条素材"]
    Transcript["TranscriptVersion<br/>文字版本"]
    Link["SectionMaterial<br/>素材当前位置"]
    Section["Section<br/>小节/叙事单元"]
    Chapter["BookPlanChapter<br/>章节"]
    Draft["ChapterDraftVersion<br/>章节正文版本"]
    Output["BookOutputVersion<br/>全书版本"]

    Project --> Session
    Session --> Message
    Session --> Material
    Audio --> Material
    Message --> Material
    Material --> Transcript
    Material --> Link
    Transcript --> Link
    Link --> Section
    Section --> Chapter
    Chapter --> Draft
    Draft --> Output
```

最重要的理解是：

- `VoiceUtterance` 是规范的“素材”实体；
- `SectionMaterial` 不是第二份素材，而是素材当前归属、顺序和采用文字版本的关系；
- `Section` 是小节，也是最小的可独立理解的叙事单元；
- `BookPlanChapter` 是目录里的章节；
- `ChapterDraftVersion` 是根据小节和素材生成、人工修改后的正文；
- `BookOutputVersion` 是把可读章节正文组装成的全书快照，章节确认是独立的用户操作。

### 1.2 四层数据，不要混在一起

| 层级 | 代表数据 | 回答的问题 | 是否是事实来源 |
| --- | --- | --- | --- |
| 原始资产与事实层 | AudioFile、VoiceUtterance、TranscriptVersion | 用户当时说了什么，有什么原始证据 | 是 |
| 结构组织层 | SectionMaterial、Section、BookPlanChapter | 这段讲述放在哪里，以什么顺序成书 | 否，但它是当前结构真相 |
| 编辑正文层 | ChapterDraft、ChapterDraftVersion | 这些素材如何整理成可读正文 | 否 |
| 出版输出层 | BookOutput、BookOutputVersion、Manuscript、ImagePlacement | 如何形成一本可阅读、朗读、导出的书 | 否 |

另有两类辅助数据：

- 语义审阅数据：SectionDigest、ChapterDigest、BookReview、CompletionIssue；
- 运行与展示数据：EditingJob、AutomationEvent、项目快照、客户端缓存。

### 1.3 当前真相的唯一归属

| 概念 | 当前真相 |
| --- | --- |
| 原始录音 | `audio_files` |
| 一次完整讲述/回答 | `memoir_voice_utterances` |
| 识别原文、自动校正、人工修改历史 | `memoir_transcript_versions` |
| 当前用于展示和成书的素材文字 | 素材当前 `transcript_edited`，并由 `SectionMaterial.transcript_version_id` 锁定入书版本 |
| 素材当前在哪个小节 | `memoir_section_materials` |
| 小节当前在哪一章、顺序和收录状态 | `memoir_sections` |
| 当前章节规划 | `memoir_book_plans` + `memoir_book_plan_chapters` |
| 当前章节正文 | 该章最新 `memoir_book_chapter_draft_versions` |
| 当前全书 | 最新 `memoir_book_output_versions` |

特别注意：API 中的章节 `source_refs` 是为了展示和兼容生成的读模型。它当前是从 Chapter → Section → SectionMaterial → VoiceUtterance 反向计算出来的，不是一套独立持久化的素材归章真相。

---

## 二、项目与访谈上下文

### 2.1 Project：一本回忆录的根

物理表：`projects`

重要字段：

| 字段 | 作用 |
| --- | --- |
| `id` | 项目边界，所有回忆录业务数据都应能回到它 |
| `user_id` | 所有权与跨用户隔离 |
| `type` | 当前产品类型，回忆录项目应为 memoir |
| `title` | 用户设置的回忆录名称，也是当前书名的唯一真相 |
| `description` | 项目级介绍信息 |
| `metadata_json` | 方言、AI 模型偏好等非核心扩展信息 |
| `memoir_data_revision` | 迁移前的项目版本基线；新变更读取追加式 revision event |

来源：

- 用户创建回忆录项目；
- 用户编辑项目名称、介绍或回忆录人物资料。

用途与展示：

- 首页、书稿、讲述记录等页面的作用域；
- 首页、封面、阅读和导出逐字使用当前 `Project.title`，不能自动润色、补词或用副标题替换；
- 服务端聚合快照和客户端缓存的作用域；
- 权限校验和项目删除的根边界。

讲述人资料的自动采集由 `narrator_profile` 负责。每条讲述消息在 `metadata_json.profile_reading`
保存类型化提取结果（`schema_version: 1`、`transcript_version_id`、`output`）；项目资料的
`inferred_from` 仍只表示当前采用的来源，不代表全部证据。撤回该来源时，按录音先后恢复其他仍存在、
且提取版本与当前转写一致的来源；两段重复确认可以相互支撑，所有支持撤回后才清空，称呼对应的自动书名同步更新。
手工保存的资料和自定义书名继续受保护。旧数据没有提取记录，或用字更正使记录过期时，仅在撤回需要恢复证据时
复用同一提取逻辑补读：围绕待恢复字段按录音时间倒序查找，字段已有足够证据即停止，不再补读更早的无关片段。
缺少当前版本的提取结果表示“待补读”，只有完成所需查找仍无支持时才清空；补读期间版本改变则保留资料和书名，
通过现有任务的续跑机制继续处理，不占用模型失败重试次数。每次模型调用后在锁内重新核对字段所有权和证据版本，
最终选择与资料写入处于同一事务。成功提取逐条保存并在续跑时复用；模型调用失败仍沿用原有重试，不先清空资料。
该服务端记录保存在已有 JSON
列内，不改变客户端资料字段或持久化缓存结构，无数据库结构迁移，也不在部署时批量重读历史录音。

编辑原则：

- 项目资料可以修改；
- `memoir_data_revision` 是迁移前的版本基线；当前服务端通过
  `memoir_project_revision_events` 为每个发生业务可见变更的事务追加一个单调版本，
  不再回写 `projects` 行；
- `memoir_editing_jobs` 的领取、心跳、进度和结束状态不属于内容版本，不能推进内容 revision；
- `metadata_json` 只能承载扩展配置，不能替代素材、小节、章节等核心模型。

事务与加锁约束：

- 后台任务遵循“读取快照 → 提交并释放事务 → 调用外部模型 → 按稳定顺序加行锁并复核 → 短事务写回”；
- 禁止在持有数据库写锁时等待 LLM、ASR、Embedding、图片生成或其他网络调用；
- 同一事务锁多条素材时按稳定 ID 顺序获取；修改讲述文字时先锁
  `memoir_voice_utterances`，再锁对应 `memoir_chat_messages`；
- 任务表只承担调度和租约，不得通过触发器把任务心跳变成项目级内容锁。

### 2.2 VoiceSession：一次访谈

物理表：`memoir_voice_sessions`

一条 VoiceSession 表示一次从开始到结束的访谈，而不是一条素材。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `status` | `created / listening / speaking / stopped / failed` |
| `guidance_mode` | 兼容存储值：新普通 AI 访谈保存 `guided_interview`；历史 AI 的 `free_narration` 保留原值并使用相同 AI 行为，真人访谈仍保存 `free_narration`。产品方式由 `interview_type` 与 `session_goal` 判定 |
| `interview_type` | `ai_interview / human_interview` |
| `session_goal` | `open_narration / book_completion`，表示本次业务目标 |
| `current_completion_issue_id` | 成书补讲时绑定的唯一当前问题 |
| `anchor_framework_item_id` | 从话题地图发起主题讲述时的锚点 |
| `current_guidance_module` | 当前引导模块 |
| `provider`、`input_format` | 语音 provider 和音频输入信息 |
| `started_at`、`stopped_at` | 会话生命周期 |

来源：

- 用户从自由讲述、话题地图或章节补全入口开始一次语音访谈。

用途与展示：

- 恢复一次未完成的访谈；
- 判断素材来自 AI 访谈还是人工采访；
- 区分普通讲述和为某个成书问题补讲；
- 在讲述记录中展示访谈时间、模式和上下文。

可编辑性：

- 生命周期由语音状态机维护；
- 用户可以停止会话；
- 会话目标、当前问题和话题锚点不应在会话进行中被随意改写。

### 2.3 ChatMessage：访谈里的对话消息

物理表：`memoir_chat_messages`

重要字段：

| 字段 | 作用 |
| --- | --- |
| `role` | `user / assistant / interviewer / system` |
| `content_text` | 当前消息文字 |
| `content_status` | `partial / final / corrected` |
| `audio_file_id` | 消息关联语音 |
| `transcript_version_id` | 当前消息对应的文字版本 |
| `parent_message_id` | 回答所对应的问题 |
| `guidance_intent` | AI 追问或引导意图 |
| `turn_index` | 会话内顺序 |

它解决“这段话在对话中扮演什么角色”。素材本身仍由 VoiceUtterance 表示。

当前还支持访谈整理：

- 修改采访者问题文字；
- 调整回答属于哪个问题；
- 将误判为问题的消息改回回答；
- 保留这些修正的来源与时间。

---

## 三、素材：VoiceUtterance 及其证据链

### 3.1 VoiceUtterance 是什么

物理表：`memoir_voice_utterances`

产品名称建议统一使用“讲述素材”或“讲述记录”。代码中的 canonical Material 就是 VoiceUtterance。

一条 VoiceUtterance 表示一次完整的用户讲述或回答。系统不在这一层把一句回答拆成多个事实卡片，也不允许把同一条素材复制到多个小节。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `id` | 素材 ID，也是正文 allowlist 使用的 material ID |
| `voice_session_id` | 来自哪一次访谈 |
| `chat_message_id` | 对话中的对应消息 |
| `audio_file_id` | 原始音频 |
| `transcript_raw` | 首次 ASR 原文 |
| `transcript_edited` | 当前校正或人工编辑文字；为空时回退 raw |
| `start_ms`、`end_ms` | 素材在音频中的时间范围 |
| `provider` | ASR 来源 |
| `provider_payload_json` | provider 原始或诊断 payload |
| `framework_item_id` | 与话题地图项的直接访谈锚点 |
| `completion_issue_id` | 这条回答是否来自成书补讲 |
| `created_at` | 讲述产生时间 |

### 3.2 素材是怎么来的

标准实时链路：

```mermaid
sequenceDiagram
    participant U as 用户
    participant MP as 小程序
    participant ASR as Streaming ASR
    participant API as 后端
    participant DB as 数据库

    U->>MP: 说一段完整内容
    MP->>ASR: 连续发送录音帧
    ASR-->>MP: partial（只用于实时显示）
    ASR-->>API: final
    API->>DB: 保存 AudioFile
    API->>DB: 创建 ASR_RAW TranscriptVersion
    API->>DB: 创建 final ChatMessage
    API->>DB: 创建 VoiceUtterance
    API->>DB: 绑定话题项或 CompletionIssue
    API->>DB: 提交校正/素材整理任务
```

只有 provider final 或明确的恢复结果才创建正式素材。ASR partial 不作为事实落库。

当前还有以下来源：

- 未 final 但音频已保存：先创建只有音频、无文字的 VoiceUtterance，讲述记录页显示“等待转写”，用户可显式恢复；
- 人工采访模式：采访者和叙述者的语音都可落库，通过 ChatMessage role 区分；只有叙述者回答进入成书素材链；
- 问题误判修复：将采访者问题转换为回答后，现有 utterance 会重新作为叙述者素材进入整理；
- 成书补讲：仍创建普通 VoiceUtterance，只是额外绑定 `completion_issue_id`；
- 离线加强识别：不会创建第二条素材，而是为同一素材增加新的文字版本。

### 3.3 AudioFile：原始音频资产

物理表：`audio_files`

重要字段包括文件路径、MIME、字节数、时长和所有者。

用途：

- 讲述原音播放；
- ASR 失败后的显式恢复；
- 转写校对证据；
- 分享视频和音频时间对齐；
- 未来从正文回溯原始口述。

编辑原则：

- 原始音频不能因修改成书文字而覆盖；
- 删除素材是单独的破坏性动作，不应通过“隐藏”或“修改文字”间接删除音频证据；
- 所有音频访问必须校验用户和项目作用域。

### 3.4 TranscriptVersion：文字版本历史

物理表：`memoir_transcript_versions`

版本类型：

| `version_type` | 含义 | 常见创建者 |
| --- | --- | --- |
| `asr_raw` | provider 原始识别 | ASR |
| `dialect_corrected` | 方言、口语和识别错误校正 | AI / 系统 |
| `user_edited` | 用户人工或语音指令确认后的修改 | 用户 |
| `final` | 明确发布的最终版本能力 | 系统/用户，当前主流程较少直接依赖 |

重要字段：

| 字段 | 作用 |
| --- | --- |
| `source_artifact_id` | 指向 VoiceUtterance |
| `content` | 该版本完整文字 |
| `provider`、`confidence` | 版本来源与置信度 |
| `created_by` | `asr / ai / user / system` |
| `created_at` | 版本时间 |

当前使用规则：

- 列表和详情优先显示 `transcript_edited`，没有则显示 `transcript_raw`；
- 素材已经归入小节后，`SectionMaterial.transcript_version_id` 记录正文实际采用的文字版本；
- 用户编辑素材文字时会创建新 TranscriptVersion，并同步素材、小节引用和相关章节失效状态；
- 原始 `transcript_raw` 和原始录音不被覆盖。

### 3.5 TranscriptAlignment：文本与音频时间对齐

物理表：`memoir_transcript_alignments`

它保存文字 hash、对齐策略、置信度、音频总时长和分段位置，用于：

- 选取讲述文字时定位音频区间；
- 字幕高亮；
- 生成分享视频；
- 将正文来源回溯到具体音频片段。

它是可重新生成的技术派生数据，不是新的事实来源。

### 3.6 RetrievalEntry：素材的检索投影

物理表 `memoir_retrieval_entries` 是可重建的检索投影，不是新的事实来源。每条叙述者素材始终有一条 `source_text` 投影：优先索引校正或人工编辑文字，否则索引 ASR 原文；后台另用 DeepSeek Pro 从同一段文字生成零个或多个 `semantic_unit` 投影。语义单元不限制数量，不使用最近对话上下文，空结果表示原文之外不需要额外入口。两类投影都通过项目、会话、素材、文字版本和音频外键回到同一证据链。

该投影保存 512 维向量并维护使用 Jieba 分词的 BM25 索引。向量召回在项目范围内执行精确余弦距离排序；当前数据规模不建立 HNSW 近似索引。原文索引成功后才排入独立语义索引任务，因此 LLM 失败不会阻塞原文索引。文字校正或人工编辑后，旧语义投影立即失效，新任务按素材、文字版本和文字 hash 幂等重建；过期任务不能覆盖较新的文字。LLM 的决定、模型、耗时和用量记录在对应后台任务结果中。

历史数据默认只统计、不自动触发有成本的 LLM 调用。`scripts/backfill_memoir_retrieval_semantics.py` 不带参数时只返回符合条件的数量，只有显式传入 `--enqueue` 才会排入回填任务。

实时查询侧不再调用额外 LLM。系统直接把当前讲述原文作为唯一 Query，通过本地 embedding 和 PostgreSQL Vector/BM25/RRF 召回最多 6 个历史素材候选；长讲述先按自然句切块，再由本地 embedding 选出与本轮最相关的原文片段。按融合顺序、总计不超过 4000 字的候选原文直接进入原本就要调用的下一句追问 LLM，由该模型同时判断候选是否相关并生成回应。不相关候选必须忽略，不注入索引文字、LLM 改写摘要或内部检索信息。

物理表 `memoir_memory_activation_traces` 保存每次激活的完整调试轨迹，包括当前原文 Query、Vector/BM25 命中、RRF 候选、实际送入下一句追问 LLM 的原文以及失败诊断，但不保存向量本身。重复生成同一条用户消息的回应时复用已成功或已跳过的轨迹，避免重复本地检索。调试 API 的列表只返回摘要，单条详情才返回完整 trace。由于不再单独调用选择模型，日志只表达哪些候选被送入最终提示词，不声称最终回答一定使用了某条候选。

新会话如果从话题地图选择了已有方向，当前会话不足 8 条时，按最多 8 条和总计 4000 字的窗口补入同一项目最近一次同话题会话；当前会话内容优先，历史会话单独标注为承接材料。没有话题锚点时不直接带入跨会话对话，跨会话事实仍通过上述检索和激活流程进入下一问。

### 3.7 素材当前如何展示

当前小程序已有两个主要层级。

讲述记录页 `miniprogram/pages/transcripts/`：

- 按时间展示素材卡片；
- 显示摘要标题、摘要预览、访谈时间和成书收录状态；
- 支持文本搜索和语音搜索；
- 可筛选、分页；
- 对只有音频没有文字的素材显示恢复转写入口。

讲述详情页 `miniprogram/pages/transcript-detail/`：

- 播放讲述原音；
- 显示“成书文字”和“原始讲述”；
- 显示当时回答的问题及问题音频；
- 显示当前章节和小节位置；
- 显示离线加强识别状态；
- 支持制作带字幕高亮的分享视频；
- 将低频、破坏性操作收在“更多操作”。

推荐保持的素材卡信息优先级：

1. 可读摘要或首段预览；
2. 产生时间与访谈类型；
3. 是否已有文字、是否可播放原音；
4. 当前章节/小节位置；
5. 是否收录入书；
6. 编辑和更多操作。

内部的 provider payload、TranscriptVersion ID、confidence 不应默认暴露给普通用户，可放在诊断或来源详情中。

### 3.8 素材当前如何编辑

当前小程序已支持：

- 手动修改成书文字；
- 在同一编辑模式中切换查看修改前、修改后文字；
- 查看原始讲述作为编辑参考；
- 恢复成书文字为原始讲述；
- 用语音说修改要求，直接生成修改后草稿，再与修改前对比并统一保存；
- 启动离线加强识别；
- 调整素材所在章节和小节；
- 将误判的问题改成回答；
- 删除整条讲述。

素材修改保持轻量，不复用章节或全书修改的“修改思路、候选稿、迭代反馈”任务流程。语音修改和手动修改共同维护一份本地草稿，只有最终保存动作会创建新的文字版本。

编辑影响：

| 操作 | 修改的数据 | 不修改的数据 | 后续影响 |
| --- | --- | --- | --- |
| 修改成书文字 | 新 TranscriptVersion、`transcript_edited`、当前引用版本 | 原始音频、`transcript_raw` | 相关摘要/正文需要重新计算或重新确认 |
| 移动素材 | SectionMaterial 的 `section_id` 和顺序 | VoiceUtterance、录音、文字历史 | 原/目标小节版本增加，相关 Digest 和正文失效 |
| 不收入书 | SectionMaterial `include_in_book` | 原始素材 | 后续生成 allowlist 排除它 |
| 删除素材 | 删除或清理素材及关联结构 | 已生成的旧正文快照不会被偷偷重写 | 相关章节标记需重新确认 |
| 恢复转写 | 给同一 VoiceUtterance 补 ChatMessage 和 TranscriptVersion | 原始音频 | 素材变为可搜索、可整理状态 |

---

## 四、素材归属：SectionMaterial

### 4.1 它为什么是关键关系

物理表：`memoir_section_materials`

SectionMaterial 解决的不是“素材是什么”，而是：

- 这条素材现在属于哪个小节；
- 在小节中的顺序；
- 正文应该采用哪个文字版本；
- 谁做了归类；
- 是否收录进书。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `section_id` | 当前所属小节 |
| `utterance_id` | 原始素材 |
| `transcript_version_id` | 当前成书采用的文字版本 |
| `sort_order` | 小节内顺序 |
| `assigned_by` | `ai / user / system` |
| `assignment_confidence` | AI 归类置信度 |
| `assignment_reason` | 归类理由或来源 |
| `include_in_book` | 这条素材是否参与正文生成 |

数据库保证同一项目的一条 utterance 只有一个 SectionMaterial，因此同一素材不能同时出现在多个小节。

### 4.2 它是怎么来的

有三条主要路径：

1. 生成或确认章节规划时，系统根据章节来源把每条素材放入相应章节的第一个默认小节；
2. 已有确认规划后，新素材校正完成会触发素材整理任务：
   - 放入已有小节；
   - 现有小节都不合适时，放入最相关章节的“待归类素材”；
3. 用户在讲述详情或章节工作台手动移动素材。

章节 API 返回的 `source_refs`、素材详情中的 `included_chapters` 和 `section_assignment` 都是从这条关系计算出来的读模型。

“全部回忆”列表提供“全部 / 已收进 / 尚未整理”筛选：素材关联普通小节即为“已收进”，即使该章、小节或素材不收入书稿；没有归属或仍在系统“待归类素材”小节（`system_role=pending_material_assignment`）的素材属于“尚未整理”。列表接口通过 `organized=true/false` 在服务端完成筛选、计数和分页，省略时返回全部；该筛选独立于书稿收录筛选 `included`。

### 4.3 展示建议

面向用户展示：

- “第几章：章节名”；
- “小节几：小节名”；
- 未归类时明确显示“待归类素材”；
- 是否收入正文；
- 如果是系统低置信度归类，展示“请确认位置”，不要展示浮点 confidence。

面向编辑者或后台可额外展示：

- assigned_by；
- assignment_reason；
- 采用的 TranscriptVersion；
- 归类前后历史。

当前模型只保存当前归属，没有独立的移动历史表。若未来需要审计结构演进，应新增显式事件历史，不要把历史塞进 `metadata_json`。

---

## 五、小节：Section

### 5.1 Section 是什么

物理表：`memoir_sections`

产品中可以称“小节”或“小章节”。本文统一称“小节”。

一个 Section 应能相对独立地被理解，例如一个故事、一个人物片段、一个人生阶段或一段观点。它属于且只属于一个 Chapter。

当前支持的类型：

| `section_type` | 产品含义 | 审阅重点 |
| --- | --- | --- |
| `event` | 具体事件 | 背景、发展、转折、影响 |
| `life_fragment` | 生活片段 | 场景、感受、片段自身完整性 |
| `person_portrait` | 人物描写 | 关系、特点、为何重要 |
| `life_stage_summary` | 人生阶段概述 | 主要变化、代表经历、回看 |
| `viewpoint_reflection` | 观点与反思 | 观点来源、表达、经历联系 |

重要字段：

| 字段 | 作用 |
| --- | --- |
| `chapter_id` | 所属章节 |
| `title` | 小节标题 |
| `section_type` | 叙事类型 |
| `sort_order` | 章内顺序 |
| `status` | `active / archived` |
| `include_in_book` | 整个小节是否参与成书 |
| `version` | 结构并发控制和派生结果失效依据 |
| `metadata_json` | 系统角色、生成来源等扩展信息 |

### 5.2 小节是怎么来的

当前有三种来源：

- 生成、保存或确认章节规划：每章至少创建一个默认小节，初始标题通常等于章节标题；
- 章节工作台“重新整理小节分组”：AI 基于本章全部素材重新生成整套小节；
- 后端结构 API：用户或管理端显式创建、拆分小节。

重新生成小节分组时：

- 服务端校验用户看到的 Section version，防止覆盖并发修改；
- LLM 调用完成后再次校验素材和版本；
- 在事务内替换该章旧小节结构；
- 无法可靠归类的素材进入一个特殊的“待归类素材”小节；
- 该特殊小节 `include_in_book = false`，并通过 `metadata_json.system_role` 标记，不能直接生成正文。

### 5.3 小节如何使用

Section 同时服务于：

- 组织素材和控制素材顺序；
- 生成 SectionDigest；
- 生成章节正文时划定每个小节独立的 Material allowlist；
- 在章节工作台按小节展示素材；
- 在章节正文中保存分小节内容；
- 在全书目录和阅读页展示二级目录。

正文生成时，每个小节只能使用自己的素材。其他小节正文不会被当作事实输入，避免跨小节重复和派生正文污染事实。
为保证相邻小节自然衔接，生成下一小节时会把较短的上一小节正文作为衔接参考；上一小节较长时只传其现有摘要、重点和人物/地点/事件等关键要素。该参考只用于衔接和去重，不能成为下一小节新增事实的来源。

### 5.4 小节当前如何展示

章节工作台当前分成两个不同区域：

1. “素材分组”：展示 Section 结构和每个 Section 下的原始讲述；
2. “本章正文”：展示 `ChapterDraftVersion.section_snapshot_json` 中的小节正文。

这两个区域看起来都叫“小节”，但含义不同：

- 前者是结构层 Section；
- 后者是某次正文版本里的 Section 快照。

推荐 Section 卡片展示：

- 小节序号、标题、类型；
- 素材条数与收录条数；
- 一至两条素材预览；
- 是否待用户归类；
- 是否收入书稿；
- 当前正文状态：未生成、需更新、可阅读、已确认。

### 5.5 小节当前如何编辑

当前小程序已支持：

- 对一章重新生成整套小节分组；
- 把“待归类素材”移动到目标小节；
- 在讲述详情中把任意素材移动到已有小节；
- 对已经生成的小节正文进行手动编辑；
- 用文字或语音指令让 AI 只修改当前小节正文。

后端 API 已支持、但当前小程序没有完整暴露为常规交互：

- 新建小节；
- 修改小节标题、类型、状态和 `include_in_book`；
- 小节排序；
- 合并小节；
- 拆分小节；
- 批量分配素材。

需要明确区分两类编辑：

| 用户意图 | 应修改的层 |
| --- | --- |
| “这段话应该放到另一个故事里” | SectionMaterial |
| “这两个故事其实是一个” | Section 合并 |
| “这个小节标题不合适” | Section.title |
| “这个小节不要收入书” | Section.include_in_book |
| “这段正文写得不够自然” | ChapterDraftVersion 的该小节 content |
| “原话识别错了” | TranscriptVersion / VoiceUtterance |

不要通过修改正文来掩盖素材归类错误，也不要通过修改素材原文来实现文章润色。

---

## 六、章节规划与章节：BookPlan / BookPlanChapter

### 6.1 BookPlan

物理表：`memoir_book_plans`

一个项目当前只允许一个 BookPlan。它表示“这本书准备怎样分章”。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `title` | 章节规划/目录名称 |
| `status` | `draft / confirmed` |
| `created_by` | `ai / user / system` |
| `model` | AI 规划使用的模型 |
| `prompt_snapshot` | 当时规划 prompt，供审计和复现 |
| `metadata_json` | 输入素材数、确认来源等 |

### 6.2 BookPlanChapter

物理表：`memoir_book_plan_chapters`

重要字段：

| 字段 | 作用 |
| --- | --- |
| `plan_id` | 所属规划 |
| `project_id` | 权限和跨项目约束 |
| `title` | 章节标题 |
| `sort_order` | 全书顺序 |
| `include_in_book` | 是否进入最终全书 |
| `metadata_json` | 结构修改、来源变化等扩展状态 |

Chapter 自身不保存正文，也不直接保存规范的 source_refs。它通过 Section 获得素材，通过 ChapterDraft 获得正文。

### 6.3 章节是怎么来的

初次生成：

1. 收集当前项目中可用的叙述者素材；
2. 为每条素材构造带 utterance、message、audio、time range 和文字的 SourceSegment；
3. LLM 只基于这些素材返回章节标题和 source index；
4. 服务端校验来源必须属于当前项目、每章至少有一条来源；
5. 保存 draft BookPlan，并把来源同步到每章的默认 Section 和 SectionMaterial；
6. 用户调整并确认后，保存 confirmed plan；
7. 确认时再次通过 `sync_materials_to_chapters` 将最终章节来源同步到唯一的 SectionMaterial 归属表。

`sync_materials_to_chapters` 按实际成员差异同步：已在目标章中的素材保留原小节、顺序、转写版本与归属标记，只移动跨章或新增的关联；移除仅限输入范围内明确不再收录的已收录素材，不将未列出的排除素材当成待删除关联。删除有素材的章节或按讲述拆章不能摊平无关章节的小节，也不能丢掉其排除状态。

新增或跨章移动的素材只进入 active 且收录的小节；目标章没有这样的容器时，在现有排序末尾新建有效小节。归档或未收录的小节及其中旧素材保持原状态，不为安置新内容而重新收录旧内容。没有成员变化时不新建空小节。

确认后新增素材：

- 校正完成后提交 `organize_material` 任务；
- AI 判断素材应放入哪个已有小节；现有小节都不合适时，放入最相关章节的“待归类素材”，由用户确认归属；
- 相关章节记录“有新素材/有补讲素材待更新”，已有正文不会静默改写。

### 6.4 章节当前如何展示

书稿页 `miniprogram/pages/book/`：

- 没有目录时提示“讲述后会自动整理成书”，也可点“继续整理已有讲述”；
- 旧目录尚待启用时，点“继续整理成书”保留已有目录并整理正文；
- 确认后展示每章成稿状态、来源变化和主要操作；
- 首页书卡进入书稿，可在这里打开章节工作区、书稿建议、阅读和导出。首页待确认提示及以书稿补充为默认方式的讲述入口也可直接进入问题处理流程。
- 全书生成后优先进入专用阅读页；文件导出和成书设置进入同一个输出中心。

全书补全页 `miniprogram/pages/book-completion/`：

- 每章展示一个读模型状态：
  - `not_started`
  - `preparing`
  - `needs_input`
  - `draft_ready`
  - `confirmed`
  - `failed`
- 每章只给出一个当前下一步。

章节工作台 `miniprogram/pages/chapter-workspace/`：

- 同时展示素材分组、待归类素材、当前补全问题和章节正文；
- 是结构整理和正文编辑的主要工作区。

### 6.5 章节当前如何编辑

当前小程序已支持：

- 修改章节标题；
- 让 AI 基于本章全部来源重新起名；
- 上移、下移章节；
- 合并章节；
- 通过首页语音编辑合并整章，保留原有小节及素材归属；
- 选择部分素材拆出新章节；
- 通过语音选择已有的完整小节拆出新章节，预览自动建议的章名后点按钮确认；
- 把同一章拆成三章或更多章时，语音编辑复用多个 `split_chapter` 操作，分别确认每组的新章名与内容；分组不能重叠、不能混用小节和讲述选择，原章至少保留一条当前收录的讲述，整批修改在同一事务中完成；
- 通过首页语音编辑将完整小节合并到已有小节，可跨章节；确认页列出来源和目标，来源章确实没有任何小节时一并移除，未收录小节仍会保留；原始讲述、音频和文字版本不复制、不改写；
- 删除章节但保留讲述；
- 设置章节是否收入本书；
- 重新规划整本书；
- 确认章节规划。

后端结构命令类型当前包括：

- `rename_chapter`
- `move_chapter`
- `merge_chapters`
- `split_chapter`
- `delete_chapter`
- `set_chapter_book_inclusion`

结构编辑的基本规则：

- 删除章节不等于删除原始素材；
- 合并、拆分、移动后，规范变化应落在 Chapter / Section / SectionMaterial；
- 将完整小节拆出时保留原 Section 的身份、标题和素材归属，只调整章节归属与小节顺序；
- 自动整体目录检查可以按整条讲述拆小节，复用手动拆节的事务内核心；原小节保留剩余素材，新小节移动既有 SectionMaterial，不重建关联、不改写原始讲述或转写版本；
- 人工章名/小节名按身份和标题保护，人工素材归属按原小节及章节保护；这些标记不再冻结所属整章。人工正文、确认稿、进行中的补访和章节分享等关联继续沿用现有完整保护。图片随完整来源素材组迁移，不冻结整章；来源分散到不同章或不再完整收录时解除入书关联，保留图片素材；
- 已有章节正文需要标记为待更新或重新确认；
- 已有全书输出需要标记 stale，而不是原地偷偷改写；
- 至少保留一个收入本书的章节。

### 6.6 首页全局语音编辑

语音编辑应用及撤销先锁目录和章，再按 ID 锁讲述记录，之后才锁小节及素材关联，与目录整理和转写更新的讲述→关联顺序一致。资料展示仍按原有讲述时间排序，锁定顺序不改变界面或模型收到的资料顺序。

首页语音编辑只负责“听懂、定位、预览”，执行一律复用已有服务，不建立平行写入路径。
一次请求由模型输出类型化操作；后端校验引用、组合与签名后生成预览，用户逐项勾选后才执行。

| 操作族 | 操作 | 复用的执行入口 | 可撤销 |
| --- | --- | --- | --- |
| 结构 | 删除章/节/讲述、拆章、合并整章、合并小节、重新整理/合并小节 | 结构命令、小节服务、小节重排任务 | 否 |
| 结构 | 章、节改名，`move_chapter`，`set_chapter_book_inclusion` | 结构命令、`update_section` | 是 |
| 用字更正 | `correct_term` | 见下文确定性替换 | 是 |
| 资料 | `update_book_title`、`update_narrator_profile` | 回忆录资料更新（同步书名） | 是 |
| 引导 | `navigation` | 打开小节修改、章节、书籍信息、资料或讲述记录页面 | — |

- `merge_chapters` 的 `target_ref` 引用来源章，`target_chapter_ref` 引用保留章；复用结构命令，将来源章全部小节按原顺序接到目标章末尾，再移除来源章及其章节草稿。保留小节身份、标题、素材关联、转写版本、归档与收录状态，不把素材压入首节。确认页展示来源、目标和小节；书稿失效后重新整理。多个来源章可分别勾选并入同一目标章，禁止连环合章或同时修改受影响章节；确认前校验两章的结构、素材与来源章草稿仍与预览一致。仅声明 `supports_extended_edits` 的客户端开放。
- 无法执行时返回 `unsupported_intent` 分类（用于统计）和可选 `navigation`，小程序显示对应入口按钮；
  需要模型改写正文（“这段写短点”）时导航到已有小节修改工作台，原话在页面内存中交接并预填为修改意见（不放进 URL），
  由用户在原流程发送和确认。
- 新操作仅在请求声明 `supports_extended_edits` 时开放；旧客户端继续只收到原有 9 种操作。
  新客户端按预览原样回传操作字段，后续新增字段不需要客户端逐项适配。

**用字更正 `correct_term`。** 模型只给出要替换的完整词（如“于大姐”→“余大姐”），至少两个字，
后端按精确子串匹配执行，不调用模型改写，从不做单字全局替换。同一批多组替换的原词不得互相包含，新词不得包含任何原词；
用字更正单独成批，不与其他操作混合确认。
预览按位置列出命中数量和对照片段。执行位置与规则：

- 回忆录名称、讲述人姓名、章节和小节标题：沿用资料更新、改名命令与 `update_section`；
- 讲述：新增 `user_edited` 文字版本，保留原始识别；只同步素材归属、对话消息、检索索引和人物识别结果中的同一写法，
  不重新排队整理、话题匹配或资料提取；
- 章节正文：为每章最新版本生成一个新版本，只替换精确命中的词，沿用原版本的作者、人工小节标记和版本时间
  （`created_at` 不变，“草稿之后新增的素材/回答”判断不受影响）；更正前已是最新的小节按更正后的素材重算签名，
  因此不会触发 AI 重写；更正前就待更新的小节保留旧签名，仍由原流程按更正后的讲述整理；确认标记随新版本保留；
- 全书稿：以 system 版本替换书稿文案中的同一写法，不改变字段所有权；随后按原流程组装；
- 词表：写入 `memoir_dialect_glossary_entries`，实时与离线转写校对都会读取，后续讲述自动使用正确写法。

**撤销。** 每个项目只保留最近一批可撤销修改的记录（`voice_edit_last_batch`，30 分钟内有效）。记录只存
前后标题、顺序、取值，以及用字更正写入后的文本哈希和替换位置，不复制讲述全文。撤销前逐项核对当前内容
仍等于本批写入结果（标题、顺序、讲述文字与版本、本批生成的章节版本），任一对象已有新变化则整批拒绝。
人物识别结果和书稿文案按尽力恢复：已被后续流程重写的字段保持新内容，不阻止撤销。撤销同时移除本批新增的词表条目。
讲述人资料撤销时一并恢复字段的采集来源（`inferred_from`），原本从讲述中听到的值仍可被后续讲述更正。
同一批收录调整先执行“收入本书”再执行“不收入本书”，合法的组合不受模型给出顺序的影响。
删除、拆分、合并和小节重排不提供撤销；包含这些操作的批次会清除上一批的撤销记录。

**上下文。** 默认仍提供完整书稿数据；超过上限时改为摘要模式（讲述只给开头片段、不附章节正文），
需要完整内容才能确认的删除放入追问，而不是直接拒绝整个请求。

---

## 七、章节正文：ChapterDraft 与 ChapterDraftVersion

### 7.1 ChapterDraft 是状态容器

物理表：`memoir_book_chapter_drafts`

每个 Chapter 最多一个 ChapterDraft。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `chapter_id` | 对应章节 |
| `status` | `draft / confirmed` |
| `metadata_json` | 素材变化、需要重写等状态原因 |

ChapterDraft 不直接保存正文。正文保存在不可变的 Version 中。

### 7.2 ChapterDraftVersion 是完整章节版本

物理表：`memoir_book_chapter_draft_versions`

重要字段：

| 字段 | 作用 |
| --- | --- |
| `version` | 章内递增版本 |
| `content` | 完整章节正文 |
| `created_by` | `ai / user / system` |
| `model` | 生成或 AI 修改所用模型 |
| `prompt_snapshot` | 生成输入审计 |
| `feedback` | 修改说明 |
| `input_signature` | 生成时的结构和素材签名 |
| `used_material_ids_json` | 正文实际使用的 Material |
| `material_snapshot_json` | Material、TranscriptVersion、文字 hash 和顺序快照 |
| `section_snapshot_json` | 每个小节标题、类型、版本、正文、used Material；有事实更正时记录 `fact_decision_ids` 与 `fact_decision_signature` |

纯小节改名（包括语音改名及撤销）复用确定性正文版本同步：更新小节标题、版本和对应输入签名，正文逐字保留，不调用 AI 重写。保留原始作者、正文时间、人工编辑标记和确认状态；只同步改名前仍与素材及事实一致的小节，已有待更新内容不会被标记为已处理。改名同时改变类型、收录或归档状态时仍按真实输入变化处理。用字纠错在完整文字替换后统一同步，避免改名阶段重复创建正文版本。

### 7.3 正文是怎么来的

生成上下文只包含：

- 当前 Chapter；
- `active && include_in_book` 的 Section；
- `include_in_book` 的 SectionMaterial；
- 每条素材当前锁定的文字版本；
- Section 和 Material 的顺序；
- 可选的结构编辑建议。

生成流程按小节执行：

1. 为每个 Section 建立独立 Material allowlist；
2. 每次只生成该 Section 正文；
3. 校验模型返回的 `section_id` 和 `used_material_ids`；
4. 禁止使用 allowlist 外素材；
5. 禁止跨小节重复使用同一素材；
6. 检查相邻小节大段重复；
7. 按顺序组装完整 Chapter content；
8. 保存完整 Version 和来源快照。

章节正文不是事实来源。下一次生成仍从原始素材和当前结构开始，不把旧正文当作新事实。

### 7.4 正文如何展示和编辑

当前章节工作台：

- 按小节折叠/展开正文；
- 每节支持朗读；
- 每节支持手动修改；
- 每节支持输入或语音给出 AI 修改要求；
- 小节修改复用 `GENERATE_CHAPTER_SECTION_REVISION` 持久化任务的 `revise` 操作，
  直接生成修改预览；继续反馈以最新候选正文和标题为基线，前后对照仍对比最初的正式版本。
  历次用户要求随候选保留，作为先前事实更正的依据；最新要求决定本次编辑范围及冲突取舍。
  用户看过预览后一次确认保存新版本，不再先确认修改思路或重复弹窗确认。
  生成期间和保存前都检查原正文版本及素材签名；失败保留上次候选，原始讲述不被修改。
  全书正文或结构修改与已有的计划型小节方案继续走原来的思路确认流程。
  全书只选择成书信息建议、且实际补丁仅包含所选字段时，复用现有任务直接形成修改预览，
  一次确认保存。候选复用成书信息编辑器，保留手写导读、引文、插图、版式与章节正文；
  混合正文建议或模型扩大字段范围时仍先展示计划，不自动采用额外修改。
- 保存任何一节时仍创建完整的新 ChapterDraftVersion；
- 后台生成的当前正文直接可读，用户可以选择通读或手工修改；整章确认只记录用户明确做过的确认，不作为后续自动更新的前置条件。

并发保护：

- 保存手动修改和 AI 修改都需要 `expected_version_id`；
- 版本已变化时，服务端拒绝覆盖；
- Section 素材或结构变化时，后台按相关范围更新章节；生成期间基线变化的旧结果不得覆盖新版本。

推荐补充的展示能力：

- 版本时间线：显示“AI 初稿 / 用户修改 / AI 按要求修改”；
- 小节正文与来源素材并排或抽屉对照；
- used Material 可点击回到讲述详情并播放原音；
- 保存前展示结构变化和事实修改的区别；
- 对 stale 正文明确显示“素材已变化，当前正文仍是旧版本”。

---

## 八、分层审阅与补全：Digest、Review、CompletionIssue

### 8.1 SectionDigest

小节正文快照 `section_snapshot_json` 内保存 `body_digest` 和 `body_digest_hash`。正文与摘要同次生成、共同保存；hash 不匹配时不使用摘要。`digest_json` 的语义字段为 `summary`、`focus`、`points`，每个 point 含正文要点 `text` 和可追溯的 `material_ids`。

`memoir_section_digests` 作为历史正文/人工正文的摘要补全缓存，输入仅为小节 ID、标题和已保存正文 hash，使用 `section_body_digest_v1`。已有内嵌摘要直接复用，不再额外调用模型或复制一份缓存。旧素材摘要引擎的数据不会作为当前摘要返回；缺少来源映射时 points 的 material_ids 为空，不能凭正文猜测来源。

小节摘要只为结构判断和上下文压缩提供正文信息，不生成 `candidate_issues` 或 `editorial_guidance`。人工保存正文时移除旧摘要；AI 修改预览、采纳、全书改稿和任务恢复携带对应摘要，保留历史正文和原始音频追溯关系。

### 8.2 ChapterDigest

物理表：`memoir_chapter_digests`

主要输入为有序的当前 SectionDigest，输出包括：

- 整章 summary 和 focus；
- 目录、拆合、归属或标题范围的 `structure_findings`，只根据小节正文摘要判断；
- 确实需要用户补讲或确认的少量候选问题。

### 8.3 BookReview

物理表：`memoir_book_reviews`

主要输入：

- 有序的当前章节正文及小节快照，不读取 ChapterDigest 的旧编辑建议；
- 正文版本及 hash，变更后使旧检查失效。

关注：

- 跨章重复或断裂；
- 人物突现；
- 主题和篇幅失衡；
- 全书层面的隐私、冲突和结构问题。

### 8.4 CompletionIssue

物理表：`memoir_completion_issues`

它是“当前需要持续处理的一件事”，而不是所有 AI 建议的仓库。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `scope` | `section / chapter / book` |
| `section_id`、`chapter_id` | 问题目标 |
| `issue_type` | context、sequence、relationship、motivation、impact、meaning、clarity、structure、privacy、conflict |
| `channel` | `interview / manual_review` |
| `question`、`reason` | 用户问题和内部原因 |
| `priority` | `high / medium / low` |
| `fingerprint` | 去重，避免换种说法重复追问 |
| `related_material_ids_json` | 问题依据 |
| `input_signature` | 创建时数据版本 |
| `status` | `open / in_progress / closed` |
| `outcome` | answered、not_remembered、deferred、declined 等 |
| `outcome_note` | 文字回答、用户决定或处理说明 |
| `answered_material_id` | 回答产生的新素材 |

补讲后的闭环：

```text
CompletionIssue
  → 发起 book_completion VoiceSession
  → 回答保存为普通 VoiceUtterance
  → 归入 Section
  → 更新 Digest / Chapter 状态
  → Issue 关闭或重新评估
  → 章节正文提示更新
```

章节与全书的 `manual_review/conflict` 确认回答统一成为可追溯的事实更正：

```text
CompletionIssue.outcome_note + 原有讲述 ID
  → 相关 SectionDigest / ChapterDraft 输入签名失效
  → update_book_draft 自动推进原有章节生成任务
  → 新 ChapterDraftVersion（人工改稿保留为候选）
  → 组书；未使用当前更正的旧章节不进入新书稿
```

事实更正只补充原始讲述的解释，不覆盖音频或 TranscriptVersion。章节合并或删除前将
已确认的章节事实记录解除章节外键，保留素材关联；全书审阅刷新不改写已确认回答的范围。
没有更正的历史小节快照不需要迁移；前端按新的缓存 schema 失效旧状态。

全书其他 `manual_review` 编辑决定继续采用原有链路：

```text
CompletionIssue.outcome_note
  → 通过 fingerprint 匹配 BookReview.candidate_issues
  → 读取已保存的 chapter_ids
  → 后台任务只调整关联章节
  → 新增 BookOutputVersion，保留原版本
```

这类回答不创建 VoiceUtterance，也不反向修改 ChapterDraft。BookOutput 的
`metadata_json.book_review_answer_application` 记录 BookReview 输入签名、回答签名、
应用的 issue、输出版本和调整摘要，用于幂等判断和防止后续组装静默覆盖。

Digest 和 Review 的展示原则：

- 普通用户不直接看到 engine、signature、fingerprint、confidence；
- 用户看到的是“本章下一步”“还需要确认一件事”；
- 编辑者可查看摘要、结构建议和问题依据；
- Digest 不是事实来源，输入变化后可以直接标记 stale 并重新生成。

---

## 九、全书输出：BookOutput、BookOutputVersion 与 Manuscript

### 9.1 BookOutput

物理表：`memoir_book_outputs`

一个项目最多一个 BookOutput 状态容器。

重要字段：

| 字段 | 作用 |
| --- | --- |
| `plan_id` | 使用哪套章节规划 |
| `title` | 当前书名在输出容器中的同步副本，用于兼容和版本组装；不能覆盖 `Project.title` |
| `status` | `draft / accepted / archived` |
| `metadata_json` | 输出来源、TTS 等扩展状态 |

### 9.2 BookOutputVersion

物理表：`memoir_book_output_versions`

重要字段：

| 字段 | 作用 |
| --- | --- |
| `version` | 全书版本 |
| `content` | 纯文本整书 |
| `chapter_snapshot_json` | 章节、草稿版本、Section 和来源快照 |
| `manuscript_json` | 面向阅读和 PDF 的结构化书稿 |
| `created_by` | 组装来源 |

全书组装条件：

- BookPlan 已确认；
- 至少一个 `include_in_book` 章节；
- 参与组装的章节有非空的当前正文和结构化 Section 快照；
- 自动组装允许先形成部分草稿，明确记录尚未入稿的章节；
- 未关闭的人工事实冲突会阻塞相关章节，即使旧检查已过期。一般隐私提示不阻塞，用户明确排除的内容继续排除；
- 人工编辑、已应用回答或编辑建议形成的书稿保留优先级，后台不会覆盖。

`update_book_draft` 复用 EditingJob 排队、总截止时间和恢复机制，章节就绪后先组装，随后后台检查全书。
检查失败保留草稿；失败状态与章节遗漏范围通过只读 `draft-progress`/`story-snapshot` 展示。
安全的新章节稿自动生效并保留旧版本；用户手改小节与新增素材冲突、事实冲突未决时才保留需要处理的候选。候选采纳时仍校验当前正文基线和素材签名。

相同输入重复组装会复用已有版本。章节、顺序、收录或素材变化后，BookOutput 标记 stale。
回答应用任务生成的是新的派生全书版本：只可改写关联章节中已有小节的正文，章节和小节的
顺序、收录状态、标题、数量及归属关系保持不变；无关章节保持原样，原有全书版本继续保留。

### 9.3 Manuscript 结构

当前 `manuscript_json` schema version 为 3，主要包括：

- `profile`：书稿版式预设、书名、副标题、口述者、整理者、隐私说明、AI 说明；
- `front_matter`：扉页、序言等；
- `table_of_contents`：章和小节目录；
- `chapters`：
  - title、subtitle、intro；
  - time/place hint；
  - pull quotes；
  - people notes；
  - uncertain facts；
  - content 和 sections；
  - source refs；
  - illustrations；
- `image_appendix`；
- `back_matter`：后记、访谈记录、版本说明、未确认事实、来源附录；
- `render_settings`：A5、阅读/印刷布局、字号、页眉、照片模式、封面风格，以及自定义内页版式的字号、行距和页边距。PDF 导出保留阅读版/打印版差异，并叠加当前书稿版式；预览参数只影响当次渲染，不写入书稿版本。

书稿的视觉设置包含三个部分；在「封面与版式」选择成套模板时一起更新封面和内页：

| 维度 | 控制范围 |
| --- | --- |
| 封面风格 | 封面与封底的视觉样式；选择成套模板时与内页版式一起更新。 |
| 内页版式 | 正文字体与疏密、章首页、生成的章节纹样、小节标题、引语、页眉页码等的视觉层级；不改变讲述内容、章节结构或图片归属。 |
| 导出版本 | 阅读版与打印版的页边留量、装订和字号设置；在所选内页版式之上生效。 |

模板库展示典藏文集、家书手记和现代简约三套成套设计：每套都有由图像生成模型制作的无字封面底图、封底底图和透明内页纹样，并由 PDF 排版程序叠加动态书名、署名和章节文字。选用模板会一起更新封面与内页。首次成书、配置缺失时的读取、PDF 导出和客户端缺省展示统一使用家书手记版的封面与内页；已有书稿明确保存的版式继续沿用。原有的独立内页与封面风格仍可用于已有书稿，但不再作为新选择展示。预览只作用于当次 PDF，不保存选择；书稿内容有未组装的更新时，预览使用最近一次已保存的书稿版本，并在模板卡片旁说明。

成套模板列表之外保留「自定义阅读排版」，支持正文字号、行距和页边距，同时沿用当前封面；章首页与小节装饰由当前版式决定，照片位置由书稿中的插图设置决定。模板卡片是局部示意，实际效果以整本 PDF 预览为准。

### 9.4 当前展示和编辑

当前已有：

- 书稿首页预览目录、章节数、字数和版本状态；
- 书稿首页的待确认入口显示必须处理的事项数；待确认页将影响成书的事项与可选调整、补充分别展示。后端按未关闭的人工事实冲突事项及当前收录章节计算，不把优先级高的普通建议算作成书阻塞；已排除章节的事项不计入。
- 成书阅读页按章、按小节阅读；
- 在「书名与信息」编辑书名时同步更新 `Project.title`；同时可编辑副标题、口述者、整理者、序言、后记和封底文案；
- AI 生成或重新生成编辑文案；
- 章节引言和金句编辑；
- 全书朗读相关能力；
- PDF / TXT 导出；
- 在「封面与版式」选择成套模板、预览实际 PDF 排版，或自定义字号、行距和页边距；
- stale 状态提示。

建议继续强化：

- 从目录、小节正文、金句点击“查看来源”；
- 清楚区分“章节正文版本”和“全书排版版本”；
- 组装新版本前列出变化的章节；
- 不允许输出层编辑反向覆盖 ChapterDraft 或原始 Material。

---

## 十、图片、分享与家人回应

### 10.1 ImageAsset

物理表：`memoir_image_assets`

来源类型：

- `share_video_background`
- `chapter_illustration`
- `utterance_illustration`
- `cover_candidate`
- `manual_upload`

重要字段包括：

- 文件与缩略图；
- 状态、尺寸、MIME；
- 标题、caption、alt text；
- prompt、provider、model；
- 来源 utterance、chapter、share video job 和 source quote；
- 生成样式和 metadata。

### 10.2 BookImagePlacement

物理表：`memoir_book_image_placements`

它表示同一图片在书中的使用位置：

- `chapter_opening`
- `chapter_inline`
- `appendix`
- `cover`
- `back_cover`

还保存 `source_utterance_ids_json` 素材锚点、当前章节、caption override、显示尺寸、顺序和 enabled。章节是来源素材组当前的位置，不是图片归属的事实源。旧放置记录优先回填图片的单条来源；没有单条来源的章节插图回填原章当前收录的素材组。目录拆合和素材移动复用结构写入收尾：素材组仍在同一章时更新图片所在章（同小节时也定位到该小节），拆散或缺少已收录素材时停用放置并清空章节，保留来源列表及图片文件；不自动恢复已停用的放置。封面、封底和无素材锚点的图录保持独立。协调后同步最新书稿中的图片与小节锚点：在书稿行锁下读取最新版本，变化时追加仅更新图片的 system 版本，正文和章节快照原样保留；重复协调不产生新版本。

当前图片素材页支持：

- 统一查看生成图片；
- 预览；
- 编辑图片说明；
- 放入章节；
- 加入书末图录；
- 移出书稿；
- 删除图片素材。

图片不是口述事实。AI 生成图片应在 ImageAsset 元数据中保留“意象插图，
不是真实照片”的披露，供素材管理和来源追溯使用。图片进入书稿后，正文和
书末插图只渲染图片本身，不在图片下方重复显示口述原文、caption 或 AI 披露。

### 10.3 根据讲述直接生成插图

讲述详情页允许用户选择当前校正文中的连续片段，创建
`generate_material_image` 可恢复后台任务。任务先创建
`utterance_illustration` ImageAsset，并按 `pending / running / ready / failed`
更新资产状态；完成后图片自动出现在图片素材页，但不自动创建
BookImagePlacement，因此默认不收入书稿。用户在图片素材页编辑说明，并明确选择
“放在素材附近”“放到章节开头”或保持未使用。

直接插图和分享视频背景只共享风格选项，不共享具体 prompt：

- 当前新生成入口提供清透水彩、柔和铅笔、水墨淡彩、叙事水粉和怀旧影像，
  默认使用清透水彩；已落库的历史风格 ID 仍可读取和重试，但不继续展示为新选项；
- 分享视频背景用于竖版视频，主体安排在画面上方约六成的区域，下方约三分之一
  留给字幕，保持自然、安静、低细节；
- 直接插图服务于回忆录阅读和印刷，采用完整构图和明确主体；
- 直接插图必须声明它是基于记忆的意象创作，避免无素材依据的重大事实；
- 两种图片都禁止模型生成文字、水印和 logo，并保留 provider、model、timeout、
  elapsed、error type 等任务诊断信息。

智能多图的场景规划把连续的原文句子分组，张数由内容里地点、时间或主要人物的
变化决定（1 到 5 张，每张至少约 6 秒），不按时长分档；"自动"模式下 12 秒以上的
片段都交给规划决定。每张背景图直接使用该场景覆盖的原始口述文本生成，不使用中间
模型改写的场景描述替代原文；多张图时提示词另附整段口述，以及规划给出的各画面共用
人物和场景设定（只写原文支持的内容），让称呼可以理解、各张图的人物和环境保持一致。
多张图时使用火山方舟组图模式（`sequential_image_generation: auto`），一次请求生成全部
画面，提示词按"第 N 张"列出各片段原文，让同一人物在各张图里保持一致；组图请求失败或返回
的图片少于场景数时，缺的场景单独并行生成，并发上限由 `VOLC_ARK_IMAGE_MAX_CONCURRENT_REQUESTS`
控制。人物性别和年龄先由模型从口述内容推断；项目资料里填写的讲述者性别、年龄和家乡作为
"讲述者资料"附在场景规划和图片提示词里，只在内容推断不出时参考。
生成插图视频时作者可以填写"人物背景"（`background_note`，最多 300 字，例如"“我们”是我和
妹妹"），存进任务 metadata，作为人物性别、年龄和关系的依据放在场景规划和图片提示词最前，
优先于内容推断和讲述者资料；人物背景不同的请求不会复用已有视频。

同一素材文字版本、字符范围和风格只保留一条当前直接插图任务。素材文字变化后使用
新的 text hash 和资产签名，旧图片仍保留原 source quote，不会静默改写来源。

小节正文插图未选位置时默认为自动分散：一张放中间，两张放前后，三张依次放前中后；更多图片均衡分配，优先使用未占用的位置。用户明确选择的前面、中间或后面保持不变，自动图避开已选位置。图片素材页未入书时提供“加入书稿 / 选择位置”，入书后显示“已入书”及具体位置，操作改为“调整位置 / 移出书稿”。位置选项复用自动分散、素材前/中/后、章节开头与“书末相册”（原图录），删除独立展示并确认。调整正文位置使用 `replace_body_placements` 在同一事务中停用该图片的旧正文位置，保留封面/封底用途。选文插图通过原始 `source_version_id` 和完整 `source_quote` 精确定位唯一保存的小节，复用其 `used_material_ids`，以显式 API 字段 `suggested_source_utterance_ids` 返回当前仍收录在同一小节的素材组；重复选文、跨小节、缺失版本或来源被排除时不推断，要求手动选择素材。此解析也适用于已有选文图，不改写原始来源或旧放置；确认入书后仍保存到既有 placement 素材锚点。卡片不再展示来源、生成信息或图片说明编辑区，存储的来源和说明仍保留。

手动小节正文插图可选择放在关联素材所在小节的前面、中间或后面；中间放在自然段之间（只有一个自然段时放在该段之后），正文不拆句、不重写。同一小节的图片可分别选择不同位置，PDF 与分享阅读保持一致。已有明确位置保持不变。章节阅读工作区也返回插图；手机阅读使用现有 960px JPEG 衍生图并保留 AI 披露，PDF 使用原图。公开图片仍逐次验证分享范围与有效性，不公开素材原话或存储路径。

竖版正文插图在 PDF 和章节阅读中靠右显示，宽约为正文的 38%，文字在左侧环绕，图片结束后恢复通栏。竖图的前、中、后分别从首段、中间段、末段旁开始；只有一个自然段时从该段旁开始。横图、章节开头图片和附录保持独立排版。PDF 根据图片实际比例保持完整画面，图片跨页时整体移到下一页，段落文字不改写。

### 10.4 分享视频

`MemoirMaterialShareVideo` 和 `MemoirShareVideoOutput` 记录：

- 哪条 utterance；
- 选取的文字与字符范围；
- 对应音频时间范围；
- 背景来源和生成信息；
- 任务状态、错误和最终视频文件。

项目的 `metadata_json.share_video_style` 保存默认制作方式：`uploaded`（自己配图）、
`illustrated`（AI配图）。项目设置和单次制作均可选择；
每条任务在自己的 `metadata_json` 中保存 `video_style`，修改项目默认值不会改变已创建任务。
两种方式共用原始音频片段、文字版本、字符范围、字幕与现有导出链路。

成片统一为 720×1280 竖屏，逐帧在 `share_video_rendering.py` 中合成：

- 开头是标题生成时由模型从原文挑出的一句（`metadata_json.hook_text`，必须逐字出自所选文字，
  最多 20 字），没有合适的句子就直接进入正文；
- 正文画面放在中上部，长场景拆成约 6 秒一个的推、拉、摇镜头；横版照片完整保留在模糊底图上；
- 字幕在画面 74% 高度、一页最多两行，已说出的字逐字点亮；
- 结尾卡写明书名（优先已生成的书稿标题，否则用项目名）和讲述人；后端配置了老余口述小程序的
  AppID/AppSecret 时，再印上打开这段视频播放页的小程序码（`WECHAT_MINIPROGRAM_CODE_ENV_VERSION`
  决定扫码打开正式版、体验版或开发版），取码失败时照常出片、只是不带码；
- 原声做高通、降噪和响度标准化后整体后移到钩子句之后。

「自己配图」的照片就是图片素材里的图（上传走图片素材同一个接口），竖图居中裁切，横图完整放在模糊底图上，不做褪色处理。

每条视频任务有一个随机的 `share_code`，新视频默认 `share_enabled=false`；作者预览不公开。新客户端请求带 `X-Memoir-Share-Lifecycle: 1`；旧客户端创建或读取未分享的视频收到 426 更新提示，不静默开启授权；存量已启用视频仍可访问。作者在视频页分享时启用独立视频授权，发出的是小程序卡片，
打开 `pages/share-video-player/index?code=…`；视频里的小程序码把同一个值作为 scene 传入。
播放页不需要登录，通过 `POST /api/mobile/memoir/share-video/shares/read` 读取标题、书名、讲述人和
公开的视频地址，不返回整书令牌或入口。停止分享与删除视频分开：停止后旧卡片、媒体和片尾码失效，作者仍可预览；再次分享轮换链接并重绘片尾码，不复活旧码。`rendered_share_code` 记录成片实际使用的码。
视频下载接口支持 HTTP Range，公开媒体每次检查分享状态并禁止缓存；已启用的视频可流式播放，未分享的视频通过作者认证下载后预览。发送视频文件显式启用分享，保存相册保持当前分享状态；已导出的文件无法撤回。重新制作、停止分享和删除收在视频页的菜单里。
失败的制作任务也可以删除（视频列表里的「删除」或失败页的按钮），制作中的任务不能删除。

一次讲述结束后，`evaluate_share_video_candidate` 把本次讲述里每段可用原话按句编号交给模型
（对齐置信度不足、讲述者以外或整段不足 15 秒的原话不送入），由模型直接给出同一段原话里的起止句、
开头钩子句、`emotion` / `visual` / `standalone` 三项 1–5 分和一句给讲述者看的推荐理由。
服务端仍硬性校验 15–45 秒、26–220 字、敏感号码和来源未变更；三项都不低于 3 分且合计不低于 11 分
才推荐（`reason_code=model_selected`），否则记为 `low_score`，分数和片段照样写入
`memoir_share_video_candidates` 以便日后调整门槛。首页推荐卡片展示 `reason`；从推荐创建视频时，
推荐里的钩子句直接作为视频开头，标题步骤只补标题。

首页推荐的「做成视频」打开与自己挑片段相同的图片与视频制作页，预选推荐片段，
用户看过或改完文字范围、风格、开场句和图片设置后再确认创建。点击入口即复用现有 dismiss 接口
消费这条推荐，退出而未制作也不再推荐；制作页按推荐 ID 取回原片段，仍可主动确认制作。
制作页显示开场一句：推荐片段默认用推荐里的钩子句，自己选的片段默认由标题步骤自动挑；
作者可以换成片段里不超过 20 字的另一句（请求字段 `hook_text`，不是逐字原文时返回 422）。
想自己挑片段时，首页视频推荐区、「我的分享」的视频页都能打开讲述列表的挑选模式
（`pages/transcripts/index?purpose=video`），点一段讲述直接进入逐句选择。
推荐状态查询按同一讲述、音频、文字版本匹配字符和时间范围有交集的视频任务，优先精确匹配；
已制作或制作中的重叠片段不再显示为待制作，并持久化任务关联，延迟评估也不会重新推荐。
关联后按实际制作范围定位最新任务，因此从视频详情重新制作后，首页仍可查看新版本的进度与结果。
关联任务被删除后，若还有重叠的替代任务则继续关联；没有替代任务时消费状态收尾为 dismissed，首页隐藏且不重新推荐。
确认制作后立即进入现有进度视图，提交失败则回到编辑视图并保留选择。

重新制作恢复原视频的片段和配置，可选择另一种风格；已完成的视频继续作为独立版本保留，
列表显示各版风格。同一片段与配置仍复用可用成片，避免重复生成。
删除入口位于当前视频预览，必须经过用户确认；DELETE 请求也必须明确传入 `confirm: true`。
仅移除选中任务、输出记录及其视频文件，保留其他成片、原始音频、讲述和图片素材；
关联插图解除视频任务外键，保留原文引用与讲述来源。正在制作的任务不能通过此入口删除。

「自己配图」按顺序选 1 到 20 张图片素材（请求字段 `photo_asset_ids`，可从相册上传或从图片素材挑），
每张至少 3 秒，片段越短能放的越少；照片按句子边界依次分配时长，不调用模型。「AI配图」复用 AI 背景图生成，
可选择单图或智能多图。画风选择保留清透水彩、水墨淡彩和怀旧影像，使用同一场景的本地缩略图作画风示意。
柔和铅笔、叙事水粉和老故事书仅保留历史任务读取及重试所需的画风定义，不再出现在新制作的选择列表中。

旧任务和未设置风格的旧客户端保留既有背景逻辑；已有自定义背景任务按「自己配图」读取，其 `custom_background_asset_id` 读作只有一张照片的 `photo_asset_ids`。
旧版往事小剧场的历史成片仍可读取和播放，读取时使用现有默认制作方式，不会被复用为新制作任务。
这些设置使用既有 JSON 元数据，不新增数据库表或迁移。

视频用于传播原有素材，不作为新的 Material 或书稿事实来源。

### 10.5 阅读分享与选文

整书授权保存在 `memoir_book_shares`，按全书输出身份解析可读版本。整书、章节和小节的内容可以随版本更新。独立选文的授权和内容则共同保存在 `memoir_excerpt_shares`，包含来源章节与版本、选中文字、标题、摘要、可选图片和 `allow_book_link`。选文读取使用保存的文字。只有允许续读且整书当前分享可读，才附上整书链接。停止选文分享删除该选文记录，原始链接和从「我的分享」取回的转发链接同时失效。入口与授权边界见[分享规则](MEMOIR_SHARING_PRODUCT_DESIGN.md)。

章节阅读区提供整章分享，复用公开阅读器，分享整章已保存的正文，不要求先合成全书。`memoir_chapter_shares` 按 `chapter_id` 保存当前链接、初始 `version_id`、令牌哈希和有效期；外键删除级联，不在客户端缓存分享令牌。

现有 `/projects/{project_id}/book-output/share` 的 GET / POST / PUT / DELETE 可带 `chapter_id`：分别查询、生成/轮换、幂等开启和撤销该章链接，均校验项目与章节归属。省略参数仍操作全书链接。章节链接用独立的 `c1` 签名域，通过现有 `/book-shares/read` 公开只读接口返回单章正文和单章目录，不返回原始讲述、其他章节或编辑能力。

新链接长期有效（`expires_at=NULL`），存量仍有效链接保留地址并迁为长期，已过期链接不恢复。有效链接动态解析同一对象最后完整版本；新增素材待整理或生成失败时仍可读旧版，删除/移出素材、小节或章节时暂停不安全的旧快照，完整新版就绪后自动恢复。PUT 重复开启保留令牌，DELETE 停止后重新开启产生新令牌；POST 保留旧客户端明确轮换的契约。重新生成、撤销、过期独立于全书分享。章节版本仍以 `memoir_book_chapter_draft_versions` 为事实源，不复制生成一份全书稿。

整书、单章、视频使用统一主按钮与更多菜单；预览通过已登录的 `/book-output/share/preview` 或 `/share-video/jobs/{id}/preview` 读取同一只读投影，不创建分享授权。整书默认含已保存正文、启用的前言／后记、署名和当前入书图片；单章只含本章正文与配图。公开图片地址 `/book-shares/{token}/images/{asset_id}` 每次核验有效分享和实际内容范围，关闭分享或移除图片后失效，不返回存储路径、原始引用或原音。

#### 单则故事分享

小节详情的已保存正文末尾直接复用分享操作区。`memoir_section_shares` 以稳定 `section_id` 保存独立授权，`s1` 签名域和令牌不依赖小节排序；沿用 `/book-output/share` 与预览接口的 `section_id` 参数，可同时传 `chapter_id` 校验归属。读取时只投影该小节最新完整正文和来源锚定的配图，不要求合成全书。其他小节更新／移除不影响本故事；自身素材移出或正文不再存在时暂停，归档、合并或删除后不重定向到别的小节。点赞随故事身份保留。

### 10.6 分享点赞

家人打开整书、章节、小节、选文或视频后可以点赞。[选文点赞](../backend/tests/test_memoir_excerpt_shares.py)与来源章节共用一条用户记录，选文回应则保留独立的选文身份。`memoir_share_likes` 每行是一个用户对一个内容的赞，`book_output_id`、`chapter_id`、`section_id`、`share_video_id` 四者恰好一个非空，外键级联删除；同一用户对同一内容唯一。赞挂在内容本身而不是链接上，所以链接轮换、过期续期和确认新版都不会清零；删除视频或项目时随之删除。

公开接口用分享凭证定位内容：`POST /share-likes/read` 带 `reading_token` 或 `video_code`，任何人可读，返回数量、最近 20 位点赞人头像昵称（作者本人读取时返回全部点赞人）、当前用户是否已赞、能否点赞（作者本人不能给自己点赞）以及已赞但没留名字（`profile_missing`，页面据此常驻"留下名字和头像"入口）；`PUT /share-likes` 需要登录。小程序不在打开分享页时要求登录：访客点赞时才静默 `wx.login` 建立身份，首次点赞后可选填头像昵称（复用登录页的资料表单，可跳过，每台设备只提示一次）。作者在首页看到新点赞提示，在全书分享区域和视频分享页看到完整点赞名单（没留名的显示"未留名"），在视频列表只看到每段视频的点赞数；`GET /projects/{project_id}/share-likes?after=` 返回最近的点赞动态，"知道了"的位置按用户和项目保存在本机。

### 10.7 分享朗读与续读

- 文字分享的 AI 朗读复用 `book_audio_jobs` 的分段任务、额度和缓存。开启分享及保存新版本不生成音频。作者或访客明确点击朗读后，按当前片段及下一段生成，费用归作者；访客仅能生成有效分享范围内的当前版本，不能指定音色、强制重生成或重试失败任务。清单默认只读，播放推进显式提交生成标记、片段位置和内容／配置签名；媒体下载始终只读。
- 每次获取清单、下载音频都核验有效分享、当前完整版本和音频所属章节／故事；新版正文不接受旧版音频。音频缺失或失败不阻塞正文。
- 成书、章节预览和分享阅读共用 `book-reader` 正文。朗读播放器只显示状态与控制，当前句直接高亮原正文；标题、小节、配图与分页不另建副本。高亮以实际朗读文本定位段落，按 Unicode 字符偏移映射，不能假设标题或换行长度。分享按当前章／故事映射；开始／恢复播放定位当前句，作者全书朗读跨章沿用现有分页，同章后续高亮不抢占用户滚动。等待下一段保留正文，完成、停止或失败清除高亮。
- 小程序本地续读 schema 为 `pawtale_shared_reading_v1`，按后端、访问者及分享对象隔离，仅保存位置，不缓存正文或令牌。保存章节、滚动位置、音频内容指纹与分段时间；新版保留仍存在的章，清除旧音频进度，章节移除则回到起点。隐藏、离开和切章停止播放。

### 10.8 回应、精选与收录

- `memoir_share_responses` 保存回应人、稳定分享对象、提交时标题和原文；`target_kind` 区分整书、章节、故事、视频和选文。提交需登录，并与撤销串行校验。完整回应记录只向作者及提交者返回，作者可分页找回。
- `can_feature` 记录提交时是否允许精选。作者精选后，`featured_at` 控制对应分享页的展示，`featured_chapter_id` 决定留言进入哪一章。未指定时尝试从章节、故事或选文定位。没有关联章节时只在对应分享页公开。旧私密回应不能精选。
- 公开内容限署名与文字。阅读和导出时按关联章节附加留言，取消精选后清除两个精选字段，新读取和新导出的内容随之更新。精选不复制原音、不创建素材，也不改写历史书稿正文。
- `(user_id, request_id)` 保证重复提交幂等，内容冲突返回 409。作者显式收录时锁定回应，创建带家人署名的现有素材／消息／`user_edited` 版本并接入整理任务；文字不伪造 ASR 或音频，不直接改书稿。
- 收录时间与素材引用独立保存，素材删除也不重复收录。原分享撤销或删除后已收到的私密回应保留；项目或账号删除按外键规则清理。

#### 家人语音回应的来源

- 语音继续使用私密回应表单与共享 `voice-text-editor`、录音授权、实时 ASR 网关；录音票据仅属于提交者和当前有效的分享对象。开始录音、每个音频帧及保存最终转写时检查授权；停止分享后不能继续录制或提交。
- `memoir_share_response_voices` 记录访客原音文件、ASR 原文和 provider payload、录音起止时间；记录 ID 是这份不可变原始转写的来源标识。确认文字作为回应正文单独保存。未提交录音只属于录制者；提交后仅作者与提交者可请求原音。
- 未提交的录音在录音票据过期 24 小时后由现有编辑 worker 清理数据库记录和音频文件；已提交的回应不受该保留期影响。
- 作者收录时复制原音到作者项目音频目录，生成相连的 `asr_raw` 和 `user_edited` transcript versions，并在 utterance 上保留原录音文件 ID、录音来源 ID、真实 `asr_raw` 版本 ID、回应 ID 与时间段。家人补充参与素材整理，不进入作者叙述者画像；修改后的文字不会覆盖原始 ASR，重复收录也不再复制音频。

---

## 十一、话题地图与访谈策略

### 11.1 ProjectFramework / FrameworkItem

物理表：

- `memoir_project_frameworks`
- `memoir_framework_items`
- `memoir_framework_item_materials`

ProjectFramework 保存模板 key、版本、模板快照和 hash。当前模板是 `memoir_life_topics` v2（`backend/app/domain/memoir/framework_templates/life_topics_v2.json`），按人生先后排 7 个话题，每项只有标题和一句说明。v1 的 12 项由迁移升级到 v2：能对上的 6 项保留关联和用户决定，6 个横向话题连同关联删除，新增的“家世与出身”从没有素材开始，老讲述不重新匹配。以后改模板内容要新增版本文件，并用迁移升级已有项目的快照和话题项。

FrameworkItem 表示一个可聊的人生方向，当前只记录：

- 是否已有相关素材：`none / has_material`；
- 用户决定：`none / enough_for_now / not_applicable / do_not_discuss`；
- 评估摘要和版本。

FrameworkItemMaterial 记录某条 utterance 与某个话题项的关联，以及是人工、评估器还是回填匹配。

### 11.2 它与章节的区别

话题地图回答“聊过哪些方向、哪些方向不想聊”，章节回答“这本书怎样组织”。

同一条素材：

- 可以只属于一个当前 Section；
- 可以关联多个话题项；
- 话题关联不能决定正文位置。

当前小程序“讲述概览”页的话题区域展示（前三档按置信度不低于 0.6 的主要匹配段数现算，不落库）：

- 还没聊（0 段）；
- 聊过一点（1–2 段）；
- 聊了不少（3 段及以上）；
- 目前讲这些就够了；
- 不适合我的经历；
- 不想聊这个。

它不是章节目录，也不用于判断人生是否“完整”。

## 十二、任务、事件、快照与缓存

### 12.1 EditingJob

物理表：`memoir_editing_jobs`

当前重要 job type 包括：

- 校正转写；
- 离线 ASR 重处理；
- 自动整理素材；
- 更新话题地图；
- 生成全书编辑文案。

Job 保存状态、执行时间、租约、重试次数、去重 key、输入和结果。它表示运行过程，不是业务事实。

### 12.2 AutomationEvent

物理表：`memoir_automation_events`

当前用于向前端说明：

- 章节正文已生成；
- 全书已生成；
- 全书编辑文案已生成；
- 是否需要用户 review。

它是用户可见通知，不应被当作章节或正文的当前状态。实际状态仍读取 Draft / Output。

章节正文和可读书稿的新版本与对应成果事件在同一事务保存；复用旧版本不重复通知。同一会话后续的结构成果使用独立签名，不继承前一次成果的已读状态。首页负责刷新进度，嵌入的录音组件不重复轮询。进入讲述或页面隐藏时暂停展示，返回后恢复未读成果。

首页在成果播放完成后记录本机回执并向服务端确认，读取快照本身不会标记已读。确认失败可在后续刷新时重试。点赞等独立提醒仍由用户确认。成果提醒只读取 completed 事件，失败与待处理任务仍由草稿进度和书稿管理展示，不能让旧失败事件挤掉新的成功成果。

### 12.3 服务端快照与客户端缓存

首页、书稿、章节工作台使用聚合读模型和 `server_revision`。客户端缓存只用于 stale-while-revalidate：

- 按 user + project + resource 作用域保存；
- 可以丢弃并重新读取；
- 不能成为用户编辑的唯一保存位置；
- 写操作必须先服务端成功，再更新或失效缓存；
- 旧响应不能覆盖新响应或用户刚完成的修改。

---

## 十三、当前页面与数据的对应关系

| 页面 | 主要读取 | 用户看到什么 | 当前主要编辑 |
| --- | --- | --- | --- |
| 首页 | Project、进度快照、AutomationEvent | 最近进展、继续讲述/成书入口 | 项目入口与事件确认 |
| 讲述记录 | VoiceUtterance、ChatMessage、Audio、章节读模型 | 素材摘要、时间、收录状态 | 搜索、恢复转写 |
| 讲述详情 | Material + TranscriptVersion + Audio + SectionAssignment | 原音、原文、成书文字、问题、章节/小节 | 改文字、离线 ASR、移动、删除，并进入媒体制作 |
| 图片与分享视频 | Material + TranscriptVersion + Audio + ImageAsset + ShareVideoJob | 可用于成书的文字、图片和分享视频任务 | 选择文字、生成图片、生成带原音字幕的视频 |
| 我的分享 | 视频任务与分享卡片列表 | 视频、整书、章节、故事及选文 | 找回、再次转发和停止分享 |
| 分享视频播放器 | 视频分享凭证和成片 | 原声、字幕、精选留言 | 播放、回应和转发 |
| 回应收件区 | ShareResponse、ShareResponseVoice | 家人署名、文字、私密原音 | 标记已读、精选或取消精选、收为补充素材 |
| 讲述概览 | FrameworkItem + Material match + VoiceSession | 讲述数据、最近会话、已聊/可聊/不想聊 | 用户决定、继续会话、从话题开始访谈 |
| 书稿首页 | BookPlan、Chapter、Draft、Output、AutomationEvent | 目录、每章进度、全书状态 | 章节结构、书名和输出操作 |
| 全书补全 | Completion read model | 每章唯一下一步 | 进入准备、补讲、确认 |
| 章节工作台 | Chapter + Section + SectionMaterial + Draft + Issue | 素材分组、待归类、正文 | 重分组、移动素材、改小节正文、确认章节 |
| 成书阅读 | BookOutputVersion structured content / Manuscript | 目录、章节、小节、正文 | 以阅读为主 |
| 图片素材 | ImageAsset + Placement | 图片、来源、入书位置 | caption、章节/图录位置、删除 |
| 导出 | BookOutputVersion + Manuscript | PDF/TXT 交付 | 格式和版式选择 |

---

## 十四、编辑决策表

当产品收到一个编辑需求时，先判断用户到底在修改哪一种真相。

| 用户说法 | 正确修改对象 | 原因 |
| --- | --- | --- |
| “录音里这个人名识别错了” | TranscriptVersion / VoiceUtterance | 这是素材文字校正 |
| “原话不变，但写进书里要更通顺” | ChapterDraftVersion | 这是正文表达修改 |
| “这一段应该放到童年那一节” | SectionMaterial | 这是素材位置修改 |
| “这一节应该拆成两个故事” | Section + SectionMaterial | 这是小节结构修改 |
| “这两节其实是同一件事” | Section merge | 不能复制或删掉原始讲述 |
| “这个章节顺序不对” | BookPlanChapter.sort_order | 这是目录结构 |
| “这章不要收入本书，但素材保留” | BookPlanChapter.include_in_book | 不删除素材 |
| “这条讲述不要写进书” | SectionMaterial.include_in_book | 只排除当前素材 |
| “这个小节不要写进书” | Section.include_in_book | 排除整个叙事单元 |
| “这句话不愿公开” | 隐私/收录决定 + 必要的素材排除 | 不能只靠 AI 改写 |
| “书名要改” | Project.title，并同步 BookOutput/Manuscript | 回忆录名称与书名是同一个用户概念 |
| “序言、封面要改” | BookOutput/Manuscript | 这是出版包装层 |
| “这张图放到第三章” | BookImagePlacement | 图片资产与书中位置分离 |

### 14.1 修改后的失效传播

```mermaid
flowchart TD
    TranscriptChange["素材文字变化"]
    AssignmentChange["素材归属/顺序变化"]
    SectionChange["小节标题/类型/收录变化"]
    ChapterChange["章节标题/顺序/收录变化"]
    SectionDigest["SectionDigest 失效"]
    ChapterDigest["ChapterDigest 失效"]
    BookReview["BookReview 失效"]
    Draft["章节正文变为需更新/重新确认"]
    Output["全书输出变 stale"]

    TranscriptChange --> SectionDigest
    AssignmentChange --> SectionDigest
    SectionChange --> SectionDigest
    SectionDigest --> ChapterDigest
    ChapterChange --> ChapterDigest
    ChapterDigest --> BookReview
    TranscriptChange --> Draft
    AssignmentChange --> Draft
    SectionChange --> Draft
    ChapterChange --> Draft
    Draft --> Output
    ChapterChange --> Output
```

失效表示“旧结果仍可被明确标记地查看，但不能当作当前结果继续发布”，不是立即删除旧版本。

---

## 十五、推荐的信息架构

### 15.1 普通用户只需要四种核心对象

产品文案层建议尽量收敛为：

1. 讲述：我说过的一段话，有原音和文字；
2. 小节：几段讲述组成的一个故事或片段；
3. 章节：若干小节组成的一章；
4. 书稿：可读章节组成的整本书，可以先阅读部分草稿。

Digest、Review、Issue、Version、Job 等术语放在系统内部，通过“下一步”“需要确认”“正文有更新”表达。

### 15.2 建议的渐进式展示

第一层卡片：

- 名称或摘要；
- 数量和状态；
- 唯一主要动作。

第二层详情：

- 结构和正文；
- 来源预览；
- 编辑能力。

第三层来源与历史：

- 原始录音；
- ASR 原文和校正版本；
- used Material；
- 版本时间线；
- AI/provider 审计信息。

这能同时满足老年用户的简单路径和编辑者的可追溯需求。

### 15.3 最值得补充的展示能力

基于当前模型，后续最有价值的不是新增平行数据，而是把已有追溯关系展示出来：

- 从章节正文小节查看使用了哪些讲述；
- 从讲述详情查看它在哪一章、哪一节、是否进入当前正文版本；
- 从 stale 提示查看是哪些素材或结构发生了变化；
- 对比 ChapterDraftVersion，而不是只展示最新文本；
- 对全书版本展示“由哪些章节正文版本组装”，并单独表达人工确认状态；
- 将“原始讲述修正”和“文章润色”做成不同编辑入口。

---

## 十六、当前模型的边界与注意事项

Web 回忆录工作台的“章节稿”支持按小节编辑当前正文，“全书”支持修改书名、署名、前后文案与封面风格。
项目所有者和管理员复用小程序现有的正文修订与全书信息接口；普通用户不能读写他人项目，
管理员正文编辑仍校验章节归属，不额外开放目录修改权限。正文修订保留素材关联和历史版本，
通常经现有自动成书任务更新全书，不反向修改素材。若全书正文已受人工校订保护，保存正文时在同一事务内，
将本次实际修改的小节同步到可精确匹配的全书小节，并追加全书版本；不覆盖未修改的小节、其他章节、文案或插图。
只有未编辑小节相对旧引用稿没有变化，或变化已体现在全书中时，才推进整章引用版本；否则保留旧基线与待更新提示。
同步到受保护的全书时，[版本服务](../backend/app/services/memoir/book_output_versions.py)还处理两类可验证的映射。

- 全书中的旧章只存整章文字时，若对应章稿只有一个小节且全书正文与引用基线一致，可同步该节修改，保留原来的整章形式。全书已另行改写时保留原文。
- 全书已合并多个小节时，须能按原顺序用连续、不重叠的来源组完整匹配，并能从已知版本还原各节正文。同步保留全书层的合并结构。无法证明对应关系时不替换受保护正文。

上述条件用于全书同步。Web 章节编辑仍只允许修改有小节结构的当前章稿，历史稿和缺少小节结构的章稿只读。

Web 保存携带编辑起点的版本 ID；全书信息接口的 `expected_version_id` 是可选参数，
已有小程序调用保持兼容。保存冲突保留输入，刷新不会悄悄换掉编辑基线；全书表单只提交实际改动字段，
包括用户主动清空的文字。返回项目或退出复用工作台共享的保存链路，页内切换和浏览器关闭保护未保存修改。

### 16.1 已经清晰的边界

- VoiceUtterance 是唯一 Material；
- SectionMaterial 是唯一当前素材归属；
- Chapter source_refs 是派生读模型；
- Section 是成书最小结构单元；
- 章节正文和全书都是不可变版本；
- Digest 和 Review 是可失效派生数据；
- 用户决定高于 AI 建议；
- 原始音频和 ASR 原文可以回溯。

### 16.2 仍需谨慎的地方

- `metadata_json` 在多处承载扩展状态，新增核心业务语义前应优先考虑显式字段或表；
- 当前主要保存“当前素材归属”，没有完整结构编辑历史；
- Material 的原始文字同时存在于 VoiceUtterance、ChatMessage 和 TranscriptVersion，写入必须继续走统一编辑管线；
- 删除素材时旧正文快照仍可能包含历史内容，产品必须明确提示并要求重新生成/确认；
- 后端 Section API 能力比当前小程序交互更完整，产品文档不能把“API 已存在”直接等同于“用户已经能方便使用”；
- 全书输出层可以编辑出版文案，但不应反向覆盖章节正文或素材；
- 图片和分享视频必须保留来源和 AI 生成披露，不能与真实照片混淆。

### 16.3 新功能接入前的检查

新增任何素材、结构、生成或编辑能力时，应回答：

1. 它修改的是事实、结构、正文还是输出？
2. 当前真相落在哪张规范表？
3. 是否创建了不必要的第二套素材归属或章节来源？
4. 是否保留 Audio → TranscriptVersion → Material → Section → Draft → Output 的追溯？
5. 哪些 Digest、Draft、Output 和客户端缓存需要失效？
6. 用户是否能区分“原话修改”和“文章润色”？
7. AI 返回的 Material、Section 和 Chapter ID 是否经过 allowlist 校验？
8. 用户隐私、拒答、不适用和排除决定是否被完整保留？

---

## 十七、重要物理表速查

### 17.1 事实与访谈

| 表 | 说明 |
| --- | --- |
| `projects` | 回忆录项目根和 server revision |
| `audio_files` | 原始音频 |
| `memoir_voice_authorization_consents` | 语音授权与撤回记录 |
| `memoir_voice_sessions` | 一次访谈 |
| `memoir_chat_messages` | 对话消息 |
| `memoir_voice_utterances` | 规范 Material |
| `memoir_transcript_versions` | 文字版本 |
| `memoir_transcript_alignments` | 文本与音频对齐 |
| `memoir_retrieval_entries` | 可重建的 Vector/BM25 检索投影 |
| `memoir_memory_activation_traces` | 当前原文 Query、召回候选和实际注入的调试轨迹 |

### 17.2 结构与审阅

| 表 | 说明 |
| --- | --- |
| `memoir_book_plans` | 当前章节规划 |
| `memoir_book_plan_chapters` | 章节 |
| `memoir_sections` | 小节 |
| `memoir_section_materials` | 素材当前归属和采用版本 |
| `memoir_section_digests` | 小节摘要 |
| `memoir_chapter_digests` | 章节摘要 |
| `memoir_book_completion_jobs` | 成书补全任务和进度 |
| `memoir_book_reviews` | 全书审阅 |
| `memoir_completion_issues` | 当前补全问题 |

### 17.3 正文与输出

| 表 | 说明 |
| --- | --- |
| `memoir_book_chapter_drafts` | 章节正文状态容器 |
| `memoir_book_chapter_draft_versions` | 完整章节正文版本 |
| `memoir_book_revision_proposals` | 书稿修改方案及确认状态 |
| `memoir_book_outputs` | 全书状态容器 |
| `memoir_book_output_versions` | 全书版本与 manuscript |
| `memoir_image_assets` | 图片素材 |
| `memoir_book_image_placements` | 图片入书位置 |

### 17.4 话题与运行

| 表 | 说明 |
| --- | --- |
| `memoir_project_frameworks` | 项目话题模板快照 |
| `memoir_framework_items` | 人生话题项与用户决定 |
| `memoir_framework_item_materials` | 话题与素材的多对多匹配 |
| `memoir_editing_jobs` | 异步编辑/整理任务 |
| `memoir_automation_events` | 用户可见自动化事件 |
| `memoir_share_video_candidates` | 原声片段推荐和消费状态 |
| `memoir_book_shares`、`memoir_chapter_shares`、`memoir_section_shares` | 整书、章节、小节授权 |
| `memoir_excerpt_shares` | 选文快照及续读设置 |
| `memoir_share_likes` | 按内容记录点赞 |
| `memoir_share_responses`、`memoir_share_response_voices` | 回应、精选与私密原音来源 |
| `memoir_material_share_videos` | 素材分享视频任务 |
| `memoir_share_video_image_receipts` | 按任务和镜头记录生图结果，图片写入缓存并扣费后清除暂存的图像字节 |
| `memoir_share_video_outputs` | 分享视频文件 |

---

## 十八、一句话总结

当前回忆录的数据主干可以概括为：

> 用户的一次完整讲述以 VoiceUtterance 保存，原音和所有文字版本可追溯；SectionMaterial 决定素材当前属于哪个小节，Section 组成 Chapter；章节正文从允许素材生成不可变版本，后台自动组装为可读全书版本，人工编辑和确认结果优先保留。所有摘要、审阅、AI 建议和展示快照都围绕这条主干工作，但不能取代它。
