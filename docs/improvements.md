---
title: Desktop 31 improvements
category: design
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-17
updated: 2026-12-19
tags: [desktop-31, improvements, implementation]
related: [docs/hardware.md, docs/how-it-works.md, docs/pr-candidates.md]
depends_on: [docs/how-it-works.md]
reading_time: 43 min
---

# Desktop 31: every change, in detail

## Purpose

Every Desktop 31 change in detail: what it does, why, the evidence, its files and where it could go upstream. Start here to rebuild a change.

## Table of Contents

- [1. Design changes (Desktop 31 only)](#1-design-changes-desktop-31-only)
- [2. Omarchy changes (stock Omarchy could take these)](#2-omarchy-changes-stock-omarchy-could-take-these)
- [3. Display stack changes (0.2-4 to 0.2-6)](#3-display-stack-changes-02-4-to-02-6)
- [4. Measurement (test builds only, not in the video build)](#4-measurement-test-builds-only-not-in-the-video-build)
- [5. Found, not changed yet (to measure first)](#5-found-not-changed-yet-to-measure-first)

---
> File and package names below are Desktop 31's sources on the test laptop. They aren't published here; the descriptions are meant to be enough to rebuild each change. Hardware notes per change: [hardware.md](hardware.md).

Desktop 31 is stock Omarchy dev (commit `02e76235e`, the original's version) with our
boot changes on top. This file lists each change: what it does, why, the evidence,
where the code is, and where it could go upstream (pull request or issue). The
upstream summary is also in [docs/pr-candidates.md](pr-candidates.md#desktop-31-december-17).
Desktop 31's own security review and tasks (tampering, Secure Boot, the TPM; SEC1–SEC11):
SECURITY.md.
Numbers are from this laptop (ASUS GL752VW: i7-6700HQ, HD 530 + GTX 960M, SATA SSD,
laptop panel + HDMI monitor) unless marked VM.

**State words**: built → VM-tested → laptop-tested (one boot) → measured (timed boots) → PR/issue open → merged.
Nothing has been posted upstream; posting needs the owner's go-ahead.

Versions: 0.1 (December 16), 0.2-3 (December 17, first improvements), 0.2-4 (connector
fixes), 0.2-5 (A21 and measurement logs), 0.2-6 (splash from the boot image again, bar
first, helpers wait for the shell; packages omarchy-d31 0.2-5, omarchy-splashd 0.1.2-1.2,
omarchy-dev and omarchy-settings-dev 1.3, omarchy-d31-measure 0.2-2), 0.2-7 (December 18:
the boot-image splash dropped again, the main system's splash starts with systemd;
omarchy-d31 0.2-6), 0.2-8 (boot image without module loads, keyboard kept, cover grace,
hotplug rescan, thermald after the unlock; omarchy-d31 0.2-8, omarchy-dev 1.4, aquamarine
1.73), 0.2-9 (laptop panel first, the hand-over frame in the kernel's framebuffer,
thermald as stock; omarchy-d31 0.2-9, omarchy-splashd 0.1.2-1.3, omarchy-d31-measure 0.2-3),
0.2-10 (December 18: the shell's QML pre-compiled, the dock with the bar; omarchy-dev 1.5,
omarchy-qml-unit-cache 0.1), 0.2-11 (December 18: the boot logo kept, DP-2 probed once,
earlier hand-over, nothing before the splash, wallpaper, bar and dock together; omarchy-d31
0.2-11, omarchy-dev 1.6, linux-omarchy-i915-a21 7.3.6.17-2), 0.2-12 (December 18: timing marks only; omarchy-d31 0.2-12.1,
omarchy-qml-unit-cache 0.2, omarchy-d31-measure 0.2-4), 0.2-13 (December 18: USB devices out of
the boot image's settle and disks first, the HDMI content type set like Hyprland, the EGL
libraries in the warm-up, the shell's JavaScript pre-compiled; omarchy-d31 0.2-13.1,
omarchy-splashd 0.1.2-1.4, omarchy-qml-unit-cache 0.3), 0.2-14 (December 18: the wallpaper copies and
the after-start helpers work again, the journal moved off the login's path; omarchy-dev 1.7,
omarchy-d31 0.2-14).

---

## 1. Design changes (Desktop 31 only)

### D1. The system starts while the password is typed
- **What:** the system partition (sda5) is not encrypted; personal data lives on an
  encrypted volume (sda6, argon2id with the original's cost: 7 passes, 1 GiB, 4 threads).
  Services start before the password; the password only unlocks the private volume,
  which is mounted over `/home`, `/var/log`, password hashes and the other private
  paths (`pkg/private.list`).
- **Why:** stock Omarchy unlocks the whole disk in the initramfs, so nothing else can
  start until the password is typed.
- **Evidence:** 0.1 vs stock: the gain was eaten by a late password box (F134); 0.2
  shows the login starting 0.06 s after the unlock.
- **Files:** `pkg/unlock`, `pkg/generator`, `pkg/private.list`, `pkg/units/`.
- **Upstream:** an Omarchy **discussion/issue** ("start the system while the password is
  typed"), not a PR: it changes the disk layout and the security model. What had to
  move to the private volume, and why, is in [How it works](how-it-works.md#what-stays-encrypted).
- **State:** laptop-tested, measured (timings AI, AJ).

### D2. Splash in the real root, password through the stock plymouth shim
- **What:** `omarchy-d31-splash.service` runs Omarchy's splash daemon after udev's
  coldplug; the unlock asks through the stock plymouth shim, so the box is Omarchy's own.
  Plymouth's boot units are masked from the initramfs (`omarchy-d31` initcpio hook),
  as stock's splash hook does.
- **Why:** the system root has to be running for D1.
- **Evidence:** 0.1's first laptop boot hung with no password box because plymouth took
  the screen (F133); fixed in 0.1-6, laptop-tested since.
- **Files:** `pkg/initcpio-hook`, `pkg/initcpio-install`, `pkg/zz-omarchy-d31.conf`,
  `pkg/splash-prepare`, `pkg/units/omarchy-d31-splash.service`.
- **Upstream:** part of D1.
- **State:** replaced by D7 in 0.2-6, back in 0.2-7 with D9 (it starts with systemd).

### D3. Splash colors from the boot image (no wait for `/boot`)
- **What:** the splash reads its theme colors from the systemd-stub credential that the
  boot image already carries, copied to `/run/omarchy-splash/colors` by the initcpio
  hook; `/boot` is only a fallback.
- **Why:** in 0.1 the splash waited for `/boot` to be checked and mounted.
- **Evidence:** VM: the splash started at 7.14 s, before `/boot` mounted (7.83 s) (F134).
- **Upstream:** part of D1 (stock's splash runs in the initramfs and has no such wait).
- **State:** laptop-tested.

### D4. Splash hold ready while the password is typed
- **What:** the hold that keeps the splash picture for Hyprland starts once the splash
  shows (`omarchy-d31-hold.service` after the splash), with a 900 s cap in our copy of
  stock's `hold`, instead of after the unlock.
- **Why/evidence:** greeter 0.84 s → 0.07 s after the unlock (VM), 0.76 → 0.06 s on the
  laptop (timings AJ).
- **Upstream:** part of D1.
- **State:** measured.

### D5. `splash-ready` bug fix (our bug, 0.1–0.2-2)
- **What:** the splash unit is reported started only when the splash has drawn
  (`/run/omarchy-splash/ready`, waits up to 6 s); it no longer gives up when the
  session's pid file does not exist yet.
- **Why:** the hold found "no holdable display" and the console could flash before the
  desktop. Found in VM round 3 (F134).
- **Upstream:** none (Desktop 31 code).

### D6. Warmup while the password is typed
- **What:** `pkg/warm` reads the files the login needs into memory during the typing:
  Hyprland, Mesa, Qt QML modules and plugins, fonts and the font cache (+33 MB in 0.2).
- **Evidence:** finishes in ~1.2 s, well before the unlock (timeline 0.2-4: 5.10 → 6.28 s).
- **Note:** the list still has `uwsm` and Python. Omarchy dev no longer starts the
  session through uwsm (see A17/A18 below), so those reads are wasted (small).
- **Upstream:** part of D1.

### D7. Splash from the boot image again, password asked as the real root starts (0.2-6)
- **What:** Desktop 31's boot image keeps stock's `omarchy-splash` initcpio hook, so the
  splash starts in the initramfs right after the GPU driver, as on stock. The
  `omarchy-d31` hook now runs right after it (`pkg/zz-omarchy-d31.conf`): its late hook
  removes the stock units that would take the splash down before the login
  (`omarchy-splash-stop.service` and its wants links, the stock hold link), because on
  Desktop 31 the login waits for the private-data password, which the real root asks on
  this same splash. Desktop 31's own stop and hold units do that job after the unlock
  (D4). The real root's splash unit (D2) is skipped when the initramfs's splash is up
  (`pkg/splash-needed`, its `ExecCondition`).
- **Why:** 0.2-5's screen was black from the hand-over to the real root (logo gone at
  10.30 s by the owner's clock) until the real root's splash drew (~11.67 s): the real
  root started it only after udev's coldplug, and it set up input before its first
  frame. Stock's splash is up before the hand-over.
- **Needs K4:** stock splashd cannot answer a password request that comes from the real
  root after the switch (its paths point into the emptied initramfs). That is why D2 ran
  the splash in the real root in the first place.
- **Evidence:** VM rehearsal (0.2-6, model disk): screenshots every 0.5 s went straight
  from the firmware logo to the Omarchy splash with no black frame; splashd's first frame
  was in the initramfs (t=6.15), the password request reached it 0.05 s after the real
  root's ask started; a wrong password then the right one both behaved; the fallback unit
  logged "the splash from the boot image is up" and was skipped.
- **Files:** `pkg/zz-omarchy-d31.conf`, `pkg/initcpio-hook` (`run_latehook`),
  `pkg/splash-needed`, `pkg/units/omarchy-d31-splash.service`; checks in `update-d31.sh`
  (both hooks in the image, `omarchy-d31` after `omarchy-splash` in the run and late hook
  order).
- **Upstream:** part of D1. If stock Omarchy ever asks for a password from the real root
  (for example for a second encrypted volume), K4 is the piece it would need.
- **Laptop result (0.2-6, timings AM, F138): worse, reverted in 0.2-7.** With an
  unencrypted root the boot image hands over at once, so stock's late hook waited for the
  splash's `ready` (1.45 s: the HDMI monitor's first frame needed a full modeset, 1184 ms,
  which also blanked the panel). The hand-over then deleted the boot image's files while
  the splash was setting up input; it died, and the fallback started a new one. Password
  box +1.8 s compared with 0.2-5.
- **State:** laptop-tested, reverted.

### D9. Splash with systemd, password once a keyboard is known (0.2-7)
- **What:** `omarchy-d31-splash.service` no longer waits for udev's coldplug
  (`systemd-udev-trigger.service`): it starts with the real root, since i915 and
  `/dev/dri` come from the boot image. omarchy-splashd 1.2 draws before input set-up
  (K4 part 2, safe here: no hand-over follows). libinput adds the keyboard and touchpad as
  the real root's udev announces them (systemd triggers input devices first). `unlock
  --ask` waits for a keyboard udev has announced (`/run/udev/data/c13:*` with
  `ID_INPUT_KEYBOARD=1`, at most 3 s) before it asks, so no key typed into the box is
  lost; it logs `keyboard-known` or `keyboard-timeout`. The boot image has neither
  `omarchy-splash` nor `plymouth` (checked by `update-d31.sh`).
- **Why:** 0.2-5's black gap came from the splash waiting for the coldplug (+0.98 s) and
  for input (+0.38 s) before its first frame; D7's way around it lost time (above).
- **Evidence (VM):** splash unit with systemd at 7.04 s, first frame 7.23 s, input ready
  8.08 s, keyboard known and password asked 8.17 s; no black frame in screenshots every
  0.25 s.
- **Files:** `pkg/units/omarchy-d31-splash.service`, `pkg/unlock`,
  `pkg/zz-omarchy-d31.conf`, `update-d31.sh`.
- **Upstream:** part of D1.
- **State:** VM-tested.

### D8. Ask first, mount later (0.2-6)
- **What:** the unlock is split in two units. `omarchy-d31-ask.service` starts with the
  real root and waits for nothing (not `/boot`, not udev's coldplug, not the fallback
  splash unit): it asks on the splash and opens the private volume. The existing
  `omarchy-d31-unlock.service` mounts it after `local-fs.target` as before. The unlock
  script logs each step to the journal (`omarchy-d31: ask-start`, `device-ready`,
  `ask-splash`, `unlocked`, `mounted`, `done`) and copies splashd's timing lines from
  `/run/omarchy-splash/session.log` into the journal after the unlock (never the
  password).
- **Detail:** the volume is opened by `pkg/open-private`, which first pings the real
  root's udev (`udevadm control --ping`). device-mapper waits for udev to confirm a new
  volume; asking this early, udev may not be listening yet when a very fast typist
  submits. The ping returns at once once udev runs.
- **Why:** in 0.2-5 the unlock unit (the password request) started 1.75 s after the real
  root, behind `local-fs.target` and the `/boot` mount.
- **Evidence:** VM: `ask-start` and `ask-splash` in the same 0.1 s as the real root's
  early units (7.05 s); the mount step then ran in 0.33 s after the unlock.
- **Files:** `pkg/units/omarchy-d31-ask.service`, `pkg/units/omarchy-d31-unlock.service`,
  `pkg/unlock` (`--ask`), `pkg/open-private`.
- **Upstream:** part of D1.
- **State:** VM-tested.

### B1. The boot image loads no modules on its own (0.2-8)
- **What:** the omarchy-d31 initcpio hook puts an empty `/etc/udev/rules.d/80-drivers.rules`
  into the boot image, which hides udev's own rule, so udev's coldplug in the boot image
  loads no modules. i915 still comes from MODULES (A14, `i915.async_probe=1`). The main
  system's udev loads everything else as before.
- **Why:** i915 probes asynchronously, but any module that loads while that probe runs
  waits for it (`do_init_module()` → `async_synchronize_full()`). On boots where the
  empty DP-2 port's hotplug pin floats (A15), i915's first probe of all connectors takes
  ~1.3 s (i915 ready 1.78 s → console framebuffer 3.07 s). In the boot image, udev was
  loading `intel-lpss` (touchpad I²C controller) and `sr_mod` (DVD drive); both finished
  right after the framebuffer (3.096 / 3.112), and `udevadm settle` waited for them, so
  the hand-over came at ~3.4 s instead of ~2 s. The original has the same 1.3 s on such
  boots (05:51 boot: 1.59 → 2.89) and 0.23 s on others.
- **Safety:** everything the boot image needs here is built into the kernel (SATA `ahci`,
  `sd_mod`, `btrfs`, `atkbd`, `i8042`, `usbhid`, `hid_generic`, `xhci_pci`);
  `update-d31.sh` stops if any of them is a module.
- **Expected:** on boots where DP-2's pin floats, the main system starts ~1.3 s sooner and
  the splash and password box come as soon as i915 has finished (~1 s sooner); no change
  on boots where the pin is quiet.
- **Files:** `pkg/initrd-80-drivers.rules`, `pkg/initcpio-install`, `update-d31.sh`.
- **Upstream:** stock Omarchy unlocks in the boot image, which waits for the password
  anyway, so this matters less there. The root cause (a floating hotplug pin costing
  1.3 s in i915's first probe) is A15, an issue for the i915 maintainers.
- **State:** VM-tested (the VM boots without module autoloading; no i915 there).

### K5. Keyboards known at once after the hand-over (0.2-8)
- **What:** the boot image gets `60-input-id.rules` (which the stock image lacks, so it
  never sets `ID_INPUT_KEYBOARD`) and a rule that marks keyboards `db_persist`, so their
  udev records survive mkinitcpio's `udevadm info --cleanup-db`.
- **Why:** the password box waits until udev has announced a keyboard (D9). After the
  hand-over the main system's udev found the keyboard again from scratch: 0.36 s after
  the splash's first frame on the laptop (0.2-7: frame 4.04, keyboard 4.40).
- **Evidence (VM):** `keyboard-known` at the same moment as `ask-start`.
- **Files:** `pkg/initrd-99-keyboard.rules`, `pkg/initcpio-install`.
- **Upstream:** part of D1 (only matters when the real root asks for a password).
- **State:** VM-tested.

### T1. thermald starts after the unlock (0.2-8)
- **What:** a drop-in orders `thermald.service` after `omarchy-d31-unlock.service`.
- **Why:** the same key derivation (argon2id, time cost 7, 1 GiB, 4 threads) takes 2.1 s
  in a boot image and 2.82–2.91 s in a running system (F61); Desktop 31's unlock runs in
  the running system and took 2.85 s (0.2-7). thermald (started at 5.73 s, during the
  typing) is the main suspect: it is the one power-related service that runs before the
  unlock, and on a stock install it starts only after it.
- **Files:** `pkg/dropins/thermald.service.d/omarchy-d31.conf`.
- **Upstream:** none (Desktop 31 ordering).
- **State:** laptop-tested, no gain: Enter → unlocked took 2.86 s (0.2-7: 2.85 s, F141).
  **Reverted in 0.2-9** (the drop-in is kept in `retired/thermald.service.d-T1-0.2-8`).

### M2. Time marks in the boot image (0.2-8, measurement)
- **What:** `init` (before MODULES), `modules-loaded`, `udev-settled` (new hook
  `omarchy-d31-mark` after udev), `root-mounted`, `handover`, from `/proc/uptime` into
  `/run/omarchy-d31/initrd-times`; `splash-prepare` copies them into the journal as
  `omarchy-d31 initrd:` lines.
- **Why:** the boot image's ~1.5 s wait was invisible in the logs.
- **State:** VM-tested.

### D10. The hand-over frame in the kernel's framebuffer (0.2-9)
- **What:** at the fast hand-over, omarchy-splashd copies its last frame into each fbdev
  framebuffer of the card it drew on (`/dev/fbN` whose device is the card's), external
  displays first and the internal panel last, over a fill of the frame's corner colour.
  Only frames without the password field (the phase after the unlock); 4 ms in the VM.
- **Why:** between the splash's hand-over and Hyprland taking the device (1.2–1.3 s on
  the laptop) no program is DRM master. In that state the kernel's fbdev emulation takes
  the displays back on a hotplug event or on the device's last close and shows its own
  framebuffer, which is black (fbcon's take-over is deferred, nothing ever drew in it).
  Hyprland then adopts that black picture and keeps it until the startup cover: the
  owner saw the splash go dark at ~20.6 s and "come back" with the cover at 22.9 s
  (0.2-8, and 0.2-6 the same way; F141).
- **Evidence (VM, two rehearsal boots with test hooks that stop the hold 2 s after the
  hand-over, so the device's last close happens, and start Hyprland 6–8 s late):**
  - with the paint, every frame showed the splash until the cover;
  - control: the same, then `/dev/fb0` zeroed 3 s after the take-back: 15 black frames
    until Hyprland's cover, then the desktop. So the screen was showing the fbdev
    framebuffer after the take-back, and what it showed was the paint.
- **Files:** `improvements/omarchy-splashd-internal-first-and-fbdev.patch` (`drm_paint_fbdev`),
  `improvements/omarchy-splashd.PKGBUILD` (0.1.2-1.3).
- **Upstream:** **omacom/omarchy-splashd PR** (S6 in pr-candidates): stock dev has the
  same gap (the splash stops when the display manager starts and Hyprland takes over
  "a second or two after", docs/boot-splash.md); any hotplug in it blacks the screens.
- **State:** VM-tested; the laptop's hotplug cause is confirmed by the next boot's logs.

### D11. Password field after the laptop panel's first frame (0.2-9)
- **What:** omarchy-splashd draws its first frame on the internal panels only, writes
  "ready", sets up input and reads the password request; the external displays get their
  first frame from the main loop right after (with the field already up on the panel).
  Without an internal panel, every display first, as before.
- **Why:** the field waited for the first frame on every display. On boots where the
  splash starts early, the HDMI monitor's first frame took 1.24 s (0.2-8) and 1.29 s
  (0.2-6), against ~0.06 s when it starts later (0.2-5, 0.2-7). 0.2-8's box came at 12.57 s,
  0.8 s later than 0.2-7's.
- **Expected:** the field ~1.2 s sooner on such boots. If that HDMI frame also resets the
  laptop panel (the owner's report suggests it: splash, dark, splash again), the panel
  may blink once after the field appears; keystrokes typed meanwhile are kept.
- **Files:** same patch (`drm_present_internal`, `drm_all_set`, `main.c`).
- **Upstream:** **omacom/omarchy-splashd PR** (S7).
- **State:** built; the VM has no internal panel (its path there is unchanged and passed).

### B2. The boot image waits only for the devices already there (0.2-11)
- **What:** a Desktop 31 copy of mkinitcpio's `udev` hook, `omarchy-d31-udev`, takes its
  place in the hook list (`zz-omarchy-d31.conf`). Same files and early/cleanup hooks; its
  run hook ends with `udevadm trigger --action=add --type=devices --settle` instead of
  `udevadm trigger …` followed by `udevadm settle`.
- **Why:** `udevadm settle` waits until udev's queue is empty, so the hand-over also waited
  for every device that appeared after the trigger. 0.2-10 on the laptop: modules-loaded
  1.24 s, settled 2.28 s, hand-over 2.35 s; the root disk had been there since 0.89 s and
  both keyboards since 1.05 s, while the webcam, USB microphone and mouse enumerated until
  1.96 s and the GPU's connector events came after. `trigger --settle` waits only for the
  events of the devices present when it runs (systemd's own initramfs waits for no settle
  at all).
- **Kept:** the keyboards are present at the trigger, so their records still survive the
  hand-over (K5). The root is found by `blkid` (`resolve_device`), not by a udev link.
- **Drift check:** the install hook warns when mkinitcpio's `hooks/udev` no longer has
  the 42.2 checksum it was copied from (the update log shows the warning).
- **Expected:** the main system starts up to ~1 s sooner; the splash still needs i915's
  first connector probe (see K7), so the password box gains less than that.
- **Evidence (VM):** the update built the image with `omarchy-d31-udev` in place of `udev`
  (early: omarchy-d31 omarchy-d31-udev; cleanup: omarchy-d31-udev omarchy-d31), and the
  model booted. The VM has no late USB devices, so it shows no gain (0.56 s from
  modules-loaded to settled, 0.51 s before).
- **Files:** `pkg/initcpio-udev-hook`, `pkg/initcpio-udev-install`, `pkg/zz-omarchy-d31.conf`.
- **Upstream:** **mkinitcpio issue/MR** (B2 in pr-candidates): the busybox `udev` hook
  could settle only the triggered events.
- **Laptop (0.2-11, F147):** no gain: settled 1.02 s after the modules (1.04 s before). A
  device present at the trigger takes ~1 s to process; the cause is not known yet. Kept
  (harmless), but not a PR candidate until the cause is found.
- **State:** laptop-tested, no gain.

### D12. Nothing runs before the splash (0.2-11)
- **What:** the splash unit runs the session script directly: no `ExecCondition`
  (`splash-needed`, bash) and no `ExecStartPre` (`splash-prepare`, bash).
  - The keyboard settings (`default/splash/layouts /etc/vconsole.conf`) are built into the
    boot image by the `omarchy-d31` install hook, as stock's `omarchy-splash` hook builds
    them into its own; the run hook copies them to `/run/omarchy-d31/vconsole.conf`.
  - The session sources `session-prepare`, which keeps the two old fallbacks (colors from
    `/boot`, keyboard settings built at boot) for an image without them, and puts busybox's
    applets (`/usr/lib/omarchy-d31/bb/`: readlink, cat, sed, touch, rm, chmod, head, mkdir)
    first in `PATH`. In the main system `ash` ran GNU readlink, cat and sed as separate
    programs read from disk; busybox's are forks of the shell's own binary, already in
    memory. splashd itself gets the unit's `PATH` back.
  - `splash-ready` is busybox `ash`, not bash, and copies the boot image's time marks into
    the journal (`splash-prepare` did).
  - The generator (`/bin/sh`, run before any unit) is gone: the boot image's hook already
    masks plymouth's boot splash in `/run/systemd/system`.
- **Why:** 0.2-10 on the laptop: the splash unit started at 3.01 s, the session printed
  "drawing on" at 3.54 s and splashd started at 3.88 s (0.86 s in all; 0.135 s in 0.2-9).
  Everything early was slow on that boot (Remount Root 0.75 s instead of 0.05 s); fewer
  programs to load is what the splash can control.
- **Evidence (VM, same disk copy):** unit start → splashd start 1.43 s, 0.2-10 1.90 s;
  the password box came up and the model unlocked.
- **Files:** `pkg/units/omarchy-d31-splash.service`, `pkg/splash-ready`, `pkg/PKGBUILD`
  (session generation, `session-prepare`, `bb/`), `pkg/initcpio-install`, `pkg/initcpio-hook`;
  retired: `retired/0.2-11/{generator,splash-needed,splash-prepare}`.
- **Upstream:** none (stock starts the splash from the boot image, where busybox's applets
  are built in).
- **Laptop (0.2-11, F147):** splashd started 0.45 s after systemd (1.41 s on 0.2-10);
  password box at 10.56 s from power-on, 0.87 s sooner.
- **State:** laptop-tested.

### D13. The splash sets the HDMI content type like Hyprland (0.2-13)
- **What:** before its first modeset, omarchy-splashd also sets each connector's
  "content type" property to Graphics, next to the max bpc, colorspace, HDR and VRR values
  it already matches to aquamarine's defaults.
- **Why (F149):** aquamarine sets "content type" to Graphics on every connector that has it
  (`Output.hpp`: `contentType = DRM_MODE_CONTENT_TYPE_GRAPHICS`); the console and the splash
  left it at the kernel's "No Data". On HDMI it changes one bit of the AVI infoframe (IT
  content), and i915 can only apply that with a full modeset: on 0.2-12 the kernel log
  shows Hyprland's first HDMI commit at 10.185 s as `fastset requirement not met in avi
  infoframe` (expected `itc: No Data`, found `itc: IT Content` in i915's naming), three
  times over (test commits), with the PLL reallocated. The monitor resyncs, so this is the
  HDMI blackout around the reveal (parked earlier), and it kept Hyprland busy while the
  shell waited 0.31 s for its first reply.
- **Trade-off:** the HDMI monitor's one full modeset moves to the splash's first frame
  (during the password, after the laptop panel's field is up, D11) instead of at the
  reveal.
- **Expected:** Hyprland's first HDMI commit a fastset: no blackout at the reveal, and the
  shell's first round trip shorter (up to ~0.3 s).
- **Evidence (VM):** builds and runs; the VM's virtual GPU has no "content type" property.
- **Laptop (0.2-13, F151):** Hyprland's first HDMI commit (10.72 s) was a fastset; the full
  modeset moved to the splash (3.28 s, during the password). The shell's first Wayland
  round trip took 200 ms (308 ms). The owner saw nothing unusual.
- **Files:** `improvements/omarchy-splashd-content-type.patch`,
  `improvements/omarchy-splashd.PKGBUILD` (0.1.2-1.4).
- **Upstream:** **omacom/omarchy-splashd PR** (D13 in pr-candidates; with K2).
- **State:** laptop-tested.

### W2. The shell's pre-compiled code in the warm-up (0.2-11)
- **What:** `warm` also reads `/var/cache/omarchy-qml-unit-cache/` and the library that
  hands it to Qt (Q1), at idle I/O priority while the password is typed.
- **Why:** the shell maps those units first thing after the password; the warm-up
  finished ~3 s before the unlock on 0.2-10's boot, so this costs nothing on the path.
- **Files:** `pkg/warm`. **Upstream:** none (Desktop 31 only). **State:** VM-tested.

### B3. The boot image no longer waits for USB devices; disks sent first (0.2-13)
- **What:** the device trigger in `omarchy-d31-udev` is now
  `udevadm trigger --action=add --type=devices --subsystem-nomatch=usb
  --prioritized-subsystem=block,input --settle`.
- **Why (0.2-12 laptop trace, F149):** every device was done by 1.67 s except two groups.
  - **USB, until 2.22 s:** udev's `usb_id` reads the root hub's product, manufacturer and
    serial. Those sysfs files take the USB device lock (`usb_string_attr`), which the hub
    thread holds while it connects new ports one after another (USB keyboard by 0.91 s,
    webcam, microphone, then the mouse until 2.19 s). So the root hub's event (1.59 →
    2.19 s) and all 40 events below it waited for the last USB device.
  - **The hard disk, until 1.86 s:** the trigger sent the disks last (1.59 s), and the
    HDD's probe took 0.21 s (`sdb1` 0.06 s more).
- **How it keeps working:**
  - No coldplug events for subsystem `usb`. The keyboards' `input` and `hid` devices are
    their own subsystems, so they are still triggered and no longer wait behind the hub
    (their records still survive the hand-over, K5). This image loads no modules, and the
    main system's udev triggers every device again.
  - Disks are sent first, as `systemd-udev-trigger.service` does, and still waited for:
    the root is resolved through udev's `/dev/disk/by-uuid` link; without it, `blkid`
    probes every disk, the HDD included.
- **Rejected along the way (VM, F150):** triggering disks in a separate run before the
  others, without waiting. Their SCSI parents, queued after them, wait for the disk probes
  (udev keeps parent and child events in order), so the settle still waited for them.
- **Expected:** settle ~1.67 s instead of 2.22 s (kernel time); the password box up to
  ~0.5 s sooner.
- **Evidence (VM):** disks sent first (6.54 s, right after the subsystems), model booted,
  unlocked, desktop and menus work. The VM has no USB devices, so the USB part is
  untested there. Its emulated disk probes slow down while the other events run (settle
  0.49 s vs 0.31 s on 0.2-12's rehearsal); the laptop's HDD wait is I/O, not CPU, so the
  laptop's udev trace decides.
- **Laptop (0.2-13, F151):** init → settled 0.81 s (1.17 s on 0.2-12). On that boot the HDD
  woke slowly, so the kernel ran the boot image 0.5 s later and the gain did not show in the
  total.
- **Files:** `pkg/initcpio-udev-hook`. **Upstream:** U1 in pr-candidates (the USB lock).
- **State:** laptop-tested.

### W3. The EGL libraries in the warm-up (0.2-13)
- **What:** `warm` also reads Mesa's and NVIDIA's EGL libraries and glvnd's vendor files.
- **Why (F149):** the shell's first `dlopen` of `libnvidia-eglcore` took 110 ms of disk
  reads on the laptop; glvnd loads every vendor's EGL into the shell (A8 points only
  Hyprland itself at Mesa and gives its apps every vendor back). `libEGL_mesa` 55 ms.
- **Laptop (0.2-13, F151):** `dlopen libnvidia-eglcore` 9 ms (110 ms).
- **Files:** `pkg/warm`. **Upstream:** none. **State:** laptop-tested.

### U2. The journal moves to disk after the unlock, outside the login's path (0.2-14)
- **What:** `journalctl --flush` (and the `/var/log` tmpfiles step before it) moves from the
  unlock script to `omarchy-d31-journal.service`, which the unlock unit pulls in and which
  runs after it. greetd still waits only for the unlock unit.
- **Why (F151):** on 0.2-13's laptop boot the flush held the unlock unit, and the login,
  0.59 s (0.09–0.22 s on the other boots). The journal needs no flush before the login;
  entries logged meanwhile stay in RAM and are flushed with the rest.
- **Evidence (VM):** greetd started 0.1 s after the unlock unit while the flush ran another
  1.25 s beside it.
- **Files:** `pkg/journal-to-disk`, `pkg/units/omarchy-d31-journal.service`, `pkg/unlock`,
  `pkg/units/omarchy-d31-unlock.service`. **Upstream:** none (Desktop 31 only).
- **Laptop (0.2-14, F152):** greetd started 0.12 s after the unlock; the journal move ran beside it (0.15 s).
- **State:** laptop-tested.

---

## 2. Omarchy changes (stock Omarchy could take these)

Each is byte-identical to the change tested on the original system; the full write-ups
and earlier measurements are in [docs/pr-candidates.md](pr-candidates.md).

| # | Change | Package in D31 | Upstream | Evidence |
|---|---|---|---|---|
| A2 | Login wallpaper decode starts at once (no `readlink` / `magick identify` wait) | omarchy-dev 1.1+ | Omarchy PR | F17, stock cold A/B |
| A2b | Screen-sized wallpaper copies for the login (`bin/omarchy-background-startup-copy`) | omarchy-dev 1.1+ | Omarchy PR | VM: copy used each boot; laptop 0.2-3: 2 copies; **0.2-4: 0 copies** (why: next timeline lists them) |
| A2d | Decode the login wallpaper once (scale change reload) | omarchy-dev 1.1+ | Omarchy PR | pr-candidates A2d |
| A5 | Lock preload without a stray full-size decode | omarchy-dev 1.1+ | Omarchy PR | 140–190 ms per login |
| A7 | NVIDIA kept out of the boot image when the NVIDIA GPU drives no display | omarchy-settings-dev 1.1+ | Omarchy PR (related: #16848, comment draft `prs/omarchy/comment-16848-draft.md`) | image 212 → 40 MB, loader 2.58 → 0.73 s, kernel 4.74 → 2.97 s (AI → AJ) |
| A7b | nvidia-uvm not loaded by systemd-modules-load (udev already loads NVIDIA) | `/etc/modules-load.d` link | Omarchy PR (with A7) | sysinit stopped waiting ~1.76 s (original) |
| A8 | Hyprland uses Mesa's EGL on offload hybrids (`default/hypr/hybrid-egl.lua`) | omarchy-settings-dev 1.1+ | Omarchy PR | −0.24 s (TEST 3) |
| A14 / A14b | i915 loaded from the initramfs; `i915.async_probe=1` | `/etc/mkinitcpio.conf.d`, `/etc/cmdline.d` | Omarchy PR (mixed results on the original) | i915 ready 3.48 s (0.2-3) |
| S1 | Bar first: after the reveal, the shell registers the bar's widgets and lets the bar draw before the deferred start-up (services, panels, plugin watcher, app scans) | omarchy-dev 1.3 | Omarchy PR | below |
| O1 | Session helpers wait for the shell to finish starting instead of `sleep 2` (`omarchy-shell-wait-startup`) | omarchy-dev 1.3 + omarchy-settings-dev 1.3 | Omarchy PR (with S1) | below |

### S1. Bar first (0.2-6)
- **What:** `shell/shell.qml` keeps `startupDeferring` true past the reveal while the bar
  settles (`barSettling`). When the intro releases, it flushes the queued widget
  registrations at once and checks every 16 ms: the bar reports `drawn()`, no widget
  component is still compiling or queued, and the number of visible widget slots has not
  changed for three checks; at most 90 checks (~1.5 s). Then the deferred start-up runs as
  before (`flushDeferredStartup`). A shell restarted inside a running session (no intro)
  settles at once.
- **Why:** everything runs on the shell's one thread. In Desktop 30 / 0.2-5 the deferred
  start-up ran 50 ms after the reveal, between the bar's two widget batches: batch 1
  (8 widgets) 407 ms, services (dock, idle, overlays) 192 ms, panels 13 ms, a 143 ms wait,
  then batch 2 (9 widgets) 215 ms (Astra's Desktop 30 data, F130). On 0.2-5 the bar showed
  nothing for 1.94 s after the reveal, then all its widgets at once (F136).
- **Evidence (VM, software rendering):** widget batches 1, 3 and 14 registered and the bar
  drew 10 of 18 slots 1.88 s after the reveal; it settled 0.21 s later, and the deferred
  start-up (services and panels) began after that. Laptop numbers come from the next
  timing boot.
- **Risks:** the plugin scan the bar needs runs before the reveal, as before; only the
  watcher for later changes starts after the bar. A widget that registers after the bar
  settles still appears, just later. The cap keeps a bar that never settles from holding
  back the dock and the rest for more than ~1.5 s. In the VM the bar drew 10 of 18 slots
  (no battery, Wi-Fi or Bluetooth there); the laptop's 0.2-5 boot drew 12 of 18, and the
  next laptop boot shows whether all 12 still draw.
- **Files:** `improvements/bar-first-omarchy-dev.patch` (with O1's script).
- **Upstream:** **Omarchy PR** ("draw the bar before the deferred services"), with the
  Desktop 30 / 0.2-5 batch timings and the laptop's 0.2-6 timing.
- **State:** VM-tested.

### S5. The startup cover waits up to 2 s for Hyprland (0.2-8)
- **What:** in `shell/services/BackgroundIntro.qml` the cover's grace timer goes from
  250 ms to 2 s.
- **Why:** Omarchy dev's Hyprland keeps the splash picture on every monitor until the
  overlay layer `omarchy-background` (the shell's startup cover) is mapped, 5 s at most.
  If the cover's panels are not presented within the grace, the shell reveals without
  them; then nothing releases the hold and the finished desktop stays hidden until the
  5 s timeout. 0.2-7 on the laptop: a hotplug rescan blocked Hyprland 0.64 s while the
  shell started, the grace ran out (`startup-cover-ready grace=true`), and the desktop,
  ready at 21.05 s, became visible at 24.31 s (F139).
- **Evidence (VM):** `startup-cover-ready grace=false`, reveal through the cover.
- **Files:** `improvements/cover-grace-omarchy-dev.patch` (omarchy-dev 1.4).
- **Upstream:** **Omarchy PR (bug in stock dev)**, S5 in pr-candidates: any compositor
  stall over ~250 ms during the shell's start costs the full 5 s.
- **State:** VM-tested.

### O1. Session helpers wait for the shell (0.2-6)
- **What:** when the deferred start-up is done, the shell touches
  `$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/shell-startup-complete`. New
  `bin/omarchy-shell-wait-startup` waits for that file (checks every 50 ms, at most 8 s;
  outside a Hyprland session it falls back to `sleep 2`). `default/hypr/autostart.lua`
  starts the browser prewarm, drive automount and post-boot hooks after it instead of
  `sleep 2`. `omarchy-powerprofiles-init` keeps its `sleep 1.5`.
- **Why:** on this laptop `sleep 2` after Hyprland's start landed in the middle of the
  bar's loading: Chrome's prewarm started 0.39 s before the reveal in 0.2-5 and its
  process 0.64 s after it (F136).
- **Evidence (VM):** shell `deferred-start end` 112.04 s, automount 112.09 s, prewarm
  112.10 s, post-boot hook 112.13 s: all after the shell, none during the bar.
- **Files:** `improvements/bar-first-omarchy-dev.patch` (the shell's marker and the
  script), `improvements/wait-shell-omarchy-settings-dev.patch` (autostart.lua).
- **Upstream:** **Omarchy PR** together with S1 (the marker is the "startup complete"
  signal the measurement section asked for). On a fast machine the shell finishes before
  2 s, so the helpers would start sooner than today; on a slow one they stop competing
  with the bar.
- **State:** VM-tested.

### S8. The dock starts with the bar (0.2-10)
- **What:** in `shell/shell.qml`, the bar-first settle timer starts the dock as soon as
  no bar widget is still compiling or queued (all registered, so built), through
  `_syncServices()` with `omarchy.dock` counted as start-up critical from then on. The
  other deferred services still wait for the bar to settle.
- **Why:** with S1 the dock started with every other deferred service after the bar had
  settled: 0.05 s of settle checks after the bar's last change, then 0.27 s of service
  start. The owner saw the full bar at 21.89 s and the dock at 22.45 s (0.2-9, F143).
- **Evidence (VM):** `dock-with-bar` 6 ms after the last widget batch was registered,
  1.9 s before `bar-settled` and the other services (software rendering, so slow).
- **Files:** `improvements/dock-with-bar-omarchy-dev.patch`; marker in
  `improvements/measure3-omarchy-dev.patch` (omarchy-dev 1.5).
- **Upstream:** **Omarchy PR** with S1/S3 (S8 in pr-candidates).
- **State:** VM-tested.

### S9. Wallpaper, bar and dock appear together (0.2-11)
- **What (omarchy-dev 1.6):**
  - `shell.qml`: once the bar's widgets are all built and registered while the intro is
    still up, the dock starts right away (`startDockWithBar()` from
    `flushWidgetRegistrations`), not after the reveal. `dockReadyForReveal()` is true when
    the dock plugin is off, or once the dock is on screen.
  - `Dock.qml` / `DockWindow.qml`: each dock window counts the frames it has drawn since
    it was shown; `Dock.presented` is true once every screen has its window and each shown
    one has drawn a frame.
  - `BackgroundIntro.qml`: when everything else is ready to reveal, the reveal waits for
    `dockReadyForReveal()`, 600 ms at most.
- **Why:** the owner prefers the three to come up together. On 0.2-10 the wallpaper and the
  full bar came together at +4.37 s after the unlock and the dock 0.26 s after them
  (13.46 → 13.72 s), because the dock only started after the reveal.
- **Cost:** none in the common case: the dock is built while the reveal is still waiting
  for the wallpaper's frames. If the dock is not ready, the wallpaper waits up to 600 ms.
  On a boot where the bar's widgets are not built before the reveal (the VM), the dock
  cannot be ready and the cap is reached.
- **Evidence (VM):** `dock-wait start`, `dock-wait cap` 0.14 s later (the VM builds the
  bar after the reveal), `dock-presented` once the dock showed; desktop, bar and dock fine.
- **Files:** `improvements/s9-together-omarchy-dev.patch`; omarchy-dev 1.6 is built from
  the original package with `improvements/omarchy-dev-1.6-full.patch` (1.5's changes plus
  S9, checked file by file against 1.5).
- **Upstream:** **Omarchy PR** (S9 in pr-candidates), with S1/S8.
- **Laptop (0.2-11, F147):** the dock was on screen 0.27 s before the reveal; the
  wallpaper, the bar and the dock appeared in one frame at 20.46 s (no cap). Unlock →
  wallpaper 4.48 s (0.2-10: 4.37 s, within boot-to-boot variation); unlock → whole
  desktop 4.48 s (0.2-10: ~4.63 s).
- **State:** laptop-tested.

### Q1. The shell's QML pre-compiled (Quickshell, 0.2-10)
- **What:** a new package, `omarchy-qml-unit-cache`:
  - `omarchy-qml-unit-cache-build` compiles every `.qml` under `/usr/share/omarchy/shell`
    with Qt's own compiler (`qmlcachegen --only-bytecode`, 159 files in ~2 s) into
    `/var/cache/omarchy-qml-unit-cache/`, with an index of each source's size and
    modification time. A pacman hook runs it whenever the shell or `qmlcachegen` changes;
    the package's install script and `update-d31.sh` run it too.
  - `omarchy-qml-unit-cache.so` registers a Qt unit-cache hook (`QQmlPrivate::
    RegisterQmlUnitCacheHook`, the mechanism behind qmlcachegen's ahead-of-time units).
    Qt asks it for every QML document's URL before loading it; it answers for the shell's
    `qs:@/qs/…`, `qs:/usr/share/omarchy/shell/…` and `file:` URLs with the pre-compiled
    unit (mmapped), but only while the source still has the recorded size and
    modification time. Qt still checks the unit's format version and still resolves
    types and builds its caches; only parsing and code generation are skipped. Anything
    else compiles from source as before.
  - `omarchy-launch-shell` (omarchy-dev 1.5) starts quickshell through
    `env LD_PRELOAD=… OMARCHY_QML_UNIT_CACHE=…` when the library and the index exist. The
    library acts only in a process named `quickshell`/`qs` started with `-p` on the
    index's root, and removes `LD_PRELOAD` from its environment at once.
- **Why:** Quickshell loads its configuration through its own `qs:` URL scheme, and Qt
  keeps compiled QML on disk only for `file:` and `qrc:` URLs, so the shell is parsed
  and compiled again on every start (Quickshell's own note in `src/launch/launch.cpp`;
  `~/.cache/quickshell/qmlcache` holds 1 `.qmlc` for 159 QML files). On the laptop, when
  the wallpaper appeared none of the bar's widgets had finished compiling (F143).
- **Evidence (VM, KVM on this laptop's CPU, three uncached and three cached shell starts
  of the same tree):**
  - the bar's widget components ready 3.46 / 3.53 / 3.79 s after start uncached,
    2.02 / 1.70 / 2.05 s cached (~1.5 s sooner);
  - "Configuration Loaded" 0.58–0.68 s uncached, 0.40–0.50 s cached;
  - the same warnings and errors in both;
  - rehearsal boot of the model disk: `159 units for /usr/share/omarchy/shell`, after
    30 s `128 documents from pre-compiled units, 0 not pre-compiled, 0 changed since`;
    desktop, bar, dock, menu and keybinding sheet work;
  - fallback: one file touched after the build → `plugins/bar/Bar.qml changed after it
    was compiled: compiling it from source`, the other 127 from the cache, no errors;
  - the preloaded shell's child processes have no `LD_PRELOAD`.
- **Files:** `improvements/omarchy-qml-unit-cache/` (source, build script, hook, PKGBUILD),
  `improvements/unit-cache-launch-omarchy-dev.patch` (omarchy-dev 1.5).
- **Upstream:** **Quickshell PR** (Q1 in pr-candidates): the same hook inside
  Quickshell's launch code, with the units compiled and saved at run time (or by a
  `qs` subcommand), would give every Quickshell configuration a compiled-code cache. The
  preload is a Desktop 31 stand-in that keeps Omarchy's quickshell binary unchanged.
- **State:** laptop-tested (0.2-10, F145: the bar's widgets ready with the wallpaper).

### Q1b. The shell's JavaScript pre-compiled too (unit cache 0.3, 0.2-13)
- **What:** the cache builder also compiles the shell's `.js` and `.mjs` files (50), and
  the library answers Qt's lookup for them. 209 units instead of 159.
- **Why (F148, F149):** Qt asks the same hook for scripts: `QQmlTypeLoader::getScript` →
  `finalizeBlob` → `QQmlMetaType::findCachedCompilationUnit`, the same path as QML
  documents (Qt 6.12.1 source). Q1 answered only for `.qml`, so 53 script loads went
  through the compiler at every start.
- **Evidence (VM rehearsal):** after 30 s `181 documents from pre-compiled units, 0 not
  pre-compiled, 0 changed since` (128 with Q1 alone); the app search (`AppSearch.js`)
  works; the shell's warnings are the same 8 kinds as on 0.2-12's rehearsal.
- **Files:** `improvements/omarchy-qml-unit-cache/` (0.3).
- **Laptop (0.2-13, F151):** 179 documents served, 53 of them scripts; the dock on screen
  2.16 s after the shell started (2.43 s).
- **Upstream:** part of the Quickshell PR (Q1).
- **State:** laptop-tested.

Not carried into Desktop 31: A1/A4 (stock dev already defers plugins), A6/A22 (made
obsolete by the December 13 splash), A20 (replaced by A21), Astra's Desktop 30 shell
changes (no measured gain, F130).

---

## 3. Display stack changes (0.2-4 to 0.2-6)

### K1 (A21). Kernel: a max bpc change that leaves the pipe unchanged is a fastset
- **What:** in `intel_atomic_check()`, a CRTC whose only connector change is the
  connector's "max bpc" property (same connectors, encoders, link status, color format,
  and nothing flagged by the driver before) is checked as a mode change, so i915's
  fastset check decides; an unchanged pipe skips the full modeset.
- **Why:** Omarchy's splash daemon sets "max bpc" 12 → 8 before its first frame (to match
  Hyprland's 8 and avoid a modeset after the unlock). The DRM core treats any max bpc
  change as a connector change, so i915 does a full modeset: on this eDP panel a
  power-off/on with its delays.
- **Evidence:** 0.2-4 timeline: splashd's first frame on the laptop panel spent **1162 ms
  in the property step** (HDMI: 120 ms). On the original (December 6, kernel -11) A21
  brought the password box **0.95 s** sooner, and drm.debug confirmed a fastset in the
  splash and in Hyprland (F51, F52).
- **Files:** `improvements/linux-omarchy-i915-a21/` (PKGBUILD, `build-i915.sh`, the patch;
  same patch as `prs/linux/A21-i915-max-bpc-only-change-fastset.patch`). Package
  `linux-omarchy-i915-a21 7.3.6.17-1`: i915 for 7.3.6-17 in `updates/`, which depmod and
  the boot image prefer.
- **Build check:** the same tree built without A21 has a `.text` section byte-identical to
  the installed i915 (srcversion differs only because of the `M=` build).
- **Upstream:** (1) **omarchy-pkgs PR**: add it to linux-omarchy's i915 patches (Omarchy
  already carries 04xx i915 patches); (2) **intel-gfx / dri-devel patch** (the general
  fix; prior discussion and a related out-of-tree patch are listed in F48 and
  `proposals/history/proposal-max-bpc-fastset.md`); (3) an **omarchy-splashd issue** that
  explains the 1.1 s cost of lowering max bpc on i915 eDP panels until (1) or (2) lands.
- **Caveat:** unsigned test module; the kernel loads it with a taint flag (module
  signatures are not enforced without Secure Boot).
- **Result (0.2-5, timings AL):** the panel property step fell from 1162 ms to 34 ms (HDMI 45 ms); reveal 1.39 s sooner than 0.2-4, full bar ~1.7 s sooner by the owner's clock (24.8 → 23.06 s). The out-of-tree module taints the kernel (unsigned); the upstream form is a patch in Omarchy's kernel package.
- **State:** measured (one timed boot).

### K2. omarchy-splashd: read the kernel's kept connector state at start
- **What:** at start, `probe_card_outputs` uses `drmModeGetConnectorCurrent` (the state the
  kernel already has) instead of `drmModeGetConnector` (a forced probe), and probes only
  when the state is unknown or connected without modes. Later rescans (hotplug) still
  probe. Also logs a time for each start-up step.
- **Why:** a forced probe of this laptop's empty DP-2 port costs ~0.54 s on boots where its
  hot-plug pin floats (A15/F7).
- **Evidence:** 0.2-4: all six connectors read in 0 ms; splash drawing → ready 2.27 s
  (0.2-3) → 1.56 s (0.2-4), of which 1.16 s is K1's modeset.
- **Files:** `improvements/omarchy-splashd-kept-connector-state.patch`,
  `improvements/omarchy-splashd.PKGBUILD` (omarchy-splashd 0.1.2-1.1).
- **Upstream:** **omacom/omarchy-splashd PR** (the kept-state read; the timing lines could
  be offered behind an environment variable).
- **State:** laptop-tested (one boot).

### K3. aquamarine: the first connector scan reads the kept state
- **What:** each DRM backend's first `scanConnectors()` (and the matching
  `recheckOutputs()` step) uses `drmModeGetConnectorCurrent`; later scans (hotplug)
  force-probe as before. On top of A15b (built-in panel count without a forced probe).
- **Why/evidence:** the original's Hyprland log measured `scanConnectors` at 109 ms (this
  week) and 658 ms (earlier boots, DP-2 floating). 0.2-4: Hyprland start → shell launch
  1.25 s → 1.09 s.
- **Files:** `improvements/aquamarine-kept-connector-state-at-start.patch`,
  `improvements/A15b-builtin-panel-count-without-forced-probe.patch`,
  `improvements/aquamarine.PKGBUILD` (aquamarine 0.16.0-1.72).
- **Upstream:** **hyprwm/aquamarine PR** (extends B3 in pr-candidates). Needs a hotplug
  check during start-up (monitor plugged in while Hyprland starts) before posting.
- **State:** laptop-tested (one boot).

### K3b. aquamarine: a hotplug rescan trusts "disconnected" (0.2-8)
- **What:** on later scans (hotplug), aquamarine reads the kernel's current state first and
  force-probes only connectors that are connected or unknown; a connector the kernel
  reports disconnected is taken as is. Connected connectors are still probed (a new
  monitor needs its modes read).
- **Why:** the kernel sends the hotplug uevent after its own detection, so the forced
  probe repeats it. 0.2-7: one hotplug event at 20.22 s made aquamarine force-probe all
  six connectors; the empty DP-2 alone took 0.54 s, and Hyprland's event loop was
  blocked 0.64 s (no frames, no IPC) while the shell started (F139).
- **Files:** `improvements/aquamarine-hotplug-trusts-disconnected.patch`,
  `improvements/aquamarine.PKGBUILD` (aquamarine 0.16.0-1.73).
- **Upstream:** **hyprwm/aquamarine PR** with K3 (K3b in pr-candidates). Risk to check
  before posting: a monitor whose connection the kernel has not detected yet when an
  unrelated uevent arrives is found one hotplug later.
- **State:** built and VM-tested (no hotplug in the VM); the next laptop boot measures it.

### K4. omarchy-splashd: follow the real root; first frame before input (0.2-6)
- **What:** (1) a splash started in the initramfs keeps its root there after
  `switch_root`, where `/run/omarchy-splash` and the `answer` script are gone. When a
  password request arrives (or after each wake-up) and `/run/omarchy-splash` is not
  reachable, splashd opens the parent of the `/run` directory it opened at start
  (`openat(run_dirfd, "..")`, which is now the real root), checks that it holds
  `run/omarchy-splash`, then `fchdir` + `chroot(".")`, and logs "followed /run into the
  main system's root". Then `answer` and the paths resolve in the real root. (2) splashd
  draws its first frame and writes `ready` before it sets up input (libinput, xkb), and
  logs the time of the submit.
- **Why:** (1) is what lets D7 keep the initramfs's splash for the real root's password
  request; stock avoids the case by stopping the splash when crypttab will ask
  (`asks_passphrase` in the late hook). (2) 0.2-5 on the laptop: input set-up took 376 ms
  between "renderer ready" and the first frame.
- **Evidence:** VM 0.2-6: started t=6.13, first frame 6.15, ready 6.16, input ready 6.19;
  followed into the real root at 7.10 when the ask arrived; the answer ran there (a wrong
  password was refused, the right one opened the volume).
- **Files:** `improvements/omarchy-splashd-follow-main-root.patch`,
  `improvements/omarchy-splashd.PKGBUILD` (omarchy-splashd 0.1.2-1.2).
- **Upstream:** **omacom/omarchy-splashd PR** (S4 in pr-candidates). With it stock could
  keep the splash up for crypttab volumes the real root asks for, instead of dropping to
  the console.
- **Laptop lesson (0.2-6, F138):** part 2 is only safe when no hand-over follows. Started
  from the boot image, "ready" before input let the hand-over delete xkb and libinput
  data under the splash, and it died. For upstream, part 2 must keep `ready` after input
  set-up (draw first, announce ready later); Desktop 31 0.2-7 uses splashd 1.2 only in the
  main system, where it is safe.
- **State:** laptop-tested in the main system (0.2-7 pending); not safe as is in the boot
  image.

### K6. Kernel: the console keeps the boot logo when it needs a new framebuffer (0.2-11)
- **What (i915, `intel_fbdev.c`):** when the firmware's framebuffer is too small for every
  active pipe, `intel_fbdev_init_bios` keeps a reference to the largest one it found;
  fbdev's probe, after it allocates and clears its own framebuffer, pins the firmware's,
  maps it through the aperture (as fbdev maps its own) and copies its picture into the
  new one row by row, with i915's streaming read for write-combined memory
  (`i915_memcpy_from_wc`). Same format and linear layout only; any failure logs and
  leaves the cleared framebuffer, as before.
- **Why:** the firmware's logo buffer is 1920x1080; the HDMI monitor runs 1920x1200, so
  i915 logs "BIOS fb not suitable for all pipes", allocates a new 1920x1200 framebuffer,
  clears it, and its first modeset (`drm_fb_helper_set_par`, 3.37 s on 0.2-10) blanks
  both screens until the splash draws (the owner's 0.66 s of black after the ASUS logo).
  With a framebuffer it can re-use, fbdev shows the logo; this gives the same picture
  when it cannot.
- **Expected:** the ASUS logo stays until the splash's first frame; the copy should take
  a few ms. Logged as "copied the BIOS fb's WxH picture into the new fb" (drm.debug).
- **Risk:** new code in i915's fbdev set-up. It can only be tested on the laptop (the VM
  has no i915). Desktop 31 only: the original keeps the stock driver.
- **Files:** `improvements/linux-omarchy-i915-a21/K6-K7-i915-keep-bios-picture-and-skip-silent-aux.patch`,
  `build-i915.sh`, `PKGBUILD` (pkgrel 2).
- **Upstream:** **kernel patch to intel-gfx** (K6 in pr-candidates).
- **Laptop (0.2-11, F147):** "copied the BIOS fb's 1920x1080 picture into the new fb" in
  9 ms; the owner saw no black between the logo and the splash (0.66 s on 0.2-10).
- **State:** laptop-tested.

### K7. Kernel: a DP port that answers nothing is probed once, not three times (0.2-11)
- **What (i915, `intel_dp.c`, `intel_dp_aux.c`):** an AUX transfer that times out (no
  reply at all) marks the port. If a detect finds HPD up but gets no DPCD and saw such a
  timeout, the port's next detects report it disconnected without touching AUX, for
  10 s, until an HPD pulse on the port, or until HPD goes low.
- **Why:** DP-2 has a cable in it with nothing at the other end; its HPD reads up, and
  every detect spends two DPCD reads of 32 timed-out retries (~0.54 s). The kernel probes
  every connector three times at boot: i915's HPD init (1.41–2.03 s), fbdev's first set-up
  (2.08–2.62 s) and fbdev's answer to the hotplug event the first one sends (2.75–3.29 s),
  each holding the display's mode lock (the splash's first connector read waited 0.24 s
  on it on 0.2-9). The owner's point: a cable with no monitor is no reason to ask three
  times. K3/K3b already stopped splashd and Hyprland from forcing more probes.
- **Expected:** ~1.1 s less driver work at boot; fbdev's set-up finishes ~1 s sooner, so
  the splash can take the screens sooner. Logged as "no AUX reply on an earlier detect
  and no HPD pulse since, not probing AUX" (drm.debug).
- **Risk:** a monitor plugged in at the far end of a cable without an HPD pulse would be
  seen up to 10 s late (sinks send a pulse when they power up).
- **Files:** same patch. **Upstream:** **kernel patch to intel-gfx** (K7 in pr-candidates).
- **Laptop (0.2-11, F147):** DP-2 probed once (1.42–1.97 kernel time); the two later
  probes skipped AUX; fbdev ready at 2.16 instead of 3.37.
- **State:** laptop-tested.

---

## 4. Measurement (test builds only, not in the video build)

| What | Where | Why |
|---|---|---|
| The bar logs `omarchy-shell measure bar-drawn <screen> <drawn>/<widgets>` at each change for its first 20 s | omarchy-dev 1.2 (`improvements/measure-omarchy-dev.patch`) | the "fully loaded bar" time from the journal, not only the stopwatch |
| Hyprland's log lines carry times; a copy is kept 20 s after login | package `omarchy-d31-measure` 0.2 (`improvements/omarchy-d31-measure/`), loaded by a `require_optional` line in omarchy-settings-dev 1.2 (`improvements/measure-omarchy-settings-dev.patch`) | P8: Hyprland's ~1 s between taking the display and starting the shell has never been timed inside |
| splashd timing lines | omarchy-splashd 1.1 (K2); from 0.2-6 copied into the journal after the unlock (`splash-log:` lines) | where the splash's start goes |
| Hyprland's own debug lines (`debug:disable_logs = false`), not only aquamarine's | `omarchy-d31-measure` 0.2-2 | what Hyprland does between taking the display and starting the shell |
| Shell markers `omarchy-shell measure intro-released`, `widget-batch <n>` / `registered`, `bar-settled`, `deferred-start begin / services / end` | omarchy-dev 1.3 (`improvements/measure2-omarchy-dev.patch`) | S1's effect step by step |
| Unlock steps `omarchy-d31: ask-start … done` | omarchy-d31 0.2-5 (`pkg/unlock`) | D8; when the password request and the unlock happen |
| Boot-image time marks `omarchy-d31 initrd: <time> init / modules-loaded / udev-settled / root-mounted / handover` | omarchy-d31 0.2-8 (M2) | where the boot image's time goes |
| Display hotplug events in the journal (`omarchy-d31-hotplug card1 hotplug connector=…`) | `omarchy-d31-measure` 0.2-3 (udev rule) | whether a hotplug lands in the hand-over gap (F141) |
| The display driver's debug lines (`drm.debug=0x4`, `log_buf_len=8M`) from the kernel's start until 2 minutes after boot | `omarchy-d31-measure` 0.2-3 (`/etc/cmdline.d/d31-measure-drm-debug.conf`, timer) | why the HDMI monitor's first frame costs 1.2 s early in the boot, and the hand-over gap; slows the boot slightly, so one boot only |
| `omarchy-shell measure dock-with-bar` | omarchy-dev 1.5 (`improvements/measure3-omarchy-dev.patch`) | when S8 starts the dock |
| `omarchy-qml-unit-cache: …` (units, then 30 s summary) | omarchy-qml-unit-cache 0.1 | how many documents Q1 served |
| `omarchy-shell measure root-completed`, `dock-wait start / done / cap`, `dock-presented` | omarchy-dev 1.6 (S9 patch) | the shell's first second (start → root object) and S9's wait |
| i915 `copied the BIOS fb's …`, `… not probing AUX` (with `drm.debug=0x4`) | linux-omarchy-i915-a21 2 | whether K6 and K7 acted |
| The boot image's uevents, each with the time the kernel sent it and the time udev finished it, plus `trigger` / `settled` marks (`/run/omarchy-d31/udev-trace`, saved to `/var/log/omarchy-d31-measure/udev-trace.txt` 40 s after boot; `install-d31.py timeline` writes `udev-trace-<boot>.txt`) | omarchy-d31 0.2-12.1 (`pkg/initcpio-udev-hook`, on when the command line has `omarchy_d31.udev_trace`), omarchy-d31-measure 0.2-4 (the option, the save unit and timer) | what the boot image's ~1 s between trigger and settle waits for (F147) |
| The shell's first 4.5 s: every QML/JS document Qt asks for (served from the cache or not), every `dlopen` with its time, slow `eglInitialize` / `wl_display_roundtrip` / fontconfig calls, and every 50 ms the main thread's CPU time, time waiting for a CPU and blocked state with its system call; kept in memory, written to the journal at 5 s (`omarchy-qml-unit-cache: trace …`) | omarchy-qml-unit-cache 0.2 (on with `OMARCHY_QML_UNIT_CACHE_TRACE=1`), omarchy-d31-measure 0.2-4 (`/usr/lib/environment.d/90-omarchy-d31-measure.conf`) | where the shell's 0.87 s before its root object, and the rest of its 2.6 s, go (F147) |
| `install-d31.py timeline`: journal, kernel-time lines, wallpaper copy names, Hyprland log | `scripts/install-d31.py` | one read-only command after each timing boot |

**Upstream idea from this:** Omarchy has no "startup complete" signal from the shell
(bar drawn, deferred services up). One would help boot-time work and could replace the
fixed `sleep 2` in `default/hypr/autostart.lua`: done in 0.2-6 as O1.

---

## 5. Found, not changed yet (to measure first)

- **Post-startup helpers on fixed sleeps:** done in 0.2-6 (O1).
- **The shell's `.js` files are compiled at every start (F148):** done in 0.2-13 (Q1b).
- **Kernel stage varies:** 2.97 s (0.2-3) vs 3.45 s (0.2-4), same image. The journal stamps
  kernel lines when journald reads them, so the cause is not visible yet; the kernel-time
  file from the next timeline will show it.
- **A17 / A18 (uwsm) are obsolete on dev:** dev's login runs `start-hyprland` from
  `omarchy-hyprland.service`, not `uwsm start`. Dropped.
- **HDMI goes dark ~2.6 s around the reveal:** parked (owner). F149 found the cause:
  Hyprland's first HDMI commit is a full modeset because of the content type; D13 in 0.2-13.
- **The kernel waits for a slow HDD before running the boot image (F151):** on 4 of 9 boots the
  HDD answered 0.29 s late and `Run /init` came ~0.5 s later. `ahci`/`libata` are built into
  Omarchy's kernel and libata probes ports in the global async domain, which `kernel_init`
  waits for. Needs a kernel change (port probes in their own domain); stock has the same wait.
- **omarchy-dev 1.6 shipped two helpers 644 (F151):** fixed in 1.7 (`improve-pkg.py` installs
  `bin/` 755; `update-d31.sh` checks every `omarchy-*` command). The wallpaper copies and the
  after-start helpers (A2d, O1) did not work on 0.2-11 to 0.2-13. Laptop 0.2-14 (F152): 2 screen copies found again.
- **Fontconfig on the laptop (F149):** `FcInit` 12 ms; the VM's 0.92 s was its disk. Dropped.
- **Hyprland alongside the user service manager (proposed for 0.2-8, dropped):** logind
  answers the login only once `user@1000.service` is up, so the session command (and
  Hyprland, a unit of that manager) cannot start before it. Login → Hyprland starting
  takes 0.64 s on Desktop 31 and 0.76 s on the original (TPM user-record measurement
  ~0.1 s, the user manager's own start ~0.31 s, `graphical-session-pre.target` ~0.07 s).
  Not changed: the TPM measurement is a security feature, and the rest is small.
- **Shell launched at Hyprland's socket (proposed for 0.2-8, dropped):** Hyprland opens
  its socket 0.2 s before it runs `exec-once`, but its event loop only runs from then on,
  so a shell started earlier would wait at its first round trip; the gain is ~0.1 s for
  an outside launcher that must find Hyprland's instance on its own. Not worth the risk.

---

## Related Documents

- [Hardware](hardware.md) — which change helps which machine
- [How it works](how-it-works.md) — the encryption split and the boot, step by step
- [PR and issue candidates](pr-candidates.md) — Every change that could go upstream (Omarchy, Hyprland, aquamarine, Quickshell, the kernel), with its evidence and state
- [Documentation index](index.md) — every document and the reading order
