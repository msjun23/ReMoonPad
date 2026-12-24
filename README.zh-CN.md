<h1 align="center"> GPT ONLY PROJ. </h1>

<p align="center">
  <img src="assets/remoonpad-icon.png" width="96" height="96" alt="ReMoonPad 应用图标" />
</p>

<p align="center">
  <a href="README.md">한국어</a> · <a href="README.en.md">English</a> · <strong>简体中文</strong>
</p>

<h1 align="center">ReMoonPad · 리문 패드</h1>

<p align="center">
  <strong>将 Android 手机变成适用于 Windows 和 macOS 的无线触控板与键盘。</strong><br />
  通过蓝牙连接，电脑无需安装配套软件。
</p>

<p align="center">
  <strong><a href="https://github.com/msjun23/ReMoonPad/releases/download/v1.10.0/ReMoonPad-1.10.0-debug.apk">↓ 下载 Android APK</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/msjun23/ReMoonPad/releases/tag/v1.10.0">v1.10.0 版本说明</a>
</p>

<p align="center">
  Android 9 及以上 · Windows / macOS · 测试版
</p>

---

## 连接设备

1. 在 Android 手机上安装 APK 并打开 ReMoonPad。上方提供的是**调试签名测试版**。
2. 点击右上角的 **☰ → 设置**，选择电脑的操作系统。默认选择 macOS。
3. 点击 **☰ → 连接电脑 → 配对新电脑**，并按提示允许附近设备访问和蓝牙发现。
4. 在电脑的蓝牙设置中选择**手机名称**。如果出现配对码，请确认两台设备显示的代码一致。配对后若未自动重连，请在应用的**连接电脑**列表中选择电脑。

## 触控板操作

| 操作 | 手势 |
| --- | --- |
| 移动指针 | 用一根手指在屏幕上移动 |
| 单击 · 双击 | 点按一次 · 连续点按两次 |
| 拖动窗口或文件 | 用一根手指按住并移动，到目标位置后抬起 |
| 右键 · 滚动 | 两指点按 · 两指移动 |
| 缩放 · 切换桌面 | 双指张开或捏合 · 三指或四指横向滑动 |

**键盘：** 点击右上角的 **⌨** 按钮即可显示或隐藏手机系统键盘。键盘上方的按键栏提供 Tab、Esc、方向键和修饰键。修饰键作用于下一个按键。如果部分按键未显示，请左右滑动按键栏。

**屏幕与触控：** 可从菜单旋转屏幕；也可在设置中更改主题、指针速度、滚动方向和震动反馈。若要隐藏手机的导航控件，请长按菜单中的**手势锁定**。要解除锁定，请长按右上角的**锁定**按钮。

## 常见问题

<details>
<summary><strong>蓝牙无法连接，或使用中断开。</strong></summary>

手机必须支持 Bluetooth HID Device 功能；仅满足 Android 9 及以上并不代表一定支持。首次配对时，请允许手机被发现，然后在电脑的蓝牙设置中选择手机名称。离开应用后如果连接断开，请重新打开 ReMoonPad，并在**连接电脑**列表中选择电脑。

</details>

<details>
<summary><strong>输入韩文时显示英文键位字符。</strong></summary>

请在电脑上添加韩文二套（Dubeolsik）输入法，并先将手机和电脑的韩文/英文状态调成一致。ReMoonPad 会转发手机键盘报告的语言切换事件。有些键盘会在输入新语言的第一个字符时才切换。macOS 可使用 Control–Space 在 ABC 与韩文二套之间切换。Windows 请使用韩文 101 键 Type 1 布局，并将右 Alt 键设为语言切换键。

</details>

<details>
<summary><strong>双指缩放或桌面切换不起作用。</strong></summary>

这些手势会向电脑发送键盘快捷键。请检查应用设置中选择的操作系统，并确认当前应用或操作系统支持对应快捷键。

</details>
