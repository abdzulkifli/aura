# AURA Institutional Command Centre — Implementation Guide

## 1. Purpose

This package is a self-contained front-end prototype for demonstrating how AURA could support LPPSA management, credit risk, customer operations, ICT, compliance, data governance and internal audit.

It is intentionally designed with fictional data and no external dependencies. It should be treated as a requirements and user-experience reference for a production implementation.

## 2. Recommended production architecture

Use a three-tier architecture:

1. **Presentation layer** — a supported web framework with an institutional design system, accessibility controls and secure session handling.
2. **Service layer** — authenticated APIs for portfolio metrics, geography, demographics, workflow, approvals, audit, reports and model explanations.
3. **Data and control layer** — governed analytical stores, source-system integrations, identity services, workflow engine, immutable audit logging and approved model services.

Do not connect the prototype directly to operational databases from the browser.

## 3. Suggested service domains

| Domain | Example endpoints | Primary owner |
|---|---|---|
| Portfolio | `/portfolio/summary`, `/portfolio/trends`, `/portfolio/concentration` | Credit Risk |
| Geography | `/geography/states`, `/geography/districts` | Data Office |
| Demographics | `/demographics/distributions` | Data Office / Compliance |
| Applications | `/applications/funnel`, `/applications/work-queue` | Credit Operations |
| Collections | `/collections/ageing`, `/collections/cases` | Collections |
| Assistance | `/assistance/cases`, `/complaints/outcomes` | Customer Operations |
| Resilience | `/technology/services`, `/technology/incidents`, `/technology/recovery` | ICT |
| Compliance | `/compliance/controls`, `/privacy/exports`, `/access/reviews` | Compliance |
| Data quality | `/data-quality/scores`, `/data-quality/issues`, `/lineage/metrics` | Data Office |
| Audit | `/audit/events`, `/audit/findings`, `/controls/evidence` | Internal Audit / Control Owners |
| Approvals | `/approvals/queue`, `/approvals/{id}/decision` | Workflow Service |
| Insights | `/insights`, `/insights/{id}/explanation`, `/insights/{id}/decision` | Model Owner |
| Reports | `/reports/templates`, `/reports/jobs`, `/reports/{id}/download` | Reporting Office |

## 4. Identity and access

Production access should use institutional single sign-on and strong authentication. Authorisation should be enforced by the service layer, not only hidden in the user interface.

Recommended controls:

- Role-based and attribute-based access control
- Field-level permissions for identity, income, address and employment data
- Purpose-bound access to borrower records
- Step-up authentication for high-risk approvals and bulk exports
- Segregation-of-duties validation for maker-checker actions
- Quarterly access certification
- Privileged-session monitoring
- Session timeout and secure reauthentication

## 5. Privacy and customer protection

The production dashboard should default to aggregated information. Borrower-level data should be available only to authorised users with a valid business purpose.

Recommended safeguards:

- Mask personal identifiers by default
- Suppress or combine demographic groups below an approved minimum count
- Prevent demographic characteristics from acting as unreviewed adverse-decision rules
- Record the purpose and approver for bulk exports
- Watermark exported files
- Apply retention and secure-disposal rules
- Provide an accessible correction and appeal workflow
- Treat AURA Insights as decision support with mandatory human accountability

## 6. Maker-checker workflow

Each sensitive request should retain:

- Request identifier and type
- Maker identity, role and timestamp
- Old and proposed values
- Business justification and supporting documents
- Risk classification
- Assigned checker and segregation result
- Step-up authentication result where required
- Decision, rationale and timestamp
- Effective date and downstream execution status

A checker must not approve their own request.

## 7. Model and AURA Insight governance

Each insight service should provide:

- Model or rule identifier and version
- Intended use and prohibited uses
- Input-data categories
- Explanation and principal contributing factors
- Confidence or uncertainty measure
- Known limitations
- Human owner
- Monitoring status and last validation date
- Reviewer decision and override rationale
- Performance, drift and fairness monitoring

