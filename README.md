# agy-viewer

Centralized Antigravity (`agy`) PR review workflow for the `ra866hub` organization.

## Usage in Other Repositories

Add `.github/workflows/review.yml` to any repository in `ra866hub`:

```yaml
name: PR Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  call-review:
    uses: ra866hub/agy-viewer/.github/workflows/agy-review.yml@main
    secrets: inherit
```
