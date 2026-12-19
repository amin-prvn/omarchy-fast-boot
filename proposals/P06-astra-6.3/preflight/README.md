---
title: P06 · Dev checkout update preflight
category: evidence
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-13
updated: 2026-12-13
tags: [evidence, preflight]
related: [proposals/P06-astra-6.3/vm/README.md]
depends_on: []
reading_time: 10 min
---

# Dev checkout update preflight — 2026-12-13

## Purpose

The checks Astra ran before updating the Omarchy dev checkout, so the original system stayed safe.

---
Omarchy reports dev, active checkout ~/omarchy on quattro at 03326da510832d78357f678c7162dcdeccf86ba0. Installed omarchy-dev is 4.6.0.r8867.g7f322c4-1. Kernel package is 1:7.3.6-11. The December VM image has the same OS build ID. It does not track checkout edits automatically.

The cached origin/quattro at 3f284359768be4dce2bfe0ad23fd92bcfe515d6b is 157 commits ahead. The remote was unreachable from this session. The worktree contains 22 modified and two untracked files. Eight modified files overlap the cached update, including the launcher, splash stop and startup cover. The updater runs git pull --ff-only on this checkout. Do not discard these edits or force a pull. The root had 19 GiB free, above the updater's 10 GiB minimum. The boot partition had 714 MiB free. No system snapshot or boot-space guarantee has been established.

dev.patch contains the tracked working diff against that HEAD. The reverse dry run passed. untracked.tar holds both new files. status.txt records paths. This is a local checkout backup only. Keep it private. There was no system update, reset, stash, live shell restart or host reboot.

Before a live update, compare with a fresh upstream in a separate writable worktree, reconcile the experimental edits and confirm recovery. Use the supported omarchy update workflow. Verify the resulting shell with the project's preflight before considering a host reboot. The isolated VM launcher does not need a host update.

## Update rehearsal

Run `bash proposals/astra-6.3/preflight/check-update.sh` from the project root without sudo. It verifies the backup and checks the current edits, checks the live quattro commit, reuses local Git objects read-only, fetches missing data into a private rehearsal directory and attempts a three-way replay of the 22 tracked edits there. It checks both untracked names for upstream collisions. It only checks out edited paths. The review directory is incomplete by design. Never run Omarchy from it. Inspect revision.txt, apply.log and any conflicted files. A clean replay still requires review of behavior and migrations.

On December 13 the offline control passed against 03326da51. A local Git fixture passed the fetch and replay test. The cached upstream lacked the file contents for all eight overlapping paths. The live fetch failed DNS resolution in the assistant session. No host files were updated.

### Interrupted transfer · 2026-12-13

The owner received an early EOF during the full fetch. The temporary pack in rehearsal.oIWONtc1 was incomplete. Two recovered blobs matched the cached 3f2843597 tree by Git object ID. A local fixture using these files reproduced both conflicts.

* bin/omarchy-launch-shell (52c584509efd9fb0ee73ee6e5a687683798bd5ab) introduces cover, intro and Qt environment handling where the local launcher passes screen-sized background copies. Preserve the upstream settings when integrating the copy lookup.
* default/splash/stop (9e78147649da3d2f6a93cc6d39c141aaeac37e02) adds a native splash daemon release path. The local Quickshell progress shortcut only applies to the older fallback. Review the matching session and cover before porting it.

The revised script retries transfers twice, uses HTTP/1.1 per invocation, requests tree metadata only for an unknown tip and batches missing edited files by object ID. TLS checks remain enabled. The offline control passed and the local fixture fetched just the two missing files and listed both conflicts. The remaining six overlaps and the live remote tip still need checking.

### Partial clone retry · 2026-12-13

The owner confirmed the live tip at 3f284359768be4dce2bfe0ad23fd92bcfe515d6b. All eight requested blobs were absent after three zero-object transfers. Reproduced locally with a partial clone and bitmap-enabled server. Advertising the cached commit as complete allowed the server to omit its missing blobs. Downloads now run without alternates or negotiation of existing commits. If the batch fails, the checker requests individual files pinned to the same commit and checks each Git blob ID before importing. Run `bash proposals/astra-6.3/preflight/test-update.sh` for the isolated regression fixture. The real replay still needs a connected run.

### Successful fetch and reconciliation · 2026-12-13

Rehearsal Wlcs0Mz7 downloaded all eight blobs. Six conflicts, sixteen clean merges. Preserve that directory and the original backup. See the isolated revision-specific port for the decisions, checks and remaining review.

### Real laptop readiness · December 13

