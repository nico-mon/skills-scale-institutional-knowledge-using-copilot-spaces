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

## Release Managers / Deployment Owners

### Role Summary
Release Managers / Deployment Owners coordinate release readiness, deployment execution, rollback decisions, and post-release verification. They provide a clear owner for the transition from completed work to a production-ready release.

### Responsibilities
- Define and track release readiness criteria and the release calendar
- Coordinate staging deployment, smoke tests, production deployment, and rollback plans
- Communicate release timing and status to stakeholders and support teams
- Verify post-deployment health and coordinate follow-up actions
- Record release decisions and known issues

### Goals
- Deliver releases predictably and with minimal customer disruption
- Ensure rollback or mitigation plans are available before deployment
- Make release status and ownership visible

### Typical Communication
- Release planning and go/no-go reviews
- Deployment windows and status updates
- Release notes and post-release verification summaries

### Interactions with Existing Roles
- Partner with Project Managers on timelines, dependencies, and stakeholder communications.
- Coordinate with Developers on implementation readiness, feature flags, and rollback steps.
- Work with QA/Testing and QA Leads on release-quality evidence and smoke-test results.
- Align with Support/Operations Leads on launch support, monitoring, and incident handling.

---

## QA Leads

### Role Summary
QA Leads define the test strategy and quality gates used to determine whether work meets acceptance criteria. They help teams identify quality risks early and make defect resolution and release decisions transparent.

### Responsibilities
- Define unit, integration, end-to-end, and smoke-test approaches
- Clarify acceptance criteria and maintain traceability to test coverage
- Coordinate test planning, defect triage, and quality sign-off
- Identify quality risks and escalate unresolved release blockers
- Promote testability and consistent quality practices

### Goals
- Prevent defects from reaching production
- Provide timely, evidence-based release readiness assessments
- Improve test coverage and feedback cycles

### Typical Communication
- Test-plan reviews and quality-risk updates
- Defect triage and acceptance discussions
- Release go/no-go evidence

### Interactions with Existing Roles
- Collaborate with Product Managers to clarify acceptance criteria and product-quality expectations.
- Work with Developers on testability, test automation, and defect resolution.
- Support Project Managers by identifying quality dependencies and blockers.
- Coordinate with Release Managers on smoke tests and release gates.
- Provide usability and operational acceptance input to UX/Design and Support/Operations Leads.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent customer needs and user experience across discovery, delivery, and validation. They translate research and design goals into usable interactions and clear acceptance expectations.

### Responsibilities
- Conduct or synthesize user research and usability testing
- Define interaction flows, usability standards, and design specifications
- Review implementations for design and accessibility quality
- Prioritize design risks and unresolved experience gaps
- Incorporate stakeholder and customer feedback into design decisions

### Goals
- Improve usability, accessibility, and customer satisfaction
- Keep product decisions grounded in customer evidence
- Ensure the delivered experience matches the approved design

### Typical Communication
- Design reviews and usability-readiness sessions
- Design specifications and research findings
- Customer-feedback and accessibility reviews

### Interactions with Existing Roles
- Partner with Product Managers on customer needs, scope, and prioritized outcomes.
- Work with Developers to define feasible designs and resolve implementation questions.
- Collaborate with QA Leads and QA/Testing on usability and accessibility acceptance.
- Include stakeholders and Project Managers in major trade-off decisions and design reviews.

---

## Security Leads

### Role Summary
Security Leads ensure security requirements and risk management are considered throughout project delivery. They provide expertise on threats, secure implementation, verification, and incident escalation.

### Responsibilities
- Identify security requirements, threats, and controls
- Review architecture and implementation for security risks
- Coordinate security testing and remediation
- Define security evidence needed for release approval
- Guide incident escalation and coordinate security response

### Goals
- Reduce exploitable vulnerabilities and security-related delivery delays
- Make security risks and mitigations visible to decision-makers
- Ensure security checks are integrated into delivery rather than deferred

### Typical Communication
- Threat-model and security-review sessions
- Vulnerability triage and remediation plans
- Security release checks and incident updates

### Interactions with Existing Roles
- Advise Product and Project Managers on risk trade-offs and delivery impacts.
- Work with Developers on mitigations, secure implementation, and remediation.
- Coordinate security testing and evidence with QA Leads and QA/Testing.
- Provide pre-release checks to Release Managers and incident escalation support to Support/Operations Leads.
- Communicate material security decisions to stakeholders as appropriate.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent operational readiness, supportability, monitoring, and incident response. They ensure the team can operate and support the delivered solution after release.

### Responsibilities
- Define operational readiness, monitoring, logging, and support requirements
- Prepare support documentation, escalation paths, and runbooks
- Coordinate incident response and customer-impact communications
- Identify operational risks and unresolved service dependencies
- Validate that operational and support processes are usable

### Goals
- Improve service reliability and support response
- Reduce operational surprises after deployment
- Create clear handoffs from delivery teams to support and operations

### Typical Communication
- Operational-readiness and launch-support reviews
- Incident summaries and escalation updates
- Monitoring dashboards and support-feedback reports

### Interactions with Existing Roles
- Work with Developers on observability, diagnostics, deployment dependencies, and fixes.
- Coordinate operational acceptance and failure scenarios with QA Leads and QA/Testing.
- Partner with Release Managers on launch readiness, communications, rollback, and post-release monitoring.
- Keep Project Managers aware of operational blockers and customer-impact risks.
- Relay customer feedback to Product Managers and stakeholders.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads establish how success is measured, implemented, analyzed, and reported. They help teams turn project goals into reliable metrics and evidence-based decisions.

### Responsibilities
- Define success metrics, instrumentation, and reporting requirements
- Specify KPI definitions, baselines, and target interpretations
- Validate event tracking and data quality
- Analyze experiments, adoption, and customer outcomes
- Communicate evidence that supports roadmap and delivery decisions

### Goals
- Ensure project outcomes can be measured and evaluated
- Improve decision quality through reliable, timely data
- Detect implementation or metric issues early

### Typical Communication
- Metrics and instrumentation reviews
- Experiment and KPI reports
- Outcome reviews and stakeholder updates

### Interactions with Existing Roles
- Partner with Product Managers to define success measures and interpret customer outcomes.
- Work with Developers to implement tracking and reporting correctly.
- Coordinate data-quality and analytics test cases with QA Leads and QA/Testing.
- Provide evidence and progress updates to Project Managers and stakeholders.
- Surface operational or customer-impact patterns to Support/Operations Leads.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

