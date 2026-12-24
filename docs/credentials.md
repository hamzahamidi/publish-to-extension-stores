# Credentials for one publish job

One environment for the three stores, and the three credential forms Chrome accepts.

## One environment

The job has one environment, so every store's credential lives in it. Create an environment named `extension-stores` with a required reviewer and a deployment rule that only allows your release tags, such as `v*`, then store the Firefox and Edge credentials as its secrets:

```bash
gh secret set AMO_API_KEY --env extension-stores --repo OWNER/REPO
gh secret set AMO_API_SECRET --env extension-stores --repo OWNER/REPO
gh secret set EDGE_API_KEY --env extension-stores --repo OWNER/REPO
gh secret set EDGE_CLIENT_ID --env extension-stores --repo OWNER/REPO
```

- Use environment secrets, not repository secrets: anyone with write access can read repository secrets from a workflow on any branch.
- Store each value as its own secret, never several values in one JSON secret. The runner prints a step's inputs before any action can mask them, and GitHub redacts values taken out of a structured secret poorly.
- Pass the Edge client ID from a secret too. The runner lists a step's `with:` values at the top of its log and redacts only values that come from secrets.

The AMO key and secret come from the [API Credentials page](https://addons.mozilla.org/developers/addon/api/key/) of the Developer Hub; see the Firefox action's [The credential](https://github.com/hamzahamidi/publish-to-firefox-add-ons/blob/main/docs/credential.md). The Edge API key and client ID come from Partner Center, Microsoft Edge, Publish API; see the Edge action's [Credentials](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/credentials.md).

## Chrome

Pass exactly one of three credential forms. The action refuses a mix before any store runs.

| Form | Inputs | What this action does | Your job needs |
| --- | --- | --- | --- |
| Workload Identity Federation (recommended) | `chrome-workload-identity-provider`, `chrome-service-account` | Runs `google-github-actions/auth` with the Chrome action's settings (access token, `chromewebstore` scope, 1800 s, no credentials file, no exported variables) and passes the token to the Chrome action | `permissions: id-token: write`, and the environment the provider condition names |
| Access token | `chrome-access-token` | Passes it to the Chrome action | A step before this one that gets the token |
| Refresh token | `chrome-client-id`, `chrome-client-secret`, `chrome-refresh-token` | Passes the three to the Chrome action, which exchanges them and masks the token it gets | Three secrets in `extension-stores` |

**Workload Identity Federation.** Follow the Chrome action's [Setting up Workload Identity Federation](https://github.com/hamzahamidi/publish-to-chrome-web-store/blob/main/docs/oidc-setup.md). Its provider condition restricts owner ID, repository ID and release tags, and ends in `assertion.environment == 'chrome-web-store'`. This job runs in `extension-stores`, so update the condition once. Set `OWNER_ID` and `REPO_ID` to the numeric IDs the first line prints, as in steps 1 and 4 of the Chrome setup:

```bash
gh api repos/OWNER/REPO --jq '"owner \(.owner.id), repository \(.id)"'
OWNER_ID=12345678
REPO_ID=987654321
gcloud iam workload-identity-pools providers update-oidc github \
  --location=global --workload-identity-pool=cws-publish \
  --attribute-condition="assertion.repository_owner_id == '$OWNER_ID' && assertion.repository_id == '$REPO_ID' && assertion.ref_type == 'tag' && assertion.ref.startsWith('refs/tags/v') && assertion.environment == 'extension-stores'"
```

To avoid any Google Cloud change, run the publish job in your existing `chrome-web-store` environment instead and add the four AMO and Edge secrets there. It works at once, but the environment's name no longer says what it holds.

The OIDC token describes the caller's job: its repository, owner, ref and environment. Nothing in it names this action, so the rest of the Chrome setup applies unchanged. The action checks for `permissions: id-token: write` before any store runs, because a composite action cannot request it.

**Access token.** For a token with another lifetime, or from a service account key, get it in your own step and pass it in:

```yaml
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.CWS_WIF_PROVIDER }}
          service_account: ${{ vars.CWS_SERVICE_ACCOUNT }}
          token_format: access_token
          access_token_scopes: https://www.googleapis.com/auth/chromewebstore
          access_token_lifetime: 3600s
          create_credentials_file: false
          export_environment_variables: false
      - uses: hamzahamidi/publish-to-extension-stores@v1
        with:
          chrome-access-token: ${{ steps.auth.outputs.access_token }}
          chrome-publisher-id: your-publisher-id
          chrome-item-id: abcdefghijklmnopabcdefghijklmnop
          chrome-zip: chrome.zip
```

A service account key is a long-lived JSON secret. This action never takes one as an input; with this form it stays in your own auth step.

**Refresh token.** The refresh token is long-lived and can publish every item of the publisher, and here it sits in the same job as the AMO and Edge credentials. Prefer Workload Identity Federation.

```yaml
          chrome-client-id: ${{ secrets.CWS_CLIENT_ID }}
          chrome-client-secret: ${{ secrets.CWS_CLIENT_SECRET }}
          chrome-refresh-token: ${{ secrets.CWS_REFRESH_TOKEN }}
```
