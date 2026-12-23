Start with [Actions → Release](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml?query=branch%3Amaster). GitHub uploads Apple builds to TestFlight and signs the Android APK. You handle store submissions and GitHub publication. Skip channels you’re not shipping.

## 1. Choose the release run

- [ ] Find the run for the exact **`master`** commit and version you intend to ship. PR builds can appear in TestFlight with the same version.
- [ ] Reuse it if the jobs below passed. For a fresh build, check that `master` still points to your commit, then choose **Run workflow → master → Run workflow**.
- [ ] Record these values from **one run and attempt**.

```text
Version              X.Y.Z
Full master SHA      __________
Run URL and attempt  __________
Apple build number   __________
Android versionCode  __________
```

| Shipping | Required job | What to check |
| --- | --- | --- |
| iOS | **iOS TestFlight** | In **Print Environment Variables for Debugging**, match `PROJECT_VERSION` and `NEW_BUILD_NUMBER` to the processed TestFlight build. |
| Mac App Store | **macOS Catalyst / Build + Upload** | In **Set shared Apple build number**, match the number to the processed macOS build in TestFlight. |
| Android | **Android / Build** | Download **Artifacts → signed-apk** and extract `BlueWallet-X.Y.Z-BUILD.apk`. The last number is the Android versionCode. |

**iOS and macOS must share a build number** when released together. Android uses a different number.

### Optional Mac download

Save the DMG **before waiting for store review**. The archive and DMG each expire after seven days.

- [ ] Open the [Mac Catalyst Notarization](https://github.com/BlueWallet/BlueWallet/actions/workflows/notarize-mac-catalyst.yml) run triggered by your Release attempt. Have a reviewer approve `developer-id-notarization` for that commit.
- [ ] Confirm **Notarize DMG** succeeded. The workflow can be green when this job was skipped.
- [ ] Download `BlueWallet-BUILD-Mac-Catalyst-notarized.dmg`, check the Apple build number and rename it to `BlueWallet.X.Y.Z.dmg` for Homebrew before creating the `.sig`.

## 2. Submit to Apple

In [App Store Connect](https://appstoreconnect.apple.com/apps) → **BlueWallet**, repeat for each Apple platform.

- [ ] Open or create the target version. Update **What’s New** and check each language.
- [ ] Under **Build**, select the exact version and build number from step 1. Save, complete the required information and choose automatic or manual release.
- [ ] Click **Add for Review**, then open **Draft Submissions** and click [**Submit for Review**](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app). Confirm the submission left draft status.
- [ ] Avoid pushes to `master` during review. After approval, release manually if selected and confirm the version is live.

<details>
<summary>Use Fastlane to update What’s New</summary>

On a Mac, use the Ruby version in `.ruby-version`. From the BlueWallet checkout, run

```sh
bundle install
bundle exec fastlane release_notes
```

Choose the platform, verify the target version, then copy your notes and select **Use clipboard content**. If prompted to create a version, check `package.json` first. Review the locales before confirming. iOS applies identical text to every listed locale. Catalyst updates only `en-US`. Repeat for the other platform if needed.

</details>

## 3. Submit to Google Play

- [ ] Open [Play Console](https://play.google.com/console/) → **BlueWallet**, select the intended track and create a release.
- [ ] If the track accepts APKs, upload the extracted file and check the version and versionCode against step 1. If it requires an app bundle, confirm the team’s process first. Release only builds an APK.
- [ ] Add up to 500 characters per language. Review the rollout, [submit or publish](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en) and check **Publishing overview** for pending actions.

## 4. Publish the GitHub release

If submitting to Apple, wait for approval. Use the commit and downloads from step 1. Replace the placeholders below with your release values.

- [ ] Sign each final download and verify its detached `.sig` file.

<details>
<summary>Sign the APK and optional DMG</summary>

In the downloads directory, run once per file. Use the authorized release private key. Check its full fingerprint against the team's trusted [BlueWallet public key](https://bluewallet.io/pgp/).

```sh
file='BlueWallet-X.Y.Z-BUILD.apk'
gpg --armor --local-user SIGNING_KEY_FINGERPRINT --detach-sign --output "$file.sig" "$file"
gpg --verify "$file.sig" "$file"
```

For the DMG, set `file='BlueWallet.X.Y.Z.dmg'` and repeat both GPG commands. Stop if verification fails or the signer fingerprint differs.

</details>

- [ ] Create a signed tag at the recorded **commit SHA**. Verify the signer and commit before pushing.

<details>
<summary>Create, verify and push the tag</summary>

In the BlueWallet checkout, fetch tags and check that the tag is unused. If it already exists, verify the signer and commit. Never move a published tag.

```sh
git fetch origin --tags
git tag --list vX.Y.Z
```

Only create the tag if the list was empty. Use your configured release signing key.

```sh
git tag -s vX.Y.Z RELEASE_COMMIT_SHA -m "REL vX.Y.Z: RELEASE_COMMIT_SHA"
git tag -v vX.Y.Z
git rev-parse 'vX.Y.Z^{commit}'
```

Only after the checks pass, run `git push origin refs/tags/vX.Y.Z`.

</details>

- [ ] [Draft a release](https://github.com/BlueWallet/BlueWallet/releases/new) using that tag. Generate notes from the previous release tag, review the changes and attach each file with its `.sig`.
- [ ] Publish, download each public file and signature, and verify each pair again with `gpg --verify FILE.sig FILE`.

<details>
<summary>Update Homebrew if you published a DMG</summary>

Check the [cask](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/b/bluewallet.rb) and [open PRs](https://github.com/Homebrew/homebrew-cask/pulls?q=is%3Apr+is%3Aopen+bluewallet) first. If no update exists, use the checksum of the verified **public download**.

```sh
shasum -a 256 BlueWallet.X.Y.Z.dmg
brew bump-cask-pr --version=X.Y.Z --sha256=SHA256_OF_PUBLISHED_DMG --dry-run bluewallet
```

Check the version, URL and checksum. Remove `--dry-run` to [open the PR](https://docs.brew.sh/How-To-Open-a-Homebrew-Pull-Request). After merge, run `brew update` and `brew info --cask bluewallet` to verify the version.

</details>

## 5. Prepare the next version

- [ ] Once the release is live and tagged, branch from `master` and open a version bump PR. Update the following files together.
  - `package.json` and both root version entries in `package-lock.json`
  - `MARKETING_VERSION` for shipping targets in `ios/BlueWallet.xcodeproj/project.pbxproj`
  - `versionName` in `android/app/build.gradle`
- [ ] Merge after checks pass. Verify the next Release run uses the new version. CI assigns build numbers automatically.

<details>
<summary>Troubleshooting failed builds and missing downloads</summary>

- **Apple version already published** — Bump the marketing version in step 5. A higher build number alone won’t reopen a published version.
- **Retry rejected or build number reused** — Start a fresh Release run from step 1. Record the new numbers before selecting builds.
- **Missing or expired Apple signing assets** — For a new build, have a maintainer with Apple and Match access run `bundle exec fastlane ios update_apple_signing_assets` from the BlueWallet checkout after `bundle install`, then start a fresh run. This changes signing assets. Skip it for existing TestFlight builds.
- **No DMG** — Check **Upload trusted archive** in the Catalyst job, then the approval and [Developer ID setup](https://github.com/BlueWallet/BlueWallet/blob/master/docs/developer-id-notarization.md). Never publish the archive as a download.

</details>
