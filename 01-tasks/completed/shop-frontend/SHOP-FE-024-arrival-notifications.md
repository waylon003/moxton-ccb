# Tech-Spec: 商品倒计时、邮箱到货通知弹窗与退订

**任务ID:** SHOP-FE-024
**创建时间:** 2026-12-02
**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**角色:** shop-fe-dev
**项目:** nuxt-moxton
**优先级:** P0
**QA_LEVEL:** full

- 工作区：`E:\moxton-ccb\runtime\worktrees\arrival-shop-024`；分支 `codex/arrival-shop-024`。
- Git基线：`6210ef691a06d12d969d9b5f4e9536c2ade5738e`；同时包含原仓12项既有未提交文件，逐项哈希已复核，见 `runtime/arrival-round-20261202/snapshots/` 对应manifest，不得把HEAD当成全部基线。
- 角色文件：`E:\moxton-ccb\.codex\agents\shop-fe-dev.toml`。
- 允许范围：`components/shop/ProductCard.vue`、`ProductInfo.vue`、`ProductInfoMobile.vue`、`pages/product/[id].vue`必要接线、`components/shop/ArrivalCountdown.vue`和`ArrivalNotifyModal.vue`、新增arrival API composable及types、`pages/notifications/unsubscribe.vue`、`i18n/locales/en.ts`和`zh.ts`、`tests/e2e/arrival-notifications.spec.ts`及必要倒计时工具。首页与完整预约表单不重构。
- 证据：`E:\moxton-ccb\05-verification\SHOP-FE-024\attempt-1`。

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

已满足：后端34项定向HTTP/预约测试与完整tsc通过，v0.1合同冻结。使用独立端口3674，不复用原仓3666；自动化测试使用mock或3035合成服务，显式配置API地址，禁止生产请求。

## 实施与验收

1. 共用倒计时，UTC输入与日期时区展示，SSR不会水合错配；无准确时间显示说明，到期显示即将开放，无配置保留Coming Soon。
2. 列表、桌面详情和手机详情的PREORDER商品通知入口打开同一轻量弹窗，自动带入商品，阻止卡片导航冒泡。邮箱必填，姓名电话选填，不要求登录，不跳转旧完整预约。
3. 依合同提交，处理中禁重复、错误可恢复、成功提示优惠码邮件和到货通知；服务端generic response不自行猜测用户历史。保留原完整预约、购物车、客服。
4. `/notifications/unsubscribe?token=...` 使用GET验证、POST确认，noindex；无效token和网络错误清晰提示，不展示完整邮箱。页面文案双语。
5. 定向Playwright覆盖三入口、390px手机、时间fallback/到期、错误成功、重复点击、退订GET/POST；用mock接口和合成邮箱，禁止调用生产提交预约。
6. 命令 `pnpm exec playwright test tests/e2e/arrival-notifications.spec.ts`、`pnpm type-check`、`pnpm build`、`git diff --check`；截图与控制台网络证据写任务证据目录。

## 当前进度

主会话已建立隔离基线；开发与验证结果由主会话根据worker报告补充。

2026-12-02 开发完成：11项定向E2E、type-check/build通过，3035真实合成浏览器订阅与退订通过，正常控制台0错误。旧完整预约与客服代码保留；报告见本任务attempt-1/dev-report.md，待独立QA。

独立QA PASS，attempt-1/result.json validator `valid=true`，390/768/1280及真实409、退订失败恢复均通过。隔离3674预览由父会话接管；正式源仓未集成，整体待后台独立QA，保留qa_passed而非completed。

## 2026-12-03 本地集成完成

用户授权同步后，12项差异已接入E:\nuxt-moxton。两个商品信息组件三方合并，保留SHOP-FE-025/026的演示参数表与购买侧栏修正，其他33项跨仓源码保持。类型检查通过，3666列表与1440/390详情真实显示新配置倒计时、通知弹窗携带商品；原5款商品及原生视频保留，临时商品删除。主会话完成准确合并、接口和本地联调复核，任务completed。记录 `05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md`；没有设置正式产品开售日期、真实订阅或推送部署。
