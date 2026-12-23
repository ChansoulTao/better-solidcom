0.8.0 Full Manager · macOS prerelease

Download the 0.8.0 DMG directly (4.84 MB): https://github.com/ChansoulTao/better-solidcom/releases/download/v0.8.0/Better-Solidcom-0.8.0-macOS.dmg · Release notes and SHA-256: https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.8.0

For Solidcom C1, C1 Pro and C1 Air. One DMG is enough. You don’t need a separate vendor updater or the standalone Beta70 installer. Connecting a headset does not start a firmware write.

Features

0.8.0 is the Mac manager. Beta70 is optional firmware for the Air headset. You can inspect a headset, adjust audio on supported builds and check for official updates without installing Beta70.

- Overview — Identify a headset over USB, select among connected devices and inspect the model, role, hardware revision, MCU / RTX versions and diagnostics.
- Firmware — Check for official updates, monitor progress and verify versions after reconnection. Change roles on compatible C1 / C1 Pro headsets. Eligible Air remotes also offer Beta70 and stock restore.
- Audio — On supported Air builds, adjust what others hear (microphone gain) separately from what you hear of yourself (sidetone), or turn sidetone off. Sound previews and preview volume affect the Mac only.
- Region — Read or set the region where supported. Sync a compatible Air once over USB from a master or reference remote. The app checks the result when readback is available. Use only regions permitted at your location.

Optional firmware: Air Beta70 Voice

- Two saved masters, one active at a time. Air learns the audio format for each master during pairing. Records are designed to survive battery changes. Once both slots are full, new pairings replace them in turn. Hold both volume buttons for about 1.2 seconds and release to switch. A spoken A or B identifies the slot.
- Experimental SE Pro support. Air selects the stored audio format for the paired master. The beep waits for local transmit and receive processing, not confirmation from the other headset. Two-way audio on SE Pro may take another 3–4 seconds.
- Sound cues. Pause signals mute and Coin signals unmute. A retro game-style startup sound may not play on every boot.

Getting started

1. Launch the app. Open the DMG and run Better Solidcom. First launch downloads Air components (~45 MB). C1 and C1 Pro components download when each model is first detected (~80 MB each). The app verifies and caches the files.
2. Connect one powered headset directly to your Mac with a USB data cable. Check the model, role and MCU / RTX versions in Overview. Use the language selector at the top to switch to English.
3. Choose a task in Firmware. Check for official updates, change roles on supported C1 / C1 Pro models, or install Beta70 or restore stock firmware on eligible Air remotes. Checking for official Air updates sends the device serial number to the vendor.
4. Adjust Audio or Region. On supported Air builds, connect to a master and enter TALK to adjust microphone gain and sidetone. Sound previews play only on your Mac. Region options vary by model and include reading, changing or syncing once over USB. There is no automatic region switching away from the Mac.

Before writing, remove the headset, charge above 50%, quit other updaters and turn off other masters. Confirm the target versions. Keep power and USB connected until the app reads back those versions. See the Beta70 compatibility and rollback limits below before installing it.

Requires macOS 13+ and Rosetta 2 on Apple silicon. Not notarized by Apple. Version 0.8.0 passed offline tests and online assembly checks. Hardware flashing, role changes and rollback have not been tested with this version.

----------------------------------------
C1 Air · Beta70 Voice (unofficial prerelease)

Download Beta70 one-click installer · macOS DMG, 4.2 MB: https://github.com/ChansoulTao/better-solidcom/releases/download/air-beta70/Better-Solidcom-Air-Beta70-macOS-Online.dmg · Release notes and checksum: https://github.com/ChansoulTao/better-solidcom/releases/tag/air-beta70

C1 Air remote i5805-PU / H000 only. Supported starting MCU/RTX versions: stock .00/.56 or Beta69 .23/.69. Target: V4.0.5.23 / V0.0.2.70. Stop if versions are zero or do not match. Do not install on a master headset or any other model.

- Two saved masters: Pair each separately. Hold both volume buttons for about 1.2 seconds, then release to switch. Only one master is active at a time.
- Audio cues: Spoken A/B labels when switching, Pause for mute and Coin for unmute.
- Experimental SE Pro support: Switch between C1 and SE Pro. Two-way audio may take another 3–4 seconds after the SE Pro beep. No automatic region switching.

One-click installation

1. Open the DMG and launch the app. It downloads and verifies about 45 MB of vendor components on first launch. No separate updater needed. Retry from the Air menu if necessary. Requires macOS 13+ and Rosetta 2 on Apple silicon. The app is not notarized.
2. Turn off masters and quit other updaters. Remove the headset, charge above 50%, power it on and connect just one Air directly via USB. Check both versions, click the write button and confirm Write firmware.
3. Keep power and USB connected until the app reports success and reads back the target versions. Disconnect, restart and test two-way audio and mute at low volume. Do not repeat the flash if the result is unclear.

> Risk: Online assembly was tested, but flashing and rollback with this DMG were not hardware-tested. Pairing loss, noise or boot failure are possible. Stock restore from the Air menu does not restore the two additional voice sectors.

----------------------------------------
Better Solidcom 0.5.3 (build 12)

Air checks the official Mac and Windows downloads separately. After a completed check with no available update, the app shows “Firmware is up to date.” A check that could not finish is reported separately.
Firmware updates and version verification for Solidcom C1, C1 Pro and C1 Air.

Getting started
Move Better Solidcom.app to Applications. It requires macOS 13 or later. On Apple silicon, Rosetta is needed to run the included Intel update engines. This is an unofficial utility with a local signature and no Apple notarization.

Choose 中文 or English at the top of the window. Chinese is the default. The interface switches immediately, and the app remembers your choice. Diagnostic codes and raw logs may remain in their original language.

Updating firmware
Close other updaters and battery monitors. Switch on your headset and connect it by USB. If several are connected, select the headset you want; operate on one at a time. The app checks official sources for a package matching the model, hardware and role. It compares actual MCU and RTX versions, offers no automatic downgrade, and starts writing only after you click to upgrade. If an official source cannot be checked, the app limits its version claim to the sources it could verify.

Keep the headset powered and plugged in while writing. After the official engine finishes, the app waits for the headset to reconnect and compares fresh MCU and RTX readings with the target versions. A progress bar at 100% does not by itself confirm the update.

If C1 or C1 Pro reports an all-zero RTX version after reconnecting, the app makes up to four additional read-only attempts. If RTX still reports zero, wait for the power-cycle prompt. Turn the headset off, unplug USB, remove the battery and wait 30 seconds. Reinstall the battery, turn the headset on and wait another 30 seconds. Reconnect the same headset to the original USB port. Keep the app open. It reads the versions against the original target without starting another flash. Without a unique USB serial number, a match confirms the versions of the headset currently on that port; it cannot tell if you swapped headsets.

Changing the headset role
In Details, choose the target role and confirm a C1 or C1 Pro Main/Remote conversion. It writes matched MCU and RTX firmware through the official engine. Keep the headset powered and connected while writing. The app checks the model, role and both versions after reconnecting. You may need to pair the headset again. C1 Air role conversion is unavailable.

Test scope and diagnostics
The interface includes a language selector. This release has no new physical headset flash or RF test results. Automated checks and earlier simulated bridge tests do not establish pairing or radio performance. A previous C1 H002 role conversion was followed by an identity and version readback; other directions, hardware variants and C1 Pro conversions have not been validated on hardware.

Firmware cache and private logs are stored in ~/Library/Application Support/Better Solidcom/. Open Details to find the session diagnostics. Check raw logs for device information before sharing them.
