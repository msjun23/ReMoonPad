<h1 align="center"> GPT ONLY PROJ. </h1>

<p align="center">
  <img src="assets/remoonpad-icon.png" width="96" height="96" alt="ReMoonPad app icon" />
</p>

<p align="center">
  <a href="README.md">한국어</a> · <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<h1 align="center">ReMoonPad</h1>

<p align="center">
  <strong>Turn your Android phone into a wireless trackpad and keyboard for Windows and macOS.</strong><br />
  Connect over Bluetooth with no companion software required on your computer.
</p>

<p align="center">
  <strong><a href="https://github.com/msjun23/ReMoonPad/releases/download/v2.0.0/ReMoonPad-2.0.0.apk">↓ Download Android APK</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/msjun23/ReMoonPad/releases/tag/v2.0.0">v2.0.0 release</a>
</p>

<p align="center">
  Android 9+ · Windows / macOS
</p>

---

## Get connected

1. Install the APK on your Android phone and open ReMoonPad. **If you have a previous test build**, uninstall it before installing this release. This clears the app’s settings.
2. Tap **☰ → 패드 설정 (Pad settings)** in the upper-left corner and choose your computer's operating system. macOS is selected by default.
3. Tap **☰ → 연결 (Connect) → Pair a new computer** and allow nearby-device access and Bluetooth discovery when prompted.
4. In your computer's Bluetooth settings, select your **phone's name**. If a pairing code appears, make sure it matches on both devices. If it doesn't reconnect automatically after pairing, select the computer from the app's **연결 (Connect)** list.

Tap the connection status at the top to reconnect to a recent device.

## Trackpad basics

| Action | Gesture |
| --- | --- |
| Move the pointer | Move one finger across the screen |
| Click · double-click | Tap once · tap twice |
| Drag a window or file | Press and hold with one finger, move, then lift to release |
| Right-click · scroll | Tap with two fingers · move with two fingers |
| Scroll vertically with one finger | Swipe up or down on the scrollbar at the right edge |
| Zoom · switch desktops | Pinch in or out · swipe horizontally with three or four fingers |

**Keyboard:** Tap the **⌨** button in the upper-right corner to show or hide your phone's system keyboard. Use Tab, Esc, arrow keys, and modifier keys in the row above it. Modifier keys apply to the next key. Swipe the key row sideways if some keys are off-screen.

**Display and touch:** In Pad settings, adjust the theme, pointer speed, scroll direction, and vibration, or turn off the scrollbar. Rotate the display from the left menu. Press and hold **🔓** in the upper-right corner to hide the phone’s navigation controls. Press and hold **🔒** to unlock.

## FAQ

<details>
<summary><strong>Bluetooth won't connect, or the connection drops.</strong></summary>

Your Android phone must support the Bluetooth HID Device feature; Android 9+ alone doesn't guarantee support. For first-time pairing, allow the phone to be discoverable and select its name from your computer's Bluetooth settings. If the connection drops after you leave the app, bring ReMoonPad back to the foreground and select your computer under **연결 (Connect)**.

</details>

<details>
<summary><strong>Korean input produces English-layout characters.</strong></summary>

Add a Korean two-set (Dubeolsik) input method on your computer and start with the same Korean/English state on both devices. ReMoonPad forwards language-change events reported by the phone keyboard. Some keyboards switch when you type the first character in the new language. On macOS, use Control–Space between ABC and Korean Dubeolsik. On Windows, use the Korean 101-key Type 1 layout with right Alt for language switching.

</details>

<details>
<summary><strong>Pinch zoom or desktop switching doesn't work.</strong></summary>

These gestures send keyboard shortcuts to the computer. Check the operating system selected in app settings and confirm that the current app or operating system supports the shortcut.

</details>
