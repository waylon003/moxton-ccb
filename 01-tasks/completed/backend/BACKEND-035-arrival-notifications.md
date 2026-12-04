# Tech-Spec: 到货通知、旧预约承接与持久化邮件批次

**任务ID:** BACKEND-035
**创建时间:** 2026-12-02
**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 2
**角色:** backend-dev
**项目:** moxton-lotapi
**优先级:** P0
**QA_LEVEL:** full

- 工作区：`E:\moxton-ccb\runtime\worktrees\arrival-backend-035`；分支 `codex/arrival-backend-035`。
- Git基线：`e183fde14b67d6eb705a8fff3b8558cd33bc9b96`；同时包含原仓11项既有未提交文件，逐项哈希已复核，见 `runtime/arrival-round-20261202/snapshots/` 对应manifest，不得把HEAD当成全部基线。
- 角色文件：`E:\moxton-ccb\.codex\agents\backend-dev.toml`。
- 允许范围：`prisma/schema.prisma`、本轮新增迁移目录、`src/services/arrival/`、`src/routes/arrival-notifications.ts`、`src/routes/index.ts`、`src/app.ts`、`src/config/index.ts`、`src/models/PreorderDiscountLead.ts`、`src/controllers/Product.ts`、`src/services/EmailService.ts`、商品metadata校验及实际受可空字段影响的调用者、`tests/api/arrival-notifications.spec.ts`及必要已有预约测试。依赖文件仅确有需要时修改，不新增消息队列。
- 证据：`E:\moxton-ccb\05-verification\BACKEND-035\attempt-1`。

## 执行上下文

- 必读目标worktree根AGENTS.md、`E:\moxton-ccb\03-guides\codex-desktop-workflow.md`、本任务角色文件、设计与API合同。
- 设计：`E:\moxton-ccb\docs\superpowers\specs\2026-12-02-arrival-notifications-design.md`。
- 合同：`E:\moxton-ccb\02-api\arrival-notifications.md`；原预约：`02-api/preorder-discounts.md`。
- 每仓仅一名开发写入者；你不是唯一在代码库工作的人，不得回退他人修改。原仓、其他worktree、其他任务和全局配置均不属于允许范围。
- 不再派下级代理，不改正式任务状态，不自行提交推送部署。新增迁移文件在授权内，不对已有数据库执行迁移。
- 只运行定向测试和必要类型/lint/构建；禁止全量测试套件。测试只用合成身份和邮件替身；禁止真实邮件/客户数据/生产访问。允许专用新建空测试数据库，不得用moxton_local。
- 交付包括task_id、attempt、工作区、变更文件、命令与退出码、自测证据、失败限制、跨仓影响及下次入口。报告写本任务证据目录 `dev-report.md`，最终只返回简短摘要。

## 实施与验收

1. 独立安装node_modules，避免Prisma生成覆盖原仓；包清单已带客服变更。可以使用现有npm缓存；不要将原仓node_modules整体junction后运行prisma generate。代码基线已由主会话保存，无需重新快照。
2. 严格按合同提供所有公开/admin接口及商品配置。明确旧lead默认LEGACY，新轻量SUBSCRIPTION；原姓名/电话允许为空，旧完整claim入参继续校验，已存在lead不改资料及原码，返回不泄露邮箱历史。
3. 邮箱级全局退订、不可伪造长期token、GET无副作用；商品配置合并保留原metadata，所有后台操作服务端admin/operator门禁，公开订阅限流。
4. 持久化唯一首次开售批次与收件项、原子领取及租期，稳定provider幂等键，结果不明不盲重发。默认worker关闭；模板复用版式并加主图、原码、商品链接和退订。可注入db/mail/clock进行HTTP与失败测试。
5. 先完成接口和关键测试，把 `contract-ready.md` 写到证据目录并通知父会话，以便两前端接入；发现合同必须调整先发建议，不私自改文档中心API。
6. 自测覆盖新旧/重复/并发、跨商品、退订、模板转义、403、未可购买、重复批次、FAILED重试、崩溃及租期恢复、UNKNOWN。测试文件固定 `tests/api/arrival-notifications.spec.ts`。
7. 命令：`npm test -- tests/api/arrival-notifications.spec.ts tests/api/preorder-discount.spec.ts`、`npx tsc -p tsconfig.json --noEmit --pretty false`、`npm run build`、`npx prisma validate`、`git diff --check`。环境变量使用占位测试值，禁止真实连接或发信。测试要有真实HTTP契约证据；数据库迁移可用专用空schema验证，必要时请求父会话准备该schema。

## 当前进度

主会话已建立隔离基线；开发与验证结果由主会话根据worker报告补充。

2026-12-02 开发交付：41项定向测试、完整tsc/build、Prisma validate通过；专用空schema增量迁移和真实并发/恢复验证通过。完整报告见 `05-verification/BACKEND-035/attempt-1/dev-report.md`；3035运行最终构建的合成邮件替身服务。等待独立QA，不以开发自测冒充QA PASS。

独立QA attempt1为FAIL：合法199字符邮箱超过数据库191字符字段，返回500；证据和审查保留attempt-1。attempt2修复新订阅验证上限为191且返回400，补回归；同时修正无候选名单的预览提示，并将到货邮件产品图宽度约240px。新报告与QA结果放 `05-verification/BACKEND-035/attempt-2/`；既有迁移/并发证据可引用原始文件，新变更需定向复核。

attempt2开发完成：41项定向测试、tsc/build通过；真实MySQL HTTP验证191成功、192/199返回400，零候选预览禁发，原优惠码HTML未变。父会话已重启3035为attempt2构建，进入独立复核。

独立QA attempt2 PASS，`05-verification/BACKEND-035/attempt-2/result.json` validator `valid=true`。父会话授权真实邮件测试2封，provider报告2/2 delivered，精确凭据/ID保持private。任务保留qa_passed，尚未集成正式源仓或执行原库迁移；整体待后台独立QA完成后再集成，不标completed。

## 2026-12-03 本地集成完成

用户明确授权「同步吧」后，12项验收差异已同步E:\moxton-lotapi。本地moxton_local备份后执行本轮迁移并登记，原22张业务表原数据保持，24条旧预约标记LEGACY。完整构建及44项定向测试通过，真实3033与9527/3666联调通过；密钥在本地私有配置，worker关闭。原独立QA及validator继续有效，主会话完成准确差异、数据保留和接口文档复核，任务completed。完整记录 `05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md`；未发信、提交推送部署或运行全量测试。
