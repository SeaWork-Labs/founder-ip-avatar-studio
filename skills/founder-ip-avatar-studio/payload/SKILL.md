---
name: founder-ip-avatar-studio
description: "用一张授权人像和每周文稿，做成创始人或专家本人音色的数字人分身和数字人口播视频。这个创始人数字分身和数字人主播工作室可以先做声音克隆，再把更新稿配成旁白，最后做成稳定的口播视频，适合创始人更新、专家讲解和品牌公告，也就是专家数字人、品牌数字人、虚拟主播、AI主播和可复用的创始人出镜系列。"
---

# 创始人 IP 数字人分身工作室（Founder IP Avatar Studio）

使用本 Skill 围绕一张授权创始人或专家人像、一个经过核验的克隆音色（或已批准音色）、响度均衡与对齐字幕，搭建可持续复用的数字人口播系列工作流。

## 交付内容

- 可复用的创始人或专家音色资产（由授权纯净或降噪样本克隆，经 `beatra.voices.preview` 免费试听，并经 `beatra.voices.update` 免费命名固定）。
- 一条以创始人肖像与音色呈现的数字人口播 MP4 成片。
- **免费对齐字幕文件**（`JSON`、`SRT`、`VTT`，来自 `output.subtitles`）及 `speech_start_seconds`、`speech_end_seconds` 与 `integrated_loudness_lufs`。
- 付费生成或合成前完成时长适配核查与可选音频响度均衡。

## 制作方式

- **首期建分身 + 新音色克隆**：若含噪样本需前处理，先走付费 `beatra.audio.process`（`operation="isolate_voice"`）去噪 -> 经明确授权确认后调用 `beatra.voices.clone` -> 若进入 `pending_activation`，用户确认实时启用价格后调用一次 `beatra.voices.activate` -> 通过 `beatra.voices.update` 设默认命名 -> 用**智能语音导演**（`beatra.speech.prepare_script`，付费）整理节奏 -> `beatra.speech.validate` 免费预检时长 -> 合成旁白并获取免费 `SRT`/`VTT` 字幕（可选通过付费 `beatra.audio.process` 均衡响度） -> `beatra.videos.animate` 出片。
- **既有创始人音色每周更新**：复用已保存的 `voice_id`（来自 `beatra.voices.list`），用免费 `beatra.voices.preview` 复听，用 `beatra.speech.prepare_script` 整理停顿，用免费 `beatra.speech.validate` 核对片段时长，合成（按需均衡响度）并驱动视频。

## 连接就绪之前

必须严格通过随包 `scripts/mcp_client.py` 调用 Beatra（仅使用 `scripts/mcp_client.py tools` 列出的工具）。禁止配置、调用或使用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为回退。连接排障见随包 MCP Client 连接诊断（references/mcp-connection.md），详细音频与音色指南见语音、音色与音频处理（references/speech-and-audio.md），扣费恢复见账单错误与恢复（references/billing-errors-and-recovery.md），断开授权见卸载与断开连接（references/uninstall-and-disconnect.md）。

授权等待期间每轮最多执行两次认证检测；先交付无需连接即可完成的周度口播定位、开头钩子与口播初稿，待用户点「允许」回复后再继续。

## 必要输入与三道音色安全确认

若缺乏以下输入或任意安全确认，必须停在付费克隆、启用、合成或视频生成之前：

1. **授权人像**：正面或微侧清晰人像（`beatra.assets.upload`）。
2. **音色来源**：既有的 `ready` 或 `pending_activation` `voice_id`，或一段纯净单人样音用于 `beatra.voices.clone`。样音的时长与大小限制以实时 `voice_clone` 卡片为准。若 4.6 秒–5 分钟录音存在背景音乐、回声或街噪，主动提议先用付费 `beatra.audio.process` 的 `operation="isolate_voice"` 降噪清理。
3. **每周文稿**：本期定稿或待梳理的创始人口播稿。
4. **强制确认 #1 — 权属、授权与防冒充声明（`consent_attested: true`）**：调用 `beatra.voices.clone` 前，必须在当前对话中取得用户明确确认：人像肖像与声音样本均属本人或持有可核验权属方授权，且绝不用于冒充他人、欺诈、误导或违法用途。随后按语音、音色与音频处理（references/speech-and-audio.md） §5 选择克隆模型，出示带实时克隆价格的制作确认卡，只提交一次，遇到拒绝时按账单错误与恢复（references/billing-errors-and-recovery.md）处理。
5. **强制确认 #2 — 按实时价格付费启用（`beatra.voices.activate`）**：当克隆结果或音色列表中的音色状态为 `pending_activation` 时，须在使用该音色前，按语音、音色与音频处理（references/speech-and-audio.md） §5 的步骤 E 执行。
6. **强制确认 #3 — 音色删除**：用户要求删除创始人音色时，按语音、音色与音频处理（references/speech-and-audio.md） §4 的两步删除流程办理，且只在用户明确确认后才执行删除。

