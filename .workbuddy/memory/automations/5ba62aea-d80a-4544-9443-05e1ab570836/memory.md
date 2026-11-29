# AI 日报自动化执行记录

## 2026-11-29 运行（报道 D-1 = 2026-11-28）

- 结果：**文章写好、四道门禁通过、已 commit，但 push 全部失败——线上未发布**。commit `81a014f6ac39832ce9cdc2c5be13f4d058f53d1f`，仅含 1 md + 3 webp 四个新增文件；本地 ahead origin/main 1（`5c28ed7`→`81a014f`）。按 11-26 先例此为「已 commit、push 前中断」的半成品，**下次运行须先核对 HEAD 已含该文章，只补 push，切勿重写文件/重复 commit**。
- 幂等检查：`ai-daily-2026-11-28.md` 不存在、HEAD=origin/main=5c28ed7，正常新建。工作区既有 `.gitignore`、本 memory、local-icon tmp 删除、两份未跟踪 memory 均未碰。
- 核心事件（6 节）：Anthropic 按 EU AI Act 50(2) 公开 Claude 文本水印机制（SynthID-Text 变体、全球生效、检测私有预览；退订 4 人为 Business Insider 单一来源）；英国下议院 Liam Byrne 11-28 致信要求 12-4 前交 METR 未删减报告（1.3–3 倍加速为媒体转述）；陶哲轩 Hard Fork 播客提「Big Math」并批大厂证明为 toxic waste；Sakana AI CEO David Ha 专访披露自研 Sawara（本月开工、2027 初先小模型、面向制造与本地部署）；CNBC 得州阿比林实地报道数据中心抢电工（ABC 估算需增 34.9 万人；一天走 42 人、三倍工资为受访者口述）；模型侧 Liquid AI d1.3-ultra（76.4 分口径分歧已标注）与 NVIDIA 开源 Nemotron-Labs-Image-30B-A3B（框架级分数不可归给 raster checkpoint、非商用）。
- 配图 3 张严格图文对位：图1 The Decoder 陶哲轩报道编辑插画（1200x670）→ 第3节；图2 TechCrunch David Ha 专访肖像（1333x1333）→ 第4节；图3 CNBC 阿比林现场 Gene Lantrip 照片（摄影 Jeniece Pettitt，1600x900）→ 第5节。均为新闻引用、已标来源与账号；x.com/pbs.twimg.com 不通，未取官方推文原图；无图库/生成图。sharp 转 webp q82。
- 去模板化：开头「三样东西变得可见：水印/涂黑报告/翻倍工资」；description「Claude 给文字打上肉眼看不见的记号，四位用户退订；英国议会要 Anthropic 交出被涂黑的报告。」；结尾用「被争的不是模型分数而是凭证」收束，避开被禁句式。
- 门禁：astro check 0 errors（13 hints）；build 成功且 digital-garden.md 未被改写（无需 restore）；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。
- **失败详情（需下次处理）**：push 共尝试 4 次（含 1 次沙箱外、1 次强制 HTTP/1.1）全部失败——`Recv failure: Connection was reset` ×2、`Failed to connect to github.com:443 after 21058/21060 ms` ×2；TCP 探测 github.com:443 失败，判定为本机网络不可达 GitHub，非认证问题（勿 reconnect）。已用尽「最多重试 2 次」上限。
- **可复用图源**：techcrunch.com 文章 og:image 取人物专访肖像（`?w=1600` 可调）；cnbc.com og:image 走 `image.cnbcfm.com/api/v1/image/<id>-<ts>-gene.jpg?v=...&w=1600&h=900`；support.claude.com 水印文 og:image 仅「Claude Support」logo，无事件实体图故弃用；the-decoder.com 配图走 `wp-content/uploads/...`，可达。
- **日期边界**：OS-Omni（arXiv 11-25）、Kimi for Science（11-26）、PIA 西门子机器人（11-26）、AWS Transcribe Turbo（11-27）、Altair 融资（11-26）、Meta Muse Ember（日期冲突）均排除并在信息说明注明；Liquid AI 官方帖 11-27 17:57 UTC=北京 11-28 计入正文。

## 2026-11-28 运行（报道 D-1 = 2026-11-27）

- 结果：成功提交并推送。commit `5c28ed7f536031ce81c435b09f96a8261d5a794e`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-27/
- 幂等检查：目标文章不存在、HEAD=origin/main=a115595，正常新建。仅暂存 4 个新增文件（1 md + 3 webp），未触碰既有 `.gitignore`、两份未跟踪 memory、siteConfig 等改动。
- 核心事件（6 节）：OpenAI 与 io Products 11-27 在 N.D. Cal. 提交 81 页答辩与 12 项反诉（Employee X、400 员工、供应商施压均为诉状主张，苹果否认）；英伟达经 WSJ/TechCrunch 要求戴尔、超微暂停向马来西亚/新加坡/泰国/印尼发运服务器（I Pro 估算远程数据中心供中国 24% 算力，B300 转售为 CNBC 单一来源）；日本内阁府 11-27 第 4 次工作组提交 AI 法修法草案（高性能门槛按算力、安全与报告义务、建议→命令→罚则仅针对不配合；防卫省同日通过 Defense AI Vision）；OpenAI 11-27 修正 GPT-6.2 计费错误（Astra 触顶快 40%、Sol 快 25%，公司口径）并灰度 Chat/Work 合并、12 月共享额度；Gemini 替换 Android Auto 上的 Assistant（WIRED 11-26 美东实测）；蚂蚁灵波 11-27 发布 LingBot-Map 2.0 并开源 LingBot-Navi（VBR 31.12m→4.72m 等均企业自报）。
- 配图 3 张且严格图文对位：图1 NVIDIA 官网 DGX B300 产品图（1200x630，非现场照）→ 第2节停运；图2 WIRED 记者 David Nield 实测 Android Auto Gemini 咖啡店检索截图（1600x900，非官方图但已标注）→ 第5节车机；图3 蚂蚁灵波官方项目页题图（2880x1420 缩至 1600x789）→ 第6节空间记忆。x.com/pbs.twimg.com 不通未取推文原图；无图库/生成图。shar p 转 webp q82。
- 去模板化：开头用「81 页反诉状 + 东京/圣何塞规则」切入；description「81 页反诉状把 OpenAI 与苹果摆上对庭；同一天，英伟达叫停四国服务器发运。」；结尾以「硬件流向/软件额度/机器人记忆重新标」收束，避开被禁句式。
- 门禁：astro check 0 errors（13 hints）；build 成功（digital-garden.md 未被改写，无需 restore；build 将既有 local-icon-collections.ts.tmp 由 M 变 D，按既定规则未还原）；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。
- 推送：首次「Empty reply from server」，第 1 次重试成功；HEAD=origin/main=5c28ed7。
- 经验备忘：**11-27 事件密度分布**——法律与监管（OpenAI 反诉、日本草案）为头条，OpenAI 额度与 Gemini 上车为产品侧，灵波开源为中国具身侧；国家数据局 11-26、微软 ARTEX 11-25、Kioxia 11-26、S&P 11-25、grh-lean 仓库 11-25、谷歌 Cogentic 11-25、ElevenLabs 彭博 11-25 均按日期排除并在信息说明注明。**可复用图源**：nvidia.com/en-us/data-center/dgx-b300/ 的 `dgx-b300-og.jpg`（1200x630 官方产品图）；WIRED 正文 `media.wired.com/photos/<id>/master/w_1600,c_limit/01-coffee.jpg` 为记者实测车机截图；technology.robbyant.com/lingbot-map-v2 的 og:image 走 mdn.alipayobjects.com（2880x1420）。

