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

## Release / Delivery Managers

### Role Summary
Release / Delivery Managers coordinate release readiness and delivery execution. They turn approved plans into controlled deployments and help teams make informed go/no-go decisions.

### Responsibilities
- Schedule deployments and coordinate release windows
- Maintain release readiness and rollback checklists
- Coordinate go/no-go decisions across delivery and support teams
- Present readiness evidence and risks; the Project Manager and Product Manager make the release decision unless a sponsor or team policy assigns final authority elsewhere
- Track deployment dependencies and communicate release status
- Confirm release verification and stakeholder announcements

### Goals
- Deliver releases predictably and with minimal operational risk
- Ensure rollback and mitigation plans are ready before deployment
- Keep delivery status and decisions visible to stakeholders

### Authority
- Coordinates release activities and gathers readiness evidence. Final release authority remains with the Project Manager and Product Manager unless an approved team or sponsor policy assigns it elsewhere.

### Required Inputs / Deliverables
- Inputs: approved scope, test and security evidence, deployment plan, rollback plan, and stakeholder communications.
- Deliverables: release schedule, readiness checklist, go/no-go recommendation, deployment status, and post-release handoff.

### Typical Communication
- Release planning and go/no-go meetings
- Deployment status updates and release announcements
- Rollback and incident coordination

### Interactions with Existing Roles
- Works with Project Managers to align release milestones, dependencies, and communications.
- Works with Product Managers to confirm scope and expected customer value.
- Works with Developers and QA Leads to verify acceptance, test evidence, and deployment readiness.
- Works with Operations and Support Leads to prepare monitoring, runbooks, and customer support.

### Key Handoff or Escalation Points
- Escalates unresolved release blockers or failed verification to the Project Manager and Product Manager.
- Hands operational ownership and customer communications to Operations and Support Leads after release.

---

## QA Leads / Test Managers

### Role Summary
QA Leads define how quality will be verified throughout a project. They ensure acceptance criteria are testable and that quality evidence supports release decisions.

### Responsibilities
- Define test strategy, coverage, and quality gates
- Review acceptance criteria for testability
- Coordinate unit, integration, end-to-end, and manual testing
- Track defects, test evidence, and residual risk
- Advise teams on quality risks and release readiness

### Goals
- Prevent defects from reaching customers
- Provide consistent, evidence-based quality decisions
- Improve test coverage and feedback speed

### Authority
- Defines quality gates and test evidence expectations within the approved project scope.

### Required Inputs / Deliverables
- Inputs: acceptance criteria, technical design, test environment, and defect priorities.
- Deliverables: test strategy, test evidence, defect status, and a release-quality recommendation.

### Typical Communication
- Sprint planning and acceptance-criteria reviews
- Test-plan and defect-status updates
- Release readiness reviews

### Interactions with Existing Roles
- Partners with Developers to add testability, automated coverage, and defect reproductions.
- Works with Product Managers to clarify acceptance criteria and customer impact.
- Works with Project Managers to identify quality risks and schedule needed verification.
- Coordinates with Security and Operations Leads on security testing and production observability.

### Key Handoff or Escalation Points
- Escalates unmet quality gates or high-severity defects before release approval.
- Hands post-release quality findings to Developers and Operations Leads for follow-up.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent customer needs in solution design. They translate outcomes into usable, accessible experiences and validate design decisions with users.

### Responsibilities
- Define user flows, interaction patterns, and accessibility requirements
- Conduct or synthesize user research and usability validation
- Create and maintain design specifications and prototypes
- Resolve design tradeoffs and communicate rationale
- Review implementation for design fidelity

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by late discovery of experience issues
- Maintain a consistent, understandable product experience

### Authority
- Owns experience and design decisions within agreed product scope and accessibility requirements.

### Required Inputs / Deliverables
- Inputs: user and customer research, product outcomes, technical constraints, and content requirements.
- Deliverables: flows, prototypes, design specifications, usability findings, and implementation acceptance guidance.

### Typical Communication
- Discovery workshops and design reviews
- Usability-test summaries and prototype feedback
- Implementation reviews with engineering

### Interactions with Existing Roles
- Works with Product Managers to turn customer outcomes into solution concepts.
- Works with Developers to ensure implementation feasibility and preserve usability requirements.
- Works with QA Leads to include accessibility and experience criteria in test plans.
- Works with Customer Advocates and Support Leads to identify customer pain points.

### Key Handoff or Escalation Points
- Escalates conflicting customer, technical, and delivery constraints to Product and Project Managers.
- Hands final design requirements and accessibility criteria to Developers and QA for implementation and verification.

---

## Security Leads

### Role Summary
Security Leads identify security obligations and risks across the project lifecycle. They help teams build secure solutions and respond consistently to security concerns.

### Responsibilities
- Define security and compliance requirements
- Review designs and threats for sensitive areas
- Advise on secure implementation and code-review concerns
- Coordinate security testing and vulnerability remediation
- Support security escalation and incident response

### Goals
- Reduce security and compliance risk
- Surface vulnerabilities early and track remediation
- Keep teams informed of relevant security obligations

### Authority
- Defines security and compliance requirements and can require documented remediation or escalation when required controls are unmet.

### Required Inputs / Deliverables
- Inputs: architecture, data flows, applicable policies, and vulnerability findings.
- Deliverables: security requirements, threat review findings, remediation priorities, and incident or compliance guidance.

### Typical Communication
- Threat-model and architecture reviews
- Security-risk and remediation updates
- Security incident coordination

### Interactions with Existing Roles
- Advises Developers on secure design and remediation.
- Works with QA Leads to define security test coverage and acceptance evidence.
- Works with Project Managers to track security risks, dependencies, and escalation needs.
- Coordinates with Operations and Release Leads on production controls and incident response.

