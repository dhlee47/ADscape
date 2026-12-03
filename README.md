# ADscape

**Every Alzheimer's clinical trial on ClinicalTrials.gov, classified by drug mechanism by an
LLM pipeline, with a curator agent that proposes new mechanism categories the taxonomy is
missing — and a dashboard to read the result.**

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Store](https://img.shields.io/badge/store-SQLite-003B57)
![Trials](https://img.shields.io/badge/trials-4%2C227%20classified-brightgreen)
![Models](https://img.shields.io/badge/LLM-Haiku%20%2B%20Sonnet-orange)
![Dashboard](https://img.shields.io/badge/dashboard-live-success)

### ▶ **[Open the live dashboards](https://dhlee47.github.io/ADscape/)**

[Landscape view](https://dhlee47.github.io/ADscape/landscape.html) — the state of the field by
mechanism, phase, sponsor and year.
[Operations view](https://dhlee47.github.io/ADscape/ops.html) — is the pipeline itself
trustworthy right now.

[Who it's for](#who-its-for) · [The real question](#the-real-question) · [How it works](#how-it-works) ·
[Results](#results) · [How it was evaluated](#how-it-was-evaluated) · [Data](#data-and-example-output) ·
[Limits](#limits-and-non-goals) · [For developers](#for-developers)

---

## Who it's for

One person who wants to see what the Alzheimer's therapeutic pipeline is actually doing —
which mechanisms are being tested, by whom, at what phase, and what happened when trials
stopped — without reading 4,227 registry entries.

It was built as a working study of **agentic LLM patterns** in a domain where the author can
personally judge whether an answer is right: per-item classification, a curator loop with a
human in the way, and an eval designed to be failable.

## The real question

Alzforum already maintains an expert-curated database of AD therapeutics classified by
mechanism, and does it better than a solo LLM pipeline will. Building a worse copy of it would
be pointless, so that is not the goal.

**Alzforum is the eval oracle, not the competitor.** The question worth asking is the one a
hand-curated database cannot ask about itself:

> Can an agent notice an emerging mechanism in the data *before* anyone has hand-curated it?

That is what the curator agent exists to test, and [the eval below](#2-the-curator-agent-leave-one-out-eval)
is how it was tested.

## How it works

```
ClinicalTrials.gov API v2
        │  backfill, cursor-paginated
        ▼
   ingest.py ──────────────▶  SQLite  (schema.sql)
                                 │
   classify.py          Haiku, per trial      → mechanism bucket + confidence + rationale
   classify_target.py   Haiku, per drug name  → druggable target (cached by name)
   classify_endpoints.py Haiku, per outcome   → endpoint category
                                 │
   curator_agent.py     Sonnet, batched       → proposes NEW taxonomy buckets
                                 │             (writes proposals; never edits the taxonomy)
   review_proposal.py   human accept/reject   → merges, then reclassifies just that evidence
                                 │
   generate_dashboard_data.py ──▶ docs/data/*.json ──▶ static HTML + Chart.js (GitHub Pages)
```

Four design decisions worth naming:

**Classification is per-item and cheap; curation is batched and expensive.** Haiku classifies
each trial against a fixed taxonomy. Sonnet runs over the accumulated *failures* — the
unclassified and low-confidence items — because clustering by underlying mechanism rather than
surface keyword is a judgement call worth paying for, and it runs once, not 4,227 times.

**The curator can never edit the taxonomy.** It writes to a `taxonomy_proposals` table with
status `pending`. A human runs `review_proposal.py accept <id>`, and only then is the bucket
merged and the supporting trials reclassified. An agent that silently rewrites its own
categories cannot be evaluated.

**"Unclassified" is a signal, not a failure.** The taxonomy is drug-mechanism-only, and a large
share of registered AD trials are behavioural, diagnostic, imaging or device studies with no
drug mechanism to bucket. Forcing those into a bucket would destroy the one thing the curator
agent needs: a clean pile of things that did not fit.

**Expensive classifications are cached by name, not by trial.** The same drug appears in dozens
of trials, so target and modality are resolved once per distinct intervention name, behind a
hand-maintained lookup table for the well-known agents. 4,847 unique names across 4,227 trials.

## Results

**4,227 trials** classified, **0 errors**, across **12 mechanism buckets** — 8 written by hand,
**4 discovered by the curator agent** and accepted by a human:

| Mechanism bucket | Trials | |
|---|---:|---|
| Unclassified | 3,426 | |
| Synaptic / neurotransmitter | 333 | |
| Anti-amyloid immunotherapy | 155 | |
| Amyloid production (secretase) | 72 | |
| Neuroinflammation / microglia | 60 | |
| Regenerative / neurotrophic | 53 | |
| Tau-targeted | 39 | |
| **Metabolic / insulin-glucose signalling** | 33 | *curator-discovered* |
| APOE / lipid metabolism | 30 | |
| **Ketone / MCT metabolic substrate** | 16 | *curator-discovered* |
| **PDE9 / cGMP signalling** | 6 | *curator-discovered* |
| **Senolytics (cellular senescence)** | 4 | *curator-discovered* |

Also populated: **4,847** unique intervention names resolved to a druggable target (0 errors,
about 7 minutes at 16 workers), and **2,094 endpoint assessments** across a 249-trial subset
with posted results.

Status spread of the corpus: 2,248 completed, 623 recruiting, 483 unknown, 316 terminated,
195 not yet recruiting, 168 active-not-recruiting, 104 withdrawn, 8 suspended.

## How it was evaluated

### 1. Dry runs before spending anything

Classification was spot-checked at 5 then 40 trials before the full run. Known drugs landed
where they should — donepezil to synaptic, a BACE inhibitor to amyloid production, stem cells
to regenerative, statins to APOE/lipid — and behavioural, diagnostic and device trials fell to
`unclassified` rather than being forced into a drug-mechanism bucket.

### 2. The curator agent: leave-one-out eval

The real test, and it was designed to be failable. The `metabolic_vascular` bucket was
**deliberately withheld** from the taxonomy, with its ground truth — three agents: semaglutide,
cilostazol, intranasal insulin — sealed in `holdout_eval.json` and never shown to the model.
The pipeline was run with the reduced taxonomy, and the curator agent was asked to find what
was missing from the unclassified pile alone.

**Partial pass, graded honestly:**

- ✅ It proposed `metabolic_insulin_glucose_signaling`, with **semaglutide** and **intranasal
  insulin** among its representative agents — 2 of the 3 ground-truth agents, clearing the
  eval's "≥2 of 3" bar, discovered without ever seeing the answer.
- ❌ It **completely missed the vascular half**. Investigating rather than excusing it: the
  corpus contains only **2 cilostazol trials**, exactly at the recurrence floor, and they were
  competing for attention against a 30-trial insulin cluster inside a single 1,256-item batch.
  The conclusion is a real property of the design, not a bug — one-shot full-corpus batching is
  unreliable for small clusters, and the intended weekly trailing-window run, with a watchlist
  accumulating across calls, would likely surface it.
- ⚠️ It **split** the ground truth's single bucket into two (insulin/glucose signalling vs.
  ketone/MCT substrate). The eval's own `fail_modes_to_watch_for` lists "fragmented
  micro-buckets" as a warning sign — but these two mechanisms are genuinely different
  pharmacologically, so this reads as the curator being *more* precise than the ground truth.
  Flagged as a judgement call for the reviewer rather than scored either way.

**Human review of its output:** all 4 proposals accepted. Reclassification then landed
**33/33, 16/16, 4/4 and 6/6** supporting trials into their new buckets — the per-item
classifier, re-run independently, agreed with the curator's clustering in every case.

### 3. An external oracle, deliberately manual

[`spec/spot_check_eval.md`](spec/spot_check_eval.md) defines a stratified manual comparison
against Alzforum's expert-curated database — sampled across buckets *and* across confidence
levels, with mismatch *patterns* treated as the useful output rather than the score.

It is manual on purpose. Alzforum's content is expert-curated and proprietary; opening a few
pages to check your own work is fair use, and building a scheduled scraper against it is not.
That line is written into the spec rather than left to chance.

### 4. Errors found and left visible

The operations dashboard exists so the pipeline can be distrusted properly. It currently
surfaces **34 low-confidence classifications** needing spot-check and a **10-entity curator
watchlist** accumulating toward the recurrence threshold.

Two examples of how errors were handled, both recorded in [`spec/ASSUMPTIONS.md`](spec/ASSUMPTIONS.md):

- **A known misclassification was not hand-patched.** `AL002`, a TREM2 agonist, was labelled
  complement-targeted — and returned confidence 0.75 rather than the 0.9+ seen on unambiguous
  cases, which is the confidence column doing exactly its job. A lookup-table override would
  have hidden the underlying disambiguation weakness for every other such agent.
- **A crash was fixed at the cause.** A Unicode console error killed a run mid-way and lost 23
  uncommitted rows. The fix was the encoding *and* a commit-batch change that bounds any future
  loss to a single trial; resuming needed no reconciliation, because the query is
  `WHERE bucket_id IS NULL` and already-classified trials are skipped by construction.

## Data and example output

Everything comes from **ClinicalTrials.gov's public REST API v2** — no private or licensed data
anywhere in this project. The `data/` layer is the registry's own public record.

The committed [`docs/data/landscape.json`](docs/data/landscape.json) and
[`docs/data/ops.json`](docs/data/ops.json) are the real exported dataset behind the live
dashboards: 4,227 trials and 27,328 outcome rows. They are what the site loads, so every number
on this page can be checked without running anything.

The SQLite database itself is gitignored — it is fully regenerable from `ingest.py` plus the
classification scripts, and [`spec/api_source.md`](spec/api_source.md) documents the exact
queries.

## Limits and non-goals

- **82% of the corpus is `unclassified`**, and that is the design. The taxonomy covers drug and
  biologic mechanisms only; behavioural, diagnostic, imaging, device and lifestyle trials have
  no mechanism to bucket. It is honest, but it means the mechanism charts describe the *drug*
  pipeline, not all AD research.
- **It will not beat Alzforum on accuracy**, and is not trying to. See
  [The real question](#the-real-question).
- **One-time backfill, not a live feed.** The scheduled-sync design was dropped on purpose;
  updates are manually triggered. The dashboard's "last sync" is the date of the backfill.
- **Endpoint assessments cover a 249-trial subset**, those with posted results in a classified
  bucket — 2,094 of 2,284 registered outcomes got a row (91.7%), but only 706 (33.7%) got a
  real met/not-met determination. The other 1,388 are `unknown`, which is the correct answer for
  safety, PK and single-arm measures rather than a gap.
- **Of the real determinations, 573 are `not_met` against 124 `met`.** That is the field, not a
  bug in the pipeline.
- **Target classification is LLM inference with known errors.** See `AL002` above.
- **ClinicalTrials.gov is not globally exhaustive**, so international coverage is partial.
- No literature or preclinical arm — dropped from scope entirely rather than deferred.

## For developers

```
ingest.py                     CT.gov v2 backfill + upsert into SQLite
schema.sql                    trials, sponsors, interventions, outcomes, endpoint_assessments,
                              curator_watchlist, taxonomy_proposals, spot_check_log
taxonomy.json                 the mechanism buckets (v0.1.4, 4 curator-added)
classify.py                   per-trial mechanism classification (Haiku)
classify_target.py            per-intervention-name target classification, cached
classify_endpoints.py         per-outcome endpoint category
curator_agent.py              batched taxonomy review (Sonnet); writes proposals only
review_proposal.py            list / accept / reject, merge + targeted reclassification
generate_dashboard_data.py    SQLite -> docs/data/*.json
docs/                         the static dashboards served by GitHub Pages
spec/                         the build history — see spec/README.md
holdout_eval.json             sealed ground truth for the leave-one-out eval
```

```bash
pip install -r requirements.txt
cp .env.example .env                       # ANTHROPIC_API_KEY
python ingest.py backfill
python classify.py --limit 40 --dry-run    # always dry-run before a full pass
python classify.py
python curator_agent.py
python review_proposal.py list
python generate_dashboard_data.py
```

No build step for the dashboards: vanilla HTML, Chart.js from a CDN, static JSON. Serve
`docs/` with `python -m http.server` to work on them locally.

The working documents the pipeline was built from — the API mapping, every LLM prompt, the
dashboard change orders, and the unattended run log — are in **[`spec/`](spec/README.md)**.
