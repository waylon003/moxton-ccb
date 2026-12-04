# 客服 API 合同（v1）

状态：`BACKEND-034` attempt 3 独立 full QA PASS，validator `valid=true`；合同版本 v1.3 已冻结，所有 HTTP 成功响应沿用 `{code,message,data,timestamp,success}` envelope。

## v2 本地重构增量（2026-12-03已实现并本地集成）

BACKEND-038 / SHOP-FE-034 / ADMIN-FE-037统一按本节与docs/superpowers/specs/2026-12-03-customer-support-rebuild-design.md实现，冲突时本节优先于历史v1.3。

- 客服独立可配置模型/总超时，3个公开只读工具search_products、get_product_details、search_faqs；当前商品直接进入上下文，FAQ仅已发布/未删除，不使用任意SQL/客户资料工具。不改变运营助手行为。
- customer:message增量可选productId:string|null。省略兼容旧会话上下文，null清除页面默认商品，string必须是上架未删除商品。旧ack保持。
- SupportMessage增量可选references:Array<{productId:string,productName:string,path:string,canSubscribe:boolean}>（最多3），路径只能由服务端真实公开商品生成/product/{编码id}。消息持久化、Socket与HTTP历史字段一致，旧消息缺省[]。前端展示按钮、到货通知先查最新商品资格并复用公共表单，不自动提交。
- POST /support/sessions/:id/offline-request：本人会话token/JWT；body={email,message,clientMessageId}。邮箱trim小写、最长191、合法格式，message1–4000字符，clientMessageId沿用现有格式/幂等。AI转WAITING，存contactEmail和客户问题并发布队列/会话状态事件；同请求不重复写，HUMAN/CLOSED409、非本人403、非法400。成功200返回会话白名单字段及contactEmail；原handoff的在线限制保留。
- SupportSession本人GET及管理列表增contactEmail:string|null（可省略兼容旧前端）；WAITING离线请求可由原人工领取处理，不发送邮件或承诺自动回信。
- 仅新增nullable SupportSession.contactEmail与SupportMessage.references JSON，其他原状态/记录保持。
- FAQ草稿复用原POST /support/admin/faqs，published=false，admin从人工消息预填并人工编辑确认；operator无写权限。既有发布/软删除不变，草稿不进入AI来源。
- 重构验收必须包含真实模型的合成/公开数据对话，不能把替身PASS当作真实模型跑通。未配置的运费/时效/质保明确无法确认。

实际交付：BACKEND-038 attempt1独立QA及validator通过，55项定向、完整build/type/Prisma和真实SQL/HTTP/Socket通过；真实模型12步初测后修复切页/预售语义，再按默认45秒对7个受影响步骤复测、主会话及独立QA审阅通过。商城13项、后台9项开发专项与类型构建通过，已按unslop/north精简UI。三仓真实浏览器闭环验证留言→人工领取回复→FAQ草稿→发布→新客户模型获得正确答案、价格/缺货/引用/通知弹窗和历史恢复，页面及水合异常0。24项已接入日常源仓，两nullable列迁移与登记完成，27张原表原列内容在集成时保持。日常3033/9527/3666使用本地客服AI，生产未变。

客服配置新增SUPPORT_AI_MODEL（默认gpt-6.1-sol）、SUPPORT_AI_TIMEOUT_MS（默认45000）、SUPPORT_AI_MODEL_REQUESTS（默认4）、SUPPORT_AI_TOOL_CALLS（默认6）、SUPPORT_AI_MAX_COMPLETION_TOKENS（默认1200）。frontend等待60秒，模型技术故障与资料不足分别处理；运营助手原行为保持。真实浏览器使用合成会话，无真实邮件/订阅/支付；专库新夹具及日常单条冒烟会话均精确清理。

## 身份与数据边界

