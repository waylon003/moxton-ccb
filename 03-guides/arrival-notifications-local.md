# 到货通知本地开发与恢复

更新于2026-12-03。开发计划见 [计划](../docs/superpowers/plans/2026-12-02-arrival-notifications.md)，接口见 [API](../02-api/arrival-notifications.md)。已将验收代码同步到日常三个源仓，并完成moxton_local本地升级；隔离worktree继续保留验收来源。

## 当前交付

| 项目 | 工作区 | 结果 |
|------|--------|------|
| 后端 | `E:\moxton-lotapi` | BACKEND-037 attempt2 completed，聚焦独立QA与本地集成通过 |
| 商城 | `E:\nuxt-moxton` | SHOP-FE-032 attempt1 completed，定向自测与两轮真实专库联调通过 |
| 后台 | `E:\moxton-lotadmin` | ADMIN-FE-036 attempt1 completed，定向自测与两轮真实专库联调通过 |

## 日常环境入口与配置

后台 `http://127.0.0.1:9527/#/product`，商城 `http://localhost:3666/shop`，API `http://localhost:3033`，数据库 `127.0.0.1:3307/moxton_local`。不需要到隔离端口寻找日常功能。

最新运行状态（2026-12-03 BACKEND-036）：本地.env与下面的恢复脚本已开启ARRIVAL_WORKER_ENABLED=true，订单清理仍false。用户在后台确认的批次现在会实际处理；本轮准确两个授权测试收件人已各发送一次，provider均报告delivered。生产未改，原集成时关闭worker的记录为历史阶段。

1. 商品管理中编辑商品，将购买模式设置为「预售预约」，保持商品上架。
2. 在「到货通知」中打开「开启到货订阅」，填写「预计说明」和「准确开放时间」，点击更新。
3. 时间按浏览器所在时区输入并保存为UTC；商城列表、电脑和手机详情显示倒计时与「到货通知我」。到点不会自动开售或发信。
4. 开售后手动切换购买模式；发送通知仍需后台人工确认。原名单保留，本地已开启通知worker处理确认后的批次。

## 缺货、补货通知与邮件模板

扩展计划见[缺货通知计划](../docs/superpowers/plans/2026-12-03-restock-notifications.md)。线上购买商品保持上架、库存为0时，商城列表和电脑/手机详情自动显示「暂时缺货」及「到货通知我」，价格保留，数量及购买操作隐藏；无需切成预售或再开启预售订阅开关。补库存后恢复正常购买。

后台进入商品的「管理到货通知」，选择「补货通知」，可查看各轮主动订阅名单。补货后点击「预览邮件与名单」，核对商品及轮次，再人工确认发送；倒计时结束、切线上购买和修改库存都不会自动创建发送批次。

本轮采用两种固定模板：开售通知保留原优惠码；补货通知只展示商品主图、补货消息、购买及退订入口，补货订阅也不会发送优惠码邮件。后台按通知类型展示对应预览，补货名单隐藏优惠码列。只订阅补货的客户不会出现在「预约优惠码」名单；以后主动预约领券仍可正常领取一次。可编辑邮件模板后续再做。

每轮发送批次只通知该轮主动订阅者；发送后再次缺货可重新订阅，旧开售或补货回执不会挡住新一轮。补货订阅保留原优惠码和历史记录，全局退订保持有效。

## 通知管理入口与界面

2026-12-03 ADMIN-FE-034调整后的入口：商品列表每行点击带邮件图标的「管理到货通知」，会进入「预约优惠码 → 到货通知」并预选该商品。主界面直接展示筛选与通知名单；点击右上角「预览邮件与名单」打开侧边抽屉，在抽屉中查看邮件内容、可发送人数和排除人数，再进入发送确认。

名单按客户联系方式、商品/来源、类型/轮次、通知状态与服务商接受时间分组展示；开售名单另显示原优惠码，姓名、电话及错误摘要仍可查看。来源、通知状态、关键词筛选只用于查询名单；实际发送使用预览确认的商品、通知类型和轮次的全部符合条件客户，不按当前表格筛选或当前页收件人发送。页面没有勾选发送或自动发送功能，主列表多余说明已删除。

已有发送批次在主页面显示进度，只允许重试明确失败项。批次从排队/处理中进入终态后自动刷新一次名单，客户行状态同步，无需手动刷新。创建批次与后台处理是两个环节；本地worker已由BACKEND-036开启，界面调整本身不改变倒计时或商品开售行为。

