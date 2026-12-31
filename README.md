# Dobby TV for Samsung

[Download the Mac installer](https://github.com/SomaSam38/dobby-tv-updates/releases/latest/download/Dobby-TV-Installer-Mac.zip)

**Installer 2.0.14** includes **Dobby TV 1.9.196**. It runs on Intel and Apple silicon Macs with macOS 13 or later. Apple has notarised the installer.

Dobby TV works on its own. Open **Ambience** to choose a fireplace, a full view or a close-up and Auto, Day or Night lighting. Each view downloads on first play and stays saved when space allows. Set your own reminders in Dobby TV.

## Update an existing TV

If you already use Casa Home, keep it installed until you’ve checked your viewing progress, lists and reminders in Dobby. Casa Home is retired. This update leaves existing apps, data and Home preferences in place. Keep your original signing files and backups.

1. Unzip the download, move Dobby TV Installer to Applications and open it on the Mac that set up your TV. Allow local network access. Connect the Mac and TV to the same home network.
2. When nobody is watching, leave the TV on Samsung Home. Select your paired TV, choose **Check for Updates**, then **Install 1.9.196** if offered.
3. Leave the remote untouched until the saved data checks finish. If interrupted, choose **Finish Saved-Data Checks** when offered. If you have an unfinished setup or changed Macs, keep your original files and contact Sam before continuing.

**Using Dobby Connect on iPhone or iPad?** Update Dobby Connect in TestFlight when available. Join the same Wi-Fi network as your TV, open your private link and allow Local Network access. The paired Mac needs to be awake with Dobby Connect online. Choose **Update Dobby** and confirm when the TV is free. Keep Connect on screen until the checks finish.

## Set up a new TV

Open the installer and follow the setup guide. Samsung Developer Mode and a Samsung sign-in are part of initial setup. Choose **Install Dobby TV**. Samsung Home stays in control.

Open Dobby TV and enter your own playlist login. No channels or provider accounts are included. You can watch without a Mac. Automatic update checks can run while the Mac is awake. Each installation still needs confirmation.

## Release checks

The Mac installer passed 246 tests. The extracted ZIP passed Gatekeeper and both architecture checks. On an existing Samsung TV, the updated app retained saved data and pairing. Home opened on the top menu. All five previews cycled in both directions and stayed in place during manual browsing. A clean installation on an empty TV and performance on older models remain unverified.

Mac ZIP SHA-256 `680f64e63933648f3cc64db086cb537a63da7214c9cb1d696de873d2b121847b`

Keep Mac security settings enabled. Private credentials and backups are excluded from this download.

Dobby TV is based on [OpenIPTV](https://github.com/shayanline/OpenIPTV). The signing tools are based on AeroTizen. MIT and third-party notices are included.

## Other Dobby apps and controls

Dobby lists Series, Movies, Live TV and Guide in that order where available. In Movies or Series, highlight a group and press Left to change its position. Press the blue remote button while browsing to open Favourites. For Skip Intro, press OK during an episode, choose Intro timing and save a start and end time.

[Download Dobby TV for Mac 1.0.0 (12)](https://github.com/SomaSam38/dobby-tv-updates/releases/download/mac-player-1.0.0-12/Dobby-TV-Mac-1.0.0-12-AppleSilicon.zip) to watch on an Apple silicon Mac running macOS 15 or later. This player is separate from the universal Samsung installer above. It is Developer ID signed, notarized and stapled.

[iPhone/iPad family TestFlight](https://testflight.apple.com/join/sWD53yn9) includes version 1.0.1 (35). The separate subscription beta stays on its existing internal track, with subscription behaviour unchanged.

On iPhone or iPad, tap the pin beside a group, then touch and hold that pin to reorder it. On Mac, right-click the pin. Group order stays on that device.

## Publishing future installers

Every new latest installer release must include `Dobby-TV-Installer-Mac.zip`, containing the exact signed, notarised and validated versioned ZIP, plus its matching SHA-256 file. Keep the versioned asset for reproducibility. Verify both files have the same SHA-256 and anonymously verify the permanent download link after publication. Only mark a release as latest when all four installer assets are present; keep other releases from moving this download link. Update the included app versions and validation notes here for each release.