- 商城访客：创建会话后收到 256-bit 随机 bearer `sessionToken`，仅返回一次；数据库仅存 SHA-256。随后 HTTP 使用 `X-Support-Session-Token`，Socket.IO handshake 使用 `auth: {sessionId, sessionToken}`。token 只能访问对应 session。
- 登录客户：创建时带商城 JWT；已有游客会话登录后调用 claim，服务端验证原 token 并把同一 `userId` 关联到会话。之后可用 JWT 和 sessionId 访问；旧 token 不在其他会话有效。
- 后台员工：Socket.IO `auth: {token: <现有员工 JWT>}`；HTTP 复用现有 `Authorization: Bearer <JWT>`。每次连接及敏感命令都核验 User 状态/角色。仅 `admin/operator` 接待；FAQ 写入、转派、硬删除仅 `admin`。
- 浏览器不得提交客服身份、角色、负责人、模型结果、数据库产品内容或其他客户标识。聊天正文不得写应用日志。

## HTTP

### 公共

`GET /support/config` → `{enabled, aiEnabled, online, supportEmail, schedule:{timeZone:'Asia/Shanghai',days:[1,2,3,4,5],start:'09:00',end:'18:00'}}`。功能关闭时也可读取；其它客服路径返回 503。

`POST /support/sessions`，可选 `Authorization`，body `{locale:'en'|'zh', productId?:string}` → `{id,status,sessionToken?,lastMessageId:null}`。游客响应含一次性 token；登录响应通过 JWT 绑定用户，不返 token。

`POST /support/sessions/:id/claim` 需用户 JWT + `X-Support-Session-Token`，body `{}` → `{id,status,lastMessageId}`。拒绝已归属其他账号。

`GET /support/sessions/:id` 使用访客 token 或已关联用户 JWT → `{id,status,locale,productId,assignedAgentId,lastMessageId,createdAt,updatedAt}`。

`GET /support/sessions/:id/messages?after=<messageId>&limit=50` 使用同一会话身份 → `{items:[{id,clientMessageId,authorType,content,createdAt}],nextCursor}`。按 `createdAt,id` 升序；`limit` 最大 100。聊天内容只出现在该本人会话响应及实时推送。

`POST /support/sessions/:id/handoff` → 在线时原子进入 `WAITING` 并返回会话；无人在线返回 409 `NO_AGENT_ONLINE`，不能建队列。

`POST /support/sessions/:id/close`：访客/已关联用户可关闭本人会话；员工可关闭已授权会话。关闭后不能继续发消息。

`GET /support/availability` → `{online:boolean,availableAgents:number}`。

### 员工接待台

员工端 API 均需 `admin/operator` JWT。`GET /support/admin/sessions?status=WAITING|HUMAN|AI|CLOSED&cursor=&limit=50` 返回 `{items:[会话摘要],nextCursor}`，默认 `WAITING`，每项不得包含游客 token。

`GET /support/admin/sessions/:id/messages?after=<messageId>&limit=50`：仅当前负责人可读；admin 可读取任意会话以便管理/转派。返回客户历史接口相同的白名单消息字段与游标分页。operator 不能读取分配给其他员工的会话正文。

`PUT /support/admin/availability` body `{available:boolean}`。可接待状态需同时有有效 Socket 连接才计入在线。

`POST /support/admin/sessions/:id/claim`：仅一位员工能从 `WAITING` 原子领取，成功状态 `HUMAN` 并 assigned 到当前员工；竞争失败 409 `SESSION_TAKEN`。

`POST /support/admin/sessions/:id/close`：admin/operator 可关闭会话；operator 仅能关闭 assignedAgentId 为自己的会话，admin 可管理任意会话。

`POST /support/admin/sessions/:id/assign` body `{agentId:string}`：仅 admin；agent 必须是 active admin/operator；设为 `HUMAN`。

`DELETE /support/admin/sessions/:id`：仅 admin。事务内删除会话及所有消息，写入不含正文、token、PII 的审计行 `{actorId,sessionId,action:'DELETE',createdAt}`。

