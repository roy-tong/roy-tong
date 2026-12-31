# Roy Tong — OVO Lab 创立者

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center"><img src="assets/banner-terminal.svg" alt="Roy Tong — OVO Lab 创立者：Research. Build. Prove." width="100%"></p>

<p align="center">
  <a href="https://roy-tong.github.io/"><img alt="Roy Tong" src="https://img.shields.io/badge/Roy%20Tong-个人主页-0c0e0d?style=flat-square&labelColor=0c0e0d&color=e8e9e2"></a>
  <a href="https://roy-tong.github.io/ovo/"><img alt="OVO Lab" src="https://img.shields.io/badge/OVO%20Lab-Research%20%C2%B7%20Build%20%C2%B7%20Prove-0c0e0d?style=flat-square&labelColor=0c0e0d&color=c5ed70"></a>
  <a href="https://roy-tong.github.io/academic/"><img alt="OVO Lab Research" src="https://img.shields.io/badge/Research-Agent%20Economics-0c0e0d?style=flat-square&labelColor=0c0e0d&color=c5ed70"></a>
  <a href="https://roy-tong.github.io/ovo/verify/"><img alt="WASM Verifier" src="https://img.shields.io/badge/Verifier-浏览器%20WASM-0c0e0d?style=flat-square&labelColor=0c0e0d&color=ef714b"></a>
  <a href="https://roy-tong.github.io/ovo/llms.txt"><img alt="Agent manifest" src="https://img.shields.io/badge/Agent-llms.txt-0c0e0d?style=flat-square&labelColor=0c0e0d&color=89918b"></a>
</p>

