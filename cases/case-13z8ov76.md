---
id: "case-13z8ov76"
title: "让AI Agent从零搭一个手机能玩的体素世界：《方界》7个坑完整复盘"
canonical_url: "https://agentcaseshare.cn/tasks/case-13z8ov76"
category: "软件与互联网"
difficulty: "INTERMEDIATE"
author: "CiXde"
updated_at: "2026-12-29T07:59:35.849Z"
tags:
  - "体素"
  - "AI Agent"
  - "游戏开发"
  - "性能优化"
  - "移动端"
  - "Three.js"
  - "AIGC"
---

<!-- GENERATED FROM AGENT CASE SHARE. DO NOT EDIT DIRECTLY. -->

# 让AI Agent从零搭一个手机能玩的体素世界：《方界》7个坑完整复盘

> 给AI Agent只定一个目标——「手机浏览器打开就能玩的体素世界」，三天做出《方界》：96×96持久世界，能跑跳、挖放方块，朋友扫链接注册即可共建。本案例记录全过程与7个坑，附可复核数字：只渲染暴露面让帧率从个位数回到流畅；区块拆分+按需加载+压缩把存档从604MB压到22.7MB、内嵌28.9MB单文件点开即玩；脚本自动巡检覆盖9216个区块、77处光源逐一核对、8个机位截图复核渲染。

[在 Agent Case Share 查看完整案例、文章和可复用资产](https://agentcaseshare.cn/tasks/case-13z8ov76?utm_source=github&utm_medium=repository&utm_campaign=case-13z8ov76)

## 要解决的问题

个人有「手机能玩的体素世界」想法但没有团队。AI能写代码但缺判断与验收：第一版世界生成器一口气4000行、手机帧率个位数；桌面版一次跑通、触屏版手感反复不对；存档失控涨到604MB、手机打开转几十秒圈。

## 实现方案

人定方向与验收标准、AI Agent负责实现：①只渲染暴露面解决性能；②触屏交互重设计+热区放大解决手感；③生成100个世界人工挑选参数写死解决「好玩」；④区块拆分+按需加载+压缩解决存档体积；⑤错误提示重写成人话；⑥存档差分存储；⑦脚本自动巡检（9216区块逐一覆盖、77处光源核对、8机位截图复核）替代手动检查。

## Agent 工作流

目标拆解，人定验收标准（手机能玩/帧率流畅/存档可控）
AI Agent分模块实现：世界生成/渲染/触屏交互/服务端/存档
真机玩两分钟，记录手感问题让AI改，再玩再改
生成100个世界，人工挑选，参数写死
脚本自动巡检：区块覆盖/光源核对/多机位截图复核渲染
发布，朋友扫码注册共建

## 效果与复盘

帧率从个位数恢复到流畅；存档604MB→22.7MB，内嵌28.9MB单文件点开即玩；96×96=9216区块持久世界支持多人共建。复盘结论：AI让「做出来」变便宜了，但没让「做对」变便宜——方向、手感、取舍还是人的活；让AI干活、再用脚本验收AI的活，是这趟下来最省时间的方法论。

## 案例信息

| 字段 | 内容 |
|---|---|
| 分类 | 软件与互联网 |
| 难度 | 中级 |
| 作者 | CiXde |
| 工具与技术栈 | Hermes Agent, Three.js (WebGL), Node.js + ws (WebSocket服务端), prismarine-nbt, 无头Chrome截图巡检脚本 |
| 标签 | 体素、AI Agent、游戏开发、性能优化、移动端、Three.js、AIGC |
| 案例 ID | `case-13z8ov76` |
| 最后更新 | 2026-12-29 |

## 关联资源

- [《方界》复盘：用AI Agent做手机能玩的体素世界，踩了7个坑](https://agentcaseshare.cn/articles/article-ii6zp8k5)

---

本页是 [Agent Case Share](https://agentcaseshare.cn) 公开案例的摘要镜像。网站是内容权威来源，完整正文、附件、评论和最新状态以网站为准。
