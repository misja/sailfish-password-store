# Agent instructions — Sailfish workspace

Baseline version: 1.8.0 (2026-11-28).

These are operational instructions for coding assistants. Contributors should
start with CONTRIBUTING.md. The human maintainer retains responsibility for
merge and release decisions.

- Before project work, read the local handoff for the work if there is one, the repository's open issues and pull requests, and the relevant accepted ADR. Project artifacts are English; use the maintainer’s language for discussion.
- AI tools may propose changes and run authorized checks. The maintainer reviews changes before merge. Identify automated checks, assistant review and human review accurately; assistant agreement is not a human audit. AI tools cannot approve their own work, waive acceptance criteria or authorize deployment/publication.
- Work autonomously on routine reversible local work within approved scope. Software installation, remote repository creation/push, OBS writes/publication, device/system/destructive changes and security exceptions require explicit scoped human approval. Architecture approval does not grant these permissions.
- Repositories and everything published from them are public; local facts stay local. Name roles ("the maintainer"), never other people from our own process; names appear only in outside information reproduced as is (licences, cited sources). No real IP/MAC addresses, host, device, room or share names: use placeholders. Required identity stays only in copyright/licence notices, packaging metadata, git authorship and account-based URLs/IDs. Check before every push, PR, issue or release (principles 1.5.0, "Personal information").
- Write for the reader: say what is, briefly. Leave out what the reader already knows, intentions, praise and hand-maintained detail; keep our process out of user-facing text; no chat residue in commits, PRs or handoffs (principles 1.6.0, "Writing").
- Never inspect, import, export or log real private keys, password stores, OTP seeds/URIs, passwords or recovery codes. Use synthetic fixtures and published test vectors only.
- Preserve Jolla packages, binaries and libraries. Private runtime isolation must include ELF loading, helper paths, RPM resolution, configuration, agent sockets and upgrade/removal.
- Keep one accountable owner per task. Role consultation does not transfer ownership. Investigate blockers and propose options; allow one clarification round-trip for the same blocker, then escalate to its decision owner.
- Use distinct agents only on explicit delegation authorization. Independent security/release verification is required for crypto/isolation/release-critical changes; Builder self-tests do not count as independent approval.
- Pin source/tool/template versions and cite dated evidence. Separate facts, supplied observations, assumptions and unresolved questions. No silent upstream updates or automatic Chum webhooks.
- Use one spec/plan/task set per feature. Keep the session handoff in a local file outside the repositories (agent-governance.md). Do not create speculative app/common-library repositories.
- Run checks appropriate to the change; record failures and limitations. Never label unexecuted tests as passed.
- Test doubles, demos and fixtures of a device or service behave as measured on it (dated, cited); unmeasured behaviour is marked invented and is an open risk. Specs list every end state of a stateful feature; results say what ran on the real device and what on a double (principles 1.8.0, "Measured behaviour").
- A library for a device or service passes on everything it sends; what the app offers and what follows is decided in the app (its model subclasses or QML). App choices left in the library are app-set options, named. Moving a responsibility between library and app is the maintainer's decision, with options and cost stated first (principles 1.9.0, "Library and app").
- Child repositories must contain this essential baseline themselves: a parent file outside their Git root is not assumed loaded. Copy changes with baseline version and reviewed diff.

## Mandatory review gate (maintainer instruction, 2026-10-15)

Apply the staged-role workflow before design/build work. Record a bounded scope,
acceptance criteria, accountable owner and required reviewer in the existing
issue/handoff. Substantial architecture/scope decisions require a separate agent
review before implementation, explicitly checking simpler alternatives and
maintenance cost. Crypto, runtime/package isolation and release-critical changes
also require a separate review of the resulting changes before maintainer review.
The maintainer explicitly authorizes delegation for these required reviews.
Builder self-review, changing role labels, passing tests or human merge approval
do not substitute for the separate assessment. Resolve findings first; report an
unavailable required reviewer rather than silently proceeding. Stay autonomous
within the reviewed scope; do not add speculative infrastructure or duplicate
process artifacts. Separate assistant review is not a human security audit or
release approval. Shared role details: sailfish-workspace/docs/development/agent-governance.md
(resolve from the workspace parent); child repositories retain this gate even
when cloned alone.

## Research upstream and platform practice before design

Firm maintainer instruction, 2026-10-17; applies to the primary assistant and
all delegated agents. Prefer the least intrusive solution built on maintained
upstream behavior and actual Sailfish/RPM facilities. Before introducing a new
requirement, restriction, dependency or custom mechanism, inspect relevant
upstream documentation/source and existing platform packaging. Verify behavior
in the actual version in use; macro names and familiar patterns are not evidence.
Report what already solves the problem and what concrete gap remains. Reviewers
must challenge invented requirements as well as proposed implementations.

Do not create a project-specific service framework, process coordinator or
replacement for existing facilities merely to preserve an unexamined earlier
choice. Departures need a concrete necessity/maintenance justification and
maintainer agreement before implementation. Normal users must not inspect or
kill processes for routine package operations. Record findings in the existing
issue/handoff; do not create a parallel research backlog. Carry this requirement
into every delegated task and retain it across sessions.
