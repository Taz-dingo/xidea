# Status

## As Of 2026-11-30

- 项目状态：**暂停开发（Paused）**。根据项目负责人于 2026-11-30 的决定，暂不推进新功能、重构或原计划中的待办。
- 保留现有代码、文档与历史进度，不归档仓库；恢复开发需由项目负责人明确决定。
- 下方 2026-04-21 的内容为暂停前的历史开发快照，其中 Current Focus、In Progress 和 Next 不代表当前正在执行的任务。

## As Of 2026-04-21

### Current Focus

- demo 主链已经可讲可演示：`上传材料 -> 生成知识点 -> 启动学习/复习 -> 完成牌组 -> 刷新后回看` 这条链已跑通
- 当前剩余工作已不再是“大块功能缺失”，而是收尾型缺口：主决策时延、session 生命周期细化、少量高信号题卡、演示级 `RSR`、细粒度 writeback 和答辩材料

### Remaining Gaps

- 学习引擎主路径还要继续收敛到更稳定的“单次主决策 + 少量 tool loop + writeback”，重点清掉残留 `needs_tool=true` 场景和 split path 额外 activity 调用
- 新知识卡虽然已经能真实落库并带 `description / reason`，但仍缺更厚的“教学化沉淀对象”，`study / review` 对动态知识卡的上下文支撑还不够强
- `project / study / review` 三类 session 的基础合同已经落地；当前剩余缺口主要变成多卡编排质量、改排规则细化和更细粒度 writeback，而不是 session 是否单卡
- 题卡主路径仍以选择题为主；当前还没补齐定义澄清、边界辨析、误解纠偏这几类高信号真实题卡
- `activity_result` 已能回写知识点状态、review state、project memory 和 learning profile；当前剩余缺口是把多张 card 的表现进一步拆成更细粒度的 backend writeback
- 演示级 `RSR / Review Engine` 还没收成稳定展示；当前仍缺 `why now / next review / due summary` 这一层答辩友好输出
- 产品 / demo 侧仍需补答辩素材与竞品对比摘要

### Done

#### 项目材料删除闭环（2026-04-21）

- `apps/web` 已为 Project Workspace 的项目材料补齐删除入口：当前在“项目材料”弹层里可直接对每条材料做双击确认删除，不再需要先进入编辑态
- 删除会同步更新项目材料池、项目挂接 ids 和前端会话里的材料选择，避免删完后 UI 仍残留已删除材料的脏引用
- `apps/web` 已把新建 / 编辑 Project 的名称收口成单一“学习主题”字段；当前 `name / topic` 在前端继续同步写入，但用户不再维护两套近义字段
- `apps/web` 已把知识卡详情页的学习 / 复习入口收成状态感知动作：未学 / 学习中只显示“加入学习”，待复习只显示“加入复习”，并支持直接围绕当前知识点启动 session
- `apps/web` 已补两处会话稳定性修复：SSE 收到 `done` 时立即结束运行态；`/threads/{id}/messages` 只在选中 session 初次 hydration 时补拉一次，不再被 session 列表的“刚刚 / 运行中 / 已更新”状态抖动反复触发

#### 运行时 mock 清理（2026-04-21）

- `apps/web` 已从 session 主路径移除前端 `mock runtime snapshot`：未回读到真实 agent 结果时，workspace 现在只展示空态 runtime，不再预置 `decision / plan / activity / writeback`
- `apps/web` 已删除比赛版主路径残留的 `demo.ts / project-workspace-demo.ts`，workspace 默认不再从前端 seed 项目、材料或知识卡启动
- `apps/agent` 已移除 `tools.py` 里的静态 asset catalog / unit catalog：材料摘要、知识点 detail 和 source assets 现在只消费数据库真实对象，缺失时降为空而不是伪造 `asset-* / unit-rag-*`
- `apps/agent` 已把 runtime 里的 RAG 专属题卡/标题/提示模板收回通用知识点编排逻辑，不再对 `unit-rag-retrieval / unit-rag-core / unit-rag-explain` 走隐藏 demo 分支
- `apps/agent` 已去掉默认 `rag-core-unit` 兜底；未显式选中知识点时，learner state 与 learning unit 统一回到通用 `current-topic` 空位语义
- `apps/agent` 已新增第一版 `material-read` tool：材料导入主链不再只吃 900 字 excerpt，而是会把 note/web/PDF 切成可检索 chunk，并把命中的正文片段与 citation 一起供主决策和知识点建议使用；当前仍是本地 chunk 检索版，尚未接向量库
- `apps/agent` 已把材料导入的知识点生成从“固定最多 3 条”改成按材料密度动态决定，当前会在 `0-6` 条内浮动：薄材料不会硬生多卡，结构化提纲或更厚的正文会允许生成第 4-6 条候选知识点
- `apps/web` 已为 project session inspector 补可选 `查看依据` 入口：默认仍只展示材料摘要，需要时才展开查看 `material-read` 返回的正文片段与 citation，不把底层 chunk 列表常驻在主界面

#### 多卡编排 session v0（2026-04-20）

- `apps/agent` 已把 `study / review session` 从单卡 focus 启动改成多卡 orchestration 语义：当前会基于 session 类型、用户首句、主题邻近和知识卡状态生成 `candidate pool / current plan / current focus`
- `apps/agent` 已在 runtime 主链中预加载 session orchestration，并在首次编排后把 `current_focus` 回写到真实 `target_unit_id / knowledge_point_id`，避免前端继续单卡脑补
- `apps/agent` 已将 orchestration 持久化进 `thread_context`，包括当前 plan snapshot 和 `plan_created / plan_adjusted / session_completed` 事件历史
- `apps/web` 已把 runtime snapshot 扩到 `orchestration` 维度，并改成优先跟随后端 `current_focus` 驱动当前学习 session，而不是只看本地选中知识卡
- `apps/web` 已把 session 右栏重新定义成 `当前学习计划`：展示目标、当前小计划、焦点、状态和最近一次调整原因；完整历史走详情态，不在右栏无限拉长
- `apps/web` 已在会话流中补专门的编排事件卡：首次编排和关键改排不再只藏在 assistant 回复里，而是以独立系统卡显式出现
- `apps/agent` 已补 orchestration 构建与持久化测试，当前 `apps/agent/tests/test_session_orchestration.py` 与相关 repository 回归通过；`apps/web` 生产构建通过

#### 真实学习主链与前端主路径收口（2026-04-20）

