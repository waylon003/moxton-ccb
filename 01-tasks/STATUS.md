# 任务状态总览

> 默认入口已改为 Codex 桌面主会话，先读 [当前轮次](../04-projects/CURRENT-ROUND.md) 和 [工作流](../03-guides/codex-desktop-workflow.md)。任务文件是正式状态源，旧 TASK-LOCKS 不再推进任务。历史 completed 只代表归档记录，不等于本次重新验收；原业务四项处于 migration_hold，先核实代码。

**更新时间**: 2026-12-04
**活跃任务**: 4 个（原业务4项 migration_hold；客服重构第一阶段已本地交付）

2026-12-04 Git交付：三业务仓库已提交并推送，云效HTTPS认证已恢复；任务完成数量保持不变。准确提交与后续入口见[提交交付记录](../docs/reports/2026-12-04-git-delivery.md)。代码验收完成与远端推送分开记录。

## 项目映射

| 角色 | 标识 | 项目 | 仓库路径 |
|------|------|------|----------|
| 独立站前端 | `SHOP-FE` | nuxt-moxton | `E:\nuxt-moxton` |
| 管理后台前端 | `ADMIN-FE` | moxton-lotadmin | `E:\moxton-lotadmin` |
| 后端 | `BACKEND` | moxton-lotapi | `E:\moxton-lotapi` |

## 任务统计

| 角色 | backlog | active | completed | 总计 |
|------|---------|--------|-----------|------|
| SHOP-FE | 0 | 1 | 37 | 38 |
| ADMIN-FE | 0 | 2 | 37 | 39 |
| BACKEND | 0 | 1 | 42 | 43 |
| CCB | 0 | 0 | 1 | 1 |
| **TOTAL** | **0** | **4** | **117** | **121** |

## 目录结构

```text
01-tasks/
|-- active/
|   |-- shop-frontend/
|   |-- admin-frontend/
|   `-- backend/
|-- backlog/
|   |-- shop-frontend/
|   |-- admin-frontend/
|   `-- backend/
|-- completed/
|   |-- shop-frontend/
|   |-- admin-frontend/
|   `-- backend/
`-- templates/
```

## 本轮指挥迁移

| 任务ID | 标题 | 状态 |
|--------|------|------|
| [CCB-MIGRATION-001](./completed/coordination/CCB-MIGRATION-001-desktop-workflow.md) | Codex 桌面指挥迁移与验收 | completed / attempt 1 |

历史业务归档74项，加运营助手及后续调整9项，共83项业务任务；再加指挥迁移1项，完成总数84项。指挥迁移通过不代表其他业务功能重新验收。

## 已完成：运营助手实施轮次

用户已授权执行，主模型 `gpt-6.1-sol`。计划见 [实施记录](../docs/plans/2026-11-03-operations-assistant-implementation.md)，接口见 [助手 API](../02-api/operations-assistant.md)。

| 任务 | 状态 | attempt | 归档 |
|------|------|---------|------|
| BACKEND-029 | completed | 1 | [全量类型与构建](./completed/backend/BACKEND-029-full-typecheck-build-repair.md) |
| ADMIN-FE-022 | completed | 1 | [lint 基线](./completed/admin-frontend/ADMIN-FE-022-lint-baseline-repair.md) |
| BACKEND-030 | completed | 2 | [助手后端](./completed/backend/BACKEND-030-readonly-operations-assistant.md) |
| ADMIN-FE-023 | completed | 2 | [助手页面](./completed/admin-frontend/ADMIN-FE-023-operations-assistant-page.md) |
| BACKEND-031 | completed | 1 | [三分钟预算](./completed/backend/BACKEND-031-agent-timeout-budget.md) |
| ADMIN-FE-024 | completed | 2 | [全局入口](./completed/admin-frontend/ADMIN-FE-024-global-operations-assistant.md) |
| ADMIN-FE-025 | completed | 2 | [独立浮动聊天卡片](./completed/admin-frontend/ADMIN-FE-025-floating-chat-card.md) |

