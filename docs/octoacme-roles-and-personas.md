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

## Business/Process Owner

### Role Summary
Business and Process Owners represent the business problem and the operating process affected by a project. They provide policy and operational context, make or sponsor business decisions, and confirm that delivered outcomes support the intended process.

### Responsibilities
- Define business objectives, policy constraints, and operational readiness needs
- Confirm scope trade-offs and acceptance from a business perspective
- Identify affected stakeholders and process changes
- Validate that training, procedures, and support models are ready
- Measure operational adoption and benefits after delivery

### Goals
- Ensure the solution solves the intended business problem
- Improve process effectiveness without creating unacceptable operational risk
- Achieve sustained adoption and measurable business benefits

### Typical Communication
- Business requirements and decision records
- Process maps and readiness assessments
- Operational readiness reviews and outcome reports

### Interactions with Existing and Other Roles
- With **Product Managers**, align the business problem, priorities, success measures, and policy constraints.
- With **Project Managers**, clarify scope, decisions, dependencies, stakeholder readiness, and escalation paths.
- With **Developers**, validate that proposed solutions fit operational and policy requirements.
- With **UX/Design Leads**, ensure process changes are understandable and usable for affected users.
- With **Customer/Support Representatives**, identify adoption barriers and operational impact.

---

## UX/Design Lead

### Role Summary
UX and Design Leads are accountable for user research, experience strategy, interaction and visual design, and accessibility. They help the team understand customer needs and turn them into usable, inclusive experiences.

### Responsibilities
- Plan and conduct user research and usability evaluations
- Define interaction flows, prototypes, content, and visual specifications
- Incorporate accessibility and inclusive design requirements
- Validate designs against user needs and technical constraints
- Maintain design decisions and reusable patterns

### Goals
- Improve usability, accessibility, and task success
- Resolve experience risks before implementation
- Deliver a consistent experience across product areas

### Typical Communication
- Research findings and usability reports
- Prototypes, designs, and accessibility specifications
- Design reviews and implementation handoffs

### Interactions with Existing and Other Roles
- With **Product Managers**, define customer needs, design success measures, and acceptance criteria.
- With **Developers**, review feasibility, support implementation, and resolve design trade-offs.
- With **Project Managers**, plan research and design milestones and identify dependencies.
- With **Business/Process Owners**, ensure proposed experiences match operational processes and policies.
- With **Customer/Support Representatives**, use feedback and observed issues to improve the experience.

---

## Quality Assurance Lead

### Role Summary
The Quality Assurance (QA) Lead owns test strategy, quality gates, defect triage, and evidence of release confidence. QA complements developer testing with independent quality planning and risk-based validation.

### Responsibilities
- Define test scope, strategy, environments, and entry and exit criteria
- Review requirements and acceptance criteria for testability
- Coordinate functional, integration, regression, and exploratory testing
- Facilitate defect triage and track quality risks
- Report quality status and release readiness

### Goals
- Prevent defects and reduce escaped issues
- Maintain clear, evidence-based quality gates
- Improve test coverage and feedback speed

### Typical Communication
- Test plans and quality risk assessments
- Test reports and defect summaries
- Release-readiness reviews

### Interactions with Existing and Other Roles
- With **Developers**, align test coverage, environment needs, automation, and defect resolution.
- With **Product Managers**, review acceptance criteria and clarify expected behavior.
- With **Project Managers**, raise schedule and quality risks and participate in readiness decisions.
- With **UX/Design Leads**, validate usability and accessibility scenarios.
- With **Release/Change Managers**, provide release evidence and rollback or verification considerations.

---

## Release/Change Manager

### Role Summary
The Release/Change Manager coordinates safe, controlled delivery across release planning, change approvals, deployment, communication, and post-release verification. This role owns release coordination and readiness rather than the underlying implementation.

### Responsibilities
- Maintain release and change plans and approval requirements
- Coordinate deployment windows and rollback readiness
- Ensure stakeholder and operational communications are prepared
- Track release evidence, verification, and closeout
- Escalate change conflicts and unresolved readiness issues

### Goals
- Reduce release risk and disruption
- Complete auditable, repeatable release processes
- Provide clear go/no-go and rollback decisions

### Typical Communication
- Release plans and change records
- Deployment and rollback checklists
- Release-status and post-release reports

### Interactions with Existing and Other Roles
- With **Developers**, coordinate build handoffs, deployment steps, feature availability, and rollback support.
- With **Quality Assurance Leads**, confirm test evidence and unresolved defects before change approval.
- With **Project Managers**, align timelines, risks, dependencies, communications, and escalation.
- With **Business/Process Owners**, coordinate operational readiness and stakeholder approvals.
- With **Security/Compliance Leads**, obtain required approvals and evidence for controlled releases.

