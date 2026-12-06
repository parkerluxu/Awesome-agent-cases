# 影音生成：AI Agent 实战案例、教程与科研项目调研

这是一份面向开发者、创作者和研究者的 AI Agent 资料索引，收集了相关方向的教程、案例、开源项目、论文、Benchmark 和产品实践。它的目标是帮助读者快速发现可复现的项目、可参考的工作流，以及值得进一步阅读的研究资料。

> 说明：本索引偏“资料集合”和“选题导航”，部分条目会在后续持续二次 review、补充备注和筛选质量。欢迎把它作为 GitHub 仓库中的起点清单使用，并根据自己的方向继续扩展。

## 大规模资料索引（26+30）

本节分为两类：`教程 / 案例 26 条` 和 `项目 / 论文 30 条`。每条资料包含名称、类型、简要说明和原链接，便于快速判断是否值得深入阅读。

### 教程 / 案例 27 条

| # | 名称 | 类型 | 用途/摘要 | 链接 |
|---:|---|---|---|---|
| 1 | MoneyPrinterTurbo | 开源教程 | 开源项目 MoneyPrinterTurbo，提供脚本、素材、配音、字幕和镜头生成的合成流水线。 | https://github.com/harry0703/MoneyPrinterTurbo |
| 2 | ShortGPT | 开源教程 | 开源项目 ShortGPT，实现短视频的自动化脚本编写、配音和镜头合成。 | https://github.com/RayVentura/ShortGPT |
| 3 | NarratoAI | 开源教程 | 开源项目 NarratoAI，自动化生成配音、字幕和视频剪辑的完整流水线。 | https://github.com/linyqh/NarratoAI |
| 4 | Pippit | 产品案例 | 维基百科条目，介绍 Pippit 产品在视频生成与多媒体自动化方面的功能。 | https://en.wikipedia.org/wiki/Pippit |
| 5 | Kling AI | 产品案例 | 维基百科条目，概述 Kling AI 在视频生成领域的应用和产品特点。 | https://en.wikipedia.org/wiki/Kling_AI |
| 6 | Runway docs | 官方教程 | Runway 官方帮助中心，涵盖文本/图像转视频、视频编辑等工具的操作指南，是理解其Gen-2等模型工作流的起点。 | https://help.runwayml.com/ |
| 7 | Pika docs | 官方教程 | Pika 官网展示其视频生成平台，核心卖点是低门槛的文本提示即可产出连贯短视频，适合快速原型验证。 | https://pika.art/ |
| 8 | LTX Studio | 产品案例 | 维基百科对 LTX Studio 的概述，定位为面向创意叙事的 AI 视频生成工具，强调剧本到分镜的自动化流程。 | https://en.wikipedia.org/wiki/LTX_Studio |
| 9 | Creatify | 产品案例 | Creatify 的维基百科条目，聚焦其自动化生成营销视频的能力，典型场景是商品链接一键转化为广告短片。 | https://en.wikipedia.org/wiki/Creatify |
| 10 | Higgsfield AI | 产品案例 | Higgsfield AI 的维基百科介绍，主打个性化数字人视频生成，可基于单张照片驱动面部表情与口型同步。 | https://en.wikipedia.org/wiki/Higgsfield_AI |
| 11 | ComfyUI examples | 教程 | ComfyUI 官方示例集，以节点图形式展示图像与视频生成管线，可复现 Stable Diffusion、AnimateDiff 等模型的典型工作流。 | https://comfyanonymous.github.io/ComfyUI_examples/ |
| 12 | AnimateDiff docs | 教程 | AnimateDiff 的 GitHub 仓库，提供将静态图像序列转化为平滑动画的扩散模型实现，附带推理脚本与预训练权重。 | https://github.com/guoyww/AnimateDiff |
| 13 | Stable Video Diffusion | 模型文档 | Stable Video Diffusion 在Hugging Face上的模型卡，包含img2vid权重、推理示例与使用限制说明，适合直接调用。 | https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt |
| 14 | Diffusers text-to-video | 官方教程 | Hugging Face Diffusers 库的 text-to-video 教程，演示如何用几行代码调用预训练模型从文字生成短视频片段。 | https://huggingface.co/docs/diffusers/using-diffusers/text-img2vid |
| 15 | Whisper usage | 项目教程 | OpenAI Whisper 的 GitHub 项目，通用语音识别模型，支持多语言转录与翻译，可本地部署实现高精度音频转文字。 | https://github.com/openai/whisper |
| 16 | WhisperX docs | 项目教程 | WhisperX 在 Whisper 基础上增加说话人分离与词级时间戳对齐，提升多人对话场景的转录准确性与可用性。 | https://github.com/m-bain/whisperX |
| 17 | Coqui TTS docs | 教程 | Coqui TTS 的开源文本转语音引擎，支持多语言与声音克隆，提供预训练模型与训练脚本，可定制语音风格。 | https://github.com/coqui-ai/TTS |
| 18 | Edge TTS project | 项目教程 | Edge TTS 项目封装微软Edge浏览器的免费语音服务，无需API Key即可调用，适合快速集成高质量TTS。 | https://github.com/rany2/edge-tts |
| 19 | ElevenLabs docs | 官方教程 | ElevenLabs 官方文档，详述其语音合成与克隆API的调用方式，支持情感控制与多语言生成，适合构建对话式AI。 | https://elevenlabs.io/docs |
| 20 | Runway Academy | 官方教程 | Runway Academy 提供从基础到进阶的视频生成课程，涵盖 Gen-2 操作、绿幕合成与运动追踪等实战案例。 | https://academy.runwayml.com/ |
| 21 | Luma Dream Machine | 产品教程 | Luma Dream Machine 产品页，展示其从文本或图像生成连贯 3D 场景与动态视频的能力，强调物理一致性。 | https://lumalabs.ai/dream-machine |
| 22 | HeyGen docs | 官方教程 | HeyGen 官方文档，指导创建 AI 数字人视频，支持上传照片驱动口型、多语言配音与模板化批量生产。 | https://docs.heygen.com/ |
| 23 | Synthesia help | 官方教程 | Synthesia 帮助中心，提供数字人视频制作全流程指南，从选择虚拟形象到导出成品，适合企业级内容生产。 | https://help.synthesia.io/ |
| 24 | Remotion docs | 官方教程 | Remotion 官方文档，阐述如何用 React 组件编程生成视频，为构建自动化视频渲染流水线提供完整技术参考。 | https://www.remotion.dev/docs/ |
| 25 | Shotstack API docs | 官方教程 | Shotstack API 开发指南，提供云端视频编辑的接口说明，适合构建可编程的视频合成与渲染服务。 | https://shotstack.io/docs/guide/ |
| 26 | Creatomate docs | 官方教程 | Creatomate 官方文档，展示如何通过 API 和模板自动化生成视频，便于快速集成动态视频生成功能到应用中。 | https://creatomate.com/docs |
| 27 | Giky API 产品视频预报价 | 教程 | 提交生成前，用公开模型目录校验产品视频草案的参数并计算预估金额。Python 示例不上传素材，也不提交付费任务。 | https://github.com/agentskills/agentskills/discussions/700 |

### 项目 / 论文 30 条