七项助手相关任务已完成本地集成。最新浮动卡片25/25 E2E及独立 QA通过、validator valid=true；类型检查、构建、ESLint（0 errors/82旧 warnings）通过。服务启动与限制见[本地运营助手使用说明](../03-guides/operations-assistant-local.md)，证据见 `05-verification/`；原四项 `migration_hold / attempt 0` 不变。

## 已完成：独立站 AI 客服

用户已批准在三个业务仓实现访客/登录聊天、公开商品与双语 FAQ 问答、Socket.IO 实时人工接待。设计与实施计划见 [设计规格](../docs/superpowers/specs/2026-11-05-ai-customer-support-design.md) 和 [实施计划](../docs/superpowers/plans/2026-11-05-ai-customer-support.md)。

| 任务 | 初始状态 | 依赖 |
|------|----------|------|
| [BACKEND-034](./completed/backend/BACKEND-034-customer-support-chat.md) | completed / attempt 3 | QA PASS、validator valid=true；合成跨仓联调通过 |
| [ADMIN-FE-032](./completed/admin-frontend/ADMIN-FE-032-customer-support-inbox.md) | completed / attempt 2 | QA PASS、validator valid=true；合成跨仓联调通过 |
| [SHOP-FE-023](./completed/shop-frontend/SHOP-FE-023-customer-support-widget.md) | completed / attempt 3 | 账号隔离修复后 QA PASS、validator valid=true；合成跨仓联调通过 |

每仓从当前干净基线创建独立 worktree；任务均为 QA_LEVEL=full。仅用合成数据和 mock 模型，不访问克隆客户数据库，不运行迁移，不提交、推送或部署。

## 已完成：模拟商品参数表

[SHOP-FE-025](./completed/shop-frontend/SHOP-FE-025-demo-specification-tables.md)，attempt1、QA_LEVEL=skip。仅三款演示商品显示4行核心参数表及10行完整表，桌面/手机6场景、原商品保持、类型与构建通过；已接入日常本地商城3666，无推送部署。

[SHOP-FE-026](./completed/shop-frontend/SHOP-FE-026-demo-purchase-sidebar.md)，attempt1、QA_LEVEL=skip。按用户追加要求移除规格链接，仅模拟商品侧栏提高层级以避免页脚覆盖购买按钮。9个尺寸/商品场景、原商品及全部商品数据保持、类型检查通过；未推送部署。

[SHOP-FE-027](./completed/shop-frontend/SHOP-FE-027-demo-countdown-design.md)，attempt1、QA_LEVEL=skip。用户授权安装heydamir/unslop后按其规则修整模拟商品倒计时，卡片与详情统一数字层次、本地日期和留白；中英/时区/边界状态、类型及水合检查通过，商品配置不变。

[SHOP-FE-028](./completed/shop-frontend/SHOP-FE-028-demo-countdown-visibility.md)，attempt1、QA_LEVEL=skip。按用户确认进一步精简模拟商品：有日期仅展示倒计时，无日期隐藏整个区域，通知入口保留。类型检查、1440中文/390中文/1440英文列表与详情通过，页面及水合错误0，两商品配置和其他22项既有源码保持；已接入本地3666，无API变化，未全量测试或部署。

## 已完成：到货通知本地同步

[BACKEND-036](./completed/backend/BACKEND-036-local-arrival-worker.md)，attempt1、QA_LEVEL=smoke。本地开关false导致已确认批次无人消费，已只开启本地.env和恢复脚本并核对来源重启3033；两个既有授权测试收件人各处理1次，provider均delivered，批次COMPLETED，复查无重发。业务源码18项及生产配置保持，health200，主会话实际运行复核；无代码或结构变化，未全量测试或部署。

