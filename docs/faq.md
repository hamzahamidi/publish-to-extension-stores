# All-stores publishing FAQ

Short answers about choosing stores, stored secrets, re-runs and pinned versions.

## Do I need all three stores?

No. A store runs only when its credential inputs are set. With one store, its own action is the simpler choice.

## Does it store a secret?

No. It passes your secrets to the store actions for one run and stores none. It writes only step outputs and the step summary, and neither holds a credential. With Workload Identity Federation, Chrome needs no stored secret at all.

## Is a re-run safe?

Yes for Chrome and Firefox, which skip a version already in the store. Edge uploads again and, while the first submission is in certification, fails with `InProgressSubmission` without cancelling anything. See [Re-running a release](failures-and-reruns.md#re-running-a-release).

## Can I pin a store action version myself?

No. This action fixes the four inner versions. To choose them yourself, use the store actions in [three separate jobs](three-jobs.md).

## Why not a reusable workflow?

A reusable workflow could give each store its own job and environment, but it cannot be listed on the GitHub Marketplace. The [three-job workflow](three-jobs.md) gives the same isolation with the store actions directly.

## Does it need Google Cloud?

Only for the Chrome Workload Identity Federation form. The access token and refresh token forms, Firefox and Edge need none.

## Is it made by Google, Mozilla or Microsoft?

No.
