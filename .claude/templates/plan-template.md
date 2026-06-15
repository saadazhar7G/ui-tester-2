# Project Plan - {Name}

> {One-sentence description}

<!--
PLAN FORMAT RULES:
- No code blocks. Plans describe WHAT to build, not HOW.
- Each phase uses checkbox tasks (- [ ] description).
- Keep tasks plain English, understandable to non-developers.
- Technical implementation detail belongs in code, not here.
-->

## Outcome

- **Problem to solve:** {description}
- **Primary users:** {audience}
- **Main outcome:** {when done, the user can...}

## Day-One Workflow

- **Starting point:** {how work begins}
- **Inputs:** {files, forms, systems, none}
- **Outputs:** {what the tool shows, creates, or decides}

## Scope

- **Must-have now:** {smallest useful version}
- **Nice later:** {secondary capabilities}
- **Not for v1:** {explicitly out of scope}

## Data And Sensitivity

- **Data sources:** {databases, APIs, files, none}
- **Sensitive data:** {yes/no - if yes, zone is at least 🟡}

## Suggested Build Shape

- **Delivery shape:** {web app / data tool / script / static site}
- **Implementation direction:** {suggested internal stack, only if useful}

## Complexity: {Simple / Medium / Complex / Enterprise}

- **External integrations:** {count and names}
- **Users / teams affected:** {single user / 2–3 teams / multi-team / org-wide}
- **Technical depth:** {none / standard CRUD / async, ML, auth flows / compliance, governance, shared infra}
- **Reason:** {why this complexity level}

## Zone: {🟢/🟡/🔴}

- **Security signal:** {no PII, internal only / external APIs or user data / auth, payment, PII storage}
- **Reason:** {why this zone}

## Category: {Tier Name} {🟢/🟡/🔴}

> Auto-assigned from complexity + zone. Override with reason if needed.
> 
> | | 🟢 Green | 🟡 Yellow | 🔴 Red |
> |---|---|---|---|
> | **Simple** | Quickbuild | Guarded | Sensitive |
> | **Medium** | Standard | Managed | Controlled |
> | **Complex** | Advanced | High-Touch | High-Stakes |
> | **Enterprise** | Platform | Platform+ | Mission Critical |

- **Override reason:** {leave blank if auto-assigned}

## Success

> When done, a {user} can {action}.

## Phases

### Phase 1: {Core}

- [ ] {task in plain English}
- [ ] {task in plain English}

### Phase 2: {Features}

- [ ] {task in plain English}
- [ ] {task in plain English}

### Phase 3: {Polish}

- [ ] {task in plain English}

## Constraints

- {any deadlines, integrations, offline needs}

## Deferred Topics

- Deployment is intentionally out of scope for this plan.
- If deployment is needed later, use Azure and consult Granlund IT.

## Constitution Check

- [ ] Local Code first approach, Deployment with IT help
- [ ] No PII in logs
- [ ] Parameterized queries only


## Ticket: T[X]-{XXXX}

---

_Created on {date}_
_Created by {name}_