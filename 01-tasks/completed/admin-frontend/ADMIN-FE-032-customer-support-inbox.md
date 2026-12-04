# 技术任务：后台客服收件箱与 FAQ 管理

**任务ID:** ADMIN-FE-032  
**创建时间:** 2026-11-05  
**状态:** completed
**执行模式:** codex-desktop  
**当前 attempt:** 2
**角色:** admin-fe-dev / admin-fe-qa  
**项目:** moxton-lotadmin  
**优先级:** P1  
**技术栈:** Vue 3 + TypeScript + Soybean Admin + Naive UI + Socket.IO client  
**QA_LEVEL:** full

## 执行上下文

- 工作目录：E:\moxton-ccb\runtime\worktrees\admin-customer-support-032
- 基线：5b721d988f204f1f119a394bb3856010f1962076；源工作区干净。
- 分支：codex/customer-support-admin
- 依赖：BACKEND-034 attempt 3 独立 QA PASS、validator `valid=true`；API v1.3 已冻结并同步。
- 允许范围：客服页面/组件、API service、类型、菜单路由、角色门禁、英中 i18n、目标 E2E 与必要 package lock。不得改后台运营助手或其他业务页。
- 不提交/推送，不改任务状态，不写真实 API/客户数据；按 API 文档接入。
- 证据：E:\moxton-ccb\05-verification\ADMIN-FE-032\attempt-1；开发和 QA 报告放证据目录。

## 范围

实现 admin/operator 可访问的接待队列、聊天详情、在线接待开关、领取/转派/关闭与实时消息；仅 admin 可编辑/发布中英文 FAQ 和永久删除会话。覆盖连接中断、空队列、无权限、加载/错误与移动端布局。

## 验收标准

- 新会话实时进入共享队列；并发领取由后端裁决并明确反馈；负责人变更实时同步。
- 操作员双向消息实时可见，重连读取缺失消息，不重复展示 clientMessageId 重试。
- operator 无 FAQ 写入/发布、会话删除权限；admin 具备上述权限。
- 页面及提示覆盖中文、英文和空/错误状态；现有后台全局运营助手正常。
- 目标 Playwright、pnpm typecheck、只读 ESLint、build 通过；独立 QA ui/console/network/failure_path PASS 且 validator valid=true。

## 相关文档

- E:\moxton-lotadmin\AGENTS.md
- E:\moxton-ccb\03-guides\codex-desktop-workflow.md
- E:\moxton-ccb\docs\superpowers\specs\2026-11-05-ai-customer-support-design.md
- E:\moxton-ccb\docs\superpowers\plans\2026-11-05-ai-customer-support.md

## attempt 1 开发交付

- 开发自测完成，独立 full QA 待执行。报告：`E:\moxton-ccb\05-verification\ADMIN-FE-032\attempt-1\dev-report.md`。
- 目标 E2E 2/2、`pnpm typecheck`、指定文件 `eslint --no-fix`、`pnpm build` 与 `git diff --check` 均退出码 0。
- E2E 仅用 HTTP mock 并模拟 Socket 离线；真实双向 Socket、重连/游标恢复、并发领取和 FAQ 写入尚需独立 QA。

## attempt 1 QA 结果与 attempt 2 修复范围

- attempt 1 独立 full QA：FAIL，validator `valid=false`，报告与证据见 `E:\moxton-ccb\05-verification\ADMIN-FE-032\attempt-1\`。
- 重要：claim 返回 409 后，刷新队列清空错误状态，操作员看不到会话已被领取提示。
- 轻微：FAQ 保存按钮引用不存在的 `common.save`，显示未翻译键。
- attempt 2 使用回归测试先复现，再修复并重新执行目标门禁和独立 full QA。
- attempt 2 开发与独立 full QA 均 PASS，validator `valid=true`；claim 冲突提示和 FAQ 双语文案复测通过。证据：`05-verification/ADMIN-FE-032/attempt-2/result.json`。真实 API/DB授权和生产部署拓扑未测。
- 合成跨仓联调已通过，后台 operator 真实连接接待并回复商城会话；证据：`05-verification/CROSS-CUSTOMER-SUPPORT/cross-browser.json`。
- 2026-11-06 本地集成：客服实现已进入 `E:\moxton-lotadmin`，后台 dev server HTTP 200，Vite 可提供客服页面模块。客服 E2E 4/4、`pnpm typecheck`、`pnpm build:test` 通过；只读 ESLint 0 errors，209 条格式化 warnings。未使用真实员工凭据登录。
