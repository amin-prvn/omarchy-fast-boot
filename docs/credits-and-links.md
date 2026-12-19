---
title: Credits and links
category: reference
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5, Astra 6.3]
created: 2026-12-04
updated: 2026-12-15
tags: [credits, sources, chronology]
related: [docs/pr-candidates.md, docs/investigation.md]
depends_on: []
reading_time: 19 min
---

# Credits and links: who did what, before us and with us

## Purpose

Work by others that I built on, outside sources, and a chronology of the project.

## Table of Contents

- [1. Work by others that we build on](#1-work-by-others-that-we-build-on)
- [2. What we did (this project)](#2-what-we-did-this-project)
- [3. Drafts waiting for the owner's OK (nothing posted yet)](#3-drafts-waiting-for-the-owners-ok-nothing-posted-yet)
- [4. Posted](#4-posted)

---
For the owner's video at the end of the project: **what we did, and who did
it before us**. Keep this file up to date in the same pass as the other docs
(milestone.md rules). Every link here was checked on the date given.

**2026-12-15** · Owner tested Desktop 25. Astra 6.3 reviewed [related upstream work and remaining differences](investigation.md#f123-december-15--desktop-25-hdmi-unresolved). No verified HDMI fix.

**Earlier review** 2026-12-06 ~21:22 (session 4)

---

## 1. Work by others that we build on

### NVIDIA in the boot image (our A7 / F3 / F23)

| Link | Who | When | What it does | For us |
|---|---|---|---|---|
| [Issue #16482](https://github.com/omacom/omarchy/issues/16482) | EbrahimKaram | 2026-10-24 | Reports that early NVIDIA loading on hybrid laptops grows the UKI to ~335 MB, adding ~20 s to every boot | First report of the problem |
| [PR #16848](https://github.com/omacom/omarchy/pull/16848) | SergeiAug | 2026-10-28 (open; **conflicting**, last update 2026-11-29) | Drops the NVIDIA early load only when NVIDIA's card has **no connectors**, isn't `boot_vga`, and the other GPU has a loadable driver. The safe rule | **The PR to support.** Our draft comment: prs/omarchy/comment-16848-draft.md |
| [PR #19328](https://github.com/omacom/omarchy/pull/19328) | kill74 | 2026-11-18 (open) | Same idea, backport to Omarchy 4.5 | Context |
| [PR #8263](https://github.com/omacom/omarchy/pull/8263) | edbron | 2026-08-25 (open) | Stops NVIDIA early load on hybrids so hibernation can resume. Its rule ("any non-NVIDIA GPU") breaks desktops with an iGPU and the monitor on NVIDIA (comment by danbunnell, 2026-11-17) | Shows why the connector check matters |
| [PR #20931](https://github.com/omacom/omarchy/pull/20931) | dhh | 2026-11-30 (merged) | Keeps nouveau and 107 MiB of unused GSP firmware out of NVIDIA boot images (`omarchy-kms`); faster UKI builds | Already in our system; the reason #16848 now conflicts |
| Comments on #16848 by sergihrs (Zephyrus G16, negative case) and avanishkasar (IdeaPad S540, positive case) | | 2026-11 | Real-hardware checks of the rule | Our laptop is another positive case |

### The boot splash and login screen (password page)

| Link | Who | When | What it does |
|---|---|---|---|
| [PR #20404](https://github.com/omacom/omarchy/pull/20404) | outfoxxed (Quickshell's author) | merged 2026-11-28 | Replaced Plymouth with Omarchy's own Quickshell unlock + splash in the boot image, and SDDM with greetd's login screen. Documented in `~/omarchy/docs/boot-splash.md` |
| [Issue #21107](https://github.com/omacom/omarchy/issues/21107) | higorhgon | 2026-12-01 (open) | The splash's 166 MiB image sometimes fails to unpack ("ZSTD-compressed data is corrupt"). Related to image size |
| [PR #20898](https://github.com/omacom/omarchy/pull/20898) | omarchybot | opened 2026-11-30 (open) | "Speed up boot with low-risk initramfs, splash, shell, and autostart wins": among others, the splash saves its progress state to a file so the stop skips a cold `quickshell ipc` client (same idea as our A6, earlier), and `hold` uses perl instead of python3. Keeps the hold/greetd order (our A22 changes that) |

### TPM unlock (proposal Idea 2, our last option)

| Link | Who | When | What it does |
|---|---|---|---|
| [Issue #15798](https://github.com/omacom/omarchy/issues/15798) | huslage | 2026-10-18 (open) | Asks for opt-in TPM2 auto-unlock, default unchanged |
| [PR #15709](https://github.com/omacom/omarchy/pull/15709) | Sebo1411 | 2026-10-17 (open) | `omarchy-drive-tpm` for TPM 2.0 unlock |
| [PR #20208](https://github.com/omacom/omarchy/pull/20208) | 99Darius | 2026-11-26 (open) | `omarchy drive tpm enroll` boots an encrypted root unattended |

### Secure Boot and the boot loader (Limine → systemd-boot)

| Link | Who | When | What it does |
|---|---|---|---|
| [PR #21127](https://github.com/omacom/omarchy/pull/21127) | omarchybot | merged 2026-12-01 | Update > Secure Bootloader: moves a Limine machine to systemd-boot (one way) |
| [PR #21201](https://github.com/omacom/omarchy/pull/21201) | emirb | merged 2026-12-02 | Opt-in Secure Boot publishing in `omarchy-boot-sync` |
| [PR #21472](https://github.com/omacom/omarchy/pull/21472) | emirb | merged 2026-12-03 | Ships `omarchy-boot-secure` by default on x86_64 (`sudo omarchy-boot-secure enable`) |
| [PR #21479](https://github.com/omacom/omarchy/pull/21479) | emirb | open | Setup > Security > Secure Boot guided flow |
| [PR #21471](https://github.com/omacom/omarchy/pull/21471) | emirb | open | Secure Boot, Fortnite and boot loader docs |
| [PR #21449](https://github.com/omacom/omarchy/pull/21449) | omarchybot | open | Switch Limine machines to systemd-boot with one reboot, Limine as fallback |

### Screens switched off and on at boot: "max bpc" (our A20 / A21, F44–F48)

| Link | Who | When | What it does |
|---|---|---|---|
| [Linux commit 47e22ff1a9e0](https://github.com/torvalds/linux/commit/47e22ff1a9e0) | Radhakrishna Sripada (Intel); reviewed by Ville Syrjälä, Daniel Vetter, Rodrigo Vivi | 2018 | Added the "max bpc" property, for faulty HDMI cables; a change counts as "connectors changed" (full modeset) |
| [dri-devel: How should "max bpc" KMS property work?](https://lore.kernel.org/all/CADnq5_N8AmTq-G04JcfrHKDv8SOvOwZwsmmZd=PU+Nc0GRwybw@mail.gmail.com/t/) | Hans de Goede, Pekka Paalanen, Simon Ser, Ville Syrjälä, Sebastian Wick, Alex Deucher, Michel Dänzer | 2022-05 | Max bpc is only an upper limit; a link change on the first modeset after boot called "a bug" |
| [aquamarine #423](https://github.com/hyprwm/aquamarine/issues/423) | markpash | 2026-09-25 (open) | The same bug on a Tiger Lake laptop (~1.2 s), with the same kernel evidence |
| [henn-dotfiles/boot-splash](https://github.com/henn-dotfiles/boot-splash) | henn | 2026-12-03 | Out-of-tree i915 patch that makes this takeover a fastset (Ubuntu boot logo) |
| [aquamarine #463](https://github.com/hyprwm/aquamarine/pull/463), [Hyprland #16708](https://github.com/hyprwm/Hyprland/pull/16708), [aquamarine #453](https://github.com/hyprwm/aquamarine/issues/453) | fxzzi | 2026-10/11 (merged) | Hyprland keeps max bpc at the configured bitdepth (8 by default), on purpose |
| ["link bpc" property, v5](https://ratatoskr.run/dri-devel/2026/03/3468815/t) | Nicolas Frattaroli (with Derek Foreman, Marius Vlad) | 2026-03 | Reports the depth the link really runs at; max bpc "simply an upper limit" (Michel Dänzer) |

### Quickshell (the shell's engine)

| Link | Who | When | What it does |
|---|---|---|---|
| [Issue quickshell#1434](https://github.com/quickshell-mirror/quickshell/issues/1434) | Ukaykhingmarma28 | 2026-11-03 (open) | Config QML never uses Qt's disk cache; recompiled on every launch (our F16 found the same) |
| [PR quickshell#1049](https://github.com/quickshell-mirror/quickshell/pull/1049) | bbedward | 2026-09-01 (open) | Loads configs from the VFS mirror so the QML disk cache works |

### Option 4 test (system image + verity, in a VM; F57–F59)

| Link | Who | When | What it does |
|---|---|---|---|
| [Omarchy docs/secure-boot.md](https://github.com/omacom/omarchy/blob/quattro/docs/secure-boot.md) | Omarchy (Omacom Foundation) | Omarchy 4.6, 2026 | Opt-in Secure Boot with Omarchy's own CA |
| [dm-verity (kernel docs)](https://docs.kernel.org/admin-guide/device-mapper/verity.html) | Linux kernel | — | Block-level check of a read-only image against a hash tree |
| [veritysetup / cryptsetup](https://gitlab.com/cryptsetup/cryptsetup) | cryptsetup project (Milan Brož et al.) | — | Builds the hash tree, opens LUKS |
| [erofs-utils](https://git.kernel.org/pub/scm/linux/kernel/git/xiang/erofs-utils.git) | Gao Xiang et al. | 1.9.4 | Makes the read-only compressed image |
| [systemd-veritysetup-generator, systemd.volatile](https://www.freedesktop.org/software/systemd/man/latest/systemd-veritysetup-generator.html) | systemd | — | Verity root from the kernel command line; RAM overlay root |
| [mkinitcpio sd-verity / sd-volatile hooks](https://gitlab.archlinux.org/archlinux/mkinitcpio/mkinitcpio) | Arch Linux mkinitcpio | — | Put those into the boot image |
| [QEMU](https://www.qemu.org/) + [EDK2 OVMF](https://github.com/tianocore/edk2) | QEMU project, TianoCore | 11.1.4, 202611 | The test VM and its UEFI firmware |
| [Arch Linux Archive](https://archive.archlinux.org/) | Arch Linux | — | Exact package builds the Omarchy mirror lacked |
| Starting points for an image update flow: [mkosi](https://github.com/systemd/mkosi), [systemd-sysupdate](https://www.freedesktop.org/software/systemd/man/latest/systemd-sysupdate.html), [arkdep](https://github.com/arkanelinux/arkdep) | systemd; Arkane Linux | — | A/B images, rebuild + sign (not used yet) |

### History of Omarchy's boot splash, and earlier systems that boot before the password (owner's questions, 18:2x)

| Link | Who | When | What it is |
|---|---|---|---|
| [Issue #61 "Add custom decryption boot screen"](https://github.com/omacom/omarchy/issues/61) | dhh | 2025-07-05 | Asked for a themed disk-password screen ("It's pretty boring!") |
| [PR #74 "Add graphical boot screen"](https://github.com/basecamp/omarchy/pull/74) | Ryan Hughes (ryanrhughes) | 2025-07-05, merged 07-06 | First splash: Plymouth themes with a password field and progress bar |
| [PR #20404 "Replace Plymouth with a continuous QML unlock+splash"](https://github.com/omacom/omarchy/pull/20404) | outfoxxed | 2026-11-27, merged 11-28 | Today's splash (sway + Quickshell in the initramfs) and greetd login screen |
| [Android Direct Boot](https://developer.android.com/privacy-and-security/direct-boot) | Google (Android 7, 2016) | — | Phone runs before the PIN; only user data waits for it |
| [ChromeOS verified boot](https://www.chromium.org/chromium-os/chromiumos-design-docs/verified-boot/) | Google | — | Read-only, verified system; each user's home encrypted |
| [systemd-homed](https://systemd.io/HOME_DIRECTORY/) | Lennart Poettering, systemd | systemd 245, 2020 | Encrypted home per user, unlocked at login, system boots first |
| ["Fitting Everything Together"](https://0pointer.net/blog/fitting-everything-together.html) | Lennart Poettering | 2022-05-03 | Design: signed read-only system image + encrypted home, unlocked at login |
| ["Strictly Enforced Verified Boot with Error Correction"](https://android-developers.googleblog.com/2016/07/strictly-enforced-verified-boot-with.html) | Sami Tolvanen (Google) | 2016-07-19 | Android 7.0: devices must refuse a changed system partition (dm-verity against a signed hash tree, checked block by block on read); error correction for harmless damage |
| [Limine USAGE: config enrollment and Secure Boot](https://iczelia.net/git/limine/blob/USAGE.md) | Limine (Mintsuki and contributors) | v12.x | Under Secure Boot, Limine's BLAKE2B hashes are the chain of trust for kernels it loads itself (signed Limine → enrolled config hash → file hashes); EFI chainloading relies on the firmware's signature check instead |
| [systemd 217 announcement](https://lists.freedesktop.org/archives/systemd-devel/2014-October/024662.html), [intent to remove readahead](https://lists.freedesktop.org/archives/systemd-devel/2014-August/022002.html) | Lennart Poettering, systemd | 2014-08 / 2014-10 | systemd-readahead (read boot files ahead) removed: little benefit on SSDs. Ubuntu had its own ureadahead ([Launchpad #1446283](https://bugs.launchpad.net/upstart/+bug/1446283)). Our prefetch differs: it reads during the typing, when the machine waits anyway |
| [systemd-sysext / systemd-confext](https://www.freedesktop.org/software/systemd/man/latest/systemd-sysext.html) | systemd project | — | Signed extension images layered over `/usr` (sysext) and `/etc` (confext): the model for a small signed settings image beside the system image (proposal §0b, option B) |
| [Omarchy docs/boot.md](https://github.com/omacom/omarchy/blob/quattro/docs/boot.md) | Omarchy team | 2026 | New UEFI installs use systemd-boot; Limine machines move with Update > Secure Bootloader (`omarchy-boot-switch`); Secure Boot needs systemd-boot |

### Other people's research we used

- Red Hat Research Quarterly, Vojtěch Polášek (2020): cost model for cracking
  LUKS2 Argon2 passwords. <https://research.redhat.com/?p=236712>
- mimi89999's hashcat Argon2id benchmark on an NVIDIA L40S (2025): the GPU
  speeds behind our unlock math (investigation.md F24).
  <https://gist.github.com/mimi89999/c4230180104de3de4c441953fee22ea3>
- cryptsetup 1.7.0 release notes (2015): default PBKDF2 time raised from
  1 s to 2 s. <https://www.kernel.org/pub/linux/utils/cryptsetup/v1.7/v1.7.0-ReleaseNotes>
- Gentoo developers: offload laptops normally don't need NVIDIA in the boot
  image. <https://bugs.gentoo.org/932781>
- Quickshell `LazyLoader` docs: build popups after the bar.
  <https://quickshell.org/docs/v0.3.2/types/Quickshell/LazyLoader>

---

## 2. What we did (this project)

Dates are 2026. Details: investigation.md (F-numbers), numbers:
timings.md.

| When | What | Result |
|---|---|---|
| 12-03 | Baseline on the phone | 38.6 s power → desktop (Windows 10 LTSC: 22 s) |
| 12-03 | CSM off in the BIOS (owner) | firmware 11–12 s → 6.3 s; the blurry ASUS logo fixed |
| 12-03 | TEST 1: NVIDIA out of the boot image | 259 → 88 MB; loader −2.5 s; password box −1.2 s |
| 12-03 | TEST 6: found a phantom DP-2 connector | 536 ms per probe, ~2 s in total |
| 12-03 | F9 / TEST 7: Qt apps block on xdg-desktop-portal at start (qtengine `dialogTheme`) | shell −1.3 s on the owner's setup |
| 12-03 | F15: "desktop visible" = startup cover gone (measurement fix) | |
| 12-04 | F16: the QML disk cache is never used | same as quickshell#1434, found independently |
| 12-04 | A2: decode the login wallpaper at once | reveal 4.71 → 3.08 s after shell launch |
| 12-04 00:01 | Best boot with all tests | phone 27 s (from 38.6 s) |
| 12-04 | Outside review; canonical table; all tests reverted | timings.md |
| 12-04 17:11–17:24 | Stock baseline (32.6 s excl. typing) and first stock A/B: A2 wallpaper fix | shell → desktop 4.1 → 3.4 s (−0.72 s) |
| 12-04 17:52–17:53 | Stock A/B: A1 (first plugin scan only) + A2b (screen-sized wallpaper copies) | shell → desktop 3.4 → 3.2 s (−0.16 s); main thread is now the limit |
| 12-04 18:27–18:29 | Stock A/B: A2d (decode once), A4 (plugins and dock after the desktop), A5 (lock stray decode) | shell → desktop 3.2 → 2.8 s (−0.44 s); today 4.1 → 2.8 s |
| 12-04 18:47–18:48 | Stock A/B: A3, qtengine no longer blocks Qt apps on the desktop portal (fix for kossLAN/qtengine) | shell → desktop 2.8 → 2.3 s (−0.47 s); today 4.1 → 2.3 s |
| 12-04 19:00–19:12 | B1 retest: Quickshell PR #1049 (DiskCache pragma, by bbedward) rebuilt with Omarchy's package flags; warm −0.11 s | issue quickshell-mirror/quickshell#1434, PR #1049 |
| 12-04 19:14–19:16 | Stock A/B: B1, Quickshell QML disk cache (PR #1049 by bbedward) | shell → desktop 2.3 → 2.28 s (−0.06 s); today 4.1 → 2.28 s |
| 12-04 20:00–20:20 | Second outside review (Gemini): docs cleaned, recovery script completed, first profile of everything outside the shell from the journals | F32; lead: Hyprland 1.2 s slower since the panel was rotated + scaled |
| 12-04 20:25–20:40 | A7: NVIDIA out of the boot image on hybrid laptops; rebased SergeiAug's PR #16848 onto today's Omarchy; boot image 259 → 88 MB | omacom/omarchy#16848 (SergeiAug), #20931 |
| 12-04 20:54–20:57 | A7 cold boots: −2.9 s (power → desktop excl. typing ~30.4 → ~27.5 s) | omacom/omarchy#16848 (SergeiAug) |
| 12-04 21:00 | A7b: mask nvidia-utils' nvidia-uvm modules-load entry (udev's 60-nvidia.rules from NVIDIA's packaging already loads it) | Arch nvidia-utils packaging |
| 12-04 21:03–21:05 | A7b cold boots: −0.5 s after unlock; found the Intel driver loads at a random point (A14 idea) | — |
| 12-04 21:10 | A14: load the Intel graphics driver from the boot image's /init (the Arch Wiki's early-KMS setup) | Arch Wiki, Kernel mode setting → Early KMS start |
| 12-04 21:11–21:12 | A14 cold boots: splash starts up to 0.85 s sooner; one boot reached the password box at 4.5 s; screens found as the next lead | — |
| 12-04 21:21–21:24 | Splash debug boot: the empty DP-2 port takes 537 ms per check; the kernel, the splash and Hyprland all wait on it | Omarchy's `omarchy.splash.debug` |
| 12-04 21:26 | Kernel display debug for one DP-2 check: 64 timed-out talks to a port with nothing on it; its hot-plug pin floats, so boots are fast or slow at random | Linux drm/i915 debug output |
| 12-04 21:35 | Read wlroots and aquamarine: Hyprland's display library checks every port twice at startup; wrote a fix for the first (counting laptop panels) | hyprwm/aquamarine (src/backend/drm/DRM.cpp), wlroots (backend/drm/drm.c) |
| 12-04 21:40 | A14b: Intel driver still loaded early, but in the background (`i915.async_probe=1`) | Linux kernel module option `<module>.async_probe` |
| 12-04 21:45–21:46 | A14b cold boots: −0.7 s; power → desktop excl. typing ≈26.7 s (stock ≈32.6 s) | — |
| 12-04 21:54 | A15b test build: Omarchy's aquamarine (6 patches) + the panel-count fix + timing lines, loaded by Hyprland only. Idea first named by Gemini's review 3 (G6) | omacom/omarchy-pkgs `pkgbuilds/aquamarine`, hyprwm/aquamarine, hyprwm/hyprwayland-scanner |
| 12-04 21:57–21:59 | A15b cold boots: Hyprland starts 0.63 s faster; power → desktop excl. typing ≈26.3 s (stock ≈32.6 s) | hyprwm/aquamarine |
| 12-04 22:35 | A6: the splash saves where its progress bar stops, so the splash-stop step skips a 0.27 s Quickshell call. Idea from Gemini's review 3 (G2) | Omarchy `default/splash/ui/shell.qml`, `default/splash/stop` |
| 12-04 22:45–22:51 | A6 cold boots: splash stop 0.62 → 0.23 s; the saving moved into the login, which now overlaps a 1 s package-database check (kernel-modules-hook) | kernel-modules-hook (Arch) |
| 12-04 23:05 | A16: old-kernel module cleanup moved to a timer 60 s after startup, following Omarchy's own shutdown-ramfs timer | kernel-modules-hook (Arch); Omarchy omarchy-shutdown-ramfs.timer |
| 12-04 23:06–23:09 | A16 cold boots: no gain, so dropped. The real login costs found: the user's systemd starting itself (0.43 s) and the session launcher (0.58 s) | systemd, uwsm |
| 12-04 23:23 | A16 undone (back to stock: the cleanup runs during boot again) | |
| 12-04 23:29 | Login profiling (read-only): uwsm recompiles its Python on every run (no compiled files shipped) and reloads the user manager at every login; together ~0.25 s | uwsm (Vladimir-csp/uwsm), Arch uwsm package |
| 12-04 23:46 | A8 rebuilt as an Omarchy change: Hyprland starts with Mesa's EGL only on hybrid laptops, apps get NVIDIA back (tested in a nested Hyprland) | libglvnd (`__EGL_VENDOR_LIBRARY_FILENAMES`), Hyprland Lua config (`hl.env`, `hl.on`) |
| 12-04 23:51 | A9: boot image listed (88 MB). Only small cuts; the splash's Qt stack is the big part | mkinitcpio (Arch), zstd |
| 12-04 23:56–23:57 | A8 cold boots: Hyprland ready 0.2 s sooner; found a bug (apps also got Mesa only) | |
| 12-05 00:03 | A8 fixed: a mark file in Hyprland's runtime folder hands the full list back to apps on start or first monitor | Hyprland (`hl.on` events) |
| 12-05 00:05–00:06 | A8 fix confirmed on 2 cold boots: Hyprland ready 0.2 s sooner, apps keep NVIDIA | |
| 12-05 00:17 | A8 made safe for laptops with a monitor port on the NVIDIA card (owner's question) | |
| 12-05 00:45 | TPM explained (why Windows uses it, why Omarchy doesn't): `tpm-explained.md` | Thomas Roth "stacksmashing" (BitLocker sniffing, 2024), oddlama (TPM2 auto-unlock bypass), openSUSE, Microsoft BitLocker docs |
| 12-05 00:46 | Splash 2.4 s split: screens ~1.7 s, Quickshell ~0.2 s; HDMI full modeset only ~0.12 s when idle; parallel-work task list P1–P10 | |
| 12-06 10:58 | P1 set up: one boot with the kernel's display log (drm.debug) and the splash's timed log | Linux DRM/i915 debug options |
| 12-06 11:08–11:15 | P1 answered: the splash's sway powers the laptop panel off and on (~0.95 s) because it changes the screen's "max bpc" from 12 to 8, which the kernel treats as a connector change (no fastset). Fix idea A20 (wlroots) | Linux [drm_atomic_helper.c](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_atomic_helper.c) (`drm_atomic_helper_check_modeset`), wlroots (sway's display library), i915 panel power sequencing |
| 12-06 11:24 | A20 test applied: the splash's sway uses a wlroots build that keeps the screen's max bpc when it already fits, so the laptop panel isn't switched off and on. Built from Omarchy's own wlroots package recipe + one patch | [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots) (Simon Ser and contributors), Omarchy [omarchy-pkgs wlroots0.20](https://github.com/omacom/omarchy-pkgs/tree/master/pkgbuilds/wlroots0.20) |
| 12-06 11:28–11:30 | A20 cold boots: password box ~1 s sooner (splash 2.38 → 1.42 s), but Hyprland's start got 0.6–1.15 s slower; total about even, cause being measured. aquamarine (Hyprland) already keeps max bpc steady on purpose | [aquamarine](https://github.com/hyprwm/aquamarine) (`Atomic.cpp`, max_bpc comment) |
| 12-06 11:43–11:49 | Debug boot with A20: the laptop screen now goes dark during Hyprland's start instead (owner saw it). Hyprland also lowers max bpc to 8, so the panel's ~1 s off/on just moved. The real fix belongs in the kernel's DRM core | [Hyprland Monitor.cpp:924](https://github.com/hyprwm/Hyprland/blob/v0.57.2/src/output/Monitor.cpp) (vaxerski and contributors), Linux DRM |
| 12-06 11:50–12:06 | Research on why max bpc forces a modeset; found the same bug reported (markpash) and an out-of-tree fix (henn). Owner chose the kernel fix (A21): `proposal-max-bpc-fastset.md` | see the "max bpc" table in section 1 |
| 12-06 12:10–12:35 | A21 built: Omarchy's kernel source reproduced (kernel.org 7.3.6 + 121 Omarchy patches; same code as the installed driver, function for function), Intel driver patched so a max bpc-only change is a fastset; installed for testing, A20 taken out | Omarchy [omarchy-pkgs linux-omarchy](https://github.com/omacom/omarchy-pkgs/tree/master/pkgbuilds/linux-omarchy), kernel.org |
| 12-06 12:51–12:58 | A21 booted twice: password box 0.95 s sooner, Hyprland's start unchanged, no screen goes dark (F51) | see the "max bpc" table in section 1 |
| 12-06 13:15–13:18 | A21 debug boot: the kernel's log shows the laptop panel kept on (fastset) in the splash and in Hyprland, no power-off (F52) | see the "max bpc" table in section 1 |
| 12-06 13:20–13:26 | P5 profiled: the login waits 0.35 s for the splash's hold and stop, which only Hyprland needs; A22 designed (login starts beside the stop), upstream tests pass; found #20898 (overlaps A6) (F53) | Omarchy #20404 (outfoxxed), #20898 (omarchybot) |
| 12-06 13:36–13:42 | A22 applied and booted twice: the login starts with the splash's hold; −0.33 s to the desktop, the login never waited (F54) | Omarchy #20404 (outfoxxed) |
| 12-06 13:41–13:44 | P6 profiled: tmpfiles itself ~0.27 s with no slow rule; systemd stalls until the NTFS data disk is mounted (F55) | — |
| 12-06 13:46–13:48 | A23 (owner setup): the NTFS data disk mounts on first use (`x-systemd.automount`), to test whether the stall goes away | — |
| 12-06 13:56–14:02 | A23 booted twice: no gain, the stall isn't the disk; undone. Owner saw both screens go dark after the password (F56) | — |
| 12-06 14:10–14:46 | Owner's idea designed: the whole system starts while the password is typed, only personal data encrypted (dm-verity + Secure Boot); VM plan (F57, proposal-system-starts-while-typing.md) | systemd (dm-verity, systemd-sysupdate), mkosi, sbctl (starting points) |
| 12-06 15:20–16:46 | Option 4 test VM built on the SSD (copy of this system, no personal files); option 4 built in it (erofs + dm-verity image, RAM root, lock screen unlocks LUKS) and works end to end. First timings void: laptop on battery, CPU at 800 MHz (F58) | see the option 4 table in section 1 |
| 12-06 17:07–17:23 | On AC: image rebuilt (sha512, lock caches); 3 alternating pairs: option 4 as first built is +1.3 s slower (box only after the whole desktop; unlock 4 s); next: box early, boot behind it (F59, timings.md D) | see the option 4 table in section 1 |
| 12-06 21:41–22:36 | Parallel analysis after Enter (S1/S2/S3), design 2 on different machines, PR-ready prefetch rules, settings-in-image trade-off (proposal §0, §0b); S1 tested (experiments/opt4/v5: only Hyprland waits for Enter; gentle prefetch): no gain with fast typing; unlock under load on the laptop 2.76 → 4.4 s (F63) | systemd sysext/confext |
| 12-06 20:50–21:22 | Design 2, after Enter: profiled what the desktop reads (865 MiB; Chromium prewarm 266; the shell loads all 44 image plugins); prefetch while typing −1.3 s (17.8 s); no gain from no-prewarm or unlock priority (F62) | systemd-readahead / ureadahead (earlier boot readahead) |
| 12-06 20:47 | Owner declared design 2 the winner; recorded how it works with a full power-on timeline (proposal §0) | Omarchy's splash (outfoxxed, #20404), dm-verity, systemd |
| 12-06 19:58–20:22 | Option 4 variants a (no splash: Hyprland draws the same box) and b (splash hands over to Hyprland while typing) built and timed in the VM: a 24.0 s, b 23.4 s vs design 2 19.1 s and normal 24.4 s; the unlock after Enter is the cost (F61) | Omarchy's splash UI (outfoxxed, #20404), Quickshell session lock (outfoxxed) |
| 12-06 17:26–17:56 | Option 4 design 2 "early box" built in the VM (splash takes the password, the boot goes on behind it, unlock beside Hyprland): −4.6 s (−3.3 s parallel loading, −1.3 s loader / Limine hash) (F60, timings.md D) | Omarchy's splash and hold/adopt handoff (Omarchy team) |
| 12-04 | Session 2: after-Enter breakdown (~16.8 s), shell reveal gates logged, NVIDIA truth check, unlock security math | F23, F24 |

---

## 3. Drafts waiting for the owner's OK (nothing posted yet)

| Draft | Where it goes | State |
|---|---|---|
| prs/omarchy/comment-16848-draft.md | Comment on PR #16848 (offer to rebase; if no answer in ~2 weeks, our own rebased PR crediting SergeiAug) | draft, 2026-12-04 |
| [proposal-unlock-1s.md](../proposals/P02-one-second-unlock.md) | GitHub Discussion or issue: 1 s unlock idea | draft, 2026-12-04 |

## 4. Posted

Nothing yet.

- qtengine (Qt platform theme Omarchy packages), by kossLAN: https://github.com/kossLAN/qtengine — A3 fix is for this project.

2026-12-13 · I ran all eight KVM prompt boots. Astra prepared the paired comparison and reviewed the results in [F64](investigation.md#f64-astra-password-prompt-comparison--2026-12-13).

2026-12-14 · I prioritized 17–19 seconds on the laptop including normal typing. Astra adapted the project's December 6 Design 2 public file prefetch into a bounded guest reader and a separate one-boot, post-unlock systemd trial. See [the target budget](../proposals/P06-astra-6.3/target-19.md). No laptop performance claim yet.

2026-12-14 · I tested the post-unlock desktop reader on hardware. F80 showed no measurable benefit in this run. Reader removed.

2026-12-14 · I verified the 16 GB Omarchy USB readback and ran the live desktop preflight. Current milestone records the pending USB boot test.

2026-12-14 · I completed the SSD boundary change in the live environment and verified the original boot. Astra built the [package-only guest and disposable home test](../proposals/P06-astra-6.3/image/README.md) using the existing desktop read list. The guest uses systemd, dm-verity, EROFS and cryptsetup. The 17–19 second laptop target remains open.

2026-12-14 · Astra tested my start-while-typing design using a serial prompt, systemd, Hyprland, Foot and the packaged Omarchy shell. The [guest test](investigation.md#f97-december-14--prompt-overlap-and-graphical-session) uses Omarchy’s existing desktopReady call.

---

## Related Documents

- [PR and issue candidates](pr-candidates.md) — Every change that could go upstream (Omarchy, Hyprland, aquamarine, Quickshell, the kernel), with its evidence and state
- [Investigation log](investigation.md) — Everything measured, changed and found, in the order it happened (findings F1–F153)
- [Documentation index](index.md) — every document and the reading order
