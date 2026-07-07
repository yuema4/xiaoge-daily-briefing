# 夏哥研究室 · 每日选题系统

[![Hermes Agent Skill](https://img.shields.io/badge/Hermes%20Agent-Skill-blue)](https://hermes-agent.nousresearch.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

小红书 AI 博主「夏哥研究室」的每日选题自动化系统。每天早上自动运行，帮你从 AI 行业动态中筛选最适合拍成视频的选题。

## 它能做什么

每天早上自动生成两条推送：

| 时间 | 内容 | 说明 |
|------|------|------|
| 9:00 | 👀 Builder 日报 | 26 位 AI 建造者最新动态，10 条精选 |
| 9:30 | 📹 选题报告 | AI + 数码选题打分，附封面建议和制作难度 |

## 核心理念

> 追踪真正做产品的人（builders），用结构化打分筛选选题——能出教程、有反差、有信息差的优先。

## 打分体系

### AI 选题 · 五维打分（满分 50）

| 维度 | 核心问题 |
|------|----------|
| 可操作 | 能不能变教程/工作流？ |
| 有反差 | 有反直觉瞬间？ |
| 有主角 | 清晰公司/产品/人物？ |
| 信息差 | 普通人不知道但该知道？ |
| 能传播 | 会转发/评论站队？ |

≥37 分出选题卡，可操作 ≤4 直接淘汰。

### 数码选题 · 四维筛选（满分 40）

| 维度 | 核心问题 |
|------|----------|
| AI 工作流 | 能嵌入 AI 工作流教学？ |
| 教程可操作 | 能拍成教程？观众能跟做？ |
| 新鲜感 | 新品窗口期 / 没人做过的技巧？ |
| 出圈力 | 不关心科技的人会点进来吗？ |

## 依赖

- **[follow-builders](https://github.com/zarazhangrui/follow-builders)** — AI Builder 数据源（26 位 + 6 个播客，无需 API key）
- **AI HOT API** — AI 新闻聚合（公共接口，无需认证）
- **Hermes Agent** — 运行环境和飞书推送

## 安装

1. 安装 [Hermes Agent](https://hermes-agent.nousresearch.com)
2. 安装依赖 skill：

```bash
# 安装 follow-builders
cd ~/.hermes/skills/social-media/
git clone https://github.com/zarazhangrui/follow-builders.git

# 安装本 skill
git clone https://github.com/yuema4/xiaoge-daily-briefing.git
```

3. 配置飞书推送（需要飞书 Gateway）：

```bash
hermes gateway setup feishu
```

4. 配置 cron 定时任务，参考 SKILL.md 中的 Cron 配置部分。

## 输出示例

```
📹 今日选题 · 2026-07-08

📊 数据源：AI HOT 47条 · Builder 26位 + 6个播客 · 数码 RSS 2个来源

🔥 今日首选
    🎯 Codex CLI 发布，AI 写代码进入终端时代
    ⏱️ 1小时
    💡 上手体验 + 和 Cursor 对比，评论区必炸

🤖 AI 选题

1️⃣ OpenAI 悄悄更新了 GPT-5 免费层的限制
    📊 42/50（可操作8 反差7 主角9 信息差9 传播9）
    ⏱️ 30分钟
    💡 实测对比：免费和付费到底差多少
    🖼️ 对比截图 + "免费 vs 付费"大字标题
    🔗 https://...
```

## License

MIT
