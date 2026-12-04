# BACKEND-036 本地到货通知排队恢复

**日期:** 2026-12-03
**状态:** completed
**当前 attempt:** 1
**执行模式:** codex-desktop
**执行方式:** 主会话直接执行
**QA_LEVEL:** smoke

## 原因与授权

用户已在后台确认发送，截图显示两封一直PENDING。已核对本地3033进程、服务实现、`.env`及恢复脚本：ARRIVAL_WORKER_ENABLED=false，批次创建正常、消费进程关闭。两个收件人均为用户此前明确授权可用于测试的本人邮箱；当前批次每项attempts=0，providerMessageId和sendStartedAt为空，无其他待处理批次或授权邮箱外待处理收件人。本次沿用已存在的测试投递授权和用户后台确认，不向其他人发送。

## 范围

- 本地后端 `.env` 仅ARRIVAL_WORKER_ENABLED改为true，保留其他变量和生产配置。
- 文档中心 `runtime/arrival-integration-20261203/run-api.ps1` 恢复脚本同步true，订单清理保持false。
- 来源核对后重启本地3033后端，使现有到货worker消费已确认批次；检查这两封状态与服务商结果。不得手工改成功状态、重复发已接收邮件或启用其他后台任务。
- 不改业务源码、数据库结构、商品/库存、名单和发送规则，不推送部署。

只允许 `127.0.0.1:3307/moxton_local`，准确商品ID和批次及provider信息保存private；原始配置快照不公开。证据：`05-verification/BACKEND-036/attempt-1/`，运行与私有记录 `runtime/arrival-worker-recovery-20261203/`。

## 验证

启用前检查授权范围、队列和配置；重启后health、worker消费、两封provider接收/投递、批次统计和重复轮询不重发；原有其他源码/生产配置保持。仅操作修复，无业务代码变更，不跑全量测试或重复构建。QA_LEVEL=smoke，主会话复核实际运行结果，无需机械再派QA。

## 结果

2026-12-03：来源核对后停止旧本地3033管理进程2320和监听进程2036；备份配置后，仅将.env及恢复脚本ARRIVAL_WORKER_ENABLED改为true并恢复后端。新监听进程16076，exec session31596；恢复时仍以端口/路径为准。

两封既有PENDING由原有worker真实消费，批次COMPLETED、pending0、accepted2，两封provider均返回delivered；每项attempts=1，后续复查provider ID与attempts保持。无其他待处理批次或授权邮箱外收件人。health200，业务源码18项和.env.production SHA256保持，其他.env键保持，CLEANUP_JOB_ENABLED=false。

`node runtime/arrival-worker-recovery-20261203/check.cjs`及复查退出0；配置/源码保持检查退出0。QA_LEVEL=smoke由主会话核对真实运行回执，不再派独立QA。无业务代码或结构变化，未全量测试、构建、推送部署；准确证据 `05-verification/BACKEND-036/attempt-1/dev-report.md`。in_progress → dev_verified。

2026-12-03：真实回执、重复检查、配置及源码保留、本地health和恢复入口已复核；API/本地说明/summary/STATUS/CURRENT-ROUND同步，dev_verified → completed归档。后续刷新后台可见批次已完成，两个测试邮箱检查收件箱；不要重复创建或重发本批。
