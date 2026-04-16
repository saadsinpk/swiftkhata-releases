# SwiftKhata Releases

Public download binaries for **SwiftKhata POS Desktop**. Source code lives in a private repo.

## Latest Release

Visit the [Releases page](https://github.com/saadsinpk/swiftkhata-releases/releases) for downloads, or go to [swiftkhata.com/download](https://swiftkhata.com/download) for the friendly install page.

## Verifying macOS builds

All macOS DMGs are signed with Apple Developer ID `Muhammad Saad (6N9Q6MT7PF)` and notarized by Apple. Verify with:

```bash
spctl -a -t exec -vvv "/Applications/SwiftKhata POS.app"
```

Expected output: `accepted, source=Notarized Developer ID`.
