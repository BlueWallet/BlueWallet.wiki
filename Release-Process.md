# Apple Platforms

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