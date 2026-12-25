# Better Solidcom 0.9.3 · macOS 预发布 / Prerelease

**[下载 0.9.3 管理版 DMG / Download the 0.9.3 manager](https://github.com/ChansoulTao/better-solidcom/releases/download/v0.9.3/Better-Solidcom-0.9.3-macOS.dmg)** · [发布说明与 DMG SHA-256 / Release notes and DMG SHA-256](https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.9.3)

Solidcom C1 · C1 Pro · C1 Air | macOS 13+ · Intel / Apple silicon (Rosetta 2) · 本地临时签名，未经 Apple 公证 / Ad-hoc signed, not notarized

**[C1 Air 拉不到 Beta70？ / Can't download Beta70?](https://github.com/ChansoulTao/better-solidcom/issues/1)**

请用 0.9.3 的 **Air → 准备 Beta70…**，不要用「检查官方更新」或旧独立升级器。

Use **Air → Prepare Beta70…** in 0.9.3, not the official update check or the old standalone installer.

[中文](#zh) · [English](#english) · [Beta70](#beta70) · [0.5.3 稳定版 / Stable](#stable)

<a id="zh"></a>

## 中文 · 下载后怎么用

1. 退出旧版 Better Solidcom、独立地区工具、Battery Monitor 和其他升级器。将 DMG 中的 **Better Solidcom.app** 拖到「应用程序」，从那里打开。请在「关于 Better Solidcom」核对 **0.9.3**。
2. 只接一只已开机的耳机，用 USB 数据线直连 Mac。在「设备概览」核对型号和 MCU / RTX 版本，在详情里核对硬件和角色。连接或下载组件不会自动刷机。
3. 首次联网时，软件从厂商下载并校验组件（Air 约 45 MB；首次识别 C1、C1 Pro 时各约 80 MB），之后使用缓存。无需另装原厂升级器或 Beta70 独立版。

### 只能改地区？找不到 Beta70？

- **只有地区工具：** 确认打开的是 0.9.3 管理版。主窗口应有「设备概览」「固件管理」「音频设置」「地区设置」。若有这些页面但按钮不可用，先核对 USB 识别结果和下方支持范围。机型或版本不匹配时不要强行升级。
- **找不到 Beta70：** 在 Mac 顶部菜单选 **Air → 准备 Beta70…**。「检查官方更新」只查官方固件，不会列出这个非官方版本。即使官方查询没有返回适配包，也不能据此认定已是最新版本。主动查 Air 官方更新时会向厂商发送设备序列号。
- **组件下载失败：** 选 **Air → 重试下载组件**。0.9.3 先查询版本，再请求下载地址；遇到临时查询失败会重试一次。若基础包已通过校验，后续步骤失败时可以复用它。
- **已有原厂 ZIP：** 选 **Air → 导入原厂 ZIP…**。只接受下方校验值匹配的 Air S4.0.5.00 原始压缩包。请勿解压重打包，也不要选择 DMG 或 mac.zip。若缺少 mac.zip，仍需联网下载。仓库不提供原厂固件或升级器。
  - 原厂 ZIP（非 DMG）· 537755 字节 · SHA-256：`dc51291cdff21e9aa57073f74fb8e946ab69fdd6b6ba7b041155a1e745278ad0`

### 日常功能

- **电量与 ntfy：** C1 Air 通过 USB 每 30 秒刷新电量图标、百分比和电压。关闭主窗口后仍可在菜单栏查看；升级期间暂停。允许 Mac 通知后，电量达到 98% 或降到低电量阈值（默认 20%，可调 1–90%）时提醒。手机推送可选：在「设备概览 → 电量与 ntfy 设置」启用同步，在手机订阅同一私人主题，点「保存并测试」。测试会向 ntfy.sh 发送一次消息，请勿公开主题名。支持首次导入旧监控工具的主题和开关。
- **返听与麦克风：** 支持的 Air 先连接主机，保持 TALK 和 USB 连接，再打开「音频设置」。返听（Side Tone）调自己听见的声音，麦克风增益调队友听见的声音。Beta71 Lite（.23/.71）在「Air 返听音量…」里只能调节或关闭返听，不能调麦克风；此版本不提供 Beta71 Lite 安装包。请先调低音量，点「应用」并确认才会发送。数值是档位，不是实时读数或 dB；切换 TALK、重连或重启后可能重置。提示音试听及试听音量只作用于 Mac。
- **固件管理：** 检查官方包、查看写入进度、重连后核对版本。兼容的 C1 / C1 Pro 可转换主从角色，之后可能需要重新配对。Air 不支持主从转换。
- **地区设置：** 按机型读取或设置地区。支持的 Air 可通过 USB 从主机或参考从机同步一次，不会脱机自动跟随。请只使用当地允许的地区。

<a id="beta70"></a>

### 可选：给 C1 Air 安装 Beta70 Voice

**仅适用于 i5805-PU / H000 从耳机。** 当前 MCU / RTX 必须为原厂 V4.0.5.00 / V0.0.2.56 或 Beta69 V4.0.5.23 / V0.0.2.69，目标为 **V4.0.5.23 / V0.0.2.70**。版本全零、身份不明或不匹配时请停止。不要给 C1、C1 Pro、SE Pro 或任何主机刷此包。

- 分别配对两台主机，按住音量＋和−约 1.2 秒再松开即可切换，真人语音报读 A/B。设计为按主机身份记住音频格式，换电池后保留；两槽已满时新配对轮流替换旧登记。一次只能与一台主机通话。
- 静音为 Pause，解除静音为 Coin。部分启动场景可能听不到开机音。SE Pro 兼容仍属实验性：提示音代表本地收发音频开始处理，切到 SE Pro 后可能还要等 3–4 秒才能双向通话。

**风险：** 可能丢配对、出现杂音或无法启动。仅 .23/.70 可通过「Air → 恢复原厂固件…」回到 .00/.56，且不会还原额外覆写的两个语音扇区。

1. 摘下耳机，电量过半，关闭主机和其他升级器，确保供电及 USB 稳定。选「Air → 准备 Beta70…」。
2. 核对当前与目标版本后，点「确认写入…」，再选「开始写入」。期间不要拔线、断电或强制退出。
3. 进度 100% 不等于完成。等软件报告成功并读回目标版本，再拔线、重启，低音量测试双向通话及静音。结果不明时不要重复刷写。

0.9.3 的组件准备和校验不等于实机验收。本版未实机验证刷写、恢复、主从转换、音频设置、电量或推送。

<a id="english"></a>

## English · Getting started

1. Quit earlier copies of Better Solidcom, the standalone Region Switcher, Battery Monitor and any other updaters. Open the DMG, drag **Better Solidcom.app** to Applications and launch it from there. Confirm **0.9.3** in About Better Solidcom.
2. Connect one powered-on headset directly to the Mac with a USB data cable. Check the model and MCU / RTX versions in Overview, and the hardware revision and role in Details. Connecting a headset or downloading components never starts a firmware write.
3. On first use, the app downloads, verifies and caches vendor components (about 45 MB for Air, about 80 MB each for C1 and C1 Pro on first detection). You don't need a separate vendor updater or standalone Beta70 installer.

### Only Region works? Can't find Beta70?

- **Only a region tool:** Check that you're running the 0.9.3 manager. Its main window has Overview, Firmware, Audio and Region. If these pages appear but a control is disabled, check USB identification and the supported versions below. Do not force an update on an unsupported model or firmware.
- **Can't find Beta70:** Choose **Air → Prepare Beta70…** in the Mac menu bar. The official update check does not list this unofficial firmware. A missing official package does not confirm that the installed firmware is up to date. Explicitly checking for official Air updates sends the device serial number to the vendor.
- **Component download failed:** Choose **Air → Check / retry components**. Version 0.9.3 checks the version before requesting a download URL and retries a temporary lookup failure once. It can reuse a verified base archive if a later step fails.
- **Already have the factory ZIP?** Choose **Air → Import factory ZIP…** in the menu bar. Only the original Air S4.0.5.00 ZIP matching the checksum below is accepted. Don't repack it or select the DMG or mac.zip. If mac.zip is missing, the app still needs an internet connection. This repository does not distribute vendor firmware or updaters.
  - Factory ZIP (not the DMG) · 537755 bytes · SHA-256: `dc51291cdff21e9aa57073f74fb8e946ab69fdd6b6ba7b041155a1e745278ad0`

### Everyday controls

- **Battery & ntfy:** C1 Air battery icon, percentage and voltage refresh over USB every 30 seconds. Menu bar monitoring continues when the window closes and pauses during updates. Allow Mac notifications for alerts at 98% and at your low threshold (default 20%, adjustable 1–90%). For optional phone alerts, enable sync in Overview → Battery & ntfy, subscribe to the same private topic on your phone and select Save & test. Testing sends one message to ntfy.sh. Keep the topic private. The previous monitor's topic and toggle can be imported on first use.
- **Sidetone and microphone:** On supported Air builds, connect to a master and stay in TALK with USB connected, then open Audio. Sidetone controls your own voice in the headset; mic gain changes what teammates hear. On Beta71 Lite (.23/.71), Air Sidetone… lets you adjust or disable sidetone only, not mic gain. The app does not install Beta71 Lite. Lower your volume first. Select Apply and confirm to send a change. Levels are raw steps, not live readings or dB; TALK changes, reconnection or a restart may reset them. Notification previews and preview volume affect the Mac only.
- **Firmware:** Check for official packages, monitor progress and verify versions after reconnecting. Compatible C1 / C1 Pro headsets can change roles and may need to pair again. Air does not support role changes.
- **Region:** Read or change the region where supported. Compatible Air units can sync once over USB from a master or reference remote. There is no automatic region switching away from the Mac. Use only regions permitted at your location.

### Optional: Install Beta70 Voice on C1 Air

**i5805-PU / H000 remotes only.** Supported starting MCU / RTX versions are stock V4.0.5.00 / V0.0.2.56 or Beta69 V4.0.5.23 / V0.0.2.69. Target: **V4.0.5.23 / V0.0.2.70**. Stop if versions are zero, unknown or don't match. Do not install this package on C1, C1 Pro, SE Pro or a master headset.

- Pair two masters separately. Hold both volume buttons for about 1.2 seconds, then release to switch. A spoken A or B identifies the slot. Audio formats are stored by master identity and designed to survive battery swaps. New pairings replace the two slots in turn once full. Only one master is active at a time.
- Pause signals mute and Coin signals unmute. The startup sound may not play on every boot. SE Pro support is experimental: the beep indicates local audio processing, not a ready remote. Two-way audio may take another 3–4 seconds after switching to SE Pro.

**Risks:** Pairing loss, noise or boot failure are possible. **Air → Restore factory firmware…** only supports .23/.70 → .00/.56 and does not restore the two extra voice sectors overwritten by Beta70.

1. Remove the headset, charge above 50%, turn off masters and quit other updaters. Keep USB and power stable. Choose “Air → Prepare Beta70…”.
2. Check the current and target versions, then confirm the write and select Write firmware. Do not unplug, power down or force quit during the update.
3. A progress bar at 100% does not confirm completion. Wait for success and a readback of the target versions. Disconnect, restart and test two-way speech and mute at low volume. Don't repeat a flash if the outcome is unclear.

Component preparation and verification are not hardware tests. Flashing, rollback, role changes, audio controls, battery readings and notification delivery have not been verified on hardware with 0.9.3.

<a id="stable"></a>

## Better Solidcom 0.5.3 · 稳定版 / Stable

[0.5.3 本机组装包 / Local assembly kit](https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.5.3) · [中文使用说明](使用说明.txt) · [English guide](README.en.txt)

非官方 macOS 工具，支持 C1、C1 Pro 和 C1 Air。提供双语界面、官方固件检查、升级进度、重连版本校验和 C1 / C1 Pro 主从转换。此旧版需要对应的 Hollyland 原厂 macOS 升级器，请按包内 README 组装。如需整合版或 Beta70，请使用本页顶部的 0.9.3。

This earlier unofficial Mac utility supports C1, C1 Pro and C1 Air. It includes a bilingual interface, official firmware checks, progress, version readback after reconnection and C1 / C1 Pro role changes. It requires matching Hollyland macOS updaters. Follow the kit README for assembly. For the integrated manager or Beta70, use 0.9.3 above.