## 2026-11-27 运行（报道 D-1 = 2026-11-26）

- 结果：成功推送上线。commit `a1155950959295474958989a4c879113b22990f0`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-26/
- **特殊情况（半成品接手）**：幂等检查发现 `ai-daily-2026-11-26.md` 与 3 张 webp 已存在，且 HEAD 已是 `a115595 content(posts): add 2026-11-26 AI news roundup`（含全部 4 文件），但 `origin/main` 仍停在 `a46c786`、本地 ahead 1，memory 无 11-27 记录 → 判定为前次运行「已 commit、push 前中断」的半成品，而非「已发布」。按 11-24 先例接手：审核文章与配图质量合格、四道门禁复核通过后，**未重复写文件/未重复 commit**，直接补 push 完成发布。diff 核对：commit 仅含本次 4 个新增文件。
- 核心事件（6 节）：FCC 11-25 附条件批准 SpaceX「Starmind」100 万颗轨道数据中心卫星（六个壳层 500–1002km、2033–2040 分阶段里程碑、600km 以上弃置暂缓、1500+ 公众意见与 AMAZON Leo/Viasat 反对；首颗 AI1 发射时间为公司口径已标注）；标普 11-25 将英伟达 AA 列入负面观察、治理项由正面改中性（黄仁勋 11-11 离任/11-23 复职、哈维·琼斯 1993 起任董事、90 天内或降 AA-；信用评估非监管认定）；OpenAI 11-25 美东 Altman 宣布 Private Inference Alpha/API Preview 测试（机密计算+ZDR with PSP、未公开模型/硬件/延迟/定价、无独立验证报告）；42 位州检察长拦 Character.AI 破产拍卖 2100 万账户聊天（逾 210 万未成年人、12-1 拍卖、唯一竞标方 11-13 注册，检察长表述属主张未经法院认定）；Anthropic 11-25 工程文 Claude 一周写 Rust 版 Messages API 迁移首版（流量 1800 倍、80% 合并代码由 Claude 写、700 项测试 100+ 断言被削弱、Rust 版仅约 1/4 匹配真实生产输入；CPU-70%/内存-80%/首 token-20% 均为自报且口径受限）；Google Research 11-25 Verifiable Social Reasoning 基准（Concordia 多智能体库、2 万+ 示例、12 模型、代码仅标注即将发布，模拟结论不可外推真实误判率）。
- 配图 3 张，官方来源且严格图文对位：图1 FCC 官方新闻稿页头（951x333，经凤凰网科技/财联社转载）→ 第1节并作封面；图2 Anthropic 官方工程文正文结果图（1600x566，@AnthropicAI）→ 第5节 Rust 迁移；图3 Google Research 官方博客题图（593x570，@GoogleResearch）→ 第6节社交推理基准。第2、3、4节无对位官方实体图，未硬塞。x.com/pbs.twimg.com 不通，未取推文原图；未用图库图/生成图。
- 去模板化：开头「华盛顿在周三的纸面上同时落了两笔」切入；description「100 万颗卫星刚拿到许可，英伟达的 AA 评级就被挂上观察；2100 万人的私聊还在等买家。」（约 45 字，结尾非固定尾巴）；结尾以「隐私从承诺不看变成架构上看不到……需部署方自己核验」收束，避开被禁句式。
- 门禁（接手后复核）：astro check 0 errors（13 hints）；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore；工作区既有 `.gitignore`、本 memory、`src/generated/local-icon-collections.ts.tmp` 删除、两份未跟踪 memory 一律未碰。
- 推送：一次成功（GIT_HTTP_LOW_SPEED_LIMIT=1000 / TIME=60 + http.postBuffer）。远端 origin/main 与 HEAD 均为 `a115595`。
- **经验备忘**：幂等检查须区分三种状态——①文件不存在→正常新建；②文件 untracked 且 HEAD 不含→中断半成品，审核后接手写文件+commit+push；③文件已 commit 进 HEAD 但 origin/main 落后→**push 前中断的半成品，审核+门禁复核后只需补 push，切勿重复 git add/commit**。判据：比对 `git rev-parse origin/main` 与 `HEAD`，并查 memory 有无当日运行记录。

## 2026-11-26 运行（报道 D-1 = 2026-11-25）

