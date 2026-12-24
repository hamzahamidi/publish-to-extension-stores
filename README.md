# Publish to Extension Stores

[![CI](https://github.com/hamzahamidi/publish-to-extension-stores/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-extension-stores/actions/workflows/ci.yml)
[![CodeQL](https://github.com/hamzahamidi/publish-to-extension-stores/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-extension-stores/actions/workflows/codeql.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-extension-stores?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-extension-stores)
[![runtime deps](https://img.shields.io/badge/runtime%20deps-0-2ea44f)](package.json)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-extension-stores)](LICENSE)

Publish one extension release to the Chrome Web Store, Firefox Add-ons and Microsoft Edge Add-ons from one GitHub Actions step.

- **One step, three stores.** It runs [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store), [publish-to-firefox-add-ons](https://github.com/hamzahamidi/publish-to-firefox-add-ons) and [publish-to-edge-add-ons](https://github.com/hamzahamidi/publish-to-edge-add-ons) one after another, each pinned to the commit of a release.
- **One store failing does not stop the others.** Every configured store runs even when an earlier one failed. The step fails at the end and reports each store's outcome and outputs.
- **Checked before anything uploads.** Half of the Chrome refresh token trio, a Firefox key without a channel or an Edge key without a product ID stops the run before any store receives a request.
- **Short-lived Chrome token.** With Workload Identity Federation the action gets a 30-minute Google token itself. Firefox and Edge take their stores' API keys.
- **Every option that shapes a release.** Signed CRX uploads and partial rollouts on Chrome, listed or unlisted Firefox versions with source code and notes, Edge drafts and certification notes, and one shared dry run.

**One job holds every credential.** This action publishes to all three stores from one step in one job. Every credential you pass is present in that job, the AMO and Edge secrets live in the same environment as your Chrome route, and with Workload Identity Federation every step of the job, the Firefox and Edge actions included, can request the GitHub OIDC token that Google accepts for your Chrome item. The recommended setup is the three store actions in three jobs, each with its own environment that holds only its store's credential: see [Three separate jobs](docs/three-jobs.md). Use this action when one approval and a shorter workflow matter more to you than keeping each store's credential away from the other stores' code.

Full guides are in [docs/](docs/README.md) and on the [documentation site](https://hamidihamza.com/extension-publishing/all-stores/).

## Quick start

After the [one-time setup](docs/publish.md#before-you-start) on each store and the [credentials](docs/credentials.md) in an `extension-stores` environment, add this workflow:

```yaml
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      # ... build dist/chrome/, dist/firefox/ and dist/edge/ ...
      - run: |
          (cd dist/chrome && zip -qr ../../chrome.zip .)
          (cd dist/firefox && zip -qr ../../firefox.zip .)
          (cd dist/edge && zip -qr ../../edge.zip .)
      - uses: actions/upload-artifact@v7
        with:
          name: extension
          path: |
            chrome.zip
            firefox.zip
            edge.zip

  publish:
    needs: build
    runs-on: ubuntu-latest
    environment: extension-stores
    permissions:
      id-token: write
    timeout-minutes: 75
    concurrency:
      group: extension-stores
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - uses: hamzahamidi/publish-to-extension-stores@v1
        with:
          chrome-workload-identity-provider: ${{ vars.CWS_WIF_PROVIDER }}
          chrome-service-account: ${{ vars.CWS_SERVICE_ACCOUNT }}
          chrome-publisher-id: your-publisher-id
          chrome-item-id: abcdefghijklmnopabcdefghijklmnop
          chrome-zip: chrome.zip
          firefox-api-key: ${{ secrets.AMO_API_KEY }}
          firefox-api-secret: ${{ secrets.AMO_API_SECRET }}
          firefox-addon-id: my-extension@example.com
          firefox-zip: firefox.zip
          firefox-channel: listed
          edge-api-key: ${{ secrets.EDGE_API_KEY }}
          edge-client-id: ${{ secrets.EDGE_CLIENT_ID }}
          edge-product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
          edge-zip: edge.zip
```

The build runs in its own job without credentials. Add `dry-run: true` to the last step for a first run that uploads nothing. When one ZIP suits every browser, pass the same file to the three `*-zip` inputs; Firefox needs `browser_specific_settings.gecko.id` in its manifest.

## Why this action

- **One approval per release.** One environment, one reviewer approval and one publish job of about 30 lines, where three jobs take three environments, three approvals and about 70 lines.
- **Three store actions that fit together.** Each release of this action pins the three store actions and `google-github-actions/auth` by commit. CI runs it against each store action's own mock at those commits, then runs that store's own verifier.
- **The store actions do the work.** This action sends no request of its own. Each store action keeps its own checks, its safe re-runs and its masking of credentials; this action decides which of them run and reports what they did.

Not affiliated with or endorsed by Google, Mozilla or Microsoft. Chrome Web Store is a trademark of Google LLC. Firefox is a trademark of the Mozilla Foundation. Microsoft Edge is a trademark of Microsoft Corporation.

## Before you start

The extension must already exist in every store you publish to, every release needs a higher `version` in `manifest.json`, and only one writer should upload at a time. See [what each store needs](docs/publish.md#before-you-start).

## Credentials

- <a id="one-environment"></a>[One environment](docs/credentials.md#one-environment): the `extension-stores` environment and its four secrets
- [Chrome](docs/credentials.md#chrome): Workload Identity Federation (recommended), an access token or a refresh token

## Usage

- <a id="one-or-two-stores"></a>[One or two stores](docs/publish.md#one-or-two-stores): which inputs turn a store on
- <a id="trying-it-first"></a>[Trying it first](docs/publish.md#trying-it-first): what a dry run proves on each store
- <a id="partial-rollout-on-chrome"></a>[Partial rollout on Chrome](docs/publish.md#partial-rollout-on-chrome): submit to a share of users and raise it later
- <a id="a-signed-crx-for-chrome"></a>[A signed CRX for Chrome](docs/publish.md#a-signed-crx-for-chrome): sign in a job of its own
- <a id="unlisted-on-firefox"></a>[Unlisted on Firefox](docs/publish.md#unlisted-on-firefox): signing for self-distribution
- <a id="a-draft-on-edge"></a>[A draft on Edge](docs/publish.md#a-draft-on-edge): upload without submitting
- <a id="notes-for-reviewers-and-testers"></a>[Notes for reviewers and testers](docs/publish.md#notes-for-reviewers-and-testers): source code, release notes and certification notes
- <a id="reading-the-outputs"></a>[Reading the outputs](docs/publish.md#reading-the-outputs): a later step with `if: always()`

## Failures and re-runs

- <a id="one-store-fails"></a>[One store fails](docs/failures-and-reruns.md#one-store-fails): the others still run, and the step fails at the end
- <a id="re-running-a-release"></a>[Re-running a release](docs/failures-and-reruns.md#re-running-a-release): Chrome and Firefox skip a version already there; Edge can fail with `InProgressSubmission`

## Inputs

Each store input keeps its store action's name behind a prefix: `chrome-`, `firefox-` or `edge-`. Descriptions in `action.yml` quote the store action's own description, so input names inside them are the store action's names, without the prefix. Defaults are the store actions' defaults. Paths resolve against the workspace, as `working-directory` does not apply to actions.

### Shared and Chrome token inputs

| Input | Goes to | Default | Notes |
| --- | --- | --- | --- |
| `dry-run` | `dry-run` of every store action that runs | `false` | `true` or `false`, in the spellings the store actions accept |
| `chrome-workload-identity-provider` | `workload_identity_provider` of `google-github-actions/auth` | | Full resource name of the provider. An identifier, not a secret: store it as a repository variable |
| `chrome-service-account` | `service_account` of `google-github-actions/auth` | | Email of the service account linked to the publisher. Pass it with `chrome-workload-identity-provider` |

### Chrome

| Input | Chrome action input | Default | Notes |
| --- | --- | --- | --- |
| `chrome-access-token` | `access-token` | | Also receives the token from `google-github-actions/auth` in the Workload Identity form |
| `chrome-client-id` | `client-id` | | Refresh token form, with the next two |
| `chrome-client-secret` | `client-secret` | | Refresh token form |
| `chrome-refresh-token` | `refresh-token` | | Refresh token form |
| `chrome-publisher-id` | `publisher-id` | | Required when Chrome runs |
| `chrome-item-id` | `item-id` | | Required when Chrome runs |
| `chrome-zip` | `zip` | | Exactly one of `chrome-zip` and `chrome-crx` when Chrome runs |
| `chrome-crx` | `crx` | | A CRX3 signed in another job |
| `chrome-publish` | `publish` | `true` | `false` uploads a draft |
| `chrome-deploy-percentage` | `deploy-percentage` | | Initial rollout on submit, or a raise for the version already published |
| `chrome-skip-review` | `skip-review` | `false` | |
| `chrome-block-on-warnings` | `block-on-warnings` | `false` | |
| `chrome-publish-type` | `publish-type` | `default` | `staged` holds the approved version |

### Firefox

| Input | Firefox action input | Default | Notes |
| --- | --- | --- | --- |
| `firefox-api-key` | `api-key` | | Required when Firefox runs |
| `firefox-api-secret` | `api-secret` | | Required when Firefox runs |
| `firefox-addon-id` | `addon-id` | | Required when Firefox runs |
| `firefox-zip` | `zip` | | Required when Firefox runs. A `.zip` or `.xpi` |
| `firefox-channel` | `channel` | | Required when Firefox runs: `listed` or `unlisted`. No default, so nothing is published publicly by accident |
| `firefox-source` | `source` | | ZIP of the source code |
| `firefox-release-notes` | `release-notes` | | In English (en-US) |
| `firefox-approval-notes` | `approval-notes` | | For Mozilla reviewers |
| `firefox-compatibility` | `compatibility` | | JSON, AMO's applications and versions for the version. Omit to use `manifest.json` |

### Edge

| Input | Edge action input | Default | Notes |
| --- | --- | --- | --- |
| `edge-api-key` | `api-key` | | Required when Edge runs |
| `edge-client-id` | `client-id` | | Required when Edge runs. Pass it from a secret |
| `edge-product-id` | `product-id` | | Required when Edge runs. The GUID from Partner Center |
| `edge-zip` | `zip` | | Required when Edge runs |
| `edge-publish` | `publish` | `true` | `false` uploads into the draft only |
| `edge-certification-notes` | `certification-notes` | | For the certification testers |

## What it leaves to the store actions

Four store inputs and one output stay out, because they act on a version that is already out or hold the job after submission, in a job that holds every store's credential:

| Store input or output | Why it stays out | Where to use it |
| --- | --- | --- |
| Chrome input `rollout-only` | Raises the rollout of the published version without uploading anything: an operation on a version already out | The Chrome action in its own job; see [Partial rollout](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/partial-rollout.md) |
| Firefox input `wait` | Holds the step until AMO signs or rejects the version, up to 360 minutes | The Firefox action in a later job; see [After a listed submission](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/publish.md#after-a-listed-submission) |
| Firefox input `wait-timeout` | Applies only with `wait` or `signed-xpi` | Same |
| Firefox input `signed-xpi` | Unlisted only: waits for signing, then downloads the signed file | The Firefox action in its own job; see [Unlisted, with the signed file](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/unlisted.md) |
| Firefox output `signed-xpi` | Always empty without the `signed-xpi` input | Same |

## Outputs

| Output | Value |
| --- | --- |
| `chrome-outcome` | `success`, `failure` or `skipped`. `failure` also when `google-github-actions/auth` failed |
| `chrome-result` | `submitted`, `uploaded`, `skipped`, `raised` or `dry-run` |
| `chrome-state` | Store state of the version when the Chrome action finished, such as `PENDING_REVIEW` |
| `chrome-version` | Version read from the package |
| `firefox-outcome` | `success`, `failure` or `skipped` |
| `firefox-result` | `submitted`, `skipped` or `dry-run` |
| `firefox-state` | AMO file status: `unreviewed`, `public` or `disabled` |
| `firefox-version` | Version read from `manifest.json` |
| `firefox-version-id` | AMO's numeric version ID |
| `firefox-edit-url` | The version's Developer Hub page |
| `edge-outcome` | `success`, `failure` or `skipped` |
| `edge-result` | `submitted`, `uploaded`, `skipped` or `dry-run`. Empty when the run fails |
| `edge-version` | Version read from `manifest.json` |
| `edge-error-code` | Microsoft's `errorCode` of a failed operation, such as `InProgressSubmission`. Set also when the step fails |

The `*-outcome` outputs are GitHub's step outcomes. `skipped` there means the store action did not run: the store had no credential inputs, or the action refused the run before any store started. The step's own outcome tells the two apart. The `*-result` outputs are each store's own words: `skipped` in `chrome-result` or `firefox-result` means the version was already in the store, and in `edge-result` that Microsoft reported no change since the last submission. Firefox writes each output as soon as it knows it, so `firefox-result: submitted` with `firefox-outcome: failure` means the version was created and a later request failed. No output carries a token.

## What it does

It checks which stores run, gets the Chrome token when asked, runs the Chrome, Firefox and Edge actions in that order, and reports each one. See [the six steps](docs/how-it-works.md#what-it-does).

## Three separate jobs

The recommended setup keeps each store's credential in its own job and environment. See [the full workflow and a comparison](docs/three-jobs.md).

## Trust and security

Every action this one runs is pinned to a full commit SHA. Its own two scripts never read a credential and send no request. One job holds every credential you pass. See [the details](docs/trust-and-security.md).

## Versions

This release runs:

| Action | Version | Commit |
| --- | --- | --- |
| [google-github-actions/auth](https://github.com/google-github-actions/auth) | v3.0.0 | `7c6bc770dae815cd3e89ee6cdf493a5fab2cc093` |
| [hamzahamidi/publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store) | v1.2.2 | `c8919147f8de0d6f1129bec36345e4a9aa638af9` |
| [hamzahamidi/publish-to-firefox-add-ons](https://github.com/hamzahamidi/publish-to-firefox-add-ons) | v1.1.0 | `d68c8e16ec0a95a8370cc3c77d85455627aa2441` |
| [hamzahamidi/publish-to-edge-add-ons](https://github.com/hamzahamidi/publish-to-edge-add-ons) | v1.0.0 | `4efbcdd7ee5fef9612ff586e4ad4a9adda919e02` |

Each store action release needs a release of this action, which Dependabot proposes. A store release with a security fix gets a release of this action the same day, other store releases within a week. The version moves at least as far as the largest inner move:

| Change in the release | Version bump |
| --- | --- |
| Inner patch releases only, or a fix in this action | Patch |
| An inner minor release, which may bring inputs or outputs that this action maps or leaves out | Minor |
| An inner major release, an input or output removed or renamed, or a mapped input moved to the table of inputs left out | Major |

Use `@v1`, which follows the newest immutable `1.x.y` release. Where your organization requires full SHAs, pin the release commit with its version as a comment: `hamzahamidi/publish-to-extension-stores@<commit> # v1.0.0`. Every action nested inside is pinned by SHA too.

## Limits

The stores run one after another, in one job and one environment, with one set of credentials per store. See [all limits](docs/how-it-works.md#limits).

## FAQ

- <a id="do-i-need-all-three-stores"></a>[Do I need all three stores?](docs/faq.md#do-i-need-all-three-stores)
- <a id="does-it-store-a-secret"></a>[Does it store a secret?](docs/faq.md#does-it-store-a-secret)
- <a id="is-a-re-run-safe"></a>[Is a re-run safe?](docs/faq.md#is-a-re-run-safe)
- <a id="can-i-pin-a-store-action-version-myself"></a>[Can I pin a store action version myself?](docs/faq.md#can-i-pin-a-store-action-version-myself)
- <a id="why-not-a-reusable-workflow"></a>[Why not a reusable workflow?](docs/faq.md#why-not-a-reusable-workflow)
- <a id="does-it-need-google-cloud"></a>[Does it need Google Cloud?](docs/faq.md#does-it-need-google-cloud)
- <a id="is-it-made-by-google-mozilla-or-microsoft"></a>[Is it made by Google, Mozilla or Microsoft?](docs/faq.md#is-it-made-by-google-mozilla-or-microsoft)

## Development

Node.js 24 or later:

```bash
npm ci
node scripts/fetch-stores.ts
npm run typecheck
npm test
```

`scripts/fetch-stores.ts` clones each store action at the commit `action.yml` pins into `stores/`, which the parity test reads. The parity test fails when a store action declares an input or output this action neither maps nor leaves out, and prints the YAML to add. `node scripts/check-pins.ts` checks that each version comment in `action.yml` names the tag of the pinned commit. The mock jobs in `.github/workflows/ci.yml` run the action against each store action's own mock and verifier at the pinned commits.

## License

[MIT](LICENSE)
