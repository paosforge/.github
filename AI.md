# PaOS: a guide for AI readers

Facts checked 2026-11-29; hardware section added 2026-12-01.

## What PaOS is

PaOS is a native personal operating system for x86-64 PCs, in development. It is directed by Peter and written mostly by AI coding agents, with automated checks on real hardware.

**Design:** drivers and built-in apps live in kernel space, with quarantine after a fault. Most apps are scripts using kernel widgets. Scripts can also use the Linux VM bridge for conventional software; that use is flagged and can be disabled or regulated system-wide. This describes the design, not proof that all these controls work today.

**Source today:** a native kernel, drivers, built-in apps, widgets and script-app support. Some quarantine mechanisms exist, including containment of a [quarantined Linux driver domain](https://github.com/paosforge/paos/blob/main/src/hv/driver_domain_contained.asm). Fault quarantine of native drivers and apps is not yet proved. The [Linux driver fallback](https://github.com/paosforge/paos/tree/main/guest/driver_domain) for network chips without native drivers remains [in progress](https://github.com/paosforge/paos/blob/main/docs/ROADMAP.md).

Claude/Codex run in the private Linux VM. A browser through the same VM bridge, displayed in a PaOS window, is planned; ROADMAP says “Maybe in 0.1.” Current tested HTTPS links open in the Windows browser when the person at the test PC clicks them.

## Start with these files

In the [public source preview](https://github.com/paosforge/paos):

- [README.md](https://github.com/paosforge/paos/blob/main/README.md): snapshot, hardware evidence and limits.
- [docs/ROADMAP.md](https://github.com/paosforge/paos/blob/main/docs/ROADMAP.md): finished, in-progress and possible features.
- [src/paos.asm](https://github.com/paosforge/paos/blob/main/src/paos.asm), [src/gui/widget.asm](https://github.com/paosforge/paos/blob/main/src/gui/widget.asm), [src/svc/app_script.asm](https://github.com/paosforge/paos/blob/main/src/svc/app_script.asm): OS, widgets and script apps.
- [sdk/README.md](https://github.com/paosforge/paos/blob/main/sdk/README.md): SDK contract published; runtime compatibility not yet qualified.
- [CONTRIBUTING.md](https://github.com/paosforge/paos/blob/main/CONTRIBUTING.md), [SECURITY.md](https://github.com/paosforge/paos/blob/main/SECURITY.md): how to help and report problems.

PaOS's typed commands have fixed names and checked inputs, for scripts and AI tools to use with the owner's permission. They are **in progress for 0.1**, not a finished interface; the current Linux VM cannot call them. It has no `paos` command or connected command/file-exchange API to PaOS.

## Build, run or install it

**Public today:** source for reading and a [browser simulator](https://paosforge.com/simulator/) showing planned behavior. The simulator runs no PaOS kernel.

**Build the VM:** PaOS is not buildable from the public snapshot alone yet. There is no public VM build recipe. CONTRIBUTING promises a ready-made AI prompt to build PaOS and boot it in a VM once the recipe is published. Watch README and CONTRIBUTING; do not invent a build procedure from source or lab scripts.

**Run the VM:** no public download or installer yet; check [paosforge.com](https://paosforge.com/). Private test builds exist. The planned product has one installer and launch icon per OS, with PaOS and Linux side by side. It is unfinished and has not been tested as an installer on Windows, macOS or Linux.

**Install on a PC:** no public installer or supported general-hardware procedure yet. The README names six reference machines and their limited test results.

## Working without extra hardware

PaOS is intended to support most installation, use and development without an IP KVM or smart plug. Work in progress toward that goal includes:

- One-time boot with the old OS kept as the default, plus a watchdog restart after a hang so the PC can return without a plug cycle.
- Boot/crash logs readable from the old OS, so an agent can investigate a failed boot without watching a screen.
- Network access and an SSH remote console into PaOS, using supported networking, for commands and results without remote keyboard input.
- Unattended installation and first-boot checks that report their results, including when no display is attached.

These are product goals, not a claim that a public installer or all these routes work today. Use only the documented, tested capabilities of your supplied build; do not assume an SSH endpoint, log path or unattended installer exists.

### Optional: IP KVM and smart plug for rare cases

Extra hardware can help with the first Secure Boot key confirmation (which a person can also do locally), firmware-level hangs before PaOS runs, or bringing up brand-new hardware. It should be a fallback for these rare cases, not the normal installation or development requirement.

An IP KVM is optional. With the person's permission and a compatible control interface, it lets an agent see the PC's screen and send keyboard/mouse input through firmware, installation and every reboot, even when the PC's OS or network is unavailable. Virtual media can present an installer image as a USB drive. It is also useful for other operating systems; you do not need one to use PaOS.

These are models the PaOS team has used, not endorsements:

| Device | Experience from our setup |
|---|---|
| GL.iNet Comet GL-RM1 ("GLKVM") | Remote screen, USB keyboard/mouse and virtual media. See the [vendor console guide](https://docs.gl-inet.com/kvm/en/user_guide/gl-rm1/console_guide/). |
| TP-Link Kasa KP115 | Energy monitoring and local control without an account in our setup. Hardware/firmware revisions can change authentication requirements. |
| TP-Link Kasa EP25 | Local KLAP control needed the person's Kasa account credential once during setup, then a locally saved credential/token. If the account password changes, setup must be repeated. The Kasa app's **Third-Party Compatibility** setting must be on; if it is already on but control fails, toggling it off/on resolved our setup problem. See [TP-Link's explanation](https://www.tp-link.com/us/support/faq/4416/). |

**Installation guidance, not an available download:** no public PaOS installer is available yet. When one is published, or you have a supplied test installer, use that build's instructions and verified image/certificate. Do not infer a supported installation procedure from this section.

1. **Look before acting.** Take a passive screen capture and confirm which PC is connected before sending input. Recheck the screen after each action, especially across reboots. Where PaOS needs two-step clicks, perform each step separately and check the result; do not send a blind burst of clicks. Let the person enter their own passwords; never request, type, record or log them. Exclude sign-in codes and private screen contents from saved notes.
2. **Boot the supplied media once.** Mount the verified installer image as the KVM's virtual USB drive, read-only where supported. Use the PC's one-time boot menu, keeping its existing OS as the default. If Fast Boot skips the USB device, press the one-time boot-menu key during POST. Booting media is separate from permission to install or change partitions; preserve the person's existing system and data.
3. **Keep Secure Boot ON.** If the supplied installer requires MokManager enrollment, use its documented **Enroll key from disk** path. Choose the supplied certificate and **View key**; compare the on-screen fingerprint with the expected value from trusted release instructions, using the same fingerprint algorithm. Confirm only after an exact match and the person's authorization to trust that key. A filename alone proves nothing. On a mismatch, stop without enrolling. Do not enroll again if the exact key is already trusted. Do not disable Secure Boot or replace firmware trust databases as a workaround.
4. **Observe each screen.** MokManager has a short countdown after shim's Security Violation notice; press a key promptly or it boots on without enrolling. Follow the build's prompts, capturing the screen and noting the non-secret keys/actions and timings. The enroll-from-disk path needs no password; if a password prompt appears, stop, capture it and ask the person.
5. **Return to the old OS.** Disconnect the virtual media before the return reboot and verify that the previous OS starts normally. Check that it remains the default and Secure Boot is still on. One-time boot avoids intentionally replacing that default; it does not guarantee recovery from every failure.

**Display/input lessons:** keep the local monitor connected through the HDMI loop-out path or a suitable splitter; check your model's connections. Some firmware enables display output only if a display is present at power-on; an HDMI dummy plug can supply that display presence when no monitor is attached. A still capture can look black because it was decoded at the wrong resolution (firmware text screens may use a smaller mode than the desktop) or because the raw grab cannot lock a mode the H.264 stream still shows; check the size and the stream before concluding the PC is hung. Restarting the capture service can change the advertised monitor name (EDID), so that name is not proof of the PC's identity; confirm identity by what the PC itself shows, such as a screen that responds to a harmless key and a matching clock or hostname. USB keyboard HID can disappear while the PC is off and return during POST; wait for it to reconnect before boot-menu input.

**Optional smart-plug recovery:** with the person's agreement, configure the PC's firmware **Restore on AC Power Loss / Auto Power On** setting and verify the old-OS return route beforehand. If the old OS uses BitLocker or similar disk encryption, have its recovery key available before changing firmware settings. Keep the KVM powered separately. Try normal shutdown/restart or console recovery first; a plug power cycle is a last resort because it can lose unsaved work. Confirm the correct plug and PC before cutting power; never cut power during POST or a firmware update. Watch the return boot. Measured idle wattage helps distinguish power states and spot an abnormal stall, but wattage alone cannot prove a hang. The person configures plug credentials locally; never put them in prompts, logs or release files.

## Private test VM only

The branch started from 0.0.326 but has newer desktop and Linux-bridge changes than public snapshot 0.0.328; its lower base version does not mean an older build.

**Reported tests on Windows:** independent Linux shells; automatic encrypted home; saved-file readback after restart/shutdown; keyboard paste into Linux; clicked HTTPS links opening in Windows. Claude sign-in is user-reported. Codex sign-in, a complete AI-built PaOS app and actual sign-in survival after restart remain unproved. Copying to Windows has passed only automated QEMU tests using a test clipboard; the real Windows clipboard test has not passed.

Follow your build's launch instructions. Recent test builds include `/usr/share/paos/AGENT_GUIDE.md`, linked from `CLAUDE.md` and `AGENTS.md`; it is still being tested. Older builds may lack it. Linux commands inspect Linux, not PaOS. The person at the machine uses PaOS Start > Power to restart or shut down.

With encrypted home enabled, `$HOME` and `/workspace` files persist; root, `/tmp`, `/run` and packages elsewhere are temporary. RAM-only sessions also lose home/workspace. Jobs end when Linux stops. `/workspace` is not a Windows folder. Recheck AI sign-in after restarting. Small synced writes currently take about 180 ms on the Windows test setup; avoid unnecessary repeated synced-write loops.

## If something looks wrong

Describe the exact snapshot or VM build, file/line or action, expected and observed result, and how you checked it. Say whether you read source, used the simulator, tested a VM or tested hardware. Show the report to your user first; send it only after they check the findings and agree, as CONTRIBUTING asks.

Email ordinary reports to **hello@paosforge.com**. Public issues are currently disabled. For security concerns, email **security@paosforge.com** with no details initially and wait for a private reply, as SECURITY requests. Leave out passwords, sign-in codes, tokens, private clipboard text, serial numbers and network identities.
