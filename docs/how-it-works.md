# How the all-stores action works

The six steps of a run and the limits of publishing from one job.

## What it does

| Step | Runs when | Does |
| --- | --- | --- |
| 1. Check which stores run | Always | Checks presence and combinations of the inputs, decides which stores run, and stops the run with every problem it found |
| 2. Chrome token through Workload Identity Federation | Chrome runs with the Workload Identity inputs | `google-github-actions/auth` with the Chrome action's settings |
| 3. Chrome Web Store | Chrome runs and step 2 did not fail | The Chrome action |
| 4. Firefox Add-ons | Firefox runs | The Firefox action, even when Chrome failed |
| 5. Microsoft Edge Add-ons | Edge runs | The Edge action, even when Chrome or Firefox failed |
| 6. Report each store | Step 1 passed | Writes one log line per store and the summary table, and fails when a store failed |

A failed store does not skip the ones after it: each later step runs when the condition in its row holds, unless step 1 failed or the workflow was cancelled. Edge runs last because it takes longest.

What this action adds to the store actions is two small scripts, `scripts/preflight.mjs` and `scripts/report.mjs`, with no dependencies. The first reads only `true` or `false` for each input it checks, plus the `dry-run` value, and whether `ACTIONS_ID_TOKEN_REQUEST_URL` is set, which tells it that the job can request an OIDC token. The second reads only step outcomes and store outputs. Neither reads a credential value, and neither sends a request. With `id-token: write` the runner gives every `run:` step, these two included, `ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN`; the scripts read only whether the URL is set. No input reaches a `run:` script through an expression.

## Limits

- One job and one environment for every store, with the consequences under [Three separate jobs](three-jobs.md).
- The stores run one after another. The worst case is about 70 minutes: Chrome about 15, Firefox about 22 and Edge about 32. Normal runs take a few minutes. Composite steps have no `timeout-minutes`, so the job's limit is the only one; the [quick start](../README.md#quick-start) sets 75.
- Paths are relative to the workspace. `working-directory` does not apply to actions, and a job's `defaults.run.working-directory` applies only to `run:` steps.
- `node` must be on the runner's `PATH`, version 18 or later, for the two scripts. GitHub-hosted runners have it. On a self-hosted runner without it, the first step fails and no store runs; add `actions/setup-node` before this action. The store actions themselves run on the runner's own Node.
- No Chrome `rollout-only` and no Firefox waits or signed file download; see [What it leaves to the store actions](../README.md#what-it-leaves-to-the-store-actions).
- No Safari, Opera add-ons or other stores. Brave, Opera and Vivaldi users can install from the Chrome Web Store.
- One set of credentials per store. To publish two Chrome items, use two steps.
- Everything each store cannot do applies here: see the Limits sections of the [Chrome](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/how-it-works.md#limits), [Firefox](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/how-it-works.md#limits) and [Edge](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/how-it-works.md#limits) actions.
