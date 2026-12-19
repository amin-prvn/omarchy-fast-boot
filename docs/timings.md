---
title: Boot timings
category: reference
status: complete
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5, Astra 6.3]
created: 2026-12-03
updated: 2026-12-18
tags: [boot, measurements, timings]
related: [docs/investigation.md, docs/how-i-did-it.md]
depends_on: []
reading_time: 85 min
---

# Boot timings: the one canonical table

## Purpose

Every measured boot, stage by stage: one table per test series, from the stock baseline to Desktop 31 0.2-14.

## Table of Contents

<details><summary>All 49 sections</summary>

- [Columns (seconds)](#columns-seconds)
- [How to get a row](#how-to-get-a-row)
- [A. Stock baseline (stock shell.json, stock Folio file chooser) and the stock A/B tests](#a-stock-baseline-stock-shelljson-stock-folio-file-chooser-and-the-stock-ab-tests)
- [B. Session 1 (2026-12-03/04): owner's setup](#b-session-1-2026-12-0304-owners-setup)
- [C. 2026-12-04 daytime: all tests reverted, owner's setup](#c-2026-12-04-daytime-all-tests-reverted-owners-setup)
- [D. Option 4 test VM (2026-12-06; QEMU/KVM copy of this laptop's system on the SSD, not comparable with laptop rows)](#d-option-4-test-vm-2026-12-06-qemukvm-copy-of-this-laptops-system-on-the-ssd-not-comparable-with-laptop-rows)
- [E. Astra KVM password prompt only · 2026-12-13](#e-astra-kvm-password-prompt-only--2026-12-13)
- [F. Laptop after the December 13 dev update](#f-laptop-after-the-december-13-dev-update)
- [G. Astra Desktop 3 on the GL752VW · 2026-12-14](#g-astra-desktop-3-on-the-gl752vw--2026-12-14)
- [H. Desktop 4 with HDMI · 2026-12-14](#h-desktop-4-with-hdmi--2026-12-14)
- [I. Desktop 6 with HDMI · 2026-12-14](#i-desktop-6-with-hdmi--2026-12-14)
- [J. Desktop 7 with HDMI · 2026-12-14](#j-desktop-7-with-hdmi--2026-12-14)
- [K. Desktop 8 with HDMI · 2026-12-14](#k-desktop-8-with-hdmi--2026-12-14)
- [L. Desktop 9 with HDMI · 2026-12-14](#l-desktop-9-with-hdmi--2026-12-14)
- [M. Desktop 10 with HDMI · 2026-12-14](#m-desktop-10-with-hdmi--2026-12-14)
- [N. Desktop 11 with HDMI · 2026-12-14](#n-desktop-11-with-hdmi--2026-12-14)
- [O. Desktop 12 with HDMI · 2026-12-14](#o-desktop-12-with-hdmi--2026-12-14)
- [P. Desktop 12 delayed entry with HDMI · 2026-12-14](#p-desktop-12-delayed-entry-with-hdmi--2026-12-14)
- [Q. Desktop 13 with HDMI · 2026-12-14](#q-desktop-13-with-hdmi--2026-12-14)
- [R. Desktop 14 with HDMI · 2026-12-14](#r-desktop-14-with-hdmi--2026-12-14)
- [S. Desktop 15 with HDMI · 2026-12-14](#s-desktop-15-with-hdmi--2026-12-14)
- [T. Desktop 16 with HDMI · 2026-12-15](#t-desktop-16-with-hdmi--2026-12-15)
- [U · Desktop 17 · December 15](#u--desktop-17--december-15)
- [V · Desktop 18 · December 15](#v--desktop-18--december-15)
- [W · Desktop 19 · December 15](#w--desktop-19--december-15)
- [X · Desktop 20 · December 15](#x--desktop-20--december-15)
- [Y · Desktop 21 · December 15](#y--desktop-21--december-15)
- [Z · Desktop 22 · December 15](#z--desktop-22--december-15)
- [AA · Desktop 23 · December 15](#aa--desktop-23--december-15)
- [AB · Desktop 24 · December 15](#ab--desktop-24--december-15)
- [AC · Desktop 25 · December 15](#ac--desktop-25--december-15)
- [AD · Desktop 26 · December 15](#ad--desktop-26--december-15)
- [AE · Desktop 27 · December 15](#ae--desktop-27--december-15)
- [AF · Desktop 28 · December 15](#af--desktop-28--december-15)
- [AG · Desktop 29 · December 15](#ag--desktop-29--december-15)
- [AH · Desktop 30 · December 16](#ah--desktop-30--december-16)
- [AI · Desktop 31 (full Omarchy dev, no extra improvements) · December 17](#ai--desktop-31-full-omarchy-dev-no-extra-improvements--december-17)
- [AJ · Desktop 31 0.2 (our improvements) · December 17](#aj--desktop-31-02-our-improvements--december-17)
- [AK · Desktop 31 0.2-4 (splash and aquamarine connector fixes) · December 17](#ak--desktop-31-02-4-splash-and-aquamarine-connector-fixes--december-17)
- [AL · Desktop 31 0.2-5 (A21 + measurement logs) · December 17](#al--desktop-31-02-5-a21--measurement-logs--december-17)
- [AM · Desktop 31 0.2-6 (splash from the boot image, bar first, helpers after the shell) · December 18](#am--desktop-31-02-6-splash-from-the-boot-image-bar-first-helpers-after-the-shell--december-18)
- [AN · Desktop 31 0.2-7 (splash with systemd) · December 18](#an--desktop-31-02-7-splash-with-systemd--december-18)
- [AO · Desktop 31 0.2-8 (boot image without module loads, cover grace, thermald after the unlock) · December 18](#ao--desktop-31-02-8-boot-image-without-module-loads-cover-grace-thermald-after-the-unlock--december-18)
- [AP · Desktop 31 0.2-9 (laptop panel first, hand-over frame painted, thermald as stock) · December 18](#ap--desktop-31-02-9-laptop-panel-first-hand-over-frame-painted-thermald-as-stock--december-18)
- [AQ · Desktop 31 0.2-10 (shell pre-compiled, dock with the bar) · December 18](#aq--desktop-31-02-10-shell-pre-compiled-dock-with-the-bar--december-18)
- [AR · Desktop 31 0.2-11 (logo kept, DP-2 probed once, earlier splash, wallpaper/bar/dock together) · December 18](#ar--desktop-31-02-11-logo-kept-dp-2-probed-once-earlier-splash-wallpaperbardock-together--december-18)
- [AS · Desktop 31 0.2-12 (timing marks only) · December 18](#as--desktop-31-02-12-timing-marks-only--december-18)
- [AT · Desktop 31 0.2-13 · December 18](#at--desktop-31-02-13--december-18)
- [AU · Desktop 31 0.2-14 · December 18](#au--desktop-31-02-14--december-18)

</details>

---
Every cold boot of this project goes into **this table, with these columns,
in this metric**. No other doc keeps its own timing table: milestone.md,
investigation.md and pr-candidates.md quote rows from here. After every boot:
add its row here first, then update the other three docs in the same pass.

**Last updated** 2026-12-15 · [Desktop 29](#ag--desktop-29--december-15).

## Columns (seconds)

| Column | From → to | Source (marker) |
|---|---|---|
| `firmware` | power on → loader start | `systemd-analyze` "Startup finished … (firmware)" line in the journal (Limine's `LoaderTimeInitUSec`) |
| `loader` | loader start → kernel start | same line, "(loader)": Limine menu wait + reading the UKI |
| `kernel_to_prompt` | kernel start → password box visible | splash file `ready` (`/run/omarchy-splash`) |
| `typing` | password box → Enter | `ready` → `answering` (written as the splash hands the password to cryptsetup). Owner's time, **not boot time** |
| `unlock` | Enter → root mounted | `answering` → kernel "first mount of filesystem" (argon2id + dm setup + resume check + mount) |
| `root_to_greetd` | root mounted → greetd | → "Started Greeter daemon" |
| `greetd_to_hypr` | greetd → uwsm starts Hyprland | → "Starting: /usr/bin/start-hyprland" |
| `hypr_ready` | uwsm starts Hyprland → shell launched | → `omarchy-shell` "Launching config … shell.qml" (Hyprland up, display taken, autostart). Hyprland's own "ready" line is at the same moment (±0.01 s) |
| `shell_to_cover_gone` | shell launched → startup cover gone | → the cover's `startup-cover: gone` journal line (added by `prs/omarchy/measure-startup-cover-marker.patch`). The cover's fade (200 ms bar + 420 ms opacity) is **inside** this span; the desktop starts showing through at `startup-cover: reveal` |
| `total_excl_typing` | power on → cover gone, minus `typing` | the number to compare between boots |
| `total_incl_typing` | power on → cover gone | firmware + loader + cover gone; what the phone measures (the phone adds ~0–1 s of power-on before the firmware clock and reaction time) |

The phases are contiguous: `firmware + loader + kernel_to_prompt + typing +
unlock + root_to_greetd + greetd_to_hypr + hypr_ready + shell_to_cover_gone =
total_incl_typing`.

Retired metric, never used in a table again: owed's `shell background enabled`
line ("wallpaper"). It comes 1–3.6 s before the desktop is visible (F15).

### Cell marks

- `≤x`: cover gone read from the shell's `PeerClosedError` on the cover's
  socket. The shell logs it late when its main thread is busy, so it is only an
  upper bound, and a loose one before TEST 7: the 07:02 bound (≤44.2 s) is
  above the phone's 38.6 s, which includes typing. Don't compare shell → desktop
  across boots with it.
- `—`: no source. Splash files live in `/run` and are lost at reboot, so past
  boots have none unless they were read during that boot.
- `~x`: read from the docs of the time (splash-times at that boot), not
  re-derived from the journal.

## How to get a row

```
bash ~/hdd/loading\ time/scripts/boot-report.sh -v 0      # this boot, with details
bash ~/hdd/loading\ time/scripts/boot-report.sh -s -v 0   # + splash files via pkexec
bash ~/hdd/loading\ time/scripts/boot-report.sh -2 -1 0   # several boots, rows only
```

- Cover gone comes from the cover's journal marker when the patch is applied,
  else (current boot only) from its log file (`cover-exit.sh`), else the
  shell's late view (`≤`).
- `kernel_to_prompt` / `typing` / `unlock` need the splash files: either
  `-s` during that boot (one pkexec dialog), or install
  `scripts/omarchy-boot-marks.service` (measurement only, logs the splash file
  times to the journal after greetd starts; install and undo commands inside).
- `cover-exit.sh` and `splash-times.sh` take the kernel start time from the
  journal, not `/proc/uptime`: after the 01:20 hibernate, `/proc/uptime` was
  0.906 s off (the kernel adds sleep time from the RTC, 1 s resolution) and
  `cover-exit.sh` read 18.29 s instead of 19.19 s for the 00:01 boot.

## A. Stock baseline (stock `shell.json`, stock Folio file chooser) and the stock A/B tests

Switched on 2026-12-04 ~15:00 with `scripts/stock-config.sh on` (system:
`~/omarchy` 03326da51 + measurement lines, `omarchy-dev` 7f322c4). Right
after, the live `shell.json` differed from stock in one setting only: the
Elsewhen clock's list of 5 cities (the shell wrote it back). Not expected to
change boot time.

Boots 15:51, 15:54, 16:18 and 16:20 (2026-12-04) are left out: the shell failed to load
at each of them (gate-log patch, investigation.md F25). The baseline below was taken after
`scripts/preflight.sh` passed.

**Same for every row in this section:** the laptop panel (eDP-1) is rotated (transform 3)
at scale 1.25, set from the monitor panel at 12:23 and kept in
`~/.local/state/omarchy/monitors/settings`, which `stock-config.sh` does not touch. It is
the main suspect for `hypr_ready` being ~2.94 s here vs 1.72–1.83 s at 10:44 / 11:25
(investigation.md F32).

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 17:11 | **stock baseline 1** (`~/omarchy` 03326da51 + cover marker + gate logs v2, `omarchy-dev` 7f322c4; stock shell.json + Folio; NVIDIA in the image) | 6.51 | 5.02 | 7.81 | ~25.93 | ~2.10 | 2.75 | 1.26 | 2.93 | 4.07 | ~32.45 | 58.38 | marker |
| 2026-12-04 17:13 | **stock baseline 2** (same) | 6.52 | 4.66 | 8.15 | ~2.48 | ~2.10 | 3.09 | 1.26 | 2.91 | 4.14 | ~32.84 | 35.32 | marker |

**Stock baseline ≈ 32.6 s power → desktop, typing excluded** (unlock estimated at 2.1 s).

Inside shell_to_cover_gone (s after shell launch; both boots within 0.07 s):

| Step | 17:11 | 17:13 |
|---|---|---|
| portal answers (Qt apps wait for it, F9) | +0.85 | +0.86 |
| shell loaded ("Configuration Loaded") | +1.40 | +1.40 |
| plugin registry scans (desktopReady flips false/true 4×) | +1.38 → +2.84 | +1.39 → +2.86 |
| **wallpaper ready = last gate** (background service ready) | **+3.46** | **+3.53** |
| reveal sent → cover gone (fade) | +3.46 → +4.07 | +3.53 → +4.14 |

So on stock the reveal waits ~0.6 s for the wallpaper after the plugins are done,
and the scans hold it until +2.85. Owner's setup (13:34) took 7.66 s: Station +
reel + Strata cost ~3.5 s on top of stock.
Splash: started 4.93/5.28 → password box 7.81/8.15 (2.88 / 2.87 s).

### A2 test on stock (wallpaper decode at once; everything else as the baseline)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 17:23 | stock + **A2** | 6.53 | 4.65 | 8.15 | ~3.37 | ~2.10 | 3.25 | 1.29 | 2.95 | 3.35 | ~32.28 | 35.64 | marker |
| 2026-12-04 17:24 | stock + **A2** | 6.48 | 4.66 | 7.80 | ~2.59 | ~2.10 | 2.79 | 1.27 | 2.93 | 3.43 | ~31.46 | 34.05 | marker |

**A2 result (2 cold boots each): shell_to_cover_gone 4.07 / 4.14 → 3.35 / 3.43 s = −0.72 s.**
Wallpaper ready +3.46 / +3.53 → +2.74 / +2.83. Plugin scans unchanged (end +2.59 / +2.70),
so the wallpaper is now ready ~0.15 s after the last scan: the two gates are almost tied.
(Other phases moved by boot-to-boot noise only: root_to_greetd 2.75–3.25.)

Needed before claiming any gain for stock Omarchy (see milestone.md, rules).

### A1 + A2b test on stock (first plugin scan only + screen-sized wallpaper copies; A2 in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 17:52 | stock + A2 + **A1 + A2b** | 6.48 | 4.67 | 7.87 | ~2.62 | ~2.10 | 2.72 | 1.29 | 2.95 | 3.18 | ~31.25 | 33.87 | marker |
| 2026-12-04 17:53 | stock + A2 + **A1 + A2b** | 6.54 | 4.66 | 7.82 | ~6.62 | ~2.10 | 2.79 | 1.29 | 2.93 | 3.29 | ~31.42 | 38.04 | marker |

**A1 + A2b result (2 cold boots each): shell_to_cover_gone 3.35 / 3.43 → 3.18 / 3.29 s = −0.16 s.**
Smaller than the warm sim promised. Gates (after shell launch): desktop ready +1.51 / +1.54
(was the last scan, +2.59 / +2.70: A1 works), background plugin created +1.53 / +1.56 (copies
found), wallpaper decoded +2.56 / +2.67 (was +2.74 / +2.83). Both screens report "decoded" in
the same log tick, ~1.05 s after the plugin is created, while the main thread is busy starting
the idle service, polkit agent and the other plugins. So the decode itself is no longer the cost:
the wallpaper waits for the main thread. Next lever: A4 (desktop first) and B1 (QML cache).

### A2d + A4 + A5 test on stock (wallpaper decoded once; non-visible plugins and the dock after the reveal; no stray lock decode; A1, A2, A2b in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 18:27 | stock + A1 + A2 + A2b + **A2d + A4 + A5** | 6.54 | 4.66 | 8.15 | ~2.67 | ~2.10 | 3.87 | 1.31 | 2.94 | 2.82 | ~32.37 | 35.04 | marker |
| 2026-12-04 18:29 | stock + A1 + A2 + A2b + **A2d + A4 + A5** | 6.49 | 4.66 | 7.89 | ~3.75 | ~2.10 | 2.77 | 1.27 | 2.92 | 2.78 | ~30.88 | 34.64 | marker |

**Result: shell_to_cover_gone 3.18 / 3.29 → 2.82 / 2.78 s = −0.44 s.** Wallpaper decoded
+2.56 / +2.67 → +2.18 / +2.14; background plugin created +1.60 / +1.58 (unchanged), so the
wallpaper now follows its plugin by ~0.57 s (was ~1.05). Stock so far today:
4.07 / 4.14 → 2.82 / 2.78 s (−1.3 s). (root_to_greetd 3.87 on 18:27 is boot noise, before the shell.)
Side effect: the shell sees the cover close ~1.0 s after "gone" (was the same instant): its main
thread is busy ~0.4 s right after the reveal with the later plugin scans A1 moved there
(warm: cover exits +0.07 s, shell notices +0.73 s). Held-back plugins, the dock among them,
start then.

### A3 test on stock (qtengine: don't block on the portal; test plugin through QT_PLUGIN_PATH; all earlier fixes in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 18:47 | stock + A1–A5 + **A3 (qtengine)** | 6.49 | 4.68 | 7.87 | ~5.65 | ~2.10 | 2.73 | 1.25 | 2.91 | 2.34 | ~30.37 | 36.02 | marker |
| 2026-12-04 18:48 | stock + A1–A5 + **A3 (qtengine)** | 6.49 | 4.66 | 7.80 | ~3.86 | ~2.10 | 2.80 | 1.26 | 2.92 | 2.33 | ~30.36 | 34.22 | marker |

**Result: shell_to_cover_gone 2.82 / 2.78 → 2.34 / 2.33 s = −0.47 s.** Cover loaded +1.05 → +0.55 s,
shell loaded +1.39 → +0.95 / +0.96 s after launch, now before the portal is up (+1.13 / +0.94).
Gates: desktop true +1.13 (was +1.55), wallpaper decoded +1.71 (was +2.14–2.18).
Stock shell → desktop today: 4.07 / 4.14 → 2.34 / 2.33 s (−1.8 s). No qtengine warnings, no shell errors.
Two cold boots, after the rebase, with the cover marker applied.

### B1 test on stock (Quickshell PR #1049 build + `//@ pragma DiskCache`; A1–A5 + A3 in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 19:14 | stock + A1–A5 + A3 + **B1 (QML disk cache)** | 6.49 | 4.66 | 7.89 | ~2.88 | ~2.10 | 2.75 | 1.29 | 2.93 | 2.28 | ~30.39 | 33.27 | marker |
| 2026-12-04 19:16 | stock + A1–A5 + A3 + **B1 (QML disk cache)** | 6.50 | 4.65 | 7.88 | ~3.07 | ~2.10 | 2.79 | 1.28 | 2.94 | 2.28 | ~30.43 | 33.49 | marker |

**Result: shell_to_cover_gone 2.34 / 2.33 → 2.28 / 2.28 s = −0.06 s.** Shell loaded +0.97 / +0.96 →
+0.86 / +0.84 s after launch (−0.12 s), but the desktop gate only moved +1.13 → +1.09 and
wallpaper decoded +1.71 → +1.63–1.66, so most of the saved load time is lost waiting on
other startup work. Cover loaded unchanged (+0.56 / +0.57). Side effect: "shell saw it close"
after cover gone 0.94 / 0.97 → 0.45 / 0.47 s. Patched binary confirmed running; 0 .qmlc files
rewritten this boot (479 in cache), 0 cache errors, 29 "outside of the config folder" warnings.
Stock shell → desktop today: 4.07 / 4.14 → 2.28 / 2.28 s.

### A7 test on stock (NVIDIA out of the boot image, rebased #16848; A1–A5 + A3 + B1 in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 20:54 | stock + A1–A5 + A3 + B1 + **A7 (no NVIDIA in image)** | 7.65 | 2.49 | 6.05 | ~4.04 | ~2.10 | 3.49 | 1.31 | 2.93 | 2.45 | ~28.46 | 32.50 | marker |
| 2026-12-04 20:57 | stock + A1–A5 + A3 + B1 + **A7 (no NVIDIA in image)** | 6.47 | 2.48 | 6.28 | ~9.72 | ~2.10 | 3.50 | 1.30 | 2.96 | 2.41 | ~27.49 | 37.21 | marker |

**Result: total_excl_typing ~30.41 → ~27.49 s on the boot with the same firmware time (−2.9 s).**
loader 4.65 → 2.49 / 2.48 (−2.17); kernel_to_prompt 7.88 → 6.05 / 6.28 (−1.7; i915 3.71 → 1.86 / 2.11).
Cost after unlock: root_to_greetd 2.77 → 3.49 / 3.50 (+0.72). systemd-modules-load now loads
nvidia-uvm (and so nvidia.ko, ~86 MB, plus GSP firmware) from the root disk: +1.76 s, sysinit
waits on it (critical chain); local-fs also 0.37 s later (disk shared). shell_to_cover_gone
2.28 → 2.45 / 2.41 (+0.15, likely the same NVIDIA load still running). hypr_ready unchanged.
First boot's firmware 7.65 is firmware noise (6.47 next boot). Next: A7b, mask the nvidia-uvm
modules-load entry (udev's 60-nvidia.rules already loads it).

### A7b test on stock (nvidia-uvm modules-load entry masked; A1–A5 + A3 + B1 + A7 in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 21:03 | stock + A1–A5 + A3 + B1 + A7 + **A7b (nvidia-uvm masked)** | 6.52 | 2.49 | 6.64 | ~2.49 | ~2.10 | 3.09 | 1.24 | 2.97 | 2.28 | ~27.35 | 29.83 | marker |
| 2026-12-04 21:05 | stock + A1–A5 + A3 + B1 + A7 + **A7b (nvidia-uvm masked)** | 6.52 | 2.48 | 6.54 | ~2.46 | ~2.10 | 3.19 | 1.28 | 2.97 | 2.28 | ~27.38 | 29.84 | marker |

**Result: root_to_greetd 3.49 / 3.50 → 3.09 / 3.19 (−0.35 s), shell_to_cover_gone 2.45 / 2.41 →
2.28 / 2.28 (−0.15 s), so about −0.5 s from A7b.** The total moved only ~27.49 → ~27.36 because
kernel_to_prompt was 0.3–0.4 s slower in both boots. That is not A7b (the boot image is
unchanged, nothing installed): i915 was initialized at 2.44 / 2.43 s (kernel time) vs 1.86 / 2.11
in the A7 boots, with the same events in between; udev in the initramfs loads i915 at a random
point. New lead A14: load i915 early (MODULES) instead of waiting for udev. Critical chain now:
dev-mapper-root → journal-flush +0.64 → tmpfiles +0.39 → sysinit @2.09 s (modules-load gone).
NVIDIA still loads (udev): /dev/nvidia-uvm present, nvidia_uvm in lsmod.
Stock → today: power → desktop excl. typing ≈32.6 → ≈27.4 s (−5.2 s).

### A14 test on stock (i915 loaded from /init via MODULES; A1–A5 + A3 + B1 + A7 + A7b in)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 21:11 | stock + A1–A5 + A3 + B1 + A7 + A7b + **A14 (i915 early)** | 6.53 | 2.47 | 6.19 | ~2.53 | ~2.10 | 3.08 | 1.28 | 2.98 | 2.27 | ~26.90 | 29.43 | marker |
| 2026-12-04 21:12 | stock + A1–A5 + A3 + B1 + A7 + A7b + **A14 (i915 early)** | 6.54 | 2.47 | 4.54 | ~2.07 | ~2.10 | 3.04 | 1.28 | 1.92 | 2.33 | ~24.23 | 26.30 | marker |

**Result (kernel side, both boots alike): i915 initialized at 1.82 / 1.78 s (was 1.86–2.44, random),
fb0 2.05 / 2.00 (was 3.17–3.73; i915 → fb0 now 0.23 s instead of 1.3), console 2.97 / 2.96 (was
3.91–4.45), splash "starting" 2.94 / 2.93 (was 3.20–3.79).** So the splash starts 0.3–0.85 s sooner
and at a steady time. The password box (ready) then depends on sway + the splash's Quickshell:
starting → ready 3.25 (21:11) and **1.61** (21:12), vs 2.75–2.85 in every earlier boot. 21:12 was also
fast in Hyprland (took display → ready 1.34 vs 2.37 s), like the 10:44 / 11:25 boots: both
compositors set up all screens at start, so the screens (laptop panel rotated + scaled, HDMI-A-2
Lenovo) are the lead for both. 21:12's splash log has "Atomic commit failed: Device or resource
busy" on eDP-1 / HDMI-A-2 at +4.1–4.6 s after sway start (after the prompt was up). Keyboard and
touchpad now appear at 2.65 / 2.66–2.71 s (were ~2.2), still well before the prompt.
Needs more boots to put a number on A14's password-box gain.

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 21:21 | as above + `omarchy.splash.debug` (measurement) | 6.54 | 2.46 | 6.24 | ~3.33 | ~2.10 | 3.04 | 1.28 | 3.00 | 2.32 | ~26.97 | 30.30 | marker |

21:21 (debug log on, so not an A14 number): i915 1.79 but fb0 3.08 (i915 → fb0 1.29 s again; 0.23 in
both A14 boots), and that `modprobe i915` held up /init, so touchpad etc. came at 3.5–3.85 s. Splash
starting 4.06. sway's own timeline: DP-2 probe 0.54 s, first modeset of both screens 1.14 s,
Quickshell surface at +2.07, password box +2.18. Forced probe of DP-2 (nothing plugged in) takes
537 ms every time (3 runs, `scripts/probe-connectors.sh`); every other connector 1–72 ms.

### A14b test on stock (A14 + kernel option `i915.async_probe=1`; splash debug off)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 21:45 | stock + A1–A5 + A3 + B1 + A7 + A7b + A14 + **A14b (i915 async)** | 6.48 | 2.47 | 6.10 | ~2.48 | ~2.10 | 3.08 | 1.27 | 2.99 | 2.25 | ~26.73 | 29.22 | marker |
| 2026-12-04 21:46 | stock + A1–A5 + A3 + B1 + A7 + A7b + A14 + **A14b (i915 async)** | 6.49 | 2.46 | 5.99 | ~4.60 | ~2.10 | 3.00 | 1.28 | 2.96 | 2.29 | ~26.59 | 31.19 | marker |

**Result: both boots had DP-2's pin high (i915 → fb0 1.34 / 1.37 s), the slow case.** Password box
6.10 / 5.99 vs 6.05–6.64 (avg 6.38) in the 4 slow-case boots before A14 (−0.3 s) and 6.64 / 6.54 in
the A7b boots right before (−0.55 s); splash starting 3.68 / 3.67 (A14 alone, slow case: 4.06).
total_excl_typing ~27.36 (A7b) → **~26.66 s (−0.7 s)**. Stock → today ≈32.6 → ≈26.7 s (−5.9 s).
USB keyboard now at 1.80 (before fb0), but intel-lpss (touchpad bus) still only right after fb0
(3.17) and the touchpad at 3.50: every other module load still ends with the kernel's
`async_synchronize_full()`, which waits for i915's async probe too. Splash still starts ~0.5 s after
fb0 (it needs a connector reported connected, which comes with fbdev's first probe).

### A15b test (aquamarine: panel count without a forced probe; test build via LD_LIBRARY_PATH)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 21:57 | … + A14b + **A15b (aquamarine panel count)** | 6.49 | 2.47 | 5.98 | ~2.50 | ~2.10 | 3.21 | 1.26 | 2.34 | 2.29 | ~26.13 | 28.63 | marker |
| 2026-12-04 21:59 | … + A14b + **A15b (aquamarine panel count)** | 6.49 | 2.48 | 5.98 | ~2.30 | ~2.10 | 3.47 | 1.24 | 2.34 | 2.30 | ~26.40 | 28.70 | marker |

21:57: slow-DP-2 boot (i915 → fb0 1.29 s). Hyprland mapped the test library. Its log: `BOOT-TEST panel
count for /dev/dri/card1 took 0 ms`, `scanConnectors … took 641 ms`. Took display → ready 1.75 s
(hypr_ready 2.34) vs 2.96–3.00 in the 4 slow boots before: about −0.6 s.
21:59: slow-DP-2 again (i915 → fb0 1.29), panel count 0 ms, scanConnectors 640 ms, hypr_ready 2.34.
**Result: hypr_ready 2.96–3.00 → 2.34 / 2.34 (−0.63 s) on slow-DP-2 boots; total_excl_typing ~26.66 →
~26.27 s (root_to_greetd 3.21 / 3.47 varied).** Stock → today ≈32.6 → ≈26.3 s (−6.3 s).

### A6 test (splash stop reads the bar's value from a file; 0.02 s wait steps)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 22:45 | … + A15b + **A6 (splash stop)** | 6.49 | 2.47 | 5.99 | ~3.05 | ~2.10 | 2.70 | 1.59 | 2.50 | 2.19 | ~26.04 | 29.08 | marker |
| 2026-12-04 22:51 | … + A15b + **A6 (splash stop)** | 6.50 | 2.47 | 5.98 | ~3.18 | ~2.10 | 2.69 | 1.55 | 2.48 | 2.87 | ~26.63 | 29.82 | marker |

**Result: the stop itself 0.62 → 0.22 / 0.24 s (start → "stopping" 0.27 → 0.02 s; $run/progress used,
0.65), root_to_greetd 3.21 / 3.47 → 2.70 / 2.69, but greetd_to_hypr 1.24–1.28 → 1.59 / 1.55.**
Before A6 the system had finished starting ("Startup finished") 0.06 s after the stop; now the login
overlaps the last system units, and the user manager takes 0.41–0.45 s (was 0.22). The main one:
`linux-modules-cleanup.service` (kernel-modules-hook) 13.44 → 14.44, `pacman -Qo` on the other
kernel's module dir at every boot. Net ≈ −0.1 to −0.2 s on stop → Hyprland; total ~26.27 → ~26.3
(22:51's shell 2.87 is an outlier). Next: A16, run that cleanup on a timer after the desktop.

### A16 test (linux-modules-cleanup from a timer 60 s after startup; on top of A6)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 23:06 | … + A6 + **A16 (cleanup timer)** | 7.08 | 2.44 | 5.76 | ~3.88 | ~2.10 | 2.93 | 1.54 | 2.58 | 2.22 | ~26.65 | 30.52 | marker |
| 2026-12-04 23:09 | … + A6 + **A16 (cleanup timer)** | 6.47 | 2.46 | 5.99 | ~4.12 | ~2.10 | 2.64 | 1.62 | 2.59 | 2.24 | ~26.11 | 30.23 | marker |

**Result: no gain.** greetd_to_hypr 1.59 / 1.55 → 1.54 / 1.62; root → start-hyprland 4.29 / 4.24 →
4.47 / 4.26; total ~26.04 / 26.63 → ~26.65 (firmware 7.08, a +0.6 s firmware outlier) / ~26.11.
The cleanup ran from the timer at 74.0 / 74.2 s and took 0.32 / 0.10 s there (1.0 s during boot:
it was waiting on the busy disk, but it was not on the login's path). The user manager still takes
0.51 s: 0.43 s of that is before its first unit ("Starting User Manager" 15.095 → "Queued start
job" 15.525), i.e. its own startup, not the units. Login path, 23:09 boot: greetd 14.87 → session
opened 14.95 → user manager 15.10 → its first line 15.53 → done 15.64 → omarchy-session 15.89 →
start-hyprland 16.47 (0.58 s inside uwsm). Verdict: drop A16 (not a real improvement).

### A8 test (Hyprland uses Mesa's EGL only on hybrids, `default/hypr/hybrid-egl.lua`; on top of A6, A16 undone)

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 23:56 | … + A6 + **A8 (Mesa EGL for Hyprland)** | 6.53 | 2.47 | 5.95 | ~2.37 | ~2.10 | 3.37 | 1.25 | 2.31 | 2.19 | ~26.17 | 28.55 | marker |
| 2026-12-04 23:57 | … + A6 + **A8 (Mesa EGL for Hyprland)** | 6.52 | 2.48 | 5.94 | ~2.35 | ~2.10 | 2.66 | 1.62 | 2.30 | 2.25 | ~25.87 | 28.22 | marker |

**Result: hypr_ready −0.2 s** (A6 boots 2.50 / 2.48, A16 boots 2.58 / 2.59 → 2.31 / 2.30). Hyprland maps no
libEGL_nvidia and holds no nvidia fds. Total ~26.17 (root_to_greetd 3.37, a +0.7 s outlier) / ~25.87 s.
**Bug found:** apps also got the Mesa-only setting (the hand-back on `hyprland.start` never ran in the real
session, though it did in the nested tests), so NVIDIA EGL offload would not work from that session. Fixed in the
running session by hand (00:00), and the file rewritten (00:03): a mark file in Hyprland's runtime folder, hand-back on
`hyprland.start` or the first `monitor.added`, plus a temporary log (`$XDG_RUNTIME_DIR/omarchy-hybrid-egl.log`).
Needs 2 more cold boots to confirm the hand-back.

After the fix (00:03), 2 more cold boots:

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-05 00:05 | … + A6 + **A8 fixed (mark file)** | 6.47 | 2.47 | 6.00 | ~2.84 | ~2.10 | 2.90 | 1.52 | 2.31 | 2.25 | ~26.03 | 28.87 | marker |
| 2026-12-05 00:06 | … + A6 + **A8 fixed (mark file)** | 6.53 | 2.47 | 6.03 | ~3.72 | ~2.10 | 2.56 | 1.53 | 2.31 | 2.30 | ~25.84 | 29.56 | marker |
| 2026-12-05 11:24 | … + A6 + A8 with the NVIDIA-port check (F40); not an A/B boot, long typing | 6.49 | 2.46 | 5.99 | ~31.28 | ~2.10 | 2.62 | 1.57 | 2.29 | 2.24 | ~25.75 | 57.04 | marker |
| 2026-12-06 11:08 | P1 measurement boot: `drm.debug=0x06 log_buf_len=16M omarchy.splash.debug` (logging on, slower; not an A/B boot, F44) | 6.47 | 2.47 | 6.22 | ~4.51 | ~2.10 | 2.91 | 1.45 | 2.36 | 2.31 | ~26.31 | 30.82 | marker |
| 2026-12-06 11:28 | … + **A20 test (splash wlroots keeps max bpc)**; slow DP-2 (fb0 3.09) | 6.48 | 2.48 | 5.02 | ~5.69 | ~2.10 | 2.72 | 1.53 | 3.39 | 2.32 | ~26.05 | 31.73 | marker |
| 2026-12-06 11:30 | … + **A20 test**; fast DP-2 (fb0 2.04), not comparable for kernel_to_prompt | 6.49 | 2.48 | 3.33 | ~12.30 | ~2.10 | 2.83 | 1.54 | 2.85 | 2.31 | ~23.93 | 36.23 | marker |
| 2026-12-06 11:43 | A20 + drm.debug measurement boot (logging on, slower; not an A/B boot, F47) | 6.55 | 2.46 | 5.26 | ~34.54 | ~2.10 | 2.69 | 2.15 | 3.36 | 2.36 | ~26.94 | 61.48 | marker |
| 2026-12-06 12:51 | … + A6 + A8, A20 out, **A21 test (i915: max bpc change → fastset)**; slow DP-2 (fb0 3.11); long typing | 6.49 | 2.47 | 5.06 | ~62.33 | ~2.10 | 2.86 | 1.61 | 2.29 | 2.23 | ~25.10 | 87.43 | marker |
| 2026-12-06 12:53 | … + A6 + A8, A20 out, **A21 test**; slow DP-2 (fb0 3.09) | 6.50 | 2.47 | 5.05 | ~2.58 | ~2.10 | 2.60 | 1.65 | 2.34 | 2.25 | ~24.94 | 27.53 | marker |
| 2026-12-06 13:15 | A21 + drm.debug measurement boot (logging on, slower; not an A/B boot, F52) | 7.03 | 2.48 | 5.00 | ~2.88 | ~2.10 | 3.35 | 1.24 | 2.40 | 2.26 | ~25.86 | 28.74 | marker |
| 2026-12-06 13:38 | … + A6 + A8 + A21 + **A22 test (login starts beside the splash stop)**; slow DP-2 (fb0 3.07) | 6.46 | 2.48 | 5.00 | ~4.16 | ~2.10 | 2.42 | 1.52 | 2.35 | 2.30 | ~24.63 | 28.80 | marker |
| 2026-12-06 13:39 | … + A21 + **A22 test**; slow DP-2 (fb0 3.07) | 6.53 | 2.48 | 4.99 | ~2.43 | ~2.10 | 2.32 | 1.70 | 2.35 | 2.29 | ~24.75 | 27.18 | marker |
| 2026-12-06 13:56 | … + A22 + **A23 test (NTFS data disk on automount)**; slow DP-2 (fb0 3.09); owner: both screens went dark after the password | 6.53 | 2.47 | 5.06 | ~2.69 | ~2.10 | 2.33 | 1.65 | 2.36 | 2.28 | ~24.77 | 27.46 | marker |
| 2026-12-06 13:58 | … + A22 + **A23 test**; slow DP-2 (fb0 3.08); same dark screens | 6.47 | 2.48 | 5.03 | ~2.47 | ~2.10 | 2.32 | 1.70 | 2.35 | 2.27 | ~24.72 | 27.19 | marker |
| 2026-12-13 19:57 | Existing laptop, long password pause, excluded from comparison | 6.66 | 2.46 | 4.97 | ~160.52 | ~2.10 | 2.34 | 1.57 | 2.35 | 4.07 | ~26.52 | 187.03 | marker |

**Result (confirmed): hypr_ready 2.31 / 2.31 s, −0.2 s vs A6.** The hand-back now works: the log shows
"set Mesa only" then "restored on monitor" in the same second (00:06:45 → 00:06:46); Xwayland, the shell, foot
and the autostart scripts all have the full vendor list; Hyprland maps no libEGL_nvidia, and no process holds a
`/dev/nvidia*` file. The dGPU still reads runtime "active", because its `power/control` is "on" (runtime power
management is off for it; a separate item).

**A21 result (12:58, F51): kernel_to_prompt 5.06 / 5.05 s, −0.95 s vs the stock rows (5.99–6.03, same slow DP-2),
and hypr_ready stays 2.29 / 2.34 s (A20 alone had pushed it to 3.39).** Splash start → password box 1.44 / 1.54 s
(stock 2.37–2.40); Hyprland's "screen taken → ready" 1.53 / 1.55 s (stock 1.52–1.55). total_excl_typing
~25.10 / ~24.94 vs ~25.75–26.03. The owner saw no screen go dark on either boot. Not yet confirmed as a fastset in the
kernel's own log (one drm.debug boot next). **13:18: confirmed by the 13:15 drm.debug boot (F52): pipe A fastset in
both programs, no panel power-off.**

**A22 result (13:40, F54): root → start-hyprland 3.93 / 4.02 s vs 4.46 / 4.24 (A21 rows), −0.375 s on average;
total_excl_typing ~24.63 / ~24.75 vs ~25.10 / ~24.94 (−0.33 s).** The login never had to wait for the stop (5–6 ms, 0 polls).

**A23 result (14:02, F56): no gain** (~24.77 / ~24.72 vs ~24.63 / ~24.75 with A22 alone); systemd still stalls ~0.36 s without
the disk mount. Undone 14:02.

## B. Session 1 (2026-12-03/04): owner's setup

Every row below has the owner's customizations: third-party **Station** bar
(`yakumy.station`), **Strata** as the file-chooser portal, and **reel** on the
bar until 23:46. So none of these rows is a stock Omarchy number. "+ TEST n"
is cumulative. Test list and undo commands: investigation.md §7.

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-03 07:02 | baseline, CSM on | 12.26 | 4.70 | — | — | — | 2.66 | 1.26 | 1.70 | ≤9.13 | — | ≤44.16 | upper bound |
| 2026-12-03 18:08 | CSM on | 11.60 | 4.93 | — | — | — | 3.15 | 1.24 | 1.69 | ≤8.01 | — | ≤44.64 | upper bound |
| 2026-12-03 21:33 | CSM off | 6.33 | 4.92 | — | — | — | 2.59 | 1.25 | 2.92 | ≤7.88 | — | ≤38.97 | upper bound |
| 2026-12-03 21:47 | + TEST 1 (no NVIDIA in image) | 6.54 | 2.48 | — | — | — | 3.59 | 1.27 | 2.93 | ≤7.89 | — | ≤37.34 | upper bound |
| 2026-12-03 21:49 | + TEST 1 | 6.53 | 2.42 | — | — | — | 3.55 | 1.30 | 2.95 | ≤7.35 | — | ≤35.03 | upper bound |
| 2026-12-03 21:53 | + TEST 2 (nvidia-uvm masked) | 6.54 | 2.48 | ~5.63 | ~3.2 | ~2.1 | 3.13 | 1.38 | 2.97 | ≤8.29 | ≤32.56 | ≤35.76 | upper bound |
| 2026-12-03 22:14 | + TEST 3, 4 (Mesa EGL, prewarm later) | 6.49 | 2.48 | — | — | — | 3.06 | 1.31 | 2.73 | ≤7.28 | — | ≤34.50 | upper bound |
| 2026-12-03 22:18 | + TEST 5 (Hyprland debug logs) | 6.49 | 2.47 | — | — | — | 3.00 | 1.27 | 2.73 | ≤7.43 | — | ≤36.02 | upper bound |
| 2026-12-03 22:20 | + TEST 5 | 6.49 | 2.48 | — | — | — | 3.56 | 1.26 | 2.75 | ≤7.54 | — | ≤35.18 | upper bound |
| 2026-12-03 22:29 | HDMI unplugged | 6.50 | 2.47 | — | — | — | 3.56 | 1.27 | 2.68 | ≤6.09 | — | ≤33.28 | upper bound |
| 2026-12-03 22:35 | + TEST 6 (`video=DP-2:d`) | 6.77 | 2.47 | ~4.91 | — | — | 3.02 | 1.25 | 1.68 | ≤7.45 | — | ≤31.88 | upper bound |
| 2026-12-03 23:03 | + TEST 7 (qtengine dialogTheme off) | 6.52 | 2.47 | — | — | — | 3.02 | 1.30 | 1.68 | ≤6.09 | — | ≤30.57 | upper bound |
| 2026-12-03 23:18 | + TEST 8 (logs only) | 6.04 | 2.74 | — | — | — | 2.91 | 1.29 | 1.64 | ≤6.05 | — | ≤30.34 | upper bound |
| 2026-12-03 23:46 | reel off the bar; BIOS entered | (116.26) | 2.75 | — | — | — | 3.07 | 1.32 | 1.63 | ≤5.32 | — | — | upper bound |
| 2026-12-04 00:01 | + TEST 9, 10 (UEFI timeout 0, A2) | 5.71 | 2.46 | — | — | — | 3.05 | 1.31 | 1.68 | **3.67** | — | **27.37** | log file |

Left out: 18:23 (sat at the password box for minutes). 23:46's firmware
includes time in the BIOS setup, so its total is not comparable.
22:35: typing + unlock together = 4.33 s (root mounted 9.24). 00:01: the
splash files of this boot are still in `/run` until the next reboot
(`boot-report.sh -s -v 0` would fill its prompt / typing / unlock).

Phone readings (power → desktop, incl. typing; not a column, kept for
reference): 07:02 38.6 s · 23:03 ~31 s · 00:01 27 s.

### Derived numbers quoted in the other docs

- **TEST 7** (qtengine), 22:35 → 23:03: root → cover gone (`≤`) 13.41 → 12.09 s
  (−1.32 s); with owed's line, 9.78 → 8.43 s (−1.35 s). Both say ~−1.3 s, **on
  the owner's setup with Strata**. The gain on stock (Folio) is unknown.
- **00:01 boot**: root mounted 9.48 → cover gone 19.19 = 9.71 s.
- **Splash's delay to the password box**: cryptsetup was already waiting
  ("device-mapper: uevent") 1.47 s (21:53: 4.16 → 5.63) and 1.49 s (22:35:
  3.42 → 4.91) before the box showed.

---

## C. 2026-12-04 daytime: all tests reverted, owner's setup

Owner's setup = Station bar + reel on the bar + Strata file chooser. All
TESTs reverted (NVIDIA back in the image, `video=DP-2:d` gone, UEFI timeout
1, portal wait back, A2 not applied). Rows from `boot-report.sh`.

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 10:44 | reverted, old system (`~/omarchy` + `omarchy-dev` 28d0d07) | 6.61 | 4.68 | — | — | — | 2.78 | 1.34 | 1.83 | ≤7.86 | — | ≤121.79 | upper bound |
| 2026-12-04 11:25 | same | 6.60 | 4.68 | — | — | — | 2.60 | 1.40 | 1.72 | ≤6.64 | — | ≤43.77 | upper bound |
| 2026-12-04 13:34 | reverted, **updated** (`~/omarchy` + `omarchy-dev` a81b43d, UKI built 12:31) | 16.16 | 4.65 | 7.89 | ~32.99 | ~2.10 | 2.84 | 1.27 | 2.94 | 7.66 | ~45.51 | 78.50 | log file |

Notes:
- 13:34's firmware 16.16 s is not normal for this laptop (6.6 s in the two
  boots before it); probably time in the BIOS or a slow POST. Not comparable.
- **Typing and unlock are estimates (~) from now on.** The updated splash
  (a170818a2 and the `plymouth` rewrite) deletes its `answering` and
  `result` files after the unlock, so Enter has no timestamp. boot-row.py
  now takes Enter = root mounted − 2.1 s (the unlock measured in session 1).
  Phases after the root mount are exact. kernel_to_prompt (`ready` file) is
  still exact when the splash files are read (`-s`, or
  `omarchy-boot-marks.service`).
- **Enter → desktop on 13:34 = ~16.8 s**: ~2.1 unlock + 2.84 root → greetd
  + 1.27 greetd → Hyprland + 2.94 Hyprland + 7.66 shell → cover gone. The
  last phase is the biggest (see investigation.md F23).
- 13:34 detail (s after kernel start): splash started 5.01, password box
  7.89 (2.9 s for the splash to draw its box); root 42.98 → greetd 45.81 →
  start-hyprland 47.09 → Hyprland took the GPU 47.66 → ready 50.03 → shell
  launch 50.03 → portal 51.90 → shell loaded 52.58 → cover gone 57.69. So the
  shell was loaded 5.1 s before the cover went away.

## D. Option 4 test VM (2026-12-06; QEMU/KVM copy of this laptop's system on the SSD, not comparable with laptop rows)

VM: 4 vCPUs (host i7-6700HQ), 6 GiB, virtio disks, virtio-gpu 3D; the laptop's LUKS cost. Password typed by script
like the owner (2.7 s from the box to Enter). Normal rows: `scripts/boot-row.py`; option 4 rows:
`experiments/opt4/opt4-row.py` (box = lock screen taking input, `secure=true`). Raw runs: `~/vm/runs/`. Rows 15:53–16:36 are void
(laptop on battery, CPU clamped to 800 MHz; `~/vm/runs/void-battery/`). Below: on AC, alternating normal / option 4.

Normal Omarchy in the VM:

| boot | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ac-base 17:19 | 1.92 | 6.85 | 2.51 | ~2.69 | ~2.10 | 2.04 | 1.58 | 2.26 | 2.93 | ~22.20 | 24.88 |
| ac-base 17:20 | 1.92 | 6.89 | 2.54 | ~2.80 | ~2.10 | 2.14 | 1.52 | 2.71 | 3.21 | ~23.03 | 25.83 |
| ac-base 17:22 | 1.91 | 6.95 | 2.54 | ~2.60 | ~2.10 | 2.04 | 1.53 | 2.21 | 3.04 | ~22.32 | 24.92 |

Option 4, first design (lock screen in the desktop asks for the password; image sha512 verity, built 17:18):

| boot | firmware | loader | kernel_to_lock | typing | unlock | to_desktop | total_excl_typing | total_incl_typing | cover_gone |
|---|---|---|---|---|---|---|---|---|---|
| ac-opt4 17:20 | 1.95 | 4.25 | 13.33 | 2.48 | 4.03 | 0.02 | 23.56 | 26.04 | 12.26 |
| ac-opt4 17:21 | 1.93 | 4.36 | 13.55 | 2.58 | 4.80 | 0.02 | 24.67 | 27.25 | 12.27 |
| ac-opt4 17:22 | 1.92 | 4.40 | 13.32 | 2.49 | 3.97 | 0.02 | 23.64 | 26.13 | 12.11 |

Result: option 4 as first built is **+1.3 s slower** (26.5 vs 25.2 s incl. typing). The loader is 2.6 s faster (63 MB
boot image vs 174 MB), but the password box comes only after the whole desktop (13.3 s after kernel start vs 2.5 s),
so typing overlaps no work, and the unlock inside the running system takes 4.0 s (9.3 s CPU) vs 2.1 s in the
initramfs. Machine work without typing/unlock: 12.1 s vs ~11.25 s (verity). Next: box early, boot continues behind it
(investigation.md F59).

Option 4, design 2 "early box" (17:52–17:55; the splash's box takes the password at ~2.5 s, the boot goes on behind
it on the verified image, Hyprland starts once the password is typed, the unlock runs beside it), alternating with
normal boots:

| boot | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ac-base2 17:53 | 1.93 | 6.86 | 2.53 | ~2.55 | ~2.10 | 2.00 | 1.53 | 2.18 | 3.01 | ~22.13 | 24.69 |
| ac-base2 17:54 | 1.92 | 6.86 | 2.50 | ~2.49 | ~2.10 | 1.90 | 1.52 | 2.16 | 3.03 | ~21.99 | 24.48 |
| ac-base2 17:55 | 1.92 | 6.95 | 2.54 | ~2.54 | ~2.10 | 2.52 | 1.51 | 2.16 | 3.01 | ~22.72 | 25.26 |

| boot | firmware | loader | kernel_to_box | typing | unlock (beside Hyprland) | home → desktop | total_excl_typing | total_incl_typing | cover_gone |
|---|---|---|---|---|---|---|---|---|---|
| ac-opt4b 17:53 | 1.94 | 5.61 | 2.52 | 2.16 | 4.40 | 2.80 | 17.26 | 19.42 | 11.88 |
| ac-opt4b 17:54 | 1.92 | 5.67 | 2.49 | 2.14 | 4.47 | 3.88 | 18.43 | 20.57 | 12.97 |
| ac-opt4b 17:55 | 1.93 | 5.60 | 2.51 | 2.14 | 4.40 | 2.86 | 17.29 | 19.43 | 11.91 |

Result: **design 2 is −4.6 s** (24.81 → 19.81 s measured; with both typings set to the owner's 2.7 s: ~25.0 → ~20.4 s).
Of that, ~1.3 s is the loader (the normal entry's Limine `path: …#hash` makes Limine hash the 174 MB UKI; the test
entries have no hash) and ~3.3 s is option 4 itself: Enter → desktop 10.8 s → 7.6 s. Typing: the normal row measures
box → the splash's `answering` (0.38 s later than the key; the script's real typing is ~2.15 s).

Option 4, variants a and b (20:11–20:17, experiments/opt4/v3, same verified image; 4 modes alternating, 3 rounds, on AC). **a:** no
splash; the desktop's own Hyprland draws the splash's box (a session lock with the same drawing) as its first window,
the shell loads behind it. **b:** the splash's box at ~2.5 s; when the session is ready the splash hands what was typed
so far to the same box in the desktop's Hyprland (keys typed in between are lost: the script stops typing at the
handover and goes on 0.3 s after the desktop's box is up, as a user who notices would).

| boot | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing |
|---|---|---|---|---|---|---|---|---|---|---|---|
| v3-base 20:12 | 1.91 | 6.84 | 2.46 | ~2.46 | ~2.10 | 1.99 | 2.16 | 2.07 | 2.76 | ~22.30 | 24.76 |
| v3-base 20:14 | 1.86 | 6.79 | 2.45 | ~2.43 | ~2.10 | 2.01 | 1.44 | 2.14 | 3.53 | ~22.32 | 24.76 |
| v3-base 20:16 | 1.91 | 6.62 | 2.42 | ~2.44 | ~2.10 | 1.92 | 1.48 | 2.06 | 2.78 | ~21.29 | 23.73 |

| boot | firmware | loader | kernel_to_box | typing | unlock | to_desktop | total_excl_typing | total_incl_typing | cover_gone | handover | box_up |
|---|---|---|---|---|---|---|---|---|---|---|---|
| v3-opt4b (design 2) 20:12 | 1.93 | 5.56 | 2.50 | 2.15 | 4.27 | 2.90 | 17.16 | 19.31 | 11.82 | — | — |
| v3-opt4b (design 2) 20:14 | 1.90 | 5.36 | 2.44 | 2.14 | 4.13 | 2.76 | 16.58 | 18.72 | 11.46 | — | — |
| v3-opt4b (design 2) 20:16 | 1.88 | 5.25 | 2.46 | 2.14 | 4.13 | 3.26 | 16.97 | 19.11 | 11.98 | — | — |
| v3-va 20:13 | 1.90 | 5.47 | 9.01 | 2.30 | 5.86 | 0.02 | 22.26 | 24.56 | 11.88 | — | 9.01 |
| v3-va 20:15 | 1.89 | 4.70 | 8.91 | 2.46 | 5.66 | 0.02 | 21.17 | 23.63 | 11.50 | — | 8.91 |
| v3-va 20:17 | 1.90 | 4.93 | 8.69 | 2.26 | 6.06 | 0.02 | 21.60 | 23.87 | 11.90 | — | 8.69 |
| v3-vb 20:13 | 1.89 | 5.57 | 2.48 | 7.34* | 6.82 | 0.02 | (16.79) | 24.13 | 12.09 | 4.86 | 9.10 |
| v3-vb 20:15 | 1.91 | 5.57 | 2.48 | 6.98* | 6.21 | 0.03 | (16.20) | 23.18 | 11.89 | 4.84 | 8.91 |
| v3-vb 20:17 | 1.90 | 5.52 | 2.45 | 7.01* | 6.00 | 0.05 | (15.92) | 22.93 | 11.99 | 4.78 | 8.86 |

\* b's typing includes waiting for the desktop's box: the handover came after all 7 letters (4.8 s), the box took
keys again only at ~8.9 s (gap ~4.1 s), so total_excl_typing is not comparable there; use total_incl_typing.
kernel_to_box, handover, box_up, cover_gone: s after kernel start. unlock = password handed over → home mounted.

Result (power on → desktop incl. typing, avg of 3): normal **24.42**, design 2 **19.05**, a **24.02**, b **23.41**.
Design 2 stays best by ~5 s. a: the box comes at 8.9 s instead of 2.5 s; the desktop is loaded by Enter (cover gone
~0.6 s after it), so nothing is left to overlap the unlock, which takes ~5.9 s in the running system (2.1 s in the
boot image; 2.8–2.9 s on an idle desktop, measured 20:19). b: the gap (~4.1 s, Hyprland's own start + the box) lands
in the typing, and the unlock is again alone after Enter. Loader: a's 131 MB image (no splash) 5.0 s, b's 169 MB 5.55 s.

Design 2 experiments, after Enter (experiments/opt4/v4, one boot image `opt4v2x.efi`, experiment chosen by the entry's command line;
alternating, on AC). Columns as design 2's row above (kernel_to_box … cover_gone).

Set 1 (21:07–21:13; first design 2 row void: firmware stuck 59 s at the VM's start):

| boot | firmware | loader | kernel_to_box | typing | unlock | home → desktop | total_excl_typing | total_incl_typing | cover_gone |
|---|---|---|---|---|---|---|---|---|---|
| v4-opt4b 21:08 | (59.28) | 5.17 | 2.32 | 3.12 | 4.27 | 2.65 | void | void | 12.37 |
| v4-opt4b 21:10 | 1.91 | 5.59 | 2.43 | 2.14 | 4.12 | 2.77 | 16.82 | 18.97 | 11.46 |
| v4-opt4b 21:11 | 1.86 | 5.57 | 2.46 | 2.13 | 4.14 | 3.23 | 17.25 | 19.39 | 11.96 |
| v4-d2p (prefetch) 21:08 | 1.88 | 5.38 | 2.47 | 2.13 | 4.78 | 0.85 | 15.36 | 17.49 | 10.22 |
| v4-d2p (prefetch) 21:10 | 1.88 | 5.65 | 2.45 | 2.15 | 4.82 | 1.16 | 15.97 | 18.12 | 10.59 |
| v4-d2p (prefetch) 21:12 | 1.90 | 5.57 | 2.42 | 2.14 | 4.69 | 1.11 | 15.70 | 17.84 | 10.37 |
| v4-d2n (no browser prewarm) 21:09 | 1.88 | 5.52 | 2.43 | 2.13 | 4.09 | 2.59 | 16.51 | 18.65 | 11.24 |
| v4-d2n (no browser prewarm) 21:10 | 1.88 | 5.50 | 2.44 | 2.14 | 4.14 | 2.77 | 16.74 | 18.88 | 11.50 |
| v4-d2n (no browser prewarm) 21:12 | 1.89 | 5.55 | 2.52 | 2.14 | 3.73 | 4.47 | 18.16 | 20.30 | 12.86 |
| v4-d2pn (both) 21:09 | 1.89 | 6.28 | 2.46 | 2.14 | 4.68 | 1.02 | 16.33 | 18.48 | 10.31 |
| v4-d2pn (both) 21:11 | 1.90 | 5.39 | 2.44 | 2.14 | 4.87 | 0.92 | 15.51 | 17.65 | 10.36 |
| v4-d2pn (both) 21:13 | 1.90 | 5.37 | 2.43 | 2.14 | 4.71 | 1.22 | 15.62 | 17.77 | 10.50 |

Set 2 (21:18–21:21):

| boot | firmware | loader | kernel_to_box | typing | unlock | home → desktop | total_excl_typing | total_incl_typing | cover_gone |
|---|---|---|---|---|---|---|---|---|---|
| v5-opt4b 21:18 | 1.90 | 5.40 | 2.55 | 2.14 | 4.15 | 2.71 | 16.70 | 18.84 | 11.55 |
| v5-opt4b 21:19 | 1.91 | 5.39 | 2.42 | 2.15 | 4.32 | 3.44 | 17.48 | 19.63 | 12.33 |
| v5-opt4b 21:20 | 1.89 | 5.38 | 2.42 | 2.15 | 4.15 | 2.79 | 16.62 | 18.76 | 11.50 |
| v5-d2p (prefetch) 21:18 | 1.90 | 5.12 | 2.47 | 2.15 | 4.30 | 1.60 | 15.39 | 17.54 | 10.53 |
| v5-d2p (prefetch) 21:19 | 1.88 | 5.37 | 2.44 | 2.14 | 4.63 | 1.35 | 15.66 | 17.80 | 10.55 |
| v5-d2p (prefetch) 21:21 | 1.89 | 5.45 | 2.47 | 2.15 | 4.68 | 1.30 | 15.79 | 17.93 | 10.59 |
| v5-d2pu (prefetch + unlock Nice=-15) 21:18 | 1.91 | 5.26 | 2.38 | 2.15 | 4.63 | 1.14 | 15.32 | 17.48 | 10.30 |
| v5-d2pu (prefetch + unlock Nice=-15) 21:20 | 1.89 | 5.72 | 2.48 | 2.14 | 4.91 | 0.92 | 15.93 | 18.07 | 10.46 |
| v5-d2pu (prefetch + unlock Nice=-15) 21:21 | 1.89 | 5.43 | 2.45 | 2.15 | 6.29 | 1.63 | 17.69 | 19.84 | 12.52 |

Result (avg, power on → desktop incl. typing): design 2 19.18 / 19.08; **+ prefetch 17.82 / 17.76 (−1.36 / −1.32 s,
both sets)**; no browser prewarm 19.28 (no gain); both 17.97 (= prefetch); prefetch + unlock priority 18.46 (no gain,
unlock not faster). Design 2 + prefetch: desktop (cover gone) at ~10.5 s after kernel start instead of ~11.8 s.

S1 (experiments/opt4/v5, 22:29–22:32; same boot image, entry chosen by `opt4.x`): **gate** = the login and uwsm no longer wait
for Enter, only Hyprland's start does (user unit `opt4-gate`); **gentle** = the prefetch with one reader at idle CPU
priority. Alternating, on AC. Columns as above (`kernel_to_lock` = kernel_to_box, `to_desktop` = home → desktop).

| boot | firmware | loader | kernel_to_box | typing | unlock | to_desktop | total_excl_typing | total_incl_typing | cover_gone |
|---|---|---|---|---|---|---|---|---|---|
| s1-d2p (prefetch) 22:29 | 1.92 | 5.61 | 2.59 | 2.14 | 5.13 | 1.24 | 16.49 | 18.63 | 11.10 |
| s1-d2p (prefetch) 22:30 | 1.95 | 5.62 | 2.54 | 2.16 | 5.00 | 1.69 | 16.80 | 18.97 | 11.40 |
| s1-d2p (prefetch) 22:31 | 2.02 | 5.56 | 2.49 | 2.14 | 4.91 | 1.44 | 16.42 | 18.56 | 10.97 |
| s1-s1g (prefetch + gate) 22:29 | 1.93 | 5.58 | 2.54 | 2.13 | 4.78 | 1.65 | 16.49 | 18.61 | 11.10 |
| s1-s1g (prefetch + gate) 22:30 | 1.90 | 5.43 | 2.53 | 2.13 | 5.08 | 1.33 | 16.27 | 18.40 | 11.06 |
| s1-s1g (prefetch + gate) 22:32 | 1.90 | 5.32 | 2.50 | 2.13 | 4.79 | 1.26 | 15.76 | 17.89 | 10.68 |
| s1-s1gg (gentle + gate) 22:29 | 1.95 | 5.54 | 2.57 | 2.15 | 4.85 | 1.78 | 16.69 | 18.83 | 11.35 |
| s1-s1gg (gentle + gate) 22:31 | 1.93 | 5.45 | 2.49 | 2.13 | 5.02 | 1.34 | 16.22 | 18.35 | 10.97 |
| s1-s1gg (gentle + gate) 22:32 | 1.89 | 5.37 | 2.51 | 2.13 | 5.34 | 1.49 | 16.60 | 18.73 | 11.47 |

Result (avg power on → desktop incl. typing): prefetch 18.72, + gate 18.30, gentle + gate 18.64; cover gone 11.16 /
10.95 / 11.26. **No real gain** (within noise): the gate held Hyprland only 16–27 ms each time, because the system
boot reaches the user manager at 5.5–6.0 s, after Enter (4.6–4.7). The gentle prefetch did not bring the system boot
earlier and ended later (6.6–7.1 s). This set is ~0.5–0.9 s slower than the 21:xx set for all three (the host's
load); compare within the set only.

Unlock under load on the laptop (22:33–22:36; F63): cryptsetup 2.8.9 `open --test-passphrase` on a LUKS2 test file in
RAM with the laptop's settings (argon2id, 1 GiB, 4 threads, 7 passes), dummy password, desktop running (load ~2.3);
load = busy CPU threads; 3 rounds, alternating.

| load beside the unlock | round 1 | round 2 | round 3 | avg |
|---|---|---|---|---|
| none | 2.77 | 2.75 | 2.76 | **2.76** |
| 2 threads | 3.57 | 3.68 | 3.75 | 3.67 |
| 4 threads | 4.25 | 4.39 | 4.43 | **4.36** |
| 6 threads | 5.78 | 5.78 | 6.18 | 5.91 |
| 4 threads + memory copy | 5.82 | 5.82 | 6.27 | 5.97 |
| 4 threads (second run) | 4.27 | 4.42 | 4.53 | 4.41 |
| 4 threads at nice 19 | 4.43 | 4.54 | 4.38 | 4.45 |

## E. Astra KVM password prompt only · 2026-12-13

Owner run of prompt.py, alternating order. Seconds from QEMU process launch to the splash READY serial signal. Each column represents one boot per pair. The last column subtracts the displayed, rounded values.

| Pair | First | Original Astra (s) | Session 3f284359 (s) | Session minus original (ms) |
|---|---|---:|---:|---:|
| 1 | Original | 3.445 | 3.467 | +22 |
| 2 | Session | 3.389 | 3.411 | +22 |
| 3 | Original | 3.396 | 3.430 | +34 |
| 4 | Session | 3.425 | 3.461 | +36 |

Launcher-reported medians were 3.411 s and 3.445 s. Median of within-pair differences was +28 ms. The two statistics use different ordering. The launcher computes from unrounded samples. Each VM stopped intentionally at READY. No firmware, Limine, typing, unlock, session startup or desktop time is included. See F64.

## F. Laptop after the December 13 dev update

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-13 23:59 | 02e76235, Astra port, 7.3.6-17-omarchy, two displays | 6.47 | 2.00 | 5.68 | ~2.64 | ~2.10 | 2.64 | 0.75 | 4.43 | 4.81 | ~28.87 | 31.50 | shell animation |
| 2026-12-14 00:25 | Same build, repeat | 6.47 | 1.99 | 5.76 | ~2.33 | ~2.10 | 2.35 | 0.81 | 2.33 | 3.07 | ~24.88 | 27.21 | shell animation |

Phone measurement about 34 s on the first boot. No progress bar, logo, black interval, logo again and wait. Boot ID def3ca5ef08d40158eb8d52429be8ab2. Root mount to animation end 12.62 s. See F65. Enter time is estimated. The first boot after the update needs a repeat with the same displays.

Repeat measured about 27 s by phone to wallpaper. Owner estimates dark from 21 to 25 s. Root mount to animation end 8.56 s. See F66.

December 14 00:40, same kernel, no DRM debug. Firmware 6.48 s, loader 0.98 s, prompt 5.46 s after kernel start, typing ~5.48 s, unlock ~2.10 s. Root to greetd 2.36 s, greetd to Hyprland 0.79 s, Hyprland to shell launch 2.34 s, shell launch to animation end 3.01 s. Total 29.02 s, ~23.54 s excluding typing. No phone endpoint. The shorter loader interval accounts for about one second of the difference from 00:25.

December 14 00:59, cyan desktop stripe test, boot b1d97b87c35e44a38569b5e4c6303847. Firmware 6.48 s, loader 1.99 s, prompt 5.67 s, typing ~3.24 s, unlock ~2.10 s. Root to greetd 2.34 s, greetd to Hyprland 0.77 s, Hyprland to shell launch 2.36 s, shell launch to reveal end 3.04 s. Total ~24.75 s excluding typing, 27.99 s including. Owner phone estimate about 26 s to wallpaper. See F69.

December 14 08:54, i915 probe diagnostic. Firmware 6.48 s, loader 1.99 s, kernel to prompt 5.68 s, typing ~2.09 s, unlock ~2.10 s, root to greetd 3.00 s, greetd to Hyprland 0.76 s, Hyprland to shell 2.33 s, shell to reveal end 3.09 s. Total ~25.42 s excluding typing, 27.51 s including. See F70. No display takeover marker.

December 14 08:54 follow-up · Same-boot allocator check confirmed [fbcon] on both outputs. Sampled interval about 5.21 s eDP and 5.32 s HDMI, with roughly 0.1 s sampling resolution. This interval overlaps startup work and cannot be counted as time saved. See F71.

December 14 09:05 · Failed caller trace diagnostic, 32.81 s including typing, ~29.37 s excluding, root to greetd 7.09 s. Exclude from benchmarks due to probe overhead. See F72.

December 14 09:19 · F73 display trace. Firmware 6.48 s, loader 1.94 s, prompt 5.69 s, typing ~1.96 s, unlock ~2.10 s. Root to greetd 2.38 s, greetd to Hyprland 0.87 s, Hyprland to shell launch 2.33 s, shell launch to animation end 3.02 s. Total ~24.81 s excluding typing, 26.78 s including. The 4.59 s from console commit to stripe callbacks overlaps desktop startup.

December 14 09:37 · F74 delayed password control. Prompt 13.62 s from power, ~12.73 s including deliberate wait at prompt, 37.00 s total, ~24.27 s excluding prompt dwell. Root to animation end 8.55 s vs F73 8.60 s. No speed gain attributed to the wait.

December 14 09:54 · F78 delayed pipe trace. Prompt 14.14 s from power, ~12.29 s prompt dwell, 37.18 s total, ~24.88 s excluding dwell. Root to reveal end 8.65 s. HDMI pipe disable to enable 16.990 ms. Visible interruption duration unknown.

December 14 10:15 · F80 one-boot desktop reader, b224a8e6451e47658405336f4cb2ebb4.

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 10:15 | desktop warm | 6.49 | 1.99 | 5.77 | ~2.49 | ~2.10 | 2.47 | 0.79 | 2.21 | 3.15 | ~24.97 | 27.46 | shell animation |

Root to reveal 8.62 s vs 8.60 s at 09:19 and 8.56 s at 00:25. No phone measurement supplied. Reader removed.

December 14 15:41 · F93 original installation after partition change. Single observation.

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 15:41 | original | 6.54 | 1.99 | 5.36 | ~3.87 | ~2.10 | 2.36 | 0.74 | 2.24 | 2.50 | ~23.82 | 27.69 | shell animation |

## G. Astra Desktop 3 on the GL752VW · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 3 | — | — | 2.50 | — | — | n/a | n/a | — | — | — | — | reveal done, untimed |

The laptop log records uptime in seconds. The prompt marker precedes public service submission and cryptsetup. Unlock completed at 7.52, home verification at 7.58 and Hyprland launch preparation at 7.80. The 5.02 s interval includes typing and unlocking. Only eDP-1 was reported. No stopwatch reading.

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 3 HDMI connected | — | — | 3.48 | ~3 | — | n/a | n/a | — | — | — | ~24–25 | owner saw bar |

Owner stopwatch from power button. Prompt ~11 s, Enter ~14 s, black ~19 s, dim ~20 s, terminal ~22–23 s, brief wordmark then terminal and bar. Bar visibility is a proxy. Kernel uptime markers were prompt 3.48, unlocked 8.26, home 8.32 and Hyprland launch preparation 8.53. Aligning the prompt with the stopwatch gives roughly 16 s at launch preparation and 8–9 s remaining to the bar.

## H. Desktop 4 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 4 | — | — | 3.47 | — | — | n/a | n/a | — | 3.36 | — | ~25 | stopwatch and shell log |

Enter ~14 s, usable ~25 s. Kernel uptime markers in seconds were prompt 3.47, unlocked 8.13, home 8.19, udev 8.26–8.39, launch preparation 8.47, client 12.33, shell 12.34, desktop-ready 14.97/15.10/15.35, cover-ready 15.31, media-ready and reveal start 15.45, reveal done 15.70. Shell events use log receipt time.

## I. Desktop 6 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 6 | — | — | 3.48 | — | — | n/a | n/a | — | 1.54 | — | ~23–24 | stopwatch and shell log |

Owner pressed Enter ~15 s from power. Uptime markers in seconds were prompt 3.48, public start 3.55, configuration passed 3.95, Mesa read 3.97, fonts ready 5.21, public media and completion 5.64, unlocked 8.84, public stopped 8.86, home 8.92, udev 8.97–9.10, launch preparation 9.18, D-Bus 9.23, compositor launch 9.26, client and shell launch 12.52, desktop-ready 13.32/13.49/13.70, cover 13.66, media and reveal start 13.78, reveal done 14.06. Enter has no uptime marker.

## J. Desktop 7 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 7 | — | — | 3.50 | — | — | n/a | n/a | — | 1.52 | — | 21.11 | stopwatch and shell log |

Owner reported faster entry. Uptime markers in seconds were prompt 3.50, warm start 3.59, public media 5.58, LLVM read 5.58–6.02, unlocked 7.10, public stopped 7.11, home 7.18, udev 7.23–7.35, preparation 7.43, D-Bus 7.48, launcher 7.51, client 10.53, shell 10.54, desktop-ready 11.33/11.46/11.71, cover 11.67, media 11.80, reveal 11.81–12.06. Enter time unknown.

## K. Desktop 8 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 8 | — | — | 3.52 | — | — | n/a | n/a | — | 1.52 | — | — | shell reveal |

Kernel seconds. Public work 3.59–6.01, unlock completed 7.05, home 7.12, udev 7.17–7.28, launcher 7.43, client 10.42, shell 10.43, media 11.68, reveal 11.95. Unlock to reveal 4.90 s. No stopwatch total supplied.

## L. Desktop 9 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 9 | — | — | 3.30 | — | — | n/a | n/a | — | 1.50 | — | 20.59 | owner phone and reveal log |

Interpreted 20:59 as seconds and hundredths. Kernel seconds were init 0.98, Intel start 1.03, verity mounted and Intel joined 2.55, udev settled 3.55, warm done 5.89, unlocked 6.76, home 6.83, launcher 6.98, client 10.08, shell 10.09, media 11.33, reveal 11.59, session check passed 13.02. Unlock to reveal 4.83 s. No Enter timestamp.

## M. Desktop 10 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 10 | — | — | 5.80 | ~2.69 | ~1.54 | n/a | n/a | — | 2.01 | — | ~23 | phone and shell log |

Uptime markers in seconds were splash start 3.63, request 5.80, submitted 8.49, unlock 10.03, release 10.41, launcher 10.45, client 12.35, shell 12.36, media 14.11, reveal 14.37, IPC health check 15.75. Request publication and answer helper entry approximate the visible prompt and Enter. The health check can lag usability.

## N. Desktop 11 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 11 | — | — | 4.82 | ~1.76 | ~1.48 | n/a | n/a | — | 1.34 | — | 19.57 | phone and shell log |

Phone endpoint not independently synchronized with software markers. Kernel uptime in seconds. Splash start 3.23, prompt request 4.82, public work complete 5.41, submitted 6.58, unlocked 8.06, home 8.13, splash release 8.40, launcher 8.46, client 9.30, shell 9.31, media 10.39, reveal 10.65, first successful health check 11.80. Request and submission approximate typing. Both displays detected.

Desktop 11 visual correction from the owner. No terminal. Only eDP showed the password field. HDMI showed the wordmark around the 14 s mark, after password submission, went dark at ~16 s, and showed the desktop at 19.44 s. Laptop flicker ~17.8–18 s. All times are from power-on. Stopwatch stopped at 19.57 s.

## O. Desktop 12 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 12 | — | — | 4.88 | ~1.96 | ~1.49 | n/a | n/a | — | 1.39 | — | — | shell log |

Normal fast entry. Kernel uptime in seconds. Splash start 3.25, HDMI set completed 3.726, laptop set completed 4.845, prompt request 4.88, public work complete 5.61, submitted 6.84, unlocked 8.33, home 8.41, splash released 8.69, compositor launcher 8.76, client and shell launch 9.56, media 10.67, reveal done 10.95, first successful health check 12.19. Owner saw the HDMI splash. No phone total recorded.

## P. Desktop 12 delayed entry with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 12 paused | — | — | 4.76 | ~6.77 | ~1.59 | n/a | n/a | — | 1.40 | — | — | shell log |

Prompt to submission includes an intentional pause of about five seconds. Kernel uptime in seconds. First HDMI set completed 3.661, panel 4.739, warm-up done 5.69, submitted 11.53, unlocked 13.12, home 13.21, terminating 13.30, released 13.50, compositor launcher 13.60, client 14.41, shell 14.42, media 15.56, reveal 15.82, successful health check 17.15. No phone total.

## Q. Desktop 13 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 13 | — | — | 4.86 | ~2.03 | ~1.51 | n/a | n/a | — | 1.39 | — | ~20.09 | phone estimate, low confidence |

Owner cautions against comparing phone reading. Kernel seconds. Splash start 3.19, HDMI max bpc 3.501–3.603, eDP max bpc 3.667–4.780, warm complete 5.66, submitted 6.89, unlocked 8.40, splash terminating 8.41, home 8.48, released 8.60, compositor launch 8.69, client and shell 9.51, reveal 10.90, successful health check 12.52.

## R. Desktop 14 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 14 | — | — | 3.74 | ~2.00 | ~1.53 | n/a | n/a | — | 1.43 | — | 18.33 | phone and shell log |

First phone reading in the 17–19 s target range on Astra. Kernel seconds. Splash start 3.22, HDMI max bpc 3.526–3.620, eDP max bpc 3.679–3.684, warm complete 5.47, submitted 5.74, unlocked 7.27, home 7.35, splash released 7.47, compositor launch 7.56, client and shell 8.38, media 9.53, reveal 9.81, first successful health check 11.05. Phone endpoint and first usable shortcut were not independently timed together.

## S. Desktop 15 with HDMI · 2026-12-14

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | Desktop 15 | 6.576 | 0.512 | 3.73 | ~2.46 | ~1.52 | n/a | n/a | — | 1.39 | — | 18.76 | phone and shell log |

Firmware columns use FPDT load start and load through exit end. Kernel seconds. Init 0.98, Intel start 1.03, module loop done 2.51, partitions found and verity created 2.52, mounted 2.53, splash start 3.20, submitted 6.19, unlocked 7.71, compositor launch 7.98, shell 8.79, reveal 10.18. First shell check failed at 11.21, retry succeeded at 11.48, session confirmed 11.49. Owner estimated laptop prompt near 11 s and HDMI less than a second later.

## T. Desktop 16 with HDMI · 2026-12-15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 16 | 6.526 | 0.512 | 6.26 | ~2.32 | ~1.54 | n/a | n/a | — | 1.42 | — | ~19.9 | owner estimate for both screens |

FPDT exit 7.039. Kernel seconds. Intel launch 1.48, verified mount 1.50, warm start 2.19, Intel framebuffer detected 2.98, splash start 3.12, HDMI bpc 3.890–5.031, panel bpc 5.178–6.204, submitted 8.58, unlocked 10.12, splash released 10.32, shell launch 11.22, reveal 12.64, session confirmed 14.03 after one failed check. Owner saw both dark around 10 s, logo flash at 11 s, splash around 12–13 s and external darkness around 17–20 s.

## U · Desktop 17 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 17 | 6.533 | 0.513 | 3.71 | 1.90 | 1.50 | n/a | n/a | — | 1.41 | — | ~20 | owner estimate for wallpaper |

FPDT exit 7.047. Kernel seconds from submission 5.61 to reveal 9.59, compositor reply 9.61, shell confirmation 10.03 and session check 10.04. Terminal estimated around 21 s. Stopwatch stopped at 21.89 s. No video. Keep the two clocks separate.

## V · Desktop 18 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 18 | 6.543 | 0.513 | 3.77 | 2.12 | 1.51 | n/a | n/a | — | 1.40 | — | ~17.7–17.8 | owner video estimate for wallpaper |

Owner estimated bar at 18.8 s and terminal around 20–21 s with the shortcut held. Kernel seconds submitted 5.89, reveal 9.88, workspace reply 9.89, first check error 10.90, confirmed 11.20, responsive 11.21, first shortcut handled 13.02, Foot window.open 13.10.

## W · Desktop 19 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 19 | 6.548 | 0.513 | 3.74 | 2.03 | 1.50 | n/a | n/a | — | 1.41 | — | — | no phone timing supplied |

Kernel seconds. Submitted 5.77, reveal and Foot request 9.76, compositor reply 9.79, Foot mapped 9.84. Shell error 10.79, pending 11.02, confirmed 11.25, session check 11.28. Manual dispatch 20.96, mapped 21.02.

## X · Desktop 20 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 20 | 6.557 | 0.513 | 3.70 | 1.95 | 1.51 | n/a | n/a | — | 1.41 | — | ~17–17.2 | owner estimate for laptop wallpaper |

Bar and HDMI return around 18 s, external dark around 15–18 s. Typing smooth for 3–4 s. Kernel seconds submitted 5.65, compositor launch 7.43, shell launch 8.11, reveal 9.52, Foot map 9.59, pending 10.27, confirmed 10.83, session check 10.84, cached spare ports 11.901.

## Y · Desktop 21 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 21 | 6.581 | 0.512 | 3.72 | 2.02 | 1.50 | n/a | n/a | — | 1.40 | — | — | laptop typography gone around 17 s |

External black around 16 s with steady green LED and no message. Kernel seconds submitted 5.74, HDMI requests 8.166, pipe cycle 8.193526–8.210420, reveal 9.57, automatic Foot mapped 10.32, session check 10.98.

## Z · Desktop 22 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 22 | 6.590 | 0.512 | 3.65 | 1.79 | 1.49 | n/a | n/a | — | 1.36 | — | — | no phone total |

Submitted 5.44, HDMI request 7.858, pipe B off/on 7.883490–7.900202, reveal 9.22, automatic Foot 9.30, shell confirmed 10.51, session check 10.52. External monitor black from about 15 s until 0.5–1 s after the laptop bar appeared.

## AA · Desktop 23 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 23 | 6.599 | 0.513 | 3.67 | 1.71 | 1.53 | n/a | n/a | — | 1.40 | — | — | HDMI blackout persists |

Submitted 5.38, HDMI request 7.812, pipe B off/on 7.838404–7.855472, reveal 9.21, automatic Foot mapped 9.29, shell confirmed 10.23 and session check 10.24. No phone total.

## AB · Desktop 24 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 24 | 6.601 | 0.512 | 3.70 | 1.68 | 1.46 | n/a | n/a | — | 1.45 | — | — | HDMI AVI mismatch |

Submitted 5.38, pipe B off/on 7.819984–7.841731, reveal 9.22, automatic Foot mapped 9.30, shell confirmed 10.28, session check 10.29. No phone total.

## AC · Desktop 25 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 25 | 6.605 | 0.513 | 3.71 | 1.75 | 1.54 | n/a | n/a | — | 1.44 | — | — | HDMI blackout persists |

[Report excerpt](../evidence/astra/desktop25.txt). FPDT split at bootloader load. Kernel clock in seconds. Submitted 5.46, compositor launch 7.25, client 7.93, shell launch 7.94, reveal 9.38, automatic Foot mapped 9.46, shell pending 10.50, confirmed 10.76 and session check 10.77. Enter to reveal 3.92 s. No phone total.

## AD · Desktop 26 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 26 | 6.612 | 0.512 | 3.77 | 1.83 | 1.52 | n/a | n/a | — | 1.41 | — | — | Deferred startup trace |

[Report excerpt](../evidence/astra/desktop26.txt). Owner estimated ~16.5 s to wallpaper including typing, immediate terminal, bar and HDMI ~1 s later. FPDT firmware 6.612 s and loader 0.512 s. Kernel clock prompt 3.77, submitted 5.60 (1.83 typing), unlocked 7.12 (1.52 unlock), shell launch 8.08, reveal 9.49, Foot mapped 9.57, shell confirmed 10.85 and session check 10.86. Enter to reveal 3.89 s. Confirmation lag 1.36 s versus 1.38 s on Desktop 25.

## AE · Desktop 27 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 27 | 6.639 | 0.513 | 3.77 | 1.88 | 1.52 | n/a | n/a | — | 1.42 | — | — | Batch and scan trace |

[Report excerpt](../evidence/astra/desktop27.txt). FPDT firmware 6.639 s and loader 0.513 s. Kernel clock prompt 3.77, submitted 5.65 (1.88 typing), unlocked 7.17 (1.52 unlock), shell launch 8.10, reveal 9.52, Foot 9.61, confirmation 10.90, session check 10.91. Enter to reveal 3.87 s. No visual timing supplied.

## AF · Desktop 28 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 28 | 6.591 | 0.514 | 3.84 | 1.62 | 1.55 | n/a | n/a | — | 1.41 | — | — | Queued widget registration |

[Report excerpt](../evidence/astra/desktop28.txt). FPDT firmware 6.591 s and loader 0.514 s. Kernel clock prompt 3.84, submitted 5.46 (1.62 typing), unlocked 7.01 (1.55 unlock), shell launch 7.98, reveal 9.39, Foot 9.48, confirmation 10.55 and session check 10.56. Enter to reveal 3.93 s. No visual timing supplied.

## AG · Desktop 29 · December 15

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-15 | Desktop 29 | 6.643 | 0.513 | 3.70 | 1.57 | 1.50 | n/a | n/a | — | 1.40 | — | — | Public source warmup trial |

[Owner observations and report](../evidence/astra/desktop29.txt) · [Investigation F128](investigation.md#f128-december-15--desktop-29-visible-bar-and-shell-confirmation)

| What the owner saw | From power-on | From visible wallpaper |
|---|---:|---:|
| Wallpaper | 16.19 s | 0.00 s |
| Terminal | 16.48 s | 0.29 s |
| Fully loaded bar | 17.32 s | 1.13 s |
| Second monitor | 17.54 s | 1.35 s |

FPDT firmware 6.643 s and loader 0.513 s. Kernel clock prompt 3.70, submitted 5.27 (1.57 typing), unlocked 6.77 (1.50 unlock), compositor launch 7.04, shell launch 7.73, reveal done 9.13, automatic Foot mapped 9.21, shell confirmed 10.35 and session check 10.36. The later manual terminal request at 39.04 mapped at 39.10.

### Laptop comparisons from internal logs

| Desktop | Enter to reveal | Reveal to Foot map | Reveal to shell confirmation | Enter to confirmation |
|---|---:|---:|---:|---:|
| 25 | 3.92 s | 80 ms | 1.38 s | 5.30 s |
| 26 | 3.89 s | 80 ms | 1.36 s | 5.25 s |
| 27 | 3.87 s | 90 ms | 1.38 s | 5.25 s |
| 28 | 3.93 s | 90 ms | 1.16 s | 5.09 s |
| 29 | 3.86 s | 80 ms | 1.22 s | 5.08 s |

One boot per image. The visible wallpaper, window and bar times above are independent observations. Window mapping, frame callbacks and IPC replies measure different events.

### Main thread during widget registration

The shell sampler reads the main thread's counters at 100 ticks per second on this machine. Each window uses two samples inside a registration call. These are partial windows. The calls themselves are timed by QML.

| Desktop | First call | Sample window on uptime clock | Main thread CPU / elapsed | Second call | Sample window on uptime clock | Main thread CPU / elapsed |
|---|---:|---|---:|---:|---|---:|
| [27](../evidence/astra/desktop27.txt) | 452 ms | 9.564–9.965 | 50 / 401 ms | 303 ms | 10.015–10.266 | 180 / 251 ms |
| [28](../evidence/astra/desktop28.txt) | 458 ms | 9.488–9.839 | 40 / 351 ms | 255 ms | 10.291–10.491 | 140 / 200 ms |
| [29](../evidence/astra/desktop29.txt) | 413 ms | 9.240–9.541 | 80 / 301 ms | 231 ms | 9.993–10.143 | 120 / 150 ms |

Desktop 27 also made an empty call with both timestamps in the same millisecond. CPU time is approximate and excludes workers. The samples cannot assign a duration to a particular wait or widget.

## AH · Desktop 30 · December 16

| boot | state | firmware | loader | kernel_to_prompt | typing | unlock | root_to_greetd | greetd_to_hypr | hypr_ready | shell_to_cover_gone | total_excl_typing | total_incl_typing | cover source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-16 | Desktop 30 | — | — | 3.79 | 3.23 | 1.49 | n/a | n/a | — | 1.42 | — | — | Watcher at fade start |

[Owner observations and report](../evidence/astra/desktop30.txt) · [Investigation F130](investigation.md#f130-december-16--desktop-30-watcher-in-the-fade)

| What the owner saw | From power-on | From visible wallpaper |
|---|---:|---:|
| Enter pressed | 13.83 s | — |
| Second monitor dark | 16.59 s | −1.21 s |
| Wallpaper | 17.80 s | 0.00 s |
| Terminal | 18.10 s | 0.30 s |
| Fully loaded bar | 18.96 s | 1.16 s |
| Second monitor | 19.19 s | 1.39 s |

The `--shell` report omits FPDT, so firmware and loader are not recorded. Kernel clock prompt 3.79, submitted 7.02 (3.23 typing, owner reports slower entry than usual), unlocked 8.51 (1.49 unlock), compositor launch 8.78, shell launch 9.45, reveal done 10.87, automatic Foot mapped 10.96, shell confirmed 11.93 and session check 11.94. Wallpaper minus the logged typing interval is 14.57 s, versus 14.62 s for Desktop 29. Both use one phone reading, so treat the difference as noise.

| Desktop | Enter to reveal | Reveal to Foot map | Reveal to shell confirmation | Enter to confirmation |
|---|---:|---:|---:|---:|
| 29 | 3.86 s | 80 ms | 1.22 s | 5.08 s |
| 30 | 3.85 s | 90 ms | 1.06 s | 4.91 s |

| QML event, ms from release | Desktop 29 | Desktop 30 |
|---|---:|---:|
| Watcher start request | — | −314 (fade start) |
| Plugin scan active | +700 to +1170 | −245 to −225 |
| First batch (8 widgets) | +54 to +467 | +53 to +460 |
| Services and panels | +467 to +668 | +460 to +665 |
| Second batch (9 widgets) | +811 to +1042 | +808 to +1023 |
| All 17 hosts loaded, both outputs | not measured | +1039 |
| Ready reply | +1212 | +1050 |

## AI · Desktop 31 (full Omarchy dev, no extra improvements) · December 17

First timing boot after the setup boot, as the owner booted it (cold boot, HDMI on). Owner: **about 33 s from power-on to the fully loaded bar.** systemd: `6.665s (firmware) + 2.580s (loader) + 4.742s (kernel) + 10.972s (userspace)`. Report times are seconds since the kernel started. Add 9.25 s for time from power-on.

| Step | Since kernel | From power-on |
|---|---:|---:|
| Unlock unit starts (password box ready) | 6.73 | ~15.97 |
| Unlock finished (typing + argon2id t7) | 14.34 | ~23.59 |
| Greeter daemon | 15.10 | ~24.35 |
| Hyprland started | 18.15 | ~27.40 |
| Shell reveal done | 21.55 | ~30.80 |
| Fully loaded bar (owner) | — | ~33 |

- **Boot image 212 MB**; the initrd holds `nvidia.ko.zst` (85.9 MiB). Stock dev puts NVIDIA in the image on this hybrid laptop. The original leaves it out through the local PR #16848 change. Desktop 31 took the dev commit's files where the original had local changes.
- **For comparison:**
  - Stock baseline A (December 4) was ≈ 32.6 s without typing and ≈ 35 s with typing.
  - The original on the same day (its own boot, with local changes) needed `6.653 + 2.006 + 11.732 (kernel, includes typing) + 3.349`, and the shell reveal came 20.38 s after the kernel started.
  - Desktop 30's password box came 3.79 s after the kernel started; Desktop 31's came at 6.73 s.

## AJ · Desktop 31 0.2 (our improvements) · December 17

Timing boot after the 0.2 update and one warm-up boot (cold boot, HDMI on). Owner: **about 24 s to the fully loaded bar** (phone, unsure). systemd: `6.615s (firmware) + 0.727s (loader) + 2.969s (kernel) + 10.202s (userspace)`. Add 7.34 s for time from power-on. [F134](investigation.md#f134-december-17--desktop-31-02-our-improvements), timeline in `artifacts/desktop31/reports/timeline-03540d4f….txt`.

| Step | Since kernel | From power-on | 0.1 (AI) |
|---|---:|---:|---:|
| Splash starts drawing | 3.95 | ~11.29 | — |
| Password box ready (unlock unit starts) | 6.22 | ~13.56 | ~15.97 |
| Unlock finished (typing + argon2id t7) | 11.83 | ~19.17 | ~23.59 |
| Greeter daemon | 11.89 | ~19.23 | ~24.35 |
| Hyprland started | 14.28 | ~21.62 | ~27.40 |
| Shell reveal done | 16.08 | ~23.42 | ~30.80 |

- **Boot image 212 → 40 MB** (A7): loader 2.58 → 0.73 s, kernel 4.74 → 2.97 s.
- **Splash: 2.27 s from drawing to ready** (3.95 → 6.21), the largest piece before the prompt. The 0.2-4 update times each step.
- **Greeter 0.06 s after the unlock** (0.76 s in 0.1): the hold is ready before the unlock.
- After the unlock: user manager 0.4 s, Hyprland start to its autostart 1.35 s, shell 1.9 s.
- The splash unit's 9 s of CPU and 1 GiB peak are the unlock's argon2id (the key derivation runs inside the splash's cgroup), not the splash.

## AK · Desktop 31 0.2-4 (splash and aquamarine connector fixes) · December 17

Timing boot right after the 0.2-4 update (cold boot, HDMI on). Owner: **24.8 s to the fully loaded bar**. systemd: `6.620s (firmware) + 0.725s (loader) + 3.446s (kernel) + 9.784s (userspace)`. Add 7.345 s for time from power-on. Timeline: `artifacts/desktop31/reports/timeline-e9b68d8115f94a13acbc1ca16206b470.txt`.

| Step | Since kernel | From power-on | 0.2-3 (AJ) |
|---|---:|---:|---:|
| Splash unit starts | 4.36 | ~11.70 | 3.88 |
| splashd starts / connectors read (0 ms) | 4.64 | ~11.98 | — |
| Splash ready (first frame on both screens) | 6.10 | ~13.45 | 6.21 |
| Password box ready (unlock unit starts) | 6.13 | ~13.48 | 6.22 |
| Unlock finished (typing + argon2id t7) | 11.89 | ~19.24 | 11.83 |
| Greeter daemon | 11.96 | ~19.30 | 11.89 |
| Hyprland "Welcome" | 12.83 | ~20.18 | 12.82 |
| Shell launched | 13.92 | ~21.26 | 14.17 |
| Shell desktop-ready | 14.85 | ~22.19 | 15.16 |
| Reveal done | 15.67 | ~23.01 | 16.08 |
| Bar fully loaded (owner) | ~17.45 | 24.8 | — |

- **Splash:** drawing → ready 1.56 s (2.27 s), but **1162 ms of it is one property call on the laptop panel** (max bpc 12 → 8: a full modeset, panel power cycle; HDMI 120 ms). Fix: A21 (0.2-5).
- **Kernel stage +0.48 s** (2.97 → 3.45 s) with the same image; not explained yet (the journal stamps kernel lines at journald's start). The 0.2-5 timeline saves the kernel's own times.
- **Hyprland → shell launch 1.09 s** (1.25 s); shell launch → reveal 1.75 s (1.91 s).
- **Wallpaper: 0 screen copies** this boot (0.2-3 had 2), so the full-size image was decoded. In the VM copies survived updates; the 0.2-5 timeline lists the copies.
- **Net:** reveal 0.41 s sooner than 0.2-3, but the slower kernel stage and an equal prompt time hid most of it; the owner saw no difference.

## AL · Desktop 31 0.2-5 (A21 + measurement logs) · December 17

Timing boot after the 0.2-5 update (cold boot, HDMI on). systemd: `6.643s (firmware) + 0.729s (loader) + 2.925s (kernel) + 8.656s (userspace)`. Add 7.372 s for time from power-on; the owner's stopwatch reads about 0.3 s earlier than the log. Reports: `artifacts/desktop31/reports/*-75faffd8ca534db5b6a7193aa3536ed6.txt` (timeline, kernel, Hyprland log, wallpaper copies).

| Step | Since kernel | From power-on | Owner | 0.2-4 (AK) |
|---|---:|---:|---:|---:|
| Boot image hands over to the main system (logo disappears) | 2.93 | 10.30 | 10.30 | 3.45 |
| Main system's systemd running / units queued | 2.99 / 3.30 | 10.36 / 10.67 | — | — |
| udev coldplug issued / root device found | 3.84 / 3.95 | 11.21 / 11.32 | — | — |
| Splash unit starts | 3.97 | 11.34 | — | 4.36 |
| splashd: renderer ready → input ready | 4.15 → 4.52 | 11.52 → 11.89 | — | 13 ms → 117 ms |
| Splash first frame (eDP / HDMI; properties 34 / 45 ms) | 4.58 / 4.65 | 11.95 / 12.03 | 11.67 | 6.10 |
| /boot mounted, local-fs.target | 4.49 | 11.86 | — | — |
| Password request (unlock unit starts) | 4.74 | 12.11 | — | 6.13 |
| Unlock finished (typing + argon2id t7) | 10.30 | 17.67 | — | 11.89 |
| User manager starts → ready | 10.55 → 10.96 | 17.92 → 18.33 | — | — |
| Hyprland unit starts / ready | 11.04 / 12.03 | 18.41 / 19.40 | — | — |
| Shell launched ("Launching config") | 11.92 | 19.29 | — | 13.92 |
| Shell desktop-ready | 13.51 | 20.88 | — | 14.85 |
| Reveal done (wallpaper) | 14.28 | 21.65 | 21.4 | 15.67 |
| Bar drawn on both screens (`bar-drawn 12/18`, from 0/18 at 14.17) | 16.22 | 23.59 | 23.06 | ~17.45 |

- **A21 works:** the splash's panel property step fell from 1162 ms to 34 ms; reveal 1.39 s sooner than 0.2-4, full bar ~1.7 s sooner by the owner's clock (24.8 → 23.06 s).
- **Black gap 10.30 → 11.67 s (owner):** the logo goes when the boot image hands over (2.93 s); the splash only starts after udev's coldplug (3.97 s), then sets up input (376 ms this boot, 117 ms last) **before** its first frame. The password request waits for `local-fs.target`, which waits for the `/boot` (sda3) fsck and mount (4.49 s).
- **Wallpaper → bar 1.94 s (owner 1.66 s):** no bar widget was drawn until 16.22 s. After the reveal the shell's deferred start-up runs as one block on its single thread: widget registrations, plugin watcher, app scans, the deferred services (idle, plugin panels such as dictation, image picker, local models, remote session) and panels; the bar's first frame comes after all of it. The browser prewarm starts at 13.89 s (fixed `sleep 2` after Hyprland's start) and Chrome at 14.92 s, inside that window.
- **Hyprland 0.99 s** (unit start → ready): 0.31 s before the backend (exec, Lua config, managers), libinput 0.15 s, DRM + two renderers 0.11 s, 0.15 s GL init, two blocking modesets ~0.11 s each. Hyprland's own debug lines are off by default (`debug:disable_logs`), so only aquamarine's lines are in the log.
- **Wallpaper copies:** 2 screen copies present and used (`startup-gate: background plugin created (2 screen copies)`); 0.2-4's missing copies did not recur.
- **Kernel stage** back to 2.93 s (0.2-4: 3.45 s). i915 loads at 1.18 s and registers its framebuffer at 2.60 s.
- The `gkr-pam: couldn't unlock the login keyring` line also appears on the original: stock behaviour.

## AM · Desktop 31 0.2-6 (splash from the boot image, bar first, helpers after the shell) · December 18

Timing boot after the 0.2-6 update (cold boot, HDMI on; the owner forgot to record the first one, so this is the second boot of 0.2-6). systemd: `6.607s (firmware) + 0.768s (loader) + 4.729s (kernel) + 8.642s (userspace)`. Add 7.375 s for time from power-on. Reports: `artifacts/desktop31/reports/*-fcf8f438b98843bc873f03b36f1d07eb.txt`.

| Step | Since kernel | From power-on | Owner | 0.2-5 (AL) |
|---|---:|---:|---:|---:|
| Root file system mounted in the boot image | 3.19 | 10.57 | — | (2.93 hand-over) |
| Boot-image splash: start → eDP first frame | 3.16 → 3.33 | 10.54 → 10.71 | 10.41 (flash) | — |
| Boot-image splash: HDMI first frame (**properties 1184 ms**), "ready" | 4.63 | 12.01 | 11.67 (splash again) | — |
| Main system's systemd starts (the hand-over waited for "ready") | 4.83 | 12.21 | — | 2.99 |
| Password request starts (`ask-start`); no live splash | 5.28 | 12.66 | — | 4.74 |
| Fallback splash (main system) starts → first frames | 5.67 → 6.10 / 6.18 | 13.04 → 13.47 | 13.27 | 3.97 → 4.58 |
| Its input ready (password box usable) | 6.57 | 13.95 | 13.75 | 4.52 |
| Unlock finished (typing + argon2id t7) | 11.79 | 19.17 | — | 10.30 |
| Hyprland unit starts | 13.15 | 20.53 | 20.17 (splash goes dark) | 11.04 |
| Shell launched | ~13.75 | ~21.13 | — | 11.92 |
| Shell desktop-ready / cover ready | 14.82 / 15.36 | 22.20 / 22.74 | 22.55 (splash look back) | 13.51 / 14.07 |
| Reveal done (wallpaper) | 15.57 | 22.95 | 22.77 | 14.28 |
| First bar widget / 10 / 12 of 18 drawn | 16.56 / 17.03 / 17.15 | 23.94 / 24.41 / 24.53 | 24.27 | 16.22 (all at once) |
| Helpers start (automount, post-boot, browser prewarm) | 17.87–17.89 | — | — | 13.89 (prewarm, before the reveal) |

- **Worse before the password (+1.8 s to the box):** the boot-image splash did not survive into the main system. With an unencrypted root the boot image is ready to hand over at 3.19 s, so stock's splash hook waited for the splash's "ready" (up to 5 s): ready came at 4.63 s because the HDMI monitor's first frame took 1.18 s (a full modeset; it also blanked the panel, the owner's dark gap after the 10.41 s flash). The hand-over then ran while the splash was still setting up input (0.2-6 writes "ready" before input), deleting the boot image's files under it; the splash died, and Desktop 31's fallback splash started from scratch at 5.67 s. Details: F138.
- **Better after the password:** unlock → full bar 5.36 s (0.2-5: 5.92 s). Shell launch → desktop-ready 1.07 s (0.2-5: 1.59 s); reveal → 12 widgets 1.58 s (0.2-5: 1.94 s), and the bar now fills in steps (1, 10, 12 widgets) instead of all at once; the helpers start after the shell, not during the bar.
- **Splash look lost for ~2.4 s after the password (owner 20.17 → 22.55):** from Hyprland taking the displays until the shell's startup cover is drawn. 0.2-5 had the same stretch (hold let go 11.51 s, cover 14.07 s). Not new; noted for later (F138).

## AN · Desktop 31 0.2-7 (splash with systemd) · December 18

Timing boot after the 0.2-7 update (cold boot, HDMI on). systemd: `6.615s (firmware) + 0.720s (loader) + 3.416s (kernel) + 8.288s (userspace)`; add 7.335 s for time from power-on; the owner's stopwatch reads ~0.18 s earlier than the log. Hyprland's log is in wall-clock time: power-on = Hyprland time (seconds past 05:49:00) + 4.365. Reports: `artifacts/desktop31/reports/*-4991ccdba65d4e4eb6201630e87a94b9.txt`.

| Step | Since kernel | From power-on | Owner |
|---|---:|---:|---:|
| Firmware done → boot loader (loads the 40 MB boot image) | — | 6.62 | — |
| Kernel starts | 0 | 7.34 | — |
| Boot image's `/init` runs / i915 ready / framebuffer registered | 1.53 / 1.78 / 3.07 | 8.86 / 9.11 / 10.41 | — |
| System partition mounted / main system's systemd starts | 3.34 / 3.48 | 10.67 / 10.82 | — |
| Splash unit + password request start | 3.96 | 11.29 | — |
| Splash first frame (laptop / HDMI; properties 39 / 46 ms) | 4.04 / 4.11 | 11.38 / 11.45 | 11.20 |
| Splash input ready / keyboard known → password box | 4.15 / 4.40 | 11.49 / 11.74 | 11.57 |
| Enter (key derivation starts: device-mapper loads at 7.31) | ~7.2 | ~14.5 | 14.36 |
| Unlocked (argon2id t7 / 1 GiB / 4 threads: ~2.85 s) | 10.15 | 17.49 | — |
| Mounted / splash handed over / login | 10.27 / 10.44 / 10.51 | 17.61 / 17.77 / 17.85 | — |
| User manager ready | 11.07 | 18.41 | — |
| Hyprland starts / shell launched | 11.34 / 11.95 | 18.67 / 19.29 | — |
| Hyprland modesets laptop / HDMI; its startup hold keeps the splash picture | ~11.87–12.10 | 19.20–19.44 | — |
| Hot-plug event: Hyprland re-probes all ports (DP-2 alone 0.54 s), frozen | 12.89 → 13.53 | 20.22 → 20.87 | — |
| Shell desktop-ready (during the freeze) | 13.06 | 20.40 | — |
| Reveal done; startup cover skipped (`grace=true`) | 13.72 | 21.05 | — |
| Bar 12/18 drawn | 15.23 | 22.56 | — |
| **Hyprland's startup hold times out (5 s): the desktop becomes visible** | 16.97 | 24.31 | 24.20 |

- **Before the password: fixed.** No black gap, splash at 11.20 s and the box at 11.57 s by the owner's clock (0.2-5: splash 11.67 s, box ~12.1 s; 0.2-6: 13.27 / 13.75 s).
- **After the password: 3.2 s lost to a frozen picture.** The desktop was complete at 21.05 s (bar at 22.56 s) but stayed hidden behind the splash picture until 24.31 s. Cause in F139.

## AO · Desktop 31 0.2-8 (boot image without module loads, cover grace, thermald after the unlock) · December 18

Boot `0fb466115be24740beb1187f12d9ae3f`. Power-on = kernel time + 7.344 s (firmware 6.618 + loader 0.726). The owner's clock reads ~0.2 s early against the log.

| Step | 0.2-7 | 0.2-8 | Owner (0.2-8) |
|---|---:|---:|---:|
| Intel driver's first display check done (ASUS logo replaced) | 10.41 | 10.44 | 10.95 |
| Main system starts | 10.82 | **9.91** | — |
| Splash's first frame, laptop | 11.38 | 11.16 | — |
| Splash's first frame, second monitor | 11.45 | **12.40** (1.24 s commit) | 11.99 splash seen |
| Password box usable (keyboard known and input ready) | 11.74 | 12.57 | 12.34 |
| Enter (dm-crypt loads) | 14.64 | 16.75 | 16.59 |
| Typing (box → Enter) | 2.9 | 4.2 | 4.25 |
| Unlocked (Enter → unlocked) | 17.49 (2.85) | 19.61 (2.86) | — |
| Splash hands over | 17.77 | 19.86 | — |
| Screens dark | — | ~20.8 → 23.05 | 20.61 → 22.90 |
| Hyprland takes the screens | 18.94 | 21.18 | — |
| Startup cover up (hold released) | timed out at 24.31 | 23.05 | 22.90 |
| Wallpaper (reveal) | 21.05, visible 24.31 | **23.31** | 23.16 |
| Bar settled | 22.56, visible 24.31 | 24.84 | 24.49 (dock 25.09) |
| **Enter → visible wallpaper** | 9.67 | **6.56** | 6.57 |

- **Fixed:** the hidden desktop (S5): the hold let go at the cover, `grace=false`.
- **No gain:** thermald after the unlock (T1): Enter → unlocked still 2.86 s.
- **Lost before the password:** the main system started 0.9 s sooner (B1), but the splash waited for the Intel driver's display check either way, and starting sooner made the second monitor's first frame take 1.24 s (0.2-7: 0.06 s); the box waited for it.
- **New:** the screens went dark for ~2.3 s between the splash's hand-over and the startup cover. Analysis in F141.

## AP · Desktop 31 0.2-9 (laptop panel first, hand-over frame painted, thermald as stock) · December 18

Boot `d050466ebe994e58a2a11806f948dfdc`. Power-on = kernel time + 7.368 s (firmware 6.646 + loader 0.722). The owner's clock reads ~0.27 s early against the log. The display driver's debug log was on (`drm.debug=0x4`) for this boot.

| Step | 0.2-8 | 0.2-9 | Owner (0.2-9) |
|---|---:|---:|---:|
| Splash's first frame, laptop | 11.16 | 11.32 | 10.91–11.03 |
| Password box usable | 12.57 | **11.41** | 11.35 |
| Splash's first frame, second monitor | 12.40 (before the box) | 11.68 (after the box) | — |
| Typing (box → Enter) | 4.2 | — | 2.4 (first key 12.59, Enter 13.75) |
| Unlocked | 19.61 | 16.97 | — |
| Splash hands over (frame painted, 63 ms) | 19.86 | 17.30 | — |
| Screens dark | ~20.8 → 23.05 | none (no hotplug in the gap) | none |
| Hyprland starts / has the screens / running | — / 21.18 / — | 17.92 / 18.37 / 18.96 | — |
| Shell desktop ready / cover | — / 23.05 | 19.88 / 20.45 | — |
| Wallpaper (reveal) | 23.31 | **20.66** | 20.39 |
| First bar widgets drawn | — | 21.69 | — |
| Bar fully drawn (12 of 18 slots visible) / settled | 24.84 | 22.27 / 22.33 | 21.89 |
| Dock (deferred services) | — | 22.66 | 22.45 |
| **Enter → visible wallpaper** | 6.56 | — | 6.64 |

- **Fixed:** the password box no longer waits for the second monitor (D11): 1.16 s sooner. The second monitor's first frame took 0.25 s this time.
- **Not tested on the laptop:** the hand-over paint (D10) ran, but no hotplug came in the gap this boot, so nothing took the screens back.
- **Left after the wallpaper:** 1.6 s to the full bar and 2.0 s to the dock. Analysis in F143.

## AQ · Desktop 31 0.2-10 (shell pre-compiled, dock with the bar) · December 18

Boot `c2adba02b50643e098f43c82cb0b6c1b`. Power-on = kernel time + 7.378 s (firmware 6.658 + loader 0.720). The display driver's debug log was on. First boot after the update.

| Step | 0.2-9 | 0.2-10 | Owner (0.2-10) |
|---|---:|---:|---:|
| ASUS logo replaced by the kernel console's black buffer | 11.26 | **10.75** | 10.64 |
| Splash's first frame, laptop | 11.32 | 11.38 | 11.30 |
| Black between them | 0.06 | **0.63** | 0.66 |
| Password box usable | 11.41 | 11.43 | with the splash |
| Typing (first key → Enter) | 1.16 | — | 1.30 (12.05 → 13.35) |
| Unlocked | 16.97 | 16.47 | — |
| Hyprland starts | 17.92 | 17.53 | — |
| Shell desktop ready / cover | 19.88 / 20.45 | 19.30 / 19.85 | — |
| Wallpaper (reveal) | 20.66 | 20.84 | 20.77 |
| Bar fully drawn (12 of 18 slots visible) | 22.27 | **20.84** | 20.77 |
| Dock | 22.66 | **20.86** | 20.97 |
| Unlocked → wallpaper | 3.69 | 4.37 | — |
| Unlocked → full bar | 5.30 | **4.37** | — |
| Unlocked → dock | 5.69 | **4.39** | — |

- **Q1 worked:** all three widget batches were built before the reveal; desktop-ready and the cover came ~0.1 s sooner after the unlock.
- **Side effect:** the widgets are now built on the shell's main thread before the wallpaper is marked ready, so the reveal waits for them (+0.67 s after the unlock). The wallpaper, the full bar and the dock appear together. This is the behaviour of the deferred "bar behind the cover" idea.
- **S8 worked:** the dock started 22 ms after the bar.
- **Black gap before the splash:** cause in F145.

## AR · Desktop 31 0.2-11 (logo kept, DP-2 probed once, earlier splash, wallpaper/bar/dock together) · December 18

Boot `0158c013651c456f8ff06d0ff0c5a34e`. Power-on = kernel time + 7.381 s (firmware 6.657 + loader 0.724). The display driver's debug log was on. First boot after the update. The owner started the stopwatch late this time ("about 20.30" for everything together); the log times are below.

| Step | 0.2-10 | 0.2-11 |
|---|---:|---:|
| ASUS logo copied into the console's new buffer (K6, 9 ms) | — | 9.54 |
| Black between the logo and the splash | 0.63 | **0** (owner: no black at all) |
| DP-2 probes at boot (K7) | 3 × 0.54 s | **1** (two skipped: 2.08, 2.22 kernel time) |
| Console framebuffer set up (fbdev) | 10.75 | **9.54** |
| Boot image: modules loaded → udev settled (B2) | 1.04 s | 1.02 s (no gain) |
| Main system starts (systemd) | 9.85 | 9.95 |
| Splash daemon starts | 11.26 | **10.40** |
| Splash's first frame, laptop | 11.38 | **10.50** |
| Password box usable | 11.43 | **10.56** |
| Box → unlocked (typing + key derivation) | 5.04 | 5.43 |
| Unlocked | 16.47 | 15.99 |
| Hyprland starts | 17.53 | 16.98 |
| Shell cover | 19.85 | 19.24 |
| Dock ready (S9) | after the reveal | 20.20 (before the reveal) |
| **Wallpaper, full bar and dock (reveal)** | 20.84 / 20.84 / ~21.1 | **20.46 together** |
| Unlocked → wallpaper | 4.37 | 4.48 |
| Unlocked → whole desktop incl. dock | ~4.63 | **4.48** |

- **K6 and K7 worked** as designed (kernel log: `copied the BIOS fb's 1920x1080 picture into the new fb`; `no AUX reply on an earlier detect and no HPD pulse since, not probing AUX` twice).
- **The password box came 0.87 s sooner**: the splash daemon started 0.45 s after systemd instead of 1.41 s (D12, and the display lock free sooner with K7).
- **B2 gained nothing**: the boot image still waits ~1 s for udev (cause not known yet).
- **S9:** dock ready 0.27 s before the reveal; everything appeared at once. The wallpaper came 0.1 s later after the unlock than in 0.2-10, within boot-to-boot variation; the whole desktop came 0.15 s sooner.
- With 0.2-10's typing speed this boot would have shown the desktop at about **20.1 s**.

## AS · Desktop 31 0.2-12 (timing marks only) · December 18

Boot `51678ead0b0a43d8a28688635ae4be43`. Power-on = kernel time + 7.392 s (firmware 6.668 + loader 0.724). Same behaviour as 0.2-11; drm.debug, the udev trace and the shell trace were on.

| Step | 0.2-11 | 0.2-12 |
|---|---:|---:|
| Boot image: trigger → settled | 1.24 → 2.26 | 1.24 → 2.22 |
| Hand-over | 9.78 | 9.70 |
| Splash daemon starts | 10.40 | 10.32 |
| Password box usable | 10.56 | 10.47 |
| Box → unlocked (typing + key derivation) | 5.43 | 5.23 |
| Unlocked | 15.99 | 15.70 |
| Hyprland starts the shell | ~17.7 | 17.54 |
| **Wallpaper, bar and dock (reveal)** | 20.46 | **20.14** |
| Unlocked → reveal | 4.48 | 4.44 |

The traces' findings are in F149.

## AT · Desktop 31 0.2-13 · December 18

Boot `f491fe7ee16b44b692175ab84653863a`. Power-on = kernel time + 7.337 s (firmware 6.608 + loader 0.729). Owner: wallpaper at 20.40 s on the stopwatch; the log puts the reveal at 20.52 s.

| Step (kernel time) | 0.2-12 | 0.2-13 | Note |
|---|---:|---:|---|
| Kernel runs the boot image (`Run /init`) | 1.03 | **1.53** | the HDD woke slowly (below) |
| Boot image: init → udev settled | 1.17 s | **0.81 s** | B3 |
| Hand-over | 2.31 | 2.45 | |
| Splash input ready | 3.08 | 3.19 | |
| Unlocked | 8.31 | 8.35 | typing + key derivation 5.16 s (5.23 s) |
| Unlock unit finished | 8.56 | **9.07** | the journal flush stalled 0.55 s (once) |
| Hyprland started | 10.37 | 10.77 | |
| Shell: start → dock on screen | 2.43 s | **2.16 s** | Q1b, W3, D13 |
| Shell: start → reveal | 2.60 s | 2.50 s | waited for a full-size wallpaper decode (F151) |
| **Reveal, from power-on** | 20.14 | 20.52 | |

On the four Desktop 31 boots so far with a slow HDD (identify ~1.13 s instead of ~0.84 s), `Run /init` came at ~1.53 s instead of ~1.03 s.

## AU · Desktop 31 0.2-14 · December 18

Boot `818bc30aa1d443d8b6baa8e50afefcff`. Power-on = kernel time + 7.457 s (firmware 6.709 + loader 0.748). Owner: desktop at 20.20 s on the stopwatch; the log puts the reveal at **19.72 s**. The 0.48 s gap is larger than usual (≤0.15 s on recent boots); the log value is used.

| Step | Kernel time | From power-on | Note |
|---|---:|---:|---|
| Kernel runs the boot image (`Run /init`) | 1.06 | 8.52 | HDD woke on time (identify 0.85 s) |
| Boot image: init → udev settled → hand-over | 1.08 → 1.87 → 1.94 | 9.40 | B3: settle 0.79 s |
| Splash first frame / input ready (box) | 2.61 / 2.66 | 10.11 | |
| Unlocked | 7.90 | 15.36 | box → unlocked 5.25 s (typing + key derivation) |
| Unlock unit finished / greetd started | 8.03 / 8.16 | 15.61 | U2: journal moved beside the login (8.05–8.21) |
| User service manager ready | 9.01 | | 548 ms (0.34 s on 0.2-12) |
| Shell started | 9.90 | 17.36 | greetd → shell 1.74 s |
| Shell: root built / cover / dock on screen | +0.74 / +1.25 / +2.17 | | 2 screen copies found again |
| **Reveal (wallpaper, bar, dock)** | **12.26** | **19.72** | shell start → reveal 2.36 s |

Earlier: 0.2-12 20.14 s, 0.2-13 20.52 s (slow HDD), 0.2-11 20.46 s.

---

## Related Documents

- [Investigation log](investigation.md) — Everything measured, changed and found, in the order it happened (findings F1–F153)
- [How I did it](how-i-did-it.md) — the laptop, the partitions, the test method
- [Documentation index](index.md) — every document and the reading order
