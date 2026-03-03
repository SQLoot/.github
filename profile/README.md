<div align="center">
  <img src="../branding/sqloot-banner.svg" alt="SQLoot banner" width="900" />
</div>

<p align="center">
  <strong>Local-First Runtime, Tooling, Relay Infrastructure, and Evidence-Driven Benchmarks.</strong><br />
  Public rollout is in progress.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Public_rollout-WIP-f59e0b?style=flat-square" alt="Public rollout WIP" />
  <img src="https://img.shields.io/badge/Built_on-Evolu-1f6feb?style=flat-square" alt="Foundation Evolu" />
  <img src="https://img.shields.io/badge/Bun-first%20%7C%20v1.3.10-111827?style=flat-square&logo=bun&logoColor=white" alt="Bun-first | v1.3.10" />
</p>

## Why SQLoot

SQLoot builds local-first infrastructure and products that preserve user data ownership while staying practical for real deployments.

Current strategy:

- keep compatibility with Evolu upstream where it matters
- ship measurable improvements in SQLoot-owned tracks
- expose benchmark evidence and operational runbooks publicly

## Repository Links

| Repository | Link status | Purpose | Current focus |
| --- | --- | --- | --- |
| [`evolu-plan-b`](https://github.com/SQLoot/evolu-plan-b) | Available | Evolu-compatible Bun + Biome baseline | Integrations hardening, `Electrobun` bootstrap (P0) |
| `bench-suite` | Link removed (not publicly available) | Reproducible benchmark harness | Regression gates, comparable matrix outputs |
| `relays` | Link removed (not publicly available) | Evolu-compatible relay implementations | Compatibility + hardening lanes |
| `website` | Link removed (not publicly available) | Public docs and product web surfaces | Docs + benchmark visibility |
| `SQLoot.github.io` | Link removed (not publicly available) | Deployment target for public pages | Stable publishing surface |
| `awesome-local-first` | Link removed (not publicly available) | Curated local-first ecosystem list | Curation baseline and taxonomy |

## 2026 Delivery Priorities

1. `Electrobun` integration in `evolu-plan-b` as top execution priority.
2. Integration reliability lanes (TanStack Start, Astro, Tauri).
3. Benchmark evidence quality (`p50/p95/throughput/memory`) with reproducible CI output.
4. Relay compatibility hardening with explicit failure-mode testing.
5. Public docs quality and operational guidance for adopters.

## Foundation: Evolu

- Upstream project: [evoluhq/evolu](https://github.com/evoluhq/evolu)
- Upstream docs: [evolu.dev](https://www.evolu.dev)

Credit to [evoluhq](https://github.com/evoluhq) and [@steida](https://github.com/steida) for creating Evolu and pushing the local-first ecosystem forward.

## Contributing

See [CONTRIBUTING](https://github.com/SQLoot/.github/blob/main/CONTRIBUTING.md).

## Security

See [SECURITY](https://github.com/SQLoot/.github/blob/main/SECURITY.md).

---

<div align="center">
  <a href="https://github.com/enterprises/ownCTRL"><img src="https://img.shields.io/badge/©️_2026-ownCTRL™-333?style=flat&labelColor=ddd" alt="© 2026 ownCTRL™"/></a>
  <a href="https://github.com/miccy"><img src="https://img.shields.io/badge/⚙️_Maintained_with_🩶_by-%40miccy-333?style=flat&labelColor=ddd" alt="Maintained by @miccy"/></a>
</div>
