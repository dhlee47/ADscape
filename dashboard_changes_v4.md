# landscape.html - v4 changes (visualization only, no pipeline changes)

All four items below are client-side changes against already-loaded data -
none require touching schema.sql, classify_prompt.md, or re-running any
classification. One dependency note on #4 flagged at the bottom.

---

## 1. Remove "unclassified" from three charts, surface it as text instead

Applies to: trials-by-mechanism, new-trials-over-time, stop-reasons-by-mechanism.

- Drop the `unclassified` bucket bar/line/segment from all three charts.
- Add a short text line beneath each chart's title: e.g. "142 additional
  trials (18%) are unclassified and not shown above." Compute this from the
  same filtered dataset driving the chart - count where `bucket_id IS NULL
  OR bucket_id = 'unclassified'` against total trials in the current filter.
- **Must update live with the status filter tabs** - same cascading
  requirement as the rest of the page (see dashboard_changes_v1.md item 1).
  If a status filter changes which trials are in scope, both the chart data
  and this unclassified count/percentage need to recompute together, not
  just one or the other.

## 2. Consistent, distinguishable color scheme across mechanism charts

Applies to: trials-by-mechanism, new-trials-over-time (both bar graphs).

- Define one color-per-bucket mapping used identically in both charts -
  same bucket, same color, everywhere. Currently these may not share a
  mapping at all.
- Pick colors that are clearly distinguishable from each other at a glance,
  not just visually distinct in isolation - avoid adjacent hues that read
  similarly (e.g. two different blues next to each other). With ~8 buckets
  now (7 real + unclassified, though unclassified is being removed from
  these charts per #1, so realistically ~7 to color), a standard
  qualitative/categorical palette built for that count should work -
  Chart.js doesn't ship a great default for this, worth picking colors
  deliberately rather than accepting whatever's currently auto-assigned.
- This mapping should be defined once (e.g. a single JS object/constant)
  and referenced by both charts, not duplicated - reduces the chance of
  them drifting out of sync on a future edit.

## 3. Stop reasons by mechanism - percentage y-axis + raw count labels

- Change the y-axis from raw trial count to **% of that bucket's total
  terminated trials** - i.e. for each bucket, the stacked bar's segments
  should sum to 100%, computed as (count in this stop_reason_category) /
  (total terminated trials in this bucket), not against the bucket's full
  trial count (recruiting/completed trials shouldn't be in the denominator
  here, only terminated ones).
- Each stacked segment should still show its **raw count** as a label
  (e.g. inside or adjacent to the segment) - the percentage is what's
  plotted, but the underlying number stays visible, not replaced.
- This needs the same status-filter cascade as everything else on the page.

## 4. Endpoint outcomes - rescale y-axis, change labels to x/n format

- Rescale the y-axis so the bars are more visually distinguishable (current
  scale likely compresses everything into a narrow visual range near the
  top or bottom - use whatever range best spreads out the actual data,
  doesn't need to start at 0 if that better shows differences between
  bars).
- Replace the current "n=51"-style label with **"x/n"** format directly -
  e.g. "38/51 trials met a biomarker endpoint" - showing both the count
  that met the endpoint and the total assessed, not just the total.

**Dependency flag:** this chart's actual data comes from
`endpoint_assessments`, which is only partially backfilled right now (see
`endpoint_backfill_no_api.md` - that task may still be in progress or
pending). This formatting change is safe to implement immediately, but
won't have much real data to show until that backfill task completes -
don't treat a mostly-empty result as a bug in this change specifically.
