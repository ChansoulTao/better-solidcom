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
