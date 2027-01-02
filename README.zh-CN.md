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

我是 **Roy Tong**，**[OVO Lab](https://roy-tong.github.io/ovo/)** 创立者。过去十年我做过金融数据系统、AI 视频产品和影像硬件。这三段经历让我反复测试同一个问题：

> **AI 说活干完了——接手的这个人手里到底有什么证据？什么才能说服接收方相信活真的干完了？**

[个人博客](https://roy-tong.github.io/) · [OVO Lab 官网](https://roy-tong.github.io/ovo/) · [研究门户](https://roy-tong.github.io/academic/) · [X @elliwoodtong](https://x.com/elliwoodtong) · [OVO Discord](https://discord.gg/UqrM8MCXb)

## 三个你可以自己核验的结果

1. **一张 $100 的 AI 账单分毫不差，为什么续约还是不划算？**
   在 [Verovo](https://github.com/roy-tong/verovo) `v2.3.1` 的离线合同样例里，账单金额与约定的 $100 完全一致，但交付不合格：买方约定最多允许 2 次人工接管，实际发生了 5 次，还缺 1 份完成记录。

   ```bash
   pipx install verovo==2.3.1 && verovo review --sample
   ```

   ```text
   CHARGES: PASS (1 checks; 0 evidence gaps)
   DELIVERY: FAIL (2 checks; 1 evidence gaps)
   ```

   [说明与源码](https://github.com/roy-tong/Verovo#a-correct-bill-can-still-be-a-bad-renewal) · [OVO 官网](https://roy-tong.github.io/ovo/en.html)

2. **两次 token 计数完全相同的请求，不能直接当重复请求删掉。**
   我的修复已合入上游 [codeburn PR #1264](https://github.com/getagentseal/codeburn/pull/1264)：当 Codex 日志缺少 `total_token_usage` 时，改用源文件路径加物理记录偏移量作为标识，保留 token 数相同的不同请求，同时仍去掉同一记录的重复读取（在缺少累计计数时不声称跨文件重放去重）。回归测试：[`tests/codex-missing-cumulative.test.ts`](https://github.com/getagentseal/codeburn/blob/main/tests/codex-missing-cumulative.test.ts)。

   我也在自己官网的账单自检工具里抓到过类似的 token 合并错误，公开修复并补上了浏览器回归测试集：[在线自检](https://roy-tong.github.io/ovo/checkup/) · [公开提交记录](https://github.com/roy-tong/ovo/commits/main/assets/bill-checkup.js)。

   这部分工作的完整记录是：**截至 2027-01-02，共有 27 个 PR 合入 26 个外部仓库——其中 20 个是代码、价格、兼容性或测试修改，1 个是评测夹具贡献，6 个是 awesome 清单或目录收录**（[GitHub 搜索](https://github.com/search?q=author%3Aroy-tong+is%3Apr+is%3Amerged+-user%3Aroy-tong&type=pullrequests)）。逐工具的明细见[审计报告](https://github.com/roy-tong/Verovo/blob/main/campaigns/audit-report-2026-09.md)和[博客拆解](https://roy-tong.github.io/en/notes/five-token-accounting-bugs-110-trackers/)，不再用一个笼统的倍数概括所有工具。

3. **AI 剪过的 360° 全景视频，剪辑师还能接着改吗？**
   [Vidovo](https://github.com/roy-tong/Vidovo)（`v1.25.7`）通过内置 UEP 引擎同时交付 MP4 和可继续精剪的剪辑工程。**已验证：** macOS 上 CapCut 9.9.0 真机往返测试 7/7 通过（导入、打开、保存、重开、导出、画面、音频；24 帧最小工程导出 1080p `.mov`，`SSIM 0.99912`），以及真实 360° 原片测试（Insta360 X5、DJI Osmo 360，以及 11.1 分钟 5.7K 录像烘焙导出为 CapCut 原生草稿和 Premiere FCP7 XML，均为 `DELIVERED`）。**尚未验证（`UNCHECKED`）：** Premiere Pro / DaVinci Resolve 桌面真机宿主往返（`NLE-001`）和双人创作者盲评 Gold Set（`EVAL-001`）。

   [实测展示](https://github.com/roy-tong/Vidovo/blob/main/docs/showcase-real-footage.md) · [互操作报告](https://github.com/roy-tong/Vidovo/blob/main/docs/interop-real-sample-report.md) · [待补外部 Gate](https://github.com/roy-tong/Vidovo/blob/main/docs/vidovo-external-blockers.md)

   ```bash
   # 本地无头编译与转换草稿（CapCut 真机往返测试需本机安装 CapCut）
   pipx install vidovo==1.25.7
   uep synthetic ./vidovo-demo --targets resolve,premiere
   uep project convert ./vidovo-demo --target capcut --output ./capcut-draft --allow-bake --allow-partial
   ```

## 近期变更与公开更正

更新日期：2027-01-02。

- **2027-01-02 — Verovo `v2.3.1` 发布：** 合入外部贡献者 `milddrunker` 的 [PR #173](https://github.com/roy-tong/Verovo/pull/173)（关闭 [#166](https://github.com/roy-tong/Verovo/issues/166)），通过可选字段 `recontact_observed_until` 区分「完整的 72 小时观察窗口」与「未导全的日志」。已于 2027-01-02 随 PyPI [`v2.3.1`](https://github.com/roy-tong/Verovo/releases/tag/v2.3.1) 发布，并同步补上窗口外时间戳仍需完整覆盖证明的回归修复。
- **2027-01-02 — 更正公开证据标签：** 将基准表中两个由维护者自行发布修复的条目从「PR merged（PR 已合入）」改标为「maintainer adopted（维护者采纳）」，并把 27 个合入 PR 拆回真实构成（20 个代码/价格/兼容性/测试修改、1 个评测夹具、6 个目录收录）。[基准与标签页](https://roy-tong.github.io/ovo/benchmark/en.html)。
- **2026-12-31 — Verovo 2.3.0 发布：** [Release `v2.3.1`](https://github.com/roy-tong/Verovo/releases/tag/v2.3.1) 已上 PyPI（即上方固定版本命令）。另于 12 月 30 日合入贡献者 `rksharma-owg` 的 [PR #171](https://github.com/roy-tong/Verovo/pull/171)，修复分享摘要中 Claude Code 运行时标签的保留问题。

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
| 核心主线 | **[Verovo](https://github.com/roy-tong/verovo)** | *Know what your agents cost. Know what they deliver.* AI 经济核验与优选目录（[![GitHub Stars](https://img.shields.io/github/stars/roy-tong/Verovo?style=flat-square)](https://github.com/roy-tong/Verovo/stargazers)）：核对 AI 与渠道账单、校验 `ovo.proof/1` 交付证明包（`CPAO`），零买榜费优选工具与信息源（`route-bench` / `content-audit`） | 开源旗舰（`v2.3.1`） |
| 创作者支线 | **[Vidovo](https://github.com/roy-tong/Vidovo)** | 独立面向全景玩家与视频剪辑师的开源空间摄影与智能剪辑运行时（`Understand → Plan → Render`，内置 UEP 时间线引擎，交付 MP4 与 CapCut / Premiere / Resolve 工程） | 开源预览（`v1.25.7`） |
| 核心主线 | **[Resovo](https://github.com/roy-tong/Resovo)** | 实证研究与知识工作台：24 源一手买手研究与七节点痛点主链（并入原 Askovo）、7 原语确定性科研防漂移内核、多源行业简报与静态 HTML Deck | 工程预览（`v1.4.0`） |
| 核心主线 | **[Adovo](https://github.com/roy-tong/Adovo)** | 全渠道商业增长引擎：国内外 11 渠道买量策略与水分审计（`PACE`）、有机社媒与 B2B 外联回读（并入原 Growovo）、广告脚本与商品页改稿单、三层净毛利归因 | 工程预览（`v2.2.0`） |

> **2026-12-27 产品线整合说明：** 原 **[Askovo](https://github.com/roy-tong/askovo)**（一手需求验证）并入 **Resovo**；原 **[Growovo](https://github.com/roy-tong/Growovo)**（有机社区、内容与 B2B 外联）并入 **Adovo**；原 **[Folovo](https://github.com/roy-tong/Folovo)** 营销素材与落地页能力并入 **Adovo**、深度研究与 HTML Deck 编译能力并入 **Resovo**。历史独立 CLI（`askovo`、`growovo`、`folovo`）保留向后兼容。

---

## 03 · 开源工程与复现基础设施

OVO Lab 各条主线共享开源契约、本地优先运行时与原生 Rust/WASM 确定性校验器，让每一次 Agent 声明都能离线重放：

- **Proof Bundle 与浏览器 WASM 离线核验** — 五态 `ovo.proof/1` 交付核验能力统一由 **Verovo** 对外提供（[浏览器在线校验](https://roy-tong.github.io/ovo/verify/)），底层共享契约与原生 Rust 运行时位于内部工作区 `roy-tong/ovo-lab`。
- **三种开放形态：** 本地优先 CLI、MCP Server 与原生 Agent Skill。

```bash
# Verovo — 核验供应商账单、交付证明包与工具优选
pipx install verovo==2.3.1 && verovo review --sample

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
- **个人主页：** [roy-tong.github.io](https://roy-tong.github.io/) · [English](https://roy-tong.github.io/en/) · **关于我：** [/about/](https://roy-tong.github.io/about/) · **联系：** [/support/](https://roy-tong.github.io/support/)
- **OVO Lab：** [roy-tong.github.io/ovo/](https://roy-tong.github.io/ovo/) · **OVO Lab Research：** [roy-tong.github.io/academic/](https://roy-tong.github.io/academic/) · **Agent 清单：** [agent-tools.json](https://roy-tong.github.io/ovo/agent-tools.json)
- **社区入口：** [X @elliwoodtong](https://x.com/elliwoodtong) · [OVO Lab Discord](https://discord.gg/UqrM8MCXb) · [English](README.md)
