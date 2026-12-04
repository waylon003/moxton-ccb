# 技术任务：商城 AI 客服浮窗

**任务ID:** SHOP-FE-023  
**创建时间:** 2026-11-05  
**状态:** completed
**执行模式:** codex-desktop  
**当前 attempt:** 3
**角色:** shop-fe-dev / shop-fe-qa  
**项目:** nuxt-moxton  
**优先级:** P1  
**技术栈:** Vue 3 + Nuxt 3 + TypeScript + Socket.IO client  
**QA_LEVEL:** full

## 执行上下文

- 工作目录：E:\moxton-ccb\runtime\worktrees\shop-customer-support-023
- 基线：6210ef691a06d12d969d9b5f4e9536c2ade5738e；源工作区干净。
- 分支：codex/customer-support-shop
- 依赖：BACKEND-034 attempt 3 独立 QA PASS、validator `valid=true`；API v1.3 已冻结并同步。
- 允许范围：全站客服组件、客服 API/composable/store、当前商品页上下文、英中商城文案、目标 E2E 与必要 package lock。不得改后端、后台或结账流程。
- 不提交/推送，不改任务状态，不调用真实模型/生产 API，不收集姓名邮箱表单；用后端签发凭证。
- 证据：E:\moxton-ccb\05-verification\SHOP-FE-023\attempt-1；开发和 QA 报告放证据目录。

## 范围

提供全站文字聊天浮窗，支持游客和登录用户、刷新恢复、登录关联、当前商品上下文、AI 回复、在线时转人工、离线时展示邮箱和服务时段。按浏览器 IANA 时区转换北京时间周一至周五 09:00–18:00，并验证跨日与夏令时。

## 验收标准

- 游客仅使用服务端签发 token；登录用户请求附现有 JWT，登录可关联当前访客会话；SSR 不访问 window/localStorage。
- Socket.IO 实时消息、断线恢复与历史游标正确；转人工仅在 available 状态下允许。
- 商品页传当前公开商品 ID；不把账号/订单资料传给 AI。
- 英文和简体中文覆盖；客服时间以本地时区显示，非整日偏移和星期跨日正确。
- 目标 Playwright、pnpm type-check、build 通过；独立 QA ui/console/network/failure_path PASS 且 validator valid=true。

## 相关文档

- E:\nuxt-moxton\AGENTS.md
- E:\moxton-ccb\03-guides\codex-desktop-workflow.md
- E:\moxton-ccb\docs\superpowers\specs\2026-11-05-ai-customer-support-design.md
- E:\moxton-ccb\docs\superpowers\plans\2026-11-05-ai-customer-support.md

## attempt 1 开发交付

- 开发自测完成，独立 full QA 待执行。报告：`E:\moxton-ccb\05-verification\SHOP-FE-023\attempt-1\dev-report.md`。
- 定向 E2E 5/5、`pnpm type-check`、`pnpm build` 与 `git diff --check` 均退出码 0；E2E 使用合成 HTTP/Socket 环境。
- 真实后端 Socket/登录 claim、服务端数据库故障及生产 WebSocket 代理尚未验证，交由独立 QA 进一步检查合成跨仓路径和失败场景。

## attempt 1 QA 结果与 attempt 2 修复范围

- attempt 1 独立 full QA：FAIL，validator `valid=false`。报告与证据见 `E:\moxton-ccb\05-verification\SHOP-FE-023\attempt-1\`。
- 三项 Important：恢复访客会话时任一异常都会删除本地凭证并静默创建新会话；ack 超时后重发使用新的 `clientMessageId` 可能重复入库；历史恢复只获取前 100 条并忽略 `nextCursor`。
- attempt 2 需先增加 RED 回归，再以最小改动修复；完成开发报告后重新独立 full QA。

## attempt 2 开发交付

- 三项 QA 缺陷均有 RED→GREEN 回归；另覆盖服务器明确拒绝时保留/清理访客凭证的分类行为。
- 目标 E2E 10/10、`pnpm type-check`、`pnpm build` 和 `git diff --check` 均通过。开发证据：`E:\moxton-ccb\05-verification\SHOP-FE-023\attempt-2\dev-report.md`。
- 等待独立 full QA 复验，不据开发自测标记完成。
- attempt 2 独立 full QA：PASS，validator `valid=true`。三项 Important 回归、登录 claim 凭证头、断点与失败路径通过；报告见 `05-verification/SHOP-FE-023/attempt-2/result.json`。真实 API/DB/模型和生产代理仍未测。
- 合成跨仓联调已通过，商城访客建会话、handoff、接收后台回复及 JWT claim 均有脱敏证据：`05-verification/CROSS-CUSTOMER-SUPPORT/cross-browser.json`。

## attempt 3：账号切换客服隔离回归

- 独立源码审查发现：商城登出或切换 JWT 后仍保留原客服 Socket、共享会话与私聊消息。attempt 3 修复范围仅限 `useCustomerSupport.ts` 与客服 Playwright E2E，不改后端/后台/生产配置。
- 当前实现：token 失效或变化时断开旧 Socket、清除会话与消息凭证；对恢复、claim、创建、消息、转人工和 Socket 异步结果增加会话身份校验；访客登录 claim 保持原流程。
- RED→GREEN 回归：`clears the previous account support conversation on logout` 首次稳定暴露登出后旧消息仍可见，修复后通过；另覆盖旧恢复响应迟到时登出后应重新创建游客会话。
- 开发验证：`pnpm exec playwright test tests/e2e/customer-support.spec.ts tests/e2e/support-schedule.spec.ts --reporter=line --workers=1` 11/11；`pnpm type-check` 退出码 0；`pnpm build` 退出码 0。开发日志位于 `05-verification/SHOP-FE-023/attempt-3/dev-*.log`。
- 独立 full QA：PASS，validator `valid=true`。浏览器使用本地商城加 mock API/Socket，不触达生产、MySQL 或模型；未运行全量 E2E。
- 2026-11-06 本地集成：客服入口已进入 `E:\nuxt-moxton` 并在 `http://localhost:3666/` 浏览器确认；本地 API 配置已连通，无人在线时显示邮箱和服务时间。客服/排班 E2E 10/10、`pnpm type-check`、`pnpm build` 通过；构建含既有 CSS、chunk-size、浏览器数据过期 warnings。