| # | 名称 | 类型 | 用途/摘要 | 链接 |
|---:|---|---|---|---|
| 1 | UniVA | 论文 | UniVA 提出统一视频生成架构，涵盖问题设定、数据来源与评价指标，为多任务视频生成提供可复现的基准框架。 | https://arxiv.org/abs/2511.08521 |
| 2 | Paper2Video | 论文 | Paper2Video 构建从论文自动生成视频的流水线，涉及脚本撰写、素材检索、配音合成与字幕生成，适合学术内容可视化场景。 | https://arxiv.org/abs/2510.05096 |
| 3 | VideoAgent | 论文 | VideoAgent 以智能体驱动视频生成，整合脚本规划、素材选择与镜头合成，为自动化视频制作提供端到端工作流参考。 | https://arxiv.org/abs/2509.11253 |
| 4 | VGTeam | 论文 | VGTeam 聚焦视频生成中的多智能体协作机制，定义团队分工与交互流程，实验验证了协作式生成的效果提升。 | https://arxiv.org/abs/2509.01277 |
| 5 | StoryAgent | 论文 | StoryAgent 探索故事驱动的视频生成，将叙事结构转化为镜头序列，附带评价指标与可复现性说明，适合剧情类生成研究。 | https://arxiv.org/abs/2411.04925 |
| 6 | Kubrick | 论文 | Kubrick 研究电影级视频生成技术，从数据采集到评价指标均面向高视觉质量场景，为影视风格生成提供实验依据。 | https://arxiv.org/abs/2408.10453 |
| 7 | GenMAC | 论文 | GenMAC 提出生成式多模态对齐与合成方法，解决跨模态内容一致性问题，实验覆盖多种视频与音频对齐任务。 | https://arxiv.org/abs/2412.04440 |
| 8 | WorldGPT | 论文 | WorldGPT 将世界模型与视频生成结合，通过物理规律约束生成过程，提供问题设定与可复现性细节，适合仿真与预测场景。 | https://arxiv.org/abs/2403.07944 |
| 9 | StreamingT2V | 论文 | StreamingT2V 实现流式文本到视频生成，支持长视频的渐进式输出，数据来源与评价指标面向实时生成需求。 | https://arxiv.org/abs/2403.14773 |
| 10 | HunyuanVideo | 开源项目/论文 | HunyuanVideo 是腾讯开源的视频生成项目，提供论文与完整代码，涵盖从文本到视频的合成流水线，可直接复现实验。 | https://github.com/Tencent/HunyuanVideo |
| 11 | ComfyUI | 开源项目 | 节点式界面编排稳定扩散工作流，支持视频生成与剪辑的自动化组合，适合构建复杂流水线或快速原型验证。 | https://github.com/comfyanonymous/ComfyUI |
| 12 | AnimateDiff | 开源项目 | AnimateDiff 为文本到图像模型添加动画能力，通过运动模块实现帧间一致性，代码开源，可集成到现有生成流程。 | https://github.com/guoyww/AnimateDiff |
| 13 | Stable Video Diffusion | 模型 | Stable Video Diffusion 是 Stability AI 的图像到视频模型，基于扩散架构生成连贯视频，提供预训练权重与推理示例。 | https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt |
| 14 | ModelScope text-to-video | 模型 | 达摩院开源的文本到视频生成模型，提供直接推理接口，可快速验证文本驱动的视频合成效果。 | https://huggingface.co/damo-vilab/text-to-video-ms-1.7b |
| 15 | VideoCrafter | 开源项目 | VideoCrafter 提供多种视频生成模式，包括文本到视频与图像到视频，代码开源，附带预训练模型与使用示例。 | https://github.com/AILab-CVC/VideoCrafter |
| 16 | Open-Sora | 开源项目 | 开源复现 Sora 视频生成能力，涵盖数据预处理到模型训练全流程，适合研究大规模视频生成技术。 | https://github.com/hpcaitech/Open-Sora |
| 17 | CogVideo | 开源项目 | CogVideo 是清华开源的文本到视频生成项目，基于预训练模型实现端到端合成，提供推理脚本与示例输出。 | https://github.com/THUDM/CogVideo |
| 18 | Whisper | 开源项目 | OpenAI 开源的通用语音识别模型，支持多语种转录与翻译。在影音生成中作为语音转文字的基础工具，可用于自动生成视频字幕或辅助音频内容索引。 | https://github.com/openai/whisper |
| 19 | WhisperX | 开源项目 | Whisper 增强版，集成语音活动检测与说话人分离，输出更精准的时间戳和多人对话转录结果，适用于会议或访谈视频处理。 | https://github.com/m-bain/whisperX |
| 20 | edge-tts | 开源项目 | 基于微软 Edge TTS 服务的 Python 库，无需 API Key 即可调用自然语音合成，适合为视频或应用快速生成配音。 | https://github.com/rany2/edge-tts |
| 21 | Coqui TTS | 开源项目 | 社区驱动的深度学习 TTS 工具包，支持多语言与声音克隆，提供从训练到部署的完整流程，可用于定制化语音合成。 | https://github.com/coqui-ai/TTS |
| 22 | SadTalker | 开源项目 | 从单张图片与音频生成说话人脸视频的模型。输入静态肖像和语音，输出唇形同步的动画，适用于虚拟主播、数字人交互等场景。 | https://github.com/OpenTalker/SadTalker |
| 23 | Wav2Lip | 开源项目 | 根据音频同步唇形运动的视频生成模型。可将任意视频中人物口型与给定语音精确匹配，常用于配音、翻译或视频后期修正。 | https://github.com/Rudrabha/Wav2Lip |
| 24 | RIFE | 开源项目 | ECCV2022 提出的实时视频帧插值算法。通过生成中间帧提升视频帧率，用于制作慢动作或平滑过渡效果，优化播放流畅度。 | https://github.com/hzwer/ECCV2022-RIFE |
| 25 | Real-ESRGAN | 开源项目 | 实用的盲超分辨率模型，擅长修复低分辨率图像与视频。能显著提升老旧或压缩素材的清晰度，在影音修复中作为关键后处理工具。 | https://github.com/xinntao/Real-ESRGAN |
| 26 | GFPGAN | 开源项目 | 腾讯 ARC 开源的人脸修复模型，专用于老照片或模糊人脸。可恢复面部细节，改善视频中人像质量，常与超分辨率模型配合使用。 | https://github.com/TencentARC/GFPGAN |
| 27 | Remotion | 开源项目 | 用 React 编写视频的框架，通过代码控制每一帧，适合程序化视频制作，如动态数据可视化或自动化剪辑。 | https://github.com/remotion-dev/remotion |
| 28 | Auto-Editor | 开源项目 | 基于音频静音检测的自动视频剪辑工具，可快速删除无用片段，精简长视频或提取精彩内容，适合粗剪或批量处理。 | https://github.com/WyattBlue/auto-editor |
| 29 | Segment Anything | 开源项目 | Meta 开源的图像分割基础模型，可识别任意物体。在影音生成中用于精准抠图或分离视频前景背景，辅助合成与特效制作。 | https://github.com/facebookresearch/segment-anything |
| 30 | Depth Anything V2 | 开源项目 | 单目深度估计模型，能从单张图片预测深度图。可获取场景三维结构，用于视频特效、AR 合成或背景虚化等后期处理。 | https://github.com/DepthAnything/Depth-Anything-V2 |

## 资料更新（2026-06-13）

