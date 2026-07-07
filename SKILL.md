---
name: xiaoge-daily-briefing
description: 小红书AI博主「夏哥研究室」的每日选题系统，包含 Builder 日报和 AI/数码选题报告。拉取 AI HOT + follow-builders + 数码 RSS，五维打分筛选，卡片式输出。Also works with Codex. Use when the user wants daily topic discovery for AI/tech video content creation, or says "选题报告" "Builder日报" "今天拍什么".
version: 1.0.0
author: 夏哥研究室
license: MIT
platforms: [hermes, codex]
metadata:
  hermes:
    tags: [xiaohongshu, content, topic-scoring, builder-digest, ai, tech]
    related_skills: [follow-builders]
---

# 夏哥研究室 · 每日选题系统

> Xiaoge Research Studio · Daily Topic Discovery

小红书 AI 自媒体博主的全套每日内容决策系统。每天早上自动运行，生成两条推送。
支持 Hermes Agent 和 Codex CLI。

A complete daily content decision system for AI/tech video creators.
Works with both Hermes Agent and Codex CLI.

## 推送时间线 / Delivery Schedule

```
9:00  Builder 日报 / Builder Digest
9:30  选题报告 / Topic Report
```

## 核心理念 / Philosophy

追踪真正做产品、有独立见解的人（builders），而不是追热点。
用结构化打分筛选出最适合拍成视频的选题——能出教程、有反差、有信息差。

Follow builders with original opinions. Score with structure.
Prioritize topics that are teachable, counterintuitive, and information-dense.

## 依赖 / Dependencies

