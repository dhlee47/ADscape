# ADscape

**A field survey of the Alzheimer's disease clinical trial landscape.**

### → [View the live dashboard](https://dhlee47.github.io/ADscape/)

[![Landscape](docs/preview.jpg)](https://dhlee47.github.io/ADscape/landscape.html)

Every Alzheimer's disease study registered on ClinicalTrials.gov — 4,227 of them — pulled
into a local database, assigned a mechanism of action by a language model, and rendered as
a static dashboard. A second agent watches the trials the classifier *couldn't* place and
proposes new mechanism classes, which only enter the taxonomy after a human accepts them.

Two views over the same dataset:

| | |
|---|---|
| **[Landscape](https://dhlee47.github.io/ADscape/landscape.html)** | Trials by mechanism class, development phase and start year; why trials stopped early; biomarker vs. clinical endpoints met; most active sponsors. Every figure recomputes against the trial-status filter. |
| **[Data quality](https://dhlee47.github.io/ADscape/ops.html)** | Sync history, low-confidence classifications flagged for spot-check, proposed mechanism classes awaiting review, and agreement with Alzforum. Check this before trusting the Landscape numbers. |

---

## The result worth reporting

The project's actual question was not *"can an LLM tag trials by mechanism"* — it obviously
can. It was:

> **Can an agent detect an emerging mechanism class before anyone has hand-curated it?**

That was tested as a leave-one-out eval. The taxonomy was seeded with **7** mechanism
classes, with `metabolic_vascular` deliberately withheld (its definition lives in
`holdout_eval.json`, which is never exposed to any prompt). The full corpus was classified
against the reduced taxonomy, and the curator agent was then pointed at the leftover
unclassified set with no knowledge of what it was supposed to find.

It proposed **4 new classes, all of which were reviewed and accepted:**

| Proposed class | Evidence the agent cited |
|---|---|
| `metabolic_insulin_glucose_signaling` | NCT01255163 (exenatide), NCT01469351 (liraglutide) |
| `ketone_metabolic_substrate` | NCT00142805, NCT01122329 (tricaprilin / AC-1202) |
| `senolytic_cellular_senescence` | NCT04063124, NCT04685590 (SToMP-AD) |
| `pde9_cgmp_signaling` | NCT00930059, NCT00959803 (PF-04447943) |

Graded against the holdout: the agent **recovered the metabolic axis** of the withheld
bucket from the data alone, and **did not recover the vascular axis** (cerebral perfusion,
BBB integrity) — those trials remain unclassified. It also surfaced three classes that were
never in the holdout at all.

So: partial credit on the thing it was graded on, and three genuine finds beyond it. The
taxonomy went from 7 classes to 11 without anyone specifying what the missing ones were.

## 81% of the corpus has no mechanism class, and that is reported on the front page

The dashboard's header carries a tile reading **"Trials with a mechanism class — 19%."**
That number is deliberate, and it is not a classifier failure.

The classifier ran on all 4,227 records and returned a rationale and a confidence score for
every one, including the 3,426 it declined to place. Reading those rationales, most are
correct refusals — the unclassified set is dominated by trials that genuinely have no
molecular mechanism to assign:

- behavioral and lifestyle interventions (exercise, cognitive training, reminiscence therapy)
- devices and neuromodulation (TMS, tDCS)
- diagnostic and imaging studies (`[18F]`-PET tracers, CSF dynamics)
- caregiver-directed and supportive-care trials
- a tail of compounds whose mechanism isn't stated in the registry record

The taxonomy covers molecular drug mechanisms. Roughly 78% of the *interventional* AD
landscape is not drug-mechanism-shaped. Hiding that would make the dashboard quietly
describe the AD **drug** landscape while claiming to describe the AD **trial** landscape,
so the figures exclude the unclassified bucket and state the excluded count underneath.

**Known consequence:** this makes "unclassified" a single grey bucket covering several very
different kinds of study. A second orthogonal dimension — modality, crossed against
mechanism — is the obvious next move and is not built.

---

## How it works

```
ClinicalTrials.gov API v2
        │  ingest.py · ct_gov_client.py
        ▼
   adscape.db  (SQLite — schema.sql)
        │  trials · sponsors · interventions · outcomes
        │  endpoint_assessments · curator_watchlist · taxonomy_proposals
        │
        ├─ classify.py              mechanism class, per trial        (Haiku)
        ├─ classify_target.py       molecular target extraction       (Haiku)
        ├─ classify_stop_reasons.py why terminated trials stopped     (Haiku)
        ├─ classify_endpoints.py    endpoint met / significance       (Haiku)
        │
        ├─ curator_agent.py         weekly taxonomy review            (Sonnet)
        │     └─ writes taxonomy_proposals — never auto-applies
        └─ review_proposal.py       human accept/reject of a proposal
        │
        ▼
 generate_dashboard_data.py  →  docs/data/*.json  →  docs/  (GitHub Pages)
```

Classification is per-trial and cheap; curation is periodic and expensive. The curator
agent has no write access to `taxonomy.json` — it can only file a proposal, and
`review_proposal.py` is the only path into the live taxonomy.

**Prompts are versioned as files, not strings in code:** `classify_prompt.md`,
`curator_agent_prompt.md`, `taxonomy_discovery_prompt.md`.

## Current state

Dataset as of the last sync — **July 22, 2026**:

| | |
|---|---|
| Trials | 4,227 (3,339 interventional, 882 observational, 6 expanded access) |
| With a mechanism class | 801 (19%) |
| Mechanism classes | 11 — 7 seeded, 4 agent-discovered |
| Sponsor / intervention / outcome records | 7,803 / 7,035 / 27,328 |
| Endpoint assessments | 2,094 |
| Curator watchlist | 10 entries |

### Limitations, honestly

- **The data is stale.** One backfill run, no incremental sync since. The forward
  `AREA[LastUpdatePostDate]RANGE[...]` query needs `pipeline_runs` state to know where to
  resume, and that table is specified but not in `schema.sql`.
- **No scheduled refresh.** The GitHub Actions cron is designed and not wired up.
- `outcome_assessments` is empty; the endpoint figure draws on `endpoint_assessments`
  only, and small per-class N is annotated on the chart rather than smoothed over.
- **Coverage is US-centric.** ClinicalTrials.gov carries many non-US trials but is not a
  global registry; EudraCT/ISRCTN/jRCT are not ingested.
- **Not validated against Alzforum at scale.** `spot_check_eval.md` defines a manual QA
  process; it has been run as spot-checks, not as a systematic accuracy measurement.

---

## Running it

```bash
pip install -r requirements.txt          # requests, anthropic, python-dotenv
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env

python ingest.py                         # backfill from ClinicalTrials.gov
python classify.py                       # assign mechanism classes
python curator_agent.py                  # propose new classes from the unclassified set
python review_proposal.py accept 1       # or: reject <id> — the only path into taxonomy.json
python generate_dashboard_data.py        # rebuild docs/data/landscape.json + ops.json
```

`adscape.db` is gitignored and regenerable from `ingest.py` + the classification passes.
The dashboard JSON under `docs/data/` **is** committed, so GitHub Pages serves a working
site without a build step.

## Why build this when Alzforum exists?

Alzforum maintains an expert-curated database of AD therapeutics classified by mechanism,
and an annual peer-reviewed pipeline report does the same at a landscape level. A solo
LLM-tagged pipeline is not going to beat that on accuracy and shouldn't try.

Alzforum is the **eval oracle**, not the competitor. The interesting question is the one a
manual curation process cannot ask about itself: *can an agent find a mechanism class
before a human has named it?* See the leave-one-out result above.

---

*Built with AI-assisted development. Spec and prompt files are kept in-repo and versioned
alongside the code they drive.*
