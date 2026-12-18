# When the same calcium result changes flags

**A research proposal on laboratory reference intervals in shared electronic medical records**

I first noticed the problem while looking at how our electronic medical record (EMR) displayed results from outside laboratories. A flowsheet put successive measurements on one line, inviting me to read across it as a continuous account of a patient’s condition. The threshold for marking a result “low” could change along that same line.

After decades working in clinical laboratories, I had a second question. When I tried to trace an established reference interval back to its source, it was often difficult to reconstruct who had established it, which population it described, or what evidence supported its continued use. I wanted to know how widespread that experience was.

**When a flag changes, how much can we tell about what changed for the patient, what changed in the laboratory, and what changed in the record?**

I began with a retrospective analysis of 11,382 calcium results from 10 hospital sites sharing an EMR. I left the organization before the proposed multicenter study began. The reference interval provenance assessment below extends that proposal. No participating laboratories have been evaluated under it.

[Explore the Python notebook](2024_Calcium_Data_EDA.ipynb) · [Inspect the SQL](PROD_CA_SQL) · [Jump to the proposed study](#proposed-study)

## Interpretation Whiplash

![Calcium flowsheet showing 7.4 flagged low, 8.6 unflagged and 8.8 flagged low again.](https://github.com/user-attachments/assets/e8ec3315-849f-451c-9771-569af1d79469)

*Figure 1. Three consecutive entries from a single encounter. Calcium rises from 7.4 to 8.6 to 8.8 mg/dL. The “L” disappears at 8.6 and returns at 8.8. The row shows the change in flag but leaves the applicable reference limits out of view.*

What would explain the last two entries? Suppose the lower limit was 8.5 mg/dL for the 8.6 result and 9.0 mg/dL for the 8.8 result. The change in threshold would explain the returning flag. Those limits are illustrative. To establish what happened here, I would retrieve the original reports and compare their intervals with the values and flags received by the EMR.

The project asks what context should travel with a result so that a clinician can make that distinction without leaving the flowsheet.

## What the 2024 data show

The [calcium workbook](CA_2024_DATA.xlsx) contains one row per recorded result. The analysis uses the facility code, recorded ID, numeric result and reported lower and upper limits. Site codes identify care locations in the extract. They do not establish which laboratory or instrument performed each test.

### How often could the choice of interval change the label?

Lower limits ranged from **8.0 to 9.3 mg/dL**. Upper limits ranged from **9.9 to 11.4 mg/dL**. I compared each recorded value with the extremes of those limits, treating equality with a limit as within range.

| Calcium (mg/dL) | Classification across the observed limits | Results | Share |
| --- | --- | ---: | ---: |
| Below 8.0 | Always low | 4,011 | 35.24% |
| 8.0 to below 9.3 | Low or within range | 6,114 | 53.72% |
| 9.3 through 9.9 | Always within range | 924 | 8.12% |
| Above 9.9 through 11.4 | Within range or high | 305 | 2.68% |
| Above 11.4 | Always high | 28 | 0.25% |
| **Total** | | **11,382** | **100%** |

Percentages are rounded independently. The **53.72%** figure measures sensitivity to the choice of lower limit. It does not estimate an error rate. This comparison deliberately spans all observed intervals, including some that may apply to different ages, specimens or methods.

### Did the same value cross a threshold within a record?

A narrower check holds the site, recorded ID and numeric result constant. It asks whether the limits attached to different observations would classify that same value as both low and within range.

| Check | Result |
| --- | ---: |
| Distinct site–ID pairs | 1,201 |
| Pairs with more than one lower limit | 100 |
| Distinct site–ID–value combinations classified both ways | 18 |
| Site–ID pairs represented by those combinations | 12 |
| Sites represented | 4 |

These 12 records are where I would begin a chart and laboratory review. The classifications were reconstructed from the stored limits. The extract does not show which flags a clinician saw, whether an alert fired, or whether a treatment decision changed. The SQL selects an encounter identifier, so I count site–ID pairs rather than assuming each ID represents a unique patient.

<details>
<summary>Reproduce the two descriptive checks in Python</summary>

Run this from the repository root with pandas and openpyxl installed. The code reads the supplied workbook and prints aggregate counts only.

```python
import pandas as pd

df = pd.read_excel("CA_2024_DATA.xlsx", sheet_name="Report 1", usecols="A:H")
df = df.dropna(how="all")
keys = ["FAC_CODE", "ID"]
assert df[keys + ["VALUE", "LL", "UL"]].notna().all().all()
assert (df.LL < df.UL).all()

a, b = df.LL.min(), df.LL.max()
c, d = df.UL.min(), df.UL.max()
assert a <= b <= c <= d
v = df.VALUE
print([int(mask.sum()) for mask in (
    v < a, (v >= a) & (v < b), (v >= b) & (v <= c),
    (v > c) & (v <= d), v > d
)])  # [4011, 6114, 924, 305, 28]

limits = df.groupby(keys).LL.nunique()
print(len(limits), (limits > 1).sum())  # 1201, 100

flags = df.assign(low=v < df.LL, inside=v.between(df.LL, df.UL))
groups = flags.groupby(keys + ["VALUE"])[["low", "inside"]].any()
both = groups[groups.low & groups.inside].reset_index()
print(len(both), len(both[keys].drop_duplicates()), both.FAC_CODE.nunique())
# 18, 12, 4
```

</details>

## Three ways to put a result in context

The original notebook explores three scales under the name **Triple-Z**. Each uses a different denominator. Only the first uses an observed standard deviation.

| Scale | Calculation for result x | Interpretation and limitation |
| --- | --- | --- |
| Cohort score, Z-pop | (x − pooled mean) / pooled SD | Describes where a result falls among observed tests. One site contributes 6,100 of 11,382 results, and frequently tested individuals contribute repeatedly. This distribution cannot establish healthy physiology. |
| Interval score, Z-lim | (x − interval midpoint) / ((upper − lower) / 4) | Maps the stated limits to −2 and +2. Treating that scale as a statistical z-score assumes a symmetric interval spanning four SDs. The transformation alone cannot establish that assumption. |
| Tolerance comparison, Z-CLIA | (x − pooled mean) / 0.5 mg/dL | The notebook halves the total-calcium proficiency-testing tolerance of ±1.0 mg/dL. That divisor is an exploratory convention. It is neither an observed SD nor a clinical decision threshold. |

The [routine chemistry proficiency-testing criterion](https://www.law.cornell.edu/cfr/text/42/493.931) evaluates agreement with a target value. The notebook centers its comparison on the cohort mean. It therefore cannot determine regulatory compliance. Z-pop and Z-CLIA also share the same numerator, so their agreement provides no independent validation.

### How the choice of scale changes the picture

![Ten site panels comparing calcium distributions on the pooled cohort, tolerance and local interval scales. The local median is near zero at PNW-1 and below minus four at TX-1.](https://github.com/user-attachments/assets/8462ae9b-884d-4f95-b724-d37b21d8284a)

*Figure 2. Each panel shows the same site’s results three ways. At TX-1, the median sits close to the pooled mean on the blue scale but well below the local lower limit on the red scale. At PNW-1, the red median sits near the interval midpoint. The dashed lines at ±2 mark reference limits only for the red scale.*

The original legend uses “Biological Truth” for blue and “Regulatory Limit” for green. I would now call them **observed cohort** and **tolerance-based comparison**. The contrast between sites is a reason to investigate patient mix, methods and interval selection before drawing conclusions about laboratory quality.

Mapping every laboratory’s limits to the same two numbers makes displays look consistent by construction. The research question is whether that transformation helps people interpret comparable results more accurately.

## Proposed study

I would begin with calcium and expand to other comprehensive metabolic panel (CMP) analytes only after defining appropriate comparisons for each. The original proposal focused on between-laboratory variation, repeatability and platform effects. The expanded design adds two questions about the evidence behind each interval and the people reading the results.

### 1. Trace each reference interval to its source

The unit of review would be **one version of an interval for a specific analyte, specimen, method and patient group at a performing laboratory**. A single laboratory might contribute several legitimate intervals. Historical versions matter because the interval in use today may differ from the one attached to a result in 2024.

| Evidence requested | Question it answers |
| --- | --- |
| Original publication, manufacturer insert, local study or transferred interval | Where did the limits originate? |
| Adoption date, effective dates, approving role and archived versions | Which interval was in force when the result was issued? |
| Reference population, selection criteria and sample size | Whom did the original interval describe? |
| Age, sex and other partitions, including pediatric age boundaries | Which rule selected this interval for this patient? |
| Specimen, units, assay, instrument and reagent history | Is the original evidence applicable to the current measurement process? |
| Local establishment or verification records, acceptance criteria and findings | What supported adoption at this laboratory? |
| Method changes, subsequent reviews and documented decisions | What supported retaining or revising the interval over time? |
| Laboratory system mapping, interface messages and receiving EMR display | Did the intended limits, units and flags survive transmission? |

Two reviewers would independently classify each field as **documented**, **partially documented**, **not located**, or **not applicable**, record the evidence source and resolve disagreements. A record that could not be located would remain distinct from evidence that a step was never performed.

The primary measure would be the proportion of eligible interval versions with a traceable source, an applicable population and documented local support. I would report each component separately, along with the number of laboratories approached, participating and unable to supply historical records. The [CLSI EP28 guidance](https://clsi.org/shop/standards/ep28/) provides a framework for distinguishing establishment, transfer and verification.

### 2. Separate measurement differences from interval differences

For matched patient profiles, apply each eligible interval to the **same numeric value**. This isolates disagreement attributable to the limits. Then compare participating laboratories’ measurements of common blinded material at several concentrations, including values near the limits. Confirm that the material behaves comparably to patient specimens across the methods being studied before generalizing those results.

The primary comparison would be the proportion of paired classifications that disagree under each condition. Report the absolute measurement differences in native units alongside the classifications. A direct comparison of raw and standardized standard deviations would mix different units.

### 3. Assess repeatability and platform effects

The original design proposed ten rounds of blinded testing. Record instrument, reagent lot, calibration changes and interval version for each round. Estimate within-laboratory variation separately from between-laboratory variation and examine whether offsets cluster by platform or method.

For the retrospective analysis, repeat the comparisons with equal site weighting and with one observation per encounter. Account for repeated measurements within encounters and report uncertainty. Where age, specimen or method cannot be established, report the comparison as unresolved.

### 4. Test whether added context helps the reader

Use simulated flowsheets to compare the existing display with one that shows the originating laboratory, the applicable interval and a marker when either changes. Ask clinicians to identify whether the value changed, the threshold changed, or both. Measure interpretation accuracy and time to answer.

A separate outcomes study would be needed to investigate calcium administration, alert fatigue or delayed care. It would require actual display or alert records, treatment timing, relevant clinical context and review of alternative explanations. The current files cannot establish that a flag caused an infusion or that withholding treatment represented a missed intervention.

## Repository guide

| Artifact | Role |
| --- | --- |
| [SQL extraction example](PROD_CA_SQL) | Shows encounter selection, result values, timestamps and lower and upper limits. Requires the original reporting environment. |
| [Calcium workbook](CA_2024_DATA.xlsx) | Source for the aggregate checks above. |
| [Exploratory notebook](2024_Calcium_Data_EDA.ipynb) | Original classification logic, plots and three scaling approaches. Some figure labels express the initial hypotheses more strongly than the evidence supports. The flag-count heatmap counts distinct thresholds, not independent laboratories. |
| [Bio-Rad comparison report](BioRad_World_Wide%20Jun-2024.pdf) | Background for investigating method and platform differences. |
| [CLIA statistics](March%202024%20CLIA%20Stats.pdf), [laboratory registry](2024-laboratory-registry.pdf) and [deficiency summary](2024-clia-top-10-deficiencies.pdf) | Regulatory background. These documents do not establish the provenance of any interval in the extract. |
| [Reading list](links.md) | Background literature on interpretation, documentation and alerts. |

The practical question I would take back to the flowsheet is simple. **If the number rises and the flag changes to low, can the clinician see why?**
