# SHOP-FE-035 客服与返回顶部按钮避让

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**QA_LEVEL:** skip
**角色:** shop-fe-dev（主会话直接执行）
**日期:** 2026-12-04

## 范围与方案

用户反馈当前商品页右下角AI客服入口与返回顶部按钮重叠。日常源仓E:/nuxt-moxton，HEAD16d7759073cabde0bef8ec1692c9705dd3595141，保留昨日客服重构6项未提交改动；改前baseline.json及组件副本位于05-verification/SHOP-FE-035/attempt-1/。

仅调整components/common/BackToTop.vue的位置和层级，客服入口保持右下角，返回顶部放上方并对齐右边缘；同步修正页脚颜色判断所用按钮中心位置。打开客服后不被返回顶部按钮盖住。沿用north-frontend及项目样式，不新增配置/组件/文案或依赖。

## 验证与边界

改前浏览器复现交叠；改后检查1440电脑、390手机及768/769断点，滚动显示/回顶点击、页脚配色和聊天展开后的命中区域。拦截全部写请求并使用合成客服会话，不真实写库/模型/发信。执行pnpm type-check；不新增业务测试文件、全量测试或重复构建，不派独立QA。主会话差异/结果复核后dev_verified再completed，无API变化，不提交推送部署。

## 完成记录

2026-12-04主会话直接完成。改前1440/390均复现相交；改后4尺寸场景全部通过，右边缘一致、间距16px、真实回顶点击成功，展开聊天后不被置顶按钮覆盖，页脚配色正确。初轮768断点间距仅8px，已将BackToTop手机断点与客服640px一致；最终0相交/页面错误/水合异常。pnpm type-check退出0。经过dev_verified/差异复核进入completed。

同步处理用户追加的拖动036和预览关闭037，合计5文件改动、其余267项原文件哈希保持。日常3666 SSR因HMR保留旧模板导致一次水合差异，来源核对后仅重启商城服务，最终真实商品首屏SSR模板及浏览器无差异。现商城session79446、监听19120，恢复先核对端口/来源。API3033保持，未写库/调模型/发信/全量测试或推送部署。证据attempt-1/before-result.json、after-result.json、scope-review.json和type-check.log。
