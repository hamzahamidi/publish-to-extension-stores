# Publish to Extension Stores

Publish one extension release to any of the Chrome Web Store, Firefox Add-ons and Microsoft Edge Add-ons, from one GitHub Actions step.

### [Documentation website](https://hamidihamza.com/extension-publishing/all-stores/)

[![CI](https://github.com/hamzahamidi/publish-to-extension-stores/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-extension-stores/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-extension-stores?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-extension-stores)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-extension-stores)](LICENSE)

- **Only the stores you use.** Leave out a store's inputs to skip it.
- **One failure does not stop the others.** Once the inputs pass the first checks, every store runs. The step reports each result, and fails if any store failed.
- **Built on three actions.** It runs the [Chrome](https://github.com/hamzahamidi/publish-to-chrome-web-store), [Firefox](https://github.com/hamzahamidi/publish-to-firefox-add-ons) and [Edge](https://github.com/hamzahamidi/publish-to-edge-add-ons) actions, each pinned to a commit.

**Is this the right action?** Use it when one approval and a shorter workflow matter most. One job then holds every credential you pass, and with GitHub OIDC for Chrome, every step of that job can request the OIDC token. To keep the stores apart, use [three separate jobs](https://hamidihamza.com/extension-publishing/all-stores/three-jobs/), the recommended setup.

## Quick start

1. **Check each store.** The extension must already exist in every store you use, and Edge needs one published version. See the [requirements](https://hamidihamza.com/extension-publishing/all-stores/publish/#before-you-start).
2. **Set up the credentials.** Follow the [credentials guide](https://hamidihamza.com/extension-publishing/all-stores/credentials/) to create an `extension-stores` environment. For Chrome with OIDC, the Google setup must name `extension-stores` too, or Google rejects the run. The guide shows the command.
3. **Add the workflow.** Copy the [full workflow](https://hamidihamza.com/extension-publishing/all-stores/publish/#the-full-workflow) to `.github/workflows/publish.yml`. Add your build commands and replace the store IDs. For a store you skip, remove its inputs, its `zip` command and its artifact path.
4. **Release.** Raise `version` in `manifest.json`, commit, and push a tag such as `v1.2.3`. Approve the job if GitHub asks.

To test first, add `dry-run: true` to the last step. A [dry run](https://hamidihamza.com/extension-publishing/all-stores/publish/#trying-it-first) uploads nothing. It checks the Chrome and Firefox credentials, but not the Edge ones.

The publish job in that workflow:

```yaml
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

## Inputs

<details>
<summary>Show all 31 inputs</summary>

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

</details>

## Outputs

<details>
<summary>Show all 14 outputs</summary>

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

</details>

## Guides

| Guide | What it covers |
| --- | --- |
| <a id="before-you-start"></a><a id="usage"></a><a id="one-or-two-stores"></a><a id="trying-it-first"></a><a id="partial-rollout-on-chrome"></a><a id="a-signed-crx-for-chrome"></a><a id="unlisted-on-firefox"></a><a id="a-draft-on-edge"></a><a id="notes-for-reviewers-and-testers"></a><a id="reading-the-outputs"></a>[Publish](https://hamidihamza.com/extension-publishing/all-stores/publish/) | Requirements, the full workflow and each store's options |
| <a id="credentials"></a><a id="one-environment"></a>[Credentials](https://hamidihamza.com/extension-publishing/all-stores/credentials/) | One environment and its secrets |
| <a id="three-separate-jobs"></a>[Three separate jobs](https://hamidihamza.com/extension-publishing/all-stores/three-jobs/) | The recommended setup, compared with this action |
| <a id="failures-and-re-runs"></a><a id="one-store-fails"></a><a id="re-running-a-release"></a>[Failures and re-runs](https://hamidihamza.com/extension-publishing/all-stores/failures-and-reruns/) | When one store fails, and what a re-run does |
| <a id="what-it-does"></a><a id="limits"></a><a id="why-this-action"></a><a id="what-it-leaves-to-the-store-actions"></a>[How it works](https://hamidihamza.com/extension-publishing/all-stores/how-it-works/) | Each step, the limits and the inputs left out |
| <a id="versions"></a>[Versions](https://hamidihamza.com/extension-publishing/all-stores/versions/) | The store action versions this release runs |
| <a id="trust-and-security"></a>[Trust and security](https://hamidihamza.com/extension-publishing/all-stores/trust-and-security/) | Pinned actions, masking and requests |
| <a id="faq"></a><a id="do-i-need-all-three-stores"></a><a id="does-it-store-a-secret"></a><a id="is-a-re-run-safe"></a><a id="can-i-pin-a-store-action-version-myself"></a><a id="why-not-a-reusable-workflow"></a><a id="does-it-need-google-cloud"></a><a id="is-it-made-by-google-mozilla-or-microsoft"></a>[FAQ](https://hamidihamza.com/extension-publishing/all-stores/faq/) | Short answers to common questions |

The same pages are in this repository under [docs/](docs/README.md).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)

Not affiliated with or endorsed by Google, Mozilla or Microsoft. Chrome Web Store is a trademark of Google LLC. Firefox is a trademark of the Mozilla Foundation. Microsoft Edge is a trademark of Microsoft Corporation.
