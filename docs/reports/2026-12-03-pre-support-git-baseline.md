# 客服重构前Git基线

用户要求开发前先提交三个业务项目，2026-12-03已完成本地提交，三个源仓git status --porcelain均为空，未推送。

| 仓库 | 分支 | 提交 |
| --- | --- | --- |
| E:/moxton-lotapi | master | 448b9d9950b3a8afa313613e65c0c6d6a60893f9 |
| E:/nuxt-moxton | master | 16d7759073cabde0bef8ec1692c9705dd3595141 |
| E:/moxton-lotadmin | main | 4e2bfc432d7a79d2510e6b274b2592a1a1ad3ed9 |

后端30文件、商城27文件、后台29文件进入各自提交。后端此前被忽略的6份SQL迁移源文件纳入版本；只保存资产，没有在本步骤执行迁移。后台test-results/.last-run.json是运行产物，只取消跟踪，本地文件与备份保持。没有纳入.env、凭据、SQL数据库导出或运行日志。

执行后端完整tsc、商城pnpm type-check退出0，后台提交hook执行pnpm typecheck及提交消息校验通过，三个git diff --cached --check退出0。没有运行全量套件；这次提交是当前可恢复快照，包含已知待修的客服FAQ投影问题/AI默认关闭及运营助手能力限制，不把提交成功称为这些问题已解决。

准确文件快照、哈希、提交日志和前后HEAD记录在runtime/pre-support-baseline-20261203/。后续客服开发使用三个codex/support-rebuild-*独立分支及worktree，用户本次授权不等于自动推送或提交下一轮实现。