- `apps/web` 已将 dev tutor fixture 从比赛版主路径移除：正常 workspace / session 页面不再通过 inspector、URL 参数或残留 runtime state 误切到 fixture，真实会话统一只走后端 contract
- `apps/web` 已进一步压短 session 顶部和 loading 文案：去掉一批解释系统机制、重复说明等待阶段的提示字，主路径只保留必要状态词与短占位
- `apps/agent` 已将 `material-import` 产出的知识卡沉淀质量继续收口：新知识卡的 `description / reason` 默认通过 LLM 结构化补全，而不是只靠模板句硬拼；模板文案只作为失败回退
- `apps/agent` 已将选择题 contract 再收紧：题干必须直接落在当前知识点判断上，错误选项要对应真实误解；不再允许“先复述 / 先继续补信息”这类答题策略型选项混进主路径
- `apps/agent` 已将 choice 选项顺序做稳定打散，并避免正确答案长期固定在第一个位置，减少用户形成位置偏置
- `apps/agent` 与 `apps/web` 已补 session / knowledge point 删除闭环：session 右上角只保留一个删除入口；知识卡删除会同步清理相关 learner state、thread deck、suggestion 和 thread 关联，避免删完仍残留脏引用
- `apps/agent` 已手动回刷本地旧知识卡的模板 desc；当前比赛库里的历史知识卡描述不再停留在“围绕材料《...》补齐...”那种硬模板风格
- `apps/agent` 已继续收口材料导入后的 project 回复：当 backend 已经真实提炼出多条知识点 suggestion 时，assistant 文本会优先围绕这些已落库结果组织，而不是继续说“先收成一条”

#### Session 持久化与学习链路收口（2026-04-20）

- `apps/agent` 已将 `project / study / review` 的 request 入口做服务端规范化：带材料的 `project session` 会自动归一到 `material-import`，带 `activity_result` 的 follow-up 会自动归一到 `coach-followup`，不再依赖前端每次都发对 `entry_mode`
- `apps/agent` 已将材料导入型 `project session` 收成真正的结构化产卡链：围绕上传材料提炼出的多条知识点建议会写入 suggestion / knowledge point 持久化对象，而不再只是口头回复“我提炼出 3 条知识点”
- `apps/agent` 已修正 `material-import` 的多知识点落库链：当前 assistant 回复里提到的多条知识点会转成多条 `knowledge_point_suggestion` 并逐条确认，不再出现“口头说 3 条、实际只落 1 张卡”的错位
- `apps/agent` 已取消 `project session` 的低信息 deterministic 拦截主路径；像 `ok / 继续 / hi` 这类短消息默认重新回到 LLM 继续推进，不再被过度误判成模板式澄清回复
- `apps/agent` 已支持 thread 级 `activity deck` 持久化：学习 / 复习整组卡完成后，会把 deck 结果写入 `thread_activity_decks`，并提供 `GET /threads/{thread_id}/activity-decks`
- `apps/agent` 已为旧学习 / 复习会话补回退恢复：若历史 deck 发生在后端持久化之前，会从 `已提交本组学习动作结果...` 那条用户消息恢复出可回看的占位牌组，避免刷新后整组牌组完全消失
- `apps/web` 已改成“点击新建 session 不立即创建 thread”：`研讨 / 学习 / 复习` 都先进入待开始态，只有用户真正发出第一条消息后才创建真实 session，并进入左侧列表
- `apps/web` 已改成学习 / 复习会话优先从后端回读已完成牌组，而不是只靠前端 runtime store；刷新或重新打开会话后，`题卡轨迹` 与右侧 `已完成卡组` 会重新出现
- `apps/web` 已修正跨项目残留上下文：切项目时会清掉旧的默认草稿 prompt 和旧知识卡选择，不再在新项目 placeholder 里残留上一个项目的 RAG 文案
- `apps/web` 已修正本轮挂材发送快照：发送时会锁定本轮选中的材料再组装 request，不再出现 UI 显示已挂材、实际请求却没带 `source_asset_ids` 的错位
- `apps/web` 已将知识卡和相关 session 的联动补成可回读对象：本会话创建或接受的知识卡会回挂到对应回复位置，知识卡详情也能按 `linkedSessionIds` 回读相关会话
- 已在浏览器实跑验证主 demo 链：`上传材料 -> 研讨生成知识点 -> 项目主页回看知识卡 -> 围绕知识卡启动学习 session -> 完成牌组后刷新并重新打开 session 仍能回看 deck`

#### Project 创建流与 System Checkpoint 收口（2026-04-20）

- `apps/agent` 已为 `Consolidation` 增加持久化 snapshot：当前有独立 `project_consolidations` 表，并提供 `GET /projects/{project_id}/consolidation` 与 `POST /projects/{project_id}/consolidation/refresh`
- `apps/web` 已将无感 `System Checkpoint` 内嵌进 `Project Workspace` 顶部项目卡底部：进入项目时先展示上一次 project-level 收口结果，再后台刷新，刷新失败时保留旧结果
- `apps/web` 已补齐“创建 Project 时直接上传本地文件”这条创建流：创建弹层可直接上传本地材料，上传结果会进入新项目材料池，并默认加入初始材料选择

### Earlier Done

#### 本轮页面设计收口（2026-04-19）

- `apps/web` 已将 Project Workspace 顶部项目区收成“左侧项目主信息 + 右侧项目洞察子卡”的稳定布局；项目状态恢复为横向短指标，洞察区改成“材料单列 + 画像/热力图另一列”的更平衡结构
- `apps/web` 已将项目洞察收成卡片预览 + 弹层详情模式：学习画像、复习热力图、项目材料都默认只显示摘要，完整信息统一进弹层承接
- `apps/web` 已统一学习画像的视觉语言：项目洞察预览与详情页都复用同一套三色漂移点和滚动惯性效果，不再出现“外层静态、内层动态”的两套图形
- `apps/web` 已继续收紧交互文案和列表密度：研讨列表移除了重复类型 tag，标题与时间共行；列表折叠态不再保留多余分割线和说明字
- `apps/web` 已把 `新建项目` 改成正式 modal，而不是在页面正文里插入一张创建卡片；`知识卡详情` 也继续保持弹层查看
- `apps/web` 已统一弹层关闭按钮位置：当前 `新建项目` 与 `知识卡详情` 的关闭按钮都收回卡片内部，不再悬空漂在弹层外
- `apps/web` 已放开项目编辑标题：Project 编辑态现在可以直接修改项目标题，而不再只允许改 topic / description / rules
- `apps/web` 已将编辑态与创建态底部按钮宽度收紧到固定尺寸，避免 `保存 / 取消 / 创建项目` 横向拉满破坏版面比例
- `apps/web` 已将 `研讨` 的创建时机与 `学习 / 复习` 对齐：点击入口只进入 pending intent / 准备开始态，只有在用户真正提交第一条消息后才创建 session
- `apps/web` 已移除“创建 Project 自动附送初始研讨空 session”的旧行为，避免页面出现无内容的预建会话
- `apps/web` 已将产品上位叙事从“按项目组织”收口为“面向持续学习任务的 AI 学习编排系统”；`Project / 工作区` 现在只作为比赛 demo 的主案例承载方式，不再在前端通用语义里被写成产品边界

#### 本轮方向确认

