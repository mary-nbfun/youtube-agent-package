# RUNBOOK 10 — 复用现有 Cloud 项目接入新频道（可执行清单）

适用：已有 Google Cloud 项目（YouTube Data API v3 已启用、OAuth 同意屏幕已发布、隐私页已上线），新频道直接挂到同一项目下运营。不建新项目、不建新同意屏幕、不新建隐私页。关联靠 OAuth 授权那一步：谁登录同意，token 就绑谁的频道，不靠事先报频道名。

凭证纪律（全程）：客户端密钥、refresh token、API key 只走保险箱/连接器托管，绝不进聊天、部署包、仓库、日志明文；引用只用路径/连接器名。人类账号的登录与同意由人类本人做，agent 只给链接与分步指引、绝不代填凭证。

## 步骤

### ① 人类建频道
- [ ] 决定频道归属：个人账号频道 vs 品牌账号（Brand Account）频道。品牌账号可多人管理、与个人账号解耦，多频道运营优先品牌账号。
- [ ] 人类在 YouTube 建频道（或在品牌账号下新建），定频道名/handle/头像等基础装修。
- [ ] 记下频道所有者 Google 账号（品牌账号记其管理者账号）——第 ③ 步必须用这个账号授权，选错账号 token 就绑错频道。
- [ ] 确认该账号已开两步验证；Studio 能直接进该频道后台（登录态确认以 Studio 本身为准）。

### ② 生成 OAuth 授权链接
- [ ] 用现有项目的桌面应用客户端 ID 生成授权链接，参数要点：
  - `scope` 按需最小集：`https://www.googleapis.com/auth/youtube.upload`（上传）+ `https://www.googleapis.com/auth/youtube`（元数据/播放列表/评论等管理）；要读自家数据再加 `https://www.googleapis.com/auth/yt-analytics.readonly`。
  - `access_type=offline` + `prompt=consent`：确保返回 refresh token（不加 prompt=consent 时重复授权可能不给 refresh token）。
  - `redirect_uri` 用桌面客户端的 loopback（如 `http://localhost:<端口>`），与客户端登记一致。
- [ ] 链接只发给频道所有者本人；链接本身不含密钥，但不要公开张贴。

### ③ 频道所有者登录同意
- [ ] 所有者打开链接，用**频道所有者账号**登录（多账号时在账号选择器核对头像/邮箱；品牌账号频道在授权页确认选的是目标频道）。
- [ ] 同意全部 scope；浏览器跳到 loopback 回调页（可能显示无法连接，正常），把完整回调 URL（含 code）回传给 agent。code 是一次性的，不入聊天记录之外的任何文件，用完即弃。

### ④ 换 token 并存保险箱
- [ ] agent 用 code + 客户端 ID/密钥向 Google token 端点换 access token + refresh token。
- [ ] refresh token 存保险箱/连接器托管（如 yutu 文件模式：凭证目录权限 700，`client_secret.json` + `youtube.token.json`）；每个频道一份独立 token、独立凭证目录，不与既有频道共用文件。
- [ ] 不把 token 内容打印到聊天/日志；验证只报「已存/可读回频道」。

### ⑤ 验证频道身份并回填
- [ ] 用新 token 调 `channels.list(part=snippet, mine=true)`（或凭证目录内 `yutu channel list --for mine`），读回频道 ID 与频道名。
- [ ] 读回的频道与目标频道逐字核对（ID + 名称）；对不上 = 授权选错账号，停手重走 ②–④，不将就。
- [ ] 把频道 ID/名/handle、所有者账号、部署分支=复用、token 存放路径登记进 `channel.yaml`。

### ⑥ API key 读数据验证
- [ ] 现有项目 API key 经保险箱接为只读连接器（不新建 key 亦可；如需区分用量可同项目另建一把并限 YouTube Data API v3）。
- [ ] 无害读验证：`regions` 返回百余地区、或按新频道 ID `channels.list` 读回公开数据一致。

### ⑦ 配额共用与上传预算
- [ ] 配额按**项目**共用 10,000 单位/天（不是按账号、不是按频道）；上传约 1,600 单位/支，全项目一天约 6 支上传封顶，多频道排期要合并算账。
- [ ] 搜索 100 单位/次，调研搜索省着用；发布日不跑上传演练。
- [ ] 撞配额（quotaExceeded）：停非必要调用、等太平洋时间午夜重置；长期不够走官方提额申请，不拆项目绕配额（条款禁止）。
- [ ] 在排期表标注每频道每日上传预算，合计不超项目配额。

### ⑧ Studio 独有项
- [ ] Test & Compare、结束画面、卡片、置顶评论、相关视频链接等 API 做不了的，仍走频道所有者自己的 Chrome（插件），拟人节奏连续做、撞验证墙停十几分钟再续、再撞停手回报。
- [ ] 任务被挪到云端/窗口身份确认不了是所有者 Chrome 时立即停手：不打开 Google 页面、不输凭证，宁留欠账（迁移即停手）。云端浏览器绝不登录 Google 账号。
- [ ] Chrome 调不到只记待办、不卡流水线；Studio 项以实际读回为准才报「已设」。

### ⑨ 常见坑
- **选错账号/品牌账号**：授权时登录的是个人账号而非品牌账号管理者、或多频道时选错频道 → token 绑错频道。第 ⑤ 步读回核对就是防这个；错了撤销该授权后重走。
- **token 约 7 天过期**：只发生在同意屏幕「测试模式」未发布时。复用分支的项目同意屏幕应已发布，refresh token 不受 7 天限制；若仍过期，先查同意屏幕发布状态，发布后重新授权一次。
- **授权被撤销/失效（invalid_grant）**：不能自愈，但可远程恢复——重跑 ②–④，agent 给链接、所有者手机/电脑登录同意回传回调即可，几分钟恢复；不保存一次性 code/回调 URL。
- **重复授权不给 refresh token**：漏了 `prompt=consent`。补上重新授权。
- **scope 不够**：上传通但改元数据/读 Analytics 报权限不足 = scope 缺项；加 scope 重新授权（旧 token 作废换新）。
- **配额误判**：新频道第一天就 quotaExceeded，多半是同项目其他频道/调研把当天配额用完了，不是新频道的问题；查项目配额用量再排期。

## 完成判据
- [ ] `channels.list(mine)` 读回频道 ID/名与目标频道一致，已回填 channel.yaml
- [ ] token 在保险箱/凭证目录（700），聊天/包/仓库无明文
- [ ] API key 无害读通过
- [ ] 每日上传预算已按项目共用配额排进排期
- [ ] Studio 独有项待办清单已建（或已落并读回）
