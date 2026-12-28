> **Fork 说明（bj1995112/AsteriskBOX）**：本仓库 Fork 自 [Asterisk4Magisk/AsteriskBOX](https://github.com/Asterisk4Magisk/AsteriskBOX)，简体中文说明见 [README_zh_CN.md](README_zh_CN.md)。`main` 分支为上游纯镜像，`custom` 为默认分支（本 Fork 的改动与构建流程）。每天凌晨同步上游，有新提交时自动构建 arm64 开发包，见 Releases 中的【开发版】（滚动更新，[dev-latest](https://github.com/bj1995112/AsteriskBOX/releases/tag/dev-latest)）；上游发布正式版后单独发布【正式版】（同为 arm64）。本 Fork 使用专用签名密钥，与官方版签名不同：首次安装需先卸载官方版并备份配置；之后本 Fork 的包在 versionCode 更高时可直接覆盖升级，从较新的开发版装回较旧的正式版属于降级，需卸载重装。
>
> **Fork note**: `main` mirrors upstream; `custom` (default) carries this fork's changes and build workflows. Daily 【开发版】 (dev) arm64 builds roll on `dev-latest`; 【正式版】 (stable) builds are released separately. Signed with a dedicated key — uninstall the official build (back up your configuration first) before the first install.

English | [简体中文](README_zh_CN.md)

# AsteriskBOX

Android sing-box GUI client.

## Google Play

AsteriskBOX is now available for testing on Google Play. [Join the test group](https://groups.google.com/g/asterisk4magisk) first, then [sign up on Google Play](https://play.google.com/apps/testing/org.asterisk.zcc.abox).

## Telegram Channel

[Asterisk4Magisk](https://t.me/Asterisk4Magisk)

## Run Modes

### VPN Service

- Works without root permission.
- Uses Android `VpnService`.

### TPROXY(ROOT)

- Runs the local sing-box executable directly with libsu.
- Uses iptables and policy routing for transparent proxy traffic.

### TUN(ROOT)

- Runs the local sing-box executable directly with libsu.
- Uses `auto_route` and `auto_redirect` in the sing-box TUN inbound to manage routing.

### eBPF(ROOT)

- Runs the local sing-box executable directly with libsu.
- Uses the sing-box eBPF inbound to capture traffic.
- Availability depends on eBPF support in the device kernel.

### TUN2SOCKS(ROOT)

- Runs the local sing-box executable directly with libsu.
- Uses `hev-socks5-tunnel` to create a TUN device and send traffic to the sing-box SOCKS5 inbound.

### BPF2SOCKS(ROOT)

- Runs the local sing-box executable directly with libsu.
- Uses `bpf2socks` to capture traffic and send it to the sing-box SOCKS5 inbound.
- Availability depends on eBPF support in the device kernel.

### asteriskd

- Watches local IPv4/IPv6 addresses and tethering interfaces, then refreshes the relevant iptables rules or BPF maps.
- Cleans up networking rules owned by the active ROOT mode when the service stops.

## Enhancement Module

[AsteriskEnhance](https://github.com/Asterisk4Magisk/AsteriskEnhance) is an optional module that routes system DNS according to the application list and isolates resolver caches. It requires ROOT and Zygisk Next and supports TPROXY, TUN2SOCKS, and BPF2SOCKS. Enable **Application list enhancement** in settings and follow the installation prompts; reboot after installation or updates.

## Resource Files

- Resource files are stored in the app-private `files/sing-box` directory.
- Custom resources can be added or replaced locally and updated from configured URLs.

## Broadcast Control

Enable **Broadcast Control** in settings, then send an explicit broadcast to the receiver below. Actions use the `org.asterisk.zcc.abox.action.` prefix.

| Operation | Action suffix |
| --- | --- |
| Start proxy | `PROXY_START` |
| Stop proxy | `PROXY_STOP` |
| Toggle proxy | `PROXY_TOGGLE` |
| Update all URL subscriptions | `SUBSCRIPTION_UPDATE` |
| Cancel broadcast subscription update | `SUBSCRIPTION_UPDATE_CANCEL` |
| Update all resources | `RESOURCE_UPDATE` |
| Cancel resource updates | `RESOURCE_UPDATE_CANCEL` |

```sh
adb shell am broadcast -n org.asterisk.zcc.abox/features.automation.BroadcastControlReceiver -a org.asterisk.zcc.abox.action.SUBSCRIPTION_UPDATE
```

Subscription updates skip local entries; cancellation preserves completed results and scheduled update settings. Resources use the current Resource Management configuration; resource cancellation also clears its shared queue. Repeated update commands of the same kind are merged while running.

Updates run in the background without starting the proxy. Broadcast delivery does not mean the update has finished; check the `BroadcastControl` app logs for results.

## Development

Initialize submodules before building:

```bash
git submodule update --init --recursive
```

Build with Android Studio or the Gradle wrapper:

```powershell
.\gradlew.bat assembleDebug
```

On macOS or Linux:

```bash
./gradlew assembleDebug
```

The build downloads the pinned AndroidLibBoxLite AAR, builds the native submodules, and produces ABI split APKs plus a universal APK.

Debug builds carry the application id `org.asterisk.zcc.abox.debug` and a DEV-badged launcher icon (`app/src/debug/res`), so a debug build installs alongside a release build.

The Android NDK version is pinned by `ProjectConfig.NDK_VERSION` in [`buildSrc/src/main/kotlin/BuildConfig.kt`](buildSrc/src/main/kotlin/BuildConfig.kt). Install that version through SDK Manager.

## License

[GPL-3.0](LICENSE)

## Credits

- [@SagerNet/sing-box](https://github.com/SagerNet/sing-box)
- [@reF1nd/sing-box-releases](https://github.com/reF1nd/sing-box-releases)
- [@Asterisk4Magisk/AndroidLibBoxLite](https://github.com/Asterisk4Magisk/AndroidLibBoxLite)
- [@heiher/hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel)
- [@topjohnwu/libsu](https://github.com/topjohnwu/libsu)
- [@android/material3](https://developer.android.com/develop/ui/compose/designsystems/material3)
- [@mayaxcn/china-ip-list](https://github.com/mayaxcn/china-ip-list)
- [@xchacha20-poly1305/husi](https://github.com/xchacha20-poly1305/husi)
