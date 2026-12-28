# Install BearCore on a Mac

[Русский](INSTALL.ru.md) · [Overview](README.md) · [Releases](https://github.com/realuse-prog/bearcore-macos/releases)

**Before you download** — Open the Apple menu → **About This Mac**. You need an Apple M-series chip and macOS 13 Ventura or later. This build does not support Intel Macs. Individual temperature and battery readings depend on the hardware.

## 1. Download the disk image

In your browser, select **[Download BearCore 1.4.4 for Mac](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg)** and save the [checksum](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg.sha256) in the same folder. Both files are under **Assets** on the [release page](https://github.com/realuse-prog/bearcore-macos/releases/latest). **Code → Download ZIP** and **Source code** contain no app. If macOS blocked an attachment from Telegram, download the DMG directly in your browser.

## 2. Verify the file

For files in Downloads, open Terminal and run

```sh
cd ~/Downloads && shasum -a 256 -c BearCore-1.4.4.dmg.sha256
```

Look for `BearCore-1.4.4.dmg: OK`. If a file is missing, check the folder and filenames. Stop on any mismatch. The checksum verifies file integrity, not the identity of the publisher.

## 3. Copy BearCore to Applications

Double-click **BearCore-1.4.4.dmg** in Finder. **Guides** contains the [license](License.txt), [privacy information](Privacy.txt) and instructions in both languages. The arrow icon **Install.txt** opens a quick guide.

Drag **BearCore.app** onto **Applications**. If you cannot write there, press Shift–Command–G in Finder and enter `~/Applications`. Create an Applications folder in your home folder if needed and copy the app there.

Wait for the copy to finish. Launch the **installed copy** from Applications. Keep the disk window open until you finish.

## 4. If macOS cannot verify the app

This build uses an ad hoc signature and lacks Developer ID signing and Apple notarization. If the welcome screen appears, go to step 5. **Stop** if macOS reports damage, tampering or detected malware, or if you cannot verify the source. Keep Gatekeeper enabled.

If macOS says it cannot verify BearCore, click **Done**. Return to the disk window and double-click **Security**. It opens Privacy & Security. You can also reach this pane through Apple menu → System Settings.

Scroll to **Security**. If you trust the source and verified the disk image, find the message about BearCore, select **Open Anyway** or **Open** and follow the prompts. Only you can approve this exception.

This button may be available for about an hour. If more time has passed, try opening the installed copy again. On a managed Mac, contact your administrator if the option is missing. [Apple guidance](https://support.apple.com/en-us/102445)

## 5. Complete first launch

No activation key, account or payment is required. If you previously accepted the terms, the welcome screen may not appear. Once the app is running, eject the BearCore disk in Finder using ⏏.

The welcome screen opens in English. Choose **Русский** to read the terms in Russian. Select **Accept and launch** only if you agree. **Quit** exits without starting monitoring. Notifications are optional. Launch at login is off by default.

Look in the **menu bar** at the top of your screen. BearCore has no Dock icon. C indicates CPU usage, P estimates memory pressure and T shows CPU temperature. Give the sensors a moment. A dash means a reading is pending or unavailable.

Click an indicator to see charts. Right-click it for **Menu Bar** settings. Open **General → Language** to switch languages. If the indicators are hidden, open BearCore again in Finder to bring back settings. Windows hide when you switch apps. Monitoring and desktop widgets continue until you choose **Quit**.

## Change an indicator’s appearance

1. Right-click the indicators and select **Configure** next to a reading such as CPU.
2. In **Menu bar style**, choose **Bar**, **Percentage** or **History**. Both the real indicator and its preview to the right of the current reading update immediately. Other indicators keep their own styles.
3. Allow a few readings for a new history chart to fill in. If the sensor is missing, select it in **Menu Bar** first. Temperature offers degrees instead of a percentage. An IP address is always text. Icons and full labels apply to single indicators.

## Update or remove

**Update.** Verify the new DMG first. If you enabled **Launch at login**, turn it off in **General** before moving the app. Quit BearCore, keep a backup of your previous version and replace it in the same folder. Open the new copy, review the terms and restore launch at login if desired.

**Remove.** Disable **Launch at login**, choose **Quit**, then move BearCore.app to the Trash. macOS may retain preferences. Chart history is kept in memory and ends when you quit.