- `apps/agent` 已把 `/runs/v0/stream` 的热路径再收一刀：当 `main_decision` 已带回稳定 `reply + plan` 时，stream 直接复用 bundled reply，不再额外再打一轮 reply LLM
- `apps/agent` 与 `apps/web` 已把 stream phase 扩成 `preparing-followup / writing-state` 两段，reply 出来后到 activities / state-patch 落地前，中栏会继续显示“正在整理后续动作 / 正在写回状态”
- `apps/web` 已把整组学习卡提交后的 synthetic follow-up message 压成短摘要，并改成中栏紧凑 note；不再把完整卡组结果当成长段用户对话展示
- `apps/web` 已继续增强学习卡即时反馈：当前错题会触发更强的震动/低音提示/红色摇动，对题会触发回弹和亮色反馈
- `apps/agent` 已把 `study / review` 的活动主路径切到 LLM 实时生成：当前优先消费 `main_decision` / `bundled response` 直接返回的 `activities`，只有模型没给出稳定卡组时才回退到模板 activity builder
- `apps/web` 已撤掉 mock runtime snapshot 里的预置学习卡，避免在 backend 真流已接通后，前端 seed / fallback 状态继续泄漏 demo 题卡
- `apps/agent` 已把 choice activity contract 扩成 backend-owned 正确性结构：每个选项现在显式带 `is_correct / feedback_layers / analysis`，前端不再自己猜正确项或错误分析
- `apps/web` 已把学习卡交互改成“点选即判、错了继续、对了自动进下一张”的强反馈节奏；多次纠偏轨迹会一并记进本轮 card deck，而不是中途反复触发 agent
- `apps/web` 已把完成的 card deck 收进右侧 inspector，可回看每张卡的尝试次数、最终作答，以及错误选择对应的分析
- `apps/agent` 已把 `project materials` 升成真实持久化对象：当前 repository 有独立 `project_materials` 表，FastAPI 已提供 `GET /projects/{project_id}/materials` 与 `POST /projects/{project_id}/materials/upload`
- `apps/web` 已打通第一版真实材料上传：当前可在 `Edit Project Meta` 和 `project session` 材料 tray 中上传本地文件；上传结果会写回当前 project materials、在页面刷新后回流，并在 `project session` 里真正进入 `source_asset_ids` / asset summary / agent runtime
- `apps/web` 已收正 `project session` 的默认材料语义：新建 `project session` 不再自动带 demo 默认材料；新建 Project 时选中的初始材料会进入该 Project 的材料池和初始 project session
- `apps/web` 已把 session 边界继续收死：`project session` 才显示材料入口和 project 级 inspector，`study / review session` 不再支持挂 project materials，也不再在右栏展示 project chat 风格的“当前知识点 / 材料 / 复习”混合面板
- `apps/web` 已把学习动作 loop 改成整组卡组节奏：当前会先在本地完成一组 `activities[]`，再把整组结果作为一次统一输入回传给 agent，不再“一做完一张卡就触发一轮新回复”
- `apps/web` 已修正学习卡提前出现的问题：agent 回复未完成时，中栏只展示等待态和文本流，不再在 assistant 还没回完前提前把学习卡片插出来
- `apps/agent` 已将学习动作 contract 从单张 `activity` 扩成整组 `activities[]`，`graph_state` 与 stream event 都会带 card deck；`graph_state.activity` 仅保留为首张卡兼容字段
- `apps/agent` 已将 study / review session 的第一版 activity 收成 choice-based 卡片，并把非 project session 的材料上下文预取收掉，避免 study / review 被 thread context 里的旧材料拖慢或污染
- `apps/web` 已收掉中间对话流里的 `Agent` 文本标签；assistant 回复区域改为纯内容呈现，避免继续把系统回复做成聊天角色展示
- `apps/web` 已为等待回复补上真实流式等待态：当前会消费 backend typed `status` 事件，并在中栏显示带循环动效的阶段提示，不再用静态占位文案硬撑
- `apps/web` 已修正 session request contract：当前会显式把 `session_type` 发给 agent，且 `project session` 不再默认塞 fallback `target_unit_id`
- `apps/agent` 已将 `session_type` 正式接进 runtime：`project / study / review` 三类 session 不再只停留在前端标签；`project session` 不再下发学习动作卡，knowledge point suggestion 仅在 `project session` 里触发，`review session` 也会优先保持回忆校准语义
- `apps/agent` 已继续把 `project session` 收成真正的 project chat：低信息输入（如 `hi / 继续 / 在吗`）会直接走 deterministic project-chat 澄清，不再进入学习诊断、题卡编排或 learner state 写回
- `apps/agent` 已修正 reply 生成链路里的用户消息传递：`compose_response` / `stream reply` 现在传入的是纯 `message.content`，不再把整个 `Message(role=..., content=...)` 对象塞进 prompt
- `apps/agent` 已把 system prompt 结构升级成“共享 base prompt + 按 `project / study / review` 分轨的 session prompt”，不再只靠在同一份 prompt 里追加 `session_type` 说明
- `apps/agent` 已把 `project session` 的默认语义进一步收成“学习方向 / 主题讨论 / 材料线索 / 知识点更新”四类推进目标；prompt、template fallback、low-info 澄清文案和 session guidance 摘要不再退回空泛的 “继续 project 讨论”
- `apps/agent` 已为 `study / review session` 增加 capability / meta guard：像“你可以做什么”这类消息会先返回当前 session 的能力说明，不再直接掉进学习卡 / 复习卡
- `apps/agent` 已为 `/runs/v0/stream` 补 typed `status` 事件：当前顺序是 `status -> status -> diagnosis -> ...`，前端可以在 diagnosis 前就拿到阶段反馈
- `apps/agent` 已把 `/runs/v0/stream` 的 reply 主路径改成真实 `stream_assistant_reply`：stream 端点不再把 bundled reply 拿回后本地切片伪装成 `text-delta`
- `apps/agent` 已顺手压缩主决策 prompt 里的 observation 摘要长度，减少结构化主调用里无效上下文膨胀；首个 typed event 已不再等到 diagnosis 才出现
- `apps/web` 已收掉 `project session` 的 fallback / mock activity 泄漏：当 backend 不发 `activity` 时，前端不再把 project chat 渲染成“先做题再继续”的受约束态
- `apps/web` 已修正“assistant 文本提问 + pending activity 卡组”同时显示的问题：当前有待完成卡组时，中栏不再把同一轮 assistant 原文和卡组并排当成两套指令
- `apps/web` 已修复 agent 健康探测与 session 数据同步里的重复请求问题：`useAgentHealth` 与 `useSessionDataSync` 不再依赖每次 render 都变化的整块 workspace data，并对 abort cleanup 做去重处理，避免 `/health`、`inspector-bootstrap` 等接口因 render cleanup 反复重发
- 明确新增一条团队级实现约束：不允许把过多逻辑持续堆进单个文件；这条规则同时适用于前端、后端和 agent，`App` / page / screen / endpoint / graph 入口默认只负责编排，领域逻辑、adapter、repository、prompt 和可复用实现细节必须按职责拆分
- 已新增 repo-local `clean-code-guardrails` skill，并接入项目技能清单，用来在前端、后端和 agent 里显式检查单文件职责漂移与入口文件过载
- `apps/web` 本轮继续把 session 工作区从 `App.tsx` 中拆开：session 视图已独立成 workspace/thread/inspector 组件，复习热力图与 session runtime helper 也已移到独立 domain 模块，`App.tsx` 进一步收敛为页面编排与状态 wiring
- `apps/web` 已进一步把 `workspace` 和 `session` 相关文件按 feature folder 收进 `app/workspace`、`components/workspace`、`components/session`，同时去掉一批冗长的 `project-workspace-*` / `project-session-*` 命名；当前 `apps/web/src/app` 与 `apps/web/src/components` 下文件均控制在 500 行以内
- 团队实现约束继续补齐：开发前默认先匹配对应的 best-practice / framework / project skill，再按 skill 落代码；前端跨组件共享的客户端状态默认使用 Zustand，组件内临时状态继续用 React state
- 团队协作规则补齐为全局显式约束：改动默认按小步、稳定、可验证的切片推进，每完成一段可构建、可 review 的改动就尽快单独 commit
- 团队 PR 规则补齐为显式约束：提 PR 前先补齐对应 docs 更新，并先完成一轮自 review，再进入正式 reviewer 流程

