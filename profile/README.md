<div align="center">
  <img src="BharatShield_640.png" alt="BharatShield" width="180"/>

  # BharatShield

  **Sovereign AI cyber defence for India's critical national infrastructure.**

  Open source · Open standard · Open weight · MIT licensed

  [![Website](https://img.shields.io/badge/Website-bharatshield.github.io-2F6FED?style=for-the-badge)](https://bharatshield.github.io/)
  [![Specification](https://img.shields.io/badge/Specification-BharatShield%2Fdocs-1E3A8A?style=for-the-badge)](https://github.com/BharatShield/docs)
  [![Models](https://img.shields.io/badge/Models-huggingface.co%2Fbharatshield-FFD21E?style=for-the-badge)](https://huggingface.co/bharatshield)
  [![Licence](https://img.shields.io/badge/Licence-MIT-10B981?style=for-the-badge)](../LICENSE)
</div>

---

## What this is

BharatShield is an indigenous **Digital Public Good (DPG)** — an open-source, open-standard and open-weight AI cybersecurity architecture for India's Critical National Infrastructure, government departments, public sector undertakings and enterprises.

It exists because national digital infrastructure is currently defended by a patchwork of proprietary tools that do not interoperate, cannot be audited, and keep their telemetry outside the country. BharatShield replaces that with an architecture the country can own, inspect and operate itself.

The beneficiaries are the public systems that carry everyday life — education, healthcare, public distribution, and the departments and utilities that run them.

## The architecture

One platform substrate, three security pillars, an AI layer above them, and a command floor.

```
                    COMMAND CONTROL CENTRE (CC2) — 24×7 operations floor
                                        │
        ┌───────────────┬───────────────┴───────────────┐
        │               │                               │
   GENIE-Oracle    MINT-Oracle                     NINJA-Oracle      ← edge SLMs
        │               │                               │
   GENIE_Dashboard  MINT_Dashboard                NINJA_Dashboard    ← multi-vendor confluence
        │               │                               │
   GENIE_OSS        MINT_OSS                       NINJA_OSS          ← open-source engines
   Endpoint / UEM   ITSM / patch                   SIEM / SOAR
        └───────────────┴───────────────┬───────────────┘
                                        │
                        MOGOJ — macro orchestration & sovereign C2
                                        │
        ┌───────────────────────────────┴───────────────────────────────┐
        │  Platform substrate: identity · policy · asset CMDB · adapters │
        │                     · Merkle audit · deployment blueprints     │
        └───────────────────────────────────────────────────────────────┘
```

| Layer | What it does |
| :--- | :--- |
| **GENIE** — *Global Endpoint Navigation & Intelligent Engine* | Endpoint management and security: enrolment, policy, apps, compliance, containment |
| **MINT** — *Management of Incidents, Networks, & Tickets* | ITIL 4 service desk, CMDB and multi-OS patch management |
| **NINJA** — *Network Intelligence & Next-Generation Joint Analytics* | OCSF log lakehouse, streaming detection, SOAR execution |
| **MOGOJ** — *Modular Orchestration of Gigantic Operational Judgment* | Cross-pillar correlation and sovereign command authority |
| **CC2** | The 24×7 command cockpit operators actually work in |
| **Oracles** | One small language model per pillar, running at the edge or on a tenant GPU |

The **Dashboard** modules in each pillar are deliberately not competitors to commercial MDM, ITSM and SIEM products — they are the confluence layer that lets an organisation keep the tools it already runs and see them through one pane of glass.

## Start here

**→ [bharatshield.github.io](https://bharatshield.github.io/)** — the project site: mission, architecture and status.

**→ [BharatShield/docs](https://github.com/BharatShield/docs)** — the specification hub. Everything else in this organisation is generated from it.

Recommended reading order:

1. [Vision.md](https://github.com/BharatShield/docs/blob/main/Vision.md) — the blueprint and the reasoning
2. [README.md](https://github.com/BharatShield/docs/blob/main/README.md) — how the repository is organised
3. [00-foundation/](https://github.com/BharatShield/docs/tree/main/00-foundation) — the standards every module inherits
4. [Threat-Model.md](https://github.com/BharatShield/docs/blob/main/Threat-Model.md) — adversary profiles and trust boundaries
5. A module, starting with [GENIE_OSS](https://github.com/BharatShield/docs/blob/main/01-pillar1-uem/GENIE_OSS_Spec.md)

## How this is built

**Specification first.** Every capability is written as a contract — functional behaviour, protocol, data shape, failure mode, acceptance criterion and test vector — before code exists. The specification is the artefact of record; implementations conform to it, never the reverse.

**Decisions are recorded, not remembered.** Architectural choices go through a written RFC and are settled by an [Architecture Decision Record](https://github.com/BharatShield/docs/tree/main/governance/adr). Every specification edit is traceable to a decision.

**Evidence over assertion.** [RTM.md](https://github.com/BharatShield/docs/blob/main/RTM.md) traces each requirement to its design, task and verification evidence. A gate in CI checks the documents for internal consistency on every pull request.

**AI that cannot act alone.** No AI output in this platform executes an action, closes a ticket, approves a change or alters policy on its own. Models are admitted through a licence gate that records the provenance of every checkpoint, teacher and dataset — so the platform can state its lawful basis rather than assume it.

## Project status

Stated plainly, because a public project should be readable about where it stands:

- **Specification** — Module 01 (GENIE_OSS) is at a frozen, gate-verified baseline. The remaining modules are at earlier stages of the same process.
- **Implementation** — the eleven code repositories are being populated. They are not yet usable software.
- **AI models** — no model checkpoint is approved for deployment yet. The Oracles are model-neutral by design and run deterministic rules until a checkpoint passes the licence gate.
- **Public readiness** — these repositories are being prepared for public release. Expect the specification to change as it is reviewed in the open.

## Repositories

| Repository | Purpose |
| :--- | :--- |
| [`docs`](https://github.com/BharatShield/docs) | Master specification, design, tasks and governance |
| [`genie-oss`](https://github.com/BharatShield/genie-oss) · [`genie-dashboard`](https://github.com/BharatShield/genie-dashboard) · [`genie-oracle`](https://github.com/BharatShield/genie-oracle) | Pillar 1 — endpoint management and security |
| [`mint-oss`](https://github.com/BharatShield/mint-oss) · [`mint-dashboard`](https://github.com/BharatShield/mint-dashboard) · [`mint-oracle`](https://github.com/BharatShield/mint-oracle) | Pillar 2 — IT service management and patching |
| [`ninja-oss`](https://github.com/BharatShield/ninja-oss) · [`ninja-dashboard`](https://github.com/BharatShield/ninja-dashboard) · [`ninja-oracle`](https://github.com/BharatShield/ninja-oracle) | Pillar 3 — SIEM, log lakehouse and SOAR |
| [`mogoj-c2`](https://github.com/BharatShield/mogoj-c2) | Macro orchestration and sovereign command authority |
| [`cc2-console`](https://github.com/BharatShield/cc2-console) | 24×7 cross-pillar command cockpit |
| [huggingface.co/bharatshield](https://huggingface.co/bharatshield) | The published weights and adapters (Hugging Face) |

## Contributing

The project is being prepared for open contribution. Until the specification baseline is published:

- **Read the specification before proposing a change** — most questions are answered there, and a proposal that contradicts a recorded decision needs an RFC, not a pull request.
- **Open an issue** in [`docs`](https://github.com/BharatShield/docs/issues) for anything ambiguous, missing or contradictory. Contradictions in a specification are defects, and they are welcome reports.
- **Security matters** should not be filed as public issues.

## Charter volunteers

BharatShield is a volunteer research project. The people who convened it hold equal standing and are listed alphabetically — **[meet the charter volunteers](https://bharatshield.github.io/contributors.html)**.

## Licence

MIT. See [LICENSE](../LICENSE).

Third-party platform programmes this project depends on — Samsung Knox, Apple Developer Enterprise, Google EMM and Play Integrity — are governed by their own terms and are not covered by this grant.

---

<sub>**Superseded documents.** The earlier "Bharat Shield V2" whitepaper and software requirements specification are retained for historical reference in [`profile/archive/`](./archive) and are marked deprecated. They describe a plan that has since been replaced; do not build from them.</sub>
