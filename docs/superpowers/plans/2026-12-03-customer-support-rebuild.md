# 官网客服第一阶段重构实施计划

> 执行方式：使用subagent-driven-development按仓库派遣原生worker；用户已明确批准执行。主会话维护记录，worker不再派下级、不自行提交推送。原三仓提交基线已完成，开发在独立worktree进行。

**目标：** 跑通真实模型售前问答、商品动作、离线留言和FAQ草稿闭环。
**架构：** 复用现有Koa/MySQL/Socket.IO客服系统，三个公开只读工具辅助模型，保持会话授权及人工接待；两个nullable字段承载联系邮箱与商品引用，FAQ继续原表未发布状态。
**技术栈：** TypeScript/Prisma/MySQL、Nuxt/Vue/Pinia、Naive UI/UnoCSS及既有模型网关。
**规格：** docs/superpowers/specs/2026-12-03-customer-support-rebuild-design.md。

## 全局约束

- 文档中文、PowerShell 7；north-frontend要求复用项目公共组件；不重新设计整站。
- 用户追加：后台和商城均使用unslop进行界面审美检查；少说明文案，优先清晰的动作与状态，必须目检桌面和390px截图。
- 客服/运营助手配置可分开，运营助手行为本轮保持；不把技术防御说明加到消费者流程。
- 正式任务唯一状态源，主会话更新；三个源仓保持已提交基线直到完成可控集成。
- 仅专用库合成数据与公开商品用于真实模型；最多先12个验收问题/步骤，失败修复才扩大，不循环烧token。
- 不运行全量测试，不发真实邮件/支付，不推送部署；用户本次Git授权仅用于开发前基线，新实现不自动提交。

## 重点复核

1. 真实Prisma select返回字段与mock一致，发布FAQ能进模型、未发布FAQ完全排除。
2. 当前商品追问与页面切换不丢失/串用上下文，两个并发消息不让较晚状态污染较早答案。
3. 只有实际查过的公开商品能生成按钮，历史恢复仍有引用，隐藏商品及恶意URL不能露出。
4. 离线留言同请求幂等、跨会话403、后台可接待；关闭/人工接管后迟到AI不可写回。
5. 模型关闭/无配置/超时清楚显示可用替代入口；不把“缺资料”和“服务故障”都说成同一提示。

## BACKEND-038：客服查询和模型链路

工作区runtime/worktrees/support-rebuild-backend-038，基线448b9d9。
允许修改src/services/support/SupportService.ts、SupportSocket.ts、src/routes/support.ts、src/config/index.ts、prisma/schema.prisma、prisma/migrations/20261203100000_support_assistant_rebuild/migration.sql、tests/api/support.spec.ts及新增定向客服测试。可新增src/services/support/SupportAI.ts与SupportTools.ts，各自负责模型循环和公开查询，不创建通用Agent框架。

接口消费现有员工JWT/游客令牌和商品购买资格函数，产生规格所列productId消息上下文、references、offline-request及contactEmail。

- [x] 用真实投影形状补FAQ失败复现，补当前productId无关键词仍能回答的回归；执行指定测试确认原实现失败。
- [x] 最小实现search_products、get_product_details、search_faqs，参数限制及公开投影集中在工具模块；复用getProductNotification资格，不查询任意客户/订单。
- [x] 把replyWithAI替换为有总超时/有限请求与工具次数的function calling循环；支持单纯问候不强制查数据、产品事实必须查工具；沿用最近消息历史，当前页面公开商品上下文直接提供。客服模型配置可调整，保留运营助手旧配置。
- [x] references只由工具真实结果构造，写入消息并通过HTTP/Socket返回；unknown/模型失败区分，日志只保留分类/耗时。
- [x] 用同一事务实现离线请求身份/状态/幂等、contactEmail、WAITING和客户问题；在现有领取流程中可用。
- [x] 新增迁移仅两个nullable字段。示意约束：`ALTER TABLE support_sessions ADD COLUMN contactEmail VARCHAR(191) NULL; ALTER TABLE support_messages ADD COLUMN references JSON NULL;` 实际字段SQL引用按Prisma生成。
- [x] 定向测试使用以下关键断言：`expect(promptSources.faqs).toContainEqual(publishedProjection)`；`expect(reply.references[0].productId).toBe(publicProduct.id)`；`expect(otherSessionRequest.status).toBe(403)`；同clientMessageId后数据库消息计数仍1；人工接管后AI写入数0。
- [x] 执行`npx vitest run tests/api/support.spec.ts tests/api/support-assistant.spec.ts`（仅实际新增此文件时）、`npm run build:full`、完整tsc与Prisma validate；专用库实际HTTP/Socket迁移验证，准确记录命令/退出码。
- [x] 交付实现diff/manifest、模型验证脚本（默认fake，真实模式只父会话运行）、原数据保留证据；进入独立后端QA，不能自己推进正式状态。

## SHOP-FE-034：客服的商品入口和离线留言