[ADMIN-FE-035](./completed/admin-frontend/ADMIN-FE-035-purchase-mode-labels.md)，attempt1、QA_LEVEL=skip。预览提示及商品详情不再直接输出ONLINE，详情复用现有三种中文选项；确认弹窗限宽560px、手机两侧16px。类型、定向lint（0错误/1条尺寸样式警告）、四模式/两语言/三视口浏览器检查通过，其他24项源码保持；已接入9527，无发送逻辑变化，未全量测试或部署。

[ADMIN-FE-034](./completed/admin-frontend/ADMIN-FE-034-arrival-ui-polish.md)，attempt1、QA_LEVEL=skip。unslop与north-frontend界面优化：商品行明确按钮、名单首屏、预览抽屉、带标签筛选、5组名单及批次层次；复用Naive UI/主题。worker类型、定向lint（0错误/5条既有警告）、通知专项12项及中英/390/深色/异常状态检查通过，主会话差异/截图复核完成，其他20项源码保持。已接入本地9527，发送规则保持，未全量测试或部署。

[SHOP-FE-031](./completed/shop-frontend/SHOP-FE-031-persistent-arrival-submission.md)，attempt1、QA_LEVEL=skip。成功提交后按商品保存本机回执，列表/电脑/手机显示已订阅，重开与刷新保持，其他商品独立；退订成功清除提示。类型及两组尺寸/语言、两类存储异常检查通过，无页面或水合错误，其他17项源码及商品配置保持；所有写请求替身拦截，已接入本地3666，无API返回变更。历史无本机回执不自动补记，未全量测试或部署。

[SHOP-FE-030](./completed/shop-frontend/SHOP-FE-030-arrival-form-shared-input.md)，attempt1、QA_LEVEL=skip。到货通知表单改为复用UiMaterialInput，删除独立输入框样式；公共组件补齐name、autocomplete、maxlength绑定。类型及英文桌面/中文手机定向验证通过，输入限制、请求中禁用、错误恢复、焦点和登录/注册自动填充正常。8次提交均由浏览器替身拦截，未真实订阅；配置与其他22项源码保持。已接入本地3666，未全量测试或部署。

[SHOP-FE-029](./completed/shop-frontend/SHOP-FE-029-compact-launch-countdown.md)，attempt1、QA_LEVEL=skip。用户要求继续修整模拟商品倒计时，已仅改CSS为紧凑数字与单位同行布局，24px数字、12px单位，窄屏换行。类型及已有定向检查通过，中文桌面/手机与英文桌面截图已复核；日期隐藏及通知规则保持，商品数据和其他22项源码不变。已接入本地3666，未全量测试或部署。

本轮到货通知计划见[开发计划](../docs/superpowers/plans/2026-12-02-arrival-notifications.md)，API见[合同](../02-api/arrival-notifications.md)。用户已授权worker开发，原四项 `migration_hold / attempt 0` 保持不变。

| 任务 | 状态 | 依赖 |
|------|------|------|
| [BACKEND-035](./completed/backend/BACKEND-035-arrival-notifications.md) | completed / attempt 2 | 已接入源仓与moxton_local；44项定向、构建及本地联调通过 |
| [ADMIN-FE-033](./completed/admin-frontend/ADMIN-FE-033-arrival-notifications.md) | completed / attempt 2 | 9527可配置开售时间；类型检查和真实保存联调通过 |
| [SHOP-FE-024](./completed/shop-frontend/SHOP-FE-024-arrival-notifications.md) | completed / attempt 1 | 3666列表/详情倒计时与弹窗通过，今日演示改动保留 |

2026-12-03 用户授权后完成37项差异同步、本轮本地迁移和主会话复核；未发信、推送部署或全量测试。记录：[集成证据](../05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md)。

## 已完成：缺货补货通知及固定模板

