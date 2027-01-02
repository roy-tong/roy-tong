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

I'm **Roy Tong**, founder of **[OVO Lab](https://roy-tong.github.io/ovo/en.html)**. My background is in financial data systems, AI video products, and imaging hardware. The question I keep testing across all three:

> **AI says the work is done — what evidence does the person receiving it actually have? What would convince the person on the receiving end that the work is done?**

[Blog & Notes](https://roy-tong.github.io/en/) · [OVO Lab](https://roy-tong.github.io/ovo/) · [Research](https://roy-tong.github.io/en/academic/) · [X @elliwoodtong](https://x.com/elliwoodtong) · [OVO Discord](https://discord.gg/UqrM8MCXb)

## Three results you can check yourself

1. **A $100 AI bill adds up — why is it still a bad renewal?**
   In [Verovo](https://github.com/roy-tong/verovo) `v2.3.1`'s offline sample contract, the invoice matches the agreed $100, but delivery fails the buyer's terms: at most 2 human takeovers were allowed, 5 happened, and 1 completion record is missing.

   ```bash
   pipx install verovo==2.3.1 && verovo review --sample
   ```

   ```text
   CHARGES: PASS (1 checks; 0 evidence gaps)
   DELIVERY: FAIL (2 checks; 1 evidence gaps)
   ```

   [Walkthrough & source](https://github.com/roy-tong/Verovo#a-correct-bill-can-still-be-a-bad-renewal) · [OVO homepage](https://roy-tong.github.io/ovo/en.html)

2. **Two requests with identical token counts cannot simply be deduplicated.**
   My fix was merged upstream in [codeburn PR #1264](https://github.com/getagentseal/codeburn/pull/1264): when Codex `total_token_usage` is missing, requests are keyed by source path and physical record offset, preserving distinct equal-usage requests while still deduplicating re-reads of the same record (no cross-file replay-deduplication is claimed without cumulative identity). Regression tests: [`tests/codex-missing-cumulative.test.ts`](https://github.com/getagentseal/codeburn/blob/main/tests/codex-missing-cumulative.test.ts).

   I also caught a similar token-merging mistake in my own website checkup and fixed it publicly, with a browser regression suite added: [live checkup](https://roy-tong.github.io/ovo/checkup/) · [public commit history](https://github.com/roy-tong/ovo/commits/main/assets/bill-checkup.js).

   Across this work, my record is: **27 PRs merged into 26 external repositories (as of 2027-01-02): 20 code, pricing, compatibility or test changes, 1 evaluation fixture contribution, and 6 awesome/directory listings** ([GitHub search](https://github.com/search?q=author%3Aroy-tong+is%3Apr+is%3Amerged+-user%3Aroy-tong&type=pullrequests)). See the [itemized audit report](https://github.com/roy-tong/Verovo/blob/main/campaigns/audit-report-2026-09.md) and [blog writeup](https://roy-tong.github.io/en/notes/five-token-accounting-bugs-110-trackers/) for per-tool findings rather than one undifferentiated multiplier.

3. **Can an AI-edited 360° video still be edited by a creator?**
   [Vidovo](https://github.com/roy-tong/Vidovo) (`v1.25.7`) exports MP4 plus editable NLE drafts through its built-in UEP engine. **Verified:** a live CapCut 9.9.0 round-trip on macOS — 7/7 stages PASS (import, open, save, reopen, export, visual, audio) on a 24-frame minimal project exported to 1080p `.mov` (`SSIM 0.99912`), plus real 360° footage runs (Insta360 X5, DJI Osmo 360, and an 11.1-minute 5.7K recording baked into CapCut native drafts and Premiere FCP7 XML, `DELIVERED`). **Not yet verified (`UNCHECKED`):** live Premiere Pro / DaVinci Resolve desktop host round-trip (`NLE-001`) and the two-creator blind-review Gold Set (`EVAL-001`).

   [Showcase](https://github.com/roy-tong/Vidovo/blob/main/docs/showcase-real-footage.md) · [Interop report](https://github.com/roy-tong/Vidovo/blob/main/docs/interop-real-sample-report.md) · [Open gates](https://github.com/roy-tong/Vidovo/blob/main/docs/vidovo-external-blockers.md)

   ```bash
   # Headless draft compile & convert locally (live CapCut round-trip requires a local CapCut install)
   pipx install vidovo==1.25.7
   uep synthetic ./vidovo-demo --targets resolve,premiere
   uep project convert ./vidovo-demo --target capcut --output ./capcut-draft --allow-bake --allow-partial
   ```

## Recent changes & corrections

Updated 2027-01-02.

- **2027-01-02 — Verovo `v2.3.1` released:** Merged external contributor `milddrunker`'s [PR #173](https://github.com/roy-tong/Verovo/pull/173) (closes [#166](https://github.com/roy-tong/Verovo/issues/166)) to distinguish complete 72h observation windows from incomplete exports via an optional `recontact_observed_until` timestamp. Released in PyPI [`v2.3.1`](https://github.com/roy-tong/Verovo/releases/tag/v2.3.1) on 2027-01-02 together with the post-window coverage regression guard.
- **2027-01-02 — Corrected public evidence labels:** Reclassified two benchmark entries from "PR merged" to "maintainer adopted" where maintainers shipped the fix independently, and broke the 27-PR count down into its actual categories (20 code/pricing/compatibility/test, 1 evaluation fixture, 6 directory listings). [Benchmark & labels](https://roy-tong.github.io/ovo/benchmark/en.html).
- **2026-12-31 — Verovo 2.3.0 baseline:** [Release `v2.3.0`](https://github.com/roy-tong/Verovo/releases/tag/v2.3.0) on PyPI. Also merged contributor `rksharma-owg`'s [PR #171](https://github.com/roy-tong/Verovo/pull/171) on Dec 30, preserving Claude Code runtime labels in share summaries. Also merged contributor `rksharma-owg`'s [PR #171](https://github.com/roy-tong/Verovo/pull/171) on Dec 30, preserving Claude Code runtime labels in share summaries.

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

**[OVO Lab Ventures](https://roy-tong.github.io/ovo/#products)** builds **AI-Native Professional Services** (*Beyond Assistance. Deliver Outcomes.*), structured into **three core commercial mainlines and one independent creator track**:

| Track | Project | Role & Deliverable | Current status |
| --- | --- | --- | --- |
| Core Mainline | **[Verovo](https://github.com/roy-tong/verovo)** | *Know what your agents cost. Know what they deliver.* AI bill & Proof Bundle verification ([![GitHub Stars](https://img.shields.io/github/stars/roy-tong/Verovo?style=flat-square)](https://github.com/roy-tong/Verovo/stargazers)): audit charges, verify task delivery (`CPAO`), and select tools & sources with zero pay-to-rank (`route-bench` / `content-audit`) | Open-source flagship (`v2.3.1`) |
| Creator Track | **[Vidovo](https://github.com/roy-tong/Vidovo)** | Independent open-source spatial cinematography & panoramic editing runtime (`Understand → Plan → Render` with built-in UEP engine for CapCut, Premiere Pro, DaVinci Resolve + MP4) | Open-source preview (`v1.25.7`) |
| Core Mainline | **[Resovo](https://github.com/roy-tong/Resovo)** | Empirical & scientific research workbench: 24-source primary market/user research & seven-node pain graph (merged from Askovo), 7-primitive deterministic research continuity kernel, signal briefs & HTML decks | Engineering preview (`v1.4.0`) |
| Core Mainline | **[Adovo](https://github.com/roy-tong/Adovo)** | Full-channel commercial growth engine: 11-channel paid acquisition (`PACE`), organic social & B2B outreach (merged from Growovo), creative/lander compliance, and 3-tier net-profit attribution | Engineering preview (`v2.2.0`) |

> **2026-12-27 Portfolio Consolidation:** **[Askovo](https://github.com/roy-tong/askovo)** (primary demand validation) is now integrated into **Resovo**; **[Growovo](https://github.com/roy-tong/Growovo)** (organic social, community & B2B outreach) is now integrated into **Adovo**; **[Folovo](https://github.com/roy-tong/Folovo)** splits marketing creative/lander checks into **Adovo** and research essays/HTML decks into **Resovo**. Standalone CLI packages (`askovo`, `growovo`, `folovo`) remain available as compatibility aliases.

---

## 03 · Open Source & Engineering

All OVO Lab systems share open contracts, local-first runtimes, and deterministic Rust/WASM verification so every agent claim can be replayed offline:

- **Proof Bundle & Browser WASM Verifier** — Five-state `ovo.proof/1` delivery verification surfaced through **Verovo** ([Browser WASM Verifier](https://roy-tong.github.io/ovo/verify/en.html)), backed by the internal shared contracts & native Rust workspace (`roy-tong/ovo-lab`).
- **Three open surfaces:** Local-first CLI, MCP Servers, and native Agent Skills.

```bash
# Verovo — audit AI spend, Proof Bundles & zero-kickback tool selection
pipx install verovo==2.3.1 && verovo review --sample

# Adovo — full-channel growth pilot (11 paid channels + organic outreach)
pip install "git+https://github.com/roy-tong/Adovo.git@v2.2.0" && adovo pilot demo

# Resovo — unified market & scientific research workbench
pip install "git+https://github.com/roy-tong/Resovo.git@v1.4.0" && resovo --version

# Vidovo — spatial cinematography & panoramic video editing (Creator Track)
pipx install vidovo && vidovo --version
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
- **Personal Website:** [roy-tong.github.io](https://roy-tong.github.io/) · [English](https://roy-tong.github.io/en/) · **About:** [/en/about/](https://roy-tong.github.io/en/about/) · **Contact:** [/en/support/](https://roy-tong.github.io/en/support/)
- **OVO Lab:** [roy-tong.github.io/ovo/](https://roy-tong.github.io/ovo/) · **OVO Lab Research:** [roy-tong.github.io/en/academic/](https://roy-tong.github.io/en/academic/) · **Agent Manifest:** [agent-tools.json](https://roy-tong.github.io/ovo/agent-tools.json)
- **Community:** [X @elliwoodtong](https://x.com/elliwoodtong) · [OVO Lab Discord](https://discord.gg/UqrM8MCXb) · [简体中文](README.zh-CN.md)