- 基于一轮产品讨论，将当前 MVP 方向收敛为 project-centric learning workspace，而不是以单条 thread 为中心的 tutor 界面
- 明确当前产品主对象收敛为 `Project / Knowledge Point / Session / Learning Profile`
- 明确创建 Project 时必须先确认学习主题，并允许用户直接提供初始材料；AI 自动找资料不作为第一版主链路前提
- 明确每个 Project 拥有项目级 memory、项目级 learning profile，以及一组扁平 knowledge points
- 明确知识点是项目内最小学习单元；学习和复习都围绕知识点组织，不先做知识点层级关系
- 明确知识点卡片只负责浏览和状态展示，真正作答发生在 `study session / review session`
- 明确第一版学习 / 复习形式先收敛为少量高信号题卡，不先做简答题和开放式多轮对练
- 明确 `project session` 通过显式新建进入；系统不自动切分 project session
- 明确 session 类型显式分为 `project / study / review`
- 明确 project 页默认优先展示 knowledge points 工作台；session workspace 只在用户明确进入某个 session 后展开
- 明确 knowledge point 详情页采用独立跳转，而不是在主工作台持续维持四块并列信息
- 明确学习画像只做 project 级聚合画像，主要服务编排；用户侧只看轻量摘要并提供轻量反馈
- 明确知识点新增规则：材料导入可批量生成，聊天中新知识点默认先建议、再确认
- 明确知识点支持 archive；第一版由系统建议、用户确认后执行
- 明确 project 主题不相关的聊天要被主动提醒，且不更新 project memory、不新增知识点、不触发学习/复习编排
- 补充 `Project Workspace` 的 UI reference：明确 `App Home / Project Workspace / Knowledge Point Detail` 三层页面、默认浏览态与 session 展开态的布局和关键交互
- 将并行开发前需要统一的共享边界收成流程文档：冻结核心对象、材料模型、activity/tool-result schema、运行态 `run_id`、提交 contract 和页面信息架构，作为并行开发 source of truth
- 更新 `pr-description` skill：默认输出更详细的中文 PR 描述，明确要求在 `摘要 / 演示 / 验证 / 风险` 中交代背景、验证范围和共享影响
- 将 `docs/memory/decision-log.md` 进一步瘦身为少量长期有效的活跃决策；协作流程、阶段性 UI 取舍和实现过程类记录从主 log 主入口移出，并在 archive 留 slimdown 记录

#### 已落地实现基线（部分仍属旧 thread-centric 过渡实现）

