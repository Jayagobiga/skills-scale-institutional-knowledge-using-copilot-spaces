# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. These are accountabilities, not mandatory separate positions: smaller teams may combine roles, provided ownership and decision boundaries remain clear. Project-specific governance determines final approval authority.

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
The Scrum Master or Delivery Facilitator helps the team use its agreed delivery practices effectively, improves collaboration and flow, and does not replace the Project Manager or direct the team's technical work.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Surface and help remove impediments, escalating issues outside the team's control
- Make workflow health, capacity constraints, and process improvements visible
- Protect focus and encourage continuous improvement without taking ownership away from the team

### Goals
- Help the team deliver predictably and sustainably
- Reduce avoidable delays and improve shared ownership
- Ensure ceremonies produce clear decisions and follow-up actions

### Decision Authority
- Choose facilitation techniques and propose workflow improvements with team agreement
- Does not set product priority, commit other teams' capacity, or approve scope and schedule changes

### Typical Communication and Artifacts
- Facilitated team ceremonies, impediment log, working agreements, and retrospective actions
- Coordinates delivery risks and schedule impacts with the Project Manager

### Collaboration and Escalation
- Works with Developers to expose blockers and improve flow, and with the Product Manager to keep refinement and planning focused on prioritized work
- Coordinates timing, dependencies, and stakeholder escalation with the Project Manager; collaborates with QA/Testing on integrating quality activities into the team's workflow
- Escalates unresolved or cross-team impediments through the Project Manager and agreed leadership path; records an owner and next step for each action

---

## Business Analyst / Requirements Lead

### Role Summary
The Business Analyst or Requirements Lead turns business and stakeholder needs into clear, traceable requirements that the delivery team can validate and implement.

### Responsibilities
- Elicit needs, constraints, and business rules from stakeholders
- Document requirements, workflows, assumptions, and acceptance criteria
- Identify gaps, conflicts, and requirement-level dependencies
- Keep requirements aligned with approved outcomes as details change

### Goals
- Ensure the team understands the problem and what successful delivery means
- Reduce rework caused by ambiguity or missed requirements
- Maintain traceability from stakeholder need through acceptance

### Decision Authority
- Owns the clarity and traceability of requirements, not product priority or business scope
- Seeks Product Manager or stakeholder decisions when requirements conflict or change approved outcomes

### Typical Communication and Artifacts
- Requirements notes, process maps, decision records, and acceptance criteria
- Runs discovery and clarification sessions with stakeholders and delivery teams

### Collaboration and Escalation
- Partners with the Product Manager to align requirements with product goals and backlog priority, and with Developers to assess feasibility and resolve implementation questions
- Works with QA/Testing to make acceptance criteria verifiable; keeps the Project Manager informed of scope, dependency, and schedule impacts
- Escalates unresolved business-rule or scope decisions to the Product Manager and relevant stakeholders, documenting the decision and its owner

---

## DevOps / Platform Engineer

### Role Summary
DevOps or Platform Engineers provide and operate the platforms, environments, and automation that enable teams to build, test, deploy, and run services reliably.

### Responsibilities
- Maintain deployment pipelines, environments, infrastructure automation, and platform tooling
- Advise on reliability, observability, capacity, and operational readiness
- Support secure configuration and repeatable deployment practices
- Identify platform constraints and operational risks early

### Goals
- Make delivery repeatable, observable, and reliable
- Reduce deployment friction while protecting service stability
- Enable teams to operate services safely after release

### Decision Authority
- Owns technical decisions for assigned platforms and operational controls within delegated boundaries
- Raises risks and recommends mitigations; production changes follow the team's release approvals and change controls

### Typical Communication and Artifacts
- Pipeline and environment documentation, infrastructure changes, runbooks, monitoring, and readiness checks
- Coordinates environment and deployment dependencies with delivery and operations teams

### Collaboration and Escalation
- Works with Developers to design build and deployment workflows and with QA/Testing to provide suitable test environments and reliable test execution
- Coordinates release readiness, deployment windows, and schedule impacts with the Project Manager and Release Manager; partners with the Security Lead on secure platform configuration
- Escalates platform incidents, capacity concerns, and unresolved operational risks through the service's on-call and incident paths, notifying the Project Manager when milestones or stakeholders are affected

---

## Security Lead / Security Engineer

### Role Summary
The Security Lead or Security Engineer helps teams identify and manage security risks, define appropriate controls, and incorporate security into delivery and operations.

### Responsibilities
- Advise on security requirements, threat modeling, and risk assessment
- Help teams interpret security policies and select proportionate mitigations
- Review security findings and coordinate remediation priorities with accountable owners
- Support security scanning, incident readiness, and required evidence or compliance activities

### Goals
- Reduce security risk without obscuring delivery trade-offs
- Make security expectations clear and actionable throughout the lifecycle
- Ensure findings and exceptions have explicit owners and follow-up

### Decision Authority
- Provides security guidance and may exercise defined security approval or stop-ship authority under organizational policy
- Does not independently change product scope or accept business risk; exceptions and residual risks go to the designated risk owner

