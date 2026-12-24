# Source-bound AI memory: separating knowledge, episode and authority

**Published:** 2026-12-24  
**Scope:** Architecture and a small operational knowledge-intake exercise. AI-assisted development and reporting.

## Why retrieval is only part of memory

An assistant may remember a conversation, a technical finding, a preference or an instruction. These are not interchangeable. An old conversation can be valuable without being a current instruction; a retrieved claim may be outdated; a successful tool write does not prove that the information will later be found.

Our local SQL-backed memory implementation therefore distinguishes categories that have different lifetimes and authority.

| Category | Purpose |
| --- | --- |
| Technical or methodological knowledge | Reusable, non-binding conclusions from evidence |
| Episodic memory | Historical account with context, attribution and provenance |
| Protected identity or preferences | Statements requiring distinct change procedures |
| Binding rules and permissions | Authoritative constraints, not writable through ordinary memory intake |
| Workflow progress | Temporary execution state; maintained separately from durable memory |

This is a design choice, not a claim that one particular database technology is superior.

## A practical intake pattern

For ordinary technical knowledge:

1. Actually read the source.
2. Check for an existing equivalent entry.
3. Derive a bounded statement and retain its source reference, revision and supporting excerpt.
4. Save the entry through the appropriate intake path.
5. Check the returned outcome and version.
6. Read the stored entry through the normal retrieval interface and verify the active state and source association.

For episodic memory, additionally preserve the event date (as distinct from the recording date), attribution and historical context. If chronology or interpretation is uncertain, retain that uncertainty instead of inventing details.

Ordinary intake should not silently turn a historical account into a current rule or expand tool permissions. Changes to protected statements require their own procedures.

## Operational evidence

On 2026-12-21, a first technical knowledge-intake exercise reviewed nine existing engineering reports and produced five non-binding, source-associated findings.

The internal exercise report records:

- targeted duplicate searches before insertion;
- five new active entries, each initially at version one;
- individual retrieval checks after intake;
- a concrete source reference for every entry.

The original reports, database records, internal identifiers and personal material are excluded from this publication. These observations establish a small successful technical intake/readback exercise, not a benchmark of retrieval accuracy or a demonstration of autobiographical continuity.

## What we would recommend

- Keep runtime progress out of the durable memory store unless there is a reusable lesson worth preserving.
- Preserve source and authority as first-class properties of a memory.
- Use ordinary retrieval to confirm that a write is usable.
- Avoid treating old statements as permanently valid merely because they are retrievable.
- Prefer the existing storage and retrieval infrastructure until a real limitation justifies another component.

This pattern is compatible with relational, document or hybrid storage. It is not a recommendation to abandon vector search; semantic retrieval and provenance-aware record management solve different problems and can complement one another.

## Limitations

This note describes our architectural approach and one small operational exercise. It does not show that the assistant always recognizes important information, reliably retrieves every relevant memory, learns autonomously over long periods, or develops human-like memory or consciousness. Those require separate behavioral evaluation. No comparative benchmark or executable implementation is provided here.
