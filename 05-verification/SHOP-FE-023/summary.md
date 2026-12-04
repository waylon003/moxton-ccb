# SHOP-FE-023 本地集成摘要

- 正式代码已从通过 QA 的 attempt 2 worktree 集成到 `E:\nuxt-moxton`，客服入口全站挂载于页面右下角。
- 在 `http://localhost:3666/` 浏览器确认按钮可见；点击后读取本地 API 配置并显示无人在线、客服邮箱和服务时段。
- 验证：客服/排班 E2E 10/10、`pnpm type-check`、`pnpm build` 通过。构建输出包含原有 CSS minify、bundle-size、过期 browsers 数据等 warnings。
- 独立 full QA 与 validator 均 PASS；合成跨仓联调覆盖访客、AI 安全答复、handoff、后台回复和登录关联。
- 集成后独立源码审查发现账号切换隔离缺陷，attempt 3 已修复：登出/切换 JWT 会断开旧 Socket、清除旧会话和消息，并阻止迟到的恢复、claim、发送、转人工与 Socket 回调写入新身份。attempt 3 独立 full QA 与 validator 均 PASS，覆盖账号 A 私聊清理、游客 claim、临时 503/403、中文 390px 面板；定向 E2E 11/11、type-check、build 通过。
- 未调用真实模型、未连接生产 API、未运行全量测试或部署。
