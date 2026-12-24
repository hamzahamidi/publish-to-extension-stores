# Failures and re-runs

What happens when one store fails, and what a re-run does on each store.

## One store fails

The stores run in the order Chrome, Firefox, Edge. When one fails, the next ones still run, and the step fails at the end with one error naming the stores that failed. Each store's own error message stays on its own step in the log. The step summary holds a table with each store's outcome, result, state, version and, for Firefox, a link to the version's Developer Hub page.

A failure of `google-github-actions/auth` counts as a Chrome failure: the Chrome action does not run, `chrome-outcome` is `failure`, and Firefox and Edge still run.

Format errors in a store's inputs, such as a product ID that is not a GUID, are found by that store's action when its step runs. By then the stores before it have published. The action checks presence and combinations before any store runs; each store action checks the values.

## Re-running a release

A re-run of the job runs all three stores again:

- Chrome finds its version in the store and ends `skipped`.
- Firefox finds its version on AMO and ends `skipped`, completing the release notes if the first run stopped before them.
- Edge uploads again and asks to publish. While its first submission is in certification, Microsoft answers `InProgressSubmission` and the step fails, or `NoModulesUpdated`, which ends `skipped`.

To retry only the store that failed, run that store's action in a job of its own for this release, such as the matching job from [Three separate jobs](three-jobs.md) in a `workflow_dispatch` workflow, or wait until the Edge certification ends and re-run.

If you prefer the "earlier submission is in certification" case green, set `continue-on-error: true` on the step and fail on anything else:

```yaml
      - id: stores
        continue-on-error: true
        uses: hamzahamidi/publish-to-extension-stores@v1
        with:
          # ... as in the quick start ...
      - if: >-
          steps.stores.outcome == 'failure' && !(
            steps.stores.outputs.chrome-outcome != 'failure' &&
            steps.stores.outputs.firefox-outcome != 'failure' &&
            steps.stores.outputs.edge-error-code == 'InProgressSubmission')
        run: exit 1
```

The price is the one the Edge action's [Re-running a release](https://github.com/hamzahamidi/publish-to-edge-add-ons/blob/main/docs/re-running-a-release.md) states: a newer version held back by an older review also ends green, and it waits in the draft until someone publishes it.
