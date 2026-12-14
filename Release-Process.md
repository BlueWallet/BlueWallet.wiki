# Release process

A guide to building and submitting BlueWallet for **iOS**, **Mac Catalyst**, and **Android**.

[▶ Open Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) · [Basic overview](#-basic-overview) · [Apple guide](#-apple-release-guide) · [Google Play](#-google-play) · [GitHub release](#-github-release) · [Homebrew](#-homebrew-for-mac) · [After publication](#-after-publication)

> [!NOTE]
> The workflow prepares builds; store submissions are completed separately in App Store Connect or Google Play Console.

## ⚙️ How Apple builds work

GitHub Actions coordinates the build; Fastlane handles signing, Xcode builds, and TestFlight uploads.

<details>
<summary><strong>🔍 Explore the workflow and Fastlane lanes</strong></summary>

The workflow YAML controls **when and where** jobs run, passes the commit, build number, and credentials to them, and transfers artifacts between jobs. The [Fastfile](https://github.com/BlueWallet/BlueWallet/blob/master/fastlane/Fastfile) defines the lanes that install dependencies, configure signing, invoke Xcode, and upload builds. GitHub Actions calls those lanes with `bundle exec fastlane ...`.

```mermaid
flowchart TD
  Trigger["Master push, eligible PR event, or manual run"] --> Plan["Release workflow: plan commit and build number"]
  Plan --> IOS["iOS Build job"]
  Plan --> Catalyst["macOS Catalyst reusable workflow"]
  IOS --> IPA["Fastlane: install pods, set build number, install signing profiles, build IPA"]
  IPA --> Artifact["GitHub Actions: save and transfer IPA artifact"]
  Artifact --> IOSTF["Fastlane: upload IPA and wait for TestFlight processing"]
  Catalyst --> MacBuild["Fastlane: install pods, set build number, sign and archive Catalyst app"]
  MacBuild --> MacTF["Fastlane: verify signatures, package PKG, upload and wait for TestFlight"]
  IOSTF --> Review["App Store Connect: select build and submit for review"]
  MacTF --> Review
```

The diagram shows the upload path. A PR upload runs only when its event and `testflight` label meet the workflow conditions; an iOS build alone does not guarantee a TestFlight upload.

#### Shared planning

The [Release workflow YAML](https://github.com/BlueWallet/BlueWallet/blob/master/.github/workflows/build-ios-release-pullrequest.yml) starts on a push to `master`, supported PR events, or a manual dispatch. Its **Plan Release** job chooses the source commit and allocates build numbers. The Apple number is passed to both Apple builds; Android receives the related shared number. The workflow sets up runners and supplies credentials through GitHub secrets.

#### iOS: YAML steps and Fastlane lanes

| Workflow step | Fastlane lane or Actions operation | Result |
| --- | --- | --- |
| Install CocoaPods dependencies | `ios install_pods` | Installs the dependencies defined by the iOS Podfile. |
| Set shared Apple build number | `ios increment_build_number_lane` | Writes `NEW_BUILD_NUMBER` to the Xcode project. |
| Prepare signing | `ios create_temp_keychain`, then `ios setup_provisioning_profiles` | Creates a temporary keychain, retrieves App Store certificates and profiles from Match in read-only mode, and configures the project and export options for signing. |
| Build app | `ios build_app_lane` | Invokes the Xcode build and exports a signed IPA; writes its path for the workflow. |
| Transfer the IPA | GitHub Actions artifact upload and download | Saves `BlueWallet_IPA` in the build job and makes it available to the separate TestFlight job. |
| Upload to TestFlight | `ios upload_to_testflight_lane` | Uploads the IPA using the App Store Connect API key and waits for processing. |
| Clean up | `ios delete_temp_keychain` | Removes the temporary keychain, including after a build failure. |

The iOS build job also attempts to upload source maps to Bugsnag and saves build logs. A successful PR TestFlight upload posts or updates a ready comment.

#### Catalyst: YAML steps and Fastlane lanes

For eligible events, the Release workflow calls the reusable [Mac Catalyst workflow](https://github.com/BlueWallet/BlueWallet/blob/master/.github/workflows/build-mac-catalyst.yml), passing the planned source commit and Apple build number.

| Workflow step | Fastlane lane or Actions operation | Result |
| --- | --- | --- |
| Prepare and test | `ios install_pods` and an `xcodebuild test` command | Installs CocoaPods dependencies and runs Share extension tests. |
| Set build number | `ios increment_build_number_lane` | Writes the passed Apple build number to the Xcode project. |
| Prepare signing | GitHub Actions creates a keychain; `ios build_catalyst_app_lane` calls Match | Retrieves Catalyst App Store profiles and the installer certificate in read-only mode. |
| Build archive | `ios build_catalyst_app_lane` | Builds the Catalyst archive, checks App Sandbox entitlements, creates a DMG, and exposes the archive path to the next step. |
| Package and upload | `ios upload_catalyst_to_testflight` | Verifies the signed app and extensions, creates a signed `.pkg`, uploads it, and waits for TestFlight processing. |
| Clean up | GitHub Actions removes the API key file and deletes the keychain | Removes temporary credentials; build logs are uploaded separately. |

The DMG is a build output, but the TestFlight upload uses the signed `.pkg`. Both Apple paths stop at TestFlight; selecting the build and submitting it for review remain App Store Connect steps. The signing-assets and release-notes lanes described on this page are run separately; the Release workflow does not invoke them.

</details>

## 🧭 Basic overview

Start here when the release is ready to submit. The detailed guides below explain each step.

1. **Find the build in TestFlight.** Open BlueWallet in App Store Connect and find the iOS or Mac build you want to release. If it is not there yet, check the [Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) and wait for its TestFlight job to finish.
2. **Make sure it came from `master`.** In GitHub Actions, find the successful Release run for the intended `master` commit. Match the version and build number to the build in TestFlight. When releasing both iOS and Mac Catalyst, select the same Apple build number for both. Do not release a pull request build.
3. **Update the release notes.** Add the customer-facing “What’s New” text for the correct version and platform, then check it in App Store Connect. The release-notes guide below explains how to use Fastlane.
4. **Submit the build.** In App Store Connect, open the correct iOS or macOS version, select the verified build, complete the required information, and submit it for Apple review. Avoid pushing commits to `master` while review is pending. Wait for approval and release it according to the selected release option.
5. **Publish the GitHub release.** Tag the release commit, prepare the release notes, and attach the applicable verified files and signatures. If distributing a Mac DMG through Homebrew, publish the DMG and follow the Homebrew update guide below.
6. **After publication, bump the version.** Prepare a pull request that updates the app version for the next release. Do this after tagging the commit used for the release.

> [!NOTE]
> An existing TestFlight build is already signed. You only need to refresh Apple signing assets if a new build requires missing or expired assets. The Google Play process is covered separately below.

## 🍎 Apple release guide

> [!IMPORTANT]
> **Submit a build from the intended `master` commit.** Match its version and build number to a successful `master` workflow run. PR and branch builds can also appear in TestFlight.

Open each guide as needed. 🔴 **Mandatory** steps are required for the release; ⚪ **If needed** applies only when the situation calls for it. Catalyst-specific instructions are marked within the guides.

<details>
<summary><strong>📋 Before you begin · Access and tools</strong></summary>

- Access to the BlueWallet repository and its GitHub Actions workflows.
- Access to BlueWallet in App Store Connect, with permission to manage builds and submit releases.
- For the local Fastlane commands: a Mac with the repository checked out, Ruby 3.4.13, Bundler, and App Store Connect credentials.

From the repository root, install the Ruby dependencies:

```sh
bundle install
```

</details>

<details>
<summary><strong>1️⃣ 🔴 Prepare the release · Mandatory</strong></summary>

1. Review the changes and decide which commit and version to release.
2. Check the marketing version in `ios/BlueWallet.xcodeproj` and the version in `package.json`. Keep them aligned with the intended release: the workflow reads the Xcode marketing version, while the release-notes lane uses `package.json` if it needs to create a version in App Store Connect.
3. Prepare customer-facing release notes. The lane can use `release-notes.txt`, `fastlane/metadata/ios/en-US/release_notes.txt`, clipboard content, or manually entered text.

</details>

<details>
<summary><strong>2️⃣ ⚪ Refresh Apple signing assets · If needed</strong></summary>

> [!NOTE]
> **Optional:** An existing TestFlight build is already signed, so you can select it for submission without refreshing assets. Update assets when a new build needs certificates or provisioning profiles that are missing or expired.

#### What the lane does

The `update_apple_signing_assets` lane uses Fastlane Match to synchronize Apple signing assets with the encrypted certificates Git repository. It runs Match with write access, requests renewal of expired certificates, and forces profile regeneration. It can therefore create or change assets in the Apple Developer account and certificates repository. CI builds normally retrieve those assets in **read-only** mode.

| Platform | Profile types | App identifiers |
| --- | --- | --- |
| iOS | Development, ad hoc, App Store | Main app, Stickers, Market Widget, Quick Look Preview, Quick Look Thumbnail |
| Mac Catalyst | Development, App Store | Main app, Market Widget, Share extension |

The Catalyst App Store run also requests a Mac installer distribution certificate. The iOS list used by this lane does **not** include the Share extension.

Before running Match, the lane attempts to enable and associate the shared App Group `group.io.bluewallet.bluewallet` for Quick Look Preview and Share in the Apple Developer portal. In a non-interactive environment without `FASTLANE_SESSION` or `FASTLANE_PASSWORD`, it skips this synchronization and logs a warning. A missing App Group may need to be configured separately before creating an extension profile.

#### Before you start

On a Mac, you need:

- A BlueWallet checkout, Ruby 3.4.13, Bundler, and Fastlane **2.240.0 or newer**. Run `bundle install` from the repository root.
- Access to the Apple Developer team and the certificates Git repository, plus the Match repository encryption password and a Git access token or Base64 Git basic authorization.
- Apple authentication: a Fastlane App Store Connect API-key JSON file, or an API key ID, issuer ID, and readable `.p8` key; alternatively, an Apple ID and a reusable session or password. Interactive Apple ID sign-in can require MFA.
- The Apple Developer team ID if the Xcode project does not identify one unambiguously.

#### Run the lane

1. Open Terminal and change to the repository root:

   ```sh
   cd /path/to/BlueWallet
   bundle install
   bundle exec fastlane update_apple_signing_assets
   ```

2. Provide the certificates repository URL when prompted. The lane accepts a URL supplied as `git_url` or `GIT_URL`, and can extract an HTTPS URL pasted in Markdown format.
3. Provide or select the **Apple Developer team ID** if needed. The lane uses the `team_id` option or `ITC_TEAM_ID`; otherwise it checks the Xcode project and may ask you to choose or enter one.
4. Authenticate with Apple. The lane first checks for an API-key JSON file or API-key configuration. Without one, it uses an Apple ID; if no reusable session or password is available, an interactive run starts `spaceauth` and may ask you to complete MFA.
5. Provide the **Match repository encryption password** and Git access token when prompted. With GitHub CLI installed, an interactive run may offer browser login to obtain a token; otherwise, enter the token manually.
6. Let the lane finish all iOS and Catalyst profile types. Check for the final success message; if it fails, review the reported Apple authentication, repository access, signing, or App Group error before retrying.

The lane creates and unlocks a temporary keychain for its Match runs and attempts to delete it on completion or failure. **It does not leave the imported identities in that temporary keychain for later manual use.** For a manual Catalyst DMG build, separately ensure the required signing certificates and private keys are available in the keychain of the Mac doing the build, along with any required profiles and notarization credentials.

#### Configuration and non-interactive use

The lane accepts options as well as environment variables. Relevant environment variables include `GIT_URL`, `ITC_TEAM_ID`, `MATCH_PASSWORD`, `GIT_ACCESS_TOKEN`, and optionally `KEYCHAIN_PASSWORD`; if no keychain password is supplied, the lane generates one. Apple API authentication can use `APPLE_API_KEY_PATH` pointing to a Fastlane API-key JSON file, or `APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`, and `APPLE_API_KEY_PATH` pointing to a `.p8` file. Apple ID authentication uses `APPLE_ID` or `FASTLANE_USER`, with `FASTLANE_SESSION` or `FASTLANE_PASSWORD` as applicable.

Provide all required values in non-interactive environments: prompts and browser sign-in are unavailable there. Keep credentials out of committed files and logs. The App Group synchronization has the additional legacy-authentication limitation described above.

#### Verify the next build

After a successful update, start a new **Release** workflow run for the intended commit and check the relevant iOS or Catalyst signing and build steps. The workflow reads the Match repository independently; a successful asset update does not itself build or upload an app.

</details>

<details>
<summary><strong>3️⃣ 🔴 Find the release build · Mandatory</strong></summary>

> [!IMPORTANT]
> **Mandatory:** Identify the build from the intended `master` commit. Creating a new build is optional if it is already available in TestFlight.

If the intended `master` build is already available in TestFlight, confirm its version and build number, then continue to release notes.

> [!IMPORTANT]
> **After an Apple version is published**, a new TestFlight upload using that same release version will fail to process. Bump the app’s marketing version to the next release version before uploading another build. Increasing the build number alone is not enough. Follow the **After publication** guide below.

To build a pull request:

1. Add the `testflight` label to the PR. If the label is already present, push a commit or remove and re-add the label to trigger an eligible run.
2. Open the [Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) run in GitHub Actions.
3. Check **iOS Build** and **iOS TestFlight** for iOS, or **macOS Catalyst** for Catalyst. The workflow posts a PR comment when the respective build has finished processing in TestFlight.
4. Check the version and build number against the workflow run. A PR build is not the production release build; select a build generated from the intended `master` commit for submission.

**Where to find Actions:** Select the **Actions** tab on the repository page, then choose the Release workflow. The example image shows GitHub’s documentation repository.

![GitHub repository navigation with the Actions tab highlighted](https://docs.github.com/assets/cb-12958/images/help/repository/actions-tab-global-nav-update.png)

*Screenshot: [GitHub Actions documentation](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts). The repository and workflow names in your view will differ.*

A push to `master` also triggers the workflow and TestFlight uploads. To start a new run manually, choose **Actions → Release → Run workflow**. The workflow also builds Android and, for eligible events, Catalyst. Build numbers are allocated automatically.

🖥️ **Catalyst-specific:** The workflow tests the Share extension, builds an Apple-silicon Catalyst archive, packages the signed app as a `.pkg`, and uploads it to TestFlight. The build also creates a DMG, but the TestFlight upload uses the signed package.

📦 **Distributable DMG:** The Mac used for this manual process must have the appropriate Apple signing certificates and their private keys installed in its keychain, along with any required provisioning profiles and access to Apple notarization credentials. The current workflow does not produce a notarized DMG for direct distribution. To make one, manually compile and archive the Catalyst app, sign, notarize and export it using the appropriate Apple distribution credentials, then package the exported app using `npx create-dmg`. Confirm the resulting distribution meets the intended notarization requirements before sharing it. The workflow's build-time DMG is not a substitute for this manual distribution process.

The iOS IPA and build logs and the Catalyst build logs are available as workflow artifacts for seven days. If a retry is rejected because its build number has been superseded, start a new run: push a PR commit or re-add the `testflight` label, or dispatch **Release** for `master`.

</details>

<details>
<summary><strong>4️⃣ 🔴 Update release notes · Mandatory</strong></summary>

> [!IMPORTANT]
> **Mandatory:** Update and verify the release notes for the version you intend to submit.

The `release_notes` lane updates the “What’s New” text on an App Store Connect version. It supports both iOS and Mac Catalyst.

#### Example: a recent release

The [App Store version history](https://apps.apple.com/us/app/bluewallet-bitcoin-wallet/id1376878040) for **BlueWallet 8.0.4** includes customer-facing notes such as:

> • Richer wallet history exports and BIP-329 support.
> • New native menus and better macOS integration.

This is an excerpt, not the full release note. Use the relevant changes for the new version, in language customers can understand; check the App Store listing for the complete example.

#### Start the lane

On your Mac, open Terminal and change to the root of your BlueWallet checkout:

```sh
cd /path/to/BlueWallet
bundle install
bundle exec fastlane release_notes
```

Fastlane attempts to authenticate with App Store Connect. Depending on your setup, it may use an existing session, an API key, or ask you to sign in with your Apple ID.

#### Select the platform

When prompted, choose **iOS** or **Mac Catalyst**, then press Return. For Catalyst, the lane uses the macOS platform in App Store Connect.

#### Check the target version

The lane looks for a Developer Rejected version first, then an edit-mode version, a version waiting for review, and finally another version in one of its supported states. Check the version number reported in Terminal before continuing. Stop and inspect App Store Connect if it is not the intended version.

If no suitable version is found, the lane asks whether to create one. Choose yes only if you intend to create a version using the number in `package.json`; choose no to stop.

#### Choose the notes

The available menu choices depend on whether the lane finds existing notes and local files:

| Source | Steps |
| --- | --- |
| **View/Edit existing App Store notes** | Use existing notes as-is or select **Edit notes**. The lane looks for `en-US` notes first, then checks other localizations. |
| **Enter manually** | Type the notes at the prompt. |
| **Use clipboard content** | Copy the notes first, then select this option. Review the preview and confirm. |
| **Use release-notes.txt file** | Select the root-level `release-notes.txt`, review the preview, and confirm. This option appears when the file exists. |
| **Use iOS metadata release notes** | Select `fastlane/metadata/ios/en-US/release_notes.txt`, review the preview, and confirm. This option appears when the file exists. |

If you select **Edit notes**, Fastlane opens the editor specified by `EDITOR`, or `nano` by default. Save and close the editor, then confirm the edited text.

To prepare the root-level file before starting the lane, for example, run:

```sh
open -e release-notes.txt
```

Save the file, start the lane, and select **Use release-notes.txt file**.

#### Review and apply

Fastlane prints the locales and text it plans to update, then asks whether to proceed. Review the version, locale, and wording. Confirm to apply the changes, or decline to stop.

- **iOS:** the lane applies the same text to matching existing localizations in its configured locale list. It does not translate the notes.
- **Catalyst:** the lane targets only the existing `en-US` localization.

The lane does not create missing localizations. If no locale appears in the proposed updates, check the version’s localizations in App Store Connect before proceeding.

#### Verify in App Store Connect

1. Open BlueWallet and select the intended **iOS** or **macOS** version.
2. Check the **What’s New** text and make any necessary corrections.
3. Confirm that the version and localization are correct before submitting for review.

The lane updates notes; it does not select a build or submit the app for review.

</details>

<details>
<summary><strong>5️⃣ 🔴 Select the master build and submit · Mandatory</strong></summary>

> [!IMPORTANT]
> **Mandatory:** Select a build generated from the intended commit on `master`. Pull request and other branch builds can also appear in TestFlight; a matching version number or a recent upload does not prove that a build came from `master`.

#### Identify and verify the master build

1. In GitHub, open **Actions → Release** and find the successful run for the release commit on `master`. A push to `master` triggers this workflow; a manual run can also be used when it was run for the intended `master` commit.
2. Open the run and verify the source branch and commit SHA in the run details. Compare the SHA with the intended commit on `master`. Do not use a PR run or a run from another branch as the production build.
3. Check that the relevant upload job succeeded: **iOS TestFlight** for iOS, or **macOS Catalyst** for Catalyst. The job waits for TestFlight processing before reporting success.
4. Record the app version and Apple build number from the workflow logs or outputs. For Catalyst, inspect the reusable workflow's **Build + Upload** job and its **Set shared Apple build number** step. For iOS, check the **iOS Build** job's marketing-version and build-number steps. Use the build number to distinguish this build from PR builds with the same version.
5. In App Store Connect, open BlueWallet → **TestFlight**, select the appropriate platform, and find that version and build number. Confirm processing completed. If the build or its source cannot be matched confidently to the `master` run, investigate or generate a new build from `master` before proceeding.

The TestFlight build information may include a commit message. Use it as a useful cross-check, but verify the source in the GitHub Actions run; do not rely on the message alone to establish the branch.

> [!IMPORTANT]
> **Keep the Apple build numbers consistent.** When submitting both iOS and Mac Catalyst, select builds with the same Apple build number from the same successful `master` Release run. Verify each platform's version, build number, and source before submitting. If they do not match, resolve the discrepancy or generate a new shared release run rather than selecting unrelated builds.
>
> Android uses a related but different numeric build number: the workflow sets the Apple build number to the shared Android build number **plus `6800000000000`**. Match Android to the same Release run and source commit using that mapping; do not expect its number to be identical to the Apple number.

#### Select the build for review

1. In App Store Connect, open BlueWallet and select the intended **iOS** or **macOS** App Store version. Confirm the version number and release notes.
2. In the version page's **Build** section, choose the option to add or select a build. If a different build is already attached, use the available control to replace it.
3. Choose the build with the exact version and build number verified in the previous section. Select the iOS build for an iOS submission or the Catalyst/macOS build for a macOS submission, then confirm the selection.
4. Check the version page again to ensure the intended build is attached. Complete any required App Store information, choose the release option, and submit for Apple review.

**App Store Connect visual guide:** These are Apple’s example screens; the app name, version, and build numbers shown in BlueWallet will differ.

1. Find the **Build** section and choose **Add Build**:

   ![Apple example showing the Build section and Add Build button](https://developer.apple.com/help/app-store-connect/manage-builds/choose-a-build-to-submit/images/manage-builds-add-build_2x.png)

2. Select the verified build and choose **Done**:

   ![Apple example showing the Add Build selection dialog](https://developer.apple.com/help/app-store-connect/manage-builds/choose-a-build-to-submit/images/manage-builds-select-build_2x.png)

3. Confirm the selected version and build appear in the Build section, then save:

   ![Apple example showing the selected build details](https://developer.apple.com/help/app-store-connect/manage-builds/choose-a-build-to-submit/images/manage-builds-add-build-done_2x.png)

*Screenshots: [Apple’s guide to choosing a build](https://developer.apple.com/help/app-store-connect/manage-builds/choose-a-build-to-submit/).*

If the intended build is not offered, check that TestFlight processing has completed and that the selected App Store version and platform match the build. Resolve any App Store Connect requirements shown before continuing. Do not substitute an unverified PR or branch build.

#### Monitor the submission

> [!IMPORTANT]
> **Avoid pushing commits to `master` while the release is waiting for Apple review.** Keeping `master` unchanged preserves a clear link between the public source and the build submitted for review. This supports security, user trust, and attempts to reproduce the build, while avoiding extra Release workflow builds and TestFlight uploads. An unchanged branch alone does not guarantee reproducible builds: the exact source commit, build configuration, dependencies, and build environment also matter. If a change is necessary, coordinate it with the release team and keep track of the exact commit and build submitted for review.

Monitor the submission in App Store Connect. If Apple requests changes or rejects it, resolve the issue and repeat the relevant build, notes, or submission steps. If a new build is required, verify that it comes from the intended `master` commit before selecting it. Release the approved version according to the option selected in App Store Connect.

The GitHub workflow uploads builds to TestFlight; it does not select a build or submit it for App Store review.

</details>







## 🤖 Google Play

> [!IMPORTANT]
> **Mandatory:** Verify the Android release artifact and complete submission through the team’s Google Play Console process.

<details>
<summary><strong>🤖 Android build and submission guide</strong></summary>

The repository’s Release workflow builds and signs an Android APK. It does not document or automate publishing to Google Play.

1. Open the [Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) run for the intended commit and check the **Android** job.
2. Download the **signed-apk** artifact and verify its version, build number, and behavior on an Android device.
3. Follow the team’s Google Play Console release procedure for the intended track and verify that the artifact and store requirements are appropriate before submitting.

#### Google Play release notes

Google Play allows up to **500 Unicode characters per language** for release notes. Because of this limit, we usually select the most important user-facing changes rather than copying the full release notes. Keep each language’s notes within the limit and review them in Play Console before submission. See [Google Play’s release notes instructions](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en).

The workflow can also upload the APK to BrowserStack for a PR carrying the `browserstack` label. That testing step is not a Play Store submission.

</details>

## 🏷️ GitHub release

Create a GitHub release for the verified release commit, with release notes and the distribution files intended for that version. Tag the release commit **before** merging the next-version bump.

<details>
<summary><strong>📦 Create and publish a GitHub release</strong></summary>

#### Signed release: quick walkthrough

A signed GitHub release has two separate parts: a **signed Git tag** identifying the release commit, and **detached PGP signatures** for the downloadable files. Signing the tag does not sign the APK or DMG.

1. After approval, open the most recent `master` [Release workflow run](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml). Confirm its commit and version match the release and its Android job succeeded. Download and extract the `signed-apk` artifact. Include the finalized DMG too if the release has one.
2. On the signing Mac, use the authorized BlueWallet private PGP key to create a detached `.sig` for the APK and, if applicable, the DMG. Verify each signature and the signer fingerprint. The Terminal and graphical instructions below show both options.
3. Create and push a signed `vX.Y.Z` tag pointing to the verified release commit, using the signed-tag commands below.
4. In GitHub, choose **Releases → Draft a new release**, select that tag, use `vX.Y.Z` as the title, and generate and review the notes.
5. Attach the APK and its `.sig`, plus the DMG and its `.sig` if applicable. Publish when ready, then download the files and verify the signatures again.

For a complete example, see [BlueWallet v8.0.2](https://github.com/BlueWallet/BlueWallet/releases/tag/v8.0.2). The detailed instructions below explain each part.

#### What previous releases look like

Recent examples include [v8.0.4](https://github.com/BlueWallet/BlueWallet/releases/tag/v8.0.4) and [v8.0.2](https://github.com/BlueWallet/BlueWallet/releases/tag/v8.0.2). They use a versioned release title, a **What’s Changed** list of pull requests, contributor credits where applicable, and a **Full Changelog** comparison link. Both include an Android APK and a detached `.sig` file; v8.0.2 also includes a DMG and its `.sig`. Assets vary by release. GitHub additionally provides source archives for the tag.

Recent tags generally use the `vX.Y.Z` format. Confirm the actual previous tag when generating notes: historical tags are not all named consistently (for example, `8.0.1` has no `v` prefix).

#### Release assets and sample filenames

Use [BlueWallet v8.0.2](https://github.com/BlueWallet/BlueWallet/releases/tag/v8.0.2) as the example of a complete GitHub release: it is the most recent release found with both an APK and a DMG and their detached signatures. Its release page also shows the versioned title, change list, contributor credits, and full changelog link. For a new release, use the actual version and filenames of the artifacts being published.

| File | Example name |
| --- | --- |
| Android APK from the `master` Release workflow | `BlueWallet-8.0.2.apk` |
| Detached PGP signature for the APK | `BlueWallet-8.0.2.apk.sig` |
| Mac Catalyst DMG, when available | `BlueWallet.8.0.2.dmg` |
| Detached PGP signature for the DMG | `BlueWallet.8.0.2.dmg.sig` |

Each `.sig` must match its corresponding final file. APK naming has varied between releases; retain the actual downloaded artifact name. For Homebrew, the current cask expects the DMG pattern `BlueWallet.X.Y.Z.dmg`. GitHub also provides source archives for the release tag automatically; they do not need to be uploaded.

#### 1. Confirm the release commit and assets

1. Once Apple approves the release, identify its version and exact release commit on `master`.
2. Open [Actions → Release](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) and find the most recent run for `master`. Open the run and check its source commit and that its **Android** job succeeded.
3. Confirm that the run's source commit and APK version are the ones intended for this release. The most recent `master` run can be from a later commit or version bump; if it does not match the release commit, do not use its APK. Locate the matching successful `master` run or resolve the discrepancy before continuing.
4. On the run's summary page, find **Artifacts** and download **signed-apk**. Extract the downloaded archive to obtain the APK. Check its filename and build number against the workflow run. The workflow has already signed the APK for Android installation.
5. If a Mac DMG is included, use the manually built, signed, notarized, and exported Catalyst app packaged for distribution as described in the Catalyst build guide above. The workflow's build-time DMG is not the notarized distribution artifact.
6. Create a separate PGP signature for the downloaded APK using the macOS instructions below; sign any other finalized release files as applicable. Keep the APK unchanged after creating its signature, and upload both the APK and its `.sig` to the GitHub release.

**Where to download the APK:** On the selected run’s summary page, find **Artifacts** and select `signed-apk`. The example below shows a differently named artifact.

![GitHub documentation example of the Artifacts section on a workflow run](https://docs.github.com/assets/cb-13990/images/help/repository/artifact-drop-down-updated.png)

*Screenshot: [GitHub’s artifact download guide](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts).*

#### Sign release files with PGP on a Mac

Choose either the Terminal method or the GPG Suite graphical method below. Both require access to the authorized release private key.

##### Option A: Terminal

The PGP signature is a separate `.sig` file for each artifact. It is distinct from Android APK signing and Apple's app signing and notarization.

1. Install GnuPG if needed and check that it is available:

   ```sh
   brew install gnupg
   gpg --version
   ```

2. Make sure the Mac has access to the **authorized BlueWallet release private signing key**, including any required hardware token and passphrase. The [BlueWallet maintainers’ PGP page](https://bluewallet.io/pgp/) publishes a **public** key; a public key can verify signatures but cannot create them. Obtain access to the private key through the team's established process.
3. List the signing keys available on the Mac:

   ```sh
   gpg --list-secret-keys --keyid-format LONG
   ```

   Identify the authorized signing key and verify its full fingerprint against the project's trusted key information. If the key is unavailable or you cannot establish which key is authorized, stop and resolve that before signing. Do not create a replacement key for a release without the team's authorization.
4. In Terminal, change to the directory containing the finalized release files. Sign each file, replacing the example filenames and `SIGNING_KEY_FINGERPRINT` with the actual names and verified fingerprint:

   ```sh
   cd /path/to/release-files
   gpg --armor --local-user SIGNING_KEY_FINGERPRINT --detach-sign --output BlueWallet-VERSION.apk.sig BlueWallet-VERSION.apk
   gpg --armor --local-user SIGNING_KEY_FINGERPRINT --detach-sign --output BlueWallet.VERSION.dmg.sig BlueWallet.VERSION.dmg
   ```

   Run only the commands for files being distributed. GnuPG may prompt for the key's passphrase or hardware token. Each command creates a separate signature next to its artifact.
5. Verify each signature against its matching, unchanged file:

   ```sh
   gpg --verify BlueWallet-VERSION.apk.sig BlueWallet-VERSION.apk
   gpg --verify BlueWallet.VERSION.dmg.sig BlueWallet.VERSION.dmg
   ```

   Confirm GnuPG reports a good signature and that the **full signer fingerprint** matches the trusted, authorized release key. A good signature alone does not establish who owns a key. If verification fails or the fingerprint does not match, do not upload the files.
6. Upload each artifact with its corresponding `.sig` in the GitHub release. After publishing, download both files and verify them again using the same `gpg --verify` command. If a file changes at any point after signing, sign and verify the final file again.


##### Option B: GPG Suite graphical interface

This option uses [GPG Suite](https://gpgtools.org/), including GPG Keychain and GPG Services. Menu wording and available signing options can vary by version.

1. Install GPG Suite on the Mac and open **GPG Keychain**. Ensure the authorized BlueWallet release **private** signing key is available, together with its passphrase or hardware token. Compare its full fingerprint with the trusted project key information; the [published BlueWallet PGP key](https://bluewallet.io/pgp/) is public and cannot sign files. Do not generate a replacement release key.
2. In Finder, locate the finalized APK or DMG. Right-click the file and choose **Services → OpenPGP: Sign File**. If the service is missing, follow [GPGTools’ service activation instructions](https://gpgtools.tenderapp.com/kb/gpg-services-faq/how-do-i-activate-gpg-services).
3. Choose the authorized signing key if prompted. Choose a **detached** or **separate** signature if the app presents that choice, then sign and enter the passphrase or use the hardware token when requested. Repeat for each file.
4. Confirm that each original file remains unchanged and that a separate signature file was created next to it. The expected names are the complete artifact name plus `.sig`, for example `BlueWallet-8.0.2.apk.sig` and `BlueWallet.8.0.2.dmg.sig`. If your GPG Services version does not offer or produce a separate signature, use the Terminal method above; do not upload a signed wrapper or encrypted replacement as the release artifact.
5. With the original file and signature together in Finder, open the signature with GPG Services and review the verification result. Confirm a good signature **and** that the signer's full fingerprint matches the trusted release key. If needed, use the Terminal `gpg --verify` commands above to verify the exact file pair. GPGTools also documents [verification using GPG Services](https://gpgtools.tenderapp.com/kb/how-to/how-to-verify-the-downloaded-gpg-suite).
6. Upload each original file alongside its matching signature. After publication, download the pair and verify it again. If a file changes after signing, create and verify a new signature for the final file.

See [GPGTools’ Finder signing instructions](https://gpgtools.tenderapp.com/kb/gpg-services-faq/how-to-encrypt-and-sign-text-or-files-with-gpg-services) for the service menu.

#### 2. Create the signed tag

The repository's [contributing guide](https://github.com/BlueWallet/BlueWallet/blob/master/CONTRIBUTING.md#releases) documents signed release tags. On a checkout with the authorized signing key configured, fetch the latest commits and tags, then tag the verified release commit explicitly:

```sh
git fetch origin --tags
git tag -s vX.Y.Z RELEASE_COMMIT_SHA -m "REL vX.Y.Z: RELEASE_COMMIT_SHA"
git tag -v vX.Y.Z
git push origin vX.Y.Z
```

Replace `vX.Y.Z` and `RELEASE_COMMIT_SHA` with the actual release version and commit. Check that the tag does not already exist and points to the intended commit. Push the specific release tag; avoid moving an existing published tag.

#### 3. Draft the release on GitHub

1. Open [BlueWallet releases](https://github.com/BlueWallet/BlueWallet/releases) and choose **Draft a new release**.
2. Select the signed tag created above and confirm it points to the verified release commit. Set the title to the version, such as `vX.Y.Z`.
3. Select **Generate release notes**. Choose the appropriate previous release tag and review the generated **What’s Changed**, contributor section, and full changelog link. Edit as needed to accurately describe the changes since that tag.
4. Attach the verified APK and its `.sig`, and the verified DMG and its `.sig` if a DMG is being distributed. Check filenames, versions, signatures, and that each file corresponds to the intended release.
5. Save a draft if anything still needs review. When ready, confirm whether this is a regular release or a prerelease, choose the appropriate setting, and publish.

**GitHub release screen examples:** These show the Releases link and the previous-tag selector used when preparing notes.

![GitHub repository page with the Releases link highlighted](https://docs.github.com/assets/cb-90524/images/help/releases/release-link.png)

![GitHub new release form with the previous tag selector highlighted](https://docs.github.com/assets/cb-37212/images/help/releases/releases-tag-previous-release.png)

*Screenshots: [GitHub’s release management guide](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).*

#### 4. Verify after publishing

Open the published release and check its tag, title, notes, comparison link, and downloadable assets. Confirm the signatures still verify against the downloaded files. Then follow the post-publication version-bump guide below. A GitHub release does not itself publish the app to the Apple or Google stores.

</details>


## 🍺 Homebrew for Mac

Update the Homebrew cask after publishing a verified Mac DMG to the GitHub release. An App Store or TestFlight release alone does not update Homebrew.

<details>
<summary><strong>📦 Update the BlueWallet Homebrew cask</strong></summary>

The official [BlueWallet cask](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/b/bluewallet.rb) is maintained in **Homebrew/homebrew-cask**, not the BlueWallet repository. It installs `BlueWallet.app` from a GitHub release DMG. Its livecheck looks across releases for a matching DMG because not every BlueWallet release includes one.

#### 1. Publish and verify the DMG

1. Build, sign, notarize, export, and package the Mac app using the manual Catalyst DMG process in the build guide above. Verify that the exported app and DMG are the intended release artifacts.
2. Attach the DMG and its detached signature to the GitHub release for the intended version. The current cask URL expects the exact filename `BlueWallet.X.Y.Z.dmg` under tag `vX.Y.Z`, for example `BlueWallet.8.0.2.dmg` under `v8.0.2`. If the naming or URL changes, the cask itself must be updated accordingly.
3. Download the published DMG and verify it is the intended signed, notarized artifact. Verify its detached signature using the [BlueWallet PGP public key](https://bluewallet.io/pgp/) and the project's trusted signing-key fingerprint. Calculate its SHA-256:

   ```sh
   shasum -a 256 BlueWallet.X.Y.Z.dmg
   ```

   Use the checksum of the **published DMG** in the cask update. A `.sig` verifies a signature; it is not the SHA-256 value.

#### 2. Check for an existing Homebrew update

Check the [current cask](https://formulae.brew.sh/cask/bluewallet) and [Homebrew cask pull requests](https://github.com/Homebrew/homebrew-cask/pulls?q=is%3Apr+bluewallet). Homebrew may open an automatic update; if a suitable PR already exists, review its version, URL, and SHA-256 and follow its progress rather than opening a duplicate. Livecheck detection does not guarantee that a PR will be created or merged.

#### 3. Open an update PR if needed

On a Mac with Homebrew, GitHub authentication, and permission to create a fork and PR, follow [Homebrew's cask update instructions](https://docs.brew.sh/How-To-Open-a-Homebrew-Pull-Request#submit-a-new-version-of-an-existing-cask). Homebrew provides `brew bump-cask-pr` for this process:

```sh
brew update
brew bump-cask-pr --version=X.Y.Z --sha256=SHA256_OF_PUBLISHED_DMG --dry-run bluewallet
```

Replace the placeholders and inspect the proposed change. When it is correct, rerun the same command without `--dry-run` to create the PR:

```sh
brew bump-cask-pr --version=X.Y.Z --sha256=SHA256_OF_PUBLISHED_DMG bluewallet
```

Check the PR updates the cask's version and checksum and that the resulting URL resolves to the exact published DMG. If the asset naming, architecture support, macOS requirements, or installation layout changed, review and update the cask accordingly rather than assuming a version-and-hash-only change is sufficient. Respond to Homebrew's checks and review; Homebrew maintainers control the merge.

#### 4. Verify the published cask

After the PR is merged and the updated metadata is available, run:

```sh
brew update
brew info --cask bluewallet
brew upgrade --cask bluewallet
```

On a Mac without an existing Homebrew installation of BlueWallet, use `brew install --cask bluewallet` instead of `brew upgrade`. Check the reported version, launch the installed app, and verify it works. Avoid uninstalling or using `brew zap` as part of routine verification; the cask's zap configuration includes BlueWallet data directories.

</details>

## 🔢 After publication

Once the release is published and the GitHub release is tagged, prepare the next version.

<details>
<summary><strong>🔢 🔴 Bump the app version · Mandatory</strong></summary>

After the release is **published** and its GitHub release is tagged at the intended release commit, prepare a version-bump change for the next release. Apple will not process new TestFlight uploads with the already-published release version, even if their build numbers are higher. Choose the next version according to the team's release plan; do not change the version of the build already submitted.

1. Start a branch from the latest `master` and choose the next app version.
2. Update `version` in `package.json` and keep the root package version entries in `package-lock.json` consistent.
3. Update the app and shipping extension targets' `MARKETING_VERSION` settings in `ios/BlueWallet.xcodeproj/project.pbxproj` for their relevant build configurations. iOS and Catalyst use this Xcode project. Review each target rather than replacing every version blindly: some test targets can have independent version settings.
4. If the shared release version also applies to Android, update `versionName` in `android/app/build.gradle` to match. The release workflow allocates build numbers separately; a marketing-version bump does not require manually assigning the next CI build number or Android `versionCode`.
5. Review the diff to confirm the intended version is consistent across the affected files. Open a pull request, run the applicable checks, and merge it through the usual process.

> [!NOTE]
> A merge or push to `master` triggers the Release workflow, which can build and upload new TestFlight builds. Check the resulting run and distinguish its new version and build number from the release that was just published.

</details>
