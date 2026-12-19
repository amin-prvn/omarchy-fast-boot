---
title: R01 · Fable 5.2 audit: Astra's cross-check
category: review
status: complete
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-13
updated: 2026-12-19
tags: [review, fable, audit]
related: [proposals/README.md, proposals/P05-neon/astra-review-2026-12-13.md]
depends_on: []
reading_time: 2 min
---

# Fable 5.2 audit and proposal — Astra cross-check

## Purpose

Astra 6.3's check of Fable 5.2's 22-page audit of the Neon proposal (fable-5.2-audit.md in this folder): what holds up and what to change.

---
**2026-12-13 · R01 · [22-page audit](fable-5.2-audit.md).** Reviewed after [Astra revision 1](../P06-astra-6.3/proposal.md). This is a targeted review of findings and recommendations. No separate Fable proposal file was present. Section 10 contains its proposal.

## What holds up

* The local v4.6.1 tag resolves to 9cf54d3968224fa84cb3e8e8c326b62a0f6f4a6c. Its Git tree contains 689 entries under bin and 432 under migrations. Those counts establish scope. They do not measure how many changes are necessary.
* S-01 and R4 match [our lockdown experiment](../P06-astra-6.3/lab/results.md) on 7.3.6-11-omarchy. Fable names 7.3.6-17. Repeat on that exact build before extending the result.
* Fable correctly treats the proposed resume and TPM timings as assumptions. Its own scheduling and performance estimates also need measurement.

## Changes before adoption

| Recommendation | Astra assessment |
|---|---|
| R1 boot counting | Adopt for systemd-boot installations. Verify entry ordering, snapshot compatibility and rollback after broken login. Choose a session health check over greeter-only success. |
| R2 TPM + PIN with empty PCR selection | Defer this configuration. A PIN adds a secret but empty PCR selection does not bind release to the intended boot environment. Establish R3, recovery and boot policy first. Measure the extra prompt and KDF. Avoid reusing a user's account password for independent credentials by default. |
| R3 signed UKI | Adopt. Audit the scope of any local db signing authority, addons and trust in older boot binaries. A local general signing key may authorize more than configuration. Prefer a small fixed boot policy where possible. |
| R4 sleep policy | Keep integrity lockdown for all release candidates. Test hybrid startup if an authenticated resume mechanism becomes available. |
| R5 separate edition | Use this route for the requested redesign. Fable's preferred mutable system keeps full-root unlock on the critical path. It cannot by itself reproduce Design 2's service startup during typing. |

Treat S-02 through S-04 as conditional risks. Fable acknowledges that it did not demonstrate them. Track separate tests for accepted boot chains, resume source identity and machine-state identity. Page 18's claim that fixed slots always fit updates is incorrect. Check compressed payload, tree, EFI space and temporary staging before activation. A passphrase also cannot guarantee recovery after damaged media or lost volume metadata.

**Decision for comparison.** Keep Fable D as a compatibility baseline. Evaluate Fable E with Neon's A/B layout and Astra's early prompt. Use the same user-ready endpoint and publish separate results for each. No timing winner has been established.

---

## Related Documents

- [Proposals and reviews](../README.md) — every proposal, what each review fixed, the final decisions
- [P05 · Neon proposal: Astra's reassessment](../P05-neon/astra-review-2026-12-13.md) — Astra 6.3's page-by-page review of Neon's immutable A/B, Secure Boot and Fast Startup proposal (neon-proposal-v2.md in this folder)
- [Documentation index](../../docs/index.md) — every document and the reading order