### FAQ（仅 admin）

`GET /support/admin/faqs?cursor=&limit=50` 可由 admin/operator 只读查询。

`POST /support/admin/faqs`、`PUT /support/admin/faqs/:id` body `{locale:'en'|'zh',question,answer,keywords:string[],published:boolean}`；字符串长度和关键词数量有上限；仅 admin。

`DELETE /support/admin/faqs/:id` 仅 admin。FAQ 软删除，已发布内容立即不再进入 AI 检索。

## Socket.IO v4

- 附着在 Koa 同一 HTTP server，路径 `/socket.io/`。CORS origin 只允许现有配置的商城/后台来源。
- 认证通过后加入服务端计算的私有房间 `customer:<sessionId>` 或 `agent:<userId>`；客户端不能指定任意房间。
- 客户端加入本人会话：`session:watch {sessionId}`；服务端每次核对 session 归属后将连接加入 `support-session:<id>` 并 ack `{ok:true}`。
- 客户消息：`customer:message {sessionId,clientMessageId,content}`。内容 trim 后 1–4000 字符；每 session 每分钟最多 10 条。本人会话在 `AI/WAITING/HUMAN` 状态均可发；只有 `AI` 状态会在持久化确认后触发 AI，等待/人工状态的客户消息只广播给会话参与者。`CLOSED` 拒绝。先持久化再 ack `{ok:true,messageId,duplicate:boolean}`；失败 ack `{ok:false,code}`。
- 员工消息：`agent:message {sessionId,clientMessageId,content}`。仅 assignedAgentId 匹配的 active 员工，在 `HUMAN` 状态可发；相同限长/幂等/持久化规则。
- 人工/关闭命令使用上述 HTTP；服务端发布 `message:new {sessionId,message}` 到会话房间，及 `session:updated {sessionId,status,assignedAgentId}`。模型完成后写 `AI` 消息并推送；上游失败写固定本地化安全提示，不转发上游错误。
- 管理员转派后，客户继续收到 `session:updated`，新负责人通过其 `agent:<userId>` 私有房间收到 `session:assigned`；旧负责人的所有连接会退出该会话房间，但其其他会话订阅保留。员工关闭会话后会话订阅撤销；重复 watch 不产生重复订阅。
- 员工收到 `session:queue:new {session摘要}`、状态变化事件；有权限才可订阅队列。已关闭会话不会继续向员工广播会话正文。
- 恢复只依赖 HTTP `after` 游标从 MySQL 补消息；客户通过本人会话路由，员工通过上述负责人授权路由读取。连接状态及内存 room 不能作为消息事实源。

## 状态、失败与配置

会话状态：`AI`、`WAITING`、`HUMAN`、`CLOSED`。消息 authorType：`CUSTOMER`、`AI`、`AGENT`、`SYSTEM`。AI 在 `WAITING/HUMAN/CLOSED` 不再回复。商品/政策回答必须来自匹配的上架商品/已发布 FAQ；无匹配来源时仍可回答羊只管理基础常识，但不得给出无来源的产品或品牌政策事实，也不得给出兽医诊断或药物剂量建议。仅向模型发送该会话最近最多 8 条 CUSTOMER/AI 消息及匹配的公开来源。

错误：400 输入无效，401 未登录/令牌无效，403 不属于会话/角色不足，404 会话不存在，409 状态冲突或无人在线，429 频率超限，502 模型故障（若未成功落安全提示），503 功能关闭/客服存储不可用。错误、HTTP access log 与 socket 事件日志不得含聊天内容或 token。

环境配置：`SUPPORT_ENABLED=false`、`SUPPORT_AI_ENABLED=false` 默认关闭；模型 URL/key 复用既有后端私有 Agent 网关设置，但客服调用受独立预算限制，不改变现有运营助手。使用 `SUPPORT_*` 私有配置，不把密钥放入前端。
