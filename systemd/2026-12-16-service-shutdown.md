# Validating systemd service shutdown across process groups

Technical field report — 2026-12-16 — Leon-Digital

## Scope

We checked the documented shutdown behavior of systemd for synthetic processes, including a child in a separate session and process group that remained in the same service cgroup. This is a practical validation, not a report of a newly discovered systemd defect.

## Environment and method

- Running systemd manager: 257.13-1~deb13u1
- Linux kernel: 6.12.118+deb13-amd64
- Unified cgroup v2
- Two sequential transient system services, each with a synthetic Python parent and child. The child was launched in a new session. Both processes were verified to remain in the same service cgroup.
- Effective properties verified in both runs: KillMode=control-group, KillSignal=SIGTERM, FinalKillSignal=SIGKILL, SendSIGKILL=yes, SendSIGHUP=no, TimeoutStopSec=30s, Restart=no, Delegate=no.
- DynamicUser and restrictive service sandboxing were used. An external observer collected monotonic timestamps, process identities (PID and start time), group membership, journal events and available exit statuses. The controller used systemd-run --wait --collect and captured evidence outside the service cgroup.

## Observations

| Event (seconds after stop request) | A: cooperative | B: non-cooperative |
|---|---:|---:|
| Main SIGTERM handler | 0.016392 | 0.016536 |
| Child SIGTERM handler | 0.016481 | 0.016572 |
| Main SIGCONT handler | 0.016397 | 0.016541 |
| Child SIGCONT handler | 0.016484 | 0.016579 |
| Last live sample, main | 1.035361 | 29.958849 |
| Last live sample, child | 0.931021 | 29.958849 |
| Manager escalation message | Not required | 30.030511 |
| Both original process identities first observed absent | 1.138046 | 30.061729 |
| Stop client completed | 1.139005 | 30.062631 |

The recorded interval between the main SIGTERM handler event and manager escalation was 30.013975 s. Handler observations are not independent kernel signal delivery timestamps. Sampling bounds are not exact death times.

In A, the main and child exited with status 0. In B, the saved, unit-filtered journal records a timeout in stop-sigterm, followed by separate PID-specific SIGKILL messages for both processes. The main process exit status was killed/9, confirmed by both the journal and systemd-run wait output. The child's signal action and subsequent absence were observed; no separate child exit status was available to independently establish its cause of death.

Both test cgroups were observed removed; the controller also reported successful unit cleanup. The individual final unit listings were not retained verbatim.

## Implementation lesson: fail-closed property validation

An initial preflight blocked before creating any test unit because expected empty ExecStop and ExecStopPost values were missing from systemctl show output, including with --all in our observed environment. A direct, read-only D-Bus query confirmed empty command arrays. The revised controller checks the typed properties on org.freedesktop.systemd1.Service using busctl get-property and accepts only explicitly empty arrays; missing, malformed or nonempty results block execution. This was an adapter correction, not evidence of a service configuration defect. Individual hook query returns from the successful run were not retained in the final evidence files.

The corrected candidate passed 48 offline checks, followed by one successful run of each synthetic scenario.

## Evidence and limitations

A subsequent read-only local review verified 20 of 20 files against the stored SHA256 manifest, including complete manifest coverage and no unsealed logs. This confirms integrity relative to that manifest, not an external signature or independent provenance certification. The timings and exit evidence above were extracted from those stored files. The underlying private logs and internal identifiers are not included here.

The result supports the documented cgroup-based shutdown semantics on this particular environment and illustrates a way to retain lifecycle evidence when transient units are collected. It is not a cross-version guarantee, an Ollama runner shutdown test, a reproduction of an internal model-unloading bug, or a general security certification.

References:
- https://www.freedesktop.org/software/systemd/man/257/systemd.kill.html
- https://www.freedesktop.org/software/systemd/man/257/systemd-run.html
- https://www.freedesktop.org/software/systemd/man/257/systemctl.html
- https://github.com/systemd/systemd/blob/main/src/core/dbus-service.c

AI-assisted development and reporting, with locally executed tests and evidence review.
