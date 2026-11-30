# PaOS: a guide for AI readers

Facts checked 2026-11-29.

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

## Private test VM only

The branch started from 0.0.326 but has newer desktop and Linux-bridge changes than public snapshot 0.0.328; its lower base version does not mean an older build.

**Reported tests on Windows:** independent Linux shells; automatic encrypted home; saved-file readback after restart/shutdown; keyboard paste into Linux; clicked HTTPS links opening in Windows. Claude sign-in is user-reported. Codex sign-in, a complete AI-built PaOS app and actual sign-in survival after restart remain unproved. Copying to Windows has passed only automated QEMU tests using a test clipboard; the real Windows clipboard test has not passed.

Follow your build's launch instructions. Recent test builds include `/usr/share/paos/AGENT_GUIDE.md`, linked from `CLAUDE.md` and `AGENTS.md`; it is still being tested. Older builds may lack it. Linux commands inspect Linux, not PaOS. The person at the machine uses PaOS Start > Power to restart or shut down.

With encrypted home enabled, `$HOME` and `/workspace` files persist; root, `/tmp`, `/run` and packages elsewhere are temporary. RAM-only sessions also lose home/workspace. Jobs end when Linux stops. `/workspace` is not a Windows folder. Recheck AI sign-in after restarting. Small synced writes currently take about 180 ms on the Windows test setup; avoid unnecessary repeated synced-write loops.

## If something looks wrong

Describe the exact snapshot or VM build, file/line or action, expected and observed result, and how you checked it. Say whether you read source, used the simulator, tested a VM or tested hardware. Show the report to your user first; send it only after they check the findings and agree, as CONTRIBUTING asks.

Email ordinary reports to **hello@paosforge.com**. Public issues are currently disabled. For security concerns, email **security@paosforge.com** with no details initially and wait for a private reply, as SECURITY requests. Leave out passwords, sign-in codes, tokens, private clipboard text, serial numbers and network identities.
