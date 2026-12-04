# ADMIN-FE-035 购买模式中文映射与确认弹窗宽度

**创建时间:** 2026-12-03
**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**角色:** 主会话直接执行
**QA_LEVEL:** skip

## 需求与范围

用户指出邮件预览提示出现ONLINE、商品详情购买模式未映射中文。现有列表/编辑使用 `src/views/product/types.ts` 的PURCHASE_MODE_OPTIONS，但只读详情直接输出原枚举；预览说明为locale硬编码ONLINE。

只修改 `E:\moxton-lotadmin\src\views\product\modules\product-reference-detail.vue` 与 `src/locales/langs/zh-cn.ts`、`en-us.ts`。详情复用现有三项中文选项，缺失值保持横线；预览提示使用自然语言描述线上购买，保留既有价格、库存、上架要求。无接口、后端、实际邮件模板或发信规则变化，不扩大为全站国际化改造。

基线HEAD `5b721d988f204f1f119a394bb3856010f1962076`，在既有改动上增量修正，改前源码快照保留。QA_LEVEL=skip，无独立QA。证据 `05-verification/ADMIN-FE-035/attempt-1/`。

## 验证

类型检查、三个改动文件定向lint、真实浏览器合成API查看三种购买模式中文标签和空值，以及中英预览提示不出现ONLINE。无真实客户请求或数据库写入，不跑全量测试、不构建或推送部署。

## 用户追加：确认弹窗过宽

用户在执行中反馈确认弹窗横跨整个屏幕。保留原中文映射任务，追加 `src/views/preorder-discount/modules/arrival-notifications.vue` 的局部尺寸修正：复用项目商品编辑弹窗的内联style方式，将卡片宽度设置为 `min(560px, calc(100vw - 32px))`，删除未作用到Naive传送卡片的scoped宽度规则。保留主题变量、自然高度、内容及二次确认行为；验证2048/1440/390下弹窗居中、限宽、按钮可达且不创建发送批次。

## 交付记录

2026-12-03：in_progress → dev_verified。主会话完成四文件改动、类型检查、定向lint及浏览器检查；改前分别准确复现原枚举和弹窗过宽。最终三种购买模式和缺失值、两语言预览提示、三视口居中限宽通过；2048/1440为560px，390为358px。页面异常0，其他24项源码保持；类型退出0，lint退出0（0错误/1条尺寸样式警告）。合成API、未实际发送或改商品。主会话已复核源码与截图，详细交付 `05-verification/ADMIN-FE-035/attempt-1/dev-report.md`。

2026-12-03：完成本地9527集成、证据、summary及恢复记录，dev_verified → completed并归档。无接口合同变化；未全量测试、构建、发信、写库或推送部署。
