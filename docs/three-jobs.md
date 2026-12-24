# Three separate jobs

The recommended setup: one job and one environment per store, compared with the one-step action.

The recommended setup keeps each store's credential in its own job and environment. Give each environment a required reviewer and a deployment rule that only allows your release tags:

- `chrome-web-store` for Chrome, as the Chrome action's [Setting up Workload Identity Federation](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/oidc-setup.md) creates it. Its provider condition must name `chrome-web-store`: if you applied the `extension-stores` update under [Chrome](credentials.md#chrome), run that `gcloud` command again with `chrome-web-store` in its place.
- `firefox-add-ons` for Firefox, holding `AMO_API_KEY` and `AMO_API_SECRET`. See the Firefox action's [The credential](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/credential.md).
- `edge-add-ons` for Edge, holding `EDGE_API_KEY` and `EDGE_CLIENT_ID`. See the Edge action's [Credentials](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/credentials.md).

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

  chrome:
    needs: build
    runs-on: ubuntu-latest
    environment: chrome-web-store
    permissions:
      id-token: write
    concurrency:
      group: chrome-web-store
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.CWS_WIF_PROVIDER }}
          service_account: ${{ vars.CWS_SERVICE_ACCOUNT }}
          token_format: access_token
          access_token_scopes: https://www.googleapis.com/auth/chromewebstore
          access_token_lifetime: 1800s
          create_credentials_file: false
          export_environment_variables: false
      - uses: hamzahamidi/publish-to-chrome-web-store@v1
        with:
          access-token: ${{ steps.auth.outputs.access_token }}
          publisher-id: your-publisher-id
          item-id: abcdefghijklmnopabcdefghijklmnop
          zip: chrome.zip

  firefox:
    needs: build
    runs-on: ubuntu-latest
    environment: firefox-add-ons
    permissions: {}
    concurrency:
      group: firefox-add-ons
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - uses: hamzahamidi/publish-to-firefox-add-ons@v1
        with:
          api-key: ${{ secrets.AMO_API_KEY }}
          api-secret: ${{ secrets.AMO_API_SECRET }}
          addon-id: my-extension@example.com
          zip: firefox.zip
          channel: listed

  edge:
    needs: build
    runs-on: ubuntu-latest
    environment: edge-add-ons
    permissions: {}
    timeout-minutes: 40
    concurrency:
      group: edge-add-ons
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - uses: hamzahamidi/publish-to-edge-add-ons@v1
        with:
          api-key: ${{ secrets.EDGE_API_KEY }}
          client-id: ${{ secrets.EDGE_CLIENT_ID }}
          product-id: d34f98f5-f9b7-42b1-bebb-98707202b21d
          zip: edge.zip
```

| | This action, one job | The store actions, three jobs |
| --- | --- | --- |
| Jobs after the build | 1 | 3 |
| Environments and approvals | 1 environment, 1 approval | 3 environments, 3 approvals (a reviewer can approve several at once) |
| Who can read each credential | Every step of the job: the three store actions, auth, and this action's scripts (which read only presence flags) | Only the steps of that store's job |
| Who can request an OIDC token Google accepts | Every step of the job | Only the Chrome job |
| Where the AMO and Edge secrets live | The environment the Workload Identity condition names | Their own environments |
| One store fails | The others still run; the step fails at the end | The other jobs are unaffected; each job has its own status |
| Re-running after a failure | Re-runs all three: Chrome and Firefox end `skipped`, Edge can fail with `InProgressSubmission` | "Re-run failed jobs" repeats only the store that failed |
| Time | The sum of the three, about 70 minutes at worst | The longest one, since the jobs run in parallel |
| Concurrency and time limit | One group and one limit for all three | One per store |
| Store options | Every submission input; not Chrome `rollout-only` or the Firefox waits | Every input of every store action |
| Version pins in your workflow | One: this action, which fixes the four inner pins | Three store actions plus `google-github-actions/auth` |
| A store action fix reaches you | After a release of this action | When the store action is released |
| Logs | One job log, one step group per store | One log per store |
| Workflow size | One publish job, about 30 lines | Three publish jobs, about 70 lines |
