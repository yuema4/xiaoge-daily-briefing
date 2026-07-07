---
name: xiaoge-daily-briefing
description: 小红书博主多领域每日选题系统。AI/教育/商业/投资四大预设领域，五维打分筛选，卡片式输出，支持 Hermes + Codex 飞书推送。Use when the user wants daily topic discovery for video content creation. Switch domains with /domain command.
version: 2.0.0
author: 夏哥研究室
license: MIT
platforms: [hermes, codex]
metadata:
  hermes:
    tags: [xiaohongshu, content, topic-scoring, multi-domain, ai, education, business, finance]
    related_skills: [follow-builders]
---

# 夏哥研究室 · 多领域每日选题系统

> Xiaoge Research Studio · Multi-Domain Daily Topic Discovery

小红书博主的每日选题自动化系统。支持 **AI科技、教育、商业、投资理财** 四大预设领域，
一键切换数据源和打分维度。一个框架，多领域复用。

A multi-domain topic discovery system for Xiaohongshu video creators.
Switch between AI/Tech, Education, Business, and Finance domains.
Same scoring framework, domain-adapted data sources and dimensions.

## 核心理念 / Philosophy

结构化打分是通用方法论——能出教程、有反差、有信息差的选题天然好传播。
变的只是「什么算可操作」「什么是信息差」。本 skill 把方法论和领域解耦，
切换领域 = 切换数据源 + 微调评分维度核心问题。

The scoring methodology is universal — teachable, counterintuitive, information-dense topics
perform best. What changes per domain is what "teachable" and "information gap" mean.
This skill decouples methodology from domain: switch domain = switch data sources + tweak dimension questions.

---

## 领域配置 / Domain Configuration

在 skill 加载时告诉 agent 当前领域。默认 AI 科技。领域决定数据源和评分维度。

Specify the domain when loading this skill. Default: AI/Tech. Domain determines data sources and scoring.

### 📡 AI 科技 / AI & Tech（默认）

| 项目 | 内容 |
|------|------|
| 数据源 | AI HOT API + follow-builders（26 位 Builder + 6 播客）+ IT之家 RSS + 9to5Mac RSS |
| Part 1 | ✅ Builder 日报（AI 领域专属） |
| Part 2 | AI 五维 + 数码四维打分 |
| 适用 | AI/科技/数码博主 |

**AI 五维 / Five Dimensions（满分 50，≥37 出卡）：**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | 可操作 | 能不能变教程/工作流？ | 纯吃瓜新闻 | 手把手教程素材 |
| 2 | 有反差 | 有反直觉瞬间？ | 平淡发布 | 反转/打脸/反常识 |
| 3 | 有主角 | 清晰公司/产品/人物？ | 模糊统计 | 知名公司 vs 知名公司 |
| 4 | 信息差 | 普通人不知道但该知道？ | 常识 | 冷知识/独家视角 |
| 5 | 能传播 | 会转发/评论站队？ | 没人讨论 | 评论区必炸 |

**数码四维 / Tech Dimensions（满分 40，≥28 出卡，≤3 条）：**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | AI 工作流 | 能嵌入 AI 工作流教学？ | 纯硬件/无关 | 完整 AI 工作流展示 |
| 2 | 教程可操作 | 能拍成教程？观众能跟做？ | 纯开箱展示 | 手把手，看完就会 |
| 3 | 新鲜感 | 新品窗口期 / 独家技巧？ | 被拍烂的老技巧 | 新品 48h / 独家发现 |
| 4 | 出圈力 | 不关心科技的人会点进来吗？ | 纯参数极客向 | 生活场景共鸣 |

### 🎓 教育 / Education

| 项目 | 内容 |
|------|------|
| 数据源 | 芥末堆 RSS (jiemodui.com) + 中国教育报 + 多知网 + 36氪教育频道 RSS |
| Part 1 | ❌ 无（教育无 Builder 动态） |
| Part 2 | 教育五维 + 教育工具二维打分 |
| 适用 | 教育/学习方法/考试/育儿博主 |

