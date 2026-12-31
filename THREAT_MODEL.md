# Mira security overview

## Scope
Mira is an independent portfolio demonstration using fictional hospital-portal examples. It has no access to patient records, hospital systems or real appointment actions. It is not a medical or emergency service.

## Risks considered
The design considers prompt injection, forged conversation state, unauthorized simulated changes, cross-site requests, unsafe rendering, conversation exposure and service or cost abuse.

## Design approach
- The server owns conversation and simulated appointment state. Browser messages and model output are untrusted.
- Application code controls confirmations and simulated changes; model-generated text cannot authorize real actions.
- Session isolation, request validation and persistent rate limits constrain access and resource use.
- Credentials remain server-side and are excluded from model instructions and public documentation.
- Replies render as text. Mira has no tools for arbitrary browsing, commands or external actions.
- Automated adversarial tests check application boundaries, alongside browser and deployment checks.

## Limits and privacy
Prompt injection cannot be ruled out, and model replies may be inaccurate or inappropriate. Instructions and structured output are not substitutes for application security. Anonymous sessions do not establish a real person's identity. Visitors must use fictional examples because messages are shared with the model provider; provider handling and retention are separate from application controls.

All assistant replies are live-generated. Unavailable or rejected requests produce interface errors, with no canned assistant fallback. No clinical validation or prompt-injection immunity is claimed.

This public overview summarizes design decisions. Operational configuration, deployment details and the full threat model are maintained privately. Any future real accounts, tools, retrieval or medical data require a fresh security review.

See [SECURITY.md](SECURITY.md) to report a concern privately.