缺货通知扩展已按[实施计划](../docs/superpowers/plans/2026-12-03-restock-notifications.md)接入三个日常源仓和本地库。缺货展示通知、补库存恢复购买、多轮主动订阅与人工确认发送通过；固定开售/补货模板可预览，补货无优惠码、订阅不发码。说明已精简，批次完成后名单自动更新。最终两轮专用SQL+替身联调0优惠码邮件/2补货通知，无页面或水合错误；26张原表内容和原5商品保持，合成数据已清理。详见[集成记录](../05-verification/CROSS-RESTOCK/20261203/summary.md)。真实邮件、全量测试和上线不在本轮范围。

| 任务 | 状态 | 入口 |
|------|------|------|
| BACKEND-037 | completed / attempt2 / full QA | [缺货订阅与轮次](./completed/backend/BACKEND-037-restock-notifications.md) |
| SHOP-FE-032 | completed / attempt1 / smoke | [缺货入口与回执](./completed/shop-frontend/SHOP-FE-032-restock-notifications.md) |
| ADMIN-FE-036 | completed / attempt1 / smoke | [补货管理与说明精简](./completed/admin-frontend/ADMIN-FE-036-restock-and-copy.md) |

## 已完成：12月4日悬浮与预览交互

| 任务 | 状态 | 内容 |
| --- | --- | --- |
| [SHOP-FE-035](./completed/shop-frontend/SHOP-FE-035-floating-controls-spacing.md) | completed / attempt1 / skip | 客服与返回顶部避让，4尺寸间距/点击/页脚配色通过 |
| [SHOP-FE-036](./completed/shop-frontend/SHOP-FE-036-draggable-support-window.md) | completed / attempt1 / smoke | 电脑客服标题拖动、屏幕内限位、手机固定 |
| [SHOP-FE-037](./completed/shop-frontend/SHOP-FE-037-image-preview-dismiss.md) | completed / attempt1 / smoke | 图片预览背景/Esc/明显关闭按钮，切图与焦点恢复 |

主会话直接实现5文件，267项其他原文件保持；类型检查及最小中英电脑/手机浏览器通过，无页面/水合异常与真实写请求。已接入日常3666，商城旧SSR模板来源核对重启恢复，API及商品数据保持。未重复构建、全量测试或独立QA，未提交推送部署。

最新完成：[SHOP-FE-038](./completed/shop-frontend/SHOP-FE-038-subscription-button-states.md)，attempt1 / skip，仅商品列表订阅按钮区分橙实心与浅绿描边，1440中文/390英文/暗色及mock成功换色、回执入口通过，类型检查0，无真实写入，已日常3666接入。

## 当前活跃任务

已完成客服第一阶段[实施计划](../docs/superpowers/plans/2026-12-03-customer-support-rebuild.md)已获用户执行授权；三个源仓先提交本地干净基线，开发在独立worktree。两前端必须unslop+north-frontend、少说明文案。后端full QA、前端smoke，真实模型与专用SQL/三仓联调及本地集成均已通过；见05-verification/CROSS-SUPPORT-REBUILD/20261203/summary.md。

| 任务 | 状态 | 入口 |
| --- | --- | --- |
| BACKEND-038 | completed / attempt1 / full | [客服工具与模型链路](./completed/backend/BACKEND-038-support-assistant-rebuild.md) |
| SHOP-FE-034 | completed / attempt1 / smoke | [客服商品上下文与留言](./completed/shop-frontend/SHOP-FE-034-support-assistant-rebuild.md) |
| ADMIN-FE-037 | completed / attempt1 / smoke | [留言接待和FAQ草稿](./completed/admin-frontend/ADMIN-FE-037-support-offline-faq-drafts.md) |

最新完成：[SHOP-FE-033](./completed/shop-frontend/SHOP-FE-033-arrival-receipt-copy.md)，attempt1 / skip。仅精简中英文补货和开售成功回执的内部兼容说明，语法/精确差异/公共组件哈希检查退出0，其他文案与逻辑保持；已接入日常3666，未运行业务或全量测试、真实发信和推送部署。

原四项业务任务的实现、未提交内容和下一步见任务接管上下文及 [现状复核](../docs/reports/2026-11-02-project-status-review.md)。本轮不将这些任务自动标为完成。

