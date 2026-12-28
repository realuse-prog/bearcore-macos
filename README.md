# BearCore — macOS menu bar system monitor

[Русский](README.ru.md)　 •　 Free　 •　 Apple Silicon　 •　 macOS 13+　 •　 English and Russian

![BearCore illustration showing CPU usage, memory pressure and CPU temperature](images/cover-en.svg)

**[Download BearCore 1.4.4 for Mac ↓](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg)** · DMG, 1.38 MB · [Installation guide](INSTALL.md) · [SHA-256](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg.sha256)

[![Installation guide — how to open BearCore on macOS. See all the steps](images/guide-en.png)](INSTALL.md)

> Use **Download BearCore** below the cover. **Code → Download ZIP** contains only the repository materials.
>
> **First launch** · [Step-by-step guide with screenshots](INSTALL.md). This build has an ad hoc signature and lacks Developer ID signing and Apple notarization. If macOS cannot verify the developer, verify the DMG and follow the illustrated guide. Keep system protections enabled.

Keep an eye on your Mac while exporting a video or compiling a project. Pin any chart to your desktop to track changes as you work.

## In the macOS menu bar

<p align="center">
  <img src="images/menu-bar.png" width="100" alt="The three C, P and T indicators in the Mac menu bar">
</p>

**C** — CPU usage · **P** — memory pressure · **T** — CPU temperature

Click the bars to open live charts. The right side shows per-core load, memory usage and component temperatures. This screenshot shows the Russian interface. English examples are below.

<p align="center">
  <a href="images/menu-open.png"><img src="images/menu-open.png" width="500" alt="BearCore on a Mac with the C, P and T bars above the open dashboard, three live charts and detailed readings."></a>
</p>

<details>
<summary>Compare light and dark modes in English</summary>

<p align="center">
  <a href="images/en-light.png"><img src="images/en-light.png" width="48%" alt="CPU, memory pressure and temperature readings in light mode"></a>
  <a href="images/en-dark.png"><img src="images/en-dark.png" width="48%" alt="The same dashboard in dark mode"></a>
</p>

</details>

## Install on your Mac

1. Download and [verify the disk image](INSTALL.md). Double-click **BearCore-1.4.4.dmg** in Finder.
2. Drag **BearCore.app** onto **Applications**. Wait for the copy to finish, press **Shift + Command + A** in Finder and launch BearCore from Applications.
3. If macOS cannot verify the developer, click **Done** and double-click **Security** in the disk window. If you trust the source and verified the download, find BearCore under **Security** and choose **Open Anyway** if offered. Check the name again before confirming. Stop if macOS reports damage or malware. [Apple guidance](https://support.apple.com/en-us/102445)
4. Review the terms and select **Accept and launch** if you agree. Notifications are optional. Launch at login is off by default.

**Where is the app?** BearCore lives in the menu bar. There is no Dock icon. Right-click to select and reorder up to three readings in **Menu Bar**. Change languages in **General → Language**. [Update or remove BearCore](INSTALL.md)

## Choose and reorder indicators

Choose **Configure → Menu bar style** next to CPU. Mix bars, numbers and history charts in the same menu bar. Each change appears immediately. Use the arrows or drag a row to reorder. After the initial samples, Energy Saver refreshes readings at most once every five seconds.

<p align="center">
  <a href="images/en-menu-light.png"><img src="images/en-menu-light.png" width="48%" alt="Choose and reorder indicators, light mode"></a>
  <a href="images/en-menu-dark.png"><img src="images/en-menu-dark.png" width="48%" alt="CPU percentage setting with a live menu bar preview in dark mode"></a>
</p>

## Desktop widgets

Keep CPU usage, memory pressure and CPU temperature on your desktop. Give a busy chart more space and keep the others compact.

<p align="center">
  <a href="images/en-widgets-light.png"><img src="images/en-widgets-light.png" width="48%" alt="CPU, memory pressure and temperature widgets in light mode"></a>
  <a href="images/en-widgets-dark.png"><img src="images/en-widgets-dark.png" width="48%" alt="Three desktop widgets in dark mode"></a>
</p>

Click a menu bar indicator and choose **+ Add desktop widget** next to a chart. Drag the widget to move it. Drag the lower-right corner to resize it, or right-click to choose a preset size. Click × to remove it.

## Available readings

Track CPU and GPU load, RAM use, memory pressure, temperatures, network traffic, disk space and Bluetooth battery levels. Sensor availability depends on the Mac and macOS version. Readings are estimates. Alerts may be delayed or missed. BearCore cannot prevent overheating or data loss.

## Verify the download

Save the [checksum](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.dmg.sha256) alongside the disk image. In that folder run `shasum -a 256 -c BearCore-1.4.4.dmg.sha256`. Expect `BearCore-1.4.4.dmg: OK`. Stop if it does not match.

## Feedback and support

Readings stay on your Mac. [Report an issue publicly](https://github.com/realuse-prog/bearcore-macos/issues/new/choose) or email the project from General → About BearCore. Include your chip model, macOS version and steps to reproduce. Remove IP addresses, device names and personal details from screenshots.

All features are free for personal and work use. [Support BearCore on CloudTips](https://pay.cloudtips.ru/p/3b9d553e) if you like. Contributions are optional and provide no extra features or services.

You may share the complete, unchanged disk image free of charge. The application source code is private. [Third-party notices](ThirdPartyNotices.txt)

[License](License.txt) · [Privacy](Privacy.txt) · [All releases](https://github.com/realuse-prog/bearcore-macos/releases)
