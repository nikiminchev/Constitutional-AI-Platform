# Security and privacy

## Default-deny communication

Each environment is isolated by default. No environment can read another environment's files, memory, credentials, or conversation history unless the owner grants a specific permission.

## Permission model

Permissions should be:
- explicit;
- scoped to a named resource and action;
- revocable;
- time-limited where appropriate;
- logged;
- denied by default.

Prefer narrow permissions such as “send this selected report to VM-B” over broad permissions such as “VM-B can read all VM-A data.”

## Security boundaries

A production design should consider:
- tenant isolation;
- secrets management;
- encryption in transit and at rest;
- network egress controls;
- tool sandboxing;
- prompt-injection and data-exfiltration risks;
- model-provider data handling and retention;
- audit-log integrity;
- backup and deletion guarantees;
- abuse monitoring and incident response.

## Important limitation

A prompt or constitutional module is not a security boundary. Enforce isolation and permissions in the platform's infrastructure and tool gateway, not only through model instructions.

## Human control

Users should be able to inspect active connections, revoke permissions, export their data, and delete environments subject to clearly disclosed retention and legal requirements.
