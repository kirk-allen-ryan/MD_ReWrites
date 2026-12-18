# Enterprise Quality Spackle

> **Four singles can equal a home run.**

A rehabilitation manager working between patient appointments had to interpret a department-wide billing report on a 15-inch laptop. To answer a therapist’s most basic question, *What do I need to fix?*, the manager had to scroll across a wide table, decode combinations of colors, match dates to encounters and sort the findings by hand.

I built an Excel VBA workflow that turned those findings into individual worklists for more than 20 therapists. The headquarters team continued to maintain the reporting logic. Therapists received their own items through Outlook, and the manager retained the exceptions that needed attention.

The manager reported **roughly three times as much capacity for patient appointments** after the change. Our site completed a corporate cleanup effort in **less than a week**. We used software the organization already licensed.

[Inspect the VBA workflow](KRAKEN_SLAYER_VBA) · [See the original report](https://github.com/user-attachments/assets/9ca736b5-197e-4b43-a3fd-04873e5b2151) · [View the project video](spackle_movie.mp4)

## The Kraken

Physical, occupational and speech-language therapy can involve dozens of visits over several months. An order can expire, a plan of care can go unsigned, or a missing note can hold up billing. Finding those problems requires connecting information recorded at different times and in different parts of the medical record.

A three-person headquarters team built a report to do that work. We called it **the Kraken**. It brought together approximately 400 data elements, 200 calculated variables and 68 formatting rules. The [SQL queries](HQ_SQL_KRAKEN) and [calculation examples](HQ_VARIABLES_KRAKEN.md) in this repository document the headquarters team’s work. My contribution begins with the Excel export.

### What the manager had to remember

Imagine finding a highlighted date at the far right of the report. To act on it, you need to know which encounter it belongs to, which therapy discipline the column represents, what the color means in combination with the other cells, and who can correct it. On a small screen, scrolling to answer one question can hide the answer to another.

Now imagine returning to that row after stepping away to see a patient.

![Wide rehabilitation report showing the columns the manager had to navigate](https://github.com/user-attachments/assets/9ca736b5-197e-4b43-a3fd-04873e5b2151)

The department depended on one person to reconstruct that context for everyone. When the manager was away, the queue slowed down. Giving every therapist the same report would have spread the decoding work across the department.

I kept the existing report and changed how its findings reached people. That decision left the enterprise team’s investment intact and let us address four smaller problems locally.

## The four singles

### 1. Translate the colors once

The export already carried useful information in its cell fills and font colors. I used VBA to read those properties alongside the values in specific columns. A therapist could then read a short description of the issue without consulting the report legend.

For example, these are three checks in the occupational therapy section of the [decoder](KRAKEN_SLAYER_VBA#L221-L283).

| Signal in the export | Meaning recorded in the worklist |
| --- | --- |
| Pale yellow fill in column 10 | Plan-of-care documentation date or time is missing. |
| Red text in column 12 or 15 | The plan of care has not been forwarded. |
| Yellow fill in column 15 together with blue text in column 2 | The plan of care has not been signed. |

The same column can carry information in both its **font** and its **fill**. Reading only the cell value would lose both signals.

![Examples of plain-language findings produced from report formatting](https://github.com/user-attachments/assets/d2471a24-3ac9-424c-b9ee-c39f2c53772b)

### 2. Separate issues that happen to share a row

One encounter can have several outstanding problems. A missing note and an unsigned plan of care may require different actions, even when they appear on the same line of the report.

The decoder evaluates each applicable condition independently. Each match adds a record to a master table with the encounter identifier, issue description, timestamp and discipline where available. Subsequent routines fill in ownership and clinical context.

That changed how the team could organize a cleanup. Someone handling unsigned plans could work through that issue across encounters without repeatedly decoding every other condition on each row.

### 3. Put routine work in the right hands

The workflow checks assigned owners against a staff key. If the listed therapist is inactive, the item returns to the manager for reassignment. A status field then separates the work into three paths.

| Status | What happens next |
| --- | --- |
| `Hold` | Keep an unflagged record without an automatic discharge value out of distribution. |
| `Stay` | Retain an item assigned to the manager, including work redirected from inactive staff. |
| `Send` | Include the item in the assigned therapist’s worklist. |

The distribution routine builds an Excel attachment for each active owner with eligible items and sends it through Outlook. A testing option redirects delivery to a designated address.

The email also invites the therapist to question the result. The person closest to the encounter may know something the export cannot show.

![Individual worklist prepared for distribution](https://github.com/user-attachments/assets/ade0af23-14ba-42be-8827-dc48f631c301)

### 4. Remember what happened between reports

A recurring report can surface the same problem every day. Treating every appearance as new work makes it harder to see what changed and easier to ignore the next alert.

The master table preserves ownership, status and timestamps across runs. The VBA compares incoming records with previously tracked items, removes duplicate rows, updates inactive owners and marks encounters as resolved when they disappear from the source report.

This gave the team a shared record of outstanding work. It also made it possible to distinguish a duplicate record from a reminder about an unresolved issue. The distribution routine includes both `Send` and `Sent` rows, so an open item can appear again.

![Master table used to track rehabilitation billing issues across reporting cycles](https://github.com/user-attachments/assets/7d35433c-0c3f-407b-ad2d-697e3a739d1c)

## What changed for the department

| Before | After |
| --- | --- |
| The manager interpreted and sorted the department’s findings. | More than 20 therapists received individual lists of items they could address. |
| Several problems could be buried in one color-coded row. | The team could group similar problems and work through them together. |
| Routine follow-up depended on the manager’s availability. | Therapists could act directly while the manager handled exceptions. |

The most meaningful result for the manager was getting time back to see patients. The reported threefold increase refers to **available appointment capacity**. We did not measure a corresponding increase in completed visits or revenue. The cleanup time describes one site’s experience. The repository does not include scheduling or billing records for independent verification.

## Engineering trade-offs

Using the export let us change the local workflow without waiting for a redesign of the headquarters report. It also made the report layout part of the interface.

| Dependency | Risk | What I would check before adapting the workflow |
| --- | --- | --- |
| Column positions and RGB values | A formatting change could silently change the meaning of a flag. | Verify the expected layout and run known examples through the decoder before distribution. |
| Encounter disappearance | A partial export could make open work appear resolved. | Confirm report scope and completeness before closing items. |
| Repeat distribution | Previously sent items can reappear in a therapist’s queue. | Agree on reminder intervals and distinguish new items from outstanding ones. |
| Staff assignments and email | An outdated mapping could route sensitive work to the wrong recipient. | Validate the staff key and test delivery with synthetic records in an approved environment. |

## Guide to the implementation

The [main procedure](KRAKEN_SLAYER_VBA#L465-L473) shows the order of operations. These are the most useful places to start a code review.

| Question | Source |
| --- | --- |
| How does the enterprise report derive its classifications? | Headquarters [SQL](HQ_SQL_KRAKEN) and [calculation variables](HQ_VARIABLES_KRAKEN.md) |
| How does one source row become several work items? | [Formatting checks and record creation](KRAKEN_SLAYER_VBA#L194-L463) |
| How are missing details filled in? | [CompleteMasterRows, imputeDiscipline and imputeLastCE](KRAKEN_SLAYER_VBA#L525-L927) |
| What carries over between runs? | [Duplicate checks, ownership and status updates](KRAKEN_SLAYER_VBA#L928-L1204) |
| How does the process infer resolution? | [markResolvedFINs](KRAKEN_SLAYER_VBA#L1205-L1316) |
| How are individual worklists delivered? | [SendDistributionLists](KRAKEN_SLAYER_VBA#L1317) |

<details>
<summary>Original report design and supporting screenshots</summary>

- [Integrated queries](https://github.com/user-attachments/assets/f08ebdc8-0161-4c1d-ab1b-a507eb1cb2c5)
- [Calculated variables](https://github.com/user-attachments/assets/72d021c5-f03b-4aff-8efc-aac33205532b) and [an example of nested logic](https://github.com/user-attachments/assets/bca63865-f004-43e6-bcf5-f15d8be2d52b)
- [Formatting rules](https://github.com/user-attachments/assets/baf08218-9ff1-4593-a425-410419880413) and [the color legend](https://github.com/user-attachments/assets/f517b96c-bb0e-48cb-bccf-76de44bd1eb0)
- [Report layout](https://github.com/user-attachments/assets/7504edee-5f66-4996-8644-4eca8ef136be) and [frontline viewing constraints](https://github.com/user-attachments/assets/86769b7e-b482-4101-ab6d-65c50ecfe73d)

</details>

This repository documents a historical implementation. It omits the working master workbook, staff directory and production exports. The VBA includes live Outlook sending and file operations. Review it as source code before considering any use with organizational data.

## Why I call it Spackle

When a team asks for another tool, I like to start by watching someone use the tools they already have. Where do they lose their place? What do they have to remember? Which decisions actually need their expertise?

In this case, the manager was spending clinical time carrying information from one screen to the people who could act on it. Translating the flags, separating the issues, assigning the work and remembering prior decisions each removed a small part of that burden. Together, they changed who had time to see patients.

[Related video: The Hidden Swiss Army Knife](https://youtu.be/u3vxyO36KzA)
