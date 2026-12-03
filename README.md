<div align="center">

<img src="docs/screenshots/cover.png" alt="Tray EQ: a system-wide equalizer in your tray" width="100%">

**A lightweight, free system-wide equalizer for Windows, right in your tray.**<br>
Monitor correction, parametric or graphic EQ, and a Windows 11 acrylic flyout. A free alternative to room-correction software.

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-60cdff?style=flat-square&labelColor=16161d" alt="License: MIT"></a> <img src="https://img.shields.io/badge/cost-free-60cdff?style=flat-square&labelColor=16161d" alt="Free"> <img src="https://img.shields.io/badge/Windhawk-mod-60cdff?style=flat-square&labelColor=16161d" alt="Windhawk mod"> <img src="https://img.shields.io/badge/Windows-11-60cdff?style=flat-square&logo=windows11&logoColor=white&labelColor=16161d" alt="Windows 11"> <img src="https://img.shields.io/badge/audio-WASAPI-60cdff?style=flat-square&labelColor=16161d" alt="WASAPI"> <img src="https://img.shields.io/badge/interface-10%20languages-60cdff?style=flat-square&labelColor=16161d" alt="Interface: 10 languages">

[Install](#install) · [Features](#features) · [Monitor correction files](#monitor-correction-files) · [Notes](#notes)

</div>

## Why Tray EQ

Room and monitor correction usually means heavy software or a paid app. Tray EQ is a small [Windhawk](https://windhawk.net) mod that does the useful part: a system-wide EQ you control from the tray, with a correction curve you can switch on and off.

## Features

- **Tray icon:** left click opens the EQ flyout, right click opens the menu, **middle click turns the EQ on/off**.
- **Manual EQ:** 10-band graphic **or** 8-band parametric (drag nodes, mouse wheel = Q, double click = new node, right click = remove).
- **Monitor correction file** (Equalizer APO / AutoEQ / REW text), toggled independently from the manual EQ, with an *invert curve* switch.
- **Presets** you can save and delete.
- **Windows 11 flyout** with acrylic or Mica backdrop, following the system light/dark theme.
- **Interface in 10 languages**, following the Windows display language or chosen in the mod settings: English, Português (PT/BR), Español, Français, Deutsch, Italiano, Русский, 日本語, 한국어, 中文.

## Install

1. Install [Windhawk](https://windhawk.net).
2. In Windhawk, create a new mod and paste [`tray-eq.wh.cpp`](tray-eq.wh.cpp), then compile and enable it.
3. Restart the audio of your apps (they must open their stream after the mod loads).

## Monitor correction files

Plain text, one filter per line:

```
Preamp: -6 dB
Filter 1: ON PK Fc 100 Hz Gain -3 dB Q 1.41
```

Load the file from the flyout, or set its path in the mod settings.

## Notes

- `audiodg.exe` cannot be injected, so the EQ runs inside each app that plays audio through WASAPI shared mode, before the Windows mixer.
- Exclusive-mode streams are never touched.
- To limit injection, narrow the process list in the mod's *Advanced* tab.

## License

[MIT](LICENSE)
