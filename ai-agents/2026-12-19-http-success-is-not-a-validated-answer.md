# HTTP success is not a validated AI answer

**Date:** 2026-12-19  
**Type:** Local integration experience report; two observed requests, not a benchmark.

## Why this matters

A local inference endpoint can successfully return an HTTP response while the surrounding application cannot consume the result. Conversely, a structurally valid, correctly attributed answer still need not deserve factual approval or permission to update a knowledge base.

We observed both boundaries in an MCP-connected assistant integration using a local Ollama model (`qwen3.5:4b-q4_K_M`) on a CPU-based Linux system. The application retrieves already-authorized technical context using source references rather than accepting arbitrary raw context in the public tool call.

## Observations

| | Request 1 | Request 2 |
| --- | --- | --- |
| Question | Technical question A | Different technical question B |
| Inference/result timing | 98.625 s model evaluation | 81 s elapsed for the request |
| HTTP result | 200 from local inference endpoint | Structured result returned |
| Result processing | JSONDecodeError in adapter | Schema and source binding checks passed |
| Application status | outcome_unknown | completed (technical status) |
| Automatic retry | Not permitted | Not needed |
| Factual approval | None | None; candidate only |

The first request used 2,214 prompt tokens and generated 256 tokens, matching the configured output limit. Truncation is a plausible explanation for the JSON decoding failure, but the available evidence does not establish that cause.

For the second request, the returned quotation, source reference, entry and version references, and digest label were independently compared with the authorized current knowledge record. The answer matched the cited passage. The original source file was not independently reread as part of this verification. The system returned a candidate without promoting it to an approved knowledge entry.

The second request was **not a retry of the first**. Its success neither diagnoses nor demonstrates a fix for the first failure. The reported timing measurements also cover different boundaries, so they should not be used to calculate a speed improvement.

## Design lessons

Treat these as separate questions rather than a single success flag:

1. Did the transport/model call complete?
2. Can the application parse and validate the response?
3. Is the answer bound to the intended source and source version?
4. Is the cited evidence accurately represented?
5. Is the conclusion approved for the intended use or for persistent knowledge changes?

A successful answer at one layer does not establish success at the next. If an operation has been dispatched but the result cannot be established, represent the uncertainty explicitly. Do not retry blindly, particularly when the operation may incur costs or has side effects. An explicitly authorized new request is not evidence that the earlier request was resolved.

For constrained local models, measure and distinguish prompt length, output limits, inference time, adapter validation and end-to-end deadlines. Increasing an output budget alone may conflict with an existing time budget. Our next investigation will examine smaller prompts and more precise failure diagnostics; neither improvement has yet been demonstrated.

## Evidence and limits

The observations were obtained from two actual requests in a deployed integration, then checked against saved functional-smoke and release-readback reports. The evidence includes the observed model invocation, HTTP status, token counts, adapter diagnostic, result status and independent source-reference comparisons. Internal identifiers, source content and raw reports are not published.

This is not a claim of an Ollama or MCP defect, a general model-quality evaluation, a throughput study, or proof of factual reliability. Source binding confirms correspondence with a particular captured source, not the truth of that source. Broader structured-response reliability and latency remain open.

The practical contribution is a documented example of maintaining distinct transport, validation, provenance and approval boundaries even when the underlying local model runs successfully.
