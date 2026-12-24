<h1 align="center">Bx1 — Software Engineer</h1>
<h3 align="center">Python · Node.js · TypeScript · GitHub Actions</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</p>

I build backend automation and publish fixes for bugs I can reproduce.
One rule: nothing is delivered without an executed test and a green CI run.

## Packages

- **[node-buffer-safe-concat](https://github.com/digitopia376-sketch/node-buffer-safe-concat)** ([npm](https://www.npmjs.com/package/node-buffer-safe-concat)) —
  `Buffer.concat` that keeps every byte when the destination crosses the 32-bit
  offset boundary ([nodejs/node#55422](https://github.com/nodejs/node/issues/55422);
  LTS backports open in [#68568](https://github.com/nodejs/node/pull/68568) and
  [#68580](https://github.com/nodejs/node/pull/68580)).
  16 tests, CI on Node 20/22/24.
- **[node-graceful-shutdown-tracker](https://github.com/digitopia376-sketch/node-graceful-shutdown-tracker)** ([npm](https://www.npmjs.com/package/node-graceful-shutdown-tracker)) —
  tracks in-flight async work so a process finishes it before exiting: `waitAll`,
  `drain({ timeoutMs })`, `runWithCleanup`. 15 tests, CI on Node 20/22/24.
- **[node-pipeline-safe-writable](https://github.com/digitopia376-sketch/node-pipeline-safe-writable)** ([npm](https://www.npmjs.com/package/node-pipeline-safe-writable)) —
  `Writable` whose `end()` is idempotent: a repeated call never throws and never
  re-runs finalisation. 8 tests, CI on Node 20/22/24.

## Upstream

- **[tenstorrent/tt-metal PR #69992](https://github.com/tenstorrent/tt-metal/pull/69992)** —
  `BcastShardedHProgramFactory` and `BcastShardedHOptimisedProgramFactory`
  assumed the shard core grid starts at `(0, 0)` or spans the full device width;
  the fix computes cores and offsets from the shard grid.

## Tooling

- **[BOUNTY-BROKER](https://github.com/digitopia376-sketch/bounty-board)** —
  the bot behind this workflow: scans GitHub for fresh bounties, scores them,
  publishes the best as issues, handles `/claim` from comments and pull requests,
  tracks the 10% broker fee, auto-merges the claimant's pull request once the fee
  is settled. Python, GitHub Actions, 63 pytest tests, ruff, hardened workflows.

## How I work

1. **Reproduce** — logs, a failing test, the exact conditions.
2. **Fix** — minimal patch at the root cause, not at the symptom.
3. **Prove** — executed test, green CI on the supported versions.
4. **Explain** — plain write-up, what broke and why the patch is right.

## Contact

- Open an issue on [this profile](https://github.com/digitopia376-sketch/digitopia376-sketch/issues)
  or on any repository above.
- Bounty fees and services: Binance UID `747986613` or
  [PayPal](https://www.paypal.com/ncp/payment/FB54J5R88RWFQ) (amount of your choice).

<p align="center">
  <img src="github-contribution-grid-snake.svg" alt="Contribution grid snake animation" width="880" />
</p>
