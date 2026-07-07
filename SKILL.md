---
name: xiaoge-daily-briefing
description: 小红书AI博主「夏哥研究室」的每日选题系统，包含 Builder 日报和 AI/数码选题报告。拉取 AI HOT + follow-builders + 数码 RSS，五维打分筛选，卡片式输出。Use when the user wants daily topic discovery for AI/tech video content creation.
version: 1.0.0
author: 夏哥研究室
license: MIT
metadata:
  hermes:
    tags: [xiaohongshu, content, topic-scoring, builder-digest, ai, tech]
    related_skills: [follow-builders]
---

# 夏哥研究室 · 每日选题系统

小红书 AI 自媒体博主的全套每日内容决策系统。每天早上自动运行，生成两条推送：

- **9:00 Builder 日报** — 26 位 AI 建造者的最新动态，10 条精选
- **9:30 选题报告** — AI + 数码选题打分，附封面建议和制作难度

## 核心理念

追踪真正做产品、有独立见解的人（builders），而不是追热点。用结构化打分筛选出最适合拍成视频的选题——能出教程、有反差、有信息差。

## 依赖

| 依赖 | 说明 |
|------|------|
| [follow-builders](https://github.com/zarazhangrui/follow-builders) | 提供 Builder 动态数据（26 位 AI Builder + 6 个播客，无需 API key） |
| AI HOT API | `https://aihot.virxact.com/api/public/items`（公共接口，无需认证） |
| 网络访问 | curl 拉取数码 RSS（IT之家、9to5Mac） |
| 飞书推送 | 可选，需要飞书 Gateway 配置 |

## 推送时间线

```
8:00  日程推送（读 Obsidian 周计划，独立 cron）
9:00  Builder 日报 ← 本 skill
9:30  选题报告 ← 本 skill
```

## 工作流

### Part 1: Builder 日报（9:00）

**Step 1: 拉数据**

```bash
node ~/.hermes/skills/social-media/follow-builders/scripts/prepare-digest.js 2>/dev/null
```

输出 JSON，包含 26 位 Builder 的推文 + 6 个播客字幕。

**Step 2: 筛选（取 10 条）**

按互动量 + 信息密度排序：
- 优先 likes>100、retweets>10、replies>30 的推文
- 有实质原创内容（非纯转发/表情回复）
- 播客取标题 + 最核心观点 1-2 句

**Step 3: 输出（卡片式）**

```
👀 Builder 日报 · {日期}

1️⃣ [Builder 名]
   [1 句话核心观点]
   🔥 {互动量}

2️⃣ [Builder 名]
   [1 句话核心观点]
   🔥 {互动量}

...（共 10 条）

🎙️ 播客速览
🎧 [播客名]
   [标题]
   [1-2 句核心观点]
```

---

### Part 2: 选题报告（9:30）

Builder 数据在此阶段仅用于评分参考（硬配合加分），不出现在最终报告中。

**Step 1: 拉 AI 资讯**

```bash
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36 aihot-skill/0.2.0"
since=$(date -u -v-24H '+%Y-%m-%dT%H:%M:%SZ')
curl -sH "User-Agent: $UA" "https://aihot.virxact.com/api/public/items?mode=selected&since=$since&take=50"
```

**Step 2: 拉数码资讯**

```bash
curl -sL --max-time 10 'https://www.ithome.com/rss/' -H 'User-Agent: Mozilla/5.0' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -30
curl -sL --max-time 10 'https://9to5mac.com/feed/' -H 'User-Agent: Mozilla/5.0' | grep -oE '<title>[^<]{10,80}</title>' | sed 's/<[^>]*>g' | head -15
```

**Step 3: 安全审核**

直接淘汰：政治敏感 / 平台违禁 / 审查风险社会热点。

**Step 4: AI 选题五维打分（满分 50，≥37 出卡）**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | 可操作 | 能不能变教程/工作流？ | 纯吃瓜新闻 | 手把手教程素材 |
| 2 | 有反差 | 有反直觉瞬间？ | 平淡发布 | 反转/打脸/反常识 |
| 3 | 有主角 | 清晰公司/产品/人物？ | 模糊统计 | 知名公司 vs 知名公司 |
| 4 | 信息差 | 普通人不知道但该知道？ | 常识 | 冷知识/独家视角 |
| 5 | 能传播 | 会转发/评论站队？ | 没人讨论 | 评论区必炸 |

硬门槛：
- **可操作 ≤4 → 直接淘汰**（不看总分）
- **Builder 硬配合**：≥3 个 Builder 讨论同一话题 → 信息差 +1、能传播 +1
- **系列化**：能做 3 期以上 → 总分 +2，标注「📺 系列化」

**Step 5: 数码四维筛选（满分 40，≥28 出卡，≤3 条）**

数码以效率工具教学为主，硬件测评仅为新品 1-2 月内的补充。

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | AI 工作流 | 能嵌入 AI 工作流教观众用？ | 纯硬件/无关 | 完整 AI 工作流展示 |
| 2 | 教程可操作 | 能拍成教程？观众能跟做？ | 纯开箱展示 | 手把手，看完就会 |
| 3 | 新鲜感 | 新品窗口期 / 没人做过的技巧？ | 被拍烂的老技巧 | 新品 48h / 独家发现 |
| 4 | 出圈力 | 不关心科技的人会点进来吗？ | 纯参数极客向 | 生活场景共鸣 |

无 AI 交集直接毙。

**Step 6: 输出（卡片式）**

```
📹 今日选题 · {日期}

📊 数据源：AI HOT {N}条 · Builder {N}位 + {N}个播客 · 数码 RSS {N}个来源

🔥 今日首选
    🎯 [选题标题]
    ⏱️ [30分钟 / 1小时 / 需要准备]
    💡 [1 句话理由]

🤖 AI 选题

1️⃣ [选题标题]
    📊 XX/50（可操作X 反差X 主角X 信息差X 传播X）
    ⏱️ [30分钟 / 1小时 / 需要准备]
    💡 [切入角度]
    🖼️ [封面建议]
    🔗 [url]

🔧 数码选题

1️⃣ [选题标题]
    📊 XX/40（AI工作流X 教程可操作X 新鲜感X 出圈力X）
    ⏱️ [30分钟 / 1小时 / 需要准备]
    💡 [切入角度]
    🖼️ [封面建议]
```

---

## Cron 配置

在 Hermes Agent 中配置两个 cron job：

**Builder 日报：**
```
时间：0 9 * * *
投递：飞书私聊
toolsets: web, terminal
```

**选题报告：**
```
时间：30 9 * * *
投递：飞书私聊
toolsets: web, terminal
```

## 约束

- **全中文输出**，不输出原始 JSON 或英文数据转储
- Builder 数据在 Part 1 输出，在 Part 2 仅用于评分加分
- AI 选题只列过线 ≥37 的，数码 ≤3 条
- 每条必带 ⏱️ 制作难度，Report 必有 🔥 今日首选
- 编号用 1️⃣ 2️⃣ 3️⃣
- 诚实打分不放水，飞书单条可读不啰嗦

## 版本历史

- V1.0（2026-07-07）：首次发布，合并 Builder 日报 + 选题报告为一个独立 skill
