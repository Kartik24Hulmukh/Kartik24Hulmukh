<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/hero-light.svg">
  <img src="https://kartik24hulmukh.github.io/assets/hero-motion.gif" alt="Kartik Hulmukh — software that shows its work. Verification tools, local-first systems, source-linked engineering." width="100%">
</picture>

## AI Verification & Audit Engineer — Software that shows its work.

I’m Kartik Hulmukh, a Computer Engineering student in Mumbai. I make **AI-generated code** and **AI-assisted science** independently checkable: deterministic harnesses, signed receipts, and reproducible public audits.

[**Portfolio ↗**](https://kartik24hulmukh.github.io/) &nbsp; · &nbsp; [GitHub](https://github.com/Kartik24Hulmukh) &nbsp; · &nbsp; [ORCID](https://orcid.org/0009-0005-8991-2245) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/kartik-hulmukh-74081236a/) &nbsp; · &nbsp; [Email](mailto:kartikhulmukh24@gmail.com)

---

### Two Flagship Wedges

**01 / [jittest](https://github.com/Kartik24Hulmukh/jittest)** — Deterministic differential PR verification with Ed25519-signed receipts.

Runs candidate regression tests across `base` and `head` revisions inside Docker-isolated, network-denied containers and signs exact execution records (zero runtime dependencies, PyPI `0.4.1`).  
**Measured (`ga73-smoke`, run `37543348859`):** **`68%` mechanical bug catch rate (`17/25` BugsInPy bugs, `$0.003`/bug, `0` timeouts)** · **`1` surfaced report out of `29` analysed `pallets/click` PRs** (assessor filtered `15/16` catching candidates as `intended_change`; the `1` surfaced report, `echo(b"", nl=True)` `TypeError`, was adjudicated as `intended_change` — `pallets/click#3493` / `#3487`, preserved unchanged through Click `8.5.1` — leaving `0` real regressions surfaced; the other `11` suppressed PRs still need blind human labeling for a formal FPR).

`Python` · `Docker` · `Ed25519` · `CI`  
[Evidence report →](https://github.com/Kartik24Hulmukh/jittest/blob/main/docs/evidence/layer1/REPORT.md) &nbsp; · &nbsp; [PyPI →](https://pypi.org/project/jittest/) &nbsp; · &nbsp; <sub>[Scope & GA gates](https://github.com/Kartik24Hulmukh/jittest/issues/73)</sub>

**02 / [gaia-dr4-rv-vet](https://github.com/Kartik24Hulmukh/gaia-dr4-rv-vet)** — Audit Gaia DR4 astrometric orbits against their own radial velocities.

Zero-signup web verifier, Python CLI, and exact ESA CDN Parquet shard locator across all **`2,160` shards (`1,788` regions)** with DuckDB HTTP Range SQL and BigInt-safe parsing.  
**Measured (`v0.1.8`):** Audited **`346` short-period orbits (`13,456` transits)** → **`24` point-estimate discrepancies** (`11/24 ≥5σ` sampled under native `TI_8D` covariance); archival Keck/HIRES & HARPS RVs rule out **`HD 9540` (`493×` below)** and **`HIP 14614` (`239×` below)**. ESA ticket `GAIASD-1346`; NASA ticket `EASD-3472` (`Gaia-14 AB b`).

`Python` · `DuckDB` · `Parquet` · `JavaScript`  
[Live verifier →](https://gaia-dr4-rv-vet.vercel.app) &nbsp; · &nbsp; [DOI 10.5281/zenodo.25400847](https://doi.org/10.5281/zenodo.25400847) &nbsp; · &nbsp; [Changelog (`v0.1.0`–`v0.1.8`) →](https://github.com/Kartik24Hulmukh/gaia-dr4-rv-vet/blob/main/CHANGELOG.md) &nbsp; · &nbsp; <sub>[Killed hypotheses & bounds](https://github.com/Kartik24Hulmukh/gaia-dr4-rv-vet/blob/main/data/killed_hypotheses.json)</sub>

---

### Supporting Systems & Earlier Work

- **[Axiom-Grid](https://github.com/Kartik24Hulmukh/Axiom-Grid)** (`Rust` · `Python` · `Tauri`) — Local-first desktop copilot exploring human-gated `propose → approve → execute → verify` action records. <sub>[Preview launch gates](https://github.com/Kartik24Hulmukh/Axiom-Grid)</sub>
- **[AccessDoc](https://github.com/Kartik24Hulmukh/AccessDoc)** (`Python` · `axe-core` · `in-toto`) — Packages accessibility scan findings into tamper-evident OpenACR, SARIF, VPAT draft & in-toto attestation bundles. <sub>[Coverage limits](https://github.com/Kartik24Hulmukh/AccessDoc#readme)</sub>
- **[Project X-Ray](https://github.com/Kartik24Hulmukh/project-xray)** (`Python` · `PostgreSQL`) — Source-linked public-infrastructure review tool (synthetic preview).
- **[Simultaneity Index](https://github.com/Kartik24Hulmukh/frontier-oss-ideas)** (`TypeScript` · `MCP`) — Evidence-linked crowding intelligence across 8 package registries.

### How I work

- **Put the command next to the claim.** Every result ships with its artifact, SHA-256 or DOI, and exact reproduction step.
- **Keep boundaries honest.** Signatures prove integrity, not global correctness; optimizer bounds are not full posteriors; synthetic previews are not production findings.
- **Let the data kill bad hypotheses.** Public errata (`CHANGELOG.md`, `killed_hypotheses.json`) beat silent edits.

### Repository pulse

<!-- ACTIVITY:START -->
| Repository | Last pushed (UTC) |
| :-- | :-- |
| [gaia-dr4-rv-vet](https://github.com/Kartik24Hulmukh/gaia-dr4-rv-vet) | 2026-12-21 |
| [jittest](https://github.com/Kartik24Hulmukh/jittest) | 2026-12-20 |
| [project-xray](https://github.com/Kartik24Hulmukh/project-xray) | 2026-12-12 |
| [AccessDoc](https://github.com/Kartik24Hulmukh/AccessDoc) | 2026-11-24 |
| [Axiom-Grid](https://github.com/Kartik24Hulmukh/Axiom-Grid) | 2026-11-07 |

<sub>Public repository metadata checked 2026-12-24. Push dates are not adoption or impact metrics.</sub>
<!-- ACTIVITY:END -->

---

**Building agent evals, dev tools, or verification infra?** [Let’s talk.](mailto:kartikhulmukh24@gmail.com)
