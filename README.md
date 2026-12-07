# Hi, I'm aihai12138

后端开发 / 数据工程

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)](https://git-scm.com/)

## 关于我

写 Python 和 SQL，主要做数据相关的活。喜欢那种能用数据把问题说清楚的事情，所以业余时间做了下面这些项目。

- 技术栈：Python · SQLite · pandas · Streamlit · FastAPI · Docker
- 关注方向：数据处理、可复现的分析方法、把混乱的原始数据整理成能用的结论

## 项目

### [Agent Skill Radar](https://github.com/aihai12138/agent-skill-radar)

给 Agent Skill 生态做发现、整理和质检的工具。

- 采集 132 个公开仓库的 667 个真实 `SKILL.md`，按完整正文 / 说明片段 / 仅索引三档如实标注
- 用途分类 + 热度加权排序，每条配大白话介绍和风险证据；只做静态分析，不执行外部脚本
- 交付两层：给人看的 Streamlit 看板与技能目录，给 Agent 用的可安装 skill 包
- 人工标注 30 个样本对照规则，分类一致率 36.7%、风险一致率 56.7%——误差和局限都保留在报告里

[项目地址](https://github.com/aihai12138/agent-skill-radar) · [技能目录](https://github.com/aihai12138/agent-skill-radar/blob/main/CATALOG.md)

### [Tech Trend Radar](https://github.com/aihai12138/tech-trend-radar)

用公开数据判断技术生命周期阶段的研究工具包。

- 采集 GitHub / Stack Overflow / npm / Hacker News 四个公开 API，回填 60 个月、1051 条数据
- 特征工程 + 五阶段信号融合判定，每条结论附带证据链
- 滚动回测 + 单信号对照 + 样本外分层：在 87 个配对样本上融合 59.8%、单信号 64.4%——结论是融合没跑赢单信号
- 修正了命中率统计口径（弃权误算成判错、代理样本循环论证），假设被推翻和修正的过程都保留在报告里

[项目地址](https://github.com/aihai12138/tech-trend-radar) · [过程记录](https://github.com/aihai12138/tech-trend-radar/blob/main/docs/blog.md)

## 数据

| 项目 | 来源仓库 | 数据规模 | 验证观测 |
|---|---:|---:|---:|
| Agent Skill Radar | 132 | 667 个技能 | 30 个人工标注 |
| Tech Trend Radar | 2 | 1051 条数据点 | 520 个观测点 |

## 技能

| 领域 | 技术 |
|---|---|
| 语言 | Python · SQL · Bash |
| 后端 / 数据 | FastAPI · SQLite · pandas · numpy |
| 可视化 | Streamlit · Plotly |
| 工程化 | Docker · Docker Compose · Git |

## 联系

GitHub: [@aihai12138](https://github.com/aihai12138)

如果觉得项目有用，欢迎 Star。
