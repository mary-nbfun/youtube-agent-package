# 脚本包目录结构说明

一集一个脚本包，从选题研究到交付运维的全部工件都在包里。内部编号 `EPxxx` 只在包内与队列里使用，绝不进观众文案。

## 研究/脚本阶段（RUNBOOK 02 的 OSINT-lite 六件）

```
EPxxx-<短标题>/
├── 00_topic.md            # 选题卡（模板见 topic-claims-templates.md）
├── 01_claims.json         # 核心说法清单 5–10 条
├── 02_sources.tsv         # 来源表 S-001…
├── 03_outline.md          # 大纲 + 粗分镜（每章只标画面类型，不标时长）
├── 04_script.md           # 定稿脚本（每段标 claim 编号）
├── 05_checklist.md        # 交付自查（全过才算完成）
└── 06_materials_osint.md  # 素材/公开情报说明（涉及时）
```

## 口播/分镜阶段追加（RUNBOOK 03）

```
├── 07_voice/              # 口播分段源 + 定版口播音频（音频本体按生命周期备份，包内留清单）
├── 08_timestamps.json     # ★下游唯一主表：实测 timestamps + 定版分镜字段
└── 08_subtitles_estimated.srt  # 推定字幕（句级 cue，供 ASR 校准的底稿）
```

`08_timestamps.json` 每段字段：起止时间、旁白文本、画面类型、分层、素材编号 S-xxx、动效 cue（锚点+同步类型）、SFX 槽位、黑板节点进度。

## 素材阶段追加（RUNBOOK 04）

```
├── materials/             # 原图归档 + 处理后素材
├── FOUND_LOG.md           # 逐段素材搜集记录（找到什么、缺什么、缺件口径）
└── 10_material_manifest.md  # 按分镜 S 编号的素材清单（来源/许可/类别/透明化状态）
```

## 包装阶段追加（RUNBOOK 07）

```
├── 09_packaging.md        # 标题 A/B/C、标签、缩略图说明
├── 09_description.txt     # 定版说明（纯文本成品，只有观众可见文案）
└── thumbnails/            # 缩略图定版图
```

## 生产阶段（独立的生产目录 epXXX-prod/，RUNBOOK 05/06/08）

```
epXXX-prod/
├── （composition 代码与分段渲染产物）
└── final/                 # 交付区：1080p 母版 / 2160p 上传版 / 校准 SRT / REPORT-assembly.md
```

`final/` 落盘 = 完成信号（交接纪律见 WORKFLOW 全局纪律 A）；REPORT 写明 QC 四道闸门结果与终检数据。