### Typical Communication and Artifacts
- Security requirements, threat and risk reviews, scan findings, remediation tracking, and incident guidance
- Communicates material risks promptly to the responsible technical and project leads

### Collaboration and Escalation
- Partners with Developers and DevOps / Platform Engineers to design controls and remediate vulnerabilities; works with QA/Testing to include relevant security checks
- Coordinates security risks, dependencies, and milestone impacts with the Project Manager and Release Manager; advises the Product Manager and stakeholders on customer or business implications
- Escalates critical findings and incidents through the security incident process and Security on-call; records decisions, accountable risk owners, and mitigations

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness and execution across teams. The role makes release status, dependencies, and rollback plans explicit; it does not replace the technical owners or designated approvers.

### Responsibilities
- Coordinate release scope, readiness reviews, approvals, and deployment sequencing
- Confirm acceptance, test evidence, security checks, operational readiness, and release communications are accounted for
- Track cross-team dependencies, release risks, and go/no-go decisions
- Ensure rollback or mitigation plans and post-release verification are prepared

### Goals
- Deliver coordinated releases with clear ownership and minimal avoidable risk
- Provide stakeholders with accurate release status and expectations
- Make release decisions and follow-up actions traceable

### Decision Authority
- Coordinates readiness and may recommend delaying a release when required evidence or controls are missing
- Go/no-go approval remains with the authority defined by the project's release policy; technical rollback decisions are made with the responsible service owners

### Typical Communication and Artifacts
- Release plan, readiness checklist, change and dependency log, release notes, and rollback plan
- Coordinates release reviews and deployment communications with delivery and support teams

### Collaboration and Escalation
- Works with Developers and QA/Testing to confirm scope, acceptance, and test evidence; partners with DevOps / Platform Engineers on deployment sequencing and verification
- Coordinates timelines and cross-team dependencies with the Project Manager, security readiness with the Security Lead, and support readiness with the Support / Operations Lead
- Escalates missing approvals, unresolved risks, or release conflicts to the designated decision-maker and Project Manager; documents the outcome and owners

---

## Support / Operations Lead

### Role Summary
The Support / Operations Lead represents the teams responsible for service operation and customer support before and after release, and brings operational feedback into future planning.

### Responsibilities
- Identify support, serviceability, monitoring, capacity, and operational requirements
- Prepare support teams with release notes, known issues, runbooks, and escalation contacts
- Coordinate triage and communication for production issues within the incident process
- Share recurring issues and customer feedback to inform reliability improvements and backlog work

### Goals
- Maintain service continuity and effective customer support
- Ensure teams can detect, understand, and respond to operational issues
- Close the feedback loop between production experience and product decisions

### Decision Authority
- Owns operational procedures and support readiness within the team's remit
- Recommends release or service mitigations based on operational risk; production go/no-go and business-priority decisions follow designated governance

### Typical Communication and Artifacts
- Runbooks, support readiness checklists, known-issue notes, incident updates, and operational feedback
- Coordinates handoffs with support, engineering, and release channels

### Collaboration and Escalation
- Works with Developers and DevOps / Platform Engineers on observability, runbooks, and production triage, and with QA/Testing on operational scenarios
- Partners with the Release Manager on support readiness and the Project Manager on incident or readiness impacts; shares user-impact and recurring-issue evidence with the Product Manager and stakeholders
- Uses the incident and on-call paths for urgent service issues, keeping accountable service owners and the Project Manager informed and tracking follow-up actions

---

## Customer Representative / User Advocate

### Role Summary
The Customer Representative or User Advocate brings customer context into discovery, prioritization, and validation, representing user needs without assuming that one person's experience speaks for every customer.

### Responsibilities
- Share customer goals, workflows, pain points, and relevant feedback
- Help the team validate assumptions, usability, and proposed outcomes
- Participate in reviews or acceptance activities when appropriate
- Surface accessibility, adoption, and customer-impact considerations

### Goals
- Keep delivery focused on real user needs and measurable value
- Help identify usability or expectation gaps before release
- Ensure customer feedback is understood in context and reaches decision-makers

### Decision Authority
- Provides evidence and feedback, but does not unilaterally set product priority, approve scope, or accept delivery on behalf of all customers
- Product acceptance and prioritization remain with the Product Manager and designated business stakeholders

### Typical Communication and Artifacts
- Customer interview and feedback summaries, journey or workflow notes, usability observations, and review feedback
- Shares findings with the Product Manager and delivery team, protecting confidential customer information

### Collaboration and Escalation
- Partners with the Product Manager to connect feedback to product goals and backlog decisions, and with stakeholders to validate business context
- Works with Developers and QA/Testing to review workflows, usability, and acceptance against customer needs; coordinates participation through the Project Manager to fit delivery plans
- Escalates urgent customer-impacting risks to the Product Manager and Project Manager, who route them through the appropriate support or incident process

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Adapt role assignments to the project's size and governance; make ownership, decision authority, handoffs, and escalation paths explicit even when one person covers multiple roles.
