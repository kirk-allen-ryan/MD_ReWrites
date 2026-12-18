# Candid_ATE

**Candid Applicant Talent Evaluation**

*How much of what we measure in hiring is the ability to document a career?*

A hospital needs someone to fix a monthly audit. A candidate has already solved a similar problem. The hospital advertises for a data analyst with five years of Python. The candidate built the solution in Excel and never held the title. They read the posting and move on.

Neither party learns how close they came.

Candid_ATE proposes a way for those two people to find each other. A candidate spends a few hours walking an interviewer through real work, answering challenges and demonstrating what they can do. An employer describes a problem, the conditions under which it must be solved and what success would look like. Each gets a chance to decide whether a conversation is worth having.

> **Project status — Design proposal.** This README describes an assessment protocol and a pilot to test it. No assessment service, verified credential, matching engine or validated hiring instrument is available here.

**Candidates contribute time and evidence. Employers pay for the service.** Candidates would have free access to their profiles, corrections, exports and sharing controls. No paid visibility or placement.

## Where the question came from

While working on a retrospective study of postoperative pain, I began to wonder how much of the pattern in the data reflected a patient's experience and how much reflected the frequency with which someone had documented it.

Later, working through my own employment history with an AI interviewer, I recognized a familiar measurement problem. A résumé could tell you that I automated an audit. It took a conversation about the people being audited to explain why I cared about changing the sampling method in the first place.

That conversation also exposed the limits of the approach. A file can demonstrate that a tool exists while leaving its authorship, adoption and impact unresolved. A friendly interviewer can help someone tell a better story and then mistake that improvement for stronger evidence.

Those observations inspired Candid_ATE. They give us a hypothesis to test.

## One introduction, two interviews

The underscore separates **Candid** from **ATE**, short for *Applicant Talent Evaluation*. Together they spell *candidate*. **Cate** is the working name for the AI interviewer.

| Candidate interview | Employer interview |
| --- | --- |
| Show me a piece of work that changed how someone did their job. | Walk me through the last time this problem occurred. |
| Which decisions were yours? Who else made the result possible? | Who owns the outcome? Who can authorize a change? |
| What failed, and what did you change afterward? | What have you tried? What prevented it from working? |
| Which parts could you demonstrate with unfamiliar inputs? | What would count as convincing evidence of competence? |
| What conditions helped you do your best work? | What access, tools, supervision and time will you provide? |

The candidate receives a **Candid Profile**. The employer receives a **Candid Brief**. An opt-in **Candid Exchange** would introduce people on the strength of specific evidence relevant to the brief.

```mermaid
flowchart TD
    A[Candidate selects work samples] --> B[Private interview and demonstrations]
    B --> C[Candidate reviews evidence and corrections]
    C --> D[Approved profile]
    E[Employer describes a problem] --> F[Manager confirms requirements and working conditions]
    F --> G[Role brief]
    D --> H[Compare requirements with authorized evidence]
    G --> H
    H --> I[Candidate reviews opportunity and approves disclosure]
    I --> J[Director receives evidence and open questions]
    J --> K[Focused human interview]
```

## What a director would see

The following fictional example illustrates the proposed output. All figures are illustrative.

> **Employer need**  
> A quality team spends two days each month comparing records by hand. It wants every eligible record checked, exceptions explained and the process handed over to a second analyst. The source system cannot be changed.
>
> **Reason for an introduction**  
> The candidate supplied a workbook that identifies exceptions and demonstrated how duplicate records can change an audit denominator. They explained how a supervisor could trace a flag back to its source. The claimed time savings and long-term handoff remain unconfirmed.
>
> **Question worth spending interview time on**  
> The source system changes an event code on the 15th of the month. How would you detect the change, recover the affected records and tell the manager which conclusions still hold?

### Evidence behind the summary

| Claim | Evidence available | What remains open |
| --- | --- | --- |
| The workbook flags exceptions. | A reviewer reproduced the expected flags on a synthetic test file. | Performance on the original production dataset. |
| The candidate designed the matching logic. | The candidate explained the code and corrected an unfamiliar duplicate-record case under observation. | Original authorship and collaborators' contributions. |
| The process saved 16 staff hours a month. | Candidate account only. | Baseline, ongoing review time and independent confirmation. |
| A second analyst maintained it. | Candidate supplied a handoff guide. | Whether another analyst used it successfully. |

The director can inspect why each statement appears. The candidate can see exactly what the director received. The hiring team can start with the unresolved question.

## How the assessment would work

A candidate could complete the investigation over several sessions. The pilot would test how much can be learned in a half day and whether the additional evidence justifies the burden. Candidates could update individual claims as their work changes and reuse current evidence across employers.

