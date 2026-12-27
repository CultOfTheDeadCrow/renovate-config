# renovate-config

Shared Renovate preset (`default.json`). To use it in a repo, add a `renovate.json` with:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>CultOfTheDeadCrow/renovate-config"]
}
```

What the preset does:

- **Schedule:** Mondays before 06:00 Europe/Berlin. Security fixes skip this and come at any time.
- **Release age:** new releases must be 3 days old before Renovate proposes them, as a guard against hijacked package versions. Security fixes skip this too.
- **Grouping:** all minor/patch/pin/digest updates go into one PR per repo. Major updates wait until you tick them in the Dependency Dashboard issue.
- **Actions:** GitHub Actions get pinned to commit SHAs with the version in a comment.
- **Lockfiles:** monthly refresh of lockfiles to pick up fixes in transitive dependencies.
- **No automerge:** merging to `main` deploys CareShift, rummage and ShadowrunMatrixClient, so every update goes through a person.

Each repo's own `renovate.json` can override any of these settings.
