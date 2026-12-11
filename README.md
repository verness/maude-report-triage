# MAUDE report triage with a decision model

Can a small, fast decision model help a device-safety reviewer decide which FDA adverse-event reports deserve a side-by-side look with similar past cases?

**Status:** planning. No results yet. See [PLAN.md](PLAN.md).

## Background

This is a follow-up to a team project for DSAN 6000 (Big Data, Georgetown University, Fall 2026) by
Yi-Ting Chin, Jiayuan Gong, Vinny Turtora and Younghoon Kim. That project built a Spark pipeline over all
~26.8M FDA MAUDE medical device reports (1991-2026) for spike detection, severity classification and
similar-report search. This repo is Yi-Ting Chin's independent extension; the team's findings it builds on
are credited where used.

## The idea

1. Code flags a report: the severity model reads a Malfunction report as Death or Injury, or the report falls in a spike month.
2. Similarity search finds its 5 nearest past reports, and exact near-copies are dropped.
3. A decision model reads the report next to those neighbors and returns probabilities for: harm category, whether each neighbor shows the same failure, and a route (compare / log only / not enough information / not the device).
4. People review every "compare" case and a random sample of the rest. The model only orders the queue.

All counting, thresholds and dates stay in code. The model only makes the reading call.

## The test

Jev ([TypeSafe AI](https://vercel.com/ai-gateway/models/typesafe-ai/jev.md)) is compared against a no-LLM baseline
(the severity score), logistic regression on sentence embeddings, and a frontier model, on reports labeled by hand.
The headline measure is how many reports a reviewer must read to catch 90% of serious-harm cases.

## Data

openFDA MAUDE device adverse event reports, public data from the U.S. FDA. Only small samples are committed.
