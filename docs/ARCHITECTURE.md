# Architecture

## 1. Architectural separation

The platform separates five concerns:

1. **Model layer** — the AI model and its provider-specific capabilities.
2. **Adapter layer** — authentication, request/response translation, streaming, tool-call mapping, and provider capability declarations.
3. **Constitution layer** — versioned principles, policies, and task-specific instructions.
4. **Environment layer** — execution context, tools, files, memory boundaries, resource quotas, and network policy.
5. **Governance layer** — identity, permissions, audit logs, configuration management, and optional arbitration.

These layers should have explicit interfaces. No layer should silently assume that it can override the guarantees or restrictions of another layer.

## 2. Logical components

| Component | Responsibility |
|---|---|
| Management plane | Create, configure, pause, clone, export, and delete environments |
| Model adapter | Connect to a model provider through an approved API or local runtime |
| Constitution registry | Store signed/versioned constitutional modules |
| Policy evaluator | Check requests and outputs against configured policies |
| Tool gateway | Control access to tools, files, and external services |
| Isolation boundary | Separate data, credentials, processes, and network access |
| Communication gateway | Enforce explicit, scoped cross-environment permissions |
| Audit service | Record configuration and security-relevant events |
| Arbitration service | Compare evidence and arguments from multiple modules or models |

## 3. Example interaction

1. The owner submits a task to an environment.
2. The management plane selects the configured model and constitution versions.
3. The adapter sends the request to the model.
4. The policy evaluator and tool gateway apply the environment's permissions.
5. Optional review modules examine the proposed result.
6. The environment returns the result with relevant provenance metadata.
7. Cross-environment exchange occurs only if a matching permission exists.

## 4. Arbitration is a process, not an oracle

An arbitration module should:
- identify disagreements;
- request supporting evidence;
- distinguish facts, assumptions, and value judgments;
- explain uncertainty;
- record why a result was selected.

It should not be treated as infallible. Its own model, rules, and permissions must be visible and auditable. High-impact decisions should retain human review.

## 5. Configuration portability

A portable configuration should describe:
- model provider and model identifier (not secret credentials);
- adapter version and required capabilities;
- constitutional module identifiers, versions, and hashes;
- tool permissions;
- data-retention and memory settings;
- resource limits;
- communication permissions.

Provider-specific features may not have exact equivalents elsewhere. A portability report should identify unsupported or changed behavior rather than silently approximating it.


## 6. Accountability across architectural layers

The principle that rules bind their creators and enforcers applies across all architectural layers.

Proposed architectural requirements:

- Explicitly defined and bounded administrative authority.
- Traceable changes to constitutional modules and enforcement policies.
- Independent review of governance and arbitration mechanisms.
- No automatic privileged exemptions based solely on administrative or ownership status.
- Separation of AI behavioural classifications from decisions affecting personal liberty.

The implementation and verification mechanisms remain open for technical and legal review.
