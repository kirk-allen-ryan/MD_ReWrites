# Inpatient pain audit automation

The hospital’s pain audit started with two patients chosen from each day’s census. By the time the results reached a nurse manager, the report included a list of missed assessments by nurse. It was easy to see how many misses appeared beside a name. It was much harder to tell how often that nurse had been in a position to be counted.

I built an Excel and VBA application that screened the available monthly extract, reconstructed the sequence of care for each encounter, and gave managers a shorter list of events to investigate. **The software flagged possible documentation gaps. The manager decided what to do with them.**

| Monthly workload | Original process | Replacement |
| --- | --- | --- |
| Coverage | Two patients per 24 hours, selected as randomly as practical | All eligible records in the available monthly extract |
| Finding events | About 40 hours of manual chart comparison | About 60 seconds of automated processing |
| Manager’s work | Find, match, interpret and record events | Review flagged events in under one hour |

These are approximate times I observed in operation. Processing and review are separate measures. They exclude development and maintenance. The repository contains demonstration files and a retrospective reconstruction, so the timings cannot be independently reproduced here.

[Watch the short demo](https://youtu.be/sbzO43XegmI) · [Explore the process ledger](Clinical%20Audit%20Ledger.xlsx) · [Read the original audit instructions](Pain_Management_Audit_Instructions.md)

## Why change the sampling process?

In the [original workflow](Pain_Management_Audit_Instructions.md), a reviewer looked up each medication in the medication administration record, switched to a separate view of pain assessments, matched entries by time, and recorded the result in a spreadsheet. The reviewer repeated that work even when every assessment was in order.

The part that stayed with me was what happened after the counting. A few unlucky chart selections could make a nurse’s work look unusually poor. A manager trying to discuss a documentation problem first had to contend with a reasonable question about whether the sample represented that nurse’s work.

Screening the monthly extract removed the daily draw from that conversation. It also changed the starting point for feedback. A manager could open a specific finding, see the relevant times and assessment details, check the chart, and record a judgment.

Coverage still has limits. An export can omit chart information, and staff members have different numbers and kinds of opportunities to document care. **A count of flagged events alone is insufficient to rank individual performance.**

## How the workflow fits together

```mermaid
flowchart TD
    A[Admin starts the audit] --> B[Open the monthly export]
    B --> C{Staff eligibility resolved?}
    C -- No --> D[Send pending names to the manager and stop]
    D --> E[Update the staff key and rerun]
    E --> A
    C -- Yes --> F[Build medication, assessment and infusion events]
    F --> G[Order events within each encounter]
    G --> H[Evaluate timing, completeness and effectiveness]
    H --> I[Copy flagged rows into the review workbook]
    I --> J[Manager investigates, comments and records decisions]
    J --> K[Return approved review for admin check-in]
```

The original admin console launched [`ReThreader`](Audit_Logic.vba) from a button palette. The console, production templates, mail routing and reporting infrastructure are outside this repository. The diagram includes the intended handoffs described by the surviving code.

### 1. Resolve eligibility before interpreting results

The administrator supplied the monthly report. The script checked the configured paths and accounts, opened the expected download, and looked up staff names on as-needed medication records against a staff key.

An exempt record left the medication stream. An unknown name became **pending**. The script prepared a working copy of the key for the manager and stopped the run. An unresolved identity was a decision for someone familiar with the staff.

The report also carried a test marker. In test mode, the script directed outgoing review mail to the administrator and withheld live task delegation.

### 2. Reconstruct an assessment from several rows

The export contained separate records for pain scores, locations, interventions and other documentation. An encounter identifier identified the hospital visit, but it could not say which entries belonged to the same assessment.

On the calculation workbook’s `SCORES` sheet, the script built that relationship a column at a time.

| Columns | Decision |
| --- | --- |
| `Q` | Anchor a group to its opening timestamp. Keep entries from the same encounter within five rounded minutes of that opening. |
| `R:S` | Translate clinical codes into letters and accumulate the letters observed in the group. |
| `T:U` | Extract a numeric score from a supported scale and retain it at a qualifying group boundary. |
| `V` | Treat zero as complete. For a positive score, check location, laterality, quality, pharmacological and non-pharmacological interventions, and negative impact. |
| `X` | Number scored assessments within the encounter so later rules can retrieve the preceding or following score. |

Anchoring the group matters. Imagine entries at 08:00, 08:04 and 08:08. Each adjacent pair is only four minutes apart. Comparing each entry with the opening time starts a new group at 08:08 and prevents a long chain of entries from becoming one assessment.

### 3. Give each event its clinical context

Consider this illustrative sequence within one encounter.

| Time | Record | How the audit uses it |
| --- | --- | --- |
| 08:00 | Complete assessment, pain score 7 | Baseline for the IV dose |
| 08:10 | IV medication | Starts a follow-up window |
| 08:18 | Infusion record | Adds a separate event to the same timeline |
| 08:30 | Complete assessment, pain score 4 | Follow-up for the IV dose and baseline for the oral dose |
| 08:40 | Oral medication | Starts a different follow-up window |
| 09:25 | Assessment, pain score 2 | Follow-up for the oral dose |

The 08:30 assessment does two jobs. A design that consumed it after the first match would lose the baseline for the second dose. Looking one row ahead would also fail because an infusion record intervenes.

The calculation workbook assigns separate sequences to medications, scores and infusion markers. On `PRECOMBINE`, it sorts by encounter, timestamp and event code. Columns `S:U` carry the latest identifier of each kind forward until the encounter changes. A medication rule can then retrieve the current score and construct the next score’s identifier, however many unrelated rows intervene.

### 4. Fit the calculation to the available machine

I had **no budget for additional software**, a Dell business-class i5 and 32-bit Microsoft Office. Excel supplied the calculation engine and review interface. Outlook handled attachments and delegated tasks.

I split the logic into intermediate columns so each stage could use results from the previous one. The VBA repeatedly calculates a column and writes its results back as values. That reduces the number of live formula dependencies Excel has to maintain. The trade-off is that a saved value no longer explains its own derivation. The unlocked calculation sample retains formulas that make the stages easier to inspect.

| `PRECOMBINE` columns | Purpose |
| --- | --- |
| `P:R` | Identify the event on the current row |
| `S:U` | Carry forward medication, assessment and infusion context |
| `V:Z` | Check assessments around infusion changes and discontinuation |
| `AA:AG` | Check medication baselines, follow-up timing and change in score |
| `AH:AJ` | Look for long intervals between assessments during infusions and across shifts |
| `AK:AM` | Combine messages into completion, timing and effectiveness categories |
| `AN` | Select rows with at least one message for review |

The distinction between policy and screening thresholds matters. For example, the original instructions specify IV follow-up within 30 minutes. The saved rule flags delays above 45 minutes and describes the extra 15 minutes as a grace period. The [ledger](Clinical%20Audit%20Ledger.xlsx) compares the other thresholds with the historical instructions.

### 5. Preserve the reviewer’s judgment

The review workbook separates the original message, the reviewer’s actions and the current display.

- **`DATA2`** holds the imported findings. Each row has a name, encounter identifier and up to three categories of messages.
- **`DATA`** holds comments, category-specific overrides and review timestamps.
- **`REVIEW`** presents the selected event. The manager can move through filtered rows, jump to the next pending item, comment on a finding or override one category while leaving the others intact.

For example, a manager could determine from the chart that a transfer explained an apparent follow-up delay. Overriding the timing flag would replace its displayed message with a dated notice. The original wording would remain in `DATA2`, and an effectiveness finding on the same row would remain available for review.

The return procedure checks for outstanding rows, counts remaining messages by staff member and documentation element, and prepares the approved file for return. Administrative check-in links the final workbook to the same run identifier as the raw, calculation and review files.

In the demonstration workbook, **Receive, Save, Create Score & Approve, and Check-in** are deliberately disabled. Their underlying VBA procedures remain available for inspection.

## Follow one finding through the saved files

You can inspect the example without running macros. Open the workbooks with macros disabled and use the saved values and formulas.

1. In the [calculation workbook](Sample_Pain_Audit_Calculation_Workbook_UNLOCKED.xlsm), open `PRECOMBINE` row **57**. Inspect `AA57` and `AG57`. The first rule questions the age of the prior assessment. The second questions the change in pain score.
2. Read `AL57` and `AM57` for the two messages prepared for the reviewer. `AN57` selects the row once.
3. In the [review workbook](Sample_Audit_Review_File_UNLOCKED.xlsm), find row **18** on `REVIEW`. The timing and effectiveness messages appear side by side in columns F and G. The hidden `DATA2` sheet holds the imported values at the same addresses.
4. Find **Q010** on the ledger’s **Row trace** sheet. For comparison, **Q013** shows two timing rules combined into a single category on one review row.

### What reconciled in the demonstration data

| Stage | Saved result |
| --- | ---: |
| As-needed medication records in the raw export | 108 |
| Medication records after 15 staff exemptions | 93 |
| Scored assessments assembled from 2,469 documentation rows | 641 |
| Infusion markers selected from 103 observations | 28 |
| Combined timeline rows | 762 |
| Distinct rows sent for review | 114 |

The 114 rows contained **2 completion, 101 timing and 37 effectiveness messages** when counted by populated category cell. Twenty-six rows had two categories. All 114 rows matched the review import across the five transferred fields after normalizing empty values and trimming surrounding spaces.

That comparison checks the handoff between workbooks. It does not establish the clinical accuracy of every rule.

## What retrospective review uncovered

Reconstructing the workflow exposed several places where the intended behavior and the surviving artifacts diverge.

- **Assessment completeness.** Two rules, `IRF3` and `PRF3`, look for `PARTIAL` in column 21 of the scores table. That column holds the numeric score. Status is in column 22. The same rules read a single component letter where the accumulated string appears to be intended. A separate comparison found 21 rows outside the saved queue linked to a partial prior assessment. The ledger lists them for retesting. They are not confirmed clinical misses.
- **Measurement.** The sample uses 103 infusion observations as a denominator while 28 infusion markers enter the timeline. The appropriate denominator depends on which events create an assessment obligation. That definition needs to be settled before interpreting the ratio.
- **Review history.** The bulk review control clears individual override timestamps. A revised version should preserve those decisions and record subsequent changes separately.
- **Version differences.** The medication identifier formula in the exported VBA differs from the saved workbook formula. The available files document the design but cannot reproduce the original production run end to end.

My first step in rebuilding this application would be to create synthetic encounters with expected results agreed on by a clinical reviewer. I would start with missing components, tied timestamps, transfers, repeated infusions and events at the exact timing boundaries.

## Repository guide

| File | What to inspect |
| --- | --- |
| [Clinical Audit Ledger.xlsx](Clinical%20Audit%20Ledger.xlsx) | 25 workflow stages, 48 formula steps with VBA line references, review controls, reconciliation checks and candidate retests |
| [Audit_Logic.vba](Audit_Logic.vba) | The main orchestration routine, formula construction, file handling and Outlook handoffs |
| [Sample raw EMR data](Sample_Raw_EMR_Data.xlsx) | The layout of the separate source tables and the test marker |
| [Calculation workbook](Sample_Pain_Audit_Calculation_Workbook_UNLOCKED.xlsm) | Event construction, code mapping, chronological ordering and individual rule formulas |
| [Audit review workbook](Sample_Audit_Review_File_UNLOCKED.xlsm) | The manager’s interface, original findings, action history and embedded workflow procedures |
| [Legacy audit instructions](Pain_Management_Audit_Instructions.md) | Patient selection, historical assessment requirements, manual chart comparison and reporting |

This repository documents a historical implementation. The surviving files are intended for technical inspection and demonstration. They have not been validated for current clinical use.

