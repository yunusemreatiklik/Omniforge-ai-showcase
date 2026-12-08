# Recorded workflow demonstration

[Back to overview](../README.md)

This is a sanitized transcription of the **completed V06 connected synthetic workflow**, recorded on 8 December 2026 after the security update. It is not a simulated new run or a live interactive demo. Random test reference and citation identifiers have been shortened or omitted for publication.

**Scenario:** retrieve the backup retention policy from a synthetic document, redact contact details, select a canonical evidence excerpt using a local model, verify the selection and return a result.

> The nightly backup retention period is 30 days. Contact `<PERSON>` at `<EMAIL_ADDRESS>`.

| Recorded stage | Time | Observation |
|---|---:|---|
| Policy | 54.46 ms | OPA allowed the synthetic request |
| Privacy | 11.26 ms | Query privacy check completed |
| Ingest | 6,365.56 ms | Docling conversion; two document redactions |
| Retrieve | 61.29 ms | Semantic evidence, graph assistance enabled |
| Grounded | 7,179.44 ms | Canonical excerpt selected; Pydantic AI agreement and MCP verification passed |
| Agents | 12.30 ms | Engineering agent completed |
| Browser | 1,456.85 ms | Both fixed local dashboards returned HTTP 200 |
| Evaluate | 258.91 ms | Evidence presence, canonical selection and redacted-query contracts passed |

**Total recorded elapsed time:** 15,434.03 ms. Temporary source cleanup reported `deleted`.

This example uses synthetic data, not customer records. Canonical evidence is a source excerpt, not independently verified truth. The reference similarity metric is not an accuracy score. Browser inspection was read-only and limited to two fixed local dashboards.

The recorded result can be reviewed here without downloading any source or executable. A live hosted demo and a distributable Windows build are not currently available.
