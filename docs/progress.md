# 学习进度

> **维护规则：每完成一题，由当时的教练（人或 agent）更新本文件**：改状态、填 PR 编号和一句话产出，把新发现的线索补进「遗留线索」，把已解决的待确认事项划掉或移走。更新可以单独开一个 docs PR。
>
> 计划原文：[learning-plan.md](learning-plan.md)。接手说明：[HANDOFF.md](HANDOFF.md)。代码仓库：[ZhiyuSun/video-agent](https://github.com/ZhiyuSun/video-agent)。下表的 PR 编号默认指 video-agent。

最后更新：2026-12-08

## 当前位置

- **第 1 周，下一题：1-1 三主题评测**。1-2 已完成（#8）。
- 第 1 周剩余顺序：1-1 三主题评测 → 1-6/7 网关 → 1-3 事件 JSONL。

## 第 1 周：模型调用层

| 步骤 | 状态 | PR | 产出 |
| --- | --- | --- | --- |
| Day 1 最小 Agent Loop | 已完成 | mini-agent `agent.py` | 约 150 行的 OpenAI 兼容 loop，4 个工具；生成第一份自行车主题分镜 JSON |
| 1-5 Structured Output | 已完成 | #1、#2、#3、#4 | Pydantic 分镜 schema（目标时长外部注入、extra=forbid）；三层校验 + 结构化错误回喂；修复循环最多 2 次，回填和留存都有长度上限；设计说明 `docs/design/structured-output.md` |
| 接真模型 + CLI（为 1-2 打底） | 已完成 | #5 | `runtime/llm.py` 用 OpenAI SDK 接 DeepSeek；`llm_types.py` 作为 agent 与 runtime 的契约；`finish_reason=length` 按失败处理；MockTransport 单测 |
| 运行记录 | 已完成 | #6 | `runs/<时间戳>/run.json` 三种结局都写（状态、模型、思考参数、耗时、每轮耗时）；`attempts.json` 保留修复记录；`narration_too_fast` 提示给出“最多 X 字 / 需删 Y 字” |
| 1-4 Prompt Engineering | 已完成 | #7 | `prompts/storyboard/v1.j2` + jinja2 StrictUndefined；主题放不可信分隔区并转义；字数预算由代码算好再渲染；run.json 记 `prompt_version` 和 `prompt_fingerprint` |
| 1-2 模型 API 与 Adapter | 已完成 | #8 | `ModelCallError` 带 code/retryable/status_code/retry_after，错误码是 `llm_types.ModelCallErrorCode`（Literal）；`runtime/retry.py` 有界重试：每轮最多 3 次、60 秒，sleep 前检查剩余时间，Retry-After（含 `retry-after-ms`）超过 8 秒就放弃；只捕获 `ModelCallError`；SDK `max_retries=0`；run.json 的 `round_transport` 逐轮记录尝试次数、错误码、累计等待 |
| 1-1 首个 Agent Loop（评测题） | 未开始 | — | 再加 2 个主题，凑 3 道评测题，一条命令跑完 |
| 1-6 / 1-7 LLM Gateway | 未开始 | — | 进程内 gateway 模块：逻辑模型名映射、fallback、按调用记 token 和成本 |
| 1-3 Streaming | 未开始 | — | 阶段事件带 `run_id` 和序号写 JSONL |

本周交付：

- [x] 自行车主题分镜，总时长检查通过
- [x] Pydantic 校验，错误能修复或明确失败
- [ ] 每次模型调用都有成本记录（1-6/7 做）

## 第 2–7 周

全部**未开始**，课时和验收见 [learning-plan.md](learning-plan.md)。概要：

| 周 | 主题 | 主要产出 |
| --- | --- | --- |
| 第 2 周 | 工具层（2-1、2-2、2-4、2-5、内容哈希缓存） | 第一条有声 MP4（风格 A：每镜一图 + Ken Burns + 烧录字幕） |
| 第 3 周 | 中断恢复（3-3 主线、3-1、3-2、3-4、3-5，读 W07 1-6） | 配音异步任务中断后续查；审片 → 返工循环；扩展题：代码绘制示意图镜头 |
| 第 4 周 | 评测与编排（5-4、3-6、3-7、2-3 MCP，读 W07 1-8） | 前后对比表；第 1 篇技术文章 |
| 第 5 周 | 上下文、记忆、RAG（4-4 优先） | 部署最小 FastAPI 服务给朋友试用；脚本事实带出处 |
| 第 6 周 | 协作与生产化（6-3 > 5-3 > 6-6） | 可观测、Skill、一键部署；第 2 篇技术文章 |
| 第 7 周 | 只读 W07 1-1、1-6、1-8 | 能讲清和 DeerFlow 的差距 |

## 遗留线索

做后续题时顺手处理，处理完从这里删掉并写进对应行。

1. **短时长不收敛**（#6、#7 的真跑数据）：8 秒、关思考时，即使字数预算前置，3 次里仍有 2 次修复 2 轮不收敛。模型知道上限不等于能逐字核对，所以修复循环保留。可选方向：由代码分配每镜秒数，或在预算里留字数余量。适合放到第 4 周用评测数据验证。
2. **整次生成的总时限**（#8 结论）：最坏 3 轮 × 3 次 = 9 个请求，名义 180 秒，目前只有单轮传输预算。方案：CLI 配置端到端预算，agent 在生成入口执行，每轮开始前检查剩余时间，并把截止时间传给 runtime；到点中止还需要取消在途请求（对应 2-5 硬超时+取消）。
5. **退避无抖动**（#8）：单进程影响不大，1-6/7 网关多并发时要加。网关的 fallback 按 `ModelCallErrorCode` 决策（如 `overloaded` 切备用模型，`authentication` 不切）。
3. **Day 1 分镜的事实错误**：把“陀螺效应 + 转向”说成自行车不倒的原因不准确（Kooijman 等，Science 2011：没有陀螺效应和拖曳距也能自稳，质量分布同样关键）。留作第 5 周 RAG / 事实核查的例子。
4. **技术文章素材**：第 1 篇“修复循环为什么不能靠 JSON mode”，素材是 DeepSeek 只有 `json_object`、关思考时 `narration_too_fast` 的收敛数据（#6、#7 PR 描述里有）。

## 待确认事项

| 事项 | 什么时候前要定 | 状态 |
| --- | --- | --- |
| MiniMax 长文本 TTS 是否异步（提交 → 任务 ID → 轮询），决定第 3 周恢复演示能否做 | 第 3 周开始前 | 未确认 |
| 当前 DeepSeek 模型是否支持图片输入（审片看关键帧） | 第 3 周审片循环前 | 未确认；先只审文本 |
| 第 5、6 周先做哪个方向 | 第 4 周末 | 按面试反馈定 |
| 画面风格 | — | 已定：风格 A |
| Day 1 分镜是否继续用 | — | 已定：继续用自行车主题 |
