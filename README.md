# Gerard Software Actions

Shared GitHub Actions workflows for Gerard Software repositories.

## Notify the Homebrew tap

Call this workflow **after** publishing a stable GitHub release and uploading all required assets. The project specifies the package, version, and binary filenames. The source repository is inferred from the caller; the tap verifies it matches the existing recipe and checks the actual release assets, SHA-256 digests, and version before committing directly.

```yaml
jobs:
  notify-homebrew:
    needs: publish
    if: needs.publish.outputs.published == 'true'
    uses: gerardsoftware/actions/.github/workflows/notify-homebrew.yml@<commit-sha>
    with:
      package: my-app
      version: ${{ needs.publish.outputs.version }}
      assets: ${{ needs.publish.outputs.homebrew_assets }}
    secrets:
      RELEASE_APP_CLIENT_ID: ${{ secrets.RELEASE_APP_CLIENT_ID }}
      RELEASE_APP_PRIVATE_KEY: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

For example, `homebrew_assets` is JSON: `{"macos-arm64":"my-app-1.2.3-arm64.dmg"}`. Supply exactly the existing recipe's platform keys: `macos-arm64`, `macos-x64`, `linux-arm64`, `linux-x64`, `macos` (universal macOS cask), or `any` (single formula binary). The consumer chooses the actual filenames; extra/missing platform mappings are rejected. Add and review the initial formula or cask in the tap first.

Replace `<commit-sha>` with a reviewed full commit SHA. If your publish job always publishes, omit the published condition. Do not call before all assets are uploaded.

The app token is scoped to `gerardsoftware/homebrew-tap` with Contents write permission. Credentials stay in GitHub secrets. If the notification fails, the six-hour scheduled reconciliation uses the current recipe's naming convention. A changed naming convention requires an explicit successful notification or a reviewed recipe update.

The reusable workflow supports `dry_run: true`, which validates the request and renders the payload without minting a token or dispatching.
