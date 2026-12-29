# Install BearCore on a Mac

[Русский](INSTALL.ru.md) · [Overview](README.md) · [Releases](https://github.com/realuse-prog/bearcore-macos/releases)

**Already seeing a warning?** [Go to first launch](#4-if-apple-cannot-verify-bearcore)

**Before you download** — Open the Apple menu → **About This Mac**. You need an Apple M-series chip and macOS 13 Ventura or later. This build does not support Intel Macs. Individual temperature and battery readings depend on the hardware.

## 1. Download BearCore from GitHub

**[Download BearCore 1.5.0 (31) for Mac · DMG, 1.72 MB](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.5.0-build31/BearCore-1.5.0.dmg)** · [Download SHA-256 checksum](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.5.0-build31/BearCore-1.5.0.dmg.sha256)

Both links appear below the cover on the [project page](README.md) and under **Assets** in the [latest release](https://github.com/realuse-prog/bearcore-macos/releases/latest). **Code → Download ZIP** and **Source code** contain repository files only.

[![Look for the BearCore cover above the download link](images/cover-en.svg)](README.md)

## 2. Find and verify the image

Open Downloads in Finder. **BearCore-1.5.0.dmg** is the disk image. The **.sha256** file is for verification. If you received a Telegram attachment, use the direct browser download above.

<img src="images/install/en-files.png" width="620" alt="The DMG holds the app. The SHA-256 file holds the checksum.">

<details>
<summary><strong>How to check the download</strong></summary>

Save both files in Downloads with their original names. Open Terminal and run

```sh
cd ~/Downloads && shasum -a 256 -c BearCore-1.5.0.dmg.sha256
```

Look for `BearCore-1.5.0.dmg: OK`. If a file is missing, check the folder and filenames. Stop on any mismatch. The checksum verifies file integrity. It cannot establish the publisher’s identity.

</details>

## 3. Copy the app to Applications

Double-click **BearCore-1.5.0.dmg** in Finder. Drag the bear icon **BearCore.app** on the left onto **Applications** on the right. Keep the disk window open until the installation is complete.

<img src="images/install/install.png" width="575" alt="BearCore 1.5.0 disk image in Finder">

<img src="images/install/drag.png" width="575" alt="Drag the BearCore icon on the left to the Applications folder on the right.">

If dragging doesn’t work, select **BearCore.app**, press **⌘C**, double-click **Applications** and press **⌘V**. Wait for the copy to finish. The arrow icon **Install.txt** opens a quick guide. The **Guides** folder contains the [license](License.txt), [privacy information](Privacy.txt) and instructions.

**Launch the copy in Applications.** In Finder press **Shift + Command + A** (⇧⌘A), then double-click **BearCore.app**. To verify the location at the bottom of the window, choose View → Show Path Bar.

The path should read **Macintosh HD → Applications → BearCore.app** if your startup disk is named Macintosh HD.

> Double-clicking the bear inside the DMG can run the app from the disk. If that happens, click the menu bar indicators, choose Quit and open BearCore from Applications. macOS may ask you to approve that copy separately.

<details>
<summary>If you cannot write to Applications</summary>

In Finder press ⇧⌘G and enter `~/Applications`. Create an Applications folder in your home folder if needed. Copy the app there and open that copy. On a managed Mac, follow your organization’s policies.

</details>

## 4. If Apple cannot verify BearCore

If you see the welcome window or indicators, go to step 5. This build uses an ad hoc signature and lacks Developer ID signing and Apple notarization. **Stop** if macOS reports detected malware, tampering or damage, the checksum does not match, or you have doubts about the source. Keep Gatekeeper enabled.

### Dismiss the initial warning

If macOS says it could not verify that BearCore is free of malware, click **Done**. This first dialog has no Open Anyway button.

<img src="images/install/en-security.png" width="620" alt="Three steps for a verified download. Choose Done, find BearCore under Privacy and Security, then review the confirmation.">

*This diagram shows the sequence of actions. The exact wording depends on your macOS version.*

### Open Privacy & Security

Return to the disk window and double-click **Security** at the bottom right. The shortcut opens Privacy & Security. It grants no permissions.

<img src="images/install/shortcut.png" width="164" alt="Security shortcut in the bottom right corner of the disk window">

If the disk has already been ejected or the shortcut does not work, choose Apple menu → System Settings → Privacy & Security. Scroll down on the right to **Security**.

### Find BearCore.app

Check the name. Only if you trust the source and verified the image, click **Open Anyway** next to BearCore. Leave the general app security settings unchanged.

The button is available for about an hour after you try to open the app. If it disappears, open BearCore from Applications again and return to Settings. On a managed Mac, contact your administrator. [Apple guide](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

### Confirm your choice

In the second dialog, check the app name and read the warning again. If you choose to allow this app, select **Open Anyway** or **Open**. If prompted, use Touch ID or your Mac password in the system dialog. This saves an exception for the app.

<details>
<summary>My dialog has different buttons</summary>

If the first alert offers **Move to Trash** and **Done**, choose **Done** to close it. Check that you opened the copy in Applications. When only **Done** appears, the next step is still in **Privacy & Security**. Button positions can vary.

</details>

## 5. Choose a language and start monitoring

**No activation key, account or payment is required.** The welcome window opens in English. Review the terms and select **Accept and launch** only if you agree. **Quit** closes BearCore without starting monitoring.

<img src="images/install/first-en.png" width="340" alt="BearCore welcome screen with the license and launch options">

If you previously accepted the terms, this window may not appear. Notifications are optional. Launch at login is off by default.

## 6. Check that BearCore is running

Look in the menu bar at the top of your screen for **C** (CPU usage), **P** (estimated memory pressure) and **T** (CPU temperature). BearCore has no Dock icon. Give the sensors a moment. A dash means a reading is pending or unavailable.

Click the indicators to see charts. Right-click for **Menu Bar** settings. If the indicators are hidden, open BearCore from Applications again to show settings.

<img src="images/en-menu-light.png" width="590" alt="Menu Bar settings showing the three indicators and the Configure buttons">

Change languages in General → Language. When you switch apps, the windows hide and monitoring and desktop widgets continue until you choose Quit. Eject the **BearCore** disk using ⏏ in Finder. The installed copy keeps running.

*The BearCore screenshots show build 31 of version 1.5.0 with sample data. The file list and macOS approval steps are illustrated with diagrams.*

## Change an indicator’s appearance

1. Right-click the indicators and select **Configure** next to a reading such as CPU.
2. In **Menu bar style**, choose **Bar**, **Percentage** or **History**. Both the real indicator and its preview to the right of the current reading update immediately. Other indicators keep their own styles.
3. Allow a few readings for a new history chart to fill in. If the sensor is missing, select it in **Menu Bar** first. Temperature offers degrees instead of a percentage. An IP address is always text. Icons and full labels apply to single indicators.

## Update or remove

**Update.** Verify the new DMG first. If you enabled **Launch at login**, turn it off in **General** before moving the app. Quit BearCore, keep a backup of your previous version and replace it in the same folder. Open the new copy, review the terms and restore launch at login if desired.

**Remove.** Disable **Launch at login**, choose **Quit**, then move BearCore.app to the Trash. macOS may retain preferences. Chart history is kept in memory and ends when you quit.
