# Roy Tong — Founder of OVO Lab

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="assets/banner-terminal.svg" alt="Roy Tong — Founder of OVO Lab: Research. Build. Prove." width="100%"></p>

<p align="center">
  <a href="https://roy-tong.github.io/en/"><img alt="Roy Tong" src="https://img.shields.io/badge/Roy%20Tong-Personal%20Site-0c0e0d?style=flat-square&labelColor=0c0e0d&color=e8e9e2"></a>
  <a href="https://roy-tong.github.io/ovo/en.html"><img alt="OVO Lab" src="https://img.shields.io/badge/OVO%20Lab-Research%20%C2%B7%20Build%20%C2%B7%20Prove-0c0e0d?style=flat-square&labelColor=0c0e0d&color=c5ed70"></a>
  <a href="https://roy-tong.github.io/en/academic/"><img alt="OVO Lab Research" src="https://img.shields.io/badge/Research-Agent%20Economics-0c0e0d?style=flat-square&labelColor=0c0e0d&color=c5ed70"></a>
  <a href="https://roy-tong.github.io/ovo/verify/en.html"><img alt="WASM Verifier" src="https://img.shields.io/badge/Verifier-Browser%20WASM-0c0e0d?style=flat-square&labelColor=0c0e0d&color=ef714b"></a>
  <a href="https://roy-tong.github.io/ovo/llms.txt"><img alt="Agent manifest" src="https://img.shields.io/badge/Agent-llms.txt-0c0e0d?style=flat-square&labelColor=0c0e0d&color=89918b"></a>
</p>

