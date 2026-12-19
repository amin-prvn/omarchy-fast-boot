---
title: How I did it
category: method
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-19
updated: 2026-12-19
tags: [method, partitions, measurement, laptop]
related: [docs/how-it-works.md, docs/timings.md, proposals/README.md]
depends_on: []
reading_time: 4 min
---
# How I did it

## Purpose

Describe the test laptop, how I changed its SSD without reinstalling, how each test system started, and how every number was measured.

## Table of Contents

- [The machine](#the-machine)
- [Three phases](#three-phases)
- [How I changed the SSD](#how-i-changed-the-ssd)
- [How each test system started](#how-each-test-system-started)
- [How I measured](#how-i-measured)
- [How fair the comparison is](#how-fair-the-comparison-is)
- [Related Documents](#related-documents)

---

## The machine

| Part | My test laptop |
|---|---|
| Model | ASUS GL752VW, a 17" gaming laptop from 2016 |
| CPU | Intel Core i7-6700HQ (Skylake, 2015): 4 cores, 8 threads, 2.6–3.5 GHz |
| Memory | 16 GB |
| System disk | **128 GB SATA SSD** (Kingston M.2, SATA 6 Gb/s). Not NVMe |
| Second disk | 1 TB 7200 rpm hard disk (HGST), for data |
| Graphics | Intel HD 530 (drives every screen) + NVIDIA GTX 960M (offload only) |
| Screens | The laptop screen + one HDMI monitor |
| Firmware | ASUS BIOS 303 (2019), CSM off |
| Omarchy | Full-disk encryption (LUKS2 + btrfs); dev branch, commit `02e76235`; kernel 7.3.6-17-omarchy |

A SATA SSD reads at most about 550 MB/s; NVMe disks read several times faster. Every stage that reads from disk (the boot loader, the boot image, starting programs) was measured on the slower kind.

## Three phases

1. **December 3–6: measure the installed Omarchy.** I timed every stage of the boot, found what each one waited for, and tested changes on the installed system one at a time (the A-series in [pr-candidates.md](pr-candidates.md)), each with a before-and-after boot.
2. **December 13–16: Desktop 1–30.** Astra built a prototype line on new partitions: a read-only, verified system image that starts while the password is typed. It proved the idea (Desktop 30: wallpaper 14.6 s after the power button, not counting typing) but wasn't a complete Omarchy. See [P06](../proposals/P06-astra-6.3/proposal.md) and the [proposals](../proposals/README.md).
3. **December 16–18: Desktop 31.** A complete Omarchy, built the official way and then converted:
   - installed automatically in a VM from the official Omarchy 4.6.1 ISO, with the default look;
   - moved to Omarchy dev at commit `02e76235` (Omarchy, Hyprland, Quickshell and the kernel only; the apps stayed as they were);
   - split into an unencrypted system partition and an encrypted private volume;
   - improved one change at a time, from 0.1 to 0.2-14 (every step in [improvements.md](improvements.md)).

## How I changed the SSD

The SSD held a 2 GiB boot partition and one 117 GiB encrypted partition with Omarchy inside. I made room without reinstalling:

1. **Shrink the file system** inside the encrypted partition, from the running system, to 85 GiB (`btrfs filesystem resize`; about 7 minutes).
2. **Shrink the partition itself** from the Omarchy USB stick: same start, new end, the encryption header untouched (178,552,832 sectors instead of 245,870,592). The original booted normally afterwards.
3. **Create four partitions** in the freed 32 GiB:

| Partition | Size | Use |
|---|---:|---|
| `sda3` | 2 GiB | A second EFI partition for the test systems' boot files |
| `sda4` | 12 GiB | Astra's verified system image (Desktop 1–30) |
| `sda5` | 12 GiB | Desktop 31's system (btrfs, not encrypted) |
| `sda6` | 6 GiB | Desktop 31's private data: LUKS2 with argon2id, 1 GiB memory, 4 threads, 7 passes (the original's cost) |

![SSD before: a 2 GiB boot partition and a 117 GiB encrypted Omarchy. After: the same boot partition, an 85 GiB encrypted Omarchy, 2 GiB of test boot files, a 12 GiB Astra image, a 12 GiB Desktop 31 system and 6 GiB of Desktop 31 private data](../images/ssd-layout.svg)

The hibernation swap file and its resume offset were kept. **I did this without a backup. Don't: make one first.**

## How each test system started

- The original Omarchy (Limine on `sda1`) stayed first in the firmware's boot order the whole time.
- Before each test, I set a **one-time boot entry** (`BootNext`) to the test system's boot loader on `sda3`. Desktop 31 uses systemd-boot with a hidden menu, the same as a fresh 4.6.1 install. The next power-on started the test system once; the restart after it went back to the original.
- Nothing about the original's boot changed. A failed test meant one power-button press.

## How I measured

- **Every change ran in a VM first,** on a model of this laptop's disk (same partition table, throwaway passwords), so mistakes were found before they reached the laptop.
- **Then one timed boot on the laptop:** shut down, power on, start a phone stopwatch at the power button, and note each moment on the recording (logo gone, password box, Enter, wallpaper, bar, dock).
- **The boot logs give the exact times:** firmware and loader time from systemd, every later stage from journal lines and marks I added. Where the stopwatch and the logs differ, the logs count. Typing time is mine, not the system's.
- Every measured boot is in [timings.md](timings.md), and what I learned from each is in [investigation.md](investigation.md).

## How fair the comparison is

- **Same laptop, same firmware setting** (CSM off for both), **same disk-encryption cost**, **no shorter boot menus** and **Omarchy's default look**.
- **Not exactly the same Omarchy version:** the stock run (December 4) used the dev build of that day; Desktop 31 is dev at commit `02e76235` (December 13). Desktop 31's first build, the same stock dev with only the system starting while the password is typed, took about 33 s.
- **The stock run had the laptop screen rotated** (scale 1.25), which made Hyprland's start about 1 s slower than without it.
- **The stock run used Omarchy's default bar and file chooser** (`shell.json` and the portal config switched to stock). My own bar and plugins (Station, reel, Strata) were not loaded; with them, the shell's start took 7.66 s instead of 4.14 s. Plugins that were installed but not loaded cost nothing measurable. Desktop 31 has the default look and no extra plugins.
- **The stock run booted through Limine** (the original install's boot loader, with a 1 s menu) and a boot image that still carried NVIDIA's driver. Desktop 31 boots like a fresh 4.6.1 install: systemd-boot with a hidden menu, and a 40 MB image without NVIDIA. Most of the 4.7 s → 0.75 s loader difference is the image size; about 1 s is the menu.
- **One timed boot per build.** Boot times varied by up to about 0.5 s between runs (a slow-waking hard disk on some boots).
- **0.2-14 still has measurement extras on** (the Intel driver's debug log and boot traces), which cost a little time themselves.
- The side-by-side video against stock 4.6.1 will be the cleanest comparison. It's still to come.

---

## Related Documents

- [How it works](how-it-works.md) — the design I tested
- [Boot timings](timings.md) — every measured boot
- [Proposals and reviews](../proposals/README.md) — how the design came about
- [Documentation index](index.md) — every document and the reading order