本轮只为临时商品验证配置，验证后已删除，没有替正式商品指定开售日期。五款既有商品保持同步前状态，包括已被用户切为PREORDER的土壤演示商品；它尚无到货配置，因此需用户按上述步骤开启并设置时间。

API恢复使用 `runtime/arrival-integration-20261203/run-api.ps1`，关闭订单清理、开启到货worker；后台和商城在各日常源仓运行原dev命令。启动前先查3033/9527/3666，避免重复进程。BACKEND-037恢复后的API由exec session33812接管，监听35044、父14572，仍先核对端口和路径。后台原富文本编辑区显示问题沿用原记录，本轮验证日期保存不改变详情与规格。

## 历史隔离验收环境

合成API为 `http://127.0.0.1:3035`；商城 `http://127.0.0.1:3674/shop`；后台 `http://127.0.0.1:9533`。这些端口与原服务3033/3666/9527分开。进程运行情况是当前轮次记录，恢复时先检查端口，不重复启动或停止来源不明的进程。

API启动：

```powershell
node E:/moxton-ccb/05-verification/BACKEND-035/attempt-1/synthetic-server.cjs
```

API显式使用新空库 `moxton_arrival_test_20261202` 和邮件替身。合成商品为 `arrival-qa-preorder`、`arrival-qa-text`、`arrival-qa-online`；账号及token仅位于本地 `runtime/arrival-round-20261202/private/synthetic-server-session.json`。不要将该文件或数据库凭据发到聊天、任务文档或版本库。

商城在对应worktree运行：

```powershell
$env:NUXT_PUBLIC_API_BASE='http://127.0.0.1:3035'
$env:NUXT_PUBLIC_ENABLE_SHOP='true'
$env:NUXT_PUBLIC_ENABLE_LOCALE_SWITCH='true'
$env:PORT='3674'
$env:HOST='127.0.0.1'
node .output/server/index.mjs
```

后台在对应worktree运行：

```powershell
$env:VITE_SERVICE_BASE_URL='http://127.0.0.1:3035'
$env:VITE_HTTP_PROXY='Y'
$env:VITE_PROXY_LOG='N'
pnpm exec vite --mode test --host 127.0.0.1 --port 9533 --strictPort
```

Windows使用PowerShell7。商城因依赖junction下dev alias及HMR端口限制，当前使用已验证生产构建预览；后台不要一边运行浏览器验收一边build，生成路由文件会干扰Vite缓存。

## 邮件测试

用户授权的两个本人邮箱已各发送1封测试邮件，provider报告2/2 delivered。精确收件人及provider ID存本轮private，脱敏结果在 `05-verification/BACKEND-035/attempt-2/approved-mail-summary.json`。发送脚本默认仅预览，重复运行不会自动重复发送；不要擅自清理发送ledger重发。

邮件使用真实数羊相机主图、已有版式及合成示例优惠码，明确不代表商品开售。商品按钮指公开预售详情；退订URL为隔离测试占位，不是已上线功能。本地GET/POST退订流程已真实验证。

## 后续集成

2026-12-03本地集成已完成：37项差异同步，商城两处三方合并保留今日展示改动；moxton_local备份后执行本轮迁移并登记，原业务数据保持。来源迁移仍为 `prisma/migrations/20261202090000_arrival_notifications/migration.sql`；没有迁移生产。原独立跨仓报告为 `05-verification/ADMIN-FE-033/attempt-2/cross-review.md`，本地接入证据为 `05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md`。

真实发送需要长期稳定的 `ARRIVAL_UNSUBSCRIBE_SECRET`、商城公网地址与既有Resend配置，并显式开启 `ARRIVAL_WORKER_ENABLED`。默认关闭，后台轮询不驱动发送。上线后邮件退订URL必须指向实际部署的确认页。

补货本地接入也已完成，新增迁移为 `prisma/migrations/20261203090000_restock_notifications/migration.sql`，模板追加没有再次迁移。最终两轮证据 `05-verification/CROSS-RESTOCK/20261203/summary.md`。

当前恢复入口：`runtime/restock-round-20261203/progress.md`；原开售轮次历史入口 `runtime/arrival-round-20261202/progress.md`。未自动提交、推送、部署或对历史客户发信；未执行全量测试。
