---
title: P06 · VM evidence: hibernation under lockdown
category: evidence
status: complete
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-13
updated: 2026-12-13
tags: [evidence, hibernation, lockdown]
related: [proposals/P05-neon/astra-review-2026-12-13.md, proposals/R01-fable-5.2/astra-review-2026-12-13.md]
depends_on: []
reading_time: 2 min
---

# Astra VM evidence — 2026-12-13

## Purpose

Five VM boots showing that the Omarchy kernel blocks hibernation under integrity lockdown, which rules out Neon's Fast Startup as specified.

---
**Scope.** Five QEMU software-emulated boots using the installed 7.3.6-11-omarchy kernel, a custom minimal PID 1, one virtual CPU and 512 MiB RAM. Both original VM system disks were read-only. The main VM disk containing personal storage was detached. No guest network. Scratch swap lived in a private host tmpfs directory and was deleted on exit.

| Boot | Observed result |
|---|---|
| Integrity lockdown | Verified shell read succeeded. Power states were freeze and mem. No disk option. |
| Default direct kernel boot without lockdown | Verified shell read succeeded. Linux wrote a hibernation image and powered off. |
| Fresh QEMU process | The saved kernel returned from hibernation and read the 87,974-byte shell file again. |
| Second resume attempt | No usable image. The test recorded fallback and powered off. It did not launch a full cold desktop. |
| Wrong expected digest under lockdown | dm-verity rejected the metadata. EROFS mount failed before shell access. |

The expected digest and block count come from the December v5-d2p-211806 journal. The salt comes from the verity superblock. The host also verified the full payload with veritysetup verify, exit 0. This checks consistency against a historical digest. A release must authenticate the digest from the signed UKI. The first development attempt to load the table as writable failed. The final mapping is read-only.

Serial output includes the kernel SHA-256. Guest clocks under TCG are unsuitable for performance comparison. The session lacked /dev/kvm, /dev/dri and swtpm. Direct kernel boot with forced integrity lockdown tests kernel policy only. The unlocked control used disposable plain swap, no secrets and no user login. The experiment does not validate UEFI Secure Boot, TPM release, replay protection, encrypted resume, the full session, GPU restore, A/B updates or end-to-end startup time.

## Reproduce from this directory on the same host

Requires the original sys.img and sys-hash.img under ~/vm, the matching kernel and modules, QEMU, static GCC libraries, zstd, cpio, dmsetup and util-linux. The runner uses temporary files. Its compiled init runs only inside QEMU.

```bash
veritysetup verify --hash=sha512 --data-blocks=2860843 ~/vm/sys.img ~/vm/sys-hash.img "$(awk '{print $12}' root.table)"
bash run.sh > repeat.log 2>&1
python3 check.py repeat.log
```

The test oracle expects this kernel's behavior. Investigate any change before revising it. Firmware keys, host power management, the installed VM and existing benchmarks were left untouched.

---

## Related Documents

- [P05 · Neon proposal: Astra's reassessment](../../P05-neon/astra-review-2026-12-13.md) — Astra 6.3's page-by-page review of Neon's immutable A/B, Secure Boot and Fast Startup proposal (neon-proposal-v2.md in this folder)
- [R01 · Fable 5.2 audit: Astra's cross-check](../../R01-fable-5.2/astra-review-2026-12-13.md) — Astra 6.3's check of Fable 5.2's 22-page audit of the Neon proposal (fable-5.2-audit.md in this folder): what holds up and what to change
- [Documentation index](../../../docs/index.md) — every document and the reading order
