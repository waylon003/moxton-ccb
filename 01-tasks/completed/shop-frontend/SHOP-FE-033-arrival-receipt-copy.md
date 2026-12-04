# Tech-Spec: 精简到货订阅成功文案

**任务ID:** SHOP-FE-033
**创建时间:** 2026-12-03
**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**角色:** shop-fe-dev（主会话直接执行）
**项目:** nuxt-moxton
**优先级:** P3
**QA_LEVEL:** skip

## 执行上下文

工作目录E:\nuxt-moxton，HEAD6210ef691a06d12d969d9b5f4e9536c2ade5738e；保留之前客服、演示商品、开售及补货通知改动。本轮只改i18n/locales/zh.ts和en.ts两个回执字段，改前副本在05-verification/SHOP-FE-033/attempt-1/baseline；不用新worktree或子代理。

## 问题与方案

用户指出补货订阅成功后“已有优惠码和通知偏好保持不变”冗余。该句是内部兼容处理说明，删除中英文补货回执和同一弹窗开售回执中的相同句尾，保留下一步通知及原开售优惠码信息。调用方为公共ArrivalNotifyModal，字段名不改。

## 验收与边界

- 中文补货回执仅为“商品补货后将通过邮件通知您。”，英文保持相同简洁语义。
- 开售回执同步去掉同类冗余句尾；其他文案、组件和业务逻辑保持。
- 执行两个语言模块语法解析及精确差异检查，确认只改四项字符串、字段和其余值保持；核对公共弹窗原文件哈希。
- 仅文案调整，不新写业务测试、不跑全量测试或真实订阅发信。无API变更；主会话复核后dev_verified再completed。

## 结果与恢复

2026-12-03：经planned/ready/in_progress完成两语言共四项字符串精简。执行内联node语言模块语法解析、对象精确差异与组件哈希检查，退出0：字段和其余文案保持、ArrivalNotifyModal原文件保持。证据05-verification/SHOP-FE-033/attempt-1/verification.json。主会话复核后经dev_verified进入completed并归档。无接口文档变化，直接由日常3666 HMR生效，后续刷新查看；无剩余事项。

仅文案变更，未新写测试、运行类型全量检查/业务浏览器/全量测试、真实提交发信、提交推送或部署。
