# 商品到货通知 API（开发合同）

更新时间：2026-12-03。状态：v0.1已实现，后端attempt2、商城attempt1、后台attempt2独立QA及validator均通过；已同步三个日常源仓并完成moxton_local迁移，9527/3033/3666实际联调通过，未部署生产。使用现有 `{code,message,data,success,timestamp}` envelope。名单/预览/批次为admin/operator认证接口，其他接口公开但不返回客户记录或优惠码。BACKEND-036已开启日常本地通知worker并完成两个授权测试邮箱实际投递；接口和生产配置保持。

## v0.2 补货扩展合同（2026-12-03已本地集成）

本节是BACKEND-037/SHOP-FE-032/ADMIN-FE-036的统一新增合同；下面v0.1字段和权限保留，冲突时以本节为准。当前冻结依据 `05-verification/BACKEND-037/attempt-1/contract-ready.md`，完整字段说明随该文档，不允许前端猜测通知轮次。

- 通知类型kind为LAUNCH/RESTOCK，旧请求省略kind默认LAUNCH，LAUNCH固定round1。RESTOCK只针对上架、未删除、ONLINE且stock<=0的主动订阅者，不依赖预售arrival.enabled；原预售资格保持。
- 公开商品列表/详情等新增 `arrivalNotification:{kind:'LAUNCH'|'RESTOCK'|null,round:number|null,subscriptionKey:string|null,canSubscribe:boolean}`。key为`${productId}:${kind}:${round}`，无资格时前三项null。补库存后不可订阅并恢复购买，不改购买模式。RESTOCK不展示开售倒计时。
- RESTOCK当前开放轮次=该商品已创建RESTOCK批次最大round+1，初始1；人工补货创建批次固定并关闭该轮，下一轮缺货可重新订阅。没有执行发送的反复库存变动仍归同一等待轮。事务内锁同一商品，订阅与批次快照并发安全。
- subscribe新增可选kind/round；前端提交商品返回值，轮次过期409；响应增量为 `{status:'RECEIVED',kind,round,subscriptionKey}`。统一公开响应保持。RESTOCK订阅不发送优惠码邮件；LAUNCH/原预约保留主动一次领券规则，已发过的码不重复发送，全局退订不被清除。
- admin/leads新增kind/round参数。RESTOCK不传round可返回各轮订阅行；每行增kind/round/subscriptionKey/leadId，RESTOCK行id为订阅ID，LAUNCH仍leadID。状态/时间/错误必须对应行的类型轮次。origin仍LEGACY/SUBSCRIPTION。
- preview query与batches body新增kind/round；RESTOCK省略round选最新有订阅轮次，没有则最新批次，否则1。preview返回原字段+kind/round/subscriptionKey，counts只计该轮；create返回batchId及同样三字段。前端提交preview给出的kind/round，不按列表查询结果发送。每商品/kind/round唯一，同轮重复返回旧批次。
- batch详情增加kind/round/subscriptionKey；retry保持原行为，仅FAILED重新排队。LAUNCH和RESTOCK使用两种固定模板，后台按类型预览。RESTOCK邮件只含主图、补货消息、购买和退订入口，不含优惠码、折扣、有效期或领券引导；LAUNCH保留原开售模板。本轮不新增模板编辑器。
- 新增kind/round非法400，LAUNCH非1轮400；subscribe/create写入在无资格或过期/未来/无订阅轮时409。GET名单查询合法但无记录的轮次返回200空列表，GET预览合法未来/无订阅轮返回200、canSend=false及空计数；旧轮可读历史，格式非法仍400。管理员权限保持。
- schema新增lead.launchSubscribed默认true保留旧开售名单，仅RESTOCK新lead为false；新增RestockSubscription的productId/leadId/round唯一。ArrivalBatch新增kind/round默认LAUNCH/1，替换商品唯一索引为组合唯一。旧批次ID、收件记录、优惠码不改。
- 仅补货新lead内部沿用必填码字段，`emailStatus=NOT_REQUESTED`代表未请求优惠码，不等于已发送；RESTOCK名单不展示优惠码及优惠码邮件列。原已有码及其状态不改。后来有效主动LAUNCH领券可沿用原码，并发仅一次取得发送资格。此规则覆盖早期attempt1补货首次发码的实现与证据，最终按attempt2验证。

BACKEND-037 attempt2独立QA及validator通过；SHOP-FE-032/ADMIN-FE-036完成开发自测和主会话差异复核。已同步三个日常源仓，备份后仅应用本地补货迁移，26张原表原列内容保持。最终9527/3666与专用SQL+替身的两轮联调0优惠码邮件/2补货通知通过，批次和客户行自动同步终态；合成数据已清理，日常3033健康、5商品保持、队列0。生产与真实客户邮件不在本轮范围。

## 商品配置

