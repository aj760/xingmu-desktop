<div align="center">

<img src="docs/brand/icon.svg" width="96" alt="星慕桌面图标">

# 星慕桌面（XingMu Desktop）

**让电视重归纯净**

参照 Apple TV 设计的 Android TV 桌面：没有广告，没有推荐流，只有你的 App、壁纸和航拍屏保。适合小米、TCL、创维、索尼等国产电视，也能装在盒子和投影仪上。开机自动进入，待机也不会被清理。

**中文** · [English](README.en.md)

<img alt="Android TV 5.0+" src="https://img.shields.io/badge/Android%20TV-5.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white">
<img alt="版本" src="https://img.shields.io/badge/%E7%89%88%E6%9C%AC-1.13-2997ff?style=flat-square">
<img alt="许可证" src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-555555?style=flat-square">

![星慕桌面首页](site/img/home.jpg)

> **说明**：本仓库只发布安装包的构建产物与文档，不提供源代码。

</div>

## 功能

<p align="center">
  <img src="site/img/focus.jpg" width="49%" alt="第一排的玻璃底板">
  <img src="site/img/grid.jpg" width="49%" alt="往下滚动后的应用网格">
</p>

- **首页**：常用的一排 App 放在屏幕下方的玻璃底板上，往下是全部 App。小米「应用中心」「米家」这类藏起来的系统 App 也在。
- **整理**：长按 OK 键（或按菜单键）可以移动、放进文件夹、隐藏、卸载，或者设成「开机时打开」。固定到主屏幕的 HDMI 可以选接的是 Apple TV、PlayStation、Switch、Xbox、电脑等，换成对应的图标。
- **用手机整理**：扫电视上的二维码，手机上就是和电视一样的图标网格，拖动排序、改名、换图标、放进文件夹或隐藏。
- **图标库**：常用 App 直接用做好的 16:9 磁贴图，一个 App 可以有好几张，每张都写着来源。
- **控制中心**：在第一排按上键到右上角打开，有信号源、网络、设置、音量、亮度和个性化。
- **全屏设置页**：左侧菜单 + 右侧列表，含无线网络、常规设置、传输 APK、观影模式、关于。半透明黑底透出桌面壁纸。
- **网络设置**：查看连接状态、扫描附近 WiFi、在桌面内输入密码连接，无需跳转系统设置。
- **APK 传输**：扫二维码打开手机页面，只接收并安装 APK，界面不显示 IP 地址。
- **观影模式**：一个开关进入勿扰观影状态。
- **屏保**：Apple TV 的 114 段航拍影片，电视支持时播 4K 或 4K 杜比视界，也可以换成照片、时钟或从手机添加的本地视频。
- **壁纸**：必应每日精选、14 张内置壁纸、用手机扫码传的照片和视频，或者航拍。
- **个性化**：每排 4、5 或 6 个 App，单排或双排、时钟大小和位置、App 名称、焦点样式、按键声音，都能改。

<p align="center">
  <img src="site/img/folder.jpg" width="49%" alt="打开的文件夹">
  <img src="site/img/control-center.jpg" width="49%" alt="控制中心">
</p>

<p align="center">
  <img src="site/img/screensaver-aerial.jpg" width="49%" alt="航拍屏保">
  <img src="site/img/screensaver-clock.jpg" width="49%" alt="时钟屏保">
</p>

## 下载

| 安装包 | 用在 |
|---|---|
| [`XingMuDesktop-1.13-standard.apk`](downloads/v1.13/XingMuDesktop-1.13-standard.apk) | Android 5.0 及以上，先装这个 |
| [`XingMuDesktop-1.13-guard.apk`](downloads/v1.13/XingMuDesktop-1.13-guard.apk) | standard 装不上、提示不允许安装桌面类 App 时 |

在线更新站与历史版本：<https://xingmu888.l2.ink>，完整更新日志见 [`notes.json`](notes.json)。

## 安装

不用 root，不动系统应用，随时能还原。电脑和电视连同一个网络。

### 1. 打开电视的 ADB 调试

