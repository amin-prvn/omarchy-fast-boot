---
title: Proposals and reviews
category: design
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-19
updated: 2026-12-19
tags: [proposals, reviews, decisions, history]
related: [docs/how-it-works.md, docs/improvements.md, docs/investigation.md]
depends_on: []
reading_time: 9 min
---

# Proposals and reviews

## Purpose

How the Desktop 31 design came about: every proposal, what was wrong with it, what each review fixed, and the decisions I ended with.

## Table of Contents

- [The story in one picture](#the-story-in-one-picture)
- [Register](#register)
- [Each proposal and review](#each-proposal-and-review)
- [Final decisions](#final-decisions)
- [Folder layout](#folder-layout)
- [Adding a proposal or review](#adding-a-proposal-or-review)
- [Related Documents](#related-documents)

---

## The story in one picture

```mermaid
flowchart TD
  R00["R00 · Outside review<br>Dec 4"] --> P01["P01 · 15-second budget<br>Dec 4"]
  R00 --> P02["P02 · One-second unlock<br>Dec 4"]
  P01 --> P04["P04 · Boot while typing<br>Dec 6"]
  P03["P03 · Display fastset<br>Dec 6"]
  P05["P05 · Neon: immutable A/B<br>Dec 10"] --> R01["R01 · Fable 5.2 audit<br>Dec 13"]
  P04 --> P06["P06 · Astra 6.3<br>Dec 13–14"]
  P05 --> P06
  R01 --> P06
  P06 --> A["Desktop 1–30<br>Dec 14–16"]
  A --> R02["R02 · Opus 5.5 audit<br>Dec 16"]
  R02 --> D31(["Desktop 31<br>Dec 16–18 · 19.7 s"])
  P04 --> D31
  P03 --> D31
  P02 -. me, Dec 16 .-> X["Rejected:<br>keep the password cost"]
```

The short version: the idea that worked came early (**P04**, the system starts while you type). Neon's proposal added the safe way to split the disk. Fable's audit and Astra's tests removed what wasn't safe or possible (hibernation without kernel protection, TPM shortcuts). Astra's prototypes proved the speed on the laptop. The last audit found they weren't a fair comparison, so Desktop 31 rebuilt the idea on a complete Omarchy.

## Register

P = proposal, R = review. Dates are when each document was written.

| ID | Date | Author | Document | Status |
|---|---|---|---|---|
| R00 | Dec 4 | Outside reviewer (Claude Code session) | [Part 1: corrections and orders](R00-outside-review/part-1-2026-12-04.md) · [Part 2: the path to 15 s](R00-outside-review/part-2-path-to-15s.md) | Applied |
| P01 | Dec 4 | Claude Opus 5.5 | [A 15-second budget](P01-15-second-budget.md) | Historical |
| P02 | Dec 4 | Claude Opus 5.5 | [Unlock in one second](P02-one-second-unlock.md) | Rejected |
| P03 | Dec 6 | Claude Opus 5.5 | [Display fastset (A21)](P03-display-fastset.md) | Implemented (kernel patch K1) |
| P04 | Dec 6 | Claude Opus 5.5 | [The system starts while the password is typed](P04-boot-while-typing.md) | Adopted |
| P05 | Dec 10 | Neon (Gemini) | [Immutable A/B, Secure Boot and Fast Startup](P05-neon/neon-proposal-v2.md) (6 pages) · [Astra's reassessment](P05-neon/astra-review-2026-12-13.md) | Partly adopted |
| R01 | Dec 13 | Fable 5.2 (Claude) | [Independent audit of P05](R01-fable-5.2/fable-5.2-audit.md) (22 pages) · [Astra's cross-check](R01-fable-5.2/astra-review-2026-12-13.md) | Applied |
| P06 | Dec 13–14 | Astra 6.3 (Codex) | [Verified Omarchy with an early prompt](P06-astra-6.3/proposal.md) · [Revision 2](P06-astra-6.3/revision-2.md) · [19-second target](P06-astra-6.3/target-19.md) | Superseded by Desktop 31 |
| R02 | Dec 16 | Claude Opus 5.5 | [Project audit after Desktop 30](R02-opus-5.5/audit-2026-12-16.md) | Applied |

## Each proposal and review

### R00 Outside review

A separate reviewer session read every document after the first day of measurements.
- **It set the goal:** 22 s, what Windows 10 took on this laptop, then 15 s in part 2. It also explained why Windows was fast: its "Shut down" hibernates (Fast Startup), it doesn't stretch a disk password, and it shows the desktop before starting everything else.
- **It fixed the method:** one canonical timing table, cold boots only, a stock baseline before any change, and a wrong claim about Quickshell's code cache corrected.
- **It ranked the next tests:** boot loader, disk unlock, the shell's code cache, the services before the login.
- **Result:** all test changes were reverted and the stock baseline was measured. That baseline is the "Omarchy as installed" run in every comparison.

### P01 A 15-second budget

- **Proposed:** three routes to 15 s: tune every step (estimated 18–19.5 s), unlock with the TPM chip and a PIN, or hibernate.
- **Problem:** tuning alone couldn't reach 15 s, and both other routes trade security for speed. The estimates weren't measured.
- **Decision (mine, Dec 4):** tuning first, hibernation out, TPM + PIN last. On Dec 16 TPM + PIN was dropped too.

### P02 Unlock in one second

- **Proposed:** halve the password stretching (argon2id 2 s → 1 s), saving ~1 s on every encrypted boot. Each guess gets 2.3× cheaper for a thief; one extra letter in the password makes it 26× dearer.
- **Problem:** it lowers a security default, and it would make my comparison unfair.
- **Decision (mine, Dec 16):** rejected. Desktop 31 keeps the original cost.

### P03 Display fastset

- **Proposed:** the Intel driver switched the laptop screen fully off and on whenever a program lowered its color depth ("max bpc"), about 1 s per boot. A kernel fix keeps the screen lit.
- **Result:** built and proven on Dec 6 (−0.95 s at the password box). It became kernel patch K1 in Desktop 31, where the splash's laptop-screen step went from 1.16 s to 0.03 s.

### P04 The system starts while the password is typed

- **Proposed:** keep only personal data encrypted and boot the rest behind the password box. The first design was 1.3 s *slower*, because its box came after the whole desktop. Design 2 shows the box early: **−5.3 s in a VM** (19.1 s vs 24.4 s).
- **Problems:** VM only; the test image copied a whole home folder onto the unencrypted part (fine for a dummy, never for a real home); the login was a prototype.
- **Decision (mine, Dec 6):** adopted. Every later design builds on it.

### P05 Neon: immutable A/B, Secure Boot and Fast Startup

A 6-page design by Neon (Gemini), modelled on ChromeOS and Windows BitLocker with Fast Startup.
- **Proposed:**
  - two read-only system slots (EROFS + dm-verity) for atomic A/B updates;
  - a state partition unlocked by the TPM alone;
  - the home in a separate encrypted container (systemd-homed);
  - Windows-style Fast Startup: log out, then hibernate the clean system;
  - to allow hibernation under Secure Boot, **kernel lockdown turned off**;
  - software through Distrobox, system extensions and Flatpak.
- **Problems** (found by Fable's audit and Astra's tests):
  - turning lockdown off removes far more protection than hibernation needs;
  - a TPM unlock without a PIN can be tricked;
  - the resume image isn't authenticated;
  - the speed numbers were never measured (it said the home unlocks in "milliseconds", but the password stretching takes 2 s by design);
  - a read-only system breaks Omarchy's package-based updates, its 689 commands and 432 migrations;
  - several of its recommendations already ship in Omarchy 4.6.
- **Kept:** the split itself: a public, verifiable system and encrypted personal data. Astra's Desktop 1–30 used its verified read-only slot; Desktop 31 uses the split.

### R01 Fable 5.2: independent audit

A 22-page [audit of P05](R01-fable-5.2/fable-5.2-audit.md) against Omarchy 4.6.1 by Fable 5.2 (Claude). Verdict: don't adopt P05; harden what 4.6 has instead.
- **Recommended:**
  - R1: automatic rollback after a failed boot (boot counting);
  - R2: TPM + PIN unlock with a recovery key;
  - R3: one signed unified image holding the kernel, the boot image and the settings;
  - R4: keep hibernation off while Secure Boot is on;
  - R5: if an immutable Omarchy is wanted, build it as a separate experimental edition.
- **Astra's cross-check:** adopt R1, R3, R4 and R5; defer R2. Astra also corrected a claim that fixed-size slots always fit updates. Fable's own plan keeps the full-disk unlock before the boot, so it can't give Design 2's overlap; that's why the split went to the experimental edition.

### P06 Astra 6.3: verified Omarchy with an early prompt

- **Proposed:** Neon's split plus P04's early password box:
  - a verified read-only system slot (EROFS + dm-verity), with a second slot reserved;
  - machine state in RAM;
  - an encrypted home;
  - a cold boot that works on its own;
  - hibernation as an optional extra.
- **Tested:** Astra's VM tests showed the Omarchy kernel refuses hibernation under integrity lockdown, so Fast Startup was out. Revision 2 set a 19-second laptop target.
- **Result:** Desktop 1–30 on the laptop (Dec 14–16). Desktop 30 reached the wallpaper 14.6 s after the power button, not counting typing.

### R02 Opus 5.5 project audit

The audit after Desktop 30. Verdict: **the gain is real, but the comparison isn't fair yet.**
- Desktop 30 was a reduced system: no logind session or PAM login, no system bus, network, Bluetooth or audio, no user services, a trimmed Hyprland config.
- It booted straight from the firmware (0.51 s loader) while the original went through Limine (1.95 s).
- Its test home used a cheaper unlock (1.5 s instead of 2.1 s).
- Every build had diagnostics running, every claim rested on one boot, and 14 builds of shell tuning had gained 0.13 s.
- The proposals had drifted to TPM, hibernation and A/B updates, which I had since ruled out.

**Fix:** Desktop 31, a complete Omarchy built by the official installer, with the original's password cost and stock's boot path, and only the improvements that hold up. It reached **19.7 s** ([how it works](../docs/how-it-works.md)).

## Final decisions

| Decision | From | Why |
|---|---|---|
| Start the system while you type; encrypt only personal data | P04, P05 | The biggest gain, without weaker encryption |
| Keep the original password cost (argon2id, 1 GiB, 7 passes) | Me, Dec 16 (P02 rejected) | No security loss, and a fair comparison |
| No TPM unlock, with or without a PIN | Me (P01, R01 R2) | Keep the single password; not needed for the gain |
| No hibernation or Fast Startup | Me, Dec 4; P06 tests; R01 | The kernel blocks it under lockdown; turning lockdown off is a regression |
| No read-only verified system in Desktop 31 yet | R02 | Measure a complete Omarchy first; verification is the next hardening step |
| Boot like a fresh 4.6.1 install: systemd-boot, hidden menu | Me, Dec 16 | A fair comparison, no boot-menu tweaks |
| No shorter fade, no shorter boot menu | Me, Dec 16 | Same reason |
| Omarchy's default look, same apps | Me | Same reason |
| Firmware out of scope, except turning CSM off | Me, Dec 16 | The laptop is old; CSM is a setting, not firmware work |
| Fix the Intel display driver in the kernel | Me, Dec 16 | Kernel work counts as Linux work (P03, then K6 and K7) |

## Folder layout

```
proposals/
├── README.md                     this file
├── P01-15-second-budget.md
├── P02-one-second-unlock.md
├── P03-display-fastset.md
├── P04-boot-while-typing.md
├── P05-neon/                     Neon's proposal (Markdown) + Astra's reassessment
├── P06-astra-6.3/                proposal, revision 2, target, VM and image tests
├── R00-outside-review/           the two parts of the Dec 4 review
├── R01-fable-5.2/                Fable's audit (Markdown) + Astra's cross-check
└── R02-opus-5.5/                 the Dec 16 audit
```

Both PDFs were converted to Markdown with their text as written; a few passages of Fable's audit about stock Omarchy are shortened in this copy while a report to the Omarchy team is pending.

## Adding a proposal or review

- Give a proposal the next P number and a review the next R number, in a folder or file named `<ID>-<short-name>`.
- Start it with the same header block as the other documents (title, status, authors, created, updated, related).
- Add a row to the [register](#register), a short section under [each proposal and review](#each-proposal-and-review), and any new decision to [final decisions](#final-decisions).
- Never rewrite an old proposal; mark its status instead.

---

## Related Documents

- [How it works](../docs/how-it-works.md) — the design these proposals led to
- [Desktop 31 improvements](../docs/improvements.md) — every change in the final build
- [Investigation log](../docs/investigation.md) — the measurements behind each decision
- [Documentation index](../docs/index.md) — every document and the reading order
