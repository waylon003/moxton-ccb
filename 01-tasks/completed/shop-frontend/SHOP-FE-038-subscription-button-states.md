# SHOP-FE-038 商品列表订阅按钮状态区分

**状态:** completed
**执行模式:** codex-desktop
**当前 attempt:** 1
**QA_LEVEL:** skip
**角色:** shop-fe-dev（主会话直接执行）
**日期:** 2026-12-04

用户指出商品列表已订阅和到货通知背景色相同。仅修改E:/nuxt-moxton/components/shop/ProductCard.vue：未订阅保持品牌橙实心，已订阅使用浅绿色描边状态，深色模式适配；保留点击查看回执和既有开售/补货轮次判断。不改详情、订阅逻辑/API/文案/数据，保留既有未提交改动。基线HEAD16d7759及文件副本在05-verification/SHOP-FE-038/attempt-1/baseline/。

按north-frontend和unslop做局部样式调整，沿用UnoCSS/既有图标。最小浏览器检查1440中文、390英文及暗色下开售/补货两状态明显不同，已订阅可查看回执、mock新订阅成功后颜色即时变化；所有写请求替身，无真实订阅/发信。类型检查，不新增业务测试或运行全量/构建/独立QA。主会话差异复核后dev_verified再completed，直接接入3666，不提交推送部署。

## 结果

2026-12-04仅ProductCard.vue改动：复用既有hasSubmitted计算subscribed，同一结果控制按钮文案与样式；未订阅橙实心，已订阅浅绿/绿描边（深色为深绿底浅字），保留查看回执。没有增加图标或调整按钮尺寸。

改前开售/补货均复现两状态背景相同；改后1440中文/390英文/暗色三组、每组开售补货四卡验证通过，按钮48/50px尺寸保持；已订阅查看回执无表单，新订阅成功后状态颜色即时切换。三次提交均由替身拦截，无真实订阅/邮件。页面与水合错误0，pnpm type-check退出0，截图已目检。初轮脚本读到CSS过渡中间色、暗色initScript在documentElement建立前访问失败，已只修等待方式及DOMContentLoaded初始化，最终通过，产品不为测试放宽规则。

首次检查本地3666/3033均无监听，已按原开发命令恢复，API启动前待发/处理队列0，不触发既有邮件；日常shop/API均200、直开无水合异常。source diff复核后经过dev_verified进入completed并归档。证据attempt-1/before-result.json、after-result.json、daily-check.json及type-check.log。无API/详情/数据变化；未全量测试、构建、独立QA、提交推送或部署。