- 初始化 repo 并接上 remote
- 搭了最小可运行的 web demo，并迁移到 `apps/web`
- 明确三人协作的基础规则
- 建立了 `docs/memory/` 作为长期记忆层
- 新增项目级 skills，用于统一 onboarding、React、TS、前端设计约束
- 将产品表述统一为"AI 学习编排系统"
- 明确科学复习在系统中是记忆调度子能力，而不是产品本体
- 建立 `apps/agent` Python 骨架，承接后续 LangGraph 编排
- 将当前比赛 demo 收敛到最小 agent loop
- 明确 `Review Engine / Agent Memory / Consolidation` 三层边界
- 上一轮实现基线按 `project / thread` 组织学习上下文，为当前 project-centric 重构提供了可运行底座
- 明确技术方向切到"受约束单 agent + LangChain / LangGraph 最小接入"
- 新增 `branch-workflow` 项目级 skill，把开分支、改分支名和 PR 协作约束变成可触发流程
- 明确 Vercel AI SDK 属于 web 交互层，Python + LangGraph 继续作为核心编排层
- 明确 web 与 agent 当前采用事件流协议，先收敛 `text-delta / diagnosis / plan / state-patch / done`
- 锁定当前比赛版主案例为"AI 工程师围绕真实项目学习 RAG 系统设计"
- 明确当前比赛叙事只服务于 project-backed learning，而不是泛化 all-in-one 学习平台
- 明确当前 demo 必须让编排过程可见：至少展示输入上下文、学习状态、动作理由、路径输出和状态回写
- 明确比赛版主案例只是证明路径，不改变长期产品的扩展方向
- 将 web demo 数据统一收敛到 RAG 主案例，不再并列展示跨学科样例
- 将主案例映射成更可信的状态来源、诊断信号和回写预览
- 将编排证据链做成默认可见输出，并把 planner explanation 结构化为主决策与写回预览
- 完成一轮 web 前端首页重构，强化过渡态里的"项目线程 -> 诊断 -> 动作选择 -> 学习路径 -> 回写"叙事结构
- 上一轮首页信息架构曾收敛为更克制的 codex-style workspace：左侧 `project / session` 侧栏，中间保留当前 thread 必要内容，右侧放学习画像、复习系统和项目特有 inspector
- 当前 workspace 的视觉规则已收敛为"轻选中态 + 中性色主导 + 侧栏单行排版"，不再使用大面积黑色 active 和多彩状态块
- `apps/web` 已接入真实 `/runs/v0` 结果，可用本地代理和运行面板把 mock 证据链切到 agent 返回的 `diagnosis / plan / state-patch`
- `apps/web` 已正式接入 `shadcn/ui` 基础组件，当前 workspace 的按钮、卡片、徽标、滚动区和输入区不再是纯手写 primitive
- `apps/web` 已正式接入 Vercel AI SDK 的 `useChat + custom transport`，中间 thread 区开始按消息流方式承接 `/runs/v0` 返回，而不是只靠本地面板状态拼接
- 为本地前后端联调补上 Vite `/agent-api` 代理与 agent CORS 默认配置
- 前端当前已收尾到可提 PR 状态：当前 workspace 支持 `project -> sessions` 导航、`新建 project / 新建 session`、project 展开收起、宽屏三栏稳定布局，以及 agent `500` 时的非崩溃错误态
- 当前架构讨论已收敛到可开工状态，并明确 SQLite 状态层与启发式 `Review Engine`
- 完善 `state.py` 数据模型：双轨 LearnerState + 6 个领域模型 + 2 个枚举
- 定义 agent tool schema：4 个最小必要工具 + mock 实现 + TOOL_REGISTRY
- 定义 agent guardrail schema：5 条行为约束规则 + 统一检查入口
- 搭建 LangGraph 最小编排图：5 个节点 + StateGraph + 规则 mock 实现
- 将 `learn-engine` 分支上的 agent contract 对齐到 `AgentRequest / diagnosis / plan / state-patch / StreamEvent`
- 在 `apps/agent` 补上当前 runtime、SQLite repository 与 FastAPI `/runs/v0` / `/schemas` / storage endpoints
- LangGraph 编排图已切到 `load_context -> diagnose -> decide_action -> maybe_tool -> compose_response -> writeback`
- `load_context` 已可读取 SQLite 中的 recent messages 与 prior learner state 作为本轮基线
- 为 runtime、graph、API、repository roundtrip 补上 10 个测试，当前全部通过
- 明确当前默认按学习引擎 / 前端 / 产品叙事三条主线并行推进，并要求每次新开工先完成 workstream routing
- 丰富 `maybe_tool` 的 4 个 tool intent：asset-summary / unit-detail / thread-memory / review-context 全部从 stub 升级为结构化上下文输出
- 独立化 `Review Engine`：从 runtime 内联逻辑拆为独立模块，实现 6 条启发式规则 + 间隔调度 + 回忆成功/失败处理
- `ReviewPatch` 和 `review_state` 表增加 `review_count / lapse_count`
- 新增 25 个测试（12 tools + 13 review engine），总计 35 个全部通过
- 将 `diagnose_state()` 从 if-elif 瀑布升级为综合 action scoring 评分模型
- `build_signals()` 支持多轮信号累积 + prior state 趋势检测
- `estimate_learner_state()` 改为 confidence 加权 delta + 动态 confidence
- 新增效果评估：检测上一轮动作是否改善对应指标，无效动作自动降权
- 新增 `POST /runs/v0/stream` SSE streaming endpoint，并已改成真实按步骤推送：diagnosis → text-delta → plan → state-patch → done，不再先完整执行再一次性返回
- 新增 19 个测试（15 决策路径 + 4 SSE），总计 54 个全部通过
- `apps/web` 请求已按当前 `project / session` 真实绑定到 agent `project_id / thread_id`，不同 session 不再共用后端线程状态
- `apps/web` 已切到真实 SSE 消费 `/runs/v0/stream`，thread 区改为跟随后端流式事件逐步渲染
- `apps/web` 已将中间学习线程里的编排证据收回，只保留右侧 inspector 作为状态与监控面板
- `apps/web` 的材料入口已收成单线程里的随时加材料 tray，用户不再需要在"问答 / 材料"之间切模式
- `apps/web` 中栏输入区已收成单一输入框 + 内嵌发送按钮，thread 与 inspector 滚动区默认显示可见滚动条
- `apps/web` 左栏已收敛为更紧凑的 codex-style workspace 导航：project 用图标行呈现，session 只保留标题级信息
- `apps/web` 的学习画像展示已收回到真实 learner state / state source，不再由前端根据运行态二次生成“系统画像”判断
- `apps/web` 的复习系统已新增 GitHub-style 近 5 周复习热力图
- `apps/web` 主布局已收敛为基础态 + `lg` 两段响应式，不再继续细分更碎的宽度区间
- `apps/web` 的左栏 project 已改为文件夹开关图标，并为 session reveal 补上轻量展开收起动画
- `apps/web` 的 agent 输出已默认收成核心摘要，长解释与证据链需要显式展开，用户输入与系统输出的视觉层级已拉开
- `apps/web` 的右栏已重构为监控型高信息密度面板，当前聚焦 session、learner、review 和 materials 四组状态
- `apps/web` 中栏已进一步收敛到"只有用户输入保留卡片，系统输出与诊断改走无边框信息流"，同时空白 session 不再显示解释性提示文案
- `apps/web` 现已在页面加载时主动探测 agent `/health`，并会为已选 session 尝试回读持久化 learner state；顶部状态徽标不再把"未 hydrate 的前端 fallback"误显示成后端断连
- `apps/web` 已将学习画像从前端角色猜测收敛为基于真实 learner state / diagnosis 的动态画像摘要，不再把预设 demo profile 注入 agent prompt
- `apps/web` 已将复习热力图切到真实 review inspector 数据，热力图单元基于持久化 review event / scheduled review 渲染，而不再按当前 session 消息数脑补
- `apps/web` 已补 project 级复习热力图回读：项目主页现在会按当前 project 下的真实 review sessions 预取 `review inspector`，不再只在打开某个相关 session 后才局部回填
- `apps/web` 已将材料面板切到真实 asset summary context，右栏默认显示后端返回的材料摘要、关键概念和 excerpt，而不是只靠 fixture 文案拼接
- `apps/web` 已补上 session 级 inspector bootstrap / thread context 读取，首屏 hydration 改为一次性拉取 `thread_context / learner_state / review_inspector`
- `apps/web` 的 entry mode 与 source asset 选择已改成按 session 维度维护，切换 session 时不会再串用上一个 thread 的材料选择
- `apps/agent` 已补充 `thread_context` / `review_events` 持久化，以及 `assets/summary`、`review-inspector`、`inspector-bootstrap` 读取接口，用于支撑前端 inspector 真状态
- 已补 `favicon` 与首屏 hydration 循环修正；浏览器验证下页面可正常加载、材料入口可展开、console 无业务错误
- 重新整理 `docs/` 结构：根目录保留 operating docs，流程文档下沉到 `docs/process/`，参考材料下沉到 `docs/reference/`
- 生成 `docs/reference/agent-state-design.md` 设计文档
- 将 `docs/memory/decision-log.md` 收敛为活跃决策薄层，历史条目归档到 `docs/archive/decision-log-history.md`
- 将路线图并入 `docs/plan.md`，不再单独维护 `reference/backlog.md`
- 将 demo 展示规则并入 `docs/reference/competition-defense-kit.md`
- 将科学复习相关产品表述收敛到 `docs/reference/product-brief.md`
- LLM 接入全链路改造（A/B/C 三层）：信号提取 + 诊断决策 + 路径规划 + 回复生成全部由 LLM 驱动
- 架构修正为 LLM-first：LLM 是核心 pedagogical agent，规则仅作为 guardrails；兼容的 LLM API key 是启动必须项
- Guardrails 从 advisory 升级为 blocking，违规时在 LLM 诊断上直接修正（不 fallback 到规则）
- 修复 review engine 的 `next_review_at` 传参问题，规则 4 恢复生效
- 状态数值边界保护：delta 衰减 + 同类信号重复衰减
- 新增 26 个 LLM + guardrail / provider 兼容测试，当前 agent 全量 97 个全部通过
- `build_llm_client()` 切到 OpenAI-compatible 兼容层，默认接智谱 `glm-5`，同时保留 OpenAI 旧环境变量兼容
- 智谱运行时默认关闭 `thinking`，结构化阶段启用更严格的 JSON 输出约束；LLM HTTP client 默认不继承代理环境变量，减少本地代理/证书链导致的空正文和 TLS 问题
- `/runs/v0/stream` 已切到真实流式执行：API 直接消费 runtime 事件生成器，连接建立后会立即打开 SSE；当前事件顺序仍为 `diagnosis -> text-delta -> plan -> state-patch -> done`
- agent 主路径已将 `signal extraction + diagnosis` 合并为一次 bundled LLM 调用；正常链路先从 4 次模型请求降到 3 次，并为后续单次主决策收敛打底
- `apps/agent` 已继续把 `reply + plan` bundling 成一次结构化调用；在 `needs_tool=true` 的链路上，sync / stream 当前优先走 `main_decision / bundled diagnosis -> bundled response`，主链路收敛到 2 次主模型调用；bundle 失败时仍回退到旧的 split path
- `apps/agent` 已补 `main_decision` 单次主决策调用：当 `diagnosis.needs_tool=false` 时，sync / stream 会在同一次主调用里同时产出 `signals + diagnosis + reply + plan`，无工具路径已收敛到 1 次主模型调用
- `apps/agent` 已继续收敛 tool/session loop：`material-import` 会在主决策前预取 `asset-summary`，`coach-followup` 会预取 `thread-memory`，review 倾向会预取 `review-context`，带 `target_unit_id` 的问答会预取 `unit-detail`；当这些预取上下文已经足够时，`main_decision` 不再被硬编码强制进入 `needs_tool=true`
- 完成真实 LLM API 端到端验证：当前 `real_llm` 套件覆盖基础问答、混淆场景、材料导入和 SSE 流式 4 个端到端用例，在本地生效 provider 配置下全部通过
- 新增 `XIDEA_LLM_FORCE_STREAM` 环境变量，适配要求所有请求 `stream=true` 的 API 代理
- 为所有 LLM 调用添加按步骤标记的计时日志（`bundled_diagnose / generate_reply / stream_reply / build_plan`），每条日志包含 model、provider、耗时(s)和输出字符数
- 当前 agent 全量 142 个测试全部通过（138 mock + 4 real LLM）
- 已确认当前 `3` 次串行 LLM 调用 + 展示型 `StudyPlan` 属于过渡实现；下一阶段将对齐成熟 agent 方案，收敛为"预取上下文 -> 单次主决策调用 -> tool / activity loop -> 状态回写"
- `apps/web` 中栏已新增 activity-first 学习动作卡：当前会优先把 agent `diagnosis / plan` 归一化成可执行动作，并支持在对话里直接完成辨析 / 回忆 / 导师追问后，把结果回传给现有 agent 对话流；学习动作卡已从固定底部区块收成跟随最后一条 agent 回复出现的 inline card
- 已补充共享约束：当前前端的 activity-first 卡片仍是过渡适配；长期形态应由 agent 在消息流中发出结构化 activity / tool result 事件，前端按事件插 card，而不是固定保留整段学习动作 / 路径 / 证据面板
- 已补充共享约束：当 activity 是当前必须完成的学习动作时，主输入区不应继续开放自由聊天；当前 web 已补上"完成当前动作 / 跳过当前动作"的 gating。tutor agent 的专门 system prompt 仍记录在后续实现项中
- `apps/web` 现已补充 dev-only tutor fixture 面板：可以本地切换"边界辨析 / 主动回忆 / 导师追问 / 提交报错 / 无卡片回复"等场景，用于打磨 activity 插卡、gating 和失败回滚，不依赖后端联调
- `apps/web` 用户侧已收掉中间学习线程里的编排证据区，但保留右侧 inspector 作为状态与监控面板；学习动作卡当前默认只保留题干、选项或输入框与提交 / 跳过
- `apps/web` 的选择题 activity card 已进一步收成"题干 + 选项 + 提交 / 跳过"，不再把 objective / support / evidence 这类内部编排字段直接展示给用户
- 已整理一版可借鉴的学习模式 feature 清单，当前优先参考 `ChatGPT Study Mode / Claude 教育场景 / Gemini 学习工具` 的轻交互能力：quiz、flashcards、study guide、hint、more questions、作答后短反馈
- 已澄清：`flashcards`、quiz、study guide、guided QA 都只是候选学习形式，不是产品目标本身；长期主线仍是"多模态输入 + 多类型学习 + 类 Anki 的 SRS 复习系统"
- `apps/web` 已将"问答 / 材料"互斥入口收敛为单线程里的随时加材料 tray；当前材料以附加上下文方式挂进这一轮，不再要求用户先切模式
- `apps/web` 已补多张 learning activity 的 deck 视觉和 dev fixture；当前可以本地预览一组连续小卡叠放在最后一条 agent 回复后，并按顺序一张张翻下去
- 已确认下一步学习体验增强优先项之一是 Duolingo 风格的答对 / 答错 / 跳过 / 翻卡音效与动效，先记入 backlog，后续再实现
- 已确认前端新增学习交互需要同步反推后端 tutor prompt 和 event contract；否则只会出现 UI 有壳、agent 不会稳定配合的落差
- 已将这轮前端交互对后端的具体支撑要求补进 reference：包括随时加材料、card deck、作答 verdict / 短反馈、以及 tutor prompt 的回合节奏要求
- `apps/web` 已将主页面切成 `App Home -> Project Workspace -> Knowledge Point Detail` 三层页面，并把默认进入 project 时的主区改成 knowledge point list，而不是自动展开 session
- `apps/web` 当前已实现 project-centric workspace 的两种核心态：默认浏览态显示 profile summary + knowledge point grid，只有用户显式进入 `project / study / review` session 后才展开消息工作区
- `apps/web` 已将 project-centric 的前端共享类型与 seed 数据从 `App.tsx` 抽到独立 `domain/data` 模块，并让 `More` 入口承载 project 级 meta 面板，开始补齐 special rules / materials / session summary 这些二级信息
- `apps/web` 顶部搜索现已接成真实过滤：首页按 project 过滤，workspace 浏览态按 knowledge point 过滤；knowledge point detail 也已支持本地编辑 title / description 并即时写回
- `apps/web` 已将 session card、meta panel、metric tile、knowledge point card 等展示原语抽到独立组件模块，`App.tsx` 继续收敛为状态与页面编排层
- `apps/web` 已把 `新建 Project` 从占位按钮补成正式表单流：现在可以录入 project 名称、主题、描述、special rules 和初始 materials，并同步生成初始 project session
- `apps/web` 当前已把 project materials 升成 project 级本地状态：`Project Meta` 面板里可以继续编辑主题、描述、special rules 和材料池，不再只能在创建时一次性录入
- `apps/web` 已将 `study / review` 的启动改成先进入待开始卡，只有用户发出第一条真实消息后才懒创建对应 session，不再点按钮就立即新建空 session
- `apps/web` 已将待开始卡和 session 内材料 tray 对齐到 project 级材料池：当前 session attachment 只能从当前 project materials 里选择，不再直接从全局 demo assets 任意挂载
- `apps/web` 的 project-centric 前端共享模型已进一步收口：UI 侧 session 关联字段从 `unitId` 统一改为 `knowledgePointId`，减少旧 thread/unit 心智继续外溢
- `apps/web` 当前已把浏览态知识点卡片收成整卡可点击，并补回掌握度图形、学习状态/复习时间/更新时间 tag 以及更清晰的 session 类型标签，提升 workspace 可读性
- `apps/web` 首页左侧 `All Projects / Recent / Due Review / Archived` 现已接成真实筛选，不再只是静态占位按钮；首页 `Continue` 卡会跟随当前筛选结果切换
- `apps/web` 右栏已补上 `Review Engine` 监控区，当前会直接展示近 5 周复习热力图、最近复盘和下次安排，不再只保留内部 helper 未落到 UI
- `apps/web` 的 `Knowledge Point Detail` 已补复习热力图，并把 archive 从一键切状态收成确认后执行的交互，先让知识点生命周期更接近正式产品心智
- `apps/web` 已将 session 右栏从监控式 inspector 收成更轻的 knowledge-point context rail，主叙事改为“当前相关知识点 / 本轮上下文 / 复习提示 / 材料上下文”，避免正式 demo 继续被监控面板抢走注意力
- `apps/web` 已将 knowledge point archive 从“通用手动按钮”收口为“系统建议归档 -> 用户确认接受建议”，浏览卡与详情页都会显式展示归档建议；未收到建议前不再默认给出归档入口
- `apps/web` 已在 `project session` 顶部补上 `topic / rules` 快捷入口，用户在会话中就能直接打开 `Project Meta` 面板，不必退回浏览态再改 project 叙事
- `apps/web` 已在 session 右侧的相关知识点卡片上补上“查看 / 编辑”双入口，project chat 中涉及的知识点现在可以直接进入详情或编辑态，补齐“知识点轻量编辑”路径
- `apps/web` 已移除 `project chat` 的本地知识点 suggestion heuristic；当前可直接消费 backend 发出的 `knowledge-point-suggestion` 事件，不再需要本地猜新增知识点
- `apps/web` 已移除把 `diagnosis / plan` 归一化成 activity card 的过渡逻辑；当前学习动作只消费 backend 显式 `activity` 事件
- 已补一份 backend / agent 实施文档，明确当前 web 对接所需接口、stream 事件、repository 扩展和 acceptance checklist，供新开的学习引擎 session 直接照着实现：`docs/reference/learning-engine-backend-integration.md`
- `apps/agent` 已在 `load_context` 主决策前预取 `project context`：优先从 repository 读取 project topic、thread context 与 recent messages，缺失时再回退到 request 输入
- `apps/agent` 已为 `/runs/v0` 与 `/runs/v0/stream` 补显式 `activity` 事件；当前先输出单个可执行 activity，web 不再需要把 `diagnosis / plan` 归一化成本地 activity 卡片
- `apps/agent` 已将 `knowledge-point-suggestion` 扩到 create + archive 两类事件：在 project chat 且未绑定 target unit 的概念边界混淆场景下，会发保守的 create suggestion；当已有 knowledge point 达到稳定区间且复习压力足够低时，会发 archive suggestion
- `apps/agent` 已补 pair-aware project-level dedupe：类似 `embedding 与 reranking` / `reranking 与 embedding` 的边界标题按顺序无关去重，不会重复生成 suggestion 或 knowledge point id
- `apps/agent` 已补 project-level off-topic guardrail：命中明显偏题消息时会在 runtime 前置短路，不调用主诊断 LLM、不发 learning/review activity、不发 create/archive suggestion，也不写 learner/review 状态
- `apps/agent` 已补 `POST /projects/{project_id}/knowledge-point-suggestions/{suggestion_id}/confirm|dismiss`；confirm create 会写入 `knowledge_points / knowledge_point_state`，confirm archive 会归档对应 knowledge point/state，dismiss 只更新 suggestion 状态，两个 endpoint 都保持幂等
- `apps/agent` 已补 typed `activity_result` contract：`AgentRequest` 现可在同一 `/runs/v0` 通道携带 `exercise-result / review-result`，并作为独立 observation 进入 runtime
- `apps/agent` 已新增 `project_memories / project_learning_profiles` 最小持久化对象，并在 `build_project_context()` 中预取到主决策上下文；当前会和 source assets / thread memory / review context 一起进入同一 project summary
- `apps/agent` 已把 `exercise-result / review-result` 接到 writeback：学习/复习结果现在会更新 `KnowledgePointState`、`ReviewState`、`ProjectMemory` 和 `ProjectLearningProfile`；off-topic 命中时仍阻断这些写回
- 已补 bundled response 回归测试：当前 runtime 会优先验证 2 次主调用路径，bundle 失败时再回退到旧的 reply/plan split 路径
- 已补 `main_decision` 回归测试：当前 runtime 会优先验证无工具路径的单次主决策调用；如果 `main_decision` 或其结构化 payload 不可用，再回退到 staged diagnosis / bundled response
- 已补 preloaded tool context 回归测试：`material-import` 会复用前置 `asset-summary`，review 请求会复用前置 `review-context`，常规问答中的 `unit-detail` 也会在 `needs_tool=true` 时复用，不再重复拉取
- 已同步修正文档漂移：`docs/plan.md` 中的 suggestion contract / off-topic / archive rule 已改成完成态，避免继续把已做完的项当成下一步
- 已补 activity result / bundled response / project memory / learning profile / dynamic tool preload 回归测试；当前 mock 主套件为 `138 passed, 4 deselected`，`real_llm` 套件为 `4 passed`
- backend owner 已补 `Project / Session / ProjectMaterial / SessionAttachment` 的正式 schema、SQLite 表结构与 migration；当前 `projects` 扩成 `title / description / special_rules / status`，`threads` 扩成 session 基础字段，并新增 `project_materials / session_attachments`、project memory/profile 的正式持久化字段
- backend owner 已补最小 `POST /projects`、`GET /projects/{project_id}`、`PATCH /projects/{project_id}`，Project 创建时会同步 bootstrap 初始 project session、materials、session attachments、project memory、learning profile 与第一版 knowledge points
- backend owner 已补 `GET /projects` 轻量列表接口，并把 project bootstrap 的 id 生成、初始知识点与 memory helper 从 `repository.py` 抽到独立模块，避免 repository 继续吸收 domain 规则
- backend owner 已补 `GET /projects/{project_id}/knowledge-points`、`GET /projects/{project_id}/knowledge-points/{knowledge_point_id}`、`PATCH /projects/{project_id}/knowledge-points/{knowledge_point_id}`；当前 backend 已接住知识点详情读取与 `title / description / source_material_refs` 轻量编辑，并在 repository 层校验 material 引用合法性
- backend owner 已补 `POST /projects/{project_id}/sessions`、`GET /projects/{project_id}/sessions`、`GET /projects/{project_id}/sessions/{session_id}`、`PATCH /projects/{project_id}/sessions/{session_id}`；当前新 session 会正式落库，session patch 已支持 `title / status / focus_knowledge_point_ids / project_material_ids` 更新，并同步 `session_attachments + thread_context.source_asset_ids + project_memory.open_threads`；session 列表也已改成按最近更新时间倒序
- backend owner 已补 session-scoped 读取 alias：`/projects/{project_id}/sessions/{session_id}/recent-messages`、`/context`、`/inspector-bootstrap`、`/units/{unit_id}`、`/units/{unit_id}/review-inspector`；当前旧 `/threads/*` 路由仍保留兼容，但 API 对外口径已可以先向 `project/session` 收敛
- frontend / backend 已打通第一版真实连调：`apps/web` 当前会优先从 `/projects` + `/projects/{project_id}` + `/projects/{project_id}/sessions/{session_id}` hydrate project / knowledge point / material / session 实体，并把 `create project`、`edit project meta`、`create session`、`edit knowledge point` 接到真实 backend；当前 `/runs/v0` 里的 `target_unit_id` 也已改成跟随后端 knowledge point id，而不是继续绑 demo `learningUnits`
- 当前前端仍保留 2 个临时降级：project material 可选池仍会合并 demo assets 作为 seed catalog；knowledge point archive 仍是本地切换，尚未接正式 backend archive/confirm 流程
- 已补 backend bootstrap / update / list / session create / session patch / session alias read / knowledge point edit / legacy schema migration 回归测试，并补跑 `apps/agent` 非 `real_llm` 全量回归；当前 mock 套件为 `158 passed, 4 deselected`

