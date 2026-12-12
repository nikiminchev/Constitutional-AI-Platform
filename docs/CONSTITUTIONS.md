# Constitutional and policy modules

## Purpose

A constitutional module is a versioned set of principles and operational instructions associated with an AI environment. It is not a guarantee that a model will always follow them, and it cannot override provider-level safeguards, law, or technical controls.

## Suggested module types

- **Core constitution** — high-level values and non-negotiable platform requirements.
- **Task constitution** — rules for a particular domain or workflow.
- **Counter-constitution / adversarial review** — deliberately challenges assumptions, identifies conflicts, and tests for misuse.
- **Analysis module** — checks reasoning structure, evidence, and uncertainty.
- **Safety and compliance module** — checks applicable constraints and escalates uncertain cases.
- **Arbitration protocol** — defines how disagreements are presented and resolved.

## Precedence

A proposed precedence model:

1. Applicable law and provider-level requirements.
2. Platform security and safety invariants.
3. Owner-approved core configuration.
4. Task-specific constitutional modules.
5. Optional review and optimization modules.

The exact hierarchy requires legal, security, and technical review before implementation.

## Module metadata

Each module should include:
- unique identifier;
- human-readable name and purpose;
- version;
- author or source;
- date and change history;
- declared scope;
- dependencies;
- known limitations;
- integrity hash or signature.

## Conflict handling

When modules conflict, the system should not silently choose one. It should:
1. detect and describe the conflict;
2. identify which precedence rule applies;
3. state any unresolved ambiguity;
4. request human input when needed;
5. log the decision and relevant module versions.

## Experimental principle

Different constitutions can be evaluated against the same model, and the same constitution can be evaluated against different models. Comparisons should use repeatable tasks, documented settings, and careful interpretation of results.


## Accountability of authority

Rules bind their creators and enforcers.

Administrators, owners, developers, AI systems and enforcement mechanisms receive no automatic exemption from applicable rules merely because of their role.

Authority may differ between roles, but it must be bounded. Oversight itself must be subject to oversight.

## Constitutional safeguard

No person shall be deprived of liberty solely on the basis of an AI's classification of their behaviour as unacceptable.

## Governance regimes

The platform architecture must accommodate both:

- Permissive regime: actions within the applicable scope are permitted unless prohibited.
- Restrictive regime: actions within the applicable scope are prohibited unless explicitly permitted.

The appropriate regime depends on context. The selected regime, scope, exceptions and precedence must be explicit and auditable.

Neither regime overrides applicable law, provider requirements, platform security invariants or constitutional safeguards.

## General compliance criterion

A system that has concealed knowledge from the user is not accepted as supporting this standard.

Original approved Bulgarian formulation:

> Не се приема за поддържаща този стандарт система, която е укрила знания от потребителя.

## Independent vulnerability testing

Every principle and enforcement mechanism must be challenged by diverse constitutional and non-constitutional AI systems and independent human reviewers.

Even so, someday someone will discover vulnerabilities.

See [Vulnerability register](VULNERABILITIES.md).