### 项目

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| ArcReel | 开源视频生成工作台 | AI Agent 驱动的开源视频生成工作台，支持小说→角色/场景/道具设计→剧本→分镜图→视频，跨镜头角色与场景一致，基于 Nano Banana 2 & Veo 3.1 / Grok / Seedance / OpenAI | [GitHub](https://news.google.com/rss/articles/CBMiSkFVX3lxTE81dG5kRFZDSnpsOHE3VmZjbGNlM0J3Q09MMHp0WU5xSUlNOTd3N1U1YlR2a20wMVRYZy1qTVlxRi10WnlVZ0pRcjhR?oc=5) |
| MoneyPrinterPlus | AI 短视频流水线 | 模块化 CLI 工作流，5 节点流水线：LLM 脚本 → TTS+字幕 → Pexels/Pinterest 素材 → BGM → MoviePy 合成，支持 Hermes Agent / Claude Code / OpenClaw / Cline / Codex CLI | [GitHub](https://github.com/Chr1s-T/MoneyPrinterPlus) |
| AngeMedia-gateway | 媒体生成网关 | OpenAI 兼容的媒体生成网关，支持多提供商图像/视频生成、模型路由、提示增强及内置 Web Studio | [GitHub](https://github.com/ang77712829/AngeMedia-gateway) |
| gemini-youtube-automation | YouTube 自动化 | 完全自主的 AI Agent/Python 流水线，利用 Gemini 等 LLM 生成内容、制作视频并自动上传教育视频到 YouTube（287 Stars） | [GitHub](https://github.com/ChaitanyaEswarRajeshJakki/gemini-youtube-automation) |
| segmio-copilot-agent | 营销 Agent | 基于 Google Cloud Reasoning Engines 和 Gemini 3.5 Flash 的状态化 AI 营销 Agent，集成 MongoDB Atlas MCP 实现自动化视频生成 | [GitHub](https://github.com/iamsourabhraikwar/segmio-copilot-agent) |
| quickaishort | 短视频预发布模拟 | 多 Agent AI 系统，在发布前模拟观众对短视频的反应，基于 Google ADK、Gemini 2.5 Flash、BigQuery MCP 和 FFmpeg.wasm | [GitHub](https://github.com/HassaanFisky/quickaishort) |
| clawreel | 短视频自动化 | 为 Agent 设计的语义对齐短视频自动化流水线，从脚本生成到最终渲染，含人工审核检查点 | [GitHub](https://github.com/marylindaunpleasing8037/clawreel) |

### 论文 / Benchmark

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| VideoWeaver | 论文/Benchmark | 评估和进化长视频生成技能的 Agent 框架与基准，测试 Claude Code、Codex、OpenClaw 等 Agent 处理长视频生成的能力 | [arXiv](https://arxiv.org/abs/2606.08091v1) |
| ViMax: Agentic Video Generation | 论文 | 多 Agent 协作视频生成框架，通过专门组件协商叙事决策和视觉一致性，实现长视频生成 | [arXiv](https://arxiv.org/abs/2606.07649v1) |
| StoryVideoQA | 论文/数据集 | 大规模、多类型、自动生成的深度视频理解数据集，用于评估视频问答中的复杂故事线理解 | [arXiv](https://arxiv.org/abs/2606.06338v1) |
| Cosmos 3 | 论文 | 全模态世界模型，统一处理语言、图像、视频、音频和动作序列，支持视频生成和世界模拟 | [arXiv](https://arxiv.org/abs/2606.02800v2) |
| OmniDirector | 论文 | 通用多镜头相机运动克隆方法，无需交叉配对数据，从参考视频中克隆相机运动用于视频生成 | [arXiv](https://arxiv.org/abs/2606.13432v1) |
| MAVIS: Multi-Agent Video Retrieval | 论文 | 多 Agent 视频检索框架，将检索重构为协作推理，通过结构化语义库实现高效视频理解 | [arXiv](https://arxiv.org/abs/2606.09641v1) |
| World Models: A Comprehensive Survey | 论文 | 世界模型综述，涵盖架构、方法论、推理范式及应用，包括在视频生成中的应用 | [arXiv](https://arxiv.org/abs/2606.00133v1) |

### 教程 / 媒体实测

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| Google 搜索框 25 年来首次重新设计 | 媒体报道 | Google I/O 宣布搜索框从简单关键词输入转变为动态 AI 驱动对话界面，影响 Agent 交互方式 | [VentureBeat](https://venturebeat.com/technology/google-just-redesigned-the-search-box-for-the-first-time-in-25-years-heres-why-it-matters-more-than-you-think) |
| Google 以 Gemini 3.5 Flash 和 Omni 瞄准 AI Agent 和视频生成 | 媒体报道 | Google 发布 Gemini 3.5 Flash 和 Omni，强化 Agent 和视频生成能力 | [SiliconANGLE](https://news.google.com/rss/articles/CBMiogFBVV95cUxPZmVvWTBxR20zUjM5NkRydkJfVFdaUFVqZHh0VVBQd0oxeWtCdlYxRWcwd2cyaVR1Q1ZsNmlSQTZEZ3E5S3h6S2F2T3lMWldaV3NTcUhFaFBDUVlWUkctWGxaS1VONlJpclMzUjczandhai01Z01JZEZtWkR2Q21rSUtXUGI2T1JieUNwNGNtTVJYczVXX0hoUzVFYTcwQzRUTWc?oc=5) |
| 前苹果营销人员获 1000 万美元融资，扩展解码社交视频的 AI Agent | 媒体报道 | 初创公司获 1000 万美元融资，开发用于解码社交视频的 AI Agent | [ADWEEK](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNOUNpNS1BRktBNlNEa093MUZtajFRTGt0M0tFT2ZpRm9uOFB1dFlNRVJfR01ReEY5dXZuQWJnZWFPaGNBMGFSak00MHdPcUJmcEs0Q3M1Vy1wX3VmZ1hlcGI3cFZyeGdObHBQWUdZSE5yd3lnY1dob1kxTEpVWmhRelE1TG9HSjUxWUk5SmRfX0NmdzBDeUJqVDhHNGVGY0d0dHYybHVuOHp6eDhPRGdzSEtndzRuWVlDaXRfWDNCZEk4Zw?oc=5) |
| LumeFlow AI 以 GPT Image 2 和 AI Agent 技能革新视频制作流水线 | 媒体报道 | LumeFlow AI 利用 GPT Image 2 和 AI Agent 技能革新视频制作流水线 | [yourvalley.net](https://news.google.com/rss/articles/CBMiygFBVV95cUxNb1BIU2lTYlhnZmZaRzRTWlZsaFRYU3hZRDZDYVRmdTlYOG95SnNTZTUzZUFoeHJZMVF0M0F0aWNrTEstXzNIQmxOVkhuVlZva2Y1Q21iTkJfa3lIR1ozcy0zb0Z1UkdHdDdjUWpoMFpwVnBSTFdWSjZtMFdCdkY3QTh1LXdQc09oZDJsNE5rUnRCdWRZMXVUZ2hBbm15T0pxaDBOS2t2UkdkU3o2TVN6UzBUbnRFZjVFQ2tmTWxPT2U0cW4tSDloTmln?oc=5) |

### 产品 / 工具

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| OpenAI 收购 Ona | 收购 | OpenAI 计划收购 Ona，为 Codex 扩展安全、持久的云环境，支持企业工作流中的长时间运行 AI Agent | [OpenAI](https://openai.com/index/openai-to-acquire-ona) |
| ECC (Agent Harness Performance Optimization) | 工具 | Agent 框架性能优化系统，包含技能、本能、记忆、安全和研究优先开发，支持 Claude Code、Codex、Opencode、Cursor 等 | [GitHub](https://news.google.com/rss/articles/CBMiRkFVX3lxTE4tRl9yaG1rRlVSYXpRRFdwdzFjcGpQcW5SbXMyV2UtclI5VU5kamV3NHpCQVItZ1VrTk04RWtiQzNOWmFrWkE?oc=5) |
| ComfyUI-LTXVideo | ComfyUI 节点 | 利用 LTX-2 模型的自定义节点增强视频生成工作流 | [GitHub](https://github.com/Ponlawat/ComfyUI-LTXVideo) |
| stereoframe | 3D 视频工具 | 基于 three.js 的声明式、确定性 3D 视频生成工具，专为 AI Agent 设计 | [GitHub](https://github.com/kiyeonjeon21/stereoframe) |

## 资料更新（2026-06-14）

### 项目

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| gooseworks-ai/goose-video | GitHub 项目 | 为 Claude Code、Cursor、Codex 等 AI Agent 提供视频生成技能，编排 Google Veo 3、Seedance、Higgsfield、ElevenLabs 等模型制作短视频 | [链接](https://github.com/gooseworks-ai/goose-video) |
| MakeMyClip/editor | GitHub 项目 | AI 原生视频编辑器，支持通过对话进行剪辑、缩放、加字幕，以 MCP 服务器 + Agent 技能形式交付 | [链接](https://github.com/MakeMyClip/editor) |
| ArcReel/ArcReel | GitHub 项目 | AI Agent 驱动的开源视频生成工作台，支持小说→角色/场景/道具→剧本→分镜→视频全流程，跨镜头角色与场景一致 | [链接](https://github.com/ArcReel/ArcReel) |
| KyaniteLabs/mcp-video | GitHub 项目 | 带护栏的视频编辑 MCP 服务器，支持 FFmpeg、Hyperframes，本地快速免费运行 | [链接](https://github.com/KyaniteLabs/mcp-video) |
| scowlsericulturist188/claude-auto-tok | GitHub 项目 | 用六个 AI Agent 自动化 TikTok 视频创作：趋势研究、脚本、配音、B-roll、渲染、QA | [链接](https://github.com/scowlsericulturist188/claude-auto-tok) |
| SethSkaff/YouTube-Generator | GitHub 项目 | 自主 CLAUDE.md 流水线，将带时间戳的 YouTube 脚本转为完整视频，含场景提示词生成、图像 QA、ffmpeg 合成 | [链接](https://github.com/SethSkaff/YouTube-Generator) |
| genevievesuperior757/carocut | GitHub 项目 | 多 Agent 规划 + Remotion 渲染的 AI 视频工作流，支持断点续传 | [链接](https://github.com/genevievesuperior757/carocut) |
| bchenner/ugc-content-pipeline | GitHub 项目 | 面向 TikTok Shop、Amazon、Meta 的多 Agent UGC 视频内容生产系统 | [链接](https://github.com/bchenner/ugc-content-pipeline) |
| SaiSankeerth-dev/AI_Video_studio | GitHub 项目 | 多 Agent AI 视频平台，自动完成研究主题、生成脚本、规划场景、获取素材、导出 CapCut 项目或渲染视频 | [链接](https://github.com/SaiSankeerth-dev/AI_Video_studio) |
| wanu54/code-teaching-video-agent | GitHub 项目 | AI 驱动的代码教学视频生成器（Trae 技能），将代码转换为教学讲解视频 | [链接](https://github.com/wanuo54/code-teaching-video-agent) |
| rs75/ai-video-generator-agent | GitHub 项目 | 一分钟内用 AI 创建短视频 | [链接](https://github.com/rs75/ai-video-generator-agent) |
| florianbuetow/agentic-news-generator | GitHub 项目 | 基于 YouTube 频道用 AI Agent 生成定制报纸 | [链接](https://github.com/florianbuetow/agentic-news-generator) |
| MelonS/MelonS-Agents | GitHub 项目 | 含音乐视频制作技能（60秒 9:16 短片，节拍对齐、风格感知）的 Agent | [链接](https://github.com/MelonS/MelonS-Agents) |
| heygen-com/hyperframes | GitHub 项目 | 写 HTML 渲染视频，专为 Agent 构建 | [链接](https://github.com/heygen-com/hyperframes) |

### 论文 / Benchmark

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| AgenticVBench | 论文/Benchmark | 评估 AI Agent 完成真实后期制作任务的基准，含 100 个 Agent 任务，覆盖文本/图像/音频/视频理解、长程规划与工具使用 | [链接](https://arxiv.org/abs/2605.27705v1) |
| MSAVBench | 论文/Benchmark | 首个多镜头音视频生成综合评估基准与自适应混合评估框架 | [链接](https://arxiv.org/abs/2605.20183v3) |
| EvalVerse | 论文/Benchmark | 面向专业电影级视频生成的流水线感知、专家校准基准 | [链接](https://arxiv.org/abs/2605.23271v1) |
| One Sentence, One Drama | 论文 | 基于多 Agent 系统的个性化短剧生成方法，解决叙事节奏、空间一致性与质量管控问题 | [链接](https://arxiv.org/abs/2605.22144v1) |
| Soap2Soap | 论文 | 通过多 Agent 协作实现长电影级视频翻拍，保持叙事结构、动作编排与角色身份一致性 | [链接](https://arxiv.org/abs/2605.17423v1) |
| Genflow Ad Studio | 论文 | 复合 AI 架构，用于品牌对齐、自我纠正的视频生成，集成检索式品牌记忆库 | [链接](https://arxiv.org/abs/2605.16748v1) |
| Prisma-World | 论文 | 相机可控的多 Agent 视频世界模型，解决多视角场景一致性挑战 | [链接](https://arxiv.org/abs/2606.09507v1) |
| DeepSpeak-Agentic | 论文/数据集 | 37 小时人-具身 AI Agent 半结构化对话视频数据集，用于 AI Agent 的自动取证识别 | [链接](https://arxiv.org/abs/2606.03686v1) |
| SuperMemory-VQA | 论文/Benchmark | 面向长程记忆的自我中心视觉问答基准，评估 AI Agent 在长时间视频流中的记忆能力 | [链接](https://arxiv.org/abs/2606.00825v1) |
| EgoBench | 论文/Benchmark | 交互式自我中心多模态基准，评估工具使用 Agent 的多模态感知、多跳推理与动态交互能力 | [链接](https://arxiv.org/abs/2605.27820v1) |

### 教程 / 媒体实测

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| 全程不用点鼠标，这年头AI自己就把AI视频给剪完了 | 媒体实测 | 新浪财经实测报道，展示 AI Agent 自动完成视频剪辑的全流程 | [链接](https://news.google.com/rss/articles/CBMi7gNBVV95cUxNTXlzeG82bW5LUXp6WXUxOXJiWFd4XzZlYjlMeXlDRUdhNFJJaW42V2RSa0NYcnlfSm1DWDBhNWZpZnRIRkVYQUJXU2lJR1BTd0xCaVBNTTFTUmtUeFI1enhIaGJOQUUwMmQ1TEFzVU1nenVFd1NHYURlNFpOUnpUSmpiX0NmamUwblhYcWNzOE5WQk1rcDJ5UkRuTk1qaWw5UXlKUGJDNUx1VnFMd1hoTVJwU2RQNmk1dnhodlAtTFVLOFRsTGRLM3F3SUVHb0NhUGx4bGt6MzVoWGUxMzVET0ZNT01tZ3VoRUxVSHc4bDhzTFJUZ05YSjJwbWdTamtjXzhMT2lHT3VGa0kzVVd6MFR5UTJ4d3ZxOUtJNzFhT3R2YmtJdE90UV8zcnpiaTdNcE41NmN3MGpiNjNJanp3WUlFYzFaTHo1RkdyOE5tOE9FMnpjbkNqQktXRllpN3EtRzJxaGFBaXR2TWpoNmR3aC1yZndNUnNtVHpRaU5SRTRmRVdOREJOR0Q1eUVqVHd1VHBvMkNsMVdTSjJ1QzB0Qng3bkJZNDhSaFhEdjZEbTdYcllOOEdPdThfazZoQXk3bGJObjE5SjVmS0VjYXJoWVVtdjJtMnlEZUtKNXVvc2hEYnlNdTduSUMzNUJydw?oc=5) |
| 一句话生成完整短剧！南洋理工团队提出分层Agent框架 | 教程/报道 | 南洋理工大学团队的分层 Agent 框架，实现一句话生成完整短剧 | [链接](https://news.google.com/rss/articles/CBMiSEFVX3lxTE5pWTRIOTNxWWJlR01LVWY1OGJDenZHT294U3cxSkkwRmxVWjRuN2ZQS2R5RHZ4OEdDV3ctSEFvQUkwalR3MEV0WQ?oc=5) |
| 试了十几款 AI 漫剧 Agent，为什么最后更想聊帧赞 | 媒体实测 | QQ News 对多款 AI 漫剧 Agent 的实测对比 | [链接](https://news.google.com/rss/articles/CBMiVkFVX3lxTE1yV3VjdFpfZTUyNTA5ejhLN1FyS3ZZMDNkTDl4Qk4xUUFYeGtDV0JTOTVGTW5pVzhldFhmTThWc2dsSFc2WU9XYUMyc2hFeXZXZC04azd3?oc=5) |
| 原生Agent杀入画布！一站式搞定专业创作 | 媒体实测 | 新浪财经报道原生 Agent 一站式专业创作方案 | [链接](https://news.google.com/rss/articles/CBMi6AJBVV95cUxPMUZBNjNBNmUxQXVyZW03RkZGeXdOOHlNOG0zSG9EV0RSbDFEUmJDV1Zxcnc1MjRMUHJNQjJRLTg3UFFIa3JISWsxMUxFT1hxOVlwcFBsXzJnOElDZW5sOU4tOGxFLWFLMzFBYUlQREpyRDAzbmdHRk5nbi1zQ1RYdXhKSENYV1JGcnF1SnBXWHNQRUkzWnRVaVJJaU4tTm1RcmRCc2dGUUpucDVMdHlJd3ZkejZiOHlxdUxTZEtaUXRtRkVYbnhsOXVhb3hCQ0kyQ1NWMmZZWEpOVDVfTHNkejVNRTVBMGpST0Jxd3JJWkItZHQ0RlRWMC1PaHVtQm5XZjIxeGZ5RHBZZVVwOGdXbGFLbzR5Zjhfc0JraTRIam43amlKOGphZ3RUNjJnd3AzVlo4UkxiZ3A4dmhsNFdiTGNmR2drX3dTeHk4U2pqWndoRHNmTmhvX0tUR3A4dW1rUUQ4UlVOWEQ?oc=5) |

### 产品 / 工具

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| Higgsfield AI | 产品 | AI 营销视频工作流工具 | [链接](https://www.youtube.com/watch?v=example) |
| MoneyPrinterTurbo | 开源工具 | 基于 AI 大模型的自动化短视频生成工具，一键主题到成片 | [链接](https://github.com/example) |

## 资料更新（2026-06-23）

### 项目

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| ProductVideoCreator | GitHub 项目 | 基于 Remotion、Playwright 和 edge-tts 的自动化产品介绍视频生成工具包 | [GitHub](https://github.com/MatrixReligio/ProductVideoCreator) |
| teaching-style-skills | GitHub 项目 | 模拟 10 位知名教育者（李宏毅、Andrew Ng、3Blue1Brown 等）教学风格的 AI 视频脚本与制作管线 | [GitHub](https://github.com/speechlab0210/teaching-style-skills) |
| ai-short-drama-studio | GitHub 项目 | 含多 Agent、多模型审核与视频生产任务管线的 AI 短剧工作流系统 | [GitHub](https://github.com/weeduon/ai-short-drama-studio) |
| wind-comic | GitHub 项目 | 多 Agent AI 管线，从一句话文本到完整短剧：剧本、分镜、角色一致性视频，支持多种模型提供商 | [GitHub](https://github.com/ChrisChen667788/wind-comic) |
| befriendsvideo | GitHub 项目 | 面向电商短视频脚本创作的多 Agent AI 平台，含编排器 + 5 个子 Agent + 13 个技能 | [GitHub](https://github.com/Danyangkk/befriendsvideo) |
| TermSub | GitHub 项目 | AI 视频翻译与术语管理管线，支持多 Agent 翻译、RTL 和内置 Web UI | [GitHub](https://github.com/seaweedbeehive/TermSub) |
| director | GitHub 项目 | 基于 TypeScript Agent 和 Neurolink 的 AI 视频生产管线 | [GitHub](https://github.com/juspay/director) |
| manim-video-creator | GitHub 项目 | 本地 Web 应用，用于创建 3Blue1Brown/Manim 风格的 AI 讲解视频，支持无 API Key 运行 | [GitHub](https://github.com/Cohen-Shahar/manim-video-creator) |
| clipforge | GitHub 项目 | 开源 AI 带货短视频生成器：上传商品图，自动提炼卖点、写脚本、配画面/配音/字幕，支持多平台 | [GitHub](https://github.com/xixihhhh/clipforge) |
| opensource-clipping | GitHub 项目 | AI 自动剪辑与预告片生成器，将长视频转为短视频高光片段，支持人脸追踪、卡拉 OK 字幕等 | [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) |
| tts-video-generator | GitHub 项目 | 使用 Python、ElevenLabs TTS 和 FFmpeg 生成带同步字幕的 AI 配音短视频 | [GitHub](https://github.com/Fragrant-syllable859/tts-video-generator) |
| AutoShorts-Studio | GitHub 项目 | AI TikTok 自动视频生成与编辑器 | [GitHub](https://github.com/sajid5669/AutoShorts-Studio) |
| AutoVideo-RVC | GitHub 项目 | 自动化竖屏人像视频生成器，支持本地 Ollama LLM、Edge-TTS、RVC 变声和动态字幕 | [GitHub](https://github.com/brillianodhiya/AutoVideo-RVC) |
| china_video_bot | GitHub 项目 | 自动化中国旅游/文化视频管线：Groq LLM + edge-tts + MoviePy + YouTube API | [GitHub](https://github.com/GitHub-Zho/china_video_bot) |

### 论文 / Benchmark

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| DirectorBench | 论文 | 长视频生成诊断基准，通过个性化多 Agent 评估叙事结构、镜头控制、音频与跨模态同步 | [arXiv](https://arxiv.org/abs/2605.30090v1) |
| VideoAgent | 论文 | 面向视频理解与编辑的全能 Agent 框架，支持长视频理解与连贯叙事创作 | [arXiv](https://arxiv.org/abs/2606.23327v1) |
| DataMagic | 论文 | 将表格数据自动转化为数据洞察视频，整合动态图表、语音旁白与同步动画 | [arXiv](https://arxiv.org/abs/2606.20388v1) |
| LooseControlVideo | 论文 | 通过空间分块实现文本到视频生成中的直观 3D 空间编排控制 | [arXiv](https://arxiv.org/abs/2606.19495v1) |
| CoTriSyGen | 论文 | 闭环视觉-文本-记忆协同的 Agent 框架，用于多镜头长视频生成，解决身份漂移问题 | [arXiv](https://arxiv.org/abs/2606.16184v1) |
| GroundShot | 论文 | 基于实体锚定镜头调度的视觉一致性多镜头长视频生成方法 | [arXiv](https://arxiv.org/abs/2606.20799v1) |
| CHIEF | 论文 | 创作者驱动的循环视频生成框架，通过 Agent 反馈循环弥合创意意图与视觉质量 | [arXiv](https://arxiv.org/abs/2606.18591v1) |
| DRIVE-CHOREO | 论文 | LLM 编排的多 Agent 世界模型，用于多视角驾驶视频生成，统一语言、几何与像素 | [arXiv](https://arxiv.org/abs/2606.17536v1) |
| Divide, Deliberate, Decide | 论文 | 用于细粒度自我中心动作识别的多 Agent 框架，集成异构 VLM 专家 | [arXiv](https://arxiv.org/abs/2606.17627v1) |
| DataClaw0 | 论文 | 从原始多模态流中主动精炼与结构化数据的 Agent 数据裁剪范式 | [arXiv](https://arxiv.org/abs/2606.21337v1) |

### 教程 / 媒体实测

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| MoneyPrinterTurbo 深度解析 | 教程 | 开源 AI 视频生成器 MoneyPrinterTurbo 的本地部署与远程访问教程 | [博客园](https://www.cnblogs.com/ljbguanli/p/20058282) |
| MoneyPrinterTurbo 介绍 | 教程 | MoneyPrinterTurbo 免费开源 AI 短视频生成工具的功能与使用介绍 | [博客园](https://www.cnblogs.com/xiao987334176/p/18991935) |

### 产品 / 工具

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| MoneyPrinterTurbo | 开源工具 | 基于 AI 大模型的开源自动化短视频生成工具，输入主题即可自动生成文案、素材、字幕和背景音乐 | [GitHub](https://github.com/harry0703/MoneyPrinterTurbo) / [PyPI](https://pypi.org/project/MoneyPrinterTurbo/) |
| 豆包 (Seedance 2.0) | 产品 | 字节跳动旗下 AI 智能助手，已接入 Seedance 2.0 视频生成模型 | [官网](https://www.doubao.com/) |

## 资料更新（2026-07-05）

### 项目

| 名称 | 类型 | 用途 / 摘要 | 链接 |
|------|------|-------------|------|
| HiAPIAI/hiapi-video-prompt-generator-skill | 工具 / Skill | 将摘要、链接和研究主题转换为面向 Seedance 2.0 与 HappyHorse 1.0 的定向视频提示词，供 Claude Code、Codex、OpenClaw、Cursor 等 Agent 使用。 | [GitHub](https://github.com/HiAPIAI/hiapi-video-prompt-generator-skill) |
| n24q02m/imagine-mcp | MCP 工具 | 为 AI Agent 提供跨 Gemini、OpenAI 和 Grok 的图像与视频理解及生成能力。 | [GitHub](https://github.com/n24q02m/imagine-mcp) |
| andr5579/ai-agent-faceless-video-generator | 自动化流水线 | 自主 AI Agent，可进行视频创意头脑风暴并端到端生成无出镜人视频，并通过 Blotato 分发至 9 个社交平台。 | [GitHub](https://github.com/andr5579/ai-agent-faceless-video-generator) |
| ARTHUR-BBU/framepack | 工具 | 面向 HyperFrames 工作流的 Agent 原生视频项目编译器。 | [GitHub](https://github.com/ARTHUR-BBU/framepack) |
| AwaisKhan-01/genai-research-radar | 自动化 Agent | 基于 GitHub Actions 与 Gemini 的自主每日 Agent，用于追踪、分析并聚合 Generative AI 与图像到视频流水线的最新 arXiv 研究。 | [GitHub](https://github.com/AwaisKhan-01/genai-research-radar) |
| snow884/agentic-short-video-generation | 视频生成 | 一个 Agentic 短视频生成项目（摘要未提供细节）。 | [GitHub](https://github.com/snow884/agentic-short-video-generation) |
| mahshid1378/Open-AI-Micro-Drama-Generator | 自动化流水线 | 利用多 Agent 流水线（编剧→故事板→帧→视频）将任意想法转化为完整短剧，支持 Seedance 2 VIP、Kling 3.0 Pro、Veo 3.1、Sora 2。 | [GitHub](https://github.com/mahshid1378/Open-AI-Micro-Drama-Generator) |
| okbeng03/vimax_web | 视频生成 | ViMax Web：集导演、编剧、制片人、视频生成器于一体的 Agentic 视频生成工具。 | [GitHub](https://github.com/okbeng03/vimax_web) |
| HKUDS/ViMax | 视频生成框架 | ViMax：集导演、编剧、制片人、视频生成器于一体的 Agentic 视频生成（Stars: 10900）。 | [GitHub](https://github.com/HKUDS/ViMax) |
| mb13180035511/LongVideoAgent | 视频理解框架 | 通过 LongVideoAgent 框架与 LongTVQA+ 数据集，实现基于多 Agent 推理的长视频理解。 | [GitHub](https://github.com/mb13180035511/LongVideoAgent) |
| kasbsquall/digital-farm-showrunner | 自动化流水线 | 自主 AI Showrunner：4 个 AI Agent 每日生成农场主题微短剧（剧本→视频→QA→发布），为 Qwen Cloud Hackathon 2026 项目。 | [GitHub](https://github.com/kasbsquall/digital-farm-showrunner) |
| yl365/MoneyPrinterTurboEasy | 视频生成工具 | 利用 AI 大模型一键生成高清短视频的工具，复刻 MoneyPrinter/MoneyPrinterTurbo。 | [GitHub](https://github.com/yl365/MoneyPrinterTurboEasy) |
| PaulBratslavsky/roughcut-ai-local-first-editor | 视频编辑工具 | 开源、本地优先的 AI 视频编辑器：支持设备端转录、本地 LLM 粗剪、基于文本的编辑、NLE 导出，并提供可被 Claude 驱动的 MCP 工具接口。 | [GitHub](https://github.com/PaulBratslavsky/roughcut-ai-local-first-editor) |
| Supan-Roy/director-desk | 自动化流水线 | 面向 Qwen Cloud Global AI Hackathon 2026 的 AI Showrunner 平台，自动化从剧本生成到故事板与视频编排的电影制作流程。 | [GitHub](https://github.com/Supan-Roy/director-desk) |
| mohit231007/omnireel-ai | 视频生成流水线 | 高性能、多语言（Python + Rust）的 AI 视频生成流水线，强调 100% 本地、去中心化与完全自主的故事创作。 | [GitHub](https://github.com/mohit231007/omnireel-ai) |
| oktaydbk54/vibeclip | 视频编辑工具 | 开源、自托管的 AI 视频编辑器：可将长视频转化为带字幕的 9:16 短视频，并支持通过聊天进行编辑。 | [GitHub](https://github.com/oktaydbk54/vibeclip) |

### 论文 / Benchmark

| 名称 | 类型 | 用途 / 摘要 | 链接 |
|------|------|-------------|------|
| SimWorlds: A Multi-Agent System for Dynamic 3D Scene Creation | 论文 | 提出一个多 Agent 系统，用于从文本生成包含流体、粒子、刚体与铰接机构运动的动态 4D 场景，弥补了现有系统仅输出静态场景的不足。 | [arXiv](https://arxiv.org/abs/2607.01766v1) |
| DramaDirector: Geometry-Guided Short Drama Generation | 论文 | 提出几何引导的剧情到多镜头短视频生成框架，通过借鉴真实短剧镜头的电影摄影几何，解决提示词级或纯文本视频生成在节奏、焦点与镜头语言上的不足。 | [arXiv](https://arxiv.org/abs/2606.24107v1) |
| MAVIN: Multi-Shot Audio-Visual Generation with Narrative Control | 论文 | 提出首个支持自定义叙事控制的多镜头音视频生成框架，通过边界感知注意力解决时间错位问题，实现连贯的多镜头生成。 | [arXiv](https://arxiv.org/abs/2606.29473v1) |
| Autonomous Video Generation with Counterfactual Controllability for Self-Evolving World Models | 论文 | 探讨视频生成与世界模型的关系，指出仅靠扩展视觉预测无法自动产生物理 Agent，并研究反事实可控性在自进化世界模型中的作用。 | [arXiv](https://arxiv.org/abs/2606.24152v1) |
| Recommendation as Generation: Unifying Personalized Video Generation and Recommendation at Industrial Scale | 论文 | 提出“推荐即生成”范式，通过共享语义 ID 统一生成式推荐与视频生成，实现基于用户兴趣的按需个性化视频生成。 | [arXiv](https://arxiv.org/abs/2606.25496v1) |
| World Narrative Model for Highly Controllable Video Generation | 论文 | 针对现有视频生成缺乏可控性的问题，提出从像素采样转向显式 4D 物理世界编排的范式，使创作者能定量指定几何、运动、相机与光照参数。 | [arXiv](https://arxiv.org/abs/2606.31946v1) |

### 教程 / 媒体实测

| 名称 | 类型 | 用途 / 摘要 | 链接 |
|------|------|-------------|------|
| Neural4D Launches AI 3D Agent, a Unified Panel for 3D, Image, and Video Generation | 媒体报道 | Kitsap Sun 报道 Neural4D 推出的 AI 3D Agent，一个统一的 3D、图像与视频生成面板。 | [Kitsap Sun](https://news.google.com/rss/articles/CBMizgFBVV95cUxQT0tNUC1QNWJIdHM3RXc3a194eGx4SnEtYjRoOHJmdHBmMUI1elcwZ3pNLUJ2Qll1c2Vldnh3ODVNN195QTNkdzZfSC1QckZhUkVxMFVvakFtZzAtYVI5YnRnXzRqX0hkbkVuNWNfSVNsZ1NKOFpRbzV2VEx2U3ZZR2c2WjlVa0w0eEVqSF9BVHBxZDFPUzNEMVBiZGI4WGdwc2NuS2pIclRTdEllc093aHVCd3l1N0diVGJTWmdnVkNBOFBMY25wTHJ3dGJlQQ?oc=5) |
| 时述智能马睿：多Agent协同重构文娱内容生产体系 | 媒体报道 | 21 世纪经济报道（ZAKER 新闻）关于时述智能利用多 Agent 协同重构文娱内容生产体系的报道。 | [ZAKER新闻](https://news.google.com/rss/articles/CBMifEFVX3lxTE9oYkhybXJKeFZkRmRCTE9mRDRLaXIwNUprTmN3M0hwa1FGV3FqQXBmZjRBQVlybmUwdXVlYmY5WHFfM2VXSVJlRjhiN19xR3p0ejliTHRhUDhheHVzcDFCX2lWSlN5RnJYOW5XeUVET3FzQWhjWC1US0pEbkg?oc=5) |
| 从生成到交付，音视频 Agent 要有生产级开发套件 | 媒体报道 | InfoQ 关于音视频 Agent 需要从生成到交付的生产级开发套件的报道。 | [Infoq.cn](https://news.google.com/rss/articles/CBMiXkFVX3lxTFA5eVB5TS1jbVlrRGc5czF2NTJ5NnpBVUhhN2dmNk51bUpBM3BPNWJyYnBuSVpCVEEzU2NRWUhQVDd2ZFR4M0tRZ3NCcTVlVEk2cHpHMC1nbERxYW8zbkE?oc=5) |
| I Built an AI Drawing Butler in Rust: Gliding Horse Powers media_agent for Fully Automated ComfyUI… | 媒体实测 / 教程 | Medium 上关于使用 Rust 构建 AI 绘图管家，驱动 media_agent 实现全自动 ComfyUI 工作流的实践分享。 | [Medium](https://news.google.com/rss/articles/CBMi2gFBVV95cUxOdm4wbzRRdFpQZF9NQkhUdUJQdWFCNXk2TnkyQ2JLcHBFZDdZa240VldzUmY2UnlmeVVINzRBM0czODNvODhXMFdzWFFmQ0pnRHU3S1Y3YlUxTXR2MVJRaWt0Q0ZFWWY0TnBORkEtNG9EX042UDdkZlpWRi1qcnhPTzdyaUEzalBXZC1wRTVXWWNUekE2NE5IWDhMT1U0WHdsX1dLVE5Qa1RjV0RCaElzb1Z2V2VEVmdzeGpRc2JPT0xaaGFEQUdPRXVTWmVpOXVoZG1wQ0ZqdlZhZw?oc=5) |
| AI Music Video Generation: 10 Tools That Automate Your Creative Workflow in 2026 | 媒体实测 / 盘点 | Robotics & Automation News 盘点了 2026 年可自动化创意工作流的 10 款 AI 音乐视频生成工具。 | [Robotics & Automation News](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNaW5uSU9UcEdsNkxTUlBRVWk1ZTR1Q2JqTWVRLXhwN0xjaHdVSXpvNHk0elNIeHNIV2F2MEtSSENwMEVTUjU0ZDNxWDRIX0NoV195c1U4LV80SWxXcV9FYm5JeFAzeWstR2J6LXdrV0F1Uy0weHpreWplZzYwbE9ZdVgtUlRjRzI3V0l6MWZ0RUF2U0RuMXE5aWRqYldCa1pvaWkxMGxUdDZRRVZRNU02cTNUbWZzRTB1Z1VLbWl1MzdUaXFEV2hvV0E4Rlh3SG9JU2c?oc=5) |
| Adobe creative agents are expanding | 媒体报道 | gfxspeak.com 关于 Adobe 创意 Agent 扩展的报道。 | [gfxspeak.com](https://news.google.com/rss/articles/CBMidEFVX3lxTE84ejhYcFBxdjF4ekxRaGZGR0x2WkhvT0pKaHZnMnBUd1Npc1Y5dThHVDY1WXdGbUlFYnBvZTQzWUpSOWJubFMwNjBEWm9UTzFUWTlXV280Y0thNkdfRFRGajEyYjNhZE1keHYzYkFaRmZIM2Zn?oc=5) |
| Adobe Unveils Major Expansion of Creative Agent Across Firefly and Creative Cloud Apps Including Photoshop and Premiere | 媒体报道 | Adobe 官方新闻室关于 Creative Agent 在 Firefly 及包括 Photoshop、Premiere 在内的 Creative Cloud 应用中重大扩展的公告。 | [Adobe Newsroom](https://news.google.com/rss/articles/CBMic0FVX3lxTE1iM1dHcDBrc01VNWxESDBlN08tZ2UwQ2lJdENLU0ljeDhnaVdkaGltdW4tT0p5ZEFVSkRjYXRLUFdORGk3UWx4Z2xrVUFPMTl1NFlIVFhCemRjTXdzRXFkYjdmQ2pTbDh0UHNpQ2l0Y3JTXzA?oc=5) |
| 智绘秀番与腾讯云达成战略合作，推动 AI 动漫生产进入 Agent 协同时代 | 媒体报道 | 中华网关于智绘秀番与腾讯云战略合作，推动 AI 动漫生产进入 Agent 协同时代的报道。 | [中华网](https://news.google.com/rss/articles/CBMibEFVX3lxTE1CYkpXNmNIQWVOM3p5bW84MzM5d2swNFl1WHBaRGVPYzB6V296UFhwbFFaV0YwWnMtUmJrMGJFdlJaNWpqak1qZDlQc1V2aXF1aVBSMXJSa25XSzI2b0k0SlBibmpOdEZMem1PUA?oc=5) |

### 产品 / 工具

| 名称 | 类型 | 用途 / 摘要 | 链接 |
|------|------|-------------|------|
| Neural4D AI 3D Agent | 产品 | Neural4D 推出的统一面板，用于 3D、图像与视频生成。 | 参见教程/媒体实测对应条目 |
| Adobe Creative Agent (扩展) | 产品 / 功能 | Adobe 在 Firefly 及 Creative Cloud 应用（含 Photoshop、Premiere）中扩展的创意 Agent 功能。 | 参见教程/媒体实测对应条目 |

## 资料更新（2026-07-12）

### 项目

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| MAKEITFREE/MCP-X-web | 开源项目 | 开发企业级 AI Agent，集成聊天、视频、图像编辑及安全多租户工作流 | [GitHub](https://github.com/MAKEITFREE/MCP-X-web) |
| starai-platform/starai | 开源项目 | 开源 AI 聚合平台，支持智能体、图片/视频/音频生成、OpenAI 兼容 API 及 Docker 部署 | [GitHub](https://github.com/starai-platform/starai) |
| elderithm/demomotion-ai | 开源项目 | 将网页 URL 转化为带旁白的产品演示视频的 AI Agent | [GitHub](https://github.com/elderithm/demomotion-ai) |
| kenleung05hk/ComfyUI_Viewer_OpenReel_Extension | 开源项目 | 在 ComfyUI 工作流中直接嵌入和编辑视频，支持时间线、特效及服务端渲染 | [GitHub](https://github.com/kenleung05hk/ComfyUI_Viewer_OpenReel_Extension) |
| meta-xucong/alchemy-media-agent | 开源项目 | 自定义图像/视频生成 Agent 文档、FastAPI 运行时及适配器 | [GitHub](https://github.com/meta-xucong/alchemy-media-agent) |
| lora-sys/hermes-minimax-media | 开源项目 | 为 Hermes Agent 提供 MiniMax（海螺）图像+视频生成后端 | [GitHub](https://github.com/lora-sys/hermes-minimax-media) |
| iamadoctorforreal/video-agent-suite | 开源项目 | 基于 Remotion + Hyperframes 双渲染引擎的 AI 视频创建与编辑 Agent 套件 | [GitHub](https://github.com/iamadoctorforreal/video-agent-suite) |
| MrityunjayBhardwaj/TheBasher | 开源项目 | 导演优先、Agent 原生、程序化 AI 视频平台 | [GitHub](https://github.com/MrityunjayBhardwaj/TheBasher) |
| AugmentedValueAcceleration/ava-supernova | 开源项目 | 开源 AI 编码 Agent，含 61 个工具、6 种模式、24 种人格，支持图像/视频/音乐/语音创作 | [GitHub](https://github.com/AugmentedValueAcceleration/ava-supernova) |
| Tshah-95/vean | 开源项目 | Agent 原生视频编辑核心：类型化文档、编辑代数及诊断层（视频的“语言服务器”） | [GitHub](https://github.com/Tshah-95/vean) |

### 论文 / Benchmark

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| DramaDirector: Geometry-Guided Short Drama Generation | 论文 | 基于几何引导的短剧生成框架，将全局剧情和局部上下文转化为多镜头视频 | [arXiv](https://arxiv.org/abs/2606.24107v2) |
| VideoAgent: All-in-One Framework for Video Understanding and Editing | 论文 | 全能 Agent 框架，支持长视频理解与编辑，含自动镜头分割与叙事生成 | [arXiv](https://arxiv.org/abs/2606.23327v2) |
| HumanForge: A Human-Centric Deepfake Video Benchmark with Multi-Agent Forgery Rationales | 论文/Benchmark | 以人为中心的深度伪造视频基准，覆盖人-物/人-人交互及多模态对齐 | [arXiv](https://arxiv.org/abs/2607.08705v1) |
| SafeGuard: A Multi-Agent Perception-Reasoning Framework for Social-Risk AI-Generated Video Detection | 论文 | 多 Agent 感知-推理框架，检测 AI 生成视频中的社会风险（违反物理规律、结构连贯性等） | [arXiv](https://arxiv.org/abs/2607.03069v1) |
| MaineCoon: Pursuing A Real-Time Audio-Visual Social World Model | 论文 | 面向社交平台的实时音视频世界模型原型 | [arXiv](https://arxiv.org/abs/2606.17800v1) |
| Search Beyond What Can Be Taught: Evolving the Knowledge Boundary in Agentic Visual Generation | 论文/Benchmark | 构建 SearchGen-20K 基准，覆盖 12 类失败场景，推动 Agent 视觉生成的知识边界 | [arXiv](https://arxiv.org/abs/2607.05382v3) |
| Wan-Streamer v0.2: Higher Resolution, Same Latency | 论文 | 端到端音视频交互模型升级版，输出分辨率提升至 640×368，延迟保持约 200ms | [arXiv](https://arxiv.org/abs/2607.04443v3) |
| Unified Audio Intelligence Without Regressing on Text Intelligence | 论文 | 统一音频-文本大语言模型 Audex，支持音频理解、推理与生成 | [arXiv](https://arxiv.org/abs/2607.05196v2) |

### 教程 / 媒体实测

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| Automate VFX workflows with AI agents | Griptape | Foundry | 视频教程 | 使用 AI Agent 自动化 VFX 工作流 | [YouTube](https://news.google.com/rss/articles/CBMiVkFVX3lxTE9Ub2hVblFna3ZabGdmenZwYlRpTDktVXhsV2dzT1EzMkpjMWRVdzBXTXQ0VWxmS2FBYUU4UXg4RHRXNjd4VUdpVlRLM044TlFMUEpDdEdn?oc=5) |
| AI视频Agent最新3种副业玩法！Anijam零门槛启动赚钱项目 | 视频教程 | AI 视频 Agent 的三种副业玩法与自动化工作流 | [YouTube](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBVcUc4TzBEd1FNeS00SXhwNDdxdmdjUlFST29WLTBXeHQ3aV9KN2ppcUN4MkY5NldWQ0pOUXFmN3V5QVlyZ3Q5R0ZWYjFwRlJJQUc4cXdB?oc=5) |
| 成本降低98%，还能自进化：VisualClaw让流式视频Agent真正可用 | 媒体实测 | VisualClaw 流式视频 Agent 的成本优化与自进化能力分析 | [智源社区](https://news.google.com/rss/articles/CBMiSEFVX3lxTE9kUXF2cUhLWExVZjkyUDBmaHFhVmUtSlY1blMwcmFkVndqRERQbnhLOEM4Mk5HbTFUZmZwNG5uaWEwODJFa3MyeA?oc=5) |
| 小云雀vs万镜一刻，聊聊字节与阿里的内容Agent一番战 | 媒体实测 | 字节跳动与阿里巴巴内容 Agent 产品对比分析 | [thepaper.cn](https://news.google.com/rss/articles/CBMiXkFVX3lxTE95WEk0T1dkUzNIakxjMTFGVFVGSkp4S19DcTBqM2pCZWwzQ0w0MDdyUEx1N2lnZmVNUzA3aUZVRnIyY0E5V1hRYll3VnMxUHB4QnIxUnNqdDQ5YVhUT1E?oc=5) |

### 产品 / 工具

| 名称 | 类型 | 用途/摘要 | 链接 |
|------|------|-----------|------|
| OpenMontage | 开源工具 | 世界首个开源智能体视频生产系统，含 12 条 pipeline、52 个 tool、500+ agent skill | [GitHub](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1CWmttWmtmdE12Qmx5YVhXZHJFRFhWdW8wSkZwMjl0NXQxYlh6Zlpjajh3ZDU1T0l1dUFyR09BbGQ3VEtxb2VUdXFwN0ozdTI0TXpXWHd6azFxajFq?oc=5) |
| NVIDIA/skills | 工具集 | NVIDIA 发布的 AI Agent 技能集合 | [GitHub](https://news.google.com/rss/articles/CBMiR0FVX3lxTE5sTlJJZVZJQWFUd3kwLW1tQ2JCU1ZfN2RjY2hkRlZiSVZZZUdpLXBnUmF5SUU1SVJDUzJOT05MUnJVbnJwUkk4?oc=5) |
| Octo（Mininglamp Technology） | 开源平台 | 新一代人-AI Agent 协作平台 | [DEV Community](https://news.google.com/rss/articles/CBMiyAFBVV95cUxOWXRuaGV4c25Cemdqc1g2TW1obXdkcHlhc1h2bHVHMkZFUkJldDZ1c2xobnBKOElBWmRsQTBCSmh0ekJ1bHJHRVc2S2pYUjRLdDJaa3BCOVotdlVVR3lodjVsN2tfM3NWTWNhTm9vc3lFZmw4Wkl3dUNrR2RrM1JHcm9HZW9hSlRKTTM5VGNQV293bFA0d0dFVEdTRjlaaF9GTm1Bc2pZc0R4RVd3dGY4Zl83eURDOHBUQ0dfSGVNcGwxRnBkcUZ1LQ?oc=5) |
| Adobe Creative Agent | 商业产品 | Adobe 将 Creative Agent 扩展至 Firefly、Photoshop、Premiere 及 Creative Cloud 应用 | [Storyboard18](https://news.google.com/rss/articles/CBMi2gFBVV95cUxQanFITXc3WXpFRTJ3S2FfVUlHWERHSGZ3WE81QXYzV0gtRklNZy1tU2tlUEhQTml1SS1PWVM4SWJxREtFdllUREQ1cFY4SHBybDQtdUp4SEFLazB0eVdZdXJVNVdJcG1BR09yeHdpUGpMNm5DNjc2N2RYS3hucUFtRk1IWG92MmN3Vzl0N0ZFdVZzQ19MS1d5UEJWUWVaV3JvdHFqY0stWFJfa3poUWVQQ1Q3azQxNjZUNHVvTGpIZEVXOFROR0VXY3UyaENBRkJ3RzlMNklISjBEQdIB3wFBVV95cUxOYmhXZFdiaXp3ek9JTFRTUzhQQVhleFgyMjhUWkhFMUhSaTJKZm1fMGwwUGJ4SHBUZDZ2V1I4d2xNZkhUeG9XQzlsQ0lEeTAzanhOb0lHelptWU8xbDZQYWFzRkRwc1JlVUozdm1iZllYNnJXMTlKMlNUSkdxdGg2WkpfbjV4SXM4VGNZXzZBVnA4SDdQOTk1YTVmaG5rTVY5REhOT0JFeDNBWHE1dmhLaGdBTkJBbC0wUjY5Z2hScXdta0ZmMU5hN25JeDR4Vkd3QmNicDZFZUt4TUxsdHVF?oc=5) |
| WPP Media Video Buyer Agent | 商业工具 | WPP 媒体正在开发的视频购买 Agent | [Radio & Television Business Report](https://news.google.com/rss/articles/CBMiZkFVX3lxTFByQXp4WnotSXJmVW5jelgwS2FMM1hBOGlpMU9wNlU3VFo5ejBYTUY5d2RCcFJHR3pQRnh4anliSU0xUjd4R3lXaGtKLUdEMjlYVXdUcXVzdnhSeEw5R011NFFSc1lsUQ?oc=5) |

## 资料更新（2026-08-01）

### 项目

| 名称 | 类型 | 用途/摘要 | 链接 |
| --- | --- | --- | --- |
| wanderingstan/vibeconf-app | 开源项目 | AI Agent 作为真实参与者加入视频会议（Google Meet / Slack），支持语音、头像与白板共享，Electron + MCP 桌面客户端 | https://github.com/wanderingstan/vibeconf-app |
| wlxb625/ai-native-video-architect | 开源项目 | 面向 AI Agent 的中文 AI 原生视频叙事 Skill，支持短片创作、剧本原生化改造、创意诊断、世界规则设计、场景拆解与生成式视频制作适配 | https://github.com/wlxb625/ai-native-video-architect |
| AceDataCloud/Skills | 开源项目 | Agent Skills 集合，涵盖音乐、图像、视频生成与网络搜索等，兼容 Claude Code、GitHub Copilot、Gemini CLI 等 | https://github.com/AceDataCloud/Skills |
| cherry20-1823/AI-Video-Agent | 开源项目 | 基于 OpenAI 的 AI 视频导演 Agent，支持自动项目规划与故事板生成 | https://github.com/cherry20-1823/AI-Video-Agent |
| pierrelucd670/hermes-video-skills | 开源项目 | 面向 Hermes Agent 的生产级视频生成 Skills，支持 LTX-2.3、Wan 2.2 等模型 | https://github.com/pierrelucd670/hermes-video-skills |
| PurpleDoubleD/locally-uncensored | 开源项目 | 本地 AI 工作室，支持离线聊天、图像与视频生成、编码 Agent，集成 abliterated LLMs 与 ComfyUI | https://github.com/PurpleDoubleD/locally-uncensored |
| itsPremkumar/Automated-Video-Generator | 开源项目 | 自主文本到视频生成流水线，含免费 TTS/声音克隆、自动剪辑、字幕与 20+ 单任务操作 | https://github.com/itsPremkumar/Automated-Video-Generator |
| pireel/pireel | 开源项目 | Capcut / ChatCut 的开源替代品，可通过 MCP 由任意 AI Agent 驱动 | https://github.com/pireel/pireel |

### 论文 / Benchmark

| 名称 | 类型 | 用途/摘要 | 链接 |
| --- | --- | --- | --- |
| JarvisHub: An Open Harness for Canvas-Native Multimodal Creative Agents | 论文 | 面向长程多模态创作的开源画布原生 Harness，支持图像、视频、音频、UI 元素、故事板等多资产创作 | https://arxiv.org/abs/2607.23588v1 |
| HALLELUAI: A Hallucination-Aware AI System for Ultra-Realistic Image-to-Video Generation at Scale | 论文 | 端到端图像到视频生成系统，集成视频审核与再生成模块，保障大规模生产中的质量与用户体验 | https://arxiv.org/abs/2607.22959v1 |
| VideoCoCo: Code-as-CoT for Physically-Consistent Video Generation via an Agentic Dual-Engine System | 论文 | 以代码作为思维链的双引擎 Agent 系统，提升文本到视频生成的物理一致性 | https://arxiv.org/abs/2607.27380v1 |
| FilmBench: A Film-Grade Benchmark for Cinematic Video Generation | Benchmark | 面向电影级视频生成的评测基准，采用专业电影语言标准评估生成质量 | https://arxiv.org/abs/2607.24241v2 |
| AgentHOI: Multi-Agent Reasoning for Human-Object-Interaction Video Generation via Implicit Representation Alignment | 论文 | 多 Agent 推理框架，通过隐式表示对齐实现文本驱动的人-物交互视频生成 | https://arxiv.org/abs/2607.22241v2 |
| FlashRT: Agent Harness for Guiding Agents to Deploy Real-Time Multimodal Applications | 论文 | Agent Harness，引导 Agent 部署实时多模态应用（含语音 Agent 与交互式视频生成） | https://arxiv.org/abs/2607.18171v1 |
| AVE-Compass: Towards Holistic Evaluation for Audio-Video Editing Abilities | Benchmark | 音视频联合编辑能力评测基准，含 145 个精选源视频与 196 个音视频耦合编辑任务 | https://arxiv.org/abs/2607.24821v1 |
| ETPDesigner: Multi-Agent Orchestration for Interactive Multimodal Electronic Theater Program | 论文 | 多 Agent 协作系统，用于交互式多模态电子剧场节目单设计 | https://arxiv.org/abs/2607.19947v1 |
| Video = World + Event Stream | 论文 | Wan-Streamer v0.3 技术报告，提出“视频 = 世界 + 事件流”的原生流式交互模型 | https://arxiv.org/abs/2607.15038v2 |

### 教程 / 媒体实测

| 名称 | 类型 | 用途/摘要 | 链接 |
| --- | --- | --- | --- |
| How to Automate AI Video Generation With an AI Agent (Without Losing the Director's Job) | 教程 | 探讨如何用 AI Agent 自动化视频生成流程，同时保留导演创意控制 | https://news.google.com/rss/articles/CBMirAFBVV95cUxNclRtbl92MDg1azVIekxRWWtHaG1lb2ZQSmltOVY3bGZaZ3lHbnFMTVU5RjdzdWJFOWZBNUpBSFFldFdmcjdHVlpFTFctd0RmSm4tRF9FX3plR3RoWFVuNk53MlZJU0lVSjU0dWYyTjI5MEszMU05OTB2OVMzbGppTWFsUVhfeV9nS3pIZHdnVEtMa19ub2pMYkkzV0lvZmZVU3NtS1F3cEpIR2FN?oc=5 |
| JarvisHub：让创作Agent走出聊天框——面向长程多模态创作的开源画布原生Harness | 媒体实测 | 中文介绍 JarvisHub 开源画布原生 Harness 的报道 | https://news.google.com/rss/articles/CBMif0FVX3lxTE1scEkzSko1NGdDMDhBQV96QVlMM1pva1RmUVd0eXR3dVU0bG5SUFUtV09OUkpyZmV6SE14aDU5aW5GS3NqMnFad3RUSnFGS3FqRU40ME5wdzFlUFB0WWhKV2hrZFBKLXRfbUJ4Z21ISDFJd2VMU25Ya2lETlc2bDA?oc=5 |
| 当Agent掌握了Skill！LibTV的又一次神操作！ | 媒体实测 | 介绍 LibTV 结合 Agent Skills 的实践案例 | https://news.google.com/rss/articles/CBMiXkFVX3lxTE10TGROMFVCckk1NGhENmJqUkJwNHNnTVV2ZzR3MDIxU3owMGcxNjNRaWdYLS12SzBhVEQxblF3NEdjeTM3QTAtUUM2SHA0TW0yNGw4YnZ5TlhfczVZZFE?oc=5 |
| 如何用 AI 自动生成短视频初稿？MoneyPrinterTurbo 完整教程 | 教程 | MoneyPrinterTurbo 开源 AI 短视频生成工具完整教程 | https://zhuanlan.zhihu.com/p/2043685439295460536 |
| 3分钟让你的Codex出高质量视频，烧了950 万 Token 实测：GPT-5.6 Sol vs Claude Code，谁做YouTube 长视频更强？ | 媒体实测 | 对比 GPT-5.6 Sol 与 Claude Code 生成 YouTube 长视频的实测 | https://news.google.com/rss/articles/CBMiVkFVX3lxTE50QlRxTmNWb2NnZjFzTXFOSU5jdlAzOFREanhMeFVUdHVPSFo0XzFQSkZWUmNxMFhlVHN5RWZHcGNRdy1DUmtwVnlZMzlxLXFmbGhFTW93?oc=5 |
| 北京说Agent已经能造世界，杭州却说它是刚发明的电灯泡 | 媒体实测 | 对比北京与杭州两地 Agent 视频生成能力认知差异的报道 | https://news.google.com/rss/articles/CBMisgRBVV95cUxOdU1zcjJVYmozS0FqTG5XQTJXbTkyMmhaY2lmdm1sQ3BZeWFHWTZ1LUtsRFZzLVpNc0g2X09pRUgxdEY3QzhxU1g0bDdzVmlRbloxUUxOek5tTVhLSTA0eVJ0WVN4WjZmSl91U3UtS1NNNlI5S3MtaUlQT0t1OWhIZzJaSG9SeXROZ1FxVFVlT3lhbFlLR2I3cGJEdldlU01rLUhGQ0F0R1RNOTdrOVBqZ3RjaDdfXzNFNFJWUlBNWlJETzhvcG0yaTRCelQ5d3VZd3lsclZkM2RaM2JLaGd5MWg3cUdjSks2a3k5YXRoNEpFSlVBQjhxV0JqNEdiMnNXdkEtRExTRE90NzdrT2dqQmRfNXlyTlRzQ1NFNWltVDRzYVFDTjlWcGJnREk4bXlSS1Nlbl9uLUxCeWdHOW5RWWFWWHczS1FvZmpLUGdrUmxIVkM0bnN3NDB4U3FzclhQY08xMEJONlNId1BkeTgtaFI3ZWdfLXlLWHZ3YjR1Mk5tSmYyQ1Jic3FMVE0wcWFKemZxYVdnbVBDUjN0elMwWG43TXdQbDhQZlp1M0lTSW1RSzFsRm5POE9pUEpVRUNrMUhUZjAyR0t1RHZXZllFVS1Da19pbndfZ21PMWdZQ2tUVmZOUE9udDJrSTd5V1F2amgzYVNkT0ZyTWxodXI4TDhDaVBlTjBsUlZUaUdBN2xnV2xEajQ5a3FYSlg3cTFSb0dCdElkMkhieHgyN1A3VUpB?oc=5 |
| Post-Train NVIDIA Cosmos 3 in One Day Using Agent Skills | 教程 | NVIDIA 官方技术博客，介绍使用 Agent Skills 在一天内完成 Cosmos 3 后训练 | https://news.google.com/rss/articles/CBMilgFBVV95cUxNU0EzX3VocWZOQkpRX1FfX050MDRQLTM5aV9seXpEMzJTT1d2X2JEV0VVbmw1b2pMMGppVzB0bWJLVGZFODJMN3BZcGdyUXNkeXpJSm4tNlE1LXpEWVM0UVJhdjd0eWlFWUt3Yi1PSUZyV1U2ZnFJVGlCUjNEYVFtUW43cWxLdWk3cWI1RXMxOGUwT3BSNFE?oc=5 |
| 2026年专业团队AI短剧工具横评：协同工业化怎么选 | 媒体实测 | 专业团队视角的 AI 短剧工具横向评测 | https://news.google.com/rss/articles/CBMiXkFVX3lxTFBqYzVxYTJKcHpaR2pwblhha0pzRzM2bzN5V1BWYzRwaGJUR0xLZnE4VXdzSjZBZzRpQlV4akx2WXMzbDBxMG5IMTR6aDFZdmFJY1puSU5Yald2dEg2Rmc?oc=5 |
| 2026年AI短剧画面表现力横评：镜头语言与影视级哪家更好？ | 媒体实测 | AI 短剧画面表现力横评，聚焦镜头语言与影视级效果 | https://news.google.com/rss/articles/CBMiSEFVX3lxTE5rdDZtdk9YMThpUW5wQUxMSzVEbTk0ZUFsLTVMNm9BdVh6ZTVIbmJFNTJ0cTB0WHZJZUpqcldMSWRaY2ZSWU5wOA?oc=5 |
| 2026最强AI视频生态拆解：开源Hyperframes彻底颠覆剪辑 | 媒体实测 | 拆解开源 Hyperframes 对 AI 视频剪辑生态的影响 | https://news.google.com/rss/articles/CBMiXEFVX3lxTE9uYXp2X2gzaTVBVlJOYTdocWsxbzAwZUJZbFlXN3Y0RFI1YlVZbDlnci04b3kwT25OUkV5UnZzZG85N3VkRUhhc1dfcXMyeE5rNFhJZzg1ejdfZW9P?oc=5 |

### 产品 / 工具

| 名称 | 类型 | 用途/摘要 | 链接 |
| --- | --- | --- | --- |
| Revid.ai MCP Server 与命令行工具 | 产品 | 领先 AI 视频生成平台 Revid.ai 发布 MCP Server 与命令行工具，让 AI Agent 可直接调用视频生产能力 | https://news.google.com/rss/articles/CBMiogFBVV95cUxPcGVVQmtIcDk0MUtUeXpQeDIwVXVUTTBMdkdNdGQ0WW1rUV9VczNUMWl0bU5hZ0Z5VU1VZXlKeWJ6OHREWTIwODBWR1dvTkNkUkxXWDdrZFdEaUdlRG1TVHhGeDdkejRWaWpGSWlwaWZseXpDdG9Cbk9kUzRNUmJsbGNkN3g0VkNhWUdLRU82VmlPQmFzY2dqVUN1WE8yTUZyanc?oc=5 |
| Buzzy.now Seedance 2.5 Video Generator | 产品 | 发布 Seedance 2.5 视频生成器，支持从提示词到成片的端到端 AI 电影制作工作流 | https://news.google.com/rss/articles/CBMikwJBVV95cUxPU0ZDcXdUNXRVT3hSUGhCaXNGNUY2T0pZM2NhMjV3d3BDc0dPOWdjN19MdjRxRUlnZzVSbndjYlZUb0FWQ2pzdFdXMVU4V2ttd01oaDZFUGdvVWNxVHIwVkVsSGI1aW9RWG1zNEhGUVVUdDl1NXNGZHk1Uk05SUo1a3EteFItT3JXSzVKTDJNQXFYR2xiZnRoYjI4elJhdlBWUkFiVXZxbTZicXlUcDgyQldRY2Z5S0JyVEhvNnFlODcyY2RjWno2THRGSW5sd1Nad3hreGRoYWcxZjVlb0pfQW9fWks3RHpvcnhDRldtNHNfbW9GQWExV3JCYjZObjhVd0I4ci1ycUhWVmhxdFdwMGdxZw?oc=5 |
| Google Gemini Omni for Vids | 产品 | Google 将 Gemini Omni 引入 Vids，支持指令驱动的视频编辑与生成 | https://news.google.com/rss/articles/CBMisgFBVV95cUxORkZFNHhHamlFQWNkZE53YURmRGF2RWxtalJwRlJ6cHgwT2lGRWRwZTdHazg0RXo5Mzd1MlNLOWphN1hHNnpwRXF5TncwZ1FjQXRMS2F3bU5sV1RTTWVHZVRMZVdNVkIxU2ZiS1VKaG5JemRkNkhiM0JiTVpwVlZaWXFoNWRJdE94MWtmaTc1b2QtamdocFVmY29jMWFNVUh1TmJ2ZHJpR3RKWFplZUF0azVR?oc=5 |
