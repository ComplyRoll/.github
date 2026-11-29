![ComplyRoll: FedRAMP 20x VDR evidence compiler](https://raw.githubusercontent.com/ComplyRoll/ComplyRoll/main/assets/complyroll-banner.png)

**Local-first evidence tooling for FedRAMP® 20x Vulnerability Detection and Response.**

[![PyPI](https://img.shields.io/pypi/v/complyroll?include_prereleases&label=pypi)](https://pypi.org/project/complyroll/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/ComplyRoll/ComplyRoll/blob/main/LICENSE)
[![CI](https://github.com/ComplyRoll/ComplyRoll/actions/workflows/ci.yml/badge.svg)](https://github.com/ComplyRoll/ComplyRoll/actions/workflows/ci.yml)

FedRAMP's 2026 rules ask cloud service providers for a persistent, machine-readable vulnerability record with a response target on rated findings. Those targets are not derived from scanner severity. They come from a Potential Agency Impact rating crossed with internet reachability and likely exploitability, and the timeframe for each combination is published in a rules dataset FedRAMP maintains in git.

ComplyRoll reads those numbers out of the dataset instead of hardcoding them, compiles scanner output into the Vulnerability Detail, Accepted Vulnerability Information, and Historical VER Activity reports in FedRAMP's official formats, and validates each one offline against the pinned official schemas. The same artifacts and the same as-of instant produce the same bytes, so an independent assessor can recompute a provider's report from the provider's own artifacts and compare.

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| [ComplyRoll](https://github.com/ComplyRoll/ComplyRoll) | The evidence compiler and CLI. Ingests CKLB, CKL, XCCDF, ARF, SARIF, InSpec HDF, and CycloneDX JSON, emits three schema-valid reports, each with a Markdown twin, and records the same work as an append-only event log it can rebuild each report from. On request it records gaps in detection and response as cases of their own: a failed import, a resource no scan reached in time, a remediation a later scan contradicts, a reporting cycle with no delivery declared. | Pre-alpha. The PyPI badge above shows the latest pre-release. |

```bash
pip install --pre complyroll
```

## Principles

- **Impact is never inferred from severity.** Reachability and exploitability are facts about the provider's environment. A scanner does not decide them.
- **Timestamps are never invented.** A missing detection time is attested by an operator and recorded as an attestation, never taken from file modification or ingestion time.
- **Clocks are read, not hardcoded.** Every deadline names the rule it came from, whether that rule is a MUST or a SHOULD, and the commit and digest of the dataset the number was read out of.
- **Reproducible or it is not evidence.** The same facts produce the same bytes, and that equality is enforced by a test rather than promised in a README.
- **History is appended, never overwritten.** Changing an evaluation records a second one and leaves the first readable.
- **A process failure is evidence too.** A scan that could not run, a resource detection never reached, and a remediation a later scan contradicts can each be recorded as a case of its own, so a gap in the process is tracked like any other finding.

## Status and scope

Pre-alpha, and the version string says so. ComplyRoll does not produce a FedRAMP submission package and must not be represented as FedRAMP approved. Schema validity is not a compliance determination. This is informational tooling, not compliance advice, so verify every clock against [fedramp.gov/2026](https://www.fedramp.gov/2026/) before relying on it.

Apache-2.0. Security policy and private vulnerability reporting are in the [main repository](https://github.com/ComplyRoll/ComplyRoll/security).

---

*FedRAMP® is a registered trademark of the U.S. General Services Administration. ComplyRoll is an independent project, not affiliated with, endorsed by, or approved by GSA or the FedRAMP Program Management Office.*