2026-11-03 主会话完成 [BACKEND-028 接管核查](../docs/reports/2026-11-03-backend-028-takeover-review.md)：主要实现已存在；48 项 mock/smoke 测试、局部类型检查和 schema 校验通过，全量类型检查仍有 156 条错误。随后按用户说明，将开发/线上共享库复制到本机，19 张表、146 条记录恢复及一致性核对通过，并按指令将默认开发数据库切到 `127.0.0.1:3307/moxton_local`，应用配置及 Prisma CLI 连接验证通过，生产配置未改；见 [本地副本交付记录](../docs/reports/2026-11-03-local-database-copy.md)。真实 HTTP/权限验收及迁移交付仍待收尾，未派遣或签发业务 QA PASS，四项任务状态保持不变。

### 独立站前端 (SHOP-FE)

| 任务ID | 标题 |
|--------|------|
| [SHOP-FE-022](./active/shop-frontend/SHOP-FE-022-preorder-ranch-address-country-region-locality-postcode.md) | 预约预售表单接入 Google 牧场地址搜索 |

### 管理后台前端 (ADMIN-FE)

| 任务ID | 标题 |
|--------|------|
| [ADMIN-FE-020](./active/admin-frontend/ADMIN-FE-020-preorder-ranch-address-region-fields-display.md) | 后台预约线索展示牧场地址结构化字段 |
| [ADMIN-FE-021](./active/admin-frontend/ADMIN-FE-021-product-testing-application-address-fields-display.md) | 后台产品测试申请展示结构化地址字段 |

### 后端 (BACKEND)

| 任务ID | 标题 |
|--------|------|
| [BACKEND-028](./active/backend/BACKEND-028-preorder-ranch-address-country-region-locality-postcode.md) | 预约预售线索保存 Google 解析后的牧场地址字段 |

## backlog 任务

当前没有 `backlog` 任务。

## 已完成任务

### 独立站前端 (SHOP-FE)

| 任务ID | 标题 |
|--------|------|
| [SHOP-FE-001](./completed/shop-frontend/SHOP-FE-001-stripe-elements-integration.md) | 独立站结账页 Stripe Elements 集成 |
| [SHOP-FE-002](./completed/shop-frontend/SHOP-FE-002-login-register-auth.md) | 登录注册认证 - UI 规范化 + API 修复 |
| [SHOP-FE-003](./completed/shop-frontend/SHOP-FE-003-account-center.md) | 个人中心 - API 联调修复 + UI 规范化 |
| [SHOP-FE-004](./completed/shop-frontend/SHOP-FE-004-account-center-sidebar-fix.md) | 个人中心侧边栏切换报错修复 + 状态下拉优化 |
| [SHOP-FE-005](./completed/shop-frontend/SHOP-FE-005-backend-fix-1-fix-order-get-orders-user-500-2.md) | 地址自动补全 API 集成 |
| [SHOP-FE-006](./completed/shop-frontend/SHOP-FE-006-layout.md) | 修复地址自动补全组件布局 |
| [SHOP-FE-007](./completed/shop-frontend/SHOP-FE-007.md) | 商城前端 UI 修复合集 |
| [SHOP-FE-008](./completed/shop-frontend/SHOP-FE-008.md) | 订单详情页图片显示与箭头符号修复 |
| [SHOP-FE-009](./completed/shop-frontend/SHOP-FE-009.md) | 订单记录和咨询记录页面布局修复 |
| [SHOP-FE-010](./completed/shop-frontend/SHOP-FE-010-mobile-nav-refactor.md) | 移动端导航栏重构 |
| [SHOP-FE-011](./completed/shop-frontend/SHOP-FE-011-mobile-address-fix.md) | 移动端地址管理优化 |
| [SHOP-FE-012](./completed/shop-frontend/SHOP-FE-012-order-detail-fixes.md) | 订单详情页缺陷修复 |
| [SHOP-FE-013](./completed/shop-frontend/SHOP-FE-013-payment-intent-smart-reuse.md) | 支付意图智能复用 |
| [SHOP-FE-014](./completed/shop-frontend/SHOP-FE-014-frontend-dev-env-recovery.md) | 前端开发环境恢复 |
| [SHOP-FE-015](./completed/shop-frontend/SHOP-FE-015-order-payment-display-and-checkout-redirect.md) | 订单详情支付信息展示 + 结账第4步确认直达 /shop |
| [SHOP-FE-016](./completed/shop-frontend/SHOP-FE-016-purchase-mode-and-preorder-entry.md) | 官网购买模式展示与预售预约入口 |
| [SHOP-FE-017](./completed/shop-frontend/SHOP-FE-017-preorder-discount-form.md) | 固定预售预约表单页与优惠码提交接入 |
| [SHOP-FE-018](./completed/shop-frontend/SHOP-FE-018-shop-preorder-coming-soon-display.md) | 官网商店预售产品“即将上线”展示修正 |
| [SHOP-FE-019](./completed/shop-frontend/SHOP-FE-019-testing-program-opt-in.md) | 官网预约页产品测试计划报名入口 |
| [SHOP-FE-020](./completed/shop-frontend/SHOP-FE-020-preorder-ranch-fields-position-adjustment.md) | 预约页牧场信息字段位置与测试计划勾选调整 |
| [SHOP-FE-021](./completed/shop-frontend/SHOP-FE-021-preorder-product-feedback-survey-ui.md) | 官网预售预约页产品反馈 Survey UI 原型 |