| 依赖 | 说明 |
|------|------|
| [follow-builders](https://github.com/zarazhangrui/follow-builders) | Builder 动态数据，26 位 AI Builder + 6 个播客。No API key needed. |
| AI HOT API | `https://aihot.virxact.com/api/public/items`，公共接口，无需认证 |
| 网络访问 | curl 拉数码 RSS（IT之家、9to5Mac） |

---

## Part 1: Builder 日报 / Builder Digest（9:00）

### Step 1: 拉数据 / Fetch Data

```bash
# 找到 follow-builders 的安装位置并运行
# find the follow-builders install and run:
node ~/.hermes/skills/social-media/follow-builders/scripts/prepare-digest.js 2>/dev/null
# or for Codex:
# node ~/.codex/skills/follow-builders/scripts/prepare-digest.js 2>/dev/null
```

输出 JSON，包含 26 位 Builder 的推文 + 6 个播客字幕。
Outputs JSON with tweets from 26 builders + transcripts from 6 podcasts.

如果 Hermes 路径找不到，尝试 Codex 路径，都不行就报错。
Try Hermes path first, fall back to Codex path.

### Step 2: 筛选 / Filter（取 10 条）

按互动量 + 信息密度排序 / Rank by engagement + information density：
- 优先 likes>100、retweets>10、replies>30 的推文
- 有实质原创内容（非纯转发/表情回复）
- 播客取标题 + 最核心观点 1-2 句
- 博客（Anthropic Engineering / Claude Blog）同样提取核心观点

### Step 3: 输出 / Output（卡片式 / Card Format）

```
👀 Builder 日报 · {日期}

1️⃣ [Builder 名]
   [1 句话核心观点 / one-line takeaway]
   🔥 {互动量}

2️⃣ [Builder 名]
   [核心观点]
   🔥 {互动量}

...（共 10 条 / 10 total）

🎙️ 播客速览 / Podcast
🎧 [播客名]
   [标题]
   [1-2 句核心观点]
```

---

## Part 2: 选题报告 / Topic Report（9:30）

Builder 数据在此阶段仅用于评分参考（硬配合加分），不出现在最终报告中。
Builder data is used only for scoring bonuses in this phase. Do NOT output Builder content in the final report.

### Step 1: 拉 AI 资讯 / Fetch AI News

```bash
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36 aihot-skill/0.2.0"
since=$(date -u -v-24H '+%Y-%m-%dT%H:%M:%SZ')
curl -sH "User-Agent: $UA" "https://aihot.virxact.com/api/public/items?mode=selected&since=$since&take=50"
```

### Step 2: 拉数码资讯 / Fetch Tech News

```bash
curl -sL --max-time 10 'https://www.ithome.com/rss/' -H 'User-Agent: Mozilla/5.0' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -30
curl -sL --max-time 10 'https://9to5mac.com/feed/' -H 'User-Agent: Mozilla/5.0' | grep -oE '<title>[^<]{10,80}</title>' | sed 's/<[^>]*>g' | head -15
```

### Step 3: 安全审核 / Safety Check

直接淘汰 / Auto-reject：政治敏感 / 平台违禁 / 审查风险社会热点。
Politically sensitive, platform-banned, or censored topics.

### Step 4: AI 选题五维打分 / Five-Dimension Scoring（满分/Total 50，≥37 出卡）

| # | 维度 | 核心问题 / Key Question | 0 分 | 10 分 |
|---|------|------------------------|------|--------|
| 1 | 可操作 | 能不能变教程/工作流？Can it become a tutorial? | 纯吃瓜新闻 | 手把手教程素材 |
| 2 | 有反差 | 有反直觉瞬间？Counterintuitive angle? | 平淡发布 | 反转/打脸/反常识 |
| 3 | 有主角 | 清晰公司/产品/人物？Clear protagonist? | 模糊统计 | 知名公司 vs 知名公司 |
| 4 | 信息差 | 普通人不知道但该知道？Insider knowledge? | 常识 | 冷知识/独家视角 |
| 5 | 能传播 | 会转发/评论站队？Will people share? | 没人讨论 | 评论区必炸 |

**硬门槛 / Hard Gates：**

- **可操作 ≤4 → 直接淘汰**（不看总分）
  Actionable ≤4 → auto-reject regardless of total score
- **Builder 硬配合 / Builder Signal**：≥3 个 Builder 讨论同一话题 → 信息差 +1、能传播 +1
  3+ builders discussing the same topic → Info Gap +1, Shareable +1
- **系列化 / Series Potential**：能做 3 期以上 → 总分 +2，标注「📺 系列化」
  Can be a 3+ episode series → +2 total, tag 「📺 Series」

### Step 5: 数码四维筛选 / Four-Dimension Filter（满分/Total 40，≥28 出卡，≤3 条）

数码以效率工具教学为主，硬件测评仅为新品 1-2 月内的补充。
Focus on productivity tool tutorials. Hardware reviews only for products released within 1-2 months.

| # | 维度 | 核心问题 / Key Question | 0 分 | 10 分 |
|---|------|------------------------|------|--------|
| 1 | AI 工作流 | 能嵌入 AI 工作流教观众用？Fits AI workflow tutorial? | 纯硬件/无关 | 完整 AI 工作流展示 |
| 2 | 教程可操作 | 能拍成教程？观众能跟做？Teachable step-by-step? | 纯开箱展示 | 手把手，看完就会 |
| 3 | 新鲜感 | 新品窗口期 / 没人做过的技巧？Fresh angle? | 被拍烂的老技巧 | 新品 48h / 独家发现 |
| 4 | 出圈力 | 不关心科技的人会点进来吗？Broad appeal? | 纯参数极客向 | 生活场景共鸣 |

无 AI 交集直接毙 / No AI angle → auto-reject.

### Step 6: 输出 / Output（卡片式 / Card Format，全中文）

```
📹 今日选题 · {日期 / Date}

📊 数据源：AI HOT {N}条 · Builder {N}位 + {N}个播客 · 数码 RSS {N}个来源

🔥 今日首选 / Today's Top Pick
    🎯 [选题标题 / Title]
    ⏱️ [30分钟 / 1小时 / 需要准备]
    💡 [1 句话理由 / one-line reason]

🤖 AI 选题 / AI Topics

1️⃣ [选题标题]
    📊 XX/50（可操作X 反差X 主角X 信息差X 传播X）
    ⏱️ [制作难度 / Effort]
    💡 [切入角度 / Angle]
    🖼️ [封面建议 / Cover idea]
    🔗 [url]

🔧 数码选题 / Tech Topics

1️⃣ [选题标题]
    📊 XX/40（AI工作流X 教程可操作X 新鲜感X 出圈力X）
    ⏱️ [制作难度 / Effort]
    💡 [切入角度 / Angle]
    🖼️ [封面建议 / Cover idea]
```

---

## 飞书推送设置 / Feishu Delivery Setup

本 skill 的 Builder 日报和选题报告通过飞书推送到私聊。以下是在 Hermes Agent 和 Codex 中配置飞书推送的方法。

This skill delivers both the Builder Digest and Topic Report to Feishu (Lark) private chat. Below are setup instructions for Hermes Agent and Codex.

### Hermes Agent

Hermes 内置飞书 Gateway，原生支持飞书消息投递。配置一次，所有 cron job 都能用。

Hermes has built-in Feishu Gateway support — set it up once and all cron jobs can deliver to Feishu.

#### Step 1：创建飞书应用 / Create Feishu App

1. 打开 [飞书开放平台](https://open.feishu.cn/app) / Open Feishu Open Platform
2. 创建企业自建应用 / Create a custom app
3. 获取 **App ID** 和 **App Secret** / Copy App ID and App Secret
4. 在「权限管理」中添加以下权限 / Add these permissions：
   - `im:message` — 发送消息 / Send messages
   - `im:message.p2p_msg:send` — 发送私聊消息
   - `im:message:send_as_bot` — 以 bot 身份发送
5. 发布应用并通过管理员审核 / Publish the app and get admin approval

#### Step 2：配置 Hermes Gateway / Configure Hermes Gateway

```bash
# 启动飞书 gateway 设置向导 / Start Feishu setup wizard
hermes gateway setup feishu
```

按提示填入 App ID 和 App Secret。或者手动编辑配置：

Or manually edit `~/.hermes/config.yaml`:

```yaml
gateway:
  platforms:
    feishu:
      enabled: true
      app_id: "cli_xxxxxxxxxxxx"
      app_secret: "xxxxxxxxxxxxxxxxxxxxxx"
```

**⚠️ 重要 / Important：** 必须设置环境变量允许所有用户访问，否则 bot 收不到消息：

```bash
# 在 ~/.hermes/.env 中添加 / Add to ~/.hermes/.env
GATEWAY_ALLOW_ALL_USERS=true
```

#### Step 3：启动 Gateway / Start Gateway

```bash
# 启动前确保没有旧进程 / Kill any old gateway process first
pkill -f "hermes gateway" 2>/dev/null

# 前台运行测试 / Test in foreground
hermes gateway run

# 或安装为后台服务 / Or install as background service
hermes gateway install
hermes gateway start
```

#### Step 4：获取飞书 chat_id / Get Your Feishu Chat ID

1. 在飞书中找到你的 bot 并发送一条消息 / Open Feishu and send a message to your bot
2. 运行以下命令获取 chat_id / Run this to get your chat_id：

```bash
hermes pairing list feishu
```

输出中会显示类似 `ou_xxxxxxxxxxxx`（用户 open_id）或 `oc_xxxxxxxxxxxx`（群聊 chat_id）的 ID。私聊用 `ou_` 开头的，群聊用 `oc_` 开头的。

The output shows either `ou_xxxxxxxxxxxx` (user private chat) or `oc_xxxxxxxxxxxx` (group chat). Use the `ou_` one for private messages.

#### Step 5：配置 Cron 投递 / Configure Cron Delivery

在 cron job 中把 `deliver` 设为你的飞书 chat_id：

```bash
# 私聊示例 / Private chat example
hermes cron create "0 9 * * *" \
  --prompt "Load xiaoge-daily-briefing. Run Part 1: Builder Digest." \
  --deliver "feishu:ou_xxxxxxxxxxxx"
```

### Codex

Codex 没有内置飞书 Gateway，但可以通过飞书 webhook 或 API 发送消息。两种方案：

Codex doesn't have a built-in Feishu Gateway. Two workarounds:

#### 方案 A：飞书 Webhook / Feishu Incoming Webhook（推荐 / Recommended）

1. 在飞书群中添加「自定义机器人」/ Add a custom bot to a Feishu group
2. 复制 webhook URL / Copy the webhook URL
3. 在 Codex 任务末尾用 curl 发送结果 / Append this to your Codex task:

```bash
# Replace with your webhook URL
curl -X POST "https://open.feishu.cn/open-apis/bot/v2/hook/xxxxx" \
  -H "Content-Type: application/json" \
  -d "{\"msg_type\":\"text\",\"content\":{\"text\":\"$(cat /tmp/report.md)\"}}"
```

#### 方案 B：飞书 Open API（私聊）/ Feishu Open API (Private Chat)

需要先获取 tenant_access_token：

```bash
# 1. Get token
APP_ID="cli_xxx"
APP_SECRET="xxx"
TOKEN=$(curl -s -X POST "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d "{\"app_id\":\"$APP_ID\",\"app_secret\":\"$APP_SECRET\"}" | python3 -c "import sys,json; print(json.load(sys.stdin)['tenant_access_token'])")

# 2. Send message to user (replace OPEN_ID)
curl -X POST "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"receive_id\":\"ou_xxxxxxxxxxxx\",\"msg_type\":\"text\",\"content\":\"{\\\"text\\\":\\\"Hello\\\"}\"}"
```

---

## Cron 配置 / Cron Setup

### Hermes Agent

两个 cron job，投递飞书私聊：

```
# Builder 日报
时间：0 9 * * *
toolsets: web, terminal

# 选题报告
时间：30 9 * * *
toolsets: web, terminal
```

### Codex

在 Codex 的 cron 或 scheduled task 中配置相同逻辑。Codex 不支持原生 cron，可配合系统 crontab：

```bash
# Builder 日报 9:00
0 9 * * * codex run "Load xiaoge-daily-briefing and follow-builders. Run Part 1: Builder Digest."

# 选题报告 9:30
30 9 * * * codex run "Load xiaoge-daily-briefing and follow-builders. Run Part 2: Topic Report."
```

## 约束 / Rules

- **全中文输出**，不输出原始 JSON 或英文数据转储
  All output in Chinese. Never dump raw JSON/English data.
- Builder 数据在 Part 1 输出，在 Part 2 仅用于评分加分
  Builder data: output in Part 1, scoring-only in Part 2.
- AI 选题只列过线 ≥37 的，数码 ≤3 条
  Only list AI topics ≥37, tech topics ≤3.
- 每条必带 ⏱️ 制作难度，Report 必有 🔥 今日首选
  Every topic must have effort estimate. Report must have top pick.
- 编号用 1️⃣ 2️⃣ 3️⃣
- 诚实打分不放水，飞书单条可读不啰嗦
  Honest scoring, single-message readable, no fluff.

## 版本历史 / Changelog

- V1.0（2026-07-07）：首次发布 / Initial release — 合并 Builder 日报 + 选题报告，支持 Hermes + Codex
