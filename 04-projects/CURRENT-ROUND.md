# 当前轮次交接

更新时间：2026-12-04。默认主指挥：Codex 桌面主会话，项目入口为根 AGENTS.md。

最新 Git 交付（2026-12-04）：用户授权提交推送，三个业务源仓已提交并推送：后端 `4279675`（master）、后台 `632bb87e`（main）、商城 `238dbac`（master）。此前开发前快照提交一并推送，保留各自历史。用户在登录窗口重新完成云效 HTTPS 认证后，三个仓库fetch成功、无远端新提交，push均成功，工作区干净且上游差异0/0；无需生成SSH密钥。文档中心随本次提交归档客服、通知、商品交互、预备方案及正式预览/PDF，并忽略本地 `src/logs/`。本轮定向55项、后端/商城类型、后台提交钩子类型及定向lint通过（0错误、220格式等警告）；未全量测试、部署或生产迁移。详细范围见 `docs/reports/2026-12-04-git-delivery.md`；原始记录与最终四仓SHA校验见 `runtime/git-delivery-20261204/`。下文为此前开发记录。

最新完成：SHOP-FE-038 attempt1 completed / skip。用户指出商品列表已订阅和到货通知同色，仅改ProductCard.vue，未订阅保留橙实心，已订阅改浅绿底/绿色描边、深色适配，保持可点击看回执，不改详情或逻辑。改前复现同色；改后1440中文/390英文/暗色三场景、开售/补货两类型状态区分、按钮尺寸、已订阅回执和mock提交后即时换色均通过，3次提交全替身，无页面/水合异常，type-check0，截图已目检。

恢复环境时3666/3033均无监听，已按原命令启动（API前核待发队列0），日常shop/API200且直开无水合异常。当前商城exec24938、pid18136/父40932；APIexec60492、pid30156/父29104，恢复仍查实际端口来源。未全量/构建、真实发信/订阅、提交推送部署。记录05-verification/SHOP-FE-038/summary.md；当前4active/117completed/121total，下文为此前交付统计。

最新完成（2026-12-04）：SHOP-FE-035/036/037 attempt1均completed归档。用户先反馈客服入口与置顶重叠，执行中追加聊天窗口可拖动及商品预览关闭不便；已全部完成。置顶按钮在客服上方16px且右边缘对齐，移动断点640px、层级低于聊天；客服用已安装VueUse支持桌面标题栏拖动/16px屏幕边界/resize校正，关闭重开保留当前页位置，手机固定；商品预览复用Reka Dialog，明显白底“关闭＋X”、点背景/Esc退出，切图/计数保持且支持方向键、关闭后焦点恢复和滚动解锁。

本轮只改E:/nuxt-moxton的BackToTop/CustomerSupportWidget/商品页/两locale共5文件，其余267项原文件保持，昨日未提交客服改动保持；不改API或商品数据。类型检查0，置顶1440/390/768/769四场景、拖动电脑/手机和缩屏、预览1440中/390英的背景/点图/切图/三关闭方式/键盘焦点均通过，页面/水合异常0，所有会话写与Socket均替身，无真实模型/写库。改前重叠与两追加问题明确复现。Nuxt HMR保留旧SSR模板导致一次水合差异，已来源核对仅重启3666，最终真实商品首屏SSR及浏览器检查通过；当前商城session79446、监听19120/父22176，API3033 pid23688保持，恢复先查来源。

当前4active（原migration_hold）/116completed/120total。证据各任务05-verification/attempt-1与summary.md；没有本轮未完成事项。未全量/重复构建、独立重复UI QA、真实订阅发信、提交推送或部署。用户刷新本地商品页即可使用。下文为此前交付记录。

最新完成：官网客服第一阶段重构BACKEND-038/SHOP-FE-034/ADMIN-FE-037 attempt1均completed并归档。用户批准先客服、后运营助手，并追加开发前提交三仓、两前端unslop+north/少说明；均落实。开发前基线后端448b9d9、商城16d7759、后台4e2bfc43已本地提交，未推送；新实现开发在独立worktree后精准24项集成日常源仓，保持未提交供审阅。

客服可查公开商品/规格/价格/购买状态与已发布FAQ，保留当前商品连续追问/切页、商品引用及现有到货通知弹窗；离线邮箱留言→后台领取回复→人工回答存未发布FAQ草稿→发布后真实模型可查询闭环通过。运营助手工具/行为本轮保持，后续先商品运营执行，再订单、物流系统到位后轨迹/运费。实际商业政策由运营发布，不编造。

后端55项定向、完整build/type/Prisma及真实SQL/HTTP/Socket通过；独立QA7组SQL/HTTP、4项故障预算与validator valid=true。真实模型12步首测发现切页无端纠错/预售误作缺货/10s短超时，最小修复后7个相关步骤真实复测、主会话和QA语义通过（6.6–14.1s），默认45s。商城13项、后台9项专项和类型/构建通过，后台lint0错误220格式warning（195基线）；按用户偏好不重复机械UI QA。真实三仓浏览器闭环4次模型请求通过，页面/水合/正常5xx均0；准确结果05-verification/CROSS-SUPPORT-REBUILD/20261203/result.json。

已备份moxton_local（125153字节SQL+原列指纹），仅新增contactEmail及references两nullable列、迁移登记/Client生成，集成时27原表原列内容保持。源后端完整tsc0，5原商品保持，本地SUPPORT_ENABLED=true/SUPPORT_AI_ENABLED=true/timeout45000，其他.env键/生产配置保持，arrival workertrue/cleanupfalse。日常3666另建一条合成测试会话验证真实回复，随后精确清理；用户自己新建客服会话不清理。

