# Roy Tong · OVO Lab

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center"><img src="assets/banner-terminal.svg" alt="OVO Lab — AI 原生专业服务" width="100%"></p>

<p align="center">
  <a href="https://pypi.org/project/askovo/"><img alt="PyPI askovo" src="https://img.shields.io/badge/pypi-askovo-0b1210?style=flat-square&labelColor=0b1210&color=8ef0b8"></a>
  <a href="https://pypi.org/project/growovo/"><img alt="PyPI growovo" src="https://img.shields.io/badge/pypi-growovo-0b1210?style=flat-square&labelColor=0b1210&color=8ef0b8"></a>
  <a href="https://pypi.org/project/verovo/"><img alt="PyPI verovo" src="https://img.shields.io/badge/pypi-verovo-0b1210?style=flat-square&labelColor=0b1210&color=8ef0b8"></a>
  <a href="https://github.com/roy-tong?tab=repositories"><img alt="Open source" src="https://img.shields.io/badge/open%20source-4%20directions-0b1210?style=flat-square&labelColor=0b1210&color=ffc85a"></a>
  <a href="https://roy-tong.github.io/ovo/llms.txt"><img alt="Agent manifest" src="https://img.shields.io/badge/agent-manifest-0b1210?style=flat-square&labelColor=0b1210&color=79a88d"></a>
</p>

**OVO Lab — AI 原生专业服务。**  
**不止于辅助，交付业务结果。**

我做 OVO Lab，一家 AI 原生专业服务工作室。我们承担那些模型越强、仍然需要真实数据、渠道授权、独立核验或长期经营状态的专业工作——不是再卖一个 Agent 工具。

[官网](https://roy-tong.github.io/ovo/) · [案例](https://roy-tong.github.io/ovo/cases.html) · [llms.txt](https://roy-tong.github.io/ovo/llms.txt) · [X @elliwoodtong](https://x.com/elliwoodtong) · [Discord](https://discord.gg/UqrM8MCXb)

## 我们选择什么工作

只做能够充分利用基础模型和通用 Agent 的能力、但仅凭通用智能难以长期、稳定、经济地完成业务交付的专业工作。四项条件：**AI 杠杆**、**结构性差异**、**完整交付**、**复利经济**。

| 方向 | 交付什么 | 当前阶段 |
| --- | --- | --- |
| **[Verovo](https://github.com/roy-tong/verovo)** | AI 经济核验与财务运营：把 AI 支出核到实际任务，一次一个供应商、一个账期 | 首发验证 |
| **[Growovo](https://github.com/roy-tong/Growovo)** | 收入增长与 B2B 销售开发：交付合格商机或实际到会，不以发送量计成功 | 挑战实验 |
| **[Askovo](https://github.com/roy-tong/askovo)** | 实证研究与需求验证：一手证据、反例与可复审的产品决定 | 专项研究 |
| **[Folovo](https://github.com/roy-tong/Folovo)** | 专业信息与内容运营：证据支撑的选题、大纲与平台成稿 | Early preview，暂不可委托 |

每个方向都能独立使用，也都是开源项目。共享层是 `ovo-lab`：任务合同、执行轨迹、证据账本与验收。

## 我们不做什么

通用 Coding Agent、作为独立产品的普通 QA、通用浏览器自动化、Prompt 与工作流生成、通用 Deep Research、通用写作/翻译/设计、通用 SQL 与数据分析、通用虚拟助理、完整高管岗位、持证执业与法定签字、传统物理劳动。

QA 保留为内部质量保障能力。我们不为每一个职业重造一套 Agent，只建设模型之外仍然成立的专业资产。

## 证据边界

除特别说明外，公开示例均为合成或公开脱敏材料。它们验证本地执行与证据处理，不证明客户采用、市场需求或业务增长。平台动作不是业务结果；供应商导出不是独立买方证据；潜在节省不是已实现节省。

## 从一件真实任务开始

```bash
# Verovo — 核验一个供应商账期
pipx install verovo
verovo review --sample

# Growovo — 执行一小批授权获客
pipx install growovo
mkt demo

# Askovo — 验证一项产品决定
pipx install askovo
askovo demo
```

Folovo 处于 early preview。委托内容工作前，先看[产品页](https://roy-tong.github.io/ovo/folovo/)。

## 目录与其他工具

机器可读目录：<https://raw.githubusercontent.com/roy-tong/roy-tong/main/agent-tools.json>

路由 Skill：

```bash
gh skill preview roy-tong/roy-tong find-research-tool
gh skill install roy-tong/roy-tong find-research-tool --agent codex --scope user
```

目录中的其他工具：

- [iRead Research Monitor](https://github.com/roy-tong/iRead)：持续信源发现与证据感知的研究更新。
- [Bilibili Video to Transcript](https://github.com/roy-tong/bilibili-transcript-pipeline)：带时间戳的 Markdown、SRT、ASR JSON、摘要与批量清单。
- [Research to Publish](https://github.com/roy-tong/research-to-publish)：有来源、可版本化的网站文章，以及公众号/小红书交付包。
- [Roy's AI Product Research Library](https://github.com/roy-tong/roy-tong.github.io)：关于 AI Agent、具身智能、智能硬件与商业化的公开写作。
- [个人知识库（私有）](https://chatgpt.com/space/page_93dc4eaebed48191a96f1844ceb5bece)：我的阅读笔记与来源索引，仅限有权访问的 ChatGPT 账号。

## 正本事实

Roy Tong（@roy-tong）是产品研究者与构建者。OVO Lab 是他的 AI 原生专业服务工作室。

- Verovo — AI 经济核验与财务运营
- Growovo — 收入增长与 B2B 销售开发
- Askovo — 实证研究与需求验证
- Folovo — 专业信息与内容运营（early preview）

[官网](https://roy-tong.github.io/ovo/) · [Agent 清单](https://roy-tong.github.io/ovo/agent-tools.json) · [English](README.md)
