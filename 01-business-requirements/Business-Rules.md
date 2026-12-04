# Business Rules Document

## Project: Pharma Commercial Analytics

| Document Information | Details |
|---|---|
| Document Type | Business Rules Document |
| Version | 1.0 |
| Status | Draft |
| Business Domain | Pharmaceutical Commercial Operations |

## 1. Product Hierarchy Rules

| Rule ID | Business Rule |
|---|---|
| BRULE-001 | Each commercial product must map to an approved product identifier. |
| BRULE-002 | NDC values must be validated against the approved product reference dataset. |
| BRULE-003 | Products must be associated with the correct brand and molecule. |
| BRULE-004 | Product hierarchy changes must be documented and approved. |

## 2. Prescription Metric Rules

| Rule ID | Metric | Business Definition |
|---|---|---|
| BRULE-005 | TRx | Total prescriptions for a product during the reporting period. |
| BRULE-006 | NRx | New prescriptions as defined by the selected data provider. |
| BRULE-007 | NBRx | New-to-brand prescriptions as defined by the selected data provider. |

**Important:** Exact metric definitions, adjustments and attribution rules must follow the licensed data provider's methodology.

## 3. Market Share Rules

| Rule ID | Business Rule |
|---|---|
| BRULE-008 | Market share must use an approved product or brand numerator and a defined market denominator. |
| BRULE-009 | Competitor products must belong to an approved competitive product basket. |
| BRULE-010 | Market definitions must specify therapeutic category, geography and reporting period. |

Illustrative calculation:

Market Share (%) = (Product TRx / Total Market TRx) × 100

## 4. HCP and HCO Rules

| Rule ID | Business Rule |
|---|---|
| BRULE-011 | HCP records must use an approved unique customer identifier. |
| BRULE-012 | HCP specialty must follow the approved reference classification. |
| BRULE-013 | HCP-to-HCO affiliations must be maintained using valid relationship records. |
| BRULE-014 | Duplicate HCP/HCO records must be identified and investigated. |

## 5. Data Quality Rules

| Rule ID | Validation Rule |
|---|---|
| BRULE-015 | Required product identifiers must not be null. |
| BRULE-016 | Duplicate records must be identified using approved business keys. |
| BRULE-017 | Invalid product mappings must be flagged for investigation. |
| BRULE-018 | Reporting periods must follow the approved calendar definition. |
| BRULE-019 | Source and target totals must be reconciled at the agreed level of granularity. |

## 6. Governance

All business rules must have:

- A unique rule ID.
- A business owner.
- A documented definition.
- An effective date or version.
- Approval status.
- Traceability to relevant requirements and test cases.

*Portfolio exercise: These are illustrative rules. Production implementation requires business and data-provider validation.*
