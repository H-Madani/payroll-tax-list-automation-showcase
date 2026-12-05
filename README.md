# Payroll Tax List Automation

> **Portfolio showcase only. Source code and production data are not included.**

![Illustrative hero showing the payroll-tax automation stages with synthetic data](visual-hero.svg)

*Illustrative mockup — Synthetic data. A portfolio-level view of the verified workflow, not a production screenshot.*

## One-minute summary

Monthly payroll-tax preparation can require repeated navigation between an ERP export, two generated text-file packages, a browser-based filing portal, processing-status pages, error tables, and employee master-data forms. This Windows automation coordinates those repeatable steps while preserving explicit human checkpoints around authentication, employee registration, and destructive actions.

The tool collects a reporting period, prepares and verifies two payroll files, extracts the downloaded archives without renaming their contents, uploads the files to the filing workflow, polls the processing status, reads file-level errors, and reconciles missing employee references against an Excel export. It then produces a review workbook with matched employees and an error-control sheet. When employee records must be added, the tool pre-fills the form, but a person must review and submit each record.

The deliverables are the prepared payroll text files, a timestamped reconciliation workbook, technical error logs, and a guided review loop. The automation does **not** make a legal-compliance claim, calculate tax rules, or eliminate the need for an authorized user to review the data and approve consequential actions.

## Preparation versus formal submission

| Boundary | What the automation does | What this showcase claims |
|---|---|---|
| File preparation | Selects the reporting period, creates two source-system file packages, verifies the downloads, checks ZIP integrity and path safety, and extracts files without renaming them. | Confirmed from the local implementation. |
| Portal upload and submit action | Populates the list form, attaches both files, and contains a step that triggers the portal’s submission action. | The action exists in code. This showcase does **not** claim a successful official filing, legal acceptance, or regulatory compliance. |
| Employee registration | Pre-fills new-employee forms from reconciled data. | Human review and the final registration click remain mandatory. |
| Deletion and retry | Can remove a processed list before another upload cycle. | Permanent deletion requires the user to type `DELETE`; it is not silent or automatic. |

## Verified workflow

![Illustrative workflow diagram using synthetic labels](visual-workflow.svg)

*Illustrative diagram — Synthetic data. The sequence reflects confirmed code paths; live portal screens are intentionally omitted.*

1. **Collect run parameters** — reporting year, month, source-system report date, and journal date are format-checked.
2. **Prepare the two files** — the browser automation selects the configured file structures, filters employee rows, downloads both archives, verifies non-empty results, and extracts their contents.
3. **Authenticate with human involvement** — sign-in factors, CAPTCHA, and OTP entry are left to the authorized user.
4. **Populate the filing form** — period, unit, registration method, files, and the available date field are populated before the submit action.
5. **Monitor processing** — the list status is checked at three-minute intervals until it leaves the processing states.
6. **Inspect WH errors** — paginated error rows are read, repeated pages are detected, and synthetic employee references are collected for reconciliation.
7. **Build a review workbook** — the error references are matched against an ERP Excel export; the tool creates translated equivalents of **New Employees** and **Error Control** sheets.
8. **Review employee forms** — the tool validates required date formats and pre-fills employee fields. A person reviews and clicks Register, then explicitly advances the loop.
9. **Retry only with confirmation** — if needed, deleting the processed list requires `DELETE`, after which the upload-and-check cycle can run again.

## Outputs

![Illustrative workbook preview showing matched and unmatched synthetic records](visual-output-preview.svg)

*Illustrative mockup — Synthetic data. Column labels are translated for portfolio readability.*

- Two extracted payroll text files whose internal names and extensions are preserved.
- A timestamped Excel workbook containing:
  - matched employee rows copied from the source export;
  - the list reference, error-page reference, and repetition count;
  - a control sheet marking matched, unmatched, or multiple-match results.
- Timestamped technical logs when a component or workflow step fails.
- A browser-based human review loop for employee records.

## Guardrails and validation

![Illustrative validation panel with synthetic employee references](visual-error-control.svg)

*Illustrative mockup — Synthetic data. It demonstrates confirmed validation and review states without reproducing a live system.*

- Reporting dates must match the selected year and month.
- Downloaded files must exist and be non-empty.
- ZIP archives are integrity-tested and checked for unsafe extraction paths.
- Employee error pages are paginated with repeated-page detection.
- Lookup identifiers are normalized before matching.
- Birth and employment dates must match the expected date shape before form filling.
- Missing matches and duplicate source matches are surfaced in the control sheet rather than silently resolved.
- User confirmation gates employee registration, deletion, and safe stopping.

## Technology

- **Python** for workflow orchestration, validation, logging, and subprocess isolation.
- **Playwright** for persistent-browser automation, DOM-based selectors, downloads, status polling, and multi-tab handling.
- **openpyxl** for Excel matching, workbook generation, formatting, filters, and frozen headers.
- **Windows Credential Manager via keyring** for retrieving a stored credential without embedding it in the scripts.
- **Batch launchers** for operator-friendly Windows execution.

## Human review remains essential

The authorized user still owns authentication, CAPTCHA and OTP entry, review of prepared files, employee-record approval, interpretation of unmatched data, and any final decision to submit or delete a list. The tool is an operational assistant, not a tax-calculation engine, legal-compliance validator, or unattended filing service.

## Synthetic walkthrough

See [docs/workflow.md](guide-workflow.md) for a fictional end-to-end scenario using identifiers such as `EMP-001`.