No model output should directly produce an adverse borrower outcome without an approved human-controlled process.

## 8. Data quality and lineage

Every displayed institutional metric should have a governed definition containing:

- Business definition
- Calculation rule
- Source systems and fields
- Data owner and metric owner
- Refresh frequency
- Reconciliation control
- Quality thresholds
- Certification status
- Definition version and effective date

The dashboard should visibly distinguish current, delayed, incomplete and uncertified data.

## 9. Audit logging

Audit events should be sent to an append-only institutional logging service. Capture at least:

- User and role
- Timestamp and session
- Action and object
- Before and after values for changes
- Geography and reporting scope
- Reason and approval reference
- Outcome and error details
- Export file reference and record count
- Insight acceptance or override rationale

## 10. Operational resilience

Service health should be sourced from approved monitoring platforms. Critical services should expose availability, latency, error rate, queue depth, dependency status, recovery objectives and test evidence.

Dashboard availability must not become a dependency for executing critical operational processes. Manual and alternate procedures should remain documented and tested.

## 11. Security engineering

Before production deployment, complete:

- Threat modelling
- Secure code review
- Dependency and container scanning
- API authentication and authorisation testing
- Penetration testing
- Privacy impact assessment
- Logging and monitoring validation
- Backup and recovery testing
- Performance and capacity testing
- Accessibility testing
- Disaster-recovery and business-continuity exercises

Never store secrets, tokens, full personal identifiers or production credentials in front-end code.

## 12. Suggested implementation phases

### Phase 1 — Foundation
Identity, role matrix, data gateway, portfolio metrics, privacy controls, audit logging and controlled exports.

### Phase 2 — Risk and operations
Credit-risk cockpit, applications, collections, customer assistance, maker-checker workflow and Malaysia geography.

### Phase 3 — Assurance
Operational resilience, compliance, data quality, metric lineage, controls and audit findings.

### Phase 4 — Governed intelligence
AURA Insight service, model registry integration, explanations, human review, drift monitoring and report automation.

## 13. Acceptance criteria

A production release should not be accepted until:

- All displayed metrics reconcile to approved sources
- Role and field-level permissions pass negative testing
- Every sensitive action is auditable
- Maker-checker segregation is technically enforced
- Privacy defaults and small-group suppression are validated
- Reports retain version and approval evidence
- Model outputs have approved human oversight
- Recovery, monitoring and incident procedures are tested
- Legal, compliance, risk, ICT security, data governance and business owners sign off

## 14. Corporate performance and scorecard

The production scorecard should store each KPI as a governed record containing its strategic perspective, formula, target direction, tolerance bands, accountable executive, data owner, reporting frequency, source lineage, commentary and approval status. Board-pack values should be snapshotted and immutable after approval.

## 15. Active borrower accounts

The active-account workspace should use a servicing API rather than exposing core-system tables. Identifiers should be masked by default, with purpose-based reveal controls. Account status, days past due, payment channel, next due date, assistance status and recommended action should be calculated from approved operational definitions. Bulk exports should require a reason, approval and watermark.

## 16. Market-share intelligence

Market-share reporting requires a formally approved market universe and denominator. Production sources may include LPPSA records, approved government datasets, Bank Negara Malaysia statistical publications and commissioned market intelligence. The dashboard must distinguish actual, estimated and modelled values, display the source period, and preserve the calculation version.

## 17. Financial management reporting

Financial values must reconcile to the general ledger, treasury, collections, funding and impairment systems. Each management line should support drill-through to reconciled balances, budget versions, journal controls and certification evidence. Dashboard figures must not replace statutory or audited financial statements.

## 18. Heatmap governance

Heatmap colours should be generated from approved thresholds rather than arbitrary relative ranking when used for decision-making. Each dimension should have a documented definition, direction, tolerance and owner. Users should be able to inspect the underlying value and reporting period, and exports should retain the threshold version used.
