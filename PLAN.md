# Plan

## Scope

- Unit of triage: one report plus its 5 nearest past reports. Spike months stay a filter in code.
- Main pool: Malfunction reports that the team's severity model scores as Death or Injury
  (11,202 of 320,798 in a 10% test sample, 3.5%).
- Order: an honest evaluation first, then a small public demo.

## Why a reading step

A similarity score says two texts look alike, not that they describe the same failure. In the team project,
only 47.6% of all-code queries had a top-5 neighbor sharing a device-problem code, and about 1 in 10 hits
was a near-copy. In a manual review of 100 flagged Malfunction reports, about half described patient harm.

## Model questions (neutral option names, meaning in the definitions)

| Question | Type | Options |
| --- | --- | --- |
| harm | choice | A serious harm, B minor harm, C extra procedure with no stated injury, D no patient effect, E unclear |
| same_failure_k (k = 1..5) | yes/no | Past report k describes the same device failure, not just similar wording |
| route | choice | A compare with past cases, B log only, C not enough information, D harm not caused by the device |

## What stays in code

Spike flags, batch-filing checks, recall date windows, the severity cutoff and near-copy removal.
Decision models are weak at counting and date comparison, so none of that moves into the model.

## Evaluation

- Labels: the existing 100 reviewed reports are the tuning set. A new set of about 100 reports, labeled by a
  person without seeing any model output, is the held-out test set.
- Lineup: severity score alone, logistic regression on BGE embeddings, Jev, and one frontier model with structured output.
- Pass/fail: Jev beats the severity score by at least 10 points of serious-harm recall at the same queue size.
- Headline: review workload needed to reach 90% serious-harm recall, with an interval (the test set holds few serious cases).
- Name check: swap option letters and definitions and measure how often answers flip.
- Same-failure check: shared problem codes as weak labels for about 10,500 query-neighbor pairs.

## Risks

- Valid-looking wrong answers: the model never closes a case.
- Prompt injection: narratives are manufacturer-written text, passed as data.
- Vendor claims: speed and accuracy figures come mostly from the vendor; only this evaluation counts.
- Reproducibility: hosted model with no public weights; record the model version and save raw responses.

## Cost

Jev lists $0.042 per million input tokens. At an assumed ~2,500 tokens per case, the 100-report test costs about
$0.01 and all 11,202 flagged reports about $1.20.
