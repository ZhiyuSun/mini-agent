# 学习进度

> **维护规则：每完成一题，由当时的教练（人或 agent）更新本文件**：改状态、填 PR 编号和一句话产出，把新发现的线索补进「遗留线索」，把已解决的待确认事项划掉或移走。更新可以单独开一个 docs PR。
>
> 计划原文：[learning-plan.md](learning-plan.md)。接手说明：[HANDOFF.md](HANDOFF.md)。代码仓库：[ZhiyuSun/video-agent](https://github.com/ZhiyuSun/video-agent)。下表的 PR 编号默认指 video-agent。

最后更新：2026-12-15

## 当前位置

- **第 2 周第 0 步（先做成片）已完成**（#16、#17、#18，2026-12-09 合并）：`python -m pipeline.video runs/<run_id>` 从分镜跑出有声 MP4。2-1 Function Calling（#19）、2-2 Tool Runtime（#20）、内容哈希缓存（#21，12-10 调到 2-4 之前）已完成。2-5 硬超时与取消（#22、#23/#24）、2-4 工具治理（#25）已完成。**第 2 周全部完成**，架构快照见 video-agent `docs/architecture/week2.md`。下一步：第 3 周（3-3 中断恢复主线）。
- **第 3 周进行中**：3-3 中断恢复（#27）、3-1 审片 → 返工循环 + LoopGuard（#28）、3-2 完成契约 + 看图审片（#29，并入 3-5 的证据绑定）已完成，3-4 瘦身版 + 示意图（#30）也已完成，**第 3 周全部完成**，架构快照见 video-agent `docs/architecture/week3.md`。12-11 起改为「质量问题驱动」（见 learning-plan.md），下一步：第 4 周质量冲刺。
- **第 4 周已完成（12-12）**：主题「冰为什么浮在水上」，① 导演层（#32）、② 原理镜走示意图（#33、#34）、③ 包装（#35）、BGM 与响度（#36，经 #38 合回 main）都已完成，50 秒面试 demo 已出，架构快照见 video-agent `docs/architecture/week4.md`（#39）。对照 Claude Code 视频 skill 后，jordan 决定跳过 ④ 成片评分、直接转第 5 周切片 Agent（见 learning-plan.md「2026-12-12 调整」）。
- **第 5 周进行中（切片 Agent）**：仓库定为 video-agent（12-12 jordan 确认）。5-0 ASR 转写（#40）、5-1 分块 + 候选高光（#41）、5-2 审片 + 切片（#42）、5-3 定向切片 / 4-4 RAG（#43）、5-4 长期记忆 / 4-3（#44）已完成，**第 5 周全部完成**，架构快照见 video-agent `docs/architecture/week5.md`（#45）。下一步：第 6 周切片评测（2–3 段视频人工标注、时间 IoU、precision / recall）。
- **第 6 周已完成（切片评测 → 上线试用 + 可观测）**：评测集改为 Claude 银标、不做人工抽查（12-14 jordan 决定），结论一律写「与 Claude 标注的一致率」。主评测集是一段约 20 分钟、有开场寒暄和求赞等水分的第三方视频（8 段高光 + 3 个水分区，素材和标注只在本地）。6-1 评测基线（#46）已完成：审片前后 P 都是 2/5、R 2/8（上限 5/8），各有 1 条整条落在开场水分区。6-2 审片检查清单（#47）修掉水分问题后评测到此为止；子 Agent 评估后不做；6-3 切片服务 + 网页（#48）已部署到腾讯云香港，待朋友试用。6-4 本地 Trace（#49）定位到分块重叠不够并修复，**第 6 周全部完成**，架构快照见 video-agent `docs/architecture/week6.md`（#50）。下一步：第 7 周（生产化 6-6、切片 Skill 5-3，以及朋友试用反馈）。
- **第 7 周已完成**：7-1 Docker 一键启动（#51）、7-2 两场景网页 + SSE + 取消（#52）、7-3 切片 Skill（#53）已完成。第 7 周架构快照见 video-agent `docs/architecture/week7.md`（#54）。演示视频和使用数据跳过，第 2 篇文章往后放。
- **第 8 周已完成（代码渲染知识讲解视频）**：12-17 jordan 决定 video-agent 转向「代码渲染知识讲解视频」，参考 AzenYes/leaderai-media-toolkit 的 lead-knowledge-animation（MIT，已在 README 注明出处），旧出图链路留作备选渲染器。① 渲染底座（#55）、② 模型写 render(t)（#56）、③ 独立审片 + 返工（#57）、④ 收尾（#58）、⑤ 动画成片上线（#59）、⑥ 返工变 Agent 决策（#60）全部完成，架构快照见 video-agent `docs/architecture/week8.md`。
- 第 1 周已全部完成。

## 第 1 周：模型调用层

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| Day 1 最小 Agent Loop | 已完成 | mini-agent `agent.py` | 约 150 行的 OpenAI 兼容 loop，4 个工具；生成第一份自行车主题分镜 JSON |
| 1-5 Structured Output | 已完成 | #1、#2、#3、#4 | Pydantic 分镜 schema（目标时长外部注入、extra=forbid）；三层校验 + 结构化错误回喂；修复循环最多 2 次，回填和留存都有长度上限；设计说明 `docs/design/structured-output.md` |
| 接真模型 + CLI（为 1-2 打底） | 已完成 | #5 | `runtime/llm.py` 用 OpenAI SDK 接 DeepSeek；`llm_types.py` 作为 agent 与 runtime 的契约；`finish_reason=length` 按失败处理；MockTransport 单测 |
| 运行记录 | 已完成 | #6 | `runs/<时间戳>/run.json` 三种结局都写（状态、模型、思考参数、耗时、每轮耗时）；`attempts.json` 保留修复记录；`narration_too_fast` 提示给出“最多 X 字 / 需删 Y 字” |
| 1-4 Prompt Engineering | 已完成 | #7 | `prompts/storyboard/v1.j2` + jinja2 StrictUndefined；主题放不可信分隔区并转义；字数预算由代码算好再渲染；run.json 记 `prompt_version` 和 `prompt_fingerprint` |
| 1-2 模型 API 与 Adapter | 已完成 | #8 | `ModelCallError` 带 code/retryable/status_code/retry_after，错误码是 `llm_types.ModelCallErrorCode`（Literal）；`runtime/retry.py` 有界重试：每轮最多 3 次、60 秒，sleep 前检查剩余时间，Retry-After（含 `retry-after-ms`）超过 8 秒就放弃；只捕获 `ModelCallError`；SDK `max_retries=0`；run.json 的 `round_transport` 逐轮记录尝试次数、错误码、累计等待 |
| 1-1 首个 Agent Loop（评测题） | 已完成 | #9 | `python -m evals.run_eval --repeat N`：3 题（20 秒自行车、8 秒露珠、36 秒水循环）；CLI 和评测共用 `runtime/storyboard_run.py`；通过 / 不通过 / 执行失败分开计，执行失败不进分母；配置和账户类错误（`config_missing`、`config_invalid`、`authentication`、`insufficient_balance`）中止整批并退出 1；旁白填充率下限 60%；`summary.json` 记模型、prompt 版本和每次指纹 |
| 1-6 / 1-7 LLM Gateway | 已完成 | #10、#11 | `runtime/gateway.py`：逻辑名 `storyboard` 映射主备路由（`LLM_FALLBACK_MODEL`，可单独配 base_url 和 key）；按 `ModelCallErrorCode` 的策略表决定是否切换（配置、认证、余额、请求错误、截断不切），重试用完才切，主备共用一个截止时间；截止时间只挡新尝试，逾期但成功的响应照用；run.json 和评测按实际回答的模型记录。`runtime/pricing.py`：按实际路由模型和请求 UTC 时段（DeepSeek 高峰价 ×2）计价，缓存命中和未命中分开算，拿不到 usage 记 None；run.json 分首轮和修复轮，summary 有每次通过的成本。第一批 3×1：$0.00186，修复轮约占 39% |
| 1-3 Streaming | 已完成 | #12 | 开跑即建 `runs/<run_id>/`，`events.jsonl` 每行 `run_id`、从 0 连续的 `seq`、UTC `ts`、`type`、`data`，写一行 flush 一次；事件：`run.started` → 每轮 `round.started` / `round.finished`（initial/repair、valid/invalid/model_call_failed、错误码、耗时、实际模型）→ `run.completed` / `run.failed` 恰好一次；意外异常和 Ctrl+C 先记 `run.failed`（unexpected_error / interrupted）再原样抛出；agent 层通过注入的 `on_round` 回调上报，不碰文件；写入前脱敏，只放摘要。真跑 Ctrl+C 能看到停在第 1 轮 |

本周交付：

- [x] 自行车主题分镜，总时长检查通过
- [x] Pydantic 校验，错误能修复或明确失败
- [x] 每次模型调用都有成本记录（#11）

## 第 2 周：工具层

2-1 需要先有工具可整理，所以按计划先做「第 0 步：先做成片」，拆成三题。

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| 0a 每镜出图 | 已完成 | #16 | `tools/image.py` 调 MiniMax `image-01`（国内站 0.025 元/张，国际站 $0.0035/张），1280×720，镜头编号作 seed；只对 1002 限流有界重试，超时、断网不重发（可能已计费）；200 响应体里的 `base_resp` 和 `success_count=0` 都按失败处理；URL 24 小时失效，拿到立即下载；`images.json` 记 trace id、`cost` + `currency`（按 host 定价，未知记 null） |
| 0b 每镜配音 | 已完成 | #17 | `tools/tts.py` 调同步 T2A `speech-2.8-turbo`，`output_format=hex`（没有“已扣费没下载”的中间态）；1002 / 1039 可重试，1001 / 超时不重试；按响应 `usage_characters` 计价（国内站汉字算 2 字符）；`tools/minimax.py` 抽出站点校验、Bearer 请求、`base_resp` 检查、重试执行和报价；`voice.json` 记分镜秒数、实测秒数和差值 |
| 0c 合成成片 | 已完成 | #18 | `tools/ffmpeg.py` 只收结构化参数、拼 argv、不经 shell、路径限定在运行目录；字幕用 Pillow 画透明 PNG 再 overlay，旁白进不了滤镜语法；每镜时长取 `max(分镜秒数, ffprobe 测的 MP3 时长)` 对齐整帧，按镜渲染 `segments/` 再 concat；ffprobe 验双流和时长（容差 0.3 秒）后才发布 `final.mp4`，`render.json` 记 sha256。`pipeline.video` 一条命令跑完三步 |
| 2-1 Function Calling | 已完成 | #19 | `tools/definition.py`：`ToolDefinition`（name、description、Input / Output Schema、handler、`to_model_tool()`）、`ExecutionContext`（run_id、run_dir、分镜、各 client，只由 runtime 注入）、`ToolError`（Literal 码 + `retryable` + 参数错误的 `issues` 字段路径和原因，不回显输入）。三个工具 `generate_shot_image(shot, prompt)`、`synthesize_shot_voice(shot, text)`、`render_video()`，Input 不含 run_id 和路径，`extra=forbid` + `strict`；`call_tool` 解析 → 校验 → 执行 → 校验输出，被拒时 handler 执行 0 次，只映射工具已知故障，代码 bug 原样抛出。`retryable` 只对业务限流为真。`pipeline.*` 全部改走 `call_tool`；字幕按实际配音文案出；新产物写入后删 `render.json` |
| 2-2 Tool Runtime | 已完成 | #20 | 工具契约和 runtime 挪到 `toolkit/`，依赖方向 `pipeline → toolkit → tools`。`ToolRegistry` 按 `(name, version)` 注册；每个 run 固定只读快照并写 `tools.json`（版本 + Input Schema sha256），重开时按原版本加载、指纹不符即拒绝，用 `os.link` 原子发布。`invoke()` 分 prepare（查快照、实时停用开关、validation context 校验镜头范围）/ execute（只调 handler）/ finalize（输出校验）；每次调用无论成败都写 `tool_calls.jsonl`（阶段、状态、错误码、耗时、参数 sha256），先打开日志再执行，意外异常记 `UNEXPECTED_ERROR` 后原样抛出 |
| 2-4 工具治理 | 已完成 | #25 | 工具标风险 `read` / `local_write` / `paid`；付费调用每 run 上限默认镜头数 × 2，超限返回 `APPROVAL_REQUIRED`，`--paid-call-limit` 提额续跑（已成功镜头命中缓存不花钱、不占额度）；`tool_calls.jsonl` 兼做账本：`flock` 串行，先写占名额并 `fsync` 再调供应商，只有明确未扣费的错误才释放；记录分 `decision`（allow/deny/confirm、`limit_source`、`approved_by`）和 `execution`；按值脱敏 `MINIMAX_API_KEY` / `LLM_API_KEY`（含发给供应商的 prompt）；`retryable` 由 runtime 按风险兜底（付费只有明确限流可重试）；`VIDEO_AGENT_DISABLED_TOOLS` 调用时实时停用 |
| 2-5 硬超时与取消 | 已完成 | #22、#23（经 #24 合入 main） | ffmpeg / ffprobe 用 `Popen(start_new_session=True)`，超时 `killpg` 整组 + `wait()`，孙进程实测被杀；合成总时限 300 秒，每步取 min(单步上限, 剩余)；失败写 `render.json`（错误码、阶段、镜头、已用秒数），不留半成品；合成超时 `TIMEOUT` 可重试（本地无副作用），付费超时仍不可重试。`runtime/deadline_http.py` 在 httpx transport 层逐块检查绝对截止时间，挡住 DeepSeek 保活空行（对照实测）；CLI `--max-seconds`（默认 180）整次预算，每轮取 min(60 秒, 剩余)，主备共享，耗尽不开新轮、`run.json` 记 `timeout` |
| 内容哈希缓存 | 已完成 | #21 | `toolkit/cache.py`：key = sha256(规范化的实际请求体 + `cache_version`)，请求体和 key 共用 `image_payload` / `voice_payload`，参数不会漏；不含 run_id，跨 run 复用。项目级 `cache/` 先写素材、再原子写元数据（trace、费用、sha256、配音时长），命中前校验哈希，只缓存成功；命中记 `cached`、本次费用 0、保留原始 trace；`--no-cache` 强制重生成。真跑同一 run 两次，第二次出图和配音费用 0 |

本周交付：

- [x] 第一条有声 MP4（每镜一张图）：自行车 8 秒分镜，成片 9.2～9.9 秒
- [x] 一条命令能从分镜重跑出成片（目前重跑会再次付费，缓存题解决）
- [ ] 治理测试：越权参数、多余字段、付费超时，全部断言副作用次数
- [x] 同一分镜重跑，付费调用次数为 0（#21）

架构快照：`docs/architecture/week2.md` + `week2.svg`（第 2 周完成后出，jordan 12-09 约定：按阶段出，不按题出）。

## 第 3 周：能中断恢复

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| 3-3 状态机与 Checkpoint（含 W07 1-6 对照） | 已完成 | #27 | 配音改走 MiniMax 异步接口（`POST /v1/t2a_async_v2` → `GET /v1/query/t2a_async_query_v2` → `GET /v1/files/retrieve_content`，实测下载是 TAR，内含 mp3 和 `.extra` 时长）。`runs/<id>/voice_tasks.json` 每镜任务台账：发请求前原子写 `submitting`，拿到 task_id 立刻写 `submitted`，再轮询；明确被拒记 failed，超时/断网记 unknown。重开时有 task_id 只查不提交（审计理由 `resume_existing_task`，不占付费名额）；停在 submitting 转 unknown，需 `--resubmit-unknown`；Expired 记账后自动补交一次，仍走付费闸门；台账存 payload 和站点哈希防误用。真跑：提交后 Ctrl-C，重开续查同一 task_id，审计只有一次付费提交。W07 1-6 的四种中断位置已逐一对照，不再单独出 3-3B |
| 3-1 Agent Loop（审片 → 返工 + LoopGuard） | 已完成 | #28 | `python -m pipeline.review runs/<id>`：出图配音后、合成前审内容（事实、旁白画面是否相符、衔接；不审时长，合成按 max(分镜, 实测配音)）。严格 JSON 决策 pass / redo(rewrite_narration 或 rewrite_visual, shot)，不合法、越界、超字数都消耗一轮并只回喂错误位置。返工走工具 runtime（付费闸门、缓存、配音台账照常生效），原分镜不动，成功改动另存 `storyboard.reviewed.json`，`review.json` 逐轮记录，结束后只合成一次。`agent/loop_guard.py` 纯类：最多 4 轮，指纹 `(动作, shot)` 第 3 次在 handler 前拦，停止原因只设一次。review 必改：超时后的配音恢复由代码用原参数先查单，待定镜拒绝新返工（`VOICE_TASK_PENDING`），不靠 prompt 让模型复述原文。真跑：植入的「全靠陀螺效应」被改正；但模型 pass 时画面像汽车，只看文本不够 → 3-2 |
| 3-2 Planning / 完成契约（并入 3-5 证据绑定） | 已完成 | #29 | 审片附每镜图片（长边 512，base64），`llm_types.Message` 支持块数组；路由用 `LLM_SUPPORTS_VISION` / `LLM_FALLBACK_SUPPORTS_VISION` 声明视觉能力，带图只走声明过的路由，没有就报 config_invalid。pass 要逐镜 `ok:true` 签字并写实际所见；代码收集每镜原图、音频、旁白哈希和实测时长；`verify` 返回缺失项列表，被拒的 pass 回喂并计轮。通过并合成后写 `completion.json`（含成片哈希），合成后再复核一次；`--check` 重算并列出过期项。真跑 deepseek-flash：第 1 轮就指出第 3 镜画的是汽车并重出图；note 能写出分镜里没有的细节（逆光、发白），但第 2 镜 note 说有偏差仍签 ok，第 3 镜部分是推断 |
| 3-4 Sandbox（瘦身版）+ 扩展题② 模型写代码画示意图 | 已完成 | #30 | 原计划的 ffmpeg 边界在 #22 已覆盖，模型参数里也没有路径，所以改成让模型写 matplotlib 代码画示意图：`python -m pipeline.diagram runs/<id> --shot N`。子进程 `python -I`、全新临时目录、环境变量白名单（只有 `PATH`、`MPLBACKEND`）、20 秒超时杀进程组；只认 `out.png`（lstat 普通文件、大小和像素上限、单帧 PNG），由宿主写入 `images/`；stderr 先脱敏再截断到 2000 字符，回喂修复最多 2 次；工具 `render_shot_diagram`（local_write）。不做 audit hook 和 rlimit（教学级，子进程仍有宿主文件和网络权限）。扩展题①参数化模板跳过。真跑：自行车第 3 镜三格图「右倾 → 前轮右转 → 回正」，看图审片首轮通过 |

## 第 4 周：质量冲刺（展示级成片）

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| 质量问题清单 | 已完成 | — | 共 17 条，分画面、旁白节奏、字幕、转场、音频五类。根因是 `v1.j2` 只有格式和字数约束，没有钩子、叙事结构和统一画风，出图直接用每镜的 visual。主题由 jordan 定为「冰为什么浮在水上」 |
| ① 导演层 | 已完成 | #32 | `Storyboard` 加必填 `style`。新建 `prompts/storyboard/v2.j2`（v1 保留对照），要求 3 秒钩子、按「钩子 → 现象 → 原理 → 后果 → 呼应」组织 6–8 镜、visual 不出现文字。出图提示词由代码拼成 style + visual +「画面中不要出现任何文字」，全片固定 seed，审片返工重画走同一条路径。`MAX_NARRATION_RATE` 按旧配音实测中位数 3.47 字/秒校准为 3.4。真跑 50 秒：首轮通过、7 镜、图中无文字，每镜配音偏差在 ±1.5 秒内；遗留问题：画风仍有漂移（写实和扁平混用），晶格镜画不清。另有一个 ffmpeg 集成测试的 fixture 超字数（装了 ffmpeg 才会跑到），放到 ② 里顺手修 |
| ② 原理镜走示意图 + 画风漂移排查 | 已完成 | #33、#34 | `Shot.source`（image / diagram，默认 image），Planner 给机制、结构、对比镜头标 diagram，schema 限制全片最多 2 镜。出图阶段按 source 分发：diagram 走模型写 matplotlib → 沙箱 → 报错回喂修复，失败也写进 `images.json`。审片对示意图镜头 rewrite_visual 时仍走示意图工具（解决 #30 遗留）。真跑 50 秒 7 镜：Planner 自己选了晶格和密度对比两镜。画风 A/B：MiniMax H3-Image 更一致但偏玻璃写实，暂不换模型。**发现**：看图审片把画成三角网格的晶格签成了六角晶格；对照实验（不给旁白、512 和原图都答错，遮掉图内英文标注后两种分辨率都答对）说明是图里的标注文字在「自证」，结论是产物不能携带关于自身的结论，示意图改为不加文字（并入 ③）。#34 修了无 CJK 字体时的测试 fixture |
| ③ 成片包装（示意图去字、逐句字幕、转场、运镜） | 已完成 | #35 | 字幕按句切、超宽按逗号拆，固定 40px 单行加半透明底条；时间轴优先用 MiniMax 异步配音 TAR 里 `.titles` 的毫秒时间戳，没有时按字数估算，`render.json` 记录来源。每段视频和配音各 0.3 秒淡入淡出，拼接仍 `-c copy`。普通镜头轮换推近、拉远、左右横移，示意图留边轻推。示意图提示改为不加任何文字；晶格、密度对比等领域细节从示意图工具挪到 v2 规划提示词 |
| BGM 与响度 | 已完成 | #36 | `--bgm`：分别测配音和音乐的综合响度，把循环 BGM 调到比配音低约 18 dB，首尾淡入淡出；整片 `loudnorm` 两遍，目标 −14 LUFS。**demo**：「冰为什么浮在水上」50.141 秒，−14.58 LUFS、真峰值 −1.25 dBTP。审片两轮都改了第 2 镜、没抓到第 4 镜晶格画错，手动重跑示意图后画对 |
| ④ 成片质量评测 | 跳过 | — | 12-12 对照 Claude Code + 知识动画 skill 后决定不再追画质，直接转切片 Agent |
| 第 4 周收尾 | 已完成 | #38、#39 | #38 把停在 #35 分支上的 #36 改动合回 main；#39 第 4 周架构快照 `docs/architecture/week4.md` |

## 第 5 周：切片 Agent v1

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| 5-0 ASR 转写 | 已完成 | #40 | `clip_cli.py <视频>`：ffprobe 校验 → 抽 16 kHz 单声道 wav → 本地 faster-whisper 1.2.1（VAD、词级时间戳，按句末标点切句）→ `transcript.json`（id 从 0 连续、时间不重叠）。按「音频哈希 + 模型 + 语言」缓存；逐句追加 `transcript.partial.jsonl`，以换行符为提交边界，续跑截掉半行、从最后一句结束时间切剩余音频并接续编号；`transcript.input.json` 绑定输入身份。中文交付文本用 OpenCC 转简体，缓存保留原文。真跑 29 分 17 秒 912 句；SIGKILL 后续跑编号 439→440 无重叠；重跑命中缓存约 1.8 秒 |
| 5-1 字幕分块 + 候选高光（4-1 + 第 1 步） | 已完成 | #41 | `python -m pipeline.highlights runs/<id>`：DeepSeek V4 官方 tokenizer 计数，按 token 预算（默认 3400）在句边界分块、块间重叠 12 句，必需项超预算拒发，修复轮发出前也查预算，每块写上下文报告（各部分 token、是否发出、成本）。每块 ≤3 条候选（起止句 ID、title、reason、score），代码按时间轴算时长校验 15–90 秒，不合格回喂修复。修复循环从分镜抽成通用 `agent/validated_generation.py`，分镜和高光共用。合并：score 带锚点，同分优先入选少、距离远的块，去重后取前 5。真跑 29 分钟：6 块、18→5 条、8 次请求约 $0.003。第一版同分按时间升序导致 5 条全在前 12.5 分钟，已修 |
| 5-2 审片 + 切片（审片循环 + 4-2 最小版） | 已完成 | #42 | `python -m pipeline.clips runs/<id> <原视频>`：先审后切。审片看片内字幕 + 片外前 5 后 3 句，输出 ok/adjust/drop（discriminated union）；adjust 只能在窗口内移动起止 ID，代码校验范围和 15–90 秒，调整后必须复审、最多 2 轮，已审切点不能重复提，最后一轮仍要改记 unconfirmed 并丢弃；旧切点在 `clip_review.json` 标 superseded。渲染：重编码精确切片（-c copy 只能切关键帧），ffconcat 字幕轨对齐到帧，`--source-caption-height` 可遮原字幕；ffprobe 验收后原子发布，`clips.json` 记计划/实际时长和 sha256。真跑 29 分钟：5 条全过（1 条往前扩一句铺垫后复审通过），时长误差 ≤0.02 秒 |
| 5-3 定向切片（4-4 RAG） | 已完成 | #43 | `python -m pipeline.clip_query runs/<id> "主题"`：40 秒窗口、步长 20 秒建索引；jieba + rank-bm25（只保留命中词的段落）和本地 bge-small-zh-v1.5（fastembed 0.9.1，`query_embed` 不加指令，手动补查询前缀）numpy 余弦各取前 20，RRF k=60 取前 3；向量按音频哈希 + 转写哈希缓存。模型只看召回窗口，0–1 条候选、不能跨窗口，复用 `generate_validated` 和 5-2 `review_and_render`；空结果报「没找到」。`evals/retrieval.json` 8 道人工题，Recall@3：BM25 6/8、向量 7/8、混合 8/8（单视频，命中=正长度交集）。真跑「康德」切出 46.48 秒，「火星水冰」返回没找到 |
| 5-4 长期记忆（4-3 精简） | 已完成 | #44 | `python -m memory --channel <名> set|propose|approve|show`：OKF 式 Markdown（index.md、log.md、每条 YAML 头含 key/value/status/source/generated/verified）。只支持 title_style、max_title_chars、duration、banned_words 四种类型化偏好。`set` 直接 approved；`propose` 把一次 run 的反馈交模型提炼（复用 `generate_validated`）为 proposed，`approve` 后才生效；同字段以最近批准为准；写入前做密钥脱敏，跨频道审批被拒。生效偏好进高光、定向切片、审片提示词，并由代码校验时长、标题字数、禁用词（审片 ok 也复核时长）；有时长偏好时每行字幕预算末句 ID 允许范围；`highlights.json` 记偏好 ID、值和文件 sha256。真跑「最长 60 秒 + 禁用必看」：5 条 22.7–39.0 秒、标题无禁用词 |
| 第 5 周收尾 | 已完成 | #45 | 架构快照 `docs/architecture/week5.md` + `week5.svg` |

## 第 6 周：切片评测

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| 6-1 评测基线 | 已完成 | #46 | `python -m evals.run_clip_eval runs/<id> --labels <本地标注>`：审片前 `highlights.json` 和审片后 `clips.json` 分别评。时间 IoU（Fraction 精确计算）≥ 0.5 算命中，按 IoU 从高到低一对一贪心配对；P、R、召回上限（最多 5 条 / 8 段）；切片与任一水分区重叠超过自身时长 30% 记误切。`clip_eval.json` 逐条记最近标注、IoU、起止偏差。基线（deepseek-flash、提示词 v2）：两阶段都是 P 2/5、R 2/8、误切 1，审片没有拦下开场水分切片 |
| 6-2 审片检查清单 | 已完成 | #47 | 审片 v3 先填三项 checks（has_substance、starts_at_topic_start、ends_at_topic_end，各带理由）再判决，代码校验一致；has_substance 为硬门槛（false 必须 drop），首尾两项为软门槛（只触发 adjust，轮次用完放行最后一个审过且有实质内容的切点，记 boundary_fallback）；审片窗口前后各 10 句；高光 v3 排除开场介绍、频道宣传、求赞、结束语。第一版三项全过才放行，水分误切 0 但成片 5→1，改软门槛后修复。jordan 判断继续抠评测指标意义不大（标注主观、样本小），评测到此为止 |
| 子 Agent（课程 5-1，可选） | 跳过 | — | 评估后不拆：分块找高光各块同质，拆开只是并发；选段/审片已职责分离，越界 ID 拒收即子任务契约。只读 5-1/5-2，笔记讲取舍 |
| 6-3 切片服务 + 最小网页 | 已完成 | #48 | `uvicorn service.app:app`：`POST /runs` 准入（邀请码、本人内容声明、1 GB、ffprobe 30 分钟、`-format_whitelist` 限容器）通过后才用 SQLite 原子扣当日配额（每码 3 次），返回 202 + run_id；单 worker 串行跑转写→高光→审片切片，阶段写 `status.json`，重启把未完成任务标 failed；`static/index.html` 原生 fetch 每 3 秒轮询，video 标签播放、支持 Range。已部署到腾讯云香港轻量服务器（4 核 8 GB，免备案，systemd + cron 清 7 天前任务），本机与云上效果一致，待朋友试用反馈 |
| 6-4 可观测性（课程 6-3 瘦身） | 已完成 | #49 | 本地 Trace：`runtime/trace.py` 的 `span()` 用 ContextVar 传父子关系，异常记 error 原样抛；`call_traced` 记模型、token、费用、重试，完整输入输出两层脱敏另存 `trace/<span_id>.json`；`python -m tools.trace_view runs/<id>` 打印树。不接 Langfuse 云（朋友视频字幕不外发，自托管太重）。定位：基线切歪的片子话题跨在块边界、12 句重叠约 25 秒，两块都看不完整 → 改为按秒重叠 ≥ 高光最长时长 90 秒，第 2 块完整覆盖该话题 |
| 第 6 周收尾 | 已完成 | #50 | 架构快照 `docs/architecture/week6.md` + `week6.svg` |

## 第 7 周：生产化（6-6、5-3）

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| 7-1 Docker 一键启动（6-6 前半） | 已完成 | #51 | `Dockerfile`（python:3.12-slim + ffmpeg + Noto CJK，先装依赖再复制代码，exec 形式单进程 uvicorn，可选 `PIP_INDEX_URL`）、`.dockerignore`（排除 .env、runs、cache、memory/channels）、`docker-compose.yml`（env_file、`127.0.0.1:8763`、unless-stopped，挂载 runs/cache/memory/channels）、`.env.example`、README「一键启动」。主题成片用同一镜像 `docker compose run --rm app python cli.py …` + `pipeline.video`。腾讯云从 systemd 切到 compose，Nginx 转发不变 |
| 7-2 主题成片进网页 + SSE 进度 + 取消 | 已完成 | #52 | `POST /videos`（主题 1–200 字、15–60 秒、最多 8 镜，共用邀请码配额和串行 worker，缺 MiniMax 返回 503 不扣次数）；`pipeline.video` 抽出 `generate_video` 供 CLI 和服务共用。阶段先写 `status.json` 再追加 `progress.jsonl`（seq），`GET /runs/{id}/events` 用 `fastapi.sse.EventSourceResponse`，id=seq、按 `Last-Event-ID` 补发、读到终态结束；前端 EventSource 替换轮询。`POST /runs/{id}/cancel` 只认提交者邀请码，排队直接 cancelled，运行中阶段边界协作取消、保留部分产物。读了 W07 1-1（断连≠取消≠终态，推送与记录分离）。云上真实花店主题成片 50.3 秒，配音阶段取消 0.5 秒生效 |
| 7-3 切片 Skill（课程 5-3） | 已完成 | #53 | `skills/monologue-highlights`、`skills/livestream-highlights` 两份 Agent Skills 规范的 `SKILL.md`（name 与目录一致、description ≤1024）；`skills/loader.py` 只解析 frontmatter 出目录、启动时校验；分块前一次结构化选择（目录 + 开头 3 分钟字幕，名字不在目录回喂重来），宿主加载选中正文注入各块 system；`v4.j2` 只留格式、ID 规则和不可信分隔区。Trace `skill.select`（候选/选中/理由）、`skill.load`（路径/字节/sha256），`highlights.json.skill` 记名称和 sha256。虚构字幕验收：口播→monologue（与 v3 起止一致），对谈→livestream（保留问答） |
| 第 7 周收尾 | 已完成 | #54 | 架构快照 `docs/architecture/week7.md` + `week7.svg`。README 演示视频和真实使用数据跳过（12-16 jordan 决定：没有足够试用者）；第 2 篇文章往后放 |

## 第 8 周：代码渲染知识讲解视频

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| ① 渲染底座 render(t) | 已完成 | #55 | `render/scene.html` 冻结 theme（CSS 变量注入）+ 纯函数 `render(t)` 算状态、`paint` 写 DOM；`python -m render.preview` 用 Playwright 按 30 fps 逐帧截图，复用合成层出带配音字幕的 MP4（帧序列时长容差 0.05 秒）。确定性：渲到末帧后跳回 t=3 秒逐像素比对，`--disable-partial-raster` 绕开增量栅格化 |
| ② 模型写 render(t) | 已完成 | #56 | `skills/knowledge-animation/SKILL.md`（逐句分镜表、信息预算、时间轴规则、工程契约、固定配色字体；loader 加 `metadata.workflow` 与高光 Skill 隔离）。`render/timeline.py` 由句级配音时间戳生成 `timeline.json`，注入冻结的全局 `L`。两步生成：分镜 JSON（`generate_validated`）→ `render(t)` 函数体。执行：离线 Chromium（CSP `connect-src 'none'`、`offline`、拦截所有请求、浏览器沙箱、环境只留 PATH），代码跑在 Worker 里、单帧 2 秒超时；输出 SVG 走元素/属性/颜色白名单和每帧文字预算；静态禁用 API；每 0.5 秒冷跳/热跳逐像素一致、死画面拒绝。失败原因脱敏后连同上一版代码回喂，最多修 2 次。Trace：skill.load、storyboard、code_generation、每轮 validate（phase/reason）。DeepSeek Flash 冰主题前 4 句第 3 轮通过，674 帧 22.47 秒 |
| ③ 独立看图审片 + 返工 | 已完成 | #57 | `render/review_pack.py` 直接用通过校验的 `render(t)` 取帧：每句 0.5 秒联系表（每格标时间）+ 每个句子交界 ±0.6 秒、0.1 秒一格转场条。`render/review.py` 独立审片调用（独立网关 `animation_review`，可配 `LLM_ANIMATION_REVIEW_MODEL`）：只给时间轴、分镜、图片，不给代码和上轮分数；4 项 1–10 分（accuracy/clarity/motion/transitions），≤3 条问题须有句 ID、时间（限该句 ±0.6 秒）、区域、改法，校验失败回喂。任一项 <7 带问题和上一版代码返工，新代码重过题 2 校验，最多 3 轮；不达标选总分最高版出片，`animation-review.json` 记每轮分数、问题、代码 sha256 和停止原因。Trace：animation.review_pack/review/rework。真跑三轮 26→28→27，选第 2 版；问题具体可查，但第 4 句晶格中心多余的点未被识别，返工不单调（旧问题会复发） |
| ④ 收尾 | 已完成 | #58 | 架构快照 `docs/architecture/week8.md` + `week8.svg`（模型写的 / 宿主强制的 / 沙箱执行的三层边界，已知局限）；README 开头新增代码动画一节：预览 GIF、成片与审片记录链接、和直接用 skill 的区别、MIT 出处。阶段总结笔记 `interview-week8-summary.md` |
| ⑤ 动画成片上线（第三个场景） | 已完成 | #59 | `POST /animations`（15–40 秒，共用邀请码配额、串行 worker、SSE、取消）+ 网页第三模式；`pipeline/animation.py` 主题 → 分镜（含全片 theme，宿主校验色值与对比度）→ 只配音不出图 → 代码动画，最多 8 句；校验与审片抽样，选定版本后只全量渲染一次。Docker 装 Chromium headless shell、非 root 运行；腾讯云上 Chromium 沙箱报 No usable sandbox，用显式 `ANIMATION_CHROMIUM_SANDBOX=0` 关闭（不静默降级）。30 秒 6 句：本机 137 秒 / LLM $0.042，云端 301 秒 / $0.033 |
| ⑥ 返工变 Agent 决策 | 已完成 | #60 | `render/animation_agent.py`：审片后决策调用看分数、问题、历史动作、剩余预算、句子和当前分镜（不看代码和图），输出 JSON `{tool, arguments, reason}`；三个工具 `revise_code`、`revise_storyboard`（无旁白字段）、`accept(round)` 走 `ToolDefinition` + `ToolRuntime.invoke`（快照 `animation-tools.json`、`tool_calls.jsonl`）。护栏在 Schema validation context：修改 ≤3、同(动作,句) ≤2、只能 accept 已审版本；四项 ≥7 宿主直接 accept，预算尽或连续 2 次错误强制取最高分。Trace `agent.decide`/`agent.tool`。真跑初版即达标未调决策模型；单独一次决策调用（#57 第 2 轮数据）合法输出 `revise_code([2,3])` |

## 第 4–7 周

第 3 周已全部完成（3-5 的内容已在 #22、#29 覆盖）。第 4–7 周**未开始**，12-11 起按「质量问题驱动」调整（第 4 周先做质量冲刺），课时和验收见 [learning-plan.md](learning-plan.md)。概要：

| 周 | 主题 | 主要产出 |
| --- | --- | --- |
| 第 3 周 | 中断恢复（3-3 主线、3-1、3-2、3-4、3-5，读 W07 1-6） | 配音异步任务中断后续查；审片 → 返工循环；扩展题：代码绘制示意图镜头 |
| 第 4 周 | 评测与编排（5-4、3-6、3-7、2-3 MCP，读 W07 1-8） | 前后对比表；LangGraph 对比练习（分镜 + 修复循环，手写版 vs LangGraph 版）；第 1 篇技术文章 |
| 第 5 周 | **切片 Agent v1** + 上下文与检索（ASR、4-1、4-2、4-3、4-4） | 一段自己的长视频切出 3–5 条带标题的短片；video-agent 部署最小 FastAPI 服务给朋友试用；标注切片评测集 |
| 第 6 周 | 切片评测 + 可观测（5-4 复用、6-3，5-1 可选） | 切片评测表（时间 IoU 命中率、pass^k）；Trace 定位一次问题；切片开放给朋友试用 |
| 第 7 周 | 生产化（6-6、5-3）+ 只读 W07 1-1、1-6、1-8 | 两个场景一键部署；切片 Skill；第 2 篇技术文章；简历改成「同一套基础设施支撑两个场景」 |

**方向（2026-12-08 已定）**：第 1–4 周 video-agent 练基本功；第 5 周起在同一仓库演进成**长视频切片 Agent**（输入直播录像或长视频，输出带标题的高光短片），基础设施全部沿用，新增 ASR 和「看字幕判断高光、决定切点和标题」。只用自己的视频或已获授权的素材。详见 learning-plan.md「第 4 周之后的主线」。

## 遗留线索

做后续题时顺手处理，处理完从这里删掉并写进对应行。

1. **字数不收敛**（#6、#7、#9 的真跑数据）：失败全是 `narration_too_fast`。#9 第一批 3 × 3（`deepseek-flash`、关思考）：8 秒露珠 3/3 通过，20 秒自行车 1/3，36 秒水循环 2/3（另 1 次被填充率拦下）。加上 #7 自行车 8 秒 3 次里 2 次不收敛，更像是主题难、不是时长短，但时长和主题绑在一起、样本太少，不能下结论。修复要么一轮就好，要么连着几轮报同一个错，单纯加修复次数大概没用。第 4 周：同一主题跑多个时长把两者分开，再看超出字数决定留余量还是代码分配每镜秒数。
2. ~~**整次生成的总时限**~~（#23 已解决）（#8 结论）：最坏 3 轮 × 3 次 = 9 个请求，名义 180 秒，目前只有单轮传输预算（#10 起主备共用这一轮的 60 秒）。另外 SDK 的 `timeout` 是 httpx 单次读取超时，DeepSeek 非流式排队时会持续回空行、最长 10 分钟，所以单次请求能远超 60 秒，只有取消在途请求才能真正封顶。方案：CLI 配置端到端预算，agent 在生成入口执行，每轮开始前检查剩余时间，并把截止时间传给 runtime；到点中止还需要取消在途请求（对应 2-5 硬超时+取消）。
3. **Day 1 分镜的事实错误**：把“陀螺效应 + 转向”说成自行车不倒的原因不准确（Kooijman 等，Science 2011：没有陀螺效应和拖曳距也能自稳，质量分布同样关键）。第 5 周 RAG 已改为字幕检索，这条不再有实现落点；留作面试里「模型事实错误怎么防」的例子。
4. **技术文章素材**：第 1 篇“修复循环为什么不能靠 JSON mode”，素材是 DeepSeek 只有 `json_object`、关思考时 `narration_too_fast` 的收敛数据（#6、#7 PR 描述里有）。
5. **退避无抖动、无熔断**（#8、#10）：单进程影响不大，第 5 周上线服务或分块并发调用时再加抖动和熔断器（参考 1-7 的 circuit_breaker）。主备都是 DeepSeek 时只能防模型级故障，跨供应商备用到时一并考虑。
8. **失败尝试的成本记为未知**（#11）：429、503 这类被拒的请求也记未知，只要有一次重试，每次通过的成本就是 null。可以补一个用已知成本算的下限；有空时拿 DeepSeek 控制台用量对一次账。
12. **中断恢复遗留**（#27）：远端明确返回 failed 后，同一段旁白没有 CLI 重提入口（只能改旁白或删台账）；`write_atomic` 只 rename 不 fsync，防进程被杀够用，防断电不够；MiniMax 异步接口没有幂等键，所以 unknown 只能人工确认。LoopGuard 轮数只按单次运行计，续跑会重新给 4 轮（付费额度是持久的，成本有上限）；签字 note 写了偏差却仍 ok:true，没有拦（#29）。示意图镜头之后若被审片 rewrite_visual，会调 AI 出图覆盖示意图（#30）。
6. **填充率阈值**（#9）：60% 是经验值，有配音后用实际音频时长校准。
10. **语速上限没校准**（#17、#18）：配音实测约 3 字/秒（第 1 镜 11 字 3.67 秒），分镜校验用 `MAX_NARRATION_RATE = 4.5`，所以模型守规矩配音也必然超时：8 秒分镜成片 9.2～9.9 秒，同一分镜两次配音时长不同。第 1 条「字数不收敛」可能部分源于此。第 4 周用多主题、多次配音实测定常数；严格控时长的办法是上游校准或第 3 周返工那一镜，不在合成时截断或加速。
11. **工具层遗留**（#16–#25）：显式 transport 后 httpx 不读 `HTTPS_PROXY`（走代理要显式配置），MiniMax 还没接截止时间 transport；两个进程同时冷启动同一缓存 key 会各自付费（第 5 周服务化时按 key 加锁）；~~停用开关没接配置来源~~（#25 接环境变量）；付费额度的文件锁持有整个付费调用，并发时排队（第 5 周拆成锁内占名额、锁外调用）；额度只按次数不按金额；handler 成功后写 `tool_calls.jsonl` 失败会被当成失败；~~ffmpeg 不杀进程组、合成失败不写记录~~（#22 已解决）；出图下载失败没存 URL（第 3 周有空再补）；~~第 1 镜出图几乎空白~~（#29 看图审片可以发现）。
9. **事件日志后续**（#12）：transport 层重试和备用切换事件未进日志（第 7 周做网页进度时把回调传进 gateway）；写日志失败目前会让运行失败，日志成为 SSE 数据源前再决定是否降级；末行可能半写，续读方要跳过；`on_round(n, None)` 可拆成开始/结束两个回调。
13. **切片 ASR 遗留**（#40）：whisper segment 结尾没遇到句末标点的词也单独成「句」，中文常无标点，部分句子其实是半句；做切点吸附时决定合并短句还是只在真句末吸附。整段音频一次读进内存（60 分钟约 230 MB），服务化并发时再分段读。候选开头承接前文、漏引子句（#41）已由审片处理（#42）。审片未写事件和成本；可能偏宽松（5 条里 4 条首轮 ok），6-1 基线印证：审片前后命中和误切完全相同，开场水分切片没被丢弃；扩展后的切点可能与相邻片重叠。检索命中标准偏宽松、8 题同一视频（#43），第 6 周改 IoU 并加第二段视频复测。被覆盖的旧偏好在 index 仍显示 approved；记忆目录 gitignore，换机器不跟随（#44）。
7. **编排层位置**（#9）：`runtime/storyboard_run.py` 依赖 `agent`，第 2 周加出图、配音后考虑单独拆一层。

## 待确认事项

| 事项 | 什么时候前要定 | 状态 |
| --- | --- | --- |
| MiniMax 长文本 TTS 是否异步（提交 → 任务 ID → 轮询），决定第 3 周恢复演示能否做 | 第 3 周开始前 | 已确认（12-09）：有异步接口 `POST /v1/t2a_async_v2`，提交即返回 `task_id` 和 `file_id`，完成后用文件接口下载（链接 9 小时有效）；查询路径 12-10 已核对：`GET /v1/query/t2a_async_query_v2?task_id=`，状态 Processing/Success/Failed/Expired，限 10 次/秒；下载 `GET /v1/files/retrieve_content?file_id=` |
| 当前 DeepSeek 模型是否支持图片输入（审片看关键帧） | 第 3 周审片循环前 | 已确认（12-10，官方 guides/vision）：`deepseek-flash` 支持 `image_url`（base64 / 外链 / file_id），单图最多约 1024 token，与文本同价；assistant 消息带图会报 400；`deepseek-v4-pro` 官方没写，备用模型配 pro 时带图请求不能切过去 |
| 第 5 周起的主线 | — | 已定：演进成长视频切片 Agent，代码放 video-agent（12-12） |
| ASR 用本地开源模型还是云服务（看中文准确率、时间戳粒度、成本） | 第 5 周开始前 | 已定（12-13，#40）：本地 faster-whisper，零成本；准确率不够再评估云服务 |
| 切片评测用的长视频和标注 | 第 5 周结束前 | 已定（12-14）：第三方视频只在本地评测，Claude 银标、不做人工校准，结论写「与 Claude 标注的一致率」 |
| 画面风格 | — | 已定：风格 A |
| Day 1 分镜是否继续用 | — | 已定：继续用自行车主题 |