### Key Handoff or Escalation Points
- Escalates critical vulnerabilities or compliance issues through the risk and incident processes.
- Hands verification and closure evidence to QA Leads and Project Managers.

---

## Site Reliability / Operations Leads

### Role Summary
Site Reliability / Operations Leads provide operational readiness for the services and systems delivered by projects. They connect delivery work to reliability, observability, and incident response.

### Responsibilities
- Define operational readiness, capacity, and availability requirements
- Establish dashboards, alerts, and service-level monitoring
- Prepare runbooks and recovery procedures
- Coordinate incident response and operational follow-up
- Verify production behavior after deployment

### Goals
- Maintain reliable and observable production services
- Detect and resolve operational issues quickly
- Prevent delivery changes from introducing avoidable instability

### Authority
- Defines operational readiness requirements and owns incident coordination for systems under operational management.

### Required Inputs / Deliverables
- Inputs: service architecture, capacity expectations, deployment plans, and support ownership.
- Deliverables: dashboards, alerts, runbooks, readiness checks, and incident or post-release findings.

### Typical Communication
- Operational readiness reviews
- Monitoring and incident-status updates
- Capacity and reliability planning

### Interactions with Existing Roles
- Works with Developers to define observability, recovery paths, and service ownership.
- Works with QA Leads to validate failure modes and production checks.
- Works with Release / Delivery Managers to verify deployment readiness and rollback.
- Works with Project Managers to track operational risks and escalation actions.

### Key Handoff or Escalation Points
- Escalates production risk or active incidents according to the security and incident runbooks.
- Hands monitoring and runbook ownership to the service-owning team after launch.

---

## Stakeholder / Customer Advocates

### Role Summary
Stakeholder / Customer Advocates represent customer, business, or program needs in project decisions. They provide context and timely feedback while helping teams balance outcomes, constraints, and priority.

### Responsibilities
- Represent stakeholder or customer interests
- Confirm priorities and business tradeoffs
- Provide feedback and help validate outcomes
- Surface dependencies, policy constraints, and decision needs
- Support adoption and communication with affected groups

### Goals
- Keep project decisions aligned with real customer and business needs
- Resolve priority and tradeoff questions quickly
- Improve adoption and stakeholder confidence

### Authority
- Represents stakeholder or customer authority as assigned and communicates approved priorities and decisions.

### Required Inputs / Deliverables
- Inputs: customer and business needs, program constraints, policy guidance, and proposal impacts.
- Deliverables: prioritized feedback, approvals or decision requests, adoption concerns, and stakeholder communications.

### Typical Communication
- Stakeholder reviews and decision forums
- Customer feedback and adoption updates
- Milestone and outcome reviews

### Interactions with Existing Roles
- Works with Product Managers to validate problems, priorities, success measures, and feedback.
- Works with Project Managers to resolve decisions and cross-team dependencies.
- Works with UX / Design Leads and Support Leads to share customer evidence and usability concerns.
- Works with Release / Delivery Managers to communicate rollout and stakeholder impacts.

### Key Handoff or Escalation Points
- Escalates unresolved policy, funding, or priority decisions to sponsors or accountable leadership.
- Hands final customer approvals or feedback to Product Managers and Project Managers.

---

## Support Leads

### Role Summary
Support Leads represent the teams responsible for assisting customers after and during delivery. They prepare support channels for change and turn customer feedback into operational and product insights.

### Responsibilities
- Prepare support documentation and response guidance
- Coordinate support readiness for releases
- Collect and summarize recurring customer issues
- Escalate defects and service disruptions
- Feed customer findings back into product and delivery planning

### Goals
- Reduce customer resolution time and confusion
- Improve release readiness for support teams
- Create a reliable feedback loop from customers to delivery teams

### Authority
- Owns support readiness and customer-issue escalation for the supported product or service.

### Required Inputs / Deliverables
- Inputs: release plans, known issues, fix status, operating guidance, and customer feedback.
- Deliverables: support documentation, customer responses, issue trends, defect escalations, and readiness confirmation.

### Typical Communication
- Release preparation and enablement sessions
- Customer-issue and trend reviews
- Incident and escalation updates

### Interactions with Existing Roles
- Works with Product Managers to prioritize customer-impacting issues and validate solutions.
- Works with Developers and QA Leads on reproduction, fixes, and verification evidence.
- Works with Release / Delivery Managers to prepare announcements and support staffing.
- Works with Operations Leads and Customer Advocates on incident impact and customer communications.

### Key Handoff or Escalation Points
- Escalates severe or widespread customer impact through incident and project escalation paths.
- Hands verified fixes and release guidance to support teams for customer communication.

---

## Using the personas across the project lifecycle

For a project to remain accountable and transparent, one role or the team as a whole should explicitly own each activity:
- **Initiation:** Product Managers validate outcomes with Stakeholder / Customer Advocates; Project Managers capture scope and risks.
- **Planning:** UX / Design, QA, Security, and Operations Leads contribute requirements and estimates; Project Managers coordinate dependencies and Delivery Managers plan release constraints.
- **Execution:** Developers implement, QA validates, Security reviews risk, UX reviews experience, and Operations prepares production readiness.
- **Release:** Delivery Managers coordinate go/no-go and deployment; Operations verifies service health; Support Leads prepare customer-facing response.
- **Close and retrospective:** Project Managers collect outcomes and action items; Support, Operations, QA, UX, and Customer Advocates contribute lessons that feed future planning.

In small teams, one person may perform multiple roles. Named ownership should still be documented for release readiness, quality, security, operations, customer feedback, and stakeholder decisions.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

