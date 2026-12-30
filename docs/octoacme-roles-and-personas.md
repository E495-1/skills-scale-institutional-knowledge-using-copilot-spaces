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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow and protect healthy delivery practices. They help teams remove impediments, use agreed ceremonies effectively, and maintain a predictable, sustainable pace.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Identify and remove team-level blockers, or escalate dependencies that need broader support
- Coach teams on backlog readiness, iterative delivery, and continuous improvement
- Help the team use project boards and delivery metrics consistently
- Surface delivery risks and capacity constraints early

### Goals
- Improve flow, focus, and team self-management
- Reduce avoidable delays and recurring process problems
- Create a psychologically safe environment for feedback and improvement

### Interactions with Existing Roles
- Partners with the **Project Manager** on delivery risks, dependencies, and cross-team escalation while retaining ownership of team-level facilitation.
- Works with **Developers** to unblock implementation work and improve planning and review practices.
- Coordinates backlog and acceptance-criteria readiness with **Product Managers**, bringing implementation constraints into refinement discussions.

### Typical Communication
- Daily and iteration ceremonies
- Retrospective action items
- Team flow, blocker, and capacity updates

---

## UX Designers / User Experience Researchers

### Role Summary
UX Designers and User Experience Researchers turn customer needs into understandable, usable workflows. They validate problem understanding and solution usability through research and design.

### Responsibilities
- Conduct user research and usability testing
- Map workflows, create prototypes, and define interaction requirements
- Recommend accessible, consistent user experiences
- Validate that proposed designs address the target problem and success criteria
- Document UX decisions and unresolved design risks

### Goals
- Increase product usability and accessibility
- Reduce rework caused by unvalidated assumptions
- Ensure that delivered features meet customer needs as well as technical requirements

### Interactions with Existing Roles
- Partners with **Product Managers** to translate customer problems and success metrics into validated designs and acceptance criteria.
- Works with **Developers** to refine interaction details, feasibility, technical constraints, and test scenarios.
- Uses **Project Manager** timelines and decision forums to surface design dependencies and approval needs early.

### Typical Communication
- Research findings and usability reviews
- Wireframes, prototypes, and design specifications
- Design critiques and acceptance reviews

---

## Business Analysts

### Role Summary
Business Analysts clarify business rules, requirements, dependencies, and constraints. They help ensure that delivery work reflects the intended process and outcome.

### Responsibilities
- Elicit and document requirements, business rules, assumptions, and process impacts
- Break high-level needs into clear scenarios and backlog-ready items
- Trace requirements to acceptance criteria and delivered outcomes
- Identify cross-functional dependencies and conflicting stakeholder needs
- Support backlog refinement and validation of completed work

### Goals
- Improve requirement clarity and traceability
- Reduce ambiguity and implementation rework
- Align stakeholder needs with achievable delivery increments

### Interactions with Existing Roles
- Collaborates with **Product Managers** to refine outcomes, priorities, requirements, and acceptance criteria.
- Provides **Developers** with process detail, edge cases, and clarifications while identifying questions that need product decisions.
- Supports **Project Managers** by documenting dependencies, assumptions, and requirement risks in project plans and risk registers.

### Typical Communication
- Requirements and process documentation
- Backlog refinement notes and scenario specifications
- Traceability and dependency updates

---

## Release Managers / DevOps Leads

### Role Summary
Release Managers or DevOps Leads coordinate safe, observable deployments and operational readiness. They align technical release work with scheduling, rollback plans, and stakeholder communication.

### Responsibilities
- Maintain release, deployment, and rollback procedures
- Coordinate deployment windows and release approvals
- Ensure CI, security checks, smoke tests, backups, and verification steps are ready
- Monitor deployment readiness and operational signals
- Coordinate post-release handoff to support and operations teams

### Goals
- Reduce release risk and recovery time
- Improve repeatability and observability of deployments
- Keep production changes aligned with agreed release plans

### Interactions with Existing Roles
- Works with **Developers** on build, deployment, migration, rollback, and observability requirements.
- Coordinates with **Project Managers** on release schedules, dependencies, stakeholder communication, and go/no-go decisions.
- Partners with **Developers** and **Product Managers** to confirm that acceptance criteria, smoke tests, and release verification are complete.

### Typical Communication
- Release checklists and deployment plans
- Rollback and incident procedures
- Release status and post-deploy verification updates

---

## Security Leads

### Role Summary
Security Leads provide security requirements, guidance, and oversight across project delivery. They help teams identify and manage security risks before they affect customers or operations.

### Responsibilities
- Define applicable security requirements and controls
- Support threat modeling and security risk reviews
- Review security-sensitive designs and changes
- Coordinate vulnerability triage, incident response, and required remediation
- Track security findings and verify that corrective actions are complete

### Goals
- Prevent avoidable security issues
- Make security risks and accountabilities visible
- Improve response speed and consistency for security incidents

### Interactions with Existing Roles
- Advises **Developers** on secure implementation and remediation, and reviews evidence of fixes when required.
- Alerts **Project Managers** to security dependencies, delays, and escalation needs, and helps maintain the risk register.
- Works with **Product Managers** to ensure security requirements are included in scope and trade-offs are understood.

### Typical Communication
- Threat models and security requirements
- Vulnerability findings and remediation plans
- Security incident updates and post-incident actions

---

## Stakeholder / Customer Representatives

### Role Summary
Stakeholder or Customer Representatives provide domain knowledge and represent affected customer or business perspectives. They help validate that project decisions deliver practical value.

### Responsibilities
- Explain domain needs, constraints, and expected outcomes
- Prioritize feedback and clarify which problems matter most
- Participate in reviews and validate solutions against real-world scenarios
- Communicate approved decisions and impacts to broader stakeholder groups
- Identify adoption, training, support, or organizational-change needs

### Goals
- Keep solutions aligned with customer and business needs
- Improve stakeholder understanding and adoption
- Provide timely, representative feedback during delivery

### Interactions with Existing Roles
- Works with **Product Managers** to validate problem statements, priorities, acceptance criteria, and outcomes.
- Reviews prototypes and delivered increments with **Developers** and UX specialists through the agreed feedback process.
- Supports **Project Managers** by confirming decisions, identifying stakeholder impacts, and assisting with communication and escalation.

### Typical Communication
- Requirement and review sessions
- Stakeholder feedback and decision records
- Adoption, training, and change updates

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

