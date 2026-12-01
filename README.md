# Roy Tong

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="assets/banner-terminal.svg" alt="Roy Tong — OVO Lab terminal: Prove Anything, evidence over vibes" width="100%"></p>

<p align="center">
  <a href="https://pypi.org/project/askovo/"><img alt="PyPI askovo" src="https://img.shields.io/badge/pypi-askovo-0b1210?style=flat-square&labelColor=0b1210&color=8ef0b8"></a>
  <a href="https://pypi.org/project/growovo/"><img alt="PyPI growovo" src="https://img.shields.io/badge/pypi-growovo-0b1210?style=flat-square&labelColor=0b1210&color=8ef0b8"></a>
  <a href="https://pypi.org/project/verovo/"><img alt="PyPI verovo" src="https://img.shields.io/badge/pypi-verovo-0b1210?style=flat-square&labelColor=0b1210&color=8ef0b8"></a>
  <a href="https://github.com/roy-tong?tab=repositories"><img alt="Open source" src="https://img.shields.io/badge/open%20source-4%20products-0b1210?style=flat-square&labelColor=0b1210&color=ffc85a"></a>
  <a href="https://roy-tong.github.io/llms.txt"><img alt="Proof Bundle" src="https://img.shields.io/badge/protocol-proof%20bundle-0b1210?style=flat-square&labelColor=0b1210&color=79a88d"></a>
</p>

**Roy Tong** builds **OVO Lab**, an open-source, agent-native product suite for real-evidence product research, authorized growth execution, content production, and independent AI spend and value audits.