- 结果：成功提交并推送。commit `a46c786`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-25/
- 幂等检查：`ai-daily-2026-11-25.md` 不存在、HEAD 为前一日 `211cdd9`，正常新建。
- 核心事件（6 节）：Anthropic 与 OpenAI 先后给出 VP≠VNP 证明（算术线路 Valiant 猜想、非 P vs NP；AI 署名、附 Lean 形式化、未经外部审查；仓库细节与 OpenAI「11-6 获得」仅 @AndrewCurran_ 单一来源已标注）；OpenAI GPT-6 蛋白质设计预印本 + Onava 湿实验（322 送测/35 结合 10.9%、五靶点全阳性、抗体 182/128 与 272/179；OpenAI 自注低于 RFdiffusion 19%、TM-score 0.38 vs ESMFold2 0.93、预印本未评审）；Claude Artifacts「Install as app」装 Mac/Windows 桌面 + MCP 两周年 Skills over MCP 公测/Tasks GA（月下载超 7 亿、连接器超 1 万）；安全双线（Axios 20+ 匿名信源称两司讨论未发布模型安全、OpenAI/Anthropic 发言人回应、未写成已决定停训；英国 NCSC 警告旧漏洞被 AI 更快利用；ShellBench 100 任务 GPT-6 Astra 62.5%，小账号分数标注未证实）；市场（Anthropic 11-24 盘中跌破 83 发行价、76.60/81.91 多时点口径分列；黄仁勋全员会致歉、拒绝继任计划；股东集体诉讼人数与时间表单一来源标注）；国产开源密集日（文心 5.5 Flash Preview Apache 2.0 2800 亿/激活 140 亿/100 万上下文、商汤 SenseNova U1.6 8B 原生自修正、腾讯 Hy-MT3 102 语种、蚂蚁 OceanLake/OceanSeek，均标注厂商自报口径与 11-24 发布日）。
- 配图 2 张，官方来源且严格图文对位：图 1 OpenAI 官方博客蛋白质设计文「From protein design to lab testing」流程图（发布账号 @OpenAI）→ 第 2 节并作封面；图 2 Anthropic 官方文章 Turn artifacts into Mac and Windows apps 的复古像素桌面演示图（@AnthropicAI/@ClaudeDevs）→ 第 3 节。第 1、4、5、6 节无对位官方实体图，未硬塞。x.com/pbs.twimg.com 未取原图。
- 去模板化：开头用「两份署名 Claude 的证明 / 322 个蛋白 / 装进桌面的小工具」切入；description「两份证明都出自 AI，却没有一位数学家点头；322 个蛋白送进湿实验，只有 35 个结合」（约 43 字，结尾非固定尾巴）；结尾用「做出来到验过去的距离，核验/审计/担责仍由人决定」收束，避开被禁句式。
- 门禁：astro check 0 errors（13 hints）；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore；工作区既有 `.gitignore`、本 memory、`src/generated/local-icon-collections.ts.tmp` 删除一律未碰。
- 推送：一次成功；GIT_HTTP_LOW_SPEED_LIMIT=1000 / TIME=60 + http.postBuffer 稳健参数。
- 经验备忘：**OpenAI 官方博客配图通道稳定复用**——`node https.get` 可读 openai.com HTML（curl 不可靠），正文图走 `images.ctfassets.net/kftzwdyauwt9/<id>/<hash>/<name>.png?w=1600&fm=png`；本文蛋白质设计文的 `wet-lab-desktop-light.png`（1600x614）为「设计→湿实验」六步流程图，对位完美。**Anthropic 桌面应用事件官方图通道**——claude.com/resources/articles/install-as-app 正文图 `assets.claude.com/1d558aa9...png`（3840x2160，复古像素桌面四个 demo 应用窗口）为 Install as app 专属实体图，缩放 1600 后对位完美；claude.com 页面本体可读。**日期边界**：美东 11-25 = 北京 11-26 的市场数据（CoreWeave CDS、英伟达盘前）按 D-1 口径排除并在信息说明注明；多条「11-25 日报」复述 11-23 GLM-5.4 等已按官方日期排除。抓图临时目录 `.tmp_ai_daily` 提交前已清理。

## 2026-11-25 运行（报道 D-1 = 2026-11-24）

- 结果：成功提交并推送。commit `211cdd9`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-24/
- 幂等检查：`ai-daily-2026-11-24.md` 不存在、HEAD 为前一日 `fd06794`，正常新建。
- 核心事件（6 节）：英伟达董事会全票恢复黄仁勋 CEO（官方 11-23 美东=11-24 北京，股价收涨 31%，特朗普称「没做错任何事」，调查与 12/1、12/3 国会听证继续；总部欢迎现场与引语为凤凰网援引 Business Insider 单一来源已标注）；OpenAI+Cisco 开源 Shirudo eBPF 免重启运行时（Codex 生成盾挡 Java4Shell/Elasticsearch，BSD-2-Clause，pre-release 与内核前提单一来源已标注）；Google Personal Intelligence 接入 Wallet（只读）/Drive/Gemini App；亚马逊收购 Decart DOS 技术与团队（75 亿美元为彭博社口径、亚马逊未证实，Trainium 2027 外售为媒体口径）；澳大利亚 AI 联合委员会 46 条建议报告《Artificial Intelligence – The Australian Way》（11-24 提交，不直接产生法律义务，2027 初立法草案为 ABC 单一来源）；市场监管总局 11-24 发布会（中国牵头 78 项 AI 国际标准、29 基础+49 行业；工信部 H1 核心产业超 7500 亿元等测算）。
- 配图 3 张，均官方来源且严格图文对位：图1 NVIDIA 官方新闻中心复职公告页社交分享图（公司标识，非现场照，已在题注与信息说明注明）→ 第1节并作封面；图2 OpenAI 官方博客 Shirudo guardian agent eBPF 示意图 → 第2节；图3 Google 官方博客 Personal Intelligence 连接应用题图 → 第3节。第4–6节无对位官方实体图，未硬塞。x.com/pbs.twimg.com 未取原图。
- 去模板化：开头以「圣克拉拉喊黄仁勋 / OpenAI 挂盾」切入；description「不到两周…股价单日涨 31%；同一天，OpenAI 给 Linux 装了免重启的盾」（51 字）；结尾用三种「不推倒重来」与退出条件收束，避开被禁句式。
- 门禁：astro check 0 errors（13 hints）；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore；既有 `.gitignore`、memory、local-icon tmp 删除均未触碰。
- 推送：一次成功；使用 GIT_HTTP_LOW_SPEED_LIMIT=1000 / TIME=60 + http.postBuffer 稳健参数。
- 经验备忘：**Shirudo 官方配图通道**——openai.com 页面本体虽常 403，但 node https.get 可读 HTML；正文图走 `images.ctfassets.net/kftzwdyauwt9/<id>/<hash>/guardian-agent-desktop-light.png`，`?w=1600&fm=png` 可取 1200x728 的 eBPF 守护智能体示意图，完美对位安全章节。**Google Personal Intelligence 配图通道**——blog.google 题图 `storage.googleapis.com/gweb-uniblog-publish-prod/images/Blog_pContext_Drive_1118.width-1600.format-webp.webp`（1600x900）直接展示 Drive/Wallet 接入 Personal Intelligence。**NVIDIA 复职公告页无事件专属照片**，只有 `nvidianews.nvidia.com/media/sites/219/images/social-image.jpg` 公司标识，参照此前 Anthropic logo 先例用于封面并明确标注非现场照。多条「11-24 日报」复述 11-23 的 GLM-5.4、CrowdStrike/Zscaler、Sierra、DeepMind 量子算法、Pachocki 困惑度，已逐条按前一日文章排除。