### In Progress

#### 当前两人并行拆分（2026-04-18）

- 当前前端已开始接真实 project/session contract，但仍不作为独立并行主线；下一阶段主要等待 backend / agent contract 继续稳定后再集中收 `typed activity_result`
- backend owner 当前主改 `state.py / repository.py / api.py`，负责对外 schema、持久化对象、Project 创建 / bootstrap 与 session / material contract
- agent owner 当前主改 `runtime.py / llm.py / tools.py / activity_results.py / review_engine.py / knowledge_points.py`，负责主决策链路、tool loop、知识点生命周期与 writeback
- `state.py` 是当前共享热点文件，默认只由 backend owner 主改；agent owner 通过字段清单或小 PR 配合，避免两人同时大改 contract
- 当前推荐落地顺序已收敛为：先 schema / repository / API，再 runtime / prompt / writeback，最后再接前端 `activity_result`
- `project materials` 的真实上传已覆盖“已有 Project 的材料池 / project session 附着 / 创建 Project 时直接上传”三条主路径

- 收敛 agent 主路径到"预取 project 证据上下文 -> 单次主决策调用 -> tool / session loop -> 状态回写"，优先解决当前回复过慢与首轮等待偏长问题
- 将当前 operating docs 从"project / thread + activity-first"进一步收敛到"project-centric MVP"叙事
- 收敛 Project 创建流程：主题、描述、材料输入、special rules 生成和初始化编排
- 收敛 project memory、project learning profile 与 knowledge point pool 的边界
- 收敛 `project / study / review` 三类 session 的职责与页面展开方式
- 收敛知识点生命周期：初始化生成、project chat 建议新增、轻量编辑、archive 建议
- 收敛学习引擎下一步运行形态：在已补 project context preload 的基础上，继续把 project materials、project memory、learning profile、review context 收进同一主决策证据上下文
- 将当前展示型 `StudyPlan` 过渡收敛为 session 内可执行 activity contract，支持 agent 在对话里直接触发学习 / 复习动作；前端已停止本地脑补 activity
- 收敛 web-agent contract：从当前 `diagnosis / plan` 过渡适配切到结构化 activity / tool result 事件
- 已将 waiting feedback 接到 backend typed `status` 事件，但首个真正的 diagnosis / reply 体感仍明显受 provider 时延影响；后续继续盯主模型调用耗时，而不是只靠前端动画掩盖
- 收敛前端 activity gating：当前学习动作未完成前，主输入区改成受约束交互
- 收敛用户侧 activity 节奏：让"作答完成 -> 下一轮简短诊断 / 动作反馈"更自然，避免重新把内部证据摊回中间学习线程
- 规划后续可借鉴的学习模式扩展项：`hint / more questions / performance feedback / 材料直出 quiz 或 study guide`，但不作为第一版高信号题卡 session 的阻塞项
- 将"project-level material library + session / turn attachments"收成稳定 contract，替换当前前端先行适配的数据壳
- 将多 activity / card deck 从前端 fixture 和过渡归一化推进到真实后端事件
- 清理前端里残留的 backend-owned learning semantics，避免 heuristic / fallback 再次回流到 `apps/web`
- 将前端已出现的学习交互件整理成后端 prompt / contract 需求清单，供学习引擎 owner 对齐实现
- 收敛 tutor system prompt：明确何时发起 activity、何时只给短引导、何时禁止继续自由讲解
- 收敛当前 `Consolidation` 的演示路径，固定为 `Project Workspace` 顶部项目卡底部的无感 `System Checkpoint`

