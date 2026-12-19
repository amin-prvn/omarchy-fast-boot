---
title: P05 · Neon proposal: Astra's reassessment
category: review
status: complete
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-13
updated: 2026-12-19
tags: [review, neon, a-b, secure-boot]
related: [proposals/README.md, proposals/R01-fable-5.2/astra-review-2026-12-13.md, proposals/P06-astra-6.3/proposal.md]
depends_on: []
reading_time: 2 min
---

# Gemini Neon reconsidered by Astra 6.3

## Purpose

Astra 6.3's page-by-page review of Neon's immutable A/B, Secure Boot and Fast Startup proposal (neon-proposal-v2.md in this folder).

---
**2026-12-13 · P05 · All six pages.** The [source](neon-proposal-v2.md) says v2 internally and v3 in its filename. The external filename and checksum identify the reviewed copy. Threats 1 and 2 are missing. The owner now accepts hybrid shutdown if secure. That removes the earlier preference objection.

**Verdict.** Use the A/B architecture as the foundation of the experimental edition. Require the early cold path to work even on machines that cannot safely hibernate. Windows-style Fast Startup is an optimization candidate. The [VM tests](../P06-astra-6.3/lab/results.md) disqualify stock hibernation under integrity lockdown on the tested build.

| Pages | Keep | Required changes |
|---|---|---|
| 1–2 | Split public OS, private home and machine state. Bind the verity digest to the signed boot image. | Secure Boot authenticates signed executables, not every file on FAT. Specify each slot's exact root and tree. The GPT type alone cannot express the whole mapping and overlay policy. Reject arbitrary persistent /etc overrides. |
| 2–3 | One signing authority per workflow, authenticated storage and recovery tests. | Enforcing module signatures covers only some [lockdown restrictions](https://man7.org/linux/man-pages/man7/kernel_lockdown.7.html). TPM PCR 11 measures specific boot content and phases. It does not record every EFI application. Review [PCR semantics](https://man7.org/linux/man-pages/man1/systemd-cryptenroll.1.html), allowed boot paths and revocation. A PIN adds user presence and cannot by itself guarantee bus confidentiality. |
| 3–4 | Invalidate resume on updates and fall back safely. | An inactive home does not prove memory has been sanitized. [Dropping caches](https://docs.kernel.org/admin-guide/sysctl/vm.html#drop-caches) releases reclaimable data. It cannot certify erasure. Authenticate the resume source and enforce freshness independently of storage integrity. Follow the [kernel resume ordering](https://docs.kernel.org/power/swsusp.html). |
| 4–5 | Keep private dotfiles encrypted and provide compatible development tools. | Separate public shell code and settings from private overrides. Keep Wi-Fi secrets out of auto-unlocked machine state. Benchmark the KDF, TPM and complete desktop path. Container export cannot implement arbitrary host package hooks. |
| 5–6 | Versioned updates, rollback, graphics testing. | Define [boot assessment](https://systemd.io/AUTOMATIC_BOOT_ASSESSMENT/), a recovery image, downgrade policy and state rollback. Validate NVIDIA settings per driver. Do not equate launch of a display manager with successful login. |

**Timing correction.** The PDF describes a sequential path after resume. This is a property of that design. A different trusted greeter could prepare public resources while the password is typed. Whether resume beats cold boot depends on the time to the first interactive prompt and the work left after Enter. See the [combined plan](../P06-astra-6.3/proposal.md).

---

## Related Documents

- [Proposals and reviews](../README.md) — every proposal, what each review fixed, the final decisions
- [R01 · Fable 5.2 audit: Astra's cross-check](../R01-fable-5.2/astra-review-2026-12-13.md) — Astra 6.3's check of Fable 5.2's 22-page audit of the Neon proposal (fable-5.2-audit.md in this folder): what holds up and what to change
- [P06 · Astra 6.3: verified Omarchy with an early password prompt](../P06-astra-6.3/proposal.md) — Neon's split (verified public system, encrypted personal data) combined with Design 2's early password prompt
- [Documentation index](../../docs/index.md) — every document and the reading order
