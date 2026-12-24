# All-stores action documentation

Guides for [publish-to-extension-stores](../README.md), a GitHub Action that publishes one release to the Chrome Web Store, Firefox Add-ons and Microsoft Edge Add-ons.

- [Publish to every store in one step](publish.md): what each store needs first, choosing stores, dry runs, rollouts, signed CRX files, drafts, notes and outputs.
- [Credentials for one publish job](credentials.md): one environment for the three stores, and the three credential forms Chrome accepts.
- [Three separate jobs](three-jobs.md): the recommended setup: one job and one environment per store, compared with the one-step action.
- [Failures and re-runs](failures-and-reruns.md): what happens when one store fails, and what a re-run does on each store.
- [How the all-stores action works](how-it-works.md): the six steps of a run and the limits of publishing from one job.
- [Versions of the all-stores action](versions.md): the store action versions this release runs, and how its own version moves.
- [Trust and security of the all-stores action](trust-and-security.md): pinned actions, masking, requests and who can reach the OIDC token.
- [All-stores publishing FAQ](faq.md): short answers about choosing stores, stored secrets, re-runs and pinned versions.

Inputs and outputs are listed in the [README](../README.md#inputs). The same pages are on the [documentation site](https://hamidihamza.com/extension-publishing/all-stores/).
