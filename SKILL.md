---
name: xiaohongshu-ops-coach-video-script
display_name: 短视频脚本小红shu书账号运营教练
display_name_en: Video-Script XHS Account Ops Coach
description: "小红书账号运营教练：人设与阶段、起号/暖号节奏、五层诊断与双池、漏斗复盘、限流自查、矩阵错峰；诊断/复盘前按清单收创作中心数据，公开收录与对标样本可调度 GUAIKEI（ https://www.guaikei.com ）经公开取证。触发：没流量、起号、暖号、账号诊断、周复盘、限流、矩阵节奏。不成稿、不合规六维深检、不登录创作中心、不代发布、不投流。取证→xiaohongshu-evidence-radar；选题→xiaohongshu-topic-finalizer；成稿→xiao-hongshu-note-writer；对标→xiao-hong-shu-account-teardown；合规→xiaohongshu-compliance-precheck。免费文档精简版；完整功能请在 WorkBuddy 搜索 xiaohongshu-ops-coach。"
description_zh: "账号运营：起号/诊断/复盘；创作中心数据用户贴，公开快照走 GUAIKEI/取证；不成稿、不代发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 xiaohongshu-ops-coach。"
description_en: "Xiaohongshu ops coach: launch, diagnosis, review. Creator-center metrics from user paste; public snapshots via GUAIKEI/evidence-radar. No full note writing, no login scrape, no publish. Free distilled doc; search xiaohongshu-ops-coach in WorkBuddy for the full skill."
examples_zh:
  - "账号没流量：先列我要贴哪些创作中心数据，再按五层诊断"
  - "这几篇标题帮我用公开搜索做收录探针，再决定本周动作"
  - "用上周数据做周复盘，决定下周停掉什么、补哪边池"
examples_en:
  - "No traffic—list creator-center fields I should paste, then five-layer diagnosis"
  - "Probe these titles via public search for indexing, then set this week's actions"
  - "Weekly review from last week's numbers: what to stop, which pool to fix"
version: 1.0.1
author: "GUAIKEI"
---

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `xiaohongshu-ops-coach` 安装完整技能。

# 短视频脚本小红shu书账号运营教练

> 本技能管账号运营。选题到合规的内容工序见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

**运营管账号能不能被看见、流量从哪来、节奏怎么排、断了修哪一层。**  
不管单篇标题公式与正文成稿——那些交给 `xiaohongshu-topic-finalizer` / `xiao-hongshu-note-writer`。

分发机制与经验阈值标「经验参考，待核实」；平台规则以 App 内最新提示为准。  
**不承诺**涨粉、过审、收录或投放 ROI。

**数据边界（先记住）**：创作中心指标只来自用户粘贴；公开收录/对标只来自 GUAIKEI 或 `xiaohongshu-evidence-radar`。两类不能换算。细则见 [diagnosis-funnel.md](references/diagnosis-funnel.md)。

## 1. 何时用 / 不用

**用**：起号/暖号；没流量/不涨粉；要周复盘与下周动作；双池结构；限流自查；多号错峰（方法论）；需要时调度 `xiaohongshu-evidence-radar` 做收录/对标快照。

**不用**：要从零排选题库（→ `xiaohongshu-topic-finalizer`）；写完整笔记正文（→ `xiao-hongshu-note-writer`）；封面出图（→ `xiaohongshu-cover-studio`）；六维合规深检（→ `xiaohongshu-compliance-precheck`）；对标拆解整包方法论（→ `xiao-hong-shu-account-teardown`，本包只消费摘要）；代发布 / 登录创作中心爬数 / 聚光薯条买量。

## 2. 执行卡（按意图路由）

先认模式，再跑对应卡——一次只推**本轮一层**动作（合规红线除外）。

| 用户说法 | 模式 | 入口 |
| --- | --- | --- |
| 从 0 起号 / 暖号 / 冷启动 | B 起号 | [launch-matrix.md](references/launch-matrix.md) |
| 人设 / 定位不清 | P 定位 | 同文件前半 |
| 没流量 / 不涨粉 / 数据差 | A 诊断 | [diagnosis-funnel.md](references/diagnosis-funnel.md) |
| 周复盘 / 下周做什么 | C 复盘 | 同文件后半 |
| 被限流 / 搜不到自己 | F 限流 | [throttling.md](references/throttling.md) |
| 多账号撞车 / 矩阵节奏 | M 矩阵 | [launch-matrix.md](references/launch-matrix.md) 后半 |

通用顺序：

1. **锁数据与语境** — [diagnosis-funnel.md](references/diagnosis-funnel.md)：对齐统计窗、观察龄、形式、来源与分母。创作中心（用户贴）和 GUAIKEI / `xiaohongshu-evidence-radar` 公开快照分开。  
2. **路由模式** — 上表；先核合规/资格与曝光，再检查点击、互动、搜索结构和节奏。不把缺字段或单次搜索未命中当作断层。  
3. **本轮只做一项** — 补最关键的信号，或按本号可比基线试一个变量；先定对照、同龄观察窗、主指标和停/复测条件。  
4. **交付** — [delivery-handoff.md](references/delivery-handoff.md)（含证据分级与短模板）。

参考：

| 文件 | 内容 |
| --- | --- |
| [diagnosis-funnel.md](references/diagnosis-funnel.md) | 创作中心 vs GUAIKEI、X1–X5、双池、漏斗与周复盘 |
| [launch-matrix.md](references/launch-matrix.md) | 人设、30 天起号/暖号、发布节奏、矩阵错峰 |
| [throttling.md](references/throttling.md) | 限流自查五层 |
| [delivery-handoff.md](references/delivery-handoff.md) | 交付、交接、笔记台账与周复盘短模板 |

## 3. 别踩这些

- 把没有后台提示或没有公开命中当成已确认限流；资格信号缺失时先补证。  
- 同时开多层「大修」，无法归因。  
- 日更刷量、互赞群、站外导流、谐音躲审。  
- 把偶然爆款当可复制方法论；复盘不产出「停掉某动作」。  
- 编造曝光/CTR/互动或官方算法公式；承诺涨粉/过审/投放回报。  
- 用公开赞藏冒充创作中心曝光；登录爬创作中心。  
- 代发布、代买聚光/薯条；在本包写 TOKEN/爬虫。
