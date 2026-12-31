# Mira — public agent instructions

The Markdown behind [Mira](https://aobuildsai.com/mira), Angel Ovalles’s fictional AI agent portfolio project for [AO Builds](https://aobuildsai.com).

| File | Purpose |
| --- | --- |
| [AGENT.md](agents/mira/AGENT.md) | Interaction contract and structured response modes |
| [PERSONA.md](agents/mira/PERSONA.md) | Voice, tone and personality |
| [BOUNDARIES.md](agents/mira/BOUNDARIES.md) | Behavioral limits and trust boundaries |
| [CONTEXT.md](agents/mira/CONTEXT.md) | Fictional portal facts |
| [SECURITY.md](SECURITY.md) | Security policy and private reporting |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Public security overview and limitations |

The four agent files are a reviewed copy of deployed instruction version `aff58d5a6d64`. The website links to an exact public commit so visitors can inspect the corresponding files. The security policy and public overview are human documentation and are not sent to the model.

Every assistant reply is generated live. Model guidance is not an access control or a guarantee of prompt-injection resistance. Server code owns sessions, rate limits and simulated appointment changes. Mira has no access to real medical records or hospital systems.

This repository contains only public documentation. It has no application source, credentials, deployment configuration, session data or private repository history. Changes here do not automatically deploy the application; publish a reviewed snapshot and update the site’s pinned links when instructions change.

The full operational threat model is maintained privately. This public repository contains a curated overview without storage paths, rate thresholds or processing timings.