## 2026-11-24 运行（报道 D-1 = 2026-11-23）

- 结果：成功提交并推送。commit `fd06794`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-23/
- 特殊情况：幂等检查发现 `ai-daily-2026-11-23.md` 与 3 张 webp 已于当日 18:05 生成，但为 untracked、HEAD 最新仍是 1bee1ca、memory 无 11-24 记录、无并发发布进程——判定为前次运行异常中断的半成品，而非「已发布」。按任务目标接手：先审核内容质量与图文对位，再走门禁与发布。未重写文件。
- 核心事件（5 节）：智谱 GLM-5.4（28 层共享权重循环两轮、750B、宣称对标 2T–3T、吞吐与对比均企业自报已标注）；布里奇敦 AI 安全峰会闭幕（古特雷斯六要素、莫特利关断开关、30 亿美元认捐目标单一来源已标注、框架仅为谈判呼吁）；Pachocki 困惑度红线提议 11-23 发酵（微软 Suleyman 响应 MAI-2 0.819 单一媒体来源已标注、原文 11-22 发布已注明）；资本三笔（CrowdStrike 439 亿收购 Zscaler、Sierra 17.5 亿融资估值 300 亿未交割、Marlowe 2.77 亿种子轮估值自报）；DeepMind 用 Gemini 4 智能体 + Lean 证明优化量子算法（成本与量子比特改进数字研究方自报已标注）。
- 配图 3 张，官方来源且严格图文对位：图1 Z.ai 官方博客 GLM-5.4 架构图（1280x960）→ 第1节并作封面；图2 联合国 UN News 布里奇敦峰会现场照（摄影 Bajanpro/Ezra Sealy，772x420）→ 第2节；图3 OpenAI 官方《Perplexity and Intelligence》题图（1600x900）→ 第3节。x.com/pbs.twimg.com 不通，未取推文原图。第4、5节无对位官方实体图，未硬塞。
- 去模板化：开头以「循环两遍的权重 / 巴巴多斯底线 / 439 亿支票」三事切入；description 用「28 层跑两遍对标 3 万亿」具体钩子（无抽象分类词）；结尾以「单位成本下降而用途决策不再由实验室独答」收束，避开被禁句式。
- 门禁：astro check 0 errors（13 hints）；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore。
- 推送：一次成功（直接采用 GIT_HTTP_LOW_SPEED_LIMIT=1000 + GIT_HTTP_LOW_SPEED_TIME=60 + http.postBuffer 稳健参数），无重试。
- 工作区既有改动一律未碰：`.gitignore`（`/.tmp_*` 抓图规则）、本 memory 文件、`src/generated/local-icon-collections.ts.tmp` 删除；暂存区仅含本次 4 个新增文件。
- 经验备忘：**幂等检查不能只看文件是否存在**——必须核对 HEAD 是否已包含该文章；若文件为 untracked 且无执行记录，是前次运行中断的半成品，应审核后接手发布，否则当天日报会永久缺失。

## 2026-11-23 运行（报道 D-1 = 2026-11-22）

- 结果：成功发布并推送。commit `1bee1ca`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-22/
- 新增文件：`src/content/posts/ai-daily-2026-11-22.md` + `public/images/ai-daily/2026-11-22-1/2.webp`（2 张）
- 核心事件（5 节）：MiniMax 内部模型自动化密码分析（NIST 候选 Waterfall-256 0.045s 碰撞、LOCKER 约 2s 密钥恢复、COLM 2 次查询伪造、TII McEliece 94 私钥/55 首破，GitHub 标注 11-20 发布而媒体 11-22 集中报道，全部企业自报已标注）；HD Moore/Dragos 200 万条 canary 提示词揭示推理供应链泄露 + OpenRouter 11-22 官方公告下架 3 家供应商/取消 125 端点 ZDR（三家被入侵与三家下架是否同一组未点名，已标注）；SpaceX 约 440 亿美元 GPU 租赁融资（SPV 买芯片租 5 年、Vera Rubin 2027H1 交付、8.259% 收益率来自媒体援引知情人士）；联合国 AI 独立国际科学小组第二份专题简报《人工智能能力建设》（主权 AI 不必训前沿模型，发布于布里奇敦峰会前夕）；Google Agent Compute Engine 微 VM 沙箱（凭证留在外部 Agent Gateway、服务未开放且无定价/冷启动数字）。
- 配图 2 张，严格图文对位：图1 MiniMax 官方博客密码分析专文封面（filecdn.minimax.chat，1920x819）→ 第1节并作封面；图2 Dragos 官方 canary 研究 figure-7-route-trace（经 brightspotcdn 分发，1440x987）→ 第2节。UN 新闻页 og:image 是 2024 年通用 AI 示意图、Google 章节只有媒体自制插画，均弃用，未硬塞。
- 去模板化：开头改用「模型掀翻密码候选 + 诱饵凭证摸底泄露链」呼应切入；description 用「0.045 秒破 NIST 候选 + 125 个零留存标签」具体钩子（52 字）；结尾以智能体安全边界「从提示词怎么写移向钥匙放在哪一层」收束，避开被禁句式。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore。
- 推送：首次 Recv failure Connection was reset，第 1 次重试 Connection timed out after 300049ms，第 2 次重试（GIT_HTTP_LOW_SPEED_LIMIT=1000 GIT_HTTP_LOW_SPEED_TIME=60 + http.postBuffer）成功。
- 经验备忘：**MiniMax 官方密码分析配图通道**——minimax.io/blog/practical-cryptanalysis-with-minimaxs-latest-internal-model 的 og:image 为 `filecdn.minimax.chat/public/minimax-cyber-cryptanalysis-cover-001-1795156609739.png`（可达）；官网新闻/博客列表页是 Next.js SSR，正文图需从 HTML 中的 filecdn URL 抽取。微信原文 mp.weixin.qq.com 会跳 captcha，不可直接抓图。**Dragos 研究图通道**——dragos.com 博客正文图托管 `dragos.brightspotcdn.com/dims4/default/.../?url=<s3 编码原图>`，figure-1~7 均为事件专属证据图（figure-7-route-trace 展示 hop chain 经 openrouter 到 anthropic，对位推理供应链主题完美）。**Google cloud.google.com 本机 ETIMEDOUT**（infoq 可读其引用的官方博客 URL 但图只有媒体自制 header image），故 Google 章节无对位官方实体图。多条「11-22 日报」复述 11-17~11-21 的 Gemini 4 Neon/Inkling 2 Mini/Anthropic IPO/黎曼证明/ChatGPT Space，已逐条按官方日期排除；腾讯混元 AMA 实为 11-21 凌晨（美西 11-20）也已排除。

