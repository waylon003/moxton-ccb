# SHOP-FE-034 官网客服商品上下文与留言入口

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**QA_LEVEL:** smoke
**角色:** shop-fe-dev
**日期:** 2026-12-03

用户追加强制UI要求：读取并应用C:/Users/26249/.codex/skills/unslop/SKILL.md，结合north-frontend与现有公共组件。优化客服层级/间距/按钮/状态，避免默认AI式堆卡、说明墙和冗余文案；只保留用户做决定所需的提示、真实错误和必要状态。提交桌面/390px截图并自行目检，不用额外设计整个官网。不要用“隐私偏好保持不变”等内部规则当成功提示。

工作目录E:/moxton-ccb/runtime/worktrees/support-rebuild-shop-034，基线16d7759073cabde0bef8ec1692c9705dd3595141，分支codex/support-rebuild-shop-034；日常源仓E:/nuxt-moxton保持干净。你不是唯一参与者，不回退他人修改、不派下级、不改任务状态或其他仓。

读目标AGENTS、.codex/agents/shop-fe-dev.toml、03-guides/codex-desktop-workflow.md、docs/superpowers/specs/2026-12-03-customer-support-rebuild-design.md及plans/2026-12-03-customer-support-rebuild.md、02-api/customer-support.md顶部v2增量、north-frontend技能。

按计划SHOP-FE-034范围实现当前页面商品上下文随消息更新、服务端references商品与到货通知入口、offline-request公共邮箱/问题表单、AI关闭/等待/失败的真实状态。复用ArrivalNotifyModal/UiMaterialInput及当前风格，不重做全站。商品引用路径只验证固定本地商品路径，通知先查最新资格，不自动订阅。

允许composables/api/support.ts、useCustomerSupport.ts、CustomerSupportWidget.vue、必要locale及客服定向tests；必要商品页入口可小改pages/product/[id].vue，先告父会话。禁止改其他商品业务/支付/后台/后端，保留所有基线功能。隔离端口3686、mock所有写请求，不能访问日常实际对话/发信。完成pnpm type-check、pnpm build及最小客服专项，主会话复核与真实联调，不另派机械UI QA。证据05-verification/SHOP-FE-034/attempt-1，准确manifest/日志/截图/限制，不提交推送。

2026-12-03开发6文件冻结，13/13专项、type/build/diff-check退出0；主会话已看源码/结果/中英390截图，哈希与manifest一致无额外文件变化，进入dev_verified。复用MaterialInput及ArrivalNotifyModal，新增当前商品与引用/留言/迟到状态处理，无商品页改动。worker停3686/3086后父会话接管3686（exec88016）指3037专用真实联调，日常源仓16d7759仍干净。待后端QA及三仓真实闭环、本地集成后才completed。

## 最终本地交付

2026-12-03：13项专项、完整类型/构建通过；unslop/north、桌面与中英390px截图复核，6项准确差异。 经dev_verified完成主会话差异、真实三仓浏览器闭环及本地集成后进入completed。24项源码精准同步，2nullable列迁移/登记/Client完成，27原表原列在集成时保持，5既有商品保持。本地AI开启、日常问候真实模型回复通过，单条测试会话精确清理；原通知worker和生产配置保持。API/指南同步。

三仓实际闭环：留言→人工回复→FAQ草稿→发布→新客户真实模型查询成功；连续价格/缺货回答、商品与通知公共弹窗、刷新历史引用通过。页面/水合异常0，临时9534/3686/3037已关闭。用户9534登录401由误进独立验收库导致，已引导日常9527，原账号密码不改。

证据05-verification/CROSS-SUPPORT-REBUILD/20261203/summary.md及本任务summary.md，恢复runtime/support-rebuild-20261203/progress.md。本轮已完整开发/本地接入，无开发遗留；未运行全量测试、真实邮件/支付、生产迁移、推送部署。开发前基线已提交，本轮新实现保持未提交供审阅。
