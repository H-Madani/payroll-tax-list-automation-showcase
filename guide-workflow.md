# Synthetic workflow walkthrough

> **Illustrative scenario — Synthetic data only.** No live portal, production file, employee record, tax amount, legal rate, or official format is reproduced here.

This walkthrough demonstrates the behavior confirmed in the local implementation. Public identifiers such as `EMP-001` replace the production lookup keys used by the private workflow.

## Scenario

An operator is preparing a fictional monthly payroll-tax list for **Sample Period 07**. The source system contains three synthetic employee references:

| Reference | Source-export state | Expected review result |
|---|---|---|
| `EMP-001` | Complete row | Match and prepare for review |
| `EMP-002` | Employment date is blank | Stop before form filling and request correction |
| `EMP-003` | No source row exists | Mark as not found in the control sheet |

No salary, tax, bank, national-identifier, case-number, or address fields are included in this public example.

## 1. Operator enters the run parameters

The tool asks for a year, month, report date, and journal date. It checks the input shape and verifies that the report date belongs to the selected year and month. The values in this showcase are placeholders; they are not an official calendar example.

**Result:** a validated run configuration is available to the file-preparation step.

## 2. File preparation

The browser automation opens the source system's file-creation workflow, selects the configured file structures, applies the employee filter, and waits for the result table to stabilize. It downloads two archive files, confirms that they are non-empty, verifies ZIP integrity, checks extraction paths, and extracts the internal text files without renaming them.

**Result:** two prepared text files are available locally.

This is the **file-preparation boundary**. At this point nothing in this public scenario should be interpreted as an official filing or legal acceptance.

## 3. Human authentication and portal form preparation

The authorized user enters credentials, CAPTCHA, and OTP. After the user confirms that the dashboard is ready, the automation navigates to the payroll-list form, selects the period and configured unit, attaches both files, and fills the available journal/payment date field.

The private implementation contains a step that triggers the portal’s submission action. This case study documents that code path but makes no claim that a real list was officially accepted or legally compliant.

## 4. Status monitoring

After the submit action, the tool checks the list details at three-minute intervals while the portal reports a processing state. It stops polling when the status changes, then opens the WH file-error view.

**Result:** the workflow has either an empty WH error list or a paginated set of error rows to reconcile.

## 5. Error extraction and matching

Assume the synthetic error view references `EMP-001`, `EMP-002`, and `EMP-003` as employee records needing attention. The tool reads all pages, prevents a repeated-page loop, normalizes lookup values, and compares them with the Excel export.

It generates a timestamped review workbook:

- **New Employees** — contains source rows that matched an error reference, plus the list reference, error page, and repetition count.
- **Error Control** — records each unique error reference, match status, source-row count, and captured error text.

The public image uses translated sheet names; the private workbook uses localized labels.

## 6. Example validation failure

`EMP-002` matches a source row, but its employment date is blank. The employee loader checks required date fields before it fills a browser form. Because the date does not match the expected shape, the workflow stops and writes a technical error log instead of guessing or silently repairing the value.

The operator then:

1. reviews the source record for `EMP-002`;
2. corrects the missing employment date in the appropriate internal source or review copy;
3. regenerates or updates the private reconciliation workbook according to the organization's process;
4. restarts the controlled review step.

`EMP-003` has no source match. The tool marks it **Not found** in the control sheet and leaves resolution to a person.

## 7. Human-reviewed employee registration

For `EMP-001`, the tool pre-fills the available employee fields and configured defaults. It does not silently finalize the record. The operator reviews the form, clicks Register in the website, and types `Y` in the terminal to continue. A duplicate-record message can also be reviewed before advancing.

## 8. Controlled retry

If the processed list must be replaced, the tool asks the operator to type `DELETE`. Only after that explicit confirmation does it attempt the deletion and another upload-and-check cycle. The loop ends when the WH error list is confirmed empty.

## What this walkthrough does not claim

- It does not reproduce an official filing format or rate table.
- It does not calculate payroll tax.
- It does not prove legal compliance or government acceptance.
- It does not report unverified time or cost savings.
- It does not show production screenshots or data.

[Back to the showcase README](README.md)

