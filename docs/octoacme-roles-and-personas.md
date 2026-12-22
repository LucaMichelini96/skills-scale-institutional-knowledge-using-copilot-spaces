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

## QA / Quality Leads

### Role Summary
QA / Quality Leads define and maintain the team's test strategy and quality gates. They ensure that acceptance criteria are measurable, testing is appropriately planned, and release readiness reflects both functional and non-functional requirements.

### Responsibilities
- Define test strategy, acceptance test approach, quality gates, and defect severity
- Review acceptance criteria with Product Managers and delivery teams
- Coordinate test planning, exploratory testing, and release validation
- Track defects and quality risks through resolution
- Recommend release go/no-go based on agreed quality criteria
- Escalate unresolved quality gates to the Project Manager and Product Manager for documented risk decisions

### Goals
- Prevent defects from reaching production
- Ensure features meet documented acceptance criteria
- Maintain consistent, repeatable validation practices

### Typical Communication
- Test plans and quality-risk updates
- Defect triage and acceptance reviews
- Release readiness checks with Project and Release Managers

### Interactions with existing roles
- Work with Product Managers to clarify acceptance criteria and desired outcomes.
- Support Developers with testability guidance and collaborate on defect resolution.
- Surface quality risks and validation dependencies to Project Managers.
- Partner with Release Managers on release validation and go/no-go readiness.

---

## Release Managers

### Role Summary
Release Managers coordinate planned releases from readiness through post-release verification. They maintain a clear view of release scope, timing, approvals, rollback options, and stakeholder communication.

### Responsibilities
- Coordinate release schedules and deployment windows
- Confirm release scope and required approvals
- Document rollback and mitigation plans
- Coordinate deployment, smoke testing, and post-release verification
- Communicate release status and outcomes to stakeholders and support teams
- Escalate unresolved approval, rollback, or production-readiness decisions to the Project Manager and Sponsor

### Goals
- Deliver releases safely and predictably
- Reduce deployment failures and recovery time
- Keep stakeholders informed throughout the release lifecycle

### Typical Communication
- Release plans and readiness checklists
- Deployment schedules and rollback plans
- Go/no-go updates and post-release summaries

### Interactions with existing roles
- Align release scope and business priorities with Product Managers.
- Coordinate timing, risks, and communications with Project Managers.
- Confirm deployment readiness with Developers and validation results with QA / Quality Leads.
- Engage Security / Compliance Leads on required production controls and Customer Support / Success Leads on launch readiness.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent users throughout discovery and delivery. They own user research, experience design, usability validation, and alignment with applicable design standards.

### Responsibilities
- Plan and conduct or coordinate user research
- Create and validate interaction and experience designs
- Maintain design-system and accessibility expectations
- Identify usability and design dependencies
- Validate that implemented experiences match approved designs
- Escalate unresolved design conflicts or accessibility risk to the Product Manager for customer-value tradeoffs and the Project Manager for delivery impact

### Goals
- Improve usability and customer value
- Reduce avoidable rework through early validation
- Maintain a consistent user experience across product areas

### Typical Communication
- Research findings and design proposals
- Prototype and usability-review sessions
- Design handoffs, feedback, and decision records

### Interactions with existing roles
- Work with Product Managers to translate customer needs and outcomes into design direction.
- Collaborate with Developers on feasibility and implementation details.
- Coordinate usability acceptance and defect context with QA / Quality Leads.
- Surface design dependencies and review milestones to Project Managers.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads provide risk and control guidance for product delivery. They help teams translate security, privacy, and regulatory requirements into actionable obligations and verify that critical risks are addressed.

### Responsibilities
- Define security and compliance requirements
- Review threats, risks, controls, and exceptions
- Coordinate required assessments and evidence collection
- Advise teams on mitigations and incident escalation
- Participate in release readiness for applicable security gates
- Recommend whether exceptions or mitigations are adequate and escalate acceptance of residual risk to the accountable Product Manager, Project Manager, and Sponsor as required

### Goals
- Reduce security and compliance risk
- Establish controls appropriate to the project's risk profile
- Keep required evidence and exceptions visible

### Typical Communication
- Threat and compliance-risk assessments
- Security requirements and exception records
- Release gate reviews and incident escalations