用户反馈后台401后确认访问9534：那是独立合成验收库，原账号不适用；已给正确9527入口，未改账号密码。9534/3686/3037临时服务已来源核对关闭，专库本轮20会话/65FAQ/8商品及账号分类精确清理，保留迁移前1会话1消息。日常使用9527后台/3666商城/3033API：API exec88116监听23688父11368，商城exec2448监听39848父37716，后台9527原监听18932，恢复须核对实际来源。只读末检health200、后台代理正确、aiEnabled=true、24文件hash一致。

计划docs/superpowers/plans/2026-12-03-customer-support-rebuild.md已完成；API、使用指南和三任务summary同步。恢复runtime/support-rebuild-20261203/progress.md，集成summary在05-verification/CROSS-SUPPORT-REBUILD/20261203/。当前4active（原migration_hold）/113completed/117total。未全量测试、导入真实客户历史、真实发信/支付、生产迁移、推送部署。没有本轮开发阻断，不重派已通过工作；用户可在日常入口试用。

最新小调整：SHOP-FE-033 attempt1 / completed / skip，已归档。用户指出补货回执“已有优惠码和通知偏好保持不变”冗余，已在中英文补货及开售回执删除同类句尾，补货中文仅保留“商品补货后将通过邮件通知您。”。两个语言模块语法/精确差异及公共组件哈希检查退出0，其他文案与逻辑保持；日常3666刷新可见。无API变化，未新写测试或重跑业务/全量测试、真实发信、推送部署。证据05-verification/SHOP-FE-033/attempt-1，当前4active/110completed/114total，下面缺货扩展统计为当时记录。

## 今日模拟商品（2026-12-03）

用户授权在本地后台新增接近真实工业产品的演示内容，现已在日常本地库 `moxton_local` 新建土壤监测仪、温湿度传感器、LoRaWAN网关三款商品及一个演示分类，原两款商品和原分类保持。通过现有API写入数据，没有改页面源码；查看使用后台9527、商城3666，不是昨日专用验收端口。三款均有三图、完整详情、十项参数、常见问题和原生MP4；根据用户追加要求取消YouTube依赖，三款视频实测播放与暂停成功，390px无横向溢出。后台富文本区域未渲染及video标签编辑保留能力未验证，问题如实保留，没有点击更新或扩大修复。报告与入口见 `docs/reports/2026-12-03-mock-product-preview.md`；数据ID、截图、最终退出0的浏览器记录位于 `runtime/mock-products-20261203/`，身份令牌仅在其private目录。未发信、支付、迁移、提交推送或部署；既有正式任务状态不变。

## 本轮交付：缺货通知与固定邮件模板

2026-12-03已完成并归档：BACKEND-037 attempt2 / full QA，SHOP-FE-032 attempt1 / smoke，ADMIN-FE-036 attempt1 / smoke。ONLINE上架库存0保留价格并展示到货通知，补库存恢复购买；LAUNCH/RESTOCK与各轮主动名单、客户端回执分开。后台可按类型/轮次查看、预览并人工确认发送，三处多余说明已移除，补货名单隐藏优惠码列。

本轮按用户最终确认提供两种固定模板：补货仅主图、补货消息、购买与退订，补货订阅也不发优惠码；开售及原预约领券保留。仅补货客户不混入优惠码列表，后来主动有效LAUNCH可沿用原码领取一次，并发不重复。可编辑模板后续做。

验证：后端基础独立QA PASS，追加独立33次真实SQL/HTTP、旧模板逐字节对照和完整类型PASS，validator由主会话重跑valid=true；开发追加53项定向和1项SQL、完整构建通过。商城7项专项及类型通过；后台基础19项、隐藏优惠码1项及完成刷新名单1项分别通过，type/lint退出0，仅既有warning，不再重复独立UI QA。截图复核发现批次完成名单仍排队中，已局部修正为同批次活动到终态只刷新一次，实际两轮截图验证客户行自动更新。

已接入日常三个源仓及moxton_local。后端14项最终交付与验收worktree一致，原177项10改/167保持/4增；后台7改/385保持，商城13改/257保持及1新增测试。备份后只执行并登记补货新迁移，26原表原列内容保持；模板追加无新迁移。最终9527/3666与3036专用SQL+假邮件两轮联调通过，0优惠码邮件/2补货通知、页面及水合异常0，原5商品与日常待发0保持。3036已来源核对停服并清理本轮合成商品/订阅/批次/用户；两个原本人邮箱已delivered，禁止重复发信。

日常入口9527/3033/3666。API恢复脚本runtime/arrival-integration-20261203/run-api.ps1保持worker=true/cleanup=false，当前exec session33812、监听35044/父14572，恢复先核对实际端口与命令来源；未推送部署、生产迁移、真实发信或全量测试。当前4项active（原migration_hold）、109项completed、113项总计。API/优惠码合同及使用指南同步。

恢复与证据：runtime/restock-round-20261203/progress.md、05-verification/CROSS-RESTOCK/20261203/summary.md、三任务归档及各任务summary.md。下一步用户可刷新后台商品页进入「管理到货通知」，选择补货通知预览；补货后人工确认发送。没有本轮开发遗留项，不重新派遣已完成开发/QA。

## 之前交付记录

最新交付：`BACKEND-036 / attempt1 / completed / QA_LEVEL=smoke`。用户后台确认两测试邮箱批次后一直PENDING，已查实本地.env及恢复脚本ARRIVAL_WORKER_ENABLED=false。只开启本地到货worker，订单清理保持false；来源核对后停旧2320/2036并恢复API，新监听16076、exec session31596（恢复仍核对端口路径）。准确既有批次仅含此前授权两个本人邮箱，attempts0，无其他待处理批次或授权外收件人；原有worker现已各投递1次，批次COMPLETED、pending0/accepted2，两封provider均delivered，重复检查provider ID/attempts保持。health200，18项原业务源码及.env.production保持，其他.env键保持。命令 `node runtime/arrival-worker-recovery-20261203/check.cjs`及复查退出0，证据 `05-verification/BACKEND-036/attempt-1/dev-report.md`；原配置备份及provider回执仅 `runtime/arrival-worker-recovery-20261203/private/`。本地说明/API运行状态已更新，今后后台人工确认后可由worker处理；倒计时和切ONLINE仍不自动建批次。无结构或业务源码变化，主会话实际运行smoke复核，无独立QA、构建、全量测试、推送部署。下一步刷新后台看已完成并检查测试收件箱，不重复重发。当前4项active、106项completed、110项总计。