## 数字人时长关键链路与响度均衡

在把积分花在配音合成或视频动画上之前，严格遵守以下顺序：

1. **先读实时上限与单价（`beatra.models.list`）**：
   - 先查 `{"capability": "image_to_video"}`（单条最大秒数与 `driving_audio` 约束）、`{"capability": "voice_clone"}`、`{"capability": "speech_script"}`、`{"capability": "text_to_speech"}`；若涉及去噪或响度均衡，查 `{"capability": "audio_voice_isolation"}` 与 `{"capability": "audio_process"}`。
   - 通过 `beatra.voices.list` 与 `beatra.voices.preview` 免费试听；通过免费 `beatra.voices.update`（`display_name`、`make_default: true`、场景/人设标签）命名并置顶创始人 IP 音色。
2. **用「智能语音导演」梳理节奏（`beatra.speech.prepare_script`，付费）**：
   - 调用 `beatra.speech.prepare_script`（`{"capability": "speech_script"}`，最多 **2 个并发**）在保持创始人原词逐字不变的前提下优化停顿、重音和对话呼吸感。查看 `directed` 与 `scripts[]`（`synthesis`、`summary`、`warnings`），若 `synthesis: null` 先按 `warnings` 排查处理，就绪后将 `scripts[].synthesis` 原样加上新 `client_request_id` 传给 `beatra.speech.synthesize`。
   - 严禁在提示词或台词里手写带花括号的演播标签。
   - 48 小时内仅对同一未改文字、指令与上下文换试另一个音色时，用相同参数再次调用 `beatra.speech.prepare_script`（仅改 `voice` 及必要时 `model`）即按不额外扣费方式复用（余额须覆盖初始估算与并发上限）；切勿把全新的 `prepare_script` 或 `audio.process` 说成免费。
3. **付费前必须先跑免费时长预检（`beatra.speech.validate`）**：
   - 调用 **`beatra.speech.validate`**（免费，不传 `client_request_id`），传入已选 `voice`、已整理 `input`、`model`、`format` 及朗读参数。
   - 检查 `valid`、`warnings[]`、`price_credits` 与 **`estimated_duration_seconds`**，**先对照实时 `image_to_video` 单段上限确认装得下**，再推进付费 `speech.synthesize` 或 `videos.animate`。
   - 若 `estimated_duration_seconds` 超出单段上限，先精简或拆改脚本再重跑免费 `speech.validate` 直至适配。
4. **首次付费前出示 6 项制作确认卡**：
   - 基于实时报价汇总 **做什么（Work）**、**预计积分（Credits）**、**调用次数（Count）**、**请求标识（Identity）**、**若就此停手（If stop）**、**若余额不足（If balance short）**；涉及 `isolate_voice`、`voices.clone`、`voices.activate`、`prepare_script`、`speech.synthesize`、`normalize_loudness` 与 `videos.animate` 时如实分项列为付费步骤。`beatra.wallet.get` / `beatra.wallet.ledger` 仅作用户主动查余额或账单流水时的只读工具，绝不设为提交前置门禁。在 **若就此停手** 中说清保留哪些免费或已完成资产；遇 `insufficient_balance` 时原样转述官方提示与精确充值链接，待充值确认后以同一 `client_request_id` 重试。
5. **合成（`beatra.speech.synthesize`）、可选响度均衡（`normalize_loudness`）与出片（`beatra.videos.animate`）**：
   - 保持默认 `subtitle_enable: true`，免费收取 **`output.subtitles`**（`JSON`、`SRT`、`VTT`）与 `speech_start_seconds`、`speech_end_seconds`、`integrated_loudness_lufs`。
   - 若多期系列需要统一音量响度（支持源与结果最长 **60 分钟 / 300 MB**、成片至少 1 秒、每日上限 50 次、逐条执行），先跑**付费** `beatra.audio.process`（`operation="normalize_loudness"`，`{"capability": "audio_process"}`，默认 `-14` LUFS、`-1` true peak），核对最终驱动音频符合 `image_to_video` 规则后，调用一次 `beatra.videos.animate` 并传入独立 `client_request_id`。

详细请求载荷与恢复流程见工作流与请求模板（references/workflow.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
