---
name: video-qc
description: >-
  自审片：对频道低清样片跑全套自动质检（黑帧/冻结/静音/响度/ASR 与脚本 diff/OCR 抽帧验字/表记与外语混入检查），
  并与 UploadCheck 独立审片结果对账复盘，把外部审片抓到而自审漏掉的检查项持续沉淀进本 skill。
  外部审片只作对账参照，本 skill 是唯一审片标准。
---

# 自审片（video-qc）

审片对象：**低清样片**（960×540 预览版）。正片只做 ffprobe 规格 + 响度终检，不全量重审。

## 检查清单（每集必跑）

1. **黑帧/冻结/静音**：ffmpeg blackdetect / freezedetect / silencedetect 全片跑，命中段逐条判定（设计内留白 vs 异常）。
2. **响度**：ebur128 测集成响度与真峰值；正片口径 −14 LUFS、真峰值 ≤ −1 dB；BGM 必须全程恒定低音量、无 ducking 浮动（抽测多个口播段与间隙段，BGM 电平应一致）。
3. **ASR diff**：Whisper 转写口播，与定版脚本逐句 diff，列漏读/多读/明显错读；ASR 时间轴同时产出校准版外挂 SRT。
4. **OCR 抽帧验字**：每段 ≥1 帧 OCR，验烧录文字错字、豆腐块、字体是否为配置登记的主字体。
5. **表记红线**：频道配置（CONFIG）里登记的禁用表记/旧表记必须为零；目标语言以外的外语混入（如目标语言文案混入外语词）必须为零。
6. **版式红线**：字幕只准一行；表格/卡片内换行不得从算式、数字与单位、括弧内部、单词中间断开；人设只作左下角小水印（右下与 YouTube 官方水印重叠）、不进主画面。

## 外部审片对账复盘

- 每集样片同时送 UploadCheck 独立审片（Free 档 200 分钟/月，只审低清样片）。
- 审完必复盘：UploadCheck 报告与自审结果逐项对账——**它抓到而自审漏掉的每一项**，判断是检查缺失还是阈值问题，沉淀为本 skill 的新检查项，记入下方沉淀日志（日期/集数/新增项）。
- 对账沉淀稳定后可停外部审片，自审单独执行。

## 外部审片门清单对照

UploadCheck 默认全门：canvas_fill、loop_freeze、repeat_fatigue、black_frames、dead_air、loudness、clipping、av_sync、channel_balance、format_spec、text_contrast、text_safe_area、shorts_format、lra_range、mains_hum、audio_dropout、flicker、ai_warp、interlace_combing、dead_pixels、illegal_levels、bg_jitter；AI Oracle 门：garble、twins、narration_match、cheap_broll、omni_watch、gemini_watch。
自审已覆盖：black_frames、dead_air（静音）、loudness、narration_match（ASR diff）、format_spec（ffprobe）。
**待补进自审的**（按价值排序）：av_sync（音画偏移量测）、text_contrast + text_safe_area（字幕对比度与安全区）、audio_dropout（音频掉帧/断点）、flicker（帧间亮度闪烁）、lra_range（响度范围）、channel_balance（声道平衡）、loop_freeze/repeat_fatigue（重复画面疲劳）、illegal_levels（非法电平）、dead_pixels、bg_jitter（背景抖动）、mains_hum（电源哼声）、clipping（削波）、canvas_fill（画布填充率）。

## 沉淀日志

- 建立：初始清单来自分层规范与闸口修正。
- 录入外部审片全门清单并完成对照（见上节），列出待补项。
- 流程补缺：样片交付时漏排引擎检查——立规矩：**每集低清样片交付的同时，必须同步排 UploadCheck 开源引擎检查**（--deterministic-only、排除 shorts_format、format_spec 分辨率按低清口径差标注），与自审并行，不等问。
- 对账复盘沉淀：外部引擎 BLOCK 项未推翻正片 QC。自审吸收 4 项：① **样片轮加响度预检**（样片响度此前无人测，预检能当场抓越限）；② **audio_dropout 高敏扫描纳入正片 QC**（亚秒孔洞对 silencedetect 低阈值长时扫描结构性失明）；③ LRA 只记录不判定；④ 新增**字幕带＋标题级文字对比度量化**（次级文字对比度低不等于主字幕带不合格，分开判）。引擎侧不可用项（勿再当真）：无 manifest 时 hallucinated_plate_text/clean_segment_source_scrub 全盘误报自有版式文字；illegal_levels 按广播 limited-range 判、YouTube 交付不适用；bg_jitter 把纸纹帧间微变判 AI 抖动；loop_freeze 的 repeated_shots 对统一纸面版式系统性误报（同引擎 repeat_fatigue 却 PASS）——这四项 opt-in/默认均不作判定依据。引擎 tesseract 为 eng、对目标语言密集帧慢至约 1.5 分钟/帧且无目标语言能力，文字类检查一律走自审目标语言 OCR。交叉验证成立项：真峰值双测一致、av_sync 偏移、黑帧/长静音双零。