最新交付：`ADMIN-FE-035 / attempt1 / completed / QA_LEVEL=skip`。用户先反馈预览ONLINE及商品详情原枚举，执行中追加确认弹窗铺满屏幕。主会话仅改4文件：详情复用PURCHASE_MODE_OPTIONS中文、两locale提示改自然语言、确认Modal通过现有项目内联style传递宽度 `min(560px, calc(100vw - 32px))` 并删失效scoped规则。改前准确复现两问题；最终 `pnpm typecheck`、四文件eslint --no-fix、`node 05-verification/ADMIN-FE-035/attempt-1/verify.cjs`均退出0，lint为0错误/1条内联尺寸样式警告。三模式/缺失值、中英预览、2048/1440/390确认弹窗通过，实际宽560/560/358且居中，页面异常0，其他24项源码保持。证据 `05-verification/ADMIN-FE-035/attempt-1/dev-report.md`，截图confirm-2048/confirm-390/detail-online.png已看。已集成本地9527，无API或发送业务变化，所有数据合成替身，未真实发信写库、构建全量测试或推送部署。后续刷新后台查看，当前4项active、105项completed、109项总计。

最新交付：`ADMIN-FE-034 / attempt1 / completed / QA_LEVEL=skip`。用户要求unslop和North-al/north-frontend优化到货通知入口及页面，已由原生admin-fe-dev worker完成，主会话差异/日志/截图复核。north技能通过安装器放入当前项目 `.codex/skills/north-frontend`，8文件与master来源一致，不改用户级配置。后台E:\moxton-lotadmin仅6授权文件修改：商品入口为邮件图标+主题描边「管理到货通知」，主页面名单首屏、标签筛选、10列资料合为5组，预览侧边抽屉默认关闭，批次状态/统计与发送范围清晰；复用Naive UI、UnoCSS、主题，无新依赖。类型退出0，定向lint退出0（0错误/5条既有警告），专项12/12（22.2s）通过，中英桌面/390/真深色与加载/空/权限/错误/长文本检查通过，其他20项源码及API service保持。证据和快照 `05-verification/ADMIN-FE-034/attempt-1/`，准确命令 `dev-report.md`，主会话 `main-review.md`。直接接入9527，使用说明更新；下一步刷新商品行点击管理到货通知，API/人工确认整批规则保持。未实现自动或勾选发送、未启邮件worker、未读客户/真实发信写库、未构建全量测试推送部署。当前4项active、104项completed、108项总计。

最新交付：`SHOP-FE-031 / attempt1 / completed / QA_LEVEL=skip`。用户确认补到货通知成功持久状态；新增共享composable只存商品ID，列表与电脑/手机详情显示「已订阅到货通知」，重开弹窗直接确认、刷新与跨页保持、商品独立。跨标签页同步，退订返回UNSUBSCRIBED清除本机标记；存储不可用时保留应用内状态。改前浏览器准确复现缺失状态；最终 `pnpm type-check`与`node 05-verification/SHOP-FE-031/attempt-1/verify.cjs`退出0，两组语言/尺寸及两种存储拒绝、失败重试/退订边界通过，无页面或水合错误。两个商品API及其他17项源码保持，API说明补本机回执边界，所有写请求替身拦截。已接入3666，历史无回执的提交不自动补记，下一次成功确认后开始本机记忆；跨设备/清存储仍由后端去重。证据 `05-verification/SHOP-FE-031/attempt-1/dev-report.md`，未真实订阅退订发信、写库、构建、全量测试或推送部署。后续入口为本地商品列表/详情，当前4项active、103项completed、107项总计。

最新交付：`SHOP-FE-030 / attempt1 / completed / QA_LEVEL=skip`。用户指出官网表单未复用公共组件，已修到货通知弹窗四字段，改用UiMaterialInput并删除重复样式；公共组件补齐name/maxlength/autocomplete实际input绑定，登录注册的自动填充属性一并正确落点。到货通知script逐字符保持，仅两组件变更。`pnpm type-check`及`node 05-verification/SHOP-FE-030/attempt-1/verify.cjs`最终退出0；1440英文/390中文的输入约束、错误恢复、请求中禁用、可选字段、焦点及自动填充通过，无页面或水合错误。8次提交均由浏览器替身拦截，商品API及其他22项既有源码保持。截图与准确记录 `05-verification/SHOP-FE-030/attempt-1/dev-report.md`。已接入日常3666，无API契约变化；未全量测试、构建、真实订阅发信、写库或推送部署。后续刷新到货通知弹窗查看，当前4项active、102项completed、106项总计。

最新交付：`SHOP-FE-029 / attempt1 / completed / QA_LEVEL=skip`。用户反馈大号四列倒计时仍不好看，已按unslop局部修整方向仅改共享组件CSS，改成标题与紧凑的数字/单位同行，24px数字、12px单位、窄屏自然换行；脚本与模板逐字符保持，028的隐藏规则和通知入口保留。`pnpm type-check`及`node 05-verification/SHOP-FE-029/attempt-1/verify.cjs`均退出0，1440中文/390中文/1440英文列表与详情通过，无页面或水合错误；商品配置和其他22项源码保持。人工查看中文详情、手机卡片、英文详情截图，推荐预览 `05-verification/SHOP-FE-029/attempt-1/purchase-zh.png`。已接入本地3666，无API文档变更；未全量测试、构建、发信、写库或推送部署。后续刷新日常商城查看，当前4项active、101项completed、105项总计。准确交付与未覆盖项见 `05-verification/SHOP-FE-029/attempt-1/dev-report.md`。

