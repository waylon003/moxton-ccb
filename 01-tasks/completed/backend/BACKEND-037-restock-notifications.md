# BACKEND-037 缺货补货通知后端扩展

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 2
**QA_LEVEL:** full
**角色:** backend-dev
**日期:** 2026-12-03

计划：`docs/superpowers/plans/2026-12-03-restock-notifications.md`；旧契约 `02-api/arrival-notifications.md`。

## 工作区与边界

源仓E:\moxton-lotapi，HEAD e183fde14b67d6eb705a8fff3b8558cd33bc9b96，18项既有客服/通知改动及已开启本地worker须保留。执行目录由父会话准备为 `E:\moxton-ccb\runtime\worktrees\restock-backend-037`，使用源仓完整文件基线覆盖；唯一后端开发写入者。独立node_modules，不能junction原仓Prisma Client；不改正式源仓或本地moxton_local，不真实发信。你不是唯一参与者，不回退他人修改、不派下级、不改任务状态/其他仓库/全局配置。

允许：`src/services/arrival/`、`src/routes/arrival-notifications.ts`、`src/services/EmailService.ts`、必要商品读写/库存处理、`prisma/schema.prisma`与本轮新migration、对应定向tests。禁止无关重构。schema与新增迁移文件在本任务授权内；只可在父会话指定专用空schema执行验证，源库集成由父会话处理。

2026-12-03范围补充：允许 `src/models/PreorderDiscountLead.ts` 及原有定向测试，仅处理RESTOCK-only lead后来通过有效旧完整预约入口主动订阅PREORDER的兼容分支，将launchSubscribed设true；原资料、问卷、优惠码及不重复发码保持。LAUNCH轻量入口复用分支须同样正确，不扩大无关逻辑。

## 交付

先读取角色 `.codex/agents/backend-dev.toml`、工作区AGENTS、工作流和本计划。设计最小正确方案并尽快写证据 `05-verification/BACKEND-037/attempt-1/contract-ready.md`：LAUNCH/RESTOCK可选请求字段、列表/预览/创建/批次字段、产品公开通知资格和稳定轮次/回执键（避免前端猜轮次）。主会话冻结后前端并行接入。可由现有lead继续承载优惠码，但须真实区分补货订阅轮次，不能只删除商品唯一批次约束而每次全名单重发。旧API缺kind时默认LAUNCH，旧批次/lead/优惠码保持。

ONLINE上架stock<=0自动具备补货订阅资格，不依赖PREORDER的arrival.enabled；补货stock>0可发送且恢复购买；下架/删除/询价不接收。RESTOCK只通知本轮主动订阅者，不能把全部旧预售lead当成补货名单。最终按用户追加：补货订阅及邮件均不发优惠码，LAUNCH/原预约保留15%永久码一次领取；全局退订不被重复订阅覆盖。

批次并发/快照、后续补货再订阅、人工确认、worker处理、FAILED重试及UNKNOWN不盲重发必须正确。正式库新迁移暂不执行；本地worker当前开着，所以只在隔离工作区开发、用邮件替身验证。

验证：定向API/服务测试（含真实HTTP）、完整tsc/build、Prisma validate；专用空库迁移及两轮/并发验证。QA_LEVEL=full，完成后父会话派聚焦独立QA。交付准确命令退出码、文件/差异、契约、迁移资产及未覆盖项，不自行提交推送。证据 `E:\moxton-ccb\05-verification\BACKEND-037\attempt-1`。

2026-12-03：开发完成，64项定向、完整构建/类型/Prisma validate、真实MySQL/HTTP和schema一致性通过。交付manifest确认相对177文件快照9改4增、其他168项保持。进入waiting_qa，父会话派独立后端QA聚焦持久化/并发/权限/退订和旧数据保留，不重复前端界面验收。旧源仓及本地worker仍未改。

2026-12-03：新的backend-qa上下文已接手准确manifest工作区，进入qa。仅专用库及替身；前端开发并行，不以其UI检查冒充后端风险验收。

2026-12-03：独立QA PASS，3项真实MySQL/HTTP综合及额外57请求（无5xx），完整类型/validate/schema diff通过；报告 `05-verification/BACKEND-037/attempt-1/qa/result.json` validator valid=true（主会话重新执行退出0），进入qa_passed。待主会话本地数据库备份、迁移、准确差异同步和集成复核，不能只凭隔离PASS完成。

2026-12-03：attempt1已同步日常源仓13项、执行本地新迁移/登记/生成Client，26张原表原列内容指纹保持；API已恢复exec54035，监听26924、父41272待核对。两个前端+3036专用SQL替身两轮联调通过（0页面/水合错误），原优惠码一次发放仍是旧口径。随后用户明确追加补货无优惠码及两类固定模板预览，进入attempt2：只在原隔离worktree修改EmailService/ArrivalService及定向测试，必要补旧领券兼容，不能重做schema。补货订阅不触发优惠码邮件、补货HTML/text无折扣码/折扣/期限，开售模板保持；内部lead字段兼容可保留但不能在补货界面/邮件露出。先以现有已集成源码为attempt2基线并保存快照；新证据 `05-verification/BACKEND-037/attempt-2/`。完成后聚焦独立复核只核新增模板/副作用，不重跑完整轮次验收。主会话同步源仓并恢复，不真发信。

2026-12-03：attempt2开发交付完成，7改0增，181项合成基线其余174项保持，schema/migration不变。补货新lead为NOT_REQUESTED且不发码；后来主动有效LAUNCH原子取得一次沿用原码的发送资格。追加允许PreorderDiscount controller的一行409保护，模型shared where排除仅补货记录，防优惠码页面混入与手动误重发。53项定向、1项新增真实SQL/HTTP、完整build/type均退出0；旧LAUNCH与优惠码四份输出哈希保持。经waiting_qa进入qa，原独立backend-qa聚焦上述追加范围，继承attempt1未改风险证据，不重做整轮迁移。主会话7项源仓before与验收after预检通过，日常health200/5商品/队列0；3036旧服务已来源核对后停，cross合成fixture精确清理，其余商品保持。最终仍待QA及源仓精准同步、两轮0优惠码联调。

2026-12-03：attempt2独立33次真实SQL/HTTP验证PASS、无5xx，validator由主会话重新执行退出0/valid=true，进入qa_passed。已来源核对后短停日常API，按manifest精准同步7项，无新迁移；源仓完整tsc退出0，API按原worker=true/cleanup=false恢复session33812，监听35044、父14572（恢复须核对来源）。最终后端14项交付与验收worktree一致，原177文件中10改、167保持、4增。两轮真实专用SQL+日常前端联调0优惠码/2通知且批次已完成，原5商品、26原表内容及日常队列0保持。截图复核发现后台名单行未随批次轮询完成自动刷新，已交ADMIN-FE-036补局部修正；后端无新阻断，待这一集成收尾后统一completed。

2026-12-03最终：后台关联刷新修正已验证，两轮真实专用SQL+9527/3666联调退出0，0优惠码/2补货通知，批次和对应客户行自动显示已完成/已接受，页面及水合异常0。3036服务已来源核对停止，本轮合成商品、名单、批次及用户精确清理，日常health200/5商品/队列0与26原表内容复核通过。API及优惠码合同、本地指南同步，主会话差异/哈希/日志/截图复核完成，进入completed并归档。交付摘要05-verification/BACKEND-037/summary.md，跨仓05-verification/CROSS-RESTOCK/20261203/summary.md。未运行全量测试、真实邮件/支付、生产迁移、提交推送或部署；本地既有两封测试投递不重发。