The owner selected hardware for all subsequent performance measurements. The cached branch advanced to 02e76235, adding a path migration after the guest revision. The five changed paths do not overlap the port. Run `bash proposals/astra-6.3/preflight/host-check.sh` as the normal user. Three read-only sudo commands inventory boot files and root snapshots. It also collects five pinned objects for review and reports the remote tip. The local phase passed here. The privileged and network phases require the laptop environment. This inventory does not make a backup or verify bootability.

### Host inventory and recovery preparation · 2026-12-13

Owner confirmed quattro 02e76235e87652723ee6de22df2f17e2787d2ae7 and five verified objects. Root has 19 GiB free and /boot has 714 MiB. Both Linux UKIs and Limine files are present. Btrfs reports @/.snapshots and Snapper listed up to 40 on December 10. This resolves the subvolume question on hardware. No snapshot boot was tested.

The five new paths change shell and SSH PATH precedence, documentation and tests. The exact PAM environment line targeted by migration 1797182527.sh is present. The duplicate dsh commands both report 0.2.2-rc.5. Local replay against the new tree, reverse patch, syntax and upstream dev-env-path tests passed via `bash prepare.sh --local`. A 70-object two-batch fixture passed via `bash test-prepare.sh`. A temporary copy of the real checkout and settings archive passed comparisons.

Run `bash proposals/astra-6.3/preflight/prepare.sh` as the normal user. It checks revision and edits, copies the checkout into a private home folder, downloads missing objects into a separate Git directory, applies and reverses the port there, backs up selected settings and migration markers, and reads /boot twice for a byte comparison. The rehearsal relies on original for Git objects. Keep the entire folder private and together. The original directory is a copy of the partial clone including edits. The archives are local recovery material on the same drive, not a full home or disk backup. Do not execute code from the rehearsal.

Before switching the live checkout, recheck drift and create a fresh root snapshot with a verified Limine entry. Snapshot creation can change /boot via the installed sync plugin. Keep the earlier boot archive. Follow the A22 then A6 transition order in port-3f284359/review-notes.md. The supported updater, migration checks, image verification and live shell preflight are still outstanding. Do not reboot from the updater.

### Live update handoff · 2026-12-13

Preparation passed on the laptop. Keep ~/astra-recovery.m6iCZo0z including original, rehearsal, settings and boot archives. The saved menu and four BLAKE2b image hashes matched the active kernels and snapshot 40. The menu check verifies references and file contents only. No restore was booted.

Run `bash proposals/astra-6.3/preflight/update-laptop.sh --test` for the isolated Git rehearsal. It passed with both transitions, rollback including the untracked file timestamps, and 28 expected migration names. The updater lock survived a mock PTY launch. No packages or migrations ran in that test. The changed scripts/preflight.sh checks the shell's desktopReady response and failed closed on simulated missing readiness and ERROR. A real desktop pass is outstanding.

The same command without --test is the live update. Save work and connect AC first. It checks the remote, creates a root snapshot and checks the corresponding menu paths and kernel images against the saved archive before changing the checkout or splash configuration. It retains a stash and uses a temporary nontracking branch to keep the reviewed dev revision pinned. The package repositories remain rolling. The updater runs with -y and OMARCHY_UPDATE_UNATTENDED=1 to suppress reboot prompts. It may restart the browser, services and shell. The existing swap setup matches a pending migration. This does not deploy the experimental split disk or fast startup.

The update.* directory contains the snapshot number, stash ID and verification files as steps complete. The original greetd and parked overrides have .astra-N suffixes for snapshot N. Before package updates start, a failed transition attempts to undo the overrides and checkout switch. After the updater starts, keep the current session open on any failure. Inspect /tmp/omarchy-update.log and the recorded phase before resuming. Do not mix an old root with the new home checkout without checking session compatibility. No automatic package rollback or reboot. The A21 module is specific to 7.3.6-11-omarchy. Check DKMS, both images, splash implementation, actual kernel and live desktop before considering a hardware boot.

### First live attempt · 23:07

update.8WFpvt32 imported 1,003 Git objects. No snapshot was created and the checkout stayed at 03326da51. Byte 1,394,830,991 was offset 142 in the tar header of ./limine.conf (mtime). The journal shows limine-snapper-sync updated that file at 23:05:12 during hourly Snapper cleanup. The original cmp stopped at the first difference. The remaining live contents still need comparison.

compare-boot.py checks the full ordered file set, file bytes and metadata, allowing mtime changes only on ./limine.conf and ./limine.conf.old. test-boot-compare.py passed, and streaming a copy of the complete backup with both timestamps advanced passed. Retry update-laptop.sh with the original backup. Keep the snapshot and image checks enabled.

### Snapshot 41 and interrupted mirror refresh · 23:10

The second run matched the ESP except for limine.conf mtime. Record update.9atW4Vm2 includes the stash ID and snapshot 41. Both kernels and their recovery entries passed. The pinned checkout and A22/A6 transition completed. The updater created another snapshot, then timed out fetching multilib.db during keyring database sync. The pacman log showed no package transaction. Some sync databases had refreshed. Keep this session open and avoid independent package installs.

