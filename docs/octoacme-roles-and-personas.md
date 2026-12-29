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

## Release Manager / Release Coordinator

### Role Summary
Release Managers coordinate release readiness, deployment, rollback decisions, and release communications. They ensure that a deployment has an accountable owner and that operational checks are complete.

### Responsibilities
- Define release scope, timing, and approval requirements
- Coordinate deployment steps, operational verification, and rollback readiness
- Communicate release status, impacts, and go/no-go decisions
- Track release dependencies and unresolved release risks

### Goals
- Deliver changes safely and predictably
- Minimize deployment-related outages and rework
- Maintain clear release ownership and stakeholder updates

### Typical Communication
- Release readiness checks and go/no-go meetings
- Deployment plans, status updates, and incident notifications
- Post-deployment verification and release retrospectives

### Interactions with Existing Roles
- Partners with **Project Managers** on schedules, dependencies, and stakeholder communications.
- Works with **Developers** on deployment packages, runbooks, fixes, and rollback procedures.
- Aligns with **Product Managers** on launch timing, customer impact, and release messaging.

---

## QA Lead / Test Manager

### Role Summary
QA Leads define and coordinate the quality strategy. They ensure the team agrees on test coverage, entry and exit criteria, and defect resolution expectations.

### Responsibilities
- Define test approaches, quality gates, and validation priorities
- Coordinate testing activities and defect triage
- Monitor test coverage and quality risks
- Recommend release-blocking defects and acceptance exceptions

### Goals
- Prevent defects from reaching customers
- Make quality status visible and evidence-based
- Maintain efficient, repeatable validation practices

### Typical Communication
- Planning reviews and test strategy discussions
- Defect triage and quality dashboards
- Release readiness and retrospective reviews

### Interactions with Existing Roles
- Partners with **Developers** on testability, automated tests, defect reproduction, and fixes.
- Works with **Product Managers** to interpret acceptance criteria and customer risk.
- Advises **Project Managers** on quality-related scope, schedule, and release risks.

---

## UX/Design Lead

### Role Summary
UX/Design Leads turn customer needs into usable, consistent experiences. They lead research and design decisions while validating solutions with users and delivery teams.

### Responsibilities
- Plan and conduct user research
- Create interaction designs, prototypes, and design standards
- Validate usability and accessibility requirements
- Resolve design decisions and communicate design constraints

### Goals
- Create usable, accessible, and consistent experiences
- Connect product decisions to customer evidence
- Reduce late-cycle rework caused by unclear design

### Typical Communication
- Discovery and design reviews
- Prototypes, research summaries, and design specifications
- Acceptance and implementation reviews

### Interactions with Existing Roles
- Partners with **Product Managers** on problems, priorities, research findings, and success measures.
- Collaborates with **Developers** on feasibility, implementation details, and usability validation.
- Works with **Project Managers** to plan design milestones, dependencies, and reviews.

---

## Security/Compliance Lead

### Role Summary
Security/Compliance Leads establish control requirements and help teams assess and address security, privacy, and regulatory risks.

### Responsibilities
- Define applicable security and compliance requirements
- Coordinate threat modeling and control reviews
- Identify required evidence, approvals, and remediation
- Advise on exceptions and residual risk

### Goals
- Reduce security, privacy, and compliance exposure
- Integrate required controls into normal delivery work
- Keep approval and evidence requirements visible

### Typical Communication
- Security and privacy reviews
- Risk assessments and compliance evidence
- Remediation plans and go/no-go recommendations

### Interactions with Existing Roles
- Advises **Developers** on secure implementation and remediation.
- Works with **Product Managers** on privacy, legal, and customer-risk trade-offs.
- Supports **Project Managers** by identifying gates, approvals, dependencies, and schedule risks.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define how product and delivery outcomes are measured. They ensure instrumentation, reporting, and analysis support reliable decisions.

### Responsibilities
- Define measurement plans and key success indicators
- Specify telemetry and data-quality requirements
- Build or coordinate dashboards and analysis
- Interpret results and communicate findings

### Goals
- Make outcomes measurable and observable
- Improve data quality and decision confidence
- Enable rapid learning from customer behavior

### Typical Communication
- Metrics and instrumentation reviews
- Dashboards, experiment analyses, and insight summaries
- Planning and outcome-review discussions

### Interactions with Existing Roles
- Partners with **Product Managers** to define success metrics and evaluate outcomes.
- Works with **Developers** on event instrumentation, data pipelines, and observability.
- Coordinates with **Project Managers** on analytics dependencies and reporting milestones.

---

## Customer/Support Lead

### Role Summary
Customer/Support Leads represent support operations and customer experience. They prepare support teams for changes and surface recurring issues and unmet needs.

### Responsibilities
- Assess customer and support readiness for releases
- Create or coordinate support documentation and escalation plans
- Gather and prioritize recurring customer issues
- Communicate known issues and workarounds

### Goals
- Improve customer readiness and satisfaction
- Reduce avoidable support volume and escalation time
- Connect support feedback to product priorities

### Typical Communication
- Support readiness reviews
- Customer-impact summaries and escalation updates
- Feedback and issue-trend reporting

### Interactions with Existing Roles
- Partners with **Product Managers** on customer needs, prioritization, and feedback.
- Works with **Developers** on known issues, diagnostics, fixes, and support guidance.
- Coordinates with **Project Managers** on rollout communications and readiness dependencies.

---

## Executive Sponsor / Key Stakeholder

### Role Summary
Executive Sponsors provide strategic direction and organizational support. They resolve high-impact trade-offs and remove barriers that delivery teams cannot address alone.

### Responsibilities
- Confirm strategic intent and sponsorship
- Resolve cross-organizational priority or resource conflicts
- Review major risks, outcomes, and escalations
- Support adoption and stakeholder alignment

### Goals
- Keep the project aligned with organizational priorities
- Enable timely decisions on material trade-offs
- Remove barriers that affect delivery or adoption

### Typical Communication
- Executive status reviews and decision forums
- Strategic updates and risk escalations
- Sponsorship, change-management, and stakeholder briefings

### Interactions with Existing Roles
- Aligns with **Project Managers** on status, major risks, decisions, and escalations.
- Works with **Product Managers** on outcomes, prioritization, and value trade-offs.
- Removes dependencies for **Developers** and other delivery roles when authority or cross-team coordination is required.

---

## Applying Additional Personas

Not every persona is required on every project. Teams should identify which personas are needed during planning and name accountable individuals for responsibilities that are not optional. At minimum, define who owns delivery coordination, product outcomes, technical implementation, quality acceptance, release authorization, and major risk decisions.

When a persona is assigned, document the decision owner, expected handoffs, and escalation path. Existing role boundaries should remain clear: Developers implement and validate solutions, Product Managers define value and priorities, and Project Managers coordinate delivery and communications. Added personas complement rather than replace these accountabilities.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

