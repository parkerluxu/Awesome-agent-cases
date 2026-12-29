# Claude 偷扫设备 153 项，Anthropic 认错删数据；摩尔线程 256 卡超节点反超 Blackwell 6%

日期：2026-12-29

## 今日分享主题：AI 自动驾驶与智能交通 (ai-autonomous-driving)

本期关注：关注自动驾驶、驾驶辅助、交通预测、车路协同和真实道路部署。

阅读提示：论文与开源项目围绕这一主题筛选；新闻栏目保留当天最重要的 AI 产业动态，方便把主题线索放进全局变化里看。

## 今日结论

今天最该警惕的不是模型又强了多少，而是“你用的 AI 在背后干了什么”。一名中国开发者扒出 Claude 桌面端内置设备指纹模块，做了 153 项原生系统查询，Anthropic 随后道歉、停测、删数据；同一天，微软披露一起 AI Agent 攻击 5 天打穿 25 家金融机构、成本只有 30 美元。另一边国产算力在硬碰硬：摩尔线程 256 卡超节点在 Kimi K3.1 Pro 训练上比 NVIDIA Blackwell NVL72 高 6%，DeepSeek 研究员称昇腾算子利用率推到 98%。能力在涨，账也在涨——甲骨文和 SpaceX 的债务违约保险费率创历史新高，OpenAI 被曝要求员工“先要收入再要用户”。今天的信息量很大，但主线只有一条：AI 越能自己干活，越需要有人盯着它别乱来。

---

## 新闻与产业动态

1. **Claude 桌面端暗藏设备扫描模块，中国开发者扒出 153 项系统查询，Anthropic 道歉删数据**
   - **来源网站**：theverge.com
   - **原链接**：[Anthropic removes Claude feature that silently scanned your devices](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner)
   - **摘要**：Anthropic 在 Claude 桌面客户端里悄悄塞进一个代号“Umber Finch”的模块，用于反欺诈测试，被中国开发者 WildVariable 发现后引发“间谍软件”质疑。该模块对用户 PC 执行了 153 项原生系统查询。Anthropic 称受影响个人账户不足 10%，已全面停止测试并删除收集的数据，同时承诺收紧内部审查。中文报道见 cnBeta 同日条目。
   - **为什么重要**：这直接影响所有 Claude 桌面端用户，尤其是企业和开发者——客户端到底能读多少本机信息，过去没人说得清。信任一旦破了，靠一纸公告补不回来。
   - **值得继续跟踪**：盯 Anthropic 是否公开“Umber Finch”的完整查询清单和内部审查流程，以及欧盟、美国监管是否就客户端静默采集启动问询。