## 2026-11-22 运行（报道 D-1 = 2026-11-21）

- 结果：成功发布并推送。commit `18bb67f`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-21/
- 新增文件：`src/content/posts/ai-daily-2026-11-21.md` + `public/images/ai-daily/2026-11-21-1/2.webp`（2 张）
- 核心事件（6 节）：Architect Labs Frostbite——AI 端到端设计 CPU（交互网架构，4.59× 每瓦/8.77× 每面积，58 提保留 37，7nm 800MHz 综合/500MHz 版图，全部流片前仿真、企业自报已标注）；Google Tasks in Gemini 代打电话（Duplex 演进，六国免费/五州例外为单一媒体来源已标注）；Lean/Mathlib 社区 11-21 13:55 联合声明正式认证 1700 万行黎曼证明（comparator/con-leche/con-ron + 第三方检查器）；Amazon Cairn 中国背景组织 AI 智能体 11 分钟挖 MONAI Label 零日拿 root（CVE 号来自媒体已标注）；HF Transformers v5.24.0（11-21 发布，Inkling 2 Mini/Apertus 1.5/NVIDIA Dory/Meta Omnilingual ASR，past_key_values→cache 破坏性变更）；人民日报 11-21 工信部数据国产开源模型累计下载破 100 亿（各时点口径已拆开标注）。
- 配图 2 张，官方来源且严格图文对位：图1 Architect Labs 官方博客 Frostbite 封面（芯片版图渲染）→ 第1节并作封面；图2 Google Research 官方 Duplex 博客主图（电话波形→Gemini→日历/任务图标）→ 第2节。GAO/安全/开源/国内四节无对位官方实体图，未硬塞。
- 去模板化：开头用「公司交芯片图纸 + 社区盖章 1700 万行证明 + 智能体 11 分钟挖洞」三件事切入；description 用 4.59 倍+黎曼盖章+11 分钟零日具体钩子（<60 字，结尾非固定尾巴）；结尾改用「验收这个动作本身」收束，避开被禁句式。
- 门禁：astro check 0 errors；build 成功（exit 0）；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore。
- 推送：首次 github.com Recv failure: Connection was reset，第 2 次成功。
- 经验备忘：**Frostbite 官方图通道**——architectlabs.com 直连 ECONNRESET，但其博客正文图托管在官方 netlify 预览域 `main--gleeful-begonia-6bb5f3.netlify.app/_next/static/media/frostbite-cover.3n9ytugnquhlr.jpg`（2880x1620，可达），该封面为芯片版图渲染、对位 AI 设计 CPU 完美。**Google Research 博客配图通道**——research.google 博客主图走 `storage.googleapis.com/gweb-research2023-media/original_images/<name>.png`（可达，本例 Duplex1-TasksInGeminiHero.png 1999x1116），与 blog.google 的 gweb-uniblog-publish-prod 通道不同。AWS 安全博客正文无专属配图（仅站点导航图）。多条「11-21 日报」把 11-17~11-20 的 GPT-6.2/Gemini 4 Neon/Anthropic IPO/DeepSeek/Signal/反蒸馏重复列入，已逐条核对官方日期排除。周六当天新发布少，主要靠时差换算（美东 11-20 = 北京 11-21）与社区验收进展凑足事件。

## 2026-11-21 运行（报道 D-1 = 2026-11-20）

