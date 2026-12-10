# Persistence team sample (`team-persistence`)

Three focused Playwright tests covering task persistence in [Playwright's TodoMVC demo](https://demo.playwright.dev/todomvc/). This repository acts as the third of three independent QA team workloads running on the shared [`ci-platform`](https://github.com/testingwithekki/ci-platform) infrastructure.

## Workflows

This is a **public** repository under [`testingwithekki`](https://github.com/testingwithekki). Neither workflow triggers on pull requests so untrusted fork PRs cannot execute on self-hosted runners.

- **v2 (`qa-platform-v2.yml`):** Calls [`ci-platform/.github/workflows/playwright-v2.yml`](https://github.com/testingwithekki/ci-platform/blob/main/.github/workflows/playwright-v2.yml) via manual `workflow_dispatch` on ephemeral one-job JIT Compute Engine runners (`qa-platform-v2`) and archives reports/traces to a private team GCS bucket via GitHub OIDC. See [`EXPERIMENT-V2.md`](https://github.com/testingwithekki/ci-platform/blob/main/EXPERIMENT-V2.md) for live run evidence.
- **v1 (`playwright.yml`, archived/disabled):** Called the single-VM `qa-playwright` runner during the initial baseline queueing experiment. See [`EXPERIMENT.md`](https://github.com/testingwithekki/ci-platform/blob/main/EXPERIMENT.md) for results and disposal proof.

## Run locally

```bash
npm ci
npx playwright install chromium
npm test
```

If browser downloads are unavailable and Chrome is already installed locally, set `PLAYWRIGHT_USE_INSTALLED_CHROME=1`. Set `DEMO_FAIL=true` to intentionally trigger a failure for trace/report verification.
