# 商品到货通知开发计划

2026-12-03交付更新：三仓独立验收完成后，用户另行明确授权同步，现已接入日常源仓及moxton_local，BACKEND-035、ADMIN-FE-033、SHOP-FE-024均completed。日常后台9527可配置通知与开售时间，商城3666显示倒计时；保留今天模拟商品改动。完整证据 `05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md`，下文为原实施与验收阶段计划，未推送部署或真实发信。

> 执行方式：用户已认可开发思路并明确要求编写计划、派遣worker，按当前桌面工作流连续执行。主会话维护任务，worker仅改所属隔离worktree；独立QA按本轮full级别执行。

**目标：**打通商品倒计时、邮箱订阅、旧新名单统一、永久优惠码、后台到货邮件及退订。

**架构：**复用商品metadata和预约lead；后端持久化发送批次并调用现有邮件服务，两个前端消费同一合同。商城和后台在后端合同及核心自测通过后并行接入。

**技术栈：**现有Koa/TypeScript/Prisma/MySQL/Resend，Nuxt/Vue/Pinia和SoybeanAdmin/Naive UI。

**设计规格：**[设计](../specs/2026-12-02-arrival-notifications-design.md)。**API合同：**[到货通知API](../../../02-api/arrival-notifications.md)。

2026-12-02 执行结果：三仓开发及独立QA全部通过（后端attempt2、商城attempt1、后台attempt2），validator均valid=true；跨仓37项准确源码复核无新增阻断。后台在用户要求重派后补齐独立验收。未集成源仓或迁移原库。恢复入口 [本地说明](../../../03-guides/arrival-notifications-local.md) 与本轮runtime/progress，正式状态以任务记录为准。

## 全局约束

- 旧预约与新订阅统一纳入对应商品通知，不要求旧用户重填或逐条审核，保留原优惠码与资料。
- 不覆盖客服等既有未提交改动；原仓工作区先保持不动，工作区及基线见各任务与本地快照。
- 自动化验证使用合成数据、邮件替身、专用空测试库；不访问客户记录、不操作生产或moxton_local、不自动提交推送部署。用户随后明确授权两个本人邮箱做真实投递测试，收件人仅存本地private/test-recipients.json，由主会话在模板完成后统一发送，worker和QA不自行向外发信。
- 只运行本轮定向测试及要求的类型检查、lint和构建，禁止全量套件。
- 只开发本次到货通知；不改首页设计、SEO、支付金额或结账核销，不新增营销平台。

## 重点检查

1. 旧预约被遗漏、旧码改变、重复提交覆盖资料：后端合成LEGACY与SUBSCRIPTION混合数据断言覆盖。
2. 并发订阅、重复批次、发送后崩溃导致重复：数据库唯一约束、领取租期、服务商幂等键和不确定状态定向验证。
3. 退订链接被扫描、伪造、重复订阅覆盖：GET无副作用，POST凭证校验，全局抑制发送及重试。
4. 商品未开售或跨商品误发：服务端可购买检查，快照收件名单及对应商品优惠码断言。
5. SSR倒计时、时区、手机点击与后台计数不一致：两前端浏览器场景及跨仓合同联调。

## 任务1：BACKEND-035 后端

任务文件：`01-tasks/active/backend/BACKEND-035-arrival-notifications.md`；工作区 `runtime/worktrees/arrival-backend-035`。

- [ ] 核对快照、现有字段与schema调用者，安装隔离依赖，先验证现有预约定向基线。
- [ ] 为老新lead、并发、退订、权限、批次和失败恢复编写定向测试并确认改动前失败；测试文件 `tests/api/arrival-notifications.spec.ts`。
- [ ] 实现可空联系字段、通知来源、邮箱退订、批次与收件明细，编写增量迁移；商品metadata输入执行具体验证。
- [ ] 实现合同接口、模板及可恢复worker；以注入邮件替身进行HTTP验证。
- [ ] 执行 `npm test -- tests/api/arrival-notifications.spec.ts tests/api/preorder-discount.spec.ts`、完整 `npx tsc -p tsconfig.json --noEmit`、`npm run build`、`npx prisma validate`；记录退出码与失败限制。
- [ ] 交付准确接口/差异与开发报告；独立QA后方可正式完成，不自行更新任务状态。

关键行为示例：合成旧用户已有 `OLD15CODEA`，重复订阅后仍只有原lead、优惠码不变；退订GET后仍可通知，确认POST后名单及失败重试均跳过；同一商品两次创建批次返回同一ID；已被邮件服务接受的项不会被重试。

## 任务2：ADMIN-FE-033 后台

任务文件：`01-tasks/active/admin-frontend/ADMIN-FE-033-arrival-notifications.md`；工作区 `runtime/worktrees/arrival-admin-033`。

- [ ] 消费冻结合同，商品编辑新增通知配置，并保留其他metadata。
- [ ] 商品列表进入通知标签页，复用预约管理页面；新增service、类型与双语文案。
- [ ] 实现名单筛选、旧新人数、邮件预览、人工发送、轮询和FAILED重试；处理401/403、空列表和错误。
- [ ] 编写并执行 `tests/e2e/arrival-notifications.spec.ts` 的合成/mock定向浏览器场景；验证原预约页面仍可使用。
- [ ] 执行 `pnpm typecheck`、改动文件ESLint `--no-fix`、`pnpm build:test`；提交报告和截图证据，未覆盖项如实说明。

## 任务3：SHOP-FE-024 商城

任务文件：`01-tasks/active/shop-frontend/SHOP-FE-024-arrival-notifications.md`；工作区 `runtime/worktrees/arrival-shop-024`。

- [ ] 实现共用倒计时和通知弹窗，接入Shop卡片与桌面/手机商品详情。
- [ ] 自动带入商品，邮箱必填；现有完整预约表单继续使用，不跳转、不重复选品。
- [ ] 新增退订确认页，GET只查看、POST确认后成功，输出noindex；处理无效凭证和网络失败。
- [ ] 执行 `tests/e2e/arrival-notifications.spec.ts`：手机/桌面、SSR时间、开关、提交中/失败/成功、阻止卡片冒泡、退订。
- [ ] 执行 `pnpm type-check`、`pnpm build`、差异检查；提交报告与截图，保留既有客服工作。

## 独立验收与集成

三个任务均为 `QA_LEVEL=full`。由独立上下文验证各任务的合同、权限、邮件副作用、浏览器及失败路径，生成各自 `result.json` 并运行 `scripts/validate-desktop-result.py`。优先增加开发自测没有覆盖的跨仓验证，不机械重跑同一检查，不执行全量套件。

主会话审查本轮相对快照的差异，逐文件检查原仓未被他人改变，备份后再集成。数据迁移文件可交付；已有数据库、真实邮件、提交推送和部署不随本轮自动执行。集成后记录准确版本、命令、证据、限制和恢复入口。
