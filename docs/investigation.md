---
title: Investigation log
category: research
status: complete
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5, Astra 6.3]
created: 2026-12-03
updated: 2026-12-19
tags: [boot, measurements, findings]
related: [docs/timings.md, docs/improvements.md, docs/pr-candidates.md]
depends_on: []
reading_time: 240 min
---

# Omarchy boot speed investigation

## Purpose

Everything measured, changed and found, in the order it happened (findings F1–F153). Look up an F-number here.

## Table of Contents

<details><summary>All 98 sections</summary>

- [1. Goal](#1-goal)
- [2. The machine](#2-the-machine)
- [3. How things were measured](#3-how-things-were-measured)
- [4. Timeline of what we did](#4-timeline-of-what-we-did)
- [5. Findings](#5-findings)
- [6. Related Omarchy issues and PRs](#6-related-omarchy-issues-and-prs)
- [7. Test changes of session 1: ALL REVERTED (2026-12-04 ~01:35, owner's request)](#7-test-changes-of-session-1-all-reverted-2026-12-04-0135-owners-request)
- [8. Candidate fixes, ranked](#8-candidate-fixes-ranked)
- [F65. First updated hardware boot · December 13, 23:59](#f65-first-updated-hardware-boot--december-13-2359)
- [F66. December 14 00:25 repeat](#f66-december-14-0025-repeat)
- [F67. Desktop handoff settings, December 14](#f67-desktop-handoff-settings-december-14)
- [F68. Missing progress bar, December 14](#f68-missing-progress-bar-december-14)
- [F69. December 14 00:59 stripe boot](#f69-december-14-0059-stripe-boot)
- [F70. December 14 08:54 one-boot display probe](#f70-december-14-0854-one-boot-display-probe)
- [F71. December 14, confirmed console takeover](#f71-december-14-confirmed-console-takeover)
- [F72. December 14 09:05, caller trace missed the transition](#f72-december-14-0905-caller-trace-missed-the-transition)
- [F73. December 14 09:19 · Intel polling worker switched both outputs to fbcon](#f73-december-14-0919--intel-polling-worker-switched-both-outputs-to-fbcon)
- [F74. December 14 09:37 · Delayed password control](#f74-december-14-0937--delayed-password-control)
- [F75. December 14 09:37 visual follow-up](#f75-december-14-0937-visual-follow-up)
- [F76. December 14 09:37 · System and user critical chains](#f76-december-14-0937--system-and-user-critical-chains)
- [F77. December 14 09:37 · Hyprland readiness split](#f77-december-14-0937--hyprland-readiness-split)
- [F78. December 14 09:54 · Hyprland cycles pipe B during delayed control](#f78-december-14-0954--hyprland-cycles-pipe-b-during-delayed-control)
- [F79. December 14 · Return to Design 2 for a 19 s laptop target](#f79-december-14--return-to-design-2-for-a-19-s-laptop-target)
- [F80. December 14 10:15 · Post-unlock reader did not improve this boot](#f80-december-14-1015--post-unlock-reader-did-not-improve-this-boot)
- [F81. December 14 · Dual boot feasibility](#f81-december-14--dual-boot-feasibility)
- [F82. December 14 · Recovery media preparation](#f82-december-14--recovery-media-preparation)
- [F83. December 14 · Omarchy media replaces the Arch plan](#f83-december-14--omarchy-media-replaces-the-arch-plan)
- [F84. December 14 · Omarchy USB readback passed](#f84-december-14--omarchy-usb-readback-passed)
- [F85. December 14 · Live USB test passed](#f85-december-14--live-usb-test-passed)
- [F86. December 14 · SSD inventory](#f86-december-14--ssd-inventory)
- [F87. December 14 · VM images removed](#f87-december-14--vm-images-removed)
- [F88. December 14 · Block group report rejected](#f88-december-14--block-group-report-rejected)
- [F89. December 14 · SSD allocation and installer minimum](#f89-december-14--ssd-allocation-and-installer-minimum)
- [F90. December 14 · Repartition rehearsal](#f90-december-14--repartition-rehearsal)
- [F91. December 14 · Power outage](#f91-december-14--power-outage)
- [F92. December 14 · Filesystem shrink complete](#f92-december-14--filesystem-shrink-complete)
- [F93. December 14 · Original system booted after repartitioning](#f93-december-14--original-system-booted-after-repartitioning)
- [F94. December 14 · Astra capacity rehearsal](#f94-december-14--astra-capacity-rehearsal)
- [F95. December 14 · Package image and guest checks](#f95-december-14--package-image-and-guest-checks)
- [F96. December 14 · Systemd and encrypted home](#f96-december-14--systemd-and-encrypted-home)
- [F97. December 14 · Prompt overlap and graphical session](#f97-december-14--prompt-overlap-and-graphical-session)
- [F98 December 14 — Astra desktop on the laptop](#f98-december-14--astra-desktop-on-the-laptop)
- [F99 December 14 — Desktop 3 with HDMI connected](#f99-december-14--desktop-3-with-hdmi-connected)
- [F100 December 14 — Desktop 4 split](#f100-december-14--desktop-4-split)
- [F101 December 14 — Desktop 6 isolated startup](#f101-december-14--desktop-6-isolated-startup)
- [F102 December 14 — Desktop 7 LLVM trial](#f102-december-14--desktop-7-llvm-trial)
- [F103 December 14 — Desktop 8 and the combined trial](#f103-december-14--desktop-8-and-the-combined-trial)
- [F104 December 14 — Desktop 9 Intel sampling and Desktop 10 splash](#f104-december-14--desktop-9-intel-sampling-and-desktop-10-splash)
- [F105 December 14 — Desktop 10 graphical prompt and Desktop 11 trial](#f105-december-14--desktop-10-graphical-prompt-and-desktop-11-trial)
- [F106 December 14 — Desktop 11 first sub-20-second phone reading](#f106-december-14--desktop-11-first-sub-20-second-phone-reading)
- [F107 December 14 — Desktop 11 visual regression and Desktop 12 trial](#f107-december-14--desktop-11-visual-regression-and-desktop-12-trial)
- [F108 December 14 — Desktop 12 fast entry](#f108-december-14--desktop-12-fast-entry)
- [F109 December 14 — Desktop 12 delayed entry and Desktop 13 trial](#f109-december-14--desktop-12-delayed-entry-and-desktop-13-trial)
- [F110 December 14 — Desktop 13 isolates panel delay](#f110-december-14--desktop-13-isolates-panel-delay)
- [F111 December 14 — Desktop 14 first 18.33 s phone reading](#f111-december-14--desktop-14-first-1833-s-phone-reading)
- [F112 December 14 — Separate firmware from image loading](#f112-december-14--separate-firmware-from-image-loading)
- [F113 December 14 — Desktop 15 direct EFI and Desktop 16 module order](#f113-december-14--desktop-15-direct-efi-and-desktop-16-module-order)
- [F114 December 15 — Desktop 16 display regression](#f114-december-15--desktop-16-display-regression)
- [F115 December 15 — Desktop 17 recovery](#f115-december-15--desktop-17-recovery)
- [F116 December 15 — Desktop 18 terminal and shell](#f116-december-15--desktop-18-terminal-and-shell)
- [F117 December 15 — Desktop 19 separates the delays](#f117-december-15--desktop-19-separates-the-delays)
- [F118 December 15 — Desktop 20 smooth input, HDMI still dark](#f118-december-15--desktop-20-smooth-input-hdmi-still-dark)
- [F119 December 15 — Desktop 21 pipe cycle](#f119-december-15--desktop-21-pipe-cycle)
- [F120 December 15 — Desktop 22 HDMI ceiling matched](#f120-december-15--desktop-22-hdmi-ceiling-matched)
- [F121 December 15 — Desktop 23 HDMI content type](#f121-december-15--desktop-23-hdmi-content-type)
- [F122 December 15 — Desktop 24 AVI mismatch](#f122-december-15--desktop-24-avi-mismatch)
- [F123 December 15 — Desktop 25 HDMI unresolved](#f123-december-15--desktop-25-hdmi-unresolved)
- [F124 December 15 — Shell confirmation after reveal](#f124-december-15--shell-confirmation-after-reveal)
- [F125 December 15 — Desktop 26 deferred startup](#f125-december-15--desktop-26-deferred-startup)
- [F126 December 15 — Desktop 27 widget batches and rescan](#f126-december-15--desktop-27-widget-batches-and-rescan)
- [F127 December 15 — Desktop 28 split batches](#f127-december-15--desktop-28-split-batches)
- [F128 December 15 — Desktop 29 visible bar and shell confirmation](#f128-december-15--desktop-29-visible-bar-and-shell-confirmation)
- [F129 December 15 — Desktop 30 watcher and widget hosts](#f129-december-15--desktop-30-watcher-and-widget-hosts)
- [F130 December 16 — Desktop 30 watcher in the fade](#f130-december-16--desktop-30-watcher-in-the-fade)
- [F131 December 16 — Desktop 31 built and working in the VM](#f131-december-16--desktop-31-built-and-working-in-the-vm)
- [F132 December 17 — Desktop 31 laptop installer, rehearsed](#f132-december-17--desktop-31-laptop-installer-rehearsed)
- [F133 December 17 — Desktop 31 first laptop boot: splash with no password box (plymouth not masked)](#f133-december-17--desktop-31-first-laptop-boot-splash-with-no-password-box-plymouth-not-masked)
- [F134 December 17 — Desktop 31 0.2: our improvements](#f134-december-17--desktop-31-02-our-improvements)
- [F135 December 17 — Desktop 31 0.2-4 on the laptop, and 0.2-5 (A21 + measurement)](#f135-december-17--desktop-31-02-4-on-the-laptop-and-02-5-a21--measurement)
- [F136 December 17 — Desktop 31 0.2-5 on the laptop: where the remaining time goes](#f136-december-17--desktop-31-02-5-on-the-laptop-where-the-remaining-time-goes)
- [F137 December 17 — Desktop 31 0.2-6 built and rehearsed (VM)](#f137-december-17--desktop-31-02-6-built-and-rehearsed-vm)
- [F138 December 18 — Desktop 31 0.2-6 on the laptop: the boot-image splash loses the race; 0.2-7](#f138-december-18--desktop-31-02-6-on-the-laptop-the-boot-image-splash-loses-the-race-02-7)
- [F139 December 18 — Desktop 31 0.2-7: the splash is fixed; a hot-plug freeze hides the finished desktop for 3.2 s](#f139-december-18--desktop-31-02-7-the-splash-is-fixed-a-hot-plug-freeze-hides-the-finished-desktop-for-32-s)
- [F140 December 18 — what the boot image waits for; Desktop 31 0.2-8 built and VM-rehearsed](#f140-december-18--what-the-boot-image-waits-for-desktop-31-02-8-built-and-vm-rehearsed)
- [F141 December 18 — 0.2-8 on the laptop: the black gap after the password and the late password box](#f141-december-18--02-8-on-the-laptop-the-black-gap-after-the-password-and-the-late-password-box)
- [F142 December 18 — Desktop 31 0.2-9 built; the black gap reproduced and fixed in the VM](#f142-december-18--desktop-31-02-9-built-the-black-gap-reproduced-and-fixed-in-the-vm)
- [F143 December 18 — 0.2-9 on the laptop: why the wallpaper, the bar and the dock come ~1.5 s apart](#f143-december-18--02-9-on-the-laptop-why-the-wallpaper-the-bar-and-the-dock-come-15-s-apart)
- [F144 December 18 — Desktop 31 0.2-10: the shell pre-compiled, the dock with the bar (built, VM-rehearsed)](#f144-december-18--desktop-31-02-10-the-shell-pre-compiled-the-dock-with-the-bar-built-vm-rehearsed)
- [F145 December 18 — 0.2-10 on the laptop: the bar comes with the wallpaper; why the ASUS logo went black before the splash](#f145-december-18--02-10-on-the-laptop-the-bar-comes-with-the-wallpaper-why-the-asus-logo-went-black-before-the-splash)
- [F146 December 18 — Desktop 31 0.2-11: the logo kept, DP-2 probed once, an earlier hand-over and splash, wallpaper, bar and dock together (built, VM-rehearsed)](#f146-december-18--desktop-31-02-11-the-logo-kept-dp-2-probed-once-an-earlier-hand-over-and-splash-wallpaper-bar-and-dock-together-built-vm-rehearsed)
- [F147 December 18 — 0.2-11 on the laptop: no black screen, the box 0.87 s sooner, everything revealed together at 20.46 s](#f147-december-18--02-11-on-the-laptop-no-black-screen-the-box-087-s-sooner-everything-revealed-together-at-2046-s)
- [F148 December 18 — Desktop 31 0.2-12: timing marks for the boot image's devices and the shell's start (built, VM-rehearsed)](#f148-december-18--desktop-31-02-12-timing-marks-for-the-boot-images-devices-and-the-shells-start-built-vm-rehearsed)
- [F149 December 18 — 0.2-12 on the laptop: what the boot image's last second and the shell's start wait for](#f149-december-18--02-12-on-the-laptop-what-the-boot-images-last-second-and-the-shells-start-wait-for)
- [F150 December 18 — Desktop 31 0.2-13 built and VM-rehearsed](#f150-december-18--desktop-31-02-13-built-and-vm-rehearsed)
- [F151 December 18 — 0.2-13 on the laptop: three changes worked, three things hid them; 0.2-14](#f151-december-18--02-13-on-the-laptop-three-changes-worked-three-things-hid-them-02-14)
- [F152 December 18 — 0.2-14 on the laptop: 19.72 s, and what is left](#f152-december-18--02-14-on-the-laptop-1972-s-and-what-is-left)
- [F153 December 18 — How CSM got turned on (owner's question)](#f153-december-18--how-csm-got-turned-on-owners-question)
- [F154 December 19 — Desktop 31 security review: tampering, Secure Boot and the TPM](#f154-december-19--desktop-31-security-review-tampering-secure-boot-and-the-tpm)

</details>

---
A record of everything measured, changed and found while working out why
Omarchy takes so long from the power button to a usable desktop on this
laptop, and what could make it faster for every Omarchy user.

- **Started:** 2026-12-03 (all times below are local time)
- **Last updated** 2026-12-15 · [F129, Desktop 30](#f129-december-15--desktop-30-watcher-and-widget-hosts)
- **Historical checkpoint** 2026-12-06 ~22:36 (F63 S1 gate: no gain with fast typing, the prefetch delays the system boot ~0.8 s; unlock under load on the laptop 2.76 → 4.4 s, priority no help; F62 design 2 + prefetch while typing: −1.3 s; browser prewarm and unlock priority: no gain; the shell loads 44 image plugins; F61 option 4 variants a/b: no splash +5.0 s, splash → Hyprland handover +4.4 s vs design 2; the unlock after Enter is the cost; F60 design 2 early box: −4.6 s in the VM, −3.3 s from parallel loading; F59 option 4 measured on AC: +1.3 s as first built, box must come early; F58 option 4 built in a VM and works end to end; first VM timings void (laptop on battery, CPU 800 MHz); verity cost found, sha512; F57 owner's option 4: system starts while typing, designed; F56 A23 no gain, undone; the stall isn't the disk; dark screens reported; F55 P6: tmpfiles itself ~0.27 s; systemd stalls until the NTFS disk is mounted; F54 A22 booted twice: −0.33 to −0.375 s, no wait; F53 P5 profiled, A22 designed, upstream #20898 found; F52 A21 debug boot: fastset confirmed, no panel power-off; F51 A21 booted twice: −0.95 s, Hyprland unchanged; F50 A21 installed; F49 A21 build; F48 max bpc research, A21 chosen; F47 A20 debug boot: Hyprland now does the panel off/on, it also lowers max bpc; F46 A20 booted: splash −0.96 s, Hyprland +0.6–1.15 s; F45 A20 built + applied; F44 P1: splash powers the panel off and on because of max bpc; F43 P1 set up; F41 TPM explained; F42 splash 2.4 s split, screen switch-on probe; F40 A8 skips NVIDIA GPUs with display ports; F39 A8 fix confirmed on 2 boots; F38 A8 booted, hand-back bug fixed; F36 A8 built, F37 A9 image listed; F35 login profiling; A16 undone; A16 booted: no gain; A7 booted: −2.9 s, A7b booted: −0.5 s, A14 booted, F33; screens lead; before that
  the second outside review and the profile of the phases outside the shell, see F32; what is live now: milestone.md)
- **Done by:** the laptop's owner, with Claude Code (Claude Opus 5.5) running the
  measurements
- **Status and next steps:** see milestone.md
- **All timing numbers:** see [timings.md](timings.md) (the one canonical
  table). Numbers quoted below come from it or from the boot they describe.

---

## 1. Goal

1. Find out why Omarchy takes ~38 s (phone stopwatch, power button to
   desktop) when Windows 10 LTSC on the same laptop took ~22 s.
2. Find fixes that help **everyone** who uses Omarchy, not only this machine,
   and end up with a pull request to Omarchy (omacom/omarchy) or to the
   upstream project the delay really comes from.
3. Investigate first, measure every change on real cold boots, and only then
   write code.

### Decisions the owner made along the way

- Investigate first, with no code written yet. Test changes on this laptop
  are fine. Sudo goes through the graphical password dialog (`pkexec`).
- **No PR yet for the NVIDIA boot-image fix (#1)**, even though it is
  proven. It is parked for now.
- **Priority is #3**: the time from pressing Enter on the disk password to the
  wallpaper (12.7 s at the start). **#2** is second: the boot splash takes
  ~2.8 s to show the password box.
- Typing the disk password takes **under 3 s**, which the splash timestamps
  confirmed (~2.2–3.2 s). Don't count typing as boot time.
- **2026-12-04, after an outside review:** one canonical timing table
  (timings.md); rebase before measuring; a stock baseline (stock `shell.json`,
  Folio) before claiming stock gains; profile a phase before writing code for
  it; cold-boot A/B, one variable at a time (warm simulations only for quick
  QML iteration). Full rules: milestone.md.

---

## 2. The machine

| | |
|---|---|
| Laptop | ASUS GL752VW |
| CPU / RAM | Intel i7-6700HQ (4 cores / 8 threads), 16 GB |
| GPUs | Intel HD 530 (i915, `card1`, drives every screen, `boot_vga=1`) + NVIDIA GTX 960M (Maxwell, `card0`, no outputs: render offload only) |
| NVIDIA driver | `nvidia-580xx-dkms` 580.196.11 (Maxwell has no GSP) |
| Screens | Laptop panel eDP-1 + external monitor on HDMI-A-2 (1920x1200) |
| System disk | SATA SSD (Kingston), LUKS2 + btrfs, hibernation set up (`resume=`) |
| Other disk | 1 TB HDD mounted at `~/hdd` (this folder) |
| Firmware | UEFI. **CSM was ON at the start, now OFF** |
| OS | Omarchy (dev checkout `~/omarchy`, branch `quattro`, `OMARCHY_PATH=/home/<user>/omarchy`; a personal fork, upstream `omacom/omarchy`) |
| Kernel | `7.3.6-11-omarchy` |
| Boot chain | Limine (`timeout: 1`) → UKI `omarchy_linux-omarchy.efi` (systemd-stub) → busybox mkinitcpio initramfs |
| Session | greetd autologin → uwsm → `start-hyprland` → Hyprland 0.57.2 (Lua config) → Omarchy shell (Quickshell) + startup cover; wallpaper by `owed` (owe 0.2.20) |
| Key packages | aquamarine 0.16.0-1.3 (Omarchy-patched), qt6-base 6.12.1, quickshell 0.3.2, qtengine 0.2.4-10 (Omarchy-packaged), xdg-desktop-portal 1.22.1, xdg-desktop-portal-hyprland 1.5.0 |
| Owner's own customizations relevant here | Third-party shell plugins `yakumy.station` and `io.github.tahadx.reel`; Strata (`strata-bin`) as the file-chooser portal instead of Omarchy's Folio (`~/.config/xdg-desktop-portal/hyprland-portals.conf`) |

### How Omarchy boots on this machine (as relevant)

1. **Firmware** (ASUS POST) → **Limine** → loads the UKI (kernel + initramfs in
   one EFI file).
2. **Initramfs hooks**: `base udev keyboard autodetect omarchy-splash microcode
   modconf kms (→ omarchy-kms when nvidia_drm is early-loaded) keymap
   consolefont block encrypt filesystems fsck omarchy-snapshot-overlay
   omarchy-restore resume`.
3. **omarchy-splash** runs seatd + sway + Quickshell *inside the initramfs* to
   draw the logo and the LUKS password box (runtime files in
   `/run/omarchy-splash`, root-only).
4. LUKS2 unlock (argon2id, time cost 7, 1 GiB, 4 threads, **~2.1 s** of pure
   CPU on this machine: deliberate security cost).
5. switch_root → systemd → `omarchy-splash-hold` / `omarchy-splash-stop`
   → greetd (autologin) → uwsm → Hyprland.
6. Hyprland `autostart.lua` → `omarchy-launch-shell` starts the shell and a
   small "startup cover" (looks like the splash) at the same time. The shell
   tells the cover to fade out once the wallpaper is up and the desktop has
   drawn. The cover gives up after 10 s.
7. `owed` (wallpaper daemon) polls `omarchy-shell background setSuspended
   false` every 1 s until the shell answers. Its log line `shell background
   enabled` was our "wallpaper visible" marker until F15 showed the desktop
   only appears when the **startup cover is gone**, 1–3.6 s later. owed's line
   is a retired metric.

---

## 3. How things were measured

- **Phone stopwatch**: power button → desktop visible. Includes power-on
  before the firmware clock starts, reaction time, and typing. Measured
  against the right end point (cover gone, F15) it matches the journal's
  total incl. typing within ~0–1 s (00:01: phone 27 s, journal 27.37 s). The
  old "phone reads ~2 s more" was the F15 measuring error.
- **Canonical table**: every boot is one row of [timings.md](timings.md), made
  by `scripts/boot-report.sh`. The column definitions and their markers are
  there.
- **`systemd-analyze`**: firmware / loader / kernel / userspace. Note that
  "kernel" **includes the time spent typing the password**.
- **Limine's own time**: efivars `LoaderTimeInitUSec` / `LoaderTimeExecUSec`.
- **Journal markers** (seconds after kernel start). Kernel messages use
  `_SOURCE_MONOTONIC_TIMESTAMP` from `journalctl -k -o json`, because the
  plain monotonic stamp is when the journal got the line, not when it
  happened.
  - `device-mapper: uevent` = the password tool (cryptsetup) has started
  - `first mount of filesystem` = disk unlocked and root mounted
  - `Started Greeter daemon` = greetd
  - `Starting: /usr/bin/start-hyprland` = uwsm launching Hyprland
  - `omarchy-splash-hold … a session has taken` = Hyprland took the display
  - `Started Main service for Hyprland` = Hyprland ready
  - `omarchy-shell … Launching config` / `Configuration Loaded`
  - `Started Portal service.` = xdg-desktop-portal ready
  - `shell background enabled` (owed) = old "wallpaper" marker, **retired** (F15)
  - `startup-cover: reveal (shell|timeout)` / `startup-cover: gone` = the
    cover starts fading / is gone = **desktop visible** (needs
    `prs/omarchy/measure-startup-cover-marker.patch`; before it: the cover's
    log file for the current boot, or the shell's late `PeerClosedError`)
- **Splash timing**: modification times of the files in `/run/omarchy-splash`
  (`starting`, `ready` = password box visible, `answering` = Enter,
  `result` = cryptsetup done, `stopping`), read with pkexec. `/run` is wiped
  at reboot, so read them during the same boot (or install
  `scripts/omarchy-boot-marks.service`, which logs them to the journal).
- **Kernel start time for file mtimes**: take it from the journal (realtime −
  monotonic of the boot's first entry), not `/proc/uptime`, which drifts by
  up to ~1 s after a suspend or hibernate (F22).
- **Display probe timing**: `echo detect > /sys/class/drm/card1-*/status` as
  root, timed per connector.

Scripts for all of this are in `scripts/`:

| Script | What it does |
|---|---|
| `scripts/boot-report.sh [-v] [-s] -2 -1 0` | Canonical timings.md rows for the given boots (`-v` details, `-s` splash files of the current boot via pkexec); uses `boot-row.py` |
| `scripts/cover-exit.sh` | When the startup cover exited (current boot, from its log file) |
| `scripts/splash-times.sh` | When the splash started / showed the password box / got Enter (current boot, pkexec) |
| `scripts/omarchy-boot-marks.service` | Optional measurement unit: logs the splash file times to the journal every boot (not installed) |
| `scripts/startup-sim.sh`, `startup-sim-bin.sh` | Warm simulation of the login reveal (QML iteration only, not proof of a gain) |
| `scripts/probe-connectors.sh` | Time a forced probe of every display connector (`pkexec bash …`) |
| `scripts/qt-portal-wait-test.sh` | Proves Qt apps wait on a cold xdg-desktop-portal because of qtengine's dialogTheme |
| `scripts/timeline.py LO HI REGEX` | Sorted journal lines by real source time: `journalctl -b 0 -o json \| python3 -I timeline.py 9 20 'Started'` |

---

## 4. Timeline of what we did

All on 2026-12-03. This is the narrative. In it, "wallpaper" means owed's
`shell background enabled` line (the retired metric, F15), because that is
what was measured at the time. Comparable numbers for every boot, in one
metric, are in [timings.md](timings.md).

| When | What | Why | Result |
|---|---|---|---|
| morning | Measured power → desktop | Baseline | **38.6 s** phone. systemd total 32.5 s: firmware 12.3, loader 4.7 |
| (earlier) | Drafted Reddit / X posts (Omarchy ~40 s vs Windows 10 LTSC 22 s) and a system-info + boot-time command for others | Owner wants to share the comparison | Done |
| afternoon | Read Omarchy's boot code, searched issues/PRs and the web | Find known causes | See §6 |
| ~21:30 | **Owner turned CSM off in the BIOS** | The ASUS logo was blurry on Linux but sharp on Windows: CSM (legacy BIOS mode) was on and forced a 1024x768 legacy screen mode | Logo sharp again. **Firmware 11.2–12.3 s → 6.3–6.5 s** |
| 21:43 | **TEST 1**: NVIDIA drivers left out of the boot image | The image carried `nvidia.ko` (86 MB) + GSP firmware (105 MB, useless on Maxwell) only to early-load a GPU with no screens | Image **259 MB → 88 MB**. Limine load **4.9 s → 2.45 s**, password box **~1.2 s sooner** |
| 21:51 | **TEST 2**: masked `nvidia-uvm` in modules-load | After TEST 1, systemd-modules-load waited ~1.6 s for nvidia before sysinit; udev's nvidia rule already loads it | **No measurable gain** (sysinit then waited on other things). Not for a PR |
| 21:53 | Measured the splash precisely | Owner said typing is <3 s and "after I press Enter it takes a long time" | Password box at 5.63 s; typing ~3.2 s; unlock 2.1 s. **After Enter → wallpaper: 12.7 s** = new priority #3 |
| ~22:10 | **TEST 3**: Hyprland uses Mesa's EGL only | Hyprland was loading NVIDIA's EGL library first (glvnd order `10_nvidia` before `50_mesa`) and waking the NVIDIA GPU, though it draws only on Intel | Hyprland **−0.24 s** |
| ~22:10 | **TEST 4**: browser prewarm delayed 10 s | Omarchy starts a hidden Chromium after a blind `sleep 2`, which lands right while the shell is loading (CPU contention) | Shell **−0.5 s** |
| 22:14 boot | Measured TEST 3 + 4 | | Enter → wallpaper **12.70 → 10.87 s** |
| 22:18–22:20 | **TEST 5**: Hyprland debug logs on (temporary) | Hyprland sat silent ~2.1 s after taking the display | 0.65 s in aquamarine's GPU scan (forced probe of every connector) + 0.54 s handling the 2nd connector scan + 0.38 s GBM/EGL + ~0.47 s plugins/cursor/first frame. **Removed afterwards** |
| 22:29 boot | Booted with the HDMI monitor unplugged | Test the guess that the monitor caused the gaps | Barely changed (2.06 vs 2.15 s): **guess was wrong** |
| ~22:32 | Timed a forced probe of every connector | Find which connector is slow | **DP-2: 536 ms every time** (a phantom DisplayPort mode of the HDMI port), HDMI-A-3 73 ms, the rest 1–5 ms |
| ~22:33 | **TEST 6**: kernel option `video=DP-2:d` | Tell Linux DP-2 is always off so nothing probes it | See 22:35 boot |
| 22:35 boot | Measured TEST 6 (HDMI plugged in) | | Kernel screen setup 1.24 → 0.76 s, console takeover 0.73 → 0.18 s, password box 5.63 → 4.91 s, Hyprland 2.17 → 1.11 s, **root → wallpaper 11.45 → 9.78 s**. About 2 s total. Owner's phone: "almost nothing changed" (typing variance hides 2 s) |
| ~22:45 | Found that the shell waits for the desktop portal at boot | Shell loads in 0.5 s when restarted later but 2.4–2.6 s at boot. The tiny cover takes 2.1 s too | See finding F9 |
| ~22:50 | **TEST 7**: qtengine `dialogTheme` off | Proven cause of the wait (see F9) | See 23:03 boot |
| 23:03 boot | Measured TEST 7 | | Shell loads in **0.97 s** after launch (was 2.48 s), cover loads 1.4 s sooner (before the portal is even up). **Root → wallpaper 9.78 → 8.43 s**. Owner's phone: **~31 s** power → wallpaper (was 34–37 s). Owner saw **both screens go black for 1–2 s** after Enter (see F14) |
| ~23:08 | Warm shell restarts, polling when the `background` IPC target appears | After TEST 7 the wallpaper still waited ~1.5 s after the shell loaded | Even warm, `background` appears **2.1 s after launch, 1.7 s after "Configuration Loaded"**: the shell's main thread is busy compiling the bar and plugins first (F11) |

### Per-boot numbers

Moved to **[timings.md](timings.md)** (2026-12-04). The two tables that were
here mixed metrics: systemd's totals end at login, and "power → wallpaper"
used owed's line. timings.md re-derives every boot of this session from the
journal in one metric (startup cover gone), with fixed columns.

---

## 5. Findings

### F1. CSM was on in the BIOS. **Fixed: −6 s**
Firmware took 11–12.3 s with CSM on and 6.3–6.5 s with it off. CSM also
caused the blurry ASUS logo, because it uses a legacy 1024x768 screen mode.
This is a BIOS setting, so it isn't an Omarchy fix, but it's worth telling
users: "turn CSM off; if your boot logo is blurry, it's on".
How it got turned on in the first place: [F153](#f153-december-18--how-csm-got-turned-on-owners-question).

### F2. Limine itself takes ~3.3 s, plus loading the image
Measured from `LoaderTimeInitUSec` / `LoaderTimeExecUSec`. Most of the
loader stage was reading the 259 MB image (see F3). `timeout: 1` in
`default/limine/limine.conf` adds up to 1 s of menu.

### F3. NVIDIA early-load makes the boot image 3x larger (**#1**, proven, PR parked)
`install/hardware/nvidia.sh` writes `MODULES+=(nvidia nvidia_modeset
nvidia_uvm nvidia_drm)` to `/etc/mkinitcpio.conf.d/nvidia.conf`. On a hybrid
laptop where NVIDIA drives no screen, this only costs time: `nvidia.ko` is
86 MB (zst) and the GSP firmware (`gsp_tu10x` + `gsp_ga10x`, 105 MB) is
useless before Turing. Leaving them out took the UKI from 259,317,248 to
88,008,704 bytes, Limine from 4.9 s to 2.45 s, and the password box ~1.2 s
earlier. udev still loads NVIDIA from the disk after unlock
(`60-nvidia.rules` → `nvidia-modprobe`), so offload rendering still works.
- Known: issue **#16482**; PR **#16848** (quattro; now conflicting after
  DHH's **#20931** rewrote `omarchy_hooks.conf`); backport **#19328** (4.5).
- No issue/PR found for "don't ship GSP firmware on pre-Turing GPUs".
- **Owner's decision: no PR for this now.** If revisited, coordinate with
  #16848's author rather than superseding it.

### F4. The boot splash takes ~2.8 s to show the password box (**#2**, open)
Boot 21:53: splash `starting` 2.87 s → sway up 3.55 → UI `ready` 5.63
(cryptsetup was already waiting from 4.16). Quickshell inside the initramfs
takes ~2 s. A guess not yet checked: no QML disk cache in the initramfs. After
TEST 6 the box shows at 4.91 s (starting 3.21 → ready 4.91 = 1.7 s), so
part of the old cost was the DP-2 probes (F7).

### F5. After unlock, ~3 s before the greeter
root mounted → greetd ≈ 3.0 s. Critical chain: zram/swap → local-fs →
`systemd-tmpfiles-setup` (0.41 s) → sysinit → basic → logind →
`omarchy-splash-hold` → **`omarchy-splash-stop` (0.63 s)** → greetd.
- `default/splash/stop` spends ~0.26 s on a `quickshell ipc` call to ask
  the splash where its progress bar was (for the cover to continue from), then
  ~0.37 s waiting for sway to exit (0.1 s polling loop). Possible
  improvement: the splash writes its progress to a file as it goes (no IPC
  client start-up), and an event-based wait for the session to exit.
- Journal flush itself is only ~26 ms of real work. Not a target.
- `systemd-modules-load` waiting on nvidia (after TEST 1) was real but masking
  it (TEST 2) gave nothing measurable.

### F6. Hyprland loaded NVIDIA's EGL and woke the NVIDIA GPU (TEST 3: −0.24 s)
glvnd picks `10_nvidia.json` before `50_mesa.json`, so Hyprland loaded
`libEGL_nvidia` and initialised `/dev/nvidia0` although it only renders on
Intel. Forcing `__EGL_VENDOR_LIBRARY_FILENAMES=…/50_mesa.json` for the
Hyprland unit saved ~0.24 s. Small. Possible Omarchy fix for render-offload
hybrids. Upstream angle: aquamarine's EGL device enumeration loads every
vendor. Something else (probably a Qt client) still opens `/dev/nvidia0`
later.

### F7. A phantom DisplayPort connector costs 0.54 s per probe (TEST 6: ~2 s)
- `card1-DP-2` is the DisplayPort mode of the same port as HDMI-A-2. The
  laptop's firmware (VBT) says that port can do DP, but it's wired for HDMI
  only, so every forced probe waits for DP AUX replies that never come:
  **536 ms each time**.
- Hyprland's backend (aquamarine 0.16.0) probes every connector twice at
  start: `scanGPUs() → gpuNumBuiltinPanels()` uses `drmModeGetConnector`
  (a forced probe) on every connector (`src/backend/drm/DRM.cpp:99`), then
  the connector scan probes again (lines ~1236, ~1266). The kernel only
  force-probes on GETCONNECTOR for the DRM master. That gave the 0.65 s +
  0.54 s gaps.
- The kernel's own framebuffer and console setup hit it too.
- `video=DP-2:d` (TEST 6) results, boot 22:20 → 22:35:

  | | before | after |
  |---|---|---|
  | i915 → fb0 | 1.31 s | 0.76 s |
  | fb0 → console takeover | 0.73 s | 0.18 s |
  | password tool starts | 4.51 s | 3.42 s |
  | password box visible | 5.63 s* | 4.91 s |
  | Hyprland display → ready | 2.17 s | 1.11 s |
  | root mounted → wallpaper | 11.45 s | 9.78 s |

  (*from boot 21:53)
- Fix options for everyone:
  1. **aquamarine** (hyprwm/aquamarine): use `drmModeGetConnectorCurrent`
     (cached state, no probe) in `gpuNumBuiltinPanels()`. That removes one of
     the two probe rounds on every machine.
  2. **Kernel i915**: don't AUX-probe a DP connector on a DDI that the VBT
     says is HDMI-wired, or remember a failed DP probe. This needs evidence
     from more machines.
  3. **Omarchy**: detect connectors that time out on probe and add
     `video=<conn>:d` (risky, because it's hardware-specific).

### F8. Shell start, browser prewarm and blind `sleep 2` (TEST 4: −0.5 s)
`default/hypr/autostart.lua` starts browser prewarm (a hidden Chromium: 7
processes, ~2.8 s of CPU), drive automount and the `post-boot` hook each after
`sleep 2`. That lands in the middle of the shell loading. The shell takes
4.3 s at boot, 1.9 s on a warm restart, and 2.3 s on a restart with dropped
caches, so the cost is CPU contention, not disk. *(Corrected 2026-12-04: this
said "the QML disk cache works (`~/.cache/quickshell/qmlcache`, reused)".
That was wrong: the folder exists, but F16 measured 0 cache hits, because
Quickshell loads the config through `qs:` URLs. Every start compiles all QML
from source.)*
**Omarchy fix idea:** start that deferred work when the shell reports the
desktop is ready (`desktopReady`), not after a fixed `sleep 2`.

### F9. The shell and the cover wait for xdg-desktop-portal at boot (TEST 7, confirmed: ~−1.3 s **on the owner's setup with Strata**; stock gain unknown)
- At boot, the shell takes 2.4–2.6 s to load its main file. Restarted later it
  takes 0.46–0.58 s. The startup cover, a tiny file, takes 1.8–2.3 s at
  boot.
- Across all 7 boots checked, the cover finished loading **0.20–0.27 s after
  `Started Portal service.`** every time, and the shell ~0.35 s after that.
  Both were launched before the portal had even started.
- Cause: Omarchy's `config/qtengine/config.json` sets
  `"misc": { "dialogTheme": "xdgdesktopportal" }`. qtengine
  (kossLAN/qtengine, packaged by Omarchy) loads that dialog theme in its
  constructor (`PlatformTheme::loadDialogTheme()`,
  `src/qt6/plugin/platformtheme.cpp:189`). Qt's `QXdgDesktopPortalTheme`
  constructor then makes a **synchronous** D-Bus call to
  `org.freedesktop.portal.Settings` (`org.freedesktop.appearance` /
  `color-scheme`). That starts xdg-desktop-portal and blocks until it
  answers.
- At boot the portal needs 1.3–1.9 s to start. One reason: it starts the
  FileChooser backend and waits for it before asking for the Hyprland
  backend. On this machine that backend is the owner's **Strata**, which takes
  0.9–1.15 s to come up at boot (0.14 s warm). With Omarchy's default Folio
  the wait would be different. **Not measured yet, so the −1.3 s below is
  the owner's-setup gain, not a stock Omarchy number.** The stock baseline
  (timings.md §A) has to come first, then a cold-boot A/B with Folio.
- Proven on a warm system (`scripts/qt-portal-wait-test.sh`): Quickshell with
  an empty config, portal stopped: **0.37–0.45 s with dialogTheme on,
  0.11–0.12 s with it off**, and 0.11 s with no platform theme.
- Visible effect: the cover appears ~2.2 s after Hyprland is ready, and the
  wallpaper follows the shell.
- Fix options:
  1. **Upstream qtengine** (best): load the dialog theme lazily, on the first
     `usePlatformNativeDialog()` / `createPlatformDialogHelper()` call.
     Nothing else changes and every Qt app on Omarchy starts faster.
  2. **Omarchy**: launch the shell and cover with `QTENGINE_CONFIG`
     pointing at a config without `dialogTheme` (`bin/omarchy-launch-shell`).
     The shell opens file pickers through the portal over D-Bus anyway, per
     Omarchy's own app rules.
  3. Qt upstream: make that color-scheme read asynchronous.
- **Measured (23:03 boot): confirmed.** Shell launch → "Configuration
  Loaded" 2.48 → 0.97 s; cover loaded at 15.93 s, *before* the portal came up
  (17.84 s). Root → owed's line 9.78 → 8.43 s (−1.35 s); root → cover gone
  ≤13.41 → ≤12.09 s (−1.32 s, timings.md). Qt's async "register
  with host portal" call still fails harmlessly once the portal is up; it does
  not block.

### F10. The wallpaper daemon polls instead of waiting for an event
`owed` (omacom/owe 0.2.20, `src/daemon/shell.c`, `main.c`) retries
`omarchy-shell background setSuspended false` every 1 s
(`SHELL_START_RETRY_MS 1000`, IPC timeout 4 s). It can add 0–1 s, depending
on luck. On the 22:35 boot the third try blocked until the shell answered, so
it cost little there.
**Fix idea (omacom/owe):** wait for a "shell up" event instead of polling.

### F11. The wallpaper waits for the shell to compile its bar and plugins (superseded in part by F15, F17)
- owed hands the wallpaper over with `omarchy-shell background setSuspended
  false`. The `background` IPC target only exists once the
  `omarchy.background` **service** plugin is created.
- Services are created synchronously from `shell.qml`'s `onPluginsChanged`
  handler (`_syncServices()`), after the plugin registry scan. Before and
  around that, the main thread compiles the bar (here the third-party
  `yakumy.station` bar) and other plugins (`reel`, `image-picker`,
  `local-models`, `remote-session`). The IPC socket is answered on the same
  thread, so owed's call waits for all of that.
- 23:03 boot: "Configuration Loaded" 16.46 → station modules 16.73–16.82 →
  local-models 17.23 → idle service-ready 17.41 → reel 17.46 → image-picker
  17.65 → wallpaper 17.92. **1.46 s.**
- Warm restart (~23:08), polling `qs ipc show`: launch 09.73 → Configuration
  Loaded 10.18 → background target 11.86 → ping answers 12.13. **Same
  ~1.7 s even warm**, so this is pure shell work, not boot contention.
- **Stock vs this machine (warm restarts, ~23:12–23:16, 3 runs each):**

  | Setup | Configuration Loaded | `background` target answers |
  |---|---|---|
  | Owner's (yakumy.station bar + reel) | 0.45 s | **2.10 s** |
  | Stock `shell.json`, owner's plugins still installed | 0.47 s | **1.33 s** |
  | Stock `shell.json`, plugin folder hidden | 0.46 s | **1.30 s** |

  So the owner's bar + reel cost ~0.8 s; just having plugins installed costs
  nothing. Stock Omarchy still waits ~0.85 s after "Configuration Loaded".
- **Instrumented restart (TEST 8 logs):** plugin scan (bash `find`) 0.25–0.3 s
  → services created in order; `omarchy.background` is created **first**
  (stock 0.75 s after launch, owner's 1.04 s), then dock (0.14 s),
  local-models, lock, notifications, polkit, battery, idle, media,
  nightlight, remote-session (+ reel, station). The target exists from then
  on, but the IPC answer arrives ~0.7 s (stock) / ~1 s (owner's) later: the
  main thread is still busy building the remaining services, panels and first
  frames. **The plugin scan runs 3 times per start** (start, then twice more
  ~1.1 s and ~1.5 s later), each re-running the services sync. Fix ideas:
  answer IPC / unsuspend the background as soon as it is created (or let it
  start unsuspended when owed's engine is the shell); find why the scan runs
  3 times; create the other services after the first frame. Another: load
  the bar and plugins asynchronously so the wallpaper isn't queued behind
  them.
- All of this was measured on owed's line, the retired metric. F15 and F17
  re-measured the reveal with "cover gone".

### F14. The black screen after Enter (owner's observation, 23:03 boot)
- `omarchy-splash-hold` keeps the splash frame on the screen until a session
  takes the GPU. On the 23:03 boot Hyprland took it at **14.38 s**. Hyprland
  then paints `background_color = rgb(000000)` (`default/hypr/looknfeel.lua:131`)
  until the startup cover's first frame (cover loaded **15.93 s**). That is
  **~1.6 s of black**, matching the owner's "a second or two".
- It existed before TEST 7 too, and was longer then (14.10 → 17.34 s, ~3.2 s).
  It is just more noticeable now that the cover appears sooner and the rest of
  the boot feels shorter.
- Fix ideas: start the cover the moment Hyprland can accept clients rather
  than after uwsm marks it ready (Hyprland display 14.38 → shell/cover launch
  15.49), or have Hyprland draw the splash still instead of black until the
  cover's first frame.

### F15. CORRECTION: the desktop appears when the startup cover closes, 2–3.6 s after owed's line (23:20)
- Until now "wallpaper" meant owed's `shell background enabled` line. That
  is **not** when the owner sees the desktop. The startup cover
  (`shell/startup-cover.qml`) stays on top until the shell sends `reveal`,
  then fades (0.62 s) and quits. The shell logs `PeerClosedError` on the
  cover socket at that moment.
- Real "desktop visible" (cover closed), per boot (seconds since kernel start):

  | Boot | owed line | reel panel loaded | **cover closed** |
  |---|---|---|---|
  | 22:14 (T3+4) | 22.11 | (not at start) | 24.31 |
  | 22:35 (T6) | 19.02 | 21.56 | **22.65** |
  | 23:03 (T7) | 17.92 | 20.50 | **21.58** |
  | 23:18 (T8 logs) | 18.45 | 20.46 | **21.56** |

  23:18 boot: power → desktop = 6.04 + 2.74 + 21.56 = **30.3 s incl. typing**;
  the owner's phone said ~31 s on the 23:03 boot. **The phone was right**;
  F13's "phone reads 2 s more" was this measuring error.
  Root mounted → desktop visible: 13.41 s (T6) → 12.09 s (T7) → 11.89 s.
  *(These "cover closed" values are the shell's `PeerClosedError`, logged late
  when the shell is busy (F18), so they are upper bounds: `≤` in timings.md.)*
- The reveal needs: `desktopReady` (bar exists, registry not scanning, not
  reloading) + 2 frames + `startupMediaReady` (background service
  `ready` = wallpaper decoded on every screen + 2 frames drawn).
- **Simulated on a running session** (`scripts/startup-sim.sh`: removes
  `~/.local/state/omarchy/background-intro.session-id` and restarts the shell,
  so the real startup cover + reveal run). Shell launch → cover gone:

  | Setup | Desktop visible |
  |---|---|
  | Owner's (yakumy.station bar + reel) | **5.86 s** |
  | Owner's without reel in the bar | **3.77 s** |
  | Stock Omarchy shell.json | **2.90 s** (2 runs: 2.91, 2.88) |

- **reel (`io.github.tahadx.reel`, third-party) costs ~2.1 s.** Its bar
  widget `Panel.qml` is ~4,800 lines; loading it blocks the main thread
  (~2.8 → 4.4 s after launch), so the background can't draw its 2 frames and
  the reveal waits. Owner's choice / reel upstream (lazy-load the panel).
- yakumy.station bar costs ~0.9 s more than the stock bar.
- **Stock Omarchy issues (for everyone):**
  1. **Plugin registry scans 3 times per start** (shell.qml `onCompleted`
     rescan + a queued duplicate + `watcherReaper.onExited` rescan after
     `ensureUserDir`). Each sets `scanning`, which flips `desktopReady` off.
     Stock: desktop ready at 0.74 s, pushed to 1.60 s by the rescans.
  2. **Wallpaper ready only at 2.19 s** though the background service exists
     at 0.76 s: native-size probe process + decode of the 5120x2880 WebP on
     each of 2 screens + 2 frames. Not yet broken down.
  Fixing (1) alone shows little while (2) is slower; both together could
  bring stock shell → desktop from ~2.9 s toward ~1.5 s.

### F16. Nothing is loaded from the QML disk cache; reel; firmware/boot loader (23:30–23:50)
- **QML disk cache is never hit.** Shell launched once with
  `QT_LOGGING_RULES=qt.qml.diskcache.debug=true`: 277 "No pre-compiled unit
  found", 235 "Error loading ... from disk cache: File has to be a local
  file" for `qs:` URLs, **0 hits**. Quickshell (0.3.2.r7, packaged by
  Omarchy) loads the shell and plugins through `qs:@/` and `qs://` URLs;
  Qt's disk cache only works for local `file:` URLs. So the whole shell (stock
  included) and every plugin is compiled from source on every start. Its cost
  is not measured yet. Upstream candidate (Quickshell). Related: QTBUG-61209
  (disk cache vs URL interception).
- **reel lazy panel** (branch `perf/lazy-panel-content` in
  `prs/reel`, from upstream main 3869e1a): KeyboardPanel's lazy `content`
  instead of eager children. Lint ok (extra `unqualified` warnings are
  qmllint not resolving `root` inside a Component), `bin/test-qml` 90/90,
  panel opens and renders live. **Gain only ~0.2 s** (startup sim 5.86 →
  5.65 s): reel's cost is mostly compiling its 5,232-line Panel.qml every
  start (the cache issue above), not building it. Reel removed from the
  owner's bar (entry saved in `backups/config/reel-bar-entry.json`).
- **Station** (Yakumy/Station 4.5.4): 77 QML files, ~26,000 lines; ~0.9 s
  over the stock bar. Task in pr-candidates.md (C2).
- **Firmware / loader:** BIOS GL752VW.303 (2019). ESP on the SATA SSD, yet
  the loader reads the 88 MB image at ~70 MB/s (14 ms/MB; the earlier 44 MB/s figure was wrong). UEFI boot manager
  `Timeout` was **1 s**: set to 0 (`efibootmgr -t 0`, TEST 9; undo
  `efibootmgr -t 1`). Limine `timeout: 1` in `/boot/limine.conf` (Omarchy
  default; key press shows the menu with Snapshots). LoaderTimeInit 6.07 s →
  Exec 8.12 s = 2.05 s, of which ~1 s is that timeout. Left as is (owner's
  call). BIOS to check: Fast Boot on, network stack / PXE off.

### F17. The wallpaper gates the reveal at boot; prototype fix A2 (23:46 boot + simulations)
- 23:46 boot (reel off the bar, BIOS entered so firmware not comparable):
  shell launch 17.81 → background created +1.59 → desktop ready +2.95 →
  **wallpaper ready +4.71** → reveal → cover gone +5.32 (was +6.05 with reel).
  Root mounted → desktop visible 11.34 s.
- Why (simulation with a 50 ms heartbeat in shell.qml logging main-thread
  stalls): the background reads its wallpaper path with a `readlink`
  process, then its size with a `magick identify` process (9 ms warm). Each
  result is handled only when the main thread is free, and at startup it is
  blocked by stalls of 1–1.8 s (building services, bar, panels). The decode
  (5120x2880 WebP → 1920x1080 and 1920x1200, ~0.5–0.7 s, off-thread) only
  starts after both, and the 2 frames need the main thread again (owner's
  setup: a second 1.6 s stall right after the decode).
- **Prototype A2** (`prs/omarchy/A2-start-wallpaper-decode-at-once.patch`;
  was live in ~/omarchy as TEST 10, reverted 2026-12-04 ~01:35): use `OMARCHY_STARTUP_BACKGROUND` (the
  launcher already resolves the link) at creation, decode the login wallpaper
  at screen size at once (the probe still runs; a smaller wallpaper is
  decoded again), and take the size from the screen, since the window reports
  a 100x100 placeholder until configured. Simulated, shell launch → cover gone:

  | Setup | Before | A2 |
  |---|---|---|
  | Stock shell.json | 2.90 s | **2.29–2.33 s** |
  | Owner's (no reel) | 3.77 s | **3.35 s** |

  Stock: reveal 2.30 → 1.61 s. Owner's setup now waits on `desktopReady`
  (Station bar + the 3 registry scans, A1), not on the wallpaper.
- BIOS: the owner found no "Fast Boot" or "Network Stack" options in the
  GL752VW BIOS (303). Limine `timeout: 1` kept (owner's decision).

### F18. 00:01 boot: TEST 9 + 10 measured; A1 prototype (2026-12-04)
- **Owner's phone: 27 s** power → wallpaper (was 38.6 s at the start, 31 s
  two boots ago).
- Journal: firmware **5.71 s** (was 6.04–6.77; TEST 9 UEFI timeout 0 helped),
  loader 2.46 s, startup cover exited at **19.19 s** after kernel start
  (`scripts/cover-exit.sh`) → **27.4 s** power → desktop incl. typing,
  matching the phone. Root mounted 9.48 → desktop **9.71 s** (was 13.41 s at
  TEST 6, 11.34 s on the previous boot).
- Shell launch 15.52: background created +1.60, decode started at once (A2),
  decoded +2.54, ready +2.84, reveal sent **+3.08** (previous boot +4.71),
  cover gone +3.66. A2 works at a real boot.
- The shell logged the cover's close only at +4.56, because its main thread
  was stalled 1.36 s right after the reveal. The send flushes, so the cover
  is not delayed; the old PeerClosedError metric reads late when the shell is
  busy. `cover-exit.sh` gives the exact exit for the current boot.
  *(2026-12-04: `boot-report.sh` now prints canonical timings.md rows and
  marks the shell's late value as `≤`; a cover marker patch makes the exit
  durable, F22.)*
- **A1 prototype** (PluginRegistry: a request made while a scan is still
  starting is not queued again; BackgroundIntro: reveal waits for the first
  finished scan, `scanned`, not for every rescan). Scans 3 → 2. Simulated,
  shell launch → cover gone: owner's 3.35 → 3.50 s (no gain; the reveal
  waits on the Station bar, loaded +2.48), stock 2.29–2.33 → 2.28–2.31 s
  (no gain; with A2 the stock reveal waits on the wallpaper). Small
  cleanup now, not a headline fix.
- Incident: the reboot cleared /tmp, where the test copy of the owner's
  shell.json was kept, so after the stock simulations the owner's shell.json
  was left stock for a few minutes. Rebuilt from
  `shell.json.before-f11-test` minus reel. Durable copy now in
  `~/hdd/loading time/shell.json.owner-current`; use it for restores.

### F19. Measured the QML compile cost; upstream fix exists (00:10–00:25)
- `perf` installed (flat user-space profile only: `kernel.perf_event_paranoid`
  = 2 blocks call graphs). Shell start profiled for 6 s (owner's setup):
  main thread 2.3 s CPU, **QQmlThread (Qt's QML loader: parse + compile)
  1.65 s CPU**, image decoding 1.1 s. The loader thread is 100 % busy from
  ~2.0 to 3.0 s after launch and ~50 % from 0 to 1.5 s: compiling QML that a
  working disk cache would load ready-made.
- Child processes the shell starts in its first seconds used ~4.4 s CPU:
  the stock `omarchy.agents` bar widget runs `omarchy-agent-usage-update`
  (~30 provider collectors: find, awk, python, curl, hyprctl…) at once
  (`triggeredOnStart`). Deferring that first refresh 15 s made **no
  difference** in warm simulations (3.24/3.34 vs 3.27/3.33 s); reverted.
  Might matter at a cold boot; low priority.
- **Known upstream:** quickshell-mirror/quickshell issue **#1434** ("Config
  QML never uses Qt's disk cache, recompiled on every launch") and PR
  **#1049** (open, mergeable): a `//@ pragma DiskCache` that loads the
  config from the vfs mirror as `file:` URLs so Qt's cache works (author:
  warm launch 1.28 → 0.77 s). Other shells report big wins from the same
  idea (grassfield PR #37 −56 % CPU; Blackwell PR #22).
- Omarchy builds its own quickshell (omacom/omarchy-pkgs
  `pkgbuilds/quickshell`, commit 2b4501a + `load_qtquick_611.patch` +
  `quickshell-layershell-cursor.patch`). PR #1049 applied on top with two
  small conflicts (the interceptor's constructor takes both Omarchy's
  `scanner` and the PR's `vfsPath`; changelog). Work tree:
  `prs/quickshell/src-check` (branch at "core: add DiskCache pragma…").
  Omarchy's `shell.qml` already has `//@ pragma OmarchyLoadPatch`; the fix
  would add `//@ pragma DiskCache`. Built OK (`build/src/quickshell`,
  "Quickshell 0.3.2 (revision 41a47d3…, distributed by Omarchy)"); not
  installed system-wide.
- Baseline startup sim with the system quickshell: cover gone 3.28 / 3.49 s
  after shell launch.
- **A/B test run 2026-12-04 ~01:20 (owner's OK).** Pragma added to
  shell.qml + startup-cover.qml only for the test, then removed; normal shell
  restored (`/usr/bin/quickshell`, desktopReady true). Patched binary stripped
  and run from tmpfs (running it unstripped from the NTFS HDD made no
  difference). Cache confirmed working: first patched run wrote 198 new
  `.qmlc`, later runs wrote 0, no diskcache errors.

  | Startup sim (cover gone after shell launch) | Normal quickshell | Patched + DiskCache |
  |---|---|---|
  | **Stock `shell.json`** | 2.39 / 2.31 / 2.31, again 2.29 / 2.25 | **2.19 / 2.19 / 2.19** |
  | Owner's (Station bar) | 3.44 / 3.57 (one 4.05) | **4.15 / 4.21 / 4.26** (slower) |

  - Stock: **−0.1 s** warm. The front of startup is clearly faster (default
    bar 0.49 → 0.38 s, background created 1.21 → 0.92 s, wallpaper ready
    2.90 → 2.07 s in the owner's runs), but the reveal is then gated by the
    wallpaper decode and the 0.62 s cover fade, not by compiling. A cold boot
    (cold file cache, busy CPU) may gain more; not measured.
  - Owner's setup **regresses ~0.6 s**: after the Station bar loads (2.34 s)
    the main thread stalls 1.22 s before the reveal (stock binary: bar 3.03,
    reveal 3.33). The patched build also logs new scanner warnings: 38 per
    start with Station (11 with the normal build) and 29 with the stock config
    (0 normally): "Module path … is outside of the config folder" (Station in
    `~/.config/omarchy/plugins`) and "Module path contains invalid
    characters for a module name: /plugins/local-models" etc. So PR #1049's
    vfs mirror handles Omarchy's plugin layout (hyphenated dirs, user plugins
    outside the shell dir) differently; cause of the stall not yet known
    (suspect: plugin files reached by two URLs → duplicated singletons, as the
    PR's own comment warns). Test: `scripts/startup-sim-bin.sh <dir with the
  patched quickshell>` after adding `//@ pragma DiskCache` to shell.qml and
  startup-cover.qml; remove the pragma before going back to the system
  binary (it may not know the pragma).
- **Verdict reopened (2026-12-04 review).** "Not a win for Omarchy" was
  premature. The test was warm only (hot page cache, idle CPU), and at a cold
  boot the 1.65 s of loader-thread CPU competes with everything else starting.
  The owner's regression comes from an out-of-tree plugin (Station, outside
  the shell dir), so it says little about stock Omarchy. Next: a cold-boot A/B
  on the stock baseline, one variable (the pragma + patched binary).

### F12. uwsm between greetd and Hyprland
greetd → `start-hyprland` takes 1.25–1.8 s (uwsm is Python and exports the
environment). Not investigated deeply yet.

### F13. The phone vs the journal (corrected by F15)
This said the phone reads ~2 s more than the journal. That gap was the F15
measuring error (we compared the phone with owed's line, not with the cover
gone). Against the right end point the phone matches the journal's total incl.
typing within ~0–1 s. Still true: typing varies by about ±1 s, so gains under
~2 s don't show up reliably on the phone. Use the journal (timings.md), and
two phone laps if needed: power → password box, then Enter → desktop.

### F20. E4: resume from hibernation (2026-12-04 01:20–01:22)
- The owner hibernated (`sync && systemctl hibernate`, 01:20:11) and powered
  on again. **The resume worked**: open apps came back, no errors.
- Firmware 5.75 s, Limine 1.78 s (menu wait included), kernel starts 7.53 s
  after power-on. That is the same as a cold boot: firmware and loader don't
  know it's a resume (`scripts/resume-report.sh`, Limine's EFI variables).
- Image: 1,535,291 pages, about **5.9 GiB** before lzo compression, on the
  SSD swapfile. It is that big because `/sys/power/image_size` is 6.6 GB, so
  the kernel keeps the ~3.4 GB file cache in the image. Hibernating took
  6.96 s (2.61 s of it preallocating memory).
- Session back at 01:22:06.6 (wall clock). The lock screen was already up
  (the shell locks before hibernating). Unlocked at 01:22:22.0, **15.4 s
  after the restore**, owner's looking and typing included.
- **Missing:** phone times. Without them, power → restore (disk password,
  image read) can't be split, and power → lock screen, the number this test
  was for, was not measured. The test can't answer its own question; redo it
  with the phone running. Loading ~6 GB back is probably the slow part.
- Expected cost (review, 2026-12-04, not measured): the resume still pays
  firmware 5.7 + loader ~2.5 + kernel/splash to the password box ~5 + typing
  + argon2 2.1 s, then reading, decrypting and decompressing a ~2.5–3 GiB lzo
  image from the encrypted SATA SSD (5–8 s), so **~22–25 s**, not 15–17 s.
  Only a much smaller image (`image_size` 512M–1G, file cache dropped) with
  lz4 could get near 15–17 s.
- Not tried (owner ended the session): `lz4` compressor (the kernel has it,
  `echo lz4 > /sys/module/hibernate/parameters/compressor` as root), a small
  `image_size` (drops file cache from the image: faster resume, slower first
  seconds after), one deep-sleep (S3) wake for comparison.
- Seen on resume, not investigated: `omarchy-sleep-lock.service` failed
  ("Failed to inhibit: The operation inhibition has been requested for is
  already running"). The screen was locked anyway.

### F21. Outside review (2026-12-04): what went wrong, and blind spots
**Method (accepted; rules now in milestone.md):**
- **No stock baseline.** Ten tests were stacked on the owner's setup
  (Station bar, reel, Strata file chooser) without one clean stock cold boot
  first. So no gain in these docs is a stock Omarchy number yet. Example:
  Strata takes 0.9–1.15 s to start at boot, so TEST 7's −1.3 s (A3/B2) may be
  smaller or larger on stock with Folio.
- **B1 judged too early**: warm simulations only, and the regression came from
  an out-of-tree plugin (F19, verdict reopened).
- **Wrong priorities**: the unprofiled phases (kernel → password box ~4.9 s,
  root → greetd 3.05 s, uwsm 1.31 s, Hyprland start → shell 1.68 s, 00:01
  boot) are together much larger than what was left in the shell. Meanwhile
  time went to a 0.2 s reel PR, a quickshell build, and a hibernate test
  without the phone timer (F20).
- **Docs drifted**: stale summary (31 s, reel), F8 vs F16, §8 "TEST 7 boot
  pending", A1 "live", a broken F11 line, and progress tables mixing owed's
  line with "cover gone". All fixed; timings.md is now the one table.

**Technical blind spots (reviewer's estimates; my check against our data after each):**
1. **Total cost of the splash** (sway + Qt6 + Quickshell in the initramfs).
   Reviewer: ~40–50 MB of UKI (~0.6–0.8 s to load and unpack) + ~1.7–2.0 s to
   start seatd/sway/Qt/QML + 0.63 s `omarchy-splash-stop` + ~1.6 s black
   handoff = ~3.5–4.5 s. Check:
   - *Measured*: the box shows **~1.5 s after cryptsetup is already
     waiting** (21:53: 4.16 → 5.63; 22:35: 3.42 → 4.91). That is the splash's
     real delay to the prompt; the rest of its ~1.7 s start overlaps kernel
     work that happens anyway.
   - *Measured*: `omarchy-splash-stop` 0.63 s on the root → greetd path (F5).
   - *Not measured*: the splash's share of the UKI (step 5 in milestone.md:
     `lsinitcpio` on the `.initrd` section).
   - *Not additive*: the ~1.6 s black after Enter (F14) is Hyprland starting.
     Without the splash that time would still pass, showing black or a
     console. It's a visual gap, not extra time to the desktop.
   - So ≈ 2.1 s measured + the image share (est. 0.6–0.8 s) ≈ **2.7–2.9 s**.
     Still the largest single Omarchy-owned item before root is mounted.
     Removing the splash is not an option (it is Omarchy's LUKS prompt).
     Making it cheaper is: E2 (simpledrm), precompiled QML in the image, a
     smaller image, a faster stop (A6).
2. **Pre-scaled wallpaper + shorter fade.** A2 still decodes the 5120×2880
   WebP (~0.5–0.7 s off-thread, F17) on every boot. A screen-sized copy made
   when the wallpaper changes would cut that to tens of ms (reviewer: <20 ms;
   not measured). The fade (200 ms bar + 420 ms opacity, `startup-cover.qml`)
   is inside `shell_to_cover_gone`. Shortening it to ~150–200 ms takes
   ~0.4–0.5 s off that column, but the desktop already shows through during
   the fade, so the felt gain is smaller. It's also a design choice upstream
   has to accept. pr-candidates A2b, A2c.
3. **TPM2 + PIN (E3) needs the systemd initramfs.** Switch mkinitcpio to
   `systemd` + `sd-encrypt` (TPM2 + PIN supported natively, early boot runs
   in parallel) instead of adding `systemd-tpm2` + tss to the busybox
   `encrypt` image. Omarchy's splash (the `omarchy-splash` hook and its
   `plymouth ask-for-password` stand-in) is built on the busybox hooks, so
   this is an Omarchy design change, not a local tweak.
4. **Hibernate (E4)**: ~22–25 s with today's image, not 15–17 s (F20).

### F22. Measurement fixes and where the boot path runs from (2026-12-04 ~02:00)
- **`/proc/uptime` drifts after a hibernate.** The boot time from it
  (now − uptime) was 1796329849.668; from the journal (realtime − monotonic of
  an entry before the hibernate) 1796329848.762: **0.906 s off**. The kernel
  adds the sleep time from the RTC, which has 1 s resolution. So
  `cover-exit.sh` read the 00:01 boot's cover exit as 18.29 s instead of
  19.19 s. `cover-exit.sh` and `splash-times.sh` now use the journal.
- `boot-report.sh` rewritten: it prints canonical timings.md rows
  (`boot-row.py`). Two parsing traps: Quickshell lines carry ANSI colours, so
  journal JSON gives their MESSAGE as a byte array; and the portal marker must
  be exactly `Started Portal service.`, because the GTK portal logs
  "Started Portal service (GTK/GNOME implementation)." ~1.5 s earlier.
  Backfill from the journal matches the earlier numbers (e.g. 22:35 31.88,
  23:03 30.57, 23:18 30.34, 00:01 27.37 s).
- Durable cover marker prepared, **not applied**:
  `prs/omarchy/measure-startup-cover-marker.patch` (three `console.info`
  lines: reveal from the shell or from the 10 s timeout, and gone). It applies
  to the current HEAD and is unchanged upstream. Optional:
  `scripts/omarchy-boot-marks.service` logs the splash file times
  (`ready`, `answering`, `result`, …) to the journal on every boot.
- **The boot path does not run from `~/omarchy`.**
  `/etc/initcpio/install/omarchy-splash` copies
  `/usr/share/omarchy/default/splash` into the image, and
  `omarchy-splash-stop.service` runs `/usr/share/omarchy/default/splash/stop`.
  `/usr/share/omarchy` belongs to the **`omarchy-dev` package
  (4.6.0.r8827.g28d0d07)**, the same commit as `~/omarchy` HEAD today (the
  splash folders are identical). The session (shell, cover, autostart) runs
  from `~/omarchy` (`OMARCHY_PATH`). So pulling `~/omarchy` alone updates only
  the session side. The splash, splash-stop and tmpfiles change only when
  `omarchy-dev` is updated and the image is rebuilt.
- No cgroup v1 hierarchy is mounted here (`/proc/self/cgroup` has one line),
  so upstream's #20609 (splash-stop missing the splash's processes beside a
  VPN's `net_cls` hierarchy) should change nothing on this machine.

### F23. Session 2 start (2026-12-04 ~14:30): update, after-Enter wait, NVIDIA truth, TPM upstream

**Owner's decisions:** hibernation is not an option (E4 and proposal Idea 3
dropped). Idea 1 first, TPM + PIN last. Typing is never counted. Work only
on real improvements that can become PRs. Owner's topic order: NVIDIA in
the boot image, Hyprland start, wallpaper, Quickshell / "desktop first",
then the password page itself.

**The "rebase" is done by the owner's own update.** `~/omarchy` was pulled
to a81b43d (12:28) and 03326da51 (13:36); `omarchy-dev` went r8827 →
04b97e9 (12:31, UKI rebuilt) → a81b43d (12:41) → 7f322c4 (13:36). Boot
13:34 ran `~/omarchy` a81b43d + `omarchy-dev` a81b43d, a matched pair.
No splash file changed after 04b97e9. `origin/quattro` is 12 commits ahead
now; not pulled, to keep the session and the boot package on the same commit.

**The updated splash deletes `answering` and `result` after the unlock**
(`default/splash/plymouth`, `rm -f "$run/request" "$run/result"
"$run/answering"`). Enter therefore has no timestamp any more. boot-row.py
estimates it (root mounted − 2.1 s) and marks those cells "~". Files left
in `/run/omarchy-splash` at 13:34: `starting` 5.01, `ready` 7.89,
`last-request` 7.93, `stopping` 45.54 (s after kernel start).

**What happens after Enter (13:34, owner's setup, all tests reverted):
~16.8 s to the desktop.**

| Step | Time | What it is |
|---|---|---|
| Unlock | ~2.1 s (est.) | argon2id stretches the password (t=7, 1 GiB, deliberately slow), then root mount |
| Root → greetd | 2.84 s | initramfs ends; systemd starts (~1 s before the first unit), tmpfiles 0.31 s, journal-catalog + update-done (only after a package update), logind, `omarchy-splash-hold` 0.10 s, `omarchy-splash-stop` **0.51 s**, greetd |
| greetd → Hyprland | 1.27 s | greetd → `omarchy-login` → uwsm → `start-hyprland` |
| Hyprland start → ready | 2.94 s | took the GPU after 0.57 s, then 2.37 s to "ready" (connector probes incl. the phantom DP-2 again, config) |
| Shell → cover gone | **7.66 s** | shell blocked on the portal until +1.87 s, loaded at +2.55 s, then **5.1 s** until the cover was gone (wallpaper, plugin scans, Station bar, reel; 0.62 s fade) |

~~The black screen is ~6.6 s~~ (corrected the same day): the updated splash
hands its last picture to Hyprland (`AQ_SPLASH_ADOPT=1`; `omarchy-splash-hold`
held card2 from 45.28 until Hyprland took it at 47.66), and Hyprland keeps
that picture until the startup cover is opaque, for 5 s at most
(`docs/boot-splash.md`, "The picture"). Cover loaded at 52.15, 4.5 s after
47.66, so the logo + bar most likely stayed on screen with no black. The
owner will check by eye at the next boot.

Splash logs of 13:34 (`/run/omarchy-splash/session.log`, read once): seatd
started at ~5.0 s; sway got its seat 0.68 s later; Quickshell's lines carry
no times there (its timed log is `runtime/quickshell/by-id/*/log.qslog`).
At the stop, `ui-launch: can't create /dev/null` and `session: line 250: rm:
not found` (the splash runs on the deleted initramfs after switch_root), so
`ready` is never removed. Harmless for timing; maybe worth an issue later.
`omarchy-boot-marks.service` now also copies these logs to
`/var/log/omarchy-boot-marks/<boot id>/` (needs a reinstall by the owner).
`systemd-analyze critical-chain greetd.service` (13:34): splash-stop @2.160s
+505ms ← splash-hold @2.061s +95ms ← logind @1.939s +119ms ← basic.target
@1.912s ← … ← tmpfiles-setup @1.378s +309ms ← local-fs.target @1.353s ← zram
@1.02s. `linux-modules-cleanup` 984 ms and NetworkManager 954 ms are not on
the chain.

**The shell's reveal gates** (`shell/services/BackgroundIntro.qml`): the
cover goes only when the wallpaper is ready (`finishStartup` →
`startupMediaReady`), `desktopReady` (no plugin reload, no registry
`scanning`, a bar exists), and two frames were drawn. A measurement-only
patch now logs each gate (`prs/omarchy/measure-startup-gates.patch`, applied
in `~/omarchy` with the cover marker patch); boot-row.py prints them with
`-v` as "shell gates". Autostart (`default/hypr/autostart.lua`) still
starts browser prewarm, drive automount and the post-boot hook after a blind
`sleep 2`, i.e. in the middle of the shell's load (A4).

**NVIDIA: the truth on this laptop.** The owner asked whether some machines
need the NVIDIA driver early because their screens are on the NVIDIA card.
Yes, and it can be checked:

- Here: GTX 960M is PCI class **0x0302 "3D controller"**, not `boot_vga`, and
  has **no DRM connectors at all**. Every output (eDP-1, HDMI-A-1..3,
  DP-1..2) is on the Intel GPU (`card2`). So loading NVIDIA in the boot image
  gives nothing here: no screen can use it before the root filesystem is up.
- Machines that do need it: desktops with the monitor on the NVIDIA card,
  laptops with a MUX in dGPU mode (NVIDIA is `boot_vga`), and hybrids whose
  HDMI/DP is wired to the NVIDIA GPU (the card then has connectors).
- **Upstream already has this.** PR **#16848** (SergeiAug, open) drops the
  NVIDIA early-load only when every signal agrees: NVIDIA's DRM card has no
  connectors, NVIDIA is not `boot_vga`, the other GPU's driver can be loaded.
  Others posted positive (IdeaPad S540 + MX250) and negative (Zephyrus G16,
  HDMI on the dGPU: keeps NVIDIA) cases; the motivation there is image size
  (270 of 301 MB). PR **#8263** (edbron) does the same for hibernation, but
  its rule ("any non-NVIDIA GPU present") breaks desktops whose CPU has an
  iGPU and whose monitor is on NVIDIA (danbunnell, 2026-11-17), exactly the
  owner's worry. #16848's connector check is the safe one.
- What we can add: **boot-time numbers**, which neither PR has. TEST 1 on
  this laptop: image 259 → 88 MB, loader −2.5 s, password box −1.2 s. A
  dry run of #16848's `omarchy_hooks.conf` on this machine was blocked by the
  sandbox; the owner can run it (milestone.md). Posting a comment needs the
  owner's go-ahead.

**TPM + PIN: why Omarchy doesn't do it (yet).** It is in progress upstream,
opt-in only: issue **#15798** "Opt-in TPM2 auto-unlock for the LUKS root
(systemd-cryptenroll), without changing the default", PR **#15709** "Add
omarchy-drive-tpm", PR **#20208** "Make `omarchy drive tpm enroll` boot an
encrypted root unattended". Related: #2592 (90 s delay on machines without
a TPM), #5087 (TPM2 units failing at boot), PR #12106 (broken PCR units
rebooting). Reasons it is not the default, from these threads and F21: it
needs the systemd initramfs (`sd-encrypt`) while Omarchy's splash is built
on the busybox `encrypt` hook; without Secure Boot a TPM unlock protects
little; firmware/kernel updates change PCRs; and many machines have
broken or missing TPMs.

**Boot image kinds** (`docs/boot-splash.md`, `/etc/mkinitcpio.conf`): Arch's
own default is a **systemd** initramfs (`base systemd … sd-vconsole`).
Omarchy's x86 baseline (`00-omarchy-hooks.conf`) is a **busybox** one:
`base udev keyboard autodetect omarchy-splash microcode modconf kms keymap
consolefont block encrypt filesystems fsck omarchy-snapshot-overlay
omarchy-restore`. The reason is written in Omarchy's docs: "A systemd
initramfs has no `run_hook`, so the hook cannot run in one", so Apple
Silicon (systemd image) keeps Plymouth. The splash image is ~135 MiB
uncompressed (sway, seatd, Quickshell, Qt, XKB, fonts; software rendering,
no Mesa). TPM2 + PIN unlock lives in the systemd image (`sd-encrypt`), so
TPM and Omarchy's splash need a design change first.

**Secure Boot (recent upstream work):** Omarchy is moving machines from
Limine to systemd-boot (#21127, #21449), because Secure Boot needs a signed
boot loader. `omarchy-boot-secure` (sbctl + a signed systemd-boot, Omacom's
own CA next to Microsoft's keys) ships by default on x86_64 since #21472 and
is turned on with `sudo omarchy-boot-secure enable` (opt-in). Under Secure
Boot, Omarchy uses Type 1 entries, not
a local UKI. The PR text names Easy Anti-Cheat / Fortnite as one reason.
For us: our loader numbers are for Limine; a systemd-boot machine may load
the image at a different speed (to measure if the owner ever switches).

### F24. Can the unlock be 1 s, with a 30 s wait after 2 wrong tries? (2026-12-04)

The owner asked whether ~1 s unlock plus "2 wrong tries → wait 30 s" would
be good security. Short answer: **the 30 s wait adds almost nothing; the
password's length is what protects the disk; 1 s instead of 2 s is a small
loss.**

- **Today:** argon2id, 1 GiB memory, 4 lanes, time cost 7 → ~2.1 s. That is
  cryptsetup's default target (`--iter-time 2000`); Omarchy's installer
  calibrates to exactly that (`install/provisioning/luks-rekey.sh`,
  `iter_time 2000`, `memory 1048576`). The right 1 s setting keeps 1 GiB and
  drops the passes 7 → 3 (~1.0 s: argon2id timed at 3 vs 7 passes on this
  CPU, 3.68 vs 7.70 s with the reference `argon2` tool, scaled to the 2.1 s
  boot unlock), so each guess is ~2.3× cheaper. **Careful:** plain
  `cryptsetup … --iter-time 1000` benchmarks to **565 MiB × 4 passes** here,
  ~3.2× cheaper, so set the values explicitly. (cryptsetup's benchmark on the
  busy desktop also claims 4 passes = 2 s at 1 GiB, which disagrees with the
  measured 2.1 s at 7 passes; `scripts/unlock-time.sh` measures the real one.)
  History: cryptsetup raised its default from 1 s to 2 s in 1.7.0 (2015).
  **Owner's decision (2026-12-04): go to 1 s on this laptop after the
  baseline, and propose it to the team** (`proposal-unlock-1s.md`).
- **The real threat is offline.** A thief copies the disk (or only the LUKS
  header) and guesses on their own GPUs. The boot prompt is never used, so a
  lockout there does not exist for them. Without a TPM, a lockout cannot be
  enforced: the header is plain data. (A TPM can: it counts wrong PINs in
  hardware. That is why BitLocker allows short PINs; proposal Idea 2.)
- **Attacker speed (estimate):** hashcat Argon2id on one NVIDIA L40S
  (mimi89999's benchmark) moves ~250k–325k MiB-passes/s. With 1 GiB × 7
  passes that is **~35–45 guesses/s per GPU today**, ~80–105 at a 1 s
  setting. Scaled from 64–256 MiB rows; not measured at 1 GiB.
- **Average time to guess (half the space), one GPU, today vs 1 s; rented at
  ~$1 per GPU-hour:**

  | Password | Bits | Today (2 s) | 1 s setting | Rent today vs 1 s |
  |---|---|---|---|---|
  | Common / leaked password (15 M list) | 24 | 2.2 days | 22 hours | ~$52 vs ~$22 |
  | 6 lowercase letters | 28 | 45 days | 19 days | ~$1,100 vs ~$460 |
  | 6 letters + digits, mixed case | 36 | 22 years | 10 years | ~$200k vs ~$85k |
  | 8 lowercase letters | 38 | 83 years | 36 years | ~$725k vs ~$310k |
  | 4 random words | 52 | 1.4 M years | 0.6 M years | ~$13 bn vs ~$5 bn |
  | 10 letters + digits, mixed case | 60 | 330 M years | 140 M years | absurd |

  A rented farm of 100 GPUs divides the time by 100 (cost stays the same).
- **At the boot prompt** (online), a 6-letter password already takes ~11
  years without a lockout (2.2 s per try); the lockout makes it ~84 years. No
  attacker would use the prompt either way.
- **Comparison:** halving the unlock time costs ~1.2 bits. One extra random
  lowercase letter adds 4.7 bits (26×); one extra random word adds 12.9
  bits. Password length matters far more than the stretching time.
- **Verdict:** not a PR (it's a security default; Omarchy follows
  cryptsetup's). For the owner's own disk, 1 s is reasonable **only with a
  strong password** (e.g. 4+ random words or 10+ mixed characters). With a
  short password the disk is weak at 2 s too. If wanted, set the values
  explicitly (**not** `--iter-time 1000`, which drops the memory to 565 MiB,
  see above): `sudo cryptsetup luksConvertKey --pbkdf argon2id --pbkdf-memory
  1048576 --pbkdf-parallel 4 --pbkdf-force-iterations 3 <root partition>`
  (asks for the password; back up the header first with `cryptsetup
  luksHeaderBackup`). Full steps: proposal-unlock-1s.md §7. Saves ~1.1 s per
  boot. Not done.

---

## 6. Related Omarchy issues and PRs

| # | What | Relevance |
|---|---|---|
| #16482 | Issue: NVIDIA early-load bloats the initramfs on hybrid laptops | F3 |
| #16848 | PR (quattro) to skip NVIDIA early-load on hybrids whose NVIDIA card has no connectors (the safe rule) | F3, F23. Add our boot-time numbers (owner's OK) |
| #8263 | PR: stop NVIDIA early-load on hybrids for hibernation; its rule breaks desktops with an iGPU | F23 |
| #15798, PR #15709, PR #20208 | Opt-in TPM2 unlock work, open | F23, Idea 2 |
| #19328 | Backport of the above to 4.5 | F3 |
| #20931 | DHH's rewrite of `omarchy_hooks.conf` (kms → omarchy-kms swap) | Reason #16848 conflicts |
| #18199 / PR #19394 | Shell waiting on power-profiles-daemon | Doesn't affect this machine |
| #19035 | "Use Files for other apps' Open and Save dialogs": the portal FileChooser config | F9 context |

---

## 7. Test changes of session 1: ALL REVERTED (2026-12-04 ~01:35, owner's request)

(History. What is live now, from the stock A/B tests of session 2: milestone.md, "Test changes on this machine".)

The owner ended the session and asked to put everything back to normal. Undone:

| Test | Change | Reverted with |
|---|---|---|
| 1 | `/etc/mkinitcpio.conf.d/zz-test-no-nvidia-early.conf` | removed + `omarchy-boot-rebuild` (NVIDIA back in the boot image) |
| 2 | `/etc/modules-load.d/nvidia-580xx-utils.conf` → `/dev/null` | removed |
| 3 | Mesa-only EGL drop-in for Hyprland | drop-in dir removed, `daemon-reload` |
| 4 | browser prewarm `sleep 10` drop-in | drop-in dir removed, `daemon-reload` |
| 5 | Hyprland debug logs | removed earlier |
| 6 | `video=DP-2:d` (`zz-test-no-phantom-dp2`) | `omarchy-boot-cmdline unset` + the same rebuild |
| 7 | qtengine `dialogTheme: ""` | `config.json.before-test7` moved back (`xdgdesktopportal`) |
| 8 | F11 logs in ~/omarchy + owed `--verbose` drop-in | `git -C ~/omarchy checkout -- shell/`; drop-in removed |
| 9 | UEFI boot manager timeout 0 | `efibootmgr -t 1` |
| 10 | A2/A1 prototypes in ~/omarchy | same `git checkout` (clean patch kept in `prs/omarchy/`) |
| B1 | patched quickshell, `//@ pragma DiskCache` | done right after the test; vfs mirror in `/run/user/1000/quickshell` removed |
| — | reel off the bar | put back at `bar.layout.center[0]` from `backups/config/reel-bar-entry.json` (pre-restore copy not kept; `backups/config/shell.json.owner-current` = the no-reel version) |

Not undone: **CSM off** (a BIOS setting the owner changed; it fixed the
blurry logo and saved ~6 s) and the Limine timeout (never changed, still 1).
Expect the next boot to be slower again (NVIDIA image, DP-2 probe, portal
wait), roughly like the TEST 6-era boots before tests 7–10.

Owner's config backups (2026-12-04 ~02:00, before any stock baseline):
`backups/config/shell.json.owner-live-2026-12-04` (live, with reel) and
`backups/config/hyprland-portals.conf.owner-2026-12-04` (Strata file chooser).

Kept in this folder: docs, scripts, `prs/` (patches; reel branch
`perf/lazy-panel-content` not pushed; quickshell build in
`prs/quickshell/src-check`, ~230 MB, can be deleted any time).

Omarchy rules to follow when changing boot settings (from `~/omarchy/AGENTS.md`):
change the kernel command line only with `omarchy-boot-cmdline set/unset`,
rebuild only with `omarchy-boot-rebuild` (never `limine-mkinitcpio`
directly), and use pkexec with a reason when there's no terminal.

## 8. Candidate fixes, ranked

See **[pr-candidates.md](pr-candidates.md)**, the only maintained list. (The
table that was here duplicated it and had gone stale, e.g. TEST 7 "boot
pending"; removed 2026-12-04.)

### F25. Incident: my gate-log patch broke the shell at boot (2026-12-04 15:51–16:58)

`prs/omarchy/measure-startup-gates.patch` added an `onBackgroundReadyChanged`
handler to `shell/services/BackgroundIntro.qml`, which already has one (line
135). QML refuses a handler set twice ("Property value set multiple times"),
so the shell failed to load at every boot from 15:51 on. The owner saw a black
screen with only a cursor after the cover's bar filled, and no keybindings.
`omarchy-launch-shell` gave up after 6 relaunches. `qmllint` did not catch it.

Fixed 16:58: the file reverted (`git checkout`), the shell relaunched through
Hyprland (`hyprctl eval 'hl.exec_cmd("omarchy-launch-shell")'`); it loaded and
the cover's marker logged reveal + gone. The cover marker patch is fine and
stays. **The four boots 15:51, 15:54, 16:18, 16:20 are not usable as the
stock baseline** (no shell). Lesson: load any changed shell QML for real
(start the shell from the edited tree) before asking the owner to reboot.
The gate patch must be redone by adding the log line inside the existing
handler, then tested live.

Prevention (17:10): `scripts/preflight.sh` (restart the shell from the tree the
next boot runs; PASS only on "Configuration Loaded", no ERROR, cover gone;
passed on the current tree) is now required before any reboot request;
`scripts/recover.sh` is the one-command recovery from a text console.

### F26. After A2: the two gates left in the shell (2026-12-04 ~17:45, stock)

A2 cold A/B: −0.72 s (timings.md §A). What holds the reveal now (warm sims, extra
log lines in `Background.qml`, both inside existing handlers, preflight PASS):

- **Plugin scans:** 3–4 registry scans at startup (`shell.qml` rescan, the
  `watcherReaper.onExited` rescan, a queued one). Each sets `scanning`, which
  makes `desktopReady` false. Last scan ends +2.6 s cold / +1.7 s warm. (A1)
- **Wallpaper decode, two screens:** background plugin created +0.8 (warm),
  first screen decoded +1.75, second +2.2, then ready. Qt decodes pixmaps on one
  reader thread, so the two screens (eDP-1 1920×1080 @1.25, HDMI-A-2 1920×1200)
  decode one after the other. The theme wallpaper is a **5120×2880 WebP**:
  `magick` decodes it in 0.29 s idle vs **0.066 s** for a 2133×1200 copy (4.5×).
  So a screen-sized copy (A2b) should cut ~0.7–1.0 s of this gate at boot.
- The gates are nearly tied (scans +2.6, wallpaper +2.75 cold), so **A1 and A2b
  each alone show little in the total; together est. ~1.0–1.2 s** (shell →
  desktop ~3.4 → ~2.2 s). Each gate's own time is logged, so a one-variable A/B
  still shows each fix's effect on its own gate.

**F26 update (17:30–17:42): A1 and A2b built.**
- A1: `PluginRegistry.scannedOnce`; the reveal waits for the first scan only.
  Warm: desktop ready +1.7 → +0.75 s.
- A2b, first try (one copy covering all screens) failed on this laptop: the
  eDP is rotated (transform 3) at scale 1.25, and Qt draws it at the next whole
  scale (devicePixelRatio 2), so its decode size is 1728×3072, taller than the
  5120×2880 wallpaper (today it decodes the full 5120×2880 for that screen).
  Fix: one copy per screen, named by the screen's decode size, cut to what it
  shows (centre crop, as PreserveAspectCrop), at most the screen's real pixels
  from Hyprland's scale (1080×1920, owner's point). The HDMI copy is 1920×1200.
- Warm sim (A1 + A2b): cover gone 2.31–2.43 s (A1 only: 2.77–2.96). Both screens
  report "decoded" at the same moment (+1.6 s), so warm the main thread is now
  the limit, not the decode; the cold-boot gain should be larger (decode under
  boot-time load).
- recover.sh now also restores `bin/omarchy-launch-shell`.

**F26 failure review (owner's question "where can this not work?", 17:45).**
Fixed now:
- Copies were q95 lossy and stay on screen the whole session → **lossless**
  WebP (1920×1200: 1.6 MB, decode 0.081 s vs original 0.29 s; q95 was 0.062 s).
- Returning to the login wallpaper mid-session could swap original → copy
  under a transition → copies **retire** once any other wallpaper is shown
  (`onDisplayedBackgroundChanged`, new handler, only one in the file).
- Docked/undocked: one make deleted the other setup's copies → copies of the
  current wallpaper are kept for every screen size seen.
- Key used whole-second mtime → nanoseconds (`%.9Y`).
- A killed make left `.making-*` files → removed after 10 min.
- Screen rotation/scale/swap → remade 15 s after the change (`onScreenSizeChanged`);
  until then that screen loads the original (never stretched, just not faster).
Tested live: wallpaper next → copies for the new one made 15 s later, old ones
removed; set back → same. Rotation/scale change not tested live (would change
the owner's screens).
Known limits (fine, no regression):
- First login after a new wallpaper, new screen or new scale: original decode
  (today's speed), copies made at that login.
- Video wallpapers: no copies (OWE draws them).
- A wallpaper the same size as a screen's need: no copy (saves nothing).
- No Hyprland scale (another compositor): copy = what Qt draws (bigger, correct).
- Lock screen: still loads the original (separate path, unchanged).
A1 risks to check:
- If the first plugin scan returns nothing (script error), the reveal no longer
  waits for later scans; the `bar` gate still holds it (5 s cover timeout).
- **Owner's setup (third-party Station bar):** widgets could appear just after
  the reveal instead of before it. Check on one owner-setup boot.

### F27. A1 + A2b cold boots: the wallpaper now waits for the main thread (2026-12-04 17:52–17:53, stock)

- shell_to_cover_gone 3.18 / 3.29 s (A2 only: 3.35 / 3.43): −0.16 s.
- Desktop ready +1.51 / +1.54 s (A1: no longer the last scan at +2.6 s).
- Background plugin created +1.53 / +1.56 with 2 screen copies; wallpaper decoded +2.56 / +2.67.
- Both screens log "decoded" with the same timestamp, 1.05–1.1 s after creation. The copies
  decode in ~0.06 s each, so the status change is waiting for the main thread. Shell log in that
  window: plugin scanner loading local-models / remote-session / image-picker, idle service
  ready, polkit agent registered, idle state lines. Disk is an SSD (sda, ROTA 0), not the cause.
- Note: lossless copies are larger than the source (1.2 MB + 1.6 MB vs 0.56 MB webp); read
  cost on SSD is small, but a q95 copy would be ~5x smaller if it ever matters.
- Next: A4 (create the wallpaper and bar first, the rest after the reveal) and B1 (QML cache)
  attack that main-thread second directly.

### F28. What holds the wallpaper after A1 + A2b (2026-12-04 ~18:00-18:25, warm sim, stock)

- **Browser prewarm is no longer in the window on stock.** Cold boot 17:53: Chromium
  scope started at shell +3.3 s, after the reveal (+2.68). Only drive automount
  (+2.0) and the post-boot hook land inside. A4's "move the `sleep 2`" part has
  nothing to gain on stock now (it did on the owner's slower setup, F8).
- **Per-thread CPU** (/proc sampling): Qt's single image thread (QQuickPixmapReader)
  busy 0.68 s from +0.9 to +1.8 s, though Qt decodes each copy in 40-50 ms
  (measured in a scratch Quickshell: original 5120x2880 at screen size 140-190 ms,
  lossless copy 40-50, q95 webp 25-34, jpg 17-19, png 51-59).
- **Each screen's wallpaper was decoded twice** (QT_LOGGING_RULES qt.quick.image):
  first decode done ~+1.05 s, then at +1.39/+1.43 both released and decoded again.
  Cause (reproduced in a scratch shell): Qt reloads a window's images when Wayland
  first sets the window's scale (eDP-1 window dpr 2 -> 1 -> 1.25; HDMI 1 -> 1). At
  login that comes ~0.5 s late, after the decode; a decoded wallpaper (8-9 MB) is far
  over Qt's 2 MB cache for unreferenced images, so it is evicted and decoded again.
  **Fix (A2d, built):** a windowless Image per screen in the background plugin root,
  same URL/size/fillMode, shares the decode and keeps it cached through the reload
  ("loaded from cache" at +1.34/+1.38). Released once `ready`. Warm total unchanged
  (the main thread is later still); cold and first-login-without-copies may differ.
- **Then the main thread is the limit:** "wallpaper decoded" logs on the first frame
  after the image is ready, +1.64 s. Holding back every service but the background
  gives 1.78 s warm (vs 2.35-2.41). Per group: dock ~0.2 s, notifications+polkit
  ~0.15 s, lock ~0.03, media+battery ~0, idle/remote-session/local-models/nightlight
  + 4 kept panels ~0.12. **A4 built** as manifest key `afterStartup` (patch
  prs/omarchy/A4-after-startup-plugins.patch): warm 2.29-2.32 s.
- **Lock preload decodes the full original at +1.61 s** (`?lockv=0`, 5120x2880 ->
  1920x1200, 140-190 ms on the image thread) because the desktop now shows a copy,
  so `stillCacheEntry` no longer matches. Small; fix later as part of A2b (hand the
  lock the copy).
- Notifications keep their per-screen windows mapped by design; polkit builds its
  hidden dialog window at start (a lazy window would save some of ~0.15 s but touches
  authentication code). Dock is on screen at login ("first-app" default): deferring
  it is a look decision (owner).

**F28 update (~18:24).** Owner: dock may appear after the desktop → `afterStartup` on
omarchy.dock (warm 2.01–2.12 s). The lock's stray `?lockv=0` decode was not caused by
A2b: a QML binding glitch in lock/Service.qml (`source` read the `desktopOwnsOutput`
property stale when the new path arrived; a debug line showed both screens "pending
true" right after). Made it a function → 0 stray requests. Moving the signature
assignment before the path did NOT fix it (tried, reverted). Also: the lock now shares
the desktop's copy (stillCacheEntry → sourcePath), checked with `omarchy-shell lock
preview` ("loaded from cache").

### F29. Cold A/B of A2d + A4 + A5 (2026-12-04 18:27 / 18:29, stock): −0.44 s

- shell_to_cover_gone 2.82 / 2.78 s (was 3.18 / 3.29). Wallpaper decoded +2.18 / +2.14
  (was +2.56 / +2.67), 0.57 s after the background plugin is created (was 1.05).
- The shell sees the cover's socket close ~1.0 s after the cover logs "gone" (17:52 boots:
  same instant). Warm sampling: the cover process exits +0.07 s; the shell's main thread is
  busy +0.34..+0.73 s and its QML compile thread from before the reveal: the later plugin
  scans A1 moved after the reveal. endStartup waits for that, so `afterStartup` plugins (the
  dock) start ~1 s after the desktop. Not visible in the metric; worth tightening later
  (e.g. make later scans cheaper or start held-back plugins on the "reveal" itself).

### F30. A3: the portal wait is qtengine's, and the fix belongs there (2026-12-04 ~18:35-18:45)

- Stock boots 18:27/18:29: portal up 0.83-0.85 s after shell launch; cover "Configuration
  Loaded" 0.21 s after it, shell 0.55 s after it. Same pattern as F9.
- Launcher route (`QTENGINE_CONFIG` copy without dialogTheme) **rejected**: the variable is
  inherited by everything the shell starts (Util.execDetached only scrubs MALLOC_CONF;
  Quickshell.execDetached, DesktopEntry and ~dozens of Process blocks pass env on), so
  apps launched from the dock or menu would lose portal (Folio) dialogs. Also a copy would
  not follow live edits of qtengine's config (it has a ConfigWatcher).
- qtengine source (kossLAN/qtengine, tag 0.2.4 = Omarchy's package): `PlatformTheme`
  ctor → `loadDialogTheme()` → `QPlatformThemeFactory::create("xdgdesktopportal")`;
  the dialog theme is used only by usePlatformNativeDialog / createPlatformDialogHelper.
- Lazy creation on first dialog: **breaks the first dialog** (qml runner FileDialog: 0
  OpenFile calls vs 2 stock). Cause: QXdgDesktopPortalTheme asks for the FileChooser
  version asynchronously at creation and uses the portal only once it is known.
- **Fix built:** portal not on the bus → async StartServiceByName + QDBusServiceWatcher,
  create the theme when it registers; else create at once; a dialog before that creates it
  on the spot. Quickshell (empty config, portal stopped) 0.29-0.39 → 0.14 s; dialogs go to
  the portal in every case (2 OpenFile calls, portal running and portal stopped at start).
- Cold-boot test setup: plugin at ~/.cache/omarchy-boot-test/qtengine/platformthemes/,
  TEST-ONLY `QT_PLUGIN_PATH` line in bin/omarchy-launch-shell (shell, cover and the apps
  they start). Verified in /proc/<pid>/maps.

**F30 result (cold boots 18:47 / 18:48, stock):** shell_to_cover_gone 2.34 / 2.33 s (was 2.82 /
2.78, −0.47 s). Cover "Configuration Loaded" +0.55 s after launch (was +1.05), shell +0.95
(was +1.39), both before the portal (+1.13 / +0.94). Test plugin confirmed in the shell's
/proc maps; no "Failed to load dialog theme", no shell errors.

### F31. B1 again, on today's stock shell (2026-12-04 19:00–19:12)
- Omarchy's quickshell recipe (omarchy-pkgs `pkgbuilds/quickshell`) is unchanged
  since F19 (same commit 2b4501a, same two patches, pkgrel 15). PR #1049 rebuilt on
  top with the package's own flags (makepkg CFLAGS/LDFLAGS + LTO, RelWithDebInfo,
  stripped): 5.99 MB vs the package's 6.00 MB. cli11 and vulkan-headers are no longer
  installed; built against copies in the scratch folder (CLI11 v2.5.0, Vulkan-Headers
  v1.4.363 to match the loader). Test binary on the SSD:
  `~/.cache/omarchy-boot-test/quickshell/quickshell`, put first on PATH by a TEST line
  in `omarchy-launch-shell` (cover and shell both use it).
- The system quickshell only warns "Unrecognized pragma DiskCache" and loads normally,
  so the Omarchy side is safe with an old Quickshell.
- Cache works: first run 12 "different content checksum" (files changed since F19)
  and rewrote them; later runs 0 cache errors.
- Behaviour snapshot (plugin list, layer surfaces idle / menu open / notification,
  lock status) identical under both binaries. Polkit agent, idle service, background
  plugin, reveal: once each (no duplicated singletons; F19's worry was the Station
  plugin outside the shell dir).
- Warm A/B on stock (A1–A5 + A3 in), alternating, cover gone after launch:
  system 2.10 / 2.12 / 2.02 s, patched **1.95 / 1.99 / 1.96 s (~−0.11 s)**. Desktop
  gate +0.83 → +0.72, wallpaper decoded +1.38 → +1.25.
- New warnings with the PR: 33 per start, "Module path …/vfs/…/qs/plugins/<name> is
  outside of the config folder" (the scanner sees the mirror paths). Harmless here;
  to mention on PR #1049.
- The vfs mirror lives in /run/user (tmpfs), so it is rewritten at every boot; mtimes
  come from the content hash, so the .qmlc files stay valid. Writing it is part of what
  a cold boot measures.
- Cold boots 19:14 / 19:16 (stock + A1–A5 + A3 + B1): shell_to_cover_gone 2.34 / 2.33 →
  **2.28 / 2.28 s (−0.06 s)**. The cache was fully used (patched binary running, 0 .qmlc
  rewritten at boot, 0 cache errors). Shell loaded −0.12 s (+0.96 → +0.85), but the desktop
  gate only −0.04 s (+1.13 → +1.09) and wallpaper decoded −0.06 s, so after the load the main
  thread still waits on other startup work. "Shell saw it close" lag halved (0.95 → 0.46 s).
  Small but real and consistent in both boots; kept in.

### F32. Second outside review + first profile of the phases outside the shell (2026-12-04 ~20:00–20:20, read-only)

Review asked: stop shell micro-optimizations, fix doc drift, check recover.sh, explain the
`hypr_ready` jump, fix the unlock-timestamp gap, and split the ~19.5 s outside the shell.
Doc drift fixed (timestamps, empty placeholder table, duplicate A5 → A11, B2 = A3's real fix,
hibernate struck, unsafe `--iter-time 1000` command, milestone status and live-changes list).
recover.sh now also removes the untracked A2b helper (copy kept) and moves
`~/.cache/omarchy-boot-test` aside (tested on a fake home). All numbers below are from boot
19:16 (stock + A1–A5 + A3 + B1) unless noted; s after kernel start.

**Kernel → password box (7.88 s)**
- 0 → 0.87 boot image unpacked ("Freeing initrd memory: 233748K", 228 MiB). `initramfs_async=0`
  is Omarchy's own default (migration 1784917531), so the unpack is not overlapped.
- 2.4 → 3.15 NVIDIA modules from the image (nvlink 2.64, modeset 2.90, nvidia-drm 3.15).
- i915 3.71 → fb0 5.01 (**1.30 s**, the phantom DP-2 probe, F7) → console 5.73 (0.72 s).
- Splash `starting` 5.03 (it waits for a KMS driver with a connected output, so it is gated by
  i915's probe) → `runtime` 7.84 → `ready` 7.88: **2.85 s** for seatd + sway + Quickshell to
  draw the box. Split not done yet (session.log + the splash's .qslog are kept per boot by
  omarchy-boot-marks).
- Image contents (estimate, no root; exact `lsinitcpio` of the UKI's `.initrd` needs pkexec):
  `nvidia.ko` 85.9 MB, GSP firmware 101 MB (`gsp_ga10x` 72 + `gsp_tu10x` 30; unused on
  Maxwell), splash binaries + libs + QML 135 MB uncompressed of which ICU data 31.6 MB is
  replaced by a stub (#21107) → ~103 MB, xkb/locale/libinput 1.8 MB, font 0.6 MB. zstd.
- After the unlock: resume check 13.027 ("PM: Image not found"; `resume=` is still on the
  cmdline although hibernation is ruled out) → btrfs mount 13.050, unmount 13.059, mount again
  13.066 (overlay/restore hooks) → systemd 13.304. **~0.28 s** from dm ready to systemd. No
  fsck work logged (btrfs).

**Root → greetd (2.79 s)**: root 13.05 → systemd 13.30 (0.25) → (userspace s) devices + zram
0.98 → local-fs 1.39 → tmpfiles 1.43–1.66 (0.24) → sysinit 1.69 → basic 1.76 → logind
1.78–1.89 → `omarchy-splash-hold` 1.90–2.10 (0.20) → `omarchy-splash-stop` 2.10–2.62
(**0.53**) → greetd 2.62. greetd is ordered after stop on purpose (sway must drop the
display before a compositor takes it; hold keeps the picture). Stop's time is the
`quickshell ipc` progress query (1 s timeout) + the sway exit poll in 0.1 s steps (F5, F22).
`~/hdd` (NTFS, 465 ms) is `nofail` and not ordered before local-fs.target: not on the path.

**greetd → Hyprland (1.28 s)**: PAM 0–0.06; user manager 0.10–0.42 (pcrextend 0.06,
user@1000 0.22); uwsm (Python) silent 0.47–0.715 (~0.25); **`systemctl --user daemon-reload`
0.725–0.858 (0.13)** (uwsm rewrites its drop-ins at every login); session targets
0.88–0.92; env preloader 0.93–1.28 (**~0.35**, sources the login env + env.d);
`start-hyprland` 1.28.

**Hyprland start → shell launch (2.94 s)**: took the display +0.57, then **2.37 s** with no
log line until Hyprland is ready (shell launched the same ms).
- At 10:44 / 11:25 (before the update) display → ready was **1.18 s**; from 13:34 on 2.37 s.
  gvfs, which starts during Hyprland's init, moved by the same +1.14 s, so the time is inside
  Hyprland before "ready", not in the shell launcher.
- Not the cause: packages (no hyprland / aquamarine / mesa / kernel change between 11:25 and
  13:34 in pacman.log), cmdline (identical; `video=DP-2:d` off in both), Omarchy commits
  28d0d07..a81b43d (36; only `tiny.lua` touches Hyprland config, unused here). Config shell
  calls during load: ~10 `io.popen` checks at 4–9 ms each warm (<0.1 s).
- **Lead:** at 12:23, between the two, the laptop panel (eDP-1) was set to rotated
  (transform 3) and scale 1 → 1.25 in the monitor panel (`~/.local/state/omarchy/monitors/
  settings`, mtime 12:23; `omarchy-system-login-monitors` ran at 12:23:20). Not proven.
  Every stock row has it, so the stock A/B rows are consistent with each other.
- Test (owner's OK, one boot each): Hyprland's debug log to stdout (journal timestamps;
  config only), and/or one boot with the panel unrotated at scale 1.

**Startup cover**: still needed. Hyprland holds the adopted splash frame only until the
cover's layer is opaque (≤5 s), and the cover carries the bar to the reveal. Its start
(+0.56 s) runs beside the shell's load, not on the path; its cost on the path is the 0.6 s
fade (A2c).

**Plugin scans (root cause)**: startup scans come from `shell.qml` (`pluginRegistry.rescan()`),
from PluginRegistry's own chain (initProcess → watcherReaper → `onExited` → `rescan()` after
starting the inotify watcher), and from rescans queued while one runs. Each is bash + find
over both plugin dirs. Root-cause idea: start the watcher before the first scan, so one scan
covers the race the second one closes. A1 only stopped the reveal from waiting for them.

**Unlock timestamp (Phase 2)**: the splash removes `answering` / `result` after the unlock
(`default/splash/plymouth`), `last-request` is written when the box shows (not at Enter), and
the splash's Quickshell logs nothing at Enter. Cleanest measurement-only option: one line in
`default/splash/answer` that also writes a file the splash never deletes (e.g.
`echo "$id $attempt" >"$run/answered"`, after the existing `answering` write);
omarchy-boot-marks already logs every file's mtime. It runs inside the boot image, so it
needs the omarchy-dev copy patched + `omarchy-boot-rebuild` (owner's OK). Not applied.

### F33. A7: NVIDIA out of the boot image, rebased onto today's Omarchy (2026-12-04 20:25–20:40)

- #16848 (SergeiAug, open) conflicts with #20931, which already swaps kms → omarchy-kms so
  nouveau's firmware stays out. What is left on a hybrid laptop is `nvidia.ko` (90 MB in the
  image) + the GSP firmware it declares (`gsp_ga10x` 75 + `gsp_tu10x` 30.5 MB, unused on
  Maxwell).
- Rebased change in `omarchy_hooks.conf`: #16848's checks (NVIDIA has a DRM card with no
  outputs, is not boot_vga, another GPU is present; unreadable device = keep) drop the early
  nvidia modules; the omarchy-kms swap stays, so i915 still loads early. Checked on fake
  layouts: only the hybrid-without-outputs case drops NVIDIA (desktop, dGPU-wired port, no
  card yet, mux/boot_vga, unreadable device all keep it). Omarchy's
  `mkinitcpio-hooks-test.sh` read the host's own /sys (failed on this laptop with the change);
  made hermetic (fake desktop GPU by default) + a hybrid case: 43/43 pass, and the new case
  fails on the old file.
- Applied 20:34 (`scripts/a7-apply.sh apply`, one pkexec; the first try stopped in its own
  listing step before changing anything). Both kernels rebuilt. linux-omarchy UKI
  **259,315,712 → 88,009,728 bytes**; `.initrd` 239 → 68 MB (51.5 MiB zstd, 135 MiB
  unpacked; before 337 MB unpacked). File diff: exactly the 4 nvidia modules, 2 GSP files
  and `drm_ttm_helper`. i915 + firmware, encrypt, splash unchanged. Listings: `experiments/a7/`.
- What is left in the image (unpacked): Qt6 libs + QML 43.9 MB, other shared libs 67.8 MB
  (systemd-shared 6.0, libcrypto 5.7, libstdc++ 2.8, glib/gio, harfbuzz, cairo, X11, curl…,
  mostly the splash's), quickshell/sway/seatd 7.7, kernel modules 7.7, ICU 5.6 (data is a
  stub), i915 firmware for every Intel generation 3.7, xkb/locale/libinput 1.9, font 0.6.
- NVIDIA after unlock: `60-nvidia.rules` + modules-load `nvidia-uvm` load it from the root
  (as in TEST 1, boot 21:47 on 12-03: "NVRM: loading"). Watch root → greetd: TEST 1 showed
  modules-load waiting on nvidia before sysinit (F5 / TEST 2).
- Preflight PASS 20:40. Next: 2 stock cold boots, compare with B1's 19:14 / 19:16.
- **Cold boots 20:54 / 20:57 (timings.md): −2.9 s excl. typing** (~30.41 → ~27.49 on the boot
  with the same firmware time). loader 4.65 → 2.49 / 2.48, kernel → password box 7.88 →
  6.05 / 6.28 (i915 now at 1.86 / 2.11 s instead of 3.71). Cost: root → greetd 2.77 →
  3.49 / 3.50. Critical chain: `systemd-modules-load.service +1.758 s` (nvidia-uvm, from
  `/usr/lib/modules-load.d/nvidia-580xx-utils.conf`, pulls nvidia.ko + GSP firmware off the
  SATA SSD) → sysctl → resolved → timesyncd → sysinit.target at +1.94 s after systemd started
  (19:16: +1.02). local-fs.target also +0.37 s later (shared disk). Shell 2.28 → 2.45 / 2.41.
  hypr_ready unchanged (2.93 / 2.96), so the 2.37 s Hyprland gap is not NVIDIA's early load.
- **A7b applied 21:00** (`scripts/a7b-apply.sh`, one pkexec): `/etc/modules-load.d/nvidia-580xx-utils.conf
  → /dev/null`. `60-nvidia.rules` already loads nvidia (modalias) and nvidia-uvm
  (`nvidia-modprobe -u`, setuid) in parallel, so nothing waits on it. Session 1's TEST 2 did the
  same on the owner's setup with 1 noisy boot (3.13 vs 3.55 s) and was called "no gain"; this is
  the clean retest on stock. Expected up to ~0.5–0.9 s off root → greetd. Undo:
  `pkexec bash "<project>/scripts/a7b-apply.sh" undo`. Preflight PASS 21:00.
- **A7b cold boots 21:03 / 21:05: root → greetd −0.35 s, shell −0.15 s (≈ −0.5 s).** NVIDIA still
  loads through udev (nvidia_uvm in lsmod, /dev/nvidia-uvm there). sysinit now waits on
  journal-flush (+0.64) and tmpfiles (+0.39), not modules-load. root → greetd is still ~0.35 s above
  the pre-A7 2.77: NVIDIA's ~190 MB read now shares the disk with early userspace.
- **Noise found on the way (lead A14):** kernel → password box was 0.3–0.4 s slower in both A7b
  boots with an unchanged image. Kernel-time i915 "Initialized": 1.86 (19:14 had nvidia first:
  3.72), 2.11, 2.44, 2.43. Same events in between each time; i915 is loaded by udev's coldplug in
  the initramfs, at no fixed point. /init starts at 1.30–1.54 (the HDD's partition scan, sdb,
  varies 1.18–1.44). Idea: put i915 (the iGPU's KMS module) in MODULES so `/init` loads it before
  udev starts, as nvidia was before A7. Could save 0.3–0.8 s and make it steady. Check first that
  omarchy-kms doesn't already do that, and that the splash waits on the DRM card, not a timer.
- **A14 checked and applied 21:10 (owner's go).** omarchy-kms only *adds* the iGPU modules to
  the image (`add_checked_modules`); nothing loads i915 explicitly. mkinitcpio's `/init` runs
  `modprobe -qab $MODULES` before udev (it already does it for `thunderbolt`, at ~1.58 s). The
  splash's `session` polls `/sys/class/drm/card*` every 0.1 s (`wait_native`), so an earlier
  card means an earlier sway. Test: `/etc/mkinitcpio.conf.d/zz-a14-i915-early.conf` with
  `MODULES+=(i915)` (`scripts/a14-apply.sh`, one pkexec), both kernels rebuilt, UKI
  88,009,728 → 88,012,800 bytes, `lsinitcpio -a`: `i915 [explicit]`. Same 4 "possibly missing
  firmware" warnings as A7's rebuild. This is the Arch Wiki's usual early-KMS setup. Risk to
  watch: i915's probe now runs before udev, so keyboard/touchpad modules start a bit later.
  Undo: `pkexec bash "<project>/scripts/a14-apply.sh" undo`. Preflight PASS.
- **A14 cold boots 21:11 / 21:12 (timings.md):** kernel side steady and earlier: i915 1.82 / 1.78,
  fb0 2.05 / 2.00 (i915 → fb0 0.23 s; before A14 1.3 s, when it shared the CPU with udev's
  coldplug), console 2.97 / 2.96, splash starting 2.94 / 2.93 (−0.3 to −0.85 s). Intel card is
  now card1 (was card2), nothing depends on the number (splash: "drawing on /dev/dri/card1").
  The splash's "runtime" mtime is the last write into sway/Quickshell's runtime dir, so
  starting → ready is sway + Quickshell startup: 3.25 / 1.61 s (earlier boots 2.75–2.85).
- **New lead: screens.** 21:12 was fast in both the splash (1.61) and Hyprland (took display →
  ready 1.34, the others 2.37). Both set up every connected screen at start. Ask the owner what
  was different (HDMI monitor on/standby, lid, cables). Fits the 12:23 rotation/scale lead for
  Hyprland. Next tests: one boot with the HDMI monitor unplugged, one with the panel unrotated.
- Owner (~21:17): in both A14 boots they typed the password on the top-row numbers without
  NumLock; nothing else differed. Not the cause: both boots had it, and typing comes after the
  box is up. Hyprland's log of the fast 21:12 boot saved to `evidence/hyprland/hypr-logs/2026-12-04_2112_fast.log`
  (the runtime copy is lost at shutdown). It skips card0 (NVIDIA, "not a KMS device": no CRTCs)
  but still maps libEGL_nvidia and holds 5 nvidia fds, so NVIDIA's EGL is not what made it fast.
  Need a slow boot's log to compare: save the log after every boot from now on.
- ~21:19 (owner's go): `omarchy.splash.debug` added for measurement (`scripts/splash-debug.sh on`,
  group `boot-test-splash-debug`, both images rebuilt, preflight PASS). sway's debug log with
  timestamps lands in session.log (saved by omarchy-boot-marks). The debug log itself may slow
  sway a little, so these boots are for where the time goes, not for the A14 number. Remove after:
  `pkexec bash "<project>/scripts/splash-debug.sh" off`.
- **Debug boot 21:21 (slow): the phantom DP-2 is the screens lead.** `omarchy.splash.debug` active.
  Kernel: i915 1.79, fb0 3.08 (1.29 s, like before A14; 0.23 in the A14 boots), and since
  `modprobe i915` runs inside /init, udev (touchpad 3.85) waited behind it. sway (start 4.06):
  `Found connector 'HDMI-A-2'` +0.244 → `Found connector 'DP-2'` +0.780 (**0.54 s probing DP-2**),
  test commit +0.857 → `Finalizing config` +1.999 (**first modeset of eDP-1 + HDMI-A-2, 1.14 s**),
  ui-launch +2.00, Quickshell surfaces +2.075, ready +2.18. Later "Atomic commit failed: Device or
  resource busy" on eDP-1 at +6.37 (prompt already up; likely fbcon or the password redraw).
  `probe-connectors.sh` ×3 (pkexec): **card1-DP-2 disconnected 537 ms every time**; DP-1 5,
  eDP-1 1, HDMI-A-1 4, HDMI-A-2 27, HDMI-A-3 72 ms. Every program that force-probes connectors
  pays it: the kernel's fbdev setup, sway (wlroots `drmModeGetConnector`), Hyprland (aquamarine
  scans all 6, and re-checks the 4 without a CRTC). Session 1's TEST 6 (`video=DP-2:d`):
  kernel → password box ~4.91, hypr_ready 1.68 (vs ~2.95). Hyprland logs of the fast 21:12 and slow
  21:21 boots (`evidence/hyprland/hypr-logs/`) are the same apart from input order (no timestamps).
- Ways out: (1) `video=DP-2:d` on this laptop: works (TEST 6) but local only, and it turns that
  port off for real (owner: is DP-2 a port they use?). (2) Upstream: drm/i915 issue, a disconnected
  DP port taking 537 ms per detect (AUX retries; needs `drm.debug` to show why). (3) Upstream idea
  A15: compositors' first scan with `drmModeGetConnectorCurrent` (no forced probe, the kernel just
  probed everything for fbdev) in wlroots and aquamarine. Needs checking why they force it.
- **Why DP-2 is slow (21:26, no reboot; `scripts/a15-probe.sh`, files in `experiments/a15/`).** drm.debug 0x106
  for one forced probe (547 ms): `intel_dp_detect [CONNECTOR:141:DP-2]` goes straight to DPCD reads,
  and `intel_dp_aux_xfer: AUX D/DDI D/PHY D: timeout (status 0x7d40023f)` ×32 (~8.5 ms each) →
  "Too many retries, giving up. First error: -110" for `drm_dp_dpcd_read`, then ×32 again for
  `drm_dp_read_dpcd_caps`, then "disconnected". i915 only tries AUX when the port's hot-plug
  (HPD) live status says something is there, so **DDI D's HPD reads high with nothing plugged in**.
  Encoders: DDI A = eDP-1, DDI C = HDMI-A-2 (the Lenovo), DDI D = DP-2 + HDMI-A-3 (both empty);
  DDI B = DP-1 + HDMI-A-1 (empty, 4–5 ms probes). The laptop's sockets (HDMI, mini DisplayPort) are
  most likely DDI C and B, so DDI D is probably not wired to a socket and its HPD pin floats.
  **That explains the random boots:** HPD low → probes instant (21:12: kernel fbdev 0.23 s, splash
  1.61 s, Hyprland 1.34 s); HPD high → every probe 0.54 s (kernel fbdev 1.3 s, sway +0.54,
  Hyprland ~+1.1). Saved for a bug report: `drm-debug-dp2.txt`, `i915_display_info.txt`,
  `i915_vbt.bin` (the BIOS's port table; decode with igt's `intel_vbt_decode`), `dp2-debugfs.txt`.
  Splash debug option removed in the same run (both images rebuilt 21:27).
- Upstream options for the end: (a) drm/intel kernel issue: "ASUS GL752VW (SKL): DDI D HPD
  floats, each DP-2 detect = 64 AUX timeouts (~0.55 s), at boot and in every compositor"; a fix
  could be a VBT/DMI quirk or not trusting HPD without a short-pulse/AUX sanity check. (b) A15b,
  wlroots + aquamarine: first scan with `drmModeGetConnectorCurrent` (helps every machine with a
  slow port). Locally `video=DP-2:d` is safe if DDI D has no socket (owner never plugs anything
  there), but it is not a PR. **Owner (~21:30): no `video=DP-2:d`** (not upstream).
- **A15b, read the compositors' code (~21:35; wlroots master, aquamarine main bc837c9f16).**
  - wlroots `scan_drm_connectors()` (backend/drm/drm.c ~1834): one `drmModeGetConnector` (forced
    probe) per connector at start: the splash's +0.54 s. Changing that is a design question for
    wlroots (a fresh probe at start is on purpose); an issue/discussion, not a quick PR.
  - aquamarine force-probes every connector **twice** at start: `gpuNumBuiltinPanels()` (called per
    GPU in `scanGPUs()`, only to count connected LVDS/eDP/DSI panels) and then `scanConnectors()`
    (from `recheckOutputs()`). With DP-2's HPD high that is ~1.1 s: matches Hyprland's
    took-display → ready 2.37 vs 1.34 s. A forced probe only happens for the DRM master, which
    the compositor is.
  - Patch `prs/aquamarine/A15b-builtin-panel-count-without-forced-probe.patch`: read the type with
    `drmModeGetConnectorCurrent` (no probe) and force-probe only built-in panel types (~1 ms).
    Same result, −0.54 s whenever a port is slow. libdrm calls compile; not built or booted yet
    (needs a patched aquamarine test build, like B1).
- **A14 is mixed on this laptop (found ~21:37).** With i915 in MODULES, `modprobe i915` inside
  /init only returns after fbdev's first probe of all connectors, so on HPD-high boots /init, udev,
  input drivers and the splash all wait the 1.3 s. Splash "starting": before A14 (4 boots, all
  HPD-high: i915 → fb0 1.28–1.31 s) 3.20–3.79; A14 HPD-low 2.94 / 2.93; A14 HPD-high (21:21) 4.06.
  So: −0.3 to −0.85 s when DP-2 behaves, about +0.3 to +0.85 s when it doesn't. On machines without
  a slow port A14 should simply help. Idea A14b: keep early loading but let it run alongside udev
  (kernel option `driver_async_probe=i915`), or undo A14 here. Needs the owner's choice.
- **A14b applied 21:40 (owner's go): `i915.async_probe=1`**, not `driver_async_probe=i915`: for a
  module, the kernel's `do_init_module()` still runs `async_synchronize_full()` unless the module
  itself asked for async probing, so only the per-module `async_probe` option lets `modprobe i915`
  return at once. The image's kmod `modprobe` passes it from the kernel command line. Group
  `boot-test-i915-async` (`scripts/a14b-apply.sh`), both images rebuilt, preflight PASS. Watch:
  "Run /init" → udev/input drivers no longer wait for fb0; splash "starting" vs fb0; and whether
  the DP-2 pin was high (i915 → fb0 ~1.3 s) or low (~0.23 s) in each boot. Undo:
  `pkexec bash "<project>/scripts/a14b-apply.sh" undo`.
- **A14b cold boots 21:45 / 21:46 (timings.md): −0.7 s excl. typing** (password box 6.10 / 5.99), both in
  the slow DP-2 case (i915 → fb0 1.34 / 1.37). `modprobe i915` now returns at once (USB keyboard
  1.80, before fb0), but other module loads (intel-lpss 3.17, touchpad 3.50) still wait for i915:
  `do_init_module()` of any module without `async_probe` runs `async_synchronize_full()`, which
  waits for every async probe in flight, i915's included. So in the slow case the remaining cost is
  DP-2 itself (fix upstream: A15). Keep A14 + A14b. For Omarchy, a PR would add i915 (and xe /
  amdgpu, the boot GPU's KMS module) to MODULES with `<module>.async_probe=1`.
- **A15b test build (21:54, owner's go).** Omarchy ships aquamarine 0.16.0-1.3 with 6 patches
  (omacom/omarchy-pkgs `pkgbuilds/aquamarine`, incl. `aq-splash-adopt.patch`). Built exactly that
  (tarball + all 6 patches, sha256 match the PKGBUILD) + the A15b patch (applies at offset 10) + two
  TEST-ONLY log lines: `drm: BOOT-TEST panel count for <gpu> took N ms` and `drm: BOOT-TEST
  scanConnectors for <gpu> took N ms`. hyprwayland-scanner v0.4.6 built locally (not installed).
  Library in `~/.cache/omarchy-boot-test/aquamarine/lib/` (soname libaquamarine.so.15, same as
  the system's); Hyprland gets it through `~/.config/uwsm/env.d/90-boot-test-aquamarine`
  (`LD_LIBRARY_PATH`, only if the file exists). `LD_LIBRARY_PATH=… ldd Hyprland` resolves to it.
  recover.sh now removes the env file too. Preflight PASS (shell only; Hyprland loads it at login).
  Expect: panel count ~1–5 ms (was a full forced probe, ~0.54 s with DP-2's pin high);
  scanConnectors ~0.54 s on slow-DP-2 boots, ~0.1 s otherwise.
- **A15b cold boots 21:57 / 21:59 (both slow-DP-2): Hyprland took display → ready 1.75 / 1.73 s,
  hypr_ready 2.34 / 2.34 (was 2.96–3.00): −0.63 s.** Logs: panel count 0 ms both times;
  scanConnectors 641 / 640 ms (the remaining forced probe, DP-2's ~0.54 s inside it). Logs in
  `evidence/hyprland/hypr-logs/*_a15b-*.log`. Next possible step (discussion upstream, riskier): first scan from
  the kernel's cached state (`drmModeGetConnectorCurrent`), as for wlroots.
- **A6 profile (22:04, read-only).** omarchy-splash-stop over 8 boots: ~0.62 s (21:59: 1.06). Steps:
  `quickshell ipc … call splash progress` 0.26–0.29 s every boot (a whole Qt client starts);
  sway + seatd exit ~0.3 s (debug boot: "Shutting down sway" → seatd stopped 0.26 s); the 0.1 s
  poll 0.03–0.13 s. **Plan (not done):** in the splash UI (default/splash/ui/shell.qml) `settle()`
  already fixes the bar's final value (`settling.to`, reached 1.1 s later, before stop runs), and
  it runs in the initramfs, where $run (/run, moved to the real root) is writable: write that value
  (or "none") to `$run/progress` there; `stop` reads it and falls back to the IPC call only if it
  is missing. ≈ −0.27 s. Then: wait for the session with `tail --pid=… -s 0.01` instead of 0.1 s
  sleeps (≈ −0.05 s). Needs a boot image rebuild; stop runs from /usr/share (package), so the test
  needs a root copy + a unit drop-in.
- **A6 built and applied (22:35).** `~/omarchy/default/splash/ui/shell.qml`: a `progressFile`
  FileView ($run/progress) and `saveProgress()`; `onPhaseChanged` writes "none" (no bar) or ""
  (bar moving); `settle()` writes the value it eases to; the existing `Component.onCompleted`
  also writes "none". `default/splash/stop`: reads $run/progress, IPC only when it is empty or
  missing (older splash, bar still moving); session wait in 0.02 s steps (limit 150 = 3 s, as
  before). Patch `prs/omarchy/A6-splash-stop-reads-progress-file.patch`. Live-tested in a
  headless sway with the run path pointed at a scratch dir: loads with no errors; file "none" at
  start and in the password phase, "0.65" the moment an unlock settles it; IPC answers 0.65 too.
  Boot test (`scripts/a6-apply.sh`, one pkexec): root copies in /usr/local/lib/omarchy-boot-test/
  splash/, extra build hook `omarchy-a6test` after omarchy-splash, drop-in
  `omarchy-splash-stop.service.d/zz-a6-test.conf`. Both images rebuilt; the image's shell.qml and
  stop are the test copies. Preflight PASS. Undo: `pkexec bash "…/scripts/a6-apply.sh" undo`.
- **A6 cold boots 22:45 / 22:51:** splash stop 0.22 / 0.24 s (was ~0.62): start → stopping 0.02 s,
  stopping → session gone 0.16–0.17, → finished 0.04–0.05. `/run/omarchy-splash-progress` = 0.65
  (from the file). But the time moved: greetd → start-hyprland 1.00–1.04 s after the stop (was
  0.69): the login now overlaps the last system units. User manager 0.41–0.45 s (was 0.22), its
  chain is short (pipewire → default.target), so it's contention. In that window: NetworkManager
  0.98, upower 0.92, ~/hdd mount 0.45, ufw 0.28 and **linux-modules-cleanup 1.0 s
  (13.437 → 14.436, kernel-modules-hook, WantedBy=basic.target, oneshot; `pacman -Qo
  /usr/lib/modules/7.3.6-arch1-2` reads the whole local package DB at every boot)**. Omarchy's
  own precedent: omarchy-shutdown-ramfs.timer (OnStartupSec=30s) moved mkinitcpio's shutdown
  ramfs out of the boot. **A16 idea:** disable the cleanup's basic.target link and start it from a
  timer ~30–60 s after startup. Keep A6 (pure waiting removed; the gain shows once the overlap goes).
- **A16 applied 23:05 (owner's go; `scripts/a16-apply.sh`, one pkexec, no image rebuild).** Omarchy
  enables the cleanup itself (`install/config/enable-services.sh`) and ships its shutdown-ramfs
  timer in omarchy-settings with migration 1795441583. Test = the PR's end state:
  `/etc/systemd/system/omarchy-modules-cleanup.timer` (OnStartupSec=60s, AccuracySec=5s,
  Unit=linux-modules-cleanup.service, WantedBy=timers.target) enabled; the service's
  basic.target link removed. PR: ship the timer, enable it instead of the service in
  enable-services.sh, migration that switches. Watch: user manager startup (0.43 → ~0.22 s?),
  greetd → start-hyprland, and that the cleanup runs ~60 s after startup. Undo:
  `pkexec bash "<project>/scripts/a16-apply.sh" undo`. Preflight PASS.
- **A16 booted 23:06 / 23:09: no gain.** greetd → start-hyprland 1.54 / 1.62 (A6: 1.59 / 1.55),
  root → start-hyprland 4.47 / 4.26 (A6: 4.29 / 4.24), totals ~26.65 (firmware outlier 7.08) /
  ~26.11. The timer worked: cleanup at 74.0 / 74.2 s, 0.32 / 0.10 s when idle (1.0 s during boot).
  So it was slowed by the boot, not slowing the login. Where the login time really goes (23:09):
  greetd 14.87 → PAM session 14.95 → "Starting User Manager" 15.10 → the user manager's first
  line 15.53 (**0.43 s of systemd --user's own startup before any unit**; 0.32–0.43 s in every
  boot) → Main User Target 15.64 → omarchy-session 15.89 (0.25 s) → start-hyprland 16.47
  (**0.58 s inside uwsm/omarchy-session**). Those two (~1 s) are the next login targets. The A6
  "+0.3 s greetd_to_hypr" was greetd simply starting earlier while NetworkManager, upower etc.
  still start; A6's net gain stays ≈ −0.1–0.25 s on root → start-hyprland. Verdict: undo A16,
  no PR. **Undone 23:23** (owner OK; one pkexec): timer removed, linux-modules-cleanup.service enabled again from basic.target.

### F34. Outside review 3 (Gemini, shell + "after Enter"), checked against this machine (2026-12-04 ~20:55)

Owner asked to record every suggestion, right or not, with a verdict. Its headline is right:
after Enter, ~9.1 s pass before the shell is even launched (unlock ~2.1 + root → greetd 2.77
+ greetd → Hyprland 1.29 + Hyprland 2.94), vs 2.28 s in the shell.

| # | Suggestion | Verdict | Why / evidence |
|---|---|---|---|
| G1 | Unlock 7 → 3 passes (~−1.1 s), TPM2+PIN later | **right**, already planned | step 4b, proposal-unlock-1s.md §7; TPM last (owner) |
| G2 | `omarchy-splash-stop` faster: progress to a file instead of the `quickshell ipc` call, wait for sway's exit by event (pidfd) instead of 0.1 s polls | **right** (= A6), ~0.3–0.5 s | stop = 0.53 s on the greetd path (F32) |
| G3 | Start greetd in parallel with splash-stop while hold keeps the frame | **wrong as stated** | sway must drop the display before a compositor takes it; the order is on purpose (F32). Only a faster stop helps |
| G4 | `/boot` as `x-systemd.automount` | **plausible, small** (~0.2 s) | boot.mount (fsck 132 ms + mount 71 ms) ends 2 ms before local-fs.target (monotonic 14.5695 vs 14.5717 s); local-fs gates tmpfiles → sysinit → … → greetd. Pacman/limine hooks would trigger the automount. Omarchy installer change; measure first |
| G5 | Trim uwsm (1.29 s): `--user` blame, slow env sourcing, skip app-daemon | **partly right** | split in F32: uwsm Python ~0.25, `daemon-reload` 0.13, env preloader ~0.35. app-daemon runs after login, not on the path |
| G6 | aquamarine `gpuNumBuiltinPanels()` → `drmModeGetConnectorCurrent`; fix the DP-2 probe | **right** (= B3, `video=DP-2:d`) | but not the whole 2.37 s: 10:44 / 11:25 had 1.18 s without `video=DP-2:d`; the rotation/scale lead is unexplained (F32) |
| G7 | Launch the shell when Hyprland's socket opens, before autostart finishes | **mostly wrong** | the shell starts the same ms Hyprland reports ready; the 2.37 s is inside Hyprland's own init, before clients can use outputs. Find what Hyprland does first (timestamped log boot) |
| G8 | Mesa EGL only on offload hybrids (−0.24 s) | **right, still open** (= A8) | Hyprland (pid 1258) still maps `libEGL_nvidia.so.580.196.11` and holds 5 nvidia fds today |
| G9 | Drop `startup-cover.qml`, let Hyprland crossfade from the adopted splash | **wrong** | Hyprland holds the adopted frame only until the cover's layer is opaque (≤5 s); the cover carries the bar to the reveal. Its start runs beside the shell's load (not on the path) |
| G10 | Shorter cover fade (150–200 ms) | **right** (= A2c), ~−0.4 s of the metric | design choice for upstream; the desktop already shows through during the fade |
| G11 | "Wallpaper first": show the wallpaper before the bar/plugins | **wrong today** | the wallpaper is the LAST gate (+1.67 s), the desktop gate is earlier (+1.09 s, 19:16), so decoupling gains nothing now. What helps is a less busy main thread so the decode lands sooner |
| G12 | Cached plugin index (JSON keyed by dir mtimes) instead of bash+find scans | **partly right** | the reveal no longer waits for scans 2–4 (A1), so little on the metric; would fix the dock's ~1 s lag (F29). Root-cause fix first: one scan at startup (watcher before the first scan, F32). Cache invalidation (nested dirs, symlinked plugins) is the risk |
| G13 | Move lock, polkit, notifications, nightlight, media, battery to `afterStartup` | **mostly risky** | polkit and notifications must own their D-Bus names before apps ask (lost prompts/notifications); nightlight sets the screen colour at login (visible); lock must be ready for idle/lid. Media and battery may be fine. Measure each one's cost first (warm: polkit + notifications ~0.15 s) |
| G14 | AOT-compile Omarchy's QML with qmlcachegen instead of B1 | **wrong for Omarchy** | the shell is loaded as plain files at runtime, not a CMake QML module; B1 is what makes Qt's own cache work here. "+0.6 s Station regression" is an old warm test on the owner's setup (F19), not stock |
| G15 | Station: lazy-load its panels (~0.9 s) | **right** (= C2) | owner's own plugin; after the stock work |
| G16 | Profile the shell's main thread with the QML profiler (from the kernel review) | **right** | the decode waits ~0.6 s on the main thread after "Configuration Loaded" (+0.85 → +1.66); a profile names it instead of guessing |

Not done: anything. (A7 booted since; see F33.)

### F35. Login profiling, step 1 (read-only; 2026-12-04 23:24–23:29)

Boot 23:09 (A16 on; A6, A14b, A15b, A7/A7b live). Times are the journal's monotonic seconds.

**User manager (user@1000), 15.095 → 15.637 = 0.54 s** (its own timestamps, `systemctl --user show`):

| Step | Time |
|---|---|
| Before it: TPM NvPCR "login" measurement (systemd-pcrlogin@1000) | 15.006 → 15.070 = **64 ms**, and it does nothing ("NvPCR 'login' is not initialized, skipping gracefully") |
| PAM (systemd-user) | 15.095 → 15.126 = 31 ms |
| Generators (podman quadlet, xdg-autostart, environment.d) | 15.137 → 15.156 = 18 ms (each 2–5 ms warm) |
| **Units load** (enumerate unit files + udev devices, coldplug) | 15.156 → 15.507 = **351 ms** |
| Start dbus, pipewire, wireplumber… to Main User Target | 15.507 → 15.637 = 130 ms |

- Units load warm: `systemd --user --test` "Loaded units… in 99–109 ms"; `systemctl --user daemon-reload` 0.18–0.20 s.
  Largest single step warm: udev device enumeration ~41 ms. About 224 units (141 in /usr/lib/systemd/user).
- At boot it is 3.5× slower: cold disk cache, and NVIDIA's modules load from disk at the same moment
  (nvidia 15.07, nvidia-modeset 15.11, nvidia-drm 15.12–15.33, nvidia_uvm 15.38; udev loads them since A7b)
  while NetworkManager, CUPS, polkit start. Generic systemd: no Omarchy fix found yet.

**uwsm, 15.637 → 16.468 (start-hyprland) = 0.83 s**:

| Step | Time |
|---|---|
| `uwsm start` (Python) up to "Selected compositor" | session 15.58 → 15.89 = ~0.25–0.3 s |
| Writes drop-ins to /run/user/1000/systemd/user, then **reloads the user manager** | 15.898 → 16.063 = **0.165 s** (systemd: "Reloading finished in 137 ms") |
| Bind session, envelope target | 16.063 → 16.117 = 54 ms |
| Env preloader (Python again): start → "Preparing environment" → done | 16.117 → 16.241 → 16.335 = 0.22 s (shell profile ~75 ms of it; 13 ms warm) |
| Main service → "Starting: /usr/bin/start-hyprland" (Python again) | 16.338 → 16.468 = 0.13 s |

Two causes found:

1. **uwsm ships no compiled Python** (Arch extra/uwsm 0.27.2-1: no `__pycache__` in /usr/share/uwsm/modules/uwsm/;
   the user cannot write there). So each of the 3 Python runs on the critical path compiles main.py (5,277 lines,
   199 KB) from source. Warm: `uwsm --help` 0.121 s → 0.087 s with a compiled scratch copy (import of uwsm.main
   102 → 65 ms). ≈ 35 ms × 3 = ~0.1 s warm, likely more at boot. Fix: byte-compile at install (uwsm's meson install
   or the Arch package).
2. **The user-manager reload at every login**: uwsm reloads only when its unit files changed, but with the default
   `-U run` they live in /run, which is empty after every boot, so the first login always reloads (0.165 s).
   With `-U home` (or `UWSM_UNIT_RUNG=home`) they stay in ~/.config/systemd/user, the user manager loads them at
   startup, and uwsm prints "Units unchanged." and skips the reload. Fix: Omarchy's login-session
   (`uwsm start -g -1 -e -D Hyprland hyprland.desktop`, /usr/share/omarchy/default/splash/login-session).

Possible total: ~0.25–0.3 s on the login path. Both need a root change to test (A17, A18 in pr-candidates.md).
Minor: systemd-pcrlogin's 64 ms no-op TPM measurement (A19, for later).

### F36. A8 rebuilt as an Omarchy change (2026-12-04 23:33–23:46)

- Today's stock still loads NVIDIA's EGL into Hyprland: pid 1251 maps libEGL_nvidia.so.580.196.11 +
  libnvidia-eglcore/gpucomp/glsi and holds 3× /dev/nvidia0 + 2× /dev/nvidiactl; the dGPU's runtime PM shows "active".
- Warm cost of glvnd loading NVIDIA (ctypes eglQueryDevicesEXT test): 31–32 ms vs 15–17 ms Mesa-only (dGPU already
  awake; at boot it also has to wake the dGPU and read the libraries cold: TEST 3 measured −0.24 s).
- Env from Hyprland's service reaches every app (uwsm-app scopes are forked by the caller; e.g. SYSTEMD_EXEC_PID and
  the A15b LD_LIBRARY_PATH are in this terminal), so a unit Environment= would break `prime-run` EGL offload.
  An empty `__EGL_VENDOR_LIBRARY_FILENAMES` gives 0 EGL devices, so apps need the full list back.
- Hyprland loads its Lua config before aquamarine's EGL init (log lines 9–14 vs ~221), and `hl.on("hyprland.start")`
  fires after it. Fix: `default/hypr/hybrid-egl.lua`, required in omarchy.lua before autostart: when the variable
  (and `__EGL_VENDOR_LIBRARY_DIRS`) is unset, `hl.get_monitors()` is empty (start, not reload), NVIDIA is present
  and not the display GPU (Omarchy's omarchy-hw-nvidia / -display): set Mesa's vendor file; on hyprland.start set
  glvnd's default list (all files of /etc/glvnd/egl_vendor.d then /usr/share/glvnd/egl_vendor.d, sorted).
- Nested Hyprland test (test config: bootstrap + helpers + hybrid-egl only): no libEGL_nvidia, libEGL_mesa ×5, no nvidia
  fds; a child saw "10_nvidia.json:50_mesa.json"; reload: the variable is set and get_monitors has 1 → skipped,
  no config errors. Live session reload: children still see it unset (no change mid-session).
- Mistake on the way: one `hyprctl reload` went to the owner's main Hyprland (wrong signature); harmless, no
  config errors. Dead nested-instance folders in /run/user/1000/hypr made preflight pick a dead instance; removed,
  and preflight/recover now pick the newest instance whose lock pid is alive. Preflight now also reloads
  Hyprland's config and fails on config errors. Preflight PASS 23:46.

### F37. A9 step 1: what is in the boot image (2026-12-04 23:47–23:51, one pkexec, read-only)

`scripts/a9-copy-initrd.sh` copied the UKI's sections to `experiments/a9/`. UKI 88.0 MB = .linux 19.4 MB + .initrd 66.5 MB.
The initrd: early cpio 13.4 MB (already-compressed .ko.zst modules and .zst firmware, stored as is) + main zstd
51.5 MB (135 MB unpacked, zstd -3, 2 MiB window). 375 modules (7.7 MB), firmware 5.8 MB.

| Part | Size in the image | Why it is there | Cut? |
|---|---|---|---|
| Splash stack: Qt6 libs (Gui, Quick, Widgets, Core, Qml, Network…) | 18.1 MB compressed | Quickshell's links | only by changing the splash (A10) |
| quickshell, sway, wlroots, cairo, harfbuzz, X11, icu, pipewire… | ~7–8 MB compressed | splash | A10 |
| i915 firmware for every Intel GPU | 3.7 MB (Skylake needs 3 files) | mkinitcpio adds all firmware a module declares | ~−3.4 MB ≈ −0.05 s; filter per GPU (hardware-specific) |
| Crypto accelerators (QAT ×9, Chelsio chcr → cxgb4, CCP, IDXD) + cxgb4/QAT firmware | 2.2 MB | `encrypt` with no CRYPTO_MODULES adds all of /crypto/ | ~−0.03 s; a wrong list = no unlock, not worth it |
| hwdb.bin | 13.8 MB → 2.3 MB compressed | systemd/udev build hook | ~−0.03 s; mkinitcpio's choice |
| keyboard/HID/serio/usb-host drivers | 1.5 MB | `keyboard` runs before `autodetect` (any keyboard at the password box) | keep |

zstd level on the main part (userspace, one thread): -3 51.5 MB / 243 ms; -9 47.2 MB / 255 ms; -15 46.4 / 258;
-19 41.9 / 338 ms. At ~14 ms per MB read by the loader: -9 ≈ −60 ms read +12 ms unpack ≈ −0.05 s; -19 ≈ −0.04 s
and much slower rebuilds. Verdict: the small cuts add up to ~0.15 s; the only big lever in the image is the splash
itself (A10). Nothing changed.

### F38. A8 booted 23:56 / 23:57: Hyprland −0.2 s, but the hand-back to apps failed (2026-12-05 00:00–00:03)

- hypr_ready 2.31 / 2.30 s (A6 boots 2.50 / 2.48). Hyprland (pid 1251) maps no libEGL_nvidia, no nvidia fds.
- **Bug:** a child of Hyprland saw `__EGL_VENDOR_LIBRARY_FILENAMES=50_mesa.json`; in Hyprland's Lua `os.getenv` gave
  the same, `io.popen` worked, monitors=2. So the `hyprland.start` hand-back never ran in the real session
  (it did in every nested test). My terminal (started after login) also had the Mesa-only value. Fixed by hand
  at 00:00 with `hyprctl eval 'hl.env(...full list...)'`; new children see the full list.
- Findings while testing: `hl.env` values survive reloads (TEST_A/B/C test); Hyprland reloads the config when a
  config file changes (Omarchy's omarchy-hyprland-reload-guard pauses that during updates); and every config load
  also shows up once more in another process with no monitors (seen on a plain `hyprctl reload` of the main
  Hyprland too: two "load" lines, monitors=2 and monitors=0).
- Rewrite: a mark file in Hyprland's runtime folder (`$XDG_RUNTIME_DIR/hypr/<signature>/omarchy-hybrid-egl`, the
  pattern helpers.lua already uses) instead of an env marker; every load checks it; the hand-back runs on
  `hyprland.start` or the first `monitor.added` (both after the renderer is up), once, and removes the mark.
  Temporary log in `$XDG_RUNTIME_DIR/omarchy-hybrid-egl.log`. Nested: Mesa only, child sees the full list
  ("restored on monitor"), reload no-op. Preflight PASS 00:02.

### F39. A8 fix confirmed on 2 cold boots, 00:05 and 00:06 (2026-12-05 00:10–00:12)

- hypr_ready 2.31 / 2.31 s; totals ~26.03 / ~25.84 s (timings.md, "A8 test").
- Log (`$XDG_RUNTIME_DIR` is cleared at each boot, so only the 00:06 boot's log is left):
  `00:06:45 load` (no mark, 0 monitors) → `set Mesa only` → `00:06:46 load` (mark, 0 monitors: a second config
  load during start) → `restored on monitor` (1 monitor, full list) → later loads with no mark do nothing.
  `monitor.added` came first; nothing logged a hand-back from `hyprland.start`, so it either fired later (mark
  already gone, so it did nothing) or not at all. That fits F38: a hand-back on `hyprland.start` alone is not enough.
- Every app checked has the full list: autostart scripts, Xwayland, quickshell, foot, and this terminal.
  Hyprland (pid 1251) maps no libEGL_nvidia; no process holds a `/dev/nvidia*` file.
- The dGPU still reads runtime "active": its `power/control` is "on", so runtime power management is off for it.
  That is why it never suspends, separate from A8 (item "why the dGPU stays active").
- Before the PR: remove the BOOT-TEST log code (`boot_test_log`).

### F40. A8 now stays off when the NVIDIA GPU has display ports (2026-12-05 00:13–00:17, owner asked)

- Owner's question: is it fine on PCs whose monitors run on the graphics card? Yes: `omarchy-hw-nvidia-display`
  (boot_vga) already keeps A8 off where NVIDIA drives the screen, and when it can't tell.
- Gap found: hybrid laptops whose built-in screen is on the iGPU but an HDMI/DP port is wired to the NVIDIA GPU
  (common on gaming laptops). A8 would turn on there, and a monitor on that port would need NVIDIA's EGL in
  Hyprland, which can't be loaded later. Not tested (this laptop has no such port: all 6 ports are on i915,
  the NVIDIA card0 has none).
- Fix: a new condition in `hybrid-egl.lua`: stay off unless every NVIDIA display GPU has a DRM card and that card
  has no connectors (`/sys/bus/pci/devices/<gpu>/drm/card*/card*-*`). If nvidia-drm is not up yet, stay off
  (it came up at 14.93 s, Hyprland at 15.35 s on this laptop).
- Tests: 5 sysfs cases (this laptop → on; NVIDIA with an HDMI port → off; driver not up → off; card with no ports
  → on; NVIDIA HDMI audio function ignored → on). Nested Hyprland: Mesa only, no libEGL_nvidia, child gets the
  full list. Preflight PASS 00:17. No reboot needed: this laptop takes the same path.

### F41. TPM unlock explained (2026-12-05 00:35–00:45, owner asked)

Full write-up in `tpm-explained.md`. Short: TPM unlock is the only way to start disk work during the splash.
Omarchy can't do it today: its boot image uses the `encrypt` hook (password or key file only; TPM needs
`sd-encrypt`), TPM unlock needs Secure Boot (Omarchy's is new, opt-in, systemd-boot only; this laptop runs
Limine with Secure Boot off), and a rolling release changes the measured boot often. The manual calls Secure
Boot/TPM "Microsoft security schemes". Windows uses TPM-only by default; Microsoft recommends TPM + PIN where
physical attacks matter. Owner's rule unchanged: TPM + PIN last.

### F42. The splash's 2.4 s split, and a live screen switch-on test (2026-12-05 00:37–00:46)

- Current boot (00:06): `starting` 3.63 → `ready` 6.03 (s after kernel start) = 2.40 s. Split from the
  21:21 debug boot (sway timestamps, F-screens lead), sway start = 0:
  - ~0.2 s before sway starts (keep_awake, input.conf, /dev/shm, seatd-launch);
  - sway + seatd + input devices: 0 → 0.21;
  - connector checks: 0.21 → 0.85 (**DP-2 0.54**);
  - **first screen setup, "Commit of 2 outputs": 0.87 → 2.00 (1.13 s)**;
  - Quickshell: process at 2.00, first window 2.075, `ready` 2.18.
  So Quickshell is only ~0.2 s; the screens are ~1.7 s of the 2.4.
- Live test (`scripts/a10-modeset-probe.sh`, pkexec, `drm.debug=0x06` for ~10 s, restored after; log in
  `experiments/a10/modeset-probe-kernel.log`, `experiments/a10/i915_display_info.txt`): HDMI-A-2 off/on in Hyprland: full modeset
  ("fastset requirement not met, forcing full modeset") from 2144.021 to transcoder enabled 2144.111 and
  audio 2144.144: **~0.12 s**. Then Hyprland rescanned every port: DP-2 AUX timeouts again (~0.55 s,
  2144.21 → 2144.75), HDMI-A-3 GMBUS timeout and bit-banging fallback. eDP-1 off/on through the same
  dispatcher produced no modeset (not followed up). The first try (00:41) used the old `dpms` syntax and did
  nothing; the Lua form `hl.dsp.dpms({ action, monitor })` works.
- So 1.13 s at boot is not what a modeset costs here. Candidates: the kernel's own fbdev/hotplug probing
  holding the display locks at that moment, or the eDP panel's power-on sequence. Next: P1 (one drm.debug boot).
- Both screens' modes are the same at every stage (eDP 1920x1080@60, HDMI 1920x1200@59.885), so a mode
  change is not the reason by itself; the pipe/link state at handover might be (P1 shows it).

### F43. P1 set up: one drm.debug boot (2026-12-06 10:57–10:59, owner's OK)

- Kernel options `drm.debug=0x06 log_buf_len=16M omarchy.splash.debug` in one group (`boot-test-drm-debug`),
  so the kernel's display steps and sway's own timestamps ("Commit of 2 outputs") come from the same boot.
  Preflight PASS 10:57, images rebuilt 10:58. The boot is slower (logging): it explains, it does not time.
- After the boot: `scripts/a10-collect.sh` (pkexec) saves the ring buffer (`dmesg`, not the journal: the journal
  rate-limits kernel lines), the splash logs, i915_display_info, Hyprland's log and the journal to
  `experiments/a10/boot-<id>/`. Then `a10-drm-debug.sh off`. The same log answers P8 (Hyprland's 1.55 s).
- Backfilled 11:00: the 2026-12-05 11:24 boot (first with F40's NVIDIA-port check) is in timings.md: ~25.75 s
  excl. typing, in line with 00:05/00:06 (~26.03/~25.84).

### F44. P1 answer: the splash switches the laptop panel fully off and on (2026-12-06 11:08 boot, read 11:10–11:15)

Logs: `experiments/a10/boot-b310a50c90024afc9ba754561e61b77f/` (kernel ring buffer from 0 s, sway's timed splash log,
Quickshell's log, Hyprland's log, journal). Same slow step as before: sway's "Commit of 2 outputs" took
**1.12 s** (sway 1.172 → 2.293). Sway's DP-2 check ending at sway 1.053 = kernel 4.904, so sway t=0 ≈ kernel 3.851.

Kernel steps inside that commit (kernel seconds):

| Step | From → to | Time |
|---|---|---|
| Check: HDMI needs a full modeset (AVI infoframe "IT Content" vs "No Data"); **eDP is marked [modeset] too** | 5.023 → 5.028 | 0.005 |
| eDP backlight off, waits the panel's backlight-off delay (200 ms) | 5.071 → 5.276 | 0.205 |
| eDP pipe off, panel power off + power-down wait (50 ms) | 5.277 → 5.337 | 0.060 |
| HDMI pipe off, DPLLs off | 5.341 → 5.364 | 0.023 |
| **eDP power-cycle wait** (panel needs 500 ms off before power on) | 5.367 → 5.844 | **0.477** |
| eDP power-on wait (200 ms) | 5.855 → 6.058 | 0.203 |
| eDP link training, pipe A + backlight on | 6.058 → 6.072 | 0.014 |
| HDMI pipe on, audio | 6.087 → 6.143 | 0.056 |

So ~0.95 s of the 1.12 s is the laptop panel being powered off and on, with its mandatory panel delays (from
the VBT: backlight off 200, power down 50, power cycle 500, power up 200 ms). The HDMI's own full modeset is ~0.08 s.

**Why the panel gets a full modeset.** Its pipe state is identical in the kernel's own commit at 3.909 (fbdev,
done as a *fastset*) and in sway's (4.988, *modeset*): the 44-line state dumps differ only in the framebuffer.
No fastset mismatch is logged for pipe A. The difference is the connector property **max bpc**: the kernel's
default is 12 (`max requested bpp 36` in the 3.898 and 19.262 commits), sway's commits ask for 8 (`max requested
bpp 24` at 4.983 and 5.023). In the DRM core, `drm_atomic_helper_check_modeset()` sets `connectors_changed` when
`max_requested_bpc` changes ([source](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_atomic_helper.c)),
and i915's fastset can only clear `mode_changed`, not `connectors_changed`. wlroots writes max bpc to fit the
buffer format (8 for XR24/AR24) on a modeset; the installed wlroots 0.20.2 has no option or env variable to stop
it (only WLR_DRM_NO_ATOMIC / NO_MODIFIERS / FORCE_LIBLIFTOFF / DEVICES). wlroots' own source couldn't be read
(gitlab.freedesktop.org blocks automated reads); its "max bpc" string is in the library.

This would hit any wlroots compositor's first commit after boot on a panel the firmware lit, with or without an
external monitor: not specific to this laptop.

**P8 (Hyprland's 1.55 s):** Hyprland's first commits (19.262 pipe A, 19.422 pipe B, max bpc back to 12) show no
transcoder disable and no panel power waits: the kernel does not switch the screens off and on there. Hyprland's
time is spent elsewhere; it needs Hyprland's own timestamps (P8 stays open).

Side notes: the kernel's fbdev already did one full HDMI modeset at 3.90 (infoframes differ from the firmware's),
and sway does another (itc). DP-2's port check cost 0.55 s at sway start again (sway 0.504 → 1.053).
The collect script stopped after the kernel log (`dmesg | head -1` under pipefail); fixed, rest copied without root.

**P2 options:** (a) wlroots: leave max bpc as it is when the current value already fits the format (or write
it only when it has to go down); test with a patched wlroots in the splash image only, like A15b. Expected:
the password box ~0.9 s sooner. (b) DRM core: treat a max bpc change as `mode_changed`, so drivers can
fastset when the pipe bpp ends up the same (wider change, kernel upstream).

### F45. A20 built and put in the boot image (2026-12-06 11:17–11:25, owner's OK for P2)

- wlroots `backend/drm/atomic.c` (0.20.2): on every modeset it writes `max bpc = pick_max_bpc()` (8 for 8-bit
  formats, clamped to the property's range). Patch (`prs/wlroots/A20-keep-max-bpc-when-it-fits.patch`): read the
  current value (`get_drm_prop`) and write only when it is lower than the format needs, or can't be read.
  Raising still works; wlroots no longer lowers it by itself.
- Built like the installed package: the 0.20.2 tag + Omarchy's omarchy-pkgs patches 0001–0005 (= 0.20.2-1.2; 0006,
  tiled displays, came 12-05 as 1.3) applied with `--fuzz=0`, `arch-meson` with makepkg's CFLAGS/LDFLAGS + LTO,
  stripped: 1,378,384 vs 1,378,496 bytes, same exported symbols, same features (Vulkan, Xwayland, libliftoff).
  A first build without makepkg's flags was unoptimised (1.69 MB) and was not used. Needed `vulkan-headers`.
- Headless sway with the test library runs (DRM path can only be checked at boot).
- `scripts/a20-apply.sh apply` (11:24): build hook after omarchy-splash, both images rebuilt; the library inside the
  linux-omarchy UKI matches the test build's hash; `/usr/lib/libwlroots-0.20.so` untouched (Hyprland not affected).
- Note for the upstream discussion: wlroots probably lowers max bpc on purpose (link bandwidth with deep defaults);
  i915 already lowers pipe bpp to fit the link, so the kernel side may be the better place (DRM core: treat a max bpc
  change as `mode_changed`, which drivers can fastset).

### F46. A20 booted twice (11:28, 11:30): the splash gains ~0.96 s, Hyprland loses 0.6–1.15 s (read 11:33)

| Boot | fb0 (DP-2 check) | splash start → box | start-hyprland → screen taken | screen taken → Hyprland ready | total excl. typing |
|---|---|---|---|---|---|
| 12-05 00:05 | 3.11 | 2.38 | 0.65 | 1.54 | ~26.03 |
| 12-05 00:06 | 3.11 | 2.40 | 0.65 | 1.55 | ~25.84 |
| 12-05 11:24 | 3.10 | 2.37 | 0.67 | 1.52 | ~25.75 |
| **12-06 11:28 A20** | 3.09 | **1.42** | 0.69 | **2.69** | ~26.05 |
| **12-06 11:30 A20** | 2.04 (fast DP-2) | 0.62 | 0.66 | **2.17** | ~23.93 |

- Splash: on the like-for-like boot (11:28, same slow DP-2), start → password box 2.38 → 1.42 s = **−0.96 s**, as
  F44 predicted. 11:30 also had a fast DP-2 check (A15's random pin), so its 0.62 s is not the A20 effect alone.
- Hyprland: from "a session has taken /dev/dri/card1" (splash-hold) to "Started Main service for Hyprland",
  1.52–1.55 → 2.69 / 2.17 s. The journal is silent there (no display lines without drm.debug). Net on 11:28: ~0.
- Not max bpc at Hyprland: aquamarine 0.16 always asks for the connector's highest max bpc (12) and skips the
  property when unchanged (`src/backend/drm/impl/Atomic.cpp:234–241`: "max_bpc should not follow the scanout
  buffer format … will cause a modeset / flicker"). With A20 it is already 12 when Hyprland starts. (So before A20,
  max bpc went 12 → 8 → 12: sway and Hyprland each changed it.)
- Working idea, unproven: the panel's full modeset (power off/on) now happens in Hyprland's first commit instead
  of the splash's, e.g. because pipe A still carries the firmware's inherited state. Needs one drm.debug boot
  with A20 on (same as P1) to see Hyprland's commits.
- 11:40: drm.debug + splash debug on again for one boot with A20 in the image (hash checked), preflight PASS 11:36.

### F47. A20 debug boot (11:43): the panel's power-off moved into Hyprland, because Hyprland also lowers max bpc (11:49)

Logs: `experiments/a10/boot-7be166cb95744492a73c8daedf272ae5/`. Owner saw it: "first the laptop screen went dark and after that
the HDMI monitor".

Max bpc asked for on eDP-1 (i915's "max requested bpp" = 3 × max bpc), and where the panel is powered off and on:

| | kernel fbdev | splash (sway) | Hyprland | panel off/on |
|---|---|---|---|---|
| stock (P1 boot 11:08) | 12 | **12 → 8** (full modeset, 5.07–6.07) | 8 → 8 | in the splash, ~0.95 s |
| A20 (11:43) | 12 | 12, eDP not even in sway's commit | **12 → 8** (full modeset) | in Hyprland: backlight off 48.800, power-cycle wait 49.066 → 49.582, power on → 49.789, link + pipe A 49.794 ≈ **1.0 s**, then HDMI 49.97 → 50.05 |

- Hyprland 0.57.2 always sets it: `m_output->state->setMaxBpc(RULE->m_enable10bit ? 10 : 8);`
  ([src/output/Monitor.cpp:924](https://github.com/hyprwm/Hyprland/blob/v0.57.2/src/output/Monitor.cpp)); aquamarine
  writes it when it differs from its cache (`Atomic.cpp:234–241`).
- The pipe state Hyprland gets is the same as the firmware's apart from dithering 0 → 1, the inherited-mode flag and
  csc_mode (all fastset-able); no "fastset requirement not met" for pipe A. The full modeset comes only from the max
  bpc change (DRM core `connectors_changed`, F44).
- So: whichever program first lowers max bpc from the kernel's default (12) pays the panel's ~1 s. A20 alone moves it
  from before the password box to after unlock: net ~0 (F46). (In the P1 boot a Hyprland commit at 19.262 showed 36;
  it did no modeset, likely aquamarine's first commit before the monitor rule; the kernel kept sway's 8.)
- The kernel computes the same output either way (eDP: 18 bpp from the panel's EDID; HDMI: 8 bpc), so the off/on is
  wasted work. Fix options:
  1. **Kernel (the right place, PR-able):** in `drm_atomic_helper_check_modeset()`, a max bpc change sets `mode_changed`
     instead of `connectors_changed`, so drivers with a fastset check (i915) skip the modeset when the pipe config is
     unchanged. Test: a rebuilt drm helper module for linux-omarchy 7.3.6-11 + A20 reverted (both compositors then
     lower to 8 without a modeset).
  2. **Compositors (measurement only):** A20 + the same "keep max bpc when it already allows the format" rule in
     aquamarine (A20b), via the existing A15b test build. Proves the ~1 s on this laptop, but changes what users
     configure (a 10-bit-capable DP monitor would keep 12 instead of Hyprland's 8), so not an upstream fix as is.

### F48. Research: why max bpc forces a modeset, and who hit it before us (2026-12-06 11:50–12:06)

Full write-up: `proposal-max-bpc-fastset.md` (owner chose the kernel fix, A21).
- Kernel rule: commit 47e22ff1a9e0 (Radhakrishna Sripada, Intel, 2018) "drm: Add connector property to limit max bpc",
  for faulty HDMI cables/dongles; put under `connectors_changed` next to `link_status`. The 2026 "color format"
  (Nicolas Frattaroli) and the proposed "min bpc" copy it. No patch found that makes it fastset-able upstream.
- dri-devel May 2022 ("How should "max bpc" KMS property work?"): an upper limit only, the kernel picks the depth
  (Simon Ser, Pekka Paalanen); Hans de Goede called a link change on the first modeset after boot "a bug".
- Same bug: aquamarine #423 (markpash, 2026-09-25, Tiger Lake eDP, ~1.2 s, open, no replies; proposes "only raise").
- Out-of-tree fix: henn-dotfiles/boot-splash (2026-12-03): i915 DKMS patch clears `connectors_changed` in the fastset
  check when the pipe compares equal and the connector/encoder masks match (would also skip a `link_status` retrain).
- Compositors lower it on purpose: Hyprland #16708 + aquamarine #463 (fxzzi, merged 2026-10/11) keep max bpc at the
  configured bitdepth (8 default), "closer to what kwin does"; wlroots follows the buffer format.
- This kernel: DRM core and its helpers are built in (`CONFIG_DRM=y`), i915 is a module, signatures not enforced,
  lockdown off. So the practical test is a rebuilt `i915.ko`; a core-patch test needs a whole kernel build.

### F49. A21 build started (2026-12-06 12:10–12:28, owner's OK)

- Source of the installed kernel: omarchy-pkgs `pkgbuilds/linux-omarchy` at commit 01565d04c9 (pkgrel 11; -10 → -11 only
  added xpadneo; the repo is at -12 now, NVIDIA 620). kernel.org linux-7.3.6.tar.xz (sha256 matches the PKGBUILD) + its
  121 patches in PKGBUILD order with `--fuzz=0` (11 touch i915), localversion -11 / -omarchy, `.config` from
  `/proc/config.gz`: `make kernelrelease` = 7.3.6-11-omarchy. Module.symvers from linux-omarchy-headers. Installed `bc`
  (build tool, as a dependency). Build dir `~/.cache/omarchy-boot-test/kernel-build/`.
- Check before patching: build the unpatched i915 and compare `srcversion` with the installed one (34B1F5F8F554BDCF24B9BD6).
- Patch (`prs/linux/A21-i915-max-bpc-only-change-fastset.patch`): in `intel_atomic_check()`, right after
  `drm_atomic_helper_check_modeset()`, a crtc whose only connector change is max bpc (same enable/active,
  connector/encoder masks, per-connector crtc, encoder, link_status, color_format; and no connectors_changed set before
  the core check, e.g. by the driver's own BIOS link-rate check) gets connectors_changed → mode_changed. The normal
  fastset compare then decides. Narrower than henn's patch (which would also skip a link_status retrain).
- Install: `scripts/a21-apply.sh` (module in `updates/omarchy-boot-test/`, depmod prefers updates/; A20 taken out in
  the same rebuild; image check compares srcversion and wlroots hash).

### F50. A21 built, checked and installed (2026-12-06 12:13–12:35)

- `srcversion` can't check a single-module build: even unpatched intel-gtt differs (2A298B… vs installed 5EC2C7…),
  because srcversion hashes the module's files as listed in the build's .cmd files, which differ between a full tree
  build and `make M=`. Config was not it either: after installing `rust-bindgen` + `rust-src` (the Rust check had
  dropped CONFIG_RUST and 15 options), `.config` is byte-identical to `/proc/config.gz`, and no i915 object needed a
  rebuild (i915 uses none of those options).
- Code check instead: unpatched build vs installed i915: **13,526 functions, same names and sizes; .text 2,901,653 bytes
  in both**; .rodata +2,624 bytes (longer source paths in warning strings). With A21: only `intel_atomic_check` changes
  (0x27e5 → 0x2986, helper inlined); the new debug message is in the module.
- `scripts/a21-apply.sh apply` (12:34): A20 removed (image wlroots = system's), module in updates/, depmod picks it,
  the linux-omarchy image carries it (srcversion 32FB9FEA… in both). Preflight PASS 12:33.

### F51. A21 booted twice (12:51, 12:53): the password box comes 0.95 s sooner and Hyprland stays the same (read 12:58)

Both boots: the A21 module loaded (`i915: loading out-of-tree module taints kernel`, depmod picks
`updates/omarchy-boot-test/i915.ko.zst`), stock wlroots in the splash, the same slow DP-2 check as the stock rows.

| Boot | fb0 (DP-2 check) | splash start → box | kernel_to_prompt | start-hyprland → screen taken | screen taken → Hyprland ready | total excl. typing |
|---|---|---|---|---|---|---|
| stock 12-05 00:05 / 00:06 / 11:24 | 3.10–3.11 | 2.37–2.40 | 5.99–6.03 | 0.65–0.67 | 1.52–1.55 | ~25.75–26.03 |
| A20 12-06 11:28 | 3.09 | 1.42 | 5.02 | 0.69 | 2.69 | ~26.05 |
| **A21 12-06 12:51** | 3.11 | **1.44** | **5.06** | 0.66 | **1.53** | ~25.10 |
| **A21 12-06 12:53** | 3.09 | **1.54** | **5.05** | 0.67 | **1.55** | ~24.94 |

- The splash gains what A20 gained (−0.95 s to the password box), and Hyprland no longer pays it back: its start is
  the stock 1.53–1.55 s. Both compositors still lower max bpc to 8; the kernel no longer powers the panel off for it.
- Total excl. typing ~0.85 s lower than the stock rows (the rest is normal spread in root_to_greetd).
- Owner: "no monitor going black this time" (neither the laptop panel nor the HDMI monitor).
- No new kernel warnings (one wifi "wireless extensions" note in each boot, as before). Taint flags are the unsigned
  test module plus the ones already there.
- Not yet shown in the kernel's own words. The drm.debug boot should show "[CRTC:…:pipe A] only max bpc changed,
  checking for a fastset", then "[fastset]" for pipe A and no panel power waits, at sway's first commit and at
  Hyprland's.
- 13:08: drm.debug + splash debug on again for this one A21 boot (owner's OK); A21 still in the image (srcversion
  32FB9FEA…, image wlroots = system's); preflight PASS 13:10.

### F52. A21 debug boot (13:15): the kernel confirms a fastset for the laptop panel in the splash and in Hyprland (read 13:18)

Logs: `experiments/a10/boot-a465c1a83fed4c1f98a51f6b7e4a07fb/` (3,512 kernel lines from 0.000 s, collected 13:17; options off 13:17).
Boot row: timings.md 13:15 (logging on, not an A/B boot; password box still at 5.00 s, vs 6.22 s on the stock debug boot).

| | splash (sway) first commit | Hyprland's first commit | backlight off / panel power off |
|---|---|---|---|
| stock (P1, 11:08) | pipe A full modeset, ~1.05 s (5.07 → HDMI back 6.13) | no change (max bpc already 8) | yes, in the splash |
| A20 (11:43) | no eDP change | pipe A full modeset ~1.0 s, HDMI back 50.08 | yes, in Hyprland |
| **A21 (13:15)** | **pipe A [fastset]**; commit 4.753 → HDMI back 4.855 = **0.10 s** | **pipe A [fastset] 16.655, pipe B [fastset] 16.813** | **none** (0 lines) |

- The patch's message shows for both programs: `[CRTC:60:pipe A] only max bpc changed, checking for a fastset` at
  4.718 (sway's test commit), 4.753 (sway's real commit) and 16.655 (Hyprland); pipe B (HDMI) at 4.718, 4.753, 16.813.
- Pipe A then passes the normal fastset compare: `[CRTC:60:pipe A] enable: yes [fastset]`. The pipe computes the same
  as before: 18 bpp from the panel's EDID, dithering 1, DP 2 lanes at 270000.
- Pipe B (HDMI) still gets a full modeset in the splash, as expected: the kernel's fbdev set it up without HDMI
  infoframes (`fastset requirement not met in avi infoframe`). That is ~80 ms of black on the HDMI monitor (audio off
  4.776 → audio on 4.855), short enough that the owner didn't notice it. In Hyprland, pipe B is a fastset too (A20's
  boot had a second HDMI modeset there).
- Panel power: the only PPS lines after init are VDD on/off for AUX reads, with PP_STATUS 0x80000008 (panel on)
  throughout. No `intel_edp_backlight_off`, no `turn panel power off`, no power-cycle wait (A20 boot: 8 such lines).
- So A21 does exactly what F44/F47 predicted: max bpc 12 → 8 costs nothing on this laptop now. Evidence ready for
  the upstream report (end of project).

### F53. P5: the login waits 0.35 s for the splash's hold and stop, but only Hyprland needs them (2026-12-06 13:20–13:26)

Profile of the 12:53 boot (A21; journal times are right for systemd units, only the kernel's early lines are stamped
late, when journald reads them):

| Step | Time | On the login's path because |
|---|---|---|
| logind ready | 11.943 | |
| `omarchy-splash-hold` (python3 drop-master + inotifywait) | 11.947 → 12.055 (0.11 s) | greetd after the stop, stop after the hold |
| `omarchy-splash-stop` (A6 test copy) | 12.058 → 12.299 (0.24 s) | stop's `Before=display-manager.service` |
| greetd → PAM session opened | 12.302 → 12.428 | |
| user manager (user@1000) | 12.567 → 13.070 (0.50 s; its own job is queued only at 13.019) | |
| uwsm → `start-hyprland` | 13.07 → 13.97 | |
| Hyprland takes the displays | 14.64 | **the only step that needs the splash's sway gone** (DRM master) |

- Why the order (upstream #20404, `docs/boot-splash.md`): the splash's sway holds the displays' DRM master until the
  stop ends it, and hold keeps the picture up between the stop and the next compositor. Nothing in greetd, PAM or the
  user manager touches the displays: logind changes the VT's mode only when Hyprland takes control of the session;
  greetd's `VT_ACTIVATE` of vt1 is a no-op (it is already the active VT, the splash's seatd made a "VT-bound seat" on
  it); `text_mode = false` leaves the console in graphics mode. The adopt file exists from hold's ready on, before
  the stop starts, so `AQ_SPLASH_ADOPT` is decided the same.
- **A22 (designed, not applied):** the stop unit loses `display-manager.service` from `Before=`; `greeter` and
  `login-session` wait while the stop has a start job (`systemctl list-jobs`, 6 ms a check, 5 s at most) right before
  starting Hyprland, exactly what greetd waited for, but ~0.6 s later in the chain, when the stop is long done.
  Upstream draft `prs/omarchy/A22-login-starts-beside-splash-stop.patch` (against origin/quattro 0bf2df860: hook,
  new `default/splash/wait-stop`, greeter, login-session, docs). Upstream tests boot-splash-hook, boot-splash-hold,
  system-login and hyprland-keyboard-layout pass on it.
- Test (`scripts/a22-apply.sh`, no image rebuild): a full copy of the stop unit in `/etc/systemd/system` (wins over
  the hook's `/run` copy; a drop-in can't remove a `Before=`, man systemd.unit), wrappers in
  `/usr/local/lib/omarchy-boot-test/splash/` that log the wait (`omarchy-boot-a22`), and `/etc/greetd/config.toml`
  pointed at them. Expected: up to −0.35 s on root_to_greetd; the risk (as A6 showed) is that the login's user
  manager then competes with the last system units, so only cold boots tell the net.
- **Found upstream: [#20898](https://github.com/omacom/omarchy/pull/20898)** (omarchybot, opened 2026-11-30, open):
  "Speed up boot with low-risk initramfs, splash, shell, and autostart wins". Its commit 2 does our A6's main idea
  (the splash writes its progress state to a file so `stop` skips the cold `quickshell ipc` client, 0.01 s polls)
  and replaces python3 with perl in `hold`'s drop_master; it leaves the hold/greetd order alone ("leaving …
  `omarchy-splash-hold.service` ordering … untouched"). So A6 duplicates part of an older open PR: credit it, and offer
  A6's differences there (settle() writes the final bar value, not just none/progress) instead of a new PR.
- 13:36: A22 applied (owner's OK 13:35); check: stop unit from /etc, Before= without the display manager, ExecStart the
  A6 test stop, greetd has no order on the splash units, the greeter user can run the wait. Preflight PASS 13:37.

### F54. A22 booted twice (13:38, 13:39): the login starts with the hold, and the whole 0.35 s comes off (read 13:40)

| Boot | logind ready | greetd started | hold ready | stop done | user manager | Session 1 | start-hyprland | root → start-hyprland |
|---|---|---|---|---|---|---|---|---|
| A21 12:53 (before) | 11.943 | 12.326 | 12.055 | 12.299 | 12.567 → 13.070 (0.50) | 13.072 | 13.97 | 4.24 |
| **A22 13:38** | 13.640 | **13.682** | 13.750 | 14.072 | 13.946 → 14.246 (0.30) | 14.247 | 15.20 | **3.93** |
| **A22 13:39** | 11.786 | **11.843** | 11.907 | 12.249 | 12.101 → 12.377 (0.28) | 12.391 | 13.54 | **4.02** |

- greetd now starts 0.02–0.06 s after logind; the stop ends while the user manager is still starting, ~0.6 s before
  login-session runs. Its wait: `login-session: waited 6 ms / 5 ms for the splash stop (0 polls)` both boots, i.e.
  only the one check.
- logind ready → Session 1: 1.13 → 0.61 s. Part of that moved into uwsm (Session 1 → start-hyprland 0.90 → 0.95 / 1.15 s:
  the login now overlaps the last system units, as A6 saw), so the net on root → start-hyprland is −0.22 to −0.53 s,
  **−0.375 s on average**; total_excl_typing ~25.02 → ~24.69 (**−0.33 s**). Hyprland's start (taken → ready 1.54 / 1.56 s)
  and everything after unchanged. Nothing looked different to the owner.
- Verdict: A22 works and keeps the splash picture up to the desktop. PR-able as `prs/omarchy/A22-login-starts-beside-splash-stop.patch`
  (end of project).

### F55. P6: tmpfiles itself is ~0.2–0.27 s; the rest is systemd stalling until the NTFS hard disk is mounted (13:41–13:44, read-only)

- `systemd-analyze critical-chain greetd.service` (13:39 boot): `systemd-tmpfiles-setup.service @1.370s +549ms` is the
  longest link before sysinit.target.
- The process itself (13:39 boot, `systemctl show`): started 11.000, **exited 11.265** (86 ms CPU), but the unit was
  marked done only at **11.551**, 0.29 s later. A cold-cache `--dry-run` with debug output (2,486 lines) takes 0.10 s,
  warm 0.15 s; no single rule stands out.
- In that gap systemd (PID 1) logs nothing; then "Finished Create System Files" and "Mounted /home/<user>/hdd" come
  within 4 ms, right after ntfs-3g's "Mounted /dev/sdb1" (11.489). Same on 3 of the last 4 boots:

| Boot | Mounting ~/hdd | ntfs-3g mounted | PID 1 silent | tmpfiles start → done |
|---|---|---|---|---|
| 12:53 | 11.220 | 11.651 | 11.382 → 11.699 | 11.245 → 11.699 (0.45) |
| 13:15 (debug) | 11.518 | 11.962 | (none before 12.5) | 11.602 → 11.789 (**0.19**) |
| 13:38 | 12.793 | 13.231 | 13.013 → 13.234 | 12.950 → 13.380 (0.43) |
| 13:39 | 11.049 | 11.489 | 11.175 → 11.551 | 11.001 → 11.551 (0.55) |

- So F34's "`~/hdd` is nofail and not ordered before local-fs.target: not on the path" was wrong in effect: the NTFS
  mount (ntfs-3g/FUSE on the 1 TB HGST spinning disk, ~0.44 s) seems to hold up systemd's own event loop, and with it
  every unit finishing in that window (tmpfiles → sysinit → basic → logind → greetd). Why PID 1 waits is not proven
  (no strace on this machine; likely PID 1 touching the new FUSE mount before ntfs-3g answers, or the mount helper).
- This is the owner's own setup (an NTFS data disk in fstab), not stock Omarchy. Test idea (owner-setup, not a PR):
  `x-systemd.automount` (+ `x-systemd.idle-timeout` not needed) on the `/home/<user>/hdd` line, so it mounts on first
  use after login; expected up to ~0.3 s off root → greetd. If the stall goes away, it may also be worth a systemd
  issue (PID 1 blocked by a FUSE mount), with a proper trace first.
- 13:48: A23 applied (owner's OK 13:46): fstab line now `…,nofail,x-systemd.automount`; generator makes
  `home-user-hdd.automount` (wanted by local-fs.target); nothing in the boot/login config touches ~/hdd (only comments in
  omarchy-boot-marks.service). Preflight PASS 13:48.

### F56. A23 booted twice (13:56, 13:58): no gain, the stall isn't the disk; both screens went dark after the password (read 14:02)

- Timing: total_excl_typing ~24.77 / ~24.72 (A22 alone: ~24.63 / ~24.75); root → greetd 2.33 / 2.32 (A22: 2.42 / 2.32).
- The disk no longer mounted at boot (`Set up automount home-user-hdd.automount`; first use 34.58 by zoxide). But
  systemd still went silent 11.273 → 11.630 and tmpfiles exited 11.350 yet was marked done 11.630 (98 ms CPU).
  **So F55's NTFS explanation is wrong**: the matching times were chance. This boot the silence ends as the Wi-Fi
  driver finishes loading (iwlwifi 11.433 → "Selected rate control" 11.635), during udev's module loads (sound,
  Wi-Fi, Bluetooth, r8169). Cause not known; needs a trace (systemd debug log or a kernel stack sample of PID 1) — not
  a quick owner-setup fix.
- **A23 undone 14:02** (`/etc/fstab` = original again; `local-fs.target` wants `home-user-hdd.mount`).
- **Owner: "the screen on both monitors went dark after entering the password"** on these two boots. Nothing in the
  logs differs from the A22 boots (13:38/13:39, nothing reported): splash-hold held card1 from 12.24 / 11.99 until
  Hyprland took it (14.51 / 14.30); the stop's order and the login's wait (12 / 7 ms) are the same; A21's module loaded
  every boot; Hyprland adopted the picture on both screens and then did the same commits as on the 13:15 debug boot
  (fastset there); the splash's ui/session logs are identical. A23 touches no display path. Open: when exactly and how
  long (asked the owner); suspects A22 (the login now runs beside the stop) if the A22 boots had it unnoticed.

### F57. Owner's idea: start everything but personal data before the password (option 4) (14:10–14:46, read-only)

- Dark screen detail (owner): "after pressing enter … there is loading bar under the omarchy typography … in the
  middle that screens went dark for a second". The splash's last frame shows the bar part-way, so the dark second is
  most likely between the splash's stop and Hyprland taking the screens (~2 s gap). The NVIDIA driver loads in that
  gap on every boot (12.7–14.5 s, after the stop); the 13:15 debug boot shows no screen change during the bar except
  the laptop backlight restore (11.40) and an fbdev hotplug at 12.388 (before that boot's stop). Not explained yet;
  one drm.debug boot that shows the flash would.
- Hyprland + shell map 529 files, 643 MB (whole-file sizes; Hyprland 182 files 356 MB, quickshell 440 files 599 MB).
  /usr is 17 GB; SSD free 18 GB; pacman cache 12 GB.
- After the unlock the desktop needs 8.6 s (root→greetd 2.32, →Hyprland 1.70, Hyprland 2.35, shell 2.27, 13:58 boot).
  Of that, only the unlock itself must follow the password, if programs and the desktop's settings are readable
  before it. Owner chose that design (option 4); unlock speed-up last.
- Design, security (dm-verity + Secure Boot with own keys; read-only alone isn't enough, since Hyprland settings can
  run commands), estimates and phases: `proposal-system-starts-while-typing.md`. VM tools aren't installed
  (qemu-desktop, edk2-ovmf, swtpm needed); /dev/kvm works; VM disk would go on ~/hdd (332 GB free).
- Mistake 14:15: an inventory command ran `pkexec true` once per path, so the owner got ~10 password prompts; it
  changed nothing. Rule kept: one root prompt per step, announced first.
- 15:00 cleanup (owner's request): pacman package cache (14 GB incl. 2.7 GB of stale `download-*` dirs still to remove),
  ~/.cache/mise (8.3 GB npm + downloads), ~/.cache/yay (5.2 GB), thumbnails, pip, debuginfod, qmltestrunner, 1.2 GB of
  crash dumps. SSD free 18 → 40 GB. Kept on purpose: ~/.cache/omarchy (A2b copies), quickshell/mesa shader caches (boot
  timings), ~/.cache/omarchy-boot-test (live test builds; kernel-build 2.8 GB only for rebuilding A21), browser caches.
- Owner's answers for option 4: Wi-Fi passwords stay encrypted; settings/theme/wallpaper in the signed image (re-sign
  after changes); password box later is fine; Secure Boot explained, decision pending. `sbctl status`: Setup Mode,
  no vendor keys, Secure Boot off.

### F58. Option 4 in a VM: built, boots, unlocks; first timings void (on battery, CPU at 800 MHz) (15:20–17:09)
- Owner 15:20: remove the 2.7 GB of half-downloads (done); record every security topic but do only what the timing
  test needs (checklist in the proposal, §4b: T1–T5 needed, S1–S11 later); Omarchy 4.6 has Secure Boot (opt-in,
  Omarchy's own CA, `docs/secure-boot.md`); VM on the SSD, not ~/hdd (slow disk would
  skew times); no Secure Boot in the test.
- Tools: `qemu-base`, `edk2-ovmf`, `arch-install-scripts`, `erofs-utils`, then the virtio display modules + GTK UI,
  all from archive.archlinux.org (mirror.omarchy.org 404s on those builds). Three password prompts (the first install
  failed on the mirror; the display modules weren't in `qemu-base`).
- VM (`~/vm`, scripts `scripts/vm-build.sh`, `scripts/vm-setup.sh`, `~/vm/run.sh`, `time-boot.sh`, `entry.sh`,
  `qmp.py`): a copy of this laptop's system (18 GB, no personal files: no browser data, Wi-Fi/Bluetooth/ssh keys, /opt,
  keyring; VM user password `omarchy`), same layout (ESP + LUKS2 + btrfs @/@home/@log/@pkg), the laptop's LUKS cost
  (argon2id 1 GiB, t=7, 4 threads → unlock 2.10 s as on the laptop). Root SSH with a VM-only key; ufw allows 10.0.2.2.
  Timing: an initramfs hook writes READY to the serial port when the password box shows; the script types the
  password like the owner (2.7 s incl. 0.3 s reaction); rows from `scripts/boot-row.py` on the guest's journal.
- Option 4 (`experiments/opt4/build-in-vm.sh`): erofs (lz4hc) of the VM root + the user's settings on vdb (10.8 GiB), dm-verity
  tree on vdc, root hash on the boot entry; systemd initramfs (`sd-verity`, `sd-volatile`): verity root + RAM overlay;
  no password at boot; autologin → Hyprland + shell → `opt4-lock-at-start` locks the shell → password → PAM
  `pam_exec` → root `opt4-unlock` opens LUKS and mounts @home → lock gone. Works end to end (16:28–16:30, 2D):
  `veritysetup status root` = verified, / = overlay, /home = /dev/mapper/opt4-data[/@home] after the password.
- The charger was unplugged at 15:02 (upower history); battery hit 0 % at 16:40, upower's suspend-then-hibernate
  failed (nvidia suspend -5), and the CPU was clamped to 800 MHz (sha256 96 MB/s vs 396 MB/s at 17:07 on AC).
  So every VM row 15:53–16:36 is void: baseline (25.15/24.99/25.67) and option 4 (37 s to the lock, typing lost).
- Lessons from those runs (valid as direction): (1) the lock takes input only at `secure=true` (Hyprland confirms
  the lock covers every output), not at `session-locked=true`; READY and the row now use `secure`. (2) The lock's
  shaders were never compiled in the VM, and option 4 loses anything written before unlock: the lock was shown once
  in the normal system (17:0x; locked → secure 0.12 s) so the image carries its caches. (3) Cold reads: erofs alone is
  as fast as btrfs-on-LUKS (572 MiB of Hyprland/Qt/LLVM/Mesa files 2.06 vs 2.12 s); dm-verity is the cost. On AC,
  1 GiB: raw 2.18 s, verity sha256 3.63 s, sha512 2.80 s → image rebuilt with sha512 (17:09). (4) The option 4 boot
  image is 63 MB vs 174 MB: the firmware loads it ~2.9 s faster (loader 4.2 vs 7.1 s in the VM).

### F59. Option 4 on AC, 3 alternating pairs: +1.3 s slower as first built; the box must come early (17:19–17:24)
- Rows: timings.md section D. Normal 24.88 / 25.83 / 24.92; option 4 26.04 / 27.25 / 26.13 (incl. typing).
- Option 4 boot (17:22, s after kernel start): root mounted 2.11 → greetd 4.33 → start-hyprland 5.95 → shell
  launched 8.58 → lock requested 11.18 (shell needs 2.6 s before it answers) → cover gone 12.11 → lock takes input
  (`secure`) 13.32 → password 15.79 → home mounted 19.77 (unlock 3.99 s wall, 9.3 s CPU) → lock gone 19.80.
- Normal boot (17:22): password box 2.54, root 8.19 (after typing + 2.10 s unlock) → greetd 9.28 → start-hyprland
  10.80 → shell 13.01 → cover gone 16.05. Machine work without typing/unlock ≈ 11.25 s vs 12.11 s in option 4
  (verity reads + everything starting at once: +0.9 s).
- Why slower: the box is drawn by the finished desktop, so the 2.7 s of typing overlap no work at all, and the unlock
  then runs serially and slower inside the running system (4.0 s vs 2.1 s in the initramfs; cause open: memory or
  CPU frequency; argon2 needs 1 GiB). Gains that are real: the boot image is 63 MB → loader −2.6 s (an independent
  idea: a smaller UKI helps normal Omarchy too, if the firmware read is the cost on the laptop as well).
- Next design (owner's original wording: "load hyprland, quickshell ... while the login page is up"): keep Omarchy's
  splash box at ~2.5 s, let the boot continue behind it on the verity root (no password needed), hand the typed
  password to the unlock in the real root, and let Hyprland take the screens from the splash (the existing hold /
  adopt handoff) once the session and the home are ready. Expected: desktop ≈ max(box 2.5 + typing 2.7 + unlock 2.1,
  machine work ~12.1) ≈ 12.1–12.5 s after kernel start vs 16.05 normal (−3.5 to −4 s), plus the loader effect.
  Open question: the splash's password path (plymouth-style `ask-for-password` → `answer`) must keep working after
  switch_root, since the boot no longer waits for it.

### F60. Option 4, design 2 "early box": −4.6 s in the VM (−3.3 s from loading while typing, −1.3 s loader) (17:26–17:56)
- Owner 17:2x: "the key to success is parallel work ... when I type my pass, the shell and hyprland load."
- How (files `experiments/opt4/v2/`, image builder `experiments/opt4/build-in-vm.sh` + `v2/image-part.sh`, boot image `v2/boot-in-vm.sh`):
  Omarchy's splash is unchanged. After switch_root it can open no new path and the initramfs's shell is gone
  (`default/splash/ui/shell.qml` notes), so hook `opt4v2pre` (before `omarchy-splash`) mounts a tmpfs on
  `/usr/lib/omarchy-splash` (switch_root deletes only the initramfs's own files), copies the splash files in, puts a
  static `answer` there (`v2/answer.c`: stores the password, mode 0600, returns at once) and writes the splash's
  `request`. Hook `opt4v2`: veritysetup + erofs + tmpfs overlay as the root (needs the dm udev rules, as `encrypt`
  adds; without them veritysetup waits for udev forever, first try 17:49). In the real root,
  `opt4-early-unlock.service` reads the password through `/proc/<splash pid>/root/usr/lib/omarchy-splash/pw`, opens
  LUKS, mounts @home; a drop-in makes `omarchy-splash-stop` wait for the typing (and A22's wait-stop cap goes 5 s →
  10 min in the image), so the box stays until Enter and Hyprland takes the screens right after.
- First run (17:52, 2D): box up, `systemctl list-jobs` showed the system and the autologin session running behind it
  with the stop waiting; after Enter: password received 16.60 → start-hyprland 17.83 → home mounted 20.75 → cover
  gone 23.26 (2D is slow).
- Timed (3D, timings.md D): normal 24.69 / 24.48 / 25.26; design 2 19.42 / 20.57 / 19.43. Enter → desktop: 10.8 s →
  7.6 s; the unlock takes 4.4 s beside Hyprland (CPU shared) and finishes before the shell (home → cover 2.8 s).
- Separate finding: the loader. Normal entry 174 MB UKI with Limine's `#hash` check: 6.9 s; design 2's 169 MB UKI
  without a hash: 5.6 s; design 1's 63 MB without: 4.3 s. So Limine hashing the UKI costs ~1.3 s in the VM and the
  firmware read ~12 ms/MB. To test on the laptop (candidate: entry without the hash, or a smaller UKI); the hash is
  integrity, so a trade-off to state.
- Not done in the test (proposal §4b): signed root hash, Secure Boot, the password kept in RAM briefly (a tmpfs
  file, root-only, deleted after use; a kernel keyring would be better), what runs before unlock sees no personal
  data (personal autostart apps must wait for /home).

### F61. Option 4 variants a (no splash, Hyprland draws the box) and b (splash hands over to Hyprland while typing): both lose to design 2 (19:58–20:22)
- Owner 19:5x: test "what happens with or without the splash" on the system image: (a) no splash, Hyprland draws the
  box; (b) splash first, Hyprland takes over while the password is typed, same-looking box.
- How (`experiments/opt4/v3/`, boot images `v3/boot-in-vm.sh`, entries 6 and 7): the box is the splash's own `Splash.qml` turned
  into a session-lock surface (`SplashLock.qml`, made by sed: same drawing, `WlSessionLockSurface` instead of a layer)
  in a small Quickshell config (`box-shell.qml`), started first at `hyprland.start` (`autostart-add.lua`); its password
  goes to design 1's `opt4-unlock` socket (LUKS + home), then the lock goes. (b): the splash's `shell.qml` gets an IPC
  call `opt4 handover` (`splash-ipc.qml`) that returns the field's text and stops taking keys; `handover` (ExecStartPre
  of the splash stop, which no longer waits for the typing) hands it over in a user-only tmpfs file; the box starts
  with it. The few new files ride in the boot image and are copied into the RAM overlay by a late hook (`hook-opt4v3`)
  instead of rebuilding the 11 GiB image; in the real design they belong in the signed image. Harness: BOX on the
  serial port when the box is `secure` (watcher ordered after the journal flush: started earlier, `journalctl -f`
  missed the line, 20:06); (b) typed by `~/vm/type-gap.py`.
- Both work end to end (a 20:06, b 20:11): box drawn, password → home mounted → lock gone; in (b) the 7 typed
  letters arrived in the desktop's box (`prefilled 7 characters`).
- Timed (timings.md D, 20:11–20:17): normal 24.42, design 2 19.05, a 24.02, b 23.41 s (power on → desktop, incl. typing).
- Why a loses: the box comes at 8.9 s after kernel start (systemd → greetd 4.0, start-hyprland 5.4, Hyprland's start
  event 7.9, box 8.75), not because of file size (Hyprland + its libraries are ~120 MB; the 572 MiB in F58 was Hyprland
  + Qt + LLVM + Mesa + the shell together). The desktop is ready ~0.6 s after Enter, so loading did overlap the
  typing; but the unlock then runs alone after Enter and takes ~5.9 s.
- Why b loses: the session is ready at ~4.8 s, when the owner has typed almost everything (box 2.5 + typing 2.7); the
  splash must let go of the screens before Hyprland can start (DRM master), and Hyprland + box take ~4.1 s, during
  which keys go nowhere. With the owner's speed the handover always lands in the typing.
- The unlock in the running system (argon2id, 1 GiB, t=7, 4 threads): 2.10 s in the boot image, 2.82/2.91 s on an
  idle desktop (`cryptsetup open --test-passphrase`, 20:19), 4.1–4.4 s beside Hyprland's start (design 2), 5.7–6.8 s
  right after the desktop's own startup (a, b: autostart, prewarm). Design 2 wins because its unlock hides behind
  Hyprland + shell (~7 s of work). Lesson: with the box early, the unlock should overlap the desktop's start, not
  follow it. The unlock speed-up (4b, owner: last) would help a and b most.
- Image check cost: one boot to desktop + idle read 738 MiB through the verity device (sha512); at the measured
  +0.6 s per GiB (F58) that is ~0.45 s of CPU spread over the boot, not one wait. Limine's whole-file BLAKE2B check of
  the boot image (F60): ~1.3 s up front.

### F62. Design 2, after Enter: reading the desktop's files while typing is −1.3 s; prewarm and unlock priority no gain (20:50–21:22)
- Owner 20:4x: "start working on it" (the next lever: Hyprland + shell after Enter, ~6.3 s).
- Profile (no code): page-cache snapshots of the system image's files (`fincore` on the lower erofs, /run/opt4/ro) at
  the box and at "startup-cover: gone" (`cachewatch.sh`, scratch). Between box and desktop **865 MiB** of the image
  was read: Chromium 266 (the browser prewarm, started 2 s into the session, reads it while the shell loads), Mesa +
  LLVM 191, other 105, NVIDIA's EGL libraries 94 (VM only: glvnd loads them although the VM has no NVIDIA GPU), Qt +
  Quickshell 84, image/video codecs 81, Hyprland 22, Python/uwsm 11, fonts 7. At the box the system boot itself had
  read 86 MiB (167 MiB unpacked). SSH works at the box in design 2 (the system boots behind it).
- **The shell loads all 44 Qt image-format plugins** (kimageformats: HEIF, AVIF, JPEG XL, RAW, EXR, JP2, …, and QtPdf),
  which pull in x265, aom, dav1d, rav1e, SVT-AV1, libraw, OpenEXR (~81 MiB). The laptop's running shell has the same
  (34 plugins, x265, libraw, OpenEXR, QtPdf mapped). Normal Omarchy is affected too. Trigger not found yet: the
  background paths are resolved to real `.webp` files; an offscreen test (no screen) loads none. Next: trace it in a
  real session (gdb on dlopen, or QT_DEBUG_PLUGINS).
- Experiments (`experiments/opt4/v4/`, hook `opt4x`, entry command line `opt4.x=...`; files into the RAM overlay as in experiments/opt4/v3):
  - **prefetch**: `opt4-prefetch.service` (sysinit, Nice 10, best-effort IO prio 7) reads the 1,681 files (599 MiB)
    the desktop read, minus Chromium, with 4 parallel `cat`s: 3.0 → 5.3 s after kernel start, inside the typing.
    **−1.36 s and −1.32 s** in two sets (timings.md D). Hyprland's start 2.4–2.8 s → 1.05 s; shell launch → ready
    2.7 → 2.1–2.3 s; desktop at ~10.5 s after kernel start instead of ~11.8. It delays uwsm by ~0.6 s (start-hyprland
    6.45 vs 5.84 s; the prefetch's reads end at 5.3–5.4 s), still a net win.
  - **noprewarm** (browser prewarm masked): no gain (19.28 vs 19.18 s). Chromium starts 2 s into the session and
    the shell is nearly done by then; its reads land after the reveal.
  - **unlockprio** (unlock with Nice=-15): no gain (18.46 vs 17.76 s), the unlock did not get faster (4.6–6.3 s). So the
    unlock's slowness in the running VM is not CPU sharing among the guest's processes; suspect the host side (QEMU's
    3D rendering threads share the laptop's cores with the vCPUs) or memory. To be measured on the laptop, not the VM.
- After Enter with prefetch (s after kernel start): Enter 4.6 → login session 5.07 → user manager 5.39 (the system's
  own boot is still ~0.8 s from done at Enter in the VM) → start-hyprland 6.4 (uwsm ~1 s) → Hyprland ready 7.5 →
  shell 7.6 → background ready ~9.9 → cover gone ~10.4. Unlock beside it: home mounted 9.2–9.5. Critical path now:
  uwsm + Hyprland + shell + the 0.43 s fade; the unlock is just ahead of the shell.
- Before: readahead at boot existed (Ubuntu's ureadahead; systemd-readahead, removed in systemd 217, 2014, as giving
  little benefit on SSDs). The difference here: the reads go into the typing window, when the machine waits anyway.
  For a real design, the list would be recorded at a boot and built into the signed image with each update.

### F63. S1 (Hyprland waits for Enter, nothing before it does): no gain in the test; the unlock under load on the laptop: 2.76 → 4.4 s (21:41–22:36)
- Owner 21:4x: list what runs in parallel while typing; idea: load the display early so Hyprland comes sooner.
  Analysis in proposal §0 (S1/S2/S3) and §0b (machines, PR-ready prefetch, settings in the image).
- Profile (no code), all v4/v5 runs: without the prefetch the system reaches system init ~3.9, greetd ~4.1 and the
  user manager ~4.5 s, before Enter (4.6); then Enter holds the chain (uwsm 0.7 s after Enter, Hyprland 6.4). With
  the prefetch the same marks are 4.6 / 4.9 / 5.5 (**the prefetch pushes the system's own boot back ~0.8 s**), but
  Hyprland and the shell run from memory (cover gone 10.4 vs 11.8). Chain (systemd-analyze, design 2): zram swap →
  local-fs → tmpfiles 0.25 s → D-Bus → logind → user-sessions → greetd; then PAM, user@1000 (0.25 s), and A22's
  `login-session` waits for the splash stop *before* `uwsm start`. uwsm starts Python 3 times (~1 s with Hyprland's
  start-up); its 200 KB `main.py` has no bytecode cache in the package and users can't write one into /usr, so each
  start compiles it (~40 ms in the VM): small, upstream-able (Arch packaging).
- The VM's disk scheduler is kyber, which ignores I/O priority: the prefetch's "low priority" did nothing.
- S1 test (`experiments/opt4/v5/`, entries 7/8): `login-session` without the wait; user unit `opt4-gate` (no time limit; polls
  until omarchy-splash-stop is active) ordered before Hyprland's main service; "gentle" = one reader, idle CPU class.
  Works (smoke test 22:28). Timed (timings.md D, 22:29–22:32): prefetch 18.72, + gate 18.30, gentle + gate 18.64 s:
  within noise. The gate held Hyprland 16–27 ms: with the owner's 2.7 s typing the system boot, not Enter, is what
  Hyprland waits for. Gentle did not bring the boot earlier and finished later (6.6–7.1 s). Kept for slower typing
  (there the gate lets the session and uwsm run during the typing); not measured with slow typing yet.
- **Unlock under load on the laptop** (22:33–22:36; nothing on the disk: LUKS2 test file in RAM, laptop's argon2id
  settings, cryptsetup's own code, dummy password): alone 2.76 s (desktop running; 2.1 s in the initramfs), with 4 busy
  threads 4.36–4.41 s, 6 threads 5.91, 4 + memory copy 5.97. With the load at nice 19: 4.45 s, no better. So the VM's
  4.6 s was not a VM artifact: argon2's 4 threads share the 4 physical cores (Hyper-Threading does not help a
  memory-heavy job), and CPU priority can't fix it (also matches F62 unlockprio).
- Consequences: after Enter the unlock (~4.4 s with the desktop starting beside it) and Hyprland + shell (~6 s)
  slow each other down. Less work for Hyprland + shell counts twice (its own time and the unlock's); work moved before
  Enter counts too, but in the test the typing window is already full with the system's own boot. Next levers: keep the
  prefetch from delaying the system boot (start it later / order by first use), the shell's 44 image plugins, uwsm.

### F64. Astra password prompt comparison · 2026-12-13

[Section E](timings.md#e-astra-kvm-password-prompt-only--2026-12-13) records four owner-run KVM pairs. All four favored original Astra by small margins. No earlier READY signal was observed with the pinned dev session. Both use the same vm-serial-marks hook, which polls the splash ready file every 10 ms. The session variant includes extra initramfs content, but its new login manager runs after unlock. The experiment cannot assign a cause to the difference or measure first visible pixels. The old 17.76 s result includes a different boot path and a full desktop.

The owner chose hardware for performance and disposable guests for functionality and recovery. The December 13 19:57 laptop row reached the password marker about 14.09 s from power-on. The long pause before unlock excludes it from comparisons. On the new shell, boot-row.py labels the in-process reveal endpoint as shell animation. Validate it against a physical observation of the first usable desktop. The desktop can still be drawing after that log event.

## F65. First updated hardware boot · December 13, 23:59

See timings.md F. Firmware plus loader plus prompt was 14.15 s versus 14.09 s in the preceding boot. Root mount to cover end grew from 10.33 s to 12.62 s. Different cover endpoints and long previous password pause limit comparisons. In particular hypr_ready spans Hyprland start through shell launch, 2.35 to 4.43 s. Shell launch to cover end went from 4.07 to 4.81 s. Do not assign causal effects to the kernel or cache from this one boot.

Native splash released at 11.41 s after kernel start. Hyprland took the display at 15.55 s. Aquamarine logged picture adoption on eDP-1 and HDMI-A-2, modesets and replacement with rendered frames. Shell launch 18.23 s, cover ready 20.82 s, media ready 22.84 s, animation end 23.04 s. The display takeover to cover readiness interval of 5.27 s is not a measured blackout. The 2.02 s from cover readiness to media readiness includes work beyond image decoding. The wallpaper marker fires on a frame after base.ready. BackgroundIntro.qml draws a logo with no progress bar. default/splash/stop only transfers bar progress on the older fallback path. The earlier A21 driver and A22 wrappers are inactive.

Repeat without changing the displays or configuration. Compare root mount to cover end and phone time. Video timestamps for logo disappearance and return can localize the black interval. Verbose report tested against both the preceding and updated boots.

## F66. December 14 00:25 repeat

Same build, eDP-1 and HDMI-A-2. Phone about 27 s to wallpaper, journal 27.21 s to animation end. The first boot slowdown did not repeat. Root mount to animation end fell by 4.06 s. Hyprland start to shell launch fell 2.10 s and shell launch to reveal end fell 1.74 s. Media readiness followed cover readiness by just 0.32 s. Cache warming is plausible but unproven.

Estimated power-on clock from boot-report.sh -v 0 gives splash release 19.54 s, display takeover 22.54 s, shell launch 24.14 s, cover ready 26.46 s, animation end 27.21 s. Owner estimates darkness at 21–25 s. Its onset may precede display takeover. The similar duration of the 3.92 s takeover-to-cover interval does not establish a match. Both displays adopted and later replaced the picture. No explicit hold timeout or release recorded. Check active startup hold settings via scripts/check-handoff.sh before changing drivers or the cover. No live changes.

## F67. Desktop handoff settings, December 14

Owner confirmed misc.startup_hold_layer = overlay:omarchy-background, matching BackgroundIntro.qml, and the default misc.startup_hold_timeout = 5000 ms. Both outputs showed XRGB8888 and sRGB with DPMS on at query time. eDP-1 rotated with transform 3 at 1.25 scale, HDMI-A-2 unrotated at scale 1. Adoption and eventual rendered-frame replacement logged on both. No timestamped release or timeout. Current monitor settings do not establish panel power during startup.

Keep the hold timeout unchanged. For one diagnostic boot only, append drm.debug=0x06 log_buf_len=16M to the selected linux-omarchy cmdline in Limine's temporary editor. Run bash scripts/handoff-trace.sh in a desktop terminal. The filter found known backlight off/on events in archived A10 logs and both fastsets in A21. It does not record pixels or prove screen contents. Diagnostic logging may affect elapsed time.

## F68. Missing progress bar, December 14

Owner asked why the bar disappeared after Enter. This changed on both sides of the handoff. Compare docs/boot-splash.md at 03326da51 (Progress) and 02e76235e (Reveal). The original Quickshell splash animated a synthetic percentage and the cover continued the saved value toward 95% until shell readiness. The local A6 stop shortcut preserved that handoff. Upstream cbc96b066 (#21888) moved to the native splash and removed the cover bar. 196bf5d06 (#22198) migrated existing installs. Our port retained these changes.

On this laptop the boot image inventory contains native omarchy-splashd, not the former Quickshell UI. The session log confirms native release. [v0.1.2 main.c](https://github.com/omacom/omarchy-splashd/blob/v0.1.2/main.c) consumes the preview progress argument without applying it. The progress phase exists, but scripts/check-splash-bar.sh found identical logo-only and progress images at 0, .25, .65, .95 and 1 on 1920x1080 and 1920x1200 (scale 1 preview). The password control differed at both sizes. The installed default/splash/stop only exports the progress file on the legacy path. The current BackgroundIntro.qml draws a logo and fades it over 160 + 40 + 280 ms. This cannot explain four seconds of darkness. A late shell-only bar would miss almost the entire wait.

The 00:40 boot had no diagnostic kernel options. Root mount to reveal end 8.51 s. No new blackout duration reported. No boot changes. For a visual handoff test, distinguish the last native frame from the first shell cover with a small visible mark on the latter, then correlate with the phone clock. Preserve the native unlock path.

## F69. December 14 00:59 stripe boot

Owner reports both monitors dark from approximately 19–20 s until near 26 s, then marked logo for under a second and wallpaper. The stripe was static. Both callback messages appeared within 0.1 ms of one another. The journal clock puts root mount at 19.48 s, splash release 20.38 s, device takeover 23.32 s, first cover callbacks 27.23 s, media ready 27.56 s, reveal end 27.99 s. The 6.85 s release-to-callback interval is consistent with the estimated duration but the two clocks differ. Callbacks do not establish when the screen physically changed. Holding an open DRM device does not establish that the image stayed visible. The 0.1.2 native drm.c handoff does not check the CLOSEFB return value before logging elapsed time.

Prepared scripts/display-probe/run.sh arm for one diagnostic boot only. It checks display metadata and preflight, then installs a service outside the boot images. A state marker prevents repeated sampling. The report action removes the service after a completed sample. The off action is for manual cleanup. Only display metadata is sampled. The service may miss early events or momentary changes, and unchanged identifiers cannot establish pixel contents. Do not treat this boot as a benchmark.

## F70. December 14 08:54 one-boot display probe

Boot edcf5700ceb3462f9a99fa83551f6b22. Both pipes remained active and visible in reported samples. Intel backlight read 937. Splash release at 11.43 s did not immediately displace FB 152/155. Both first reported FB 153 at 13.042 s, between greetd session open (12.917) and logind session announcement (13.046), before Hyprland launch (13.62). First samples away from 153 were 18.255 (eDP) and 18.358 (HDMI), near the shell cover callbacks. Shared interval approximately 5.2–5.3 s. No pixel capture or owner observation of darkness supplied for this boot. A10 boot a465c1a8 logged FB 153 for fbcon on both outputs, but identifiers can change. Check current allocator with scripts/display-probe/owner.sh before reboot. No causal attribution to PAM, greetd or a specific kernel path yet.

The holder timed out at 32.527 s despite actual picture adoption and replacement. Its marker reflects logind detection only. The timeout occurred after animation end at 19.04 s. Probe removed. The stripe remains active.

## F71. December 14, confirmed console takeover

The owner ran scripts/display-probe/owner.sh on the F70 boot. FB 153 was allocated by [fbcon], size 1920x1200. Both displays switched to that console buffer after splash release and before Hyprland started. First shared sample approximately 21.51 s from power, first different samples 26.73 and 26.83 s. This fits the earlier visual report. No pixels were recorded. It does not identify the process requesting the console or establish the color shown.

Linux 7.3.6 source offers multiple paths. In drivers/gpu/drm/drm_file.c lastclose calls drm_client_dev_restore. In drivers/video/fbdev/core/fbcon.c a mode switch back to text can force fb_set_var via FB_ACTIVATE_KD_TEXT. See drm_fb_helper_set_par in drivers/gpu/drm/drm_fb_helper.c. Holding an open device across the gap addresses the former path. Check which path actually executed before changing any login or console behavior.

Updated scripts/display-probe/run.sh arm to run desktop preflight and test a private [ftrace instance](https://docs.kernel.org/trace/ftrace.html) before enabling the unit. It requires an exact ten-function filter. The 15 s sample records monotonic task and kernel function names for display calls alongside i915 samples. Trace events may include other GPUs. Correlate timestamps, do not infer success from a call alone. Report now checks this installation ran, looks up the shared allocator and removes the completed probe. If incomplete, collect journal output before run.sh off. The cyan marker remains installed. Synthetic tests passed. Live tracefs and unit verification pending on laptop.

## F72. December 14 09:05, caller trace missed the transition

The probe used 5.983 CPU seconds and hit its 20 s runtime limit before reporting the trace. Splash released 12.19, trace began 17.966, first sample 17.975 already showed shared FB 153. Holder deactivated 18.181, greetd started 18.30 and logind announced the seat at 18.319. The shared buffer preceded all three events. Its allocator still needs same-boot confirmation. No caller identified. This boot does not establish a normal startup time or physical blackout duration.

The failed unit remains installed with its used marker. Run owner.sh on the same boot, then run.sh off. Cleanup accepts the exact old script hash. Revised run.sh arm tests one built-in i915 intel_plane_update_arm event in a private trace instance with kernel stacks. Setup over 0.5 s fails the check. Sample up to six seconds or until both outputs share a visible buffer after release. Print partial trace on termination. An asynchronous worker may obscure the requesting process. Fixture tests passed, live check pending. No boot image changes.

## F73. December 14 09:19 · Intel polling worker switched both outputs to fbcon

Boot d1da1d0e90474e63bdbd4ead6170ec38. Trace setup 38 ms. Splash released at kernel 10.69 s. At 10.716 the holder marker existed and the display buffers were still 152 and 155. At 13.021833 (B) and 13.021887 (A) the same kworker/2:1-84 committed via output_poll_execute → drm_client_dev_hotplug → drm_fb_helper_hotplug_event → drm_fb_helper_set_par → drm_client_modeset_commit → Intel atomic update. Both reported FB 153 at 13.037, light 937, still held. Owner confirmed [fbcon] 1920x1200. Session takeover marker 13.72. Probe stopped at first shared sample and was removed. Console switch about 21.44 s from power. Desktop stripe callbacks about 26.03 s. Actual console duration and pixels unknown on this run.

Linux 7.3.6 drivers/gpu/drm/drm_probe_helper.c defines a 10 s polling period. The worker can also deliver delayed events. No identified connector or evidence of physical unplugging. drm_fb_helper.c defers hotplug if drm_master_internal_acquire fails. In drm_auth.c that check fails with an active DRM master. The Omarchy holder keeps a descriptor open but drops master. This explains how the console can replace the splash while the descriptor remains open.

Control for F70 and F73, pending owner run. Arm the 12 s metadata-only follow mode, pass live preflight, leave both monitors connected, wait ten seconds at the visible password prompt before typing. This moves splash release beyond kernel 13 s. Check both panels visually and collect report. Sampling starts in real root, so it cannot observe the earlier poll during the wait. Compare retained buffers and any shared switch against release and desktop callbacks. A clean run supports timing sensitivity but does not prove a specific connector changed. No permanent delay, polling change or console change proposed.

## F74. December 14 09:37 · Delayed password control

Boot eb868c02cf4541c8a76c6eee12101f69. After ~12.73 s at the prompt the splash released at kernel 20.88 s. The holder logged session takeover at 23.878. The probe saw FB 152/155 on eDP/HDMI before and after release. First sampled replacements were HDMI 27.870 and eDP 27.973, near the stripe callbacks at 27.74. No shared buffer reported in 111 samples. Aquamarine logged adoption on both and replacement by rendered frames. Service removed.

This supports a timing-sensitive handoff. The release-to-session interval remained ~3 s (F73 3.03, F74 3.00) but moved past the previous 13.022 s console commit. The probe could not observe the earlier poll. Early display initialization also differed (fb0 1.82 vs 2.86 s). Buffer IDs alone cannot establish what was visible. Confirm visual continuity before choosing a fix. Preserve normal password timing, display hotplug and console recovery.

## F75. December 14 09:37 visual follow-up

Owner saw a continuous laptop logo, shorter darkness on the external display only, and no cyan stripe. Correction to F69 and earlier interpretations where relevant: a visible bar was not positively identified as the cyan marker. BackgroundIntro.qml logs a FrameAnimation tick gated by window visibility. It does not confirm physical presentation. In F74 there were about 350 ms from that callback to reveal start. Both adopted pictures were logged as replaced by rendered frames. Aquamarine logged modesetting both outputs, which alone cannot distinguish full modesets from fast updates.

F74 rules out a sustained shared console buffer during the sampled interval as the explanation for all HDMI darkness. A brief HDMI reset remains possible. Prepared scripts/display-probe/run.sh arm to repeat the delayed prompt control with Intel pipe enable and disable events in a private trace alongside the 12 s samples. Linux 7.3.6 intel_crtc.c emits these near vblank off/on, not at the monitor. Compare B (HDMI) against A (eDP) and release, session takeover and first rendered frames. No events cannot exclude sink resynchronization or a blank image. Probe starts in real root and cannot explain events before setup. No active display changes.

## F76. December 14 09:37 · System and user critical chains

Owner supplied systemd-analyze time, blame and critical-chain for greetd, graphical.target and omarchy-hyprland.service. Compared with the journal for F74. No SVG plots available at review. PID 1 reached graphical.target at kernel 23.488 s, about 31.97 s from power. Hyprland was already starting at 23.179 s. NetworkManager's 974 ms is on the path to multi-user.target, with power-profiles-daemon following it. Neither appears on the reported greetd path. User manager startup took 349 ms inside the login interval. Do not add these overlapping durations.

The greetd chain includes journal flush (573 ms) then tmpfiles (513 ms). Journald reported 26.497 ms of flushing for 1046 entries. Unit elapsed time includes other work and waiting. On F73 the flush unit was about 148 ms, yet root to greetd differed by only 0.13 s. F56 already tested deferring the HDD mount without repeatable benefit. Preserve logging, PCR barriers and normal mount behavior.

Of 8.55 s from root mount to reveal end, about 2.51 s preceded greetd, 0.71 s led to Hyprland launch, 2.258 s elapsed in compositor startup including readiness checks and about 3.08 s remained after service activation. First shell desktop-ready signal at 26.285 preceded background plugin creation at 27.389. Cover callback 27.740, wallpaper decoded 28.073, media ready 28.090 and reveal end 28.516. Desktop-ready alone cannot release the cover. Investigate work preceding background creation before changing reveal gates. Time intervals are not predicted savings.

## F77. December 14 09:37 · Hyprland readiness split

Owner systemctl timestamps, same boot as F76. Service activation 09:37:32.107112–34.365282 (2258.170 ms). ExecStartPost wait-ready ran 34.340090–34.365251 (25.161 ms, exit 0), after 2232.978 ms. Only 0.031 ms remained before active. default/hypr/autostart.lua dispatches omarchy-launch-shell before session finalize. The shell can start concurrently with readiness checks. Keep the check. The boot-row.py summary column hypr_ready actually ends at shell launch (2.277 s), whereas the verbose service marker ends at 2.258 s.

User journal kernel times: starting 23.179367, Hyprland greeting 23.622389, stdout logging disabled 23.730309, wrapper event 25.412804, service active 25.437535, shell config launch 25.456086. The quiet interval cannot identify a blocker. Profile compositor/display initialization before changing service ordering.

Journal flush and tmpfiles main process elapsed 573.396 and 513.604 ms, unit CPU 11.928 and 83.137 ms. Exit to active only 0.312 and 0.337 ms respectively. The long post-exit gap in F56 did not recur here. CPU accounting alone cannot identify I/O or time spent in other services.

## F78. December 14 09:54 · Hyprland cycles pipe B during delayed control

Boot d7b516f496424af485bbd7889d799c32. Private i915 trace started at kernel 20.987 s, after splash release at 20.97. Hyprland-1270 disabled pipe B at 25.525209 and enabled it at 25.542199 (16.990 ms between tracepoints, about 34.01 s from power). No pipe A cycle in this window. These markers bracket a driver operation. They do not measure monitor blackout or sync time. This is a plausible cause of F75's HDMI-only interruption. No visual observation yet for F78. No shared buffer reported across 111 samples. HDMI first sampled away from FB 155 at 28.068. The brief cycle between samples shows why active=yes alone cannot establish continuity.

Aquamarine adopted and replaced both pictures. The holder timed out at 42.276, after the desktop reveal at 28.70, explaining the missing takeover marker. Current HDMI config and Aquamarine both specify 1920x1200 at 59.88 Hz. No evidence yet identifying the property that triggered the modeset. F52's AVI infoframe finding involved the older splash and cannot be assumed here. The cycle started ~2.1 s after Hyprland launch. The 17 ms interval alone does not explain that elapsed time. Probe removed. Keep the two-output fbcon problem separate.

## F79. December 14 · Return to Design 2 for a 19 s laptop target

Owner prioritized speed over further display tracing. [Budget and trial procedure](../proposals/P06-astra-6.3/target-19.md). The earlier v5 VM read 599 MiB from 1,681 files with four readers and delayed system initialization. The new optional warm guest uses one reader, 15 public paths on the verity image, 128 KiB chunks, a 64 MiB ceiling and a one-second soft deadline. The stop marker comes from the existing unlock wrapper. No login gate was relaxed. The first development guest was stopped after overlay installation to fix directory permissions during staging. Two fresh TCG runs exercised the corrected build. Both readers hit their deadline after two files, so they do not establish full-list performance. Gate, hook, notices, port, prompt and bounded reader tests passed.

The independent laptop test in scripts/desktop-warm uses the installed versions of those 15 files. It can start only after root unlock. Local read check passed for 59,460,496 bytes. ShellCheck and simulated install, refusal, cancellation, reporting and cleanup passed. The sandbox denied systemd-analyze's socket options. The owner-side arm action requires live verification and shell preflight. No service installed or host boot files edited during preparation. Do not mix the display probe with this trial.

[Guest results](../proposals/P06-astra-6.3/vm/README.md#optional-bounded-public-reads--december-14). Wrong password blocked. Correct password reached verified home and reveal marker. Last sampled frame still showed the splash, as in guest 9. Desktop usability remains unconfirmed for this mode.

## F80. December 14 10:15 · Post-unlock reader did not improve this boot

The service succeeded (11.257704 to 11.569907 kernel seconds, CPU 90.818 ms, disk reads 62,087,168 bytes). Finished before greetd at 12.83. Versus F73 the start-to-shell segment shrank by 0.12 s and the shell-to-reveal segment grew by 0.13 s. Root-to-reveal differed by +0.02 s. These point differences are within observed variation. No demonstrated gain. Leave disabled. The previous boot included a deliberate wait. This experiment does not decide the value of pre-unlock reads from a separate verified image.

The password prompt arrived at power +14.25 s. Kernel i915 1.58, fb0 2.87, splash starting 3.41 and ready 5.77. At the observed typing and estimated unlock costs, root mounted at 18.84 s. Prioritize earlier prompt and overlapping public work. Old A21 vermagic 7.3.6-11-omarchy differs from -17. Kernel and header cached BUILDINFO agree on the PKGBUILD digest. proposals/astra-6.3/kernel/recipe.py checks it against downloaded text without executing it. Local checks and mock selection passed. GitHub DNS unavailable here. No rebuild or live changes.

## F81. December 14 · Dual boot feasibility

Read-only inventory. The 119.2 GiB SSD has a 2 GiB EFI partition (about 1.7 GiB free) and 117.2 GiB LUKS partition. Btrfs reports 12.67 GiB available shared by root and home. The 931.5 GiB spinning disk has 331.4 GiB free inside NTFS. Sector counts leave less than 2 MiB at either disk's end. No test partition exists. TPM sysfs reports version 2. SecureBoot EFI variable data byte is zero.

A separate Btrfs root and isolated test home with dedicated boot artifacts can test desktop changes on SSD without repartitioning. It would share the existing unlock boundary and does not demonstrate Design 2. Prefer an independent SSD and boot path for the full verified public system and encrypted private volume experiment. Preserve the existing boot entry, snapshot 41, private recovery directory and boot archives. No storage changes made.

scripts/dual-boot-clean.sh preview identified about 411 MiB of removed apps, old versions and verified build copies. No cleanup applied. Btrfs reported ~26.25 GiB exclusive storage in ~/vm/*.img. These are working VM assets. Consider encrypted, verified relocation with launcher path preservation before deciding to free SSD space. Raw NTFS copies would leave public images and weak demo credentials exposed. Keep recovery data on protected storage.

## F82. December 14 · Recovery media preparation

After user cleanup the SSD had about 20 GiB free. Leave the external HDD with important files out of the experiment. Owner declined a full system backup. The 8 GB Philips has two FAT partitions containing PDFs. The 16 GB SMI also holds documents and remains reserved. scripts/rescue-usb.py targets only the original Philips by stable ID, capacity, model and GPT UUID. Uses the [Arch December 2026 ISO](https://archlinux.org/download/), pinned SHA256, Arch keyring signature check and readback. Local sysfs checks rejected both SATA drives and the SMI. Sandbox lacks raw devices. Actual download, write and UEFI boot test pending. A recovery environment cannot restore lost files. No repartitioning or boot changes.

## F83. December 14 · Omarchy media replaces the Arch plan

User chose Omarchy. Skip rescue-usb.py. The installed Omarchy keyring is ASCII armored. Converted to binary in a temporary directory, checked the full published signing fingerprint and verified the downloaded 4.6.1 x86 ISO offline. SHA256 9421056d1963885737e2748ccd8e4c64776a04c335588c8dd70c97b621d4a594. scripts/omarchy-usb.py targets only the original 16 GB SMI and checks that digest before and after writing. Physical write and boot pending. No existing unallocated SSD region for a second installation.

## F84. December 14 · Omarchy USB readback passed

Owner reported the full SHA256 readback PASS on the 16 GB SMI. Observed OMARCHY_202612 and ARCHISO_EFI, with EFI/BOOT/BOOTx64.EFI present. Physical UEFI boot and live desktop still untested. ISO and signature now under media/. The 8 GB Philips remains untouched.

SSD recheck showed 19.38 GiB available inside Btrfs. The last partition ends 2,736 sectors before the disk end. The [installer's free-space mode](https://omarchy.org/manual/getting-started/) requires unallocated disk space. Three VM images account for roughly 26.25 GiB of exclusive Btrfs data. Encrypted relocation could bring filesystem free space to about 45.6 GiB before any resize. No VM files, partitions or boot entries changed. Preserve the hibernation swapfile and check its physical offset before relying on resume after any future storage changes.

## F85. December 14 · Live USB test passed

Owner reported a successful trial. Confirmed the installed Btrfs root on the encrypted SSD and kernel 7.3.6-17-omarchy after return. The SMI stick is still mounted and is now sdc. Device letters can change. Internal HDD free space is 322 GiB. VM files remain in place. The read-only storage preview passed. Privileged checks are pending. A live boot verifies the media starts on this hardware. No recovery or installation was attempted by the assistant.

## F86. December 14 · SSD inventory

Owner ran scripts/dual-boot-check.sh. The 119.2 GiB Kingston has 2,703 sectors free after the LUKS partition. Mapped Btrfs size 125,868,965,888 bytes, minimum estimate 125,666,590,720 bytes, statfs free 20,806,127,616 bytes. No missing device or recorded Btrfs device errors. Both swapfile and kernel resume offsets were 1858995. EFI directories limine, BOOT and Linux. No resize attempted.

scripts/vm-archive.sh stages a sparse tar compressed with zstd and encrypted by GnuPG on the internal HGST HDD. Compare by decrypting against the three original files. No plaintext staging or source deletion. Preview checked actual paths. Synthetic sparse files tested. The real archive is pending. Recheck with `bash scripts/vm-archive.sh verify vm-XXXXXXXX` using the printed directory name. Preserve launcher paths and test a restore before considering removal of any originals.

## F87. December 14 · VM images removed

Owner deleted the three inspected images without archiving and reran the inventory. All three paths were absent. Free space rose by 26.55 GiB to 49,318,907,904 bytes. Btrfs device error counts remained zero and the resume offset still matched 1858995. No partition changes. The immediate minimum device estimate was unchanged at 125,666,590,720 bytes. A later unprivileged observation showed data block group allocation had dropped by 4 GiB. That does not establish a safe shrink target. Recheck with the read-only layout report before selecting any operation. See the [Btrfs inspection manual](https://man.archlinux.org/man/btrfs-inspect-internal.8.en).

## F88. December 14 · Block group report rejected

The minimum estimate fell to 114.06 GiB. Btrfs allocated 121,357,991,936 bytes and used 73,229,955,072. The first ssd-layout.sh printed low physical offsets under a high-offset label. Both list-chunks calls warned about missing groups and printed unusable zero percentages. Installed btrfs-progs v7.3, block_group_tree enabled. [Upstream issue 1055](https://github.com/kdave/btrfs-progs/issues/1055) describes a matching symptom. No diagnosis of corruption from this report.

Replaced both calls with a read-only tree query for this single-device profile. Check every mapping and compare physical totals against kernel counters. Use map-swapfile for the resume offset. Synthetic tests passed. Privileged run pending. No balance or resize.

## F89. December 14 · SSD allocation and installer minimum

The owner ran the replacement report. It matched 116 physical ranges to kernel counters. The last allocation ended at 115.036 GiB. The highest data range started at 114.036 GiB. The script printed the start as bytes and the end as GiB. Fixed display units and added a regression test. The calculations used bytes throughout. The 26 groups intersecting the last 30 GiB held 9.737 GiB including copies. This is not a measurement for 32 GiB. Resume offset 1858995 matched. The trailing shell errors were separate commands after report completion.

Inspected the signed local Omarchy 4.6.1 x86 ISO directly without running installer code. In arch/x86_64/airootfs.sfs, /root/configurator lines 1134–1154 round the free region inward to MiB boundaries, require 32 GiB total and reserve 2 GiB for EFI with a 1 MiB gap before root. The free-space path in /usr/share/omarchy-iso/orchestrator/free_space.py creates a new EFI filesystem and a LUKS root. The stock install alone would still place system files behind unlock.

Withdraw the 30 GiB installer plan. A 32 GiB reduction would leave roughly 85.22 GiB mapped and 13.93 GiB estimated free before other changes. Current minimum estimate 114.06 GiB. Only 1.32 MiB is unpartitioned. No safe partition boundary established. No balance, resize or boot changes. Prefer a disposable two-install rehearsal and a verified recovery copy before any real SSD surgery. The internal HDD has enough reported space for an offline SSD image if the owner chooses that option.

## F90. December 14 · Repartition rehearsal

Owner authorized repartitioning without a temporary SSD backup. Laptop on battery. No actual resize or GPT change yet. The [Btrfs resize manual](https://man.archlinux.org/man/btrfs-filesystem.8.en) describes relocation during a shrink. The 114.06 GiB estimate does not demonstrate that 85 GiB will succeed. Phase 1 targets 91,268,055,040 bytes on mounted Btrfs. Host identity and AC refusal tested. Simulated successful, repeat and swap refusal cases. Privileged live operation unavailable in workspace. No partition commands in phase 1.

Phase 2 rehearsal used a sparse temporary image with 250,069,680 sectors of 512 bytes. GPT partition 2 kept start sector 4,196,352 and changed length from 245,870,592 to 178,552,832 sectors. This assumes a 16 MiB LUKS payload offset and allows 128 MiB extra after Btrfs. sfdisk verified the dummy GPT and JSON comparison showed only the size changed. 67,320,463 unallocated sectors remained. No boot or encrypted data test on that dummy image. No live partition edit until offline checks pass.

## F91. December 14 · Power outage

The owner requested proceeding during the outage. AC remains the default. Phase 1 accepts explicit battery use with a start check of 75% charge, 24 Wh and 90 minutes at instantaneous draw. These are local precautions without a guarantee of completion. Post-operation verification runs regardless of power source. Tested the power checks with fixtures. No actual resize from the workspace.

## F92. December 14 · Filesystem shrink complete

Owner ran phase 1 with battery opt-in. The kernel recorded 13:59:25 to 14:06:22, 6 min 57 s. Confirmed Btrfs 91,268,055,040 bytes and about 15.71 GiB free, no active exclusive operation, five error counters zero. Swapfile groups end by 24.036 GiB and resume offset 1858995 matched. Original partition length 245,870,592 sectors and mapped length 245,837,824 unchanged. No new unallocated GPT space yet.

scripts/ssd-boundary.py is for the verified Omarchy live environment only. The disposable test exercised sfdisk trial and real edits on a regular sparse file and checked Btrfs superblock sizes on a separate temporary filesystem. No live LUKS open or partition edit tested. Installed desktop preflight still needed before the next boot. The tested USB was still connected at 14:08.

## F93. December 14 · Original system booted after repartitioning

The owner's post-boot inventory shows 67,320,463 free sectors from 182,749,184 through 250,069,646. Sysfs confirms partition 2 starts at 4,196,352 and spans 178,552,832 sectors. Root is 85 GiB with 128 MiB device slack and about 15.7 GiB available. All five Btrfs device counters read zero. Resume offset 1858995 matches the boot setting. No hibernation cycle was tested.

Firmware reports BootCurrent 0003 and order 0003,0002,0000,0001. Both 0003 (UEFI OS) and 0002 (Limine) point to the original EFI partition 1. Installed /usr/bin/limine-install defaults UEFI_BOOT_ORDER to first. Check the ISO installation path before relying on preservation of the default entry.

Using the F89 installer geometry leaves 32,871 aligned MiB, 103 MiB above the minimum. After 2,048 MiB EFI and a 1 MiB gap, 30,822 MiB remain before encryption overhead. This is a capacity estimate. No new partitions created. The 15:41 boot is one observation without a controlled speed comparison.

## F94. December 14 · Astra capacity rehearsal

Ran `python3 -I scripts/test-astra-layout.py` against a temporary sparse regular file. It recreated the post-shrink GPT geometry and appended four placeholder partitions. sfdisk verified the table and the script compared both original partition records and the new ranges. The temporary file was deleted. No firmware or real disk changes.

A candidate test layout uses a separate 2,048 MiB ESP, 1 MiB gap, two 12,288 MiB slots and 6,246 MiB gross for disposable encrypted data. No resume area. The historical lab table implies 11,352.56 MiB per slot including SHA-512 verity and header. This leaves 935.44 MiB per slot for growth over that old build. The historical image included dummy home data and must not be deployed. This rehearsal tests geometry only. It does not create bootable filesystems or establish that a clean hardware build fits.

Prefer staging a clean image and measuring its actual payload and tree before using the SSD. A stock free-space install would consume the area with a different layout. Secure Boot currently reads disabled. Keep the existing firmware default and use disposable credentials only. Test a separate boot path and recovery before deployment.

## F95. December 14 · Package image and guest checks

[Build and test notes](../proposals/P06-astra-6.3/image/README.md). The first package-only prototype covers 387 packages. EROFS 1,789,767,680 bytes plus 28,422,144 bytes of SHA-512 verification data totals 1.69 GiB. This leaves 10.31 GiB in a proposed 12 GiB slot for additional content. Six unreadable files omitted. This is a partial /usr payload. The earlier VM disk size represents a different workload.

Full host verification passed. Two QEMU test pairs with the current kernel read the packaged shell and rejected a wrong digest. The second pair also checked six ELF dependency lists. No full desktop, login, signed boot, hibernation or performance result. Original boot settings and SSD partitions unchanged.

## F96. December 14 · Systemd and encrypted home

[Guest procedure](../proposals/P06-astra-6.3/image/README.md) and serial excerpts. The first attempt seeded the fixture but QEMU could not write a snapshot in /var/tmp. Both subsequent runs used a read-only fixture after provisioning. The packaged systemd started the unprivileged 15-file reader before the unlock service. Both runs rejected the wrong dummy key and read the private marker with the correct key on a separate boot. The final run checked directory ownership and mode 0700 and read the marker as UID 1000. The independent image read and bad digest regression pair also passed.

These are sequential checks with scripted keys. Next test an interactive prompt concurrently with the public service and a session that requires both a valid unlock and the intended home. Keep login closed on cancellation or failure. No SSD, EFI, host authentication or boot timing changes.

## F97. December 14 · Prompt overlap and graphical session

The [interactive QEMU trial](../proposals/P06-astra-6.3/image/README.md#prompt-and-graphical-session-trial) uses the F95 payload. It starts the public file reads after disabling echo on the serial terminal. Dummy input arrives only after systemd records service completion. The mapping remains closed through this interval. A wrong answer was rejected. An empty line cancelled the attempt. Neither path launched the graphical session.

After a correct unlock, UID 1000 read the private file. The guest launched Hyprland with a virtual GPU and Omarchy's packaged shell. The first runs exposed a runtime directory permission error, compositor startup failure and early monitor query timeouts. The current guest creates traversable parents with a private runtime directory, provides the virtual render node, initializes input and DRM devices and retries monitor queries. Foot read the private marker. The shell's reveal log preceded a positive desktopReady response. Use a complete response from the Omarchy socket for this test.

An early positive run reported a virtual OS disk read error during forced poweroff. Full host veritysetup verification passed again. The harness now rejects disk errors and requires the guest to tear down its graphical processes, unmount the private home and close the mapping before shutdown.

The test uses the installed package subset, scripted serial input, a read-only test home and minimal graphics settings. The guest lacks a normal login session. Polkit failed to register and audio, network, Bluetooth and power services were unavailable. Real keyboard, pointer, wallpaper appearance, credentials, recovery, boot authentication and hardware timings remain unproven.

The final four-boot serial log records the seed, rejection, cancellation, and successful desktop cases. The final boot passed the output, Foot, shell readiness and mapping closure checks without a reported disk error. Some early monitor queries and shell socket requests timed out under emulation before readiness succeeded. The original link and invalid digest pair and the three sequential systemd cases also passed again.

## F98 December 14 — Astra desktop on the laptop

The separate Astra installation booted on the GL752VW. The first trial showed a Hyprland error, default wallpaper and missing shortcuts. Desktop 2 cleared the visible error but showed update news, slow animations and inaccessible themes, file manager and app grid. Desktop 3 added shell IPC dependencies, Folio, direct application launching and Omarchy animation settings. The owner returned and reported smooth operation with no apparent issues. Individual shortcuts and GPU acceleration still need independent confirmation.

Keep Desktop 3 as the text prompt baseline. The saved uptime stamps cover the prompt, unlock, home and Hyprland launch. They omit firmware and loader time and stop before the wallpaper is visible. The prompt-to-unlock interval includes typing.

The [first physical report](timings.md#g-astra-desktop-3-on-the-gl752vw--2026-12-14) identified Mesa Intel HD Graphics 530 and only eDP-1. The configuration log was empty, shell ping returned ok and the reveal completed. GNOME settings and browser policy retint helpers reported failure. The theme log lacks timestamps and a detailed cause. Check those integrations separately.

## F99 December 14 — Desktop 3 with HDMI connected

The owner saw the bar about 10–11 s after Enter. Desktop 3 starts Foot alongside Quickshell. BackgroundIntro.qml activates its cover while startupPending even when startupNoIntro sets startupSettled. This explains the late wordmark over a terminal. The cause of the earlier dark interval remains open. Desktop 4 removes automatic Foot and records udev and shell milestones. Shell times mark log receipt. Staging and synthetic messages passed locally. Hardware pending.

Both displays were present in the report, with the Intel HD 530 renderer and a successful ping. The prompt marker was 0.98 s later than in the single-display run. Unlock to launch preparation took 0.27 s versus 0.28 s previously. The two runs cannot establish HDMI causality. Most of the observed post-Enter interval falls after launch preparation. Desktop 3 lacks timestamps separating compositor startup from shell startup.

## F100 December 14 — Desktop 4 split

Unlock to reveal took 7.57 s. Launch preparation to client took 3.86 s including D-Bus and the launcher. Shell launch to reveal took 3.36 s including a 0.25 s fade. The stopwatch and log do not share a time origin. Desktop 5 adds launcher timestamps, reads the Mesa Gallium library and runs fc-match against public fonts during password entry. The cache is volatile. No timing benefit established. The combined experiment cannot isolate the two changes.

## F101 December 14 — Desktop 6 isolated startup

Both outputs and Intel rendering confirmed. Public preparation ended 3.20 s before unlock. Compared with Desktop 4, unlock to launch preparation held at 0.34 s, preparation to shell fell from 3.87 to 3.34 s, and shell to reveal fell from 3.36 to 1.54 s. One observation each. The 3.26 s launcher-to-client interval includes start-hyprland. Desktop 7 reads the packaged LLVM library after the public wallpaper task and samples process counters near shell launch. The counters include cumulative activity and cannot measure blocked time directly.

## F102 December 14 — Desktop 7 LLVM trial

The LLVM read finished 1.08 s before unlock. Compared with Desktop 6, prompt through unlock fell 1.76 s and unlock through reveal fell 0.26 s. The launcher-to-client interval fell from 3.26 to 3.02 s. These single observations cannot isolate the effect of prefetch. Desktop 7 mislabeled /proc/PID/stat process counters as main-thread values. At sampling the process had used 40 CPU ticks, incurred 86 major faults and recorded 4,243,456 read bytes. Desktop 8 adds a bounded post-unlock sampler of the leader task state, wait channel, CPU and faults at 50 ms intervals. It records changes and periodic snapshots. A zero wait channel is inconclusive.

## F103 December 14 — Desktop 8 and the combined trial

The watch ended at 7.545 after one reading at 7.495. Process start ticks 754 place the later compositor near 7.54. The launcher invoked a local stub with --version-json before --watchdog-fd. A short helper is consistent with the missed process. No diagnosis of the 2.99 s launcher-to-client interval is possible from that sample. Desktop 9 follows replacement PIDs and reports their start ticks. The [combined review](../proposals/P06-astra-6.3/revision-2.md) records changes and limitations.

## F104 December 14 — Desktop 9 Intel sampling and Desktop 10 splash

The launcher-to-client interval was 3.10 s. PID 343 samples show two clusters of Intel AUX and GMBUS waits around 7.35–8.56 and panel backlight and power waits around 8.96–10.02. Sampling cannot identify exact durations or attribute every wait to a specific connector. Another cluster at 12.38–12.98 falls between reveal and the responsive marker. Desktop 10 moves extra diagnostic queries later and uses activeworkspace for the readiness probe. Compare reveal separately from that changed probe.

Desktop 10 adds the packaged native daemon, a constrained stdin-only helper, timed request/retry logic and an eight-second open DRM descriptor for the transition. AQ_SPLASH_ADOPT is requested only on a release marker. Public preparation overlaps splash startup. Waiting for the daemon may delay the visible prompt. Hardware display adoption and input remain unverified. The installed daemon draws identical progress and logo-only frames on both preview resolutions.

## F105 December 14 — Desktop 10 graphical prompt and Desktop 11 trial

Owner saw a terminal before the native splash. The controller printed its lab banner unconditionally. Splash start to request was 2.17 s. Desktop 9 to 10 changed kernel-to-prompt by +2.50 s and unlock-to-reveal by −0.49 s. Launcher-to-client fell from 3.10 to 1.90 s. The sampler no longer observed the earlier panel power cycle but still sampled Intel AUX waits. Prior DP-2 measurements suggest repeated connector detection. This boot does not identify the connector.

Desktop 11 clears the console and reserves the banner for fallback. The splash and compositor use a trial libdrm wrapper that consults the kernel for current state for 1.5 s after each process starts. Only disconnected DisplayPort entries with no encoder and no modes skip a forced probe. A newly inserted DP cable may need reconnection after the trial window. No connector is disabled. Other applications and later probes retain normal behavior. Look for splash-dp-cache and astra-display markers. The simulated selection and expiry test, splash preview, dummy authentication tests, configuration check and EFI staging passed. Hardware results pending.

## F106 December 14 — Desktop 11 first sub-20-second phone reading

Both the splash and desktop recorded cache use. The compositor skipped two forced checks each for disconnected DP-1 and DP-2. The trace sampled no Intel AUX wait before reveal. A later one at 12.494 s was after the health check. A single boot cannot isolate the effect of connector caching or establish repeatability.

Desktop 10 to 11 kernel-to-reveal fell 3.72 s. Prompt request came 0.98 s earlier, request to submission fell 0.93 s, unlock fell 0.06 s and unlock to reveal fell 1.75 s. Submission to reveal fell from 5.88 to 4.07 s. The health marker checks shell desktopReady (including bar presentation), the home marker and active workspace. It permits a one-second shell timeout and 0.1 s retry delay. Its 1.15 s lag cannot distinguish retry from desktop latency. Check a physical shortcut at reveal on repeat runs.

## F107 December 14 — Desktop 11 visual regression and Desktop 12 trial

The owner saw the password field only on eDP. HDMI showed the logo after submission, then went dark for about 3.4 s. The laptop flickered briefly. Successful enumeration at the desktop cannot establish splash visibility. Desktop 12 requests HDMI first in the splash only when the kernel reports two connected outputs, eDP and HDMI, with distinct nonzero controller assignments. The daemon still chooses the modes. The report includes display assignment and modeset return times plus selected adoption messages if logged. These cannot measure monitor synchronization or visible pixels. The Desktop 11 cache experiment stays in place. Compare with the owner's physical observations.

## F108 December 14 — Desktop 12 fast entry

HDMI-first ran. The first successful HDMI mode set finished 1.119 s before eDP. Aquamarine reported adopting both pictures. The owner saw the external splash. Whether both password fields appeared before typing and whether either screen went dark during handoff remain open. Submission to reveal was 4.11 s versus 4.07 s on Desktop 11. Of the 0.30 s difference in kernel time to reveal, 0.26 s preceded submission. Repeat Desktop 12 unchanged with a five-second pause for visibility only.

## F109 December 14 — Desktop 12 delayed entry and Desktop 13 trial

Owner described the transition as almost normal. Both pictures were adopted again. Continuous visibility remains unverified. Enter to reveal took 4.29 s versus 4.11 s on fast entry. Warm-up completed before submission in both trials. The 1.08–1.12 s gap between the first successful HDMI and panel sets warrants measuring max bpc property changes given F47. The gap alone cannot identify the cause.

Desktop 13 keeps HDMI first and records color depth operation durations. Desktop 12 logged repeated redraws that could reveal typing cadence. Desktop 13 logs only the first modeset per controller for up to two controllers. After successful unlock it asks the daemon to terminate while the parent stops public work, checks and mounts home and prepares the seat. The parent still waits before launching Hyprland. The last trial had 0.18 s of setup available to overlap with 0.20 s of shutdown. Verify visually and measure on hardware.

## F110 December 14 — Desktop 13 isolates panel delay

Both displays adopted. Owner saw no visual change. Unlock to splash release fell from 0.36 s on fast Desktop 12 to 0.20 s with overlap. Submission to reveal fell from 4.11 to 4.01 s. The health check passed 1.62 s after reveal. Intel AUX waits appeared during that interval. One run cannot establish a usability gain.

The eDP max bpc write took 1.113 s of 1.67 s from splash start to prompt. HDMI took 0.102 s. Desktop 14 tests retaining the observed ceiling of 12 when the request is 8 on connected eDP-1 with an encoder and first mode 1920×1080. The connector shim checks the current property by name and ID in each process and forwards the selected value to the real legacy and atomic APIs during the first 1.5 s of each. The ceiling differs from actual panel depth. HDMI remains unchanged. Later writes can still trigger a modeset, and the compositor may cache a requested limit different from the one applied. Check both logs and watch for delayed flicker. This is a hardware-specific experiment. No kernel module replacement.

## F111 December 14 — Desktop 14 first 18.33 s phone reading

Keeping the eDP ceiling at 12 reduced its property call from 1.113 to 0.005 s. HDMI stayed at 8. The compositor logged preservation twice and adopted both pictures. Kernel to prompt fell by 1.12 s, typing by 0.03 s and kernel to reveal by 1.09 s. Compositor to client remained 0.82 s. Submission to reveal increased slightly from 4.01 to 4.07 s. The measured gain came before the prompt. Desktop 13's low-confidence phone total is unsuitable for computing the gain.

The health check succeeded 1.24 s after reveal. A later Intel AUX wait was sampled around 12.45–12.95 s. Neither establishes visible flicker or when input first worked. Repeat unchanged with HDMI, observe both outputs and try Super+Enter at reveal before calling this repeatable. Preserve the baseline image and source.

Desktop 14 visual follow-up. The owner saw no flicker or unusual behavior and believes the prompt appeared on both screens. The direct UEFI entry targets desktop14.efi. The ASUS logo disappearance has no synchronized timestamp. Archive inspection confirms i915 and no NVIDIA or nouveau modules. The 387-package source list has no NVIDIA driver. Unlike A7, this trial does not test post-login NVIDIA offload.

## F112 December 14 — Separate firmware from image loading

Desktop 14 phone time minus kernel reveal is 18.33 − 9.81 = 8.52 s. This residual includes stopwatch and endpoint uncertainty. The owner's 6.7 s observation would leave roughly 1.82 s unassigned. On a separate original Omarchy boot the [FPDT boot counters](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-firmware-acpi) showed load at 6.182, launch at 6.190 and exit end at 8.462 seconds. Limine reported init 6.221 and exec 8.012. Do not apply those splits to direct EFI Astra boots or add overlapping clock intervals.

Desktop 15 adds optional FPDT capture, module loop completion, partition discovery, verity creation and shell readiness attempt timing. Compare with Desktop 14. The 1.51 s between Intel launch and verified mount includes concurrent work. Check which part gates the prompt before optimizing. Keep kernel verification, login and graphics policy unchanged.

## F113 December 14 — Desktop 15 direct EFI and Desktop 16 module order

FPDT load 6.575739, launch 6.739533, exit start 7.086214, exit end 7.088013 s. The direct EFI interval was 0.512 s. The 1.492 s residual between phone wallpaper and FPDT plus kernel reveal has no established attribution. The phone measurement is close to the estimated 18.578 s to the successful session check. Reveal, bar presentation, physical visibility and an IPC reply have distinct endpoints.

The module loop lasted 1.48 s after Intel launch. Subsequent discovery and mount took about 0.02 s, with possible earlier storage work in parallel. Following A14b, Desktop 16 places i915 last so later synchronous insertions cannot wait for the asynchronous Intel probe. After the verified mount and public service request, wait up to 250 polls at 20 ms for i915drmfb before triggering input and DRM discovery. On expiry continue through normal device checks. Compare intel-start, per-module stamps, verity-mounted, display-wait, intel-fb-ready, prompt, reveal and session checks. The module loop duration is not a predicted saving.

## F114 December 15 — Desktop 16 display regression

Relative to Desktop 15 the verified mount advanced 1.03 s but the splash started only 0.08 s earlier. Intel insertion moved 0.45 s later, including 0.35 s spent inserting elan_i2c beforehand. Splash launch to prompt grew from 0.53 to 3.14 s. HDMI max bpc took 1.141 s and eDP took 1.026 s. eDP received 8 instead of 12. The call came 2.058 s after splash launch, consistent with expiration of the 1.5 s guard. Prior panel state and the cause of the HDMI slowdown are unconfirmed. Enter to reveal was 4.06 s versus 3.99 s. The later external blackout overlaps splash release and desktop startup, separate from the pre-prompt calls. Picture adoption cannot prove continuity.

Desktop 17 restores Desktop 15 module order, init and login. The splash alone allows 4 s for the existing eDP ceiling check. Disconnected DP caching and compositor behavior retain the original limit. A parallel workspace query at reveal distinguishes compositor responsiveness from shell IPC retries. No hardware result yet.

## F115 December 15 — Desktop 17 recovery

Both displays adopted. No unusual behavior reported. HDMI max bpc 8 took 84 ms, eDP 12 took 7 ms. The panel was configured inside the original guard so this boot cannot validate the extension. Prompt recovered 2.55 s versus Desktop 16. Submission to reveal 3.98 s versus 4.06 s. Workspace reply 20 ms after reveal, first shell check succeeded after 440 ms. The later DP wait around 12.43–12.99 could overlap interaction. No evidence yet linking it to Foot.

Desktop 18 retains the startup path and logs the first terminal shortcut handler and next Foot window.open event. These exclude input delivery before dispatch and physical presentation after mapping. Use phone video to compare visual events.

## F116 December 15 — Desktop 18 terminal and shell

Enter to reveal 3.99 s. The first shell IPC attempt failed after 1.02 s, second succeeded. The owner observed the bar around a second after wallpaper. A compositor reply at +10 ms does not establish continuous input availability. Main thread samples in Intel AUX and GMBUS at 12.449–13.002 precede shortcut dispatch 13.02. Physical key timing unknown. First Foot window event followed in 80 ms. The user held the chord and saw four terminals. Only the first dispatch and map were instrumented.

Desktop 19 launches one Foot with a distinct app ID at first reveal, alongside the readiness checks. It times real connector queries exceeding 50 ms during the first seven compositor seconds. Cache limits unchanged. Automatic launch may affect the shell measurement.

## F117 December 15 — Desktop 19 separates the delays

Enter to reveal 3.99 s and automatic Foot map 4.07 s. Shell desktopReady checks cover state and bar presentation as well as desktopReady. First IPC failed after 1.02 s, next returned pending, third succeeded. DP-2 probe 12.411–12.950 and HDMI-A-3 12.950–13.021 overlap Hyprland AUX and GMBUS samples. These calls came after session confirmation. No physical input latency measurement.

Desktop 20 consults current kernel state on DP-2 and HDMI-A-3 for six seconds after compositor launch. Only disconnected ports with zero modes and no encoder skip forced probes. Stale state can delay hotplug detection until another event. Splash limits unchanged. Added six-second shell thread sampler and raised the diagnostic IPC timeout to 2 s to reduce retry ambiguity. Retain automatic Foot for comparison. Compare time of first reply separately from session confirmation.

## F118 December 15 — Desktop 20 smooth input, HDMI still dark

Startup compositor to client fell from 0.82 to 0.67 s. Enter to reveal 3.87 s. The later DP-2 and HDMI-A-3 queries used kernel state at 11.901. No corresponding long AUX stall observed. Hotplug untested. Shell main thread accumulated about 56 CPU ticks and 43 additional major faults between samples 9.569 and 10.822. Work and waits overlap the bar delay. Samples cannot attribute it to a particular plugin.

Desktop 21 keeps Desktop 20 behavior. Optional private i915 trace for five seconds after unlock and selected initial and requested HDMI-A-2 property values test whether F78 recurs. A request can be test-only. No trace events cannot exclude sink resync or black pixels. Keep observer clock estimates separate from kernel times.

## F119 December 15 — Desktop 21 pipe cycle

HDMI-A-2 max bpc 8 requested 12, content type 0 requested 1, colorspace unchanged. Hyprland disabled a pipe 27.5 ms later and enabled it after 16.894 ms. The greedy parser could match a trailing counter label. Discard the D attribution. The original event body was not retained. The cycle is consistent with F78 but cannot establish sink behavior. Foot map took 750 ms versus 70 ms on Desktop 20, cause unresolved.

Desktop 22 uses the first pipe label and keeps an existing HDMI-A-2 ceiling of 12 during the splash for a connected 1920×1200 first mode with an encoder. The compositor and content type requests are unchanged. Compare original-limit, splash bpc value, compositor initial/requested values, trace and visible continuity. If original-limit differs or the guard misses, this is not a test of matching ceilings.

## F120 December 15 — Desktop 22 HDMI ceiling matched

HDMI original, splash, initial compositor and requested max bpc all 12. Splash property call 16 ms versus 91 ms in Desktop 21. Colorspace stayed at 0. The first logged content type request went from No Data (0) to Graphics (1). Pipe B cycled for 16.712 ms about 25 ms after the request. The blackout persisted. Matching the ceiling alone was insufficient. A first request may be test-only and the log covers selected properties. Enter to reveal 3.78 s, Foot 80 ms later, shell confirmed after 1.29 s.

Desktop 23 forwards No Data for initial Graphics requests on the observed active HDMI-A-2 with initial No Data and first mode 1920×1200 at 193250 kHz. Window 1.5 seconds from compositor preload. Compare forwarding marker, pipe events, visible continuity and any delayed reset. Aquamarine may cache Graphics while the kernel retains No Data even after the window. Diagnostic only.

## F121 December 15 — Desktop 23 HDMI content type

The shim logged Graphics forwarded as No Data at 7.812 with matching max bpc 12 and Colorspace 0. Hyprland cycled pipe B for 17.068 ms and the owner saw the same blackout. The request log alone cannot prove applied hardware state. Remove the ineffective override. Enter to reveal 3.83 s, automatic Foot mapped after 80 ms, shell confirmation after 1.02 s.

Desktop 24 returns to Desktop 22 property behavior. Enable DRM driver and KMS diagnostics for three seconds after unlock and restore the old mask. Save selected i915 pipe B and AVI comparison lines only. The archived F52 splash mismatch is a filter fixture, not evidence for the current cause. Logging overhead may affect timings.

## F122 December 15 — Desktop 24 AVI mismatch

At 7.768 Hyprland requested HDMI content type Graphics (1), initially No Data (0). At 7.772076 i915 rejected fastset on pipe B due to AVI infoframe mismatch. Both complete comparisons show ITC changing from No Data to IT Content while the printed HDMI content type is Graphics on both sides. The other printed fields match. The driver explicitly forced a full modeset. Pipe B cycled at 7.819984–7.841731. Repeated checks do not imply repeated resets. No visual duration supplied for this boot. Desktop 23 lacked driver diagnostics so its remaining reset is unexplained.

Desktop 25 requests Graphics once before the first HDMI splash scanout on connected HDMI-A-2 with matching active controller, 1920×1200 at 193250 kHz and writable Graphics enum currently at No Data. Keep native scanout even on failure. Verify splash result, initial compositor property, pipe trace and both visible transitions. A reset could shift earlier. The diagnostic window begins after unlock.

## F123 December 15 — Desktop 25 HDMI unresolved

[Report excerpt](../evidence/astra/desktop25.txt) · [Timing AC](timings.md#ac--desktop-25--december-15) · Build snapshot

The owner saw another blackout. Graphics succeeded in the splash in 102 ms. HDMI-A-2 initial and requested content type were both 1, max bpc 12 and Colorspace 0. Both pictures were adopted. The filtered log no longer reports the AVI mismatch from F122. It still shows two modeset checks and one Hyprland pipe B cycle from 7.987425 to 8.008207. The 20.782 ms interval measures driver events only. F122 identified one reason to reject a fastset, insufficient to explain all the resets. No proven fix. Keep Desktop 25 as a diagnostic reference only.

### Upstream review on December 15, 2026

- [Omarchy #17471](https://github.com/omacom/omarchy/issues/17471) and [Aquamarine #423](https://github.com/hyprwm/aquamarine/issues/423) describe the first Intel panel modeset even with matching timings. Their max bpc lead was already tested here. [Omarchy #22821](https://github.com/omacom/omarchy/issues/22821) involves a disabled internal display. Both outputs are enabled here.
- [Aquamarine #265](https://github.com/hyprwm/aquamarine/issues/265) concerns repeated connector writes on page flips. The local 0.16.0 Atomic.cpp already caches several values and can force them during reconfiguration. [Hyprland #13223](https://github.com/hyprwm/Hyprland/issues/13223) concerns a permanent hotplug failure. [Aquamarine #472](https://github.com/hyprwm/aquamarine/issues/472) addresses failed HDR commits. Here HDMI returns at 1920×1200 and there is no corresponding failure in the supplied report.
- [ArchWiki Intel graphics](https://wiki.archlinux.org/title/Intel_graphics) records removal of the old i915.fastboot parameter. No matching fix found in Arch forum searches.
- [Linux DRM atomic helper](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_atomic_helper.c) and [Intel display checks](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/i915/display/intel_display.c) distinguish connector changes from mode comparison. A successful comparison can clear mode_changed while another reason still requires a modeset. The cached 7.3.6 tree contains the old local A21 patch. Compare against the running Omarchy kernel before attributing a cause.

### Reopen HDMI only with new evidence

Capture the complete first HDMI atomic request for test and real commits separately, including CRTC routing, active state, mode timings and flags, connector properties and return codes. Current connector.c logs only the first attempted value per selected property. The modeset filter omits other pipes and global decisions. Correlate with i915 mode_changed, connectors_changed and active_changed and any global modeset reason. A [DRM TEST_ONLY check without ALLOW_MODESET](https://docs.kernel.org/6.18/gpu/drm-uapi.html#drm-mode-atomic-allow-modeset) can help isolate a disruptive request. Preserve the real commit and fallback. Require visible continuity on both displays, no delayed reset and working hotplug before calling this fixed.

## F124 December 15 — Shell confirmation after reveal

[Desktop 25 excerpt](../evidence/astra/desktop25.txt) measures 1.38 s from reveal-done to confirmation. The first call spans 9.38–10.50 (1.12 s, pending), the deliberate retry wait spans 10.50–10.60 and the successful call spans 10.60–10.76. The compositor replied at +20 ms and Foot mapped at +80 ms. These are client timestamps. The first call includes process launch, IPC, possible event loop blocking and return. The excerpt cannot date the first visible bar or isolate transport cost.

Extracted /usr/share/omarchy/shell from trial-vv1h3oaq/usr.erofs. shell.qml, services/BackgroundIntro.qml and plugins/bar/Bar.qml match the installed copies byte for byte. BackgroundIntro clears startupPending before logging reveal-done. This arms a 50 ms timer for deferred work. Its callback starts watchers and scans and can synchronously sync services and panels. The startup-desktop-ready message only fires while startupPending and omits the cover and drawn checks. IPC requires intro readiness (including plugin state and bar creation), cover down and, for the default bar, every panel presented plus at least one visible nonzero widget slot when layout keys exist.

### Desktop 26 diagnostic interpretation

Generator pins the three input hashes. Two temporary file mounts inside the trial override shell.qml and Bar.qml. Startup order, Foot, retry interval and final session checks stay unchanged. Extra logging and observing drawn() may add overhead.

- In times.log the leading seconds are uptime at receipt. For QML markers subtract the trailing wall-clock milliseconds of released from other trailing timestamps within the same boot. Check for clock jumps. Never subtract wall time from uptime.
- Compare released → begin with the nominal 50 ms. From begin, widgets, watcher, scans, services, panels and end record successive boundaries. A long interval identifies synchronous work to subdivide. Short intervals do not exclude later asynchronous work.
- Compare panel-OUTPUT-waiting/open with frame-OUTPUT (first frameSwapped callback) and drawn-true. Check both panels exist before interpreting drawn, since an empty panel list can pass. A callback does not prove physical visibility.
- Locate ipc-intro, ipc-cover, ipc-bar or ipc-ready between shell-check-N and the reply using receipt times. Allow for log buffering. A late handler overlapping a long deferred phase suggests shell contention. An early handler with a late reply points to the return path. If ipc-bar follows both frames, inspect widget loading and drawn transitions.

Built and registered Desktop 26. Checked QML parsing, synthetic marker capture, temporary staging and extracted initrd contents. No live boot or measured speedup yet.

## F125 December 15 — Desktop 26 deferred startup

[Report excerpt](../evidence/astra/desktop26.txt) · [Timing AD](timings.md#ad--desktop-26--december-15)

Owner estimated ~16.5 s to wallpaper, immediate terminal and both bar and HDMI ~1 s later. Both first frame callbacks preceded release by 665 ms. The bar predicate passed at +54 ms and Foot mapped at about +80 ms. A single visible widget slot can satisfy the widget check. Neither callback establishes when a populated bar became visible. HDMI pipe B cycled for 20.171 ms before reveal. Its physical recovery time remains separate.

Relative to released, deferred work began at +71 ms and finished at +741 ms. Widget flush occupied 433 ms, watcher and scan calls under 1 ms combined at marker resolution, services 223 ms and panels 14 ms. Two shell samples 351 ms apart gained only two CPU ticks with a futex wait at the first sample. Investigate waiting as well as computation. The first IPC handler returned intro pending at +769 ms. The second returned ready at +1357 ms, including the retry pause. Both replies reached the client in the same uptime bins as their handlers. The exact readiness transition remains unknown.

PluginRegistry starts its watcher when deferral clears. Watcher setup runs a rescan after orphan cleanup. Scanning alone can fail the intro predicate, and pluginsChanged can synchronously repeat service, panel and widget synchronization. This is a hypothesis for the remaining delay. Desktop 27 distinguishes scan, reload and missing bar, traces registration batch sizes and return, scan transitions and synchronization phases, and observes each first frame callback after the deferred widget step. A frame already in flight can trigger that callback. Compare with actual visibility. Keep service order and readiness intact.

Desktop 26 archived. Desktop 27 built, hash registered, temporary staging and QML parse passed. Extracted initrd comparison found only shell.qml and Bar.qml changed. No live preflight, staging or boot of 27 yet.

## F126 December 15 — Desktop 27 widget batches and rescan

[Report excerpt](../evidence/astra/desktop27.txt) · [Timing AE](timings.md#ae--desktop-27--december-15)

QML milliseconds relative to release. Four registrations ran from +29 to +481, spanning the 50 ms timer deadline. Deferred startup began at +488. Thirteen registrations ran from +489 to +792. The two registerBatch calls occupied 755 ms including downstream work and waits. Desktop 26 measured only the deferred step. Services took 232 ms and panels 14 ms, ending at +1038. Foot mapped at about +90 ms.

Scanning ran from +1051 to +1299 and blocked the first readiness result at +1088. The second returned ready at +1372. Retry time overlaps scanning. The subsequent synchronization markers ended at +1305, so repeated service setup after scanning was cheap here. Post-batch frame callbacks arrived at +1070 on eDP and +1228 on HDMI. These callbacks overlap scanning and do not establish physical visibility. Pipe B cycled for 20.750 ms.

Desktop 28 keeps queued widget registrations pending while the existing deferred timer runs. The timer stops before draining the keyed queue. Later registrations retain the original callback path. This tests whether avoiding early partial updates reduces total registration time. Later components may still be loading at 50 ms. Check batch counts, both frame callbacks, complete visible widgets, scan end and confirmation alongside Enter to reveal and Foot. Retain Desktop 27 as control. Both images passed temporary staging. Unpacked initrds differ only in two shell.qml guards. QML parsing and simulated queue test passed. No hardware result yet.

## F127 December 15 — Desktop 28 split batches

[Report excerpt](../evidence/astra/desktop28.txt) · [Timing AF](timings.md#af--desktop-28--december-15)

Desktop 28 versus 27, relative to reveal. Confirmation improved from 1.38 to 1.16 s on one run each. Foot remained at +90 ms. Enter to reveal increased 60 ms. Post-batch callbacks moved from +1070 to +1145 ms on eDP and +1228 to +1138 ms on HDMI. Neither indicates physical visibility. Pipe B cycled for 19.956 ms.

Relative to QML release the first check found the bar pending at +29 ms. Scanning spanned +49 to +778 ms, overlapping the first seven registrations (+53 to +511), services (218 ms) and panels (15 ms). The remaining ten registered at +881 to +1136 ms. Combined registration took 713 ms versus 755 ms previously. Earlier overlap explains why the confirmation gain exceeds the registration difference, though boot variance remains unknown. The bar predicate passed at +64 ms before the second batch. Compare all markers and visible completeness.

Desktop 29 tests public source prefetch after the existing warmup. The isolated worker reads up to 128 KiB per packaged QML or JS file (206 files, 2,637,462 bytes in the extracted image), skipping the step above 256 files. No plugin execution. The worker remains interruptible at unlock. Compare shell-source-start/read, batch counts and duration, both callbacks, confirmation and Enter to reveal. File reads may have little effect if compilation or component creation dominates. Temporary staging, extracted source read and queue tests passed. Only new/warm changed in the unpacked initrd. Hardware result pending.

## F128 December 15 — Desktop 29 visible bar and shell confirmation

[Owner observations and log](../evidence/astra/desktop29.txt) · [Timing AG](timings.md#ag--desktop-29--december-15) · Source and checksums

The owner saw wallpaper at 16.19 s, the terminal at 16.48 s, the fully loaded bar at 17.32 s and the second display at 17.54 s. That leaves 1.13 s from visible wallpaper to the full bar and 220 ms from there to HDMI. Pipe B cycled for 20.371 ms before reveal. The two display callbacks arrived together even though the screens became visible at different times.

The client confirmed readiness 1.22 s after reveal, 60 ms later than on Desktop 28. Enter to confirmation differed by just 10 ms (5.08 versus 5.09 s). On Desktop 29, Enter to reveal was 70 ms shorter. These single runs cannot establish a prefetch speedup. The supplied warm.log stops at shell-source-start at 5.39 s, exactly the old 12-line report limit. Read completion on the laptop is unknown. The report now shows up to 128 warmup lines.

| QML event | Milliseconds from release | Interpretation |
|---|---:|---|
| First readiness reply | +31 | Bar pending |
| Eight widget registrations | +54 to +467 | 413 ms including downstream work and waits |
| Bar drawn predicate | +92 | At least one widget met the size check |
| Services and panels | +467 to +668 | 188 ms and 13 ms |
| Plugin scan active | +700 to +1170 | Overlaps the second batch |
| Nine widget registrations | +811 to +1042 | 231 ms |
| Both post-batch frame callbacks | +1044 | 101 ms earlier on eDP and 94 ms earlier on HDMI than Desktop 28 |
| Second readiness reply | +1056 | Scan pending |
| Final synchronization finished | +1178 | Eight milliseconds after the scan cleared |
| Third readiness reply | +1212 | Ready |

The two registerBatch calls occupied 644 ms combined, down from 713 ms in Desktop 28. The scan was still active for 126 ms after the frame callbacks. Adding its entire 470 ms to widget time would count overlapping work twice. The second probe arrived while the scan was active, and the next probe included the existing retry interval. Even eliminating the entire interval after the callbacks would leave just over one second to the callbacks themselves.

The [main thread samples](timings.md#main-thread-during-widget-registration) show a recurring difference. On Desktops 27–29 the first batch spent much of its sampled interval off CPU. During the second batch the main thread spent most of its sampled interval on CPU. On Desktop 29 the first batch included a file fault and a futex wait. The samples cannot identify what released the wait. The bar uses a synchronous Loader on each output when a registered component becomes available. The next place to measure is the time to create and initialize individual widget instances on both outputs, including waits inside the first batch.

## F129 December 15 — Desktop 30 watcher and widget hosts

Source and checksums · [VM evidence](../evidence/astra/desktop30-vm.txt) · [Test commands](../proposals/P06-astra-6.3/image/README.md#desktop-30-shell-checks) · Laptop procedure

Desktop 30 starts the plugin directory watcher when the startup fade begins. This gives directory setup, orphan cleanup and the ensuing rescan a chance to finish earlier. The original fallback timer, the deferred call to startWatcher, plugin discovery, the 50 ms widget queue and all IPC and session checks remain. The deferred call is harmless once the watcher has started. The new `watch-start` marker records the start request. The older `watcher` marker records the return of the deferred call.

An earlier rescan can find a compiled widget whose registration is still queued. A test of Desktop 29's generated code reproduced a redundant request to load the same URL. Desktop 30 keeps that queued component and refreshes its metadata. The test also covers changes of URL, removal, disabled widgets and widgets leaving the layout. Whether a duplicate load happened on the laptop remains unknown.

The original `postbatch` marker observes the first frame callback after the deferred widget step. In the two-output VM it fired on both outputs **before** the 17-widget batch started. New `hosts-OUTPUT-COUNT` markers count placed, registered hosts with a loaded item belonging to that output. The observer stops once the layout count is reached or after 120 frame callbacks. It requests no frames and does not change readiness. A loaded indicator can be intentionally hidden. Compare the markers with what the owner sees.

The EFI kernel, command line, OS release and kernel version matched Desktop 29. Only the two generated QML overrides differed in the unpacked initrd. Temporary staging preserved both candidates and rejected a mismatched copy. The native registry test saw one start, a rescan and a directory event in the fade, skipped fade and fallback cases. The splash, connector and display order fixtures also passed.

Two final VM checks passed. With the original QML timeouts, the watcher fallback fired before media readiness. In the controlled test, extending both deadlines in guest RAM let the fade trigger the watcher and the rescan began before release. Both runs reported all 17 hosts per output, a compositor reply, Foot, shell confirmation and the session response. Both needed the last of five session attempts. An earlier concurrent VM trial exhausted all five attempts and an earlier isolated trial missed the initial compositor probe. These software-rendered guests exercise the code paths only. The laptop uses the original timeouts and graphics stack.

**Laptop result pending.** Compare Enter to reveal and confirmation alongside the visible bar, input in Foot and both displays. Check `watch-start`, scan completion, batches and both host counts. Look for `shell-source-read` and `warm-done` in the longer warmup report. An earlier confirmation on its own cannot establish a faster visible desktop.

## F130 December 16 — Desktop 30 watcher in the fade

[Owner observations and report](../evidence/astra/desktop30.txt) · [Timing AH](timings.md#ah--desktop-30--december-16) · Reviewed and run by Claude Opus 5.5 after the Astra session ended on a usage limit.

The watcher started at fade start (−314 ms from release). Directory setup, orphan cleanup and the rescan finished 225 ms before release. On Desktop 29 the scan ran from +700 to +1170 ms. All 17 hosts were loaded on both outputs at +1039 ms, and the shell confirmed readiness at +1050 ms instead of +1212 ms. Enter to confirmation was 4.91 s versus 5.08 s. Foot still mapped 90 ms after reveal. The full warmup completed (shell-source-read and warm-done at 5.61 s), 1.41 s before Enter. A duplicate load cannot be identified from these markers.

**The visible bar did not improve.** The owner saw the full bar 1.16 s after wallpaper (Desktop 29: 1.13 s) and HDMI 1.39 s after wallpaper (1.35 s). The scan was overlapping the bar work and did not block it, so moving it earlier helped only the readiness reply. Desktop 30's typing took 3.23 s. After subtracting the logged typing, the wallpaper times differ by 50 ms. Keep the change, because it is harmless and removes the scan from the post-reveal window, but do not count it as a visible gain.

The critical path to a full bar now runs entirely on the QML main thread inside one synchronous `flushDeferredStartup` call, followed by a second batch:

| Step | Window from release | Duration |
|---|---|---:|
| First batch, 8 widgets already compiled | +53 to +460 | 407 ms |
| `_syncServices` | +460 to +652 | 192 ms |
| `syncPanelEntries` | +652 to +665 | 13 ms |
| Gap until the second batch starts | +665 to +808 | 143 ms |
| Second batch, 9 widgets | +808 to +1023 | 215 ms |
| Hosts loaded on both outputs | +1039 | — |

Widget components are created asynchronously, but `finalize()` runs on the main thread. The nine components whose load finished during the first batch, or during services, could only queue after `flushDeferredStartup` returned. The second batch therefore waits for unrelated service startup (dock, idle, overlays). Services and panels are not needed for a drawn bar.

The HDMI blackout persisted. The owner saw HDMI go dark at 16.59 s on the phone, about 1.2 s before laptop wallpaper. Using Enter as the reference that is about uptime 9.78, between shell launch and the panel opening. It returned at 19.19 s. This matches F123 and remains parked.

**Deferred candidate (bar-first startup order, not built; owner deferred it on December 16 and Desktop 31 now means a full Omarchy build):** during startup only, run `_syncServices` and `syncPanelEntries` after the second widget batch. Trigger them when no widget load is still in flight and nothing is queued, with a short upper limit, then continue exactly as before. The expected gain on the visible bar is at most about 200–350 ms (services, panels and part of the gap). Services start about the same amount later. Readiness checks remain unchanged.

## F131 December 16 — Desktop 31 built and working in the VM

Built by Claude Opus 5.5 · build files · package · conversion · disk images in `artifacts/desktop31/`.

**What it is.** Desktop 31 is the real Omarchy dev system (greetd, uwsm, user manager, NetworkManager, Bluetooth and every other service) whose public part starts while the password is typed. Astra did the same with its own init and login, which is why Desktop 30 was "raw". Personal data and secrets stay on an encrypted private volume that is mounted after the password.

**How it was built.**
- The official 4.6.1 ISO was installed unattended in KVM, using the installer's own configuration format, with the default look. The untouched result is kept as `stock-4.6.1.raw`.
- Stock 4.6.1 facts this showed:
  - It boots **systemd-boot with a UKI and `timeout 0`** (hidden menu), not Limine.
  - The root is LUKS2 with btrfs subvolumes. Swap is zram only, with no hibernation.
  - The installer uses **one password for the disk and the user**.
- **Omarchy stack (dev).** It was moved to the original's exact Omarchy (omarchy-dev r9026, commit `02e76235e`), plus the Hyprland, Quickshell and kernel 7.3.6-17 stack. The packages were rebuilt from the original's installed files with `repack.py`. Every file was checked against its package manifest; files changed locally were taken from the git commit instead. Apps stay at 4.6.1. All 23 dev migrations ran. Checkpoint: `dev-base.raw`.
- **Conversion** (`convert.sh`) produces the laptop layout:
  - an EFI partition (as sda3);
  - an unencrypted btrfs system (as sda5);
  - a private LUKS2 volume (as sda6) with argon2id time cost 7, 1 GiB and 4 threads, the original's cost. It holds ext4 with Desktop 31's data next to a stand-in for Astra's demo home.
- **Package `omarchy-d31`** contains:
  - a splash unit that starts Omarchy's own boot splash from the real system;
  - an unlock unit that asks through the stock splash client;
  - copies of the hold and stop scripts that accept the unit's cgroup;
  - bind mounts for the private paths, a journal flush, and a warmup.
  - It also removes the `encrypt` and splash hooks from the boot image.

**Security parity with stock.** Everything stock keeps inside its encrypted root that is personal or secret is on the private volume. That covers home, `/root`, logs, `/var/tmp`, spool, Wi-Fi connections, NetworkManager and Bluetooth state, coredumps, containers, Docker, login records, the file-name index (`updatedb` indexes the private volume) and the password hashes.
- **Password hashes** are systemd user records under `/run/userdb`, mounted from the private volume. `nsswitch.conf` asks systemd first for shadow entries. The public `/etc/shadow` only has locked placeholders.
- **Root** is locked. nss-systemd always answers for root before any user record, so its hash cannot move.
- **Password changes.** `passwd` and `chpasswd` refuse with a message, because they would write a new hash to the public disk. `omarchy-d31-password` changes the login password; with `--drive` it also changes the private volume's password at the same cost.
- **No private data ever reaches the public disk.** The conversion cleans a writable snapshot before sending it. No hash was found in the public files or in the raw bytes of either public partition. The journal stays in RAM until the unlock, then flushes to the private `/var/log`.

**VM results** (functional checks only; VM timings mean nothing for the laptop):
- **Boot and desktop:**
  - The splash and password box come from the real system, and unlocking works.
  - All 14 private paths are mounted, and greetd logs in automatically.
  - Hyprland takes the screen over from the splash (`AQ_SPLASH_ADOPT=1`).
  - The full desktop loads (dock, bar, notifications), and no system or user unit fails.
- **Passwords:**
  - The lock screen's password check (`unix_chkpwd`) accepts the right password and rejects a wrong one.
  - `passwd` refuses with the message.
  - The password tool's round trip works.

**Problems found and fixed during the build:**
- The splash unit failed with status 209, because its log file's folder did not exist yet. It now logs to the journal.
- The first conversion wrote private data to the public disk and then deleted it, which leaves remnants. It now cleans the snapshot before sending.
- Mount propagation into service namespaces kept the target disk busy. The conversion now runs in a private mount namespace.
- pacman inside the chroot needs `/` to be a mount point.

**Differences from stock that remain:**
- Root has no password, so `su` and a root login at the emergency shell are unavailable. sudo works.
- Omarchy's menu password change (`omarchy-drive-password`) fails; `omarchy-d31-password` replaces it.
- `getent passwd` lists the user twice. No Omarchy script lists all users.

**Next:**
1. **Hardware layer for the laptop:** the same NVIDIA 580xx DKMS, intel-media-driver and vulkan-intel as the original.
2. **Adopted improvements:** A1, A2, A5, A7, A7b, A8 and A14/A14b, plus B1 if kept.
3. **Laptop deployment**, which needs the owner's approval. The system goes on sda5, the boot files on sda3, and the data in a folder on sda6. The owner raises sda6 from time cost 4 to 7.

**Laptop image (December 16, later).**
- **Hardware layer.** Desktop 31 now has what stock dev's own hardware setup gives this laptop, read from its scripts and its detection helpers run on the laptop:
  - NVIDIA 580xx: the same 580.196.11 driver as the original, built with DKMS for 7.3.6-17. Stock would use the prebuilt `linux-omarchy-nvidia-580xx`, which is no longer in the repository for this kernel.
  - `nvidia-container-toolkit`, `/etc/modprobe.d/nvidia.conf` and NVIDIA modules in the boot image (stock's choice, without our A7).
  - `vulkan-intel`, `intel-media-driver`, `libvpl`, `vpl-gpu-rt`, and `thermald` enabled.
  - The VM's low-memory zram and sysctl files were removed: the VM had 6 GB, the laptop has 16 GB.
  - Stock 4.6.1 (tag `v4.6.1`) uses the same NVIDIA logic.
- **`convert.sh … laptop`** produced `artifacts/desktop31/d31-laptop.raw`:
  - The VM-only build access is removed before anything is written: sudo rule, sshd, firewall rule, host keys and the build key.
  - A generic boot image (307 MB) is stored with stock's `prebuilt-initramfs` marker. On the first boot, `omarchy-boot-confirm` rebuilds it for the laptop after 30 s, as after a stock install. So the first laptop boot is not a timing boot.
- **Test boot.** The image booted to the full desktop in a throwaway VM boot, with no changes kept.
- **Boot order.** `/var/lib/omarchy/boot/state` is in phase `active`, so Omarchy's boot tools do not change the firmware boot order.
- **Next: an installer the owner runs** (not written yet), modeled on `install-astra.py`:
  1. Check the machine and partitions.
  2. Copy partition 2 of the image to sda5 (both exactly 12 GiB) and verify it.
  3. Copy systemd-boot, `loader/` and the UKI to sda3 without touching Astra's files; check the free space first.
  4. Point `fstab` at sda3 and `/etc/omarchy-d31.conf` at sda6's LUKS UUID.
  5. Open sda6 with the passphrase the owner types, copy the private data into `omarchy-d31/`, and set the login hash from that passphrase as stock does. Raise sda6 to time cost 7.
  6. Create a "Desktop 31" firmware entry (create-only) and set BootNext, so the original stays the default.

## F132 December 17 — Desktop 31 laptop installer, rehearsed

**Installer: scripts/install-d31.py** (`plan`, `install`, `once`, `report`; owner's guide: INSTALL-D31.md). It reuses Astra's laptop checks from `install-astra.py`: the machine, the SSD, the partition table, idle partitions and the BootNext rules. It does not edit the partition table.
- **sda5:** a byte copy of the image's partition 2, read back against a pinned checksum.
- **sda3:** six boot files, each checked against a pinned checksum before and after the copy. Astra's `astra.efi` is checked first, and room is kept for the first boot's rebuild next to the generic image. The fallback loader `EFI/BOOT` is not copied, so the firmware cannot list sda3 on its own. The VM's `random-seed` and `boot-secret-mixin` are not copied either; systemd recreates both on the first boot.
- **sda6:** opened with the Astra password the owner types.
  - The image's private data is copied with rsync, then compared with a checksum pass.
  - The login record gets a yescrypt hash of that password, matching stock's one password for disk and user.
  - The password cost is raised to the original's (argon2id, time 7, 1 GiB, 4 threads). A header backup goes first to `/root` on the original.
- **Firmware:** a "Desktop 31" entry is created without joining the boot order, then BootNext is set.
- **Re-running:** finished steps are skipped. A Desktop 31 that has already started is never overwritten.

**Image changes (package 0.1-5):**
- **Partition ids.** The image's partitions carry the laptop's partition ids, and Desktop 31 finds `/boot` (fstab) and the private volume (`PRIVATE_PARTUUID`) by partition id. So the system partition the VM tested is the one the laptop gets, byte for byte, with no edits after the copy.
- **Password tool.** `omarchy-d31-password` now hashes with yescrypt (`mkpasswd`, as `passwd` does).
- **Fix: early-boot logs on the public disk.** In the rehearsal we listed every file one boot changed on the public partition with `btrfs subvolume find-new`. systemd 262's default journal storage (`persistent`) had created `/var/log/journal` on the public root at 12 s. The journal stayed there until after the login, 1,069 entries unencrypted, including the user session. `wtmp` (the boot record) and plymouth's `boot.log` were there too.
  - The fix is journald `Storage=auto`, plus a RAM disk on `/var/log` until the unlock mounts the private `/var/log` on top. The unlock then flushes the journal and appends this boot's `wtmp` record.
  - UPower's battery history joined the private list.
  - The other public writes are harmless: update stamps, the systemd catalog, plymouth's boot duration and the boot image store. The exception is `/var/lib/systemd/random-seed` (low risk).
  - F131 had called the journal handled. That was wrong: the VM test never looked at the public disk after a boot.

**Rehearsal** (rehearse-vm.sh, laptop-model.py):
- **The model.** QEMU with a stand-in for the Kingston SSD as SATA `/dev/sda`. It has the same size, disk id and partitions, built by Astra's own layout code.
  - sda3 holds Astra's real 30 EFI images, with 1,064 MiB free as on the laptop.
  - sda6 is LUKS2 with Astra's UUIDs and its cost (time 4).
  - The project folder is shared read-only.
  - The installer runs unchanged except for the machine check: `rehearse-` commands only run on QEMU.
- **Rehearsal 1 (package 0.1-4).**
  - The install passed, apart from a wrong last check (it ran the "no BootNext" test after setting BootNext). That check is fixed.
  - A second run skipped every finished step.
  - The firmware entry started systemd-boot on sda3 → sda5. The password at the splash unlocked sda6 and the desktop opened.
  - sudo accepted the Astra password (yescrypt record), root is locked, and `/home`, `/var/log` and `/run/userdb` came from sda6.
  - The first-boot rebuild wrote a 206 MB image for the hardware and removed the generic one. Astra's 30 images stayed byte-identical.
  - After the reboot, the boot order was unchanged and BootNext was gone.
  - `report` worked. This rehearsal found the log leak above.
- **Rehearsal 2 (package 0.1-5, fresh model and firmware variables).** This time the model script first wipes old file systems inside the partitions; before that, the installer had correctly refused a leftover btrfs on sda5.
  - The install passed end to end and created a new "Desktop 31" entry outside the boot order.
  - In Desktop 31, `/var/log` was the RAM disk with the private `/var/log` mounted on top. This boot's journal started with the kernel's first line, and `last reboot` listed this boot.
  - After the reboot, `find-new` on the public partition showed no log at all. The public `/var/log` was empty, and the only changes were the harmless files listed above plus the random seed.
  - `report` printed the whole boot from the unlock to the shell's reveal. sudo, the first-boot rebuild and Astra's files passed again.
  - Over the shared folder, the VM read the image at 13–30 MB/s. On the laptop the installer reads the HDD directly.

## F133 December 17 — Desktop 31 first laptop boot: splash with no password box (plymouth not masked)

**What happened.** The owner ran `install-d31.py install` on the laptop and every step passed. They rebooted instead of shutting down; the firmware's one-time entry started Desktop 31. The Omarchy splash showed, but no password box appeared. About 3 minutes later the owner pressed the power button and the system shut down cleanly.

**What the disks showed** (read-only, from the original):
- sda3: systemd-boot ran at 10:09:14 and the real root refreshed the random seed at 10:09:20, so the public system was up 6 s after the boot loader.
- sda5: btrfs generation 36 → 42. Files changed at 10:09:20–21 (random seed, TPM SRK public key, rfkill, catalog, dbus and logind temp dirs), then only `timesync/clock` at 10:12:22 (the shutdown). No `/var/lib/plymouth/boot-duration`: the splash was never taken down.
- The journal was in RAM until the unlock (the F132 privacy fix), so this boot's log is gone.

**Cause.** Stock Omarchy's initramfs hook `/etc/initcpio/hooks/omarchy-splash` masks plymouth's boot units for each boot (`plymouth-start`, `plymouth-quit`, `plymouth-quit-wait` and `plymouth-read-write`, links to /dev/null in /run/systemd/system). The plymouth package stays installed for the shutdown splash. Desktop 31 starts the splash from the real root and leaves that hook out of the initramfs, so plymouth's boot splash started next to Omarchy's in the real root. The earlier VM rehearsal already showed this, through plymouth's `boot.log`, but there Omarchy's splash won the display. On the laptop, plymouth's splash (the same Omarchy logo) most likely took the display: `omarchy-splashd` could not draw, the unlock fell back to a password prompt on the console, and plymouth's picture covered that prompt.

The hook also starts the splash-stop unit for emergency and rescue shells and resets the emergency console (`TTYReset=yes`). Desktop 31 copied neither.

**Fix (package 0.1-6).**
- A generator (`/usr/lib/systemd/system-generators/omarchy-d31-generator`) masks the same four units for each boot, in its early directory, as `systemd.mask=` does.
- `emergency.service.d/omarchy-d31.conf` sets `TTYReset=yes`.
- `omarchy-d31-splash-stop.service` is also wanted by `emergency.target` and `rescue.target`.
- For the laptop's installed 0.1-5 root: patch-d31.sh puts the same files on sda5 in place. It checks the filesystem id and runs the generator once to confirm the four masks. The next image has them built in.

**Debug capture** (debug/, one boot):
- `debug-boot.sh add` puts a unit on sda5 and a switch file on sda3.
- Every 3 s until the private volume opens, the unit writes the unlock marks, systemd jobs, the splash and unlock units, plymouth's state, processes, splash files, DRM cards and the journal to `/boot/d31-debug/capture.txt`. It stops before the unlock, so nothing private reaches the boot partition.
- `debug-boot.sh collect` copies the capture into the project and removes the unit and the switch.

**Rehearsal 3 (VM, model disk):**
- The patch and the capture were added with the same scripts.
- `install-d31.py rehearse-once` passed, and Desktop 31 booted to the desktop with the password.
- The capture showed plymouth-start `masked-runtime`, no plymouthd, `ask-splash` at 13.64 s, and an automatic stop at 64.4 s with the private volume open.
- `collect` removed everything.

The installer's last line said "Reboot normally now", inherited from Astra. It now says to shut down and then power on, as the guide does.

**Laptop retest (December 17, about 10:57, setup boot with the generic no-KMS first-boot image).** `patch-d31.sh`, `debug-boot.sh add` and `once` all passed; firmware entry Boot0021 "Desktop 31". The owner shut down and powered on, saw the password box, unlocked, and found everything normal.
- Capture (captures/): plymouth-start `masked-runtime`, no plymouthd, no failed units before the unlock. Seconds since the kernel started:
  - `/boot` mounted at 6.38 and the splash unit started at 6.40.
  - The splash drew on i915 (`card2`; nvidia is `card1` with no outputs; simpledrm went away when i915 loaded) at 6.55 and was ready at about 8.77.
  - The unlock asked through the splash at 8.83. The capture stopped at 19.29 with the private volume open.
  - The warmup finished at 7.45.
  - The splash takes about 2.2 s from choosing the display to ready on two displays. That is a candidate to look at later; it was not measured against stock.
- The first-boot rebuild wrote `omarchy-7c2359b8-linux-omarchy-bca064e5dc3f.efi` (212 MB) at 10:58 and removed the generic image. `collect` removed the capture from sda5 and sda3.
- **Astra's images on sda3: 29, not 30.** `desktop5.efi` and its firmware entry are gone. The other 29 are byte-identical to `artifacts/astra/laptop/`. `EFI/Astra` was last changed on December 16 at 13:09:22, when Desktop 30 was written, so the deletion happened on or before then, before Desktop 31 existed. Neither the notes nor Astra's sessions record it. Free space agrees: 879 MiB. The project keeps a copy, and the D31 installer's check covers only `astra.efi`.

## F134 December 17 — Desktop 31 0.2: our improvements

**Why.** The first Desktop 31 timing boot (0.1, [timings AI](timings.md)) reached the full bar at about 33 s. Two causes: the password box came late (about 16 s from power-on: a 212 MB boot image with NVIDIA in it, and a splash that waited for `/boot`), and 7.2 s from unlock to the desktop, the stock path without our improvements.

**What 0.2 adds** (built on the host, installed in place by update-d31.sh):

| Change | Package / file | Source |
|---|---|---|
| Splash no longer waits for `/boot`: its colors come from the boot image (systemd-stub credential), and plymouth is masked from the initramfs | omarchy-d31 0.2 (`omarchy-d31` initcpio hook) | new |
| Splash hold ready while the password is typed, not after the unlock (cap 900 s in this copy) | omarchy-d31 0.2 | new |
| Splash unit "started" only once the splash shows (its ready wait gave up before the session wrote its pid) | omarchy-d31 0.2 `splash-ready` | bug fix |
| Warmup also reads uwsm/Python, Qt QML modules and plugins, fonts (+33 MB) | omarchy-d31 0.2 `warm` | new |
| A2, A2b, A2d (wallpaper decode at once, screen-sized copies), A5 (lock preload) | omarchy-dev 4.6.0.r9026.g02e7623-1.1 | `~/omarchy` working tree, byte-identical |
| A7 (NVIDIA out of the image on hybrid laptops), A8 (Hyprland on Mesa EGL) | omarchy-settings-dev …-1.1 | `~/omarchy`, byte-identical |
| A15b (panel count without a forced probe) | aquamarine 0.16.0-1.71 (Omarchy's 1.7 recipe + the A15b patch) | `prs/aquamarine/` |
| A7b, A14, A14b (nvidia-uvm modules-load masked, i915 in the initramfs, `i915.async_probe=1`) | `/etc` files written by the update | same as the original |

Not carried: the diagnostic stripe (BackgroundIntro.qml stays stock), A6/A22 (obsolete since the December 13 splash), Astra's Desktop 30 shell changes (no measured gain).

**VM rehearsal** (model disk, three rounds):
- Round 1 found two chroot needs: `/run/lock` for a stock pacman hook (`omarchy-sudo-passwordless`) and the `@omarchy-boot` store mount. Fixed.
- Round 2: the splash started at 7.14 s, before `/boot` mounted (7.83); the desktop loaded. A2b made its screen copy after the first desktop.
- Round 3 (hold moved): found that `splash-ready` returned before the splash had its display, so the hold found nothing to hold. Fixed (0.2-3).
- Round 4: hold ready at 7.82 s, held through a 48 s wait at the prompt; splash stop 0.04 s; greetd 0.07 s after the unlock (0.84 s before); the wallpaper used its screen copy.
- In the VM (no NVIDIA GPU) the image stays 203 MB; on the laptop A7 drops NVIDIA, and the update stops if it does not.

**Laptop result of 0.2** ([timings AJ](timings.md)): wallpaper at ~23.4 s from power-on (0.1: ~30.8 s). The boot image is 40 MB (212 MB), the login starts 0.06 s after the unlock. Remaining: the splash's 2.27 s from drawing to ready, typing plus argon2id 5.6 s, unlock to wallpaper 4.25 s.

**0.2-4 additions** (same `update-d31.sh`, VM-rehearsed):
- **omarchy-splashd 0.1.2-1.1** (patch): at start, connectors are read from the kernel's kept state (`drmModeGetConnectorCurrent`) and probed only when unknown or connected without modes; each start-up step logs its time. In the VM: input setup (libinput) 0.55 s of the 0.73 s start.
- **aquamarine 1.72** (patch): the first connector scan of each backend uses the kept state; later (hotplug) scans probe as before. The original's Hyprland log measured that scan at 109 ms this boot and 658 ms on earlier boots (the empty DP-2 port, A15).
- `install-d31.py timeline`: read-only, saves the last boot's journal up to 10 s after the reveal, without network and Bluetooth lines or hardware addresses.

## F135 December 17 — Desktop 31 0.2-4 on the laptop, and 0.2-5 (A21 + measurement)

**0.2-4 result** ([timings AK](timings.md)): owner 24.8 s to the full bar, "no progress felt". Reveal 15.67 s since the kernel (0.2-3: 16.08). The splash's own timing lines show where its start goes:
- `t=4.638 start`, all six connectors kept (0 ms), renderer 13 ms, input 117 ms;
- `output 0 (connector 114) first frame: properties 1162 ms, modeset 17 ms`, `output 1 (connector 137): properties 120 ms`;
- ready at 6.10 s. So the forced probes are gone, and **one `drmModeObjectSetProperty("max bpc", 8)` on eDP-1 costs 1.16 s**. splashd lowers max bpc on purpose (its comment: match Hyprland/aquamarine's 8 bpc so the handoff after the unlock is a fastset); the DRM core makes the change a connector change, i915 does a full modeset, and this panel power-cycles. It is the F44–F47 problem again, now in splashd instead of the old sway splash. A21 (F49–F52) is the kernel fix and was measured at −0.95 s on December 6.

**Other findings in the 0.2-4 timeline:**
- Kernel stage 3.45 s vs 2.97 s (same image). Kernel lines in the journal carry journald's read time, so the cause is not visible; the timeline now also saves `_SOURCE_MONOTONIC_TIMESTAMP`.
- `background plugin created (0 screen copies)`: A2b's copies were missing (0.2-3 had 2). VM boots kept their copy across three updates (1 copy each), so updates alone don't remove them. The copies are keyed by the wallpaper file's change time and size (`~/.local/state/omarchy/current/theme/backgrounds/…`). The timeline now lists the copy names and the wallpaper link.
- Post-startup helpers (`sleep 2` in `default/hypr/autostart.lua`: browser prewarm, drive automount, post-boot hooks) started 0.24 s after the reveal, while the bar was loading; Chrome's scope at +1.24 s. Not changed; measure with the bar-drawn log (PR idea O1).
- Hyprland's own log has no times by default; its stdout goes to the journal only until the config loads ("Disabling stdout logs"), so P8 (Hyprland's ~1 s before the shell) still has no inside view.
- Dev's login no longer uses uwsm: A17/A18 are obsolete on dev.

**A21 for the -17 kernel.** The December 6 module was for 7.3.6-11. Recipe: omarchy-pkgs `44cd6b25` (pkgrel 17) = -11 + 8 new patches (0202, 0351, 0681, 0682, 0714, 0715 (i915 dgfx sysfs), 0716, 0778), all applied with `--fuzz=0` to the December 6 tree after reversing A21; config from `/proc/config.gz`; Module.symvers from the headers. `bc` is not installed: its only output here, `timeconst.h` at HZ=1000, is copied from the headers (no package installed). Check: the unpatched i915 built this way has a `.text` section **byte-identical** to the installed module (srcversion and path strings differ because of the `M=` build; `intree` is unset, so the kernel also marks it out-of-tree). Then A21 applied and built. Package `linux-omarchy-i915-a21 7.3.6.17-1` puts it in `updates/` (depmod's first search path, so modprobe and the boot image take it). Recipe: `proposals/opus-5.5/desktop31/improvements/linux-omarchy-i915-a21/build-i915.sh`.

**0.2-5 also adds measurement** (test builds only):
- omarchy-dev 1.2: the bar logs `measure bar-drawn <screen> n/m` at each change for 20 s. VM: `0/18 → 10/18 → 11/18 → 12/18` (some widgets draw nothing in a VM).
- omarchy-settings-dev 1.2 + `omarchy-d31-measure` 0.2: `debug:disable_time = false`, and a user unit copies Hyprland's log to `~/.local/state/omarchy-d31/hyprland-boot.log` 20 s after login (private volume). A first try with `enable_stdout_logs` kept stdout on, but the lines after the config load never reached the journal (buffered), so it was replaced by the file copy. VM: timed lines (`DEBUG @ 19:26:54.623337181 from aquamarine ]: …`).
- `install-d31.py timeline` saves four files: the journal (as before), kernel lines with the kernel's own times, wallpaper copy names, and Hyprland's log (first 1,500 lines, without lines carrying window titles or classes).
- `update-d31.sh` now uses `pacman -U --needed`, checks that modprobe and the boot image pick `updates/i915.ko.zst`, and that the stock i915 is not in the image.

**VM rehearsal (two rounds, model disk):** update PASS (A21's i915 in the boot image, the stock one out); Desktop 31 booted to the desktop; bar-drawn lines and the Hyprland log copy present; the wallpaper copy was used. The VM has no Intel GPU, so A21 itself is only tested on hardware (December 6, kernel -11).

**PR/issue records:** [IMPROVEMENTS.md](improvements.md) (every Desktop 31 change in detail) and [pr-candidates](pr-candidates.md#desktop-31-december-17) (A21 via omarchy-pkgs, S1/S2 omarchy-splashd, B3+ aquamarine, O1/O2 Omarchy).

## F136 December 17 — Desktop 31 0.2-5 on the laptop: where the remaining time goes

**Result** ([timings AL](timings.md)): owner 21.4 s to the wallpaper and 23.06 s to the full bar (0.2-4: 24.8 s). A21 removed the 1.16 s panel modeset from the splash. The owner pointed at two stretches: a black screen from 10.30 to 11.67 s, and 1.66 s between the wallpaper and the full bar, and suggested keeping the splash up longer while Hyprland and the shell start in parallel.

**Black screen.** The firmware logo disappears when the boot image hands over to the main system (2.93 s since the kernel; owner 10.30 s, exact). Desktop 31 starts its splash in the main system (D2), and only after `systemd-udev-trigger.service` (3.97 s). splashd then sets up libinput and xkbcommon (117–376 ms) before its first frame (4.58 s). The unlock unit also waits for `local-fs.target`, which waits for the fsck and mount of `/boot` (4.49 s), so the password request comes at 4.74 s. Stock Omarchy starts the same splash in the initramfs (`omarchy-splash` hook), right after the GPU driver, and keeps it into the main system. Stock cannot answer a password request from the main system with it, though: after `switch_root` the daemon's root is the emptied initramfs, its `/run/omarchy-splash` paths are absolute, and it executes `/usr/lib/omarchy-splash/answer` by path. That is why the stock hook stops the splash when crypttab has a passphrase volume for the main system, and why D2 started a second copy in the main system.

**Wallpaper → bar.** The bar draws nothing until 16.22 s, then all 12 visible widgets at once. `flushDeferredStartup()` runs on the shell's single thread right after the reveal: widget registrations, watcher, app scans, `_syncServices()` (the deferred services, synchronous) and `syncPanelEntries()`. The bar's frame comes after the whole block. Astra's Desktop 30 shell (same dev code, almost no services) did this block in ~1 s; full Omarchy has more services and plugin panels, plus Chrome (browser prewarm on a fixed `sleep 2`) starting inside the window.

**The owner's idea** (start Hyprland and the shell before the password, behind the splash): they read the settings, theme, wallpaper and plugins from the encrypted home, which only opens with the password. Starting the session before would run it as the user before authentication, and anything it wrote would land on the unencrypted disk. The splash picture already stays on screen while Hyprland and the shell start (the startup cover); what can move is the work around them (next steps).

**Next steps (0.2-6, proposed):**
1. Splash from the boot image again (stock hook), with a splashd patch so the same daemon can answer the main system's request: run-directory access through the descriptor it already opens before `switch_root`, and the answer helper run inside the main system's root. Draw the first frame before setting up input. Split the unlock: ask as soon as the main system starts; mount after `local-fs.target`. Expected: no black screen, password box ~1.3 s sooner.
2. Shell: after the reveal, register the bar widgets and let the bar draw before the deferred services, panels, watcher and scans start. Expected: full bar ~1 s sooner.
3. Start the browser prewarm, post-boot hook and drive automount when the shell reports the bar ready, not on a fixed 2 s timer (O1).
4. Measurement: unlock marks (request, submit, unlocked, mounted) in the journal; Hyprland's own debug lines (`debug:disable_logs=false`) to find when its Wayland socket is ready, the basis for starting the shell in parallel with Hyprland's set-up.

## F137 December 17 — Desktop 31 0.2-6 built and rehearsed (VM)

**What changed** (each in detail in [IMPROVEMENTS.md](improvements.md): D7, D8, K4, S1, O1):
- **Splash from the boot image again (D7).** Desktop 31's image keeps stock's `omarchy-splash` hook; the `omarchy-d31` hook runs right after it, and its late hook removes stock's stop unit and hold link (Desktop 31's own run after the unlock). The real root's splash unit is now a fallback (`splash-needed`).
- **omarchy-splashd 0.1.2-1.2 (K4).** After `switch_root` it follows `/run` into the real root (`openat(run_dirfd, "..")`, `fchdir`, `chroot`) when a request arrives, so `answer` runs there; it also draws its first frame before input set-up.
- **Ask first (D8).** `omarchy-d31-ask.service` asks as the real root starts and waits for nothing; the mount stays in `omarchy-d31-unlock.service` after `local-fs.target`. The volume opens through `open-private`, which pings the real root's udev first (device-mapper waits for udev to confirm the volume). My first version ordered the ask after the fallback splash unit, which is ordered after udev's coldplug (~0.85 s in 0.2-5): removed before the rehearsal.
- **Bar first (S1) and helpers after the shell (O1)** in omarchy-dev / omarchy-settings-dev 1.3.
- **Measurement:** Hyprland's own debug lines (`omarchy-d31-measure` 0.2-2), shell step markers, unlock steps and splashd's lines in the journal; `install-d31.py timeline` keeps up to 6,000 Hyprland lines.
- `update-d31.sh` also checks both hooks are in the image and that `omarchy-d31` follows `omarchy-splash` in the run and late hook order.

**VM rehearsal (model disk, QEMU, software rendering; times since the kernel started):**
- Update: PASS; hook order `udev omarchy-splash … omarchy-d31` (run) and `omarchy-splash omarchy-d31 …` (late).
- Screenshots every 0.5 s: firmware logo → Omarchy splash, no black frame; after the password, splash → wallpaper → bar and dock, no console frame.
- splashd (initramfs): start 6.126, first frame 6.151, ready 6.164, input ready 6.189. Real root's ask: `ask-start`, `device-ready`, `ask-splash` all at 7.054; splashd followed into the real root at 7.101. Fallback unit skipped ("the splash from the boot image is up").
- First I typed the VM's own password instead of the model disk's: the box turned red and asked again; the right one unlocked. Mount step 0.33 s; greeter 0.74 s after the unlock.
- Shell: reveal 109.24 → widget batches (1, 3, 14) → bar 10/18 at 111.12 → settled 111.33 → deferred start 112.04. The 0.7 s between settle and the deferred start is the work released by `startupDeferring` going false (panel loaders, scans, watcher) before the 50 ms timer can fire; it now comes after the bar instead of before it.
- Helpers: automount 112.09, browser prewarm 112.10, post-boot hook 112.13 (all after the shell's end marker).
- Hyprland's debug log (983 lines) now shows its start-up inside: aquamarine backend 17.115 → `initServer` 18.651 in the VM. The laptop run will give the real split.

**Not measured yet:** everything on the laptop. Expected there: no black gap after the logo, password box ~1.3 s sooner, full bar sooner by the time the services and the wait took between the batches (0.3 s in Desktop 30) plus whatever Chrome's prewarm took from the bar.

## F138 December 18 — Desktop 31 0.2-6 on the laptop: the boot-image splash loses the race; 0.2-7

**Result** ([timings AM](timings.md)): owner wallpaper 22.77 s, full bar 24.27 s (0.2-5: 21.4 / 23.06 s). After the password it is faster (unlock → full bar 5.36 s, 0.2-5 5.92 s); before it, the password box came 1.8 s later.

**What happened before the password:**
1. The boot-image splash (stock `omarchy-splash` hook) started at 3.16 s; the root was mounted at 3.19 s. Stock's late hook waits for the splash's `ready` before the hand-over (up to 5 s) because "a splash that has not finished starting cannot finish afterwards". On stock that wait is hidden behind the disk password; on Desktop 31 nothing else holds the hand-over, so the main system started 1.45 s later than in 0.2-5 (4.83 s vs 2.99 s).
2. `ready` waited for the HDMI monitor's first frame: properties step 1184 ms. In 0.2-5 the same step took 45 ms, with the splash starting later in the main system. The likely difference: the main system's start had already lit both screens (fbcon taking over at the hand-over, when the firmware logo disappears), so the splash's later change was a fastset; in the boot image the splash itself had to bring HDMI out of the firmware's state with a full modeset, which also blanked the panel (owner: a flash at 10.41 s, dark until 11.67 s). Not confirmed with drm.debug.
3. 0.2-6's splashd writes `ready` after the first frames and before input set-up (K4 part 2). The hand-over therefore ran while it was loading xkb and libinput data from the boot image, which the hand-over deletes; it died after "ready" (its log ends there, no "input ready"). `splash-needed` then found no live splash and Desktop 31's fallback unit started a new one at 5.67 s, input ready 6.57 s. In the VM the input set-up took 25 ms and won the race.

**Decision for 0.2-7:** drop the boot-image splash on Desktop 31. With an unencrypted root it can only cost time: the hand-over must wait for it, or it dies. Instead the main system's splash starts with systemd itself (no wait for udev's coldplug: i915 and `/dev/dri` come from the boot image) and draws before input set-up (safe there: no hand-over follows). libinput adds the keyboard and touchpad as the main system's udev announces them (systemd triggers input devices first; libinput listens before it enumerates, so none is missed). The password request waits for a keyboard udev has announced (`/run/udev/data/c13:*` with `ID_INPUT_KEYBOARD=1`, at most 3 s), so no key typed into the box is lost. Kept from 0.2-6: ask first (D8), bar first (S1), helpers after the shell (O1), splashd 1.2 (its follow-root part is a no-op in the main system).

**VM rehearsal (0.2-7, model disk):** update PASS (no `omarchy-splash` or `plymouth` hook in the image); splash unit started with systemd (7.04 s), splashd first frame 7.23 s (0.19 s later), input ready 8.08 s, keyboard known and password asked 8.17 s; screenshots every 0.25 s went from the firmware logo to the splash without a black frame; unlock, desktop, bar and shutdown worked.

**Expected on the laptop:** splash ~0.2 s after the main system starts (~3.2 s since the kernel, 0.2-5: 4.58 s), unless the HDMI modeset from the firmware state blocks its first commit; password box when the keyboard is known (0.2-5: 4.74 s). With 0.2-6's after-password gains, the full bar should land around 22 s on the owner's clock.

**Open: the splash look lost for ~2.4 s after the password** (Hyprland's modeset until the shell's startup cover; also in 0.2-5). Options for later: draw the cover before the rest of the shell loads, or let Hyprland keep the hold's frame until the shell's first frame.

**Upstream notes:** K4 part 1 (follow the real root) stays a valid splashd PR for stock's case (crypttab volumes asked from the real root), but it needs part 2 changed: `ready` must stay after input set-up whenever a hand-over may follow. Recorded in IMPROVEMENTS.md and pr-candidates (S4).

## F139 December 18 — Desktop 31 0.2-7: the splash is fixed; a hot-plug freeze hides the finished desktop for 3.2 s

**Result** ([timings AN](timings.md)): splash 11.20 s, password box 11.57 s (owner): the black gap and 0.2-6's restart are gone. But the owner saw the desktop at 24.20 s, 9.84 s after pressing Enter.

**Where the 9.84 s went (Enter at ~14.5 s power-on):**
- Key derivation 2.85 s (argon2id t7 / 1 GiB / 4 threads, the original's cost; the system was otherwise idle).
- Unlock → Hyprland ready and shell launched: 1.8 s (mount 0.12, splash hand-over 0.17, login 0.08, user manager 0.56, Hyprland 0.88).
- Shell launch → reveal: 1.76 s, of which 0.64 s was a Hyprland freeze (below).
- **Reveal → visible: 3.26 s of nothing.** Omarchy dev's Hyprland keeps the picture from before it (the splash) on every monitor "until the overlay layer omarchy-background is mapped and opaque, 5000 ms at most" (`CStartupHold`). That overlay is the shell's startup cover. This boot the shell never mapped it, so the hold ran its full 5 s (19.31 → 24.31 s).

**Why the cover was skipped:**
1. At 20.22 s a DRM hot-plug event (i915 HPD; `HOTPLUG=1`) made aquamarine re-scan all six connectors with forced probes. The empty DP-2 port (connector 141, A15: floating hot-plug pin) took 0.54 s; Hyprland's event loop was blocked 0.64 s, with no IPC answered and no surface created.
2. The shell's screens appeared only when Hyprland came back (20.87 s). The cover panels need Hyprland's monitor data (`lastIpcObject`) to be visible, and `readyToReveal` gives them a **250 ms grace**, meant for offscreen tests. The grace ran out before a cover frame was presented (`startup-cover-ready grace=true`), the shell revealed and dropped the cover, and Hyprland's hold had nothing left to release it.
3. In 0.2-6 no hot-plug came during the shell's start: the cover (layer 3) mapped and released the hold 0.2 s later (`Startup hold released on eDP-1: omarchy-background is opaque`).

Stock Omarchy dev has the same race: any compositor stall of more than ~250 ms while the shell starts costs the full 5 s hold.

**Fixes for 0.2-8 (proposed):**
- **Shell (S5):** the cover's grace 250 ms → 2 s. When Hyprland answers, the cover maps and releases the hold as usual; only a missing compositor waits the 2 s. Upstream: Omarchy PR (with this log).
- **aquamarine (K3b):** on a hot-plug re-scan, read the kernel's current state first and force-probe only connectors that are connected or unknown; a connector the kernel reports disconnected is trusted (the kernel's own hot-plug handling has just detected it). A newly connected monitor is still probed for its modes. Removes the 0.54 s DP-2 probe from every hot-plug. Upstream: extends the aquamarine PR (B3+/K3).

**Expected after both:** desktop ~3.2 s sooner on a boot like this one (~21 s on the owner's clock), and no 0.64 s freeze when DP-2's pin fires.

## F140 December 18 — what the boot image waits for; Desktop 31 0.2-8 built and VM-rehearsed

**The boot image's 1.5 s (0.2-7, kernel time):** `/init` 1.53, i915 loading 1.64 (A21 module, MODULES, `i915.async_probe=1`), i915 ready 1.78, nothing logged until the console framebuffer at 3.07, then `intel-lpss` 3.096 and `sr_mod` 3.112, root mounted 3.34, main system 3.48.
- The 1.3 s between i915 ready and its framebuffer is i915's first probe of all connectors with DP-2's hotplug pin high (A15), not A21 and not the HDMI monitor: the original (stock i915) shows the same 1.29 s on its 05:51:05 boot (1.59 → 2.89) and 0.23 s on its 05:51:59 boot, both with HDMI connected. Earlier boots (F-A14, December 5) measured 1.28–1.37 s HPD-high vs ~0.23 s HPD-low.
- The boot image waited for it through module loads: with `async_probe` only i915's own `modprobe` returns at once; any module loading while the probe runs waits in `do_init_module()` → `async_synchronize_full()` (found on December 5, A14b). udev's coldplug in the boot image loaded `intel-lpss` and `sr_mod`, both done right after the framebuffer, and `udevadm settle` waited for them. btrfs, SATA and the keyboards are built in, so the boot image needs no module but i915.

**Thermald and the unlock:** the key derivation measured 2.1 s in a boot image and 2.82–2.91 s in a running system (F61); 0.2-7's unlock took 2.85 s. The only power-related service started before the unlock is thermald (5.73 s, "Using generated thermal-conf.xml.auto"); power-profiles-daemon starts later. On the original thermald starts after its boot-image unlock.

**After the login (both systems):** logind replies to the login only after `user@1000.service` is up, so the session command and Hyprland (a user unit) cannot start before it. Original: session 12.109 → TPM user-record measurement 12.19–12.28 → user manager 12.32 → first job 12.62 → Hyprland starting 12.87 (0.76 s). Desktop 31: 0.64 s. User generators take 4–6 ms each (warm).

**0.2-8** (omarchy-d31 0.2-8, omarchy-dev 1.4, aquamarine 1.73; details in [IMPROVEMENTS](improvements.md)):
- B1: no module autoloading in the boot image (empty `/etc/udev/rules.d/80-drivers.rules` in the image only).
- K5: keyboards' udev records persist through the hand-over (`60-input-id.rules` + `db_persist` rule in the image).
- T1: thermald after the unlock.
- S5: the startup cover's grace 250 ms → 2 s.
- K3b: aquamarine's hotplug rescan trusts connectors the kernel reports disconnected.
- M2: boot-image time marks.
- Dropped from the proposal: Hyprland alongside the user manager (not possible, above) and the shell at Hyprland's socket (~0.1 s, fragile).
- A first omarchy-d31 0.2-7 build lacked the `omarchy-d31-mark` line in the hook order (my edit); `update-d31.sh`'s new check stopped the rehearsal. Fixed and rebuilt as 0.2-8 (the model already had 0.2-7, which `pacman --needed` would have skipped).

**VM rehearsal** (reports in `artifacts/desktop31/reports/rehearsal-0.2-8/`): update PASS, hook order `omarchy-d31 udev omarchy-d31-mark keymap omarchy-restore`. Boot-image marks: init 1.15, modules-loaded 5.27 (the VM's image still carries NVIDIA, since A7 needs the NVIDIA GPU), udev-settled 5.55, root-mounted 5.62, handover 5.65. Keyboard known at `ask-start`. Unlock, desktop, bar and dock fine; `startup-cover-ready grace=false`. Hyprland's hold timed out in the VM because the software-rendered shell needs 5.6 s to map its cover (0.2-6's VM run: 5.6 s too); on the laptop it needs ~1.5 s.

**Expected on the laptop:** password box ~1 s sooner on DP-2-high boots (B1) and ~0.35 s sooner otherwise (K5); unlock ~0.75 s shorter if thermald is the cause (T1); desktop ~3.2 s sooner on a boot like 0.2-7's (S5) and no 0.64 s freeze (K3b).

## F141 December 18 — 0.2-8 on the laptop: the black gap after the password and the late password box

Boot `0fb466115be24740beb1187f12d9ae3f`, table in [timings AO](timings.md#ao--desktop-31-02-8-boot-image-without-module-loads-cover-grace-thermald-after-the-unlock--december-18). Owner: logo gone 10.95, splash 11.99, box 12.34, Enter 16.59, dark 20.61 → 22.90, splash again 22.90, wallpaper 23.16, bar 24.49, dock 25.09.

**Thermald (T1) was not the cause** of the slower key derivation: Enter → unlocked took 2.86 s with thermald started after it (0.2-7: 2.85 s). The 2.1 s figure is a boot-image unlock (F61); what makes the running system slower is still open.

**The black gap after the password (20.6 → 22.9 s).** Splash hand-over at 19.86 (CLOSEFB, master dropped), Hyprland starts 20.72, takes the DRM device 21.18 and adopts "the picture" on both CRTCs, the startup cover is opaque at 23.05. The owner saw the splash picture go dark before Hyprland took the device, and the cover brought "the splash" back.
- Of the four Desktop 31 boots with a hand-over (0.2-5 to 0.2-8), the two dark ones (0.2-6: dark 20.17 → 22.55; 0.2-8) had the longer gap from hand-over to Hyprland's device (1.33 and 1.32 s against 1.18 and 1.17 s), and in both the system manager finished starting (`omarchy-boot-confirm`, "Startup finished") inside that gap; in the two others it finished after Hyprland had the device. Hyprland's start is identical in all four (adoption, modesets, hold).
- Most likely mechanism (not yet proven): while no DRM master exists, the kernel's fbdev emulation reacts to a display hotplug event (`drm_fb_helper_hotplug_event` → `drm_fb_helper_set_par` → a commit that needs no master) and shows its own framebuffer, which is black (fbcon's take-over is deferred, so nothing is drawn in it). The hold keeps a file open (no `drm_lastclose`) but not the master. Hyprland then adopts the black picture and keeps it until the cover. In 0.2-7 a hotplug event arrived 2.45 s after the hand-over, while Hyprland was master (its 0.64 s rescan freeze, F139); in 0.2-8 Hyprland's log has no hotplug event, which fits one that came before it opened the device. No log records hotplug events before Hyprland, so a logger is needed to confirm.
- Stock dev has the same gap (splash stop at the display manager, Hyprland "a second or two after", docs/boot-splash.md); this laptop has hotplug sources (the floating DP-2 pin, A15, and the HDMI monitor).

**The late password box.** The splash started 0.43 s sooner than in 0.2-7 (B1), and its first frame on the second monitor then took 1134 ms (properties) + 103 ms (modeset), against 46 + 17 ms in 0.2-7. The same happened in 0.2-6, whose splash also started early (3.16 s kernel): 1184 + 101 ms. Splash starts at 3.97 s or later (0.2-5, 0.2-7) took ~0.06 s. The splash sets up input only after the first frame on every display, so the box waited. The owner's report fits the laptop panel being reset by that commit too: the logo was replaced at ~11.15 (the splash's first laptop frame), the splash was seen at ~12.2, the box at ~12.55 (0.2-6's owner saw the same flash, dark, splash again). Why a commit on the second monitor costs a full reset early in the boot and not 0.5 s later is unknown: candidates are a display clock (cdclk) change that pulls in every pipe, or state that the Intel driver settles shortly after its probe; a boot with the driver's debug log would show it.

## F142 December 18 — Desktop 31 0.2-9 built; the black gap reproduced and fixed in the VM

**0.2-9** (omarchy-d31 0.2-9, omarchy-splashd 0.1.2-1.3, omarchy-d31-measure 0.2-3; details in [IMPROVEMENTS](improvements.md)):
- D10: the splash paints its hand-over frame into the card's fbdev framebuffer (only frames without the password field).
- D11: first frame on the laptop panel, then input and the password field, then the external displays.
- T1 reverted (thermald in its stock order).
- Measurement: display hotplug events in the journal; the display driver's debug lines (`drm.debug=0x4`) from the kernel's start until 2 minutes after boot, so this build's boot is for diagnosis first; `install-d31.py timeline` now keeps kernel lines up to 10 s after the desktop (was 12 s after the kernel started).

**VM rehearsal** (model disk; lines in `artifacts/desktop31/reports/rehearsal-0.2-9/`): update PASS, `drm.debug=0x4 log_buf_len=8M` in the boot image's command line, the hotplug logger wrote `card1 hotplug connector=41` at the start. Two boots with rehearsal-only drop-ins (removed afterwards) that stop the hold 2 s after the hand-over, so the device's last close happens, and delay Hyprland 6–8 s:
- With the paint: `painted the hand-over frame into /dev/fb0 (1280x800) in 4 ms`; every screenshot (~0.35 s apart) showed the splash until the cover, then the desktop.
- Control: the same, plus `/dev/fb0` zeroed 3 s after the take-back: 15 black screenshots from then until Hyprland's cover, the cover, then the desktop: the owner's pattern. So after a take-back the screen shows the fbdev framebuffer, and with the paint that is the splash.

D11 cannot run in the VM (no internal panel; its every-display path passed). The laptop boot checks it and shows, through the debug lines, why the HDMI monitor's first frame takes 1.2 s early in the boot and whether a hotplug lands in the hand-over gap.

## F143 December 18 — 0.2-9 on the laptop: why the wallpaper, the bar and the dock come ~1.5 s apart

Boot `d050466ebe994e58a2a11806f948dfdc` (timings AP). Kernel times; power-on = +7.37 s.

**Password side:** D11 worked: field at 4.04 (11.41 power-on), the HDMI monitor's first frame after it at 4.31. No hotplug landed in the hand-over gap, so D10's paint (63 ms, 1920x1080) was not needed this time. New detail: the splash's first connector read (eDP-1) took 243 ms (3.63 → 3.87), still before the field.

**After the wallpaper (13.29):**

| Kernel time | Shell step |
|---:|---|
| 13.29 | reveal; intro released, bar-first starts. No widget is registered yet: none of the bar's widget components has finished compiling |
| 13.56 | 1 widget compiled → registered |
| 13.60 → 14.28 | 3 widgets compiled → built on both screens (0.68 s) |
| 14.32 | first widget drawn |
| 14.34 → 14.75 | 14 widgets compiled → built on both screens (0.41 s) |
| 14.76 / 14.90 | 10 / 12 of 18 slots drawn (the owner saw the full bar here) |
| 14.96 | bar settled (three stable checks) |
| 15.01 → 15.29 | deferred start: services (the dock among them) |

**Why the bar waits: the shell's QML is compiled on every start.**
- Quickshell loads the shell's files through its own `qs:` URL scheme. Qt's compiled-code disk cache works only for `file:` and `qrc:` URLs, so nothing is cached. Quickshell says so in `src/launch/launch.cpp` ("The qml engine currently refuses to cache non file (qsintercept) paths"), with its cache setup commented out.
- Evidence: `~/.cache/quickshell/qmlcache` holds 41 `.jsc` (JavaScript) files and 1 `.qmlc` on the original, 33 + 1 in the VM, for 159 shell QML files. Nothing upstream changed this after the installed revision 2b4501a.
- Cost on this CPU: Qt's own compiler (`qmlcachegen --only-bytecode`) needs ~1.05 s for all 159 files. The biggest: agents/Panel.qml 0.30 s, Bar.qml 0.13 s, dev-gallery 0.08 s, network/Panel.qml 0.08 s, tailscale/Panel.qml 0.06 s, monitor/Panel.qml 0.05 s, Menu.qml 0.04 s.
- The bar's widget components are compiled asynchronously after the plugin scan (~12.8). They finished only at 13.56, 13.60 and 14.34, after the reveal.

**Building the widgets:** measured per widget in the VM (KVM on this laptop's CPU, one screen, stock omarchy-dev, two runs): 8–140 ms each, ~0.5–0.6 s in total. The largest are indicators (86–141 ms), weather (58–121 ms), superwhisper.panel (49–69 ms), clock (33–36 ms), network (21–45 ms) and tray (21–39 ms). With two screens that is ~1.1 s, which matches the laptop's 0.68 + 0.41 s.

**The dock** starts with the other deferred services after the bar settles (S1's order): 0.05 s of settle checks after the last change, then 0.27 s of service start.

**Options (not built):**
- A shell code cache: compile once with Qt's compiler, and patch Quickshell to load the compiled unit when it matches the source (Qt's unit-cache hook), else compile as now. A Quickshell PR candidate.
- The dock with the bar.
- The laptop panel's bar before the second monitor's.

## F144 December 18 — Desktop 31 0.2-10: the shell pre-compiled, the dock with the bar (built, VM-rehearsed)

**0.2-10** (omarchy-dev 1.5, new omarchy-qml-unit-cache 0.1; details Q1 and S8 in [IMPROVEMENTS](improvements.md)):
- Q1: the shell's QML is compiled once by qmlcachegen (pacman hook), and a small library that the launcher preloads into quickshell hands Qt the compiled units through Qt's unit-cache hook, while each source is unchanged.
- S8: the dock starts as soon as the bar's widgets are built.

**How Qt takes the units** (qtdeclarative v6.12.1): `QQmlTypeLoader::finalizeBlob` asks `QQmlMetaType::findCachedCompilationUnit(blob->url(), …)` for every document, whatever its URL scheme. The default cache mode accepts bytecode-only units. `verifyHeader` checks the format version, and skips the time-stamp check when the unit's `sourceTimeStamp` is 0, which qmlcachegen's bytecode units already have (the build script zeroes it anyway). `QQmlTypeData::initializeFromCachedUnit` loads the unit as IR and runs the type compiler as for a freshly compiled document. Quickshell rewrites in memory only files with `//@ if` blocks and `qml.json` files; the Omarchy shell has neither, and the build skips such files.

**The Omarchy package recipe** was rebuilt first: the five patches on the original omarchy-dev give a package byte-identical to the 1.4 in use; 1.5 differs from it only in `omarchy-launch-shell` and `shell.qml`.

**VM results:**
- Same tree, three starts each way: the bar's widget components were ready 3.46 / 3.53 / 3.79 s after start uncached, 2.02 / 1.70 / 2.05 s cached. "Configuration Loaded" came 0.58–0.68 s uncached, 0.40–0.50 s cached. Warnings and errors were identical. (A first run that cached a copy of the shell outside `$OMARCHY_PATH` showed no gain: the plugins load from `$OMARCHY_PATH/shell/plugins`, so the widgets were not in that cache.)
- Update on the model disk: PASS; a second run changed nothing.
- Rehearsal boot: `159 units for /usr/share/omarchy/shell`, then `128 documents from pre-compiled units, 0 not pre-compiled, 0 changed since`. Two widget batches (11, 7), `dock-with-bar` 6 ms after the last one, `bar-settled` 1.9 s later (software rendering). The desktop, bar, dock, Omarchy menu and keybinding sheet all worked, with no QML errors.
- Fallback: with one file touched after the build, that file compiled from source, 127 others came from the cache, and there were no errors.
- The preloaded shell's child processes (python3, inotifywait, dbus-monitor, wl-paste) have no `LD_PRELOAD`.

What the laptop should show: the bar's widgets ready at, or soon after, the wallpaper (0.2-9: 0.27–1.05 s after it), the dock with the bar, and possibly an earlier wallpaper from the shell's shorter start.

## F145 December 18 — 0.2-10 on the laptop: the bar comes with the wallpaper; why the ASUS logo went black before the splash

Boot `c2adba02b50643e098f43c82cb0b6c1b`, numbers in timings section AQ.

**After the password.** The unit cache served the shell (`159 units`). The three widget batches (1, 9, 8 widgets) ran 12.60–13.24 s kernel time, after the cover (12.47) and before `startup-media-ready` (13.46). In 0.2-9 the first batch came after the reveal. With the components already compiled, the bar's widget loader starts right away, and the main thread is busy until 13.34. The wallpaper's ready signal, and so the reveal, comes after that. Result: wallpaper, full bar and dock together, 4.37 s after the unlock. In 0.2-9 the wallpaper came at 3.69 s, the bar at 5.30 s and the dock at 5.69 s. Deferring the batches until the reveal would give the wallpaper ~0.7 s sooner, with the bar ~0.7 s after it.

**Before the password: the logo goes black at 3.37 s, the splash draws at 4.00 s.**
- The Intel driver probes the connectors three times, at 1.42, 2.08 and 2.75 s kernel time. Each probe spends 0.54 s on DP-2's AUX timeouts.
- The third probe is the fbdev client's own hotplug handling (`drm_fb_helper_hotplug_event` at 2.70). When it ends it commits its framebuffer (3.37: pipe A fastset, pipe B full modeset). That buffer is black, because the console take-over is deferred. It replaces the firmware's logo, which the driver had kept since boot. The commit happens only when no DRM master is open (`drm_master_internal_acquire`).
- 0.2-9 had the same commit at 3.89 s, but the splash took the screen at 3.95 s, so the black lasted only 0.06 s.
- This time the splash was late. Its service started at 3.01 s, the session script logged `drawing on /dev/dri/card1` at 3.54, and `omarchy-splashd` started at 3.88 (0.86 s; 0.13 s in 0.2-9). Every early service was slow in the same window: Remount Root took 3.03 → 3.78 (0.05 s in 0.2-9; the btrfs remount line came at 3.78), User Database Manager 3.09 → 3.85 (0.04 s), and Apply Kernel Variables 3.06 → 3.44 (0.04 s). The connector status that the session reads in sysfs takes no lock (`status_show` reads the cached status, kernel 7.3), so the session did not wait for the probe. The slow window points at the first boot after an update (btrfs remount and cleanup). One boot cannot show which.
- The splash's start path is three bash scripts and several `sed` runs before the daemon. They cost 0.13 s on a normal boot and 0.86 s on this one.

## F146 December 18 — Desktop 31 0.2-11: the logo kept, DP-2 probed once, an earlier hand-over and splash, wallpaper, bar and dock together (built, VM-rehearsed)

The owner's questions after 0.2-10 (F145), answered from the same boot:

- **Why the wallpaper waits ~0.7 s, and can the shell and dock come "as soon as Hyprland is ready"?** Hyprland was ready at 11.18 s (kernel time); the shell had started at ~11.00. The shell itself draws the wallpaper, the bar and the dock, and needs ~2.4 s for it: ~1.0 s before its first surface (12.01), ~0.5 s for the cover on both screens (12.29 / 12.49), ~0.65 s building the bar's 18 widgets twice (12.60–13.24), then the wallpaper. The wallpaper's decode runs on a thread, but its "ready" is counted in frames of the shell's main thread, which was busy building the widgets ("wallpaper decoded" 13.30 / 13.45, plugin created at 12.09). So the shell cannot be literally ready with Hyprland; the dock can be built while the wallpaper's frames are still pending.
- **Why DP-2 is checked three times:** not because of the cable as such. Three kernel paths each probe every connector at boot: i915's HPD init (1.41–2.03), fbdev's first set-up (2.08–2.62) and fbdev's answer to the hotplug event the first one sends (2.75–3.29). The cable makes DP-2's HPD read "up" while nothing answers on AUX, and each detect then spends two DPCD reads of 32 timed-out retries (~0.54 s), holding the mode lock. Both reads are inside `intel_dp_detect_dpcd` (checked in the 7.3.6 source; SKL skips the LTTPR read).
- **The black after the logo:** the console's framebuffer is new and cleared because the firmware's (1920x1080) is smaller than the HDMI monitor's mode (1920x1200).

**0.2-11 (each in [IMPROVEMENTS.md](improvements.md)):** K6 (fbdev copies the firmware's picture into its new framebuffer), K7 (a DP port that answered nothing is not probed again for 10 s or until an HPD pulse), B2 (the boot image's udev waits only for the devices present at the trigger), D12 (no script before the splash; busybox applets for the session's helpers; keyboard settings built into the image; no generator), S9 (wallpaper, bar and dock revealed together, 600 ms cap), W2 (the shell's units in the warm-up), plus markers `root-completed`, `dock-wait`, `dock-presented`.

**Builds:** i915 rebuilt with A21+K6+K7 (`build-i915.sh`; the tree turned out not to carry A21 before this build, the script applied it); package linux-omarchy-i915-a21 7.3.6.17-2. omarchy-dev 1.6 = the original package + one combined patch (1.5's changes + S9); its files differ from 1.5 only in the four S9 files, byte-identical to the edits. omarchy-d31 0.2-11 built on this machine: its splash scripts (session, hold, stop, layouts, answer, power-button) are identical to Desktop 31's omarchy-settings-dev 1.3.

**VM rehearsal (laptop disk copy):**
- `update-d31.sh /dev/sda`: PASS; hook order early `omarchy-d31 omarchy-d31-udev`, cleanup `omarchy-d31-udev omarchy-d31`; no drift warning for mkinitcpio's udev hook (still 42.2).
- Boot: the password box came up, the model unlocked, desktop with wallpaper, bar and dock.
- Splash unit start → splashd start: 1.43 s, against 1.90 s for 0.2-10 on the same disk copy (VM times, slow overall).
- B2: no gain in the VM (no late USB devices): 0.56 s from modules-loaded to settled, 0.51 s before.
- S9: `dock-wait start`, then `dock-wait cap` 0.14 s later in the log (the VM builds the bar only after the reveal, so the dock cannot be ready; on the laptop the bar was built before it), `dock-presented` once the dock showed.
- K6 and K7 cannot run in the VM (no i915).
- Two reading mistakes of mine, corrected before any conclusion: `journalctl -b -1` in that journal directory was the 0.2-10 rehearsal, not this one; and strings in `.qmlc` units are UTF-16, so a plain `grep -a` finds none (the unit cache was correct).

**What the laptop boot should show:** the ASUS logo held until the splash (kernel log `copied the BIOS fb's 1920x1080 picture`), DP-2 probed once (`not probing AUX` twice), the hand-over up to ~1 s sooner, the splash sooner after it, and the wallpaper, bar and dock appearing together.

## F147 December 18 — 0.2-11 on the laptop: no black screen, the box 0.87 s sooner, everything revealed together at 20.46 s

Boot `0158c013651c456f8ff06d0ff0c5a34e` ([timings AR](timings.md)). The owner: "super smooth… no gap or unnecessary black screen".

**What worked:**
- **K6:** fbdev found the firmware buffer too small for the HDMI monitor (1.384), allocated a new 1920x1200 buffer and copied the logo into it (2.152 → 2.162 kernel time, 9 ms). The console took over at 2.163 with the logo still on screen, so the screens held the ASUS logo until the splash's first frame (3.12).
- **K7:** DP-2 was probed once (1.417–1.970, 64 timeouts as before); fbdev's set-up (2.08) and its hotplug re-probe (2.22) skipped AUX. fbdev was ready at 2.16 kernel time instead of 3.37.
- **D12:** systemd started at 2.569, splashd at 3.023 (0.45 s; 0.2-10: 1.41 s), first frame 3.123, password box 3.181, HDMI frame 3.277.
- **S9:** widgets built 11.97–12.65, dock started 12.65, on screen 12.82, wallpaper decoded 13.03, reveal 13.08: wallpaper, bar (12 visible slots) and dock in one frame.

**What did not:** B2. Modules loaded at 1.24 and udev settled at 2.26 (0.2-10: 1.24 / 2.28), so `trigger --settle` waited about as long as `settle`. A triggered device's event takes ~1 s to process; the timing fits the display lock (held by DP-2's probe until 1.97 and by fbdev until 2.16) if a udev rule reads a DRM attribute, but that is a guess: the boot image keeps no udev log. Next: time each udev event in the boot image.

**After the password, unchanged (4.48 s from unlock to the desktop):** private volume mounted 8.83 · greeter 8.96 · user manager 9.18 → 9.50 · Hyprland launched 9.60, "Welcome" 9.78, shell launched ~10.32 (Hyprland log) · shell process 10.47 · root object 11.34 · cover 11.85 · widgets 11.97–12.65 · dock 12.82 · wallpaper 13.03 · reveal 13.08. The shell's own 2.6 s is the largest piece left: 0.87 s from process start to its root object, 0.5 s to the cover, 0.68 s of widgets, ~0.4 s for the dock and the wallpaper's frames.

**Where the 20.46 s goes now:** firmware 6.66 (out of scope) · loader 0.72 · kernel to the boot image 1.06 · boot image 1.33 (of which udev ~1.0) · systemd to the splash 0.45 · splash to the box 0.16 · typing + key derivation 5.43 · unlock to Hyprland 0.99 · Hyprland to the shell ~0.7 · shell to the reveal 2.6.

## F148 December 18 — Desktop 31 0.2-12: timing marks for the boot image's devices and the shell's start (built, VM-rehearsed)

No behaviour change; two traces for the two largest unexplained pieces in F147 ([IMPROVEMENTS.md §4](improvements.md)):

- **Boot image:** with `omarchy_d31.udev_trace` on the command line, the omarchy-d31 udev hook runs `udevadm monitor --kernel --udev` from before the trigger to after the settle; every uevent has the time the kernel sent it and the time udev finished it. The measurement package saves it on the private volume 40 s after boot, named by the boot's ID.
- **Shell:** omarchy-qml-unit-cache 0.2 records, when `OMARCHY_QML_UNIT_CACHE_TRACE=1`, the documents Qt asks for, every `dlopen`, slow EGL/Wayland/fontconfig set-up calls and a 50 ms profile of the main thread (on CPU / waiting for a CPU / blocked, and in which system call), in memory, written at 5 s. Without the variable the wrappers only pass calls on. Checked on this machine first with a tiny offscreen shell.

**VM rehearsal (laptop disk copy):** update PASS (omarchy-d31, omarchy-qml-unit-cache and the measurement package upgraded); the model booted, unlocked and showed the desktop; 723 of 725 uevents matched with their finish times; 523 shell trace lines. A first build lost the `trigger` mark because the monitor's output was not opened for appending; fixed in 0.2-12.1 (both marks present, monitor ready after one 2 ms poll).

**What the VM already hints at (VM disk and CPU, so only a direction):**
- Boot image: the slowest events are the disk partitions (sda1–sda6 each ~0.46 s from the kernel's event to udev's finish, all ending together at the settle). Block devices are probed by `blkid` (60-persistent-storage rules) and partitions wait for their disk's event; on the laptop the same may be most of the ~1 s.
- Shell: `FcInit` 0.92 s (fontconfig reading its configuration and caches), three plugin loads 0.18–0.48 s (`QtQuick.Shapes`, `QtQuick.Effects`, the fcitx5 input method), a 0.11 s Wayland round trip at connect. Also: the 53 shell `.js` files are not served by the unit cache (the library serves `.qml` only), so they are still compiled at every start; a candidate extension of Q1.

## F149 December 18 — 0.2-12 on the laptop: what the boot image's last second and the shell's start wait for

Boot `51678ead0b0a43d8a28688635ae4be43` ([timings AS](timings.md)); files `artifacts/desktop31/reports/{udev-trace,shell-trace,kernel,hyprland,timeline}-51678ead….txt`.

**Boot image (trigger 1.24 → settled 2.22 kernel time):** 1205 events. By 1.67 everything but two groups had finished: the second disk (`sdb`, the HDD: blkid 1.60 → 1.81, `sdb1` → 1.86) and **the whole USB tree**. The root hub's trigger event (`usb1`, sent 1.589) finished at 2.189, and every USB device below it (the USB keyboard, the webcam, the microphone, the ROG SICA mouse; 40 events) waited for it and finished 2.19–2.22. Cause: udev's `usb_id` reads the root hub's `product`/`manufacturer`/`serial`, and those sysfs attributes take the USB device lock (`usb_string_attr` → `usb_lock_device_interruptible`, drivers/usb/core/sysfs.c). The hub's thread holds the root hub's lock (`hub_event`, hub.c) while it enumerates newly connected ports one after the other: the keyboard 0.77–0.91, the webcam 1.16–1.34, the microphone 1.46–1.58, the mouse 1.75–~2.19. So the settle waited for USB enumeration of devices the boot image does not use. The USB keyboard itself was enumerated at 0.91; only its udev records waited.

**Shell (process 10.15 → reveal 12.75 kernel time, main thread profile every 50 ms):**
- **10.20 → 10.51, 0.31 s blocked in `poll`:** the first Wayland round trip (`wl_display_roundtrip` 307.6 ms). Hyprland was setting up the monitors after launching the shell, and its first commit on HDMI was a **full modeset**: `only max bpc changed, checking for a fastset` → `fastset requirement not met in avi infoframe`. The only difference is the AVI infoframe's IT-content flag: the console and the splash leave the connector's "content type" at the kernel default (No Data); aquamarine sets Graphics (`Output.hpp`: `contentType = DRM_MODE_CONTENT_TYPE_GRAPHICS`). The modeset is also the **HDMI blackout around the reveal** that was parked earlier: a full HDMI modeset makes the monitor resync.
- **10.60 → 10.71, 0.1 s in disk reads:** `dlopen libnvidia-eglcore.so.580.196.11` 110 ms. glvnd loads NVIDIA's EGL into the shell (A8 points only Hyprland itself at Mesa, and restores every vendor for the apps it starts, the shell included). Then 0.15 s waiting on other threads (EGL/GL set-up), `libEGL_mesa` 55 ms, `eglInitialize` 21 ms.
- **10.97 → 11.38:** CPU (the QML root; `root-completed` 11.09).
- **11.43 → 11.59, 0.15 s blocked in a futex with every thread idle:** Hyprland was compiling its shaders (`initShaders`, 0.147 s gap in its log ending 11.577).
- **11.59 → 12.75:** mostly CPU: the cover, the wallpaper's decode on other threads (60–130 ms of their CPU per 50 ms), the bar's widgets, the dock.
- Fonts are not a cost on the laptop (`FcInit` 12 ms; the VM's 0.92 s was its disk). The 53 `.js` documents are still compiled at start (not served by Q1).

## F150 December 18 — Desktop 31 0.2-13 built and VM-rehearsed

Four changes from F149 (details in IMPROVEMENTS.md):
- **B3, boot image:** `udevadm trigger --action=add --type=devices --subsystem-nomatch=usb --prioritized-subsystem=block,input --settle`. USB devices get no coldplug events in the boot image (their `input`/`hid` devices still do), and disks are sent first, as `systemd-udev-trigger.service` does.
  - First attempt (0.2-13): disks triggered in a separate run first, not waited for. The VM showed why that fails: the SCSI parents of the disks, queued after them, waited for the disk probes (udev keeps parent and child events in order), so the settle still ended with the disks (ata1's SCSI events 5.99 s, after `sda` 5.83 s). Also, without udev's `/dev/disk/by-uuid` link, `blkid -lt UUID=` in `resolve_device` probes every disk, the HDD included. Replaced by 0.2-13.1.
  - 0.2-13.1 in the VM: the disks' kernel events went out at 6.54 s, right after the ~320 subsystem events (trigger mark 6.31 s); settle at 6.80 s. The VM's emulated disk probes got slower while the other events ran (0.1–0.26 s each, vs ~0.05 s at the end of the trigger on 0.2-12's rehearsal; settle 0.49 s vs 0.31 s). On the laptop the HDD's probe is I/O-bound and the other events finished within 0.08 s of being sent, so the expected settle is ~1.67 s instead of 2.22 s; the laptop's udev trace decides. The VM has no USB devices, so the USB part is untested there.
- **D13, omarchy-splashd 0.1.2-1.4:** "content type" set to Graphics before the first modeset. Confirmed in 0.2-12's kernel log: at Hyprland's commit (10.187 s) i915's "expected" (current state) has `itc: No Data` and "found" (Hyprland's) `itc: IT Content`; every other AVI field matches. i915 prints the current state as "expected" (`intel_pipe_config_compare(current_config, pipe_config)`), and `drm_hdmi_avi_infoframe_content_type` sets `itc` for any content type other than No Data. The VM's GPU has no such property.
- **W3:** the warm-up reads Mesa's and NVIDIA's EGL libraries and glvnd's vendor files.
- **Q1b, omarchy-qml-unit-cache 0.3:** `.js`/`.mjs` compiled too (209 units, 50 scripts). Qt 6.12.1 asks the unit-cache hook for scripts through the same `finalizeBlob` → `findCachedCompilationUnit` path as for QML documents (`qqmltypeloader_p.h`).

**VM rehearsal (model disk, two rounds):** update PASS both times; model booted, unlocked, desktop with bar, dock and notifications; app search works (`AppSearch.js` from the cache); after 30 s `181 documents from pre-compiled units, 0 not pre-compiled, 0 changed since` (128 on 0.2-12); the shell's warnings are the same 8 kinds as on 0.2-12's rehearsal (bluez, plugin module paths, PipeWire in the VM, Wayland at shutdown). Logs: `artifacts/desktop31/reports/rehearsal-0.2-13/`.

## F151 December 18 — 0.2-13 on the laptop: three changes worked, three things hid them; 0.2-14

Boot `f491fe7ee16b44b692175ab84653863a` ([timings AT](timings.md)). The reveal came at 20.52 s from power-on (owner: 20.40), 0.38 s later than 0.2-12.

**What worked:**
- **B3:** init → udev settled 0.81 s (1.17 s on 0.2-12).
- **D13:** Hyprland's first HDMI commit (10.72 s) was a fastset: no `fastset requirement not met` after it. The one full HDMI modeset moved to the splash (3.28 s, during the password). The shell's first Wayland round trip took 200 ms (308 ms).
- **W3:** `dlopen libnvidia-eglcore` 9 ms (110 ms).
- **Q1b:** 179 documents served from the cache, 53 of them scripts. The shell put the dock on screen 2.16 s after it started (2.43 s).

**What hid them:**
1. **The HDD woke slowly.** The kernel runs the boot image only after every built-in async probe has finished (`kernel_init` → `async_synchronize_full`). libata probes its ports in the global async domain, and `ahci`/`libata` are built into Omarchy's kernel. On 4 of 9 Desktop 31 boots the HGST HDD answered IDENTIFY ~0.29 s late (1.13 s instead of 0.84 s) and its partition table came at 1.44 s (0.90 s), so `Run /init` came at ~1.53 s instead of ~1.03 s. This is the same drive and kernel on stock, so both sides of the comparison see it at random. Avoiding it needs a kernel change (libata port probes in their own async domain, which only the initramfs's own wait for the root device then waits for); recorded as a lead.
2. **The journal flush stalled once.** In the unlock unit, from `mounted` (8.48 s) to `done` (9.07 s), journald logged nothing between its own flush report (8.52 s) and the unlock's `journalctl --flush` request (9.07 s). It took 0.09–0.22 s on the other boots. greetd waited for it.
3. **A packaging bug of mine since 0.2-11.** omarchy-dev 1.6 shipped `omarchy-background-startup-copy` and `omarchy-shell-wait-startup` with mode 644. Its patch was a plain `diff -ruN`, which carries no file modes; GNU patch creates new files 644, and `improve-pkg.py` installed them with the mode it found.
   - The launcher's `find` therefore failed, and the shell logged `background plugin created (0 screen copies)` on every boot since 0.2-11 (2 copies through 0.2-10; 5 on the original). Each login decoded the full 2.3 MB JPEG. The VM's `startup-copy: exit 126` showed it.
   - `omarchy-shell-wait-startup && …` failed too, so the browser prewarm, drive automount and post-boot hooks never ran on 0.2-11 to 0.2-13. Those start only after the shell has finished, so the reveal times were not flattered by their absence.
   - On this boot the dock was on screen at 12.85 s, but the wallpaper decoded only at 13.17 s, and the reveal waits for it.

**0.2-14 (built, VM-rehearsed):**
- **omarchy-dev 1.7:** the same files as 1.6, with both helpers executable. `improve-pkg.py` now installs every `bin/` file 755, and `update-d31.sh` stops if any `omarchy-*` command in `/usr/bin` is not executable.
- **omarchy-d31 0.2-14 (U2):** the journal flush moves to `omarchy-d31-journal.service`, after the unlock unit and outside greetd's path.
- **VM rehearsal:**
  - update PASS;
  - the first model boot found the existing copy (`1 screen copies`);
  - drive automount, post-boot hooks and the browser prewarm started;
  - greetd started 0.1 s after the unlock unit, while the journal flush ran for another 1.25 s beside it (on 0.2-13 greetd would have waited for it);
  - 181 documents from the cache, and the same 8 shell warning kinds.

  Log: `artifacts/desktop31/reports/rehearsal-0.2-14/`.

## F152 December 18 — 0.2-14 on the laptop: 19.72 s, and what is left

Boot `818bc30aa1d443d8b6baa8e50afefcff` ([timings AU](timings.md)). Wallpaper, bar and dock appeared together at **19.72 s** from power-on by the log (owner's stopwatch 20.20 s).

- **The HDD woke on time**, so `Run /init` came at 1.06 s (1.53 s on 0.2-13, F151).
- **B3:** the boot image handed over at 1.94 s (2.31 s on 0.2-12, 2.45 s on 0.2-13). The password box was ready at 10.11 s from power-on, the earliest so far.
- **omarchy-dev 1.7:** the shell found its 2 screen copies again. The wallpaper decode finished at the same moment the dock was on screen, so neither waited.
- **U2:** greetd started 0.12 s after the unlock; the journal move ran beside it (0.15 s).
- **Shell:** start → reveal 2.36 s (2.60 s on 0.2-12). First Wayland round trip 206 ms, `libnvidia-eglcore` 7 ms, `libEGL_mesa` 41 ms.

Where the 19.72 s goes: firmware 6.71, loader 0.75, kernel to the boot image 1.06, boot image 0.88, main system → box 0.72, **box → unlocked 5.25** (typing plus key derivation), unlock → login 0.25, **login → shell 1.74**, **shell → reveal 2.36**.

The next measurements and changes are listed in the milestone under "Desktop 31 tasks on hold". The owner paused speed work on December 18 to polish what exists.

## F153 December 18 — How CSM got turned on (owner's question)

The owner is sure CSM was off under Windows 10 and found it on after Omarchy (F1: on December 3 it cost ~6 s and blurred the ASUS logo). What the machine shows:

1. **CSM was most likely still off when Omarchy was installed (August 31).** The installer printed the firmware's boot list into `/var/log/omarchy-install.log` ("installing bootloader"). The USB stick had been booted through its **UEFI** entry (`BootCurrent: 000F`, "UEFI: Philips USB Flash Drive"), and the list held only UEFI entries. AMI firmware normally lists legacy boot entries (`BBS(...)` paths) for bootable drives while CSM is on; there were none. The list also shows the systems before Omarchy: "Windows Boot Manager" and "Zorin OS", both no longer pointing at a disk.
2. **It was on by December 3 at 07:02:** firmware 12.26 s (11.60 s at 18:08), blurry 1024x768 logo. Turned off at ~21:30: 6.33 s ([timings](timings.md), F1).
3. **Nothing in Linux or Omarchy changed it.**
   - CSM lives in the firmware's `Setup` variable. Linux marks that variable immutable (`lsattr` shows `i`), so writing it takes a deliberate `chattr -i`.
   - Omarchy's code (dev checkout) only reads the Secure Boot state, manages boot entries (Limine, systemd-boot), and on NVIDIA N1X machines writes one GPU-memory variable. Nothing writes `Setup`.
   - No firmware updater ran: fwupd is not installed, and the BIOS is GL752VW.303 (2019-04-29). A BIOS update would have reset settings to defaults.
   - sbctl arrived with an Omarchy update on December 3 at 18:19, after the 07:02 boot that already had CSM on.
4. **So it was changed in the BIOS setup screen between August 31 and December 3.** The firmware keeps no change log, and this system's journal starts on December 14, so the day can't be recovered. On ASUS laptops this happens in one of two ways:
   - **By hand.** Common advice for booting a USB stick or another system on ASUS laptops is "disable Secure Boot Control, enable Launch CSM".
   - **By loading defaults (F9) or a settings reset,** if ASUS's default for Launch CSM is Enabled. The firmware keeps ASUS's defaults in `ASUSSetupDefault`; 39 bytes differ from the current settings. Which byte is CSM needs the BIOS image's menu map (IFR); not done yet.
5. **Why "off under Windows, on under Omarchy" fits without Omarchy doing it.** Secure Boot is now off with its keys cleared (`SecureBoot=0`, `SetupMode=1`). Windows 10 ran with Secure Boot on, and ASUS hides or greys out Launch CSM while Secure Boot is on ([ASUS FAQ 1039116](https://www.asus.com/jp/support/FAQ/1039116/)). Installing Omarchy needed Secure Boot off (its Limine was unsigned), and that is what made Launch CSM changeable at all.

**For other users:** a blurry, low-resolution boot logo and a firmware stage far over ~6–7 s (`systemd-analyze`) point to CSM being on. Turning it off cost nothing here. Upstream idea: [pr-candidates](pr-candidates.md) row F1b.

## F154 December 19 — Desktop 31 security review: tampering, Secure Boot and the TPM

The owner asked why Desktop 31 is weak against tampering ("before unlocking the password, everything should be read-only") and where Secure Boot and the TPM are. Fable 5.2's audit (all 22 pages) and Astra's cross-check were re-read. Full review and tasks: SECURITY.md.

1. **Fable reviewed Neon's proposal (December 13), not Desktop 31,** which came on December 16. Its findings that apply here:
   - S-04: a swapped encrypted volume;
   - S-06: verified systems that trust writable state;
   - S-08: old signed images.
   S-05 (system data outside the password) is handled by the private paths.
2. **Cause: our R02 audit (December 16) deferred verity, A/B and TPM** so Desktop 31 could be a complete, pacman-updated Omarchy. Astra's Desktops 1–30 had the verified read-only system but no Secure Boot.
3. **Omarchy's opt-in Secure Boot** signs systemd-boot and the kernel with the Omacom Foundation's key (`docs/secure-boot.md`). Desktop 31's design adds one signed boot file of its own (SEC2).
4. **Laptop:** `bootctl status`: Secure Boot disabled (setup), TPM2 support yes, measured UKI yes; kernel `TPM2` ACPI table, `tpm_crb` (Intel PTT); `/sys/kernel/security/lockdown`: none. NetworkManager already waits for the unlock (drop-in); sshd is removed by the conversion.
5. **A read-only mount alone doesn't stop an evil maid,** who edits the disk while the laptop is off. The target chain is Secure Boot → signed systemd-boot → one signed UKI with the verity root hash → lockdown → EROFS + dm-verity system → RAM writes until the unlock.
6. **The TPM as a witness, not a key.** A TOTP secret is sealed to PCR 4, 7 and 11 and shown as a 6-digit code on the splash (`tpm2-totp`). A fixed phrase is not enough: an evil maid can boot the genuine laptop once and read it. This covers Secure Boot being switched off in setup. TPM unlock stays rejected (owner, December 16).
7. **Tasks SEC1–SEC11 and tests T1–T10** are in SECURITY.md. The order starts with what needs no firmware change: SEC1, SEC2, SEC8, SEC4, in a VM with OVMF test keys and swtpm.

---

## Related Documents

- [Boot timings](timings.md) — Every measured boot, stage by stage: one table per test series, from the stock baseline to Desktop 31 0.2-14
- [Desktop 31 improvements](improvements.md) — Every Desktop 31 change in detail: what it does, why, the evidence, its files and where it could go upstream
- [PR and issue candidates](pr-candidates.md) — Every change that could go upstream (Omarchy, Hyprland, aquamarine, Quickshell, the kernel), with its evidence and state
- [Documentation index](index.md) — every document and the reading order
