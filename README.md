# 夏哥研究室 · 每日选题系统

> Xiaoge Research Studio · Daily Topic Discovery System

[![Hermes Agent Skill](https://img.shields.io/badge/Hermes%20Agent-Skill-blue)](https://hermes-agent.nousresearch.com)
[![Codex Compatible](https://img.shields.io/badge/Codex-Compatible-green)](https://github.com/openai/codex)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

小红书 AI 博主「夏哥研究室」的每日选题自动化系统。

A daily content discovery system for AI/tech video creators. Runs every morning to find and score the best video topics.

---

## 它能做什么 / What It Does

每天早上自动生成两条推送 / Two automated daily briefings:

| 时间 Time | 内容 Content | 说明 Description |
|-----------|-------------|------------------|
| 9:00 | 👀 Builder 日报 | 26 位 AI 建造者最新动态，10 条精选 / 26 top AI builders, 10 highlights |
| 9:30 | 📹 选题报告 | AI + 数码选题打分，附封面建议和制作难度 / Scored topic cards with cover ideas |

## 核心理念 / Philosophy

> 追踪真正做产品的人（builders），用结构化打分筛选选题——能出教程、有反差、有信息差的优先。

> Follow builders with original opinions. Score with structure — prioritize topics that are teachable, counterintuitive, and information-dense.

## 打分体系 / Scoring Framework

### AI 选题 · 五维打分 / Five Dimensions (满分/Total 50)

| 维度 Dimension | 核心问题 Key Question |
|---------------|---------------------|
| 可操作 Actionable | 能不能变教程/工作流？Can it become a tutorial? |
| 有反差 Surprising | 有反直觉瞬间？Is there a counterintuitive angle? |
| 有主角 Has a Hero | 清晰公司/产品/人物？Clear protagonist? |
| 信息差 Info Gap | 普通人不知道但该知道？Insider knowledge? |
| 能传播 Shareable | 会转发/评论站队？Will people share it? |

≥37 分出选题卡 / ≥37 → topic card. 可操作 ≤4 直接淘汰 / Actionable ≤4 → auto-reject.

### 数码选题 · 四维筛选 / Four Dimensions (满分/Total 40)

| 维度 Dimension | 核心问题 Key Question |
|---------------|---------------------|
| AI 工作流 AI Workflow | 能嵌入 AI 工作流教学？Fits into AI workflow tutorial? |
| 教程可操作 Teachable | 能拍成教程？观众能跟做？Can viewers follow along? |
| 新鲜感 Freshness | 新品窗口期 / 没人做过的技巧？New release / undiscovered trick? |
| 出圈力 Broad Appeal | 不关心科技的人会点进来吗？Non-tech people would click? |

## 依赖 / Dependencies

| 依赖 Dependency | 说明 Note |
|----------------|----------|
| [follow-builders](https://github.com/zarazhangrui/follow-builders) | AI Builder 数据源 / Builder data feed（26 builders + 6 podcasts，no API key needed） |
| AI HOT API | 公共接口 / Public API：`aihot.virxact.com/api/public/items` |
| 网络访问 / Network | curl 拉数码 RSS / IT之家, 9to5Mac |

## 安装 / Install

### Hermes Agent

```bash
# 安装 follow-builders
cd ~/.hermes/skills/social-media/
git clone https://github.com/zarazhangrui/follow-builders.git

# 安装本 skill
git clone https://github.com/yuema4/xiaoge-daily-briefing.git
```

### Codex

```bash
# 安装到 Codex skills 目录
cd ~/.codex/skills/
git clone https://github.com/zarazhangrui/follow-builders.git
git clone https://github.com/yuema4/xiaoge-daily-briefing.git
```

然后在 Codex 会话中说：

> Load `xiaoge-daily-briefing` and `follow-builders`. Run the daily briefing workflow.

## Cron 配置 / Cron Setup

Builder 日报 9:00 + 选题报告 9:30，投递飞书私聊。详见 SKILL.md 的 Cron 配置部分。

See SKILL.md for detailed cron configuration. Two jobs: Builder Digest at 9:00, Topic Report at 9:30.

## 输出示例 / Sample Output

```
📹 今日选题 · 2026-07-08

📊 数据源：AI HOT 47条 · Builder 26位 + 6个播客 · 数码 RSS 2个来源
         Sources: AI HOT 47 items · 26 Builders + 6 Podcasts · 2 RSS feeds

🔥 今日首选 / Today's Top Pick
    🎯 Codex CLI 发布，AI 写代码进入终端时代
    ⏱️ 1小时 / 1 hour
    💡 上手体验 + 和 Cursor 对比，评论区必炸

🤖 AI 选题 / AI Topics

1️⃣ OpenAI 悄悄更新了 GPT-5 免费层的限制
    📊 42/50（可操作8 反差7 主角9 信息差9 传播9）
    ⏱️ 30分钟 / 30 min
    💡 实测对比：免费和付费到底差多少
    🖼️ 对比截图 + "免费 vs 付费"大字标题
    🔗 https://...
```

## License

MIT
