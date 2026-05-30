# @enclaves/docs

Public documentation for the **ENCLAVES** asset operating system — starting with the project whitepaper.

Code lives in [`enclaves-finance/rwa`](https://github.com/enclaves-finance/rwa) (asset tokens, ERC-3643 / T-REX) and [`enclaves-finance/encl`](https://github.com/enclaves-finance/encl) (utility / bonding token, ERC-20 + EIP-2612 permit). **This** repository carries the prose: the architecture, the model, and the reasoning behind both.

The project marketing site at [enclaves.finance](https://enclaves.finance) links directly into the files here so the whitepaper a reader downloads is always the canonical one.

## Whitepaper

[`whitepaper/ENCLAVES_Whitepaper.pdf`](whitepaper/ENCLAVES_Whitepaper.pdf) — April 2026, 22 sections.

| # | Section |
|---|---|
| 1 | Executive Summary |
| 2 | Market Context |
| 3 | The Core Problem |
| 4 | The Enclave Insight |
| 5 | The Enclave Model |
| 6 | Layered Trust Architecture |
| 7 | Trust Classification System |
| 8 | Trust Score Model |
| 9 | Fraud Deterrence Model |
| 10 | Asset Modeling and Use Cases |
| 11 | Asset Issuance Lifecycle |
| 12 | Post-Issuance Guarantees |
| 13 | Public Trust Certificate |
| 14 | Jurisdiction Framework |
| 15 | Token Architecture |
| 16 | The ENCLAVES Platform |
| 17 | Parameter Governance |
| 18 | Competitive Landscape |
| 19 | Go-to-Market Strategy |
| 20 | Risks and Design Tradeoffs |
| 21 | Roadmap |
| 22 | Formal Trust Statement |

The whitepaper is the source of truth for the model. When the marketing site and the whitepaper disagree, the whitepaper wins; please open an issue or PR so the site can be corrected.

## Versioning

Each whitepaper release is dated. Material revisions land as new commits with a short summary of what changed in the commit message. Older versions remain accessible through Git history rather than being deleted, so external references that link to a specific revision continue to work via the commit SHA.

When citing the whitepaper externally, prefer one of:

- A commit-SHA-pinned URL — `https://github.com/enclaves-finance/docs/blob/<sha>/whitepaper/ENCLAVES_Whitepaper.pdf` — for citations that must remain stable across revisions.
- The `main` URL — `https://github.com/enclaves-finance/docs/blob/main/whitepaper/ENCLAVES_Whitepaper.pdf` — for citations that should always reflect the current revision.

## Scope

This repository is intentionally narrow. Today it holds the whitepaper PDF and this README. As the project produces additional formally-published material (governance posture documents, jurisdictional briefs, audit reports), they will land here under their own folders.

This repository deliberately does **not** hold:

- Source code — see [`enclaves-finance/rwa`](https://github.com/enclaves-finance/rwa) and [`enclaves-finance/encl`](https://github.com/enclaves-finance/encl).
- Marketing copy — see [`enclaves-finance/website`](https://github.com/enclaves-finance/website).
- Internal working notes — those live outside the public organisation.

## License

Content in this repository is licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International). You may copy, redistribute, remix, transform, and build upon the material in any medium or format for any purpose, including commercially, provided appropriate attribution is given.

The code repositories carry separate, source-code-appropriate licences (GPL-3.0); the CC BY 4.0 grant here applies only to documents in this repository.
