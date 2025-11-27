# OctoAcme Project Management Docs

This folder centralizes OctoAcme's project management processes to make onboarding, coordination, and delivery more consistent and discoverable. The docs provide guidance across the project lifecycle — from initiation and planning through execution, release, and continuous improvement — and define core roles, artifacts, and communication patterns used across teams.

Brief overview
OctoAcme uses an iterative, stage-gated approach that emphasizes delivering customer value in small, testable increments, clear ownership, and continuous improvement. Core phases include:
- Initiation: capture the project one‑pager, align stakeholders, define success metrics.
- Planning: create a prioritized backlog, define the Definition of Done, estimate work, and produce a release/milestone map.
- Execution & Tracking: run daily standups and weekly delivery syncs, use a project board with clear states, follow a PR + CI workflow, and escalate blockers via defined paths.
- Release & Deployment: require passing CI/security scans, run staging smoke tests, document release notes and rollback plans, and verify post‑deploy.
- Risks & Communication: record risks in a Risk Register, maintain stakeholder updates, and follow defined escalation paths.
- Retrospective & Improvement: capture learnings, create action items with owners and due dates, and track improvements in the backlog.

Docs index
- [Overview](./octoacme-project-management-overview.md) — high level principles, lifecycle, and artifacts
- [Project Initiation](./octoacme-project-initiation.md) — one‑pager, initiation checklist, decision gate
- [Project Planning](./octoacme-project-planning.md) — backlog template, estimates, DoD, release planning
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — project board workflow, PR conventions, CI/QA, metrics
- [Risks & Communication](./octoacme-risks-and-communication.md) — risk register, communication templates, escalation
- [Release & Deployment](./octoacme-release-and-deployment.md) — deployment checklist, rollback playbook, release notes
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — running retrospectives and tracking action items
- [Roles & Personas](./octoacme-roles-and-personas.md) — responsibilities and typical communications for PM, PdM, Developers, QA, Stakeholders

Acceptance criteria
- [ ] Content aligns with existing process docs in this folder
- [ ] README improves discoverability and clarity for new contributors
- [ ] README links are correct and point to docs in this folder

How to use
- Keep this README as the discovery entry for project-level process docs.
- Update this file when adding new process docs or changing filenames so links remain accurate.
- Store project-specific artifacts (one-pagers, risk registers, decision logs) in the project repo under docs/ or .copilot/.
