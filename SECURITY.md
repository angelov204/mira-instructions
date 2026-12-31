# Security policy

Mira is a fictional portfolio demonstration, not a healthcare service. Do not enter personal or medical information. Only the current deployed version is supported.

Report vulnerabilities privately to angelov204@gmail.com. Include a minimal fictional reproduction, affected URL and expected versus observed behavior. Do not include API keys, real patient information, cookies or other users' transcripts. Do not test availability attacks against the public site.

BOUNDARIES.md is model guidance, not an access control. Runtime controls belong in the application server. Instruction changes require review, a pinned Git commit, automated tests and deployment. Never place secrets in prompts or this repository.

All assistant messages must come from the live model. Failed or rejected requests produce interface errors, never canned assistant fallbacks. No claim of prompt-injection immunity or clinical validation is made.