I am **Roy Tong**, an entrepreneur and independent researcher. After a decade shipping financial risk systems, AI video products, and imaging hardware, I run **[OVO Lab](https://roy-tong.github.io/ovo/en.html)** to work on two concrete problems: neutral economic measurement for autonomous AI agents, and open-source professional services backed by primary evidence rather than model hype.

GitHub is the public engineering, audit, and reproducibility archive behind OVO Lab's two pillars — **OVO Lab Research** and **OVO Lab Ventures**.

**Recent public field records:**
- **110+ AI cost trackers audited** → 35 confirmed tools hit 5 recurring parser bugs (2×–5× overcount on duplicate JSONL rows), 45+ reproducible bugs filed, 14+ upstream PRs merged — [Read the full audit](https://roy-tong.github.io/en/notes/five-token-accounting-bugs-110-trackers/)
- **109,429 two-year community comments** → shifted a hardware project's build order to software & export first — [Read the case](https://roy-tong.github.io/ovo/en-cases.html#askovo-evidence)
- **73 posts in 11 hours, 0 new stars** → public launch autopsy exposing silent platform drops and forcing an explicit `"undetermined"` execution state — [Inspect the autopsy](https://github.com/roy-tong/Growovo/blob/main/docs/launch-autopsy-20261105.md)

[Personal Site](https://roy-tong.github.io/en/) · [OVO Lab](https://roy-tong.github.io/ovo/en.html) · [OVO Lab Research](https://roy-tong.github.io/en/academic/) · [X @elliwoodtong](https://x.com/elliwoodtong) · [Discord](https://discord.gg/UqrM8MCXb)

---

## 01 · OVO Lab Research

**[OVO Lab Research](https://roy-tong.github.io/en/academic/)** establishes neutral, reproducible economic measurement, billing-audit benchmarks, and governance foundations for autonomous AI agents.

- **Agent Economics (Working Paper, pre-submission):** Endogenous tool utilization, task-level economic valuation, and risk-aware measurement frontiers across multi-tool agent workflows (full manuscript and locked replication archive released upon preprint posting; not yet peer-reviewed).
- **AMSBench-R (Open Benchmark in preparation):** Evidence-conditioned auditing of AI agent tool bills separating contract permissibility, independent transaction verification, and amount uniqueness.
- **Agent Governance & Runtime Verification (`Study O1-Org`):** Measurement–enforcement complementarity in enterprise procurement and streaming state-to-billing verification.
- **Read more:** [Research Portal](https://roy-tong.github.io/en/academic/) · [Research Agenda Brief](https://roy-tong.github.io/papers/agent-economics-research-agenda-2027/) · [Open Measurement Standard](https://roy-tong.github.io/notes/agent-usage-measurement-standard/)

**Research–Product Independence:** Verovo implements buyer-side measurement standards in code, but all OVO Lab Research definitions, benchmarks, and audit predicates stand independently of Verovo. Zero commercial sponsorship; benchmarks are never presented as realized commercial ROI.

---

## 02 · OVO Lab Ventures

**[OVO Lab Ventures](https://roy-tong.github.io/ovo/en.html#products)** builds **AI-Native Professional Services** (*Beyond Assistance. Deliver Outcomes.*) and incubated product systems, choosing work that still requires primary data, channel authorization, independent verification, or long-running operating state as foundation models strengthen.

| Category | Project | Role | Current stage |
| --- | --- | --- | --- |
| Professional Services | **[Verovo](https://github.com/roy-tong/verovo)** | AI economics & financial verification: audit AI spend back to actual tasks, one supplier and one billing period at a time | First commercial validation |
| Professional Services | **[Growovo](https://github.com/roy-tong/Growovo)** | Revenue growth & B2B sales development: qualified opportunities or attended meetings, not send volume | Challenge experiment |
| Professional Services | **[Askovo](https://github.com/roy-tong/askovo)** | Empirical research & demand validation: primary evidence, counterevidence, and a reviewable product decision | Focused research |
| Content & Creative | **[Folovo](https://github.com/roy-tong/Folovo)** | Professional information & content operations: evidence-backed topics, outlines, drafts, and static HTML decks | Early preview (not delegable yet) |
| Incubation | **[Vidovo](https://github.com/roy-tong/Vidovo)** | Spatial cinematography & panoramic editing runtime (`Understand → Plan → Render` via UEP) | Engineering candidate (external gates open) |

---

## 03 · Open Source & Engineering

All OVO Lab products share open contracts, local-first runtimes, and independent verification so every agent claim can be replayed:

- **[ovo-lab](https://github.com/roy-tong/ovo-lab)** — Shared acceptance contracts, execution traces, evidence ledgers, five-state Proof Bundle validation, and Python/Rust/WASM verifier parity ([Browser WASM Verifier](https://roy-tong.github.io/ovo/verify/en.html)).
- **Three open surfaces:** Local-first CLI (`pipx`), MCP Servers, and native Agent Skills.

```bash
# Verovo — audit one supplier billing period
pipx install verovo && verovo review --sample

# Growovo — run a small authorized acquisition batch
pipx install growovo && mkt demo

# Askovo — validate one product decision
pipx install askovo && askovo demo
```

**Evidence boundary:** Public examples are synthetic or public-redacted unless stated otherwise. They verify local execution and evidence handling, not customer adoption, market demand, or realized financial savings.

---

## Selected Repositories & Agent Catalog

Canonical catalog: <https://raw.githubusercontent.com/roy-tong/roy-tong/main/agent-tools.json>

Router skill:

```bash
gh skill preview roy-tong/roy-tong find-research-tool
gh skill install roy-tong/roy-tong find-research-tool --agent codex --scope user
```

Other public engineering & research repositories:

- [Roy's AI Product Research Library](https://github.com/roy-tong/roy-tong.github.io) — Personal site (`roy-tong.github.io`), OVO Lab Research (`/academic/`), public writing, and read-only `llms.txt` archive.
- [agent-tool-center](https://github.com/roy-tong/agent-tool-center) — First-party skills and pipelines across research, content, materials, and operations.
- [iRead Research Monitor](https://github.com/roy-tong/iRead) — Continuous source discovery and evidence-aware research updates.
- [Bilibili Video to Transcript](https://github.com/roy-tong/bilibili-transcript-pipeline) — Timestamped Markdown, SRT, ASR JSON, summaries, and batch manifests.
- [Research to Publish](https://github.com/roy-tong/research-to-publish) — Sourced, versioned website articles with publishing packages and receipts.
- [Personal Knowledge Base (private)](https://chatgpt.com/space/page_93dc4eaebed48191a96f1844ceb5bece) — Reading notes and source index (restricted access).

---

## Canonical Facts & Contact

- **Roy Tong** (`@roy-tong`) — Entrepreneur & Independent Researcher; Founder of **OVO Lab**.
- **Personal Website:** [roy-tong.github.io](https://roy-tong.github.io/en/) · **About:** [/en/about/](https://roy-tong.github.io/en/about/) · **Contact:** [/en/support/](https://roy-tong.github.io/en/support/)
- **OVO Lab:** [roy-tong.github.io/ovo/](https://roy-tong.github.io/ovo/en.html) · **OVO Lab Research:** [roy-tong.github.io/en/academic/](https://roy-tong.github.io/en/academic/) · **Agent Manifest:** [agent-tools.json](https://roy-tong.github.io/ovo/agent-tools.json)
- **Community:** [X @elliwoodtong](https://x.com/elliwoodtong) · [OVO Lab Discord](https://discord.gg/UqrM8MCXb) · [简体中文](README.zh-CN.md)
