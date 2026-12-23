# 变更记录

## v1.15.1 — 2026-12-23

Changes since v1.15.0.

### Verified environment
- claude CLI: 2.1.332
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.353

### Other
- chore(deps): port ws/engine.io security patches and adapt polling buffer limit
- chore(deps): port cross-spawn, hono, and minimatch security patches to dev

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.15.0...v1.15.1

## v1.15.0 — 2026-12-22

Changes since v1.14.0.

### Verified environment
- claude CLI: 2.1.332
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.353

### Features
- feat(queue): 排队消息「立即发送」——带 priority:'now' 交给 CLI，当前这一轮让路
- feat(queue): 排队消息没发出去时推一条通知，并列进「需要你」
- feat(queue): 手机前端接上排队消息，运行中打字主位变排队，回合结束自动发出
- feat(context): 上下文面板加彩色分段、MCP 工具和记忆文件列表
- feat(statusline): 状态栏 ctx 段点进上下文面板，显示距自动压缩和用量明细
- feat(workspace): 工作区 sheet 加「产出」tab，列出本会话产出的文件
- feat(header): 顶栏只留抽屉、延迟、工作区胶囊和 ⋯
- feat(environments): 新会话页可以保存和选择环境
- feat(statusline): 状态面板末行显示本电脑、worktree 标记和完整路径
- feat(queue): 服务端暂存排队消息，回合正常结束后替用户发出
- feat(tasks): 手机上能看运行中后台任务的输出
- feat(agent): 手机上显示工具被自动拒绝和磁盘写丢的提示
- feat(agent): 手机上显示思考摘要
- feat(files): 手机上能打开消息里的本机文件链接
- feat(interrupt): 分清手动中断和非手动中断，历史里留下中断标记

### Fixes
- fix(css): preserve display and transform behavior after Tailwind upgrade
- fix(push): migrate to web-push 4 named exports
- fix(queue): 收口立即发送异常并保留提前到达的停止来源
- fix(queue): 立即发送——queued 帧到达前点停止也连它一起停；失败时回合已结束则转未发送
- fix(drawer): VS Code 驾驶的会话显示运行态，外部驾驶员不再按白名单认
- fix(push): 「排队消息没有发出」单独占通知 tag，不被同会话的「任务出错」替换
- fix(queue): 撤回和排队的回执丢了或晚到时，话不丢、不串会话、不发两遍
- fix(context): 确认压缩后再查一次能不能压
- fix(outputs): 链接目标里的成对括号和转义括号算路径
- fix(environments): 处理 CodeRabbit 评审里成立的问题
- fix(environments): 读分支失败时不取消环境要的 worktree
- fix(environments): 选环境时模型和 worktree 不再落空
- fix(queue): 排队消息进实例之前都能停止和取回
- fix(audit): 读审计时折叠连续重复，刷屏盖不住面板里的设备记录
- fix(agent): 汇报轮的 result 不再结算排在它后面的手动消息
- fix(sheets): 打开时已聚焦里面的控件就不抢回容器，改名输入框拿得到焦点
- fix(files): 目标行恰好在下一页时接着续页，mock 不再回显路径
- fix(agent): 中断来源在让出之前记录，配对 result 抢先到时不再错标成 cli
- fix(app): 删掉 #521 合并时重复进来的复制按钮 helper
- fix(drawer): 当前文件夹只在切到它时自动展开，手动折叠后不再被弹开
- fix: 全新安装核对的 16 处问题（首台设备引导、doctor/体检口径、终端批准的审计归因等）

### Other
- chore(deps-dev): bump eslint from 10.16.0 to 10.17.0
- chore(deps): bump @anthropic-ai/claude-agent-sdk to 0.3.353
- chore(deps-dev): bump Playwright to 1.66.1
- chore(deps): bump jose from 6.3.0 to 6.3.1
- chore(deps-dev): bump Playwright to 1.65.2
- chore(deps): bump @anthropic-ai/claude-agent-sdk to 0.3.337
- chore(deps-dev): bump globals from 17.14.0 to 17.15.0
- chore(deps): bump jose from 6.2.17 to 6.3.0
- chore(deps-dev): bump eslint from 10.15.0 to 10.16.0
- chore(deps-dev): bump Playwright to 1.65.1
- chore(deps): bump dotenv from 18.0.9 to 18.0.10
- chore(deps-dev): bump eslint from 10.14.0 to 10.15.0
- chore(deps): bump jose from 6.2.15 to 6.2.17
- build(css): migrate Tailwind to v4 with visual compatibility
- chore(deps): update Agent SDK to 0.3.319
- chore(deps): port Hono security patches to dev
- docs: 修复源码归档中的测试索引死链
- docs: 补齐新装与 Cloudflare 指引并精简项目文档
- chore(deps-dev): bump globals from 17.13.0 to 17.14.0
- chore(deps): bump jose from 6.2.14 to 6.2.15
- test(environments): cover branch failures and folder switches while loading
- refactor(server): 把 user:message 的发送闸抽成 send-gate.js
- test(unit): 升级保护加上 getTaskOutput
- test(unit): 未声明的 Query 方法被上游删掉时让升级 PR 变红
- test(gates): 图 00 断言随 SDK 升级改为 0.3.316
- refactor(frontend): 简化批 6，收拢 session:switch 兜底并删 mirror 残留
- refactor: 收拢桥安装器、运维脚本和门禁里的重复实现
- refactor(frontend): 简化批 5，前端低风险去重
- refactor(backend): 把后端复制粘贴的几处收成一份
- refactor: 删掉运行时零引用的死代码
- refactor(agent): 五处取消挂起提问的循环合成 _cancelPendingQuestions
- docs(claude-md): 补 worktree 纪律、临时 server 关桥和 worktree 里的全量测试拆法
- docs(readme): 站点链接换成自定义域名 ccm.osolee.cc.cd
- chore(deps): bump jose from 6.2.13 to 6.2.14
- chore(deps-dev): bump eslint from 10.13.0 to 10.14.0
- chore(deps): bump @anthropic-ai/claude-agent-sdk from 0.3.310 to 0.3.316

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.14.0...v1.15.0

## v1.14.0 — 2026-11-03

Changes since v1.13.0.

### Verified environment
- claude CLI: 2.1.317
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.310

### Features
- feat(perf): 手机上的性能记录自动上报进 server 日志，perf-report 按维度出分位值
- feat(mcp): MCP 服务器要表单输入或 URL 授权时，手机上能看到并作答（接入 onElicitation）
- feat(tasks): 把在跑的前台命令 / 子代理转到后台（终端 Ctrl+B）
- feat(sessions): 网页端给会话改名（SDK renameSession），抽屉兜底路径认 /rename 的自定义标题
- feat(mcp): 宿主机页的 MCP 服务器改为实时状态，能重连、启停（对应终端 /mcp）
- feat(slash): 斜杠菜单改用 supportedCommands()，带说明、参数提示和别名，新工作区首条消息前就有完整菜单
- feat(question): AskUserQuestion 改走 allow + answers，拆开「不回答」和「中止本轮」
- feat(permissions): settings 禁用了 auto 模式时，Auto 置灰并说明原因，服务端拒切
- feat(agent): init 时保存 CLI 上报的 capabilities，提供 hasCliCapability（行为不变）
- feat: add manual theme preference (light / dark / system)
- feat: add scroll-to-bottom affordance when reading history
- feat(question): 多题提问可来回切题改答案，复查后整组提交
- feat(drawer): 文件夹行「⋯」菜单（全部标为已读 · 断开连接），长按连接根拖动排序，取代置顶
- feat(drawer): 会话行只留「⋯」一个入口，关闭 / 删除 / 标已读未读都进菜单
- feat(service): 抽屉「服务」小节的推送失败、限速锁定、前端错误也能「忽略」
- feat(drawer): 文件夹长按「置顶 / 取消置顶」，顺序存数据目录、不动 WORKDIRS（#305）
- feat(history): 历史渲染半路停下时记日志，提示条上原地给「重新加载」，顶栏加「⋯」常驻入口（#307 第 1、3 步）
- feat(settings): 设置页底部加「重新加载」与「重置本机数据」两档（#302）
- feat(settings): 设置里加「关于」页：版本与作者、许可证原文、第三方组件、检查更新（#303）
- feat(service): 「N 个文件夹找不到了」告警加「管理工作区 / 重新检查 / 忽略」（#301 第一期）
- feat(drawer): 文件夹长按「全部标为已读」，目录角标与未读 chip 同源（#300）
- feat(outbox): 离线连发恢复后按序排队，本轮结束自动续发；真正发出时气泡挪到最后
- feat(drawer): 「显示全部」之后可以「加载更多」；「稍后再看」组排回本页之后
- feat(acceptance): 新增 tests/acceptance 验收套件骨架，迁入 378 条用例
- feat(resume): 续接会丢掉一段对话时先问再发（检测 + 面板 + 一键分叉），接管时提醒活终端
- feat: 抽屉里断开文件夹；选文件夹一步开会话
- feat: 没有文件夹也能用——零文件夹照常启动，只剩「无文件夹」
- feat(widget): 手机上显示桌面端 show_widget 画的 SVG 图
- feat: 会话里的工具截图与用户贴图在手机上显示
- feat(doctor): 已连接文件夹的布局提示——多余的 worktree 条目、无文件夹目录在 git 仓库里或不可写
- feat(no-folder): 离线「无文件夹」每批只开一个会话；删除时说清临时目录一并删除；删后按小节失效缓存
- feat(picker): 「选文件夹」面板——新会话在哪开、手机上直接添加 / 新建文件夹、无文件夹
- feat(drawer): 抽屉按项目分组——子文件夹自成一节、平级 worktree 随仓库、「无文件夹」在用时一节
- feat(folders): 手机上添加 / 新建文件夹、「无文件夹」会话接进 server
- feat(folders): 添加 / 新建文件夹的判据与 scratch 目录的建删（只加模块，尚未接线）
- feat(sessions): 项目清单与成员目录——平级 worktree 并进仓库、子文件夹自成项目、无文件夹可列
- feat(scope): 显式传入越界 cwd 一律拒绝，不再静默回落当前查看目录
- feat(scope): server 各闸门改走「已连接的文件夹」授权判据
- feat(scope): 「已连接的文件夹」的统一授权判据（只加模块，尚未接线）

