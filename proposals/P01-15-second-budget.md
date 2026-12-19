---
title: P01 · A 15-second budget
category: proposal
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-04
updated: 2026-12-14
tags: [proposal, budget]
related: [proposals/README.md, proposals/P02-one-second-unlock.md, proposals/R00-outside-review/part-2-path-to-15s.md]
depends_on: []
reading_time: 11 min
---

# Proposal: power button → desktop in 15 seconds

## Purpose

The first plan for a 15-second boot: tune every step, add TPM + PIN, or hibernate. I chose tuning first and ruled out hibernation.

## Table of Contents

- [1. Short answer](#1-short-answer)
- [2. Where the time goes, and the 15 s budget](#2-where-the-time-goes-and-the-15-s-budget)
- [3. What the ideal boot looks like](#3-what-the-ideal-boot-looks-like)
- [4. Three ideas](#4-three-ideas)
- [5. Side by side](#5-side-by-side)
- [6. Recommendation and order](#6-recommendation-and-order)
- [7. What must be measured before we trust these numbers](#7-what-must-be-measured-before-we-trust-these-numbers)
- [8. Not proposed (and why)](#8-not-proposed-and-why)

---
**Date:** 2026-12-04 · **Status:** proposal only, nothing built or changed.
**Based on:** [timings.md](../docs/timings.md) (all measured numbers),
[investigation.md](../docs/investigation.md) (F-numbers),
[pr-candidates.md](../docs/pr-candidates.md) (A/B/E items) and the two review prompts.

Numbers marked **measured** come from real boots on this laptop. Everything
else is an **estimate** and must be checked on cold boots before we believe
it (milestone.md rules).

---

## 1. Short answer

> **Owner's decisions (2026-12-04):** hibernation is **not an option**, so
> Idea 3 is out. **Idea 1 first**; TPM + PIN (Idea 2) is the **last** option.
> Typing is never counted, and the goal is real improvements that can go
> upstream as PRs, not a record by every possible trick.

- **15 s is possible in theory, but not by tuning alone.**
- Tuning every step of today's boot (Idea 1) gets to about **18–19.5 s**.
- Getting to **15 s** needs a bigger change on top: unlock the disk with the
  TPM chip and a PIN, not 2 s of password stretching (Idea 2). (Idea 3,
  hibernation, was the other route; the owner ruled it out.)
- Two things can't be cut: **firmware 5.7 s** (ASUS) and **typing ~2 s**
  (you). That is 7.7 s of the 15 s, so everything else must fit in
  **~7.3 s**. On the best boot so far it took **~19.2 s**, so ~12 s has to go.

---

## 2. Where the time goes, and the 15 s budget

"Today" is the best measured boot (00:01, 2026-12-04). That boot had tests 1,
6, 7, 9 and 10 applied and used your own setup. Stock Omarchy is slower, and
its baseline is not measured yet.

| Phase | Today (measured) | 15 s budget | What the budget needs |
|---|---|---|---|
| Firmware (power → loader) | 5.71 | 5.7 | Nothing we control (E1 may show a little) |
| Loader (menu wait + reading the boot image) | 2.46 | 0.5 | No menu wait, image under ~40 MB |
| Kernel → password box | ~4.9 | 2.5 | Box drawn on the firmware screen (simpledrm), not after the GPU driver |
| Typing | ~2.5 | 2.0 | You |
| Unlock (argon2id, 1 GiB, t=7) | ~2.1 | 0.5 | No slow key stretching: TPM + PIN, or no cold unlock at all |
| Root mounted → greetd | 3.05 | 1.5 | No timers or polling on the path |
| greetd → Hyprland (uwsm) | 1.31 | 0.3 | Lighter session start |
| Hyprland → shell launched | 1.68 | 0.8 | Start the shell as soon as Hyprland takes clients |
| Shell → desktop visible | 3.67 | 1.5 | Wallpaper + bar first, everything else after |
| **Total** | **27.37** | **~15.3** | |

Firmware alone is **38 %** of a 15 s budget. That is why the fast systems
(ChromeOS, Macs) all control their own firmware. We can't.

---

## 3. What the ideal boot looks like

Six rules, taken from what we found:

1. **Nothing waits for a timer.** Today: a 1 s boot menu, a 1 s UEFI
   timeout, a blind `sleep 2`, owed's 1 s polling, splash-stop's 0.1 s
   polling loop.
2. **Load only what this step needs.** Today the boot image carries NVIDIA
   (171 MB for a GPU with no screen, F3). Hyprland probes a dead DP-2
   connector twice (536 ms per probe, F7). The shell compiles every plugin
   before the desktop shows (F11, F16).
3. **Show the password box as soon as there is a screen.** The firmware
   framebuffer (simpledrm) is ready at **0.74 s**. Today the box appears at
   ~4.9 s, after the Intel driver.
4. **Use the time while you type.** The CPU is idle then, and today nothing
   useful runs.
5. **Desktop first, the rest after.** Show the wallpaper and bar; build panels,
   start the browser prewarm and the agent widgets later (what Windows and
   macOS do).
6. **Never redo saved work.** Keep compiled QML (today 0 cache hits, F16)
   and a screen-sized wallpaper (today the 5120×2880 WebP is decoded on
   every boot, F17).

The ideal timeline (seconds after pressing power):

```
 0.0  power on
 5.7  firmware done                 (fixed)
 6.2  kernel starts                 loader 0.5
 8.7  password box on screen        kernel + 2.5
10.7  Enter                         typing 2.0
11.2  disk open                     unlock 0.5
12.7  greeter                       1.5
13.0  Hyprland starts               0.3
13.8  shell starts                  0.8
15.3  desktop visible               1.5
```

---

## 4. Three ideas

### Idea 1: Lean cold boot (same security, every step faster)

Cut every wait in today's chain. Disk protection does not change. Most of it
can go upstream as Omarchy PRs, so it helps every Omarchy user.

| Step | Change | Today → est. | Evidence |
|---|---|---|---|
| Loader | systemd-boot with `timeout 0`; hold a key for the menu, so Snapshots stay (Omarchy's `omarchy-boot-switch`). A smaller image: no NVIDIA (A7), a slimmer splash (A9, A10) | 2.46 → 0.6–0.8 | ~1 s of the loader is the menu wait; the image loads at ~14 ms/MB (TEST 1, measured) |
| Kernel → password box | Splash on simpledrm, Intel driver loaded after the unlock (E2); compiled QML inside the image | 4.9 → 2.5–3.0 | simpledrm ready 0.74 s, `/init` 1.41 s; the box comes ~1.5 s after cryptsetup is ready (measured) |
| Root → greetd | splash-stop waits for an event, not a poll (A6); `/boot` fsck/mount off the path; check `systemd-tmpfiles-setup` | 3.05 → ~2.0 | splash-stop 0.63 s, tmpfiles 0.50 s, `/boot` 0.28 s (measured) |
| greetd → Hyprland | Profile uwsm, then start the session more lightly | 1.31 → ~0.6 | not profiled yet |
| Hyprland → shell | One connector scan (aquamarine B3); start the shell and cover when Hyprland takes clients (A5) | 1.68 → ~0.8–1.0 | TEST 6: 2.7 → 1.68 s (measured); display taken 0.57 s after start |
| Shell → desktop | qtengine portal wait (A3); wallpaper decoded at once and pre-scaled (A2, A2b); QML disk cache (B1); shorter fade (A2c); panels built after the reveal | 3.67 → 1.5–2.0 | A2 measured at a real boot; the rest estimated |
| Unlock (optional) | argon2 `--iter-time` 2 s → 1 s. Your security decision | 2.1 → 1.0 | cryptsetup default is 2 s |

- **Result:** ~**18–19.5 s**, or ~17–18.5 s with a 1 s argon2.
- **Why it can't reach 15 alone:** firmware + typing + argon2 = 9.8 s fixed,
  which leaves 5.2 s for everything else. Even the full budget above needs
  ~7.3 s.
- **Risks:** low to medium.
  - E2 redesigns the splash.
  - The systemd-boot switch deletes old snapshots.
  - The NVIDIA image fix (A7) is parked by your decision. Idea 1 needs it, or
    the same fix through PR #16848's author.
- **Verdict:** needed in every route. Do it first.

### Idea 2: TPM + PIN instead of 2 s of password stretching

How Windows does it with BitLocker + PIN. The disk key is sealed in the
laptop's **TPM 2.0 chip** (present: firmware TPM, `/dev/tpmrm0`). At boot you
type a PIN, and the TPM checks it.
- **Why argon2 isn't needed:** the TPM limits wrong guesses in hardware
  (dictionary-attack lockout), so it no longer has to slow down every guess.
- **Recovery:** your current passphrase stays as a second keyslot.

- **How:** switch the boot image to mkinitcpio's systemd hooks (`systemd` +
  `sd-encrypt`). They support TPM2 + PIN natively
  (`systemd-cryptenroll --tpm2-device=auto --tpm2-with-pin=yes`), and they
  also run early boot in parallel. Omarchy's splash is built on the busybox
  `encrypt` hook, so it must learn to answer systemd's password request.
  That is Omarchy work, not a local tweak (F21).
- **Saves:** unlock 2.1 → **~0.3–0.6 s** (est.; the unseal time of this
  firmware TPM isn't measured). A short PIN may also be quicker to type.
- **Result with Idea 1:** ~**16–18 s** expected, **~15.3 s if every Idea 1
  step meets its budget**.
- **Security trade-off** (your decision):
  - The PIN can be short only because the TPM blocks guessing. If the TPM is
    broken, a short PIN falls fast.
  - **Secure Boot is off on this laptop** (no keys yet, setup mode). Without
    it, binding the key to the boot state protects less. Setting up our own
    keys (sbctl) would be part of this work.
  - Wrong PINs count toward the TPM's global lockout.
  - A BIOS update changes the measurements, so you'd need the recovery
    passphrase once after it.
- **Variant 2b, TPM only, no PIN at boot** (Windows' default BitLocker):
  - The boot runs straight to a locked desktop, and you type your password
    on the lock screen while the shell finishes loading. Prompt, typing and
    unlock leave the boot path.
  - Est. **~14–15 s** to an unlocked desktop.
  - **Weakest option:** anyone holding the laptop gets a running system with
    the disk open behind the lock screen. Only sensible with Secure Boot on
    and a strict TPM policy. Listed for completeness, **not recommended**.

### Idea 3: Wake from hibernation instead of a cold boot ("Fast Startup")

> **Rejected by the owner (2026-12-04): not an option.** Kept below only as
> a record of what was considered.

"Shut down" saves the memory to disk (hibernate), and power on restores it.
Windows 10's 22 s was very likely this (Fast Startup, on by default). It
already works here (F20, measured).

- **Today's problem:** the image is **5.9 GiB**, because `image_size` 6.6 GB
  keeps the whole file cache. Reading, decrypting and unpacking that on the
  SATA SSD → est. **22–25 s** in total. That is no gain.
- **Make it fast:**
  - `image_size` 512 MB–1 GB, which drops the file cache.
  - `lz4` instead of `lzo` (the kernel has it).
  - Est. 1–2 s to read the image, plus 1–2 s for devices to resume (NVIDIA,
    Intel GPU); not measured.
  - For this "shutdown", skip the shell's lock-before-hibernate. The disk
    password already proved it's you, so no second password.
- **Result:**

  | Front of the boot | Est. total |
  |---|---|
  | Today's | ~20 s |
  | With Idea 1's loader and splash changes | ~15.5–17 s |
  | Also with Idea 2 | ~14–15.5 s |

- **What changes for you:** you get your old session back with your apps
  open, not a fresh start. Usually that's what people want.
- **Risks:**
  - After a kernel or Omarchy update, a real shutdown is needed (Windows does
    the same).
  - Never resume the same image twice.
  - The NVIDIA resume must be reliable.
  - The first seconds after a resume are slower, because the file cache was
    dropped.
  - `omarchy-sleep-lock.service` failed on the F20 resume (to look at).
- **No security change:** the disk is still locked with the same password.
  Omarchy could offer this as an opt-in "fast shutdown".

---

## 5. Side by side

| Route | Est. power → desktop | Security change | Fresh desktop? | Helps every Omarchy user? | Work |
|---|---|---|---|---|---|
| Idea 1 | 18–19.5 s | none | yes | mostly (PRs) | medium, many small PRs + the E2 splash |
| Idea 1 + 2 | 16–18 s (15.3 best case) | TPM + PIN | yes | opt-in feature | large (systemd initramfs, splash, Secure Boot) |
| Idea 1 + 2b | 14–15 s | TPM only (weak) | yes | not recommended | large |
| ~~Idea 1 + 3~~ | 15.5–17 s | none | no (restored session) | rejected by owner | medium |
| ~~Idea 1 + 2 + 3~~ | 14–15.5 s | TPM + PIN | no | rejected by owner | largest |

**Plainly:** with hibernation ruled out, 15 s needs Idea 1 plus Idea 2, and
even then every step has to hit its budget. Idea 1 alone (~18–19.5 s) is
already a big step from today and is what we work on.

---

## 6. Recommendation and order

Updated with the owner's decisions (2026-12-04):

1. **Idea 1 now**, following the rules: stock baseline (2 cold boots),
   profile each phase, then one fix at a time with a cold-boot A/B. Owner's
   order of topics: NVIDIA in the boot image (A7, upstream PR #16848 exists),
   Hyprland start, wallpaper, Quickshell / **desktop first, the rest after**,
   then the password page itself (splash cost, A10 / E2).
2. **TPM + PIN (Idea 2) last.** Upstream already has opt-in TPM work open
   (issue #15798, PRs #15709 and #20208); see investigation.md F23.
3. ~~Small hibernate~~: dropped (owner: hibernation is not an option).

---

## 7. What must be measured before we trust these numbers

| Measurement | Checks which estimate |
|---|---|
| Stock baseline, 2 cold boots (stock `shell.json`, Folio) | Every "Today" number for stock Omarchy, and how much A3 really saves without Strata |
| `.initrd` contents (`lsinitcpio` on the boot image) | Loader 0.5 s: how small the image can get, the splash's share |
| One boot with `initcall_debug` | Kernel → password box: what runs from 0.4 to 2.4 s |
| Splash on simpledrm, test image (E2) | Password box at ~2.5 s; does the HDMI monitor show it; the flash when the Intel driver takes over |
| `systemd-analyze critical-chain` on the stock boot | Root → greetd 1.5–2.0 s |
| uwsm profile | greetd → Hyprland 0.3–0.6 s |
| TPM2 + PIN unlock on a test file (E3) | Unlock 0.3–0.6 s |
| One boot with the HDD unplugged (E1) | Whether any of the firmware's 5.7 s is ours |

---

## 8. Not proposed (and why)

- **No disk encryption, or no password at boot without a TPM:** gives up the
  protection the owner chose.
- **Removing the splash for a text prompt:** saves maybe ~1.5 s, but it's
  Omarchy's look and its LUKS prompt. Making it cheaper (E2) is the real fix.
- **Boot menu off for good** (Limine `timeout 0`): loses the Snapshots menu,
  which you want. systemd-boot gets the same speed and keeps the menu.
- **Hidden BIOS settings** (setup_var, modified BIOS): risk of bricking the
  laptop.
- **Keeping a boot image to resume many times:** corrupts the disk.

---

## Related Documents

- [Proposals and reviews](README.md) — every proposal, what each review fixed, the final decisions
- [P02 · Unlock in one second](P02-one-second-unlock.md) — Halve the password stretching (argon2id 2 s → 1 s)
- [R00 · Outside review, part 2: the path to 15 s](R00-outside-review/part-2-path-to-15s.md) — The bigger, riskier ideas for a 15-second boot and the research behind them
- [Documentation index](../docs/index.md) — every document and the reading order
