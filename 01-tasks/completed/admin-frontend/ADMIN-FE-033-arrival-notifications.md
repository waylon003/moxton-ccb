# Tech-Spec: 商品通知配置与旧新名单发送管理

**任务ID:** ADMIN-FE-033
**创建时间:** 2026-12-02
**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 2
**角色:** admin-fe-dev
**项目:** moxton-lotadmin
**优先级:** P0
**QA_LEVEL:** full

- 工作区：`E:\moxton-ccb\runtime\worktrees\arrival-admin-033`；分支 `codex/arrival-admin-033`。
- Git基线：`5b721d988f204f1f119a394bb3856010f1962076`；同时包含原仓18项既有未提交文件，逐项哈希已复核，见 `runtime/arrival-round-20261202/snapshots/` 对应manifest，不得把HEAD当成全部基线。
- 角色文件：`E:\moxton-ccb\.codex\agents\admin-fe-dev.toml`。
- 允许范围：`src/views/product/`、`src/views/preorder-discount/`、`src/service/api/product.ts`、`src/service/api/preorder-discount.ts`、新增arrival API service、必要商品/名单types、`src/locales/langs/en-us.ts`和`zh-cn.ts`、`tests/e2e/arrival-notifications.spec.ts`。尽量复用现有路由，不重做客服。
- 当前验收证据：`E:\moxton-ccb\05-verification\ADMIN-FE-033\attempt-2`；开发及历史证据保留attempt-1。

允许范围补充：`src/typings/app.d.ts` 的本任务 `page.arrival` 国际化schema，仅追加对应类型，保留既有客服字段；与双语文案同步。

允许范围补充：`src/typings/api.d.ts` 中预约lead的姓名/电话可空类型，与后端实际字段兼容，保留其他API声明。

## 执行上下文

- 必读目标worktree根AGENTS.md、`E:\moxton-ccb\03-guides\codex-desktop-workflow.md`、本任务角色文件、设计与API合同。
- 设计：`E:\moxton-ccb\docs\superpowers\specs\2026-12-02-arrival-notifications-design.md`。
- 合同：`E:\moxton-ccb\02-api\arrival-notifications.md`；原预约：`02-api/preorder-discounts.md`。
- 每仓仅一名开发写入者；你不是唯一在代码库工作的人，不得回退他人修改。原仓、其他worktree、其他任务和全局配置均不属于允许范围。
- 不再派下级代理，不改正式任务状态，不自行提交推送部署。新增迁移文件在授权内，不对已有数据库执行迁移。
- 只运行定向测试和必要类型/lint/构建；禁止全量测试套件。测试只用合成身份和邮件替身；禁止真实邮件/客户数据/生产访问。允许专用新建空测试数据库，不得用moxton_local。
- 交付包括task_id、attempt、工作区、变更文件、命令与退出码、自测证据、失败限制、跨仓影响及下次入口。报告写本任务证据目录 `dev-report.md`，最终只返回简短摘要。

## 前置依赖

BACKEND-035核心接口与 `contract-ready.md`；父会话明确派遣后才执行。

已满足：后端34项定向HTTP/预约测试与完整tsc通过，v0.1合同冻结。使用独立端口9533，不复用原仓9527；自动化测试使用mock或3035合成服务，禁止调用生产写入。

## 实施与验收

1. 商品编辑新增metadata.arrival开关、预计说明、准确时间；保存及重置不丢其他metadata，时间有明确时区提示。
2. 商品列表增加通知入口，进入现有预约页通知标签并自动选择商品；原预约详情、问卷、重发功能继续存在。
3. 依合同实现统一名单、来源/状态/商品筛选、可空联系方式展示、旧新计数、预览与人工确认发送；默认不把PREORDER切换ONLINE，不驱动真实邮件。
4. 批次创建/轮询/重试，UNKNOWN明确提示结果待确认，不作为普通FAILED重发。轮询在离开页面后停止，后台关闭不取消后端批次。
5. 中英文、空态、加载、提交禁用、401/403及网络失败。测试用mock API或本地合成服务，不能写生产。
6. `pnpm exec playwright test tests/e2e/arrival-notifications.spec.ts`、`pnpm typecheck`、变更文件 `pnpm exec eslint ... --no-fix`、`pnpm build:test`和差异检查；截图记录桌面及窄屏。保留依赖junction，禁止全仓自动修复。

## 当前进度

主会话已建立隔离基线；开发与验证结果由主会话根据worker报告补充。

2026-12-02 开发完成，worker最终收尾因子代理服务403额度不足中断。主会话接管后复现并修复通知开关缺少ARIA禁用状态，12项定向浏览器、typecheck、lint无error、build:test及真实3035联调通过；PREORDER切ONLINE后名单与metadata保留，原资料和tracked测试产物已按快照恢复。详细报告 `05-verification/ADMIN-FE-033/attempt-1/dev-report.md`。

状态为waiting_qa：后台独立验收未执行，不能以主会话自测或其他仓PASS替代。源仓未集成，9533为隔离预览；下次先读取本任务报告和 `runtime/arrival-round-20261202/reviews/admin/review.patch`，恢复独立QA后完成最终跨仓复核及集成。

用户要求重新派遣，现以attempt2恢复独立QA；业务代码未变，13项差异哈希已复核一致。开发证据保留attempt-1，新独立结果及复核证据写 `05-verification/ADMIN-FE-033/attempt-2/`。后台9533、合成API3035和专用空库3307当前仍监听，使用原合成身份与邮件替身；不重做后端/商城已通过的验收，也不重发两封真实测试邮件。

attempt2独立QA PASS，结果校验器 `valid=true`。真实配置保存/UTC/metadata、PREORDER切ONLINE保留名单并发送到替身、权限/错误恢复、中英文、通知区窄屏、轮询与FAILED/UNKNOWN规则通过。跨仓37项源码哈希与已验证版本一致，最终复核无新增阻断，见attempt-2/review.md及cross-review.md。保留全局页头长用户名在390px超宽的既有非阻断问题，原预约页同样复现；不归因于本轮通知代码。

任务保持qa_passed：代码仍在隔离worktree，尚未集成正式源仓、迁移原库或部署。后续按准确基线与数据库准备情况执行集成，不重新开发或重复已完成验收。

## 2026-12-03 本地集成完成

用户明确授权同步后，13项验收差异已接入E:\moxton-lotadmin，日常9527直接使用新配置界面。类型检查通过，真实商品编辑保存开关、预计说明、准确时间，UTC、10项规格及富文本/metadata保留；临时商品已删除。三份validator仍valid=true，主会话完成差异和本地联调复核，任务completed。入口「商品管理→编辑→到货通知」，使用预售预约模式并保持上架。记录 `05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md`；未重复派QA、发信或推送部署。
