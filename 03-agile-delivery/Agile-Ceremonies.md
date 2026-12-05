# Agile Ceremonies – Pharma Commercial Analytics Platform

## 1. Purpose

This document describes the Scrum ceremonies used to coordinate Agile delivery, manage the product backlog, address impediments, and obtain stakeholder feedback.

## 2. Sprint Planning

**Purpose:** Define what the team intends to deliver during the sprint and how the work will be completed.

**Participants:**
- Product Owner
- Scrum Master
- Developers
- QA / Testing Team
- Business Analyst, where applicable

**Activities:**
- Review product priorities.
- Discuss the sprint goal.
- Confirm team capacity.
- Review user stories and acceptance criteria.
- Identify dependencies and risks.
- Select stories for the sprint.

**Project Example:**

The team selects US-001 to deliver TRx, NRx, and NBRx reporting. The BA clarifies KPI definitions and acceptance criteria before the team breaks the story into development and testing tasks.

## 3. Daily Scrum / Stand-up

**Purpose:** Inspect progress toward the sprint goal and identify impediments.

**Participants:** Developers, with the Scrum Master facilitating as needed.

**Typical discussion:**
- What did I complete since the last meeting?
- What will I work on next?
- Are there any blockers?

**Project Example:**

The developer reports that prescription KPI calculations are ready, but product-level results cannot be validated because the product mapping file contains unmatched NDC records.

The BA coordinates with the data team to clarify mapping rules and document the issue.

**Note:** The Daily Scrum is primarily for developers to inspect and adapt their work. The BA may participate when useful but does not need to report on behalf of the team.

## 4. Backlog Refinement

**Purpose:** Prepare upcoming backlog items so they are sufficiently clear, prioritized, and estimated for future sprint planning.

**Participants:**
- Product Owner
- Business Analyst
- Developers
- QA / Testing Team
- Subject Matter Experts, when needed

**Activities:**
- Clarify business requirements.
- Review user stories.
- Improve acceptance criteria.
- Identify dependencies.
- Discuss data and technical assumptions.
- Split oversized stories.
- Estimate effort.

**Project Example:**

The BA refines US-002 by clarifying product hierarchy filters, expected reporting behavior, and how unmapped products should be handled.

## 5. Sprint Review

**Purpose:** Inspect the completed increment and gather stakeholder feedback.

**Participants:**
- Scrum Team
- Product Owner
- Business stakeholders
- Relevant Subject Matter Experts

**Activities:**
- Demonstrate completed functionality.
- Review acceptance criteria.
- Collect stakeholder feedback.
- Discuss changes in business priorities.
- Update the product backlog.

**Project Example:**

The team demonstrates prescription KPI reporting. Commercial stakeholders review TRx, NRx, and NBRx results and request an additional product-level filter.

The Product Owner evaluates the request and prioritizes it in the backlog.

## 6. Sprint Retrospective

**Purpose:** Identify improvements to the team's process, collaboration, and delivery practices.

**Participants:** Scrum Team.

**Discussion areas:**
- What went well?
- What did not go well?
- What can we improve?
- What actions should we take in the next sprint?

**Project Example:**

The team identifies that unclear product mapping requirements caused delays in KPI validation.

Improvement action: involve the data governance team earlier during backlog refinement.

## 7. BA Responsibilities Across Ceremonies

| Ceremony | BA Contribution |
|---|---|
| Sprint Planning | Clarify requirements, acceptance criteria, and dependencies |
| Daily Scrum | Clarify business questions and coordinate blockers when needed |
| Backlog Refinement | Develop and refine user stories and business rules |
| Sprint Review | Validate business outcomes and collect stakeholder feedback |
| Retrospective | Identify process improvements and requirement-related issues |

## 8. Important Agile Distinction

- Sprint Planning defines the sprint goal and selected work.
- Daily Scrum helps developers inspect progress and adapt.
- Backlog Refinement prepares future work.
- Sprint Review inspects the product increment with stakeholders.
- Sprint Retrospective improves the team's way of working.

## 9. Portfolio Disclaimer

This document describes illustrative Scrum practices for a simulated pharmaceutical commercial analytics project.