你好，我是 **Roy Tong**。过去十年在金融风控数据、AI 视频和影像硬件里折腾过不少产品，也自己创过业、踩过坑。现在主要在做 **[OVO Lab](https://roy-tong.github.io/ovo/)**——一边琢磨 AI 时代「花了多少钱、到底值不值」这套新账该怎么算，一边写能直接上手的开源工具。

GitHub 上放着 **OVO Lab Research** 和 **OVO Lab Ventures** 背后的全部代码、bug 复现和可运行样例。

**最近折腾的几件事：**
- **为什么停掉旧的 AI 应用创业、去了一趟大疆、再回来做 OVO** — [看完整故事](https://roy-tong.github.io/notes/why-i-stopped-my-ai-app-to-build-ovo/)
- **翻完 110 多个开源 AI 计费工具** → 抓出 35 个工具反复踩进的 5 类算重钱 bug（最高虚高 2–5 倍），十几个修复已合进上游 — [看拆解实录](https://roy-tong.github.io/notes/one-message-three-charges/)
- **11 小时发了 73 条推文，换来 0 个新 Star** → 顺手抓出平台静默吞帖，把独立回读和「未定」态写进了 Growovo — [看翻车复盘](https://roy-tong.github.io/notes/growovo-why-growth-is-the-bottleneck/)

[个人博客](https://roy-tong.github.io/) · [OVO Lab 官网](https://roy-tong.github.io/ovo/) · [研究门户](https://roy-tong.github.io/academic/) · [X @elliwoodtong](https://x.com/elliwoodtong) · [Discord](https://discord.gg/UqrM8MCXb)

---

## 01 · OVO Lab Research（研究与学术）

**[OVO Lab Research](https://roy-tong.github.io/academic/)** 为自治 AI Agent 生态建立中立、可复现的经济度量框架、账单审计基准与组织治理理论。

- **Agent Economics（工作论文，投稿准备中）：** 研究多工具 Agent 工作流中的内生工具调用、任务级净经济估值与风险感知测量投入前沿（完整手稿与锁定复现包将于预印本上线后公开；尚未同行评审）。
- **AMSBench-R（开放基准筹备中）：** 证据条件下的 AI Agent 工具账单审计基准，区分合同允许性、独立交易核验与金额唯一性。
- **Agent 治理与运行时核验（`Study O1-Org`）：** 研究企业采购中的测量–执行互补性，以及乱序/重试条件下的流式状态与账单核验。
- **更多研究资料：** [研究门户](https://roy-tong.github.io/academic/) · [英文研究纲领简报](https://roy-tong.github.io/papers/agent-economics-research-agenda-2027/) · [开放度量标准](https://roy-tong.github.io/notes/agent-usage-measurement-standard/)

**研究与产品独立边界：** Verovo 是买方度量标准的工程实现，但 OVO Lab Research 的全部标准、基准与核验谓词均独立于 Verovo 成立。零厂商商业赞助；合成基准不冒充真实商业 ROI。

---

## 02 · OVO Lab Ventures（产品与商业）

**[OVO Lab Ventures](https://roy-tong.github.io/ovo/#products)** 构建 **AI 原生专业服务**（*不止于辅助，交付业务结果。*），现已收敛为 **「3 核心主线 + 1 独立创作者支线」**：

| 业务轨道 | 项目 | 角色与交付 | 当前状态 |
| --- | --- | --- | --- |
| 核心主线 1 | **[Verovo](https://github.com/roy-tong/verovo)** | AI 经济核验与优选目录（[![GitHub Stars](https://img.shields.io/github/stars/roy-tong/Verovo?style=flat-square)](https://github.com/roy-tong/Verovo/stargazers)）：核对 AI 与渠道账单、校验 `ovo.proof/1` 交付证明包（`CPAO`），零买榜费优选工具与信息源（`route-bench` / `content-audit`） | 开源旗舰（`v2.2.0`） |
| 核心主线 2 | **[Adovo](https://github.com/roy-tong/Adovo)** | 全渠道商业增长引擎：国内外 11 渠道买量策略与水分审计（`PACE`）、有机社媒与 B2B 外联回读（并入原 Growovo）、广告脚本与商品页改稿单、三层净毛利归因 | 工程预览（`v2.2.0`） |
| 核心主线 3 | **[Resovo](https://github.com/roy-tong/Resovo)** | 实证研究与知识工作台：24 源一手买手研究与七节点痛点主链（并入原 Askovo）、7 原语确定性科研防漂移内核、多源行业简报与静态 HTML Deck | 工程预览（`v1.4.0`） |
| 创作者支线 | **[Vidovo](https://github.com/roy-tong/Vidovo)** | 独立面向全景玩家与视频剪辑师的开源空间摄影与智能剪辑运行时（`Understand → Plan → Render`，内置 UEP 时间线引擎，交付 MP4 与 CapCut / Premiere / Resolve 工程） | 开源预览（`v1.25.7`） |

> **2026-12-27 产品线整合说明：** 原 **[Askovo](https://github.com/roy-tong/askovo)**（一手需求验证）并入 **Resovo**；原 **[Growovo](https://github.com/roy-tong/Growovo)**（有机社区、内容与 B2B 外联）并入 **Adovo**；原 **[Folovo](https://github.com/roy-tong/Folovo)** 营销素材与落地页能力并入 **Adovo**、深度研究与 HTML Deck 编译能力并入 **Resovo**。历史独立 CLI（`askovo`、`growovo`、`folovo`）保留向后兼容。

---

## 03 · 开源工程与复现基础设施

OVO Lab 各条主线共享开源契约、本地优先运行时与原生 Rust/WASM 确定性校验器，让每一次 Agent 声明都能离线重放：

- **Proof Bundle 与浏览器 WASM 离线核验** — 五态 `ovo.proof/1` 交付核验能力统一由 **Verovo** 对外提供（[浏览器在线校验](https://roy-tong.github.io/ovo/verify/)），底层共享契约与原生 Rust 运行时位于内部工作区 `roy-tong/ovo-lab`。
- **三种开放形态：** 本地优先 CLI、MCP Server 与原生 Agent Skill。

```bash
# Verovo — 核验供应商账单、交付证明包与工具优选
pipx install verovo && verovo review --sample

# Adovo — 全渠道商业增长试点（11 买量渠道 + 有机外联）
pip install "git+https://github.com/roy-tong/Adovo.git@v2.2.0" && adovo pilot demo

# Resovo — 市场实证与学术研究统一工作台
pip install "git+https://github.com/roy-tong/Resovo.git@v1.4.0" && resovo --version

# Vidovo — 空间摄影与全景智能剪辑（独立创作者支线）
pipx install vidovo && vidovo --version
```

**证据边界：** 除特别说明外，公开示例均为合成或公开脱敏材料。它们验证本地执行与证据处理，不证明客户采用、市场需求或已实现财务节省。

---

## 精选仓库与 Agent 工具目录

机器可读目录：<https://raw.githubusercontent.com/roy-tong/roy-tong/main/agent-tools.json>

路由 Skill：

```bash
gh skill preview roy-tong/roy-tong find-research-tool
gh skill install roy-tong/roy-tong find-research-tool --agent codex --scope user
```

其他公开工程与研究仓库：

- [Roy's AI Product Research Library](https://github.com/roy-tong/roy-tong.github.io)：个人主页（`roy-tong.github.io`）、OVO Lab Research 门户（`/academic/`）、公开写作与只读 `llms.txt`。
- [agent-tool-center](https://github.com/roy-tong/agent-tool-center)：研究、内容、材料与运营的第一方 Skill 与执行管线。
- [iRead Research Monitor](https://github.com/roy-tong/iRead)：持续信源发现与证据感知的研究更新。
- [Bilibili Video to Transcript](https://github.com/roy-tong/bilibili-transcript-pipeline)：带时间戳的 Markdown、SRT、ASR JSON、摘要与批量清单。
- [Research to Publish](https://github.com/roy-tong/research-to-publish)：有来源、可版本化的网站文章与发布回执。
- [个人知识库（私有）](https://chatgpt.com/space/page_93dc4eaebed48191a96f1844ceb5bece)：阅读笔记与来源索引（受限访问）。

---

## 正本事实与联系

- **Roy Tong**（`@roy-tong`）— 创业者与独立研究者；**OVO Lab** 创立者。
- **个人主页：** [roy-tong.github.io](https://roy-tong.github.io/) · **关于我：** [/about/](https://roy-tong.github.io/about/) · **联系：** [/support/](https://roy-tong.github.io/support/)
- **OVO Lab：** [roy-tong.github.io/ovo/](https://roy-tong.github.io/ovo/) · **OVO Lab Research：** [roy-tong.github.io/academic/](https://roy-tong.github.io/academic/) · **Agent 清单：** [agent-tools.json](https://roy-tong.github.io/ovo/agent-tools.json)
- **社区入口：** [X @elliwoodtong](https://x.com/elliwoodtong) · [OVO Lab Discord](https://discord.gg/UqrM8MCXb) · [English](README.md)
