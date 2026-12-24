# Versions of the all-stores action

The store actions this release runs, and how its own version moves.

## What this release runs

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