### 1. Bring the work

Candidates could bring a personal computer to an assessment center or submit selected material remotely. Examples include spreadsheets, source code, photographs, diagrams, publications, training materials and prototypes.

For each item, Cate asks who created it, what the candidate contributed, what changed after deployment and what a reviewer has permission to inspect. A prototype, a production deployment and a measured outcome are three separate claims.

Only authorized material enters the review environment. Intake would include isolated file handling, malware checks and review for confidential information. Reviewers should never need patient records, credentials, restricted source code or unrestricted access to a personal device. Synthetic examples, reconstructions and live demonstrations offer alternatives where original evidence cannot be shared.

### 2. Follow the details

Cate starts with common job-relevant questions, then follows the candidate's answers into specific decisions. The interviewer can return to an earlier statement when new evidence changes its meaning.

Suppose a candidate says, “I automated the whole audit.”

- Which step still required a person?
- Show where the calculation decides whether a record belongs in the denominator.
- What happened the first time two records had the same timestamp?
- You mentioned a supervisor who validated the results. How did you divide the work?
- If I remove this input column, what should fail first?

Candidates can explain a discrepancy, amend a claim or decline to discuss protected material. A refusal to disclose confidential work, a missing artifact or an absence of volunteered failures establishes no finding of dishonesty.

### 3. Establish independent capability

For selected tasks, a human proctor would verify identity and supervise a managed workstation supplied by the assessment provider. Personal devices stay outside the controlled task. The candidate can inspect approved copies of their evidence and use the references, assistive technology and tools specified in advance. Generative AI is unavailable during the independent exercise.

The proctor records the conditions, interruptions and exceptions. A domain reviewer evaluates the work. The proctor can attest to what was observed during the session. Historical authorship remains a separate question.

Remote and accessible alternatives should be available. Each record describes the conditions actually observed. Employers should require supervised evidence only where it serves a documented job need.

### 4. Put AI in the room

Give the candidate a comparable problem with access to a documented set of AI tools. Observe what they delegate, what they check and what they decide to deliver.

For example, supply an AI-generated analysis that silently drops patients with no recorded follow-up. Does the candidate notice? Can they explain the effect, repair the analysis and communicate the remaining uncertainty?

Report independent and assisted performance separately. Use comparable tasks, vary their order across participants and account for practice effects before attributing any difference to AI. For some jobs, deciding when to distrust a plausible result may be the most useful observation of the day.

### 5. Reconcile, review and release

A reviewer reconciles the interview, work samples, demonstrations and authorized references. The candidate receives the draft, evidence links and outstanding questions. They can correct factual errors, request a second review and attach a response to disputed findings.

The candidate controls release. Each shared version states its scope and any required areas left unassessed. A candidate may withhold a report. Neither party may silently edit a signed assessment while retaining its original attestation.

For a detailed discussion of applicant protections, factual reconciliation,
observed candor, the preservation of disagreement, and the independent
value of assessment to the applicant, see
[The Right of Reply](Right_of_Reply.md).

## What the system can responsibly say

Each material claim would carry a source, date, scope, reviewer and verification status. Several types of evidence may support one claim. A conflict remains visible until resolved.

| Evidence status | Meaning |
| --- | --- |
| Independently verified | An authoritative source confirms the stated fact within a defined scope. |
| Demonstrated | A reviewer observed the candidate perform a specified task under recorded conditions. |
| Artifact-supported | A work sample supports part of the claim. |
| Corroborated | An identified participant independently confirmed the relevant detail. |
| Self-reported | The candidate supplied the account. |
| Disputed | Available accounts or records materially conflict. |
| Unresolved | The available evidence cannot answer the question. |

These categories describe sources and limits. They do not form a point scale. A publication can verify authorship without establishing who designed the analysis. A live demonstration can establish present ability without proving historical responsibility.

### Candor, curiosity and judgment

The interviewer can document that a candidate corrected an overstated result, credited a colleague, pursued an unexpected connection or changed course after testing an assumption. Where relevant, the profile should show the example and allow a reviewer to challenge the interpretation.

There is no proposed honesty score. Humor, literary interests and conversational style may enrich the interview. They should stay out of hiring criteria unless a specific work task makes a related capability relevant. The same standard applies to candidates who tell a wonderful story and those who prefer to show a working file.

## A second reviewer should be able to disagree

A clean review session would receive the same authorized evidence, task definitions and evaluation criteria, with the first evaluator's conclusions withheld. An independent reviewer or a different model would reconstruct the findings. The comparison should expose unsupported inferences, omitted evidence and substantive disagreements.

The proposed portable package would include the following records.

