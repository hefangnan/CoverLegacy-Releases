# CoverLegacy Releases

This public repository hosts downloadable builds and update metadata for CoverLegacy.

The application source code is not stored here. Release assets are published through
GitHub Releases, and automatic update clients should read:

https://raw.githubusercontent.com/hefangnan/CoverLegacy-Releases/main/appcast.xml

## Release Flow

1. Build the app or screen saver from the private source repository.
2. Sign with a Developer ID Application certificate.
3. Notarize with Apple notarytool and staple the notarization ticket.
4. Upload the DMG or ZIP to this repository's GitHub Releases.
5. Add the signed update entry to `appcast.xml`.
6. Commit the appcast and release notes.

Do not upload development-signed or non-notarized builds for public distribution.
