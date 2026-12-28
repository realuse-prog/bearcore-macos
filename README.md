# BearCore — macOS menu bar system monitor

[Русский](README.ru.md)　 •　 Free　 •　 Apple Silicon　 •　 macOS 13+　 •　 English and Russian

![BearCore illustration showing CPU usage, memory pressure and CPU temperature](images/cover-en.svg)

**[Download BearCore 1.4.4 for Mac ↓](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.zip)**　 [All releases](https://github.com/realuse-prog/bearcore-macos/releases)　 [License](License.txt)　 [Privacy](Privacy.txt)

> Open this page in Safari or another browser and download the ZIP directly from GitHub. macOS may block a copy saved through Telegram.
>
> **First launch** · [Installation guide](INSTALL.md). This build has an ad hoc signature and lacks Developer ID signing and Apple notarization. If macOS cannot verify the developer, check the ZIP and review your options below. Keep system protections enabled.

Exporting a video or compiling a project? Click the menu bar to see per-core CPU usage, memory pressure and CPU temperature. Pin a chart to your desktop to watch the load change while you work.

## Install on your Mac

1. Under **Releases → Assets**, get **BearCore-1.4.4.zip** and its [checksum](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.sha256). The **Source code** archives contain no app. [Verify the ZIP](INSTALL.md) before opening it.
2. Unzip the file, move **BearCore.app** to your personal Applications folder (`~/Applications`) and open it there.
3. If macOS cannot verify the developer, first check that you trust the source and the file is unchanged. After the launch attempt, open **System Settings → Privacy & Security**, find BearCore and choose **Open Anyway** if available. Stop if macOS reports damage or malware. [Apple’s guide](https://support.apple.com/en-us/102445)
4. Review the terms and select **Accept and launch** if you agree. Notifications are optional. Launch at login is off by default.

**Where is the app?** Look for C, P and T in the menu bar at the top of your screen. There is no Dock icon. Right-click to select and reorder up to three readings in **Menu Bar**. Change languages in **General → Language**. [Update or remove BearCore](INSTALL.md)

## A closer look

Compare the dashboard in light and dark mode. Select a screenshot to see it at full size.

<p align="center">
  <a href="images/en-light.png"><img src="images/en-light.png" width="48%" alt="CPU, memory pressure and temperature readings in light mode"></a>
  <a href="images/en-dark.png"><img src="images/en-dark.png" width="48%" alt="The same dashboard in dark mode"></a>
</p>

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

Save the [checksum](https://github.com/realuse-prog/bearcore-macos/releases/download/v1.4.4/BearCore-1.4.4.sha256) beside the ZIP. In Terminal, run `shasum -a 256 -c BearCore-1.4.4.sha256` in that folder. Expect `BearCore-1.4.4.zip: OK`.

## Feedback and support

Readings stay on your Mac. [Report an issue publicly](https://github.com/realuse-prog/bearcore-macos/issues/new/choose) or email the project from General → About BearCore. Include your chip model, macOS version and steps to reproduce. Remove IP addresses, device names and personal details from screenshots.

All features are free for personal and work use. [Support BearCore on CloudTips](https://pay.cloudtips.ru/p/3b9d553e) if you like. Contributions are optional and provide no extra features or services.

You may share the complete, unchanged ZIP free of charge. The application source code is private. [Third-party notices](ThirdPartyNotices.txt)
