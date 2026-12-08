# Validation and security scope

[Back to overview](../README.md) · [JSON summary](../evidence/validation-summary.json)

## Owner-run Windows security re-audit — 8 December 2026

| Measure | Before hardening | After hardening |
|---|---:|---:|
| Automated tests passed | 546 | 556 |
| Automated tests failed | 0 | 0 |
| Automated tests skipped | 0 | 1 |
| HTTP checks passed | 36 | 48 |
| HTTP checks needing review | 5 | 0 |
| Static review points | 4 | 1 |
| OSV affected package versions | 5 | 0 |
| Unique package versions queried | 836 | 832 |

The final test run passed 556 tests in 11.69 seconds (one skipped). Both Python environments passed dependency consistency checks. The remaining static review point concerned a documentation example with a password placeholder. The automated decision remained `MANUAL_REVIEW_REQUIRED`, despite exit code 0. The underlying report is not an independent certification.

Six fixed Promptfoo policy examples passed: two permitted requests and four blocked requests (including English/Turkish instruction-override examples). This is a small synthetic evaluation, not a universal prompt-injection defense.

The advanced environment passed real MCP stdio, Pydantic AI local-model, Docling Office conversion and RapidFuzz similarity probes. The core-only RapidFuzz test was skipped. Ragas was removed during dependency hardening; RapidFuzz replaced its reference-string similarity function. That metric does not measure factual accuracy.

## Recorded performance

| Local synthetic workflow | Observed duration |
|---|---:|
| Advanced connected run (Docling conversion) | 15.434 s |
| Queued advanced run (native conversion) | 8.647 s |

These are individual runs with different input conversion paths and conditions; they are not a controlled speed-up comparison. No general throughput, production latency or accuracy claim is made.

An earlier pre-hardening synthetic retrieval-only benchmark recorded median retrieval of 52.3 ms and median workflow of 146.83 ms, excluding LLM, browser and advanced SDK calls. Three short CPU model completions had median latency 252.28 ms. These historical observations are not measurements of the final security-patched profile. Parallel retrieval did not execute, and GPU acceleration was not verified.

## Limitations

OSV results apply only to the 832 queried unique installed package versions at the audit date. No comprehensive native-binary or OS scan, load/DoS test, GPU check, public multi-tenant test or production security certification was completed. Dependency and license review is necessary before distributing a binary. Raw reports are retained privately; this is a sanitized summary of owner-run evidence.