**教育五维（满分 50，≥37 出卡）：**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | 可操作 | 能变成学习法/教学视频？ | 纯政策公告 | 看完就能用的方法 |
| 2 | 有反差 | 颠覆传统教育认知？ | 老生常谈 | 反转常识的教育发现 |
| 3 | 有主角 | 名师/名校/新政策/爆款课程？ | 模糊趋势 | 具体的人和事 |
| 4 | 信息差 | 家长/学生不知道但该知道？ | 公开信息 | 升学/考试/留学冷知识 |
| 5 | 能传播 | 家长群/学生群必转？ | 没人讨论 | 家长圈炸锅 |

**教育工具二维（满分 20，≥14 出卡，≤3 条）：**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | 实操性 | 能拍成教程？观众能跟做？ | 纯概念 | 手把手，看完就会 |
| 2 | 新鲜感 | 新工具/新方法/新政策？ | 被拍烂了 | 24h 内新发布 |

### 💼 商业 / Business

| 项目 | 内容 |
|------|------|
| 数据源 | 36氪 RSS (36kr.com/feed) + 虎嗅 RSS + 晚点 LatePost + TechCrunch RSS |
| Part 1 | ❌ 无 |
| Part 2 | 商业五维打分 |
| 适用 | 商业分析/创业/公司故事/营销博主 |

**商业五维（满分 50，≥37 出卡）：**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | 可操作 | 能总结成方法论/框架？ | 纯新闻通稿 | 可复用的商业模型 |
| 2 | 有反差 | 反常识的商业结果？ | 平淡财报 | 大跌眼镜的逆袭/翻车 |
| 3 | 有主角 | 清晰公司/创始人/产品？ | 行业统计 | 瑞幸 vs 星巴克级别 |
| 4 | 信息差 | 圈外人不知道的行业内幕？ | 公开财报 | 供应链/定价/渠道秘辛 |
| 5 | 能传播 | 打工人/创业者会转发？ | 没人讨论 | 朋友圈刷屏 |

### 📈 投资理财 / Finance

| 项目 | 内容 |
|------|------|
| 数据源 | 东方财富 RSS + 雪球热帖 + 证监会公告 + 财联社 RSS |
| Part 1 | ❌ 无 |
| Part 2 | 投资五维打分 |
| 适用 | 理财/基金/股票/财经博主 |
| ⚠️ | **所有输出必须加风险提示：「本文不构成投资建议，投资有风险，入市需谨慎」** |

**投资五维（满分 50，≥37 出卡）：**

| # | 维度 | 核心问题 | 0 分 | 10 分 |
|---|------|----------|------|--------|
| 1 | 可操作 | 能总结成理财方法/策略？ | 纯行情播报 | 可执行的资产配置方案 |
| 2 | 有反差 | 反直觉的市场现象？ | 平淡涨跌 | "所有人看多时暴跌" |
| 3 | 有主角 | 清晰标的/基金经理/政策？ | 模糊概念 | 具体基金/股票/人物 |
| 4 | 信息差 | 散户不知道的机构逻辑？ | 公开信息 | 机构调仓/政策预判逻辑 |
| 5 | 能传播 | 基民/股民会转发讨论？ | 没人关心 | 评论区分两派互掐 |

---

## 数据拉取 / Data Fetching

### AI 科技（默认）

```bash
# Part 1: Builder 数据
node ~/.hermes/skills/social-media/follow-builders/scripts/prepare-digest.js 2>/dev/null

# Part 2: AI 资讯
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
since=$(date -u -v-24H '+%Y-%m-%dT%H:%M:%SZ')
curl -sH "User-Agent: $UA" "https://aihot.virxact.com/api/public/items?mode=selected&since=$since&take=50"

# Part 2: 数码资讯
curl -sL --max-time 10 'https://www.ithome.com/rss/' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -30
curl -sL --max-time 10 'https://9to5mac.com/feed/' | grep -oE '<title>[^<]{10,80}</title>' | sed 's/<[^>]*>g' | head -15
```

