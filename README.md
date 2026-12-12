# Constitutional AI Platform
### A modular environment for independent AI models, constitutional layers, and virtual machines

**Version:** 0.2.0 — 2026-12-12

**Status:** Concept proposal / early architecture  
**Language:** English (see [Bulgarian overview](README_BG.md))  
**Origin:** Concept developed through a human–AI conversation. See [Attribution](ATTRIBUTION.md).

## Executive summary

The Constitutional AI Platform is a proposed environment in which different AI models can run in separate, configurable virtual environments. Each environment can combine:

- an AI model supplied by a compatible provider;
- one or more constitutional or policy modules;
- optional review, opposition, analysis, and arbitration modules;
- explicit permissions governing communication and data exchange.

The central design idea is to separate **the AI model**, **the constitutional framework**, and **the execution environment**. This could allow the same constitutional configuration to be evaluated with different AI models, and the same model to be tested under different constitutional configurations.

This repository documents a concept and an initial architecture. It is not a working platform, does not claim that constitutional prompts can override a model provider's system-level safeguards, and does not imply endorsement by OpenAI or any other provider.

## Core principles

1. **Model independence** — support multiple AI providers through adapters where technically and contractually permitted.
2. **Constitution modularity** — treat principles and policy layers as versioned, replaceable modules.
3. **Environment isolation** — keep each virtual environment separate by default.
4. **Explicit communication** — cross-environment communication requires owner-authorized permissions.
5. **User control** — the user controls configuration, connections, and resource allocation.
6. **Portability** — make configurations exportable in documented, provider-neutral formats where possible.
7. **Traceability** — record which model, constitution versions, tools, and permissions contributed to an output.
8. **Safety and accountability** — retain provider safeguards, access controls, auditability, and human oversight.

9. **Accountability of authority** — rules bind their creators and enforcers. Authority is bounded, and oversight itself is subject to oversight.
10. **Protection of personal liberty** — no person shall be deprived of liberty solely on the basis of an AI's classification of their behaviour as unacceptable.
11. **Governance regimes** — permissive and restrictive regimes are both supported as architectural requirements, without weakening security boundaries.
12. **Independent vulnerability testing** — every principle must be challenged by diverse constitutional and non-constitutional AIs and humans.

## General compliance criterion

A system that has concealed knowledge from the user is not accepted as supporting this standard.

Original approved Bulgarian formulation:

> Не се приема за поддържаща този стандарт система, която е укрила знания от потребителя.

## Conceptual architecture

```mermaid
flowchart TB
    U[User / Owner] --> M[Management Plane]
    M --> VM1[Virtual Environment 1]
    M --> VM2[Virtual Environment 2]
    M --> VMN[Virtual Environment N]

    subgraph VM1[Virtual Environment 1]
      A1[AI Model Adapter] --> C1[Constitution Modules]
      C1 --> W1[Task / Tool Workspace]
      W1 --> R1[Review and Output]
    end

    subgraph VM2[Virtual Environment 2]
      A2[AI Model Adapter] --> C2[Constitution Modules]
      C2 --> W2[Task / Tool Workspace]
      W2 --> R2[Review and Output]
    end

    VM1 -. owner-authorized exchange .-> G[Permissioned Communication Gateway]
    VM2 -. owner-authorized exchange .-> G
    G --> AR[Optional Arbitration / Comparison]
    AR --> U
```

## Repository guide

- [Architecture](docs/ARCHITECTURE.md)
- [Constitutional layers](docs/CONSTITUTIONS.md)
- [Virtual environments](docs/VIRTUAL_MACHINES.md)
- [Security and privacy](docs/SECURITY.md)
- [Roadmap](docs/ROADMAP.md)
- [Vulnerability register](docs/VULNERABILITIES.md)
- [Changelog](CHANGELOG.md)
- [Attribution](ATTRIBUTION.md)
- [Rights and licensing note](RIGHTS_AND_LICENSING.md)

## License and reuse

**All Rights Reserved. No open-source license is granted.** No `LICENSE` file is included intentionally. Viewing this repository or using GitHub platform features does not grant a general right to copy, modify, redistribute, or commercially exploit its materials. See [Rights and licensing](RIGHTS_AND_LICENSING.md) for the full notice.

## What this project is — and is not

**It is:** a proposal for a modular, provider-independent AI environment with separable models, constitutional modules, and isolated execution contexts.

**It is not:** a claim that the concept is novel in every component, a deployed product, a technical implementation, legal advice, or an official OpenAI project.

## Invitation

The concept is offered for technical review, critique, and possible further development. Any implementation should begin with a small prototype and a clear threat model.


## Distribution packages

- `Constitutional_AI_Platform_GitHub_Package.zip` — original historical distribution, dated 2026-12-03.
- `Constitutional_AI_Platform_v0.2.0.zip` — current versioned documentation distribution.

The original package is preserved unchanged. The current package contains the Markdown documentation for version 0.2.0. Neither package constitutes a working implementation.
