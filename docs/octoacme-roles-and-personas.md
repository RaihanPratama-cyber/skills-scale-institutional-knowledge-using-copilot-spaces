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

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

## Additional Personas and Roles

These roles may be assigned to dedicated people or combined with existing responsibilities, depending on project size and context. Even when responsibilities are combined, make ownership and handoffs explicit.

### Release Manager

#### Responsibilities
- Coordinate release readiness, deployment timing, and release communications.
- Confirm acceptance criteria, CI checks, security reviews, smoke tests, and rollback plans are accounted for before release.
- Track release dependencies, decisions, and post-deployment verification.

#### Interactions with Existing Roles
- Partners with the Project Manager to align the release schedule, milestones, risks, and stakeholder updates.
- Coordinates with the Product Manager on scope and release notes, and with Developers and QA/Testing on readiness checks and validation.
- Works with Stakeholders and support-facing roles to communicate changes and known issues; relies on the appropriate technical and security owners for release approval within their areas.

### Accessibility Advocate

#### Responsibilities
- Promote accessible design and implementation throughout discovery, planning, development, and testing.
- Help define accessibility acceptance criteria and identify relevant standards and assistive-technology checks.
- Review user journeys and feature changes for barriers, and track remediation needs.

#### Interactions with Existing Roles
- Collaborates with the Product Manager to include accessibility in product requirements and prioritization.
- Works with Developers and QA/Testing to make accessibility testable and to validate fixes.
- Coordinates with the Project Manager to track accessibility risks and dependencies, and shares user-impact findings with Stakeholders and design partners when available.

### Data Steward

#### Responsibilities
- Clarify data definitions, ownership, quality expectations, and appropriate handling for project data.
- Identify data governance, retention, access, and privacy considerations and document relevant decisions.
- Coordinate checks for data quality and responsible use throughout the data lifecycle.

#### Interactions with Existing Roles
- Aligns with the Product Manager on metrics, definitions, and intended use of data.
- Partners with Developers and QA/Testing on data flows, validation, and test coverage; consults Security/Privacy owners where sensitive data or controls are involved.
- Works with the Project Manager to track governance risks and decisions and communicates data implications to Stakeholders.

### Customer Success Liaison

#### Responsibilities
- Bring customer onboarding, adoption, support, and recurring feedback into project planning.
- Identify customer impact, readiness needs, and likely support questions for proposed changes.
- Coordinate customer-facing enablement inputs and relay post-release feedback to the team.

#### Interactions with Existing Roles
- Partners with the Product Manager to connect customer needs and feedback to outcomes and backlog priorities.
- Coordinates with the Project Manager on customer-impact milestones and communications.
- Works with Developers and QA/Testing to clarify customer workflows and acceptance scenarios, and with Stakeholders to prepare support and adoption plans.

### Security Champion

#### Responsibilities
- Promote secure development practices within the delivery team and surface security concerns early.
- Help identify threats and security requirements, and coordinate appropriate reviews and remediation tracking.
- Ensure security considerations are represented in design discussions, acceptance criteria, and release readiness; escalate issues to the designated security authority when needed.

#### Interactions with Existing Roles
- Collaborates with Developers and technical leads on secure design, implementation, and code review practices.
- Works with QA/Testing on security validation and with the Project Manager to record risks, owners, and escalation paths.
- Aligns with the Product Manager on security-related scope and trade-offs, while involving the Security/Privacy Lead or security on-call for specialist guidance and decisions beyond the champion's authority.

### Documentation Owner

#### Responsibilities
- Identify and maintain project documentation needed by delivery teams, operators, users, and stakeholders.
- Keep documentation accurate, discoverable, and updated as decisions, interfaces, and workflows change.
- Coordinate reviews and flag missing or outdated documentation before release and during handoff.

#### Interactions with Existing Roles
- Partners with the Project Manager to track documentation deliverables and decision records.
- Works with the Product Manager on product requirements and user-facing explanations, and with Developers and QA/Testing on technical, setup, and test documentation.
- Coordinates with the Release Manager and Stakeholders to ensure release notes and operational or customer guidance are ready and consistent.

### Change Manager

#### Responsibilities
- Assess and coordinate the people, process, and operational impacts of significant project changes.
- Plan change readiness activities, communication, training, and adoption support as appropriate.
- Track change impacts, feedback, and readiness risks, and help teams adjust plans when adoption needs are unmet.

#### Interactions with Existing Roles
- Works with the Project Manager to integrate change activities, dependencies, and readiness checks into the plan.
- Aligns with the Product Manager on intended outcomes and affected user groups, and with Stakeholders and the Customer Success Liaison on communications and adoption support.
- Coordinates with Developers, QA/Testing, and the Release Manager to align training and transition materials with actual product behavior and deployment timing.

---