最新交付：`SHOP-FE-028 / attempt1 / completed / QA_LEVEL=skip`。用户确认移除具体开售日期，并在无日期时隐藏整个倒计时区域、保留到货通知。仅修改模拟批次共享ArrivalCountdown组件，删除日期格式化和无用样式，原商品分支及后台配置保持。`pnpm type-check`退出0；`node 05-verification/SHOP-FE-028/attempt-1/verify.cjs`改前准确失败、改后退出0，1440中文/390中文/1440英文的真实两商品列表与详情、秒数推进、通知弹窗及溢出检查通过，无页面/水合错误；商品API及其他22项源码保持。已查看有日期桌面及无日期手机截图，直接接入日常3666，无接口变化。证据 `05-verification/SHOP-FE-028/attempt-1/dev-report.md`，后续刷新商城列表/详情查看；本次未全量测试、构建、发信、写库或推送部署。当前4项active、100项completed、104项总计。

最新视觉交付：`SHOP-FE-027 / attempt1 / completed / QA_LEVEL=skip`，用户指出倒计时提示框样式不佳，后明确授权安装unslop。已从heydamir/unslop安装到用户级 `C:/Users/26249/.codex/skills/unslop`，16文件及源码blob校验通过，未改Codex配置。仅模拟批次倒计时采用四组对齐数字、小单位、细分隔线及访客本地开售日期；保留旧商品展示和原配置。3种尺寸/语言/时区组合及3种边界状态、计时/弹窗、类型检查通过，无pageerror/水合错误；20项其他源码保持。3666旧手机组件SSR缓存经来源确认的服务重启恢复，当前由exec session11789接管，仍先核对端口。截图与证据 `05-verification/SHOP-FE-027/attempt-1/`，live-countdown.png为实际时钟截图。4项active、99项completed、103项总计；未全量测试、发信或推送部署。

最新交付（2026-12-03）：用户明确要求「同步吧」，已将开售倒计时/到货通知接入日常三个源仓和moxton_local，BACKEND-035 attempt2、ADMIN-FE-033 attempt2、SHOP-FE-024 attempt1均completed并归档。37项差异同步，商城两个组件三方合并保留今天的演示参数表、视频和页脚按钮修正；33项其他源码保持。本地SQL备份后完成六条DDL及迁移登记，22张原业务表数据保持、24条旧预约自动标记LEGACY。后端44项定向及构建、两前端类型检查通过；真实9527编辑保存时间、3666列表及1440/390详情倒计时/通知弹窗通过。临时联调商品删除，原5款商品保持同步前状态；土壤演示商品同步前已为PREORDER，未擅自恢复成旧清单的ONLINE。

当前日常入口：后台9527、API3033、商城3666。API已按 `runtime/arrival-integration-20261203/run-api.ps1` 恢复，管理进程17248，恢复仍以端口与路径核对。ARRIVAL_WORKER_ENABLED=false，本地退订密钥已配置，生产配置未改，未真实发信或订阅、未推送部署。隔离9533/3674未恢复，不能再让用户到隔离端口找日常功能。当前4项active、98项completed、102项总计。准确证据 `05-verification/CROSS-ARRIVAL-INTEGRATION/20261203/summary.md`，快照、最终源码哈希、数据库保留验证、命令日志与诊断在 `runtime/arrival-integration-20261203/`；原始SQL/身份仅private。下面2026-12-02未集成说明为历史阶段，已由本条完成本地收尾；后续从日常9527配置「预售预约→到货通知」继续。

最新追加 `SHOP-FE-026 / attempt1 / completed / QA_LEVEL=skip`：移除演示参数组件的「查看完整技术规格」链接；复现侧栏与页脚同为z-index10导致底部按钮被盖住后，仅演示批次侧栏提升为20。3商品×2048/1440/390共9场景通过，电脑底部购买/咨询按钮命中自身且trial点击通过，核心4行、完整10行表和视频保持；全部5款商品API不变、原两款商品展示及层级保持、13项既有源码哈希保持。类型检查通过，无pageerror；未重复构建、未全量测试或推送部署。正式任务 `01-tasks/completed/shop-frontend/SHOP-FE-026-demo-purchase-sidebar.md`，准确差异与证据 `05-verification/SHOP-FE-026/attempt-1/`。后续参数表验证已按无链接更新，不重复恢复被用户删除的链接。

今日参数展示追加 `SHOP-FE-025 / attempt1 / completed / QA_LEVEL=skip`：用户要求仅改模拟商品，已增加演示条件下的4行核心表与详情10行完整表、锚点跳转，复用到桌面和手机。6场景、原两款商品API与购买区域对照、类型检查和构建通过，原12项源码改动哈希保持。源码已接入日常商城，数据仅改三个精确ID的content/metadata，未推送部署。构建与开发服务共用Nuxt临时manifest造成一次本地404，已仅重启来源确认的3666服务恢复，最终完整复核退出0；当前由exec session13322接管，恢复仍先查实际端口。正式记录 `01-tasks/completed/shop-frontend/SHOP-FE-025-demo-specification-tables.md`，证据 `05-verification/SHOP-FE-025/attempt-1/dev-report.md`，原始快照与截图 `runtime/mock-products-20261203/spec-table/`。后续到货通知集成时保留这三个商品组件的演示差异，不覆盖来源工作区。

