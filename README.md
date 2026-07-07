# 夏哥研究室 · 多领域每日选题系统

> Xiaoge Research Studio · Multi-Domain Daily Topic Discovery

[![Hermes Agent Skill](https://img.shields.io/badge/Hermes%20Agent-Skill-blue)](https://hermes-agent.nousresearch.com)
[![Codex Compatible](https://img.shields.io/badge/Codex-Compatible-green)](https://github.com/openai/codex)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.0-blue)](https://github.com/yuema4/xiaoge-daily-briefing)

小红书博主的每日选题自动化系统。一个框架，多领域复用。

A daily topic discovery system for Xiaohongshu content creators. One framework, multiple domains.

---

## 支持领域 / Supported Domains

| 领域 Domain | 数据源 Data Sources | Builder 日报 | 打分维度 |
|------------|-------------------|-------------|---------|
| 📡 AI 科技 | AI HOT + follow-builders + IT之家 + 9to5Mac | ✅ | 五维 + 数码四维 |
| 🎓 教育 | 芥末堆 + 中国教育报 + 多知网 + 36氪教育 | ❌ | 教育五维 + 工具二维 |
| 💼 商业 | 36氪 + 虎嗅 + 晚点 + TechCrunch | ❌ | 商业五维 |
| 📈 投资理财 | 东方财富 + 雪球 + 证监会 + 财联社 | ❌ | 投资五维 |

> 还支持**自定义领域**——告诉 agent 你的数据源和维度，自动适配。
> Custom domains supported — just tell the agent your sources and dimensions.

## 核心理念 / Philosophy

结构化打分是通用方法论——能出教程、有反差、有信息差的选题天然好传播。
变的只是「什么领域」的数据源和评分标准。

The scoring methodology is universal. What changes per domain is data sources and what "teachable" means.

## 使用方式 / Usage

### 加载 Skill / Load the Skill

```
# AI 科技（默认）
Load xiaoge-daily-briefing. Domain: AI. Run daily briefing.

# 教育
Load xiaoge-daily-briefing. Domain: Education. Run topic report.

# 商业
Load xiaoge-daily-briefing. Domain: Business. Run topic report.

# 投资理财
Load xiaoge-daily-briefing. Domain: Finance. Run topic report.
```

### 自定义领域 / Custom Domain

直接告诉 agent：

> 切换到自定义领域：餐饮探店。数据源是大众点评热榜 + 小红书本地热门。
> 五维：可拍性/有反差/有主角/信息差/能传播。

## 输出示例 / Sample Output

```
📹 今日选题 · 2026-07-08 · AI 科技

📊 数据源：AI HOT 47条 · Builder 26位 + 6个播客 · 数码 RSS 2个来源

🔥 今日首选
    🎯 Codex CLI 发布，AI 写代码进入终端时代
    ⏱️ 1小时
    💡 上手体验 + 和 Cursor 对比，评论区必炸

📝 AI 选题

1️⃣ OpenAI 悄悄更新了 GPT-5 免费层的限制
    📊 42/50（可操作8 反差7 主角9 信息差9 传播9）
    ⏱️ 30分钟
    💡 实测对比：免费和付费到底差多少
    🖼️ 对比截图 + "免费 vs 付费"大字标题
    🔗 https://...
```

## 依赖 / Dependencies

| 依赖 | 需要领域 | 说明 |
|------|---------|------|
| [follow-builders](https://github.com/zarazhangrui/follow-builders) | AI | Builder 动态数据，无需 API key |
| AI HOT API | AI | 公共接口，无需认证 |
| RSS feeds | 教育/商业/投资 | curl 拉取，全网免费 |

## 安装 / Install

### Hermes Agent

```bash
cd ~/.hermes/skills/social-media/
git clone https://github.com/zarazhangrui/follow-builders.git  # AI 领域需要
git clone https://github.com/yuema4/xiaoge-daily-briefing.git
```

### Codex

```bash
cd ~/.codex/skills/
git clone https://github.com/zarazhangrui/follow-builders.git
git clone https://github.com/yuema4/xiaoge-daily-briefing.git
```

## 飞书推送 / Feishu Delivery

详见 [SKILL.md](./SKILL.md) 飞书推送设置章节。支持 Hermes Gateway 和 Codex webhook/API 两种方式。

See SKILL.md for full Feishu setup guide. Both Hermes Gateway and Codex webhook/API supported.

## License

MIT
