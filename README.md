# YouTube 全自动运营自主 Agent 部署包

## 这是什么

这是一个**可移植的运营部署包**：把一套已经实跑验证过的「无脸 + AI 配音 YouTube 频道全自动运营工作流」固化成文档、模板与纪律。任何一个全新的 AI agent 拿到这个包，只需要向频道主理人（人类）问 **2 个问题**——

1. **利基方向**（这个频道做什么赛道）
2. **风格**（频道的人格与视觉气质）

——就能照着包内规矩独立完成：频道创建与装修 → 选题系统 → 脚本 → AI 配音 → 分镜 → 素材 → 渲染 → 质检 → 包装 → 上传定时发布 → 巡查兜底 → 周复盘，并持续日更运营。

人类只做包里明示的少数**必办项**（账号、授权、验证类，AI 不能代办），其余全部由 agent 按包内规矩自动推进；口径内的取舍由 agent 自己拍板，不逐件回问人类。

**整包下载**：[youtube-agent-package.zip](https://github.com/mary-nbfun/youtube-agent-package/archive/refs/heads/main.zip)——下载后把 zip 传给新的自主 Agent，再执行下面这段初始化部署 Prompt 即可。zip 内的 README 与本文件一致。

## 全链流程图

```mermaid
flowchart LR
    A["选题<br/>01-选题"] --> B["脚本<br/>02-脚本"]
    B --> C["口播<br/>02-脚本"]
    C --> D["分镜<br/>02-脚本"]
    D --> E["素材<br/>03-渲染"]
    E --> F["渲染<br/>03-渲染"]
    F --> G["自检 / 审片<br/>03-渲染"]
    G --> H["包装<br/>04-包装"]
    H --> I["上传<br/>05-运维"]
    I --> J["分发<br/>05-运维 + 09-Shorts"]
    J --> K["数据复盘 / 进化<br/>01-选题 + 06-收口"]
    K -.->|每周进化回喂| A
    L["资产库<br/>00-资产库"] -.-> E
    L -.-> H
    M["决策收口<br/>06-收口"] -.-> A
    M -.-> I

    classDef topic fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef script fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef render fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef pack fill:#fae8ff,stroke:#a21caf,color:#701a75
    classDef publish fill:#ffe4e6,stroke:#e11d48,color:#881337
    classDef review fill:#e0e7ff,stroke:#4f46e5,color:#312e81
    classDef support fill:#f1f5f9,stroke:#64748b,color:#334155

    class A,K topic
    class B,C,D script
    class E,F,G render
    class H pack
    class I,J publish
    class L,M support
```

## 经验沉淀地图（每条经验落在哪，新自主 Agent 照此调用）

本包的经验分三层沉淀，**不是只靠初始化 prompt 一段话**：初始化 prompt 只负责搭脚手架并指针到各文件；长期执行的经验在 skills（可复用方法）、WORKFLOW/RUNBOOKS（流程纪律）与 AUTOMATION（定时任务）里。新自主 Agent 部署后须把 skills 注册/加载到对应环节，派任务书时引用对应 runbook 条款，不得凭自己的习惯另搞一套。

**Skills（方法层，环节触发时加载）**
- `skills/osint-material-evidence/`：开源情报调查与素材取证——一手源优先、素材唯一定义、覆盖制、核中身、集计裏取り、13F 发行体总计、分镜调素材（附通用信息源地图 references/source-map.md）
- `skills/material-capture/`：素材抓取分层线 QA > Workers > BS、429 停手串行续跑、接触表自审
- `skills/video-qc/`：自审片全套检查与外部审片对账沉淀
- `skills/papercraft/`：**示例视觉风格（可替换）**——纸艺 pop-up 只是举例实现（叙事 3D / 数据 2D），不是整套视频的主视觉定版；视觉风格由部署者按频道定位自定（示例风格库参考 [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)：先看画廊演示、挑一种或改成自己的、登记 `visual_language`；许可证 Other，只引用方法不整包复制），包内只沉淀通用方法层（分层、同源、转场语义等纪律）

**Prompt 层（初始化时一次性注入）**
- 本文件「初始化部署 Prompt」：搭脚手架（仓库群/子会话编号/定时任务/连接器/Drive 三库/看板）+ 硬线清单指针
- `STARTUP_PROMPT.md`：新自主 Agent 第一个 prompt 的完整版（问 2 个问题、实例化配置、转稳态）

**Runbook / Workflow 层（日常纪律，派单与自检引用）**
- Studio 操作拟人化 + 迁移即停手 + 撞验证处置：RUNBOOKS/08、WORKFLOW 发布检查单、初始化 prompt 硬线
- 一次落地（只有渲染串行、其余每集整套完成）：WORKFLOW 全局纪律、RUNBOOKS/01–08
- 渲染技术路线选型（Remotion / givemotion / HyperFrames 三选一，默认 givemotion）：RUNBOOKS/05「渲染技术路线选型」
- 避坑八条 + 标题护栏：WORKFLOW 选题/包装节点、RUNBOOKS/01、07、AUTOMATION/weekly-topic（3.6 避坑复盘）
- 证据版变体（可信度底座）+ A/B/C 三型差异化 + 变体删测试重建：RUNBOOKS/07、WORKFLOW 全局纪律 J
- Shorts 封面留白 ≥15% + 货架裁切检查：RUNBOOKS/07、WORKFLOW 全局纪律 J
- 发布 +12h 滚动 + 生产 48h 一轮：RUNBOOKS/08、WORKFLOW 节点 22、初始化 prompt 硬线
- 应季选题约 15%（按预计公开月份）：RUNBOOKS/01、WORKFLOW 选题节点
- 每周进化（失败案例轮换、清单逐周进化）+ 点赞率 ≥100 播放门槛：RUNBOOKS/09、AUTOMATION/weekly-topic（3.7）
- 复用同一 Google Cloud 项目接入新频道（只讲方法、不含任何现成账号信息）：RUNBOOKS/10、CONNECTORS §0
- 资产复用优先 + 公共资产库晋升 + 索引三处同步：WORKFLOW 资产纪律、初始化 prompt【Drive 资产库三库】
- 库存/欠账枚举实际集数、不报记忆总数：WORKFLOW 全局纪律、AUTOMATION 巡查任务

## 前期准备与人类必办清单（唯一清单，人类先备齐，再执行初始化 Prompt）

部署前先把下表逐项备好：**去哪儿开通、拿回什么、放哪儿**都写清了。本表是前期准备与人类必办的**唯一清单**，后文不再另列一份；标「人类必办」的项只有人类能做（账号、授权、验证、付费与方向决策），Agent 只给分步指引、绝不代填凭证；其余项 Agent 可自备自装、人类只需确认。所有 token / API key / 密钥一律经**保险箱（安全存储）或连接器托管**交接，**不进聊天、不进仓库、不落明文文件**（凭证文件只登记路径，目录权限 700）。「拿回」一栏就是部署时要交到 Agent 手里的东西；可选的项可以后补，不挡第一支视频跑通。

| # | 准备项 | 去哪儿准备 | 拿回什么（交接物） | 放哪儿 | 必需/可选 | 费用提示 |
|---|---|---|---|---|---|---|
| 1 | GitHub 账号 | github.com 注册 Agent 专用账号，装 gh CLI 并登录（`gh auth status` 能看到 active 账号） | 已登录的 gh 会话（账号名登记进 channel.yaml）；四仓由 Agent 建：workflow（私有）/ render（公开，Actions 帧渲染）/ assets（私有）/ privacy（公开，仅新建分支） | 登录态留在本机 gh；密码不交接、不入库 | 必需 | 免费；公开仓 Actions 有免费额度，私有仓注意分钟数 |
| 2 | Google 账号 + YouTube 频道 | youtube.com 用频道主 Google 账号建频道（个人频道或品牌账号，定好就别换）；Studio 完成手机验证解锁高级功能 | 频道名 / handle / 频道 ID；频道主账号能进 studio.youtube.com 后台 | 账号密码人类自管，不交接 | 必需 | 免费 |
| 3a | Google Cloud 项目（①新建分支） | console.cloud.google.com 建项目 → 启用 YouTube Data API v3 → 建 API key；OAuth 同意屏幕 + 桌面应用客户端，下载 `client_secret.json`；隐私页 URL 填入后点「发布应用」 | API key、`client_secret.json`、频道主跑一次 `yutu auth` 授权得到的 token | API key 经保险箱注册连接器；client_secret/token 放约定凭证目录（700），只登记路径 | 二选一（新建分支必需） | API 有免费配额 10,000 单位/天；Cloud 本身免费层够用，注意别开付费服务 |
| 3b | 复用现有 Cloud 项目（②复用分支） | 不用新建：由已有项目的主理人交接；新频道所有者点授权链接同意（见 RUNBOOKS/10） | 频道授权 token + OAuth 客户端 ID/密钥 + 只读 API key，共三样 | 全部经保险箱/连接器托管交接，不经聊天传 | 二选一（复用分支必需） | 无新增费用；配额与同项目其他频道共用 10,000 单位/天 |
| 4 | Google Drive 资产库 | drive.google.com 用资产归属账号登录，确认容量够（正片不入库存低清样片与素材） | 能建三库的 Drive 账号授权（主库/频道备份库/公共资产库由 Agent 建，folder ID 登记 channel.yaml） | 走 Drive 连接器授权，不交密码 | 必需 | 免费 15 GB 起；素材涨得快，预留扩容预算 |
| 5 | Fish Audio（口播 TTS） | fish.audio 注册账号，开发者/API 页取 API key；先试听选定版声线（避热门撞声，选长尾声线） | API key + 定版声线 reference_id | key 经保险箱注册连接器；reference_id 登记 channel.yaml | 必需 | 有免费模型/额度但免费窗会到期，别当永久；长期用预留付费额度 |
| 6 | Soundza（BGM/SFX） | soundza 官网开发者页取免费 key（搜索可无 key，下载/生成需 key） | API key | 经保险箱注册连接器 | 必需 | 免费 key 有下载存量上限（约 500 条量级）；素材可商用以官网口径为准 |
| 7 | vidIQ（趋势观察） | vidiq.com 用频道邮箱注册免费版，在浏览器里 Google 授权关联本频道；点验证信解锁积分 | 已关联频道的 vidIQ 账号 | 账号人类自管；授权在人类浏览器完成 | 可选 | 免费版够观察；付费版按需再说 |
| 8 | Canva（人工排版台） | canva.com 注册账号 | 已登录账号（只当排版台，生图主引擎仍是 Agent 自己） | 账号人类自管 | 可选 | 免费版有功能锁（去背景/透明 PNG 等） |
| 9 | Cloudflare（素材抓取 QA/BS） | cloudflare.com 注册账号，控制台建 API token（Browser Run / Workers 相关权限，最小权限） | API token | token 只进保险箱，连接器托管调用，不写脚本/日志 | 必需（素材抓取分层线用） | 有免费层；注意 429 限流纪律，见 material-capture skill |
| 10 | niche-finder（选题采集） | 自托管开源栈，本机容器（Docker/Podman）部署；给它单独一份 Data API key 写进它自己的 `.env` | 本机可启停的采集栈 + 其专用 API key | key 只进它自己的 `.env`（不入库），与只读连接器 key 分开 | 可选 | 软件免费；吃 Data API 配额，一周只用一次、平时停栈 |
| 11 | 浏览器 + 插件（Studio 操作） | 人类常用 Chrome 登录频道主账号，装 Agent 的浏览器插件并保持在线；确认 studio.youtube.com 能直接进频道后台（不是只看到登录页） | 一台登录态稳定、插件在线的 Chrome（Studio 独有项只走它，迁移即停手） | 登录态留在人类 Chrome，不导出、不共享 | 必需 | 免费；设备/IP 固定，别频繁换环境 |
| 12 | 本地环境 | Agent 运行机装好 Node 20+、ffmpeg、Python 3.11+、git、gh CLI；磁盘预留素材与成片空间，大文件暂存不用 /tmp | 上述工具可直接调用（`node -v` / `ffmpeg -version` / `python3 -V` 有输出） | 本机环境，无凭证 | 必需 | 免费开源工具 |
| 13 | 邮箱体系 | 备一个频道专用邮箱（Gmail 等）：注册各服务、收验证信；另定 OAuth 同意屏幕的用户支持邮箱/开发者联系邮箱、隐私政策联系邮箱（可同可分） | 邮箱地址清单（哪个服务用哪个）；邮件子会话能查收分拣（发信前人类过目） | 地址登记 channel.yaml；密码人类自管，邮箱接入走连接器授权 | 必需 | 免费邮箱够用 |
| 14 | 隐私页托管（仅①新建分支） | GitHub Pages 发布 privacy 仓静态页（模板 `TEMPLATES/privacy-policy-template.md`）；自有域名可选，授权网域填 youtube.com + Pages 网域 | 公开可访问的隐私政策 URL | URL 填 OAuth 同意屏幕并登记 channel.yaml | 新建分支必需（复用分支沿用现有页） | Pages 免费；自有域名才有年费 |
| 15 | yutu CLI（发布主通道） | 按 CONNECTORS §1 装开源 yutu CLI（+ 本地 MCP 可选）；凭证目录建好并设权限 700 | `yutu` 命令可调用；凭证目录路径 | 路径登记 channel.yaml，client_secret/token 只放该目录 | 必需 | 开源免费 |
| 16 | 渲染引擎与浏览器内核 | 按 RUNBOOKS/05 选型三选一：givemotion（默认，钉死版本号）/ HyperFrames（Node 22+、GSAP/Three.js 等适配器）/ Remotion（React 构建链）；三条都要 headless Chrome 逐帧捕获，Actions 里装好 | 选定引擎 + 钉死版本登记 channel.yaml；冒烟渲染一支成功 | 引擎装在渲染仓 workflow/本机工具链，不入凭证 | 必需（三选一） | givemotion MIT / HyperFrames Apache 2.0 免费；Remotion 非 OSI 开源，≤3 人免费、4 人以上付费（见 RUNBOOKS/05） |
| 17 | 字体 | 定主字体（全频道统一、vendored 本地引用不走 CDN）；渲染仓装目标语言字体包（如 fonts-noto-cjk）；核字体商用许可 | 字体文件 + font_stack 登记 channel.yaml；换字体须复检全部折行 | 字体随渲染代码 vendored；许可文件一并留档 | 必需 | 开源字体免费；商用字体按授权付费 |
| 18 | ASR + OCR 工具 | ASR：Whisper（本地或服务）做口播转写 diff 与外挂 SRT 逐词对齐；OCR：目标语言 OCR 抽帧验字（tesseract 只有英文时不够，须目标语言能力） | Whisper 与 OCR 可调用、目标语言识别实测过 | 本机工具链；若用云服务 key 走保险箱 | 必需 | 本地开源免费（吃算力）；云服务按量付费 |
| 19 | UploadCheck（外部审片对账） | 按 video-qc skill 接 UploadCheck 独立审片（开源引擎本地跑，或 Free 档服务）；只审低清样片 | 引擎/账号可跑一集样片并出报告 | 本机或账号人类自管；报告进 QC 记录 | 必需（对账稳定后可停） | 开源引擎免费；Free 档约 200 分钟/月 |
| 20 | 生图能力 | Agent 自带生图（人设定版/缩略图/精确编辑主引擎）；papercraft 示例的参考图/抠图可选外接生图工具 | 生图可调用、能按人设规格出图并程序化计数核对（含手画面） | 平台能力或连接器托管 key | 必需（外接工具可选） | 视平台/服务而定，预留额度 |
| 21 | YouTube 高级功能与身份验证 | Studio 里完成手机验证；Test & Compare（标题/缩略图 AB）等高级功能需一次性身份验证，只能人类本人办；YPP 达标后 Studio 申请同理 | 高级功能解锁状态；未解锁先单版发布不假装在测 | 状态登记并周复盘跟踪（RUNBOOKS/09） | 必需（可后补解锁） | 免费；验证材料人类自管不交接 |
| 22 | 频道装修与系列规划 | 定系列划分（每系列一个 public 播放列表，API 建后回填 ID）；备头像/横幅/水印/人设图素材与关键词、简介、默认标签、受众/分类/评论屏蔽词 | 装修素材 + 系列清单；逐项落上后读回核对 | 素材入资产库登记；ID 回填 channel.yaml | 必需 | 免费；素材生成见第 20 项 |
| 23 | 素材来源访问与许可 | Google 搜索（图/快照直用判定）、Wayback Machine、Wikipedia 直连、免费素材站（可商用免署名）、官方信息源（创作者官方频道/官网 + 利基一手源，见 osint skill 信息源地图）；AI 实操取材若需登录某 AI 服务，由人类登录 | 上述来源可访问；每件素材记原链接/抓取时间/许可备注，无来源不进包 | 清单随分镜交付；账号人类自管 | 必需 | 多为免费；付费素材站/AI 服务按需，许可接入时复核 |
| 24 | Agent 平台能力 | 确认运行平台具备：长期子会话（指挥化 00–09）、定时任务（AUTOMATION 六件）、看板/空间（全景图+资产盘点）、保险箱/连接器托管、子代理派发；缺哪样先定等价实现 | 六件定时任务能装、子会话能开、凭证能托管 | 平台内配置；凭证永不落明文 | 必需 | 视平台套餐而定 |
| 25 | 本地依赖库与容器 | Python 库 numpy、Pillow（papercraft 脚本）、Playwright + Chrome（capture/BS 兜底，Puppeteer/CDP 等价）；Docker 或 Podman（niche-finder 容器栈） | 依赖装好并冒烟（脚本能跑、浏览器会话能开） | 本机环境；组件放持久目录抗环境替换 | 必需（容器随 niche-finder 可选） | 开源免费 |
| 26 | 决策资料（2 个问题之外） | 利基方向、风格之外还要定：频道国家/内容语言/发布时间时区、主持人自称与表记规则、配色、人设规格、系列与编号口径、AI 合成内容声明口径（containsSyntheticMedia 勾不勾，人类决定） | 答案登记进 channel.yaml（CONFIG 模板字段逐项填） | channel.yaml 实例化文件 | 必需 | 免费；定错后期改成本高 |
| 27 | 存储与额度预算 | 本地磁盘（素材/成片/样片）、Drive 容量（第 4 项）、GitHub Actions 分钟与 artifact（保留约 7 天）、Data API 配额 10,000 单位/天（上传约 1,600/支、搜索 100/次）合并算账 | 容量与额度够跑一轮 7 支；撞限有停手/提额预案 | 预算写进排期；提额走官方不拆项目绕 | 必需 | 免费层起步；扩容/付费按量预留 |
| 28 | 检查件（演练视频） | 首次上传保留一支 private、publishAt 设远期的演练视频，长期不删，作每日健康检查读回对象 | 检查件 video ID 登记 channel.yaml 的 canary_video_id | 频道内私享视频 | 必需（部署时建） | 占一次上传配额 |
| 29 | YPP 与 AdSense（人类必办，达标后） | 订阅/时长达 YPP 门槛后，频道主在 Studio 本人申请合作伙伴计划并关联 AdSense 账号 | 申请/关联状态；周复盘跟踪门槛进度 | Studio 内完成，状态登记 | 达标后必需 | 免费；收款税务信息人类自管 |
| 30 | 方向决策（人类必办，持续） | 新选题池留/砍拍板（每周清单二）、超出包内规矩的事项、付费开通/扩容决策 | 拍板结论；Agent 带已核实选项与建议来问，不空问 | 结论登记进配置/排期 | 持续 | 付费项人类定 |
| 31 | 风控验证（人类必办，触发时） | 被平台风控挑战（验证是你本人/授权失效等）时，人类用可信设备完成验证；Agent 立即停手、不连环重试 | 验证完成、登录态恢复 | 人类设备完成；事件记风控台账 | 触发时必需 | 免费 |

备齐 1、2、3（a/b 二选一）、4、5、6、9、11、12、13、15–18、20、22–24、26 即可开始初始化；7、8、10、19、21、25 容器部分、28 可在部署中后补（14 仅新建分支、27 持续算账、29 达标后、30 持续、31 触发时）。接通细节与已知坑见 `CONNECTORS.md`，人类必办项与完成判据见本文件后文。

## 初始化部署 Prompt（复制给新自主 Agent，一次性搭好脚手架）

在新环境上从零部署时，把下面代码块**整段复制**发给新的自主 Agent。它会照此一次性把脚手架搭好——GitHub 仓库群、指挥化体系、定时任务、连接器、Drive 资产库三库、看板空间、生产流水线，与本包实跑的体系一模一样，一个都不能缺。细节规矩以包内文件为准，prompt 里不重复抄。

> 概念说明：「指挥化」体系下按职责拆分长期分工的「子会话」（00–09 编号，各守一摊、跨集持续），与子会话内临时派去干活的子代理区分——子代理是一次性执行者，子会话是长期分工的责任岗。不同 Agent 平台用各自的会话/线程机制实现即可，编号与职责不变。

```text
你要在当前新环境里，按本部署包（youtube-agent-package）初始化部署一套
YouTube 频道全自动运营体系，一次性把整个脚手架搭好，搭完转入稳态运营。
不要只读不做：能自己落地的全部落地，逐项读回核对，只在人类必办项处停下等我。

【读包顺序】先读 README.md（部署顺序、人类必办项、完成判据），再读
STARTUP_PROMPT.md 全文，然后 WORKFLOW.md（25 节点 + 全局纪律），
再按需读 RUNBOOKS/01–10、CONNECTORS.md、AUTOMATION/、TEMPLATES/、
CONFIG/channel.yaml.template、skills/（papercraft、video-qc、material-capture、osint-material-evidence）。
包内标注「示例」的内容只是帮你理解口径，不是默认设定；其中 papercraft 纸艺只是示例视觉风格（可替换），不是主视觉定版——视觉风格由你按频道定位自定，方法层纪律（分层、同源、转场语义）照用。示例风格库参考：[lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)（99 种代码做片风格，每种含 STYLE.md 与演示片）。选风格先去其画廊看演示、挑一种或改成自己的，定版登记进 channel.yaml 的 `visual_language`；注意其许可证为 Other，只引用方法与风格思路，不整包复制他人内容，复用具体素材/代码前先核许可证。
读完先按 STARTUP_PROMPT 只问我 2 个问题（利基方向、风格），拿到答案后
实例化 CONFIG/channel.yaml，一句话汇报后直接继续部署，不等批准。

【先选部署分支】Google Cloud / OAuth 部分分两块，先确认走哪块、登记进 channel.yaml：
①新建（新账号新频道）：从零建 Cloud 项目、启用 YouTube Data API v3、建 API key、
OAuth 同意屏幕 + 桌面应用客户端、隐私页（用包内通用模板
TEMPLATES/privacy-policy-template.md 填占位符，建 channel-privacy 仓 + GitHub Pages
发布，URL 填同意屏幕）、频道主授权、最后把同意屏幕「发布应用」根治约 7 天过期。
②复用现有 Cloud 项目：跳过建项目与同意屏幕、不新建隐私页（沿用现有隐私页），
只接三样凭证——频道授权 token、OAuth 客户端 ID/密钥、只读 API key，全部走保险箱/
连接器托管，不进包、不进聊天、不落明文文件；接通后跑无害读验证频道身份。
复用须知：配额按项目共用 10,000 单位/天（不是按账号、也不是按频道），上传约
1,600 单位/支；一个项目可挂多个频道账号、无频道数上限，但多频道共抢同一份配额，
排期与调研搜索要算账，撞配额先停非必要调用、需要提额走官方申请、不拆项目绕配额。
复用分支接入新频道照 RUNBOOKS/10-reuse-project-new-channel.md 可执行清单走
（建频道→授权链接→所有者同意→换 token 存保险箱→channels.list(mine) 读回回填
channel.yaml→API key 验证→配额预算→Studio 独有项→常见坑），一步不跳。

【建 GitHub 仓库群】仓库名前缀自定，下文 channel-* 为占位名。先确认 agent 自己的 GitHub 账号已登录（gh CLI active 账号即 agent 账号；账号注册/登录/密码由我本人办，你只给指引、绝不代填凭证）。按下面四个必需仓逐个建好（同名或等价命名均可，建完把实际仓名/可见性登记进 channel.yaml 并报我）；每个仓建好即初始化 .gitignore，拦 .env/credentials*/secret*/token*/key*/*.pem/*.key，凭证永不入库：
- channel-workflow（私有）：工作流总备份仓。初始化内容：本部署包 agent-package/ 全量、工作区镜像 youtube/、connectors/ 连接器文档与 helper（无凭证）、chat-logs/ 聊天日志归档（按子会话标题→日期）、panorama/ 全景图快照（数据源 JSON + 生成脚本 + HTML）。定版产出后 rsync 同步再提交推送；这是整套体系的单一事实源备份。
- channel-render（公开）：GitHub Actions 帧渲染仓，长视频 + Shorts 3:4 都在这渲。初始化：.github/workflows 渲染 workflow（原生 1080p、matrix 一行一段按场分段、装 fonts-noto-cjk 等目标语言字体、artifact 保留 7 天）、串行语义（一次一集、队列不并行抢占）、分段失败可单段补渲。公开仓只放渲染代码与当集 composition，绝不放凭证/私有素材；本机零帧渲染，只写代码/静帧/ffmpeg 拼接/抽帧自检。
- channel-assets（私有）：资产管理仓，只管索引与规则不存正片。初始化：asset_index.json（每条 desc 必填、scope=common/episode_specific、origin_episode）、资产规则与复用登记说明。索引三处同步：本仓 + Drive 主库根目录 + Drive 频道备份库根目录，先更新索引再同步文件。
- channel-privacy（公开）：隐私政策页仓（仅①新建分支建；②复用分支沿用现有隐私页、不新建）。初始化：用包内通用模板 TEMPLATES/privacy-policy-template.md 填应用名/运营者/频道名/联系邮箱占位符，做成静态页 + GitHub Pages 发布，拿到公开 URL 后填进 OAuth 同意屏幕的隐私政策链接与授权网域（youtube.com + Pages 网域），这是同意屏幕能「发布应用」的前提之一。
（与频道解耦的实验仓、历史留档仓不属于脚手架，不建。）
建仓顺序：workflow（先把包和镜像安家）→ privacy（供 OAuth 发布，仅新建分支）→ assets（索引先行）→ render（第一支渲染前就绪）；复用分支只建 workflow/assets/render 三仓。

【建指挥化体系】开以下子会话，标题带数字编号、与现行体系一致；每个子会话开好后
把它的职责、输入输出、交接对象写进该子会话的第一条任务说明：
- 00-资产库：资产库管理——盘点结构、同步各子会话成品/定版、查漏补缺、找文件
- 01-选题方向优化：只做选题（数据调研、定稿、分配集数编号、交选题包），不写脚本
- 02-脚本生成助手：脚本包 + 口播 + 实测 + 定版分镜，整套一次落地
- 03-视频制作渲染：素材、渲染、组装、审片，正片落盘即交运维
- 04-标题-说明-缩略图：包装全套（标题 A+B/C、说明、缩略图 A/B/C、标签、固定评论）一次落地
- 05-运维YouTube：上传、定时、Studio 殿后项、发布检查单逐项读回
- 06-讨论工作流程优化：全线决策收口点 + 工作流全景图维护；卡点和拍板事项都发这里
- 09-Shorts：每集 3 支切片生产、封面、随源片同步公开、补链置顶
- 邮件处理专用：邮箱查收/分拣/起草/回复，发信前先给我过目
分工纪律：脚本进度不回报选题侧；只有渲染是串行的，其余每集一次处理完；
完成即验、验完即交、交了就下一个，交接以落盘 + 回执为准。

【建定时任务】按 AUTOMATION/ 六个模板全部装好并确认首次运行时间：
每日发布渠道健康检查（早间）、交接巡查（每 30 分钟、06:30–21:30）、
防卡巡查（每 2 小时、三方对账）、周四选题任务（凌晨）、
周四包装调优两清单（与选题同轮）、周一工作全景刷新 + HTML 快照同步备份仓。
巡查正常静默，只在真断裂/判不了时报收口子会话。

【连接器与凭证】按 CONNECTORS.md 逐个接通并跑无害读验证：yutu（发布主通道）、
YouTube Data API（只读调研）、Fish Audio（口播）、Soundza（BGM/SFX），
vidIQ/Canva 可选；另接 Google Drive（资产库三库同步）、Gmail/邮箱（邮件子会话用）、Cloudflare Browser（素材抓取 QA/BS 分层线，token 走保险箱）、niche-finder（可选自托管，周四独占、平时停栈）。skills/ 四件（papercraft 为示例视觉风格、可替换，视觉风格按频道定位自定；video-qc、material-capture、osint-material-evidence）装到工作区并在相关子会话任务说明里引用（脚本/分镜/素材侧必引 osint-material-evidence：通用开源情报调查与素材取证方法，分镜调素材按其覆盖制）；TEMPLATES/ 四件（说明模板、脚本包结构、选题卡/claims/来源表、通用隐私政策模板）作为各子会话产出的固定版式。凭证一律走安全存储/连接器托管的安全流程收集，
绝不写进聊天、文件、日志、记忆；需要我办的（账号、OAuth 授权、控制台、
身份验证）只给我分步指引，等我做完你再接手，绝不代填凭证。
OAuth 按所选分支办：①新建——GCP 项目启用 YouTube Data API v3、建 API key（只读调研）、建 OAuth 同意屏幕 + 桌面应用客户端、我跑 yutu auth 授权、隐私页 URL（通用模板建的 channel-privacy Pages）填入同意屏幕、最后提醒我把同意屏幕「发布应用」，根治 refresh token 约 7 天过期，发布状态登记进 channel.yaml；②复用——不建项目/同意屏幕/隐私页，只经保险箱接频道授权 token + 客户端 ID/密钥 + API key，验证读回频道即通，配额与同项目其他频道共用 10,000 单位/天（上传约 1,600/支），用量算账写进日常排期。

【Drive 资产库三库】在我的 Google Drive 建三库并把 folder ID 登记进 channel.yaml：
①主库「Agent 资产库」：按 资产类型（文档/表格/图片/音频/视频/代码与数据/其他）→事务分层、最多三层，成品/定版与我上传的文件都同步一份，凭证统一放「其他/凭证备份」只按路径上传、永不读内容；
②频道备份库：Drive 根目录以频道名建独立库、内按类型分文件夹，只装本频道资产，与 agent 自身资产分开；频道资产主库+备份库双份同步；
③公共资产库：建在频道备份库内、按类型分文件夹，每集除口播文本/音频（含定版脚本）外的资产晋升公共（BGM 属公共），生成/搜索素材前第一步先查公共库（索引 scope=common）复用、没有才生成/搜索。
资产索引 asset_index.json 三处同步（主库根 + 频道备份库根 + channel-assets 仓），每条 desc 必填、无 desc 不登记，先更新索引再同步；成品/定版出新第一时间同步、不攒批；正片/母版不入资产库，低清样片只备最后定版一份（<50M）；口播生成后立即双份备份，发布且样片形成后本地可删。大文件暂存不放 /tmp，上传后逐件比对云端与本地大小。

【频道本体与看板】频道装修逐项读回（关键词、简介、默认标签、头像/横幅/水印、默认上传设置）；按系列建 public 播放列表（API 建好读回 ID 回填 channel.yaml 的 series 段，每集发布入对应列表）；立排期表与内部编号映射（EP 号不进观众文案、系列内「第N回」计数）。建两个看板空间：工作流全景图（25 节点状态看板，06 收口子会话维护，周一刷新 + HTML 快照同步进 channel-workflow 的 panorama/）与资产盘点空间（资产库实时盘点）。建账号风控台账文件（试验账号按正式标准运营：凡限流/授权失效/风控挑战/功能上限/警告/内容审查，记时间/现象原文/触发条件/影响面/处置/恢复/耗时），台账每次更新双同步（推 channel-workflow + 同步 Drive 双库）。channel.yaml 实例化后字段齐全：频道名/handle/ID、利基分层、风格/人设/配色、声线 reference_id、系列与播放列表 ID、资产三库路径、工具账号标识与凭证目录路径（只登记路径不写值）、四个仓库名。

【现行规矩，全部以包内文件为准】至少落实这几条硬线：
- 帧渲染只走 GitHub Actions 既有通道，本地零帧渲染（本机只写代码/静帧/拼接/抽帧自检）
- Studio 独有项只走我本人的 Chrome；任务被挪到云端/身份确认不了立即停手
  （迁移即停手，宁留欠账绝不云端登录 Google）；操作拟人化（落点各异、轨迹平滑曲线、速度不匀、自然停顿）、连续做、撞验证停十几分钟再续，详见 RUNBOOKS/08
- API 能做的先做完，Studio 殿后；调不到只记待办、不卡发布
- 发布 +12 小时滚动定时公开；生产 48 小时一轮 7 支（配比按利基与数据定，见 WORKFLOW）
- 应季选题约 15%，按预计公开月份选目标市场应季题、各线都要，交接包注明月份与理由
- 周四失败案例「每周进化」（进化不是净化）；点赞率只看 ≥100 播放样本
- 素材只为可信度：真实捕获影像才算素材，引用重排卡片/重绘图表不算；先查公共资产库；
  开源情报/素材取证走 skills/osint-material-evidence（一手源优先、覆盖制、缺口写明原因）
- 证据版变体定位可信度底座；A/B/C 三型差异化、标题加重实用感；
  Shorts 封面大字顶部留白 ≥15%；Studio 变体无原地编辑、删测试附原 B/C 图重建
- 全自动最低打扰：包内规矩内的取舍你自己拍板，只有账号/授权/验证、
  新选题留砍、超出规矩判不了的事才找我，且带已核实选项和你的建议

【收尾】对照 README「部署完成判据」逐项自检，逐项报我（配置、连接器、
四个必需仓库及初始化内容、子会话编号体系、频道装修读回、系列/播放列表、第一支全流程、六个定时任务、连接器清单、Drive 三库与资产索引三处同步、skills/模板就位、全景图与资产盘点空间、风控台账），
然后转入稳态：串行生产建库存、+12h 滚动发布、周四两清单与每周进化。
```

## 包结构

```
youtube-agent-package/
├── README.md                  # 本文件：包说明、部署顺序、人类必办项、完成判据
├── STARTUP_PROMPT.md          # ★核心：给全新自主 Agent 的启动 prompt（自包含，可直接粘贴）
├── WORKFLOW.md                # 全流程规范：25 节点骨架 + 全局纪律
├── CONNECTORS.md              # 各连接器接法、用途、已知坑
├── CONFIG/
│   └── channel.yaml.template  # 频道配置模板（部署时由 2 个问题的答案生成实例）
├── RUNBOOKS/                  # 分阶段 SOP
│   ├── 01-topic-research.md   # 选题研究
│   ├── 02-script.md           # 脚本与事实核查
│   ├── 03-voice-storyboard.md # AI 配音与定版分镜
│   ├── 04-materials.md        # 素材搜集与预处理
│   ├── 05-render.md           # 渲染（云端渲染线、本机零渲染）
│   ├── 06-qc.md               # 质检闸门
│   ├── 07-packaging.md        # 标题 / 说明 / 缩略图 / AB 测试
│   ├── 08-publish.md          # 上传、定时、Studio 殿后项
│   └── 09-review.md           # 周复盘与优化回路
├── AUTOMATION/                # 定时任务模板（触发 / 动作 / 静默条件）
│   ├── daily-api-health.md        # 每日发布渠道健康检查
│   ├── handoff-watch.md           # 每 30 分钟交接巡查
│   ├── stall-watchdog.md          # 每 2 小时防卡巡查（三方对账）
│   ├── weekly-topic.md            # 周四选题任务
│   ├── weekly-packaging-lists.md  # 周四包装调优两清单
│   └── weekly-panorama-refresh.md # 周一工作全景刷新
├── TEMPLATES/
│   ├── description-template.txt   # 视频说明（概要欄）模板
│   ├── script-package.md          # 脚本包目录结构说明
│   ├── topic-claims-templates.md  # 选题卡 / claims / 来源表模板
│   └── privacy-policy-template.md # 通用隐私政策模板（新建分支建隐私页用，占位符填充）
└── skills/
    ├── papercraft/       # 示例视觉风格 skill（纸艺 pop-up 举例，可替换；非主视觉定版）
    ├── video-qc/         # 自审片质检 skill
    ├── material-capture/ # 素材抓取分层线 skill（QA > Workers > BS）
    └── osint-material-evidence/ # 通用开源情报调查与素材取证 skill（分镜调素材覆盖制，含 references/source-map.md）
```

## 部署顺序（agent 照此执行，人类只需配合必办项）

0. **启动**：把上节「初始化部署 Prompt」整段复制发给全新自主 Agent（它会先读包、问 2 个问题，再一次性搭好仓库群/子会话/定时任务/连接器/Drive 三库/看板脚手架）；或把 `STARTUP_PROMPT.md` 全文作为第一个 prompt 交给全新自主 Agent。
1. **生成配置**：AI 按答案实例化 `CONFIG/channel.yaml`（利基、风格写入，其余用模板默认值）。
2. **人类必办项**（见上文唯一清单）：人类完成账号与授权类事项，AI 只给分步指引、不代填凭证。
3. **连接器接通验证**：按 `CONNECTORS.md` 逐个接通并跑无害读验证。
4. **频道装修**：按 CONFIG 完成 Studio 基础设置、视觉物料（头像/横幅/水印）并逐项读回复核。
5. **选题系统**：建选题池、系列与播放列表结构、排期表；装好周四选题任务。
6. **生产流水线**：按 `RUNBOOKS/` 01→08 跑通第一支视频全流程（脚本→口播→分镜→素材→渲染→QC→包装→上传定时）。
7. **巡查与定时任务**：按 `AUTOMATION/` 全部装好（健康检查、交接巡查、防卡巡查、周任务）。
8. **转入稳态**：串行生产库存、每日定时发布、周四两清单优化回路、周复盘。

## 人类必办项（即上表子集，不另列清单）

人类必办项已并入上文「前期准备与人类必办清单」唯一清单，此处只给索引、与上表编号一一对应，不再重复维护第二份：

- 账号与频道：第 1 项 GitHub 账号、第 2 项 Google 账号与 YouTube 频道、第 13 项邮箱体系——账号归属与实名在人类。
- Cloud 与授权：第 3a 项建项目/API key/同意屏幕/桌面客户端并「发布应用」根治约 7 天过期（②复用分支跳过 3a 与第 14 项隐私页，只经保险箱交接 token/客户端/API key 并确认配额共用口径）、第 15 项跑一次 `yutu auth` 频道主登录同意。
- 第三方注册与付费：第 5 项 Fish Audio、第 6 项 Soundza、第 7 项 vidIQ（可选）、第 8 项 Canva（可选）、第 9 项 Cloudflare、第 4 项 Drive 授权——注册与付费决策在人类。
- 本人验证：第 21 项高级功能一次性身份验证（解锁 Test & Compare 等）、第 29 项 YPP 申请与 AdSense 关联、第 31 项风控挑战时可信设备验证。
- 决策：第 26 项决策资料（含 AI 合成内容声明口径）、第 30 项选题留/砍与超规矩事项。
- 登录环境：第 11 项人类 Chrome 登录频道主账号并保持插件在线；第 23 项 AI 实操取材需登录时由人类登录。

其余一切（选题执行、脚本、配音、分镜、素材、渲染、质检、包装、上传、定时、巡查、复盘、资产备份）由 agent 按包内规矩自动完成。

## 部署完成判据

- [ ] `CONFIG/channel.yaml` 已实例化，利基/风格/声线/视觉系统字段齐全
- [ ] 全部连接器接通并通过无害读验证（见 CONNECTORS.md 各节判据）
- [ ] 频道装修完成且逐项读回核对（基础设置、关键词、简介、默认标签、头像/横幅/水印）
- [ ] 系列与播放列表已建（API 读回核对），排期表已立
- [ ] 第一支视频走完全流程并定时发布（上传→读回核对→Studio 殿后项落上或记待办）
- [ ] `AUTOMATION/` 六个定时任务全部装好并至少各成功跑过一次（或确认首次运行时间）
- [ ] 资产索引已建（desc 必填），备份通道已通
- [ ] GitHub 仓库群已建：channel-workflow（私有）/channel-render（公开）/channel-assets（私有）三仓初始化完成且 .gitignore 拦凭证；①新建分支另建 channel-privacy（公开，通用模板填占位符、Pages 已发布），②复用分支沿用现有隐私页不新建
- [ ] 子会话编号体系已开齐（00/01/02/03/04/05/06/09 + 邮件处理专用），各子会话职责说明已落
- [ ] Drive 资产库三库已建（主库/频道备份库/公共资产库），folder ID 已登记，索引三处同步已通
- [ ] OAuth 已通：①新建分支同意屏幕已发布（隐私页 URL 已填）、refresh token 过期风险已根治；②复用分支 token/客户端/API key 经保险箱接通并读回频道，配额共用口径已登记
- [ ] skills 四件与 TEMPLATES 四件就位；全景图与资产盘点空间已建；风控台账已立并双同步

## 纪律摘要（详见 WORKFLOW.md 与 STARTUP_PROMPT.md）

- **凭证纪律**：任何 key/token/密码绝不写入文件、聊天、日志、记忆；只走安全存储与连接器托管；凭证文件只按路径引用。
- **API 优先**：官方 API 能做的先做完，浏览器/Studio 独有项殿后；调不到只记待办、不卡发布。
- **账号安全**：登录环境固定（同一台设备/浏览器/IP），不反复退出重登；被风控挑战立即停手等人类。
- **交接纪律**：完成即验、验完即交、交了就下一个；落盘 + 对方回执才算交接完成，不以聊天回报送达为准。
- **内容红线**（金融类）：不荐股、不推荐具体金融商品、不编收益数字；数字必挂一手出处并标时点；每支带免责。
- **示例声明**：本包个别地方出现的具体赛道/排期/数值均为**示例**（标注「示例」），是帮新 agent 理解口径用的，不是新频道的默认内容；新频道的一切以它自己的 `channel.yaml` 为准。

## 常见问题

### YouTube 每周都要重新授权一次，怎么办？

这是 OAuth 同意屏幕还在「测试」模式：测试模式下 refresh token **7 天过期**，所以每周要重新授权。根治办法是把同意屏幕**发布成正式版**，不用改代码：

1. 打开 Google Cloud 控制台 → API 和服务 → OAuth 同意屏幕（Google Auth Platform → 目标对象/受众）。
2. 发布前把应用信息填齐（正式版条件）：
   - 应用名称、用户支持邮箱、开发者联系邮箱；
   - **隐私政策 URL**（没有现成页面的，用包内通用模板 `TEMPLATES/privacy-policy-template.md` 填占位符，建公开仓 + GitHub Pages 发布，见初始化 Prompt 新建分支）；
   - 应用主页 URL 与授权网域：用到才填（有主页/自定义域时填，并把隐私页所在域加入授权网域）；
   - scope 声明：把实际要用的权限（如 `youtube.upload`、`youtube`、分析类）逐个声明，只声明用到的。
3. 点「发布应用」，状态即从「测试中」切到「正式版（生产中）」——**点发布即切、不等审核**，当场生效。
4. 发布后**重新授权一次**，拿到新的长期 refresh token 存入安全存储；之后 token 不再 7 天过期。

注意：用了敏感权限（如上传）又未过 Google 验证时，授权页会弹「未经验证」警告（点「高级 → 继续」即可），且授权用户总数上限 100——自用几个频道完全够，不影响 token 有效期。只有用户量做大、要去掉警告时，才需要提交 Google 验证审核。复用已有 Cloud 项目的部署（复用分支）沿用原项目已发布的同意屏幕与隐私页，不必重复这一步。

### 授权了却传不到目标频道 / 读回的频道不对？

多半是授权时选错了账号：频道挂在品牌账号下时，授权页必须选**该品牌账号**（不是个人账号），且登录的 Google 账号须是频道所有者。授权后立刻用 `channels.list(mine=true)` 读回频道 ID/名称与预期核对，对不上就撤销该 token、换正确账号重新授权，别带着错 token 继续。

### 配额不够用 / 上传被限？

YouTube Data API 配额按 **Cloud 项目**算（默认 10,000 单位/天），不是按频道：同一项目下挂多个频道共用一份配额，上传一支约 1,600 单位。频道数没有上限，但多频道要合并排上传预算；不够走官方申请提额，不要拆多个项目绕配额（违反条款）。

### 授权突然失效（token 被撤销）怎么恢复？

refresh token 被撤销/失效不能自愈，但可远程恢复：重新生成授权链接 → 频道所有者账号在可信设备上登录同意 → 回传回调地址换新 token → 存入安全存储并读回频道验证。一次性授权码与回调 URL 不保存、不入聊天记录。平时防失效：token 只存一份一处刷新，登录环境固定，不反复退出重登。

## 许可证

本部署包以 MIT 许可证开源（见 [LICENSE](LICENSE)）：可自由使用、复制、修改与再分发，保留版权与许可声明即可，不提供任何担保。包内引用的第三方示例（如示例风格库）遵循其各自许可证，使用前自行核对。
