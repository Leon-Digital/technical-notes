# A restored systemd unit is not a verified runtime rollback

**Published:** 2026-12-25  
**Scope:** Review of a local deployment wrapper and isolated Linux test fixtures. AI-assisted development and reporting.

## The problem

During review of a deployment/rollback wrapper for a local service, we found that it could restore the old unit file on disk and still misclassify the service's running configuration.

The wrapper called `systemctl daemon-reload` but did not check its exit status. It then started the service and checked the restored unit's file hash alongside general service-state properties. If the manager had not loaded the restored configuration, these checks could incorrectly report a return to the original execution mode.

This was a defect in our candidate wrapper, not a newly discovered systemd vulnerability. The problematic production outcome was not observed; it was identified by source review.

## The correction

We separated three different observations:

1. **Disk state:** the intended unit file and its expected hash are restored.
2. **Manager state:** `daemon-reload` must succeed before the rollback proceeds to start the service.
3. **Runtime evidence:** the observed main process must match the expected execution mode, in addition to the applicable service-state checks.

The revised candidate rejects a failed reload and a missing, malformed or unexpected process argument sequence. The launch modes in our test fixtures are deliberately distinguishable. Reading `/proc/<pid>/cmdline` is useful corroboration in this controlled environment, not a general authentication mechanism: a process can modify its displayed arguments, and a PID alone is not a durable identity.

It is better to report a blocked or incomplete rollback than to claim success based only on restored files.

## Evidence

A rootless check of the revised candidate passed compilation, argument-validation cases, injected reload result cases and cross-mode classification checks. The final isolated KVM rehearsal on 2026-12-25 reported **15/15 checks passed**.

| Evidence | Scope |
| --- | --- |
| Real process command-line reads | Harmless fixture processes with distinguishable argument sequences |
| Reload error and success paths | Injected exit statuses; not an actual failing systemd reload |
| Ordering check | Reload gate before a service restart in the reviewed source |
| Real systemd socket activation | An `Accept=yes` socket started one concrete template-service instance |
| Socket stop behaviour | With `RemoveOnStop=no`, the filesystem socket entry remained after the socket unit stopped |

Earlier rehearsal attempts exposed errors in the test harness itself: filename mismatches, a missing Python import and a template-unit query without an instance identifier. Those unsuccessful attempts do not constitute evidence of candidate failure or success for checks that never ran. The final rehearsal used the corrected harness. 

## Practical lesson

A rollback receipt should distinguish restored files, successfully applied manager configuration and verified running behaviour. A file hash establishes content integrity, not the live operating state. A successful process start alone establishes neither the intended execution mode nor correctness of subsequent work.

Likewise, a passing isolated test of helper functions must not be presented as a passing end-to-end deployment transaction. Record exactly what was exercised, which responses were simulated and which planned checks never ran.

## Limitations

The candidate wrapper's complete apply/rollback transaction was **not** executed in this rehearsal. The production service was not changed; no production rollback, failed live reload, complete transaction recovery, or model inference was performed. Full-transaction testing remains separate and open.

This note summarizes reviewed internal test documentation, not raw logs or a runnable reproducer. No deployment configuration, internal identifiers or private data are included.
