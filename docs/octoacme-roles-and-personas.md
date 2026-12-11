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

## QA/Test Engineers

### Role Summary
QA/Test Engineers define and execute quality strategies that ensure delivered work meets acceptance criteria and production reliability expectations.

### Responsibilities
- Define test approaches for features, integrations, and regression coverage
- Partner with Developers to improve testability and prevent defect recurrence
- Validate acceptance criteria and track quality risks before release
- Provide release confidence signals based on test outcomes
- Support triage, reproduction, and prioritization of defects

### Goals
- Increase release confidence and product stability
- Detect quality issues earlier in the delivery lifecycle
- Improve consistency of functional and non-functional validation

### Typical Communication
- Test plans and test result summaries
- Defect reports with reproducible steps and impact notes
- Quality-gate updates during sprint and release checkpoints

### Interactions with Existing Roles
- **Developers:** co-design test scenarios, strengthen automated coverage, and verify fixes.
- **Product Managers:** confirm acceptance criteria are testable and validated.
- **Project Managers:** align on quality gates, defect risk, and release readiness decisions.

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads/Engineering Leads guide implementation direction to keep delivery aligned with architecture, maintainability, and technical risk constraints.

### Responsibilities
- Set technical direction and implementation standards
- Break down complex work into delivery-safe increments
- Review designs and code for architectural consistency
- Identify and mitigate technical risks early
- Mentor Developers and support engineering decision-making

### Goals
- Improve long-term maintainability and system reliability
- Reduce avoidable rework from design and implementation drift
- Balance speed of delivery with technical quality

### Typical Communication
- Architecture notes and implementation guidance
- Design review feedback and technical decision rationale
- Technical risk and dependency updates in planning forums

### Interactions with Existing Roles
- **Developers:** provide implementation guidance, unblock complex tasks, and coach on quality patterns.
- **Product Managers:** align technical feasibility with product priorities and constraints.
- **Project Managers:** support estimation realism, sequencing, and dependency management.

---

## DevOps / Platform Engineers

### Role Summary
DevOps/Platform Engineers build and maintain the delivery platform that enables reliable CI/CD, consistent environments, and safe deployments.

### Responsibilities
- Maintain CI/CD pipelines and deployment automation
- Ensure environment consistency across development, staging, and production
- Implement observability, alerting, and rollback preparedness
- Improve build and deployment performance and reliability
- Support release execution and operational readiness

### Goals
- Increase deployment reliability and speed
- Reduce operational toil and release risk
- Improve visibility into system health and failures

### Typical Communication
- Pipeline health and deployment status updates
- Environment and infrastructure change notices
- Post-deployment verification and incident-support updates

### Interactions with Existing Roles
- **Developers:** define build/deploy standards and troubleshoot pipeline issues.
- **Product Managers:** provide release feasibility input for timeline planning.
- **Project Managers:** coordinate release checkpoints, operational dependencies, and rollout windows.

---

## Security / Compliance Representatives

### Role Summary
Security/Compliance Representatives integrate security and policy requirements into planning and delivery so teams can ship safely and responsibly.

### Responsibilities
- Identify security and compliance requirements for planned work
- Assess threats and provide risk-based mitigation guidance
- Support secure design and implementation reviews
- Validate required controls before release
- Participate in incident preparedness and response processes

### Goals
- Reduce security and compliance risk exposure
- Shift security decisions earlier in delivery
- Improve consistency of governance outcomes across projects

### Typical Communication
- Security requirement checklists and risk assessments
- Control and compliance readiness updates
- Incident and mitigation status communication when needed

### Interactions with Existing Roles
- **Developers:** guide secure coding and remediation priorities.
- **Product Managers:** align compliance constraints with feature scope and rollout plans.
- **Project Managers:** update risk registers and escalation paths for security-impacting issues.

---

## UX/UI Designers and UX Researchers

### Role Summary
UX/UI Designers and UX Researchers ensure solutions are usable, accessible, and aligned to real user needs throughout planning and execution.

### Responsibilities
- Define user flows, interaction patterns, and interface requirements
- Validate assumptions through user research and usability testing
- Contribute accessibility and content clarity requirements
- Partner on acceptance criteria tied to user outcomes
- Provide design assets and implementation guidance

### Goals
- Improve usability and adoption of delivered features
- Reduce rework caused by unmet user expectations
- Maintain consistent and accessible product experiences

### Typical Communication
- Design specs, prototypes, and usability findings
- UX acceptance criteria and implementation clarifications
- Prioritized UX risks and recommended improvements

### Interactions with Existing Roles
- **Developers:** clarify implementation intent and review UX fidelity.
- **Product Managers:** connect user insights to prioritization and success metrics.
- **Project Managers:** align design milestones with delivery and release timelines.

---

## Data/Analytics Analysts

### Role Summary
Data/Analytics Analysts ensure the team can measure outcomes by defining instrumentation needs and evaluating post-release performance.

### Responsibilities
- Define tracking requirements tied to product success metrics
- Partner on event instrumentation and data quality validation
- Build and interpret dashboards for delivery and outcome signals
- Analyze release impact and recommend follow-up actions
- Support experimentation and hypothesis validation

### Goals
- Improve evidence-based planning and prioritization
- Increase confidence in whether delivered work met objectives
- Reduce blind spots in user behavior and system outcomes

### Typical Communication
- Metric definitions and instrumentation requirements
- Dashboard updates and trend summaries
- Post-release impact analyses and recommendations

### Interactions with Existing Roles
- **Developers:** coordinate instrumentation implementation and data quality checks.
- **Product Managers:** validate success metrics and interpret outcome performance.
- **Project Managers:** provide cadence-ready status insights for stakeholder reporting.

---

## Support / Customer Success Liaisons

### Role Summary
Support/Customer Success Liaisons connect delivery teams with customer-facing signals to improve issue response, adoption, and release readiness.

### Responsibilities
- Capture and communicate customer-impacting issues and trends
- Provide release-readiness input from support operations
- Help document known issues and user-facing mitigations
- Feed recurring pain points into backlog and prioritization discussions
- Validate readiness of support communications and playbooks

### Goals
- Shorten time-to-resolution for customer-reported issues
- Improve alignment between releases and customer enablement
- Increase trust through proactive communication and follow-through

### Typical Communication
- Customer-impact summaries and escalation notes
- Release communication readiness updates
- Known-issue and workaround documentation

### Interactions with Existing Roles
- **Developers:** share reproducible customer issues and validate technical resolutions.
- **Product Managers:** inform prioritization with customer-value and adoption signals.
- **Project Managers:** align stakeholder updates and coordination on escalations.

---

## Release / Change Managers

### Role Summary
Release/Change Managers coordinate release governance and execution to reduce deployment risk and improve cross-team predictability.

### Responsibilities
- Plan and govern release/change schedules and approvals
- Coordinate go/no-go checkpoints and readiness criteria
- Ensure rollback/contingency plans are in place and understood
- Orchestrate release communication across impacted stakeholders
- Lead post-release follow-up for exceptions and improvements

### Goals
- Increase release predictability and control
- Reduce change-related incidents and business disruption
- Improve coordination across delivery, operations, and stakeholders

### Typical Communication
- Release calendars and change control updates
- Readiness and go/no-go decision summaries
- Post-release outcome and action-item reports

### Interactions with Existing Roles
- **Developers:** align cutover needs, deployment sequencing, and rollback readiness.
- **Product Managers:** coordinate release scope and messaging expectations.
- **Project Managers:** synchronize milestones, dependencies, and stakeholder communication.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