沿用商品GET及更新接口，`metadata.arrival={enabled:boolean,expectedText:string|null,launchAt:string|null}`。`launchAt` 为含时区ISO时间，服务端规范为UTC；预计说明最长100字符。无配置等价于关闭。商品其他metadata原样保留。开启订阅要求商品已上架且为PREORDER；正式开售后关闭订阅不影响现有名单发送。

## 公开接口

### POST /arrival-notifications/subscribe

请求：`{productId:string,email:string,firstName?:string,lastName?:string,phone?:string,source:'SHOP'|'PRODUCT'}`。邮箱trim并转小写，最长191字符以匹配现有数据库列，超长400；服务端验证格式、商品存在、上架、PREORDER和通知开启；按邮箱/商品唯一约束处理并发。不改变旧lead资料、优惠码或退订记录。

成功HTTP 200：`data={status:'RECEIVED'}`。新旧及已退订邮箱使用相同公开响应，不暴露历史信息。新lead发送优惠码，已存在lead不再次发码。错误：400参数、404不可用商品、409未接收订阅、429限流。

商城本机交互（SHOP-FE-031）：成功收到RECEIVED后仅持久化商品ID，列表和详情显示「已订阅到货通知」，重开弹窗显示回执。标记从本次成功确认开始生效，不回查历史邮箱，也不代表跨设备的当前订阅状态；清除浏览器存储后仍由后端唯一约束去重。确认退订或查询到UNSUBSCRIBED时清除本机商品标记，不改变服务端其他邮箱记录。接口请求、响应和退订规则保持。

### GET /arrival-notifications/unsubscribe?token=...

校验不可伪造凭证，返回 `data={status:'READY'|'UNSUBSCRIBED'}`，不修改状态，不返回完整邮箱。无效凭证400。不因GET或邮件安全扫描退订。

### POST /arrival-notifications/unsubscribe

请求：`{token:string}`。返回 `data={status:'UNSUBSCRIBED'}`，按邮箱全局停止产品通知；重复请求同样成功。无效凭证400。链接默认指向商城 `/notifications/unsubscribe?token=...`。

## 后台接口

### GET /arrival-notifications/admin/leads

参数：`productId?`、`origin?:'LEGACY'|'SUBSCRIPTION'`、`status?:'NOT_SENT'|'PENDING'|'PROCESSING'|'ACCEPTED'|'FAILED'|'SKIPPED'|'UNKNOWN'|'UNSUBSCRIBED'`、`keyword?`、`pageNum=1`、`pageSize=10`（最多100）。

返回 `data={list,total,pageNum,pageSize,totalPages}`。行字段：`id,productId,productName,email,firstName,lastName,phone,origin,source,code,discountPercent,emailStatus,notificationStatus,unsubscribed,createdAt,notificationSentAt,error`。可空字段为null。`emailStatus`为原优惠码发送状态；`notificationSentAt`为服务商接受时间。未发过批次的旧记录也在名单中。

### GET /arrival-notifications/admin/products/:productId/preview

返回 `data={productId,productName,canSend,reason:string|null,counts:{total,eligible,legacy,new,excluded},html:string,text:string,batchId:string|null}`。legacy/new是符合发送条件的两类计数，excluded为排除总数；预览使用明确示例称呼和示例优惠码，不发送邮件。`canSend`检查商品可购买条件及现有批次状态。

### POST /arrival-notifications/admin/products/:productId/batches

请求 `{}`。创建或返回该商品唯一首次开售批次，HTTP 200：`data={batchId:string}`。创建前重新检查商品可购买及名单，400/404/409说明参数、商品或状态问题。重复点击不创建新批次；不依赖浏览器持续打开。

### GET /arrival-notifications/admin/batches/:batchId

返回 `data={id,productId,status,counts:{total,pending,processing,accepted,failed,skipped,unknown},createdAt,updatedAt,finishedAt:string|null}`。批次status为`PENDING|PROCESSING|COMPLETED|COMPLETED_WITH_ERRORS`。unknown是邮件结果不明，不作为可自动重试的FAILED。

### POST /arrival-notifications/admin/batches/:batchId/retry

请求 `{}`。仅把FAILED项重新排队，并再次排除退订；返回 `data={batchId:string,requeued:number}`。ACCEPTED、SKIPPED及UNKNOWN不自动重发。无权访问403，未登录401，不存在404。

## 运行与边界

新增 `ARRIVAL_WORKER_ENABLED` 默认false；只有本地明确使用替身时才启用测试处理。实际发信需现有Resend配置、稳定的退订签名密钥 `ARRIVAL_UNSUBSCRIBE_SECRET` 和商城公网地址，缺失时明确报错。批次创建接口不能在worker关闭时悄悄声称已发送。后台轮询仅读状态，不驱动发送。

实现若发现字段或接口必须调整，由后端worker先向父会话报告；主会话更新本合同后再交给前端。不得各仓各自猜测合同。
