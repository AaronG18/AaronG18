<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=26&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=760&lines=Hi%2C+I%27m+AaronG18.;I+build+AI+AGENTS+and+RAG+systems.;I+make+their+behavior+verifiable." alt="Typing SVG" />

**`build agent -> enforce rules -> verify evidence -> publish`**

<sub>AI Agent + RAG engineer. Three Python projects. Upstream contributions to LLM infrastructure.</sub>

</div>

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-@AaronG18-181717?style=for-the-badge&logo=github)](https://github.com/AaronG18)

[![verifiable-contributions](https://img.shields.io/github/v/release/AaronG18/verifiable-contributions?style=for-the-badge&color=a371f7&label=VERIFIABLE-CONTRIBUTIONS)](https://github.com/AaronG18/verifiable-contributions)
[![langgraph-harness](https://img.shields.io/github/v/release/AaronG18/langgraph-harness?style=for-the-badge&color=a371f7&label=LANGGRAPH-HARNESS)](https://github.com/AaronG18/langgraph-harness)

</div>

## Contribution footprint

<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/search?q=is%3Apr+author%3AAaronG18&type=pullrequests"><img src="https://img.shields.io/badge/163-PULL%20REQUESTS-2f81f7?style=for-the-badge&logo=git" alt="163 pull requests"/></a><br/><sub>authored</sub></td>
<td align="center" width="20%"><a href="https://github.com/search?q=is%3Apr+author%3AAaronG18+is%3Amerged&type=pullrequests"><img src="https://img.shields.io/badge/99-MERGED-3fb950?style=for-the-badge&logo=git-merge" alt="99 merged"/></a><br/><sub>merged</sub></td>
<td align="center" width="20%"><a href="https://github.com/search?q=is%3Aissue+author%3AAaronG18&type=issues"><img src="https://img.shields.io/badge/172-ISSUES%20OPENED-d29922?style=for-the-badge&logo=github" alt="172 issues opened"/></a><br/><sub>issues opened</sub></td>
<td align="center" width="20%"><a href="https://github.com/search?q=author%3AAaronG18&type=commits"><img src="https://img.shields.io/badge/294-COMMITS-8b949e?style=for-the-badge&logo=git" alt="294 commits"/></a><br/><sub>commits</sub></td>
<td align="center" width="20%"><a href="https://github.com/search?q=is%3Apr+author%3AAaronG18&type=pullrequests"><img src="https://img.shields.io/badge/CODE%20CHANGES-%2B58.3k%20%2F%20--35.0k-a371f7?style=for-the-badge" alt="+58.3k / -35.0k lines changed"/></a><br/><sub>code changes</sub></td>
</tr>
</table>

<sub>Snapshot **API-verified 2026-12-30 (14:46 UTC+8)** across all repositories, including PRs to my own projects; only **4** merged PRs are upstream merges (see below). Click any number for the live search.</sub>

---

## What I build

I work on **LLM agents and RAG pipelines**: how an agent gets its instructions, how its
tool calls are governed, and how a change is verified to be covered by tests. The two
packages below are the result; the upstream PRs are external validation.

---

## Owned projects

### [langgraph-harness](https://github.com/AaronG18/langgraph-harness) — per-node harness for LangGraph agents
[![PyPI](https://img.shields.io/pypi/v/langgraph-harness?style=for-the-badge&color=3fb950&cache=20261230)](https://pypi.org/project/langgraph-harness/)
[![Release](https://img.shields.io/github/v/release/AaronG18/langgraph-harness?style=for-the-badge&color=3fb950)](https://github.com/AaronG18/langgraph-harness/releases)
[![License](https://img.shields.io/github/license/AaronG18/langgraph-harness?style=for-the-badge&color=8b949e)](https://github.com/AaronG18/langgraph-harness/blob/main/LICENSE)

A LangGraph node is a plain callable: `add_node` has no notion of a per-node instruction
document, and `create_agent` has one global prompt. `langgraph-harness` fills that gap:
`@harnessed(harness)` binds a Markdown HARNESS to one node, exposes it via
`current_harness()`, validates the node's output against `MUST` / `MUST NOT` rules, and
`harness_gate()` routes violations to a repair node. LLM-agnostic; verified end-to-end
with a local Ollama model. The [v0.9.0 release](https://github.com/AaronG18/langgraph-harness/releases/tag/v0.9.0) adds stage ledgers, bounded repair gates and an `audit` CLI for compliance and first-pass rates ([pitch](https://gist.github.com/AaronG18/b20f220d7f6332ce7ca11d85d97362cf)). Tests cover failure modes, 8-GPU flow, SQLite restart and Agent Server E2E; CI runs three integration jobs. PyPI serves 0.26.0 (published 2026-12-30). [v0.10.0](https://github.com/AaronG18/langgraph-harness/pull/31) adds `coverage --suggest` for prose-only rules. [v0.11.0](https://github.com/AaronG18/langgraph-harness/pull/32) adds a conservative OSS issue-triage API and CLI. [v0.12.0](https://github.com/AaronG18/langgraph-harness/pull/34)-[v0.24.0](https://github.com/AaronG18/langgraph-harness/pull/58) harden claim patterns; [v0.25.0](https://github.com/AaronG18/langgraph-harness/pull/59) adds the networkx gate, `No` answers and an optional-dependency guard; [v0.27.0](https://github.com/AaronG18/langgraph-harness/pull/60) catches conditional PR-scope offers and past-tense assignments; 307 tests pass (2 optional skips), 7/7 CI green.

### [verifiable-contributions](https://github.com/AaronG18/verifiable-contributions) — prove tests exercise a diff
[![License](https://img.shields.io/github/license/AaronG18/verifiable-contributions?style=for-the-badge&color=8b949e)](https://github.com/AaronG18/verifiable-contributions/blob/main/LICENSE)

A GitHub Action born from this portfolio's own problem: CI says tests pass on the head
commit, not whether the PR's tests exercise the change. It replays the
suite against base and head from a policy read only from the base ref, and emits a
tamper-evident receipt (`VERIFIED` / `NEEDS_EVIDENCE` / `NEEDS_RERUN` / `UNTRUSTED`).
`vrc audit` mutation-tests each change point. Seven releases, `v0.1.0`-`v0.5.0`; the v0.6.0 policy-path hardening is [PR #17](https://github.com/AaronG18/verifiable-contributions/pull/17), open (6/6 CI green, awaiting review);
adopted in my own
[enterprise-rag-service](https://github.com/AaronG18/enterprise-rag-service).

<sub>Honest boundary: a receipt is a reproducible measurement, not proof the test asserts
the right thing; a local receipt is a self-check, not a CI attestation.</sub>

### [ai-agent-kg-rag](https://github.com/AaronG18/ai-agent-kg-rag) - shared inventory and HARNESS assets

Agent, KG and RAG fixes reuse the same repos and node rules. This
hub records the local inventory (upstream, fork, role per repo), carries four
node HARNESS documents in the `langgraph-harness` format, and reuses the FalkorDB, Jena
and LightRAG skill files. Eleven tests check the inventory, rule parsing and copied
assets.

---

## Merged work

Merged work across owned and upstream repositories, plus active PRs. Rows are sorted by
merge time, newest first. Statuses API-checked **2026-12-30**.

### Owned projects (merged to main)

| Project | PR | Area | State |
| --- | --- | --- | --- |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#61](https://github.com/AaronG18/langgraph-harness/pull/61) | gate issues-only MCP repos + fastmcp in triage | merged 12-30 (`5fcb54e`); v0.27.0 |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#60](https://github.com/AaronG18/langgraph-harness/pull/60) | conditional PR-scope offers, past-tense assignment | merged 2026-12-30 (`272162e`); v0.26.0 on PyPI |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#59](https://github.com/AaronG18/langgraph-harness/pull/59) | networkx gate, decline templates, optional-dependency guard | merged 2026-12-27 (`3cccf8a`); v0.25.0 on PyPI |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#58](https://github.com/AaronG18/langgraph-harness/pull/58) | spelled-out "pull request" triage claims | merged 2026-12-22 (`52de0fa`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#56](https://github.com/AaronG18/langgraph-harness/pull/56) | ready-branch, patch-offer claims | merged 2026-12-21 (`4bd692f`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#54](https://github.com/AaronG18/langgraph-harness/pull/54) | `contribute`/`put together` claims | merged 2026-12-21 (`4092070`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#52](https://github.com/AaronG18/langgraph-harness/pull/52) | require `help` to name the change | merged 2026-12-21 (`40b36cf`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#50](https://github.com/AaronG18/langgraph-harness/pull/50) | require Branch:/fix/ refs to name a branch | merged 2026-12-21 (`d48b9ed`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#48](https://github.com/AaronG18/langgraph-harness/pull/48) | ignore sha/default-branch tree links | merged 2026-12-21 (`2c5d8ac`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#46](https://github.com/AaronG18/langgraph-harness/pull/46) | match typographic apostrophes | merged 2026-12-21 (`9929ccb`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#44](https://github.com/AaronG18/langgraph-harness/pull/44) | require an offer subject for PR mentions | merged 2026-12-21 (`50b2273`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#42](https://github.com/AaronG18/langgraph-harness/pull/42) | detect PRs announced by number | merged 2026-12-21 (`f4a9120`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#40](https://github.com/AaronG18/langgraph-harness/pull/40) | mark smolagents as assignment-gated | merged 2026-12-21 (`75fc097`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#38](https://github.com/AaronG18/langgraph-harness/pull/38) | dative "assign me" claim detection | merged 2026-12-21 (`c181095`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#36](https://github.com/AaronG18/langgraph-harness/pull/36) | block referencing PRs + posted-PR claims | merged 2026-12-21 (`356b9f7`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#34](https://github.com/AaronG18/langgraph-harness/pull/34) | broaden triage claim detection + negation fix | merged 2026-12-21 (`146c04e`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#32](https://github.com/AaronG18/langgraph-harness/pull/32) | OSS issue triage API and CLI | merged 2026-12-21 (`986c7c7`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#31](https://github.com/AaronG18/langgraph-harness/pull/31) | `coverage --suggest` annotations | merged 2026-12-20 (`037eb94`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#24](https://github.com/AaronG18/langgraph-harness/pull/24) | LangGraph Agent Server E2E | merged 2026-12-09 (`183572e`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#22](https://github.com/AaronG18/langgraph-harness/pull/22) | SQLite restart, launcher, supervisor CI | merged 2026-12-08 (`fffd41d`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#20](https://github.com/AaronG18/langgraph-harness/pull/20) | training-flow CI gate | merged 2026-12-08 (`5fccd21`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#18](https://github.com/AaronG18/langgraph-harness/pull/18) | 8-GPU training queue example | merged 2026-12-08 (`99b1078`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#16](https://github.com/AaronG18/langgraph-harness/pull/16) | idle task, memory and drift tests | merged 2026-12-08 (`520998c`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#14](https://github.com/AaronG18/langgraph-harness/pull/14) | stage ledger, repair gates, audit CLI | merged 2026-12-08 (`6c4de7a`) |
| [langgraph-harness](https://github.com/AaronG18/langgraph-harness) | [#12](https://github.com/AaronG18/langgraph-harness/pull/12) | SKILL/RULE coverage report | merged 2026-12-08 (`89e1539`) |
| [verifiable-contributions](https://github.com/AaronG18/verifiable-contributions) | [#15](https://github.com/AaronG18/verifiable-contributions/pull/15) | per-change-point sensitivity audit | merged 2026-11-13 (v0.5.0) |
| [verifiable-contributions](https://github.com/AaronG18/verifiable-contributions) | [#14](https://github.com/AaronG18/verifiable-contributions/pull/14) | monorepo support, policy preflight | merged 2026-11-12 (v0.4.0) |
| [verifiable-contributions](https://github.com/AaronG18/verifiable-contributions) | [#12](https://github.com/AaronG18/verifiable-contributions/pull/12) | secret/env failure classification | merged 2026-11-12 (v0.3.1) |

<sub>SHAs are `main` commits after the 2026-12-09 history rewrite; PR pages show original squash SHAs for #12-#29.</sub>

### Upstream contributions

| Upstream | PR | Area | State |
| --- | --- | --- | --- |
| [LightRAG](https://github.com/HKUDS/LightRAG) | [#5182](https://github.com/HKUDS/LightRAG/pull/5182) | Faiss: reject non-positive `top_k` instead of `AssertionError` | **merged 2026-12-13** (`1233942`); 6/6 CI green; cases moved to `test_faiss_deferred_delete.py` |
| [recharts](https://github.com/recharts/recharts) | [#8208](https://github.com/recharts/recharts/pull/8208) | `rangeStep()` infinite-loop cap | **merged 2026-11-18** (`070b2f790002`) |
| [recharts](https://github.com/recharts/recharts) | [#8192](https://github.com/recharts/recharts/pull/8192) | `getNiceTickValues()` infinite domains | **merged 2026-11-17** (`548327520b0d`) |
| [anyio](https://github.com/agronholm/anyio) | [#1471](https://github.com/agronholm/anyio/pull/1471) | lazy importer `dir()` missed submodules | **merged 2026-11-13** (`4d53ea15`) |
| [apache/jena](https://github.com/apache/jena) | [#4637](https://github.com/apache/jena/pull/4637) | TDB2: expel StoreConnection cache on failed compact | open 2026-12-30 (`c237f309`); 870 tests green |
| [langgraph](https://github.com/langchain-ai/langgraph) | [#8868](https://github.com/langchain-ai/langgraph/pull/8868) | `stream_mode="messages"` state-key filter | open; review fix 2026-12-27; rebased on main, 179 related tests green |
| [github-mcp-server](https://github.com/github/github-mcp-server) | [#4090](https://github.com/github/github-mcp-server/pull/4090) | `sub_issue_write` description names remove/reprioritize | **open 2026-12-13**; rebased 12-30, license ok |

Two performance ideas landed upstream under maintainer PRs with an `@AaronG18`
credit: [langgraph #9629](https://github.com/langchain-ai/langgraph/pull/9629) and
[#9630](https://github.com/langchain-ai/langgraph/pull/9630).

---

## Toolbox

<div align="center">

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://pytest.org/)

<br/>

<img src="https://skillicons.dev/icons?i=py,ts,git,githubactions,linux,bash,md&theme=dark" alt="Tech stack" />

</div>

---

<div align="center">

[![Email](https://img.shields.io/badge/Email-aaron18g@outlook.com-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white)](mailto:aaron18g@outlook.com)

<sub>Detailed contribution archive: `oss-workspace/index.html` (not public).</sub>

</div>
