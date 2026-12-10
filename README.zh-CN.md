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

我是 **Roy Tong**，一名创业者与独立研究者。我关注 AI 如何改变生产方式、专业能力和商业组织，并通过 **[OVO Lab](https://roy-tong.github.io/ovo/)** 持续开展研究、构建产品和验证真实价值。

GitHub 是 OVO Lab 两条互补支柱——**OVO Lab Research（研究与学术）**与 **OVO Lab Ventures（产品与商业）**——共同的公开工程档案与复现证据入口。

[个人主页](https://roy-tong.github.io/) · [OVO Lab 官网](https://roy-tong.github.io/ovo/) · [OVO Lab Research](https://roy-tong.github.io/academic/) · [X @elliwoodtong](https://x.com/elliwoodtong) · [Discord](https://discord.gg/UqrM8MCXb)

---

## 01 · OVO Lab Research（研究与学术）

**[OVO Lab Research](https://roy-tong.github.io/academic/)** 为自治 AI Agent 生态建立中立、可复现的经济度量框架、账单审计基准与组织治理理论。

- **Agent Economics（旗舰工作论文 `v7.8` 已冻结）：** 基于 16 个主模型端点、12,414 次精确去重执行，构建内生工具调用、Partial NEV 与双风险最优测量前沿（`11/11` 零共享代码复算通过；真实企业财务 `Basis C = NA`；尚未同行评审）。
- **AMSBench-R（`v2.0` 研究稿）：** 证据条件下的 AI Agent 工具账单审计基准，包含 216 个证据递进视图与 24 组同签名反结论配对。
- **Agent 治理与运行时系统（`Study O1-Org` / Write-Mutation Barrier）：** 证明采购中的测量–执行互补性，并在乱序/重复事件下绑定调用、状态提交与账单行。
- **更多研究资料：** [研究门户](https://roy-tong.github.io/academic/) · [2027–2028 英文研究纲领](https://roy-tong.github.io/papers/agent-economics-research-agenda-2027/) · [开放度量标准](https://roy-tong.github.io/notes/agent-usage-measurement-standard/)

**研究与产品独立边界：** Verovo 是买方度量标准的工程实现，但 OVO Lab Research 的全部标准、基准与核验谓词均独立于 Verovo 成立。零厂商商业赞助；合成基准不冒充真实商业 ROI。

---

## 02 · OVO Lab Ventures（产品与商业）

**[OVO Lab Ventures](https://roy-tong.github.io/ovo/#products)** 构建 **AI 原生专业服务**（*不止于辅助，交付业务结果。*）与孵化产品，只选择模型越强、仍然需要一手数据、渠道授权、独立核验或长期经营状态的专业工作。

| 业务类别 | 项目 | 角色与交付 | 当前阶段 |
| --- | --- | --- | --- |
| 专业服务 | **[Verovo](https://github.com/roy-tong/verovo)** | AI 经济核验与财务运营：把 AI 支出核到实际任务，一次一个供应商、一个账期 | 首发验证 |
| 专业服务 | **[Growovo](https://github.com/roy-tong/Growovo)** | 收入增长与 B2B 销售开发：交付合格商机或实际到会，不以发送量计成功 | 挑战实验 |
| 专业服务 | **[Askovo](https://github.com/roy-tong/askovo)** | 实证研究与需求验证：一手证据、反例与可复审的产品决定 | 专项研究 |
| 内容与创意 | **[Folovo](https://github.com/roy-tong/Folovo)** | 专业信息与内容运营：证据支撑的选题、大纲、成稿与静态 HTML Deck | Early preview（暂不可委托） |
| 独立孵化 | **[Vidovo](https://github.com/roy-tong/Vidovo)** | 空间摄影与全景剪辑运行时（`Understand → Plan → Render`，确定性引擎 UEP） | 工程候选（外部验收门未闭） |

---

## 03 · 开源工程与复现基础设施

OVO Lab 五款产品共享一套开源契约、本地优先运行时与独立核验工具，让每一次 Agent 声明都可重放、可检查：

- **[ovo-lab](https://github.com/roy-tong/ovo-lab)** — 共享任务合同、执行轨迹、证据账本、五态 Proof Bundle 校验与 Python/Rust/WASM 独立核验器（[浏览器在线校验](https://roy-tong.github.io/ovo/verify/)）。
- **三种开放形态：** 本地优先 CLI（`pipx`）、MCP Server 与原生 Agent Skill。

```bash
# Verovo — 核验一个供应商账期
pipx install verovo && verovo review --sample

# Growovo — 执行一小批授权获客
pipx install growovo && mkt demo

# Askovo — 验证一项产品决定
pipx install askovo && askovo demo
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
