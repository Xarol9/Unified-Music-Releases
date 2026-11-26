# Unified Music Releases

Official public release and update channel for Unified Music.

## Update manifest

The application checks this URL over HTTPS:

https://raw.githubusercontent.com/Xarol9/Unified-Music-Releases/main/latest.json

The manifest describes the latest stable version, release notes and platform-specific download packages.

## Release assets

Binary packages are distributed through GitHub Releases, not committed to Git.

| Platform | Package |
|---|---|
| Linux x86_64 | `.tar.gz` |
| Windows x86_64 | Setup `.exe` and portable `.zip` |
| Android | `.apk` |

## Publishing a release

1. Build and test the release packages.
2. Create a GitHub Release with tag `vX.Y.Z`.
3. Upload the platform packages.
4. Calculate SHA-256 checksums and file sizes.
5. Prepare `latest.json` using `latest.json.example`.
6. Verify all download URLs and checksums.
7. Commit and push `latest.json`.

Publish the release assets before updating the manifest.

## Integrity

Every downloadable package advertised in `latest.json` must include its actual SHA-256 checksum and file size.

Never publish placeholder checksums or download URLs.