### 教育

```bash
# 芥末堆
curl -sL --max-time 10 'https://www.jiemodui.com/feed' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -20
# 36氪教育频道
curl -sL --max-time 10 'https://36kr.com/feed?cid=10' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -15
# 多知网
curl -sL --max-time 10 'https://www.duozhi.com/feed' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -10
```

### 商业

```bash
# 36氪
curl -sL --max-time 10 'https://36kr.com/feed' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -30
# 虎嗅
curl -sL --max-time 10 'https://www.huxiu.com/rss/0.xml' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -20
# TechCrunch
curl -sL --max-time 10 'https://techcrunch.com/feed/' | grep -oE '<title>[^<]{10,80}</title>' | sed 's/<[^>]*>g' | head -10
```

### 投资理财

```bash
# 东方财富
curl -sL --max-time 10 'https://finance.eastmoney.com/a/czqyw.html' | grep -oE '<title>[^<]+</title>' | sed 's/<[^>]*>g' | head -30
# 财联社
curl -sL --max-time 10 'https://www.cls.cn/api/sw?app=CailianpressWeb&os=web&sv=8.4.6' | python3 -c "import sys,json; [print(i['title']) for i in json.load(sys.stdin).get('data',{}).get('roll_data',[])[:20]]" 2>/dev/null
# 雪球热帖（web 搜索替代）
curl -sL --max-time 10 'https://xueqiu.com/' -H 'User-Agent: Mozilla/5.0' | grep -oE '"[^"]{10,60}"' | head -15
```

---

## 工作流 / Workflow

### Part 1: Builder 日报（仅 AI 科技领域，9:00）

> 教育/商业/投资领域跳过此 Part，直接从 Part 2 开始。

拉 follow-builders 数据 → 互动量 + 信息密度排序 → 取 10 条 → 卡片式输出。

```
👀 Builder 日报 · {日期}

1️⃣ [Builder 名]
   [1 句话核心观点]
   🔥 {互动量}

...（共 10 条）

🎙️ 播客速览
🎧 [播客名] — [标题] — [1-2 句核心观点]
```

### Part 2: 选题报告（所有领域，9:30）

#### Step 1：拉数据

根据当前领域执行对应的数据拉取命令（见上方数据拉取章节）。

#### Step 2：安全审核

直接淘汰：政治敏感 / 平台违禁 / 审查风险社会热点。
投资领域额外过滤：不做个股推荐、不做涨跌预测、不喊单。

#### Step 3：领域打分

根据当前领域的五维打分表逐条打分。硬门槛：
- 可操作 ≤4 → 直接淘汰
- AI 领域：≥3 Builder 讨论同一话题 → 信息差+1、能传播+1
- 教育/商业/投资领域：不适用 Builder 硬配合
- 系列化（能做 3 期以上）→ +2，标注「📺 系列化」

#### Step 4：输出（卡片式，当前领域语言）

```
📹 今日选题 · {日期} · {领域}

📊 数据源：{来源列表及条数}

🔥 今日首选
    🎯 [选题标题]
    ⏱️ [30分钟 / 1小时]
    💡 [1 句话理由]

📝 {领域}选题

1️⃣ [选题标题]
    📊 XX/50（维度1=X 维度2=X 维度3=X 维度4=X 维度5=X）
    ⏱️ [制作难度]
    💡 [切入角度]
    🖼️ [封面建议]
    🔗 [url]
```

> 投资领域结尾强制加：⚠️ 本文不构成投资建议。投资有风险，入市需谨慎。

---

## 自定义领域 / Custom Domain

用户可以告诉 agent："切换到自定义领域，数据源是 XXX RSS，五维改为……"

Agent 会按以下流程适配：