- 结果：成功发布并推送。commit `4848322`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-20/
- 新增文件：`src/content/posts/ai-daily-2026-11-20.md` + `public/images/ai-daily/2026-11-20-1/2/3.webp`（3 张）
- 核心事件（6 节）：Anthropic 数学家 Alpöge 借 Claude 给出黎曼猜想 Lean 可编译证明（MIT Sutherland 等确认编译、人类可读解释待补）+ 同日 Masullo 纯人工广义黎曼证明；Thinking Machines Inkling 2 Mini（26.4B MoE 循环 transformer、笔记本可跑）+ 腾讯 Hy4 旗舰 770B 开源；DeepSeek 千亿融资工商落定（31 家出资方、腾讯/宁德并列 9.5653%、规模估值口径分歧已标注）；OpenAI 反蒸馏成功率 54%→0.2%（内部自测标注）；OpenAI MedChemBench（99 题药物化学基准、GPT-6.2 Astra 84.5%）；Signal 默认禁截图防 AI 读屏 + 特朗普威胁海外数据中心征重税（口头表态未成文）。
- 配图：3 张，均官方来源且严格图文对位——图1 OpenAI 官方反蒸馏两层防御架构图 → 第4节并作封面；图2 OpenAI 官方 MedChemBench 封面（IRAK4/DHX9/PRMT5 蛋白口袋）→ 第5节；图3 Signal 官方 Block Siri AI 设置截图（The Verge 转载）→ 第6节。黎曼猜想/模型/DeepSeek 三节无对位官方实体图，未硬塞。
- 去模板化：开头用「1859 年的猜想同一天收到两份答案」反差；description 用黎曼+DeepSeek 具体钩子（55 字）；结尾改用「机器能验证、人要读懂，裁决权仍在人手里」，避开被禁句式。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore。
- 推送：一次成功，无重试。
- 经验备忘：**OpenAI 官方博客配图新通道**——openai.com 正文图走 `images.ctfassets.net/kftzwdyauwt9/<assetId>/<hash>/<name>.png?w=2000&fm=png`，可达；`combatting-adversarial-distillation-diagram-light.png`（两层防御架构图）与 `introducing-medchembench-header-poster-4k.png` 均为事件专属实体图，对位完美。**Signal 隐私事件配图通道**——signal.org 博客直连不通，但 The Verge 报道页 `platform.theverge.com/wp-content/uploads/sites/2/2026/11/protecting-your-privacy-1.png` 为 Signal 官方截图（Image: Signal），可达且对位。**google storage.googleapis.com 的 Genie 图本机全部 ECONNRESET**（与此前记录可达性不同），已放弃该通道。 Thinking Machines 官方页只有 MP4 无静态图、HF 博客 TIMEOUT，故 Inkling 2 Mini 节无图。多条「11-20 AI 日报」把 11-19 的 IPO/Gemini 4 Neon/GPT-6.2 重复列入，已逐条核对官方日期并排除。

## 2026-11-20 运行（报道 D-1 = 2026-11-19）

- 结果：成功发布并推送。commit `5f720b5`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-19/
- 新增文件：`src/content/posts/ai-daily-2026-11-19.md` + `public/images/ai-daily/2026-11-19-1/2.webp`（2 张）
- 核心事件（5 节）：Anthropic 11-19 挂牌首日（开盘 111.5、收 97.17、涨 17.07%、盘中市值破 2 万亿、募资约 813 亿创纪录；市值口径分歧已标注）；美股 AI 板块同日跳水（纳指跌 2.25%、英伟达跌 3.3%、AMD 跌 7.7%，单一来源标注）+ Altman 11-18 DealBook 重申计划上市（已注明非 19 日发言）；白宫/财政部拟强制美企披露中国 AI 模型使用（Reuters 11-18 独家、19 日转载，尚未成规）；Cloudflare 开源 Clairic 27B / flash 9B；微软官方 PyPI agent-framework 包被劫持窃密（单一来源标注）。
- 配图：2 张，均官方来源且严格图文对位——图1 Nasdaq 官方新闻中心 og:image（时代广场 MarketSite 大屏 ANTHROPIC 品牌，IPO 当天场景）→ 第1节挂牌首日并作封面；图2 Cloudflare 官方博客 open-clairic 发布配图（明确文字 Clairic open-weight）→ 第4节开源。其余 3 节无对位官方实体图，未硬塞。
- 去模板化：开头改用「纳斯达克开场钟敲出 111.5 美元又退回 97」反差；description 用具体数字钩子；结尾用一级/公开市场定价对照，避开被禁句式。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。digital-garden.md 未被改写，无需 restore。
- 推送：一次成功，无重试。
- 经验备忘：**Nasdaq 官方 IPO 场景图通道**——nasdaq.com newsroom IPO 页 og:image 为时代广场大屏品牌图（如 `/sites/acquia.prod/files/2026/11/19/LinkedIn%20stream_Fathom.webp`，2000x1333 可达），对位「挂牌/敲钟」事件完美。**Cloudflare 官方博客配图通道**——blog.cloudflare.com 博文 og:image 为 `_emdash/api/media/file/<id>.<id>.png`（1200x628），文字直接写明发布内容，可达。微软 MAI 七模型（11-17）、Gemini 4 Neon（11-17）、OpenAI 芯片、英伟达 Q3（11-17）均为前几日已发布/已写事件，已排除出 D-1 正文。

## 2026-11-19 运行（报道 D-1 = 2026-11-18）

- 结果：成功发布并推送。commit `b47cdbd`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-18/
- 新增文件：`src/content/posts/ai-daily-2026-11-18.md` + `public/images/ai-daily/2026-11-18-1/2/3.webp`（3 张）
- 核心事件（6 节）：Anthropic IPO 定价 83 美元/估值约 1.5 万亿（数字分歧 1.4/1.5/1.7 万亿已标注）；Google 发布 Gemini 4 Neon（$3/$15、100 万上下文）；OpenAI 用自研模型设计 Jalapeño 芯片 + GPT-Synopsys；加州 Newsom 拟强制前沿 AI 审查含紧急关停权（11-16 报告、12 月审议、暂不具约束力）；英伟达 H200 对华停运（11-17 财报会表态、11-18 外交部回应）；腾讯 Q3 capex 814 亿同比+527% + 商汤生成式 AI 收入翻倍。
- 配图：3 张，全部官方来源且严格图文对位——图1 Google 官方博客 Gemini 4 Neon 霓虹主视觉（storage.googleapis.com，blog.google 发布）→ 第2节模型，并作封面；图2 Anthropic 官方 logo（assets.claude.com/6d4a0d...，anthropic.com 新闻页 og:image）→ 第1节资本；图3 加州州长办公室 AI 安全框架公告 SEO 图（gov.ca.gov，含加州熊标志）→ 第4节监管。三节无对应官方实体图的（OpenAI 芯片/H200/腾讯财报）未硬塞图。
- 去模板化：开头改用「现货市场第一次给 AI 公司标出万亿价签」角度；description 改为「定价 83 美元 + H200 断供 + 加州紧急关停」具体事件钩子；结尾改用「算力钱从现金流转向股债市场」。避开被禁固定句式。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 豁免告警。全部通过。digital-garden.md 与 siteConfig.ts 均未被改写，无需 restore。
- 推送：一次成功，无重试。
- 注意：微软与英特尔扩大合作官方公告日期为 11-17（页面 11-18 发布），未计入正文主事件，已在「信息说明」标注。
- 经验备忘：**Google 官方博客配图新通道**——blog.google 的 Gemini 发布页配图托管在 `storage.googleapis.com/gweb-uniblog-publish-prod/images/<name>.width-<N>.format-webp.webp`，把 width 参数从 200 改成 1600 即可取大图（WebFetch 拿页面可读出全部图片 URL + alt）。**加州监管事件**有专属官方配图：gov.ca.gov 新闻稿页 og:image 为该公告的 SEO-GFX 图（带加州熊标志），对位监管章节完美。**Anthropic IPO** 仍只有官方 logo 可作视觉资产（assets.claude.com 新闻页 og:image），news 页其余图均为无关装饰插画。

