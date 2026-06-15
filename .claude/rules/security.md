## Security Zones

| Zone | Criteria | Action |
| --- | --- | --- |
| 🟢 Green | Internal, no PII, no external APIs | Self-merge |
| 🟡 Yellow | External APIs or user data | AI team async review |
| 🔴 Red | Auth, payment, PII storage | Mandatory review |

## Complexity Levels

Score by the highest signal that applies across these three dimensions:

| Level | External integrations | Users / teams affected | Technical depth |
| --- | --- | --- | --- |
| **Simple** | 0–1 | Single user type | No special requirements — basic CRUD |
| **Medium** | 2–3 | 2–3 teams | Standard patterns with shared data |
| **Complex** | 3–4 | Multi-team dependency | Async, real-time, ML, or auth flows |
| **Enterprise** | 5+ or core systems (ERP, AD) | Org-wide impact | Compliance, governance, or shared infrastructure |

More phases in a plan does not increase complexity. Phase count reflects workload, not system complexity.

## Combined Category

Final color is the **highest** of the complexity signal and the security signal.
A Simple project with PII storage → 🔴. A Complex internal tool with no PII → 🟡 minimum.

| | 🟢 Green | 🟡 Yellow | 🔴 Red |
| --- | --- | --- | --- |
| **Simple** | Quickbuild | Guarded | Sensitive |
| **Medium** | Standard | Managed | Controlled |
| **Complex** | Advanced | High-Touch | High-Stakes |
| **Enterprise** | Platform | Platform+ | Mission Critical |

## Secrets

- NEVER hardcode secrets, tokens, API keys, connection strings
- Azure Key Vault for all secrets
- .env files in .gitignore
- Project guardrails block writes to .env/.pem/.key
- Install `security-guidance@claude-plugins-official` and run `security-reviewer` for Claude-based security checks
- For shared repositories, add secret scanning when CI is set up (not needed for local-first development)