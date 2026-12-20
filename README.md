# 国家模拟器 · 烽火大陆

一部离线运行的架空 20 世纪上半叶国家战略推演小游戏：单文件 HTML、**手机横屏优先**（主验收视口 844×390，同时核对 667×375）、零外部资源、零网络请求。玩家从 16 国池中自选 8 国入图，选定年代、扮演国、难度、种子，并可为本国从多个「国家性格」中自选一种；每局推进 3 年，到期按综合积分排名，核心领土丢失达标即投降。

## 快速开始

1. 直接用浏览器打开 `国家模拟器.html`（手机可用文件管理器打开，离线即可）。
2. 开始页选择年代、勾选恰好 8 个入局国、选择扮演国与国家性格、难度与地图种子，点「开始游戏」。
3. 首次进入有 8 步新手引导，可随时跳过，之后可在「战报 → 手册」或菜单里重看。
4. 进度保存在浏览器 localStorage：自动存档每 60 天一次，「≡」菜单里有 3 个手动槽、删除、文本导出与导入。
5. Android 手机可安装独立应用「国家模拟器」（见下文「Android 独立应用（APK）」），点桌面图标直接进入、完全离线，不经过浏览器。

成品位置：`/root/workspace/hoi-mini/国家模拟器.html`；交付副本：`/sdcard/Download/DSH-Go/国家模拟器.html`；Android APK：`/sdcard/Download/DSH-Go/国家模拟器.apk`。

## 操作说明