- A human-readable report and a machine-readable record of claims and evidence.
- Scope of consent, access restrictions, assessment dates and expiration or review dates.
- Artifact identifiers and cryptographic hashes for permitted evidence.
- Interview protocol, task versions, allowed tools, model versions and scoring criteria.
- Proctor observations, reviewer decisions, candidate corrections and unresolved disputes.
- An issuing organization's digital signature over the versioned record.

A signature identifies the issuer and allows a recipient to detect changes. It cannot make a claim true. Independent review tests whether the conclusions hold up. Identical wording across sessions is unnecessary.

## The employer has homework

Before a search begins, the hiring manager would approve a brief that identifies the problem, the first deliverable, authority, constraints, compensation, schedule, travel, support and criteria for success.

For every proposed requirement, Cate asks what would go wrong if it were missing. A mandatory credential stays mandatory. A preferred tool may give way to a demonstration of the underlying skill if the employer confirms that training is feasible.

The matching process would return a small set of possible introductions, each with relevant evidence, gaps and questions for both parties. Candidates would see the employer's brief and decide whether to proceed. Hiring decisions remain with people. The pilot would make no automatic rejections.

## Who pays and who gets to see what

Employers would fund assessments through search fees, subscriptions or sponsored verification. A pilot should measure the cost of proctoring, accommodations, human review, secure storage, compute and appeals before setting prices. Commercial staff would have no authority to alter findings.

**The investigative conversation stays private.** Employers receive only the version authorized for that opportunity. The design requires purpose-specific consent, access logs, retention limits, correction and deletion procedures, and a way to withdraw future sharing. Revocation cannot retrieve copies already delivered, a limitation candidates must understand before release.

Participation in future searches requires separate consent. Private interview material would be excluded from model training and unrelated reuse. A public repository should contain only synthetic examples and material explicitly cleared for publication.

## First pilot — clinical informatics

Start with one occupation, one synthetic audit problem and two equivalent task variants. The first deliverable should be a test another team can repeat.

**Primary question** — With the same review time, can a hiring director identify more relevant demonstrated capabilities and fewer unsupported claims using a Candid Profile than with a résumé alone?

1. Ask working clinical informatics leaders to define the role and success criteria before seeing candidates.
2. Recruit consenting volunteers with varied career paths. Include people who cannot share historic work products.
3. Prepare a résumé and a Candid Profile for each volunteer. Give separate reviewers one version per candidate and randomize assignments.
4. Have reviewers identify supported skills, remaining uncertainties and whom they would interview. Record time and reasons.
5. Compare their judgments with a separate, previously unseen work sample scored by domain experts who have seen neither profile nor résumé.
6. Repeat a subset of assessments in clean sessions. Publish disagreement rates, failure examples and candidate corrections in aggregate.

| Question | Measure |
| --- | --- |
| Does the profile reveal overlooked ability? | Candidates who perform well on the independent task but are missed by each review method |
| Does it reward persuasive storytelling? | Unsupported claims accepted by reviewers and performance on the independent task |
| Can findings be reproduced? | Agreement on individual claims and reasons for disagreement |
| Is the process accessible? | Completion, withdrawals, accommodation issues and time burden |
| Is it worth the investment? | Candidate hours, employer review time, cost per assessment and reuse across searches |

A longer report that raises reviewer confidence without improving accuracy would count against the proposal. So would a process that routinely loses capable candidates because the assessment takes too long. The first pilot cannot establish long-term job performance or retention. Those questions require follow-up research.

### Proposed build order

- [ ] Publish a synthetic audit dataset, task variants and independent scoring guide.
- [ ] Define the claim record, evidence manifest and employer brief.
- [ ] Produce a sample profile with a disputed claim, correction and release history.
- [ ] Test blind reassessment with independent human and AI reviewers.
- [ ] Run a consent-based pilot outside live hiring decisions.
- [ ] Publish results, including failures, before building a searchable talent pool.

## Contributing

Useful contributions include assessment scenarios, ways to challenge an unsupported claim, accessible alternatives to supervised tasks and examples where a résumé already gives a reviewer everything they need.

Please use synthetic material in public discussions. Keep applicant records, employer-confidential files and personal interview transcripts out of issues and pull requests.

The most useful early result may be discovering which questions a hiring director can safely stop asking, and which ones finally deserve the time.


## Project documentation

| Document | Description |
| --- | --- |
| [The Right of Reply](Right_of_Reply.md) | Applicant protections, procedural fairness, professional reflection and the preservation of disagreement. |
| [Sample Candidate Assessment](Sample_Candidate_Assessment.md) | An exploratory assessment of an actual candidate, including examination of professional evidence, adverse findings, the applicant's response and supplemental conclusions. |
