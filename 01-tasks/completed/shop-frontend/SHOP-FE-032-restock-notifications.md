# SHOP-FE-032 官网在售缺货通知

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**QA_LEVEL:** smoke
**角色:** shop-fe-dev
**日期:** 2026-12-03

计划 `docs/superpowers/plans/2026-12-03-restock-notifications.md`，依赖BACKEND-037契约冻结。源仓E:\nuxt-moxton（HEAD6210ef691a06d12d969d9b5f4e9536c2ade5738e），已有客服、通知、模拟商品UI等改动保留。单一写入者，直接本地源仓增量实现；改前完整快照由父会话保存。

范围：共享utils/arrival和types、通知API/弹窗/本机回执、ProductCard/ProductInfo/ProductInfoMobile及商品页加购guard、必要中英文与定向E2E。复用MaterialInput及现有风格，读取north-frontend；不改后台后端/全局配置/任务状态，不派下级，不回退他人修改。

ONLINE上架且stock0：保留价格，显示暂时缺货和到货通知，隐藏数量与购买操作，不能发加购请求；库存恢复自动正常购买。PREORDER仍原倒计时/订阅；INQUIRY和下架保持。RESTOCK不显示开售倒计时。订阅提交kind及轮次键按冻结契约，本机存储区分开售/补货轮次，旧product-only回执不能挡住首次补货，补货新轮可再订阅；SSR和storage异常保持。无待定架构或无后台支持的假交互。

验证类型检查及最小定向浏览器，mock所有写请求、不能真实发信/订阅/付款。测试覆盖库存0/正数、列表/电脑/手机、同轮去重与下轮、新旧模式、中英/SSR和错误恢复。不跑全量测试；无工程变化不要求构建。QA_LEVEL=smoke，父会话按实际风险决定是否独立QA。证据 `05-verification/SHOP-FE-032/attempt-1`。交付文件、准确命令退出码、自测证据和限制，不提交推送部署。

2026-12-03：已冻结v0.2合同，详见API顶部及BACKEND-037/attempt-1/contract-ready.md，可开始实现。源仓完整270文件快照在 `runtime/restock-round-20261203/baseline/shop`，清单在 `shop-manifest.json`。

2026-12-03：开发交付13改1增，其他257项基线保持；type0、7项定向浏览器全部通过（15.4s），控制台/水合/5xx异常0。主会话已查看源码范围、日志及桌面缺货截图；QA_LEVELsmoke不另派重复UI QA，进入dev_verified，待真实v0.2后端及本地集成。交付报告 `05-verification/SHOP-FE-032/attempt-1/dev-report.md`。3684/3685替身测试服务已停，日常3666未停。

2026-12-03最终：BACKEND-037 attempt2最终合同已接入日常3033；主会话使用日常3666/9527桥接专用3036真实SQL+假邮件，两轮缺货→订阅→补库存购买→人工发送→再次订阅通过，旧回执不挡新轮，0优惠码邮件/2补货通知，页面和水合异常0，无加购请求。最终14项哈希及其余257项保持。专用服务已停、合成数据精确清理，日常5商品保持；API/指南及集成记录完成，由dev_verified进入completed并归档。证据05-verification/CROSS-RESTOCK/20261203及本任务summary.md。未独立重复UI QA、全量测试、真实发信、提交推送或部署。