工作区runtime/worktrees/support-rebuild-shop-034，基线16d7759。
允许composables/api/support.ts、useCustomerSupport.ts、components/common/CustomerSupportWidget.vue、i18n/locales/en.ts/zh.ts、tests/e2e/customer-support.spec.ts及一个新增范围内测试；仅必要时商品页增加明确query入口，使用现有ArrivalNotifyModal与公共MaterialInput。

- [x] 按冻结合同增加可选references和contactEmail类型，旧消息不报错；发送时获取最新页面productId/null，不能沿用首次打开时的商品。
- [x] 展示服务端商品引用按钮及通知入口，导航使用locale路径；通知前取实际公开详情、校验最新资格并打开公共通知弹窗，客户确认才提交。
- [x] 离线时提供简短留言入口，公共邮箱/问题表单调用offline-request，生成稳定clientMessageId用于失败重试；成功呈现已收到及等待人工，不承诺自动回信。
- [x] AI关闭时不能仍标成正在AI接待；请求处理中有明确等待反馈，失败可重试/留言，人工接管停止AI状态提示。
- [x] 定向mockE2E覆盖两商品连续追问上下文、引用恢复/恶意path拒绝、缺货通知公共弹窗、中英390px、留言成功/失败重试/换号隔离；主要断言分别为最新payload.productId、公开按钮href、form控件复用、调用次数及页面错误0。
- [x] 执行`pnpm type-check`、`pnpm build`和定向客服E2E（隔离端口3686，不复用日常API写入），交付准确差异/截图/日志，QA_LEVEL=smoke。

## ADMIN-FE-037：接待留言与FAQ草稿

工作区runtime/worktrees/support-rebuild-admin-037，基线4e2bfc43。
允许src/service/api/support.ts、src/views/support-inbox/index.vue、相关本地locale/typing及tests/e2e/customer-support.spec.ts；复用Naive UI、原FAQ编辑框，不重建页面或增加自动学习平台。

- [x] WAITING列表/会话显示服务端contactEmail，领取/回复复用原流程，必要字段label简短。
- [x] admin对人工回答点击“保存为FAQ草稿”，预填相邻客户问题与该回答，打开已有编辑框供人工删去个人信息；保存强制初始published=false，发布仍原独立操作。operator不出现写入口。
- [x] references消息兼容展示，旧历史/现有权限与人工实时双向消息保持。
- [x] 定向E2E覆盖离线邮箱/问题查看→领取→回复、草稿保存请求published=false、后续发布、operator无写入口、错误恢复和窄屏；不自动请求模型做草稿。
- [x] 执行`pnpm typecheck`、改动文件eslint --no-fix、`pnpm build:test`和定向客服测试（隔离9534）；保存准确最终manifest，QA_LEVEL=smoke。

## 主会话：真实验证、集成与交付

- [x] 三仓Git基线与独立worktree已准备，保存准确提交及配置（仅private）；各仓一名worker。
- [x] 建立127.0.0.1:3307/moxton_support_rebuild_20261203专用库/账号。后端独立依赖，不能让Prisma generate改日常node_modules。
- [x] 按公开合同并行三仓开发；接口有变化先回父会话冻结再通知消费者，不各自猜测。
- [x] 后端开发完成后派独立full QA，重点复核工具/身份/并发/迁移；两前端主会话差异与定向自测复核，避免三仓重复整套QA。
- [x] 真实模型验收12个问题/步骤：中文/英文问候；当前商品价格；“它防水吗”有来源和无来源各1；两商品比较；零库存提示；预售提示；已发布质保FAQ；未发布政策排除；缺运费不编造；切换商品后追问。记录答案/来源/耗时/请求次数，失败不能计PASS。
- [x] 实际专库三仓联调验证留言→后台领取→人工回答→FAQ草稿→发布后模型可用；验证客服状态、刷新和历史引用。
- [x] 备份日常库和.env，准确新增两列迁移/登记/Client生成后集成；只调整本地客服AI设置、恢复3033/3666/9527。原通知worker和既有商品/订阅数据保持，不对真实名单执行动作。
- [x] 更新API、使用指南、任务状态/summary/STATUS/CURRENT-ROUND，记录已完成与未配置真实商业政策；不推送部署。

## 运营助手后续安排（本轮不执行）

先接商品/库存、价格和上下架、开售/补货名单预览及一次确认执行、预约客户分析；再接订单与人工发货；物流接口具备后接轨迹/运费。业务工具复用既有服务，统计口径后端计算。客服第一阶段验收后根据实际操作排下一轮，不提前铺通用框架。

## 最终交付记录

2026-12-03三任务completed，后端独立QA及validator、两前端自测与主会话复核、真实模型12步加7步反馈复测、三仓实际SQL/Socket/模型闭环通过。24项精确同步源仓、备份后2nullable列本地迁移，27原表原列保持；本地AI启用，日常单条真实问候复核并清理。临时9534/3686/3037已停，用户应使用9527/3666/3033。开发前基线已提交，后续新实现未提交推送，未生产部署或全量测试。