### Next

- agent owner：继续收敛“预取证据 -> 单次主决策 -> 少量动态 tool loop -> writeback”的主路径，优先减少仍需 `needs_tool=true` 的场景
- agent owner：把 `project / study / review` 三类 session 的行为差异和知识点 lifecycle 真正落到 runtime
- 定义 Project 创建与初始化编排所需的最小 schema：topic、description、materials、special rules、initial memory
- 定义 knowledge point 最小 schema：title、description、source materials、origin session、mastery/review/archive state
- 为 `project / study / review` 三类 session 定义明确交互和事件 contract
- 支持 project chat 中的新增材料、知识点建议新增、知识点轻量编辑和 topic/rules 修改入口
- 将当前 summary 级 project memory / learning profile 写回继续扩成更稳定的 project-level 读模型，并接到知识点详情页与浏览态
- 将当前单个 `activity` 事件扩成稳定的 session activity contract，补齐多 activity / card deck / 受约束输入节奏
- 将 web activity 提交从自由文本消息切到 typed `activity_result` contract，直接消费 backend 已完成的 writeback 闭环
- 将当前 `Consolidation` 落地为“先展示上一版结果、再后台刷新”的无感 project-level checkpoint
- 决定主案例稳定后优先补哪个次级 demo surface：继续放大"材料导入"，还是转向"导师对练"
- 补答辩素材与竞品对比摘要，避免 demo 能演示但叙事支撑不足
- 可选：迭代 LLM prompt 效果（真实 API 测试已通过）
- 可选：清理 `enrich_plan_steps`（已被 `llm_build_plan` 替代）

