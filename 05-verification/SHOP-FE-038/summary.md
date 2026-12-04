# SHOP-FE-038 商品列表订阅状态样式

2026-12-04，attempt1，completed / skip。仅ProductCard.vue：未订阅为橙色实心，已订阅浅绿底/绿色描边，深色适配；同一既有回执判断控制样式和文案，点击已订阅仍查看确认回执，不改业务或详情。

改前两类型背景相同已复现；改后1440中文/390英文/暗色三场景的开售/补货已订阅与未订阅样式区分、尺寸一致、成功后实时换色及回执入口全部通过。类型检查0，页面/水合异常0；3次模拟订阅完全拦截，未真实写库/发信。主会话已目检截图、复核单文件diff；日常3666/3033恢复并只读检查200。

准确命令：`node 05-verification/SHOP-FE-038/attempt-1/verify.cjs --before`与去掉--before最终均0，`pnpm type-check`0。证据attempt-1/after-result.json、daily-check.json及截图；没有全量/构建、独立QA或提交推送部署。
