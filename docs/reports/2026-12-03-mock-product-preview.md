# 本地工业商品模拟内容与预览

日期：2026-12-03。用户要求在后台新建接近真实工业商品的模拟内容，并明确视频可使用任意公开素材，只需能够在网站内直接播放。

## 已创建的数据

在日常本地后台对应的 `127.0.0.1:3307/moxton_local` 中，通过现有分类与商品管理 API 新增一个「工业与农业物联网（演示）」分类、三款商品。商品名称带「演示」，价格、库存与包装组合为模拟内容。

| 商品 | 商品 ID | 模式 | 演示标价 | 库存 |
|------|---------|------|----------|------|
| EM500-SMTC 无线土壤温湿度与电导率监测仪 | `cmx6xmkw90003vfpwlg7i0jac` | 线上购买 | $399，原价 $459 | 24 |
| EM300-TH 工业级无线温湿度传感器 | `cmx6xmkx00004vfpw8n1ms9lx` | 线上购买 | $149，原价 $179 | 36 |
| UG65 八通道 LoRaWAN 工业物联网网关 | `cmx6xmkxe0005vfpwjbx9dq3g` | 仅咨询 | 不标价 | 0 |

金额沿用当前网站的显示方式，不代表厂家报价。每款包含三张产品/方案图片、简介、核心卖点、应用场景、十项技术参数、安装步骤、包装清单、三项常见问题与演示交付说明。

## 查看入口

- [后台商品管理](http://127.0.0.1:9527/#/product)：搜索「演示」，或选择新分类。
- [商城商品列表](http://localhost:3666/shop)。
- [土壤监测仪详情](http://localhost:3666/product/cmx6xmkw90003vfpwlg7i0jac)。
- [温湿度传感器详情](http://localhost:3666/product/cmx6xmkx00004vfpw8n1ms9lx)。
- [物联网网关详情](http://localhost:3666/product/cmx6xmkxe0005vfpwjbx9dq3g)。

这些商品位于日常本地库，不在昨日到货通知的专用验收库，因此查看使用9527/3666，不使用9533/3674。

## 公开资料来源

技术参数依据以下厂家公开页面改写为中文，产品图片直接引用厂家公开地址；页面中保留来源和演示标记，没有包装成 Moxton 自研设备。

- [Milesight EM500-SMTC](https://www.milesight.com/iot/product/lorawan-sensor/em500-smtc)。
- [Milesight EM300-TH](https://www.milesight.com/iot/product/lorawan-sensor/em300-th)。
- [Milesight UG65](https://www.milesight.com/iot/product/lorawan-gateway/ug65)。

视频最终使用详情富文本中的原生 `<video controls playsinline>`，不嵌入 YouTube，也不自动播放。

- 土壤监测仪、网关：[厂家公开灌溉场景动画](https://www.milesight.com/static/pc/en/product/product/lorawan-sensor/em500-smtc/4-smart-irrigation.mp4)，约10.2秒。网关页面明确标为场景演示，不称为该型号实拍。
- 温湿度传感器：[MDN 公开花卉短片](https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4)，约5.055秒。明确标为播放测试素材，不称为产品性能演示。

厂家MP4放在iframe中会被其 `frame-ancestors` 策略阻止；YouTube自动化播放要求登录，均已替换。W3C动画素材未通过当前浏览器解码验证，也未保留到最终商品中。最终原生MP4已实际播放及暂停验证。

## 已执行的检查

工作记录与脚本位于 `runtime/mock-products-20261203/`，本地登录令牌仅保存于其 `private/` 子目录，不放入文档或聊天。

1. 本地连接断言为 `moxton_local`、3307，并核对现有HTTP商品与本地数据库一致后才执行新增。
2. 通过现有API创建后回读核对三款商品的名称、富文本、图片、购买模式与演示标记；媒体调整只更新本批次已登记ID。
3. 浏览器验证三款商品在后台列表与编辑表单中存在，商城详情与主图加载正常。
4. 三款原生视频均实际进入播放状态，播放时间推进、时长有效、无媒体错误，并成功暂停；最终 `readyState=4`。
5. 三款详情在390px宽度下页面总宽同为390px，没有横向溢出。
6. 两款原商品及原分类与新增前快照逐项一致，未覆盖既有商品。

最终命令 `node runtime/mock-products-20261203/verify-browser.cjs` 退出0；结果在 `browser-result.json`。截图包括 `admin-products.png`、`shop-*-top.png`、`shop-*-video.png`、`shop-*-mobile.png`。此前素材尝试和诊断记录不作为最终通过依据。

## 剩余问题与范围

- 当前9527后台编辑弹窗的富文本编辑区域没有渲染出 `.ql-editor`，因此不能声称后台富文本编辑功能验收通过。商品详情数据已保存，商城可正常显示；检查时没有点击「更新」，本轮没有修改业务代码。
- 原生视频直接写入商品 `content`；现有Quill编辑器未验证对原生video标签的编辑保存保留能力，恢复编辑器后需另行核对，避免保存时丢失视频。
- 图片和视频仍引用外部公开地址，后续可用性取决于来源站点；正式素材就绪后替换。
- 本轮没有发信、支付、访问客户记录、迁移数据库、修改商品页面源码、提交推送或部署，也没有运行全量测试。

下次入口：打开上述本地链接查看效果；如要清理，仅按 `runtime/mock-products-20261203/created.json` 的三个商品ID和新分类ID处理，不按名称批量清理。没有自动删除这些演示商品。

## 后续调整：仅模拟商品使用参数表

用户确认精简方案后，任务 `SHOP-FE-025` 将三款演示商品的购买区域改为4行核心参数表，详情中的10项完整参数改为带行标题的两列表格，并提供「查看完整技术规格」锚点链接。桌面与手机共用展示组件；只有该演示批次且具有核心参数配置的商品采用新样式，其他商品继续原展示。

演示数据仅修改content和metadata，原specifications、图片、视频、价格和库存保留。原两款商品数据、购买区域文本以及12项既有源码改动逐项保持。三款×两种宽度的定向浏览器检查通过，类型检查通过；详细命令与证据见 `05-verification/SHOP-FE-025/attempt-1/dev-report.md`，截图在 `runtime/mock-products-20261203/spec-table/`。首次数据创建没有改页面代码；本次额外增加一个演示组件，并分别接入桌面与手机商品信息组件。

后续用户要求取消「查看完整技术规格」链接，并指出电脑底部购买按钮被页脚遮住。`SHOP-FE-026` 已删除链接，仅模拟商品侧栏提高层级，修复页脚覆盖；参数表和全部商品数据保持。9个展示场景、按钮命中/点击预检、原商品保持及类型检查通过，记录见 `05-verification/SHOP-FE-026/attempt-1/dev-report.md`。当前效果以此追加修正为准。
