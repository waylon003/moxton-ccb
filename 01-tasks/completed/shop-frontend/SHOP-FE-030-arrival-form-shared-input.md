# SHOP-FE-030 到货通知表单复用公共输入组件

**任务ID:** SHOP-FE-030
**状态:** completed
**当前 attempt:** 1
**执行模式:** codex-desktop
**QA_LEVEL:** skip
**执行方式:** 主会话直接执行
**日期:** 2026-12-03

## 需求与范围

用户指出官网表单未复用项目公共组件。检查发现最近新增的到货通知弹窗使用四个原生input及独立样式，而预约、咨询、结账、登录和注册已使用MaterialInput。本次修正到货通知弹窗的遗漏，不扩大为全站表单重构。

- `E:\nuxt-moxton\components\shop\ArrivalNotifyModal.vue`：四个字段改用UiMaterialInput，删除重复输入框样式；保留标签关联、类型、必填、长度上限、自动填充、提交中禁用及请求逻辑。
- `E:\nuxt-moxton\components\ui\MaterialInput.vue`：补齐name、autocomplete、maxlength可选属性并直接绑定实际input，保留所有既有API和外层class行为。其余调用者自动兼容。
- 不改通知接口、数据库、倒计时或其他表单业务逻辑。

基线HEAD：`6210ef691a06d12d969d9b5f4e9536c2ade5738e`。源工作区既有改动保留，执行前生成组件及源码快照；直接接入日常3666，无worktree切换。

## 验证

类型检查；本地浏览器定向检查中英桌面/手机、MaterialInput标签/焦点/绑定、必填与非法邮箱、四字段长度和自动填充、提交中禁用、错误重试及成功提示。写请求全部由浏览器替身拦截，不真实订阅或发信。检查登录/注册自动填充属性落在实际input上，避免共享组件变更影响既有表单。源码及商品配置保持检查。

QA_LEVEL=skip，主会话自测与差异复核；不运行全量测试、真实发信或支付，不推送部署。证据：`05-verification/SHOP-FE-030/attempt-1/`。

## 实施与验证

已按范围修改两组件，无新依赖。四个UiMaterialInput保留原id/标签关联及全部原生约束；公共组件仅新增三个可选属性和对应绑定，外层class及浮动标签实现保持。到货通知script逐字符保持。

- 改前自动填充检查退出1：登录页声明autocomplete=username，但实际input无该属性，属性落在外层；修正后通过。
- `pnpm type-check`退出0。
- `node 05-verification/SHOP-FE-030/attempt-1/verify.cjs`最终退出0：1440英文、390中文通知弹窗，四字段绑定、必填/非法邮箱、191/100/100/30长度约束、自动填充、可选字段提交、409/429/断网恢复、提交中禁用、成功提示、Escape关闭及焦点恢复通过。登录/注册自动填充属性正常。
- 所有8次测试提交由浏览器替身响应，没有真实订阅；页面错误0、水合错误0，商品API不变，其他22项既有源码哈希保持。截图已人工查看。
- 初次浏览器脚本在客户端挂载前点击SSR按钮，补充等待已有倒计时挂载；第二次发现验证脚本预期英文错误短语与现有翻译不一致，仅修正脚本。未为这两个脚本问题修改业务逻辑。

2026-12-03：in_progress → dev_verified，主会话完成自测和差异复核。已集成日常商城3666，无API契约变化；未构建、全量测试、真实发信、写库、提交推送或部署。详情见 `05-verification/SHOP-FE-030/attempt-1/dev-report.md`。

2026-12-03：完成本地集成复核、证据及状态交接，dev_verified → completed并归档。
