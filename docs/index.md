---
title: Documentation index
category: meta
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-19
updated: 2026-12-19
tags: [documentation, index, onboarding]
related: [docs/how-it-works.md, docs/improvements.md, proposals/README.md]
depends_on: []
reading_time: 4 min
---

# Documentation index

## Purpose

List every document in this repository, say what each one is for, and give the reading order.

## Table of Contents

- [Read these first](#read-these-first)
- [All documents](#all-documents)
- [How the documents are written](#how-the-documents-are-written)
- [Glossary](#glossary)
- [Related Documents](#related-documents)

---

## Read these first

1. [README](../README.md): the result, the test machine and every improvement in one page.
2. [How it works](how-it-works.md): the encryption split that gives most of the gain.
3. [Desktop 31 improvements](improvements.md): every change in detail.
4. [Hardware](hardware.md): which change helps which machine.
5. [How I did it](how-i-did-it.md): the laptop, the partitions, the test method.
6. [Proposals and reviews](../proposals/README.md): how the design came about.

AI agents: see [AGENTS.md](../AGENTS.md) for the reading order and the rules that keep a rebuild safe and comparable.

## All documents

| Document | Category | Status | What's in it |
|---|---|---|---|
| [how-it-works.md](how-it-works.md) | design | active | The problem with full-disk encryption, the split, what stays encrypted, how safe it is |
| [improvements.md](improvements.md) | design | active | Every Desktop 31 change: what, why, evidence, files, upstream target |
| [hardware.md](hardware.md) | reference | active | Which change helps Intel, AMD, hybrid and NVIDIA machines |
| [how-i-did-it.md](how-i-did-it.md) | method | active | The machine, the SSD changes, one-time boots, measuring |
| [investigation.md](investigation.md) | research | complete | The full research log, findings F1–F153 |
| [timings.md](timings.md) | reference | complete | Every measured boot, stage by stage |
| [pr-candidates.md](pr-candidates.md) | reference | active | Where each change could go upstream |
| [credits-and-links.md](credits-and-links.md) | reference | active | Work by others I built on, and a chronology |
| [tpm-explained.md](tpm-explained.md) | background | complete | What TPM unlock is and why I didn't use it |
| [proposals/README.md](../proposals/README.md) | design | active | Every proposal and review, and the final decisions |
| [evidence/](../evidence/) | evidence | complete | Boot charts and Astra's Desktop 25–30 reports |

## How the documents are written

Every document starts with a header block:

| Field | Meaning |
|---|---|
| `title` | The document's name |
| `category` | design, method, research, reference, background, proposal, review, plan, evidence, guide or meta |
| `status` | `active` (still updated), `complete` (finished), `historical` (kept as written), `adopted`, `implemented`, `rejected` or `superseded` (proposals) |
| `audience` | Who it's written for |
| `authors` | Who wrote it |
| `created`, `updated` | When it was written and last changed |
| `related`, `depends_on` | Documents to read next, and documents to read first |
| `reading_time` | About 220 words per minute |

Then a **Purpose**, a **Table of Contents**, the body and **Related Documents**.

Names used everywhere:
- **F-numbers** (F1–F153): findings in the [investigation log](investigation.md).
- **P and R numbers**: proposals and reviews in [proposals](../proposals/README.md).
- **Change codes**: A (changes tested on the installed Omarchy), and in Desktop 31 D (design and splash), B (boot image), K (kernel and display), S (shell), Q (Quickshell's compiled-code cache), W (warm-up), U (logs), O (Omarchy helpers), T and M (tests and measurement).
- **Timing sections** (A, B, … AU): series in [timings](timings.md).
- **Desktop N**: a test build. Desktop 1–30 were Astra's prototypes; Desktop 31 is the final build, with versions 0.1 to 0.2-14.

## Glossary

| Term | Meaning |
|---|---|
| Boot image | The small system the boot loader starts first (the initramfs, here inside a UKI). On stock Omarchy it asks for the password |
| UKI | Unified kernel image: kernel, boot image and settings in one file |
| LUKS2 | Linux disk encryption |
| argon2id | The slow, memory-hungry function that turns the password into the disk key, so guessing is expensive |
| dm-verity, EROFS | A read-only file system whose every block is checked against a signed hash at read time |
| Splash | Omarchy's boot screen with the logo and the password box |
| Fastset | A screen change the display driver can apply without switching the screen off |
| CSM | Legacy BIOS support in the firmware; on this laptop it added 5–6 s |
| BootNext | A firmware setting that starts another boot entry once |
| Hybrid laptop | A laptop whose screens run on the CPU's graphics, with a second GPU for heavy work |

---

## Related Documents

- [How it works](how-it-works.md) — the core idea
- [Desktop 31 improvements](improvements.md) — every change
- [Proposals and reviews](../proposals/README.md) — how the design came about
