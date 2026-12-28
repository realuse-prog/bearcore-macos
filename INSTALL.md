# Install BearCore on a Mac

[Русский](INSTALL.ru.md) · [Overview](README.md) · [Releases](https://github.com/realuse-prog/bearcore-macos/releases)

**Before you download** — Open the Apple menu → **About This Mac**. You need an Apple M-series chip and macOS 13 Ventura or later. This build does not support Intel Macs. Individual temperature and battery readings depend on the hardware.

## 1. Download the app

Open [BearCore 1.4.4](https://github.com/realuse-prog/bearcore-macos/releases/tag/v1.4.4) and expand **Assets**. Save **BearCore-1.4.4.zip** and **BearCore-1.4.4.sha256** in the same folder. GitHub’s **Source code** archives contain the repository files only. If your browser unzips downloads automatically, keep the original ZIP for verification.

## 2. Verify the ZIP

If both files are in Downloads, open Terminal and run `cd ~/Downloads && shasum -a 256 -c BearCore-1.4.4.sha256`. For another folder, open Terminal there and run `shasum -a 256 -c BearCore-1.4.4.sha256`.

Look for `BearCore-1.4.4.zip: OK`. If a file is missing, check the folder and filenames, including any suffix added by your browser. If the hash differs, **stop and discard the download**. A matching checksum confirms the bytes match the reference. It cannot verify the publisher. Use a separate trusted channel to confirm the hash when possible.

## 3. Move BearCore to Applications

1. Double-click the ZIP in Finder. Read the [license](License.txt) and [privacy information](Privacy.txt) in the extracted folder.
2. Open **Finder → Go → Go to Folder** (Shift–Command–G). Enter `~/Applications`. If it does not exist, create a folder named `Applications` in your home folder.
3. Drag **BearCore.app** into that folder. Double-click it there. Finder may hide the .app extension.

## 4. If macOS blocks the first launch

This build is locally signed (ad hoc). It has no Developer ID signature or Apple notarization. A local build may open without a warning while a downloaded copy triggers a check. If the welcome screen appears, go straight to step 5.

**“The application BearCore.app can’t be opened” after a Telegram download.** This can happen before a developer warning appears. Open the [GitHub release](https://github.com/realuse-prog/bearcore-macos/releases/tag/v1.4.4) in Safari or another browser. Download the ZIP and checksum into a separate folder. Verify the ZIP as in step 2, extract it in Finder and move the newly downloaded app to Applications before opening it. If the error persists, stop and report your macOS version and the exact message. Keep the quarantine attribute intact.

**Stop** if macOS reports malware, damage or tampering, or if you cannot verify the source. Never disable Gatekeeper. When in doubt, wait for a notarized build.

If the warning only says that macOS cannot verify the developer or check the app for malicious software, proceed only if you trust the source and have checked that the file is unchanged.

1. After attempting to open BearCore, go to **System Settings → Privacy & Security**. Scroll to **Security**.
2. Look for **BearCore** and **Open Anyway**. Confirm that the prompt names this app. Follow the macOS prompt and choose **Open** if you decide to proceed.
3. The option is available for about an hour after an attempted launch. Try opening the app again if the time elapsed. A managed Mac may restrict this option. If it is unavailable, contact your administrator or wait for a notarized build.

This exception applies to this app. A new build may prompt you again. [Apple’s guide to unidentified developers](https://support.apple.com/en-us/guide/mac-help/mh40616/mac) · [Understand security alerts](https://support.apple.com/en-us/102445)

## 5. Find the controls

The welcome screen opens in English. Choose **Русский** to read the terms in Russian. Select **Accept and launch** only if you agree. **Quit** exits without starting monitoring. Notifications are optional. Launch at login is off by default.

Look in the **menu bar** at the top of your screen. BearCore has no Dock icon. C indicates CPU usage, P estimates memory pressure and T shows CPU temperature. Give the sensors a moment. A dash means a reading is pending or unavailable.

Click an indicator to see charts. Right-click it for **Menu Bar** settings. Open **General → Language** to switch languages. If the indicators are hidden, open BearCore again in Finder to bring back settings. Windows hide when you switch apps. Monitoring and desktop widgets continue until you choose **Quit**.

## Change an indicator’s appearance

1. Right-click the indicators and select **Configure** next to a reading such as CPU.
2. In **Menu bar style**, choose **Bar**, **Percentage** or **History**. Both the real indicator and its preview to the right of the current reading update immediately. Other indicators keep their own styles.
3. Allow a few readings for a new history chart to fill in. If the sensor is missing, select it in **Menu Bar** first. Temperature offers degrees instead of a percentage. An IP address is always text. Icons and full labels apply to single indicators.

## Update or remove

**Update.** Verify the new ZIP first. If you enabled **Launch at login**, turn it off in **General** before moving the app. Quit BearCore, keep a backup of your previous version and replace it in the same folder. Open the new copy, review the terms and restore launch at login if desired.

**Remove.** Disable **Launch at login**, choose **Quit**, then move BearCore.app to the Trash. macOS may retain preferences. Chart history is kept in memory and ends when you quit.