### 管理后台前端 (ADMIN-FE)

| 任务ID | 标题 |
|--------|------|
| [ADMIN-DATA-001](./completed/admin-frontend/ADMIN-DATA-001-create-real-preorder-products.md) | 操作任务: 后台录入两款真实预售产品 |
| [ADMIN-FE-001](./completed/admin-frontend/ADMIN-FE-001-online-order-management.md) | 在线订单管理页面实施计划 |
| [ADMIN-FE-001](./completed/admin-frontend/ADMIN-FE-001-status-display-fix.md) | 订单状态显示优化 |
| [ADMIN-FE-002](./completed/admin-frontend/ADMIN-FE-002-operation-confirmation.md) | 订单操作二次确认 |
| [ADMIN-FE-003](./completed/admin-frontend/ADMIN-FE-003-order-history-ui.md) | 操作历史 UI 对接 |
| [ADMIN-FE-004](./completed/admin-frontend/ADMIN-FE-004-remove-invalid-buttons.md) | 移除无效按钮 |
| [ADMIN-FE-005](./completed/admin-frontend/ADMIN-FE-005-supplement-shipping-info.md) | 补充物流信息 UI |
| [ADMIN-FE-006](./completed/admin-frontend/ADMIN-FE-006-order-detail-shipping-info-visibility-fix.md) | 在线订单详情物流信息展示修复 |
| [ADMIN-FE-007](./completed/admin-frontend/ADMIN-FE-007-online-order-history-event-rendering-normalization.md) | 在线订单操作历史展示规范化 |
| [ADMIN-FE-008](./completed/admin-frontend/ADMIN-FE-008-user-management-page.md) | 用户管理页面 |
| [ADMIN-FE-009](./completed/admin-frontend/ADMIN-FE-009-role-based-access-control.md) | 角色门禁 + 菜单权限过滤 |
| [ADMIN-FE-010](./completed/admin-frontend/ADMIN-FE-010-product-purchase-mode-config.md) | 后台产品购买模式配置 |
| [ADMIN-FE-011](./completed/admin-frontend/ADMIN-FE-011-preorder-discount-leads-page.md) | 后台预约优惠码名单与详情页 |
| [ADMIN-FE-012](./completed/admin-frontend/ADMIN-FE-012-preorder-email-resend.md) | 预约优惠码邮件重发操作 |
| [ADMIN-FE-013](./completed/admin-frontend/ADMIN-FE-013-product-preorder-page-content-config.md) | 后台产品预售预约页内容配置 |
| [ADMIN-FE-014](./completed/admin-frontend/ADMIN-FE-014-product-list-preorder-management.md) | 后台商品列表预售管理字段优化 |
| [ADMIN-FE-015](./completed/admin-frontend/ADMIN-FE-015-product-form-preorder-simplification.md) | 产品表单预售模式简化与库存校验修正 |
| [ADMIN-FE-016](./completed/admin-frontend/ADMIN-FE-016-preorder-source-label-mapping.md) | 预约优惠码来源字段展示映射 |
| [ADMIN-FE-017](./completed/admin-frontend/ADMIN-FE-017-product-testing-applications.md) | 后台产品测试计划申请列表与资格邮件 |
| [ADMIN-FE-018](./completed/admin-frontend/ADMIN-FE-018-preorder-lead-ranch-fields-display.md) | 预约优惠码后台展示牧场扩展字段 |
| [ADMIN-FE-019](./completed/admin-frontend/ADMIN-FE-019-preorder-product-feedback-survey-display.md) | 后台展示预售预约产品反馈 Survey |
| [ADMIN-FE-026](./completed/admin-frontend/ADMIN-FE-026-agent-customer-records.md) | 客户记录卡片与摘要历史 |
| [ADMIN-FE-027](./completed/admin-frontend/ADMIN-FE-027-operations-assistant-session-navigation.md) | 运营助手会话导航与说明文案精简 |
| [ADMIN-FE-028](./completed/admin-frontend/ADMIN-FE-028-operations-assistant-metric-groups.md) | 运营助手合并问卷统计分组展示 |
| [ADMIN-FE-029](./completed/admin-frontend/ADMIN-FE-029-adaptive-assistant-breakdown-layout.md) | 运营助手统计项自适应排布 |
| [ADMIN-FE-030](./completed/admin-frontend/ADMIN-FE-030-operations-assistant-history-details.md) | 运营助手刷新后恢复完整查询记录 |
| [ADMIN-FE-031](./completed/admin-frontend/ADMIN-FE-031-remove-repeated-summary-alert.md) | 移除运营助手旧摘要重复提醒 |

