# Install BearCore on a Mac

[Русский](INSTALL.ru.md) · [Overview](README.md) · [Releases](https://github.com/realuse-prog/bearcore-macos/releases)

**Already seeing a warning?** [Go to first launch](#4-if-apple-cannot-verify-bearcore)

**Before you download** — Open the Apple menu → **About This Mac**. You need an Apple M-series chip and macOS 13 Ventura or later. This build does not support Intel Macs. Individual temperature and battery readings depend on the hardware.

## 1. Download BearCore from GitHub

**[Download BearCore 1.4.4 for Mac · DMG, 1.38 MB](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg)** · [Download SHA-256 checksum](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg.sha256)

Both links appear below the cover on the [project page](README.md) and under **Assets** in the [latest release](https://github.com/realuse-prog/bearcore-macos/releases/latest). **Code → Download ZIP** and **Source code** contain repository files only.

<img src="images/install/download.png" width="660" alt="Download BearCore and SHA-256 links just below the cover on GitHub">

## 2. Find and verify the image

Open Downloads in Finder. **BearCore-1.4.4.dmg** is the disk image. The **.sha256** file is for verification. If you received a Telegram attachment, use the direct browser download above.

<img src="images/install/files.png" width="480" alt="Two files in Downloads with BearCore-1.4.4.dmg selected">

<details>
<summary><strong>How to check the download</strong></summary>

Save both files in Downloads with their original names. Open Terminal and run

```sh
cd ~/Downloads && shasum -a 256 -c BearCore-1.4.4.dmg.sha256
```

Look for `BearCore-1.4.4.dmg: OK`. If a file is missing, check the folder and filenames. Stop on any mismatch. The checksum verifies file integrity. It cannot establish the publisher’s identity.

</details>

## 3. Copy the app to Applications

Double-click **BearCore-1.4.4.dmg** in Finder. Drag the bear icon **BearCore.app** on the left onto **Applications** on the right. Keep the disk window open until the installation is complete.

<img src="images/install/install.png" width="620" alt="BearCore on the left, Applications on the right, and Security below">

If dragging doesn’t work, select **BearCore.app**, press **⌘C**, double-click **Applications** and press **⌘V**. Wait for the copy to finish. The arrow icon **Install.txt** opens a quick guide. The **Guides** folder contains the [license](License.txt), [privacy information](Privacy.txt) and instructions.

**Launch the copy in Applications.** In Finder press **Shift + Command + A** (⇧⌘A), then double-click **BearCore.app**. To verify the location at the bottom of the window, choose View → Show Path Bar.

<img src="images/install/installed.png" width="350" alt="Finder path bar showing Applications and BearCore.app">

> Double-clicking the bear inside the DMG can run the app from the disk. If that happens, click the menu bar indicators, choose Quit and open BearCore from Applications. macOS may ask you to approve that copy separately.

<details>
<summary>If you cannot write to Applications</summary>

In Finder press ⇧⌘G and enter `~/Applications`. Create an Applications folder in your home folder if needed. Copy the app there and open that copy. On a managed Mac, follow your organization’s policies.

</details>

## 4. If Apple cannot verify BearCore

If you see the welcome window or indicators, go to step 5. This build uses an ad hoc signature and lacks Developer ID signing and Apple notarization. **Stop** if macOS reports detected malware, tampering or damage, the checksum does not match, or you have doubts about the source. Keep Gatekeeper enabled.

### Dismiss the initial warning

If macOS says it could not verify that BearCore is free of malware, click **Done** (Готово). This first dialog has no Open Anyway button. The screenshots use Russian macOS.

<img src="images/install/appwarning.png" width="304" alt="Initial macOS alert. Done is at the bottom">

### Open Privacy & Security

Return to the disk window and double-click **Security** at the bottom right. The shortcut opens Privacy & Security. It grants no permissions.

<img src="images/install/shortcut.png" width="164" alt="Security shortcut in the bottom right corner of the disk window">

If the disk has already been ejected or the shortcut does not work, choose Apple menu → System Settings → Privacy & Security. Scroll down on the right to **Security**.

### Find BearCore.app

Check the name. Only if you trust the source and verified the image, click **Open Anyway** (Все равно открыть) next to BearCore. Leave the general app security settings unchanged.

<img src="images/install/security.png" width="565" alt="The Open Anyway button is to the right of BearCore.app">

The button is available for about an hour after you try to open the app. If it disappears, open BearCore from Applications again and return to Settings. On a managed Mac, contact your administrator. [Apple guide](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

### Confirm your choice

In the second dialog, check the app name and read the warning again. If you choose to allow this app, select **Open Anyway** or **Open**. If prompted, use Touch ID or your Mac password in the system dialog. This saves an exception for the app.

<img src="images/install/appconfirm.png" width="304" alt="Confirmation for BearCore.app. Open Anyway is in the middle">

<details>
<summary>My dialog has different buttons</summary>

These dialogs appeared when the app was opened directly from the disk. Check that you are opening the installed copy from Applications. Follow the button labels as their positions can vary.

<img src="images/install/warning.png" width="265" alt="The initial alert with a single Done button">
<img src="images/install/confirm.png" width="265" alt="The second alert with Open Anyway and Done">

</details>

## 5. Choose a language and start monitoring

**No activation key, account or payment is required.** The welcome window opens in English. Choose **Русский** to read the terms in Russian. Review the terms and select **Accept and launch** only if you agree. **Quit** closes BearCore without starting monitoring.

<img src="images/install/first-en.png" width="340" alt="The BearCore terms and the Accept and launch, Русский and Quit buttons">

If you previously accepted the terms, this window may not appear. Notifications are optional. Launch at login is off by default.

## 6. Check that BearCore is running

Look in the menu bar at the top of your screen for **C** (CPU usage), **P** (estimated memory pressure) and **T** (CPU temperature). BearCore has no Dock icon. Give the sensors a moment. A dash means a reading is pending or unavailable.

Click the indicators to see charts. Right-click for **Menu Bar** settings. If the indicators are hidden, open BearCore from Applications again to show settings.

<img src="images/en-menu-light.png" width="590" alt="Menu Bar settings showing the three indicators and the Configure buttons">

Change languages in General → Language. When you switch apps, the windows hide and monitoring and desktop widgets continue until you choose Quit. Eject the **BearCore** disk using ⏏ in Finder. The installed copy keeps running.

*Captured on macOS 26.6.2. The welcome window is from a separate interface test of BearCore 1.4.4. Button labels and appearance can vary by macOS version and language.*

## Change an indicator’s appearance

1. Right-click the indicators and select **Configure** next to a reading such as CPU.
2. In **Menu bar style**, choose **Bar**, **Percentage** or **History**. Both the real indicator and its preview to the right of the current reading update immediately. Other indicators keep their own styles.
3. Allow a few readings for a new history chart to fill in. If the sensor is missing, select it in **Menu Bar** first. Temperature offers degrees instead of a percentage. An IP address is always text. Icons and full labels apply to single indicators.

## Update or remove

**Update.** Verify the new DMG first. If you enabled **Launch at login**, turn it off in **General** before moving the app. Quit BearCore, keep a backup of your previous version and replace it in the same folder. Open the new copy, review the terms and restore launch at login if desired.

**Remove.** Disable **Launch at login**, choose **Quit**, then move BearCore.app to the Trash. macOS may retain preferences. Chart history is kept in memory and ends when you quit.
