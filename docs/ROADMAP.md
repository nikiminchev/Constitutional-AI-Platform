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
