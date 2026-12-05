# Product Backlog – Pharma Commercial Analytics Platform

## 1. Purpose

The product backlog contains prioritized user stories, features, and business capabilities required to deliver the Pharma Commercial Analytics Platform.

## 2. Product Backlog

| Story ID | Epic ID | Feature ID | User Story | Priority | Story Points | Status |
|---|---|---|---|---|---:|---|
| US-001 | EPIC-001 | FEAT-001 | View TRx, NRx, and NBRx KPIs | High | 5 | Ready for Refinement |
| US-002 | EPIC-001 | FEAT-002 | Analyze prescription metrics by product | High | 3 | Ready for Refinement |
| US-003 | EPIC-001 | FEAT-003 | Compare prescription trends across periods | Medium | 5 | Backlog |
| US-004 | EPIC-001 | FEAT-004 | Apply approved KPI definitions | High | 3 | Ready for Refinement |
| US-005 | EPIC-002 | FEAT-005 | Maintain product hierarchy | High | 5 | Backlog |
| US-006 | EPIC-002 | FEAT-006 | Validate NDC mapping | High | 5 | Backlog |
| US-007 | EPIC-003 | FEAT-008 | Identify healthcare professionals | Medium | 5 | Backlog |
| US-008 | EPIC-005 | FEAT-015 | Reconcile source and target data | High | 8 | Backlog |

## 3. Prioritization Method

Initial prioritization uses business value, data integrity, dependencies, and implementation complexity.

- High: Critical to core business functionality or data accuracy.
- Medium: Important for analytical capability and business value.
- Low: Enhancements that can follow core delivery.

Priorities are preliminary and require Product Owner and stakeholder approval.

## 4. Story Point Estimation

Story points represent relative effort, complexity, and uncertainty. They are not equivalent to hours or days.

Illustrative Fibonacci scale:

| Story Points | Relative Complexity |
|---:|---|
| 1 | Very small |
| 2 | Small |
| 3 | Moderate |
| 5 | Medium to complex |
| 8 | Complex |
| 13 | Very complex; consider splitting |

## 5. Dependencies

| Story ID | Dependency | Reason |
|---|---|---|
| US-001 | US-004 | KPI definitions must be approved |
| US-002 | US-005 | Product hierarchy supports product-level reporting |
| US-006 | US-005 | NDC mapping depends on product reference data |
| US-007 | Approved HCP reference data | HCP identification requires approved reference data |
| US-008 | Source and target datasets | Reconciliation requires comparable datasets |

## 6. Backlog Management Activities

- Review and prioritize business requests.
- Refine user stories and acceptance criteria.
- Identify dependencies and risks.
- Estimate story points with the delivery team.
- Confirm Definition of Ready.
- Select eligible stories during sprint planning.
- Reprioritize based on stakeholder feedback.

## 7. Roles and Responsibilities

**Product Owner**
- Owns backlog priorities and product value.
- Accepts or rejects completed stories based on agreed criteria.

**Business Analyst**
- Elicits and documents requirements.
- Develops user stories and acceptance criteria.
- Clarifies business rules and dependencies.
- Supports refinement, SIT, and UAT.

**Development Team**
- Estimates effort.
- Identifies technical dependencies.
- Develops and tests the solution.

**QA / Testing Team**
- Creates and executes test scenarios.
- Records defects and validates fixes.

## 8. Portfolio Disclaimer

This is an illustrative product backlog. Priorities, story points, statuses, and dependencies are proposed examples, not actual Jira records or completed delivery commitments.
