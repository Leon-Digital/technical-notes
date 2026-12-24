# Resumable local workflows without another agent framework

**Published:** 2026-12-24  
**Test performed:** 2026-12-22  
**Scope:** Synthetic local workflow on a Debian Linux host using an existing persistent job runner. AI-assisted development and reporting.

## Problem

A conversation turn is not a dependable lifetime boundary for a larger task. If a conversation ends, a workflow should not have to start again from the beginning. We evaluated whether our existing job runner could preserve and resume a small workflow without adding an agent orchestration framework.

## Test design

Two synthetic jobs, A and B, were placed in one workflow. B depended on successful completion of A. The existing runner used persistent workflow records, per-execution identifiers and recorded process-exit observations. Global automatic queue execution was disabled; each dispatch was explicitly requested.

1. Dispatch A and establish its successful process exit.
2. Stop advancing the workflow at a controlled boundary.
3. Read the stored workflow state on a separate call.
4. Confirm A remains successful, B is queued and has no execution identifier, and B's dependency is satisfied.
5. Advance the same workflow once.
6. Read the final workflow state and the recorded execution observations for both jobs.

A and B refer to synthetic jobs; internal execution identifiers and deployment details are deliberately omitted.

## Observed results

| Observation | Result |
| --- | --- |
| Stable workflow identity across calls | PASS |
| Completed A remained successful during the pause | PASS |
| B remained queued before resumption | PASS |
| B started after A's recorded success | PASS |
| Exactly one recorded dispatch per job | PASS |
| Separate successful process-exit evidence for both executions | PASS |
| No automatic retry | PASS |
| Automatic queue execution remained disabled | PASS |

The test report records consecutive execution observation sequences and separate process-exit evidence for the two invocations. These are execution-level observations, not an assessment of semantic output quality. This publication summarizes the internal test report; raw logs and implementation files are not included.

## Lessons for agent and tool developers

- Give the overall workflow a durable identity independent of individual model calls.
- Persist completed and pending steps outside the conversation context.
- Advance dependencies based on verified execution outcomes, not a model's description of progress.
- Treat an unknown outcome differently from a demonstrated failure; do not blindly repeat an operation.
- Keep scheduling, workflow state and model inference separate. A model may help decide a next step, but a durable runner owns execution state.
- Start with the smallest workflow that demonstrates the property needed. Adding a framework is not a prerequisite when existing tooling already supplies it.

## Evidence boundary

This was a two-job, controlled pause-and-resume test within the same host operating session. It did **not** test host reboot recovery, crashes during execution, exactly-once side effects under failures, automatic scheduling, unattended model reasoning, or multi-hour autonomous operation. The result is not evidence that the whole assistant can work independently overnight.

The next meaningful experiment is to connect a bounded local model step to the same workflow mechanism and separately verify its output and resource use. It should not be necessary to construct a second queue merely to test that integration.

No production non-test jobs were touched, no automatic queue execution was enabled, and no new component was installed for this test.
