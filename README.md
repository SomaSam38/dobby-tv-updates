# Dobby TV and Casa Home for Samsung

[Download the Mac installer](https://github.com/SomaSam38/dobby-tv-updates/releases/latest/download/Dobby-TV-Installer-Mac.zip)

**Installer 2.0.8** includes **Dobby TV 1.9.154** and optional **Casa Home 2.6.46**. It runs on Intel and Apple silicon Macs with macOS 13 or later. Apple has notarised the installer.

Open **Ambience** in Dobby TV to choose from four fireplaces. Select a full view or a close-up. The first play downloads the view you choose. The Fireplace shortcut in Casa Home opens Dobby TV.

## Update an existing TV

Keep both apps installed. Use the same setup and signing files you used to install them. Leave the TV on Samsung Home or Casa Home while it’s free. Keep the remote untouched during each update.

1. Unzip the download, move Dobby TV Installer to Applications and open it. Allow local network access. Connect the Mac and TV to the same home network.
2. Select your paired TV, choose **Check for Updates**, then **Install 1.9.154** if offered. Wait for the saved data checks to finish.
3. For Casa, select **Add or update Casa Home**. Keep the current Home screen preference unless you want to change it. Choose **Add or Update Casa Home** and confirm when prompted.

If a check is interrupted, follow the installer’s prompt to finish verification or resume setup. Keep your original certificates and backups. If you have moved to another Mac, contact Sam for the original setup files before continuing.

**Using Dobby Connect on iPhone?** Update Dobby Connect in TestFlight when available. Ask Sam to start a session, then open your private link on the TV’s Wi-Fi. Select **Add or update Casa Home** if wanted and confirm each step when the TV is free. Keep Connect open until the checks finish.

## Set up a new TV

Open the installer and follow the setup guide. Samsung Developer Mode and a Samsung sign-in are part of initial setup. Casa is optional and leaves Samsung Home as the default on a new installation. Some TVs need Casa opened manually after a full restart.

Open Dobby TV and enter your own playlist login. No channels or provider accounts are included. You can watch without a Mac. Automatic update checks can run while the Mac is awake. Each installation still needs confirmation.

## Release checks

The Mac installer passed 236 tests and the extracted ZIP passed Gatekeeper and both architecture checks. On an existing Samsung TV, all eight fireplace views started playing. The saved view also played offline. Saved progress, pairing and Casa alarms passed verification. A clean installation on an empty TV and performance on older models remain unverified.

Mac ZIP SHA-256 `335e50ae2a1f1b6a2eddbb57bd141840ef19bc7a53d4cb7f64897772075f8ba8`

Keep Mac security settings enabled. Private credentials and backups are excluded from this download.

Dobby TV is based on [OpenIPTV](https://github.com/shayanline/OpenIPTV). Casa Home and signing tools are based on AeroTizen. MIT and third-party notices are included.

## Other Dobby apps and controls

Dobby lists Series, Movies, Live TV and Guide in that order where available. In Movies or Series, highlight a group and press Left to change its position. Press the blue remote button while browsing to open Favourites. For Skip Intro, press OK during an episode, choose Intro timing and save a start and end time.

[Download Dobby TV for Mac 1.0.0 (12)](https://github.com/SomaSam38/dobby-tv-updates/releases/download/mac-player-1.0.0-12/Dobby-TV-Mac-1.0.0-12-AppleSilicon.zip) to watch on an Apple silicon Mac running macOS 15 or later. This player is separate from the universal Samsung installer above. It is Developer ID signed, notarized and stapled.

[iPhone/iPad family TestFlight](https://testflight.apple.com/join/sWD53yn9) includes version 1.0.1 (35). The separate subscription beta stays on its existing internal track, with subscription behaviour unchanged.

On iPhone or iPad, tap the pin beside a group, then touch and hold that pin to reorder it. On Mac, right-click the pin. Group order stays on that device.

## Publishing future combined installers

Every new latest installer release must include `Dobby-TV-Installer-Mac.zip`, containing the exact signed, notarised and validated versioned ZIP, plus its matching SHA-256 file. Keep the versioned asset for reproducibility. Verify both files have the same SHA-256 and anonymously verify the permanent download link after publication. Only mark a release as latest when the combined installer assets are present; keep other releases from moving this download link. Update the included app versions and validation notes here for each release.
