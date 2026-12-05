# Payroll Tax List Automation

A Windows workflow that **prepares and validates payroll-tax files, reconciles portal errors against an Excel export, and gives the operator a review workbook** for the records that need attention.

[See the workflow](#workflow) · [Preview the review workbook](#review-workbook) · [Open the synthetic walkthrough](guide-workflow.md)

![Four-stage payroll-tax workflow: prepare files, monitor processing, reconcile exceptions, and review](visual-hero.svg)

*Illustrative mockup with synthetic data, not a production screenshot.*

## The problem

Preparing a monthly payroll-tax list means moving between a source-system export, a filing portal, and employee records. When the portal flags a record, the operator has to find the corresponding source row before deciding what to fix. The automation handles that repeatable work while leaving those decisions with the operator.

## Workflow

1. **Prepare the files.** Validate the reporting period, download both archive packages, and check that each is intact before extracting the payroll files.
2. **Process and monitor.** After the operator signs in, populate the portal form, attach the files, and monitor processing status.
3. **Reconcile the errors.** Read the paginated results, match employee references against the Excel export, and flag missing or ambiguous matches.
4. **Review before acting.** Validate required dates before pre-filling records. The operator reviews and registers each employee record; deleting a list for a retry requires explicit confirmation.

![Diagram showing file validation, operator sign-in, portal processing, Excel reconciliation, and human review](visual-workflow.svg)

## Review workbook

The workbook separates matched source rows from exceptions that need investigation. In the example below, one synthetic record is ready for review, one has a missing date, and one has no corresponding source row. The automation does not silently correct any of them.

![Synthetic workbook preview with New Employees and Error Control sheets](visual-output-preview.svg)

![Synthetic validation examples: ready for review, missing date, and no source match](visual-error-control.svg)

[Walk through the example with fictional records](guide-workflow.md).

## Scope and evidence

The reviewed local implementation uses **Python**, **Playwright**, and **openpyxl** for the workflow, browser steps, and Excel output. It includes a step that triggers the portal’s submission action; this case study does **not** show a successful official filing or claim tax calculation, legal compliance, or unattended operation.

Only documentation and synthetic visuals are public. No source code, live portal screenshots, or actual employee records are included.
