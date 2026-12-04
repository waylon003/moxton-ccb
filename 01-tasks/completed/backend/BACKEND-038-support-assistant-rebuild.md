# BACKEND-038 客服售前工具与真实模型链路

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**QA_LEVEL:** full
**角色:** backend-dev
**日期:** 2026-12-03

工作目录E:/moxton-ccb/runtime/worktrees/support-rebuild-backend-038，基线448b9d9950b3a8afa313613e65c0c6d6a60893f9，分支codex/support-rebuild-backend-038；源仓E:/moxton-lotapi已干净提交，禁止直接写源仓。你不是唯一参与者，不回退他人修改、不派下级、不改文档中心状态/其他仓或全局配置。

先读本任务、目标AGENTS、.codex/agents/backend-dev.toml、03-guides/codex-desktop-workflow.md、docs/superpowers/specs/2026-12-03-customer-support-rebuild-design.md及同名plan（plans路径）。执行计划BACKEND-038部分；接口以规格“兼容接口”及02-api/customer-support.md顶部v2增量为准，不同意时先报告具体冲突。

允许src/services/support/、src/routes/support.ts、src/config/index.ts、prisma/schema.prisma与新增20261203100000_support_assistant_rebuild/migration.sql、对应定向客服tests、必要.env.example示例。允许两nullable列新迁移的资产及专用库验证；不改AGENT原行为/业务订单/邮件。独立npm ci，不共享Prisma生成依赖。

支持3公开只读工具，真实FAQ投影正确、当前商品连续追问与比较、客服独立模型/预算、可持久引用和offline-request。商品/政策均有来源、无中文数字正则误杀；真实模型脚本默认fake并有显式real模式，父会话运行真实网关。仅合成库moxton_support_rebuild_20261203，父会话随后提供环境；不得连moxton_local或发真实邮件/付款。

完成指定定向测试、完整build/type/Prisma校验、专用真实HTTP/Socket/迁移；不运行全量套件。证据E:/moxton-ccb/05-verification/BACKEND-038/attempt-1，交准确文件manifest/命令退出码/限制/实际结果。主会话独立QA及集成，worker不提交推送。先迅速确认合同可以实施，然后继续完整开发，不等重复许可。

2026-12-03开发交付13文件冻结，55项定向、完整build/type/Prisma、专用SQL/HTTP/Socket7组通过。真实模型首12步技术通过，父会话语义发现切页无端纠错/预售误说缺货/10s短预算，修正后按默认45s对7相关步骤真实复测并逐句通过。客服平台邮箱通知规则明确、演示简短标记。经过waiting_qa进入qa，独立support_rebuild_qa只核工具/身份/竞态/迁移及真实证据，不重复全55/前端QA。源仓448b9d9保持干净，13项manifest预检通过，待独立结论与实际三仓闭环后本地备份集成。不能将当前隔离交付视为已日常启用。

## 最终本地交付

2026-12-03：55项定向、完整build/type/Prisma、专库真实SQL/HTTP/Socket，独立QA及validator通过；真实12步初测后7步反馈复测并人工语义通过。 经qa_passed完成主会话差异、真实三仓浏览器闭环及本地集成后进入completed。24项源码精准同步，2nullable列迁移/登记/Client完成，27原表原列在集成时保持，5既有商品保持。本地AI开启、日常问候真实模型回复通过，单条测试会话精确清理；原通知worker和生产配置保持。API/指南同步。

三仓实际闭环：留言→人工回复→FAQ草稿→发布→新客户真实模型查询成功；连续价格/缺货回答、商品与通知公共弹窗、刷新历史引用通过。页面/水合异常0，临时9534/3686/3037已关闭。用户9534登录401由误进独立验收库导致，已引导日常9527，原账号密码不改。

证据05-verification/CROSS-SUPPORT-REBUILD/20261203/summary.md及本任务summary.md，恢复runtime/support-rebuild-20261203/progress.md。本轮已完整开发/本地接入，无开发遗留；未运行全量测试、真实邮件/支付、生产迁移、推送部署。开发前基线已提交，本轮新实现保持未提交供审阅。
