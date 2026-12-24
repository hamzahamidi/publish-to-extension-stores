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
- The stores run one after another. The worst case is about 70 minutes: Chrome about 15, Firefox about 22 and Edge about 32. Normal runs take a few minutes. Composite steps have no `timeout-minutes`, so the job's limit is the only one; the [quick start](publish.md#the-full-workflow) sets 75.
- Paths are relative to the workspace. `working-directory` does not apply to actions, and a job's `defaults.run.working-directory` applies only to `run:` steps.
- `node` must be on the runner's `PATH`, version 18 or later, for the two scripts. GitHub-hosted runners have it. On a self-hosted runner without it, the first step fails and no store runs; add `actions/setup-node` before this action. The store actions themselves run on the runner's own Node.
- No Chrome `rollout-only` and no Firefox waits or signed file download; see [What it leaves to the store actions](#what-it-leaves-to-the-store-actions).
- No Safari, Opera add-ons or other stores. Brave, Opera and Vivaldi users can install from the Chrome Web Store.
- One set of credentials per store. To publish two Chrome items, use two steps.
- Everything each store cannot do applies here: see the Limits sections of the [Chrome](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/how-it-works.md#limits), [Firefox](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/how-it-works.md#limits) and [Edge](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/how-it-works.md#limits) actions.

## Why this action

- **One step, three stores.** It runs [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store), [publish-to-firefox-add-ons](https://github.com/hamzahamidi/publish-to-firefox-add-ons) and [publish-to-edge-add-ons](https://github.com/hamzahamidi/publish-to-edge-add-ons) one after another, each pinned to the commit of a release.
- **One store failing does not stop the others.** Every configured store runs even when an earlier one failed. The step fails at the end and reports each store's outcome and outputs.
- **Checked before anything uploads.** Half of the Chrome refresh token trio, a Firefox key without a channel or an Edge key without a product ID stops the run before any store receives a request.
- **Short-lived Chrome token.** With Workload Identity Federation the action gets a 30-minute Google token itself. Firefox and Edge take their stores' API keys.
- **Release options.** Signed CRX uploads and partial rollouts on Chrome, listed or unlisted Firefox versions with source code and notes, Edge drafts and certification notes, and one shared dry run.
- **One approval per release.** One environment, one reviewer approval and one publish job of about 30 lines, where three jobs take three environments, three approvals and about 70 lines.
- **Three store actions that fit together.** Each release of this action pins the three store actions and `google-github-actions/auth` by commit. CI runs it against each store action's own mock at those commits, then runs that store's own verifier.
- **The store actions do the work.** This action sends no request of its own. Each store action keeps its own checks, its safe re-runs and its masking of credentials; this action decides which of them run and reports what they did.

**One job holds every credential.** This action publishes to all three stores from one step in one job. Every credential you pass is present in that job, the AMO and Edge secrets live in the same environment as your Chrome route, and with Workload Identity Federation every step of the job, the Firefox and Edge actions included, can request the GitHub OIDC token that Google accepts for your Chrome item. The recommended setup is the three store actions in three jobs, each with its own environment that holds only its store's credential: see [Three separate jobs](three-jobs.md). Use this action when one approval and a shorter workflow matter more to you than keeping each store's credential away from the other stores' code.

## What it leaves to the store actions

Four store inputs and one output stay out, because they act on a version that is already out or hold the job after submission, in a job that holds every store's credential:

| Store input or output | Why it stays out | Where to use it |
| --- | --- | --- |
| Chrome input `rollout-only` | Raises the rollout of the published version without uploading anything: an operation on a version already out | The Chrome action in its own job; see [Partial rollout](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/partial-rollout.md) |
| Firefox input `wait` | Holds the step until AMO signs or rejects the version, up to 360 minutes | The Firefox action in a later job; see [After a listed submission](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/publish.md#after-a-listed-submission) |
| Firefox input `wait-timeout` | Applies only with `wait` or `signed-xpi` | Same |
| Firefox input `signed-xpi` | Unlisted only: waits for signing, then downloads the signed file | The Firefox action in its own job; see [Unlisted, with the signed file](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/unlisted.md) |
| Firefox output `signed-xpi` | Always empty without the `signed-xpi` input | Same |
