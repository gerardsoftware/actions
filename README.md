# Gerard Software Actions

Shared GitHub Actions workflows for Gerard Software repositories.

## Notify the Homebrew tap

Call this workflow **after** successfully publishing a stable GitHub release and uploading all of its assets. The caller repository name identifies the package; the tap's own allowlist, latest-release lookup, asset verification and version checks remain authoritative.

```yaml
jobs:
  notify-homebrew:
    needs: publish
    uses: gerardsoftware/actions/.github/workflows/notify-homebrew.yml@<commit-sha>
    secrets:
      RELEASE_APP_CLIENT_ID: ${{ secrets.RELEASE_APP_CLIENT_ID }}
      RELEASE_APP_PRIVATE_KEY: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

Replace `<commit-sha>` with a reviewed full commit SHA. If a publish job can succeed without publishing, also gate the caller on its published output. Do not use a generic release event if it runs before assets are uploaded.

The app installation token is restricted to `gerardsoftware/homebrew-tap` with Contents write permission. No private key is stored in this repository. If the dispatch fails, the tap's six-hour scheduled reconciliation remains the fallback. The tap continues opening version-only PRs; this workflow does not merge or publish packages.

The check workflow calls the reusable workflow in dry-run mode on pushes and pull requests, without minting credentials or sending a dispatch.