2026-12-02 到货通知：三仓开发及独立验收均已通过，BACKEND-035 attempt2、SHOP-FE-024 attempt1、ADMIN-FE-033 attempt2均为qa_passed，validator均 `valid=true`。后台由用户要求重派后完成独立QA，真实配置/UTC/metadata、开售切换保留旧新名单、人工确认、唯一批次、权限与错误恢复等通过；跨仓37项哈希一致，最终复核无新增阻断。后端41项定向与真实专用库并发/迁移通过，商城11项E2E及真实订阅退订通过，后台12项开发E2E与独立重点场景通过。保留390px长用户名使全局页头超宽的既有非阻断问题。用户此前授权两个本人邮箱的2封测试provider均报告delivered，本次未重复发送。计划 `docs/superpowers/plans/2026-12-02-arrival-notifications.md`，使用说明 `03-guides/arrival-notifications-local.md`。

三仓代码仍在 `runtime/worktrees/arrival-*`，正式源仓状态及既有改动哈希保持，尚未集成或迁移moxton_local/生产；本轮只在专用新空库 `moxton_arrival_test_20261202` 验证。3035合成API、3674商城预览、9533后台由父会话接管，全部指向专用库/邮件替身；恢复时核对进程。下一步按已通过的37项差异、准确源仓基线及数据库准备情况处理集成；不用重新派遣已完成QA。不自动提交推送部署，不向客户名单发信；未运行全量套件。恢复依据为 `runtime/arrival-round-20261202/progress.md`、三任务和各attempt证据，历史客服记录保留在下文。

独立站 AI 客服三项任务均已独立 full QA PASS：后端 `BACKEND-034` attempt 3、后台 `ADMIN-FE-032` attempt 2、商城 `SHOP-FE-023` attempt 3，validator 均 `valid=true`；商城账号切换隔离问题已修复并回归。API v1.3 已冻结。2026-11-06 已将通过 QA 的实现接入三个正式源仓，并在 `127.0.0.1:3307/moxton_local` 执行仅新增客服四表的 migration。商城/API/后台本地服务已启动；AI 调用开关保持关闭。验证摘要见各任务 `05-verification/<TASK-ID>/summary.md`，合成跨仓 QA 证据见 `05-verification/CROSS-CUSTOMER-SUPPORT/cross-browser.json`。未连接生产库、未调用真实模型、未部署或运行全量测试。

2026-11-05 起始状态：后端 `e183fde14b67d6eb705a8fff3b8558cd33bc9b96`、后台 `5b721d988f204f1f119a394bb3856010f1962076`、商城 `6210ef691a06d12d969d9b5f4e9536c2ade5738e`，三个源工作区均干净。各任务在独立 worktree 实施；不触碰克隆客户数据，不调用真实模型、不执行迁移、不提交/推送/部署。每仓均需 full QA；全量测试按项目规则默认禁止。

## 已完成前置目标

客户业务信息查询已完成本地受控集成：`BACKEND-032` / `ADMIN-FE-026` attempt 1 均独立 QA PASS、validator `valid=true`，最终跨仓只读审查通过；API 合同与本地使用说明同步完成。原四项 migration_hold 不重做。此前轮次未提交或推送；2026-11-05 用户追加授权后，本轮已提交并推送各项目既存工作区改动。详细恢复/验收依据：`runtime/agent-customer-round-20261104/progress.md`。

实施计划：`docs/plans/2026-11-03-operations-assistant-implementation.md`；全局窗口调整计划：`docs/superpowers/plans/2026-11-04-global-operations-assistant.md`；完整过程：`runtime/assistant-round-20261103/progress.md` 与 `runtime/assistant-round-20261104/progress.md`。后端集成后231项测试、全量类型检查、完整构建通过；后台20/20 E2E、类型检查、构建通过，ESLint为0 errors/82条既有 warnings。六项实现任务的独立 QA 结果均经 validator 校验；合成数据已按精确清单清理。

## 已有基线

- 文档中心原有正式成果：`4e24b15`；已完成的迁移提交为 `1477256`。本次接管核查记录另存文档，未提交。
- 四仓快照：`runtime/migrations/desktop-20261102-172903`，1106 文件 SHA-256 已校验。
- 后端 `c5018ea`，迁移前 Git 干净，但有被忽略的迁移资产。
- 后台 `cb425fb3`，原有已修改和未跟踪业务源码保留，详见快照 manifest。
- 商城 `74a0227`，原有预售、问卷、地址和功能开关改动保留；不得用旧 HEAD 验收未提交功能。
- 历史轮次不改用户级 Codex 配置、全局技能、应用设置或其他项目，并未自动推送；本轮按用户明确指令提交并推送各项目既存工作区改动，未部署。
- 本轮三仓协议提交：后端 `234a7f5`、后台 `f2544902`、商城 `cf1afe8`，均只改 AGENTS.md 且未推送；上面列出的旧 SHA 是原业务代码基线。

## 任务入口

迁移验收任务已归档：`01-tasks/completed/coordination/CCB-MIGRATION-001-desktop-workflow.md`，attempt 1，workflow QA PASS。15 项回归通过，独立验收及限制见 `05-verification/CCB-MIGRATION-001/summary.md`。

原有四个业务任务均为 migration_hold / attempt 0：

| 任务 | 当前实际情况 | 下次入口 |
|------|--------------|----------|
| BACKEND-028 | 结构化地址已提交，缺新的专项运行验收 | 核对接口、迁移和联调环境 |
| SHOP-FE-022 | Google 地址主要代码在原有未提交内容中 | 验证 AU/NZ/手填/清理旧解析/移动端 |
| ADMIN-FE-020 | 线索地址展示已在本地代码中 | 联调列表/详情/搜索与空值 |
| ADMIN-FE-021 | 测试申请主要展示已本地编码，国际化有缺口 | 补国际化并验列表/详情/导出 |

## 本次核查结果（2026-11-03）

