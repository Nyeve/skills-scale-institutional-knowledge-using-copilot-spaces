# OctoAcme Project Management Docs

## Overview

OctoAcme employs a structured yet iterative project management approach centered on delivering customer value through clear ownership and transparent communication. The organization operates around five core principles:

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named Project Manager (PM) and Product Lead roles
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

Our project management approach is organized around key **roles** (Project Manager, Product Manager, Developer, QA/Testing), **key artifacts** (Project Charter, Roadmap, Sprint Backlog, Acceptance Criteria, Risk Register, Retrospective notes), and a structured **lifecycle** that progresses through initiation, planning, execution, release, and retrospectives. We maintain a cadence of weekly PM-PdM syncs, twice-weekly team standups, and monthly stakeholder updates to ensure alignment and transparency.

## Documentation Index

### Getting Started
- **[Project Management Overview](./octoacme-project-management-overview.md)** — Start here for a concise introduction to OctoAcme's approach, core roles, key artifacts, lifecycle, and communication cadence.
- **[Roles and Personas](./octoacme-roles-and-personas.md)** — Detailed definitions of Developers, Product Managers, and Project Managers with responsibilities, goals, and typical communication patterns.

### Project Lifecycle Phases

#### Phase 1: Initiation
- **[Project Initiation](./octoacme-project-initiation.md)** — How to validate and authorize work, align stakeholders, create a lightweight plan, and pass the decision gate to move into planning.

#### Phase 2: Planning
- **[Project Planning](./octoacme-project-planning.md)** — How to break approved initiatives into actionable backlogs, estimate scope, define Definition of Done, identify dependencies, and create a release plan.

#### Phase 3: Execution & Delivery
- **[Execution and Tracking](./octoacme-execution-and-tracking.md)** — Day-to-day management including team rhythm (standups, demos), workflows (GitHub Projects, PR process), quality & testing practices, and blocker escalation.

#### Phase 4: Risk & Communication
- **[Risks and Communication](./octoacme-risks-and-communication.md)** — How to maintain a Risk Register, communicate with stakeholders, manage escalations, and respond to incidents.

#### Phase 5: Release & Deployment
- **[Release and Deployment](./octoacme-release-and-deployment.md)** — Standardized release processes, pre-release requirements, deployment checklists, rollback procedures, and release notes templates.

#### Phase 6: Retrospectives & Improvement
- **[Retrospective and Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** — How to run effective retrospectives, capture learnings, track action items, and build a culture of continuous improvement.

## Quick Navigation Guide

### I'm starting a new project
1. Read [Project Management Overview](./octoacme-project-management-overview.md)
2. Review [Roles and Personas](./octoacme-roles-and-personas.md) to understand team structure
3. Follow [Project Initiation](./octoacme-project-initiation.md) to create your Project One-pager

### I'm planning a project sprint
1. Reference [Project Planning](./octoacme-project-planning.md) for backlog and estimation
2. Review [Risks and Communication](./octoacme-risks-and-communication.md) to identify and track risks
3. Check [Execution and Tracking](./octoacme-execution-and-tracking.md) for daily team workflows

### I'm tracking execution
1. Follow [Execution and Tracking](./octoacme-execution-and-tracking.md) for standups, PRs, and quality checks
2. Use [Risks and Communication](./octoacme-risks-and-communication.md) templates for status updates and escalations

### I'm preparing a release
1. Review [Release and Deployment](./octoacme-release-and-deployment.md) for pre-release checklist and deployment process
2. Reference [Risks and Communication](./octoacme-risks-and-communication.md) for incident playbooks

### I'm wrapping up a project
1. Follow [Retrospective and Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
2. Capture learnings and action items for next project cycle

## Key Artifacts & Templates

Across all project phases, OctoAcme uses these key artifacts:

- **Project One-pager** — Problem, Goal, Success Metrics, Stakeholders, Timeline (Initiation)
- **Prioritized Backlog** — With Acceptance Criteria and Estimates (Planning)
- **Definition of Done** — Quality gates and acceptance standards (Planning)
- **Risk Register** — ID, Description, Impact, Probability, Owner, Mitigation (Planning & Execution)
- **Weekly Status Template** — Progress, Next Steps, Risks & Blockers, Decisions Needed (Execution)
- **Release Notes** — Release name, Summary, Notable Changes, Migration Steps, Known Issues (Release)
- **Retrospective Notes** — What Went Well, Improvements, Action Items (Retrospectives)

## Communication & Escalation

### Regular Communication Cadence
- **Daily**: 15-minute team standups (progress, blockers, dependencies)
- **Weekly**: PM + PdM alignment sync
- **Twice-weekly**: Delivery team standups (or as agreed)
- **Monthly**: Stakeholder updates
- **Ad-hoc**: Escalations as needed

### Escalation Levels
1. **Team-level**: Daily standup triage
2. **PM-level**: PM escalates to Product Lead and dependent teams
3. **Sponsor-level**: For business-impacting issues

## Quality & Testing Practices

OctoAcme embeds quality assurance throughout the project lifecycle:

- **Development**: Unit tests for new logic, code reviews before merge
- **Integration**: Integration tests where applicable
- **Pre-release**: End-to-end smoke tests for critical flows
- **Security**: Scanning in CI pipeline
- **Manual QA**: Feature acceptance when needed
- **Deployment**: Post-deploy verifications and monitoring

## How to Use These Docs

1. **Bookmark this README** as your starting point
2. **Add process-specific docs** to your project repo's `.copilot/` folder if you want Copilot Spaces to reference them
3. **Keep Project Charter updated** in your project repository
4. **Reference templates** for artifacts like backlogs, risk registers, and status updates
5. **Link to these docs** in your project README and onboarding materials

## For Copilot Spaces Users

If you're using Copilot Spaces for your project, you can:
- Add these documentation files to your Space context to enable role-specific guidance
- Use [Roles and Personas](./octoacme-roles-and-personas.md) definitions as persona prompts
- Reference specific phase documentation (e.g., Initiation, Planning, Execution) in your Space instructions
- Keep this README linked in your Space as the master reference

---

For more information or questions about OctoAcme's project management processes, reach out to your Project Manager or Product Manager.