- 顶栏：国旗、国名、政体与**国家性格**、日期与年代进度、**「下一天」按钮（始终可见，点击手动严格推进 1 天，并暂停自动速度/自动跳过；遇事件、和谈或结算会弹出处理，不连续快进）**、暂停/继续、1×/2×/4× 速度、「指令」按钮（作弊/上帝面板）与「≡」菜单。指令面板内的「跳过 1 天」与「自动跳过回合」仍保留。
- 资源条（可横向滑动）：政治点 PP、国策点 FP、科研点 RP、稳定、战争支持、人力、民用工厂、军用工厂、钢铁/燃料/稀有/粮食满足率、世界紧张度。**点任意一项打开国家账本**：PP/FP/RP 每日收入逐行来源、资源供需、全部修正来源（政体/国家特质/国家性格/法案/科技/国策/事件/难度/时代/货币政策/作弊）与关键乘数。
- 地图：拖动平移；双指捏合、滚轮或 +/− 缩放；「全图」「首都」快捷定位；点省份打开省面板。
- 省面板：归属、核心、人口、资源、槽位、抵抗/破坏/轰炸、建筑、驻军；己方省份可直接排队建设（12 种建筑）、逐级拆除己方建筑（不返还建造点，立即释放槽位）与征召（6 种师编制，本省为部署地）；驻军列表显示每支部队的调用状态：待命 / 行军中（目的地）/ 进攻中（目标）/ 登陆中（目标）/ 交战中（所在省）；「选中本省全部己方部队」后，地图上方出现「行军/进攻」「登陆作战」按钮，再点目标省下达命令。
- 军队页·调动单位：顶部「调动单位编制库」可自建、命名、编辑、复制、删除陆/海/空编制，配置人数与对应装备（陆军步兵装备/火炮/装甲车辆，海军驱逐/巡洋/战列/航母，空军战斗机/近支/轰炸机）；人数与装备点上限由国策、科技与工业规模决定。输入数量即可按支排队建立（单次最多 20 支、队列上限 40 支，每支按编制天数耗时），建造中可取消并返还 80%；建成后作为成建制单位可在陆军/空军/海军列表整支调动、执行任务或解散（返还 50%）。原有固定师编制、空军联队与分舰队保留为预置；陆军部队列表同样显示每支部队的调用状态（待命 / 行军 / 进攻 / 登陆 / 交战）与目标；AI 脚本也会自行创建与使用自定义编制。
- 底部页签：地图、国策、政治、科研、生产、军队、外交、贸易金融、战报。战报里还有当前积分榜与规则手册。
- 弹窗自动暂停时间：随机/链式事件（选项带效果预览）、和平提议、到期结算、货币危机等；处理完自动恢复原速度。
- 指令面板：点「指令」或在任意非输入框位置按 **/** 键打开；输入关键词或 /指令名筛选；开关型再次点击关闭并立即生效（无限点数/人力直接到上限，瞬间建造/科研/国策/建军立即完成当前队列）；数量类指令带数字输入框，留空用默认值；`annex` 带目标下拉；执行或切换指令后列表停在原滚动位置。指令列表带资源/金融/时间/军事/内政/科研/地图/外交/全部分类页签，默认只显示资源类，搜索时跨分类匹配。面板顶部有「跳过 1 天」手动按钮与「自动跳过回合」开关：手动严格推进 1 天，自动按 1 天一步持续，遇事件、和谈、autoPause 或结算自动停止并关闭。菜单里可保存/读取/导出/导入文本存档；Esc 关闭菜单、作弊面板、账本或引导。
- 横屏布局：页签竖排在左侧（地图、国策、政治、科研、生产、军队、外交、贸易金融、经济、战报），顶栏压缩为一行，省面板从右侧滑出，开始页国卡 4 列、年代卡 3 列、年代与国卡区域可滚动；较矮视口下内容区独立滚动，顶栏/资源条/底栏不遮挡地图与弹窗。**「开始游戏」「读取存档」固定在底部独立操作栏，不遮挡国卡、年代卡与设置；开始页内容区独立滚动；开始页始终按当前屏幕方向正常显示（竖屏时可上下滑动选国）；点击「开始游戏」进入游戏后，若仍是竖屏视口则整页自动旋转 90° 成横屏舞台（无需开启系统自动旋转，也不依赖屏幕方向锁定）；返回开始页恢复竖屏。**

## 玩法

### 年代、名单与胜负

- 三个年代：1928 战间期、1936 大战前夜、1943 总体战，各推进 3 年。
- 16 国池（维斯兰、诺德海姆、塔拉维亚、科斯特里亚、赫尔登尼亚、瓦尔米亚、泽尔尼克、阿斯特里亚、米拉维亚、奥伦提亚、苏维兰、卡西米尔、埃斯特里亚、蒙提亚、德罗瓦、帕拉迪亚），每局自选 8 国；落选国不生成在地图上。
- 每局程序化生成 300–400 省（实测 30 种子 331–390，平均 361），海区 10 个；同种子 + 同名单可完全复现（含大陆原型、海岸线与八国版图）。地图有 4 种大陆原型（弯月大陆、爪形大陆、长岸大陆、双瓣地峡），由骨架胶囊 + 海湾雕刻 + 多层域扭曲噪声生成海岸，带半岛、深湾、内海、地峡与岬角；8 个国家按 6 种形状偏好（长条、长带、楔形、双翼、沿海、紧凑）生长，版图不再是圆团。形状指标由 map 套件约束：大陆凹凸度 ≤0.78（实测 0.55–0.69）、每局 ≥2 个长宽比 ≥1.7 的狭长国家、4 种原型都会出现、海区网络连通。
- 积分 = 领土 + 工业 + 军力 + 科技 + 发展 + 稳定支持 + 首都；核心领土丢失 ≥70% 或首都失守且丢失 ≥50% 即投降并退出排名。玩家投降即结算；结算后可「继续沙盒推演」（投降后转为观战）。
- 难度：简单 / 普通 / 困难，经统一修正账本作用（玩家与脚本对手分别有修正）。
- **国家性格**：开局可为扮演国从 7 种性格中自选，默认继承国设（继承国设 = 该国原始性格）。7 种：工业立国（建设 +6%、生产 +4%）、军事扩张（攻击 +5%、人力 +4%）、守土保民（防御 +8%、稳定 +2）、海军立国（海上战力 +8%、生产 +2%）、工商贸易（政治点 +6%、科研点 +3%）、孤立自守（稳定 +3%、资源 +6%）、机会主义（攻击 +3%、防御 +3%、政治点 +3%）。性格会写入修正账本并在顶栏、政治页、账本中显示；若该国由脚本驱动（例如观战/沙盒），脚本按所选性格的科研、国策、外交与宣战偏好行动。测试可核对：`tests/suite-sim.mjs` 统计 7 类性格的科研/国策签名全部可区分。

### 内容规模

国策 368 个（16 国 × 23 节点：总纲、工业 5、军事 5、政治 4 + 2 条互斥路线、外交 5、终章；含前置科技门槛与互斥组）、事件 111 个（60 个全局事件、5 条链式事件、16 国各 2 个专属事件、货币危机等）、决议 38 个、科技 32 项（含装甲/摩托化/陆战模板解锁）、师编制 6、飞机联队 3、舰船 5、建筑 12、法案 4 类共 15 档、作弊 40 条、图标 101 个。
- 美术：正式像素素材已由助手按 GPT 模板（`gpt-pixel-template-pack`）填入并接入——标题字、16 面像素国旗、101 个像素图标（含模板 31 个有效槽位，第 32 槽 reserved 未编造）、8 张事件插画、16 个头像、九宫格弹窗与四态按钮、3 枚徽章与沙漏；全部内嵌单文件离线（`src/art-assets.js`，由 `tools/gen_art.py` 生成），成品素材在 `art-out/`，核验记录 `art-out/VERIFY.md`。

### 联动与统一账本

- `E.collectModSources` 汇总政体、国家特质、国家性格、法案、科技、国策/决议/事件修正、时代、难度、货币政策（利率、管制、印钞）与作弊；`E.mods` 求和并缓存；`E.getIncome` 逐行算 PP/FP/RP（基础 × 稳定度 × 各来源 × 贸易加成）；`E.countryStats` 管资源供给/需求/满足率、建筑统计、人口等。
- 稳定度下降 → 三种点数收入下降、罢工事件权重上升；教育类国策（政治第 4 层等）→ 科研点收入上升、同一研究推进更快；装甲科技 → 解锁装甲师且攻击力更高；持续战争 → 战争疲劳上升、稳定与科研收入低于和平基线、厌战事件权重上升；事件有选项取舍与后续链式事件；法案+科技+国策叠加后账本逐行相加等于合计，界面与测试同源。
- 经济：每日民用工厂产出建设点、军用工厂按生产线产出装备、船坞产出舰船、训练队列按天推进；资源满足率影响生产与稳定；受真实账本约束。
- 军事：陆战（组织度、兵力、装甲/突破、地形天气、工事、空军/CAS、登陆惩罚、补给、将军宽度）、空军（制空/近距支援/战略轰炸/海上打击/休整）、海军（海区、巡逻/破交/护航、制海权、沉船与运输船）、登陆（制海权 + 运输船 + 港口沿海省 + 倒计时）。
- 贸易：四资源余缺自动进出口；贸易协定（20 政治点，3 年；续签 15，中止）；关税低/保护/高（20 点，进口效率 1.10/0.95/0.80，关税收入 0/5%/10%；玩家可随时改选，AI 仍受 60 天冷却）；进口配额 0/25/50/75/100%；禁运、断供；报复性关税、反倾销税（均减半对方流入）、出口补贴（240 天）；贸易集团（最惠国、关税同盟、结算安排，当前类型可点击改选）；世界资源市场政策（市场定价/限产保价/出口倾销，当前政策可点击改选，AI 仍受冷却）；金融制裁（冻结资产、切断结算、黄金禁运、拒偿与追债，已生效制裁可点击解除）；汇率操纵指控；战争自动断贸并解除集团；AI 同样签署协定、组建集团、关税、配额、制裁、禁运并反制。
- 汇率与货币：16 国 16 种原创货币，金平价 1.000，管理浮动；每日压力 = 贸易差额、通胀差、利率差、储备、战争风险（含失土与封锁）、外债、国际紧张、资源出口结构、短缺，再乘管制系数；汇率走势每 15 天记录。工具：主动贬值/升值、动用储备干预（10/20/30）、调整基准利率、外汇与资本管制（0/1/2）、印钞与战争公债、外债借款、债务违约；各自有成本、副作用、冷却。汇率 ≥1.35 且储备 <15（或 ≥1.80）触发货币危机事件；通胀拖累稳定；贸易逆差消耗储备。
- 世界资源市场：世界价格由总供需比、限产保价（供应份额 ≥30%）、出口倾销（剩余 >1）、战争、紧张度决定（0.55–1.90）。限产保价推高价格、支撑本币；倾销压低价格、扩大出口，并给进口国施加「被倾销」修正（生产 -4%、稳定 -1，45 天）；影响汇率压力、储备与稳定。

### 作弊 / 上帝面板

40 条作弊（≥24）：开关型（无限资源、无限政治点/国策点/科研点/人力、零通胀、瞬间建造、瞬间建军、瞬间国策、瞬间科研、无限建筑槽位、无敌部队、一击必胜、冻结脚本对手、补给无消耗、免费生产、全图情报等）与即时型（完成当前国策、稳定支持拉满、全科技解锁、全军满员、直接加师、加飞机、加舰队、直接加航母、直接加装甲装备、吞并某国、占领全图、强制事件、跳过 30 天、世界紧张度、全国发展拉满、修复全国、立刻停战、令敌国投降、世界大战、重置冷却、外汇储备、免除外债、汇率回归平价等）；数量类作弊带数字输入框，留空使用默认值。使用后结算会注明「使用过外挂」。面板内还提供手动「跳过 1 天」与「自动跳过回合」控制。作弊状态随存档保存。

### 二级页签、战后条约与金本位经济（v29）

- 紧凑界面：全局基础字号、按钮与面板文字显著缩小；政治页分为概览/法案/决议，贸易金融页分为货币与汇率/贸易与收支/世界市场/贸易伙伴与制裁，军队页分为陆军/空军/海军/调动单位；指令面板按分类筛选，默认只显示资源类，搜索仍跨分类匹配。
- 战后条约：每个省按人口、工业、首都、沿海折算独立战争分值（`E.provinceWarPoints`）；已占领的对方核心省累计为可用战争分数；条件花费按对方全部核心省总分计算：成为附庸 35%，割让 10%/25%/50% 土地分别花费 10%/25%/50%。条款总花费不超过可用分数时对方接受；不足则拒绝、战争继续并进入 30 天冷却。割地按分值从高到低从对方非首都核心省划转，签约后先恢复双方占领区再执行割让，始终保留对方首都。
- 附庸：保留国家与首都但臣服；退出与宗主战争、禁止独立宣战与议和、随宗主加入战争、每年上缴约 10% 年度收入；外交卡显示「附庸 · 宗主」，地图首都标签显示「·附庸」。
- 经济（金本位）：新增独立「经济」页签，列出各国金平价（rate/base）、本币含金量（base/rate）、黄金储备（现有储备）、外债与贸易差额/进出口折金、黄金储备/外债覆盖率、黄金储备可支付进口天数、通胀/CPI、汇率与对金平价偏离；点击总览行可查看该国详情。只读现有 fx 与贸易数据，不新增每日经济变量。

### 开始主界面、GDP 财政与成就合集（v30）

- 开始主界面：游戏打开先进入独立主页（像素标题图、16 国旗帜、开始游戏/读取存档/成就合集三张入口卡、成就摘要与下一项推荐）；进入原开始设置页后可点「‹ 主界面」返回；开始游戏与读档沿用原有流程。
- GDP 与财政：`E.gdp` 由省份人口、民用/军用/船坞工厂、基础设施、学校/研究所/医院、贸易出口与稳定/战争疲劳/生产修正派生名义 GDP；`E.fiscal` 计算税率（经济法 + 关税）、征收效率（稳定、学校、基础设施）、税收、行政/建设/科研/军事/外债利息支出、财政平衡（按 3% GDP 区分盈余/赤字/平衡）、财政储备（金）与赤字转外债；`E.updateFiscal` 每日结算，每 15 天记录金本位 GDP 历史（`c.gdpHistory`，最多 80 点）。财政盈余/赤字以「财政盈余/财政赤字」修正行进入统一账本，影响建设、科研、稳定与战争支持；经济页总览与详情展示 GDP（金）、税收、支出、平衡、储备与明细，资源条新增 GDP(金)/财政入口与账本财政段；旧存档自动补齐 `fiscal/gdpHistory/ach` 字段，序列化深比较保持一致。
- 经济页折线图：`UI.gdpChartHtml` 以统一坐标轴绘制 8 国金本位 GDP 折线（读取 `c.gdpHistory`），带数值刻度、天数标签、高亮选中/本国与图例（最新值），随日期推进刷新。
- 成就合集：`LN.ACHIEVEMENTS` 共 19 项（一次性 10 / 累计 9；难度 简单/普通/困难/史诗；分类 战争/外交/建设/科研/经济/其他），每项带称号、条件与图标（17 个自绘 12×12 像素矩阵图标，`LN.achIconSvg`）。引擎在 `state.ach.c` 精确累计玩家事件（宣战、组建部队、科研/国策完成、建造完成、占领省份、迫降敌国、战后条约、附庸、作弊指令、结算获胜、GDP/财政储备峰值），AI 事件不计入；界面 `UI.achSync` 将计数同步到跨对局永久存储 `localStorage.lnage_achievements_v1`（已解锁、累计总数、历史最佳、对局内已同步计数），刷新、读档、开始新对局不会重复计数或重复弹窗。成就合集弹窗可按分类筛选，显示称号、条件、类型、难度、图标、当前/目标进度与达成日期。
- 成就滑入提示：一次性达成与累计进度增加时，从右侧滑入小面板（图标 + 称号 + 条件/进度），同一时刻只显示一条，其余排队，3200/2000ms 自动收起，`pointer-events:none` 不拦截操作；`prefers-reduced-motion` 下改为淡入/静态；刷新与读档不重弹。
- 省面板缩框：横屏右侧省面板改为按内容收缩（宽 ≤290px、最高约 72% 地图高度/300px），竖屏同样按内容收缩（最高 42%/300px），关闭按钮、字号与间距更紧凑；省信息、拆除/建设/征召/驻军操作全部保留。

### API 模式（v23 / v24，OpenAI 兼容接口）

- 入口：开始页「AI 设置（未开启）」、局内「≡ 菜单 → AI 设置」、政治页「AI 政策」子页签、国策页顶部「AI 国策微调」框、外交页「外交聊天」小模块、聊天弹窗内「AI 设置」。默认关闭；未开启时游戏不发出任何网络请求，保持完全离线。
- 设置：Base URL、API Key、模型名、启用开关、调用级别（轻度 / 普通 / 重度）、模式难度（简单 / 普通 / 困难）、后台 AI 自动外交开关，以及「测试连接」。Base URL 填到 /v1 即可（程序自动补 /chat/completions）；仅允许 HTTPS（本地 mock 允许 127.0.0.1 / localhost）。模型名可点「自动提取模型」按钮（GET {Base URL}/models，兼容 OpenAI 的 data[].id 与 models[] 格式）从接口拉取并下拉选择；模型留空时保存/测试或打开已启用的设置也会自动提取并选用第一个模型（APK 原生桥同时支持 POST 与 GET）。API Key 只保存在本机 localStorage（`lnage_ai_v1`），不写入存档导出、日志或 state；设置保存后 state.ai 只同步非敏感的 on/level/difficulty/auto。
- 调用级别与模式难度：轻度/普通/重度分别设置输出上限 450/750/1200 token、上下文详略、自动外交频率（每 14/7/4 天，每周最多 1/1/2 次）与聊天记忆条数；难度通过提示词注入（简单更宽松、困难更严苛），不是生成难度。所有请求均 POST 到用户配置的 OpenAI 兼容 `/chat/completions`，要求严格 JSON，并做结构校验。
- JSON 解析容错与自动修复：所有 JSON 类请求默认带 `response_format: {"type":"json_object"}`（接口不支持并报错时自动去掉该字段重试一次）；模型输出带 `<think>` 思考块、markdown 代码围栏、前后说明文字、注释或尾逗号时自动清理并提取 JSON（平衡括号扫描 + 去除注释/尾逗号，按期望字段校验）；若仍无法解析或输出被截断，会追加一次「只输出合法 JSON」的修复请求并将输出上限提高到原级别的 1.8 倍（最高 3200 token）；仍失败才报错并附返回片段。提示词同时要求压缩文字、优先保证 JSON 完整。
- AI 政策（广义政策）：政治页新增「AI 政策」子页签。输入意图（建军、打压某国、购买资源、研发技术、民生等）后，AI 返回分析、更具体的政策描述与恰好 3 个方案，每项含政策点/国策点代价、条件、后果说明与效果参数。AI 只填参数，不做计算：`engine-ai-policy.js` 的 `E.aiPolicyCheck / E.aiPreviewOps / E.aiApplyPolicy` 按白名单与限幅实时校验并计算影响（点数、稳定/支持/疲劳、通胀/储备、紧张度、关系、装备/舰船、建筑、科研加速、国策进度、临时修正；外交后果同样由脚本按参数执行并有 ±25 关系 / ±15 稳定 / 修正幅度限制）。越界或未知类型/目标/条件/非法 JSON 均被拒绝，界面标「不合法」且不可推行；合法方案扣点后写入日志、修正账本与 `c.aiPolicy` 历史。基础法案、决议、国策全部保留。
- 国策微调：国策页对当前/下一可推行国策提供「AI 生成 3 个微调方案」，每项含 `focusId / rewardPct / costPct / reason`；`E.aiApplyFocus` 强制 -30..30 整数并校验候选国策，超出即拒。生效后国策完成时效果按 rewardPct 缩放、所需国策点按 costPct 缩放（`E.focusEffectsOf / E.focusCostOf` 接入完成与每日推进），面板显示「AI 微调」，基础国策树完整保留。
- 外交聊天与朋友圈：每个国家有程序化像素风小人（`ai-avatars.js`：16×16 像素网格，SVG `shape-rendering="crispEdges"` 像素块按国色生成制服、肤色、发型、发色、帽子、表情与配饰，无平滑图元/渐变/外链/emoji）。外交页新增「外交聊天」小模块（显示各国小人、未读角标、最近消息），点开是微信式近乎全屏弹窗（97vw × 94vh，v1.6 重做）：顶部品牌条与「对话 / 朋友圈」页签；左侧 176px 对话列表（头像、国名、最近消息、未读数）；右侧对话区占主要宽度，消息区自适应占满剩余高度（844×390 下约 200px+），气泡为微信式浅色/绿色，底部依次是单行可横滑的「我方提议」工具条与紧凑输入栏 + 绿色发送按钮。玩家可与任意国家领袖对话，AI 以对方领袖身份回复并可附带提议（relation / nap / trade / alliance / peace），提议需玩家点「接受/拒绝」后由引擎校验执行。朋友圈改为开局即有、实时本地更新：每个 AI 国家开局各预置 2 条既有动态；随日期推进与游戏事件（战争/停战、同盟、互不侵犯、贸易、制裁、关系骤变、稳定/支持大幅变化，以及科研/国策/政策/法案/选举/外交日志、日常风味）自动本地发布（不调用 AI 接口、无生成按钮，API 关闭时同样工作）；支持「全部 / 我的 / 各国」筛选查看每个国家自己的朋友圈、点赞与玩家亲自发表（自己的动态由玩家撰写，不自动生成）。
- 主动来信与自动外交：`E.aiIncomingCheck` 在关系低于 -35（如被打压）、交战疲劳高、遭制裁/禁运或例行接触时触发对方主动来找玩家（冷却 12/30 天），UI 异步生成消息写入聊天并提示未读；失败不写入任何内容。可选后台自动外交仅作用于 AI 国家之间（relation/nap/trade/alliance），按调用级别限频，失败/超时记录后回退原确定性 AI，不阻断游戏。
- 玩家提议由亲密度 + 威慑决定：`E.diploDecision / E.playerPropose` 统一用于外交页按钮与聊天内「我方提议」（互不侵犯、贸易、同盟、军事通行、保证独立、示好；战时为停战）。对方接受与否取决于双边亲密度（关系值）与相对威慑比（`E.deterrence`：威慑加成 = (我方/对方 − 1) × 30，夹在 -15..+25；威慑比 ≥ 5 时进入「绝对威慑」，威慑加成上限提高到 +50 并免除亲密度硬门槛），并设硬门槛（如同盟需亲密度 ≥ 20、互不侵犯 ≥ -25）。接受则条约/贸易/停战生效并写日志，拒绝则不生效（关系 -1）并给出包含亲密度、威慑比、加成的中文原因；外交页显示「对方态度」，聊天中显示「我方接受/我方拒绝」消息。
- Android：Manifest 仅新增 `INTERNET` 权限；`MainActivity` 注册原生 `AIHttp` 桥（`@JavascriptInterface post`），只允许 HTTPS 或本机 mock 地址、连接超时 15s / 读取 45s / 响应上限 2MB，结果经 `__aiHttpCb` 回传，WebView 仍只加载本地资产。未开启 API 时不发起任何请求。

## 架构

- 单文件构建：`src/shell.html` + `src/style.css` + 数据脚本（content-core、content-countries、content-focus、content-decisions、content-events、content-achievements、art、art-assets）→ `<script id="ln-data">`；引擎 16 个文件 → `<script id="ln-engine">`（`LN.Engine`）；界面 11 个文件（ui-core、ai-prompts、ai-avatars、ui-ai、ui-sfx、ui-map、ui-panels、ui-trade、ui-economy、ui-modals、ui-main）→ `<script id="ln-ui">`；样式为 `src/style.css` + `src/style-ai.css`。`build.mjs` 拼接并校验外链与临时标记。
- 引擎（无 DOM 依赖）：engine-core（哈希/RNG/日期）、engine-ach（成就计数与峰值）、engine-fiscal（金本位 GDP 与财政）、engine-map（4 种大陆原型的轮廓 + 海湾/噪声海岸、Voronoi 省图、形状偏好八国版图、海区锚点与首都）、engine-state（对局创建/国家/单位/军团/初始经济）、engine-ledger（修正账本、收入、排名）、engine-ops（条件、操作、法案、决议、事件效果）、engine-ai-policy（AI 政策校验/预览/执行、国策微调、聊天消息与朋友圈存储、主动来信、外交提议与自动外交、亲密度+威慑的玩家提议决策）、engine-econ（科研、国策、建设、生产、训练、每日经济）、engine-war（外交/战争/移动/战斗/空军/海军/投降）、engine-fx（货币与汇率）、engine-trade（贸易、贸易战、世界价格）、engine-events（事件权重/队列/链）、engine-ai（7 种性格脚本对手：科研/国策/法案/建设/征兵/生产/贸易/金融/外交/战线/登陆）、engine-commands（tickDay、结算、作弊、序列化与公开 API）。
- 界面：不直接改引擎内部，按钮全部走 `LN.Engine` 公开命令；整页重渲染但保留滚动位置；弹窗与引导期间暂停时间；每帧用 `Date.now()` 差值推进（1× 680ms/天、2× 340、4× 170）。
- 性能：账本与统计有 WeakMap 缓存（按稳定度/科技/修正签名与 `state._rev` 失效）；海军战力、海权与贸易风险预计算。
- 存档：`E.serialize/deserialize`（版本 2，JSON 文本），localStorage 键 `lnage_auto_v1`、`lnage_slot_1..3`、`lnage_settings_v1`、`lnage_tutorial_v1`、`lnage_achievements_v1`（跨对局成就）、`lnage_ai_v1`（API 设置，仅存本机，含 Key，不进入存档）。

## 构建

```sh
cd /root/workspace/hoi-mini
node build.mjs
# built 国家模拟器.html ...
```

构建会拒绝任何 http(s) 外链、外链脚本/样式以及 TODO/FIXME/临时处理 字样；最终成品为单个 HTML。

## 交互与界面（v15）

- 动效 token：`src/style.css` 末尾新增 `--dur-instant 90ms`、`--dur-fast 160ms`、`--dur-base 240ms`、`--dur-slow 360ms`，缓动 `--ease-out cubic-bezier(.22,1,.36,1)`、`--ease-in`、`--ease-standard`，间距 `--sp-1`~`--sp-5`（4/8/12/16/24px）；只用 CSS transform/opacity 与颜色/阴影反馈，不引入动效库。
- 转场：开始页↔游戏 `screen-enter` 240ms 淡入；页签切换面板 `fs-rise-in` 160ms（地图用 `fs-fade-in`）；弹窗遮罩淡入 + 卡片 `fs-pop-in` 240ms；省面板横屏从右侧滑入 `fs-slide-in-right` 240ms（竖屏旋转舞台用上滑）；toast 上浮 240ms；8 步引导前进/后退带方向 `fs-tut-next/prev` 与 8 个进度点；国卡点击脉冲与勾选弹跳、年代卡脉冲、按钮/选项按压位移。
- 不重播与可打断：`UI._fx` 记录前一屏/页签/弹窗/省/引导/toast 键，只有键变化才挂入场类，时间推进（tick）整页重绘不会重播；关闭弹窗/省面板时真实 DOM 立即移除，并克隆一份去掉 `id`/`data-act`、`aria-hidden`、`pointer-events:none` 的 `.modal-ghost`/`.drawer-ghost` 淡出，`animationend` + 380ms 兜底清理，快速连点不会被旧定时器卡住；打开弹窗记录触发元素并在关闭后归还焦点，`Esc` 可关闭菜单/作弊/账本，按钮触发的弹窗关闭后焦点回到原按钮。
- 减弱动态：`@media (prefers-reduced-motion: reduce)` 关闭位移、缩放、脉冲与循环动画，保留 140ms 原位透明度淡入与 120ms 淡出（`.modal` 本体不再弹跳），引导、弹窗、抽屉仍可正常开关。
- UI 优化：横屏资源条标签/数值升到 10/13px、顶栏按钮 34px、页签 42px 且激活态带左侧金色条、面板标题 19px / 卡片内边距 8×10px、地图工具组加底框与阴影、省面板加硬阴影与标题字距、弹窗动作按钮最小 34px；竖屏开始页隐藏国卡小旗、国名不再截断，开始/读档按钮组吸底，头像与字号略放大；统一 `:focus-visible` 3px 藏青描边。保留暖纸底、军绿顶栏、金色高亮与 2px 硬边像素兵棋风格，不改变调色与像素素材。

界面截图对比：`tests/screens/ui-before-*.png`（v14 基线）与 `tests/screens/ui-after-*.png`（v15 优化后），转场截图 `tests/screens/ui-motion-modal.png`、`ui-motion-after.png`；9 维自查记录见 `tests/screens/UI-REVIEW.md`。

## 交互音效（v16）

- 范围：只做用户触发的界面交互提示音，无背景音乐、环境音或按游戏 tick 自动播放的音效。音效全部由 Web Audio 实时合成（`src/ui-sfx.js`），无音频文件、零外链、不依赖第三方库。
- 12 种独立音色：`tap`（通用按钮）、`select`（国卡/年代/扮演国/性格/难度）、`tab`（页签）、`open`/`close`（弹窗、菜单、账本）、`drawer`（省面板/省份切换）、`step`（引导前进后退）、`toast-good`/`toast-bad`（成功/失败提示）、`toggle`（速度、暂停、设置开关）、`start`（开始游戏）、`on`（重新开启音效）。
- 触发与静默：音效只在点击、键盘（Esc、`/`、作弊输入确认）与地图真实选省的用户手势中播放；每次点击根据动作结果只选一种音色。`UI.S.sfxOn` 关闭时不创建/恢复音频，关闭后全部静默；`UI.sfx.toggle()` 把偏好保存到 `lnage_sfx_v1`（默认开启），刷新后保持；浏览器不支持 Web Audio 或初始化失败时静默降级，不影响游戏。
- 开关入口：开始页「设置 → 音效」与局内「菜单与存档 → 其他」都有 `交互音效 开/关` 按钮（`data-act="toggle-sfx"`、`aria-pressed`），状态写入 `UI.S.sfxOn`。
- 测试：`node tests/e2e-sfx.mjs` 在真实 Chromium 中监听 `OscillatorNode.start` 验证音效节点实际触发，并断言关闭后静默、刷新保持、tick 不发声、键盘 `/` 与 Esc 触发音效、控制台 0 错误、零外部请求；截图 `tests/screens/ui-sfx-menu.png`、`ui-sfx-start.png`。

## 调动单位（v18）

- 编制库：`state.mobTemplates` 保存所有国家的自定义编制（`id`、`owner`、`branch: land/sea/air`、`name`、`manpower`、`equip`）。玩家在军队页创建/编辑/复制/删除；AI 在 `aiWeekly` 中通过同一 `E.createMobTemplate` 自动创建（每国陆/海/空至多各 1 个）。
- 编制模式：`land` 配步兵装备/火炮/装甲车辆（装备点权重 1/4/8，每 150 人至少 1 件步兵装备）；`sea` 配驱逐/巡洋/战列/航母（18/40/100/130，按舰船需求最低舰员 60/140/350/500 人）；`air` 配战斗机/近支/战术轰炸机（1/1/2，10–100 架，最低勤务人数 100+20×架数）。人数与装备点上限由 `E.mobCapacity` 计算：工业规模（民工 + 军工 + 半数船坞）、已完成军事/工业国策数、军事相关科技数、经济/兵役/教育法案与相关修正共同决定。
- 排队与快照：`E.queueMobUnit` 在入队时校验当前上限并一次性扣除人力与装备/舰船；每次最多 20 支、队列上限 40 支，每国每日只推进队首 1 支，建成一支后下一支才开始。每支队列项与建成单位都保存独立的配置快照，之后编辑/删除编制不改变已排队与现役单位。取消返还 80% 人力与装备；解散仅限非交战/非行军/非被围单位，返还 50%。
- 单位兼容：自定义陆军写入 `state.units`（`snap` 快照，含攻防/装甲/穿甲/组织/速度/燃油）；自定义海军写入 `state.fleets`（`snap.ships`，沿用舰队任务与调动）；自定义空军写入 `state.airWings`（`comp` 保存战斗机/近支/轰炸机数量，空战按各机型分别计算）。旧固定师模板、联队与分舰队逻辑保持可用。
- AI 与存档：AI 使用本地脚本（非 LLM），按轮换顺序在队列未满时尝试建立陆/海/空编制；AI 编制与玩家编制共用库存与上限规则。`state.mobTemplates`、`state.nextMobTplId`、`c.mobQueue` 随自动/手动存档与文本导入导出保存；读取旧 v2 存档时 `E.ensureMobState` 自动补空编制库与空队列，原有部队保留。
- 测试：`node tests/test-mob.mjs`（引擎：上限/三类编制/批量队列/取消/快照/解散/旧档/AI）；`node tests/e2e-mob.mjs`（真实浏览器全流程）；截图 `tests/screens/e2e-mob-library.png`、`e2e-mob-editor.png`、`e2e-mob-queue.png`、`e2e-mob-units.png`。

## Android 独立应用（APK）

「国家模拟器」是把同一份《国家模拟器》单文件游戏包进 Android WebView 的独立离线应用：有桌面图标，点开直接进入游戏，不经过浏览器。

- 交付：`/sdcard/Download/DSH-Go/国家模拟器.apk`（689546 字节，sha256 `18eaf3c51ad941136d04c6f7a4213436b0bb68ce339699c57ded972370c7fa85`）；构建目录副本 `android/build/国家模拟器.apk`。包名 `com.lieguo.niandai`，版本 2.1（versionCode 12），minSdk 26（Android 8.0），targetSdk 34。应用显示名与游戏内标题均为「国家模拟器 · 烽火大陆」。
- 安装：在手机「文件管理」里打开上述 APK，按系统提示允许「安装未知应用」后安装。应用仅声明 `INTERNET` 权限，且只在用户开启 API 模式并填写自己的接口地址后才会发起请求；默认关闭 API 时不需要浏览器、账号或联网，保持完全离线。
- 启动封面与图标：`android/cover-src.webp` 是用户提供的「100分/神作」图。桌面图标采用从用户提供的游戏界面截图中裁剪的左栏「地图」图标（`android/icon-src.png`，432×432 黄底方形），生成 mdpi/hdpi/xhdpi/xxhdpi/xxxhdpi（48/72/96/144/192 px）以及 432×432 的自适应前景；启动封面为 1080×1137，保持 1440:1516 原比例，用 `CENTER_CROP` 居中裁切、不拉伸。启动时先显示封面，页面加载完成后淡出到开始页，不会自动开局。
- 横屏与沉浸全屏：Activity 固定 `sensorLandscape`，并在 API 24+ 通过 `setResizeableActivity(false)` 关闭多窗口；沉浸式粘性全屏隐藏状态栏与导航栏；API 28+ 读取 `DisplayCutout` 四边安全区并给根布局加内边距，回到前台或重新获得焦点时重新应用全屏。
- 离线与安全：WebView 只加载本地 `file:///android_asset/column_age.html`，其他 URL 一律拦截；APK 里的 `assets/column_age.html` 由 `build_apk.sh` 从工作区 `国家模拟器.html` 重新构建并复制（SHA-256 `de129a2a495aebed3989d0a946d7603e85d603c172248c825aed6b7e72bbf8b2`，1256938 字节）；Manifest 仅声明 `<uses-permission android:name="android.permission.INTERNET" />`；API 请求走原生 `AIHttp` 桥（仅 HTTPS 或 127.0.0.1/localhost、15s/45s 超时、2MB 响应上限），无统计 SDK、无外链；`resources.arsc` 以未压缩方式存储，满足 targetSdk 30+ 的安装要求。
- 独立存储与旧进度迁移：应用使用自己 WebView 的 localStorage，与手机浏览器存储互相独立。旧进度迁移：先在浏览器版「≡」→「菜单与存档」→「文本存档」点「导出到文本框」或「复制文本」，把文本发到手机；再在 APK 开始页点「读取存档」→「从文本导入」粘贴后点「导入文本」（局内也可从「≡」菜单的文本存档框导入）。导入成功后显示对应国家与日期，作弊开关随存档一起保存。包装层没有禁用 WebView 长按，文本框可调出系统粘贴菜单。卸载应用或清除应用数据会清空本地存档。
- 返回键：引导显示时先跳过引导；有菜单/作弊/账本/编制弹窗时先关闭；局内打开「菜单与存档」；在开始页按返回则退出应用。
- 音效：包装层关闭了 WebView 的媒体手势限制；交互音效仍由游戏内首次触摸后的操作触发（Web Audio 在首次用户手势时解锁）。
- 重建（默认工具：aapt、aapt2、zipalign、apksigner、OpenJDK 17 `/usr/lib/jvm/java-17-openjdk-arm64`、`/usr/lib/android-sdk/platforms/android-23/android.jar`、`/usr/lib/android-sdk/build-tools/debian/lib/dx.jar`、python3 + Pillow；可用 `JAVA_HOME`、`ANDROID_JAR`、`DX_JAR`、`DEST_DIR` 等环境变量覆盖）：

```sh
cd /root/workspace/hoi-mini/android
bash build_apk.sh      # 重建 HTML → 复制资产 → 生成图标/封面 → aapt/javac/dx → zipalign → 签名 → 复制到 /sdcard/Download/DSH-Go/
node test-apk.mjs      # APK 静态验收：包信息、权限、资源、哈希、对齐、签名
node test-backjs.mjs   # 在 Chromium 中直接执行包装层的 BACK_JS
```

- 签名：使用本地自签名 keystore `android/keystore/column-age.jks`（alias `column-age`，store/key 口令 `lieguo2026`，RSA 2048）；正式分发前请替换为你自己的签名密钥并妥善保管。缺少 keystore 时构建脚本会自动生成。
- 验证现状（2026-12-17，本轮重建后）：
  - `node android/test-apk.mjs` 全部通过（`APK_STATIC_VERIFY_OK`）：aapt2 确认应用名「国家模拟器」、launcher `com.lieguo.niandai.MainActivity`、横屏、minSdk 26/targetSdk 34、版本 2.1（code 12）、仅 INTERNET 权限；AIHttp 桥已注册且只允许 HTTPS/本机 mock 地址，支持 POST 与 GET（模型列表）；`zipalign -c -v 4` 通过；apksigner 的 v2/v3 签名校验通过；`resources.arsc` 未压缩；APK 内 HTML 与工作区哈希一致；图标尺寸 48/72/96/144/192、自适应前景 432×432、启动封面 1080×1137。
  - `node android/test-backjs.mjs` 全部通过（`BACK_JS_VERIFY_OK`）：主界面返回退出、成就合集弹窗关闭、开始页返回退出、引导期间跳过、局内打开菜单、再按关闭菜单、作弊面板与账本关闭；控制台 0 错误、零外部请求。
  - `node tests/run.mjs all` 的 20 个套件与浏览器/专项回归（`e2e.mjs full`、`e2e-v27.mjs`、`e2e-v29.mjs`、`e2e-v30.mjs`、`e2e-v31.mjs`、`e2e-portrait.mjs`、`e2e-motion.mjs`、`e2e-sfx.mjs`、`e2e-hidden.mjs`、`e2e-mob.mjs`、`e2e-v18.mjs`、`e2e-airnavy.mjs`、`e2e-ai.mjs`、`test-mob.mjs`）全部通过；控制台 0 错误、零外部请求（API 关闭时）。注：历史专项 `test-hidden-easy.mjs` 的作弊条数断言仍写死 40 条（实际 50 条）、`test-ai-intel.mjs` 的 AI 建造启发式断言（mil → mil）为既有遗留失败，与本次 API 模式改动无关，未改动这两个脚本。
  - **未在真机或 Android 模拟器里安装启动 APK**：本机为手机上的 proot Ubuntu，没有 adb 或模拟器，手机「DSH 手机操控」无障碍与 Android Shell 通道未开启，系统 `cmd package` 在 proot 中无法执行。因此「启动封面的实际显示、沉浸全屏与刘海安全区、WebView 加载本地资产、WebView 内音效与文本粘贴、系统返回键」目前只完成源码审查、APK 静态核对与同一 HTML 的 Chromium 回归，尚未在真实 Android WebView 中逐项点验；首次真机安装后可按上述步骤验收。

## 测试

```sh
node tests/run.mjs all          # 全部引擎/内容/美术/文档/交付套件（不含浏览器 e2e）
node tests/e2e.mjs full         # 手机横屏 844×390 真实 Chromium 全流程，逐屏截图到 tests/screens/
node tests/e2e-ai.mjs           # API 模式 e2e：本地 mock OpenAI 兼容服务器，覆盖设置/测试连接/政策/国策微调/聊天/提议/朋友圈/主动来信/自动外交/零请求/旧档
node playtest/ai-engine-smoke.mjs  # AI 引擎脚本冒烟：政策白名单与限幅、国策微调 ±30%、提议与亲密度+威慑决策、存档默认
node tests/e2e-v29.mjs          # 紧凑字号、二级页签、金本位经济、指令分类与战后条约附庸 e2e
node tests/e2e-v30.mjs          # 独立主界面、成就合集与滑入提示、省面板缩框、GDP/财政与金本位折线图 e2e
node tests/e2e-v31.mjs          # 顶栏「下一天」手动推进按钮 e2e（横/竖屏、精确 +1 天、遇事件弹出不继续推进）
node tests/run.mjs v30          # v30 成就定义与像素图标、GDP/财政联动、成就计数、历史与旧档兼容
node tests/e2e-portrait.mjs     # 手机竖屏 390×844 的 e2e（开始页竖屏可滑动选国 → 进入游戏旋转横屏 → 返回开始页恢复竖屏）
node tests/e2e-motion.mjs       # 交互动效与减弱动态 e2e（转场、虚影清理、焦点归还、连点、tick 不重播）
node tests/e2e-sfx.mjs          # 交互音效 e2e（真实 Web Audio 节点触发、关闭静默与刷新保持）
node tests/test-mob.mjs         # 调动单位专项引擎测试（编制/上限/队列/取消/快照/解散/旧档/AI）
node tests/e2e-mob.mjs          # 调动单位浏览器 e2e（建库/排队/建成/编辑/删除/解散）
node tests/e2e.mjs smoke        # 快速冒烟
python3 tools/verify_art.py     # 美术素材核验（PNG 解码 / JSON 解析 / 数量命名尺寸）
node android/test-apk.mjs       # Android APK 静态验收（包信息/权限/资源/哈希/对齐/签名）
node android/test-backjs.mjs    # Android 包装层 BACK_JS 的 Chromium 验证
```

套件：build、content-schema、map、ledger、economy、army、politics、airnavy、cheats、v27、v29、v30、save、fx、trade、coupling、ai、art、docs、delivery。已测得：

- 地图：30 种子省数 331–390（平均 361）、海区 10、大陆凹凸度 0.55–0.60、每局狭长国家 ≥2、4 种大陆原型（长岸 7 / 双瓣 6 / 弯月 9 / 爪形 8）；同种子完全复现。
- 联动（coupling）：7 条断言通过。
- 脚本对手（ai）：9 局 3 年推演全部自然结算，9855 次 tick、平均 **10.27ms/tick**（门槛 ≤25ms），宣战 82、和约 46、投降 3；7 类性格的科研/国策签名 7/7 可区分。
- 手机竖屏 e2e（390×844）：开始页保持竖屏（2 列国卡）并可上下滑动、选国与补选；进入游戏后舞台旋转为 844×390（铺满视口）、8 步引导、页签、地图缩放、真实点选省份；返回开始页恢复竖屏并可滑动；再次进入重新旋转；控制台 0 错误、零外部网络请求（截图 `tests/screens/e2e-portrait-*.png`）。
- v29 专项（`node tests/run.mjs v29` + `node tests/e2e-v29.mjs`）：省份独立战争分值、已占领累计分数、附庸/割地条件花费、分数不足拒绝并继续战争/冷却、割地 25% 保留首都、附庸臣服/禁止独立宣战/随宗主参战/年度贡赋/存档读回、金本位平价/含金量/覆盖率与 0 值安全、紧凑字号、三级二级页签与无横向溢出、指令分类筛选、战后条约弹窗与拒绝/接受流程全部通过；控制台 0 错误、零外部请求（截图 `tests/screens/v29-*.png`）。
- v30 专项（`node tests/run.mjs v30` + `node tests/e2e-v30.mjs`）：成就定义 19 项/自绘图标 17 个且均为 12×12、GDP 派生与折金、税收=GDP×税率×效率、支出分项与平衡、盈余补储备/赤字转外债、财政修正进入账本、GDP 历史每 15 天且旧档补齐、宣战/建军/科研/国策/建造/占领/迫降/条约/附庸/作弊/获胜计数与 AI 隔离；真实浏览器验证主界面横竖屏、成就合集（称号/图标/分类/持久化）、滑入提示（一次性/累计进度/排队/不阻塞/自动收起/减弱动效/刷新不重弹）、省面板缩框（横屏 290×221、竖屏 290×221，保留全部操作）与经济页 8 国金本位 GDP 折线图；控制台 0 错误、零外部请求（截图 `tests/screens/e2e-v30-*.png`）。
- API 模式专项（`node playtest/ai-engine-smoke.mjs` + `node tests/e2e-ai.mjs`）：引擎侧验证政策合法执行（扣点、效果、修正账本、日志、外交后果）与 8 类非法参数拒绝且无副作用、国策微调 ±30% 边界、聊天/提议/朋友圈、主动来信触发与冷却、存档不含 apiKey、玩家提议高亲密度接受 / 低亲密度拒绝 / 威慑比加成差异；浏览器侧使用本地 mock OpenAI 兼容服务器实测：未开启零请求、设置保存与测试连接（Authorization 头与 max_tokens）、5 种意图均出 3 个政策方案并显示分析/描述/代价/条件/后果/实时影响预览、推行扣点生效写日志与账本、非法输出界面标「不合法」并拒绝、轻度/重度与简单/困难通过提示词与 max_tokens=450/1200 生效、国策微调 3 选项（40% 选项被拒）与完成时奖励缩放、外交页与聊天小人数量、AI 对话与提议接受/拒绝、朋友圈玩家与 AI 动态、AI 主动来信未读与接受提议、玩家提议按亲密度+威慑接受/拒绝（聊天与外交页双入口）、自动外交限频与 500 失败回退、关闭 API 后零新增请求、旧档（无 AI 字段）可读并补全默认；模型自动提取（mock 的 GET /v1/models 返回 mock-chat / mock-reasoner，下拉回填、模型留空保存时自动提取并选用、提取后保留未保存的重度/困难选项）；像素风头像（16×16 viewBox、crispEdges、仅像素块 path 无圆/椭圆/渐变、7 国各不相同）；实时朋友圈（开局每国 ≥2 条预置、推进 1 天关系骤降即自动发动态、无 AI 生成按钮、全部/各国筛选、发表与点赞）；微信式聊天几何（弹窗 ≥86% 视口高且 ≥90% 视口宽、消息区 ≥170px、对话区 ≥68% 弹窗宽）；JSON 容错（前后带说明文字的代码围栏 JSON 直接提取成功；半截非 JSON 自动重试一次并成功，重试请求含修复提示与更高 max_tokens；不支持 response_format 返回 400 时自动去掉该字段重试成功）；控制台 0 错误（仅故意模拟的 500/400 被单独计数）（仅故意模拟的 500 被忽略）。截图 `tests/screens/e2e-ai-*.png`。
- v31 专项（`node tests/e2e-v31.mjs`）：顶栏「下一天」按钮在横屏 844×390 与竖屏 390×844 旋转舞台均可见可点，点击精确推进 1 天并保持暂停，自动速度/自动跳过会让位，次日事件自动弹出且不继续多推进；控制台 0 错误、零外部请求（截图 `tests/screens/e2e-v31-*.png`）。
- v27 专项（`node tests/run.mjs v27` + `node tests/e2e-v27.mjs`）：40 条作弊、数量自填与边界校验、直接加航母、直接加装甲装备、无限建筑槽位、瞬间建军、即时开关、建筑拆除、贸易改选与条件原因提示、开始页 844×390/667×375/915×412/390×844 按钮固定底部不遮挡、作弊列表滚动保持、手动/自动跳天与自动停止、地图连续拖动 36 帧单调无回弹、军队页与省面板五种调用状态显示全部通过；控制台 0 错误、零外部请求（截图 `tests/screens/v27-*.png`）。
- 手机横屏 e2e（844×390）：8 步引导、9 个页签、建设/法案/决议/生产/空军联队/舰队/外交宣战与和谈/贸易与货币操作/作弊面板/文本与槽位存读档/刷新后恢复/连续推进 100 天（约 17.5 秒，无卡顿）/到期结算与沙盒/规则手册/地图缩放；控制台 0 错误、零外部网络请求。
- 交互动效 e2e（844×390 与 `prefers-reduced-motion` 上下文）：开始页脉冲、引导前进/后退与进度点、页签 enter、省面板 enter 与虚影清理、弹窗进入/关闭虚影/焦点归还、Esc 关闭归还焦点、快速连开关、toast 入场、连续 tick 不重播入场动画、减弱动态保淡入去位移；控制台 0 错误、零外部请求（截图 `tests/screens/ui-motion-modal.png`、`ui-motion-after.png`）。
- 交互音效 e2e（844×390）：默认开启；首次手势后 AudioContext running；国卡、页签、弹窗、省面板、引导、toast、开关、Esc 与 `/` 均触发对应音色；关闭开关后静默且刷新后保持；tick 不自动发声；控制台 0 错误、零外部请求（截图 `ui-sfx-menu.png`、`ui-sfx-start.png`）。
- 调动单位专项（`tests/test-mob.mjs` + `tests/e2e-mob.mjs`）：创建陆海空自定义编制、国策/工业上限、非法输入提示、批量排队（2 支陆军 + 海军 + 空军）、取消返还 80%、逐支建成、编辑/删除快照隔离、三类解散返还 50%、旧档迁移、AI 自行创建并建成自定义单位；控制台 0 错误、零外部请求（截图 `e2e-mob-*.png`）。

测试辅助：`tests/lib.mjs` 负责从构建出的 HTML 抽取脚本并在 vm 中加载（Node 下即可跑引擎，无需浏览器）；e2e 使用本机 playwright-core 与 Chromium，逐屏截图存 `tests/screens/`。

## 已知边界

- 主验收视口为手机横屏 844×390（另核对 667×375）；开始页竖屏可滑动选国，进入游戏后竖屏视口自动旋转成横屏舞台、返回开始页恢复竖屏（由 `tests/e2e-portrait.mjs` 在 390×844 验证）；桌面大屏可打开但不在本版验收范围。
- 美术为按模板填入的正式像素素材（更明亮的桌面兵棋调色）；素材来源、模板差异与替换/再生成说明见 `ART.md`，GPT 模板提示词见 `GPT-BRIEF.md`（GPT 只产出模板；具体标题、国旗、图标、插画、头像由助手填入）。替换只需改 `src/art-assets.js`/`src/art.js`/`src/style.css` 或重跑 `tools/gen_art.py`，不改玩法与引擎。
- 不含背景音乐/语音、多人联机、云端存档、Mod 加载器、情报间谍系统、真实历史国家与事件。
- 事件与国策的文本为原创架空内容，数量多但单条文本较短。
- 浏览器 localStorage 在某些隐私模式下可能不可用，此时存档/读档会提示失败，游戏本身仍可运行。

## 文件清单

- `国家模拟器.html` 最终成品（工作区）；`/sdcard/Download/DSH-Go/国家模拟器.html` 交付副本。
- `src/` 源码（数据、`content-achievements.js` 成就与像素图标、引擎（含 `engine-ach.js` 成就计数、`engine-fiscal.js` 金本位 GDP 与财政、`engine-mob.js` 调动单位）、界面（含 `ui-economy.js` 经济页、`ui-sfx.js` 交互音效、`ui-ai.js` API 模式界面、`ai-prompts.js` 提示词、`ai-avatars.js` 程序化小人、`engine-ai-policy.js` AI 效果脚本、`style-ai.css` AI 样式）、样式、外壳、`art-assets.js` 内嵌素材）；`build.mjs` 构建；`tests/` 测试与截图（`tests/screens/e2e-*.png`、`e2e-v30-*.png`、`e2e-portrait-*.png`、`smoke-*.png`、`ui-*.png`、`e2e-mob-*.png` 与 `UI-REVIEW.md`；`tests/suite-v30.mjs` / `e2e-v30.mjs` 成就与财政测试；`tests/test-mob.mjs` / `e2e-mob.mjs` 调动单位测试；`tests/e2e-sfx.mjs` 音效 e2e）；`art-out/` 成品素材与 `VERIFY.md`；`tools/` 素材生成与核验脚本（`raster_icons.mjs`、`gen_art.py`、`verify_art.py`）；GPT 模板包在 `/root/workspace/gpt-pixel-template-pack`。
- `README.md` 本文件；`ART.md` 占位美术槽位与替换说明；`GPT-BRIEF.md` 交给 GPT 的高难度素材**模板**独立提示词（只取模板，不取成品）；`package.json`。
- `android/`：Android WebView 包装层（`AndroidManifest.xml`、`app/src/main/java/com/lieguo/niandai/MainActivity.java`、`app/src/main/res/`、`app/src/main/assets/`）、封面源图 `cover-src.webp`、资源生成脚本 `tools/make_assets.py`、构建脚本 `build_apk.sh`、静态验收 `test-apk.mjs`、返回键逻辑验证 `test-backjs.mjs`、`keystore/`；APK 交付件 `/sdcard/Download/DSH-Go/国家模拟器.apk`。

- 2026-12-18 v1.1 交付复验：`国家模拟器.html` 969430 字节，sha256 `1a29b1d3701b6f960591b910b5fb18c0b0f664c11ade6347bc7d13102a334af6`；`国家模拟器.apk` 849290 字节，sha256 `a2b794566d3eded9d69f551361f5bad3a6daf16627aa7345d6c153909e30137b`（versionName 1.1 / versionCode 2）。`/sdcard/Download/DSH-Go/` 中的 HTML、APK、PLAYTEST-REPORT.md 已同步并核对哈希；`node tests/run.mjs delivery`、`node android/test-apk.mjs` 通过；其余测试结果见 PLAYTEST-REPORT.md 第六节。

- 2026-12-18 海空军与大地图重做交付：`国家模拟器.html` 1040453 字节，sha256 `4d59e941fe52c65c3a4487ed081b20c4694876c358c25b99bed42fe6e8c48f63`；`国家模拟器.apk` 636298 字节，sha256 `b4a8e2b70ab2cda3e67a8479041e06421b1a9f0f7533a584c75b7fe9d1317896`（versionName 1.1 / versionCode 2）。已同步到 `/sdcard/Download/DSH-Go/`；`node tests/run.mjs delivery`、`node android/test-apk.mjs` 通过。

- 2026-12-18 最终验收：`node tests/run.mjs all` 20 个套件全部通过；全部 e2e 变体（含新增 `tests/e2e-airnavy.mjs`）通过。交付产物哈希见上：HTML 1040453 字节 sha256 `4d59e941fe52c65c3a4487ed081b20c4694876c358c25b99bed42fe6e8c48f63`；APK 865674 字节 sha256 `5b466668e09a47d654908f3a8550050ce3d063b10b14512d88bcc15a2c7052c0`。


- 2026-12-18 v19 交付（图层/全军装备升级/宣战弹窗/火箭军/防空与隐身/做空/威胁度）：`国家模拟器.html` 1090954 字节，sha256 `93741c5f69d9af494ae01efa901239be9c23e2d0d4d195fef049621b6f83aae8`；`国家模拟器.apk` 877962 字节，sha256 `9658890642f74b0951e0884f0c1ede9c8820257cb3cf7380c020625d518d2b20`（versionName 1.1 / versionCode 2）。已同步到 `/sdcard/Download/DSH-Go/`；`node tests/run.mjs delivery`、`node android/test-apk.mjs`（APK_STATIC_VERIFY_OK）与 `tests/e2e-v18.mjs`（E2E_V18_OK）通过；新系统冒烟 `playtest/new-systems-smoke.mjs` 通过（NEW_SYSTEMS_OK）；全量回归结果见 PLAYTEST-REPORT.md。

- 2026-12-18 v22 改名「国家模拟器」并更换地图图标：`国家模拟器.html` 1090972 字节，sha256 `51ef8d3bed2eb83d52241c04eb0501496e9189c00c8f3968e1d7b438c69a8e01`；`国家模拟器.apk` 636298 字节，sha256 `b4a8e2b70ab2cda3e67a8479041e06421b1a9f0f7533a584c75b7fe9d1317896`（versionName 1.2 / versionCode 3；包名仍为 com.lieguo.niandai；图标裁自游戏界面左栏「地图」图标）。已同步到 `/sdcard/Download/DSH-Go/` 并删除旧名文件；`node tests/run.mjs delivery`、`node android/test-apk.mjs` 通过。
- 2026-12-19 v23 / v24 API 模式（OpenAI 兼容）与亲密度/威慑提议决策：`国家模拟器.html` 1223831 字节，sha256 `d99992c55fe2acc3e3f5d4167afa5d1247cfa051ee20016c9ce819ee83e8ed89`；`国家模拟器.apk` 673162 字节，sha256 `34734afd4c55e9c3a1f62664c524beb23105192c6908de40765849d7687f0b4a`（versionName 1.3 / versionCode 4，minSdk 26 / targetSdk 34；仅新增 INTERNET 权限 + 原生 AIHttp 桥；包名仍为 com.lieguo.niandai）。已同步到 `/sdcard/Download/DSH-Go/`；`node tests/run.mjs all` 全部通过（ai 套件 9 局 9855 tick 平均 17.65ms/tick）；`e2e-ai.mjs`、`e2e.mjs full`、`e2e-v27/v29/v30/v31/portrait/motion/sfx/hidden/mob/v18/airnavy` 通过；`APK_STATIC_VERIFY_OK` 通过。

- 2026-12-19 v1.4 模型自动提取：AI 设置新增「自动提取模型」（GET {Base URL}/models，解析 data[].id / models[]，下拉选择并回填；模型留空保存或测试时自动提取并选用第一个模型；提取后保留未保存的表单选项；原生桥新增 GET）。`国家模拟器.html` 1232846 字节，sha256 `2064f4406ba706fc1e4298bea632fed8f0e61656cb3fbcae443c4189efdff816`；`国家模拟器.apk` 677258 字节，sha256 `c9b4114e95d28435c864b17cee1757a55f682a5237efc053a1eb85f3345a2e9e`（versionName 1.4 / versionCode 5）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`、`ai-engine-smoke.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`docs`、`delivery` 通过。

- 2026-12-19 v1.5 像素风头像：国家小人改为 16×16 像素网格（SVG crispEdges 像素块，按国色生成制服/背景抖动，按国家 id 哈希派生肤色/发型/发色/帽子/眼睛/嘴/胡须/配饰），样式改为像素化渲染（image-rendering: pixelated/crisp-edges，圆角 3px）。`国家模拟器.html` 1230698 字节，sha256 `95f6dcbb2fe9d231de75308ecd591d5d87f77fe3e72fca60e422f4746a2956a0`；`国家模拟器.apk` 673162 字节，sha256 `09bc25e52c3c44563282a03c83705d2e7f89055c7e7bed37d5046901fd751fa9`（versionName 1.5 / versionCode 6）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`docs`、`delivery` 通过。

- 2026-12-19 v1.6 微信式聊天界面与实时本地朋友圈：聊天弹窗改为近乎全屏（97vw × 94vh），左列表右大消息区、单行可横滑提议工具条、紧凑输入栏与绿色发送按钮；朋友圈不再由 AI 按需生成或提供生成按钮，改为 `engine-moments.js` 本地实时驱动：开局每个 AI 国家预置 2 条动态，随日期/事件（战争、同盟、互不侵犯、贸易、制裁、关系骤变、稳定/支持变化、科研/国策/政策/法案/选举/外交日志与日常风味）自动发帖，支持全部/我的/各国筛选、点赞与玩家发表；移除 `ai-moments-gen` 按钮与调用。`国家模拟器.html` 1250407 字节，sha256 `3eca68a7c18e7c60a0b040f37c8bfcb1dadac317795d55706197f7f6c45414cf`；`国家模拟器.apk` 681354 字节，sha256 `d81919c9aa38db0fa3bed9e0211abd520540a51c5f1bd8c09872f9bab1191faf`（versionName 1.6 / versionCode 7）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`、`ai-engine-smoke.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`save/politics/v30/content-schema/build/docs/delivery` 通过。

- 2026-12-19 v1.7 修复真实模型返回「不是有效 JSON」：请求默认带 response_format json_object（400 不支持时自动回退）；加强提示词要求纯 JSON 并压缩文字；`UI.aiExtractJson` 重写为去思考块/代码围栏、去注释与尾逗号、平衡括号候选扫描并按期望字段校验；`UI.aiApiJson` 在解析失败/截断时自动追加一次修复请求（仅输出合法 JSON，输出上限提高至 1.8 倍最高 3200 token），仍失败才报错并附片段；政策/国策/聊天/来信/自动外交均带字段校验。`国家模拟器.html` 1256938 字节，sha256 `de129a2a495aebed3989d0a946d7603e85d603c172248c825aed6b7e72bbf8b2`；`国家模拟器.apk` 681354 字节，sha256 `efdfa2372a4b54dc30c476b81be73b85a8b908611a78813b7657ab629cdea7f2`（versionName 1.7 / versionCode 8）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`（23 次请求）、`ai-engine-smoke.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`docs`、`delivery` 通过。

- 2026-12-19 v1.8 修复真实模型「模型没有返回 3 个政策选项」：政策与国策微调提示词新增输出前逐条自检（options 必须恰好 3 个完整对象、ops 必须是对象数组、禁止省略/合并选项、超长时压缩文字而非减少选项或截断 JSON）；`UI.aiOptionsList` 归一 options 数组/对象（A/B/C 或任意对象值）/JSON 字符串/顶层 A/B/C，并兼容 policies/plans/choices 等别名字段；`UI.aiApiJson` 支持 `minOptions`，数量不足、非 JSON、截断或缺少字段时自动追加一次定向修复请求（保留已有方案并补足到 3 个），仍不足才报错；政策与国策微调均接入。`国家模拟器.html` 1262577 字节，sha256 `69b80b2bef6a801051c6d12d8586741ba8ffb9a9d438f3a291549a6f7619f3e0`；`国家模拟器.apk` 685450 字节，sha256 `b3b3a9797a2c85c12cb07252bf841a389deb18fb47b262c4423c488a78aa9fe7`（versionName 1.8 / versionCode 9）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`（28 次请求，新增 options-alias-policies 与 options-count-repair-and-object-normalize）、`ai-engine-smoke.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`docs`、`delivery` 通过。

- 2026-12-19 v1.9 修复口头答应后仍重复/残留提议卡片：聊天与主动来信提示词注入「当前可执行的提议类型」与「禁止作为 proposal 返回的类型及原因」，不可执行时必须说明原因并返回 `proposal: null`；新增 `UI.aiOptionsList` 思路之外的聊天逻辑 `proposalRuleText`/`isAgreeText`/`lastPendingProposal`，玩家文字明确同意（同意/答应/成交/就这么定等，排除否定与条件词）时自动接受最近待处理有效提议或本轮 AI 给出的有效提议并移除卡片；AI 违规或旧存档中待处理的不可执行提议被移除并附「当前无法生效：原因」，不绕过贸易关系 ≥ -25、同盟关系 ≥ 45 等门槛。`国家模拟器.html` 1268266 字节，sha256 `6fdd39760b19093ef3dd3dcaf6a89509abb8d950a3ed5593edfa9507560cdebd`；`国家模拟器.apk` 685450 字节，sha256 `cc69f4716b7f959a8fef71340f8142e0a01da47f0ebf10ad9bdf6dd1d4ecceba`（versionName 1.9 / versionCode 10）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`（33 次请求，新增 verbal-agreement-and-proposal-gating）、`ai-engine-smoke.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`docs`、`delivery` 通过。

- 2026-12-19 v2.0 外交与贸易金融全量同步：贸易协定改为双方各存记录并同步签署/续签/中止/到期/战争与禁运清理，旧存档读取与每日结算自动补齐；`E.tradeAgreement`/`E.syncTradeAgreements`/`E.syncTradeBlocs` 与 `E.financePartners`/`E.mirrorFinanceSettings` 让贸易协定、同盟、贸易集团伙伴之间的关税、进口配额、出口补贴、市场政策双向镜像；聊天与主动来信的 `trade` 提议可携带 `terms` 结构化条款（tariff 0–2、quota 0/25/50/75/100、subsidy 布尔、market 资源政策），经白名单校验后写入双方金融设置并显示在协定中，非法值拒绝；外交页新增贸易协定、贸易集团、对方断供/制裁标签，贸易金融页显示协定条款、续签/中止与对方措施；接受同盟后双方条约与外交面板即时同步。`国家模拟器.html` 1281763 字节，sha256 `337a23f148e33925b1e2403f43dcafbc468970ef32d9cfe1e11cd88805a75985`；`国家模拟器.apk` 689546 字节，sha256 `ac9bcf674d87e992560e702aa1bb58b56faae1b8efc9c2473532d310aedf4318`（versionName 2.0 / versionCode 11）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-ai.mjs`（35 次请求，新增 trade-terms-mirroring-and-diplomacy-sync）、`tests/run.mjs trade`（新增 trade-sync）、`save`、`ai-engine-smoke.mjs`、`test-apk.mjs`、`test-backjs.mjs`、`docs`、`delivery` 通过。

- 2026-12-19 v2.1 火箭军与海空军交互、导弹兵外挂、火箭军建制：火箭军新增 `E.rocketTargetFor`/`E.fireRocketUnit`/`E.orderRocketStrike`，火箭军单位列表显示射程内目标与「远程打击」按钮（点击立即开火，保留每日自动打击；冷却与无目标时禁用）；空军联队与海军舰队列表加入一键全选（再次点击取消），海军改为多选舰队并支持一次点击目标海区调动多支舰队，地图工具栏与海区面板同步；指令面板新增「立刻可以使用导弹兵」（`missileok` 开关，无视科技/时代/威慑，火箭炮旅与导弹旅征召不耗人力装备、1 天编成）和「召唤导弹兵」（`summonmissile`，数量 1–500，无视限制在首都直接生成导弹旅）；自定义建制新增火箭军军种（火箭炮/导弹装备、人数与装备点上限、预览、创建、复制、编辑、删除、排队与成军），原有陆海空不变。`国家模拟器.html` 1294727 字节，sha256 `d51becc8cd2663e5c6bb67d466ee50d5c040f10e80cf0fc37791d125a666f3bc`；`国家模拟器.apk` 689546 字节，sha256 `18eaf3c51ad941136d04c6f7a4213436b0bb68ce339699c57ded972370c7fa85`（versionName 2.1 / versionCode 12）。已同步 `/sdcard/Download/DSH-Go/`；`army`（含 army-rocket/army-zero）、`cheats`（52 条）、`save`、`new-systems-smoke`、`e2e-airnavy`（含一键全选/外挂/火箭军建制/远程打击按钮）、`e2e-ai`（35 次请求）、`test-apk`、`test-backjs`、`docs`、`delivery` 通过。

- 2026-12-20 v2.2 交付（导弹地图指定目标、绝对威慑、三军绝对防御外挂与可见全选）：火箭军地图指定目标——`S.selectedRockets` 记录已选火箭军（含导弹舰上的 `inFleet` 单位），火箭军标签页列出全部己方火箭军并提供「选中打击/已选」、滚动可见的「一键全选火箭军」操作条；选中后进入 `mode='rocket'`，地图工具栏显示「导弹打击/取消导弹」与已选数量，并用 `.rocket-range-ring` 高亮射程；点击敌方省份按 `E.orderRocketStrike(st, player, uid, provId)` 逐个下达指定目标打击，非敌国/超出射程/冷却中逐项报原因，保留每日自动打击与列表「远程打击」按钮；`E.rocketRangeInfo` 提供射程圈数据。空军、海军、火箭军三个标签页都在单位列表顶部的 `.select-all-bar` 提供滚动时始终可见的「一键全选/取消全选」；空军、海军原按钮保留。外交提议威慑比 ≥ 5 进入「绝对威慑」：威慑加成上限由 +25 提高到 +50 并免除亲密度 20 硬门槛（保留原门槛，如同盟 50），<5 维持原规则， `E.diploDecision` 原因与外交页提示同步。新增三个开关型外挂：`superaa`（超级防空，来什么防什么：全图覆盖，来袭导弹/火箭炮 100% 拦截，空袭联队全灭）、`godair`（绝对空军：我方空军不受防空/拦截/损耗，敌方拦截联队被击落，敌方空袭我控制省份全灭）、`godnavy`（绝对海军：我方舰队不掉战备，敌对舰队立即全歼）；指令总数 55 条。正式 `国家模拟器.html` 1306916 字节，sha256 `3bfc63af43b8ba785519181ca4a2d9d3e6d881d89fc43841a81a93e2469cbb1b`；`国家模拟器.apk` 693642 字节，sha256 `7c1851b2a580b8318953f32199c2da75ec1f0a1e6d6f1229038c6402f973b35d`（versionName 2.2 / versionCode 13）。已同步 `/sdcard/Download/DSH-Go/`。已验证：`army`（含指定敌省/己方省/射程外/冷却中）、`trade`（绝对威慑边界 5 / 3377.49 / 4.99）、`cheats`（55 条 + 三军外挂实战）、`save`、`politics`、`ai-engine-smoke`、`e2e-airnavy`（三军全选、火箭军地图打击与原因、舰载火箭军、外挂面板）、`e2e-ai`（绝对威慑界面与判定）通过；三兵种全选截图 `playtest/shots/v37-air-selectall.png`、`v37-navy-selectall.png`、`v37-rocket-selectall.png`。

- 2026-12-20 v2.3 修复地图面板导弹选中与一键全选：陆军标签页与省份驻军面板的导弹旅/火箭炮旅行显示「射程内目标 X / 射程内无目标」与冷却，按钮改为「选中打击 / 已选（点地图目标）」并写 selectedRockets（不再写 selectedUnits）；unit-toggle 命中导弹单位时也自动转导弹选中，select-all-units 只选非火箭军；省份驻军面板新增「选中本省全部己方火箭军」与空军页「选中本省全部己方空军联队」，海区面板新增「选中本海区全部己方舰队」，按钮与陆军全选同位置；兵种页的空军/海军/火箭军一键全选保留。正式 `国家模拟器.html` 1312858 字节，sha256 `4d5cfcad68c7a0a1053b06e4c3d078c8d7de9a1b5d927f3325e69f38be5ba73c`；`国家模拟器.apk` 693642 字节，sha256 `86d9df6daa009adeeeafb17253ab5d30e58b439141a98f18592d00a12abb5f5c`（versionName 2.3 / versionCode 14）。已同步 `/sdcard/Download/DSH-Go/`；`e2e-airnavy`（新增省份/海区面板导弹选中、目标显示、陆军/空军/海军/火箭军全选断言）、`APK_STATIC_VERIFY_OK`、`BACK_JS_VERIFY_OK`、`docs`、`delivery` 通过。
