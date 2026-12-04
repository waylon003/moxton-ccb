# ADMIN-FE-036 补货通知管理与冗余说明移除

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**QA_LEVEL:** smoke
**角色:** admin-fe-dev
**日期:** 2026-12-03

计划 `docs/superpowers/plans/2026-12-03-restock-notifications.md`。源仓E:\moxton-lotadmin（HEAD5b721d988f204f1f119a394bb3856010f1962076），既有入口美化、560px确认、中文映射与客服等改动保留。主会话先删除用户明确要求的3处说明，再移交唯一开发写入者。你不是唯一参与者，不回退其他改动、不派下级、不改任务状态/其他仓库/全局配置。

允许通知service/types、通知管理vue、必要商品通知入口/编辑兼容、局部中英文和app typing、对应定向测试。按north-frontend沿用NaiveUI/UnoCSS/主题，不新增库、不重做布局。

用户要求：主列表删除标题workflow说明、筛选下方scope长段、批次下方batchTip/retryTip长段；不在扩展时重新添加这些说明。必要发送确认和真实异常提示保留。

待BACKEND-037契约冻结后接入LAUNCH/RESTOCK及轮次：后台能查看缺货主动订阅者及补货批次，首次开售已发完不阻止补货发送；历史开售保持，可切换类型（使用简洁字段/控件），查询范围和实际发送范围不误导；发送仍预览和人工确认，FAILED/UNKNOWN语义保持。无需给ONLINE缺货新增手工启用开关；不要改库存或真实发信。

验证类型、定向lint和最小E2E，所有API/认证mock。覆盖类型/轮次/历史批次、预览/发送确认/失败重试/权限，中文桌面/手机无溢出，说明确实移除、560px弹窗保持。QA_LEVEL=smoke，主会话差异复核，不机械再派QA。证据 `05-verification/ADMIN-FE-036/attempt-1`，交付准确文件/命令退出码/证据/限制，不提交推送部署。

2026-12-03：主会话已删除三处主页面说明并通过 `node 05-verification/ADMIN-FE-036/attempt-1/copy-check.cjs`（退出0，无pageerror），截图copy-cleaned.png。源仓完整392文件快照在runtime/restock-round-20261203/baseline/admin；后续worker接手，保留这三处删除。v0.2合同已在API顶部冻结，详细BACKEND-037/attempt-1/contract-ready.md，可继续补货类型/轮次接入。

2026-12-03：开发7文件交付，type0、定向lint0（0错误/6条既有警告）、通知专项19/19和copy-check通过。主会话已查看范围、契约接入和桌面/手机/确认截图，三处说明删除保持，进入dev_verified；QA_LEVELsmoke不再派机械UI QA，待后端真实联调及本地集成。准确报告 `05-verification/ADMIN-FE-036/attempt-1/dev-summary.md`，清单changes.json。

2026-12-03追加：用户确认本轮分开固定开售/补货模板、保留后台预览，模板编辑后续做。开发已将RESTOCK名单优惠码及优惠码邮件状态列隐藏，LAUNCH仍显示；新增定向切换用例1/1、typecheck和两文件lint退出0（1条既有warning），证据supplement/。主会话已复核columns条件与最终7项哈希、其余385项保持。仍为dev_verified，待BACKEND-037 attempt2真实模板/零优惠码副作用联调。

2026-12-03集成补正：后端attempt2独立PASS并同步日常源仓，两轮跨仓0优惠码/2补货通知通过。父会话截图发现batch轮询为COMPLETED时名单行仍PENDING，根因loadBatch只更新卡片、名单只在send初次刷新；重新进入in_progress补最小关联修复。原worker在loadBatch同id从PENDING/PROCESSING到终态时复用loadLeads刷新一次，保留generation/disposed守卫，不做每2秒名单轮询；只增加一个专项定向用例和type/lint。证据supplement-polling/，不扩后端QA或真实发送。

2026-12-03最终：局部刷新修正专项1/1、type/lint退出0（1条既有warning），仅同批次活动→终态刷新一次；初次终态及运行中不额外刷新，请求保护保持。主会话复核源码、准确日志、最终7项哈希/其余385项保持，经dev_verified完成真实专用SQL两轮联调：批次和客户行自动更新，2轮共2通知、0优惠码，页面及水合异常0；已人工查看最终admin-round-2.png。删说明、隐藏补货优惠码列与560px确认保持，API/指南/集成记录完成，进入completed并归档。摘要05-verification/ADMIN-FE-036/summary.md。未重复独立UI QA、全量测试、真实发信、提交推送或部署。
