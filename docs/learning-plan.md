# 学习规划：用视频 Agent 学完训练营

> 本文从项目设计文档导出（2026-11-30）。课程仓库：[Blackoutta/ai-agent-fullstack-training](https://github.com/Blackoutta/ai-agent-fullstack-training)

主线只有一条：**第 1 周有分镜 → 第 2 周有成片 → 第 3 周能中断恢复 → 第 4 周有一张前后对比表。** 每周先拿到看得见的产物，再回头补对应课时的知识点。到第 4 周末，带着成片、一次恢复演示和一张评测表开始投简历。整个规划覆盖训练营 36 节课中的 35 节：32 节必做，3 节选做，只有 6-1（vLLM 部署）只读课件。

## 每节课怎么学

以课程仓库里的**代码**为主，课件为辅，视频只在卡住时看。代码比学习指南具体：每个概念都能找到它在哪个函数里、用哪个测试验收。

1. **翻课件（15 分钟）**：`course_materials/weekXX/X-X.pdf`，只看架构图、案例和最后的验收标准，知道这节要解决什么问题。
2. **读课程代码（45 分钟）**：下面表格里「看课程代码」列出的文件，先看测试，再看实现。测试告诉你「做对了是什么样」。
3. **在视频 Agent 里实现（剩余时间）**：按「在视频 Agent 里做」列动手，用 Claude Code 帮你写没问题，但每一处改动你都要讲得出理由。
4. **验收**：按「验收」列写一个测试或跑一次真实任务，过了才算学会。
5. **自测**：用每周末尾的面试题大声讲一遍，讲不清就回到第 2 步。

节奏上，每天 1–2 节课。表格里的路径都相对于 `course_code/`。课程第 3 周起的 Loop 用 TypeScript（pi 框架）写，你的项目用 Python，只借鉴思路，不用照搬框架。

## 总览

| 周 | 阶段 | 对应课时 | 产出 |
| --- | --- | --- | --- |
| 第 1 周 | 模型调用层 | Week 01：1-1 至 1-7 | 「20 秒骑行科普」三镜头分镜文件，再补校验与重试 |
| 第 2 周 | 工具层 | Week 02：2-1、2-2、2-4、2-5 | 第一条有声成片，一条命令能重跑 |
| 第 3 周 | 能中断恢复 | Week 03：3-1 至 3-5 | 配音发出后进程退出，重开接着查同一笔任务 |
| **第 4 周** | **评测与编排** | Week 05：5-4、5-5 · Week 03：3-6、3-7 | **一张前后对比表；带着成片、恢复演示、对比表开始投简历** |
| 第 5 周 | 上下文、记忆与检索 | Week 04：4-1 至 4-6 | 记得你的风格，脚本事实带出处 |
| 第 6 周 | 协作与生产化 | Week 05：5-1 至 5-3 · Week 06：6-2 至 6-6 · 2-3 MCP | 按面试反馈选做：Skill、MCP、可观测、一键部署 |

顺序基本跟课程走，有三处调整：每周先做产物再补知识点；评测（5-4）提前到第 4 周，放在 LangGraph 之前；MCP（2-3）移到第 6 周。上下文、记忆与检索（Week 04）放到第 5 周，因为视频场景对它们的依赖最小。

## 第 1 周：先拿到分镜，再补模型调用层（Week 01）

目标：第一天就有一份自己的分镜文件，之后每学一节，都拿这份数据来练。

**第 1 天只做一件事**：

1. 让 mini-agent 把「20 秒骑行科普」变成一份三镜头分镜，存成 JSON 文件：每段说什么、画面是什么、几秒。
2. 只加一个检查：三段时长加起来不是 20 秒，就打印实际总时长。
3. 打开文件，亲手核对一遍。

之后按下表顺序补齐模型调用层。1-5 提到最前：手里有了自己的分镜，Pydantic 就有东西可练。

| 课时 | 看课程代码 | 在视频 Agent 里做 | 验收 |
| --- | --- | --- | --- |
| 1-5 Structured Output | `week01/1-5/repairloop.py`、`validation.py` | 用 Pydantic 定义分镜；第 1 天的时长检查升级为业务校验；JSON 语法、字段结构、业务规则三层校验，最多修复 2 次 | 故意给错 JSON，修复成功或明确失败，不补默认值 |
| 1-4 Prompt Engineering | `1-4/StrictUndefined.py`、`promptUnitest.py` | 分镜 Prompt 写成带版本号的模板文件，缺变量直接报错；主题文字放进分隔区，当数据而不是指令 | 主题里写「忽略以上指令」，输出格式不变 |
| 1-2 模型 API 与 Adapter | `1-2/modelAdapter.py`、`normalize_exception.py`、`with_retry.py` | ModelAdapter：统一返回结构，异常分类（限流、超时、截断），有界重试；输出被截断按失败处理 | 用 Fake 模型模拟 429 和截断，断言调用次数 |
| 1-1 首个 Agent Loop | `1-1/agent_loop_demo.py`、`eval_runner.py` | 在 mini-agent 基础上新建 video-agent 仓库；再加 2 个主题，凑成第 4 周要用的 3 道评测题 | 一条命令跑完 3 个主题 |
| 1-6 / 1-7 LLM Gateway | `1-7/llm-gateway/app/`、`gateway.example.yaml` | gateway 模块：逻辑模型名映射到实际模型，支持 fallback，按调用记 token 和成本 | 主模型报错时切到备用 |
| 1-3 Streaming | `1-3/app.py`、`eventsource.js` | 这周只把阶段事件带 `run_id` 和序号写进 JSONL；网页进度和断线续接放到第 6 周 | 日志里能按顺序看到每个阶段 |

本周交付：

- [ ] 「20 秒骑行科普」三镜头分镜文件，总时长检查通过
- [ ] 分镜改用 Pydantic 校验，错误输出能修复或明确失败
- [ ] 每次模型调用都有成本记录

面试题：结构化输出校验失败了怎么办？重试应该放在哪一层，为什么只能有一层负责重试？流式输出开始后还能换模型吗？

## 第 2 周：先交一条有声视频（Week 02）

目标：用你熟悉的 ffmpeg 渲染方式、已有的配乐和字幕，把分镜做成一条有声 MP4，并且本地流程能重跑。先做成片，再把工具层规范起来。两个 MCP 接入（2-3）移到第 6 周。

| 课时 | 看课程代码 | 在视频 Agent 里做 | 验收 |
| --- | --- | --- | --- |
| 2-5 工具基础设施 v2 | `week02/2-5/` 里两个 zip：对比超时 bug 修复前后的差异 | 先做成片：配音接 MiniMax，ffmpeg 渲染并合成，配乐和字幕先用现成的；Suno 后面再接 | 一条命令从分镜文件重跑出 MP4 |
| 2-1 Function Calling | `2-1/tool_definition.py`、`tool_result.py`、`execution_context.py` | 把配音、渲染、合成整理成工具，各有 Input、Output、Error 三份 Schema；`run_id` 只从 ExecutionContext 取 | 模型多传字段或伪造 `run_id` 被拒 |
| 2-2 Tool Runtime | `2-2/tool_runtime_demo_v2.py` 及其测试 | 工具注册表 + 每个 Run 的工具快照；`invoke()` 分 prepare、execute、finalize 三段 | 被拒绝的调用，handler 执行次数为 0 |
| 2-4 工具治理 | `2-4/tool_governance_v2.py`、`test_tool_governance_v2.py` | 风险分级（只读、本地写、付费）、付费调用审批、按副作用决定是否重试、日志里 API Key 脱敏、决策与执行分开审计 | 审计日志里搜不到密钥；付费工具超时不自动重试 |

本周交付：

- [ ] 第一条有声 MP4
- [ ] 一条命令能从分镜重跑出成片
- [ ] 治理测试：越权参数、多余字段、付费超时，全部断言副作用次数

面试题：权限控制为什么不能写在 Prompt 里？`tool_call_id` 能不能当幂等键？

## 第 3 周：能中断恢复（Week 03 上半）

目标：做出一个可演示的场景——**配音发出后进程退出，重开还能接着查同一笔任务，不重复提交、不重复扣费。** 这是整个项目最贴近你后端经验、也最适合面试讲的一个例子。

开始前先确认：同步配音接口在请求返回时就已生成完，没有「任务」可以接着查。要演示这个场景，需要换成 MiniMax 文档里的异步语音合成接口：提交任务 → 拿到任务 ID → 轮询结果。

课程代码是 TypeScript，重点看 `src/` 下同名文件和对应测试。按下表顺序做，3-3 是主线。

| 课时 | 看课程代码 | 在视频 Agent 里做 | 验收 |
| --- | --- | --- | --- |
| 3-3 状态机与 Checkpoint | `week03/3-3/planning_agent_demo/src/`：`task-record.ts`、`checkpoint.ts`、`resume.ts`、`approval.ts`；另看 `3-3-交付说明.md` | 配音改走异步接口；提交后先把任务 ID 写进 Asset 表再轮询；状态机 + Checkpoint 原子写；超时记为「结果未知」，恢复时先查远端 | 配音发出后杀进程，重开后接着查同一个任务 ID，不重复提交 |
| 3-1 Agent Loop | `3-1/codebasedemo/`：`loop-guard` 及其 vitest 用例 | LoopGuard：最大轮数、重复动作指纹（第 3 次相同调用在执行前拦下）、完成契约返回缺项列表 | 第 3 次重复调用没有进 handler |
| 3-2 Planning | `3-2/planning_agent_demo/src/`：`plan-store.ts`、`completion-contract.ts`；对照 `codebase.md` 与 `planning.md` | 分镜就是计划：每个镜头是一个带验收证据的步骤（配音时长、渲染文件哈希） | 证据不全的镜头不能标记完成 |
| 3-4 Sandbox | `3-4/pi-boundary-demo/`、`opensandbox-demo/sandbox_demo.py` | ffmpeg 执行边界：只写 `runs/<run_id>/`、参数列表不经过 shell、硬超时杀进程组；选做：用 OpenSandbox 在 Docker 里跑渲染 | 让模型试图写到 `runs/` 之外，被拒且有审计记录 |
| 3-5 Agent Harness | `3-5/harness_agent/`：`harness-evidence.test.ts`；`commerce-agents` 里的 `gates.py`、`changes.py` | 证据绑定实际产物：检查结果记下成片哈希，重新合成后旧检查自动失效；Ctrl-C 能传到 ffmpeg 子进程 | 拿旧检查结果宣布完成，会被驳回 |

本周交付：

- [ ] 中断恢复演示：录屏或写进 README，说明任务 ID 怎么被接着查、为什么没有重复扣费
- [ ] 完成契约驳回过至少一次模型的「完成」

面试题：能续接对话为什么不等于能恢复任务？超时的付费调用怎么处理？Agent 说完成了，你怎么确认？

## 第 4 周：一张前后对比表（Week 05 评测 + Week 03 下半）

目标：先做评测，再碰 LangGraph。用同一批题对比两版分镜提示词，记下哪题变好、哪题退步。**本周末带着成片、恢复演示和这张对比表开始投简历。**

模型输出有随机性，每题只跑 1 次的「变好」可能只是运气，所以每题至少跑 2–3 次再下结论。

| 课时 | 看课程代码 | 在视频 Agent 里做 | 验收 |
| --- | --- | --- | --- |
| 5-4 Agent 评测 | `week05/5-4/eval_lab.zip`：解压后先读 `step_01`（Rubric 校准）、`step_03`（独立 Trial）、`step_05`（程序评分）、`step_09`（版本对比） | 先用第 1 周的 3 道题，每题跑 2–3 次，对比两版分镜提示词；跑顺后再扩到 10 题 × 3 次，加上 pass@k、pass^k 和模型评审 | 一张前后对比表：每题变好、退步还是持平 |
| 3-6 LangGraph | `week03/3-6/release_pipeline/demos/`：只看 `02_routing`（条件路由）和 `05_loops`（带预算循环） | 只做「审片不通过，回去改一个镜头」这一条分支，分别用手写状态机和 LangGraph 实现 | 两版对比写进 README |
| 3-7 阶段三项目 | `3-7/project3/v2/src/`：`cli.ts`、`eval.ts`、`store.ts` | 命令行补齐 new、resume、report、eval | 一条命令跑完全部评测题 |
| 5-5 Eval 平台（选做） | `5-5/EvalLab/codebaseEval/`：只看 README 里的数据口径 | 评测结果生成一页 HTML 报告 | 「执行完成」和「通过」分开显示 |

本周交付：

- [ ] 一张前后对比表（3 题，每题 2–3 次）
- [ ] 简历加上这个项目，README 里放成片、恢复演示和对比表，开始投递

面试题：怎么证明改了 Prompt 之后变好了？pass@k 和 pass^k 各说明什么？什么时候用 LangGraph，什么时候自己写状态机？

> 第 5、6 周和面试并行，按面试里被问得最多的方向决定先做什么：做知识类视频，先加资料出处（第 5 周的 4-4、4-6）；想展示后端工程能力，先做网页进度和断线续接（1-3、6-6）；投 Agent 基础设施岗，先补 MCP（2-3）。

## 第 5 周：上下文、记忆与检索（Week 04）

目标：Agent 记得你的风格偏好；做知识类视频时，脚本里每句事实都能追到你提供的资料。RAG 在视频场景里最自然的用法就是这个：资料 → 带引用的脚本 → 审片时核对引用。

| 课时 | 看课程代码 | 在视频 Agent 里做 | 验收 |
| --- | --- | --- | --- |
| 4-1 Context Engineering | `week04/4-1/4-1-5-Budget.py`、`4-1-6-Compression.py`、`4-1-7-check.py`、`4-1-8-Report.py` | 审片上下文按预算装配（脚本、抽帧、上轮问题）；ffprobe 输出只提取需要的字段；检查工具调用与结果配对；每轮输出上下文调试报告 | 必需项超预算时拒发，不静默截断 |
| 4-2 Working Memory | `4-2/4-2-2.py` 到 `4-2-6.py` | 当前任务记录：每场的配音时长、素材哈希等事实带版本，返工后旧事实标为过期；按工具实际结果更新 | 重新配音后，旧时长不再进入上下文 |
| 4-3 长期记忆 | `4-3/okf/`（看 `index.md`、`log.md` 和知识文件的 YAML 头） | 风格偏好：音色、语速、片头片尾、以前被指出的问题；写入要审批、带来源，可过期 | 新开一个 Run 自动带上偏好 |
| 4-4 RAG | `4-4/rag/`、`scripts/` 里的 step1–step5、`eval/questions.json` | 你给的文章和笔记入库，混合检索（向量 + BM25 + RRF）；脚本里的事实句带引用编号 | 自己出 8 道题算 Recall@3；没有出处的事实被标出 |
| 4-5 LLM Wiki（选做） | `4-5/llm-wiki-demo-step9/`：`schema.md` 和目录分工 | 系列视频的设定和术语表做成知识页，草稿检查后再发布 | — |
| 4-6 阶段四项目 | `4-6/project4/src/memory.ts`、`tools/rag.ts`；`4-6/rag/` | `memory_recall`、`memory_remember`、`rag_query` 作为受治理的工具接入，记忆写入走审批 | 资料与你的要求冲突时，Agent 明确指出冲突 |

本周交付：

- [ ] 一条知识类视频：脚本事实都带出处
- [ ] 风格偏好跨 Run 生效

面试题：上下文超长时怎么取舍？长期记忆什么该存、什么时候失效？RAG 效果差时怎么定位是哪一环丢了证据？

## 第 6 周：协作与生产化（Week 05 + Week 06）

目标：审片拆成并行子 Agent，把你的做视频方法沉淀成 Skill，补上可观测和一键部署。这周内容多，可以和面试并行，按面试里被问到的顺序优先做。

| 课时 | 看课程代码 | 在视频 Agent 里做 | 验收 |
| --- | --- | --- | --- |
| 5-1 Multi-Agent | `week05/5-1/demo/scripts/delegation.py`、`delegate_run.py` | 先判断值不值得拆：审片拆成画面、事实、节奏 3 个并行的只读子 Agent，带并发上限和全局预算 | 单 Agent 与拆分后各跑一遍评测，用数据决定保留哪个 |
| 5-2 Subagent 委托 | `5-2/demo/injected/`、`scripts/skill_selection.py` | 任务契约（目标、输入、工具、权限、输出格式、超时）；聚合按格式 → 证据 → 去重 → 冲突仲裁 | 伪造证据的子结果进入 rejected |
| 5-3 Skill | `5-3/project/`；`5-1/demo/prompts/` 里的普通提示词与 Skill 提示词对照 | 把你的方法写成 Skill（如「知识类短视频脚本」「ffmpeg 转场与字幕」），含 `SKILL.md`、参考模板和脚本；目录先出现、正文按需读取 | Trace 证明模型真的读了对应 `SKILL.md` |
| 6-2 性能与成本 | `week06/6-2/1.py`、`2.py`、`3-1.py`、`config/litellm*.yaml` | 缓存（配音按内容哈希）、有界并发（配音并发上限防限流）、用 LiteLLM 按能力分层路由与降级 | 同一主题第二次生成，成本明显下降 |
| 6-3 可观测性 | `6-3.zip`：`1.ts`、`2.ts`、`3.ts` 和 `replay-once.ts` | 结构化日志带 `run_id`、`tool_call_id`；接 Langfuse Trace；用 Replay 重放一次失败的 Run | 能从一条有问题的视频追到第一处偏差 |
| 6-4 监控告警（选做） | `6-4/src/`、`monitoring/` | Prometheus 指标：成功率、返工率、单条成本，接 Grafana | — |
| 6-5 版本与灰度 | `6-5/release.py`、`releases/` | 发布清单固定模型、Prompt、Skill 版本，每个 Run 记录发布编号；stable 与 pilot 两组 | 回切后在途 Run 仍用原版本 |
| 6-6 生产平台 | `6-6.zip`：`docker-compose.yml`、Makefile | docker-compose 一键启动；Web 页面 + SSE 进度（回到 1-3）；README、演示视频 | 别人 clone 后一条命令能跑 |
| 2-3 MCP（从第 2 周移来） | `week02/2-3/mcp_client_v1.py`、`mcp_server_v1.py`、`mcp_host_v1.py` | 两个方向：① 通过 MiniMax 官方 [MCP Server](https://github.com/MiniMax-AI/MiniMax-MCP) 接配音，远端工具同样走 `invoke()` 治理；② 把 video-agent 暴露成 MCP Server | 在 Claude Code 里一句话生成视频 |

本周交付：

- [ ] 至少一个自己写的 Skill
- [ ] 一次用 Trace 定位并修复问题的完整记录
- [ ] 一键启动 + 演示视频，放进 README

面试题：什么任务值得拆成多 Agent？Skill 和 Tool、Prompt 有什么区别？接口都返回成功但结果错了，怎么排查？

## 不在项目里做的课时

- **6-1 模型服务与推理部署**：需要 GPU，课程也没有配套代码。读 `course_materials/week06/6-1.pdf`，能讲清 Prefill 与 Decode、KV Cache、TTFT 和吞吐的区别就够应付面试。
- **选做的 3 节**（4-5、5-5、6-4）：时间紧就跳过，面试被问到再补。
- **训练营里的视频课**：不作为主线，只在读代码卡住时看对应的那一节。
