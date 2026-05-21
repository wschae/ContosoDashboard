<!--
Sync Impact Report
- Version change: template baseline -> 1.0.0
- Modified principles:
	- Principle 1 placeholder -> I. Training-First Scope
	- Principle 2 placeholder -> II. Offline-First Architecture
	- Principle 3 placeholder -> III. Secure-by-Default Learning Environment
	- Principle 4 placeholder -> IV. Service-Layer Authorization and Data Isolation
	- Principle 5 placeholder -> V. Testable, Incremental Delivery
- Added sections:
	- Technical and Security Constraints
	- Delivery Workflow and Quality Gates
- Removed sections:
	- None
- Templates requiring updates:
	- ✅ .specify/templates/plan-template.md (aligned; Constitution Check placeholder supports project-specific gates)
	- ✅ .specify/templates/spec-template.md (aligned; supports measurable requirements and scenarios)
	- ✅ .specify/templates/tasks-template.md (aligned; supports phase-based and story-based quality work)
	- ⚠ pending: .specify/templates/commands/*.md (directory not present in this repository)
	- ✅ .github/prompts/*.prompt.md (reviewed for agent-specific drift; no outdated references found)
	- ✅ README.md (aligned with training-only, offline-first, and security boundaries)
- Follow-up TODOs:
	- None
-->

# ContosoDashboard Constitution

## Core Principles

### I. Training-First Scope
This project MUST remain a training artifact, not a production blueprint. New features MUST preserve
clarity and instructional value over optimization, and MUST document known limitations when training
tradeoffs are introduced. Production-only capabilities MAY be demonstrated, but they MUST be clearly
flagged as migration guidance and MUST NOT be presented as production-ready defaults.

### II. Offline-First Architecture
Core functionality MUST run locally without mandatory cloud dependencies. Infrastructure concerns MUST
be abstracted behind interfaces so local implementations can be swapped for cloud implementations with
minimal business-logic changes. Features that add storage or external integration MUST provide a local
fallback path suitable for offline learning environments.

### III. Secure-by-Default Learning Environment
Authentication and authorization MUST be enforced on protected experiences even in mock mode.
Security-relevant changes MUST preserve defense in depth across middleware, page/component guards, and
service checks. Any simplification made for training (for example, mock login) MUST include explicit
notes describing production-grade replacements.

### IV. Service-Layer Authorization and Data Isolation
Data access MUST be mediated through service-layer authorization rules rather than relying only on UI
checks. User-visible records MUST be filtered according to identity and role to prevent unauthorized
cross-user or cross-project access. Changes that touch entity relationships or queries MUST include
verification steps for IDOR-resistant behavior.

### V. Testable, Incremental Delivery
Work MUST be organized into independently testable user stories with measurable acceptance scenarios.
Each change MUST include validation evidence appropriate to risk (manual scenario checks at minimum,
automated tests when feasible). Delivery plans SHOULD prioritize a functional MVP slice first, then
layer additional stories without regressing existing behavior.

## Technical and Security Constraints

- Runtime MUST target ASP.NET Core 8 and Blazor Server unless an approved amendment updates the stack.
- Data persistence MUST remain compatible with local SQL Server LocalDB for training execution.
- Authentication flow handlers MUST use proper HTTP request handling patterns (for example, Razor Pages
	for login/logout endpoints).
- Security headers and secure cookie settings MUST remain enabled unless a change includes documented
	justification and a compensating control.
- Any file-management capability MUST prevent naming collisions and orphaned records by using unique
	storage paths and transaction-safe persistence ordering.

## Delivery Workflow and Quality Gates

- Specifications MUST define prioritized user stories, edge cases, functional requirements, and
	measurable success criteria before implementation starts.
- Implementation plans MUST pass a Constitution Check that explicitly evaluates training scope,
	offline-first constraints, and authorization/data-isolation impact.
- Tasks MUST map to user stories and include explicit security and validation activities where relevant.
- Pull requests MUST document what was validated (tests, manual scenarios, or both) and identify any
	deferred work with rationale.
- Breaking changes to public behavior, seeded data expectations, or training flow MUST include migration
	notes in project documentation.

## Governance

This constitution supersedes informal development practices for this repository. Amendments require a
documented rationale, explicit impact assessment on templates and guidance docs, and maintainer
approval. Versioning follows semantic rules: MAJOR for incompatible governance changes or principle
redefinitions, MINOR for new principles/sections or materially expanded guidance, PATCH for
clarifications that do not change intent. Compliance review is required during plan approval and pull
request review; unresolved constitution violations MUST be tracked as explicit exceptions with owner and
resolution date.

**Version**: 1.0.0 | **Ratified**: 2026-05-20 | **Last Amended**: 2026-05-20