- 核查报告：`docs/reports/2026-11-03-backend-028-takeover-review.md`；本地日志：`runtime/audits/backend-028-20261103/`。
- 最后完成：核对地址从请求、保存到查询/导出的代码与跨仓字段，完成 mock 测试、无输出类型检查和 Prisma schema 校验；三个业务仓 HEAD/Git 状态未变，后端 7 个关键源码 SHA-256 未变。
- 实际结果：48 项测试通过；`tsc -p tsconfig.backend008.json --noEmit --pretty false --listFiles` 退出 0，但不含 app/路由主入口；`tsc -p tsconfig.json --noEmit --pretty false` 退出 2，156 条错误、20 个文件；Prisma validate 退出 0。完整可重现命令、测试占位配置和限制见报告。
- 初次核查剩余事项：隔离数据库与合成数据、三份忽略迁移和建库/升级方案、全量构建修复、真实 HTTP/权限/数据库专项验收；测试申请 API 文档需要同步地址字段。数据库副本已在下述后续操作中建立。
- 未派遣、未执行独立 QA，四项业务任务保持 `migration_hold / attempt 0`。本次未提交、推送或部署，也未运行数据库迁移或发信。

## 本地数据库副本（2026-11-03）

- 用户确认开发与线上共用同一数据库，明确要求以当前数据库内容复制本地副本。源库仅一致性导出，未写入业务数据、发信或执行迁移。
- 已完成：独立 MySQL `8.4.5` 运行在 `127.0.0.1:3307`，数据库 `moxton_local`；19 张表、146 条记录及字段/索引/外键一致，重启后逐表计数仍一致；两张业务表各自六个地址字段均存在且可空。
- Docker Hub 超时后使用 Oracle 签名验证通过的官方 Windows 分发包，全部运行资产位于项目 runtime，没有安装系统服务或修改全局配置。本地服务当前运行中，不随开机自动启动。
- 记录：`docs/reports/2026-11-03-local-database-copy.md`；本地配置和证据：`runtime/local-db/20261103/`。初次复制时未切开发配置；随后已按用户指令完成下述默认开发连接切换。
- 本地数据库前置条件已满足；尚需定义合成测试身份与邮件替身，执行后端 HTTP/权限/数据库专项验收。迁移交付、全量构建及 API 文档差异仍待处理；三个业务仓 Git 状态未变，任务状态保持不变。

## 默认开发连接切换（2026-11-03）

- 用户已要求将开发环境指向本地数据库。已仅修改后端 `.env` 的 `DATABASE_URL` 为本地 `moxton_dev` 账号连接 `127.0.0.1:3307/moxton_local`；其余开发变量保持不变，`.env.production` SHA-256 前后一致。
- 默认应用配置和 Prisma Client 的实际只读查询通过，返回 `moxton_local`、端口 `3307`、19 张表；Prisma CLI 默认加载 `.env` 执行 `SELECT 1` 也退出 0。本轮未预先注入 `DATABASE_URL`，未迁移、改表或启动完整业务服务。
- 默认 `npm run dev` 现使用本地数据库；隔离邮件/支付验收仍需显式加载 `runtime/local-db/20261103/local-backend.env`，因为本次未改默认开发配置中的其他服务变量。
- 原开发配置已备份到私有 runtime 目录；切换与验证结果见本地副本交付记录和 `development-switch-result.json`、`default-development-connection.json`、`default-prisma-cli-connection.json`。业务源码与生产配置未改，四项任务状态保持不变。

## 两前端开发环境复核（2026-11-03）

- 商城默认 `pnpm dev`（页面端口 `3666`）实际加载 Nuxt 配置后，API 为 `http://localhost:3033`。
- 后台默认 `pnpm dev`（`vite --mode test`，页面端口 `9527`）实际加载 `.env` + `.env.test`，项目客户端与代理解析为 `/proxy-default` 转发 `http://localhost:3033`，路径重写核对通过。
- 默认后端配置的 Prisma Client 再次只读查询确认连接 `127.0.0.1:3307/moxton_local`。三项检查退出 0；六份前端配置哈希和两仓 Git 状态未变。
- 本轮只核对配置与数据库连通性；后端及两个页面服务未启动，未进行浏览器联调。详情见本地副本交付记录，证据为 `runtime/audits/frontend-local-db-20261103/`。四个业务任务状态保持不变。

## Agent 助手讨论与网关核查（2026-11-03）

- 用户选择：内部运营、现有后台内嵌、只读查询与分析，首期聚焦预售线索/测试申请/商品，向模型提供脱敏摘要。
- 网关配置位于私有 `runtime/agent-test.env`。认证模型列表返回 7 个模型；`gpt-5.6-sol` 在 Chat Completions 的指定工具和自动选择工具两种模式下，均完成“工具调用 → 本地模拟结果 → 最终回答”往返，4 个推理请求均 HTTP 200。
- 随后按用户要求测试 `gpt-6.1-sol`：相同两种工具调用模式也均通过，4 次请求 HTTP 200，完整往返约 5.54 / 6.18 秒；证据分别为 `tool-call-result-gpt-6.1-sol-forced.json`、`tool-call-result-gpt-6.1-sol-auto.json`，默认模型配置未改。
- 全程使用合成数据，没有访问业务数据库；没有回写默认模型、开发助手、派遣任务或变更四项业务状态。本轮还不是业务 QA。
- 记录：`docs/reports/2026-11-03-agent-gateway-tool-calling-check.md`；本地证据：`runtime/audits/agent-gateway-20261103/`。助手后续应先细化工具、权限、脱敏和页面方案再创建正式开发任务；原业务收尾入口仍见下文。

## 全局运营助手窗口调整（2026-11-04）

