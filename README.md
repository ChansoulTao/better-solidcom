# Better Solidcom

## Better Solidcom 0.9.1 · macOS 预发布 / Prerelease

**[直接下载 0.9.1 DMG / Download for Mac](https://github.com/ChansoulTao/better-solidcom/releases/download/v0.9.1/Better-Solidcom-0.9.1-macOS.dmg)** · [Release notes / 发布说明](https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.9.1)

macOS 13+ · Intel / Apple Silicon (Rosetta 2) · 未经 Apple 公证 / Not notarized

### 中文 · C1 Air 电量与提醒

- **0.9.1 新增：** 在「设备概览」的 MCU / RTX 版本旁直接查看电池图标、电量百分比和电压。点击「电量与 ntfy 设置」即可配置提醒，不必在 Mac 菜单栏找图标。
- 菜单栏显示电量百分比，点开可看电压。USB 连接时每 30 秒刷新，关闭主窗口后继续监控。
- 电量达到 98% 或降到设定阈值（默认 20%，可调 1–90%）时发送 Mac 通知。可选 ntfy 手机推送，支持测试和首次导入旧版主题及开关。
- 升级时暂停监控，版本核对成功且串口释放后自动恢复。保留原有设备管理、地区、音频和可选 Beta70 功能。

**开始使用：** 退出旧版 Battery Monitor，将 DMG 内的应用拖到「应用程序」，打开并允许通知。用 USB 接入已开机的 Air，点 **设备概览 → 电量与 ntfy 设置**。手机订阅相同的私人主题，点「保存并测试」。无需刷机。

### English · C1 Air battery alerts

- **New in 0.9.1:** Overview now shows the battery icon, percentage and voltage next to the MCU / RTX versions. Select **Battery & ntfy** there to configure alerts without using the Mac menu bar.
- See battery percentage in the menu bar and voltage in its menu. USB readings refresh every 30 seconds, even with the main window closed.
- Get Mac alerts at 98% and at your low threshold (20% by default, adjustable from 1–90%). Optional ntfy alerts include a test button and one-time import of the old monitor’s topic and toggle.
- Monitoring pauses during updates and resumes after successful verification and port release. Device management, region and audio controls, and optional Beta70 remain available.

**Get started:** Quit the old Battery Monitor, drag the app from the DMG to Applications, launch it and allow notifications. Connect a powered-on Air over USB. Open **Overview → Battery & ntfy**. Subscribe to the same private topic on your phone and select **Save & test**. No firmware update required.

**验证 / Validation:** 22 组离线测试通过，尚未实测 USB 电量、推送或刷机。22 offline suites passed. USB battery readings, notification delivery and flashing have not been verified on hardware with this build.

SHA-256: `f5dafe4c8342c5cd65437f3c9ea8af635f28607829a6839809c33cb786cbb589`

---

[中文](#中文) · [English](#english) · [Beta70 独立版 / Standalone](#beta70) · [0.5.3 稳定版 / Stable](#stable)

<a id="中文"></a>

## 0.8.0 旧版下载与管理功能说明

**[直接下载 0.8.0 DMG（4.84 MB）](https://github.com/ChansoulTao/better-solidcom/releases/download/v0.8.0/Better-Solidcom-0.8.0-macOS.dmg)** · [版本说明与 SHA-256](https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.8.0)

支持 Solidcom C1、C1 Pro 和 C1 Air。只需下载一个 DMG，**无需另装原厂升级器或 Beta70 独立版**。连接耳机不会自动刷机。

### 功能介绍

**0.8.0 是 Mac 管理软件，Beta70 是可选的 Air 耳机固件。** 查看设备、调节兼容版本的音量或检查官方更新，都不要求先安装 Beta70。

| 页面 | 能做什么 |
| --- | --- |
| 设备概览 | 通过 USB 识别耳机，查看型号、角色、硬件版本和 MCU / RTX 版本。连接多台时可选择设备，诊断详情单独查看。 |
| 固件管理 | 在线检查官方固件，查看写入进度，重连后核对版本。兼容的 C1 / C1 Pro 可转换主从角色。符合条件的 Air 可单独选择 Beta70 或恢复原厂。 |
| 音频设置 | 对支持的 Air，分别调整「别人听到我的声音」（麦克风增益）和「我听到自己的声音」（返听），也可关闭返听。提示音试听及试听音量只作用于 Mac。 |
| 地区设置 | 按机型读取或设置地区；支持的 Air 可通过 USB 从主机或参考从机同步一次。能回读时会核对设置。请使用当地允许的地区。 |

### 可选固件：Air Beta70 Voice

- **两台主机，轮流切换。** 配对时按主机身份学习音频格式，设计为换电池后仍保留。两个位置都满后，新配对轮流替换旧登记。按住音量＋和−约 1.2 秒再松开，切换时会听到 A 或 B 真人报号。一次只能与一台主机通话。
- **实验性 SE Pro 兼容。** Air 根据已配对主机选择音频格式。切换提示音会等待本地收发音频开始处理，但不代表对方已能通话。切到 SE Pro 后可能还需等 3–4 秒。
- **提示音。** 静音为 Pause，解除静音为 Coin。另有复古游戏风格开机音，部分启动场景可能听不到。

### 使用步骤

1. **打开应用。** 打开 DMG，启动 Better Solidcom。首次联网自动准备 Air 组件（约 45 MB）；首次识别 C1 或 C1 Pro 时按型号下载组件（各约 80 MB）。校验后自动缓存。
2. **连接耳机。** 将一只已开机的耳机用 USB 数据线直连 Mac，在「设备概览」核对型号、角色和 MCU / RTX 版本。窗口顶部可切换中英文。
3. **选择功能。**「固件管理」可检查官方更新、为兼容的 C1 / C1 Pro 转换主从角色，或为符合条件的 Air 安装 Beta70、恢复原厂。检查 Air 官方更新时会向厂商发送设备序列号。
4. **调整音频或地区。** 支持的 Air 连上主机并进入 TALK 后，可在「音频设置」调整麦克风增益和返听。提示音仅在 Mac 试听。「地区设置」按机型支持读取、修改或单次 USB 同步，不支持脱机自动跟随。

**写入前**请摘下耳机，确保电量过半，关闭其他升级软件和其他主机。核对目标版本再确认，保持供电和 USB 连接，直到读回目标版本。安装 Beta70 前请阅读下方的机型和回退限制。

需要 macOS 13 或更高版本；Apple 芯片需 Rosetta 2。应用未经 Apple 公证。0.8.0 已通过离线测试和联网组装验证，尚未实机验证刷写、主从转换或回退。

<a id="english"></a>

## 0.8.0 Previous release and manager guide

**[Download the 0.8.0 DMG directly (4.84 MB)](https://github.com/ChansoulTao/better-solidcom/releases/download/v0.8.0/Better-Solidcom-0.8.0-macOS.dmg)** · [Release notes and SHA-256](https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.8.0)

For Solidcom C1, C1 Pro and C1 Air. **One DMG is enough.** You don’t need a separate vendor updater or the standalone Beta70 installer. Connecting a headset does not start a firmware write.

### Features

**0.8.0 is the Mac manager. Beta70 is optional firmware for the Air headset.** You can inspect a headset, adjust audio on supported builds and check for official updates without installing Beta70.

| Page | What you can do |
| --- | --- |
| Overview | Identify a headset over USB, select among connected devices and inspect the model, role, hardware revision, MCU / RTX versions and diagnostics. |
| Firmware | Check for official updates, monitor progress and verify versions after reconnection. Change roles on compatible C1 / C1 Pro headsets. Eligible Air remotes also offer Beta70 and stock restore. |
| Audio | On supported Air builds, adjust what others hear (microphone gain) separately from what you hear of yourself (sidetone), or turn sidetone off. Sound previews and preview volume affect the Mac only. |
| Region | Read or set the region where supported. Sync a compatible Air once over USB from a master or reference remote. The app checks the result when readback is available. Use only regions permitted at your location. |

### Optional firmware: Air Beta70 Voice

- **Two saved masters, one active at a time.** Air learns the audio format for each master during pairing. Records are designed to survive battery changes. Once both slots are full, new pairings replace them in turn. Hold both volume buttons for about 1.2 seconds and release to switch. A spoken A or B identifies the slot.
- **Experimental SE Pro support.** Air selects the stored audio format for the paired master. The beep waits for local transmit and receive processing, not confirmation from the other headset. Two-way audio on SE Pro may take another 3–4 seconds.
- **Sound cues.** Pause signals mute and Coin signals unmute. A retro game-style startup sound may not play on every boot.

### Getting started

1. **Launch the app.** Open the DMG and run Better Solidcom. First launch downloads Air components (~45 MB). C1 and C1 Pro components download when each model is first detected (~80 MB each). The app verifies and caches the files.
2. **Connect one powered headset** directly to your Mac with a USB data cable. Check the model, role and MCU / RTX versions in **Overview**. Use the language selector at the top to switch to English.
3. **Choose a task in Firmware.** Check for official updates, change roles on supported C1 / C1 Pro models, or install Beta70 or restore stock firmware on eligible Air remotes. Checking for official Air updates sends the device serial number to the vendor.
4. **Adjust Audio or Region.** On supported Air builds, connect to a master and enter TALK to adjust microphone gain and sidetone. Sound previews play only on your Mac. Region options vary by model and include reading, changing or syncing once over USB. There is no automatic region switching away from the Mac.

**Before writing**, remove the headset, charge above 50%, quit other updaters and turn off other masters. Confirm the target versions. Keep power and USB connected until the app reads back those versions. See the Beta70 compatibility and rollback limits below before installing it.

Requires macOS 13+ and Rosetta 2 on Apple silicon. Not notarized by Apple. Version 0.8.0 passed offline tests and online assembly checks. Hardware flashing, role changes and rollback have not been tested with this version.

---

<a id="beta70"></a>

## C1 Air · Beta70 Voice（非官方预发布）

[下载 Beta70 一键升级包 · macOS DMG，4.2 MB](https://github.com/ChansoulTao/better-solidcom/releases/download/air-beta70/Better-Solidcom-Air-Beta70-macOS-Online.dmg) · [版本说明与校验值](https://github.com/ChansoulTao/better-solidcom/releases/tag/air-beta70)

**仅限 C1 Air 从耳机 i5805-PU / H000。** 支持从原厂 MCU/RTX `.00/.56` 或 Beta69 `.23/.69` 升级到 `V4.0.5.23 / V0.0.2.70`。版本为零或不匹配时请停止。C1、C1 Pro 和 SE Pro 主机都不要刷这个包。

- **双主机记忆**：分别配对后，同时按住音量＋和−约 1.2 秒再松开即可切换。一次只能与一台主机通话。
- **声音提示**：切换时真人报读 A/B；静音播放 Pause，解除静音播放 Coin。
- **实验性 SE Pro 兼容**：可在 C1 和 SE Pro 之间切换。切到 SE Pro 后，提示音结束到能通话可能还需 3–4 秒。不会自动切换地区。

### 一键刷机

1. 打开 DMG，运行应用。首次启动自动联网下载并校验约 45 MB 厂商组件，无需另装升级器。下载失败可从 **Air** 菜单重试。需要 macOS 13 或更高版本，Apple 芯片需 Rosetta 2；应用未经 Apple 公证。
2. 关闭主机和其他升级软件。摘下耳机，确认电量过半，开机后用 USB 数据线直连一只 Air。核对当前和目标版本，点击「确认写入」，在弹窗中选择「开始写入」。
3. 保持供电和 USB 连接，等升级成功并读回目标版本，再拔线重启，低音量测试双向通话和静音。若结果不明，不要重复刷写。

> **风险**：这个 DMG 已验证联网组装，尚未实机验证刷写或回退。可能丢失配对、出现杂音或无法启动。Air 菜单中的原厂恢复不会还原额外覆写的两个语音扇区。

## C1 Air · Beta70 Voice (unofficial prerelease)

[Download Beta70 one-click installer · macOS DMG, 4.2 MB](https://github.com/ChansoulTao/better-solidcom/releases/download/air-beta70/Better-Solidcom-Air-Beta70-macOS-Online.dmg) · [Release notes and checksum](https://github.com/ChansoulTao/better-solidcom/releases/tag/air-beta70)

**C1 Air remote i5805-PU / H000 only.** Supported starting MCU/RTX versions: stock `.00/.56` or Beta69 `.23/.69`. Target: `V4.0.5.23 / V0.0.2.70`. Stop if versions are zero or do not match. Do not install on a master headset or any other model.

- **Two saved masters:** Pair each separately. Hold both volume buttons for about 1.2 seconds, then release to switch. Only one master is active at a time.
- **Audio cues:** Spoken A/B labels when switching, Pause for mute and Coin for unmute.
- **Experimental SE Pro support:** Switch between C1 and SE Pro. Two-way audio may take another 3–4 seconds after the SE Pro beep. No automatic region switching.

### One-click installation

1. Open the DMG and launch the app. It downloads and verifies about 45 MB of vendor components on first launch. No separate updater needed. Retry from the **Air** menu if necessary. Requires macOS 13+ and Rosetta 2 on Apple silicon. The app is not notarized.
2. Turn off masters and quit other updaters. Remove the headset, charge above 50%, power it on and connect just one Air directly via USB. Check both versions, click the write button and confirm **Write firmware**.
3. Keep power and USB connected until the app reports success and reads back the target versions. Disconnect, restart and test two-way audio and mute at low volume. Do not repeat the flash if the result is unclear.

> **Risk:** Online assembly was tested, but flashing and rollback with this DMG were not hardware-tested. Pairing loss, noise or boot failure are possible. Stock restore from the Air menu does not restore the two additional voice sectors.

<a id="stable"></a>

## Better Solidcom 0.5.3 · 通用工具稳定版 / Stable utility

Better Solidcom 是一个非官方的 macOS 工具，支持 Solidcom C1、C1 Pro 和 C1 Air。

- 中文 / English 界面，自动记住语言偏好。
- 官方固件查询、写入进度和重连后的 MCU / RTX 版本校验。
- C1 / C1 Pro 主从切换。

从 [Releases](../../releases) 下载本机组装包。组装需要对应版本的 Hollyland 原厂 macOS 升级器；匹配条件和命令见下载包内的 README。这个仓库不托管原厂升级器或固件。

[中文使用说明](使用说明.txt) · [English usage guide](README.en.txt)

### English · Better Solidcom 0.5.3

An unofficial macOS utility for Solidcom C1, C1 Pro, and C1 Air. It offers a bilingual interface, official firmware checks, live update progress, post-reconnect version verification, and C1 / C1 Pro role changes.

Download the local assembly kit from [Releases](../../releases). You need compatible Hollyland macOS updaters on your Mac. The kit README lists the exact input requirements and assembly command. No vendor updater or firmware files are hosted here.