Use `bash proposals/astra-6.3/preflight/resume-update.sh` for this state only. It checks the original stash, pinned working diff, parked files, pending migrations, pacman history, existing mirrors and recovery menu before starting the supported updater. The normal updater repeats its own snapshot step. Do not start update-laptop.sh again. If a transaction has started, inspect logs before further action.

The initial port wrote bin/omarchy-background-startup-copy as 0644. The patch now uses 0755. Resume checks the exact file first and corrects its mode after the recovery checks. A new explicit executable assertion and the isolated port tests passed. The local resume checks passed and simulated mirror timeout stopped before recovery. Live network, privileged checks, packages, migration execution and desktop preflight remain outstanding.

### Keyrings updated, main package retrieval interrupted · 23:16

The 23:13 transaction upgraded archlinux-keyring and omarchy-keyring only. The system upgrade failed on five large downloads. Pacman retained 572.2 MiB in partial files. Its next preview reported 186 targets and 2462.5 MiB remaining. The history check now permits exactly the recorded keyring transaction after the original failure. A later installation requires fresh review.

The same resume-update.sh now runs cache-update.sh before invoking the updater. Pacman downloads partial and large targets individually with -Sw -dd, then resolves the entire upgrade with -Sw -u and checks the cached files against the preview SHA-256 values. Only Omarchy performs installation and it refreshes the repositories again, so a newer package can still require another download. The existing snapshot 41 and pinned checkout remain the recovery references. The updater can create its own additional snapshot. No mirror or global pacman settings changed.

The local guard passed, the single-target preview resolved just NVIDIA utilities, and the full download preview matched the 186-target plan. test-cache.sh simulated an interrupted transfer, retry and corrupt cache rejection. No live transfer or install occurred during these tests.

### Owner removed Claude Desktop during caching · 23:27

Owner confirmed the removal of claude-desktop 18.19841.1-1. The updated reviewed-transactions.txt permits that exact completed transaction alongside the keyrings. All 185 other targets match the earlier repository, name, filename and SHA-256 list. The local package database check passed. Every cached target passed SHA-256 verification. The resume script skips the download-only transaction when all files are present. Omarchy still refreshes databases at installation. The main installation and live preflight remain pending.

### Repeated multilib timeout · 23:36

The curl probe succeeded but a separate Pacman database transfer failed at the signing key step. No additional transaction appeared. The 185-target plan still showed zero bytes remaining. resume-update.sh now runs a single real Pacman refresh before the cache and updater steps. It uses a root-owned temporary config under /run with ParallelDownloads set to 1. It retries the refresh up to four times and removes the temporary config on exit. Normal timeouts remain active. The configured repositories and signature policy stay unchanged.

After success the script records the four database hashes. Private copies of the pinned keyring and Pacman helpers on the updater's PATH verify those hashes and reuse the refreshed databases for keyrings and the full upgrade. The systemd scope, normal Omarchy updater and signature checks remain in use. These copies affect this invocation only. The updater can still create an additional snapshot after the refresh. test-sync.sh covers config equivalence, argument preservation, changed databases, transient and persistent failures and cleanup with simulated privileged operations. Live connectivity and installation remain untested here.

### Update completed · December 13, 23:53

Owner reported the final success marker for update.9atW4Vm2. Stop using the update and resume scripts. Quattro is at 02e76235 and the Astra patch reverse check passed. The package database check passed with no pending Omarchy migrations. Installed session units, greeter, login-session, stop and hybrid hook matched the reviewed checkout. Both image inventories show encrypt, resume, native splashd and stock i915. The A21 patched module belonged to 7.3.6-11-omarchy and is absent on 7.3.6-17-omarchy. Account for this when measuring. NVIDIA 580.196.11 is installed for both new kernels with matching module versions. DKMS warned for the previous running -11 kernel. Android Studio remained at 2026.2.2.11-1 after a 404. Owner wants it skipped. No retry or permanent package pin.

The assistant session could read the Hyprland lock file but could not see its PID or connect to its socket. The desktop preflight stopped before reload. Run bash scripts/preflight.sh in a laptop terminal. No reboot until a live pass.

### Owner live preflight passed

Owner ran scripts/preflight.sh on the laptop, confirmed the expected ten checkout changes, a clean Hyprland reload, shell readiness and cover clearance, and reported normal operation. The first cold boot with the new kernel and login path remains untested. Leave Android Studio untouched.

---

## Related Documents

- [P06 · Disposable Omarchy VM](../vm/README.md) — How the disposable test VM for Astra's design was built and used
- [Documentation index](../../../docs/index.md) — every document and the reading order
