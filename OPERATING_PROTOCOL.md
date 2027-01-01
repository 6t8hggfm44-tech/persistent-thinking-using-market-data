# Operating Protocol

## Standard cycle

### Phase 0 — Validation companion initialization
Before domain work, access `6t8hggfm44-tech/market-repo-B` and read its current `VALIDATION_PROTOCOL.md` plus the validation code/configuration required for the present run.

Market Repo B is the required independent statistical-validation companion for this project. The primary repository remains authoritative for forecast creation, timestamps, evidence cutoffs, outcomes, resolution rules, model versions, hypothesis weights, causal-model changes, and the immutable forecast record. Market Repo B must not rewrite or silently repair those primary records.

For every cycle:
- identify the exact primary-repository commit/snapshot being validated;
- use Market Repo B to recompute/check applicable scores and diagnostics from the frozen primary records;
- flag score or provenance discrepancies rather than silently correcting history;
- use only comparable benchmark losses when computing benchmark-relative skill;
- preserve sample sizes, exclusions, target/horizon composition, and uncertainty;
- treat Market Repo B outputs as derived validation results, not as authority to alter a forecast after creation.

If Market Repo B is unavailable, inaccessible, or cannot execute the required validation, record that failure explicitly. The cycle may still preserve objectively due forecast resolutions and genuinely material evidence in the primary repository, but it must not claim validated calibration, forecast skill, benchmark outperformance, or learning until the companion validation is completed.

### Phase 1 — Auditor
Resolve all forecasts whose horizons have expired.

For each:
- collect the objective outcome,
- apply the forecast's precommitted resolution rule,
- calculate the relevant score,
- move/copy the resolved record to `predictions/resolved/`,
- update `evaluations/prediction_scores.csv`,
- make no model changes yet.

After the primary resolution ledger is updated, run the applicable Market Repo B validation against that frozen ledger before interpreting the result. Any discrepancy between primary and independently recomputed scores must be documented and investigated without altering the original forecast content.

### Phase 2 — Evidence intake

Before model interpretation, run `python3 tools/check_intake_index.py <complete-repository-snapshot>` against the pinned full primary snapshot, and run it again after any canonical intake/index changes. Require one cumulative-index row per canonical delivery key, no duplicate rows, and no index key without its canonical record. The checker compares `evidence/research/*/*/*/intake.json` with `evidence/research/INDEX.md` and independently compares the legacy GEV archive with `evidence/gev-weekly/INDEX.md`; pending transport and supplement files do not satisfy this gate. Preserve original receipt timestamps when reconciling historical omissions, retain supplements and correction history, and never treat an index repair as a new receipt. A failed or unavailable check must be recorded and resolved before model interpretation; it does not authorize rewriting canonical reports, receipts or frozen forecasts. The check establishes index parity only, not byte integrity or scientific validity.

