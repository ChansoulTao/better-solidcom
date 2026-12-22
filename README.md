# Better Solidcom

[中文](#中文) · [English](#english) · [通用工具 / Stable utility](#stable)

<a id="中文"></a>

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

<a id="english"></a>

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
