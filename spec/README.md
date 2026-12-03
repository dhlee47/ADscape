# Build history

These are the working documents the pipeline was built from, kept in the repository because
they record *why* each part looks the way it does. They are **history, not current
documentation** — where one of them disagrees with the code, the code is right.

Read [`../README.md`](../README.md) first for what the project actually is and does.

## The contracts still in force

These describe behaviour the code still implements, and are the ones worth reading:

| File | What it specifies |
|---|---|
| [`api_source.md`](api_source.md) | The ClinicalTrials.gov v2 endpoint, the backfill and incremental queries, and the field-by-field mapping into `schema.sql`. Verified against a live response, including two corrections the official docs got wrong. |
| [`classify_prompt.md`](classify_prompt.md) | Every per-item LLM prompt: mechanism bucket, modality, target, endpoint category, stop reason. The confidence-routing thresholds in it are the ones the pipeline uses. |
| [`curator_agent_prompt.md`](curator_agent_prompt.md) | The weekly taxonomy-curator prompt and its recurrence threshold, plus the leave-one-out eval variant. |
| [`taxonomy_discovery_prompt.md`](taxonomy_discovery_prompt.md) | The one-time pass that checks a hand-written category list against the data before thousands of items are classified against it. |
| [`spot_check_eval.md`](spot_check_eval.md) | The manual QA process for grading classifications against Alzforum, and why it is deliberately manual rather than scraped. |

## Change orders, in the order they were issued

The dashboard was built and revised through a series of written briefs. They are kept because
the sequence is the interesting part — several of them exist only because a measurement
contradicted the previous one:

| File | What changed, and why |
|---|---|
| [`dashboard_spec.md`](dashboard_spec.md) | The original two-dashboard build: a landscape view and an operations view. |
| [`dashboard_changes_v1.md`](dashboard_changes_v1.md) | Cascading status filters, log-scale axes, hover breakdowns. |
| [`dashboard_changes_v2.md`](dashboard_changes_v2.md) | Reverted one of v1's log axes; added a status tab; moved the hover breakdown from compound to target. |
| [`dashboard_target_hover_recheck.md`](dashboard_target_hover_recheck.md) | v2's target change had not worked. Rather than re-attempt the frontend, this specifies a three-layer diagnostic — data, export, rendering — to find out *which* layer was broken first. Two of the three turned out to be. |
| [`outcomes_schema_and_dashboard.md`](outcomes_schema_and_dashboard.md) | The outcome and stop-reason schema build-out, and the two charts that depend on it. |
| [`endpoint_backfill_no_api.md`](endpoint_backfill_no_api.md) | Rescoped the project from a scheduled pipeline to a one-time backfill, and moved endpoint assessment off the API entirely. |
| [`dashboard_aesthetic_revamp.md`](dashboard_aesthetic_revamp.md) | The visual direction brief for the current dark data-terminal design. |

## The run log

[`ASSUMPTIONS.md`](ASSUMPTIONS.md) is the engineering log kept while the pipeline ran
unattended: every judgement call, every incident, and every result, written down as it
happened rather than reconstructed afterwards. It includes the failures — a crash that lost 23
uncommitted rows and what was changed so it could not recur, a classification error found and
deliberately *not* hand-patched, and a colour-palette limitation disclosed rather than worked
around.

It is the most useful file here for understanding how the project was actually run.