- 用户批准规格和实施计划，确定入口为全局浮窗，不保留旧菜单或 `/operations-assistant` URL；关闭窗口和后台业务页面导航不中止请求，显式取消、登出、账号切换或权限撤销仍中止。
- 时间预算：后端180000毫秒、浏览器190000毫秒；模型和工具次数、数据合同与本地数据库不变。
- 正式任务：`BACKEND-031 / attempt 1 / completed` 与 `ADMIN-FE-024 / attempt 2 / completed`，均为 `QA_LEVEL=full`；两个 validator 均返回 `valid=true`。任务记录已移入 `01-tasks/completed/`，attempt 1 失败和 attempt 2 修复证据均保留。
- 两个隔离 worktree 已建立：`runtime/worktrees/global-ops-backend-031`（`codex/global-ops-backend-031`）和 `runtime/worktrees/global-ops-admin-024`（`codex/global-ops-admin-024`）。基于后端 `234a7f5` 和后台 `f2544902`；既有集成清单34+44项逐文件哈希复核通过，原业务工作区保持不动。`node_modules` 仅以本地 junction 复用，私有配置未复制。
- 共享接口预检通过：`BACKEND-031` 将能力接口上限从90000调整为180000；`ADMIN-FE-024` 消费180000并将客户端等待设为190000，合同一致。实施计划和规格见 `docs/superpowers/plans/2026-11-04-global-operations-assistant.md` 与 `docs/superpowers/specs/2026-11-04-global-operations-assistant-design.md`；执行账本见 `runtime/assistant-round-20261104/progress.md`。
- 本地 API 和使用说明已同步为180/190秒预算、全局浮窗入口，以及关闭窗口/页面导航不中止请求的行为。两项独立 QA 证据、validator 和集成哈希记录均已保存；后台全仓 ESLint 为0 errors、82条既有 warnings。
- 状态计数已更新为4项活跃、81项完成、85项总计。开发代理不提交、不推送、不访问真实数据；原业务 migration_hold 任务保持不变。
- 新任务 `ADMIN-FE-025` 使用 worktree `runtime/worktrees/admin-floating-chat-025`，基线 `f25449024a7cb63525fae8cbcabfdc7963b52179`，已将原后台工作区51项 Git 改动按状态复制并复核助手关键文件哈希；原工作区未改。当前任务统计为5项活跃、81项完成、86项总计。桌面工作流回归 16/16 通过。

## 下一次会话

### ADMIN-FE-027：运营助手会话导航与说明文案精简（2026-11-05，已完成）

- 用户确认短设计：会话切换已改为一级标签，截图中的顶部标签和说明已删除；保留非流式回复与会话管理操作。定向 E2E 1/1、类型检查、改动文件 ESLint、差异空白检查通过；截图与摘要位于 `05-verification/ADMIN-FE-027/`。
- 正式任务已归档：`01-tasks/completed/admin-frontend/ADMIN-FE-027-operations-assistant-session-navigation.md`，attempt 1、QA_LEVEL=smoke；按低风险界面改动未触发独立 QA。
- 用户要求的项目工作区整理、提交、推送已执行；提交号和最终 clean 状态见本轮交付记录。

### BACKEND-033 / ADMIN-FE-028：运营助手统计回答与分组展示（2026-11-05）

- 用户要求继续实施已讨论方案：合并重复问卷总数、归纳多个分组，模型回答避免重复，并将对应统计分布在一张卡片中标明各自维度。
- 正式任务已完成并归档：后端 `01-tasks/completed/backend/BACKEND-033-operations-assistant-feedback-summary.md`，后台 `01-tasks/completed/admin-frontend/ADMIN-FE-028-operations-assistant-metric-groups.md`；均为 attempt 1 / QA_LEVEL=smoke，主会话复核后未触发独立 QA。
- 后端只调整总结生成和去重；后台只调整同源指标卡片分组及显示。保持 API 结构、数据库查询与权限边界不变。
- 验证：后端重复模型行/兜底回退两项 Vitest 各 1/1、TypeScript 检查通过；后台分组/国家范围与既有英文统计 Playwright 各 1/1、typecheck、改动文件 ESLint、差异检查通过。截图与摘要位于 `05-verification/ADMIN-FE-028/` 和 `05-verification/BACKEND-033/`。测试数据为合成数据，未访问真实客户或真实模型。
- 未运行全量测试/构建。此前用户授权的提交、推送要求沿用；本轮只提交实际有改动的后台、后端与指挥中心，商城仓保持干净且不创建空提交。
- 本地提交：后台 `4f98fd15`，后端 `e183fde`，指挥中心任务与验收记录 `4463893`；待推送并核对各仓 HEAD、upstream 与工作区清洁。

### ADMIN-FE-029：运营助手统计项自适应排布（2026-11-05）

- 用户补充验收要求：依据实际可用宽度自适应，窗口越宽，每行展示越多项。
- 正式任务已完成并归档：`01-tasks/completed/admin-frontend/ADMIN-FE-029-adaptive-assistant-breakdown-layout.md`，attempt 1 / QA_LEVEL=smoke。
- 统计分布列表使用自适应网格，窗口增宽后每行项目数增加；窄/宽窗口均验证无横向溢出。定向 E2E 1/1、类型检查、改动文件 ESLint、差异检查通过；未运行全量 E2E 或构建。脱敏摘要见 `05-verification/ADMIN-FE-029/summary.md`，截图和原始日志位于本地忽略证据目录。
- 仅修改后台统计列表布局，无 API 契约变化；按既有用户授权完成提交、推送及四仓工作区清洁核对。

### ADMIN-FE-030：运营助手刷新后恢复完整查询记录（2026-11-05，已完成）

