# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

Personas may be combined or assigned to the same person on smaller projects. Larger or higher-risk projects may assign the responsibilities across dedicated roles. Named personas clarify accountability; they do not require a separate person for every role.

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

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or delivery facilitators improve team flow by facilitating delivery ceremonies, removing impediments, and promoting continuous improvement.

### Responsibilities
- Facilitate sprint planning, standups, retrospectives, and other agreed ceremonies
- Identify and help remove delivery blockers
- Coach the team on working agreements and sustainable delivery practices
- Track team process measures and drive practical improvements
- Escalate persistent organizational impediments to the Project Manager

### Goals
- Improve predictability and reduce avoidable delivery delays
- Increase team effectiveness and psychological safety
- Establish a continuous improvement rhythm

### Typical Communication
- Regular delivery-team ceremonies
- Facilitated problem-solving sessions and retrospectives
- Impediment updates to the Project Manager

### Interactions with Existing Roles
- Works with the Project Manager on plans, risks, dependencies, and escalations while avoiding duplicated delivery coordination.
- Helps Developers surface blockers and improve team practices.
- Coordinates with Product Managers on backlog readiness, priorities, and realistic delivery expectations.

---

## UX / Product Designer

### Role Summary
UX and product designers turn customer and business needs into clear, usable, accessible experiences. They validate proposed solutions with users and evidence.

### Responsibilities
- Lead or participate in user research and usability validation
- Create information architecture, interaction flows, and interface designs
- Define accessibility and usability expectations
- Review implementations against approved designs
- Communicate design decisions, rationale, and trade-offs

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or unvalidated experience requirements
- Create consistent experiences across features

### Typical Communication
- Design reviews and working sessions
- Research findings and design specifications
- Prototype and usability-test feedback

### Interactions with Existing Roles
- Partners with Product Managers to understand customer problems and translate outcomes into experience designs.
- Collaborates with Developers on feasibility, implementation details, and design-system use.
- Works with the QA/Test Lead on usability acceptance criteria and defect verification.

---

## QA / Test Lead

### Role Summary
QA and test leads define and coordinate verification activities that provide confidence in quality, reliability, and release readiness.

### Responsibilities
- Define test strategy, coverage, quality gates, and traceability
- Coordinate exploratory, regression, automation, and acceptance testing
- Review defects and identify quality risks
- Maintain test environments and test data needs with delivery partners
- Recommend release or remediation actions based on evidence

### Goals
- Prevent defects and release failures
- Provide timely, evidence-based quality feedback
- Build repeatable, maintainable quality practices

### Typical Communication
- Test planning and quality-risk reviews
- Defect triage and release-readiness reports
- Acceptance-criteria discussions and test evidence

### Interactions with Existing Roles
- Works with Developers on testability, automation, defect reproduction, and fixes.
- Clarifies acceptance criteria with Product Managers and verifies that delivered behavior supports intended outcomes.
- Alerts the Project Manager to quality risks, testing dependencies, and schedule impacts.
- Coordinates release gates with the Release / DevOps Lead.

---

## Release / DevOps Lead

### Role Summary
Release and DevOps leads plan and automate deployment, operating readiness, rollback, and recovery procedures.

### Responsibilities
- Maintain build, deployment, and environment automation
- Plan release windows, approvals, and rollback procedures
- Monitor release readiness and operational dependencies
- Coordinate handoffs to operations and support
- Improve deployment reliability and recovery time

### Goals
- Deliver safe, repeatable releases
- Minimize release and operational downtime
- Make deployment and rollback processes observable

### Typical Communication
- Release plans and change records
- Deployment checklists and readiness reviews
- Incident, rollback, and operational handoff updates

### Interactions with Existing Roles
- Coordinates build and deployment needs with Developers.
- Applies quality gates defined by the QA / Test Lead before and after release.
- Shares schedules, dependencies, and operational risks with the Project Manager.
- Works with Operations or Support liaisons to prepare runbooks, monitoring, and on-call handoffs.