1. 记录数据源（RSS URL 或 API endpoint）
2. 调整五维打分表的核心问题措辞
3. 保持硬门槛（可操作 ≤4 淘汰）和系列化规则不变
4. 输出格式保持一致

示例："我要做一个「餐饮探店」领域，数据源是大众点评 + 小红书本地热门，五维改为：可拍性（好不好拍）、有反差（踩雷/惊喜）、有主角（具体餐厅/主厨）、信息差（本地人才知道的店）、能传播（会收藏打卡）"

---

## 飞书推送设置 / Feishu Delivery Setup

### Hermes Agent

#### Step 1：创建飞书应用

1. 打开 [飞书开放平台](https://open.feishu.cn/app)，创建企业自建应用
2. 获取 **App ID** 和 **App Secret**
3. 添加权限：`im:message`、`im:message.p2p_msg:send`、`im:message:send_as_bot`
4. 发布应用并通过管理员审核

#### Step 2：配置 Gateway

```bash
hermes gateway setup feishu
```

或手动编辑 `~/.hermes/config.yaml`：

```yaml
gateway:
  platforms:
    feishu:
      enabled: true
      app_id: "cli_xxxxxxxxxxxx"
      app_secret: "xxxxxxxxxxxxxxxxxxxxxx"
```

**⚠️ 必须设置：**

```bash
# 在 ~/.hermes/.env 中添加
GATEWAY_ALLOW_ALL_USERS=true
```

#### Step 3：启动

```bash
pkill -f "hermes gateway" 2>/dev/null  # 杀旧进程
hermes gateway run                      # 前台测试
# 或 hermes gateway install && hermes gateway start  # 后台服务
```

#### Step 4：获取 chat_id

在飞书给 bot 发一条消息，然后：

```bash
hermes pairing list feishu
```

输出中的 `ou_xxxxxxxxxxxx` 即为私聊 chat_id。

#### Step 5：配置 Cron

```bash
# Builder 日报（仅 AI 领域）
hermes cron create "0 9 * * *" \
  --prompt "Load xiaoge-daily-briefing. Domain: AI. Run Part 1: Builder Digest." \
  --deliver "feishu:ou_xxxxxxxxxxxx"

# 选题报告
hermes cron create "30 9 * * *" \
  --prompt "Load xiaoge-daily-briefing. Domain: AI. Run Part 2: Topic Report." \
  --deliver "feishu:ou_xxxxxxxxxxxx"
```

### Codex

Codex 无内置飞书 Gateway，两种替代方案：

**方案 A：飞书 Webhook（推荐）**
在飞书群添加自定义机器人 → 复制 webhook URL → 任务末尾 curl 发送：

```bash
curl -X POST "https://open.feishu.cn/open-apis/bot/v2/hook/xxxxx" \
  -H "Content-Type: application/json" \
  -d '{"msg_type":"text","content":{"text":"你的报告内容"}}'
```

**方案 B：飞书 Open API（私聊）**

```bash
# 获取 token
TOKEN=$(curl -s -X POST "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d '{"app_id":"cli_xxx","app_secret":"xxx"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['tenant_access_token'])")

# 发送消息
curl -X POST "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"receive_id":"ou_xxxxxxxxxxxx","msg_type":"text","content":"{\"text\":\"你的报告内容\"}"}'
```

---

## 约束 / Rules

- **全中文输出**，不输出原始 JSON 或英文数据转储
- Builder 日报仅 AI 领域输出
- 选题只列过线的，AI 数码 ≤3 条
- 每条必带 ⏱️ 制作难度，报告必有 🔥 今日首选
- 编号用 1️⃣ 2️⃣ 3️⃣
- 诚实打分不放水，单条消息可读不啰嗦
- 投资领域强制风险提示

## 版本历史 / Changelog

- V2.0（2026-07-07）：多领域重构 — 新增教育/商业/投资三领域 + 自定义领域支持
- V1.0（2026-07-07）：首次发布，AI 科技领域 Builder 日报 + 选题报告