Consult the [twelve upstream research agents](meta/UPSTREAM_RESEARCH_AGENTS.md) and [agent registry](meta/UPSTREAM_AGENT_REGISTRY.json) alongside the existing GEV/weather/energy intake. At every existing cycle, first inspect complete staged packets under `evidence/research/pending/` using the [pending-packet intake contract](meta/RESEARCH_REPORT_INTAKE.md#cloud-pending-packets), then review received complete reports by the evidence cutoff, record relevant, unchanged, stale, missing and inconclusive inputs, and audit common source ancestry before any model interpretation. Verify packet bytes and record actual complete market receipt time; a staging commit alone is not receipt, acknowledgment or canonical intake. A packet first read after the cycle cutoff is eligible only for a later cutoff; never backdate it. Setup configuration itself is not a research report and triggers no extra cycle.

Also consult the [energy/weather intake and cross-domain reconciliation policy](meta/RESEARCH_REPORT_INTAKE.md) and [research report index](evidence/research/INDEX.md). These reports are canonical versioned research inputs upon complete receipt, with uncertainty and corrections preserved. Reconcile with GEV using actual available versions and shared-source checks during this existing cycle; do not create additional forecasts or alter earlier cutoffs merely because an input arrived.

Consult the [GEV weekly report intake policy](meta/GEV_REPORT_INTAKE.md) and [canonical report index](evidence/gev-weekly/INDEX.md) for relevant reports received by this cycle's evidence cutoff. Pete designates completed, distributed GEV reports as canonical versioned research inputs, retaining their uncertainty and corrections. Preserve actual receipt times, source dependence, immutable forecasts and the existing validation requirements; do not turn intake into an automatic model change.
Record material new observations since the previous cycle.

For every evidence item include:
- timestamp available to the agent,
- source,
- observation,
- affected variables/hypotheses,
- whether the evidence was expected under each major hypothesis.

### Phase 3 — Skeptic
Attack the current highest-weight hypothesis.
Identify:
- strongest contrary evidence,
- hidden assumptions,
- alternative explanations,
- predictions that would distinguish the leading models.

### Phase 4 — Modeler
Update:
- `world_model/CURRENT_STATE.md`
- `world_model/CAUSAL_GRAPH.md`
- hypothesis weights
- `meta/MODEL_CHANGELOG.md`

The Modeler must explicitly state which resolved forecast errors caused any material update.

Market Repo B may diagnose statistical performance, calibration, target/horizon mix, benchmark skill, regime sensitivity, and whether prior model changes improved subsequent forecasts. It may inform the Modeler's interpretation, but it must not independently rewrite the primary world model or hypothesis weights.

### Phase 5 — Forecaster
Create new forecasts from the *already updated* model.

Every forecast must include:
- unique ID,
- creation timestamp,
- resolution timestamp/horizon,
- target variable,
- point estimate or probability,
- uncertainty interval when applicable,
- benchmark,
- resolution rule,
- model rationale,
- conditions that would count as surprising.

Commit these records before later information is used.

New forecasts are created only in the primary repository. Market Repo B does not create competing forecasts unless a future protocol change explicitly establishes a separately labeled benchmark model prospectively.

For each already authorized post-close occurrence, inspect the [prospective payroll vintage comparison](evaluations/vintage_pairs/README.md) with `python3 tools/payroll_vintage_pair.py status`. At the first eligible Phase 5 in the predeclared window, stage the canonical payroll forecast and the two frozen-weight arms using its producer command. Checkpoint and commit both records together before the release. At a later Phase 1 resolve the single canonical event by its initial BLS publication, with the structured payroll change and event fields required by the comparison. Closed windows without an eligible forecast receive a dated missed record. Include the full opportunity denominator and independent paired Brier/log-loss results at Friday and month-end reviews.

### Phase 6 — Validation record
After the primary run is committed, use Market Repo B to record the validation analysis for the exact primary commit/snapshot when there is new resolved data or when the cadence requires a learning/calibration review.

At minimum, as applicable, validate:
- Brier score and log loss for probability forecasts;
- point-error metrics and paired benchmark losses;
- interval coverage and sharpness jointly;
- calibration/reliability with bin counts when sample size permits;
- forecast skill versus frozen comparable benchmarks;
- vintage/subgroup performance by target and horizon where sample size permits;
- uncertainty around aggregate performance;
- anti-Goodhart indicators including probability compression, interval widening, target substitution, duplication/correlation, benchmark switching, and post-hoc regime partitioning;
- whether model changes receive genuine prospective predictive credit or failure evidence.

The validation output must identify both the primary source commit/snapshot and the Market Repo B analysis-code commit.

## Cadence

Recommended POC cadence:
- Weekdays: one post-close cycle for short-horizon forecasts and resolution, with Market Repo B validation whenever forecasts resolve or validation-relevant state changes.
- Friday: expanded weekly model review plus required Market Repo B learning audit and benchmark/vintage comparison.
- Month-end: calibration and model-comparison review with deeper Market Repo B subgroup, uncertainty, regime-sensitivity, and anti-Goodhart analysis.

## Friday learning review
The Friday review must use Market Repo B as the independent statistical-validation layer for all claims about learning, calibration, benchmark outperformance, interval quality, and model-change effectiveness.

It must explicitly compare recent out-of-sample performance with earlier vintages and fixed benchmarks using proper scoring rules, calibration, interval coverage/sharpness, and forecast skill; distinguish genuine improvement from luck, regime change, increased vagueness, target-mix change, or hindsight/model drift; identify which model changes improved or worsened subsequent forecasts; and preserve versioned metrics suitable for longitudinal comparison.

Follow the precommitted learning thresholds in `LEARNING_PROTOCOL.md` and the companion requirements in Market Repo B. Do not promote a favorable p-value, bootstrap interval, short run, or aggregate score into a learning claim when sample size/comparability remains inadequate.

## Benchmarks

At minimum compare against:
- unconditional historical base rate,
- “no change” forecast where applicable,
- simple recent-trend forecast,
- consensus forecast when a timestamped consensus is available.

The AI must beat useful benchmarks, not merely its own earlier prose.

Benchmark-relative statistics produced in Market Repo B are valid only when the benchmark loss uses the same target, horizon, resolution, and loss units as the model forecast. Never pool unlike quantities merely because they occupy the same ledger column.

### Legacy research cloud transport

During the existing Phase 2 upstream intake, also inspect complete pending packets for GEV, weather and original petroleum under the registered cloud transport in `meta/RESEARCH_REPORT_INTAKE.md`. Keep GEV's original delivery key and canonical archive; original petroleum run IDs remain distinct from suite Energy. Verify actual producer activation, complete received bytes, event/availability times and shared source ancestry. Migration metadata and collector archives are not reports. This adds no cycle or schedule and does not alter frozen forecasts or Repo B validation.


## Output persistence and recovery

Before each phase's canonical publication, preserve its complete generated original bytes with the [Market checkpoint and recovery procedure](persistence/README.md). Verify the checkpoint on the immutable remote commit before proceeding with dependent canonical writes. A checkpoint is transport preservation only, not a resolution, score update, canonical intake or independent validation. Stop on a denied write rather than bypassing it; report local-only or unverified state accurately. Recovery goes to a new quarantine directory and never automatically overwrites canonical state. This adds no occurrence, schedule, research permission or Repo B action. Actual producer adoption must be evidenced by a real checkpoint/readback receipt, not inferred from these instructions or a synthetic test.


## 2027 structural baseline (effective 2027-01-01)
At each existing cycle from January 1, 2027, read and apply [Fortress America structural baseline](world_model/assumptions/FORTRESS_AMERICA_2027.md) as a shared, contestable conditioning assumption, subject to all existing Auditor, intake, Skeptic, validation, immutable forecast and publication gates. No schedule change or retrospective application. Record contrary evidence and test incremental predictive value prospectively; do not change frozen payroll-pair definitions.

From the same effective date, apply the [expanded strategic assumptions](world_model/assumptions/FORTRESS_AMERICA_2027.md#strategic-assumptions-for-2027) within the existing phases.

- In Phase 2, distinguish defense production (Arsenal America), US hemispheric policy (renewed Monroe Doctrine), wider great-power spheres of influence and SpaceX's role in industrial capacity and communications. Track shared sources and policy implementation separately from economic outcomes.
- In Phases 3–5, use demographics as a required starting point for relevant estimates. Test relative US financing conditions across countries and selective access to capital within industries during inflation and monetary restraint. Record the strongest alternative, timing and incremental impact, including zero or uncertain effects. Preserve the frozen payroll design.
- At Friday reviews flag contrary evidence and at month-end assess each channel against outcomes and available matched comparisons. Keep these assessments subject to the existing validation and learning standards.

## Predictive-information optimization (2027-01-01)
Apply the [prospective predictive-information design](evaluations/2027-01-01-predictive-information-design.md) in existing phases. In Phase 2 prioritize evidence that can change a forecast relative to prevailing expectations, without deleting collected data or skipping required intake. In Phases 3–5 freeze the benchmark, incremental evidence, quantified forecast difference and discriminating observation; preserve zero effects and rival explanations. At eligible validated opportunities prepare matched persistent/nonpersistent comparisons under the design's isolation requirements; do not manufacture comparisons or forecasts. Friday and month-end report paired incremental skill and missing opportunities. Existing validation gates and payroll design remain unchanged.
