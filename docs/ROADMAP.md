# Proposed roadmap

This roadmap is exploratory and does not imply that implementation has started.

## Phase 0 — Concept validation
- Review terminology and scope.
- Identify existing related work and prior art.
- Define target users and initial use cases.
- Obtain security and legal review.

## Phase 1 — Minimal architecture prototype
- One management interface.
- Two isolated environments.
- One or two model adapters.
- Versioned constitution files.
- No cross-environment communication by default.

## Phase 2 — Controlled comparison
- Repeatable evaluation tasks.
- Side-by-side model and constitution comparisons.
- Provenance and audit records.
- Human review of disagreements.

## Phase 3 — Permissioned collaboration
- Explicit communication gateway.
- User-approved data handoff.
- Revocation and audit.
- Testing for data leakage and prompt injection.

## Phase 4 — Portability and service model
- Export/import configuration format.
- Provider capability matrix.
- Resource metering and transparent billing.
- Multi-user and organizational administration.

## Open questions
- Which isolation technology is appropriate for each deployment model?
- What is the smallest useful provider-neutral adapter interface?
- How should constitutional modules be tested and signed?
- Which data should be retained, and for how long?
- How should arbitration handle irreducible value conflicts?
- Which use cases justify multiple paid environments?


## Cross-phase validation requirements

- Independently challenge every constitutional principle and its enforcement mechanisms.
- Evaluate both permissive and restrictive governance regimes.
- Test accountability of administrators, creators and enforcement mechanisms.
- Test the constitutional safeguard concerning personal liberty.
- Investigate the general compliance criterion concerning concealed knowledge.
- Where appropriate, reconstruct documented human rights violations in isolated simulations using synthetic or appropriately authorized data.
- Record limitations, failures, proposed mitigations and independent reassessments.

These are proposed validation activities. No implementation or completed experiments are claimed.