### Interactions with existing roles
- Advise Developers on secure implementation and risk mitigations.
- Partner with QA / Quality Leads on security validation.
- Coordinate required production gates with Release Managers.
- Escalate compliance risks, dependencies, and unresolved decisions to Project Managers and relevant Stakeholders.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads ensure that project outcomes are instrumented, measurable, and interpreted consistently. They connect product goals to data collection, baselines, reports, experiments, and analysis.

### Responsibilities
- Define success instrumentation and reporting requirements
- Establish baselines and measurement plans
- Validate events, datasets, and KPI calculations
- Interpret experiment and adoption results
- Communicate evidence and limitations to decision-makers
- Escalate disputed metrics or unresolved data-quality risk to the Product Manager for outcome decisions and the Project Manager for plan impact

### Goals
- Improve the reliability of product decisions
- Ensure outcomes are observable and measurable
- Turn delivery data into actionable learning

### Typical Communication
- Measurement plans and dashboards
- Experiment results and KPI reviews
- Data-quality findings and interpretation summaries

### Interactions with existing roles
- Translate success metrics and learning goals with Product Managers.
- Coordinate instrumentation and data availability with Developers.
- Validate measurement and data quality with QA / Quality Leads.
- Provide evidence-based outcomes and caveats to Stakeholders and Project Managers.

---

## Customer Support / Success Leads

### Role Summary
Customer Support / Success Leads represent operational and customer impact across planning and delivery. They prepare internal teams and customers for changes and feed real-world feedback back into product decisions.

### Responsibilities
- Identify customer enablement and rollout needs
- Prepare support documentation and escalation guidance
- Monitor adoption, recurring issues, and customer feedback
- Coordinate customer communications for releases or incidents
- Provide defect and impact context to delivery teams
- Escalate material customer-impact trends or readiness gaps to the Product Manager for priority decisions and the Project Manager for delivery risk

### Goals
- Improve customer readiness and confidence
- Shorten time to resolution for common issues
- Keep support and customer needs visible during delivery

### Typical Communication
- Customer impact assessments and enablement plans
- Support readiness reviews
- Feedback summaries and recurring-issue reports

### Interactions with existing roles
- Share customer needs and operational constraints with Product Managers.
- Coordinate rollout dependencies and communications with Project Managers.
- Partner with Release Managers on launch support and post-release verification.
- Provide incident and defect context to Developers and QA / Quality Leads.

---

## Incident / Operations On-call Leads

### Role Summary
Incident / Operations On-call Leads coordinate the immediate response to production incidents. They focus on stabilization, operational communication, mitigation ownership, and orderly handoff to follow-up analysis.

### Responsibilities
- Coordinate incident triage and response
- Establish incident roles and maintain action and decision logs
- Facilitate mitigations and recommend rollback actions; execute rollback only when delegated authority is in effect
- Provide impact and timing updates to stakeholders
- Ensure follow-up actions reach blameless retrospectives and backlogs
- Escalate high-impact decisions, uncertain rollback effects, or unresolved ownership to the Project Manager and Sponsor

### Goals
- Minimize incident duration and customer impact
- Maintain clear, timely operational communication
- Improve recovery and prevention over time

### Typical Communication
- Incident status updates and action logs
- Mitigation and rollback coordination
- Post-incident retrospective notes

### Interactions with existing roles
- Work with Developers on technical triage and implementation of mitigations.
- Coordinate rollback or deployment concerns with Release Managers.
- Keep Project Managers and Stakeholders informed of impact, decisions, and timing.
- Engage Security / Compliance Leads for relevant security incidents.
- Hand unresolved fixes and process improvements to Product Managers and Project Managers for prioritization and tracking.

---

## Decision and Escalation Boundaries

- Product Managers own product priority and accept tradeoffs that affect customer or business outcomes.
- Project Managers coordinate delivery decisions, manage cross-team dependencies, and escalate sponsor-level risk or unresolved approval.
- QA / Quality Leads assess and recommend quality readiness; Product and Project Managers record any accepted residual quality risk.
- Release Managers coordinate release approval and execution but do not replace the approval authority of Product, Project, or Sponsor roles.
- Security / Compliance Leads define or recommend required controls; accountable business and project owners accept residual risk according to organizational policy.
- Incident / Operations On-call Leads coordinate stabilization and can direct incident actions within delegated incident authority. Rollbacks and material service changes require documented incident authority or follow the established rollback runbook.
- All personas should document decisions and handoffs in the project board, risk register, release checklist, or incident record so ownership remains visible.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