### 后端 (BACKEND)

| 任务ID | 标题 |
|--------|------|
| [BACKEND-001](./completed/backend/BACKEND-001-ship-api-optional-tracking.md) | 发货接口参数调整 |
| [BACKEND-002](./completed/backend/BACKEND-002-admin-order-detail-api.md) | 管理员获取订单详情 API |
| [BACKEND-002](./completed/backend/BACKEND-002-order-history-feature.md) | 订单操作历史功能 |
| [BACKEND-003](./completed/backend/BACKEND-003-cleanup-expired-orders.md) | 清理过期未支付订单 |
| [BACKEND-003](./completed/backend/BACKEND-003-order-payment-stripe-fix.md) | 在线订单 + Stripe 支付模块修复 |
| [BACKEND-004](./completed/backend/BACKEND-004-update-shipping-info.md) | 补充/修改物流信息接口 |
| [BACKEND-005](./completed/backend/BACKEND-005-keyword-search-fix.md) | 订单查询 keyword 参数不生效 |
| [BACKEND-006](./completed/backend/BACKEND-006-admin-order-detail-include-metadata.md) | 管理员订单详情接口补全物流 metadata |
| [BACKEND-007](./completed/backend/BACKEND-007-online-order-history-event-contract-normalization.md) | 在线订单操作历史事件契约规范化 |
| [BACKEND-008](./completed/backend/BACKEND-008-admin-user-management-api.md) | Admin 用户管理 API 重构与补全 |
| [BACKEND-009](./completed/backend/BACKEND-009-auth-api-normalization.md) | Auth 接口规范化 |
| [BACKEND-010](./completed/backend/BACKEND-010-role-system-operator.md) | 角色系统扩展 - 新增 operator 角色 |
| [BACKEND-011](./completed/backend/BACKEND-011-backend-fix-1-fix-order-get-orders-user-500-2.md) | 修复个人中心接口 500 错误 |
| [BACKEND-012](./completed/backend/BACKEND-012-pagination.md) | 修复分页参数不合规返回 400 |
| [BACKEND-013](./completed/backend/BACKEND-013-order-images-format.md) | 修复订单接口商品图片返回格式 |
| [BACKEND-014](./completed/backend/BACKEND-014-order-payment-query-api.md) | 新增订单支付查询 API |
| [BACKEND-015](./completed/backend/BACKEND-015-fix-uuid-esm-require.md) | 修复后端启动 uuid ESM require 报错 |
| [BACKEND-016](./completed/backend/BACKEND-016-start-backend-dev-server.md) | 启动本机 3033 后端服务 |
| [BACKEND-017](./completed/backend/BACKEND-017-product-purchase-mode.md) | 商品购买模式字段与服务端拦截 |
| [BACKEND-018](./completed/backend/BACKEND-018-preorder-discount-claim-api.md) | 预售预约优惠码数据模型与多产品提交接口 |
| [BACKEND-019](./completed/backend/BACKEND-019-preorder-email-and-admin-api.md) | 预约优惠码邮件发送与后台管理接口 |
| [BACKEND-020](./completed/backend/BACKEND-020-product-preorder-page-content.md) | 产品预售预约页内容字段支持 |
| [BACKEND-021](./completed/backend/BACKEND-021-clean-test-products.md) | 清理后端测试商品数据 |
| [BACKEND-022](./completed/backend/BACKEND-022-admin-product-purchase-mode-filter.md) | 后台商品列表购买模式筛选支持 |
| [BACKEND-023](./completed/backend/BACKEND-023-preorder-api-documentation-update.md) | 预售预约接口文档更新 |
| [BACKEND-024](./completed/backend/BACKEND-024-preorder-email-template-and-code-format.md) | 预售优惠码邮件移除产品主图与短码规则调整 |
| [BACKEND-025](./completed/backend/BACKEND-025-product-testing-application.md) | 产品测试计划申请数据模型与后台接口 |
| [BACKEND-026](./completed/backend/BACKEND-026-preorder-lead-ranch-fields.md) | 预约优惠码线索补充牧场扩展字段 |
| [BACKEND-027](./completed/backend/BACKEND-027-preorder-product-feedback-survey-fields.md) | 后端保存预售预约产品反馈 Survey 字段 |
| [BUG-001](./completed/backend/BUG-001-order-api-500-error.md) | 订单列表 API 返回 500 错误 |
| [BUG-002](./completed/backend/BUG-002-order-items-field-name.md) | findByIdWithDetails 使用错误的字段名 |
| [BUG-004](./completed/backend/BUG-004-stripe-payment-intent-params.md) | Stripe Payment Intent 参数冲突 |
| [BACKEND-032](./completed/backend/BACKEND-032-customer-aware-agent.md) | 客户业务查询与模型合同 |
| [BACKEND-033](./completed/backend/BACKEND-033-operations-assistant-feedback-summary.md) | 运营助手问卷统计摘要去重 |


## 已完成：客户业务信息查询

`BACKEND-032 / attempt 1` 与 `ADMIN-FE-026 / attempt 1` 均经独立 full QA、validator 与主会话最终只读代码审查通过，并完成本地受控集成。后端全量测试 271/271，后台助手 Playwright 32/32；合成跨仓 HTTP/浏览器 66 项断言通过。API 与本地使用说明已同步。未访问真实客户、真实数据库、线上模型或生产环境；未提交、推送或部署。详情见任务归档、各 attempt 脱敏 summary 及 `runtime/agent-customer-round-20261104/progress.md`。原四项 `migration_hold / attempt 0` 不变。
