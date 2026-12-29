[English](../en/installation.md)　·　[Русский](../ru/installation.md)　·　[Flow Island](../../README.md)

# Install Flow Island

> Test build with an ad-hoc signature, no Developer ID and no Apple notarization. Gatekeeper rejected this build during assessment. If macOS blocks launch, keep security settings enabled and wait for a signed release.

1. [**↓ Download DMG · 1.9.0**](https://github.com/Rarri1337/Flow-Island/releases/download/v1.9.0/Flow-Island.dmg) · [Release notes](https://github.com/Rarri1337/Flow-Island/releases/tag/v1.9.0)
2. Compare the SHA-256 with SHA256SUMS. In Terminal type `shasum -a 256 `, drag in the DMG and press Return. Stop if the values differ.
3. On macOS Sonoma 14 or later, open the image. Drag Flow Island onto Applications, wait for the copy, then eject the image.
4. Launch from Applications and follow [first launch](getting-started.md). If macOS blocks it, stop and see [help](troubleshooting.md).
