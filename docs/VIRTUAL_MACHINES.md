# Virtual AI environments

## Concept

A user may own or subscribe to multiple isolated AI environments. Each environment is a configurable unit that binds a model, constitutional modules, tools, data boundaries, and resource limits.

The term *virtual machine* is conceptual at this stage. An implementation could use containers, virtual machines, dedicated processes, remote model APIs, or a combination. A remote API model does not necessarily run inside the user's virtual machine; the environment may instead isolate the orchestration, data, and tools around that model.

## Example user setup

| Environment | Model | Constitution | Purpose |
|---|---|---|---|
| VM-A | Provider/model A | Constitution Alpha | General assistant |
| VM-B | Provider/model B | Constitution Alpha | Cross-model comparison |
| VM-C | Provider/model A | Constitution Beta | Constitution experiment |
| VM-D | Provider/model C | Review configuration | Independent critique |

These are illustrative configurations, not existing integrations.

## Lifecycle

- Create
- Configure
- Start / pause
- Snapshot configuration
- Clone
- Export
- Update
- Delete

## Resource model

A commercial service could offer several environments or resource tiers. Pricing should distinguish:
- orchestration and storage;
- model-provider usage;
- compute for locally hosted models;
- optional tools and integrations;
- retention and backup options.

A subscription should not imply unlimited model usage. Usage, quotas, and third-party charges must be transparent.

## Portability

The user should be able to export the configuration and, where legally and technically possible, move it to another compatible host. Secrets must never be embedded in exported configuration files.
