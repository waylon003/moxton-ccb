# 技术任务：独立站客服后端

**任务ID:** BACKEND-034  
**创建时间:** 2026-11-05  
**状态:** completed
**执行模式:** codex-desktop  
**当前 attempt:** 3
**角色:** backend-dev / backend-qa  
**项目:** moxton-lotapi  
**优先级:** P1  
**技术栈:** Koa + TypeScript + Prisma + MySQL + Socket.IO v4  
**QA_LEVEL:** full

## 执行上下文

- 工作目录：E:\moxton-ccb\runtime\worktrees\backend-customer-support-034
- 基线：e183fde14b67d6eb705a8fff3b8558cd33bc9b96；源工作区干净，未提交改动无须搬运。
- 分支：codex/customer-support-backend
- 允许范围：Prisma 客服模型/新增 migration；后端客服路由、控制器、服务、Socket.IO server 接线、客服配置；package manifest/lock；客服定向测试。不得改用户、订单、支付及内部运营助手行为。
- 依赖：已批准规格 docs/superpowers/specs/2026-11-05-ai-customer-support-design.md、实施计划 docs/superpowers/plans/2026-11-05-ai-customer-support.md 与冻结的 E:\moxton-ccb\02-api\customer-support.md v1。
- 不访问本地克隆客户数据库，不调用真实模型；不得运行 migration，不提交/推送/部署，不改正式任务状态。
- 证据：各轮记录分别保存在 `E:\moxton-ccb\05-verification\BACKEND-034\attempt-1`、`attempt-2`、`attempt-3`；本地证据不得含凭据或客户数据。
- attempt 1、2 独立 QA 为 FAIL；attempt 3 开发、主会话差异复核和独立 full QA 均通过，validator `valid=true`。最终合同为 `E:\moxton-ccb\02-api\customer-support.md` v1.3。QA 证据见 `E:\moxton-ccb\05-verification\BACKEND-034\attempt-3\`。主会话负责后续集成记录，不得自行更新其他任务状态。

## 概述与范围

实现持久会话/消息、游客凭证和登录关联、客服共享队列、在线心跳、双语 FAQ、admin-only 删除审计、面向公开商品/FAQ 的云模型回答及 Socket.IO 实时消息。

不做附件/语音、订单查询、外部网页工具、文档向量检索或离线留言。关闭会话无自动过期。

## 验收标准

- 游客高熵会话凭证仅能访问所属会话；登录关联验证会话凭证且拒绝关联到不同账号。
- admin/operator 可读队列、领取和回复；只有 admin 可转派、维护 FAQ、永久删除；原子领取保证并发下仅一人成功。
- 消息先持久化后 ack；clientMessageId 幂等；断线后按游标补齐；数据库故障不确认成功。
- 实时人工状态要求显式 available 且连接心跳有效；无人在线时 handoff 返回不可接待，不建立排队状态。
- AI 单独开关默认关闭；仅查询上架且未删除的商品公开投影和已发布 FAQ；无来源的商品/政策内容返回固定不确定答复并给人工选项。模型调用 mock，超时/无效回复失败安全。
- 会话删除在事务中删除消息正文并写无正文审计记录；没有自动清理任务。
- API 错误统一响应，不记录会话令牌、聊天正文、上游模型正文或密钥。
- 通过目标 Vitest、完整 TypeScript 检查、构建、Prisma validate、diff check；独立 QA contract/network/failure_path 均 PASS 并 validator valid=true。

## 相关文档

- E:\moxton-lotapi\AGENTS.md
- E:\moxton-ccb\03-guides\codex-desktop-workflow.md
- E:\moxton-ccb\docs\superpowers\specs\2026-11-05-ai-customer-support-design.md
- E:\moxton-ccb\docs\superpowers\plans\2026-11-05-ai-customer-support.md

## QA 历史与修复记录

- attempt 1 独立 QA：FAIL；`result.json` validator 返回 `valid=false`。定向测试、类型检查和 Prisma validate 均通过，但未覆盖下列核心行为。
- 阻断：HUMAN 客户消息被拒绝；无来源羊只常识不调用模型；客服无法按游标读取已授权会话历史；模型请求无近期上下文；英文会话模型失败提示为中文。
- attempt 2 按 RED→GREEN 修复以上行为，合同以 `02-api/customer-support.md` v1.2 为准。QA 通过后重新执行 backend full QA 和 validator。
- attempt 2 QA 新发现：非负责人 operator 可关闭他人会话、AI 当前问题重复进入 prompt、数据库故障回退可能抛错、客户历史投影泄漏内部字段。attempt 3 仅修复这四项并重新 full QA。
- attempt 3 独立 full QA：PASS，validator `valid=true`。定向 40/40、完整 TypeScript 检查、构建、Prisma validate 和 diff check 通过；限制为未运行全量测试、真实 MySQL/模型/生产网络或迁移。证据：`05-verification/BACKEND-034/attempt-3/result.json`。
- 合成跨仓联调已通过：游客/登录会话、REST/Socket、handoff/claim、operator/admin FAQ 权限和离线 handoff 409 均有脱敏证据 `05-verification/CROSS-CUSTOMER-SUPPORT/cross-browser.json`。
- 跨仓接口复核观察：员工队列 REST 返回按状态筛选的会话摘要，operator 前端将其过滤为等待队列及本人会话摘要；聊天正文仍由 `/admin/sessions/:id/messages` 服务端负责人门禁保护。摘要不含客户身份或聊天正文。若未来扩展摘要字段，先评估并在服务端执行角色/负责人过滤。
- 2026-11-06 本地集成：源仓文件与 attempt 3 worktree SHA-256 一致；在 `127.0.0.1:3307/moxton_local` 执行 `npx prisma migrate deploy`，只新增四张客服表，既有 19 张表保持不变。客服定向测试 40/40、完整 `tsc`、`npm run build`、Prisma validate 通过。
- 本地 `.env` 仅启用客服功能并保持 `SUPPORT_AI_ENABLED=false`，允许来源限于本地商城/后台；生产 `.env.production` 未改。`/support/config` 返回 200，合成 Socket 消息收到安全答复并已清理合成会话。
- 迁移前曾临时生成包含数据库既有记录的全库 SQL 转储；发现范围过大后立即删除，未检查其中记录内容。迁移仅新增表，未改动现有业务数据。
