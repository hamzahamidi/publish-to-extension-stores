# Publish to every store in one step

What each store needs first, choosing stores, dry runs, rollouts, signed CRX files, drafts, notes and outputs.

## Before you start

Each store needs a one-time setup that no API can do, the same as with the store actions:

- **Chrome Web Store.** The item exists in the Developer Dashboard, with its Store listing and Privacy tabs filled out, and the publisher account has 2-step verification. See the Chrome action's [Before you start](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/publish.md#before-you-start).
- **Firefox Add-ons.** The add-on exists on addons.mozilla.org, and the package carries its ID in `browser_specific_settings.gecko.id`. See the Firefox action's [Before you start](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/publish.md#before-you-start).
- **Microsoft Edge Add-ons.** The extension was published once through Partner Center, and you have its product ID, the GUID on its overview page. The API key expires after 72 days. See the Edge action's [Before you start](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/publish.md#before-you-start) and [Rotating the API key](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/credentials.md#rotating-the-api-key).
- **Every store.** Raise `version` in `manifest.json` for every release.
- **One writer per item.** Nothing else should upload to the same Chrome item, Firefox add-on or Edge product while a run is going: not the dashboards, not another workflow. The `extension-stores` concurrency group in the [quick start](#the-full-workflow) keeps two releases of this workflow apart.

## The full workflow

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

## One or two stores

A store runs when any of its credential inputs is set. Leave out every input of a store you do not publish to:

| Store | Runs when any of these is set |
| --- | --- |
| Chrome | `chrome-workload-identity-provider`, `chrome-service-account`, `chrome-access-token`, `chrome-client-id`, `chrome-client-secret`, `chrome-refresh-token` |
| Firefox | `firefox-api-key`, `firefox-api-secret` |
| Edge | `edge-api-key`, `edge-client-id` |

"Any" rather than "all": a store with part of its credentials, such as a mistyped secret name that evaluates to an empty string, fails with a message naming the empty input instead of being skipped. For the same reason, the action fails when `chrome-item-id`, `firefox-addon-id` or `edge-product-id` is set while every credential input of that store is empty: that is most often a job without its `environment:`, or a secret missing from it. To switch a store off, remove its identifier together with its credentials.

## Trying it first

`dry-run: true` goes to every store action that runs. Each one checks its inputs and its package and reports what a real run would do, without uploading:

| Store | What its dry run does |
| --- | --- |
| Chrome | Reads the package, gets the token and reads the item status, so it proves that the credentials can read the item |
| Firefox | Runs every local check and every read (the site status, the add-on, your author role, the version and the upload list) and sends no POST or PATCH, so it proves that the credentials work |
| Edge | Checks the inputs and the ZIP and sends nothing to Microsoft, so it proves nothing about the credentials |

With Workload Identity Federation, the auth step still runs, because the Chrome dry run reads the store with the token. To start a dry run by hand, give the workflow a `workflow_dispatch` trigger with a boolean `dry-run` input, pass `dry-run: ${{ inputs.dry-run }}` to this action, and pick a release tag under "Use workflow from", because the environment admits only tag runs. A push run leaves the input empty, which means `false`.

## Partial rollout on Chrome

```yaml
          chrome-deploy-percentage: 10
```

Google allows a rollout percentage only for items with more than 10,000 seven-day active users, and only upward. To raise the published version later, run the release again with `chrome-deploy-percentage: 50`: Chrome finds its version published and raises it (`chrome-result: raised`), while Firefox finds its version and ends `skipped`. Edge uploads again and fails with `InProgressSubmission` while its version is in certification (see [Re-running a release](failures-and-reruns.md#re-running-a-release)), so for a rollout change alone, prefer the Chrome action's `rollout-only` in its own job. See the Chrome action's [Partial rollout](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/partial-rollout.md). `chrome-skip-review` and `chrome-block-on-warnings` pass the matching store options.

## A signed CRX for Chrome

For an item opted in to Verified CRX Uploads, sign in a job of its own, with the key in its own environment, and pass the CRX to `chrome-crx` instead of `chrome-zip`:

```yaml
  sign:
    needs: build
    runs-on: ubuntu-latest
    environment: crx-signing
    permissions: {}
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - id: sign
        uses: hamzahamidi/publish-to-chrome-web-store/sign@v1
        with:
          zip: chrome.zip
          private-key: ${{ secrets.CRX_PRIVATE_KEY }}
      - uses: actions/upload-artifact@v7
        with:
          name: extension-crx
          path: ${{ steps.sign.outputs.crx }}
```

The publish job then needs `sign` too, downloads `extension-crx` next to `extension`, and passes `chrome-crx: chrome.crx`. The signing key and the store credentials never share a job. See the Chrome action's [With Verified CRX Uploads](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/verified-crx.md).

## Unlisted on Firefox

`firefox-channel: unlisted` submits the version for signing for self-distribution. The run ends once AMO accepts the version. To wait for the signed file and download it, run the Firefox action with its `signed-xpi` input in a later job; see the Firefox action's [Unlisted, with the signed file](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/unlisted.md).

## A draft on Edge

`edge-publish: false` uploads the ZIP into the Edge draft and submits nothing, so you can check it in Partner Center and publish there. See the Edge action's [Uploading a draft, publishing by hand](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/publish.md#uploading-a-draft-publishing-by-hand). `chrome-publish: false` does the same on Chrome. AMO has no drafts.

## Notes for reviewers and testers

```yaml
          firefox-source: firefox-source.zip
          firefox-release-notes: Adds a settings page.
          firefox-approval-notes: npm ci && npm run build
          edge-certification-notes: |
            Test account: reviewer@example.com
            Click the toolbar button.
```

See the Firefox action's [Source code and notes](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/source-and-notes.md) and the Edge action's [Notes for the certification testers](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/publish.md#notes-for-the-certification-testers).

## Reading the outputs

Outputs are set even when the step fails. Read them from a later step with `if: always()`:

```yaml
      - id: stores
        uses: hamzahamidi/publish-to-extension-stores@v1
        with:
          firefox-api-key: ${{ secrets.AMO_API_KEY }}
          firefox-api-secret: ${{ secrets.AMO_API_SECRET }}
          firefox-addon-id: my-extension@example.com
          firefox-zip: firefox.zip
          firefox-channel: listed
      - if: always() && steps.stores.outputs.firefox-edit-url != ''
        env:
          VERSION: ${{ steps.stores.outputs.firefox-version }}
          STATE: ${{ steps.stores.outputs.firefox-state }}
          EDIT_URL: ${{ steps.stores.outputs.firefox-edit-url }}
        run: |
          echo "Firefox $VERSION is $STATE on AMO: $EDIT_URL" >> "$GITHUB_STEP_SUMMARY"
```
