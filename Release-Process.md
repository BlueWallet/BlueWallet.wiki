# Apple Platforms

The `release_notes` lane in [fastlane/Fastfile](/Users/marcosrodriguez/Documents/GitHub/BlueWallet/fastlane/Fastfile:1782) updates the “What’s New” text for a BlueWallet version in App Store Connect. It supports iOS and Mac Catalyst.

1. It finds the BlueWallet app and uses the supplied `platform` option or prompts for iOS or Mac Catalyst. Catalyst uses the App Store Connect macOS platform.
2. It looks for a version to update, prioritizing a **Developer Rejected** version, then an edit-mode version, then **Waiting for Review**, and finally another version in one of its listed editable states. If it finds none, it offers to create a version using the version number in `package.json`.
3. It uses the `release_notes` option if provided. Otherwise, it prompts for a source: existing App Store notes, manual input, clipboard content, or one of the available release-notes files. Existing notes can be edited in the configured editor.
4. It shows the proposed updates and asks for confirmation, unless `force_yes: true` is supplied. It then updates the `whats_new` field on matching existing localizations.

For iOS, the lane applies **the same text** to every enabled locale in its hard-coded list; it does not translate the notes. For Mac Catalyst, it targets only `en-US`. It does not create missing localizations, so if none of the targeted locales exists, there are no updates to make.

An interactive run from the repository root is:

```sh
bundle exec fastlane release_notes
```

The `update_apple_signing_assets` lane in [fastlane/Fastfile](/Users/marcosrodriguez/Documents/GitHub/BlueWallet/fastlane/Fastfile:810) refreshes BlueWallet’s Apple signing certificates and provisioning profiles using Fastlane Match. It can create or update assets in the Apple Developer account and the Git repository used to store them.

It does the following:

1. Requires Fastlane 2.240.0 or newer, then obtains the certificates repository URL, Apple Developer team ID, Apple authentication, Match encryption password, and Git credentials. It uses supplied options or environment variables where available and prompts for missing values when interactive.
2. Attempts to enable and associate the shared App Group for the Quick Look Preview and Share extensions. It skips this step in a non-interactive environment if legacy Apple session or password authentication is unavailable.
3. Creates a temporary, unlocked keychain and runs Match with write access, expired-certificate renewal, and forced profile regeneration:
   - **iOS:** development, ad hoc, and App Store profiles for the main app, Stickers, Market Widget, Quick Look Preview, and Quick Look Thumbnail.
   - **Mac Catalyst:** development and App Store profiles for the main app, Market Widget, and Share extension. The Catalyst App Store run also requests a Mac installer distribution certificate.
4. Deletes the temporary keychain, including if a Match run fails, and reports success if all runs complete.

The iOS identifier list used by this lane does **not** include the Share extension, even though the Catalyst list and App Group setup do. The lane also skips the Fastfile’s general startup authentication because it handles Apple authentication itself.

The documented command from the repository root is:

```sh
bundle exec fastlane update_apple_signing_assets
```




# Google Play