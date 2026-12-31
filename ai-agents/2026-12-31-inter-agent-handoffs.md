# A message accepted by an agent is not a completed handoff

**Published:** 2026-12-31  
**Pilot performed:** 2026-12-29  
**Scope:** One real, bounded request-and-return exchange between two specialist AI conversations. AI-assisted development and reporting.

## Problem

A persistent job queue can preserve work across conversation turns, but it does not by itself establish that another agent has received, worked on, and returned a result. In particular, a successful dispatch acknowledgement is transport evidence, not proof of completed work.

We tested a small extension of that idea: a persistent message store exposed through MCP, a dispatcher, and two existing specialist conversations. The dispatcher used an explicit single-message authorization and one start attempt per invocation. Scheduling and automatic dispatch remained disabled.

## Design

The message store tracks stable message and thread identities, sender and recipient, processing states, and a claim for work. A result is a separate message referencing its originating request within the same thread. The dispatch journal records an intention to start and the observed acceptance, independently of message processing.

The dispatcher distinguishes:

- transport acceptance (a start was accepted);
- recipient processing (the request was claimed, read, acknowledged and completed);
- a return produced by the actual recipient;
- upstream consumption (the requester actually reads and incorporates that return);
- formal closure of the return itself.

These are separate observations. A read receipt is not a completion receipt, and a completed request is not proof that its return was consumed.

## Observed pilot

A real cross-specialist read-only investigation was dispatched to its intended recipient. The recipient consulted existing project evidence, identified an unresolved factual question, and produced a referenced return. A second explicitly authorized invocation delivered that new return to the original requester. This was not a retry of the original request.

| Observation | Result recorded in the pilot report |
| --- | --- |
| Native conversation starts | 2, one per invocation |
| Original request | Claimed, read, acknowledged, completed |
| Return | Produced by the receiving conversation; linked to the original request |
| Requester | Read the return and explicitly incorporated its findings |
| Return's formal processing closure | Open: read, not completed |
| Dispatch journal | Two intent records and two accepted-result records added |
| Automatic retries and scheduling | None |
| Stored default configuration | Unchanged; observation mode |

The two conversations generated their own substantive responses; the dispatcher did not write them on their behalf. The investigation did not resolve every underlying domain question, and this did not prevent a useful, accurately qualified handoff.

## Transferable lessons

1. **Track delivery and completion separately.** An accepted start is not a successful task outcome.
2. **Use a new message identity for a return.** Bind it to the originating request and thread rather than treating it as another attempt to deliver the original.
3. **Observe actual consumption.** A stored result is not necessarily a result that its intended consumer has read or used.
4. **Do not blindly replay an ambiguous start.** Reconcile observed conversation state, stored messages and dispatch records before considering a further start. This is a recommended policy, not a fault-injection result from this pilot.
5. **Allow a partial or unresolved substantive result.** A faithful report of missing evidence can be a valid handoff; do not manufacture a positive answer to satisfy a workflow status.
6. **Keep the queue and conversation lifecycle separate.** A bounded dispatcher can be evaluated before enabling an automatic scheduler. A new orchestration framework is not required merely to demonstrate this exchange.

## Evidence boundary

This note summarizes an internal pilot report that records native conversation responses, dispatch results, the start journal and read-only message-state observations. Private task content, participant identifiers, deployment details and raw logs are omitted. No new test was run for this publication.

The experiment shows one real request/return exchange with separate, manually authorized dispatches. It does **not** establish continuous unattended operation, recovery from process crashes or network ambiguity, exactly-once external side effects, formal closure of every message, or cross-platform concurrency guarantees. A subsequent dispatcher maintenance and correction effort is not represented as a successful production deployment. No general authorization or security guarantee is claimed.

Related community discussion: [MCP Memory Service #2269](https://github.com/doobidoo/mcp-memory-service/issues/2269), about server-side job claims and cross-agent work handoffs. This note describes a separate implementation and is not a test of that project.
