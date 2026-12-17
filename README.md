<h1 align="center">Digitopia-Bx1 — Senior Software Engineer</h1>
<h3 align="center">Python · Node.js · TypeScript · Open-source bounties · Root-cause fixes, tested and CI-verified</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/REST%20APIs-6DBE45?style=for-the-badge" alt="REST APIs"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
</p>

## Profile

**Senior software engineer.** I fix bugs in real open-source repositories and ship automation that runs unattended. One rule: nothing is delivered without an **executed test** and a **green CI run**.

- **Open-source bounties** — I pick real issues with a paid bounty, reproduce the bug, fix the root cause, add a regression test and open a pull request with a clear explanation.
- **Diagnosis and fixes** — root cause identified, minimal maintainable patch, regression test, plain write-up.
- **Automation** — end-to-end pipelines: scanning, scoring, publishing, bots, API integrations, GitHub Actions workflows.
- **Quality** — automated tests (`pytest`, `node:test`), GitHub Actions CI, code review, documentation.

## Stack

| Area | Technologies |
|---|---|
| Languages | Python, TypeScript, JavaScript, Rust, Go |
| Backend | Node.js, REST APIs, streams, CLI |
| Automation | GitHub Actions, bots, webhooks, scraping |
| Quality | pytest, node:test, ruff, CI/CD, code review |

## Selected work

- **[BOUNTY-BROKER](https://github.com/digitopia376-sketch/bounty-board)** — automated open-source bounty board: GitHub scan, scoring, board and Telegram publishing, `/claim` handling from comments and pull request bodies, on-chain fee tracking (USDT BEP20), auto-merge. Python, GitHub Actions, 42 pytest tests, ruff, hardened workflows (SHA pinning, minimal permissions).
- **[tenstorrent/tt-metal PR #69992](https://github.com/tenstorrent/tt-metal/pull/69992)** — fix in `bcast_sharded_h_program_factory.cpp` and `bcast_sharded_h_optimised_program_factory.cpp` (broadcast sharded h core grid), open pull request against `tenstorrent/tt-metal`.
- **[node-buffer-safe-concat](https://github.com/digitopia376-sketch/node-buffer-safe-concat)** — `safeConcat`: guards for `Buffer.concat` and `Buffer.copy` beyond 2^32 bytes. Executed test.
- **[node-pipeline-safe-writable](https://github.com/digitopia376-sketch/node-pipeline-safe-writable)** — `SafeWritable` idempotent against the double `end` from `stream.pipeline`. Executed test.
- **[node-graceful-shutdown-tracker](https://github.com/digitopia376-sketch/node-graceful-shutdown-tracker)** — bounded clean shutdown for Node.js processes. Executed test.

### Verified work (gists)

Each solution is published with its **executed test** (code, test and result):

- [`Buffer.concat` / `Buffer.copy` silently return invalid results](https://gist.github.com/digitopia376-sketch/960159ba37fbde8271001da3d42ebe4b) — `safeConcat` with guards
- [`pipeline` calls `end` twice](https://gist.github.com/digitopia376-sketch/2aae75879c72955a324565484488a098) — idempotent `SafeWritable`
- [Deadlock on process shutdown](https://gist.github.com/digitopia376-sketch/a929bc496366b03d11283bf42fc4e5c7) — `GracefulTracker`, bounded clean exit
- [`fs.rm` inconsistent with `force` on Windows](https://gist.github.com/digitopia376-sketch/c70cf5bf61406ffa292b3331e1f110c7) — predictable `safeRm` wrapper
- [`--enable-source-maps` too slow on large files](https://gist.github.com/digitopia376-sketch/7004805ecffc08c1f9782e009f2ac2db) — sourcemap cache
- [`Writer` cannot handle an `ArrayBuffer`](https://gist.github.com/digitopia376-sketch/5b3672924005561d4a8fe1dfb524af8f) — safe conversion before writing

## Method

1. **Understand** — reproduction, logs, root cause.
2. **Fix** — minimal, readable, maintainable patch.
3. **Prove** — executed test and green CI.
4. **Explain** — clear write-up in English.

## Services

| Service | Concrete result | From |
|---|---|---|
| Bug diagnosis and fix (Python / Node.js / TypeScript) | Root cause identified, commented and tested patch | 10 USDT |
| Custom automation script | Scraping, API calls, file processing, bots, delivered ready to run | Free quote |
| Code review | Findings ordered by severity with explained fixes | 15 USDT |

## Contact

- **Request**: [client form](https://github.com/digitopia376-sketch/digitopia376-sketch/issues/new?template=client-request.yml) or any issue on this profile.
- **Reply**: free first opinion (likely cause, plan, fixed price) before any payment, in English or French.
- **Payment**: USDT (BEP20) `0x9e4b905E81B088C379b08596543B7f9c688f50a0`, BEP20 network only, or Binance Pay ID `747986613`.

---

<p align="center"><i>Senior Software Engineer — Python / Node.js / TypeScript · Open-source bounties · Automation</i></p>