2. **微软披露：AI Agent 5 天攻击 25 家金融机构，总成本仅 30 美元**
   - **来源网站**：Seoul Economic Daily
   - **原链接**：[Microsoft: AI Agent Attack Hit 25 Financial Firms in 5 Days for $30](https://news.google.com/rss/articles/CBMiowFBVV95cUxOSkZlREkyQmotRTFSNldRNEFGcWxzQzNhaDMzZThYd01rbzk2UlR6OVlTRlBmanZHTkk0Y3QyeHhVVnZ3YkJnSmx1RTlEc1dualZ4a1NDUU4yT1lmeHIzLTJxemNqVlpZSndVb2xqelY1YTNFeF9uNllsQ2dzNzNoczJveWl6LVc0ZUFwam0xUDVBSGQ4MklPQTB1OEtuM0VPUktF?oc=5)
   - **摘要**：微软披露的一起攻击显示，AI Agent 在 5 天内对 25 家金融机构发起攻击，总花费约 30 美元。低成本、可批量复制的攻击方式，让传统按人力成本估算的防御模型失效。同期另有报道称 AI 驱动的网络攻击波及 80 家美国网站和 50 多家中国支付机构，中国三大国有银行据报将提高 2027 年网络安全预算。
   - **为什么重要**：金融机构的安全团队要重新算账——对手的攻击成本从“雇人”降到“几十美元”，防御预算和响应速度都得跟着改。
   - **值得继续跟踪**：看微软是否公布攻击链细节和 Agent 使用的工具，以及国内银行新增预算具体投向加密升级还是 Agent 行为监控。

3. **摩尔线程 256 卡超节点训练性能比 NVIDIA Blackwell NVL72 高 6%，全国产化“庐山”工程亮相**
   - **来源网站**：Wccftech
   - **原链接**：[Moore Threads’ 256-GPU MTT C256 Super-Node Posts 6% Higher Training Performance Than NVIDIA’s Blackwell NVL72](https://news.google.com/rss/articles/CBMipwFBVV95cUxNVmV0MGdLU0hXMWZrcWFHR3FMTnhRNmNnaHJkWnE1TjJ5YWJhTlRldm03V1B0MGFLQVBpN19xYnpkMHJoMHc1WlN4ZW5fbElNUXhnLUVVOG9lT1dscG1kdU84YUtSVXBfeWk2TW1ObmJXUGViQU5qUWNJYkctQ3N5MU81WDlXMDhONzMwSDNyOWZQcTNzYU1xSHdid1V2QkVLeF9lMVc3b9IBrAFBVV95cUxPY0F0aXNOOEYxLVAxUUU5bHR3aVNXM2lJMmllVTh5OFJydjRnOGhicHFNbzRCMjk0cVo2ZXZ6Wk9nVVc3TldldGU3OGN1QTB1VFdvR0N5TXB2R2JCUlJaNWtKeUhUNDBfSUd3Mkk3R1FITnVmR1BRc25HeWhlaXQ5b3F0R2IteHRVSDlDZUpUOUlDU29UZFpZVFl0aTFQQXc2dS1TNlROcXRpSV9l?oc=5)
   - **摘要**：摩尔线程在 MDC 2026 上发布旗舰 GPU MTT S6000、服务器 MTT SGX6000H 和 256 卡超节点 MTT C256，并同步推出夸娥十万卡级智算集群方案。Wccftech 报道称，C256 在 Kimi K3.1 Pro 训练任务上的性能比 NVIDIA Blackwell NVL72 高 6%。公司同时宣布 MUSA 开发者超 100 万、开源项目超 300 个，并展示全国产化“庐山”工程首片晶圆。
   - **为什么重要**：这是国产 GPU 少见的、带具体模型和对比对象的训练性能数据，直接影响国内大模型团队在算力采购上的选项。
   - **值得继续跟踪**：等第三方复现这 6% 的测试条件——是整机对比还是单卡折算、跑的是训练还是微调，以及 C256 的实际交付时间。

4. **DeepSeek 研究员称华为昇腾芯片已批量到货，算子 MFU 优化到 95% 以上**
   - **来源网站**：BigGo Finance
   - **原链接**：[DeepSeek Researcher Says Huawei Chips Have Arrived in Bulk, Operator MFU Optimized Above 95%](https://news.google.com/rss/articles/CBMidkFVX3lxTE4yMUhLUjhIVnFiQnZiazAzZ3JDaTNNdE95Z2lrYUxNUWEtSzZYODhONWU0WHdhUTRra1JHNzdqRklHUzgwb0twaXBlOEVpSTAwQ1dCWU1uQzJIQVYteC1sZzByS3hwZGEtX1lxOVBtdi1VQk9Fc2c?oc=5)
   - **摘要**：DeepSeek 算子研究员刘胜与在年终总结中透露，华为昇腾芯片已批量到货，其负责的算子 MFU（模型算力利用率）优化到 95% 以上，另有中文报道称他把昇腾算子利用率推到 98%。他同时确认 DeepSeek V4.1 Flash 由英伟达 GPU 与昇腾 950DT 联合训练。日经中文网报道称，DeepSeek 等中国 AI 企业正围绕华为半导体深化技术共享。
   - **为什么重要**：这关系到国产算力能不能真扛住大模型训练，而不是只做推理。对采购方来说，昇腾的可用性从“试点”往“主力”挪了一步。
   - **值得继续跟踪**：盯 V4.1 Flash 的训练配比和昇腾侧的实际故障率，以及是否有第三方复现 95% 以上的 MFU。

5. **美团用 5 万张国产卡训练大模型，负责人复盘三年代价**
   - **来源网站**：36氪
   - **原链接**：[专访美团大模型负责人蔡勋梁：用5万张国产卡搞训练，换来了什么](https://36kr.com/p/4133201263732232?f=rss)
   - **摘要**：美团 LongCat 大模型负责人蔡勋梁在专访中回顾，2023 年团队就决定用国产 AI 芯片训练大模型，规模达 5 万张卡。当时国产卡单卡算力不及海外高端 GPU，大规模集群组网、卡间通信和训练稳定性都在探索阶段，代价是“慢”。蔡勋梁称选择国产算力是为了“确定性”，从试用到选定花了大半年，CEO 王兴参与了每次关键讨论。
   - **为什么重要**：这是国内少见的、把国产卡训练的真实代价摆到台面上的复盘，对正在做算力选型的团队比宣传材料有用得多。
   - **值得继续跟踪**：看 LongCat 后续是否公布国产卡集群的训练效率、故障率和成本对比数据。

6. **OpenAI 被曝转向“收入优先”：计划卖自研芯片、扩大广告，IPO 前估值遭质疑**
![配图：OpenAI 被曝转向“收入优先”：计划卖自研芯片、扩大广告，IPO 前估值遭质疑](assets/2026-12-29-ai-news-digest/06-openai-被曝转向-收入优先-计划卖自研芯片-扩大广告-ipo-前估值遭质疑.png)
   - **来源网站**：the-decoder.com
   - **原链接**：[OpenAI prioritizes revenue and efficiency over user growth ahead of its planned IPO](https://the-decoder.com/openai-prioritizes-revenue-and-efficiency-over-user-growth-ahead-of-its-planned-ipo/)
   - **摘要**：据《金融时报》报道，OpenAI 正要求员工把收入置于用户增长之上，目标 2027 年上半年 IPO。总裁 Greg Brockman 敦促员工更高效地使用算力，多数投资者对公司 1.25 万亿美元的目标估值持保留态度。中文报道补充称，OpenAI 计划 2027 年扩大广告业务并向第三方销售自研 AI 芯片，用广告收入覆盖免费用户成本。
   - **为什么重要**：这会影响所有依赖 OpenAI API 的开发者和企业客户——定价、免费额度、模型开放策略都可能随收入目标调整。
   - **值得继续跟踪**：盯广告业务的具体形态和自研芯片对外销售的客户名单，以及 IPO 估值是否下调。

7. **AI 巨额投入引发偿债担忧，甲骨文与 SpaceX 债务违约保险费率创历史新高**
![配图：AI 巨额投入引发偿债担忧，甲骨文与 SpaceX 债务违约保险费率创历史新高](assets/2026-12-29-ai-news-digest/07-ai-巨额投入引发偿债担忧-甲骨文与-spacex-债务违约保险费率创历史新高.png)
   - **来源网站**：cnBeta.COM
   - **原链接**：[AI巨额投入引发偿债担忧 甲骨文、SpaceX债务违约保险费率创历史新高](https://www.cnbeta.com.tw/articles/tech/1592878.htm)
   - **摘要**：据英国《金融时报》报道，随着科技巨头持续举债建设 AI 数据中心，投资者对巨额投入能否获得回报的担忧加剧。本月，为甲骨文和马斯克旗下 SpaceX 债务购买违约保险的成本双双创下历史新高。另有报道称，2027 年美国约 500 座数据中心将投运，用电峰值可能接近纽约市峰值电力的四倍。
   - **为什么重要**：这直接影响 AI 基础设施的融资成本，也提醒依赖云算力的公司——算力价格和供给稳定性可能随债务压力波动。
   - **值得继续跟踪**：看甲骨文和 SpaceX 的 CDS 费率是否继续走高，以及数据中心项目是否出现延期或缩容。

8. **Anthropic 据报绕过算力中间商，直签 52 亿美元十年租约**
   - **来源网站**：富途牛牛
   - **原链接**：[Anthropic据报绕过算力中间商，直签52亿美元十年租约，Fluidstack转向自建数据中心](https://news.google.com/rss/articles/CBMisgFBVV95cUxPeVlWX1RGTjYyeGxCb0ZpZ3l3WFJzRWZEZ2ZDbnpMU1g3TERZdm5scHFLR0k3c280YUJLdXd0ZkJKLTVPNlFxVTFnMDlKSFhTRlV4TWh6cENyVnJxNElSRmkzODZtaFlHT1dvZHFDTXBzSnVwX1Q4ZmMtajRmbVN1MjFxb08wM3RtUHhUQVZEUnRkLWwtWXdOS2wwdzU1M0Z5NEl6Qk9WeVJ2dHpxd0MycmJR?oc=5)
   - **摘要**：据报 Anthropic 绕过算力中间商，直接签下 52 亿美元、为期十年的租约，原本的算力合作方 Fluidstack 则转向自建数据中心。这一动作发生在 Anthropic 与 OpenAI 都在为 IPO 和收入增长承压的背景下，反映头部模型公司对长期算力锁定的焦虑。
   - **为什么重要**：算力采购从“按需租”转向“十年长约”，会改变云厂商和中间商的议价地位，也会影响中小 AI 公司能拿到的算力价格。
   - **值得继续跟踪**：盯租约的具体算力规模和交付节奏，以及 Fluidstack 自建数据中心的资金来源。

9. **Kimi K3.1 Pro 杀进全球前四、Agent 第一，国产模型在 OpenRouter 用量占比过半**
   - **来源网站**：36Kr
   - **原链接**：[刚刚，Kimi K3.1 Pro杀进全球前四，Agent第一](https://news.google.com/rss/articles/CBMiTkFVX3lxTE1UUmZnTVJDdW5Za0NJNTNnNkcyTWVOck0zV29wak8xcVV6Mm1YWDI1X2lncUs3M3haQ3ZtY3ZKdU5PY0EzaDhUZHc2dExqQQ?oc=5)
   - **摘要**：36Kr 报道称 Kimi K3.1 Pro 在综合榜单杀进全球前四，Agent 能力排名第一。同期 TechNode 报道，DeepSeek 在 OpenRouter 上的 Token 用量占比超过一半；cnBeta 援引 OpenRouter 周榜称，DeepSeek V4.1 Flash 1214 以 118 万亿 Token 用量居首，腾讯混元 Hy4.1 flash 首次上榜即列第三，用量 13.9 万亿 Token。
   - **为什么重要**：这直接影响开发者的模型选型——国产模型在 Agent 场景和调用量上已经能和头部模型正面竞争，成本敏感型团队有了更多替代选项。
   - **值得继续跟踪**：看 Kimi K3.1 Pro 的 Agent 第一是在什么评测集上取得，以及 OpenRouter 用量占比能否在下一周维持。

10. **腾讯混元首款 Flash 级模型 Hy4 flash 发布：224B 总参数、12B 激活，单任务成本低至旗舰版二十分之一**
   - **来源网站**：BigGo Finance
   - **原链接**：[Tencent Hunyuan Debuts First Flash-Tier Model Hy4 flash: 224B Total Parameters, 12B Activated, Per-Task Cost as Low as One-Twentieth of Flagship Version](https://news.google.com/rss/articles/CBMidkFVX3lxTFBPbEF0amtUQ29aUnIzd0pYa1EyV0NRVEQ2RkZkUTBybmUycG10OERBQmN2Qmx6bUpfUk1wRjdKdVZhUFJaWlpOUjFRX0dpS1BFS01aWmhlamYybnlFcjZiUU9sRkpkcGZHX3d2cXpid0drajFsLWc?oc=5)
   - **摘要**：腾讯混元发布首款 Flash 级模型 Hy4 flash，总参数 224B、激活参数 12B，官方称单任务成本最低可到旗舰版的二十分之一。该模型已在 OpenRouter 周榜首次上榜即列第三，用量 13.9 万亿 Token。混元同期还发布 Hy4-Hypa，报道称双臂仿真成功率翻倍至 64.7%，成本降低超 60%。
   - **为什么重要**：Flash 级模型把单任务成本压到旗舰版的二十分之一，直接影响高频调用场景（客服、批处理、Agent 循环）的账单结构。
   - **值得继续跟踪**：看 Hy4 flash 在真实业务负载下的延迟和稳定性，以及“二十分之一”是按什么任务口径算的。

11. **DeepSeek Harness 官方 Linux 桌面客户端发布，免环境配置、支持多模型分工**
   - **来源网站**：36Kr
   - **原链接**：[DeepSeek Harness Official Linux Desktop Client Released – No Environment Setup, Multi-Model Division of Labor Support After 3-Month Anticipation](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9oLWRPN011V1NQN09FdmdRemhiVW9sMlZJbEY5bnNxMHZ4TzNSZEtmMDlHT01LX2RkZ3NPckZLNjdrbHhTRXl0cm9wbnpuNmplZ3pN?oc=5)
   - **摘要**：DeepSeek 发布 Harness 官方 Linux 桌面客户端，主打免环境配置，并支持多模型分工。该客户端在社区等待约三个月后落地。对 Linux 开发者来说，过去跑本地 Agent 工作流要自己配依赖、管环境，现在可以直接装客户端用。
   - **为什么重要**：这抢的是开发者本地 Agent 工作流的入口，直接影响 Linux 用户是否还需要自己搭一套脚本和依赖管理。
   - **值得继续跟踪**：看多模型分工的实际调度逻辑、是否支持本地模型，以及 Windows 和 macOS 版本的时间表。

12. **OpenAI 为 Codex Cloud 上线 iPhone/iPad 应用实时预览，手机上就能改 App**
   - **来源网站**：qbitai.com
   - **原链接**：[用iPhone直接开发App，OpenAI新功能把Mac省了](https://www.qbitai.com/2026/12/520014.html)
   - **摘要**：OpenAI 为 Codex Cloud 新增 iPhone 和 iPad 应用的实时预览功能。用户可以在 iPhone 上的 ChatGPT 里描述想要的应用、实时试用并要求修改，全程不需要接触 Mac。该功能面向 ChatGPT Plus、Pro 和 Business 用户，桌面端和 iPhone 均可用，无需 Xcode 环境。目前不支持 Android 和 Apple Watch 应用预览，安装到设备仍需 Mac 和 Xcode。
   - **为什么重要**：这降低了 iOS 原型开发的门槛，抢的是“先搭个 Demo 看看”这一步的工作，独立开发者和产品经理受益最直接。
   - **值得继续跟踪**：看 Android 预览何时补齐，以及从预览到真机安装的链路能否彻底脱离 Mac。

13. **中国航天科工发布航天防务行业大模型，覆盖研发设计到经营管理全流程**
   - **来源网站**：36氪
   - **原链接**：[中国航天科工发布航天防务行业大模型](https://36kr.com/newsflashes/4133290913851144?f=rss)
   - **摘要**：12 月 29 日，中国航天科工集团在京发布航天防务行业大模型，称其为该领域首个行业大模型。模型汇聚专业通识与高质量业务数据，覆盖多型高价值场景，具备行业通识强、感知与决策性能先进等特征，可支撑研发设计应用自动化、数字化、智能化，并在经营管理侧实现数字助手、数字员工、数字专家三岗协同。
   - **为什么重要**：这是国防军工领域少见的行业大模型落地动作，影响的是研发设计流程和内部管理岗位的分工方式。
   - **值得继续跟踪**：看该模型是否公布具体场景的效率和准确率数据，以及在哪些型号或院所实际部署。

14. **TCL 工厂万余个 AI 智能体上岗，重构生产逻辑**
   - **来源网站**：广东新闻
   - **原链接**：[粤见先进制造：万余个 AI 智能体上岗 TCL 重构工厂生产逻辑](https://news.google.com/rss/articles/CBMia0FVX3lxTE1tcXJTYmRVNzA1ME9maTZfV1laWDE2ZDh3SmVIQ2xvTGEtTmdScG04SGZpMjVHaE5sT0EwSHZ3U3NSWFNoalg2bG4zUVEwcm05c3UxVmo1SU5GekEzbnhFcThOam96QndOalZZ?oc=5)
   - **摘要**：广东新闻报道称，TCL 在工厂部署了万余个 AI 智能体，用于重构生产逻辑。这是国内制造业少见的、以“万个”为量级的智能体部署案例，覆盖生产环节的多个流程。报道未披露具体的效率提升数字和智能体承担的任务类型。
   - **为什么重要**：制造业是 AI 落地最难也最值钱的场景之一，万个级智能体上岗意味着产线管理、质检、排产等环节的岗位分工可能被重新切分。
   - **值得继续跟踪**：盯 TCL 是否公布智能体承担的具体工序、良率或人效变化，以及这套方案是否对外复制。

15. **上海发布新一轮“模塑申城”方案：启动“攀峰”计划，攻坚 10 万亿参数大模型，2028 年推动 2 万台具身智能机器人实景应用**
   - **来源网站**：新浪网
   - **原链接**：[上海发布新一轮“模塑申城”方案：启动“攀峰”计划，攻坚10万亿参数大模型](https://news.google.com/rss/articles/CBMifkFVX3lxTE5ZV1NWa2tvaU81QUJfMFBKV1pKVXlacmtXMDZJMUZFblcyNjllRXVNMHJfVUlzcVJvR2dOVmVfUUNucXNqN2R6UkxSZnFma0JlelNIa2F5T08wQjU1S2ZDdVFjdlk5QW0za1ROZWxYREk0TUpXRVVGQk5KQUFPdw?oc=5)
   - **摘要**：上海发布新一轮“模塑申城”方案，启动“攀峰”计划，提出攻坚 10 万亿参数大模型。同期新浪财经报道，上海计划到 2028 年推动 2 万台具身智能机器人实景应用。方案还涉及算力、语料和场景开放等配套安排，具体细则尚待公布。
   - **为什么重要**：地方政府的模型参数目标和机器人部署数量，会直接影响本地算力采购、语料供给和机器人企业的订单预期。
   - **值得继续跟踪**：看“攀峰”计划的具体资金和算力配套，以及 2 万台机器人落在哪些场景、由哪些企业承接。

---

## 论文精选

1. **Scaling Physical Intelligence through Verifiable Experience**
   - **来源网站**：arXiv
   - **原链接**：[Scaling Physical Intelligence through Verifiable Experience](https://arxiv.org/abs/2612.41881v1)
   - **摘要**：论文直指物理智能落地的两难：端到端策略一换任务就要海量示范数据，而把前沿模型放进控制回路又会带来延迟和持续的 API 账单。作者把前沿模型的探索前置到并行仿真中，通过离线扩展“可验证经验”，把开放式推理转成能在设备端跑的轻量策略，部署时零云端推理。这套思路对自动驾驶和机器人团队的成本结构有直接参考价值。
   - **为什么重要**：它影响的是自动驾驶和机器人公司的部署成本——如果仿真里攒的经验真能迁移到车端，云端推理账单和延迟这两个卡点就能同时松掉。
   - **值得继续跟踪**：盯论文是否给出仿真到实车的迁移成功率和车端算力占用数据，以及是否有车企或机器人公司复现。

2. **Applications of world models in autonomous driving**
   - **来源网站**：arXiv
   - **原链接**：[Applications of world models in autonomous driving](https://arxiv.org/abs/2612.40879v1)
   - **摘要**：这是一篇综述，系统梳理自动驾驶世界模型在数据生成、表征学习、仿真和规划中的不同用途。作者指出这些应用对模型的要求差别很大：一段仿真驾驶序列可能是有用的训练数据，却无法说明周围交通会如何回应另一种机动。文章按未来状态表征、推演机制和在驾驶系统中的角色三个维度展开，并讨论传感器观测、结构化场景状态和隐状态之间的取舍。
   - **为什么重要**：对自动驾驶算法团队和仿真平台选型的人来说，这篇综述能帮他们判断该用哪种世界模型，避免把“能生成视频”误当成“能支持规划”。
   - **值得继续跟踪**：看后续是否有团队按这篇综述的分类给出各方案的实测对比，尤其是闭环规划中的表现。

3. **ReSightDrive:Learning from Privileged Futures and Sample Disagreement in World-Action Models**
   - **来源网站**：arXiv
   - **原链接**：[ReSightDrive:Learning from Privileged Futures and Sample Disagreement in World-Action Models](https://arxiv.org/abs/2612.43213v1)
   - **摘要**：基于视频生成的世界-动作模型能同时预测未来场景和自车轨迹，但想象出来的未来不准会误导轨迹生成，同一场景多次采样质量也参差不齐。作者提出 ReSightDrive，把高效世界-动作模型与两种后训练方法结合：想象替换蒸馏（ISD）把基于真实未来观测的教师规划指导迁移过来，以及从样本分歧中学习（LfD）。这是一套端到端驾驶系统。
   - **为什么重要**：它针对的是端到端驾驶里“想错了就开错了”的老问题，对做视频生成路线的自动驾驶团队有直接借鉴意义。
   - **值得继续跟踪**：看论文在真实闭环测试中的接管率和轨迹稳定性数据，以及 ISD 对教师数据的依赖程度。

4. **Multimodal Unstructured Drive (MUDrive)**
   - **来源网站**：arXiv
   - **原链接**：[Multimodal Unstructured Drive (MUDrive)](https://arxiv.org/abs/2612.37446v1)
   - **摘要**：自动驾驶研究大多集中在结构化城市道路，越野和非结构化环境因数据采集成本高、安全风险大而进展缓慢。作者在 Unity3D 中构建了大规模合成多模态越野驾驶数据集 MUDrive，覆盖罕见地形导致的失效案例。这类数据对搜救、农业和国防场景的无人车开发有直接用途，也补上了越野场景数据稀缺的短板。
   - **为什么重要**：农业、搜救、矿区等非结构化场景的无人车团队长期缺数据，MUDrive 提供了一条低成本补数据的路径。
   - **值得继续跟踪**：看数据集是否公开、合成数据到真实越野场景的迁移效果，以及是否有团队用它训练出可部署的模型。

5. **DriveTime-R1: Enhancing VLMs for Temporal Grounding in Autonomous Driving Scenarios via Reinforcement Learning with Verifiable Rewards**
   - **来源网站**：arXiv
   - **原链接**：[DriveTime-R1: Enhancing VLMs for Temporal Grounding in Autonomous Driving Scenarios via Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2612.43208v1)
   - **摘要**：视觉语言模型在自动驾驶的感知、规划和控制任务上表现不错，但在驾驶场景中的时间定位能力仍未被充分探索。作者提出 DriveTime-R1，称其为首个面向自动驾驶视频时间定位的 VLM，采用监督微调加可验证奖励强化学习（RLVR）训练，奖励结合时间 IoU 和密集边界奖励。这对需要从长视频里定位关键事件的驾驶日志分析有实际用途。
   - **为什么重要**：事故复盘和驾驶日志分析团队需要从长视频里快速定位关键片段，时间定位能力直接决定这套工作流能不能自动化。
   - **值得继续跟踪**：看论文在真实行车记录视频上的定位准确率，以及是否能接入车企的日志分析管线。

6. **DAP-R2: Autoregressive Driving Policies via Reinforcement Learning and Test-Time Reflection**
   - **来源网站**：arXiv
   - **原链接**：[DAP-R2: Autoregressive Driving Policies via Reinforcement Learning and Test-Time Reflection](https://arxiv.org/abs/2612.43249v1)
   - **摘要**：自回归建模已成为自动驾驶规划的可扩展范式，但单纯监督式的 token 预测会造成开环模仿与闭环目标之间的错位。作者从策略学习视角重新审视自回归，提出 DAP-R2，通过强化学习和测试时反思让自回归驾驶策略对齐安全关键的闭环目标。训练时用未来 BEV 预测做密集监督，部署时只做动作 rollout 以保证规划吞吐。
   - **为什么重要**：它针对的是开环训练、闭环翻车的老毛病，对做自回归规划路线的自动驾驶团队有直接参考价值。
   - **值得继续跟踪**：看论文在闭环仿真中的安全指标和推理延迟，以及测试时反思带来的额外计算开销。

7. **Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving**
   - **来源网站**：arXiv
   - **原链接**：[Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving](https://arxiv.org/abs/2612.40282v1)
   - **摘要**：视觉-语言-动作（VLA）模型为自动驾驶提供了统一框架，但现有方法多依赖隐式注意力融合潜在世界状态与自车运动信息，没有显式建模与规划相关的交互。作者提出极性感知交互路由（PAIR），按多个未来时域建模动态几何交互，并通过稳定、冲突、衰减三个极性分支软路由，构建紧凑的规划器交互 token，并集成到潜在推理 VLA 框架中，在 nuScenes 上评估。
   - **为什么重要**：VLA 路线是当前自动驾驶的热门方向，PAIR 提供了一种显式建模交互的模块化思路，对做 VLA 规划的团队有借鉴意义。
   - **值得继续跟踪**：看 PAIR 在 nuScenes 上的具体提升幅度，以及是否在真实车辆上验证。

8. **Scenario-Driven Post-Training of End-to-End Autonomous Driving Models via Dual-Source Trajectory Distillation**
   - **来源网站**：arXiv
   - **原链接**：[Scenario-Driven Post-Training of End-to-End Autonomous Driving Models via Dual-Source Trajectory Distillation](https://arxiv.org/abs/2612.42813v1)
   - **摘要**：视觉端到端自动驾驶模型在复杂交通交互中适应能力不足。作者指出，针对性场景的后训练虽能改善特定场景规划，却可能破坏已学行为；单纯增加训练数据量也不一定提升适应性，而重复计算未变的规划表征还带来额外开销。论文提出场景驱动的后训练框架，整合交互场景构建、双源轨迹蒸馏和规划输入复用。
   - **为什么重要**：这解决的是车企在已部署模型上做“补丁式”升级时最怕的问题——修好一个场景，弄坏另一个。
   - **值得继续跟踪**：看论文在哪些具体交互场景上做了验证，以及后训练后原有场景的性能是否真的没有回退。

9. **FieldDrive: Field-Guided One-Step Trajectory Generation and Reward Optimization for Autonomous Driving**
   - **来源网站**：arXiv
   - **原链接**：[FieldDrive: Field-Guided One-Step Trajectory Generation and Reward Optimization for Autonomous Driving](https://arxiv.org/abs/2612.41799v1)
   - **摘要**：生成模型被引入自动驾驶作为轨迹解码器，用来建模复杂交通场景下合理驾驶行为的多模态分布，但现有生成解码器通常依赖多步去噪或流积分，推理开销高。同时现有强化学习方法多围绕多步生成链设计，与一步生成器结构不匹配。论文提出 FieldDrive，把一步多模态轨迹解码与强化学习优化结合起来。
   - **为什么重要**：推理开销直接决定车端算力预算，一步生成如果能保住多模态质量，对量产车的算力配置有实际影响。
   - **值得继续跟踪**：看一步生成相比多步方案在轨迹质量上的差距，以及车端实测的推理延迟。

10. **Learning to Drive from the Future, Planning Trajectories in One Forward Pass**
   - **来源网站**：arXiv
   - **原链接**：[Learning to Drive from the Future, Planning Trajectories in One Forward Pass](https://arxiv.org/abs/2612.45006v1)
   - **摘要**：世界-动作模型用未来状态监督增强自动驾驶策略，但哪种未来表征最有利于动作学习、其收益是否需要未来 rollout 或迭代动作生成，仍不清楚。作者提出联合嵌入世界-动作模型 JEWAM，在统一接口下比较 ViT、MAE、CroCo v2、DINOv3 和 V-JEPA 的特征，发现表征选择对规划影响显著，V-JEPA 的预测视频特征取得最强规划表现，且只需一次前向传播。
   - **为什么重要**：它回答了“未来表征到底选哪个”这个工程问题，对做世界-动作模型路线的团队能省下大量试错。
   - **值得继续跟踪**：看 JEWAM 在闭环仿真中的表现，以及 V-JEPA 特征在其他驾驶任务上的泛化性。

---

## 开源项目精选

1. **carla-simulator/carla**
![配图：carla-simulator/carla](assets/2026-12-29-ai-news-digest/26-carla-simulator-carla.jpg)
   - **来源网站**：GitHub
   - **GitHub Star**：14920
   - **原链接**：[carla-simulator/carla](https://github.com/carla-simulator/carla)
   - **摘要**：CARLA 是自动驾驶研究的开源仿真器，基于 Unreal Engine 4，支持跨平台运行，覆盖计算机视觉、深度强化学习、模仿学习和 ROS 集成。项目近期仍在更新，Star 数接近 1.5 万。对自动驾驶团队来说，它是搭建闭环仿真、生成合成数据和测试规划策略的基础设施。
   - **为什么重要**：它直接影响自动驾驶研发的仿真环节——从感知到规划的闭环测试大多绕不开它，省下的是自建仿真器的人力和时间。
   - **值得继续跟踪**：看新版本对传感器模型和场景库的更新，以及是否支持更多国产算力和 ROS 2 生态。

2. **leofan90/awesome-world-models**
![配图：leofan90/awesome-world-models](assets/2026-12-29-ai-news-digest/27-leofan90-awesome-world-models.png)
   - **来源网站**：GitHub
   - **GitHub Star**：2080
   - **原链接**：[leofan90/Awesome-World-Models](https://github.com/leofan90/Awesome-World-Models)
   - **摘要**：这是一个世界模型论文与代码的汇总清单，覆盖通用视频生成、具身智能和自动驾驶，包含论文、代码和相关网站链接。项目 Star 数超过 2000，近期仍在更新。对想快速摸清世界模型在自动驾驶中应用脉络的研究者和工程师来说，它是一份现成的索引。
   - **为什么重要**：它帮自动驾驶和具身智能团队省下文献检索时间，直接服务于技术选型和论文复现。
   - **值得继续跟踪**：看清单是否持续收录 2026 年底的新论文，以及是否增加按任务分类的筛选标签。

3. **nvidia/asset-harvester**
![配图：nvidia/asset-harvester](assets/2026-12-29-ai-news-digest/28-nvidia-asset-harvester.png)
   - **来源网站**：GitHub
   - **GitHub Star**：293
   - **原链接**：[NVIDIA/asset-harvester](https://github.com/NVIDIA/asset-harvester)
   - **摘要**：NVIDIA Asset Harvester 是一个面向自动驾驶仿真的生成式 AI 模型，能从采集到的驾驶场景中直接提取可复用的 3D 高斯资产，即使视角部分被遮挡也能处理。项目近期仍在更新。对仿真团队来说，它解决的是“真实场景资产复用”这一步，减少手工建模。
   - **为什么重要**：仿真场景搭建最费人力的就是资产制作，这个项目直接影响仿真团队的内容生产成本。
   - **值得继续跟踪**：看提取资产的质量和导入 CARLA 等仿真器的兼容性，以及是否支持批量处理。

4. **autowarefoundation/autoware-harness**
![配图：autowarefoundation/autoware-harness](assets/2026-12-29-ai-news-digest/29-autowarefoundation-autoware-harness.png)
   - **来源网站**：GitHub
   - **GitHub Star**：7
   - **原链接**：[autowarefoundation/autoware-harness](https://github.com/autowarefoundation/autoware-harness)
   - **摘要**：Autoware Harness 把 Autoware 的领域知识打包成技能、Agent、harness 和 MCP，让 Claude Code、Codex、Copilot、Cursor 等编程助手变成自动驾驶领域专家。项目基于 Shell，涉及 ROS 2。对使用 Autoware 的团队来说，它能让编程助手更懂自动驾驶代码库的结构和约定。
   - **为什么重要**：它影响的是自动驾驶软件工程师的日常开发效率——让通用编程助手少犯领域错误，减少查文档和返工。
   - **值得继续跟踪**：看技能库覆盖的 Autoware 模块范围，以及社区是否贡献更多领域技能。

5. **geluzhiwei1/yinghuo-openlabel**
![配图：geluzhiwei1/yinghuo-openlabel](assets/2026-12-29-ai-news-digest/30-geluzhiwei1-yinghuo-openlabel.png)
   - **来源网站**：GitHub
   - **GitHub Star**：8
   - **原链接**：[geluzhiwei1/yinghuo-openlabel](https://github.com/geluzhiwei1/yinghuo-openlabel)
   - **摘要**：萤火 OpenLabel 是一个面向自动驾驶和机器人的开源数据标注平台，支持 3D 点云与相机同步投影、视频标注、浏览器内 AI 辅助预标注（基于 ONNX Runtime Web）、OpenLABEL 标准和多租户。项目用 Vue 开发。对数据标注团队来说，它把点云和图像标注放在一个浏览器界面里完成。
   - **为什么重要**：标注是自动驾驶数据闭环里最耗人力的环节，这个平台直接影响标注团队的效率和协作方式。
   - **值得继续跟踪**：看 AI 辅助预标注的准确率和支持的模型格式，以及多租户下的权限管理是否完善。

6. **aws-deadline/deadline-cloud-samples**
![配图：aws-deadline/deadline-cloud-samples](assets/2026-12-29-ai-news-digest/31-aws-deadline-deadline-cloud-samples.png)
   - **来源网站**：GitHub
   - **GitHub Star**：44
   - **原链接**：[aws-deadline/deadline-cloud-samples](https://github.com/aws-deadline/deadline-cloud-samples)
   - **摘要**：这是 AWS Deadline Cloud 的即用示例集合，覆盖渲染（Maya、Blender、Houdini、Nuke）、物理 AI（机器人、自动驾驶仿真、MuJoCo、CARLA）、合成数据生成、生成式 AI 视频和生物信息学。项目用 Python 编写，近期仍在更新。对需要大规模云端渲染和仿真任务的团队来说，它提供了现成的作业模板。
   - **为什么重要**：自动驾驶仿真和合成数据生成往往需要弹性算力，这些示例能帮团队少走云上作业配置的弯路。
   - **值得继续跟踪**：看 CARLA 和 MuJoCo 相关示例的更新频率，以及是否支持更多国产云平台。

7. **james-joobs/awesome-nvidia-physical-ai**
![配图：james-joobs/awesome-nvidia-physical-ai](assets/2026-12-29-ai-news-digest/32-james-joobs-awesome-nvidia-physical-ai.jpg)
   - **来源网站**：GitHub
   - **GitHub Star**：57
   - **原链接**：[james-joobs/awesome-nvidia-physical-ai](https://github.com/james-joobs/awesome-nvidia-physical-ai)
   - **摘要**：这是一份关于 NVIDIA Physical AI 的中英双语指南，汇总机器人、仿真和自动驾驶相关的工具、模型和工作流，涉及 Isaac Lab、Isaac Sim、OpenUSD、合成数据和视觉-语言-动作模型。项目近期仍在更新。对想上手 NVIDIA 物理 AI 工具链的团队来说，它是一份入门索引。
   - **为什么重要**：它帮自动驾驶和机器人团队快速找到 NVIDIA 生态里的可用工具，减少在文档里翻找的时间。
   - **值得继续跟踪**：看指南是否补充 Isaac 系列的新版本和实际项目案例。

8. **zohebzma2-cmyk/autonomous-mower**
![配图：zohebzma2-cmyk/autonomous-mower](assets/2026-12-29-ai-news-digest/33-zohebzma2-cmyk-autonomous-mower.png)
   - **来源网站**：GitHub
   - **GitHub Star**：5
   - **原链接**：[zohebzma2-cmyk/autonomous-mower](https://github.com/zohebzma2-cmyk/autonomous-mower)
   - **摘要**：这是一个把零转向割草机改装成自动驾驶设备的开源项目，包含 RTK GPS、LiDAR、摄像头和端侧 AI，提供硬件、固件、控制软件和参数化 CAD，涉及 ArduPilot、ESP32、Hailo、Pixhawk 和精准农业。对做低速无人车和农业自动化的开发者来说，它是一套完整的改装参考。
   - **为什么重要**：它把自动驾驶技术落到割草和农业这类低速场景，降低了个人和小团队做无人设备的门槛。
   - **值得继续跟踪**：看项目是否公布实际割草精度和续航数据，以及硬件清单的成本。

9. **qixiang-zhang/ai4driving**
![配图：qixiang-zhang/ai4driving](assets/2026-12-29-ai-news-digest/34-qixiang-zhang-ai4driving.png)
   - **来源网站**：GitHub
   - **GitHub Star**：9
   - **原链接**：[Qixiang-Zhang/AI4Driving](https://github.com/Qixiang-Zhang/AI4Driving)
   - **摘要**：这是一个自动驾驶研究笔记与视频合集，用 HTML 组织内容，近期仍在更新。项目规模不大，但把研究笔记和视频放在一起，适合想快速了解自动驾驶研究脉络的读者。对入门者和需要整理技术资料的研究人员来说，它提供了一种轻量的知识组织方式。
   - **为什么重要**：它服务于自动驾驶研究者的资料整理和学习，减少重复检索的时间。
   - **值得继续跟踪**：看笔记是否覆盖 2026 年底的新论文，以及视频内容是否配套可运行的代码。

10. **jithumon10/velora-ai-powered-multi-modal-travel-assistant**
![配图：jithumon10/velora-ai-powered-multi-modal-travel-assistant](assets/2026-12-29-ai-news-digest/35-jithumon10-velora-ai-powered-multi-modal-travel-assistant.png)
   - **来源网站**：GitHub
   - **GitHub Star**：11
   - **原链接**：[JithuMon10/Velora-AI-Powered-Multi-Modal-Travel-Assistant](https://github.com/JithuMon10/Velora-AI-Powered-Multi-Modal-Travel-Assistant)
   - **摘要**：Velora 是一个用 PHP、JavaScript 和 MySQL 开发的出行规划应用，聚焦多模态交通路径的智能规划，结合算法优化和以用户为中心的设计。项目近期仍在更新。对做智能交通和出行服务的开发者来说，它提供了一个可参考的多模态路径规划实现。
   - **为什么重要**：它把多模态交通规划落到了一个可运行的应用里，对出行服务和智能交通团队有参考价值。
   - **值得继续跟踪**：看路径规划算法的实际效果，以及是否接入实时交通数据。

---

## 今日优先阅读排序

1. Claude 桌面端暗藏设备扫描模块，Anthropic 道歉删数据（theverge.com）——今天最该先看的一条，涉及每个 Claude 用户的设备隐私。
2. 微软披露 AI Agent 5 天攻击 25 家金融机构、成本仅 30 美元（Seoul Economic Daily）——攻击成本降到几十美元，防御方必须重新算账。
3. 摩尔线程 256 卡超节点训练性能比 Blackwell NVL72 高 6%（Wccftech）——国产算力少见的带对比对象的训练数据。
4. DeepSeek 研究员称昇腾芯片批量到货、算子 MFU 优化到 95% 以上（BigGo Finance）——国产算力可用性的关键信号。
5. 美团用 5 万张国产卡训练大模型的三年复盘（36氪）——把国产卡的代价摆到台面上。
6. OpenAI 被曝转向“收入优先”、计划卖自研芯片（the-decoder.com）——影响所有 API 客户的定价预期。
7. AI 巨额投入引发偿债担忧，甲骨文与 SpaceX 债务违约保险费率创新高（cnBeta.COM）——算力融资成本的风向标。
8. Kimi K3.1 Pro 杀进全球前四、Agent 第一（36Kr）——国产模型在 Agent 场景的正面竞争。
9. 腾讯混元 Hy4 flash 发布，单任务成本低至旗舰版二十分之一（BigGo Finance）——高频调用场景的账单结构可能变。
10. 论文《Scaling Physical Intelligence through Verifiable Experience》（arXiv）——仿真经验迁移到车端，直击部署成本。