- 用户确认会话不需要摘要保护，助手刷新后须保留完整回答、客户详情、统计与筛选；保留7天、最多10个会话、每会话最多10轮。旧摘要因详情已丢弃，仍提示重新查询。
- 正式任务已归档：`01-tasks/completed/admin-frontend/ADMIN-FE-030-operations-assistant-history-details.md`，attempt 1 / QA_LEVEL=smoke。
- 使用版本化浏览器存储；完成定向 E2E 10 次、类型检查、改动文件 ESLint 和差异检查。未运行全量测试或构建。截图与原始日志位于本地忽略证据目录；摘要见 `05-verification/ADMIN-FE-030/summary.md`。本地使用说明与 API 文档已同步；按既有授权提交、推送并清理有改动的后台与指挥中心仓。

### ADMIN-FE-031：移除运营助手旧摘要重复提醒（2026-11-05，已完成）

- 用户确认移除旧摘要会话反复出现的蓝色提醒，保留摘要内容。
- 正式任务已归档：`01-tasks/completed/admin-frontend/ADMIN-FE-031-remove-repeated-summary-alert.md`，attempt 1 / QA_LEVEL=smoke。
- 删除提醒组件，保留旧摘要内容与存储失败提示。3 项定向 E2E、类型检查、改动文件 ESLint 和差异检查通过；未运行全量测试/构建。按既有授权提交、推送后台与指挥中心仓。

客户查询已集成并归档：后端原始工作区新增/更新 8 个授权文件，后台 9 个；集成前备份与最终 SHA-256 在 `runtime/agent-customer-round-20261104/integration-backup/` 和 `integration-applied.json`。隔离 worktree 保留便于审阅。后端 `npm test` 271/271、完整 TypeScript 与构建通过；后台 typecheck/build 通过，ESLint 0 errors/82 warnings，助手 Playwright 32/32。联合合成 HTTP/浏览器 66 项断言通过，final-review.md 无 Critical/Important/Minor。文档中心工作流回归 16/16，两个任务 validator valid=true。

`ADMIN-FE-025` 已完成，恢复依据为 `runtime/assistant-round-20261104/admin-025-progress.md`、`admin-025-integration-applied.json` 和 `05-verification/ADMIN-FE-025/attempt-2/`。浮窗可拖动缩放、刷新恢复几何、即时用户/助手等待气泡、底部输入区均已验收；两个实际 Vue 模块HTTP 200确认新版本。原工作区三个文件已备份，其他业务改动保留，worktree保留待后续整理。

独立站 AI 客服已完成本地受控集成并归档。当前4项活跃（原业务4项 `migration_hold / attempt 0`）、93项完成、97项总计。客服 migration 只新增 `support_sessions`、`support_messages`、`support_faqs`、`support_audits`；本地副本表数由19增至23，迁移没有修改原有业务表。开发 `.env` 的客服功能开关为开、AI 开关为关；`.env.production` 哈希未变。商城 `3666`、后台 `9527`、API `3033` 和本地 MySQL `3307` 当前运行，生产服务未连接。

本轮本地验证包括后端客服测试40/40、完整 TypeScript/build/Prisma validate，后台客服 E2E 4/4/typecheck/build:test，商城客服/时区 E2E 11/11/type-check/build；API配置 HTTP 200，Socket 合成消息获得安全答复并清理，商城入口及离线邮箱/服务时间已在浏览器确认。商城 attempt 3 额外验证账号登出隔离、迟到恢复响应、游客 claim、临时恢复错误和中文移动面板。未运行全量测试、未用真实员工账号完成登录接待、未调用云模型。迁移前曾生成全库 SQL 转储，发现包含本地副本既有记录后删除；未查看或对外发送记录内容。实施与本地启动方法见[客服本地联调说明](../03-guides/customer-support-local.md)。

子代理 ID 仅用于本轮跟进；恢复依据为任务文件、准确代码版本、证据与交接记录。关闭会话后的自动续派尚未建立。

## 开售准备预备方案（2026-12-01，待讨论确认）

- 讨论入口：[独立站开售准备预备方案](../docs/proposals/2026-12-01-store-launch-preparation.md)。暂按2027年1月免费预约、2—3月正式开售；保留15%永久优惠码，首页与商品详情展示两款即将开售设备及演示，正式开售前补齐结账优惠码使用。
- 文档区分已明确方向与待定事项；用户后续确认实际范围后，再整理正式任务并派遣 Agent。本轮仅编写预备方案并追加本入口，没有创建任务、派遣、改业务代码、提交、推送或部署，任务计数及原四项 migration_hold 状态不变。
- 下次先读该方案，继续确定开售日期、素材、表单及优惠核销规则。上文服务运行和验收情况为历史记录，恢复执行前须重新核对实际环境及既有未提交成果。
- 2026-12-01 按用户要求把 SEO 加入同一预备方案，记录线上公开 HTTP 核对结果、收录基础 P0 问题、商品内容与媒体优化建议，以及主域名、关键词和 Search Console 等待定项。仍为讨论稿，未派遣或修改业务代码；原始公开探测记录在 `runtime/audits/seo-20261201/`。
- 2026-12-02 到货通知方向经用户澄清：旧预约与新订阅统一纳入对应商品开售后的到货通知，保留资料及永久优惠码，按邮箱和商品去重，不要求旧用户重填或重新订阅，也不增加逐条审核旧预约的产品流程；排除已退订、明确拒绝或无效邮箱。历史来源如实保留，不自动扩大为其他商品或长期促销订阅。详情已修订到预备方案；本轮仅更新文档，没有客户查询、迁移、发信或开发派遣。
- 到货通知开发期间，用户追加授权两个本人邮箱做真实投递测试，准确地址只在 `runtime/arrival-round-20261202/private/test-recipients.json`。此授权只覆盖明确标注测试的邮件，由主会话在模板完成后统一发送；不扩大至真实客户名单，worker和QA继续用邮件替身。状态与provider证据见本轮progress，不能将服务商接受当作最终送达。