---

## Data/Analytics Lead

### Role Summary
The Data/Analytics Lead defines how project outcomes and product behavior will be measured. The role ensures that instrumentation, data quality, analysis, and reporting can provide reliable evidence.

### Responsibilities
- Define measurement plans and required events or data sources
- Review event taxonomy, data quality, and privacy requirements
- Build or coordinate dashboards and evaluation analyses
- Interpret results and identify follow-up questions
- Identify dependencies that may delay validation

### Goals
- Produce trusted evidence of outcomes and adoption
- Detect data-quality issues early
- Improve decisions through relevant, accessible analysis

### Typical Communication
- Measurement plans and data specifications
- Dashboards and experiment or outcome reports
- Data-quality and instrumentation reviews

### Interactions with Existing and Other Roles
- With **Product Managers**, translate success metrics into measurable hypotheses and reports.
- With **Developers**, define instrumentation requirements and validate implementation.
- With **Project Managers**, identify data and validation dependencies and report readiness risks.
- With **UX/Design Leads**, support research with behavioral data and experiment results.
- With **Security/Compliance Leads**, align data collection and retention with applicable controls.

---

## Security/Compliance Lead

### Role Summary
The Security/Compliance Lead identifies security, privacy, and regulatory requirements and advises teams on controls and evidence. This role provides risk guidance and approval or escalation support, while delivery teams remain responsible for implementing applicable controls.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review designs, implementation changes, and releases as needed
- Coordinate threat, risk, or privacy assessments
- Track remediation plans and required evidence
- Escalate unresolved high-risk exceptions

### Goals
- Reduce security and compliance risk
- Make control and approval requirements visible early
- Maintain required evidence for audits and releases

### Typical Communication
- Risk and compliance assessments
- Security review findings and remediation plans
- Approval records and exception decisions

### Interactions with Existing and Other Roles
- With **Developers**, clarify threats and controls and review remediation.
- With **Product Managers**, explain risk trade-offs and regulatory impacts on scope.
- With **Project Managers**, add assessment, approval, and remediation dependencies to plans.
- With **Data/Analytics Leads**, set requirements for data protection and retention.
- With **Release/Change Managers**, determine required pre-release approvals and evidence.

---

## Customer/Support Representative

### Role Summary
The Customer/Support Representative brings customer and support perspectives into planning and delivery. They communicate recurring user needs, support readiness concerns, and feedback from adoption or incident activity.

### Responsibilities
- Gather and summarize customer and support feedback
- Represent likely support and adoption impacts in planning
- Review help content, troubleshooting guidance, and escalation paths
- Participate in usability and release-readiness validation
- Share post-release feedback and emerging issues

### Goals
- Improve customer understanding and adoption
- Reduce avoidable support demand and unresolved issues
- Ensure feedback reaches teams promptly

### Typical Communication
- Support trends and customer feedback summaries
- Known-issues, FAQ, and help-content updates
- Usability or launch-readiness feedback

### Interactions with Existing and Other Roles
- With **Product Managers**, provide customer evidence and recommend prioritization adjustments.
- With **UX/Design Leads**, report usability patterns and validate proposed improvements.
- With **Project Managers**, highlight launch, communication, and stakeholder-readiness dependencies.
- With **Developers** and **Quality Assurance Leads**, clarify reproduction details and verify support-sensitive fixes.
- With **Business/Process Owners**, confirm operational impacts and process change requirements.

---

## Cross-role interactions

The following responsibilities provide a starting point for planning and accountability. The Product Manager typically owns customer and product value decisions, the Project Manager owns delivery coordination, and the role closest to the work owns its specialist outcome.

| Activity | Leads or accountable roles | Key collaborators |
|---|---|---|
| Define problem and outcomes | Product Manager and Business/Process Owner | Project Manager, UX/Design Lead, Data/Analytics Lead |
| Plan delivery | Project Manager | Product Manager, Developers, all affected specialist roles |
| Define and validate experience | UX/Design Lead | Product Manager, Developers, Customer/Support Representative |
| Verify quality | Quality Assurance Lead | Developers, Product Manager, UX/Design Lead |
| Measure outcomes | Data/Analytics Lead | Product Manager, Developers, UX/Design Lead |
| Approve and execute release | Release/Change Manager | QA, Developers, Project Manager, Security/Compliance Lead |
| Assess security and compliance | Security/Compliance Lead | Developers, Product Manager, Project Manager |
| Prepare operations and adoption | Business/Process Owner | Project Manager, Support Representative, Release/Change Manager |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