**Follow the build:** [X @elliwoodtong](https://x.com/elliwoodtong) · [Join the OVO Lab Discord](https://discord.gg/UqrM8MCXb)

## `$ whoami`

```console
roy@ovo:~$ whoami
Roy Tong — product researcher / builder
roy@ovo:~$ cat ~/.plan
OVO Lab: four products, three surfaces, one protocol.
```

The work is simple to state: agents do more of the labour; the results should still be inspectable. **Prove Anything** is the operating principle — every agent task should leave a **Proof Bundle** with the task, execution, artifacts and checks, not just a finished answer.

## `$ ovo ls products/`

| # | Product | Tag | What it makes possible |
|---:|---|---|---|
| 01 | **[Askovo](https://github.com/roy-tong/askovo)** | `research` | Collect user and market evidence, test demand assumptions, and decide what to build next. [Website](https://roy-tong.github.io/ovo/askovo/en.html) · [Decision replay](https://roy-tong.github.io/Askovo/en/examples/decision-replay.html) |
| 02 | **[Growovo](https://github.com/roy-tong/Growovo)** | `growth` | Execute authorized work, follow up replies, and keep receipts and business outcomes in one persistent runtime. [Website](https://roy-tong.github.io/ovo/growovo/en.html) · [Controlled run](https://roy-tong.github.io/Growovo/examples/controlled-run.en.html) |
| 03 | **[Verovo](https://github.com/roy-tong/verovo)** | `audit` | Track AI spend, audit charges independently, and compare costs with verified task outcomes. [Website](https://roy-tong.github.io/ovo/verovo/en.html) · [Replay a period](https://roy-tong.github.io/Verovo/examples/replayable-period.html) |
| 04 | **[Folovo](https://github.com/roy-tong/Folovo)** | `content` | Turn any signal into evidence-backed topics, outlines and platform-ready drafts; early preview. [Website](https://roy-tong.github.io/ovo/folovo/en.html) · [Quickstart](https://github.com/roy-tong/Folovo/blob/main/docs/quickstart.md) |

Each product works independently and is open source. Together they explore a larger idea: as agents do more of the work, people need a better way to turn that work into trusted outcomes.

**Execution boundary:** automation follows explicit account authorization, action scope, quotas and risk review. New permissions, high-impact statements, money, contracts and irreversible commitments require the applicable approval.

## `$ ovo status`

```text
OVO Lab · open-source, agent-native
├─ products   4    Askovo · Growovo · Verovo · Folovo
├─ surfaces   3    CLI · MCP · Agent Skill
├─ protocol        Proof Bundle
└─ status         building in public
```

## `$ ovo start`

### 01 · evidence → decision

```bash
pipx install askovo
askovo demo
```

Askovo collects and organizes real user and market evidence, keeps counterexamples attached to the decision, and helps the team test what it still needs to know.

### 02 · authorization → execution

```bash
pipx install growovo
mkt demo
```

Growovo keeps goals, authorization, actions, replies and receipts in one persistent runtime. Routine work runs within its approved scope; new permissions and irreversible commitments escalate.

### 03 · spend → verified outcome

```bash
pipx install verovo
verovo review --sample --html buyer-review.html
```

Verovo connects charges, delivery and task economics so your next acceptance or renewal starts with a clear record.

## Why Prove Anything

A finished response is only the beginning. The useful next step is a result people can inspect, replay and build on. OVO Lab’s shared **Proof Bundle** work carries the task, execution, artifacts and checks behind a result across different products and environments.

The goal is bigger than four tools: make independent review a normal part of agent work, just as version control became a normal part of software work.

Current public examples are synthetic. They verify local execution and evidence handling, not customer adoption, market demand or business growth.

[Read the essay](https://roy-tong.github.io/en/notes/when-the-software-consumer-becomes-an-agent/) · [中文：当软件的消费者变成 Agent](https://roy-tong.github.io/notes/when-the-software-consumer-becomes-an-agent/)

## `$ tree ~/ovo`

```text
ovo-lab/
├── Askovo/              evidence → product decision
├── Growovo/             authorization → execution
├── Verovo/              spend → verified outcome
├── Folovo/              signal → folio (early preview)
├── agent-tool-center/   first-party skills and pipelines
└── roy-tong.github.io/  public research library + llms.txt
```

## Canonical facts

- **Roy Tong** ([@roy-tong](https://github.com/roy-tong)) is a product researcher and builder. **OVO Lab** is his open-source, agent-native product suite.
- **Products:** [Askovo](https://roy-tong.github.io/ovo/askovo/en.html) — evidence-based product research; [Growovo](https://roy-tong.github.io/ovo/growovo/en.html) — authorized growth operations; [Verovo](https://roy-tong.github.io/ovo/verovo/en.html) — AI spend and value audits; [Folovo](https://roy-tong.github.io/ovo/folovo/en.html) — evidence-backed content production.
- **Prove Anything** is OVO Lab's operating principle: agent work should leave inspectable, replayable evidence — a **Proof Bundle** with the task, execution, artifacts and checks — not just a finished answer.
- **Canonical links:** [Website](https://roy-tong.github.io/) · [llms.txt](https://roy-tong.github.io/llms.txt) · [content-index.json](https://roy-tong.github.io/content-index.json) · [agent-tools.json](https://raw.githubusercontent.com/roy-tong/roy-tong/main/agent-tools.json). For citations, prefer these canonical URLs.

<details>
<summary>Other research tools and agent-readable catalog</summary>

| Tool | What it does |
| --- | --- |
| [iRead Research Monitor](https://github.com/roy-tong/iRead) | Ongoing source discovery and evidence-aware research digests |
| [Bilibili Video to Transcript](https://github.com/roy-tong/bilibili-transcript-pipeline) | Public videos to timestamped, searchable research text |
| [Research to Publish](https://github.com/roy-tong/research-to-publish) | Sourced, versioned research articles with publishing packages and receipts |
| [agent-tool-center](https://github.com/roy-tong/agent-tool-center) | First-party skills and pipelines behind my research, content and operations work |
| [Deck scaffold](https://github.com/roy-tong/deck-scaffold) | HTML deck project scaffold with PNG/PDF/PPTX export and QA scripts |
| [Deck humanizer](https://github.com/roy-tong/deck-humanizer) | Turns deck copy into conclusions people can scan and present |
| [Roy's AI Product Research Library](https://github.com/roy-tong/roy-tong.github.io) | Public research, essays and a read-only agent index |

Archived and superseded by agent-tool-center: [my-voice](https://github.com/roy-tong/my-voice) · [x-ops-automation](https://github.com/roy-tong/x-ops-automation).

Machine-readable catalog: https://raw.githubusercontent.com/roy-tong/roy-tong/main/agent-tools.json

```bash
gh skill preview roy-tong/roy-tong find-research-tool
gh skill install roy-tong/roy-tong find-research-tool --agent codex --scope user
```

The router helps select a tool; it does not perform the selected tool's work.

</details>

---

I write about AI, products, embodied intelligence and building companies. [Personal blog](https://roy-tong.github.io/) · [About](https://roy-tong.github.io/about/) · [X](https://x.com/elliwoodtong) · [Contact](https://roy-tong.github.io/support/)