### Risks

- 如果 Project、Knowledge Point、Session 三个对象边界没有尽快在代码里落稳，MVP 会继续带着旧的 thread-centric 结构前进，后续改动成本会放大
- 如果知识点新增和 archive 规则不够克制，项目内知识点池会快速膨胀，削弱"系统在组织学习"的主感受
- 如果前端继续沿用自由文本提交 activity，而不切到 typed `activity_result` contract，当前后端 writeback 仍难以稳定进入真实用户链路
- 如果 project memory / learning profile 长期停留在当前 summary 级写回，而不继续扩成更稳的读模型，project-level context 仍会偏粗
- 如果 project learning profile 做得过重或过拟人，会把 MVP 从"编排系统"拉偏成"画像产品"
- 如果过早引入复杂 graph 或多 agent，当前 demo 容易被工程结构拖慢
- 如果 demo 展示很多能力但没有主线，差异点会不明显
- 如果主案例虽然锁定，但状态来源和动作理由不够可信，评委仍会把它看成概念样机
- 即使主链路已收敛到 2 次主模型调用，provider 侧延迟仍然明显；如果继续保留展示型 `plan` 和同步 JSON bundle，首屏体感仍可能受模型完成时延限制
- 如果继续沿用"展示型 plan + 串行文本调用"，agent 会更像会解释的脚本，而不是会安排真实学习动作的系统