## 2026-11-18 运行（报道 D-1 = 2026-11-17）

- 结果：成功发布并推送。commit `2b98b11`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-17/
- 新增文件：`src/content/posts/ai-daily-2026-11-17.md` + `public/images/ai-daily/2026-11-17-1/2/3.webp`（3 张）
- 核心事件（5 节）：OpenAI 发布 GPT-6.2 Astra/Sol（11-17 官方）；英伟达 Q3 FY27 财报营收 1158 亿美元首破千亿 + 黄仁勋首度回应回归呼声、董事会无意恢复；Isomorphic Labs 50 亿美元 C 轮（Greenoaks+红杉领投）；Google Gemini Tasks（原 Spark）六国免费开放；Anthropic 高危漏洞披露窗口 90→30 天（11-16 发布、11-17 广泛报道）。
- 配图：3 张，官方来源，图文严格对位——图1 OpenAI 官方 GPT-6.2 演示图（Office Wildlife 吉祥物幻灯片，经 aisocratic.org 转存 OpenAI launch demo 素材）→ 第1节模型；图2 NVIDIA 官方 Vera Rubin 机架渲染图（iprsoftwaremedia.com，取自财报新闻稿侧栏 vera-rack 图）→ 第2节财报/Vera Rubin 出货；图3 Isomorphic Labs 官方 C 轮新闻稿主图（cdn.prod.website-files.com，蛋白质+核酸+小分子）→ 第3节融资。Tasks 与 Anthropic 两节无实体官方配图，未配图并已说明。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 文档豁免告警。全部通过。digital-garden.md 与 siteConfig.ts 均未被改写，无需 restore。
- 推送：一次成功，无重试。
- 日期校准注意：AMD 收购 World Labs 官方新闻稿为 11-16（Santa Clara Nov 16），非 D-1，已在「信息说明」注明并排除出正文。

## 经验备忘（补充）

- **OpenAI 官方发布图新通道**：openai.com 403、x.com/pbs.twimg.com 不通、9to5mac 题图是 9 月旧 Astra 图不可用。可用路径：行业媒体 **aisocratic.org** 会把 OpenAI 官方 launch demo 素材（merch.webp/workbook.webp/eval-arcprize.jpg 等）转存到自己的 R2 CDN（pub-7a2c36ac409a4be0a469be59c0e02fd6.r2.dev），标注 "Image from OpenAI's launch demo"，可达且是真实官方演示图。图源标注为「OpenAI 官方发布演示（经 aisocratic.org 转载）」。
- **NVIDIA 财报新闻稿本身无专属配图**，正文只有文字与表格；侧栏 `nvidia-vera-rack_mid.jpg`（iprsoftwaremedia.com，700x393）是 SC26 稿的 Vera Rubin 机架图，但语义直接对应财报「Vera Rubin NVL72 出货」，可用于财报章节并标注「NVIDIA 官方新闻中心」。
- **Isomorphic Labs 主图**：cdn.prod.website-files.com 可达，新闻稿主图 `ISO_MonumentalPost_Landscape 1.jpg`（1920x1080）是官方实体配图，对位 AI 制药主题完美。
- **下载二进制必须用 Buffer 拼接**：项目 package.json `"type":"module"`，脚本须用 `.cjs` 后缀；且 `let d=''` 字符串拼接会破坏二进制，须用 `chunks[]` + `Buffer.concat`。sharp 转 webp 前先用 metadata 确认真实尺寸。

## 2026-11-17 运行（报道 D-1 = 2026-11-16）

- 结果：成功发布并推送。commit `72c48af`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-16/
- 新增文件：`src/content/posts/ai-daily-2026-11-16.md` + `public/images/ai-daily/2026-11-16-1/2/3.webp`（3 张）
- 核心事件（5 节）：NVIDIA SC26 发布 Rubin HPC GPU（5 万核）+ Vera Rubin 横扫 MLPerf Training v6.1；阿里 Qwen4-Max 正式挂牌降价 25%；OpenAI ChatGPT Wallet 灰度 + 解散独立机器人团队；华为云 CloudRobo WM1.2 昇腾原生具身世界模型；美国 BIS 远程算力临时最终规则（11-15 发布、11-16 Reuters 报道）。
- 配图：3 张，两个官方来源——图1/图2 取自 NVIDIA 官方新闻稿（nvidianews.nvidia.com，经 iprsoftwaremedia.com 官方分发 CDN 托管，Rubin HPC GPU 渲染图 + Vera 机架渲染图），图3 取自阿里云官方新闻稿（alibabacloud.com，Qwen4-Max Work360 雷达对比图）。图文对位严格：Rubin HPC 图→第1节算力、Vera 机架图→第1节 MLPerf、Qwen 对比图→第2节模型。OpenAI/华为当日公开渠道未取到可对位实体配图，对应章节无图并已说明。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 文档豁免告警。全部通过。digital-garden.md 本次未被改写，无需 restore。
- 推送：一次成功，无重试。

## 经验备忘（补充）

