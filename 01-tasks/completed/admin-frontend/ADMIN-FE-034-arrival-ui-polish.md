# ADMIN-FE-034 到货通知管理界面优化

**创建时间:** 2026-12-03
**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**角色:** admin-fe-dev
**项目:** moxton-lotadmin
**优先级:** P1
**QA_LEVEL:** skip

## 执行上下文

- 工作区：`E:\moxton-lotadmin`，唯一开发写入者为本任务worker；主会话只读复核业务源码。
- HEAD：`5b721d988f204f1f119a394bb3856010f1962076`，有客服/通知与既有未提交改动，禁止清理、回退或切分支。沿用日常本地9527，不使用旧隔离worktree；改前快照证据保存后再编辑。
- 角色：`E:\moxton-ccb\.codex\agents\admin-fe-dev.toml`。
- 必读：业务AGENTS、桌面工作流、`02-api/arrival-notifications.md`、本任务；unslop和本地项目技能north-frontend及相关UI参考。
- unslop：`C:\Users\26249\.codex\skills\unslop\SKILL.md`；north：`E:\moxton-ccb\.codex\skills\north-frontend\SKILL.md`，来源North-al/north-frontend master。技能安装只在本项目，不动用户级配置。
- 证据：`E:\moxton-ccb\05-verification\ADMIN-FE-034\attempt-1\`。只主会话维护任务/STATUS/CURRENT-ROUND，worker不提交推送、不派下级。

## 用户要求与审美方向

商品列表的「到货通知」缺少按钮辨识度，通知页布局不好看；用户明确要求使用unslop和north-frontend并允许派遣worker，尽量复用项目公共库。

审查已有问题：筛选区缺少标签；所有内容顺序堆叠，预览把名单挤到下方；统计数字串成一行；表格10列1730px横向过宽；多段提示占主视觉；产品入口与其他操作混在一起且不像行动按钮。

- 产品：运营人员管理设备开售订阅名单、预览邮件并确认发送。
- 性格：清楚、务实、有秩序。
- 场景：现有SoybeanAdmin运营工作台，沿用主题与品牌色。
- 重点：可读的客户名单与真实邮件预览；主按钮是预览和确认发送。
- 特征：将「选择商品 → 查看名单 → 预览并发送」作为操作次序，状态用有文字的克制标记。

## 允许文件与实现边界

1. `src/views/preorder-discount/modules/arrival-notifications.vue`：优化页面层次/密度/筛选标签、名单列分组与状态、预览和批次布局、加载/错误/空状态。可使用抽屉或响应式两栏，但保留现有交互和testid。
2. `src/views/product/index.vue`：到货通知入口采用明确的按钮视觉、图标与行动文案（如「管理到货通知」），继续跳同一路由并预选商品。
3. `src/locales/langs/zh-cn.ts`、`en-us.ts`及必要 `src/typings/app.d.ts`：同步局部文案，解释按商品整批发送，筛选仅查名单不改变发送范围。
4. `src/views/preorder-discount/index.vue`仅在容器/标签布局确有需要时小范围调整。
5. `tests/e2e/arrival-notifications.spec.ts`：仅适配UI和证据目录，继续覆盖既有重点；不新建框架。

优先Naive UI、现有TableHeaderOperation/图标/主题token/分页hook适合时复用；不为复用强行二次封装。不新增依赖、不手写替代现有输入框/下拉/表格/按钮/分页/弹窗，不引入全局设计系统。可合并表格中相关信息到单元格（客户姓名/邮箱、来源、优惠码/投递状态等），不能丢失原有资料查看能力。

本次是界面修整，不改自动发送、倒计时、开售、名单选择或API；不添加无后端支持的勾选发送、自动发送或假开关。后台按商品整批发送的能力须明确；保留二次确认、过滤退订、FAILED-only重试与UNKNOWN提示。当前worker关闭属于已知本地配置，不能宣称开售后自动发信，不启用实际邮件worker。

## 验证与交付

1. 实施前保存准确源码快照、修改前渲染截图；按unslop依次修整间距/颜色/图标/文案/字体/布局/细节。无需图像生成或动画。
2. `pnpm typecheck`、定向 `pnpm exec eslint <本次文件> --no-fix`，最小通知专项浏览器验证。无工程配置或依赖变化，不要求构建，不跑全量套件。
3. 浏览器使用9527和合成认证/API拦截，禁止真实读客户名单、写数据库、修改商品或发信。先证明按钮能进入预选商品页面；覆盖中英桌面、390移动（表格内部滚动而整页不横溢），深色主题及预览/发送确认/进度/失败重试等保留。
4. 看最终截图，不只读代码；保留加载、空、失败、无权限、长文案的可用性。原有API调用和权限保持，差异核对其他源码哈希。
5. worker交付文件/命令/退出码/浏览器证据/截图/复用说明/未覆盖项；主会话复核。QA_LEVEL=skip，遵循项目规则不机械再派独立QA，不自动提交推送部署。

## 恢复记录

2026-12-03：主会话已读两技能、源代码和现有测试，准备本地改前快照与worker派遣；不处理前一问中提及的自动发信/勾选发送功能。

2026-12-03：worker已完成页面与入口修改，类型检查退出0、通知专项12/12通过、定向lint无错误；中英桌面、390手机、真实深色及加载/空/权限/错误/长文本检查通过。主会话已实际查看日志、截图和差异，`main-scope-review.json`确认只6项授权文件变化、其他20项既有源码和API service保持。按QA_LEVEL=skip进入dev_verified，未独立QA；待worker最终开发报告整理完后完成交接归档。直接集成日常9527，发送规则和本地worker开关保持，无API变更，使用说明已同步。主会话复核见 `05-verification/ADMIN-FE-034/attempt-1/main-review.md`。

2026-12-03：收到worker最终交付并核对命令、报告及截图，最终lint为0错误/5条既有警告。已完成本地集成复核和使用说明、summary、STATUS、CURRENT-ROUND记录，dev_verified → completed并归档。后续刷新9527商品管理，点击「管理到货通知」；截图 `after-zh-desktop.png` 为合成数据预览。未构建、全量测试、真实发信、写库或提交推送部署。
