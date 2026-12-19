---
title: P04 · The system starts while the password is typed
category: proposal
status: adopted
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-06
updated: 2026-12-06
tags: [proposal, encryption, design-2]
related: [proposals/README.md, docs/how-it-works.md, proposals/P06-astra-6.3/proposal.md]
depends_on: []
reading_time: 20 min
---

# Proposal: the whole system starts while the password is typed (option 4)

## Purpose

Design 2: show the password box early and boot the system behind it. Measured −5.3 s in a VM; the basis of Astra's prototypes and of Desktop 31.

## Table of Contents

- [0. The winner: design 2 "early box" (owner, 2026-12-06 20:47: "an incredible job")](#0-the-winner-design-2-early-box-owner-2026-12-06-2047-an-incredible-job)
- [0b. Design 2 on different machines, a PR-ready prefetch, settings in the image (2026-12-06 22:28)](#0b-design-2-on-different-machines-a-pr-ready-prefetch-settings-in-the-image-2026-12-06-2228)
- [1. What the owner wants](#1-what-the-owner-wants)
- [2. Where the time goes today (13:58 boot, from timings.md)](#2-where-the-time-goes-today-1358-boot-from-timingsmd)
- [3. The design](#3-the-design)
- [4. Security (why the "signed" parts are not optional)](#4-security-why-the-signed-parts-are-not-optional)
- [4b. Security checklist (all topics; the timing test needs only the first block)](#4b-security-checklist-all-topics-the-timing-test-needs-only-the-first-block)
- [5. Expected effect (estimates, to be measured in the VM)](#5-expected-effect-estimates-to-be-measured-in-the-vm)
- [6. Costs and risks](#6-costs-and-risks)
- [6b. Results in the VM (timings.md section D, investigation.md F58–F59)](#6b-results-in-the-vm-timingsmd-section-d-investigationmd-f58f59)
- [7. Phases](#7-phases)
- [8. Owner's decisions needed](#8-owners-decisions-needed)

---
**Status:** owner's choice 2026-12-06, before 14:46 ("I like the 4, big option"). Built in a test VM 15:20–17:18
(§9); first design measured 17:19–17:22: **+1.3 s slower**, because its password box comes only after the whole
desktop. **Design 2 (box early, boot behind it) built and measured 17:26–17:56: −4.6 s in the VM** (−3.3 s from
loading while typing, −1.3 s from the boot menu entry); §6b. VM first, the
laptop's disk untouched until the owner approves a phase. Unlock speed-up (4b) stays last (owner).

**Purpose (owner):** a working test, to see how far this can go and to show the Omarchy team, so default Omarchy can
consider these ideas. Not just a personal setup.

## 0. The winner: design 2 "early box" (owner, 2026-12-06 20:47: "an incredible job")

Measured in the VM: **power on → desktop 19.1 s vs 24.4 s for normal Omarchy (−5.3 s)**, average of 3 alternating
boots at 20:12–20:16 (timings.md D). Variants a (no splash, 24.0 s) and b (splash → Hyprland handover, 23.4 s) lost (F61).

**How it works, in five steps**
1. The boot image is normal Omarchy's (same splash, same password box), with the disk-unlock step taken out and two
   small hooks added (`opt4/v2/`): `opt4v2pre` gives the splash a password path that still works after the switch to
   the real system, and `opt4v2` opens the **system image** (read-only, dm-verity checked) with a RAM layer on top as
   the root. Neither needs the password.
2. The splash shows the box at ~2.5 s after kernel start. The boot does **not** wait: it switches to the real
   system right away and systemd starts every service behind the box.
3. When you press Enter, the splash hands the password over (a 0600 file in its RAM area, read once and deleted) to
   `opt4-early-unlock` in the real system, which opens the encrypted personal partition and mounts your home.
4. At the same moment the splash stops and the already-running login starts Hyprland and the shell, which take the
   screens from the splash's last frame (Omarchy's hold/adopt handoff).
5. The unlock (~4.1 s) runs **beside** Hyprland + shell (~6.3 s), so it costs nothing extra: the desktop is done when
   the longer of the two ends.

**Why it wins:** two waits are hidden. Your typing hides the system's own boot (services, login, network: all done by
the time you press Enter), and Hyprland + shell hide the unlock. Before (normal Omarchy) these four ran one after the
other: typing → unlock → services → Hyprland + shell.

**Timeline of one real boot (VM, 20:16, the middle of the three; journal events)**

| after power on | after kernel start | what happens |
|---|---|---|
| 0.00 | | power button: firmware (UEFI) starts |
| 1.88 | | boot loader (Limine) starts: menu wait 3 s (the VM's setting; your laptop: 1 s), then reads the 177 MB boot image |
| 7.13 | 0.00 | **kernel starts**; the boot image loads drivers (display, disk, keyboard) |
| 9.25 | 2.12 | splash starts (the password request is already waiting for it) |
| **9.59** | **2.46** | **password box on screen → you start typing** |
| 9.71 | 2.58 | system image opened and checked (verity), switch to the real system; boot image done |
| 10.3–10.6 | 3.2–3.4 | systemd: kernel file systems, modules, devices (udev) |
| 11.24 | 4.11 | local file systems ready |
| 11.66 | 4.53 | system initialization done |
| **11.72** | **4.59** | **Enter**: password → `opt4-early-unlock` starts opening the personal partition |
| 11.75 | 4.62 | basic system: services start (network, ssh, ...) |
| 12.05 | 4.92 | autologin session opened (greetd, PAM) |
| 12.09–12.31 | 4.96–5.18 | splash taken down (it waited only for your Enter) |
| 12.23 | 5.10 | network ready |
| 12.38 | 5.25 | your user's service manager started |
| 12.80 | 5.67 | all system services done (graphical target); uwsm starts Hyprland |
| 13.63 | 6.50 | Hyprland process starts |
| 15.85 | 8.72 | **personal data open: home mounted** (unlock took 4.1 s, hidden behind Hyprland) |
| 16.07 | 8.94 | Hyprland ready |
| 16.39 | 9.26 | shell and startup cover launched (your settings, theme, wallpaper) |
| 17.24 | 10.11 | sound (PipeWire) connected to the desktop portal |
| **19.11** | **11.98** | **desktop finished** (startup cover gone) |

Two lines run side by side after Enter: unlock 4.59 → 8.72, and Hyprland + shell 5.67 → 11.98. Before Enter, the
system boot (2.58 → 4.92) ran entirely during the typing (2.46 → 4.59).

**Improvement 1 (F62, 21:07–21:21): read the desktop's files while typing: −1.3 s → ~17.8 s.** A service reads the
~600 MiB of system-image files that Hyprland and the shell will need (programs, libraries, fonts; nothing personal)
from 3.0 to 5.3 s after kernel start, inside the typing. After Enter they come from memory: Hyprland's start 2.5 →
1.05 s, desktop at ~10.5 s after kernel start instead of ~11.8. Tried with no gain: no browser prewarm, unlock with
CPU priority. Next on the path after Enter: uwsm (~1 s), the shell's 2.1–2.3 s (it loads all 44 image-format
plugins, normal Omarchy too), the unlock (4.6 s in the running VM vs 2.1 s in the boot image; measure on the laptop).

**Parallel analysis (2026-12-06 21:41, prefetch boot 21:19; s after kernel start).** Enter comes at 4.57, *before*
the system's own boot ends (login manager 4.90, greetd 4.91): in the test (owner's 2.7 s typing) the chain after
Enter waits for the system, not for Enter. True dependencies: unlock ← password only; Hyprland ← session + user
manager + uwsm (need neither the password nor the screen) and the screen (the splash owns it until Enter); shell ←
Hyprland. The display driver is ready at ~2.1 s (the splash uses it); it is not what Hyprland waits for. Resources:
laptop i7-6700HQ 4 cores / 8 threads, VM 4 vCPUs; after Enter the unlock alone wants 4 threads + 1 GiB (argon2id),
so the CPU is full there; the typing window is where spare capacity is. Estimates (desktop = later of cover gone
and home mounted; now 10.55 / 9.20):
- S1 graphics first: system pieces Hyprland needs first, the rest later; session, user manager and uwsm before
  Enter; only "start Hyprland" waits for Enter. Graphics ≈ 4.57 + 0.2 + 4.1 ≈ 8.9 → desktop ≈ 9.2 (unlock-bound),
  −1.35 s at best (needs the pre-chain, now ending 6.43, to end before Enter). Cheap: systemd ordering only.
- S2 Hyprland + shell loaded invisibly during typing (headless / inactive VT), screens taken at Enter: graphics
  ≈ 5.8, but desktop still ≈ 9.2 (unlock-bound): same gain as S1, far more work, feasibility unknown.
- S3 faster unlock (2.1 s alone): S1 → ≈ 8.9, S2 → ≈ 6.7 (power on → desktop ≈ 14 s).
Order: S1 → measure the unlock on the laptop → S2 only if the unlock is fast there. (a) and (b) (Hyprland on screen
before Enter) were measured and lost (F61).

**Measured (22:29–22:36, F63):** S1 (Hyprland waits for Enter, nothing before it does) works but gains nothing with
the owner's 2.7 s typing: the system's own boot reaches the user manager only at 5.5–6.0 s, after Enter (4.6), so
Hyprland never waited for Enter (16–27 ms); kept for slower typists. The prefetch is what pushes the system boot past
Enter (~0.8 s; without it the user manager is up at ~4.5). **Unlock on the laptop:** 2.76 s alone, **4.4 s with 4
busy threads** beside it, 5.9 with 6; CPU priority doesn't help (4.45). So the laptop behaves like the VM: S2's
condition (a fast unlock under load) fails, unless Hyprland + shell's work is done before Enter, which the short
typing window doesn't allow today. Next: a prefetch that doesn't delay the system boot (later start, first-use
order), and less work for Hyprland + shell (counts twice: its own time and the unlock's).

Hardware, prefetch and settings: §0b.

**What's still a test, not finished (§4b):** root hash not signed, no Secure Boot, the password passes through a RAM
file (a kernel keyring would be better), anything personal that autostarts must wait for /home, and an update flow
for the image. The work after Enter is now Hyprland + shell (~6.3 s): shortening that is the next lever.

## 0b. Design 2 on different machines, a PR-ready prefetch, settings in the image (2026-12-06 22:28)

**The rule:** running two jobs side by side saves time only if there are spare cores, or while one of them waits on
the disk. On a full CPU they share it and each gets slower. The typing window is the one time the CPU is mostly free;
after Enter the unlock alone wants 4 threads + 1 GiB (argon2id) for ~2 s, while Hyprland, the shell and the cover
want another 3–4.

| Machine | While typing (~2.7 s) | After Enter | Expected |
|---|---|---|---|
| VM (4 threads of the laptop) | system boot fills it; the prefetch pushes the boot back ~0.8 s (v4/v5 runs) | overloaded: unlock 4.6 s instead of 2.1 | measured 17.8 s power → desktop |
| **Owner's laptop**: i7-6700HQ, 4 cores / 8 threads (2nd thread ≈ +20–30 %, not a core), 16 GB, SATA SSD (~500 MB/s) | same work; 600 MiB prefetch ≈ 1.2 s of reading | unlock (4) + desktop (~4) about fit: unlock expected near 2.1–3 s | better than the VM (to measure) |
| Newer laptop (8+ cores, NVMe) | everything done long before Enter | all in parallel | design 2 gains most; S2 worth it |
| Weak laptop (2 cores, 4–8 GB, eMMC) | system boot may not finish before Enter | unlock and desktop share 2 cores ≈ their sum: the overlap gains little | gains only from the typing window |
| HDD | 600 MiB ≈ 6 s+ with seeks; fights the boot's own reads | | prefetch can make it slower: small and ordered, or none |

cryptsetup sizes argon2 on each machine when the disk is set up (aims at ~2 s; lanes ≤ cores, memory ≤ half the
RAM), so the unlock alone is ~2 s everywhere; what changes is how much the desktop slows it down.

**What the prefetch must do to be PR-ready** (today's is a hand-made test list, 4 readers, whole files):
1. **List made by the machine, per image:** record what the desktop reads between the box and the desktop (as done
   by hand with fincore, F62) when the image is built; rebuild it with every update (the image is fixed, so the list
   belongs to it).
2. **Ordered by first use** (uwsm/Python, Hyprland, Mesa, Qt, shell, wallpaper…), so the first files are ready first
   and a cut list still helps.
3. **Only the parts used**, not whole files (page ranges with `readahead()`/`posix_fadvise(WILLNEED)` instead of
   `cat`).
4. **A budget per machine:** read only what fits in disk speed × typing time, both learned from earlier boots.
5. **Never delay the system's own boot.** Measured: the 4-reader prefetch pushes system init, greetd and the user
   manager back ~0.8 s (from before Enter to after it). I/O priority does nothing under the VM's scheduler (kyber);
   the S1 test (one reader, idle CPU class) checks the cheapest fix.
6. **Disk type:** spinning disk → off, unless the image is laid out in first-use order; eMMC → smaller budget.
7. **Memory:** only as much as fits beside the unlock's 1 GiB and the desktop (e.g. under 8 GB, only the head).
8. A log line (bytes, time, cut point) and an off switch. Prior art: systemd-readahead (removed 2014: little gain on
   SSDs) and ureadahead; the difference here is that it reads during idle typing.

**Settings in the image: what happens when you change them.** In the test the image holds a copy of the home's
settings (Hyprland, theme, wallpaper, shell). Once the unlock mounts the encrypted home over it (~9.2 s), the
session sees the home's own copy: a change is saved there and works live, but the next boot starts from the image's
older copy until the image is rebuilt (the full 11 GiB image takes minutes). Choices for the real design:

| Option | Boot | Changing a setting | Safe? |
|---|---|---|---|
| A. Settings only in the big signed image (today's test) | fastest | rebuild + re-sign the whole image (minutes) | yes |
| **B. A small signed settings image** beside the system image (a few MB: hypr, theme, wallpaper, shell config), like systemd's confext images for `/etc` | as fast as A | rebuilt and signed in about a second after each change (from Omarchy's theme/settings commands, or at shutdown); the signing key lives in the encrypted home, so only you, after the unlock, can sign | yes |
| C. Settings only in the encrypted home | Hyprland and the shell start with defaults, then reload yours after the unlock: a visible switch, and part of the overlap is lost | normal: just save | yes |
| D. Unsigned, unencrypted copy | fast | normal | **no**: anyone holding the laptop could add a command to the Hyprland config that runs as you once the home is open |

Recommendation: B. One rule either way: one source per file (the settings layer mounted over the home's settings
folders), so a session never reads half from the image and half from the home, as the test does now.

## 1. What the owner wants

- Everything that isn't personal starts while the password is typed: drivers (Wi-Fi, sound, Bluetooth), system
  services, the session, Hyprland, the shell, the wallpaper.
- Hyprland, the shell and the session must not need the password: their programs and settings are readable before it.
- Personal data (home, browser data, keys, secrets) stays encrypted. The password unlocks only that.

## 2. Where the time goes today (13:58 boot, from timings.md)

| Phase | Time | Before the password in the new design? |
|---|---|---|
| Password box shows | 5.0 s after kernel start | (later, see §5) |
| Typing | ~2.7 s | — |
| Unlock check (LUKS argon2) | 2.1 s | stays after (it is the unlock) |
| System start → login | 2.32 s | **yes** |
| Login → Hyprland starts | 1.70 s | **yes** |
| Hyprland → ready | 2.35 s | **yes** |
| Shell → wallpaper | 2.27 s | **yes** |
| After the unlock, total | 8.6 s | → only home mount + personal apps (est. 0.5–1 s) |

## 3. The design

Disk (laptop SSD 119 GB, 18 GB free today; /usr is 17 GB):

| Part | Encrypted? | Holds | Written how |
|---|---|---|---|
| ESP (`/boot`, exists) | no | signed boot image (UKI) with the system image's fingerprint | on update |
| **System image** (new, 2 slots A/B) | no, **read-only + dm-verity** | `/usr`: Arch, drivers, firmware, Hyprland, Qt, Omarchy, the shell code; the owner's Hyprland/shell settings and wallpaper (owner's choice) | rebuilt and signed after each update; boot into the other slot |
| **Personal data** (the existing LUKS partition) | **yes** | `/home`, browser data, keys, Wi-Fi passwords (see Q1), ssh keys, logs | normally, after unlock |

Boot:
1. Firmware → boot menu → signed UKI. A small initramfs checks the system image (dm-verity) and mounts it; `/` is
   a RAM filesystem, `/etc` comes from the image.
2. systemd starts everything at once: drivers, sound, Bluetooth, services. No password needed.
3. Autologin into a **pre-unlock session**: Hyprland + the Omarchy shell, settings and wallpaper from the image, caches
   in RAM. The shell shows its lock screen with the password box (Omarchy's greeter already is Hyprland + Quickshell).
4. Password → a small root helper unlocks the LUKS partition (2.1 s) → mounts `/home` and the personal parts of
   `/etc` and `/var` → the session switches to the real home (apps, autostart) and the lock screen goes away.

## 4. Security (why the "signed" parts are not optional)

- **Read-only alone is not enough**: anyone holding the laptop can boot a USB stick and change files on an
  unencrypted partition. Hyprland's settings can run any command, so a changed setting would run as the owner right
  after unlock, with the home open.
- **dm-verity**: the kernel checks every block of the system image against a hash tree whose top hash is in the boot
  image; a changed byte makes the read fail. This covers programs *and* the owner's settings/wallpaper in the image.
- **Secure Boot with the owner's own keys** (`sbctl`, already installed): the firmware runs only a boot image signed
  with them, so the fingerprint in it can't be swapped. Without it, verity can be bypassed by replacing the boot
  image.
- The personal partition stays LUKS. TPM + PIN can come later (owner: last).
- Consequence for daily use: changing Hyprland/shell settings, theme or wallpaper means a re-sign step (a command
  that rebuilds the image), unless those settings stay in the encrypted home (then they load after unlock).

## 4b. Security checklist (all topics; the timing test needs only the first block)

**Needed for the timing test** (they change how the boot behaves or how long it takes):

| # | Topic | Why the test needs it |
|---|---|---|
| T1 | System image read-only (erofs) with **dm-verity** | verity checks cost CPU on every read; a test without it would be too optimistic |
| T2 | `/` in RAM, `/etc` from the image | the real layout; boot must work with nothing writable on disk before unlock |
| T3 | Personal data in LUKS (home, Wi-Fi passwords, ssh/Bluetooth keys, logs), mounted after unlock | the unlock and its 2.1 s stay in the measured path |
| T4 | Pre-unlock session: Hyprland + shell + lock screen from the image, caches in RAM | this is what moves into the typing window |
| T5 | Unlock helper: the lock screen hands the password to a small root service that opens LUKS and mounts home | the step after Enter |

**Not needed for the test** (security only; required before anyone relies on it):

| # | Topic | Note |
|---|---|---|
| S1 | Signed verity root hash (in a signed boot image, or the kernel's root-hash signature check) | otherwise the fingerprint itself can be swapped |
| S2 | Secure Boot | **Omarchy 4.6 has opt-in Secure Boot** (Setup > Security > Secure Boot, `omarchy-boot-secure`; its docs mention games' anti-cheat such as Fortnite): Omarchy's own CA (Omacom Foundation, key in an HSM) signs systemd-boot and the kernel; Type 1 boot entries; `lockdown=integrity`. Our design must also sign the boot image and the root hash (a signed UKI). Reuse Omarchy's stack rather than a second one. This laptop: Setup Mode, no keys, Secure Boot off |
| S3 | Firmware (BIOS) password | otherwise Secure Boot can be switched off in setup |
| S4 | Signing keys kept only in the encrypted part | an attacker must not be able to sign |
| S5 | Lock screen can't be bypassed before unlock (other consoles, killing the lock, crash restarts) | a session already runs before the password; anything planted in it would see the home once it opens |
| S6 | Trusted path for the password (only the lock screen may call the unlock helper; rate limits) | the password goes from the user session to root |
| S7 | Logs before unlock kept in RAM, written to the encrypted part after | no personal traces on the open disk |
| S8 | Swap stays encrypted or in RAM (zram today; swapfile on the encrypted btrfs) | memory may hold personal data |
| S9 | Update flow: A/B slots, rebuild + sign, rollback, no downgrade to an old vulnerable image | daily use |
| S10 | Kernel lockdown vs unsigned modules (our A21 test module, NVIDIA DKMS) | Omarchy's Secure Boot turns lockdown on |
| S11 | TPM + PIN | owner: last |

## 5. Expected effect (estimates, to be measured in the VM)

- After the password: unlock 2.1 s + home mount + personal apps (~0.5–1 s) instead of 2.1 + 8.6 s.
- But the password box comes later: it is drawn by the real desktop, so it shows once systemd, the session,
  Hyprland and the shell are up (est. 9–11 s after kernel start instead of 5.0 s), unless an early splash covers it.
- Kernel start → desktop including typing: today ~18.4 s → est. ~14–15.5 s (−3 to −4.5 s). Excluding typing, the gain is
  larger, since most work happens before the box.

## 6. Costs and risks

- Updates: pacman can't write the system image. Needs an update flow: update a build copy → make a new image +
  hash tree → sign the boot image → reboot into the other slot (old slot = fallback). Arch has no ready tool for
  this; mkosi / systemd-sysupdate / arkdep are the starting points.
- Disk space: 2 slots of a compressed 17 GB `/usr` (~7–9 GB each, est.) need ~16–18 GB. Cleanup 15:00 (owner's request):
  pacman cache, mise/yay/pip/thumbnail caches and 1.2 GB of crash dumps removed; SSD free 18 → 40 GB.
- Effort: weeks, not hours. Not a PR for Omarchy (a different install layout); a personal setup. Parts of it (an
  early desktop lock screen, drivers in the image) may give PR-able pieces.
- The real-disk step is a migration (repartition, copy, new boot entries): backups, LUKS header backup, live USB,
  old boot entry kept.

## 6b. Results in the VM (timings.md section D, investigation.md F58–F59)

| | normal Omarchy | option 4, design 1 (lock screen in the desktop) |
|---|---|---|
| firmware + loader | 8.8 s | 6.2 s (boot image 63 MB vs 174 MB) |
| kernel start → password box | 2.5 s | 13.3 s |
| typing | 2.7 s | 2.5 s |
| unlock | 2.1 s | 4.0 s |
| Enter → desktop finished | 10.9 s | 4.0 s |
| **power on → desktop, incl. typing** | **25.2 s** (avg of 3) | **26.5 s** (avg of 3) |

Lesson: moving the work before the password does nothing unless the password box itself comes early. Design 2: the
splash's box at ~2.5 s as today, the boot continues behind it on the verity image, the password goes to the unlock
in the real root, Hyprland takes the screens from the splash when the session and home are ready. Expected desktop
≈ 12.1–12.5 s after kernel start vs 16.05 s normal.

**Design 2 measured (17:53–17:55, 3 alternating pairs):**

| | normal Omarchy | option 4, design 2 (early box) |
|---|---|---|
| firmware + loader | 8.8 s | 7.6 s (no Limine hash check on the test entry) |
| kernel start → password box | 2.5 s | 2.5 s |
| Enter → desktop finished | 10.8 s | 7.6 s (unlock 4.4 s beside Hyprland) |
| kernel start → desktop | 16.0 s | 12.3 s (12.6 s with the owner's 2.7 s typing) |
| **power on → desktop, incl. typing** | **24.8 s** | **19.8 s** (−4.6 s with equal typing) |

Next ideas: Hyprland can't start while the splash holds the screens, so the work left after Enter is Hyprland +
shell (~5–6 s, slower with the unlock beside it). Starting Hyprland itself behind the box (e.g. Hyprland shows the box,
the splash hands over before typing) would move that too. **Tested 20:11–20:17 (variants a/b, F61): both slower.**

**Variants a and b measured (timings.md D, avg of 3, power on → desktop incl. typing):**

| | normal | design 2 (splash box, Hyprland after Enter) | a (no splash, Hyprland draws the box) | b (splash, hands over to Hyprland while typing) |
|---|---|---|---|---|
| box shows (after kernel start) | 2.5 s | 2.5 s | 8.9 s | 2.5 s, then gone for ~4.1 s at ~4.8 s |
| unlock after Enter | 2.1 s | 4.2 s (beside Hyprland) | 5.9 s (alone, after the desktop's start) | 6.3 s |
| **total** | **24.4 s** | **19.1 s** | **24.0 s** | **23.4 s** |

Design 2 stays the one. Once the desktop is already loaded at Enter, the unlock has nothing to hide behind, and it is
slower inside a running system (2.9 s idle, ~6 s right after the desktop's start vs 2.1 s in the boot image).

## 7. Phases

| Phase | What | Changes on the laptop |
|---|---|---|
| V0 | Install QEMU + UEFI firmware + software TPM; build an Omarchy-like VM (LUKS + btrfs + Hyprland + Omarchy); snapshot; baseline times | packages only (`qemu-desktop`, `edk2-ovmf`, `swtpm`), one password prompt; VM disk on `~/hdd` (332 GB free) |
| V1 | System image with dm-verity + RAM root + LUKS data partition; boots to a text login without the password; tamper test (change one byte → refused) | none |
| V2 | Pre-unlock session: Hyprland + shell + lock screen before unlock; password → unlock helper → home | none |
| V3 | Update flow (A/B slots, rebuild + sign hook) | none |
| V4 | Secure Boot with own keys in the VM (enroll in OVMF), signed UKI with the fingerprint | none |
| L | Laptop migration plan, every command shown first; owner approves | yes, only then |

## 8. Owner's decisions needed

Answered by the owner (2026-12-06 ~15:00):
1. **Wi-Fi passwords: stay encrypted** (Wi-Fi connects after unlock).
2. **Settings, theme and wallpaper: in the signed image**, loaded before the password; re-sign after changes (the
   update/re-sign flow gets built).
3. **Password box later, desktop ready right after Enter: OK.**
4. **Secure Boot with own keys:** explained to the owner (what it is, the keys); decision pending. Firmware today:
   Setup Mode, no keys enrolled, Secure Boot off (`sbctl status`).

---

## Related Documents

- [Proposals and reviews](README.md) — every proposal, what each review fixed, the final decisions
- [How it works](../docs/how-it-works.md) — the encryption split and the boot, step by step
- [P06 · Astra 6.3: verified Omarchy with an early password prompt](P06-astra-6.3/proposal.md) — Neon's split (verified public system, encrypted personal data) combined with Design 2's early password prompt
- [Documentation index](../docs/index.md) — every document and the reading order
