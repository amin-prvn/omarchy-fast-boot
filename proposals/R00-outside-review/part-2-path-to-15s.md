---
title: R00 · Outside review, part 2: the path to 15 s
category: review
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [outside reviewer (Claude Code session)]
created: 2026-12-04
updated: 2026-12-03
tags: [review, ideas]
related: [proposals/R00-outside-review/part-1-2026-12-04.md, proposals/P01-15-second-budget.md]
depends_on: []
reading_time: 7 min
---

# Prompt part 2: the path to 15 s (creative experiments), 2026-12-04 ~01:00

## Purpose

The bigger, riskier ideas for a 15-second boot and the research behind them.

## Table of Contents

- [1. What others reach (for context and for the post)](#1-what-others-reach-for-context-and-for-the-post)
- [2. Facts checked on this machine (2026-12-04 ~00:55)](#2-facts-checked-on-this-machine-2026-12-04-0055)
- [3. Theory budget for 15 s on this laptop](#3-theory-budget-for-15-s-on-this-laptop)
- [4. Experiments. One at a time; measure on 2 cold boots; keep an undo for each.](#4-experiments-one-at-a-time-measure-on-2-cold-boots-keep-an-undo-for-each)
- [5. Order of work](#5-order-of-work)

---
Paste everything below the line into the other session **after** part 1
(`review-prompt-2026-12-04.md`). Part 1's corrections and orders still come
first. This part adds the bigger, riskier ideas and the research behind them.

---

The owner wants to go much further: **power → desktop in 15 s** (incl. ~2 s
typing). Part 1 gets us toward ~22 s with ordinary fixes. 15 s needs changes
to *how* this machine boots. Below: what others reach, the theory budget, and
experiments. Measure each one, write results into the project docs, and ask the
owner before anything risky or security-related.

## 1. What others reach (for context and for the post)

| System | Time | What it measures | Source |
|---|---|---|---|
| Intel demo, Fedora/Moblin on an EEE PC (2008) | 5 s | power → desktop, idle | LWN https://lwn.net/Articles/299483/ |
| ChromeOS | ~8 s (Google's old claim), 5–10 s (2026 site) | power → login | https://www.cs.utexas.edu/~ans/pubs/emperador_poster13.pdf, https://www.aboutchromebooks.com/?p=33315 |
| Apple Silicon Mac | login window ~10–15 s after start, then fast after the password | power → login window | https://eclecticlight.co/2025/08/29/what-happens-during-startup/, https://forums.macrumors.com/threads/people-after-m1-macbook-boot-up-times-its-very-quick.2269019/ |
| Debian 13 / Ubuntu 24.04 | 9.2 s / 11.7 s (NVMe, secondary source) | boot → login | https://tech-insider.org/debian-vs-ubuntu-2026/ |
| Linux Mint / Ubuntu 24.04 / 26.04 | 22.5 / 23.8 / 26.1 s | cold boot → usable desktop | https://computingforgeeks.com/ubuntu-vs-linuxmint-comparison-table/ |
| Omarchy on this laptop | 38.6 → **27 s** | power → desktop incl. typing | our docs |

Mainstream distros are *not* faster than us to a usable desktop. The fast
ones control the whole chain: Intel used a strict **time budget** (kernel 1 s,
early boot 1 s, X 1 s, desktop 2 s), no initrd and readahead. ChromeOS and
Apple write **their own firmware**, and need **no slow password stretching at
boot** (Apple: Secure Enclave handles the FileVault key, see
https://support.apple.com/en-eg/guide/deployment/dep82064ec40/web). Windows 10
uses **Fast Startup** (kernel hibernation, see part 1). Macs also mostly
**sleep** instead of cold-booting.

Upstream work worth knowing: Linux Boot-Time SIG (Tim Bird, ELC 2026:
https://hosted-files.sched.co/osselcna2026/e4/Boot-Time-Status-Bird-ELC-2026-v2.pdf),
async probing (`driver_async_probe=`, LPC 2025:
https://lpc.events/event/19/contributions/2231/attachments/1731/3789/LPC%202025%20Boot%20time%20optimization%20for%20embedded%20devices.pdf),
Fedora's Plymouth on **simpledrm** for the early LUKS prompt
(https://www.fedoraproject.org/wiki/Changes/PlymouthUseSimpledrm), LZ4
hibernation images in Linux 6.9 (https://Phoronix.com/news/LZ4-Hibernate-Queued-6.9),
quickshell PR #1049 (QML disk cache).

## 2. Facts checked on this machine (2026-12-04 ~00:55)

- TPM 2.0 present (`/sys/class/tpm/tpm0`, CRB, firmware TPM). `tpm2-tss` and
  cryptsetup's `libcryptsetup-token-systemd-tpm2.so` are installed.
- Kernel: `CONFIG_DRM_SIMPLEDRM=y` (the firmware framebuffer is a DRM device
  at **0.74 s** after kernel start), `CONFIG_DRM_I915=m`,
  `CONFIG_SATA_AHCI=y`.
- Hibernation: works in principle (`resume=` set, swapfile), compressor `lzo`
  (`CONFIG_HIBERNATION_COMP_LZ4` not set, but `CONFIG_CRYPTO_LZ4=y`, so
  `hibernate.compressor=lz4` may be selectable: test it). 16 GB RAM,
  `image_size` 6.6 GB. No hibernation in the recent journal.
- `mem_sleep` = `deep` (S3) is available.

## 3. Theory budget for 15 s on this laptop

| Phase | Now | 15 s budget | What it would take |
|---|---|---|---|
| Firmware | 5.71 | 5.7 | Fixed by ASUS; only E1 can tell if any of it is ours to cut |
| Loader | 2.46 | 0.4 | systemd-boot `timeout 0` (or the firmware starts the UKI directly) + a smaller UKI |
| Kernel → password box | ~4.9 | ~2.5 | Box drawn on simpledrm, i915 loaded after unlock (E2) |
| Typing | ~2.5 | 2.0 | owner |
| Unlock | 2.1 | 0.3–0.5 | TPM2 + PIN (E3), or 1.0 with a shorter argon2 |
| Root → desktop | 9.7 | ~4.0 | Session started in parallel, uwsm cost cut, Hyprland ~0.7, shell with QML cache ~1.5 (E7) |
| **Total** | **27.4** | **~15** | |

Without E2 and E3 (the two big redesigns), the best case is ~20–21 s.
**Say this plainly to the owner.** Firmware alone is 38 % of a 15 s budget.

A second route to ~15–17 s is **hibernate instead of power off** (E4, the
Linux version of Windows Fast Startup): after the unlock the image loads
instead of starting the session from scratch.

## 4. Experiments. One at a time; measure on 2 cold boots; keep an undo for each.

### E1. Firmware floor (5.71 s): is any of it ours? (measure only)
- Upstream reports say POST can wait for an HDD to spin up. This laptop has a
  1 TB 7200 rpm HGST HDD (ata4) and a DVD drive (ata2).
- Ask the owner if they are willing to do one cold boot with the HDD (and
  maybe the DVD drive) physically disconnected. Compare `systemd-analyze`
  firmware time. If it drops, an SSD swap for the HDD is the fix.
- Check ASUS's support page for a BIOS newer than 303 (read only). **No hidden
  BIOS setting hacks** (setup_var, AMIBCP): risk of bricking.

### E2. Password box on the firmware framebuffer (est. −2 s; Omarchy splash change)
- Today: i915 loads in the initramfs, initializes at 2.41 s, fbdev at 3.16,
  the splash starts right after and shows the box at ~4.9 s.
- Idea (Fedora does this with Plymouth): run the splash's sway on
  **simpledrm** (ready at 0.74 s); don't load i915 in the initramfs at all.
  i915 then loads from the real root after unlock, while systemd starts. It
  should be done long before Hyprland needs the GPU (~4.4 s after root).
- First read `default/splash/session` (how `WLR_DRM_DEVICES` is chosen), the
  `omarchy-splash` and `kms`/`omarchy-kms` hooks, and `default/splash/hold`
  (the splash frame is kept on screen until Hyprland takes the GPU; with
  simpledrm, i915 replaces the device mid-way, so expect a black flash).
- Questions to answer: does the GOP framebuffer show on the external HDMI
  monitor? What happens visually when i915 takes over? Does the text-console
  fallback still work?
- Prototype as a **test initramfs** (mkinitcpio drop-in in
  `/etc/mkinitcpio.conf.d/zz-test-...`, rebuild with `omarchy-boot-rebuild`)
  only after the owner OKs it, and only with a known-good rescue entry.

### E3. TPM2 + PIN instead of argon2 (est. −1.5 s; security model change)
- Windows (BitLocker + PIN) and Macs (Secure Enclave) do this: the TPM checks
  the PIN and **rate-limits guesses in hardware**, so no 2 s key stretching is
  needed. Keep the passphrase keyslot as recovery.
- **Measure safely first, without touching the system disk:** a LUKS2 test
  file (`truncate -s 64M`), `cryptsetup luksFormat`, then
  `systemd-cryptenroll --tpm2-device=auto --tpm2-with-pin=yes`, then time the
  unlock with the TPM2 token (pkexec). Report the time.
- Downsides to explain to the owner: wrong PINs count toward the TPM's global
  lockout; the PIN prompt runs before any TPM measurement check
  (https://man.archlinux.org/man/core/systemd/systemd-cryptenroll.1.en);
  without Secure Boot, PCR binding protects less. Integrating it means the
  Omarchy splash must pass the PIN to `cryptsetup open` with the
  `systemd-tpm2` token inside the busybox initramfs (plugin + tss libraries in
  the image). That is an Omarchy feature, not a quick test.

### E4. "Fast Startup" for Linux: hibernate (measure only, owner present)
- After the owner saves their work: `systemctl hibernate`, power on, time
  power → desktop (journal: hibernation entry/exit lines, `cover-exit.sh` does
  not apply; use the phone plus the journal). Then repeat once with
  `echo lz4 > /sys/module/hibernate/parameters/compressor` (as root) before
  hibernating, if the kernel accepts it.
- Check first that the swapfile is large enough for the used memory, and that
  NVIDIA's suspend/hibernate services are enabled (offload GPU).
- If resume to desktop is ~4–6 s after unlock, an Omarchy idea is "Shut down =
  hibernate", like Windows. **Never** resume the same image twice or "keep" a
  boot image: the disk changes between boots and that corrupts it.
- Also note the Mac answer: deep sleep (S3 `deep` is available) wakes in ~1–2
  s. Measure one sleep/wake for the post.

### E5. Loader floor (measure only, one-shot)
- Besides the systemd-boot switch (part 1, 5.1), measure the loader floor:
  create a firmware boot entry that starts the UKI directly (its `.cmdline` is
  embedded) and use it once with `efibootmgr --bootnext` (one boot only, the
  boot order is not changed). Compare `systemd-analyze` loader + firmware.
  Remove the entry afterwards. Owner's OK first (it writes NVRAM).

### E6. UKI under 40 MB
Part 1, 5.8: list the initrd contents and cut. Combined with E2 (no i915 and
its firmware in the image) it shrinks further. At ~14 ms/MB, 88 → 40 MB ≈
−0.7 s.

### E7. Root → desktop 9.7 → ~4–5 s
Use a strict time budget (Intel's method) and track it in milestone.md:
systemd → greetd ≤1.5 s, greetd → Hyprland ≤0.3 s, Hyprland ≤0.8 s, shell →
desktop ≤1.5 s.
- Can greetd/Hyprland start without waiting for `omarchy-splash-stop` (0.63 s)
  and the whole sysinit chain? What does the session really need?
- uwsm: profile; compare with starting Hyprland as a plain systemd user unit
  (measurement only).
- Shell: QML disk cache (part 1, 5.3); reveal the desktop as soon as the
  wallpaper and bar are drawn, and build panels/plugins afterwards (what Windows
  and macOS do).
- Upstream's Tiny session (Hyprland without the shell) gives the floor for
  this phase: measure one boot into it.

### E8. Kernel (measure only)
One boot with `initcall_debug` (set and unset with `omarchy-boot-cmdline`) to
find the slow initcalls and module loads between 0.4 and 2.4 s. Known: ~0.3 s
waiting for the HDD's partition scan before /init. Look at
`driver_async_probe=` for slow drivers.

## 5. Order of work

1. Part 1's corrections and orders 5.1–5.4 (they are needed anyway).
2. E1, E3 (test file only), E4, E5: pure measurements; they tell us which big
   redesign is worth it.
3. Present the numbers and a recommendation to the owner, then E2 and/or E3
   integration as Omarchy work, with the owner's go-ahead.

Same rules as part 1: measure before code, owner's OK before anything risky,
security-related, outward-facing or NVRAM-writing; pkexec with a reason; boot
settings only through Omarchy's tools; update the docs after each step; plain
English to the owner.

---

## Related Documents

- [R00 · Outside review, part 1: corrections and orders](part-1-2026-12-04.md) — A separate reviewer session read every document after the first day and corrected the method: one canonical timing table, cold boots only, two runs per claim
- [P01 · A 15-second budget](../P01-15-second-budget.md) — The first plan for a 15-second boot: tune every step, add TPM + PIN, or hibernate
- [Documentation index](../../docs/index.md) — every document and the reading order
