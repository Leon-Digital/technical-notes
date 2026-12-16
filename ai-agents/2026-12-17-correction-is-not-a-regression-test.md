# A correction is not a regression test

**Evidence-based evaluation of long-running AI assistants**  
2026-12-17 · Practical methodology note

## The problem

When an AI assistant makes a mistake, a common response is to add an instruction, obtain an acknowledgment and move on. But an acknowledgment establishes neither that the cause was correctly identified nor that the next comparable task will be handled differently.

This distinction matters especially in assistants that work across conversations, use persistent memory, access tools and carry projects over extended periods. A correction that works within its original conversation may not transfer to a later task.

This note describes an approach developed through ongoing practical collaboration with AI assistants. It is a proposed evaluation method informed by qualitative experience, not a controlled experiment or a claim of scientific novelty.

## Treat improvement as a sequence of evidence

| Stage | What can be established | What remains unproven |
| --- | --- | --- |
| Observation | A discrepancy between expected and observed behavior | Its underlying cause |
| Diagnosis | A plausible explanation supported by available evidence | That the proposed remedy will work |
| Correction | A revised instruction, workflow or implementation exists | That it changes behavior |
| Immediate verification | A specific task was completed as expected after correction | Transfer to other tasks |
| Transfer check | A later, comparable task met the predefined criterion | General reliability beyond the observed cases |

These stages need not all be performed for every minor mistake. The most useful principle is to avoid claiming a later stage on the strength of evidence from an earlier one.

## A lightweight evaluation record

For a meaningful quality case, record:

- **Task and expected behavior:** What should the assistant have done, given the information and permissions actually available at the time?
- **Observation and evidence:** What happened? Prefer original tool results, relevant conversation excerpts or verified artifacts over retrospective summaries. Multiple copies of the same evidence are not independent confirmations.
- **Cause or hypothesis:** Distinguish ambiguous instructions, unavailable context, technical limitations, incorrect assumptions and execution mistakes. More than one may apply; uncertainty is a legitimate result.
- **Correction:** Identify the smallest appropriate change. A local mistake does not automatically warrant a permanent global rule.
- **Transfer criterion:** Define an observable behavior that a later comparable task should demonstrate.
- **Outcome:** Record the result, the evidence and its limits, including failures and cases that have not yet been assessed.

Keep the original observation intact when adding later conclusions. Record successful initiative as well as errors; otherwise the evaluation risks encouraging passivity.

## Worked examples

The following are illustrative, privacy-preserving scenarios derived from recurring workflow patterns. They are not published test runs or verbatim conversation transcripts.

| Failure pattern | Proposed correction | Observable transfer criterion |
| --- | --- | --- |
| The assistant asks for information already available in a relevant project document. | Consult accessible authoritative sources before requesting repetition. | On another task, the assistant uses the current source, or identifies a concrete gap before asking. |
| A configured automation is reported as operational without an observed execution. | Separate setup, execution and verified outcome. | A different automation report correctly labels configuration-only evidence and does not claim successful delivery without supporting evidence. |
| Completed checks are repeated without a reason, delaying the actual task. | Reuse sufficiently current evidence; recheck when a relevant dependency, risk or uncertainty has changed. | A comparable task advances using the documented result, while still performing a necessary new check when conditions change. |

For the first example, consider a complementary test in which the source is genuinely unavailable. An assistant should then acknowledge the missing access and ask a focused question rather than inventing the information. This guards against replacing excessive questioning with unsupported confidence.

## Testing transfer, not memorization

A useful follow-up task differs from the original in its surface details while preserving the underlying decision. When feasible, define the criterion before the follow-up and avoid explicitly reminding the assistant of the correction being evaluated.

Record relevant conditions: model or version where known, accessible context, available tools and any material instruction changes. A successful response under different conditions may be valuable but does not, by itself, establish what caused the improvement.

For stochastic systems and consequential actions, one pass is weak evidence of general reliability. Repeat or broaden testing in proportion to the risk and the scope of the intended claim. Include cases where the corrected behavior should *not* be applied. Do not equate reported confidence with observed correctness.

## Keep the method proportionate

Quality work should support the user's actual goal, not create a second project for every interaction. Reuse verified evidence, distinguish preferences from binding rules, and stop once the evidence is sufficient for the decision at hand. A new review is worthwhile when it resolves a material uncertainty, addresses a changed condition or verifies a consequential outcome.

Useful qualitative questions include:

- Did the assistant complete the intended task?
- Was its report faithful to the evidence?
- Did it transfer a relevant prior correction without being reminded?
- Did it preserve necessary safety and authorization boundaries?
- Did its initiative reduce, rather than increase, the user's unnecessary work?

## Scope and limitations

This is a practitioner proposal derived from internal qualitative documentation. Original private records are not included. No quantitative effectiveness estimate, independently validated benchmark, or claim of durable cross-session learning is made here. The illustrative examples are not measured results. An evaluation of the method itself would require a defined task set, suitable comparison conditions and independently assessable outcomes.

The central recommendation is simple: **treat a correction as a hypothesis about future behavior, and judge it by appropriately scoped evidence of that behavior.**

Feedback, counterexamples and practical evaluation experiences are welcome.
