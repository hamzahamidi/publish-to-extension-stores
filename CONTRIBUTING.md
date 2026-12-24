# Contributing

## Development

Node.js 24 or later:

```bash
npm ci
node scripts/fetch-stores.ts
npm run typecheck
npm test
```

`scripts/fetch-stores.ts` clones each store action at the commit `action.yml` pins into `stores/`, which the parity test reads. The parity test fails when a store action declares an input or output this action neither maps nor leaves out, and prints the YAML to add. `node scripts/check-pins.ts` checks that each version comment in `action.yml` names the tag of the pinned commit. The mock jobs in `.github/workflows/ci.yml` run the action against each store action's own mock and verifier at the pinned commits.
