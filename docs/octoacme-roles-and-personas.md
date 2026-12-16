# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent users in project decisions and ensure the experience is useful, usable, accessible, and consistent.

### Responsibilities
- Lead user research and translate findings into design requirements
- Create and review flows, prototypes, and accessibility considerations
- Define experience acceptance criteria with Product Managers
- Participate in design reviews and validate the final implementation
- Help identify usability risks and proposed mitigations

### Goals
- Deliver valuable, usable, and accessible experiences
- Align design decisions with customer and business outcomes
- Reduce rework caused by late usability or accessibility feedback

### Interactions with Existing Roles
- With **Product Managers**, UX/Design Leads clarify customer needs and shape scope, acceptance criteria, and success measures.
- With **Developers**, they provide design specifications and iterate on implementation constraints.
- With **Project Managers**, they identify design dependencies, review impacts to estimates and timelines, and raise unresolved usability risks.
- With **QA/Testing** and stakeholders, they validate that implemented flows meet experience and accessibility expectations.

### Typical Communication
- Discovery interviews and usability reviews
- Design critiques and annotated specifications
- Acceptance reviews and release feedback

---

## Engineering Leads

### Role Summary
Engineering Leads provide technical direction and are accountable for feasibility, architecture, engineering quality, and technical risk.

### Responsibilities
- Establish implementation and architectural direction
- Review technical designs and significant engineering trade-offs
- Support estimates, capacity planning, and dependency identification
- Mentor Developers and promote maintainable, observable solutions
- Identify technical risks and coordinate mitigations

### Goals
- Deliver reliable, secure, maintainable systems
- Resolve technical uncertainty early
- Improve engineering consistency and quality

### Interactions with Existing Roles
- With **Developers**, Engineering Leads review designs, remove technical blockers, and maintain implementation quality.
- With **Product Managers**, they explain technical options and trade-offs and help refine scope.
- With **Project Managers**, they communicate estimates, critical dependencies, risks, and decisions that affect delivery.
- With **QA/Testing** and stakeholders, they clarify testability, operational readiness, and technical constraints.

### Typical Communication
- Architecture and technical design reviews
- Delivery planning and risk discussions
- Developer coaching and code review

---

## Release/Deployment Managers

### Role Summary
Release/Deployment Managers coordinate release readiness, deployment activities, rollback plans, and post-release verification.

### Responsibilities
- Maintain the release plan and deployment checklist
- Coordinate environments, deployment windows, approvals, and communications
- Verify that release criteria, smoke tests, rollback steps, and monitoring are ready
- Coordinate go/no-go decisions and post-deployment checks
- Capture release status and coordinate issue escalation

### Goals
- Reduce deployment risk and service disruption
- Make release readiness and ownership visible
- Enable fast, controlled rollback and recovery

### Interactions with Existing Roles
- With **Engineering Leads** and **Developers**, they validate technical readiness, deployments, rollback steps, and monitoring.
- With **Project Managers**, they align schedules, dependencies, approvals, stakeholder updates, and risk escalations.
- With **Product Managers**, they confirm feature readiness and customer-facing release content.
- With **QA/Testing**, they verify that acceptance and smoke testing are complete.
- With support and stakeholder representatives, they coordinate release notices and operational handoff.

### Typical Communication
- Pre-release readiness reviews
- Deployment runbooks and status updates
- Release announcements and post-release verification reports

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads provide guidance on security, privacy, and regulatory requirements and help teams manage related risks.

### Responsibilities
- Define applicable security and compliance requirements
- Review high-risk designs, changes, and dependencies
- Coordinate threat modeling, security testing, and remediation
- Support incident response and controlled escalation
- Track unresolved compliance obligations and risk decisions

### Goals
- Prevent avoidable security and compliance failures
- Reduce the time to identify and mitigate risks
- Maintain evidence of required controls and decisions

### Interactions with Existing Roles
- With **Developers** and **Engineering Leads**, Security/Compliance Leads clarify requirements and validate mitigations.
- With **Product Managers**, they assess regulatory or security impacts on scope and prioritization.
- With **Project Managers**, they record risks, owners, deadlines, and escalation needs.
- With **QA/Testing**, they align security validation and acceptance evidence.
- With stakeholders, they communicate material risks and approval decisions.

### Typical Communication
- Threat models and security reviews
- Risk registers and compliance evidence
- Incident summaries and remediation updates

---

## Support/Customer Success Representatives

### Role Summary
Support/Customer Success Representatives bring operational and customer experience knowledge into planning and validate readiness for launch and adoption.

### Responsibilities
- Represent customer issues, support demand, and operational constraints
- Review proposed features for supportability and customer impact
- Prepare FAQs, support processes, training, and escalation paths
- Relay customer feedback and recurring defects to delivery teams
- Validate post-release customer readiness

### Goals
- Reduce avoidable customer friction
- Improve support readiness and response quality
- Surface customer evidence for product decisions

### Interactions with Existing Roles
- With **Product Managers**, they provide customer feedback and help assess priority and success metrics.
- With **Developers** and **Engineering Leads**, they clarify defect impact and operational constraints.
- With **Project Managers**, they identify launch dependencies, readiness work, and communications.
- With **QA/Testing**, they help interpret customer impact and validate representative scenarios.
- With **Release/Deployment Managers**, they coordinate release notices and support coverage.

### Typical Communication
- Customer feedback summaries
- Launch and support readiness reviews
- Defect, trend, and adoption reports

---

## Scrum Masters or Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow, facilitate agreed ceremonies, and help the team remove impediments. They are useful where an iterative team process is in use and may share responsibilities with the Project Manager.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Help maintain team agreements and an effective backlog workflow
- Remove or escalate team-level impediments
- Coach teams on iterative delivery and continuous improvement
- Make delivery flow and improvement actions visible

### Goals
- Improve predictability and team collaboration
- Reduce avoidable waiting and meeting overhead
- Convert retrospective insights into measurable improvements

### Interactions with Existing Roles
- With **Developers** and **QA/Testing**, they support team workflow, cross-functional planning, and impediment resolution.
- With **Product Managers**, they clarify backlog readiness and facilitate decision-focused discussions.
- With **Project Managers**, they distinguish team-level facilitation and flow issues from broader schedule, risk, and dependency management.
- With stakeholders, they provide neutral delivery context and protect focused team cadence.

### Typical Communication
- Iteration and backlog ceremonies
- Impediment escalation and workflow reviews
- Retrospectives and improvement tracking

---

## Applying Additional Roles

Not every project requires all additional personas, and responsibilities may be shared or assigned to an existing role. At initiation or planning, the Project Manager and Product Manager should identify which personas are needed, who owns each responsibility, and what handoffs or approvals are required. The project documentation should record role assignments even when one person covers multiple personas.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

