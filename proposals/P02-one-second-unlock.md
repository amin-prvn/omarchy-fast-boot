---
title: P02 · Unlock in one second
category: proposal
status: rejected
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-04
updated: 2026-12-14
tags: [proposal, encryption, argon2id]
related: [proposals/README.md, docs/tpm-explained.md]
depends_on: []
reading_time: 4 min
---

# Proposal: unlock the disk in 1 second instead of 2

## Purpose

Halve the password stretching (argon2id 2 s → 1 s). I rejected it on December 16: the comparison keeps the stock password cost.

## Table of Contents

- [1. The idea in one paragraph](#1-the-idea-in-one-paragraph)
- [2. Why the stretching exists](#2-why-the-stretching-exists)
- [3. The numbers](#3-the-numbers)
- [4. How to do it right](#4-how-to-do-it-right)
- [5. Fair counterpoints (put these in the proposal too)](#5-fair-counterpoints-put-these-in-the-proposal-too)
- [6. What Omarchy could do (options for the team)](#6-what-omarchy-could-do-options-for-the-team)
- [7. On the owner's laptop (after the 2 stock baseline boots)](#7-on-the-owners-laptop-after-the-2-stock-baseline-boots)

---
**Date:** 2026-12-04 · **Status:** proposal, to be shared with the Omarchy team
as an idea (GitHub Discussion or issue), **not a PR**. The owner applies it on
their own laptop after the stock baseline boots (section 7).
Math and sources: [investigation.md](../docs/investigation.md) F24.

---

## 1. The idea in one paragraph

Every encrypted Omarchy install spends about **2 seconds** after Enter just
"stretching" the password (argon2id), on every boot. That is cryptsetup's
default target, and Omarchy's installer copies it (`iter_time 2000` in
`install/provisioning/luks-rekey.sh`). A 1-second target saves **~1 s on every
boot of every encrypted machine**. The security cost is small: it makes an
attacker's guesses about 2.3× cheaper, while **adding one random letter to
the password makes them 26× more expensive**. One letter more than pays for
it, about 11 times over.

## 2. Why the stretching exists

If a laptop is stolen, the thief copies the disk and tries passwords on their
own graphics cards (an "offline" attack). The boot screen is never used, so a
"wait 30 s after 2 wrong tries" rule can't stop them; without a TPM chip
nothing can enforce such a rule. What slows the thief down is the cost of
each guess. argon2id makes each guess need a lot of time **and** 1 GiB of
memory, so a graphics card can only try a few dozen per second.

## 3. The numbers

Attacker speed, estimated from a public hashcat Argon2id benchmark on one
NVIDIA L40S (a data-center GPU, rentable at about $1 per hour):

| Unlock setting | Guesses per second, one GPU |
|---|---|
| Today: 1 GiB, 7 passes (~2.1 s on this laptop) | ~35–45 |
| Proposed: 1 GiB, 3 passes (~1 s) | ~80–105 |

Average time for one GPU to find the password (half of all possibilities):

| Password | Today (2 s) | Proposed (1 s) |
|---|---|---|
| A common or leaked password | 2 days | 1 day |
| 6 random lowercase letters | 45 days | 19 days |
| **7** random lowercase letters (one more) | **3.2 years** | **1.4 years** |
| 8 random lowercase letters | 83 years | 36 years |
| 4 random words | 1.4 million years | 0.6 million years |

Read it this way:

- Going from 2 s to 1 s moves every row a little (2.3×).
- Adding **one letter** moves a row **26×**: 6 letters at 2 s (45 days) is
  far weaker than 7 letters at 1 s (1.4 years).
- A weak password is weak at 2 s too, and a strong one is safe at 1 s too.
  The password matters much more than the stretching time.

## 4. How to do it right

- **Keep the memory at 1 GiB and lower only the passes** (7 → 3). The memory
  is what stops graphics cards running many guesses at once.
- Don't just pass `--iter-time 1000` to cryptsetup. On this laptop its
  benchmark then **lowers the memory to 565 MiB** (4 passes), which makes
  guesses ~3.2× cheaper instead of ~2.3×. Set the values explicitly:
  `--pbkdf argon2id --pbkdf-memory 1048576 --pbkdf-parallel 4
  --pbkdf-force-iterations 3` (or the per-machine equivalent: the pass count
  that gives ~1 s at 1 GiB).

## 5. Fair counterpoints (put these in the proposal too)

- cryptsetup **raised** its default from 1 s to 2 s on purpose in version
  1.7.0 (2015, for PBKDF2), and kept 2 s for argon2id in LUKS2. Its
  maintainers chose 2 s as the balance.
- Most people don't use random passwords, and an attacker tries common ones
  first. For them, 2× matters less than the password itself, but it is still
  2× less protection.
- Graphics cards get faster every year, which eats into any margin.
- Fedora, Ubuntu and the others use the 2 s default too, so Omarchy would be
  the one that differs.

## 6. What Omarchy could do (options for the team)

1. Change the installer's target to 1 s with memory fixed at 1 GiB
   (`luks-rekey.sh` calibration). Every new install saves ~1 s.
2. Make it a choice in `omarchy drive password` (opt-in "faster unlock"),
   default unchanged.
3. Pair either one with a hint in the installer to use 4 random words, which
   adds far more security than 1 s takes away.

Where to propose it: a GitHub Discussion or an issue on omacom/omarchy, with
this page's numbers and our measured boot saving. The team decides; it's a
security default, so a PR without their agreement first would likely be
closed.

## 7. On the owner's laptop (after the 2 stock baseline boots)

One variable at a time: do this only after the baseline boots, then take 2
more boots. Steps (the owner runs them; they need `sudo` and the password):

1. Measure today's unlock exactly: `bash ~/hdd/loading\ time/scripts/unlock-time.sh`
   (prints the settings and times one unlock check; the password is typed
   at a hidden prompt and never saved).
2. Back up the LUKS header to a USB stick kept somewhere safe (it opens the
   disk with the current password, so treat it like a key):
   `sudo cryptsetup luksHeaderBackup /dev/disk/by-partuuid/200b179d-b697-4231-83ae-f7177d15f5f8 --header-backup-file /run/media/<usb>/luks-header.img`
3. Change the setting of the password's slot (asks for the password):
   `sudo cryptsetup luksConvertKey --pbkdf argon2id --pbkdf-memory 1048576 --pbkdf-parallel 4 --pbkdf-force-iterations 3 /dev/disk/by-partuuid/200b179d-b697-4231-83ae-f7177d15f5f8`
4. Measure again with step 1's script. Expect ~1.0 s (estimated from timing
   argon2id at 3 vs 7 passes on this CPU).
5. Two cold boots; their rows go in timings.md. Expect root mounted, and
   everything after it, ~1.1 s earlier relative to Enter.

Undo: run step 3 again with `--pbkdf-force-iterations 7` (or restore the
header backup).

---

## Related Documents

- [Proposals and reviews](README.md) — every proposal, what each review fixed, the final decisions
- [TPM unlock explained](../docs/tpm-explained.md) — What TPM unlock is, why Windows uses it, and why Omarchy (and this project) does not
- [Documentation index](../docs/index.md) — every document and the reading order
