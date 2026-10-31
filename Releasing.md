# Releasing

Every commit, tag and release is signed.

1. **Version**: bump the defaults at the top of `bundle.sh` (short version and build number; the
   build must stay above the newest appcast item).
2. **Build, sign, notarize**:
   ```bash
   DEV_ID="Developer ID Application: <name> (<team>)" ./bundle.sh --release
   ```
   This signs with the Developer ID, notarizes and staples with Apple, zips the app and adds a
   Sparkle appcast item. Notarization credentials are read from the private developer account
   folder, never from this repo.
3. **Signed commit** of the code, `bundle.sh` and `appcast.xml`; push; open a PR; merge.
4. **Signed tag** on the merged commit:
   ```bash
   git tag -s v<version> -m "LLM Bar <version>"
   git push origin v<version>
   ```
5. **GitHub release** for the tag with the notarized zip.
6. **Homebrew cask**: update version and SHA-256 in `sriinnu/homebrew-tap` with a signed commit and PR.