### Fixes
- fix(busy): 后台子代理在主轮结束后推流，不再反复点亮运行条
- fix(audit): 已删掉的已连接文件夹不再记越界；完全相同的审计 60 秒内合并计数
- fix(3a): 最近一段切不开、等更早那段时留着加载卡；这时实例变了也给「重新加载」
- fix(sync): 截顶会话的点击预取凭 diskTotal 核对，不再白拉第二遍历史
- fix(sync): replayed 也不计 slash_commands——刚续接的实例缓冲里只有元数据，切入不该判成 reload
- fix(3b): 截顶的会话不复用预取，sync:since 报的条数核对不了就当场重新拉
- fix(2d): SDK 抛错回落的降级列表只缓存 4s，SDK 恢复后不再一直给降级结果
- fix(dist-manifest): 静态 import 扫描不再把模板字符串里的 from '…' 当成依赖
- fix(1c): CodeMirror 按整包执行完判就绪，不拿核心全局当作 mode 已到（PR #484 review）
- fix(perf): 打开会话的步骤凭这一次的凭据记，不再只比 sid
- fix(perf): 长任务汇总算上收尾所在的那个任务
- fix(history): 历史还没落地时不存会话 DOM 缓存，切回不再停在只有提示条 (#307)
- fix(drawer): 被分页挤出的已开会话按时间排回列表，不再顶到最前
- fix(#473): 搬家后点过的模型不被 instances 广播冲掉
- fix(#473): 搬家后续聊不把外部模型带进发送
- fix(#473): worktree 被删后代码面板恢复回落父仓
- fix(#473): 收窄外部迁移恢复的范围，补齐拒绝与取代时的回执
- fix: recover externally relocated session context (#473)
- fix(effort): 底栏胶囊只显思考档名，「· CLI 默认」后缀留在 title 与摘要
- fix(mcp): elicitation 表单的 date-time 默认值换算成本地时刻；字符串上限不再由浏览器按 UTF-16 截断
- fix(mcp): 宿主机页 MCP 现查只认最后一次，切走前那个实例的晚到回执不再顶掉新结果
- fix(tasks): 切回会话后工具卡上的「后台运行」能找回；sync-catchup 不再把瞬时快照算成重发
- fix(drawer): 边缘手势让位给 sheet 与横向滚动；会话行「⋯」热区扩到 48px
- fix(style): 语义色支持 Tailwind 透明度修饰（bg-danger/10 等）
- fix(layout): 未读胶囊挂进 composer 顶边外侧，随 composer 长高上移
- fix(layout): 桌面挂着审批 / 提问时侧栏仍可点；桌面高度改 100dvh
- fix(layout): ≥768px 消息阅读宽度与 composer 对齐，消息区仍铺满整列
- fix(sessions): 改名的退出补写与后续改名按会话排队；迟到的改名回执不碰新开的 sheet
- fix(mcp): 终端驾驶时 MCP 只给快照；查看的会话被切走时卡片跟着换
- fix(slash): scout 晚到时用户已切到别的工作区，命令清单只落缓存、不推给手机
- fix(history): listSessions 关掉 SDK 的 worktree 展开，别让别棵树的会话挤占候选窗
- fix: confirm before removing missing workspaces; align legacy and trim checks
- fix: give the console drawer a real background (no alpha classes on bare vars)
- fix: keep keyboard focus on the task row control across re-renders
- fix: make widget charts and native controls follow the manual theme
- fix: count queued question cards, not queued questions
- fix: anchor the scroll-to-bottom button to the message column
- fix: announce turn start and end once instead of going silent
- fix: inert only what the session-blocked surface covers
- fix: don't let the settings Escape listener re-close what a sheet already handled
- fix: switch .ccm-sheet visibility instantly on open so initial focus lands
- fix: keep the shared scroll lock balanced and enlarge the drag-handle hit area
- fix: expire retained terminal state 60s after the last observation
- fix: keep the ☐/☑ glyph out of multi-select option names
- fix: pin permission actions to the sheet bottom on short viewports
- fix: one-tap remove missing workspaces from alert (#355)
- fix: console log palette tokens + fill-into-input copy
- fix: replace push subscribe alert with inline status receipt
- fix: make drawer unread chip a visible mark-as-read control
- fix: restore bg-task-row click target for expand
- fix: add expand indicators and aria-expanded for expandable rows
- fix: aria patches for discover hint, change badge, and controls
- fix: honor prefers-reduced-motion for remaining UI animations
- fix: switch PWA manifest theme_color with dual light/dark files
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: refresh queue progress when resolve shrinks queue while open
- fix: show remaining approval/question queue count in sheet
- fix: enlarge and deconflict message/control touch targets
- fix: keyboard and SR access for @ and / composer hints
- fix: throttle noisy aria-live updates
- fix: use bg-cta for dark-mode solid white-on-accent CTAs
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: keep bypassPermissions tile in viewport for P0-09r
- fix: keyboard access for effort tiles and rewind list
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: keep sidebar interactive under session-blocked overlay
- fix: focus trap for session-blocked surface
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: add global :focus-visible focus ring
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: consistent Escape to dismiss sheets
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: sheet-open transitions via class selector
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: settings scroll-lock idempotency and sheet focusInto E2E
- fix: sheet scroll lock and honest drag handles
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: roll back language pref when reload is cancelled
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: retain terminalState for sessionsDot after drawer close
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: preserve rewind mode disables after confirm failure
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: show visible feedback on icon-only config refresh
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: allow Enter-to-send on touchscreen laptops
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: AskUserQuestion option card hit target (#400) and checkbox a11y (#382)
- fix: align question arming disabled opacity with P0-08i
- fix: disable AskUserQuestion controls while sheet arming
- fix: arm AskUserQuestion sheet against mis-taps
- fix: keep permission actions reachable on short viewports
- fix: show approval/question failure inside open sheet
- fix: route approval/question answers to owning instance
- fix(drawer): 拖动排序别的文件夹不该把当前工作区连带强制展开
- fix(question): 整组提交里别处已答的题忽略，不再整组拒收
- fix(question): 组里后几题还没送到时不放行整组提交
- fix(rewind): 分叉前复制来的轮次不再报「无代码改动」，并指回原会话
- fix(rewind): 回退的锚点沿父链取，不再锚到被放弃的那条分支上
- fix(rewind): 回退后不再把整段对话在屏幕上重复一遍
- fix(fork): 气泡长按还给系统选字，想复制文字时不再弹分叉确认
- fix(drawer): 菜单接力开确认框时焦点不被拽回模态层背后；菜单补上滑入滑出
- fix(drawer): 会话列表照抄桌面端「显示更多 / 收起」，一键已读覆盖更早会话
- fix(sync): 重连重定基线不再把己方 sdk-ts 写盘判成终端写入
- fix(history): 手动重新加载作废上一轮加载，画完按服务端快照补回待审批（#354 review）
- fix(settings): 重置期间，确认前已排上的重连定时器不再握手（#352 review）
- fix(test): single-source-of-truth 在没有 git 的环境里退回目录遍历（#351 review）
- fix(gates): 点名 invariants 排除目录本身也拦下；目录形态的替代命令展开成 glob（#351 review）
- fix(gates): 替代命令从原文切词、保留引号（#351 review）
- fix(test): single-source-of-truth 的扫描面改走 git ls-files，本机验收产物不再让 test:unit 恒红
- fix(gates): 单文件验证被拒时只指去跑那几个文件，不再放大成 5 档全量
- fix(service): 「重新检查」在热加载早退时回失败，配置文件写坏时不再清空白名单（#301 review）
- fix(read-state): read:sync 的 clamp 保住同一会话 seen 与 manual 的先后（#300 review）
- fix(outbox): 改投后的在途条目登记即落盘，等 ack 时刷新恢复的是改投后的路由
- fix(outbox): 离线消息有结论之前一直落盘，排队等本轮结束时刷新不再丢
- fix(models): 模型清单重发时不再冲掉用户刚点、还没发出去的模型
- fix(files): 文件面板只认最近一次读请求的回执，重开同一文件不再把正文接两遍
- fix(desktop): 日志窗口尾读起点切在汉字中间时不再整屏空白
- fix(folders): 目录已经被删了也能在手机上断开
- fix(release): 预检拒绝发版时不再还原用户没提交的 package.json / lock / CHANGELOG
- fix(gates): 测试守卫不再放行写在脚本之后的 --check
- fix(fork): Android 真机长按气泡弹不出分叉确认（O136）
- fix(gitignore): node_modules 去掉尾斜杠，让软链也被忽略（test:docker 在新克隆上不再红）
- fix(i18n): 有截断元数据时以它为准，没截断的原文以同样几个字结尾也不翻译（#341 review）
- fix(css): 代码块「复制」的可点高度补到 44（O130）
- fix(server): 重启被拒的提示把 npm run dev 也列进去（O133）
- fix(agent): 进程被信号终止时，中断原因不再带无关的 stderr 尾巴（O132）
- fix(i18n): 英文界面下工具卡与历史思考块的截断尾巴、脱敏占位跟随界面语言（O131）
- fix(folders): 清单改不了时新会话页选择面板里的「添加文件夹」同抽屉置灰并说清为什么（O129）
- fix(outbox): 「交还不了」只认判了 stale 的死信，由暂存时判定并随条目落盘（PR #339 review）
- fix(outbox): 升级前入队的离线消息被拒后在眼前的会话里交出原文；首次绑定视图不再把离线提示当成会话缓存（O135）
- fix(compose): 新会话页离线发出的消息因文件夹被断开而拒收时，留住新会话页与「已断开」提示（O128）
- fix(agent): backend 规则覆盖 scripts/ 下所有配置读写入口（PR #335 review）
- fix(compose): 新会话页续接用实例最后的驾驶目录（PR #328 review P1）
- fix(compose): 新会话页认领实例时不算正在终止的实例（PR #328 review P1）
- fix(sessions): 搜索的 SDK 标题 overlay 覆盖到浏览窗硬顶（PR #333 review P2）
- fix(sessions): meta 缓存满了只更新已有条目，不再被新→旧扫描冲刷（PR #333 review P2）
- fix(sessions): 读 transcript 的并发按整个进程共用一个上限（PR #333 review P1）
- fix(sessions): 首条消息只留前 1000 字作搜索键，meta 缓存不再可能常驻几百 MB（PR #333 review P2）
- fix(destroyed): 中断面只认按实例记的崩溃原因，不回落会话级（PR #329 review P2）
- fix(compose): 「已断开」按已连接的根判，不按展示用的项目清单（PR #330 review P2）
- fix(destroyed): 会话级旧原因不挡回放队列里这一次的崩溃原因（PR #329 review P2）
- fix(agent): 纯文本回落只认 Bash，不按 stdout 形状判（PR #332 review P2）
- fix(sessions): 搜索读 meta 分批打开 transcript，不因 fd 上限静默丢会话（PR #333 review P1）
- fix(compose): 「无文件夹」页被别的设备换走时不说「已断开」（PR #330 review P2）
- fix(destroyed): 进程在拿到会话 id 之前崩溃，中断面也写出原因（PR #329 review P2）
- fix(files): 行多的纯文本文件也能编辑，点「编辑」才挂 CodeMirror（O103）
- fix(sessions): 标题搜索扫全部会话，500 名以外的旧会话也搜得到（O100）
- fix(agent): Bash 工具卡显示终端那份纯文本，不是 tool_use_result 的 JSON（O116）
- fix(compose): 新会话页开出的实例没了，这一页的消息续接它的会话（PR #328 review P2）
- fix(destroyed): 回放缓冲开着时进程崩溃，中断面仍写出原因（PR #329 review P2）
- fix(compose): 断开文件夹导致新会话页被归位时，就地说一句（O119）
- fix(routing): 新会话页拆分延伸到 worktree / scratch 分配；登记表移进路由域模块
- fix(ui): 进程异常退出时「会话已中断」面当场写出原因（O121）
- fix(mirror): 审批窗里的外部写入扫描与 size 基线取自同一份快照
- fix(drawer): 长按之后键盘呼出的菜单照常触发
- fix(a11y): 确认 sheet 的危险档按钮也用 danger-solid 实底
- fix(routing): 新会话页的首发开新会话，不再落进另一台设备正看着的会话（O107）
- fix(mirror): 审批结算那一拍里的终端写入照样标脏（O122 follow-up）
- fix(drawer): 长按的 contextmenu 去重只在下一次 pointerdown 复位，不在 pointerup
- fix(a11y): 对比度残留——语义色、代码高亮、Bypass 说明、侧滑「关闭」、markdown 标题到 4.5:1（O102）
- fix(mirror): 审批结算后 SDK 自己写的 tool_result 不再被当成终端写入（O122）
- fix(drawer): 触屏长按抬手的 click 不再关掉刚弹出的确认框，也不再卡住右键（O101）
- fix(config): 底栏不再叫人 unset 配置键名（PR #321 review）
- fix(devices): 同一毫秒到达的两台待审设备，后到的排在前面
- fix(devices): 输入法组字中按 Enter 只是选词，不提交改名（PR #320 review）
- fix(config): 改的是被环境变量压着的项时，保存前底栏就说清写了也不生效（O111）
- fix(devices): 设备别名输入框按码点限长 24，emoji 不再只写得下 12 个（O106）
- fix(ui): 附件键右缘不再被发送键热区压住；消息操作按钮可点高度到 44（O98 / O99）
- fix(notify): ntfy 失败原因在日志与告警里说清楚，审批过期推送不再带 ✅（O109 / O110 / O120）
- fix(i18n): 验收遗留的几处漏翻与不友好的报错（O97 / O114 / O125 / O105）
- fix(ui): 中文宽表格不再被压成一字一行（O45 残留）
- fix(folders): 清单改不了时抽屉「选择文件夹」置灰并说明原因，未连接目录上不给「在这里开始会话」（O41 残留）
- fix(history): 压缩摘要换成「上下文已压缩」标记条目，不再整条跳过（PR #312 review）
- fix(push): 测试推送回执按环境说清卡在哪，结果行出来时滚进视口（O108 / O1 残留 / O112）
- fix(history): /compact 的压缩摘要不再回显成用户气泡（O115 / AC-06-18）
- fix(outbox): 没带会话号的暂存条目不许诺交还，原文直接写进提示（PR #310 review）
- fix(outbox): server 重启后的提示页不再被冲成空白，说明原文已保存并给回到该会话的入口（O126）
- fix(device-gate): 加 close() 关掉目录监听，修 Windows 上 device-gate 测试挂死
- fix(gates): 破坏性删除门禁只扫 git 跟踪与未忽略的文件
- fix(service): npm run dev 不算「有人拉起」，重启入口只对进程管理器托管放行
- fix(outbox): server 重启后离线重放判 stale，原文暂存并在回到会话时交还
- fix(test-infra): 测试镜像的 Playwright 跟着 lock 升到 1.64.1
- fix(drawer): 行上终端态退回快照优先，镜像锁真正转变时立即刷新那一行的目录
- fix(models): 旧代数的实例回报的清单不再写进缓存
- fix(attachments): 手动移除最后一个附件时一并撤掉托盘旁的提示
- fix(files): readdir 的 ENOENT 先确认是范围内真不在了，才回「不存在」
- fix(models): 配置代数收进 models-cache；采纳新 settings 快照时当场推进，scout 不再作废当前这一代
- fix(drawer): 同一会话的实时镜像锁压过行上缓存的注册表快照
- fix(notify): 审批过期那一支也走 identity()，合并后不再 ReferenceError、ntfy 标题不带会话名
- fix(tool-cards): 截断嗅探认服务端原文后缀，英文界面下历史卡也给「展开全文」
- fix(a11y): 只读镜像下模型磁贴的 aria-pressed 跟 CLI 在跑的模型走
- fix(a11y): 输入框「/ · @」提示去掉 opacity；连接横幅小字改用 ink-soft
- fix(attachments): 托盘清空或换面时撤掉托盘旁的提示；用例先断言提示可见
- fix(notify): 审批过期那一轮的推送也带 ntfyType，锁屏不显示成 ✅
- fix(statusline): 状态栏命令是空串或只有空白时按「没配」算，不给「开启」
- fix(device): 重连定时器排上之后设备才被拒，定时器走到时不再握手
- fix(push): 测试推送两条通道并发发，Web Push 条数在它发完时就取
- fix(config): 被同名变量和别名同时压着时，回执列出全部要 unset 的变量
- fix(files): 范围门之后、readdir 之前目录被删，按「不存在」回，不记越界
- fix(task-status): 完成通知去重记录有界，摘掉的行不再被引用
- fix(outbox): 懒开新会话与无落点的被拒条目也登记排队，本轮结束照样续发
- fix(settings): 在首页 / 新会话页重启后，撤掉重启条时把空态表面还回来
- fix(drawer): 自主循环造成的镜像锁不在抽屉行冒充「终端运行中」
- fix(files): 无高亮 mode 的文本文件超过 2000 行仍回 <pre>
- fix(bridges): 投递箱认出「目录被删了又建」；卸载的递归删除只认绝对 home
- fix(tool-cards): 展开全文超过服务端上限时说清只显示了开头和原长
- fix(crash-notice): 分块重载途中切走时，崩溃提示不再补进切到的那个会话
- fix(files): 写回的 relPath 不是字符串时回结构化的 bad_path，不再在范围门里抛 TypeError
- fix(history): 重载期间那一轮跑完时，没配上结果的工具卡不判「已中止」，随后到的结果照常落上
- fix(outbox): 永久拒收又没地方交还原文的离线条目先暂存，回到它的会话时交还
- fix(conn-banner): 新一轮连接或换了失败原因时撤掉「等 N 分钟」的锁定文案
- fix(acceptance): runSteps 的回显走可注入的 log，单测里不再写 stdout
- fix(effort): CLI settings 来的思考档按「没指定」显示，发前发后都是「<档> · CLI 默认」
- fix(git): 取 diff 再加 --no-textconv，不执行仓库配置的 textconv 驱动
- fix(auth): 冷却期内没带凭据的请求仍回 401；server 档鉴权不变量按冷却语义更新
- fix(task-status): 同一条后台任务完成通知只画一行、只响一次
- fix(auth-gate): 令牌门说明不再预设「你清过浏览器数据」
- fix(git): 改动 Tab 取 diff 时加 --no-ext-diff --no-color，不受用户 diff 配置影响
- fix(settings): 开发者模式「重启服务」——拉不起来时不给点；服务端答应了才说正在重启；新进程连上来就撤掉那一行
- fix(drawer): 被只读镜像锁住的会话行也标终端驾驶态
- fix(uploads): 附件芯片、广播与落盘用同一个清洗过的名字；清洗改为幂等
- fix(files): 没有高亮 mode 的文本文件也挂 CodeMirror，给行号与编辑
- fix(composer): @ 点选文件插入「@路径」，与终端一致；路径含空白时加引号
- fix(service): 告警行里的限速锁定按来源判色，本机与局域网不再与公网一样标红
- fix(i18n): 权限档的一句话说明与状态行来源标签跟界面语言走；档名仍是 CLI 英文原名
- fix(effort): 恢复会话的思考档只看会话自己存的与 CLI settings，不再继承同目录末个实例的档
- fix(mirror): 正文之后的空 thinking 不再把链尾判成 pending，镜像锁不再永久不放
- fix(models): ↻ 之前就开着的会话，之后每轮 init 不再把旧模型名写回「本目录默认模型」
- fix(bridges): 单独卸载桥时清掉自己的 ~/.claude/ccm 命名空间；server 不再替没装桥的机器建投递箱目录
- fix(service): 自身启动记录挪到 listen 成功之后，没真正起来的启动不再算进「重启记录」
- fix(doctor): 两座可选桥没装时给 ℹ 提示，不再算 ⚠ 警告；settings.json 还没有时 statusline:status 不再报错
- fix(server): 未鉴权连接的单包上限压到 64KB，握手鉴权通过后再抬回 32MB
- fix(auth): 退避冷却期内回 429 cooldown + Retry-After，不再把没校验的正确令牌说成「令牌不对」
- fix(approvals): 审批卡防误触延到 600ms 并用原生禁用；完整性预检不符时「允许」一直禁用
- fix(devices): CF Access 开着时，「隧道连接不查这张表」的说明不随空列表一起隐藏
- fix(notify): ntfy 推送的标题只留「事件 · 项目」，不带会话标题
- fix(stream): 回合收尾时正文同步写进气泡，后台标签页里的那一端也看得到本地命令的输出
- fix(tool-cards): 历史工具卡的截断上限对齐契约（Bash 2000），截断的卡也能「展开全文」，纯文本输出不再被误上语法色
- fix(gates): 宿主机钩子补三处漏放、一处误拦；验收套件里的守护行不算数
- fix(ui): 用户气泡按纯文本显示，尖括号、星号、换行与连续空格都原样保留
- fix(a11y): 首页最近会话行、模型磁贴与「会话设置」chip 改成原生按钮，键盘与读屏够得着
- fix: 审批过期那一轮的推送说清是过期不是出错；进程异常退出的提示切回会话后还在
- fix(a11y): 小字与小按钮的对比度到 4.5:1（两套主题）
- fix: 配置说明不露 markdown 加粗；安全日志的文件夹 / worktree 条目说人话；/rewind 清单不列 CLI 内部包装
- fix(ui): 顶栏按钮热区到 44；多选确认禁用看得出来；宽表格自己横向滚动；锁定的分支胶囊点了说原因
- fix(bridges): 桥面板说清读不了的是哪个文件；没配 statusLine 不给「开启」；装卸结果就地显示
- fix: 回合结束行不挂累计费用、出错写「出错」；推送标签跟标题一致；ntfy 失败原因说得出；超限大小向上取整
- fix(attachments): 新会话页上托盘的提示不再把整块面板冲掉
- fix: 新审批即时计入「需要你」；网关报错不再当成下一步建议；编辑关闭时不给编辑入口
- fix(drawer): 打开抽屉的入口不再开了又关；落地页上不浮着别的会话的审批卡；被挤出页的已开会话显示自己的标题和时间
- fix(audit): 越界写入不再被入参检查抢先；读不了、已经不在的文件不再记成越界
- fix(acceptance): 用例校验拒绝未知的 check.kind 与档位不搭的组合
- fix(acceptance): report.md 表格先转义反斜杠再转义竖线
- fix(folders): 清单在手机上改不了时，不在已连接的文件夹之外新建目录
- fix(sessions): 进程意外退出不静默换会话；过期审批说清没执行、历史里没配上结果的工具行不再一直「进行中」
- fix(outbox): 离线重发收尾：保住的气泡不留在历史上方、永久拒收交还原文、进行中横幅按时撤
- fix(push): 测试推送如实回报 ntfy 与权限被拒，结果就地显示在设置面板里
- fix(config): 保存配置逐项回执：被环境变量压着的项不再说成「重启后生效」
- fix(models): 在跑的模型落在已有磁贴上、不当成用户选择发出去；胶囊不带残留后缀
- fix(sessions): 会话行时间与无标题会话跟界面语言走；SDK 提不出摘要时标题回落首条消息
- fix(a11y): 全屏门与收起的面板 / 抽屉不再能被 Tab 到，设置面板打开移焦、关闭还焦
- fix(devices): 被拒设备不再自己重新进待审（CLI 拒待审即断连、被拒遮罩期不自动重连）
- fix(auth-ui): 没有令牌时不在开页时握手；被限速锁住时横幅说清要等多久
- fix(conn): sync:since 回执在途时断线不再把 socket.io 的重连状态卡死；「立即重试」强制重新握手
- fix(history): 超过 2000 条的会话说清只显示了最近的多少条、一共多少条
- fix(drawer): 「还有 N 个更早的会话」把补回的「稍后再看」行算进可见数
- fix(outbox): 离线气泡只在有送达证据时按文字认领，stale 不再当作没写入的证据
- fix(outbox): 同一会话清屏重载保住离线气泡，第 2 条的「重发」挂回气泡、排在历史之后
- fix(outbox): 离线条目的归属按会话认，同一会话换了实例号后不再判成别的会话
- fix(outbox): 同会话置换进行到一半时到达的离线重放，先等那次续接落定再判
- fix(outbox): 离线重放的句柄被置换换了号，按入队时的会话改投该会话的活实例
- fix(outbox): 实例句柄跨重启不复用，离线重放核对入队时的会话
- fix(security): @ 文件搜索跑的 git ls-files 改走 childEnv，仓库 fsmonitor 读不到控制面密钥
- fix(settings): project 层的 acceptEdits 改为照终端采纳，只拦仓库层的 bypassPermissions / auto
- fix(settings): 新会话采纳 defaultMode 前先过 filterEscalatingDefaultMode，仓库 settings 不再能关掉审批
- fix(approval): 普通「允许」不再顺带把会话升到 acceptEdits
- fix(security): markdown 净化禁掉 <style> 元素，堵住按 id 改写审批按钮的劫持
- fix(folders): 「无文件夹」新会话页不再露出点开就报越界的顶栏文件夹入口
- fix(fork): 托管 worktree 会话里的分叉与 /rewind 改送驾驶轴，不再「会话不存在」
- fix(resume): 规则 5 置换后才到的分叉拒收不再丢话；分叉送发送那一刻的驾驶轴 cwd
- fix(rewind): 分叉保留方向沿父链只走本支后代，不按物理行序
- fix(history): 选叶保护的「最新主链消息」跳过 teamName 条目
- fix(history): SDK 选错叶子时不按当前链剪回显
- fix: 断开确认框把子文件夹小节里在跑的会话也算上
- fix: 首轮 sessionId 未到时点 🏠，首页不再被动态状态行顶掉
- fix: 外置清单读不出时拒绝启动；手机上改不了清单时首页引导不给按钮
- fix: image:get 内存命中也先过范围门；截图缓存只留图片块
- fix(widget): 孤立代理字符退回工具卡；widget 源码上限降到 64K
- fix(approval): Claude in Chrome 的卡片标题按来源认，不按工具名前缀
- fix(approval): Claude in Chrome 审批卡片写出网站，「总是允许」按实际范围写
- fix: transcript 在 history.js 以外的读写点也只认普通文件，FIFO 不再卡死镜像态、回退与 entrypoint 写入
- fix: history.js 读 transcript 与子代理文件一律 O_NONBLOCK 打开、只读普通文件，FIFO 不再卡死读盘
- fix: project 目录名被截断时照样认得出「无文件夹」会话与已删托管 worktree 的会话
- fix(compose): 没勾「在新 worktree 里开」时分支胶囊锁定在当前分支，不再显示一个不会生效的分支
- fix(service): restart --wait 端口还没在听时继续等，不再新 PID 一出现就报「连不上」
- fix: 缺省 cwd 也过开档、归属扫描不被 FIFO 卡住、新建文件夹只撤自己建的、浏览路径统一 /（2026-10-11 review）
- fix: ＋ 时作废上一页的 worktree 目标；project 目录名被截断时照样认得出子孙（第五轮 review）
- fix: 撞名路径间换 cwd 的归属、子目录里删无文件夹会话、离线重放分开两个新会话页（第四轮 review）
- fix(folders): 仓库外的 worktree 不再随仓库授权，要显式连接（照官方桌面端）
- fix(sessions): 编码撞名的 project 目录按 transcript 记的 cwd 分开列、分开打开
- fix(sessions): 无文件夹会话搬进 scratch 目录下的 worktree 后，那一节和那条会话都还在
- fix(web): 判「在不在某目录下」两种分隔符都认（原生 Windows 上的选择器与无文件夹）
- fix(server): 新会话页选中 worktree 时，空页的默认档位与默认模型按 worktree 取
- fix(folders): 两侧一起伪造的 worktree 元数据，不能把范围扩到家目录、上级目录或禁区
- fix(agent): SDK 会话跟随终端的 Chrome「默认启用」，下发 --chrome
- fix(worktree): 防重名后缀用满 4 位 base-36，不把撞名空间缩到 65536
- fix(home): 首页项目胶囊一个项目一个，worktree 与「无文件夹」的会话不再各占一个
- fix(outbox): 离线重放里改投过的消息，重新入队和「重发」都按改投后的目标走
- fix(folders): 在 worktree 上开的新会话，首条消息开在 worktree 里而不是它所属的仓库
- fix(no-folder): 按 cwd 的请求不再拿 scratch 根去问，服务端也不再把它记成越界
- fix(files): 写回只认当前授权——文件夹移出清单后可看、不可直写
- fix(scope): 授权链上的 realpath 统一用 .native，macOS 上换个大小写不再绕过禁区
- fix(folder-access): 读仓库侧 gitdir 前确认是普通文件，FIFO 不再卡死整个进程
- fix(scratch): 删「无文件夹」会话时按整棵子树判「在用」，不再误删正在用的子目录
- fix(send): 在线发送没被确认、转入重发时带上 worktree 意图
- fix(folder-picker): 「无文件夹」「添加文件夹」挪到已连接文件夹之上
- fix(drawer): 「添加文件夹」挪到文件夹清单之上
- fix(folders): 已显式连接的平级 worktree 浏览时说「已经连接」，不说「请添加仓库」
- fix(scope): 路由代次、当前指针、空首页暂存档位统一按项目轴归键
- fix(drawer): 在跑的会话永远有一行，不再依赖 session:list 返回它
- fix(agent): 会话中途 EnterWorktree 后驾驶轴改认主链 tool_use_result

### Other
- test: 修 playground 浏览器 E2E 的 HSTS 红与 idempotency 第 2 条用例
- docs(testing): 宿主机真跑集成时关掉 hooks / statusline 两个桥
- docs(testing): 写明真 turn 集成的宿主机跑法，S4 落到 playground/e2e
- docs: 按全量文档 review 修正与代码不符的描述
- test(files-scope): 越界审计用例改为轮询落盘，不再固定睡 300ms
- refactor(ui): 手机界面里指文件夹的「工作区」统一叫「文件夹」，对齐官方桌面端
- perf(3a): 历史分两次传——先最近 300 条，更早那段和画最近一段同时在路上
- test(gates): 图 12 已改成 17 道门禁，这条断言从 PENDING_CLAIMS 挪回 CLAIMS
- chore(dist): tailwind.config.js 不进 master 源码归档
- perf(4a): 回显增量解析——文件只往后长、新写的接在链尾时只解析新长的那截，不再求链
- perf(3b): 点开非活会话时历史和切换并行拉，sync:since 报的条数对得上就直接画
- perf(2d): 首页最近会话按工作区先到先画；列表缓存改按目录内容指纹失效，12s 重验不再整目录重扫
- perf(3d): 回显与续接判定共用一个逐行扫描引擎，退回不剪不再重读，同一份文件在建时并入
- perf(2b): index 的 head 里预载整张模块图（modulepreload），冷启动不再一层一层发现 import
- perf(3a): 打开长会话先画最近一段，更早的在空闲里补到前面
- perf(2a): 带当前版本戳的 /js、/css、/vendor 回一年 immutable，热启动不再逐个 304 重验
- perf(3c): 续接分叉判定移出切换关键路径，session:list 预热 L3 settings
- perf(1c): head 脚本全部 defer，CodeMirror 改为打开文件时按需加载，socket.io 换压缩版
- perf(1b): Tailwind 改用 CLI 预编译，去掉浏览器里的运行时编译
- perf(1a): 工具卡输入块直接按 JSON 高亮，不再交给 hljs 自动识别
- perf(stage0): 启动和打开会话的各段耗时写进客户端日志
- docs(claude-md): PR 合进 dev 后删掉它的 worktree 和分支
- test: 补齐 #473 历史迁移与归属回归
- test(history): 补齐同会话实例置换与持续抛错断言 (#307)
- test: await send acknowledgement before rewind busy checks
- test(e2e): P0-15k 改成确定性时序，不再赌真实时间窗口
- test(mcp): elicitation 的 TTL 用例改用 awaitTtlSettled，修 Node 20 上连带取消
- refactor(frontend): 键盘 visualViewport inset 适配迁出 app.js
- refactor(frontend): composer 控件（模型 / 权限 / 思考强度磁贴、斜杠与 @ 候选）迁出 app.js
- refactor(frontend): 会话侧栏迁出 app.js
- refactor(frontend): 空状态表面与 composer / 顶栏 pill 显隐联动迁出 app.js
- refactor(frontend): web 状态栏渲染迁出 app.js
- refactor(frontend): 日志抽屉与服务状态类面板迁出 app.js
- test(style): console 色板单测跟上 tw-config 的 token() 写法
- test(smoke): runner 起的 server 关掉两个 CLI 桥，不和同机生产 server 抢投递箱
- refactor(doctor): settings 读取改用 SDK resolveSettings，与设置面板同源
- refactor(scout): 不落盘改用 persistSession:false，删掉按 sid 手工 unlink 的 transcript 清理
- perf(usage): 额度拉取传 skipBehaviors，停掉每次的近 7 天 transcript 扫盘
- chore(deps): 清掉 dev 上 npm audit 报的 5 个间接依赖漏洞（2 高 3 中）
- test(gates): 图 00 断言随 SDK 升级改为 0.3.310
- chore(deps): bump jose from 6.2.12 to 6.2.13
- chore(deps): bump @anthropic-ai/claude-agent-sdk from 0.3.302 to 0.3.310
- chore(deps): bump dotenv from 18.0.8 to 18.0.9
- Revert "fix: make drawer unread chip a visible mark-as-read control"
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- test: drop the duplicated #400/#382 option-card tests
- docs: describe the real #388 window in approval routing comments
- chore(deps): bump express from 5.2.1 to 5.3.0
- test: rewrite i18n E2E for confirm-then-write
- test: align P0-11aa with retained sessionsDot after drawer close
- ci(e2e): Playwright 产物上传捞空时不再出 warning
- ci(e2e): 汇总 job 报地板提醒并写 run 摘要（只出 warning，不红）
- ci: 两个最大的 e2e spec 按主题拆开，分片 12→14，server 不变量层并发 6
- ci(e2e): 字体走缓存不碰 apt，浏览器只装 headless shell，分片 8→12
- docs(deployment): 排错表补 WebAPK 装成 shortcut 的两个手机侧原因
- test(settings): P0-RESET-4「取消没有副作用」不比 ccm_client_logs
- perf(lint): eslint 开 --cache，并忽略 .claude/worktrees/**
- test(settings): L1 目录改成七行——#303 加了「关于」页，P0-28g 还钉着六行
- test(e2e): P0-PICK-18 的「已连接文件夹可选」断言打在行内主按钮上（#340 review）
- docs(acceptance): AC-23-09 的环境补上 E3（PR #338 review）
- docs(acceptance): R10 首跑的三条用例写回档位与判法（AC-03-13、AC-23-09、AC-23-10）
- docs(readme): 徽章行加 DeepWiki 入口
- docs(agent): CLAUDE.md 瘦身为每轮必需的硬规则，按目录的细则拆进 .claude/rules/
- ci(e2e): 同一 run 的 8 个分片共用同一份时长缓存
- style(mirror): busyScan 不给用不上的初值（no-useless-assignment）
- docs(effort): 「CLI 自读 settings、实际档不变」只在非 worktree 成立
- docs(effort): 写明 L3 档「照样下发 --effort」以读到 settings 为前提（O117）
- test(drawer): P0-LIVE-4 断言关掉的会话行整行消失，不只是不带 ✕
- test(e2e): 侧栏常驻时关掉只在活实例里的行，行要当场消失（O104 回归用例）
- test(e2e): P0-PICK-5 等抽屉里的按钮进了视口再点（#314 引入的时序红）
- chore: 更正上一个提交 Tested trailer 里的单测数字
- ci(windows-trial): 临时诊断 step，定位 device-gate 在 Windows 上挂死的用例
- ci: 加 windows-latest 试跑 job（不进 required checks）
- test(e2e): folder-picker 抓 user:message 也解析 polling 阶段的 HTTP POST
- test(gates): 图 00 断言随 SDK 升级改为 0.3.302
- test(e2e): 放过 Chrome 156 在 DOMPurify 解析阶段报的 inline handler CSP 违规
- chore(deps-dev): bump @playwright/test from 1.63.0 to 1.64.1
- chore(deps): bump @anthropic-ai/claude-agent-sdk from 0.3.301 to 0.3.302
- test(integration): 端口改由 server 自己 listen(0)，消掉起 server 前的抢占窗口
- chore(deps): 清掉 dev 上 npm audit 报的 hono 中危告警
- test(drawer): P0-11au 用哨兵确认栅栏已被处理再计数；理清方案 F 与桌面端 status 的注释
- test(attachments): 补 P0-18o，守住托盘换面时撤掉提示的那一半
- test(models): 补同代 scout 探测外部清单变化的集成用例，单测逐条注入验红
- test(push): 并发用例改成双向屏障，任一种串行顺序都会红；push:test 注释按并发改准
- chore(deps-dev): bump eslint from 10.12.0 to 10.13.0
- chore(deps): bump dotenv from 18.0.5 to 18.0.8
- chore(deps-dev): bump globals from 17.12.0 to 17.13.0
- test(e2e): P0-DESTROY-CRASH2 改成排队手动放行 idle 回调，不再和定时器赛跑
- test: 编号表里查不到的验收用例从 invariants 挪到 unit
- test(e2e): P0-DESTROY-CRASH2 的前提只认历史提示里共有的「2000 条历史消息」
- refactor(models): 「选过模型」的发送意图收进 app/model-intent.js
- test(e2e): P0-05-UNPAIRED 两条手写开页也预置令牌，跟上 dev 上 mock 拒绝无令牌握手
- test(e2e): 抓 user:message 帧时也解析 polling 阶段的 HTTP POST
- test(e2e): P0-I18N-ROWS 手写开页也预置令牌，跟上 dev 上 mock 拒绝无令牌握手
- test(e2e): mock 场景抛错记账，E2E 收尾断言为空，触发它的用例必红
- test(e2e): 两条重连用例改号 P0-02q/P0-02r，避开 dev 上已有的 P0-02j/P0-02k
- test(e2e): 还原上一提交误改的 dev 原有用例编号 P0-11ai（只有 O86 那条改成 P0-11ar）
- test(e2e): O34 用例改号 P0-18k，避开已占用的 P0-18j
- test(e2e): O86 用例改号 P0-11ar，避开已占用的 P0-11ai
- test(e2e): O83 用例改号 P0-20i，避开 #225 已占用的 P0-20f
- test(e2e): O5 用例改号 P0-20h，避开 #225 已占用的 P0-20f/g
- test(e2e): mock 场景抛错只让触发它的用例失败，不再拖垮整片；后台完成场景不依赖前台实例
- test(e2e): mock 丢弃上一条用例里没跑完的场景尾巴，修 P0-SYNC-ACK-TIMEOUT 的间歇红
- docs(acceptance): 更正三条用例的前置与通过标准
- docs: 查新版本的命令按版本号排序；不再写「::1 也免设备审批」；别名清洗措辞对齐实现
- test: 按会话认的归属用例挪进 MSG-02 的 invariants，unit 里只留界面细节
- test(e2e): P0-02d4 只守「提示进了当前会话的消息流」，标题与断言说明按实测改准
- docs: 续接锚点（谁最后重贴 last-prompt 谁说了算）、订正单驾驶员规则 5、README 用法约定
- chore(deps): Agent SDK 0.3.300 → 0.3.301
- chore(deps): Agent SDK 0.3.281 → 0.3.300
- docs(upstream-watch): A 类补上本仓在用、原先漏列的几块
- docs(ci): 改正 dependabot 安全更新的路由说法——target-branch 管不到它们
- chore(deps): 清掉 dev 上 npm audit 报的 6 个间接依赖漏洞
- refactor: 清单的来源与找不到的个数移出组装根，进 workdirs.js
- docs(architecture): 写明 show_widget 来自 Claude 官方桌面端
- docs(architecture): 补 show_widget 图表的事件通道与渲染
- docs(getting-started): 补「从 v1.13.0 升级：已连接的文件夹」
- test(e2e): 刻意断网期间 socket.io 的重连轮询失败不算浏览器错误
- chore(deps): bump dotenv from 18.0.1 to 18.0.5
- chore(deps-dev): bump eslint from 10.11.0 to 10.12.0
- chore(deps): bump actions/download-artifact from 7 to 8
- chore(deps-dev): bump socket.io-client from 4.8.3 to 4.8.4
- chore(deps): bump socket.io from 4.8.3 to 4.8.4
- docs(getting-started): 「添加文件夹」在抽屉顶部；讲清哪些连不上、哪些只是手机上加不了
- test(folders): 补上两处空着的守护——server 的禁区清单、mkdir 后的 realpath 复核（并修复核误删）
- chore(worktree): 防重名后缀改用 crypto，止住 CodeQL insecure-randomness 同一误报的反复重报
- test(e2e): P0-40c 补浏览器错误断言
- test(smoke): permission-modes 批准时回显 op 并路由回本实例
- test: 补上变异检查在本分支新代码上抓出的四处空过
- docs: 文档与外围改成「已连接的文件夹」语义；卸载 --purge 只报 scratch 根
- chore(deps): 升级 @anthropic-ai/claude-agent-sdk 0.3.278 → 0.3.281

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.13.0...v1.14.0

## v1.13.0 — 2026-09-24

Changes since v1.12.1.

### Verified environment
- claude CLI: 2.1.281
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.278

### Features
- feat(drawer): 侧栏标题行常驻 GitHub 仓库入口
- feat(auto-continue): 额度墙重置后到点自动继续，补上 SDK 会话里用不上的 CLI 同名能力
- feat(effort): auto 与「没指定」分成两档，对齐 CLI 的 default / inherit
- feat(effort): 切回 auto 改走控制请求，不再重开实例、回合中也能切
- feat(effort): 思考强度补上 auto 档，对齐 CLI /effort auto

### Fixes
- fix(i18n): 按 review 堵上间接 key 与注释误报，再补 6 条漏译
- fix(i18n): 补齐剩余 10 条英文翻译，i18n-check 开始拦下漏翻
- fix(i18n): /rewind 面板与回退结果提示补英文翻译
- fix(auto-continue): 注册表读不全时不代发；stale 上点「继续」按手动处理
- fix(smoke): 配置键按完整键面摘，遗留的 WORK_DIR 等 passthrough 键也不继承
- fix(smoke): 被测 server 不继承启动它的会话与生产配置
- fix(session-delete): 等待期间新关掉的实例也要等到
- fix(smoke): 场景改读 runner 注入的工作目录——WORK_DIR 退役后 5 个场景一启动就抛
- fix(session-delete): 关掉会话后紧接着彻底删除，先等 CLI 退完再删
- fix(effort): 不支持调档的模型上 select 被回执改回 auto
- fix(message): 去重 ack 的「实例还活着」与 instance-manager 同口径
- fix(message): 去重 ack 只带回仍然活着的落点实例
- fix(service): health 的 URL 与请求头都经 stdin 交给 curl；放不进请求头的令牌回落 query
- fix(git): 工作区目录整个未跟踪时展开列出其中文件，不再报「没有改动」
- fix(mirror): 重定基线沿用同一份快照定基线，读盘期间连上的设备也跳过本拍增量
- fix(config): config check 放行旧版 WORK_DIRS_FILE；D18 清除命令给真变量名；锁定文案不再推荐走不通的 migrate
- fix(devices): 设备审批网关的文件监听改盯 devices.js 实际读写的那一对文件
- fix(test-infra): docker:build 恢复真构建，测试镜像 Playwright 升到与 lock 一致的 1.63.0
- fix(agent): SDK 后台任务给在途轮的看门狗豁免加 45 分钟上限
- fix(message): 去重 ack 带回首发落点实例，离线队列不再多建一棵 worktree
- fix(security): server 自己派生的 git 与 claude --version 也剥控制面密钥（AUTH-06）
- fix(service): health 的 token 经 stdin 以请求头发出，不再进 curl 的 argv
- fix(doctor): DEVICE_APPROVAL_SCOPE 写错值时两个 doctor 与启动日志都点名
- fix(config): WORK_DIRS_FILE 只能清空，挂着时拒写 WORKDIRS，doctor 报过宽根
- fix(git): 工作区是 monorepo 子目录时，改动面板只列本工作区、点开有 diff
- fix(replay): 回放 ack 晚于 3 秒超时，不再丢掉积压、停在缺了一段的旧内容
- fix(agent): 自动汇报轮一开讲就广播「在跑」，其它端不再误以为空闲
- fix(approval): 切会话重建的审批卡不再丢掉「永久不再问」
- fix(mirror): 一台设备连上来，不再让其它在线端漏掉终端刚写的那段
- fix(mirror): 终端轮次已收尾、只是开着对话框时，镜像锁照常自动解锁
- fix(agent): 没有在途轮时点停止，不再把下一轮标成「已中止」
- fix(auth): 出示过令牌的 Access 会话也能拿局域网二维码
- fix(config): env:set 读不动 ccm.config.json 时拒绝写入，不再从空配置重建
- fix(approval): 不结束轮次的 error 不再清掉挂着的审批
- fix(sync): 有回放的重连/切回也能对上「离开期间终端写过」的账
- fix(mirror): 满窗时己方秒回不再被当成终端写入
- fix(devices): 待审广播、审计回传、日志回传不再带完整设备令牌
- fix(auth): 经 Access 登录的会话不再能从接入二维码拿到 AUTH_TOKEN
- fix(mirror): 纯后台任务期不再算「己方在写盘」，终端写入照常追平并标脏
- fix(security): markdown 净化剥掉工具类 class，堵住 Tailwind 运行时造的审批遮罩
- fix(release): UNSTABLE 不再无条件放行，必需检查还在跑时接着等

### Other
- test(instance-manager): 等退出上限用例把 Date 一起冻住，修掉 Node 24 上的偶发红
- docs: 分叉按钮只在带锚点的回复上出现，README 照实写
- docs: README 与 architecture.md 的回退入口改为 /rewind
- docs(readme): 首屏改用八张截图，去掉单张审批图
- docs(readme): 首屏放产品图，先讲为什么用它，安装与文档各减一层
- refactor(smoke): runner 挪过来的那行注释写成实际剥掉的内容，建工作目录用 CCM_SMOKE_WORK_DIR
- test(gates): 图 00 的 SDK 版本断言随升级改为 0.3.278
- chore(deps): bump @anthropic-ai/claude-agent-sdk from 0.3.263 to 0.3.278
- chore(deps): bump dotenv from 17.4.2 to 18.0.1
- chore(deps-dev): bump eslint from 10.10.0 to 10.11.0
- test(e2e-mock): 守卫也认 const 对象的属性写入
- test(e2e-mock): 守卫里拼正则的变量名改为完整转义元字符
- perf(test): 本机 E2E 分片缺省从 4 提到 min(8, 核数-2)——10 核 207s → ~105s
- test(e2e-mock): resetMockState 补上漏归零的两个状态，并加守卫防再漏
- perf(test): 单测去掉三处空等——test:unit 本机 17.3s → 13.4s
- docs(security): §1 与 deployment、doctor 文案同步改掉「Access 是基线之上的加层」
- test(replay): 回放 ack 迟到不丢事件的三条用例移进 invariants，守护 SYNC-01
- test(e2e-mock): __reset 后丢弃上一条用例迟到的 user:message 处理，修掉 P0-04 间歇红
- test(cf-access): 模块重载改用自增版本号，修掉「未调用 initCfAccess → false」间歇红
- docs(doctor): 设备门头注改正「Access 不替代 token」
- docs(security): 改正「下游各层永远建立在已持令牌之上」——Access 路径不持令牌
- test(e2e): P0-03d 的 class 遮罩断言改用会重试的 Playwright 断言
- perf(sync): 有在途轮时 sync:since 不为 diskExternalLen 读磁盘
- refactor(sync): externalHistoryExtent 与其单测挪到不与 #141 相撞的位置
- test(devices): device-cli 文件头不再声称 pending 与 socket 侧同形

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.12.1...v1.13.0

## v1.12.1 — 2026-09-22

Changes since v1.12.0.

### Verified environment
- claude CLI: 2.1.278
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Fixes
- fix(tests): setup.test.mjs 的 SETUP 也要转成文件系统路径
- fix(tests): 模块 URL 转路径改用 fileURLToPath，不再用 .pathname
- fix(session): 迟到的成功 ack 要撤掉 4s 兜底弹出的落地页（补齐其余 3 处 + 收紧重试那处）
- fix(history): compact 之前的历史不再被当成废弃分支剪掉
- fix(devices): 登记点改到「已记过审计的调用方」，修上一版让 TTY 审批无痕的回归
- fix(auth): 反代判据从 TRUSTED_PROXY 改成「拓扑上有没有中间节点」
- fix(outbox/flow): 失败提示的落点判据 + 子代理流水超时后真的能重试 + 迟到 ack 撤掉落地页
- fix(scout): 关闭路径同步删 transcript 残留，否则那行清理根本来不及跑
- fix(devices): 文件监听器的审计差集要减掉本进程自己造成的变化
- fix(config): 启动侧也要认 CCM_CONFIG_FILE_PATH / CCM_ENV_FILE_PATH 覆盖
- fix(test): decodeXmlEntities 改单遍替换，消除二次解码（CodeQL js/double-escaping 高危）
- fix(auth): 非法 deviceToken 不得触发「新设备申请」的广播/推送/审批提示
- fix(gates): glob 截断出的前缀不能绕过 test:invariants 的 deny 子目录
- fix(sw): 补齐 install/activate/pushsubscriptionchange 三个生命周期处理器
- fix(auth): 反代/隧道场景下限速锁定的来源判断不再误报"是自己的旧 token"
- fix(config): NOTIFY_THROTTLE_MS/SESSION_DELETE_QUIET_MS 允许显式设为 0
- fix: 前端 app.js 正确性——离线消息静默丢失、4 处 ack 无超时、深链缺兜底、3 处缺译
- fix: agent.js 审批台账 decidedBy 溯源 + 下游异常隔离 + 单向终态强制
- fix: 镜像/会话状态机五处修复——mirror_state 重放、scout 清理、viewingCwd 归一化、pendingDeleteIds 漏挡、effort 误置换
- fix: Stop 推送抑制判据零收窄 + CLI 设备审计脱离在线连接依赖
- fix(auth): 配置读写不同源 + CF Access 域名格式 + deviceToken 危险字符三处安全修复
- fix(gates): 修掉宿主机测试门禁的两处绕过 + 两条断言恒真的测试
- fix(sync): local_command 分支同样要透出 entrypoint，否则秒回斜杠命令重现今天刚修的 bug
- fix(release): 等 CI 的两处判定各自把「查不到」当成了「红」

### Other
- chore(meta): package.json 的 description 与 GitHub 仓库侧统一
- docs(architecture): 撤销「compact 过的会话只回显压缩点之后」那条取舍
- test(gates): SELF_FILES 改名时必须响亮失败，不能静默失去排除效果
- test(gates): workflow 扫描的三处缺口——pipefail 前提、.yaml 扩展名、跨行管道
- test(gates): 手写睡眠改整文件扫描，判据锚到 resolve 形参上
- test(scope): server-file-handlers 整份搬进 invariants 并声明守护 SCOPE-01
- test(approval): 单向终态用例搬进 invariants 并声明守护 APPROVAL-01
- test(sheets): appConfirm 与还焦两条用例改成真的会红
- test: 收紧 3 处 fake-green 测试（仅测 typeof/扫描面无非空护栏）
- test(gates): shell 陷阱检查扩展扫描面到 GitHub Actions workflow 的 run: 块
- test(gates): Playwright 门禁新增 new Promise(...setTimeout...) 检测
- test(gates): check-invariant-ids.js 反向检查收紧为守护行匹配，排除自引用
- test(gates): 三处门禁扫描面/判据加固 —— 空扫描面必红、路径归一化、标记大小写不敏感
- test(e2e): 补 result.text 权威全文覆盖截断内容的 E2E 回归覆盖
- test(security): 加固安全相关测试覆盖 —— vendor 缓存哈希、E2E 真实 CSP、manifest/文件安全闸断言
- chore: 前端低优先级清理——嵌套 sheet 焦点陷阱丢失、多处重复代码、死 CSS
- chore(cleanup): 后端低优先级加固批次——auth/files/ops/server/shared 五域
- docs(consistency): 修正若干处过期数字与自相矛盾表述 + 给 plist/service-units 契约补测试
- seo: package.json 描述补「Claude Code」，中文 README 的网站链接指向 /zh/

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.12.0...v1.12.1

## v1.12.0 — 2026-09-21

Changes since v1.11.0.

### Verified environment
- claude CLI: 2.1.278
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Features
- feat(rewind): 回退改走 /rewind 斜杠命令的两步面板，撤掉长按气泡入口

### Fixes
- fix(rewind): confirm 也要放行首轮的「只恢复代码」，并让文案别描述另一个操作
- fix(rewind): 修 PR #102 review 的三条——守卫短路、两轴混判、文件数错位一行
- fix(sync): 己方秒回的轮次被判成终端写入，重复气泡 + 误锁「终端会话运行中」
- fix(composer): 删草稿只认 displayed 表面身份；displayedCwd 移出 app.js 顶层
- fix(composer): 新会话页的草稿按 cwd 分槽，切走再回来不再蒸发

### Other
- test(integration): 退役「首轮 first-turn 拒绝」那条，它的覆盖目标随改动失效了
- test(integration): 首轮 preview 不再整体拒绝，反转那条固化了旧行为的断言
- docs(architecture): 记 CLI rewind 的不可见窗口，并更正「文件变长=历史变长」

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.11.0...v1.12.0

## v1.11.0 — 2026-09-19

Changes since v1.10.2.

### Verified environment
- claude CLI: 2.1.277
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Features
- feat(fork): assistant 气泡加常驻「分叉」入口，对齐 Desktop
- feat(rewind): 没有文件改动时给出路，而不是一句死话

### Fixes
- fix(sync): rewind 后前缀被重写时也要全量重推，不只认「变短」
- fix(history): 回显跟随 CLI 当前链，rewind 撤销的那段不再留在手机上
- fix(e2e-mock): 迟到事件改由用例显式触发，不再赌前端的处理速度（PR #95 review）
- fix(e2e-mock): 迟到事件比 bindView 早 80ms 发出，finished 被丢且永不重发
- fix(composer): 显式新建要强制清草稿，并挡住在途旧包的会话 id 重填（PR #89 review）
- fix(composer): 新会话页打的字被迟到的广播清空并串进旧会话草稿
- fix(fork): 锚点资格收紧到 SDK 认的 entry 类型，并让图片轮也终止保留轮
- fix(fork): 分叉锚点改由服务端算，不再让前端拿 assistant 气泡当锚
- fix(rewind): 「改用分叉」也要过会话切换校验（PR #87 review P2）
- fix(test-infra): 改用「只读挂源 + tar 进容器层」，修掉嵌套覆盖挂载
- fix(test-infra): 容器测试读到宿主机生产配置，导致集成 77/150 红
- fix(security): 设备审批的 all 档覆盖全部路径——Host 是客户端填的头，判不出本机
- fix(test): CONFIG-03 改由门禁守——依赖 git 的检查不能待在容器全量档里
- fix(security): 跨站握手门比完整的源，不只比主机名
- fix(security): 工作区过宽根判据先归一再比——等价路径与 symlink 都能绕过
- fix(security): CSP connect-src 从裸 ws:/wss: 收紧到同源
- fix(security): 公网 IdP 路径上加跨站握手门（Origin 校验）
- fix(security): 工作区白名单拒绝家目录与过宽根，向导与写入侧共用一份判据
- fix(security): logs:server 整段脱敏再切行——逐行会让 PEM 私钥完整漏出
- fix(push): 令牌无法走请求头时回落 query，不制造静默失效
- fix(security): AUTH_TOKEN 不再出现在服务端自己的输出里
- fix(security): claude 子进程不再继承 CCM 自己的控制面密钥
- fix(push): 令牌改走 x-auth-token 头，不再拼进 URL query

### Other
- test(invariants): 修 SRV-003 夹具的断链形态，它的 parentUuid 从来没接上过
- docs: 用精确判据取代裸词 grep——我换上去的那条从一开始就是错的（PR #97 review）
- docs: 按官方 CLAUDE.md 规范精简，砍掉六处「自己都说会漂」的清单（250 → 227 行）
- docs: 修正两处写错的 E2E 耗时（PR #96 review）
- docs: E2E 开发循环的两个坑 + 修正过期的分片性能数字
- test(e2e): 补上 P1-b 的回归覆盖——那道守卫此前在整套 E2E 里不可达
- chore(gates): 图 12 补上 check 链 16 道，PENDING_CLAIMS 清空
- test(e2e): P0-08 的 live 行断言排在弹窗关闭之后——跟回合收尾赛跑且只输 10ms
- docs: README 双语加上在线演示站链接
- test(gates): 加容器配置隔离闸，钉住「挂仓库根就必须覆盖 ccm.config.json」
- docs(deployment): 修 PR review 两处——PSL 查询命令判反、Quick Tunnel 绕过 cloudflared 安装
- docs(deployment): 补 Cloudflare 前置条件——账号、域名、NS 托管与 cloudflared 安装
- docs(security): 把 2026-09-17 审查否决的两处改动写成注释留痕
- docs(csp): 补记 L2 的验证边界——E2E 验不到这条改动
- test(security): 凭据文件的 gitignore 覆盖面钉成 CONFIG-03
- docs+test: 把控制面密钥剥离登记成 AUTH-06，并补齐 hard-rules
- docs(readme): 截图收进折叠图集，删掉 hero 与并排缩略图
- docs(readme): 再分发条件不写成穷举，指向 LICENSE
- chore(license): AGPL-3.0-only → Apache-2.0

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.10.2...v1.11.0

## v1.10.2 — 2026-09-17

Changes since v1.10.1.

### Verified environment
- claude CLI: 2.1.274
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Fixes
- fix(settings): 待批设备给出真通路，服务状态面板加 open 代次守卫
- fix(settings): L1 摘要每一项绑定 L2 真实元素，堵住文案漂移

### Other
- docs(readme): 点明目标人群，补一句部署位置无假设
- docs(readme): 按官方文档校准 Remote Control 对照表

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.10.1...v1.10.2

## v1.10.1 — 2026-09-16

Changes since v1.10.0.

### Verified environment
- claude CLI: 2.1.270
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Fixes
- fix(config): 刷新配置改用 scout 重取模型清单，不再问活跃实例
- fix(test): 集成测试端口改向 OS 要，不再抽签

### Other
- build(deps-dev): bump @playwright/test from 1.61.1 to 1.63.0
- build(deps): bump compression from 1.8.1 to 1.8.2
- build(deps): bump jose from 6.2.3 to 6.2.12
- build(deps-dev): bump eslint from 10.7.0 to 10.10.0
- build(deps-dev): bump globals from 17.7.0 to 17.12.0

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.10.0...v1.10.1

## v1.10.0 — 2026-09-15

Changes since v1.9.1.

### Verified environment
- claude CLI: 2.1.270
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Features
- feat(composer): 终端绑定的 slash 命令不再进手机补全菜单

### Fixes
- fix(worktree): 孤儿 worktree 的归属改用 transcript 的 cwd 回验，不再信有损的 project 目录名
- fix(worktree): 树被删后会话不再从抽屉消失，面板改看主仓并说明原因

### Other
- test(logic): 补三处变异实证的覆盖缺口

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.9.1...v1.10.0

## v1.9.1 — 2026-09-13

Changes since v1.9.0.

### Verified environment
- claude CLI: 2.1.269
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Other
- docs: 首次验收的判据从「CLI 是否登录」改成「终端能否正常会话」

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.9.0...v1.9.1

## v1.9.0 — 2026-09-13

Changes since v1.8.1.

### Verified environment
- claude CLI: 2.1.269
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Features
- feat(push): 推送订阅补上「关闭」这条出路

### Fixes
- fix(release): 补齐发版中断后三个救不回来的断点
- fix(web): 重载历史走驾驶轴 cwd，修锁屏回来「历史消息加载失败」
- fix(server): 换 cwd 后「本实例 cwd」的消费点一并走驾驶轴
- fix(agent): 会话中途 EnterWorktree 后实例 cwd 跟着走
- fix(push): 改预览开关不得把已关掉的推送偷偷订回来
- fix(ci): 分片时长片段改成非隐藏文件名，并让上传捞空直接红
- fix(web): 回执去用户此刻在看的那一层，并让审计面板说出是哪道保护拦的
- fix(web): 抽屉里删除失败的理由要留在抽屉里，两道保护的拒绝也记审计
- fix(web): 兜底清 busy 的善后也收敛成一处，广播看门狗补清乐观 marker
- fix(web): 可恢复错误不解锁发送闸；ticker 自检对齐 bgActive 口径
- fix(e2e): P0-17i 镜像三态改由用例显式推进，拆掉与 mock 定时器的赛跑
- fix(web): retry 行不跟「回放中性」走；文档补上纯后台任务的例外
- fix(ci): 分片编排的 spec 发现改递归——嵌套目录会被静默漏跑
- fix(web): 对账保住「后台任务+前台轮并存」，自检一并收发送闸
- fix(web): 回放对 live 行全字段中性，并让对账口径与广播一致（排除 bgActive）
- fix(web): 清掉悬留的乐观 busy marker，并在回放后对账运行态
- fix(web): 回放的轮次终止事件也不得写运行态（对称补齐），并修正文档口径
- fix(e2e): mock 新增会话须排在最近列表前 8 之外，否则挤掉 P0-11am 的断言对象
- fix(ui): 状态栏判据改读表面 DOM，中断表面补收起；compose 换区走 syncTopContextLabel
- fix(web): 回放事件不再点亮运行条，并给 busy 加每秒自检兜底
- fix(ui): 新会话页显示工作区文件入口与状态栏
- fix(gate): 基线 pin 改回 7d4aa87——判据是图里的 revision，不是这轮动没动过图
- fix(gate): 图 12 已重出，第 14 道门禁那条从「欠着」挪回断言表

### Other
- test(logic): 给 format.js 补单元测试
- docs(ci): 记下 8 片的实测墙钟 140s 与零 flaky
- perf(ci): 分片数 6 → 8，贴着地板取满收益
- docs(ci): 把分片注释里的推算数字换成两轮实测值
- perf(ci): e2e 分片摊到 6 台 runner，并让 LPT 分配在 CI 上真正生效
- test(agent-lifecycle): 空闲回收用例改用 60s 阈值，消掉对定时器精度的依赖
- refactor(web): instances 快照的运行态判据收敛到一处，四个消费点共用
- perf(ci): e2e 定在 4 分片并配 retries:1——三个档位都实测过
- perf(ci): e2e 分片数 4 → 2，实测 4 分片会让 P0-17i 假红
- perf(ci): e2e 接进分片并行编排，整轮 CI 11.1 分钟降到约 3.4 分钟
- docs: 逐份核对文档与实现，修四处门禁抓不到的不一致
- docs(branch): GitHub 默认分支切回 master，文档跟上并说清为什么撤掉那道防线
- test(history-list): 超时下界留 5ms 抖动余量，这条断言会偶发假红

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.8.1...v1.9.0

## v1.8.1 — 2026-09-12

Changes since v1.8.0.

### Verified environment
- claude CLI: 2.1.268
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Fixes
- fix(release): LAST_TAG 锚到 origin/master，否则每次发版都多算一整个已发布版本

### Other
- docs(readme): 按「终端等价性」重写，300→140 行，配图换成真会话实拍

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.8.0...v1.8.1

## v1.8.0 — 2026-09-12

Changes since v1.7.0.

### Verified environment
- claude CLI: 2.1.268
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

### Features
- feat(worktree): 托管 worktree 的会话在父仓可见可驾驶，并补上新会话创建入口
- feat(approval): 「永久不再问」——审批规则终于能活过本次会话
- feat(settings): 工作区列表在手机上可编辑——唯一免重启的配置项不再是唯一改不了的
- feat(settings): 「排查」页能读 server 进程日志——第四条日志终于有面
- feat(settings): 手机上扫码接入新设备（两步展开 + 到时自动隐藏）
- feat(settings): 审批规则只读面——手机上终于能看到哪些工具不弹审批
- feat(settings): statusline 桥接进面板——两个 CLI 桥不再一个有面一个隐身
- feat(settings): 「这台电脑」页显示 MCP 服务器与 skills 数
- feat(rewind): 说清回退没做完的部分——哪些文件没恢复、几个链接被跳过
- feat(rewind): G5 脏改动预警——只报会被覆盖且找不回来的那些
- feat(rewind): 回退后把那一轮的原话回填输入框——下一步多半是改一改重说
- feat(rewind): 长按用户气泡回退该轮文件——分叉出回到那一刻的新会话，原会话完整保留
- feat(ui): 子代理内部工具报错累进聚合卡标题的 ❌ 计数
- feat(devices): 设备列表拼上浏览器并支持起别名——三条都叫「Android」的问题
- feat(agent): 回来时的会话摘要与下一步建议，两个默认开的旁路提问
- feat(qr): 公网二维码——自动解析地址，受 Access 保护的域名不带令牌
- feat(qr): 桌面端菜单栏加二维码入口，PNG 走管道、token 明文不进 Swift 进程
- feat(ui): 子代理聚合卡显示用量与最近工具，接通 task_progress 的 tool_use_id
- feat(devices): 设备元数据旁挂 device-profiles.json，四端可辨识 + Web/菜单栏吊销
- feat(gates): 漂移闸断言 15→22 条，新增「图欠着的话」分组
- feat(qr): 终端二维码投递连接地址+token，免在手机上手输 64 位令牌
- feat(gates): 架构图集漂移闸 + README 链接上线的图集
- feat(unread): 手动标记的会话不受分页截断，目录头未读角标可点跳转

### Fixes
- fix(release): pipefail 下 grep -q 让版本号推导把命中判成未命中
- fix(race): 六处竞态与陈旧快照 —— PR #24 自动审查的批次四（收尾）
- fix(worktree): 托管 worktree 的四处接线欠账 —— PR #24 自动审查的批次三
- fix(config,qr): 四处「看着成功、实际没生效」—— PR #24 自动审查的批次二
- fix(security): 授权面收不窄 + rewind 两处 fail-open —— PR #24 自动审查的三条 P1
- fix(ci): quality 与 unit-test 的两处恒红都不是代码问题，是环境与门禁口径
- fix(ui): 下一步建议条加 ✕、新一轮开跑即收起，迟到的建议直接丢掉
- fix(ui): 流内 live 活动行会卡在消息流顶部，改由 observer 兜底顶回末尾
- fix(agent): 送进 SDK 的用户消息补上 origin:{kind:'human'}——缺它时正文关键词触发整条路静默死掉
- fix(e2e): mock 的 instances 广播补齐 service/canRestart，P0-25c 并行下不再间歇红
- fix(help): 访问帮助页三条说法与代码不符，逐条改正并补上二维码
- fix(settings): 服务状态/服务与配置面板改左上返回箭头——✕ 会把人扔回主页
- fix(settings): 语言选择器改自绘按钮组——原生下拉在手机上弹到了页面另一头
- fix(ui): 下一步建议加标签行——不写明点了会怎样，用户不敢碰
- fix(ui): 子代理卡不再铺原始输入 JSON，底栏不再与流内复读
- fix(service): 菜单栏/CLI 重启不再被判成崩溃循环——记意图与强杀绑成单一入口
- fix(history): 刷新后子代理卡不再是空壳，展开时按需读 subagents 流水
- fix(devices): CF Access 开着时信任表管不到隧道连接——面板改说真话 + 新增 DEVICE_APPROVAL_SCOPE
- fix(ui): 子代理一次 spawn 只留一张卡，通用工具卡的槽位并进聚合卡
- fix(ui): 顶栏 RTT 往返延迟恢复全时段常驻显示
- fix(ui): 状态图标换图标时一并换色，历史回放的成功卡不再残留进行中色
- fix(push): 前台 Bash 不再被当成后台任务播报完成通知
- fix(effort): 回合进行中可切具体思考强度档——busy 守卫下移到重路径

### Other
- build(release): 版本号按提交历史推导，并把变更记录落进仓库
- build(release): 发版改走 PR 并等真 CI，不再直推 master
- ci: dependabot 的 PR 落到 dev，并拦住任何非发版 PR 进 master
- test(outbox): 给 ack 契约登记新增的 instanceId 字段
- docs(getting-started): 首次验收把「CLI 未登录」从卡点改判成一道可验的硬门
- docs: 逐篇核对文档与实现，修 26 处事实不符
- chore(gates): 三条 PENDING 随重出图归位，基线同步到 7d4aa87
- test(guard): 钩子改成 deny+指路，长任务不再停下来等人点确认
- test(guard): mutate 也带上执行位守卫；两份文档跟上强制机制
- test(isolation): 单测数据根收进一次性目录——data/ 从逐文件白名单改成目录级封堵
- test(guard): 执行位守卫铺开到 invariants/server 与 integration，配一道接线闸
- test(guard): 破坏性测试自带执行位守卫——宿主机上真红，不再只靠钩子和文档
- test(scope): 补 WORKDIRS 写入侧的 SCOPE-01 守护——白名单锚点本身可以被写歪
- refactor(settings): 通用设置改两级导航——主轴从「作用域」换成「意图」
- test(rewind): 补齐拒绝档——真 server 上的守卫与「文件回了但没分叉成」那一支
- test(rewind): 真 agent turn 端到端——成功支此前一次都没在真 server 上产出过
- docs: 命令速查——npm run 不是命令全集，CLAUDE.md 那份用户拿不到
- docs(desktop): 桌面端异常时的终端退路——GUI 特有失效不是服务故障
- docs(qr): 三处补上 qr.js 的可发现性——启动横幅、README、部署文档
- chore(deps): bump hono from 4.13.0 to 4.13.7
- refactor(config): WORK_DIR 并入 WORKDIRS 首项，删掉三处静默回落家目录的洞
- docs: 补更新说明（双语），并修 /health 的 versions.server 恒 unknown

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.7.0...v1.8.0

## v1.7.0 — 2026-09-08

Changes since v1.6.2.

#### Verified environment
- claude CLI: 2.1.263
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.263

#### Features
- feat(sync): 接上 commands_changed，slash 命令中途变化能到手机端
- feat(tasks): 后台任务完成后可查看 CLI 落盘的输出
- feat(tasks): 后台任务行显示耗时与用量，task_progress.usage 此前一字未读
- feat(sessions): 桌面端 Code 模式的会话在列表里显示运行态，不再只有一个未读点
- feat(uploads): 附件落盘搬出用户工作目录，靠 additionalDirectories 保住免审批
- feat(doctor): Tailscale 一等路径——检测 + 指路 + 配方，不装不起不保活
- feat(auth): TRUSTED_PROXY=loopback——反代下登录限速可按 X-Forwarded-For 末跳分桶
- feat(push): 说清 Web Push 的 Google 依赖——订阅失败给人话，文档按平台分岔
- feat(unread): 长按标未读 + 未读改文字标签 + 顶栏角标说人话
- feat(access-profile): 新增 direct（公网直连），并按它自己的判据做针对性检查
- feat(auth)!: 鉴权是启动前提——无 AUTH_TOKEN 拒绝启动，删掉本机免鉴权路径
- feat(access): 公网访问方案声明 ACCESS_PROFILE + 监听地址可配置 BIND_MODE，CF 鉴权收敛为 authStrategy
- feat: 顶栏连接绿点改为有事才出现
- feat: 会话未读点——抽屉行与首页最近行，上次打开后有新活动才亮
- feat: FILE_EDIT 直写开关进装机问询，doctor/web 体检双端加公网迹象提示
- feat: 地址枚举改按地址段判定，隧道内地址不再被隐藏；补自建公网入口文档
- feat: 子 agent 进度摘要开关进配置面板，唯一会计费的开关不再只藏在源码里
- feat: 抽屉会话行按驾驶方区分「运行中」与「终端运行中」
- feat: 通知横幅带上项目名和会话标题
- feat: 后台任务横幅按构成改标题，混合时分组
- feat: 工作区抽屉按标题搜索，并砍掉「从列表移除」

#### Fixes
- fix(installers): 两个 bridge 把版本化 node 真身写进 settings.json——node 一升级就静默失效
- fix(sessions): 桌面端运行态补判加归因——web 续接后自己写的 pending 被记到桌面端头上
- fix(ui): 去掉 msg-in 的 fill-mode——动画层压过内联样式，三处透明度全是死的
- fix(agent): 静默吞 status 心跳，把兜底日志从噪音里救回来
- fix(statusline): ctx% 分档反转——实测 summary 也带 maxTokens，冷路径本该用它
- fix(e2e): P0-17k 误用 600ms 窗口的场景变体，高并发下必然超时
- fix(unread): 读完直接锁屏不落已读位点，换设备复亮
- fix(long-press): 桌面右键第二次起静默无反应，一个闩承担了两种生命周期
- fix(unread): 手动标未读在当前会话上当场不亮，isViewing 短路管辖面过宽
- fix(tasks): housekeeping 任务不再往消息流打完成条、不再弹通知
- fix(agent): task_updated 被静默吞，后台任务「已暂停」显示成「运行中」
- fix(tests): E2E 分片编排漏传 config 恒全红，改为复用 test:e2e 并按核数自适应
- fix(sessions): 会话打不开时落到目标会话自己的页面，列表行点击前先预警
- fix(sidebar): #sessionsDot 认识 terminal_waiting，抽屉折叠时页外等审批不再无声
- fix(sessions): session:list 的 cwd 级终端汇总补上 waiting 半边，页外等审批不再看不见
- fix(http): 关掉 X-Powered-By、data-cf-access 改写而非重复注入，依赖漏洞清零
- fix(tests): doctor readiness 断言依赖宿主机装没装 claude——CI 红了 3 天
- fix(gates): 变异掩码不认正则字面量——25 处运算符只产出 1 个变异体，报告还写着「全部杀死」
- fix(tests): 临时目录泄漏收根到 preload——逐个修会撞上同一个坑 N 次
- fix(tests): 测试基建自己在泄漏临时目录——/tmp 里攒了 9846 个
- fix(logic): 逐条过完 14 个模块的存活变异体，挖出两个真缺陷
- fix(mutate): tests/v2 整个在自动关联的盲区——判据工具自己失明比没有工具更糟
- fix(infra): 容器测试一直跑在别的项目的镜像里——ccm-test:local 这个名字全机共享
- fix(files): 点开工具卡预览会卡死整个服务——三条读取路径里 tool:preview 那条漏了特殊文件闸
- fix(mirror): CLI 等审批时手机既看不见也拦不住——漏认了 registry 的第四个 status
- fix(usage): 额度百分比不再往下跳——旧发迟到覆盖了新值，再补一道展示层单调护栏
- fix(unread): 已读位点搬上服务端共享——换设备后在另一台读过的会话不再整屏复亮
- fix: 清掉会话里挂着的三处遗留问题（死文件 / 脆弱判据 / 文档作用域）
- fix(service): 升级后 plist 过期被说成「用户自定义」，三个出口都在说反话
- fix(settings): 空态三处：把等待说成没开始、读不出状态就整段消失、空网格
- fix(hooks-bridge): L2 探活打不带 token 的 /health，撞的正是登录限速桶
- fix(auth): 退避短锁被说成「登录尝试过多」；凭据门开着还在自动重连
- fix(settings): 会话 ID 懒创建期只藏行、留下孤儿标题；改为就地说明
- fix(general-settings): 分段导航漏出滚动内容；偏好面板排版分层
- fix(drawer/unread): 刷新后未读角标空窗 12s 且空窗期在说谎
- fix(header-chip): 其他工作区「运行中」不再占顶栏；色调表升格为准入表
- fix(service-diag): IPv6 loopback 归桶后被说成公网暴力尝试
- fix(workdirs): doctor 与 server 同一选择，WORK_DIRS env 不再被内联吃掉
- fix(unread): PWA 切后台但 socket 未断时胶囊恒 0
- fix(service-alert): 告警说不出「是谁/为什么」，还把「需要你」挤出顶栏
- fix(mirror): web 自己写的 pending 尾部把手机锁死——锁的建立与释放改看同一组证据
- fix(smoke): entrypoint 与 question 两个场景的存量假设过期，修好后 12 个场景全绿
- fix(doctor): 缺 AUTH_TOKEN 的说法与 bindDiagnostic 对齐——是拒绝启动不是绑 loopback
- fix(auth-ui): Tailscale MagicDNS 域名判成隧道内，补上 100.64/10 的域名那半
- fix(access-profile): 托管隧道归 reverse-proxy，Tailscale 两种拓扑分开说
- fix(auth): HTTP 与 socket 的拒绝语义合一，限速时告诉用户还要等多久
- fix(test): 集成测起 server 也摘掉继承来的生产键，清单与 smoke 共用一份
- fix(workdirs)!: WORK_DIRS 环境变量压过配置文件内联 WORKDIRS
- fix(smoke): concurrency 收尾等子进程退出，不再把 server 落成孤儿
- fix(auth): IPv6 限速按 /64 归桶，堵住换源地址绕过登录限速
- fix(desktop): runSync 收尸改用 waitpid+poll，不再把 waitUntilExit 丢到 GCD 线程
- fix(desktop): 菜单栏跑的体检报「找不到 claude」——GUI 血统的 PATH 只有四个系统目录
- fix: 历史全量重载不再与乐观气泡撞成两条
- fix: 在线发消息立即出现气泡，不再等服务端回包才上屏
- fix: statusline 热路径缓存 getContextUsage，避免每 10s 打 ~22 次 count_tokens
- fix: 配置面板标出被 env 覆盖的键，并补齐 web-recon E2E
- fix: 二轮审查补齐 busy 看门狗与发送时序同源约束
- fix: 「正在重发（发往其它会话）」误报——客户端 ack 超时 5s 短于服务端上界
- fix: 压缩后 ctx% 跳回压缩前的值——compact_boundary 没清 lastUsage

#### Other
- docs(gateway): 第三方网关的推荐通道写成 CLI settings 文件的 env 块，服务端文案不再说「只能从 shell」
- refactor(dist): 装机改拉 GitHub 对 master 的源码归档，发版不再打包上传资产、不改写 package.json
- docs: 补英文版一条会致配置静默失效的警告，并把两处清单降级为导览
- docs: 通读全部 14 篇后的第二轮一致性修复——含一条描述不可达行为的安全说明
- docs: 文档与代码一致性核对——14 条漂移，门禁一条都抓不到
- test(integration): ack 形状守卫从 2 条扩到 22 条，改表驱动
- docs(testing): 假绿形态清单补三条——都是这两天各踩了一次的
- test(e2e): 补 mock 的三处应答，撑开三段前端零覆盖的失败路径
- test(integration): ack 形状守卫试点——守键集而非键值，把默认答案从「绿」反转成「红」
- chore(deps): Agent SDK 0.3.201→0.3.263，接住 stderr 上屏与 interrupt 连坐后台任务
- refactor(ci): upstream-watch 改手动拉取，删掉 CLI 那条伪信号轴
- test(e2e): mock 补齐 5 处 agent:event 去程字段，撑开两段从未被走过的前端分支
- perf(e2e): 分片改按实测时长均衡（LPT），全量 167s → 140s
- refactor(frontend): app.js 的 150 符号 import 拆成一符号一行——多会话并行时这一行必撞
- perf(check): app:test 按指纹缓存，npm run check 从 22s 降到 5s
- refactor(ui): 工具卡标题改用模型写的 description，视觉从「卡片」降为「行」
- docs(testing): 补「怎么知道自己写慢了」一节，并点名 infra/ 不在门禁覆盖范围
- perf(tests): 两个单测文件在空等，test:unit 从 62s 降到 12s
- docs(claude): 开头补 Claude Code 用途说明与 AGENTS.md 符号链接提示
- test(infra): 四档公网方案的新用户装机演练容器，并修掉它抓出的四个真问题
- docs: 文档对齐代码——Serve 下限速合桶、公网信号集、Access 口径
- docs(ui): 残留的 Cloudflare 中心措辞——菜单栏 tunnel tooltip、PUBLIC_URL 帮助文案、两处注释
- refactor(auth): 公网基线正名——AUTH_TOKEN + 设备审批对所有拓扑相同，Cloudflare Access 降为可选加层
- docs(tests): 补齐 tests/unit/ 的文件级说明，并修掉 8 个指向已拆分旧文件的头注
- refactor(tests): 测试树去掉迁移时态命名，并把「编号 ⇔ 登记表」变成硬闸
- test(frontend): 横幅接线断言删掉，架构守卫留下——两者性质不同，不该一起搬
- test(v2): 未读接线搬到 S2——PWA 切后台攒的未读，切回来看不看得见
- test(desktop): 补上 §11 点名的两条——双 pipe 并发排空与不留僵尸
- test(v2): SRV-003 搬到 S2 行为断言——终端写过之后 web 必须换实例，否则模型看不到那几轮
- test(fixtures): 假 CLI 加可驱动档——默认行为逐字不变，新能力显式 opt-in
- test(v2): /health.busy 补上行为断言——运维探针会不会把「正在跑」报成空闲
- Revert "test(v2): SRV-001 从源码文本断言搬到 S2 行为断言"
- test(v2): SRV-001 从源码文本断言搬到 S2 行为断言——搬的过程里先写错了一版
- test(v2): 两个零测试的前端工厂 + RESOURCE-01——后者第一版是永远绿的，靠正对照才发现
- test(history): 200 字符阈值本身没有用例——两条样本离分界 11 和 114 个字符
- test(agent): 台账里只有一条记录时，那次审批决定会被静默丢弃——没有用例把目标放在索引 0
- test(files): 文件头声称守护 FILES-3，实际一条断言都没有——顺带 30 个魔数变异体全存活
- test(auth): DEVICE-01 的双本机条件只守住了一半——peer 那边谁改都不会红
- test(logic): 收掉留下的两条——一条是真缺口，一条我判错了
- test(logic): statusline 前端展示 61% → 93%——量了 16 个模块，只有它值得补
- test(v2): SYNC-01 的 handler 层——补上了不等于补对了
- test(v2): MSG-01 / SOCKET-01 落回 S2——「需要真 CLI 吗」是个太粗的问法
- test(uninstall): 卸载对称性补上「没多删」那一半——顺带发现 .ccm-uploads 报告是死代码
- test: 堵住 devices.test.mjs 的生产数据风险，落地只读变异槽，修索引行跨行
- test(v2): 追新旧测试的共同缺口——补 8 个从没被任何断言执行过的行为
- test(v2): 补齐三个文件的覆盖缺口（约 82 个变异点），再删对应旧文件（2669 行）
- test(v2): 把旧测试独占咬住的 12 个变异点搬进 v2，再删对应的 4 个旧文件（846 行）
- test: 删除 11 个已被 v2 完全替代的旧测试文件（1795 行），依据是变异对比数据
- test(v2): 批次 5 —— S2 层四个文件（真组装根 + 假 CLI），并把 S1/S2 按执行位置分开
- test(v2): 批次 4 —— 通知抑制、状态栏越界值、配置源选择、待办轴聚合四个域
- test(v2): 新测试树首批 14 个文件 + 接线，按「伤害域 × 执行槽」而非测试流派组织
- style(icons): redesign app icon as terminal spark
- refactor(gates): 三个发假绿灯的门禁退役——「✅ 达标」与「11 个核心文件 0 覆盖」本来是同一次打印
- docs(claude-md): 参考资料搬进 architecture.md、装饰性计数改定性——每次会话必读的那份被架构叙述稀释了
- refactor(effort): 切思考强度不再重建实例——「SDK 无 effort 运行时控制」这个前提早就不成立了
- docs: 补清 8-16 漏网的死引用——上轮只扫了 src/ 与 public/js，tests/ 整树和 index.html 没碰
- refactor: 探针改名 classifyProbeState；/health.busy 与 stateOf 分家
- test(auth): IPv4-mapped loopback 必须还原成 127.0.0.1 才判本机
- chore(repo): 清除仓库中的本机特定表述——开源读者读不懂的「机主」「Clash」「隔壁仓库名」
- refactor(repo): 运行时代码收进 app/（src + public + server.js）
- refactor(repo): 测试与门禁收进 tests/；发版打一个裁剪过的分发包
- chore: setup 列出 ACCESS_PROFILES 全表；测试摘 BIND_*；压缩过长注释
- refactor(conn-banner): everConnected 从 app.js 顶层搬进横幅控制器
- style(icons): redesign app icon as terminal bubble
- docs: 补齐强制 token 与 IPv6 分桶的文案面，修四处失效行号引用
- test(smoke): 三处断言脆性改为等条件成立，不再钉工具名与固定 sleep
- docs: README 按三支柱重写「为什么需要它」，正面回应官方 Remote Control
- refactor: config.js 迁 ops/，补上前端接收面契约门禁
- refactor: 六处「同一个事实两份来源」收敛，配两道对照闸

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.6.2...v1.7.0

## v1.6.2 — 2026-08-25

Changes since v1.6.1.

#### Verified environment
- claude CLI: 2.1.245
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.201

#### Other
- docs: 加 QQ 群入口——群聊拦不住贴 token，防护只能前置到 issue 模板与群公告

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.6.1...v1.6.2

## v1.6.1 — 2026-08-25

Changes since v1.6.0.

#### Verified environment
- claude CLI: 2.1.245
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.201

#### Features
- feat(desktop): 菜单栏自证身份——版本号在「两个 CCM」问题上零判别力，能分辨的是编译时刻与 commit
- feat(desktop): 三道机器闸补上 1842 行的验证盲区，顺带修掉三处「点了没反应」

#### Fixes
- fix(desktop): app:install 留下的中间产物与安装版同 bundle id——Spotlight 里两个 CCM 分不清
- fix(desktop): 确认框沉到别的窗口后面，把菜单栏整个冻死 63 小时——连「退出」都点不动
- fix(settings): 安全体检展开后没有回程路径——报告把整个设置列表顶出屏幕
- fix(desktop): 菜单栏每次 spawn 漏 2 个 pipe fd——撞上限后停止按钮静默失效、状态永久停在过期快照
- fix(agent): 撞额度墙只透传英文原文、quotaLimits 整个丢弃——手机端把撞墙渲染成回合成功
- fix(server): /JS/foo.js 绕过模块改写，大小写折叠盘上发出未戳版本的源码

#### Other
- docs: 全文档 review 补三处门禁盲区——vendor 分发了 NOTICES 没声明的文件
- docs: README 按用户旅程重写——章节改名连带断掉 4 条锚点，而 check 全绿
- docs: 文档导航按读者分组——repository-map 是给 inventory:check 的，不是给人读的
- docs: 设备审批「本机就跳过」漏了 Host 条件，与 deployment.md 互相矛盾——四层核查另抓出五类分叉
- docs(claude-md): 补代码地图与模块边界——七域分层、import 硬闸五规则、前端 logic 纯函数层此前全无着墨

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.6.0...v1.6.1

## v1.6.0 — 2026-08-19

Changes since v1.5.1.

#### Verified environment
- claude CLI: 2.1.235
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.201

#### Features
- feat(setup): 向导支持一次登记多个工作区，提示语改讲人话
- feat(doctor): 第 18 项检查——shell 环境变量压过配置文件时列出键名
- feat(uninstall): npm run uninstall 一键卸载——只删产品自己装的，--purge 按白名单清数据面
- feat(device): 桌面端菜单加设备审批入口，新设备接入改为主动推送
- feat(desktop): 「更新桌面端」一键项——编译→安装→自动重启（onSuccess 回调；关窗/失败不触发）
- feat(desktop): unit「查看日志」直开内嵌日志窗口并预选源——退役任务窗口一次性文本输出
- feat(desktop): 菜单可理解性——状态词按 unit 语义定制＋「重启服务」直达＋次要服务折叠＋全员 tooltip
- feat(doctor): D17 配置格式可见性——legacy .env 恒 ok 不催迁，仅在 doctor 告知迁移能力
- feat(desktop): 日志窗口多源下拉＋「重启应用」＋app:install 装进 /Applications
- feat(service): 真实渲染路径补契约测试，模板 label 统一到 com.ccm.*
- feat(setup): 装机时可选编译桌面控制台；文档写清分发立场
- feat(desktop): 控制台主窗口 + 可选 Dock 图标（刘海挤掉菜单栏图标时的第二条路）
- feat(desktop): 桌面端不再依赖终端，运维动作全部内嵌
- feat: 老版本用户的升级路径（启动噪音、拒绝文案、桌面端迁移入口）
- feat(config): 未登记的配置键放行给子进程（读取侧宽容、写入侧仍严格）
- feat(desktop): 配置窗口与日志窗口（schema 驱动，server 挂了也能用）
- feat(service): 非 macOS 也有重启历史（server 自身启动记录）
- feat(config): 配置 CLI（headless 的唯一入口，也是 desktop 端的数据源）
- feat(config): 全部入口切到统一配置层
- feat(config): 统一配置层 ccm.config.json（结构化 · 类型化 · 可迁移）
- feat(check): n=1 假设面从注释里的偶然提及变成可枚举的登记簿
- feat(service): 重启历史进 UI，flapping 判据从「上次退出码」换成频率
- feat(desktop): Swift 抽出可测的纯逻辑层，并修掉审查发现的 6 条
- feat(desktop): 菜单栏控制台，服务状态从「要主动去查」变成一眼可见
- feat(config): 配置改完能就地重启，重启入口不再只对开发者模式可见
- feat(config): 手机上改 .env，保存后可一键重启
- feat(service): 常驻服务管理沉成可编程的一层，服务状态第一次可见

#### Fixes
- fix(devices): 审批指引不说「在哪儿」——回车窗口指代不明、命令不带路径、写操作不回显数据目录
- fix(doctor): 清除建议给错了（exec 保留环境）、workdirs 标签用旧键名、headless server 被报成外来占用
- fix(server): 手机点「立即重启」在 npm start 下假成功真死亡——判据改「退出后有人拉起」
- fix(uninstall): 卸载后残留的菜单栏 app 进程按 appPath 锚定探测并 SIGTERM
- fix(service): 停掉的定时器一直显示「待机」，手机上改三次配置被判成崩溃重启循环
- fix(desktop): 关一次控制台就永久打不开，跑体检时点更新会打断正在写 /Applications 的安装
- fix(config): 坏配置被 doctor 报成「尚未配置」并 exit 0，而 server 用同一个文件起不来
- fix(setup): 向导问了桌面控制台却把答案丢了，覆盖提示说的又不是它要写的文件
- fix(desktop): 开机自启指向仓库构建产物，而三条自查路径全都看不见
- fix(agent): 静默告警从 error 改走 system/notice——每告一次误杀一次在途轮，且锁屏全程不可见
- fix(setup): 向导 WORK_DIR 输错可以重来，不用重跑整个向导
- fix(service): 周期 job 的 stopped 是待机不是故障——判据换成 plist 里的调度形态
- fix(service): 连点 kickstart 撞节流不再报「未知错误」
- fix(desktop): 窗口 controller 单例防坏死——window 释放后重建（关过任务窗则 doctor/装服务/更新全部静默失效）
- fix(agent): usage RPC 加在途去重与迟到结果认领——本地超时不再把「慢」读成「坏」
- fix: 端口冲突时装机向导不再假成功
- fix: 子代理审查剩余项 6 条（含两个契约门禁盲区）
- fix(cli): 用法行不再带 ✗ 前缀；doctor 跟随 locale 双语
- fix(config): 子代理审查发现的 11 条缺陷（3 条 P0）
- fix(check): 两道新门禁各自漏在最想守住的那条边上
- fix(docs): 契约计数没人拦，hard-rules 把入向 42 写成 40
- fix(config): 改一次值就把 .env 里的 export 前缀弄丢了
- fix(ui): 重启记录整段绕过 i18n，清空公网 2FA 零告警
- fix(desktop): tunnel「安装」的占位符被 shell 当成重定向，node 一次都没跑
- fix(service): stop 之后 start 不起来，safe-path 的理由描述的是已废弃的设计
- fix(service): 重启历史记不到 server 自己，还把周期 job 当成崩溃循环
- fix(config): .env 值以反斜杠结尾会让 dotenv 吞掉后面的配置项
- fix(service): 重启判据补上第二个条件，bootout 与确认流程各修一处
- fix(config): 上一版的引号修复引入了 shell 命令注入
- fix(doctor): D16 在服务已装未运行时报绿，文案还自相矛盾
- fix(service): 重启判据取样有偏导致误判，uninstall 补默认拒绝的确认
- fix(config): 配置写入的三处静默损坏与一处白名单绕过
- fix(doctor): PORT 项在常驻部署下不再恒红，新增 LaunchAgent 安装态检查

#### Other
- docs(getting-started): 补三处「代码里有、文档里无」——限速 429 最容易被当成故障
- test(device): 补「审批后真的能用」——此前所有测试都停在「门开了」
- refactor(desktop): 菜单栏删掉顶层「重启服务」——与 server 子菜单同源，两个「重启 X」易点错
- docs(ops): 启动入口叙事收敛到代码层——只剩 headless 与 desktop 两条
- test(ci): 覆盖率门槛挂进 CI——doctor 改成 --full 才跑之后它一个执行点都不剩
- docs(hard-rules): §6 安全分层收缩为摘要+引用——五层图唯一权威版留在 architecture.md（与 §3.1 同风格）
- refactor: 退役「生成旧格式 .env」能力——.env.example/--env/buildEnvContent 移除，schema 成配置项唯一事实源
- chore: ignore Codex 瞬时 RPC 文件——存在的瞬间会随机打红 inventory 门禁
- docs(env-example): 头注自我定位——旧格式模板、常规安装走 setup 生成 ccm.config.json
- docs(setup): 头注跟上现实——默认生成 ccm.config.json 而非 .env
- docs: 桌面端「查看日志」描述补上多源下拉（跟随 f514e77）
- refactor: 取消 deploy/，LaunchAgent 模板并入 desktop/launchd/——desktop 收敛为 macOS 唯一专属入口
- chore: 删掉名不副实的 CI_SKIP；CI actions 升到 v7 消 Node 20 弃用警告
- test(integration): server 子进程钉空 systemd 监管信号，修 CI dev:restart 红
- test(setup): --desktop 两用例钉死 platform=darwin，修 Linux CI 红
- docs: 清理注释里指向已下线 design.md 的死引用（~110 处）
- chore: 删掉 28 个已无外部调用方的导出；NOTICE 链接三方声明
- docs: 文档追上这轮的配置层与桌面端
- chore: 删掉三个已无调用方的导出
- i18n(doctor): doctor-checks 的诊断文案跟随 locale
- docs(config): 文档切到 ccm.config.json，并把配置文件加进 gitignore
- refactor(logic): logic.js 按领域拆成 14 个模块，barrel 保留
- test: 补齐四处「删掉整段也照样绿」的空白
- refactor(service): 采样器 glue 抽出可测层，env:set / dev:restart 补审计记录

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.5.1...v1.6.0

## v1.5.1 — 2026-08-13

Changes since v1.5.0.

#### Verified environment
- claude CLI: 2.1.225
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.201

#### Features
- feat(doctor): CLAUDE_CONFIG_DIR 被设置时告警本仓不支持

#### Fixes
- fix(agent): 静默看护与视图活动分家，告警并报本轮时长并全部落盘
- fix(sync): 重连重定基线补 wasOwnTurn，己方刚跑完的轮次不再被判成终端写入
- fix(log): sys_info 等 17 处埋点补落文件，排障不再只拿半边
- fix(agent): 轮次结算改按 uuid 精确出槽，消掉 force 槽吃掉新轮 result 的假 busy
- fix(sessions): project 目录名编码对齐 CLI，历史缓存判据补 size
- fix(agent): 自己接住 CLI stderr，让「会话被后台 agent 占用」的文案真正生效

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.5.0...v1.5.1

## v1.5.0 — 2026-08-07

Changes since v1.4.0.

#### Verified environment
- claude CLI: 2.1.224
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.201

#### Features
- feat(doctor): 新增附件占用可见性检查——只报不删（R9-uploads）
- feat(frontend): 连接状态顶部横幅（打开/重连给出页面级可见反馈）
- feat(frontend): 消息流稀疏式时间戳 + 修拉历史在途的顺序竞态
- feat(doctor): 新增日志开关长开检出（开关 + 日志体积双判据）
- feat(check): 破坏性删除守卫扩到生产代码——盯「目录段由代码算出」这一形态
- feat(test): 测试进容器 + PreToolUse 钩子拦宿主机破坏性命令
- feat(check): 破坏性删除守卫 + 让唯一碰真实目录的单测改跑假 HOME
- feat(ci): 上游版本守望——SDK/CLI 落后就开 issue 并附变更摘录
- feat(mutate): 加变异检查工具——回答「测试会不会开口」
- feat(check): 事件契约补上反向闸——此前只查「不许多」不查「不许少」

#### Fixes
- fix(audit): files:write 的审计 target 记真实落点所属工作区，不再记声明的 cwd（R10）
- fix(statusline): 快照目录加 24h TTL 清扫，写入即回收死文件（R9）
- fix(auth): 空 Host 不再等同真本机，消掉反代置空 Host 的设备门绕过面（R8）
- fix(server): 置换失败不再留 viewing 死指针；档位广播按实例真实值不谎报（R1/R7）
- fix(mirror): 给用户接管加 fencing token，在飞 tick 不再把刚接管的会话重新上锁
- fix(agent): 补齐两条退出路径的清理与可见性缺口（R3/R4）
- fix(frontend): sync:since 两处裸 ack 改 socket.timeout，ack 蒸发不再加载卡永转
- fix(http): 鉴权中间件的 next() 移出 try——下游 handler 抛错不再被计成鉴权失败
- fix(hooks): 投递箱删除面收紧为自家事件命名形态，不再删用户目录下无关 json
- fix(server): externalDirty 忙拒收负 ack 补 busy 维，离线重发落 blocked 终态
- fix(agent): 中断结算看门狗清账改为弃置在途槽，新轮真 result 不再被陈旧占位吸收
- fix(frontend): session:history ACK 超时 abort 闸门会永久丢掉被扣住的追平
- fix(guard): 递归开关不紧跟 rm 时破坏性删除守卫整条旁路
- fix(outbox): 离线重发 stale 死信被当可重试而无限重排队
- fix(agent): 修 localcmd 进度路径的 8 项 review 发现
- fix(agent): 治 web 端 slash 命令 fork 形态的四处次生伤害
- fix(frontend): 修历史闸门永久卡死等 6 项 code review 发现
- fix(server): commitProcessed 排在副作用之后，异常时会重复投递给 Claude
- fix(server): ASSET_HOT_RELOAD 漏接 /js/app.js 与 index.html
- fix(local-command): stdout+stderr 并存时 live 与历史结论相反
- fix(doctor): MODEL_SETTINGS 判据改「按档位 per 目录」，并补回用户级 env
- fix(guard): 删除门禁漏掉 argv 数组形态与 -R/--recursive
- fix(guard): 宿主机测试闸失效为放行——单个 & 不分段 + 白名单只认脚本名
- fix(web): finalizeStreams 高亮抛错不再把气泡卡在半透明
- fix(server): user:message 异常路径释放 in-flight + rlStates 握手侧过 cap + onExit 清理集补齐
- fix(mutate): 沙箱 HOME 补 USERPROFILE，堵 win32 整层失效
- fix(notify): ntfy 请求加 8s 显式超时
- fix(check): 删除门禁扫描面补 rmdirSync 递归与 shell rm
- fix(history): readHeadMeta 尾窗字面 null 行不再吞掉 ai-title
- fix(agent): init 非法 session_id 不再透传 onSessionId
- fix(mirror): stop() 拦不住在飞 tick，定时器被收尾重排回来
- fix(git): rename 条目字段顺序颠倒 + name-status 遍历错位
- fix(web): clearAll 补清指纹不符集合，防正常审批卡被误标篡改
- fix(check): 破坏性删除门禁清死代码，删除点护栏改前缀判据
- fix(coverage): 覆盖率报告按目录树还原完整路径，缺口量化进输出
- fix(assets): /js 子模块不再被启动预读冻死开发循环
- fix(agent): 本地 slash 命令输出在 web 端可见
- fix(test): 容器实跑通——三处环境依赖修掉，宿主机白名单据实修正
- fix(check,doctor,docs): 硬性规则清单化后的四项过时/缺口修复
- fix(test): 删除护栏放到执行删除那一刻——第二发子弹在单测里，上一版防护漏了它
- fix(test): CI stub 必须读完 stdin 再退出，否则 SDK 写 stdin 抛 EPIPE 打死测试进程
- fix(mutate): 变异运行隔离到一次性 HOME——它删掉过机主的真实数据
- fix(agent): SDK 消息转译对畸形输入 fail-safe，并补属性测试
- fix(mutate): 自动关联只取单测——集成测试会把变异循环吊死
- fix(coverage): 门槛 65→75，并打印「分母缺口」
- fix(test): 集成层三处硬伤——429 假红、CI 整体跳过、死 helper 与裸 sleep
- fix(cli-settings): worktree 网关隔离告警判据挪位 + 清理残留的明文 settings 文件
- fix(statusline): 额度不可用判定收敛到 statusline 层 + usage RPC 节流
- fix(test): shared-data-dir 断言不再硬编码检出目录名
- fix(test): awaitTtlSettled 的 keepalive 加上界，防 TTL 回归时挂死 job
- fix(test): TTL 到期用例显式撑住事件循环，修 Node 20 下 cancelledByParent

#### Other
- docs(readme): 负空间定义独立成段
- docs(readme): 「它解决的是」独立成段
- docs(readme): 重写定位段并瘦身，中英文同步
- docs(comments): 修正注释里的导航错误与计数漂移
- docs: 对齐文档与代码——修正 ctx 窗口猜表、会话列表数据源等 12 处冲突
- docs(hard-rules): 登记 UP-1——web 端 slash 恒 fork 是上游既定行为
- chore(deps): 清三条依赖安全告警 socket.io-parser/fast-uri/hono
- docs: 新增 n=1 硬性规则与技术债索引
- chore: coverage 删无人读的 totalLines；cf-access 超时命名
- refactor(guard): 三份括号配平扫描器收敛为 balancedCalls
- refactor(server): clearTables 共享清表；user:message 去掉恒真 typeof ack
- refactor(shared): Map 有界写入收敛为 setCapped/setLru
- docs(git): parsePorcelainZ 头注释仍写着 e7a2536 刚修掉的错误字段序
- chore(deps): bump ip-address
- docs: 删除已完成的 refactor-plan，修正 doctor 描述与架构代码入口
- refactor(guard): 宿主机钩子判据从黑名单反转为域内白名单
- docs(guard): npm test 那条拦截理由点名到文件和形态
- docs: check 的门禁清单补上破坏性删除守卫
- docs(vendor): 许可证声明 MIT → AGPL-3.0-only
- test(mirror-engine): 按变异检查反推补 12 个用例，杀死率 48% → 60%
- test(mirror-engine): 补编排层 19 个用例（0 → 97% 行覆盖）
- chore(privacy): 清除注释里残留的机主用户名与私有项目目录名
- refactor(P4a): mirror/catchUp 引擎收敛为 src/server/mirror-engine.js
- docs: 计划书写回 3b 否决结论与 app.js 剩余候选实测表
- refactor: UI shell 三个子系统按状态所有权归模块
- refactor: 删除单测文件 800 行硬上限，判据改为行为域归属
- refactor(P3-3a): 审批/选择题子系统按状态所有权整体归模块
- refactor(P2): 事件契约上移 src/shared/protocol.js，运行时与门禁同源
- refactor(P1): 数据目录与工具摘要单点化
- refactor(P0): 状态归属规则入 CLAUDE.md + 清两处死重复
- docs: 新增重构计划书（P0–P5 状态所有权收敛）并登记 inventory
- ci: 拆 quality job + Node 20/24 矩阵 + timeout/concurrency
- docs: 移除 README.en.md 失效的英雄图引用
- docs: README 瘦身为入口，拆出首次使用指南与架构说明（中英各一份）
- perf(server): /js/** 子模块源码改启动时预读，请求期零磁盘访问
- ci: test.yml 加顶层 permissions: contents read（收窄 GITHUB_TOKEN）
- Merge pull request #10 from Ike-li/dev
- chore(deps): npm audit fix 清掉 4 条依赖告警（仅传递依赖，直接依赖不动）

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.4.0...v1.5.0

## v1.4.0 — 2026-07-31

## 这一版在做什么

**让出问题的时候看得见。**

本版 68 条 fix 对 36 条 feat——性格是把已有功能做扎实，而非堆新特性。四条主线：

- **API 错误可见性**：上游网关报错时，状态行不再是一个沉默的等待动画——按 CLI 的形态整行顶替成错误码 + 重试倒计时（`✻ API 错误 503 · 4s 后重试 · 第 2/10 次`，秒表走动）。此前被吞进日志的一批 SDK 提示（模型拒绝、压缩失败、额度耗尽、子 agent 报错）现在会上屏；刷新后历史里的 API 错误也差异化渲染，不再混进普通回复。
- **推送可自证**：修掉 Service Worker 注册位置导致订阅静默挂死的根因，补上订阅状态显示与「发一条测试推送」——不用等真事发生才知道推送通没通。
- **终端会话即时通知**：可选的 CLI hooks 桥，把「回合结束 / 需要你」从磁盘轮询变成即时信号。
- **英文界面全量覆盖**（624 词条）。

此外：设置按作用域拆成「会话设置 / 通用设置」两层，底栏模型·权限·思考合并成一条摘要 chip；后台任务详情可展开查看进度历史。四轮全量代码审查产出的修复占了本版 fix 的相当比例，含数条安全加固（反代 loopback 不再跳过设备审批、环境变量白名单过滤、审批弹窗点击劫持等）。

#### ⚠️ 破坏性变更

**git worktree 的自动探测已移除。** worktree 路径须显式写入 `workdirs.json` 才作为工作区出现，`cwd` 合法性只认白名单。升级后原先靠自动探测出现的 worktree 会消失，需手工登记。这是把隐式鉴权收紧为显式白名单。

#### 行为变更

运行中的**消息CLI 侧排队已移除，改为「一轮一条」**：回合进行中发送键变停止键，不再堆积待发消息。

---

<details>
<summary>完整 commit 列表（120 条）</summary>

Changes since v1.3.0.

#### Verified environment
- claude CLI: 2.1.220
- Agent SDK: @anthropic-ai/claude-agent-sdk 0.3.201

#### Features
- feat(ui): API 错误可见性对齐 CLI——重试态整行顶替状态行 + 打通被吞的 SDK 自由文本 + 历史错误差异化
- feat(compose): 消息排队移除改「一轮一条」——运行中禁发送，发送位变停止钮 + 常驻提示
- feat(workspace): 工作区两功能不再藏在 chooser 后——合并 tab 面板 + pill 挂改动角标
- feat(release): 发版说明与 README 徽章带上 claude CLI / Agent SDK 版本
- feat(worktree-env): 注入 worktree settings.env 到 CLI 子进程环境
- feat(task-detail): 后台任务详情面板——点击任务行展开进度历史
- feat(task-detail): 后台任务详情面板——点击任务行展开进度历史
- feat!: 拆除 git worktree 自动探测，改为显式 workdir
- feat(live-sessions): 添加全局硬上限 MAX_LIVE_SESSIONS + shutdown 等待 SDK/CLI 子进程最终退出确认
- feat(lifecycle): 在途轮 90 秒零 SDK 消息发网关挂起告警（只提示不中断）
- feat(ui): Transcript 三档密度、ctx 常显、回合末锚定与运行中纠偏
- feat(ui): 侧栏「偏好与通知」命名、推送深链与通用设置锚点
- feat(ui): statusline 折叠显 git·ctx 可复制；会话设置纵向预算让权限首屏可见
- feat(ui): Composer 输入区 A/C polish——Bypass 标红、热区、空态藏发送、/@ 发现
- feat(ui): 权限档跟 SDK 枚举同源，文案固定 CLI 英文不走 i18n
- feat(ui): 顶栏安静化——工作区名固定、RTT 差网才显、＋ 与邻钮同材质
- feat(ui): 会话设置去折叠 + 底栏模型/权限/思考合并为一条摘要 chip
- feat(ui): composer 铃铛迁侧栏、删与底栏 chip 重复的独立齿轮入口
- feat(ui): 设置按作用域拆成「会话设置 / 通用设置」，模型·强度·权限折叠成紧凑列表
- feat(push): 加「发一条测试推送」，让推送链路可自证
- feat(ops): 可选日志窗口——常驻服务起停时自动开/关一个 tail 日志的终端窗口
- feat(hooks): 补上采纳缺口——首装向导询问 + 手机端一键开关 + 启动日志与镜像页提示
- feat(hooks): CLI hooks 桥——终端会话「回合结束/需要你」由轮询变即时信号
- feat(mirror): 消费 CLI 进程注册表自报态，替代终端形态猜测 + 补外部会话列表徽标
- feat(settings): 配置面板补 CLI 配置刷新入口（补齐 6580101 ⑦ 的落点偏差）
- feat(pwa): 主屏应用名 Claude → CCM
- feat(i18n): 英文界面全量覆盖（586 词条）+ 修复 t 遮蔽与顶层求值三类真 bug
- feat(pwa): 移动端体验八项修复
- feat: 九项功能 roadmap 全量落地 + review 修复（CodeMirror 编辑器/会话分叉/@ 引用/i18n 等）
- feat(ui): 顶部 pill 可查看工作区 git 改动（只读）
- feat(ui): 未读跳转加仿微信"以下为新消息"分割线
- feat(test): P0 E2E 双分片并行编排（4.3分钟→2.5分钟）
- feat(ui): 网关映射模型展示真实模型名而非档位别名
- feat(ui): 未读悬浮胶囊 + sync 补发防连响
- feat(diag): 诊断时间线新增 statusline 额度不可用原因 + 补齐 rebindDiagLogs 接线
- feat(ui): 设置面板加 GitHub 仓库外链入口

#### Fixes
- fix(mirror): 回合以本地命令输出告终被误判「终端驾驶中」——system 行漏认 + 切入锁加 tailEntrypoint 判据
- fix(ui): 后台任务面板——详情内联进任务卡片 + 头行整块可点折叠，删三角钮
- fix(ui): 迟到的 sessionId 要同步输入条——setInstances 补上漏掉的 syncComposerVisibility
- fix(ui): CLI 未吐 init 期间刷新/重连不再白屏——空首页判定加 live 豁免 + 恢复路径加 hasSessionId 闸
- fix(compose): 「当前任务运行中」提示去重——删常驻小字行，只留 placeholder
- fix(watchdog): 前台长跑工具被误告「模型无响应」——静默看护加在途工具豁免
- fix(ui): 审批不再阻断导航 + 「疑似中断」文案按事实判定，E2E 清零剩余 3 红
- fix(test): 修 6 个既有 E2E 红——折叠段/隐藏发送钮/缺失 mock 场景/漏收词条
- fix(setup): 无 TTY 下静默失败且先印假成功——加非交互参数并修入口守卫
- fix(resume): web 打开会话不再 SIGTERM CLI 后台任务——删除自动释放锁，改为明说打不开
- fix(agent): setModel 无条件下发打穿 F1——恢复差分并拆出 attemptedModel
- fix(mirror): 终端在跑却不显示只读镜像——注册表自报判据两处失效 + 重连丢锁
- fix(worktree): canonical settings 改回实时读 + 补隔离失效告警
- fix(mirror,scout): 续接文案回归 + scout 残留清理 + 超限错误不可重试
- fix(worktree): 隔离各 worktree 的网关配置，防主 checkout settings.local.json 污染
- fix(ui): 任务详情面板 progressHistory 清理缺口 + 接入 taskDetailState
- fix(agent): cacheToolOutput/redactBase64 遇循环引用会抛错或栈溢出
- fix(ui): unify web and CLI session status in drawer
- fix(ui): remove model icon from composer summary
- fix(security): resolvedEnv 白名单过滤，防覆盖 PORT/AUTH_TOKEN
- fix(fidelity): review findings — base64 安全红线 + truncated 前端接线
- fix(fidelity): 工具输出缓存原文 + task_progress 补 truncated
- fix(model-chain): 对齐 CLI 原生模型解析 + 刷缓存 + 删 inheritedMode
- fix(mirror): web-initiated sessions skip stale interrupted banner after refresh (qarunner UI)
- fix(test): 强制 LOG_TERMINAL=off，隔离机主桌面日志窗
- fix(test): spawnServer 孤儿子进程回收 + 测试认证空值防 .env 回填
- fix(test): metrics-endpoint 集成测试限速自伤致挂起
- fix(mirror): 杀掉 CLI 后续接排队不再干等 5 分钟
- fix(lifecycle): idle 中断文案标明「零 SDK 消息」判定
- fix(bg-tasks): 稳定后台任务横幅——生命周期 TTL + 进度摘要 + 展示粘性
- fix(statusline): ctx 窗口只认运行时真值，删掉按模型名猜的静态映射
- fix(gate): 补门禁自身的扫描面与规则漏洞
- fix(backend): 防线失效四条 + 状态机与同步盲区七条
- fix(frontend): 审批点击劫持、通知隐私旁路、事件派发中断等七条
- fix(mirror): 服务重启腰斩的 web 回合不再误显「终端会话运行中」
- fix: 全量审查确认的 statusline/会话/worktree/推送等多面真 bug
- fix(ui): 模型磁贴/发送 pin 真实 wire；ultracode 改 Settings 会话 flag
- fix(ui): 模型列表与发送走 CLI 透传，doctor 提示 model/DEFAULT 冲突
- fix(ui): 去掉显示密度/双 ctx/纠偏 placeholder，精简会话设置
- fix(auth): 反代 loopback 不再跳过设备审批；catchUp 并行读
- fix(ui): 发送 outbox 耐久化 + 在线 timeout 自动重试
- fix(agent): interrupt settle 槽防迟到 result 假 idle
- fix(ui): @ 文件搜索候选上限 20 → 50
- fix(ui): @ 文件候选改为与 / 同款纵向浮层列表
- fix(ui): 打 @ 无反应——空 query 也返回文件候选，对齐 CLI
- fix(ui): 附件缩略图改 data URL，避开 CSP 对 blob: 的拦截
- fix(ops): 关日志 Terminal 窗口先 Ctrl-C+kill+exit，避免系统确认框卡死
- fix(ui): 会话设置「模型」折叠头显示滞后于新选择，误停在上一轮旧模型
- fix(ui): 待批设备卡片盖住顶栏，有请求时侧栏/首页/日志全点不到
- fix(ui): server 重启不再误报「停止操作未能正常结束」
- fix(push): SW 迁到站点根，修复推送订阅静默挂死
- fix(ui): 推送状态行在真机上永远空白——齿轮按钮不走 app.js 的 open 包装
- fix(ui): 未订阅推送时说明「推送带内容预览」开关是空转的
- fix(push): 推送订阅状态可见化 + 堵掉两条静默失败路径
- fix(hooks): UI 装/卸 hooks 时在服务端日志留痕
- fix(ui): 终端会话推送开关移到配置面板通知组；重读 CLI 配置补排版与成功反馈
- fix(diag): 心跳埋点独立限额，防 catchup/tick 挤掉状态转换记录
- fix(agent): 中断成功路径补结算兜底，修 busy 永挂无解
- fix(sidebar): 会话列表恢复无条件 revalidate，修复改名/截断变化刷不出来
- fix: 全仓库审查 28 项修复（指纹/git冲突识别/竞态/资源泄漏等）
- fix(agent): 空闲看门狗改优先中断而非强杀，对齐 CLI 终端等价性
- fix(statusline): 修正 sonnet-5/opus-4-6+ 等当前代模型上下文窗口误判 200k
- fix(session): 空闲回收竞态导致切入会话历史空白
- fix(ui): 客户端日志上翻阅读时不再被新条目拽回底部
- fix(ui): scrollBottom 的 force 请求会被排队中的非强制 rAF 早退吞掉
- fix(sync): 切回会话/断线重连后离开期间的新内容强制落底
- fix(sync): broadcast 权威态兜底清空丢终止事件后卡死的本地 busy
- fix(effort): resume 旧会话思考强度兜底改读 CLI 真实默认档

#### Other
- chore: gitignore 加 .qoder/（IDE 本地配置挡住发版预检）
- test(e2e): 补历史 API Error 差异化渲染的前端覆盖
- ci: 拆开 unit/integration 跑法修 force-exit 腰斩单测 + Node 20→24
- test(bg-task): 补折叠热区键盘路径覆盖——Enter/Space 生效 + 「停止」的 Enter 不连带折叠
- test(security): 补 filterSafeResolvedEnv 回归测试
- refactor(server): 删除死函数 inheritedMode
- docs(ui): 修正抽屉重构后过期的函数名注释引用
- docs: worktree 检出位改为仓库外平级目录
- chore(test): 按行为域拆出四个测试文件 + i18n 孤儿 key 清理
- docs: 展示契约（模型/effort/statusline）+ 可执行锚点
- perf: dedup 原地写、history LRU、唯一 tmp、有界缓存
- docs(deployment): PWA 图标须对匿名可达，否则 Android 装成快捷方式
- docs(ui): 「终端会话推送」补一句边界说明，澄清它不是推送总闸
- refactor(env): sdkChildEnv 抽到 src/shared，统一 ccm 派生子进程的 env 漏斗
- refactor(server): 抽出 session:switch/fork 的打开聚焦收尾，消除 13 组逐行重复
- docs(readme): hero 图改引用 gh-pages assets 绝对 URL

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.3.0...v1.4.0


</details>

## v1.3.0 — 2026-07-21

## 概览

自 2026-07-07 发布 `v1.2.1` 以来，`dev` 分支在约两周时间内（7 月 8 日至 7 月 20 日）积累了 231 个提交。内容大致分三块：约三分之一是新增能力（65 个 `feat`），接近一半是修复与加固（107 个 `fix`），其余是文档、内部重构、测试基建等不直接影响使用体验的工作。

这次更新的主线是把"手机和电脑上的终端谁在真正驱动这个会话"这件事重新做扎实——包括只读镜像的稳定性、消息排队与草稿保护、审批与设备信任、通知节流，以及一整套面向自托管使用者的状态可观测性面板；同时做了一轮系统性的移动端 UI/UX 审查修复和一轮安全加固审查。

## 新增功能

#### 1. Web 与终端 CLI 的同步机制全面加固（本次更新的核心）

- **驾驶状态判断更准**：过去靠磁盘多久没变化判断终端是否还在跑，长任务无输出时会被误判为"已结束"；现在直接读消息链末尾形态判断，解决了"看起来没在跑、其实还在跑"的问题，并新增三种驾驶状态提示和"立即同步"按钮。
- **接管更安全**：终端仍在处理时从手机接管，现在会先排队等这一轮真正结束再发送，避免两边同时写入同一会话导致分叉。
- **只读镜像稳定性**：长任务期间不再被提前误判解锁；重连、切会话、终端里跑本地 `/config` 等场景不再误锁/误解锁；去掉了不准确的倒计时提示。
- **续接体验更完整**：从手机续接原生终端会话会正确带上该会话最后使用的模型和权限模式。
- **支持 git worktree 会话**：终端里 `cd` 进 worktree 再 `/resume`，手机端现在也能看到并续接。
- **诊断时间线**：交互日志抽屉新增"诊断"标签页，记录镜像/排队/停止/控制历史状态变化，可事后回放。

#### 2. 消息发送、排队与草稿保护
第二条消息显示"排队中"并可撤回重编辑；弱网重复点发送不会重复发送；切会话/切模型/切思考强度不再清空未发送草稿；用户主动停止现在独立于"完成"/"出错"呈现。

#### 3. 审批与设备信任
- 批准前核对操作指纹防篡改；审批加超时、服务重启后不再采信过期请求；新增审批与安全事件持久化留痕。
- 询问弹窗新增"跳过"选项，支持多选和自由文本作答。
- 拒绝设备现在对称断开连接；修复 macOS 文件监听偶发失灵导致审批广播丢失的问题。
- 新会话默认权限档读取本机 CLI 实际配置；补上 SDK 新增的 "auto" 权限档。

#### 4. 通知与"等我"提醒
推送内容最小化（不带命令/问题原文）；同会话同类通知短时间内节流；新增跨会话"等我"聚合入口（按等待时长排序）；新增任务完成提示音/震动；新增 ntfy 作为不依赖第三方 SDK 的推送通道。

#### 5. 状态可观测性：诊断、面板与状态栏
新增带鉴权的运行时指标端点；服务状态面板"判定化"——不再堆裸计数字，只在真正值得关注时升级为带时效窗告警；状态栏对齐终端 CLI 呈现（上下文总量/git 分支/token 格式），修复上下文使用率显示放大 5 倍、偶发 150%/-5% 异常值的问题；客户端日志持久化+一键导出+前端报错上报；服务端日志加时间戳前缀+新增轮转脚本。

#### 6. 子 agent 与后台任务可见性
子 agent 输出单独折叠展示；后台任务支持点击停止；Task 清单对齐终端呈现样式。

#### 7. 附件、图片与文件预览
支持剪贴板直接粘贴图片、发送前预览；历史附件可点击查看原图（在线/缓冲回放/服务重启后三种场景均支持）；工具卡片 base64 自动脱敏、JSON 高亮；新增项目文件只读浏览。

#### 8. 会话与历史管理
会话删除做成两级（移除列表 / 二次确认彻底删除）；会话列表加载改走 SDK 快速路径；thinking 内容可折叠回显；子 agent 消息正确挂靠在发起消息下。

#### 9. 界面布局与视觉
首页拆分为"最近工作区"入口与独立新建会话页；模型/权限/思考强度选择器合并进输入框底栏；长指令气泡默认折叠；原生确认弹窗全部替换为项目自己风格的底部面板；PWA 图标重新设计（暖砖橙 CLI 提示符风格）。

#### 10. 性能
切会话时几项前置检查改并行执行；长会话历史改分块渲染；诊断时间线补充端到端耗时记录。

## 修复与改进

- **安全加固**：登录限速（指数退避+阈值锁定）+ 修正"信任来源 IP"判断；文件上传/预览/浏览路径的多处 symlink 跟随与路径穿越修复；日志脱敏规则扩展；修复绕过工作目录白名单的路由漏洞和并发续接"双开"问题；运维脚本纵深防御补充。
- **多会话切换状态串扰修复**：迟到的异步确认写错会话视图、进度/审批卡片残留或误撤、已回答问题重复弹出、"需要你"列表重复项、正在使用的会话被误删、出错时前端卡在"处理中"等一批高频操作下的可靠性问题。
- **Windows 兼容性**：审计后修复 4 处从未被测试覆盖的平台 bug（`which`→跨平台可执行文件查找、statusline 桥接脚本硬编码 `/bin/sh`、工作目录配置只认 `/` 开头路径、状态栏项目名截取不识别 Windows 路径）。这几处修复尚未在真实 Windows 环境验证过。
- **移动端 UI/UX 系统性打磨**：颜色对比度、发送按钮状态区分、代码块复制按钮遮挡、审批面板误触、Plan 内容 Markdown 渲染、焦点管理等一批界面细节修复。
- **其它**：移除"服务自上次连接后已重启"提醒（误报多、参考价值低）；侧栏重复的额度入口合并。

## 内部性工作（不逐条列出）

三份内部设计文档（PRD/HLD/LLD）的多轮评审记录、工程门禁（ESLint/模块边界守卫/事件契约校验）、仓库目录重构、宣传物料生成与后续下线清理、测试基建修复等，与最终使用体验无直接关系，未在上面详细展开。

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.2.1...v1.3.0

## v1.2.1 — 2026-07-07

## Changes

- Reworked project documentation to remove AI-generated tone and make wording more direct.
- Updated the bilingual README, capabilities docs, design/deployment/interface docs, docs landing page, specs notes, SECURITY.md, and CLAUDE.md.
- Bumped package version to 1.2.1.

## Validation

- npm run check
- npm test
- git diff --check

## v1.2.0 — 2026-07-07

## What's Changed
* chore: 许可证 MIT → AGPL-3.0-only（含 Section 7 附加条款） by @Ike-li in https://github.com/Ike-li/claude-chat-mobile/pull/3
* fix(license): LICENSE 改为纯 AGPL-3.0 官方全文以修复 GitHub 识别 by @Ike-li in https://github.com/Ike-li/claude-chat-mobile/pull/4
* feat(landing): bilingual static landing page for GitHub Pages by @Ike-li in https://github.com/Ike-li/claude-chat-mobile/pull/5
* docs(readme): link to the landing page (GitHub Pages) by @Ike-li in https://github.com/Ike-li/claude-chat-mobile/pull/6
* ci(pages): 发布改用 GitHub Actions 部署 + preview:landing 脚本 by @Ike-li in https://github.com/Ike-li/claude-chat-mobile/pull/7
* [codex] test P0 auth failure UI by @Ike-li in https://github.com/Ike-li/claude-chat-mobile/pull/8


**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.1.3...v1.2.0

## v1.1.3 — 2026-07-02

Changes since v1.1.2.

#### Fixes
- fix(scripts): release.sh 用 trap 还原 bump + 本地解析仓库名

#### Other
- chore: 加 scripts/release.sh 一键发版脚本

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.1.2...v1.1.3

## v1.1.2 — 2026-07-02

Patch release — test-suite reliability. No product changes vs v1.1.1.

#### Fixes
- **`npm test` is reliable again.** A test bug in `server.test.mjs` let the `dev:restart` test actually restart (and kill) the throwaway test server — the owner's `.env` `DEV_MODE=1` leaked into the spawned server, so the restart fired, killed the shared server, and cascaded into failures plus a hung runner. The test now pins `DEV_MODE=0`.
- Integration tests that need a real `claude` agent turn (`claude-lifecycle`, `session-switch`, `websocket-events`) are now **opt-in** — skipped by default and in CI, run only with `RUN_CLAUDE_INTEGRATION=1`. They are slow, token-spending, and inherently flaky, so they no longer break the default run.
- `npm test` / `npm run test:integration` now use `--test-force-exit` so in-process integration servers can't hang the runner.

Default `npm test` is now **436/436 green and exits cleanly** (unit + the reliable integration tests: server, auth, upload).

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.1.1...v1.1.2

## v1.1.1 — 2026-07-02

Patch release — CI fix only. No product changes vs v1.1.0.

#### Fixes
- Integration tests under `test/integration/` now **skip in CI** (matching `server.test.mjs`) instead of failing. They spawn a real server, and CI has no `claude` CLI, so `server.js` preflight would exit — now the whole suite self-skips when `process.env.CI` is set. `test:unit` and the shipped product are byte-identical to v1.1.0.

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.1.0...v1.1.1

## v1.1.0 — 2026-07-02

First feature release since v1.0.0 (25 commits). Highlights: background-task push notifications, a full QA / integration test suite, workspace hot-reload, and a developer restart mode.

#### Features
- **Web push for background tasks** — Workflow / background Agent / background Bash completions notify your phone
- **Background task progress banner** with live `task_progress` refresh
- **Persist permission mode & thinking effort** across resume (`sessions.json`), restored on reconnect
- **Hot-reload `workdirs.json`** + per-workspace session limits (no restart needed)
- **Developer mode** — restart the standing server straight from the web UI
- **Richer activity status** — Shell / Workflow / subagent visibility; status line shows the current subtask (Agent description)
- **Status line metrics** — cumulative cache reuse + cache-TTL invalidation countdown
- **Per-block copy buttons** on code blocks, always visible
- Workspace status legend; short session IDs; real model ID in logs; permission-mode chip; landing-page help entry

#### Fixes
- Mobile session fixes: full history echo + memory cap / keyboard-inset gap / cross-workspace log residue
- Attachment picker bottom-half white-screen regression (E17)
- `AskUserQuestion` / `ExitPlanMode` no longer look frozen after you answer
- Double-counted cumulative `cache_read`; empty model grid when the models event arrives late
- 8 code-review findings (notifications / state machine / latch / hot-reload)
- Split runtime vs dev dependencies — skip the unused chrome-headless-shell download

#### Internal & Docs
- Full QA infrastructure + integration test suite (`test/integration/`)
- Adopted a **`master` (stable) + `dev` (development)** branch model; CI now runs on `dev` too
- Moved `server.test.mjs` into `test/integration/` so `test:unit` stays pure-logic / zero-token
- Docs: branch & release model (design.md §7), deploy plist templates, README use-cases section, quick-start tweaks

**Full Changelog**: https://github.com/Ike-li/claude-chat-mobile/compare/v1.0.0...v1.1.0

## v1.0.0 — 2026-06-28

**Use your real local `claude` CLI from your phone** — same agent, `CLAUDE.md`, MCP servers, skills, hooks, and logged-in session you use at your desk. The goal is *terminal equivalence*: typing to claude on your phone behaves exactly like typing at your computer — edit code, run commands, resume a conversation — except now from bed.

## Highlights
- Drives your **local** CLI via the Claude Agent SDK — no bundled Claude, **no extra API key** (reuses your existing login)
- Streaming replies, tool-call cards, **dangerous actions bounced to your phone for approval**
- Five permission modes, per-message model switching, multi-repo / multi-session tabs
- File & image upload, Web Push, a web-native status line
- **Self-hosted, locked by default** — LAN / temporary tunnel / fixed production (Cloudflare Access 2FA)

## Get started
See the [Quick Start](https://github.com/Ike-li/claude-chat-mobile#quick-start). **Read the [Security Model](https://github.com/Ike-li/claude-chat-mobile#security-model) before exposing it to the public internet** — at its core this is a remotely reachable code-execution channel into your shell.

Personal project, provided as-is. macOS / Linux, Node ≥ 20.
