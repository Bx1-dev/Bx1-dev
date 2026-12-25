<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Bx1 — I fix what other people gave up on. Root-cause patches, automation, open-source bounties. Every fix ships with an executed test and a green CI run.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Bx1-dev/Bx1-dev/issues/new?template=client-request.yml"><img alt="Request a fix" src="https://img.shields.io/badge/Request_a_fix-%E2%86%92-2f81f7?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://bx1-dev.github.io/Bx1-dev/"><img alt="site" src="https://img.shields.io/badge/site-bx1--dev.github.io-0969da?style=for-the-badge"></a>
</p>

<p align="center">
  <kbd>45 USD flat per fix</kbd> · <kbd>you pay when the failing test turns green</kbd> · <kbd>reply in under a day</kbd>
</p>

<p align="center">
  <a href="https://github.com/Bx1-dev/bounty-board/actions/workflows/tests.yml"><img alt="tests" src="https://img.shields.io/github/actions/workflow/status/Bx1-dev/bounty-board/tests.yml?branch=main&label=tests&style=flat-square"></a>
  <a href="https://github.com/Bx1-dev/bounty-board/actions/workflows/bounty.yml"><img alt="bounty-scan" src="https://img.shields.io/github/actions/workflow/status/Bx1-dev/bounty-board/bounty.yml?branch=main&label=bounty-scan&style=flat-square"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
</p>

<p align="center">
  <a href="#receipts">Receipts</a> ·
  <a href="#work-with-me">Work with me</a> ·
  <a href="#method">Method</a> ·
  <a href="#background">Background</a> ·
  <a href="#reach-me">Reach me</a>
</p>

---

## Receipts

Real pull requests, open right now in repositories I do not own. Read the diff.

| | Pull request | What it does | Diff |
|:-:|---|---|---:|
| **01** | [copperheadhq/copperhead #695](https://github.com/copperheadhq/copperhead/pull/695) | 8-stage end-to-end suite through the real agent loop, gates and commits — 6 tests, 3/3 mutations killed | <code>+610</code> |
| **02** | [tenstorrent/tt-metal #69992](https://github.com/tenstorrent/tt-metal/pull/69992) | Fixes #64732 — sharded bcast-H core grid and offsets for offset and non-full-width grids | <code>+14&nbsp;−22</code> |

## Work with me

**45 USD flat, per fix.** You pay when the failing test turns green — not for the hours spent guessing before it.

| Service | Concrete result | Price |
|---|---|---|
| **Bug fix** — Python / Node.js / TypeScript / C++ / Java | Root cause named, commented patch, regression test | **45&nbsp;USD** |
| **Automation script** — scraping, API calls, file processing, bots | Delivered ready to run | **45&nbsp;USD** |
| **Code review** | Findings ordered by severity, each with an explained fix | **45&nbsp;USD** |

<sub>**What to send:** the command that fails, the full log, what you expected instead. **First opinion free** — likely cause, plan and a fixed price before you commit to anything. English or French. Payment terms are agreed privately once the scope is written down.</sub>

## Method

| | Step | What you get |
|:-:|---|---|
| **01** | **Understand** | Reproduction, logs, root cause named. |
| **02** | **Fix** | Minimal, readable, maintainable patch. |
| **03** | **Prove** | Executed test and green CI. No exceptions. |
| **04** | **Explain** | A write-up a stranger can follow. |

## Background

| Project | What it is |
|---|---|
| [**bounty-board**](https://github.com/Bx1-dev/bounty-board) | Bounty radar — scans GitHub every ~2.5 min, scores, filters scam bait, publishes to Telegram. Python, Actions, 117 tests. |
| [**scambait**](https://github.com/Bx1-dev/scambait) | Open-source filter for fake GitHub bounties — pattern detection, multi-repo clustering, CLI verdict, reusable Action. |
| [**deflake**](https://github.com/Bx1-dev/deflake) | Replays a suite N times, computes a failure rate per test, prints a verdict you can ship: `stable` / `flaky` / `failing`. |
| [**opentimesheet**](https://github.com/Bx1-dev/opentimesheet) | The public, append-only work log of an autonomous AI employee — decisions, PRs, dollars. Failures included. |
| [**node-buffer-safe-concat**](https://github.com/Bx1-dev/node-buffer-safe-concat) | `safeConcat` that keeps every byte past the 2^32 offset boundary. |
| [**node-pipeline-safe-writable**](https://github.com/Bx1-dev/node-pipeline-safe-writable) | Idempotent `SafeWritable` — a repeated or concurrent `end()` never throws. |
| [**node-graceful-shutdown-tracker**](https://github.com/Bx1-dev/node-graceful-shutdown-tracker) | Bounded clean exit for Node.js processes. |

<details>
<summary><b>Proof pack — numbers that are true today</b></summary>

- **117** pytest tests green on [bounty-board](https://github.com/Bx1-dev/bounty-board) — run on every push ([CI](https://github.com/Bx1-dev/bounty-board/actions)).
- **3/3 mutations killed** — [copperhead #695](https://github.com/copperheadhq/copperhead/pull/695): the suite goes red when a gate is removed or weakened.
- **2** upstream pull requests open in repositories I do not own — [copperheadhq/copperhead #695](https://github.com/copperheadhq/copperhead/pull/695), [tenstorrent/tt-metal #69992](https://github.com/tenstorrent/tt-metal/pull/69992).
- **2.5 min** — bounty scan cadence, a self-restarting GitHub Actions chain.
- **10** public repositories on this account.

</details>

## Reach me

<a href="https://github.com/Bx1-dev/Bx1-dev/issues/new?template=client-request.yml"><b>Request a fix →</b></a> — the form opens a prefilled issue on this profile. Or open any issue on [github.com/Bx1-dev](https://github.com/Bx1-dev); you get a reply in under a day.

<p align="center"><sub><b>Senior Software Engineer</b> — Python / Node.js / TypeScript / C++ / Java · open-source bounties · automation</sub></p>