---

## Business Analyst

### Role Summary
Business analysts clarify requirements, process impacts, stakeholder needs, and options so delivery teams can make and implement informed decisions.

### Responsibilities
- Elicit and document business and user needs
- Analyze workflows, options, constraints, and dependencies
- Maintain requirement definitions and traceability
- Resolve ambiguity and support decision-making
- Validate that implemented behavior matches approved requirements

### Goals
- Reduce ambiguity and requirement churn
- Align solution options with business processes and stakeholder needs
- Ensure decisions and assumptions are visible

### Typical Communication
- Requirement and process workshops
- Decision logs and analysis summaries
- Stakeholder reviews and clarification records

### Interactions with Existing Roles
- Partners with Product Managers on problem statements, priorities, and requirement validation.
- Translates stakeholder input into actionable detail for Developers and QA.
- Keeps the Project Manager informed of requirement changes, approval needs, and cross-team dependencies.

---

## Security / Compliance Lead

### Role Summary
Security and compliance leads define protection and regulatory obligations, guide risk decisions, and verify that required controls are implemented.

### Responsibilities
- Define security and compliance requirements and controls
- Review designs, changes, and dependencies for relevant risk
- Coordinate threat modeling and compliance evidence
- Track findings, exceptions, approvals, and remediation
- Advise on incident and disclosure obligations

### Goals
- Reduce security and compliance exposure
- Make required controls explicit and testable
- Resolve risks through documented, timely decisions

### Typical Communication
- Security and privacy reviews
- Risk and exception records
- Control evidence and remediation reports

### Interactions with Existing Roles
- Works with Developers on secure design, implementation, and remediation.
- Coordinates control validation and test coverage with the QA / Test Lead.
- Raises approval gates, residual risks, and schedule implications with the Project Manager.
- Partners with Product Managers and stakeholders on regulatory constraints and customer commitments.

---

## Data / Analytics Lead

### Role Summary
Data and analytics leads define measurement plans, ensure trustworthy telemetry, and assess whether delivered solutions achieve intended outcomes.

### Responsibilities
- Define success metrics, baselines, and evaluation methods
- Specify instrumentation and data-quality requirements
- Design experiments or analyses for uncertain outcomes
- Report findings, limitations, and recommended actions
- Protect personal and sensitive data through appropriate measurement practices

### Goals
- Enable data-informed prioritization and delivery decisions
- Ensure outcomes can be measured consistently
- Distinguish confirmed impact from assumptions or noise

### Typical Communication
- Measurement plans and dashboards
- Experiment and analysis reviews
- Outcome reports and recommendations

### Interactions with Existing Roles
- Collaborates with Product Managers on success metrics, hypotheses, and validation.
- Works with Developers to instrument features and maintain reliable data flows.
- Coordinates with QA on data and telemetry validation.
- Provides the Project Manager and stakeholders with evidence for decisions and outcome reviews.

---

## Customer Support / Operations Liaison

### Role Summary
Customer support and operations liaisons represent customer experience and operational realities throughout planning, rollout, and ongoing support.

### Responsibilities
- Surface recurring issues, feedback, and operational constraints
- Triage customer-impact concerns and contribute to incident communication
- Prepare support teams and operational documentation for changes
- Validate readiness for rollout and post-release support
- Coordinate feedback from customer-facing teams into improvement work

### Goals
- Reduce avoidable customer friction and support burden
- Improve readiness for launches and operational changes
- Maintain clear, timely communication during incidents and rollouts

### Typical Communication
- Customer-impact and support-readiness reviews
- Incident and rollout updates
- Feedback summaries and recurring-issue reports

### Interactions with Existing Roles
- Shares customer needs and recurring issues with Product Managers.
- Communicates rollout needs, milestones, and stakeholder impacts to the Project Manager.
- Works with Developers on reproduction, fixes, and operational diagnostics.
- Coordinates launch, monitoring, rollback, and support handoffs with the Release / DevOps Lead.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