| 电视 | 怎么打开 |
|---|---|
| **小米 / Redmi** | 设置 → 关于 → 连续按「产品型号」进入开发者模式，再到 设置 → 账号与安全，打开「ADB 调试」和「安装未知来源的应用」 |
| **TCL / 雷鸟** | 设置 → 关于 → 本机信息，快速按遥控器「上下左右」，在底部的「更多」里打开 ADB |
| **海尔 / 模卡** | 按电视机身上的信号源键，再用遥控器按「左左上右」，在工厂菜单里打开「ADB 调试开关」，别动其他选项 |
| **海信 / Vidda** | 设置 → 声音，关闭杜比全景声；在 专业音响设置 → 声音平衡 里快速交替按「确认」「菜单」，左上角出现 M 后按「菜单」进工厂菜单，把「选项」里的 To Fac 从 U 改成 M 后重启，别动其他选项。工厂菜单按错有风险，只改一次 |
| **OPPO（含 S1）** | 设置 → 系统 → 关于本机 → 设备型号，按「上上右右」再按确认；再到 设置 → 系统 → 开发者选项，打开「USB 调试」 |
| **其他 Android TV** | 设置 → 设备偏好设置 → 关于 → 连按「内部版本号」7 次，再在开发者选项里打开「USB 调试」 |

电视的 IP 在「设置 → 网络 → 已连接的网络」里。第一次连接时，有 USB 调试开关的电视会问是否允许调试，选「始终允许」。

**只有无线调试的 Android 11+ 电视，第一次要先配对**（例如索尼 BRAVIA 的 Android 14）。在电视上打开 设置 → 系统 → 开发者选项 → **无线调试** → **使用配对码配对设备**：

```bash
adb pair 192.168.1.20:37115   # 配对码屏幕上的 IP:端口（示例）
# 提示 Enter pairing code 时输入电视上的 6 位配对码
adb connect 192.168.1.20:39201   # 无线调试主页面上的 IP:端口（示例）
```

### 2. 安装

**用 Agent 装（推荐）**：把下面这段发给能在电脑上运行命令的 Agent（WorkBuddy、豆包电脑版、千问电脑版、Trae、Claude Code、Codex 等）：

```text
请帮我把电视桌面「星慕桌面」装到我的电视上，并设为开机进入的桌面。
电视 IP：<电视IP>

请先完整读完安装说明 https://xingmu-launcher-update.pages.dev/agent.md 再动手，
然后在我的电脑上亲自运行命令，不要只把步骤告诉我。需要我在电视上操作时提醒我。
最后把这几条命令的原始输出原样贴给我：
- adb shell "cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME"
- adb shell settings get secure enabled_accessibility_services
- 按主页键后的 adb shell "dumpsys window | grep mCurrentFocus"
```

Agent 说装好后，看它贴出的 `mCurrentFocus` 输出里有没有 `com.xingmu.launcher`。

**手动（已开 ADB）**：下载上面的 APK，然后：

```bash
adb connect 192.168.1.20:5555
adb install -r XingMuDesktop-1.13-standard.apk
adb shell pm grant com.xingmu.launcher android.permission.WRITE_SECURE_SETTINGS
adb shell cmd notification allow_listener com.xingmu.launcher/com.xingmu.launcher.guard.RevivalListener
adb shell appops set com.xingmu.launcher SYSTEM_ALERT_WINDOW allow
adb shell am start -n com.xingmu.launcher/.MainActivity
adb shell cmd package compile -m speed -f com.xingmu.launcher
```

最后一条让桌面更流畅：等桌面显示出来、过 5 秒再运行，要几十秒。

**U 盘（不用电脑）**：下载 APK 拷进 U 盘，用电视的文件管理器打开安装。

装好后按主页键：系统问「使用哪个应用」时选星慕桌面、再选「始终」就设好了。国产电视大多直接回到原桌面、不问，这时从「我的应用」打开星慕桌面，它会弹出「设为主屏幕」，按里面的入口去电视设置里打开桌面守护（无障碍）和通知使用权。

### 还原

设置 → 应用 → 星慕桌面 → 清除默认设置，再按主页键选原来的桌面；或者直接卸载：

```bash
adb uninstall com.xingmu.launcher
```

## 支持的机型

小米 / Redmi、TCL / 雷鸟、海信 / Vidda、创维、索尼、海尔、OPPO 等国产电视与盒子，以及原生 Android TV。不同品牌打开 ADB 的方式见上表。

<p align="center">
  <img src="site/img/menu.jpg" width="49%" alt="长按菜单：移动、隐藏、开机时打开">
  <img src="site/img/folder.jpg" width="49%" alt="应用文件夹">
</p>
> **严正公告**：禁止对本软件进行任何反编译，脱壳，逆向，破解等违规技术行为。禁止对本软件进行任何售卖或租借行为，否则所产生的一切后果由当事人负责！

## 许可

MIT License，详见 [LICENSE](LICENSE)。内置字体遵循 [SIL Open Font License](FONT-LICENSE-OFL.txt)。
