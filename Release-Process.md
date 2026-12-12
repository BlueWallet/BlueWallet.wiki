# Release process

This page covers the release workflow for iOS, Mac Catalyst, and Android. The [Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) builds Android and iOS; eligible runs also upload iOS and Mac Catalyst builds to TestFlight. Publishing to an app store requires further action in the relevant store console.

## Apple platforms: iOS and Mac Catalyst

### Prerequisites

- Access to the BlueWallet repository and its GitHub Actions workflows.
- Access to BlueWallet in App Store Connect, with permission to manage builds and submit releases.
- A device for testing: an iPhone or iPad for iOS, or a Mac for Catalyst.
- For the local Fastlane commands: a Mac with the repository checked out, Ruby 3.4.13, Bundler, and App Store Connect credentials.

From the repository root, install the Ruby dependencies:

```sh
bundle install
```

### 1. Prepare the release — Mandatory

1. Review the changes and decide which commit and version to release.
2. Check the marketing version in `ios/BlueWallet.xcodeproj` and the version in `package.json`. Keep them aligned with the intended release: the workflow reads the Xcode marketing version, while the release-notes lane uses `package.json` if it needs to create a version in App Store Connect.
3. Prepare customer-facing release notes. The lane can use `release-notes.txt`, `fastlane/metadata/ios/en-US/release_notes.txt`, clipboard content, or manually entered text.
4. For Catalyst, check macOS-specific behavior, including the Share extension and widget.

### 2. Update Apple signing assets — If needed

> [!NOTE]
> **Optional:** Skip this step when submitting an existing TestFlight build. It is already signed, so you can select it in App Store Connect without refreshing signing assets. For a new build, update the assets if the required certificates or profiles are missing or expired.

For a new build, the workflow retrieves signing assets from the Match repository in read-only mode. If the required certificates or profiles are missing or expired, update them before retrying the build:

```sh
bundle exec fastlane update_apple_signing_assets
```

Fastlane 2.240.0 or newer is required. The lane uses options or environment variables and prompts for missing values, including the certificates repository URL, Apple Developer team, Apple authentication, Match encryption password, and Git access token. It can update the Apple Developer account and the certificates repository. It creates a temporary keychain, refreshes signing assets, and deletes the keychain afterward.

- **iOS:** refreshes development, ad hoc, and App Store assets for the main app, Stickers, Market Widget, Quick Look Preview, and Quick Look Thumbnail.
- **Catalyst:** refreshes development and App Store assets for the main app, Market Widget, and Share extension. The App Store run also requests a Mac installer distribution certificate.

The lane attempts to configure the shared App Group for Quick Look Preview and Share. In a non-interactive environment it skips that step if legacy Apple session or password authentication is unavailable. The iOS profile list does not include the Share extension.

### How GitHub Actions and Fastlane work together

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
  IOSTF --> Review["App Store Connect: select tested build and submit for review"]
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

The DMG is a build output, but the TestFlight upload uses the signed `.pkg`. Both Apple paths stop at TestFlight; selecting the tested build and submitting it for review remain App Store Connect steps. The signing-assets and release-notes lanes described on this page are run separately; the Release workflow does not invoke them.

### 3. Build and test — Mandatory

> [!IMPORTANT]
> **Mandatory:** Test the exact build you intend to submit. Creating a new build is optional if the intended build is already available in TestFlight.

If the intended build is already available in TestFlight, install and test it, then continue to release notes.

To build a pull request:

1. Add the `testflight` label to the PR. If the label is already present, push a commit or remove and re-add the label to trigger an eligible run.
2. Open the [Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) run in GitHub Actions.
3. Check **iOS Build** and **iOS TestFlight** for iOS, or **macOS Catalyst** for Catalyst. The workflow posts a PR comment when the respective build has finished processing in TestFlight.
4. Install the build through TestFlight on the appropriate device. Check its version and build number against the workflow run, then test the release candidate.

A push to `master` also triggers the workflow and TestFlight uploads. To start a new run manually, choose **Actions → Release → Run workflow**. The workflow also builds Android and, for eligible events, Catalyst. Build numbers are allocated automatically.

**Catalyst-specific:** The workflow tests the Share extension, builds an Apple-silicon Catalyst archive, packages the signed app as a `.pkg`, and uploads it to TestFlight. The build also creates a DMG, but the TestFlight upload uses the signed package.

The iOS IPA and build logs and the Catalyst build logs are available as workflow artifacts for seven days. If a retry is rejected because its build number has been superseded, start a new run: push a PR commit or re-add the `testflight` label, or dispatch **Release** for `master`.

### 4. Update App Store release notes — Mandatory

> [!IMPORTANT]
> **Mandatory:** Update and verify the release notes for the version you intend to submit.

The `release_notes` lane updates the “What’s New” text on an App Store Connect version. It supports both iOS and Mac Catalyst.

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

### 5. Submit and monitor — Mandatory

1. In App Store Connect, open BlueWallet and select the intended iOS or macOS version.
2. Confirm the version, release notes, and other required App Store information.
3. Select the tested TestFlight build and verify its version and build number.
4. Complete the required submission information, choose the release option, and submit for Apple review.
5. Monitor the submission. If Apple requests changes or rejects it, resolve the issue and repeat the relevant build, notes, or submission steps. Release the approved version according to the option selected in App Store Connect.

The GitHub workflow uploads builds to TestFlight; it does not submit them for App Store review.

## Google Play

> [!IMPORTANT]
> **Mandatory:** Verify the release artifact and complete submission through the team’s Google Play Console process.

The repository’s Release workflow builds and signs an Android APK. It does not document or automate publishing to Google Play.

1. Open the [Release workflow](https://github.com/BlueWallet/BlueWallet/actions/workflows/build-ios-release-pullrequest.yml) run for the intended commit and check the **Android** job.
2. Download the **signed-apk** artifact and verify its version, build number, and behavior on an Android device.
3. Follow the team’s Google Play Console release procedure for the intended track and verify that the artifact and store requirements are appropriate before submitting.

The workflow can also upload the APK to BrowserStack for a PR carrying the `browserstack` label. That testing step is not a Play Store submission.