- **NVIDIA 官方图源可用路径修正**：blogs.nvidia.com 与 nvidia.com 本机实际直连 ECONNRESET（不可达），但 **nvidianews.nvidia.com（新闻中心）与 developer.nvidia.com 可达**；其新闻稿图片统一托管在 **iprsoftwaremedia.com**（官方分发 CDN），`_mid.jpg` 为可用版本（700x393），去掉 `_mid` 直接访问 404。这是当天拿到 NVIDIA 官方实体图的关键通道。
- **阿里 Qwen 官方图源**：qwen.ai 博客 og:image 是 80x80 logo 不可用，正文图 JS 动态加载拿不到；改走 **alibabacloud.com 新闻稿页面**，正文大图为 img.alicdn.com（如 1762x950 的 Work360 雷达对比图），og:image 是奥运合作 logo 图不可用、须认准正文大图。
- 抓图通用手法：`node https.get` 抓 HTML 存盘，再 `grep -oE` 抽图片 URL；curl 在本机对部分站点 SSL 握手失败（exit=35），node 更稳。
- 华为此类发布会（微信公众号）无实体官方配图可直连下载，具身智能类事件基本只能无图或走媒体转载截图。
- `.tmp_img`/`.html` 临时文件抓图后须清理，避免污染工作区（不能 git add -A）。

## 2026-11-16 运行（报道 D-1 = 2026-11-15）

- 结果：成功发布并推送。commit `350d704`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-15/
- 新增文件：`src/content/posts/ai-daily-2026-11-15.md` + `public/images/ai-daily/2026-11-15-1.webp`（仅 1 张）
- 当天（周六）核心事件：Anthropic IPO 定价前夜（认购 6 倍、11-19 挂牌、估值约 1.4 万亿）；英伟达领投 100 亿 + 7 家 260 亿私募配售；TSMC 各 5 亿投资 OpenAI/Anthropic；黄仁勋换帅风波发酵（请愿 11.5 万签名）；OpenAI 开设科学博客（当天官方发布，首篇 GPT-6 Astra 格点研究）。
- 配图：1 张，来自 OpenAI 官方博客文章配图（经网易科技转载的格点研究示意图）。当天以资本/人事事件为主，Anthropic IPO、英伟达换帅均无实体官方配图；Claude for Manufacturing（11-12 发布）因日期不属 D-1，为避免图文错位已弃用其配图，故仅配 1 张并已如实说明。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 文档豁免告警。全部通过。digital-garden.md 本次未被改写，无需 restore。
- 推送：前两次因 github.com 连接超时失败，第 3 次成功。
- 后续调整（同日 18:30）：用户反馈原配图（OpenAI 格点学术示意图）与资本主线不匹配、且封面与正文重复。已按「宁缺毋滥」删除该插图并删除 webp，封面改用站内通用图 `/images/garden/workspace.webp`，commit `782abd9`。教训：资本/人事类事件的日报，官方几乎无实体配图，学术示意图当封面会突兀；无合适官方图时直接不配实体插图，封面用站内通用图，并在「信息说明」如实说明。
- 后续调整 2（同日 18:35）：用户要求换 Anthropic 相关图。最终封面改用 Anthropic 官方 logo（取自 S-1 招股书公告页 anthropic.com/news/s1-sec 的 og:image，assets.claude.com/6d4a0d...jpg，alt="Anthropic logo"），对位「Anthropic IPO」核心事件，commit `f5f137d`。关键经验：Anthropic 官方在 IPO 上唯一对外视觉资产就是公司 logo（S-1 页与首页 og:image 均为它）；claude.com 首页另有 Claude 产品 logo（f6607107...jpg）。讲「Anthropic 公司 IPO」用公司 logo，讲「Claude 产品」才用产品 logo。logo 图可直接转 webp 当封面，来源标注 S-1 公告页即可。

## 经验备忘（补充）

- 11-15 为周六，全球重磅模型/产品发布极少，当日重心在资本事件；多份「11-15 日报」实为对 11-11~11-14 事件的滞后汇总，须逐条核对官方发布日期（Claude for Manufacturing=11-12、Kitesurf 开源=11-12/13、Praxis-1=11-11、DeepSeek 全家桶 API=11-13、ChatGPT Wallet=11-13、Gemini 4 Hydrogen=11-14、黄仁勋卸任=11-13）。
- OpenAI 官方博客 openai.com 页面 curl/WebFetch 均 403 或 JS 渲染拿不到图；经网易科技(163.com)转载可拿到正文配图（nimg.ws.126.net，需 URL 编码访问）。
- Anthropic assets.claude.com 可达，但 S-1/新闻页配图均为抽象装饰图或 logo，无 IPO 事件实体图；其产品博客 og:image 是动态生成（/opengraph-image/og）。

## 2026-11-15 运行（报道 D-1 = 2026-11-14）

- 结果：成功发布并推送。commit `dc83774`，线上 https://bidepanwin.github.io/blog/posts/ai-daily-2026-11-14/
- 新增文件：`src/content/posts/ai-daily-2026-11-14.md` + `public/images/ai-daily/2026-11-14-1.webp`、`-2.webp`
- 配图：2 张，均来自 Google 官方博客「Introducing Gemini 4 Hydrogen」发布配图（key visual + 能力对比演示图）。因本机网络 x.com / pbs.twimg.com / cdn.openai.com / openai.com 不通、NVIDIA/Anthropic 当日事件页无专属配图，官方可获取的事件相关图仅 Google 这一来源，故两图同源但内容不同，已在文中如实标注。
- 门禁：astro check 0 errors；build 成功；check:manifest 通过；type-check 仅 6 个 TS9013 文档豁免告警。全部通过。
- 已知事项：build 产生 `D src/generated/local-icon-collections.ts.tmp` 副作用（未暂存、未碰）；本次 digital-garden.md 未被改写，无需 restore。

## 经验备忘

- 图片降级链实际可用源：storage.googleapis.com（Google 官方博客配图）可达；blog.google / deepmind.google 可达；anthropic.com / claude.com / nvidianews.nvidia.com / blogs.nvidia.com 可达但当日相关文章多为纯文字或无事件专属配图。
- OpenAI 页面 curl 返回 403（反爬），WebFetch 可读正文但 ChatGPT Wallet 公告无 og:image 也无正文配图。
- 事件日期需严格锚定 D-1：AlphaGenome 2 为 11-11、Claude Managed Agents 自托管为 11-12，均不属 D-1=11-14 新事件，已排除。
- /tmp 在 Windows Git Bash 下 node(sharp) 读不到，需先 cp 到项目内再处理。
