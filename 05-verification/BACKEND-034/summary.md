# BACKEND-034 本地集成摘要

- 正式代码已从通过 QA 的 attempt 3 worktree 集成到 `E:\moxton-lotapi`，文件 SHA-256 与 worktree 一致；API 合同保持 v1.3。
- `npx prisma generate`、`npx prisma migrate deploy` 应用于 `127.0.0.1:3307/moxton_local`。表数由 19 增至 23，仅新增客服四表；旧表与既有业务记录未被该迁移修改。迁移历史已确认成功。
- 开发 `.env` 启用客服并保持 AI 关闭，CORS 加入本地商城和后台源；`.env.production` 前后 SHA-256 一致。
- `GET /support/config` 返回 200，报告 `enabled=true`、`aiEnabled=false`、`online=false`。Socket 合成消息收到本地安全答复后，临时会话已清理。
- 验证：客服定向测试 40/40、完整 TypeScript、build、Prisma validate 均通过；独立 full QA 与 validator 均 PASS。
- 数据处理说明：曾临时生成迁移前全库 SQL 转储；发现该文件包含副本既有业务行后立即删除，没有查看行内容或将其外传。迁移为新增表，不需要保留该转储。
- 未连接生产库、未调用真实模型、未访问真实客户资料、未运行全量测试、未提交或部署。
