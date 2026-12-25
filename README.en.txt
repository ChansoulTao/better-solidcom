Better Solidcom 0.9.3 · macOS prerelease

Download the 0.9.3 manager: https://github.com/ChansoulTao/better-solidcom/releases/download/v0.9.3/Better-Solidcom-0.9.3-macOS.dmg
Release notes and DMG SHA-256: https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.9.3

macOS 13+ · Intel / Apple silicon (Rosetta 2) · Ad-hoc signed, not notarized

Getting started

1. Quit earlier copies of Better Solidcom, the standalone Region Switcher, Battery Monitor and any other updaters. Open the DMG, drag Better Solidcom.app to Applications and launch it from there. Confirm 0.9.3 in About Better Solidcom.
2. Connect one powered-on headset directly to the Mac with a USB data cable. Check the model and MCU / RTX versions in Overview, and the hardware revision and role in Details. Connecting a headset or downloading components never starts a firmware write.
3. On first use, the app downloads, verifies and caches vendor components (about 45 MB for Air, about 80 MB each for C1 and C1 Pro on first detection). You don't need a separate vendor updater or standalone Beta70 installer.

Only Region works? Can't find Beta70?

- Only a region tool: Check that you're running the 0.9.3 manager. Its main window has Overview, Firmware, Audio and Region. If these pages appear but a control is disabled, check USB identification and the supported versions below. Do not force an update on an unsupported model or firmware.
- Can't find Beta70: Choose “Air → Prepare Beta70…” in the Mac menu bar. The official update check does not list this unofficial firmware. A missing official package does not confirm that the installed firmware is up to date. Explicitly checking for official Air updates sends the device serial number to the vendor.
- Component download failed: Choose Air → Check / retry components. Version 0.9.3 checks the version before requesting a download URL and retries a temporary lookup failure once. It can reuse a verified base archive if a later step fails.
- Already have the factory ZIP? Choose “Air → Import factory ZIP…”. Only the original Air S4.0.5.00 ZIP matching the checksum below is accepted. Don't repack it or select the DMG or mac.zip. If mac.zip is missing, the app still needs an internet connection. This repository does not distribute vendor firmware or updaters.
  - Factory ZIP (not the DMG) · 537755 bytes · SHA-256: dc51291cdff21e9aa57073f74fb8e946ab69fdd6b6ba7b041155a1e745278ad0

Everyday controls

- Battery & ntfy: C1 Air battery icon, percentage and voltage refresh over USB every 30 seconds. Menu bar monitoring continues when the window closes and pauses during updates. Allow Mac notifications for alerts at 98% and at your low threshold (default 20%, adjustable 1–90%). For optional phone alerts, enable sync in Overview → Battery & ntfy, subscribe to the same private topic on your phone and select Save & test. Testing sends one message to ntfy.sh. Keep the topic private. The previous monitor's topic and toggle can be imported on first use.
- Sidetone and microphone: On supported Air builds, connect to a master and stay in TALK with USB connected, then open Audio. Sidetone controls your own voice in the headset; mic gain changes what teammates hear. On Beta71 Lite (.23/.71), Air Sidetone… lets you adjust or disable sidetone only, not mic gain. The app does not install Beta71 Lite. Lower your volume first. Select Apply and confirm to send a change. Levels are raw steps, not live readings or dB; TALK changes, reconnection or a restart may reset them. Notification previews and preview volume affect the Mac only.
- Firmware: Check for official packages, monitor progress and verify versions after reconnecting. Compatible C1 / C1 Pro headsets can change roles and may need to pair again. Air does not support role changes.
- Region: Read or change the region where supported. Compatible Air units can sync once over USB from a master or reference remote. There is no automatic region switching away from the Mac. Use only regions permitted at your location.

Optional: Install Beta70 Voice on C1 Air

i5805-PU / H000 remotes only. Supported starting MCU / RTX versions are stock V4.0.5.00 / V0.0.2.56 or Beta69 V4.0.5.23 / V0.0.2.69. Target: V4.0.5.23 / V0.0.2.70. Stop if versions are zero, unknown or don't match. Do not install this package on C1, C1 Pro, SE Pro or a master headset.

- Pair two masters separately. Hold both volume buttons for about 1.2 seconds, then release to switch. A spoken A or B identifies the slot. Audio formats are stored by master identity and designed to survive battery swaps. New pairings replace the two slots in turn once full. Only one master is active at a time.
- Pause signals mute and Coin signals unmute. The startup sound may not play on every boot. SE Pro support is experimental: the beep indicates local audio processing, not a ready remote. Two-way audio may take another 3–4 seconds after switching to SE Pro.

Risks: Pairing loss, noise or boot failure are possible. Air → Restore factory firmware… only supports .23/.70 → .00/.56 and does not restore the two extra voice sectors overwritten by Beta70.

1. Remove the headset, charge above 50%, turn off masters and quit other updaters. Keep USB and power stable. Choose “Air → Prepare Beta70…”.
2. Check the current and target versions, then confirm the write and select Write firmware. Do not unplug, power down or force quit during the update.
3. A progress bar at 100% does not confirm completion. Wait for success and a readback of the target versions. Disconnect, restart and test two-way speech and mute at low volume. Don't repeat a flash if the outcome is unclear.

Component preparation and verification are not hardware tests. Flashing, rollback, role changes, audio controls, battery readings and notification delivery have not been verified on hardware with 0.9.3.

----------------------------------------
Better Solidcom 0.5.3 (build 12) · Previous stable version only
Local assembly kit (requires matching vendor updaters): https://github.com/ChansoulTao/better-solidcom/releases/tag/v0.5.3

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
