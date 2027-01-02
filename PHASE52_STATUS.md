# Phase 52 Status — Factor-Conditioned Strategy Discovery

**Overall:** OPEN — bounded historical BASELINE pilot completed; descriptive only, no promotion; factor routers/full grid remain gated
**Branch:** phase-52-factor-conditioned-strategy-discovery  
**Plan versions:** phase52-grid-v1.3; replay protocol phase52-replay-v1.0; plan amendments PA-001 to PA-017  
**Latest checkpoint:** 2026-10-10 (Asia/Kolkata)
**Accepted finite grid:** phase52-grid-v1.3; 9,379,584 configurations (computed queue size, not tested count).

| Gate | State | Evidence / next action |
|---|---|---|
| Parent-plan/status/error-log audit | PASS | Read Phase 45 plan/status, Phase 46 plan/status, Phase 50B status, Phase 51-3 plan/status/error/chat logs and the current main README. |
| New branch | PASS | Dedicated branch exists. |
| User repository inventory | IN PROGRESS | 40 accessible repositories inventoried. Continue root-document/code search by repository; several do not expose a root README through the connected file API and require alternative-path inspection. |
| Literature/source discovery | IN PROGRESS | Initial sources include NSE India VIX/contract information, option-volume/OI literature, public GitHub strategy implementations and user-designated YouTube source tracks. Expand systematically and log each lead. |
| Candidate registry | VALIDATED / SPECIFICATION GATES OPEN | 312 hypotheses across 52 families × six selector modes pass registry checks. Four families remain specification-blocked (Calendar Trap, Iron-Condor-to-Ratio transition, conversion/reversal, futures-basis overlay); three diagnostic-only families cannot be promoted. Eleven previously blocked Phase45 named presets have now been reconciled to exact source leg maps under PA-010; registry revalidation is pending. |
| Historical BASELINE pilot v0.2 | REPLAY COMPLETE / COVERAGE INSUFFICIENT | Run 37980455805 reconciled 480 rows: 379 OHLC-range exclusions, 100 leg-eligibility blocks, 1 executed row; persistence failed after replay. No inference/promotion. |
| OpenChart source candidate | NOT ACCEPTED / SYMBOL DISCOVERY BLOCKED | Final bounded probe [37982673873](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37982673873) returned 20 Index rows for each of six queries, identical normalized fingerprint, zero option/future rows, and zero historical option requests. See the [OpenChart audit](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/blob/phase-52-factor-conditioned-strategy-discovery/PHASE52_OPENCHART_AUDIT.md) and [aggregate report](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/blob/phase-52-factor-conditioned-strategy-discovery/results/phase52/openchart_probe/runs/37982673873/probe_report.json). |
| Data coverage and licensing | PARTIAL / PROMOTION BLOCKED | Run 37934719402 broad event gate remains 1,004/1,068 and holdout 74/112. Corrected selected ATM-offset audit run 37956261518 scanned all 267 option files with zero source errors: 27,768 offset/type rows; 10,552 pass prior-bar OI≥100; 10,501 also have valid exact entry OHLC; 10,405 additionally have exact-index and valid expiry-exit support. Corrected ABS_DELTA diagnostic run 37956675818 audited 4,272 target-delta/type rows with zero source errors: 3,892 pass prior OI, only 2,232 selected contracts have valid exact entry bars. These are coverage-only counts; no P&L. Index bars still end 2026-07-02; CC BY-NC source license blocks commercial promotion. |
| Finite-grid enumeration | IN PROGRESS — QUEUE ONLY | Grid v1.3 has 9,379,584 configurations. Run 37954806932 advanced the checkpoint to offset 360,000; emitted records are ENUMERATED_NOT_BACKTESTED, not P&L tests. Any replay must have its own offset-0 ledger and cost outputs. |
| Base-geometry replay | COMPLETE / DIAGNOSTIC ONLY | Pinned Phase43/45 replay: 9,699 rows, 42 strategy labels, 256 expiry events through 2026-05-26. It is not the 9,379,584-config variable replay, and the source window is partial. Empty Phase45 error file is now correctly recorded as zero rows. |
| Legacy factor-selector pilot | VALIDATION-ONLY COMPLETE — NO PROMOTION | Run 37927040268 passed end-to-end: 6,617/9,699 rows matched (68.2%); all six policies lost on validation, VIX router Holm p=0.985; 2026 holdout not evaluated (13 matched expiries). |
| Untouched OOS confirmation | NOT STARTED | Keep confirmation intervals protected before selection freeze. |
| Promotion / live readiness | NOT STARTED | No strategy is promoted or approved for live execution. |
| Manuscript and supplements | NOT STARTED | Produce after evidence and inference gates are complete. |
| Recurring automation | ACTIVE | Main workflow is manual + daily. Legacy/UDiFF+IDF parser tests pass; source audit and EOD adapter are corrected; factor-selector results remain no-promotion. Corrected ATM-offset audit passed in run 37956261518 under PA-011/013, and prior-bar ABS_DELTA audit passed in run 37956675818 under PA-012/013; both include runtime source/protocol hashes, zero source-file errors, and no P&L. Synthetic exact-bar/fill/cost kernel tests passed in run 37957753452. Full config-grid P&L remains blocked pending data-backed runner integration; synthetic whole-position integration is now PASS (run 37960484240). |

## Latest resume checkpoint — 2026-10-10 (Asia/Kolkata)

### Historical BASELINE pilot v0.2 — replay complete, coverage insufficient
- Run [37980455805](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37980455805): self-test, plan and replay stages passed; final persistence stage failed because the rebase conflicted in shared status/research/chat logs.
- All 480 statuses reconciled: 379 EXCLUDED_OHLC_RANGE_PROXY, 100 BLOCKED_LEG_ELIGIBILITY, 1 REPLAY_PASS. Thirteen source files read with zero file errors; six cost scenarios were emitted for the one replayed row.
- **Decision:** not a usable profitability sample; no ranking/promotion; holdout untouched. The artifact and exact metrics are recorded in results/phase52/historical_pilot/v0.2-run-37980455805-summary.json and its workflow audit note.

### OpenChart source feasibility — NOT ACCEPTED
- Static audit completed at pinned upstream commit a207108890c96a9830b35a8d15442c896ea0a9d6. Final bounded probe [37982673873](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37982673873) passed mechanically but found the same index-only result set across six symbol/segment queries. No option/futures row was found and no historical option bar was requested.
- Do not use current `NSEData.search()` as the source of contract discovery. Direct-token historical retrieval remains untested. Any future adapter must provide verified expiry/strike inventory, exact symbol-to-token matches, date/session coverage, timezone validation, independent-source checks, required factor fields and NSE data-use review. Raw market rows remain out of the public repo.

## Existing evidence carried forward (not Phase 52 evidence)

- Phase 45 reported 20 new ready-made structures plus prior structures and finished with NO PROMOTION after multiple-testing correction.
- Phase 46 registered YouTube/public-source strategy hypotheses, including long-volatility expansion versus post-spike reversal hypotheses; it did not run numerical backtests.
- Phase 51-3 partial-OOS replay was source-audited and complete only through 2026-07-21. TT-04 and TT-05 were descriptive positive candidates under its short-window cost scenarios; no promotion or confirmatory test occurred.
- The preregistered Phase 51 complete OOS window remains 2026-04-21 through 2026-08-04, and option data for 2026-07-28 and 2026-08-04 remains unresolved. No result from a shortened/missing window may be represented as full-window confirmation.

## Acceptance rules

## OpenChart runtime probe — final bounded result (2026-10-10)

[Workflow 37982673873](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37982673873) passed its self-tests, live probe, artifact upload and aggregate-report persistence. This is a **negative/inconclusive source-eligibility result**, not strategy evidence.

- Six symbol queries were made: NIFTY / FO, NIFTY / IDX control, current-month option prefix NIFTY26OCT / FO, the README's documented option example NIFTY2612020400CE / FO, and the NIFTY26JUL / NIFTY26AUG target prefixes / FO.
- Every query returned the same 20-row normalized result fingerprint (`6284a00ec2a8cc5c102d30f0b7e3dce5d5ccb9d8588b5c6a98b9a440d761d837)); all 20 rows were typed `Index`. The FO and IDX NIFTY searches produced identical results. The other four query strings had zero matching symbol/description rows; no option or futures row was identified.
- `www.nseindia.com` homepage returned HTTP 403. All six requests to `charting.nseindia.com/v1/exchanges/symbolsDynamic` returned HTTP 200, but the payload summary indicates the search wrapper/parameters are not enumerating the requested FO symbols.
- **No historical option-bar request was executed** because no option token/symbol was discovered. The two missing-session windows (2026-07-28 and 2026-08-04) were planned for testing, but had zero historical requests and zero observed bars. Direct-token history retrieval remains unverified.
- No raw bars, symbol list, or tokens were stored; no Phase 52 grid, P&L, costs, splits or holdout boundary changed.

Full aggregate report: [`results/phase52/openchart_probe/runs/37982673873/probe_report.json`](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/blob/phase-52-factor-conditioned-strategy-discovery/results/phase52/openchart_probe/runs/37982673873/probe_report.json). Conclusion: OpenChart is **not accepted as a source for all options data in its current form**. A potential future auxiliary OHLCV adapter requires repaired exact symbol search (or a trusted external contract/token master), exact-match fail-closed behavior, direct-history validation, contract/date coverage, independent timestamp/source reconciliation, and NSE data-use review.

A green workflow alone is not a scientific pass. Every numerical result needs a source manifest, candidate/configuration identity, quote and trade coverage, zero unresolved data errors, complete costs, reproducible artifacts and the applicable pre-registered statistical gates.

## Latest action

Fixed-template replay and EOD selector diagnostics exist, but the 9,379,584-config grid has not been backtested. No strategy is promoted. The exact timestamp audit proves the fixed-template replay is partial. A new event inventory for DTE={0,7} and entry times={09:45,13:00} is being generated on run 37934339579, with explicit missing-index timestamps and no P&L. The full protocol is `PHASE52_REPLAY_PROTOCOL.md`. Broad event/option coverage is 1,004/1,068 (94.0%), below the 95% promotion gate; holdout strict broad coverage is only 74/112 (66.1%). No Phase52 grid P&L has been computed.


## Bootstrap additions — 2026-10-09

- Registered 52 explicit strategy-family rows in `research/phase52/strategy_specifications.csv`; ambiguous native presets remain blocked for replay until source code/leg geometry is reconciled.
- Frozen finite grid version `phase52-grid-v1.3`; cost/stress scenarios are a per-configuration evaluation output, not an optimizable axis.
- Added deterministic Cartesian configuration enumerator and registry/specification audit. It does not calculate strategy P&L.
- Added recurring/manual discovery runner for public Hugging Face/GitHub catalogs and YouTube when `YOUTUBE_API_KEY` is configured.
- **Current gate:** source discovery + configuration queue bootstrap. Source-faithful numerical replay is still NOT STARTED; all 312 hypotheses remain REGISTERED_NOT_TESTED.


## 2026-10-09 — Gate failure recorded

First automatic workflow run 37924369419 failed in registry validation after its deterministic enumerator self-test passed. The strategy specification CSV had a data-row/header column mismatch. Corrected all 52 rows and hardened the validator. No numerical replay ran; no strategy has a profitability result. Next action is rerunning the workflow gate.

## Automated checkpoint — 2026-10-09 17:07:23 IST
- Workflow run: 37924369419
- Source leads newly recorded: 32.
- Configurations enumerated in this run: 10,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Numerical replay/data gate: OPEN / NOT PASSED. No strategy is promoted.


## Latest verified automation checkpoint — 2026-10-09

- GitHub Actions run [37924369419](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37924369419) was retried after the CSV schema fix.
- Deterministic Cartesian unranking self-test: PASS.
- Registry/specification/grid audit: PASS; 312 unique hypotheses, 52 structure families and 6 selector modes.
- Source discovery: PASS for 10 Hugging Face and GitHub searches; 32 unique source leads recorded. Fresh YouTube search was skipped because `YOUTUBE_API_KEY` is not configured. The existing Phase 46 video ledger is retained; a full-channel crawl is not claimed.
- Finite grid: `phase52-grid-v1.3`; 9,379,584 configurations total. First shard enumerated 10,000 records (offsets 0–9,999); checkpoint next offset 10,000.
- **Critical boundary:** all 10,000 are queued/enumerated configurations, not backtests. No P&L, factor uplift, profitability, drawdown or strategy ranking has been computed in Phase 52.
- Next gate: source/contract coverage and licensing, point-in-time data availability, and exact leg/transition reconciliation for blocked families. Numerical replay is not yet implemented or run.


## Current automation and pilot state — 2026-10-09

- Registry/grid validation PASSED on run 37925891660: 312 hypotheses, 52 families, six selector modes, and 15 structure variants requiring source-spec reconciliation.
- The deterministic queue has 9,379,584 finite configurations in grid v1.3; the prior checkpoint was at 10,000 enumerated combinations under the previous workflow version. The current scheduled runner aims at 25,000 configurations per run. None of these enumeration counts represent completed replay results.
- The first factor-selector pilot checked out the Phase45 legacy trade matrix and Phase39 feature panel, installed pandas/numpy, then failed at the self-test on a quantile-bin boundary assumption. The data analysis did not run. The test now uses fixed values away from the threshold boundaries. Waiting for automatic workflow rerun.
- **Research result status:** no Phase52 factor-selection profitability or uplift result has yet been accepted. Legacy risk-limited template outcomes will be tested after the self-test passes and the as-of join reaches at least 90% coverage. Futures basis, true synthetic-future divergence, timestamped news and corporate actions remain data-gated.


## Coverage gate revision — PA-004 (2026-10-09)

- Workflow run 37926165354 passed selector self-tests but reported 68.2% as-of feature match overall. No selector metrics were calculated; the pilot stopped at the coverage gate.
- Coverage does not imply an incorrect price or failed strategy. The legacy outcome matrix contains expiry sessions for which the Phase39 option-factor panel has no same-expiry feature snapshot.
- The pilot now records coverage by development/validation/holdout; it may proceed only when each split is at least 50% matched and validation/holdout have at least 20 matched expiry sessions. Every reported comparison uses the same matched expiry keys for selector and baseline, and there is no imputation. Otherwise a coverage-only report is written without factor P&L.
- This is a documented exploratory matched-sample protocol, not a claim of full feature coverage. Futures/synthetic-futures remain untested until source data exist.


## PA-005 — holdout coverage policy

The existing Phase39 feature file ends on 2026-04-24; Phase45 outcome rows extend through 2026-09-30. Therefore the 2026 holdout is not assumed to meet the 20-expiry/50% factor-feature coverage rule. The revised pilot can publish matched-sample development-tuning and 2024–25 validation comparisons only if those splits meet their gates; undercovered 2026 holdout is explicitly unevaluated, never imputed. A strategy still cannot be promoted without adequate untouched OOS confirmation.

## Automated checkpoint — 2026-10-09 17:28:57 IST
- Workflow run: 37927040268
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Latest verified checkpoint — 2026-10-09, run 37927040268

- **Workflow:** [37927040268](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37927040268) completed successfully. Registry validation, selector pilot self-test, source discovery, finite-grid checkpoint, status/log append and branch persistence all passed.
- **Source-feature leakage audit:** PASS. Existing point-in-time rules prohibit option-chain timestamp mismatch, interpolation, forward fill and use of control-direction/outcome fields as features.
- **Legacy selector pilot input:** 9,699 Phase45 outcome rows; 477 Phase39 feature snapshots; 6,617 rows matched point-in-time to a same-expiry feature record (68.22%). Matched coverage: development 76.63%/102 expiries; validation 58.47%/60 expiries; 2026 holdout 61.90%/13 expiries.
- **Validation-only conclusion:** All six selected factor policies had negative total validation net P&L. The VIX router was least bad with net `-₹63,547` and legacy 1.5× all-cost stress `-₹64,634`; paired mean stress-uplift versus the fixed baseline was `+₹1,411/expiry`, 95% block-bootstrap CI `[-₹915, +₹4,290]`, one-sided p `0.1642`, Holm-adjusted p `0.9850`. Its uplift is not statistically significant; its total net remains negative. Other policies also failed to outperform the baseline with adjusted significance.
- **2026 holdout:** Not evaluated. Only 13 expiry sessions have matched legacy feature snapshots, below the preregistered 20-expiry threshold. No holdout or confirmation claim.
- **Interpretation:** This is an exploratory legacy-outcome selector screen, not a test of all 312 hypotheses or the 9,379,584 registered variable configurations. No candidate is promoted.
- **Next gate:** implement the source-faithful variable-configuration replay engine. The finite queue advances from offset 35,000 to 60,000 in this run; its records are still enumeration, not backtests.
- **Known limits:** current seed factor panel includes VIX, IV/Greeks, OI/PCR, spot, global-market and sentiment proxies, but it does not supply verified intraday traded-futures basis or a true synthetic-futures lead/lag panel. Current 2026 RISSIN intraday OI is not available for OI-based replay; legacy HF data license is CC BY-NC 4.0 and is research-only pending rights review.

## Automated checkpoint — 2026-10-09 17:51:46 IST
- Workflow run: 37928216137
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-09 17:58:30 IST
- Workflow run: 37929888516
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## 2026-10-09 — Base replay + daily source coverage checkpoint

- **Successful workflow:** [37929888516](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37929888516).
- **Pinned replay:** option dataset revision `0f4800e43e6f96cec0794369d78eb4d3c4211ef5`; 9,699 rows across 42 strategies and 256 expiries, 2021-06-03 to 2026-05-26. This is fixed geometry, not all Phase52 parameter-grid combinations. Source licence is CC BY-NC 4.0; research-only pending rights review.
- **Daily EOD supplement:** 256/256 event rows have a strictly prior-session factor row; 512 archive sessions were processed with zero missing archive paths, file errors, or feature gaps. It is daily EOD OI/volume and front-future basis, not intraday futures basis or a substitute for missing one-minute option data. Factor-level non-null coverage and the patched contract-matched futures-OI change metric will be refreshed on rerun with cached archives.
- **Coverage audit attempt:** run [37930010915](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37930010915) failed before it could emit a coverage conclusion because `research/phase52/expiry_coverage_audit.py` existed on main but was missing from the checked-out research branch. That script has now been copied to this branch (commit `43e8ae1a9a4c5acf5c6be4c0f4a83bb74455f50b`). No coverage numbers are accepted from that failed run.
- **Strategy decision:** reproduced LOW-VIX Bear Call Spread validation net ₹24,743, legacy 1.5× all-cost net ₹23,082. Phase45's multiple-testing decision remains zero Holm-adjusted statistical survivors; no promotion.
- **Next gate:** rerun exact-10:00 entry-spot coverage audit and inspect daily factor-level coverage before any factor-selector or parameter replay.

## Automated checkpoint — 2026-10-09 18:08:24 IST
- Workflow run: 37931097834
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-09 18:10:17 IST
- Workflow run: 37931305395
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-09 18:20:49 IST
- Workflow run: 37932492241
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-09 18:23:31 IST
- Workflow run: 37932520478
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Verified selector/source checkpoint — 2026-10-09

- EOD selector run [37932492241](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37932492241) completed with 256 matched base events and eight EOD modes. Best validation relative uplift diagnostic was volume-PCR +₹923/event, 95% block-bootstrap interval [-₹1,454,+₹3,436], Holm p=1.000; no selector is promoted. Holdout is unstable and several modes lose materially.
- UDiFF `IDF` index-futures parsing is corrected and regression-tested. The corrected EOD manifest reports basis and futures OI available on 256/256 events, with same-contract futures OI change available on 255/256; this is lagged daily EOD only, not intraday traded-futures basis.
- Replay protocol v1.0 and plan amendment PA-007 have been committed before configuration-grid P&L. Grid v1.3 domains were not changed.
- Workflow [37934339579](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37934339579) is running the new event universe: 267 expiry files × two DTE values × two exact entry times = 1,068 expected date/time events. This inventory checks exact index timestamps only; it does not count option-leg quotes as valid until each configuration's selected strikes are checked.

## Automated checkpoint — 2026-10-09 18:49:09 IST
- Workflow run: 37934719402
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Configuration-grid coverage gate — 2026-10-09 (verified)

- **Run:** [37934719402](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37934719402), success.
- **Pinned source:** `thetrademarkk/india-index-options-1m`, revision `0f4800e43e6f96cec0794369d78eb4d3c4211ef5`; 267 target-expiry files.
- **Expected events:** 1,068 = 267 expiries × DTE {0,7} × entry times {09:45,13:00}. Index has exact entry timestamp for 1,012; 56 missing.
- **Option files:** 267/267 audited, zero file errors. Option data has some row at exact entry for 1,016 events and at least one OI≥100 contract for 1,012. Strict intersection with exact index entry is 1,006; adding target-expiry exit bar gives 1,004/1,068 (94.0%).
- **Split gate:** strict broad coverage is development 526/540 (97.4%), validation 404/416 (97.1%), holdout 74/112 (66.1%). Holdout fails both the 95% coverage gate and the minimum 20-event holdout gate after exclusions.
- **Data warning:** The source index/option history ends 2026-07-02 even though expiry files have names through 2026-08-04. The files labeled 2026-07-28 and 2026-08-04 contain no target entry-day quotes. No silent date rolling or interpolation allowed.
- **Meaning:** These are event/broad-contract-universe counts, not per-configuration selected-leg fills or P&L. Variable grid replay is not yet run.
- **Cost amendment:** PA-008 sets ₹20/order primary and ₹10/order legacy sensitivity; no parameter grid dimensions changed.


## Configuration-wide broad option/OI audit — 2026-10-09

- Run: [37934719402](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37934719402), success.
- Frozen input: `thetrademarkk/india-index-options-1m` revision `0f4800e43e6f96cec0794369d78eb4d3c4211ef5`; 267 expiry files, no source file read errors.
- Expected events: 1,068 = 267 target expiries × DTE calendar days {0,7} × exact entry times {09:45,13:00}. All 1,068 received an audit row.
- Broad coverage counts: exact index entry=1,012; any option rows at exact entry=1,016; both CE and PE present=1,016; any contract with OI≥100=1,012; any 15:15 same-day exit rows=1,016; target-expiry exit with both option types at a common timestamp=1,040.
- Conservative intersections: exact index + entry option rows + OI≥100 = 1,006/1,068; additionally requiring broad expiry exit = 1,004/1,068. These are broad event gates, not proof that each chosen strike/leg has valid entry and exit OHLC.
- Split: development 526/540 pass exact-index + entry-option + OI gate; validation 404/416; holdout 76/112. With broad target-expiry exit additionally required: 526/540, 404/416, and 74/112 respectively.
- Holdout limitation: pinned index bars end 2026-07-02; source expiry labels run through 2026-08-04, but recent expiry files do not imply complete recent index/option coverage. The July 28/Aug 4 sessions remain unresolved.
- No P&L was calculated. Next mandatory gate: per-configuration selected-strike/leg OHLC eligibility and executable fill pricing; do not use the broad event counts as the replay sample size.


## Selected-strike audit implementation — pending validation

- Added `research/phase52/selected_strike_coverage_audit.py` to the branch and wired it into the scheduled/manual workflow.
- Scope: for each of the 1,068 registered events, resolve nearest listed ATM strike and audit offsets -6 through +6 for both CE and PE, using exact entry timestamps, OHLC consistency, OI≥100, exact 15:15 bars and common-time expiry exits. Outputs are coverage diagnostics only; no P&L.
- A code-path optimization indexes rows by exact timestamp to avoid repeatedly scanning full expiry files. Self-test and end-to-end run are pending the queued Actions execution.
- ABS_DELTA configurations are explicitly blocked. Minute option close alone is not treated as a validated delta; a point-in-time IV/Greeks resolver and its own tests are required before those configurations can replay.

- **Pre-run self-audit:** Found and patched a timestamp string-key mismatch in the new selected-strike audit before accepting any result. F52-023 logs the defect; self-test/full audit remain pending.
## Automated checkpoint — 2026-10-09 18:59:45 IST
- Workflow run: 37935663113
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

- **Point-in-time strike ladder review:** Found and patched a pre-run issue where strike ranks were sourced from the entire expiry file rather than contracts listed at the exact entry timestamp. Logged as F52-026. Any result from a workflow that checked out the earlier script draft is not accepted; a patched-commit run is required.

- **Persistence regression:** Run 37935663113 completed successfully with the revised fetch/rebase/push logic, confirming the append-only status/log conflict path can persist checkpoints. New selected-strike audit results remain pending; runs 37936777969 and 37937164472 are active on earlier workflow/code snapshots, while 37937318538 is queued for the latest point-in-time strike-ladder correction.

- **Stale-result protection:** Workflow persistence now checks whether the selected-strike audit source changed after checkout; stale selected-strike outputs are discarded/restored instead of overwriting corrected evidence. Verification is pending the next run.

- **Stale-output pathspec self-audit:** Added a .gitkeep placeholder after discarding stale outputs so the workflow's later git-add step cannot fail merely because the directory is empty; F52-028 records this. End-to-end verification remains pending.

- **Latest queue checkpoint:** 260,000/9,379,584 deterministic configuration IDs enumerated (run 37935663113); still zero configurations backtested by this queue.

- **PA-010 source reconciliation:** 11 named Phase45 presets now have exact leg maps recorded in the spec CSV and are no longer blocked on source ambiguity. This is a specification correction only; registry validation must pass before replay.

- **Stale registry protection:** The workflow now checks the specification CSV revision before persisting registry_audit.json and preserves the remote audit if an older run used the pre-PA-010 file. Verification is pending.

- **First selected-strike run:** The selected-strike step in run 37937164472 completed at the process level, but it used the pre-correction strike ladder and is explicitly NOT ACCEPTED. The persistence guard and queued run 37938099763 are intended to enforce the corrected point-in-time source and PA-010 registry.

- **Concurrent persistence correction:** Run 37937164472 completed audit steps but failed while persisting overlapping generated artifacts. The workflow is back on one shared concurrency group; generated-result conflicts now preserve the remote version while append-only logs are merged, and source/code conflicts still fail closed. Verification pending.
## Automated checkpoint — 2026-10-09 19:14:09 IST
- Workflow run: 37936777969
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-09 19:23:43 IST
- Workflow run: 37938433270
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-09 19:52:13 IST
- Workflow run: 37942202655
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=11,108; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Audit-implementation correction — PA-011/PA-012 (2026-10-09)

- **ATM-offset audit:** Previous counts generated by run 37942202655 are superseded. Its coverage-only script mapped `atm_offset_steps` to rank positions among available strikes and used the index close at the entry timestamp. The corrected code uses exact-time index open, modal strike step from the exact-time option snapshot, and exact `ATM + offset × step` targets. Rerun required.
- **ABS_DELTA audit:** Run [37944408314](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37944408314) failed at self-test before reading market data. Corrected `sigma=0.18` and the negative IV fixture. The resolver now selects only from the exact `entry_ts − 1 minute` option/index closes and predecision OI; entry bar open is separately checked. Rerun required.
- **No parameter-grid changes:** v1.3 domains and IDs remain frozen. The corrected audits contain no strategy P&L and cannot by themselves promote or reject a strategy.
- **Next gate:** successful selected ATM-offset audit, successful point-in-time IV/delta audit, then a small generic single-/multi-leg fill engine test with hand-calculated fixtures before the 9.38M config queue is allowed to produce P&L.


## PA-013 — prior-bar OI gate correction (2026-10-09)

- A further audit found that the ATM-offset screen used current entry-bar OI to gate a trade simulated at that same bar's open. This timing is not accepted.
- The selected-strike script now requires OI>=100 at exact entry_ts minus one minute, along with a unique OHLC-valid exact entry-time contract bar. Current-bar OI is diagnostics only.
- The current factor workflow run 37954806932 checked out the earlier PA-011/PA-012 commit before PA-013 and is not an acceptance run for the final selected-strike audit. Its broad option event scan remains separable from this selected-leg change; any old selected-strike output from it is stale.
- Delta resolver workflow 37954839508 is queued behind the factor workflow; it will check out the corrected prior-bar code when its job starts.
- No P&L has been calculated and no v1.3 grid domain/ID changed. Fresh selected-strike and delta audit results remain mandatory.
## Automated checkpoint — 2026-10-09 21:34:23 IST
- Workflow run: 37954806932
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=11,109; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Focused selected-strike audit — run 37956261518 (2026-10-09T16:11:45.775659+00:00)
- Source revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 49f0b09b3fd61b102bcc232686c842d6fd22534b6d1207d10a017befb1322f55
- Protocol SHA256: f3e910a064cc7af18885617f9e4c25cf5ef901c491a6f40ffd124808cb71e6f6
- Expected/audited events: 1068/1068
- Expiry files audited/errors: 267/0
- OI eligible prior-bar rows: 10552
- Entry-bar valid AND prior-OI-eligible rows: 10501
- Exact-index + entry-open + prior-OI eligible rows: 10501
- This is coverage only; no P&L or strategy promotion.


## Point-in-time delta audit — run 37956675818 (2026-10-09T16:14:15.196036+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: f3e910a064cc7af18885617f9e4c25cf5ef901c491a6f40ffd124808cb71e6f6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.


## Verified selected-strike, model-delta and replay-kernel checkpoint — 2026-10-09

- **ATM_OFFSET:** run [37956261518](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37956261518) completed successfully with the corrected PA-011/PA-013 code. Source and protocol fingerprints are in `results/phase52/selected_strike_coverage/summary.json`. Of 27,768 offset/type rows, 10,552 passed prior-bar OI≥100, 10,501 also had valid exact entry OHLC, 10,405 also had exact-index and target-expiry exit support. These are offset/type audit rows, not trades or P&L.
- **ABS_DELTA:** run [37956675818](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37956675818) completed successfully with prior-completed-minute inputs and code/protocol fingerprints. All 4,272 expected delta/type checks across 267 expiry files were emitted; 232 lacked an exact prior minute, 148 had no prior-OI-qualified candidate, 3,892 passed the prior-OI gate, and only 2,232 had valid exact entry fill bars. Black–Scholes outputs are model Greeks only. This selector remains ineligible for P&L until the end-to-end resolver consumes these exact gates and reports excluded rows.
- **Replay kernel:** run [37957753452](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37957753452) passed synthetic golden tests for exact bars, common timestamps, prior-bar OI, fill price/slippage, six cost scenarios, liquidity-range proxy, next-open TP and fail-closed gates. First run [37957499754](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37957499754) passed the test but failed writing the evidence manifest to an unexpanded `$RUNNER_TEMP` path; fixed and verified.
- **Current decision:** no strategy promotion. No Phase52 variable-grid configuration has yet been backtested. The next stage is strategy-template parsing/family resolution and integration testing before first real-data configuration shard.


## Latest verified checkpoint — 2026-10-09 22:38 IST

- **Template resolver tests:** [run 37959442745](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37959442745) passed source-binding and synthetic exact-chain checks for all 52 family rows: 45 option-only templates resolvable and 7 explicitly blocked, with zero historical market data or P&L used.
- **Replay kernel / fee parity:** [run 37958266044](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37958266044) passed canonical exact-bar, prior-OI, common-exit, hand-calculated fill, six brokerage/slippage scenario and Phase43 fee-parity fixtures. The one-leg hand calculation gives ₹1,618.50 after adverse slippage before fees; the two-leg vertical gives ₹3,172.00 after slippage before fees.
- **Reference lots:** code review found `reference_lots_per_leg` was recorded but not multiplied into resolved quantities after optional ratio overrides. Corrected before any historical configuration P&L, with tests for both ratio×reference-lot scaling and native 1:2:1 butterfly scaling.
- **Synthetic whole-position integration:** [run 37960484240](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37960484240) passed end-to-end resolution and costed replay on synthetic exact bars for all 45 supported option-only templates (45 positions × six cost scenarios = 270 synthetic scenario rows). It also passed missing-entry, low-prior-OI, missing-exit, no-common-time, ratio/lot-scaling and date-aware cost controls. The all-position output flags no historical P&L and no candidate is promotable.
- **Test-harness correction:** initial whole-position run [37960340815](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37960340815) failed because the base butterfly fixture accidentally overrode the native leg ratio with `[1,1]`; the fixture was corrected and [rerun 37960484240](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37960484240) passed. The failed run is retained in the error log.
- **Grid:** v1.3 remains 9,379,584 finite configurations; 360,000 have been enumerated, and zero historical Phase52 grid configurations have been backtested. Queue enumeration is not strategy evidence.
- **Data / rights gates:** pinned intraday index history ends 2026-07-02, the 2026-07-28 and 2026-08-04 sessions remain unresolved, and the primary historical options data is CC BY-NC 4.0. Results are research-only; no commercial/live-readiness conclusion is allowed.
- **Next:** implement a data-backed limited runner and exact configuration-specific strike/exit/cost manifest. Do not launch the finite grid until non-supported selectors and exits fail closed, option legs have exact coverage, and runner/inference artifacts are reproducible.

## Bounded historical pilot checkpoint

- **Run:** [37962192723](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37962192723); job=failure; self-test=success; plan-only=success; replay=failure.
- **Frozen pilot preflight only:** configs=40; events=24; planned config-event rows=480; historical replay report missing.
- **Interpretation:** bounded BASELINE engineering pilot only; no winner ranking/promotion. Holdout remains untouched. Queue enumeration is not a backtest count.

## Bounded historical pilot checkpoint

- **Run:** [37962948690](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37962948690); job=success; self-test=success; plan-only=success; replay=success.
- **Pilot result status:** HISTORICAL_BASELINE_PILOT_COMPLETE_WITH_EXPLICIT_EXCLUSIONS; configs=40; planned config-event rows=480; executed=1; excluded/errors=479; cost rows=6; source file errors=0.
- **Interpretation:** bounded BASELINE engineering pilot only; no winner ranking/promotion. Holdout remains untouched. Queue enumeration is not a backtest count.


## PA-015 — 2026-10-10 — Exact duplicate row normalization for the historical pilot

- The v0.1 pilot executed 1 of 480 planned config-event rows; 274 were blocked by duplicate exact contract bars and 205 failed the preregistered 2% high-low/open proxy gate.
- Change: v0.2 removes only rows identical across all columns after canonical timestamp/type/numeric normalization. Conflicting rows with the same contract key are not averaged or arbitrarily selected; they remain blocked. The frozen 40 configurations, 24 events, splits, costs and OHLC proxy threshold are unchanged.
- Interpretation: this is a source-normalization/coverage engineering rerun, not a performance retest. The 2% high-low/open test is an OHLC-range proxy, not an observed bid/ask spread; it remains a conservative data-quality exclusion and cannot establish executable liquidity.
- The v0.1 report is preserved. v0.2 must report per-file original normalized row counts, exact duplicate rows removed, conflicts remaining, and complete 480-row status reconciliation before it can pass.


## Pilot v0.2 result — 2026-10-10 IST

- Workflow run: [37980455805](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37980455805). Self-test, preflight and replay passed; persistence failed after replay due rebase conflicts in PHASE52_STATUS.md, PHASE52_RESEARCH_LOG.md and PHASE52_CHAT_LOG.md.
- Full status reconciliation: 379 EXCLUDED_OHLC_RANGE_PROXY, 100 BLOCKED_LEG_ELIGIBILITY, 1 REPLAY_PASS (480 total). Thirteen source files audited, zero source-file errors, zero replay exceptions; six cost rows for the single replayed event.
- This is insufficient for profitability inference. Report summary: results/phase52/historical_pilot/v0.2-run-37980455805-summary.json. Detailed audit: results/phase52/historical_pilot/v0.2-run-37980455805-audit.md. Do not rank strategies, claim statistical significance or access holdout.

## Resume checkpoint — 2026-10-10 — planned Phase 52 work resumed

- User closed the OpenChart investigation. Its historical negative result remains archived for provenance, but no more OpenChart work is planned.
- **Next gate 1:** fix the historical pilot's shared-log checkpoint persistence/rebase conflict with idempotent, latest-tip-aware writes and regression coverage.
- **Next gate 2:** perform a coverage-only decomposition of the same v0.2 480-row event ledger: 379 OHLC-range-proxy exclusions and 100 leg-eligibility blocks. Trace reasons to exact source files/contracts/timestamps; exclusions are not losing trades.
- **Frozen constraints:** no threshold/filter relaxation, no change to the 40 configurations × 24 events, costs, validation splits or holdout; no strategy ranking/promotion from 1 executed row.


## Resume checkpoint — 2026-10-10 — artifact reconciliation and root-cause diagnosis

- **Provenance discrepancy resolved:** the committed branch `report.json`/CSVs are v0.1. The separately uploaded artifact for v0.2 run [37980455805](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37980455805) is independently verified as pilot `phase52-historical-base-pilot-v0.2`; artifact digest `sha256:34b987e2fa19821898582145ae6d4403a64f6d9d085f588628a07b6e78da2aaa`.
- Canonical v0.2 counts from its own report and 480-row CSV: 379 `EXCLUDED_OHLC_RANGE_PROXY`, 100 `BLOCKED_LEG_ELIGIBILITY`, 1 `REPLAY_PASS`. No row/status mismatch inside the v0.2 artifact.
- **Eligibility root cause:** all 100 blocked rows have `PRIOR_OI_MISSING_OR_BELOW_GATE` and prior OI = 0.0; all are in validation, distributed across five selected event IDs (20 rows each). This is unavailable/zero prior OI, not duplicate-bar failure.
- **OHLC proxy diagnosis:** all 379 measured high-low/open ratios exceed the frozen 2% gate; range is 2.38%–44.44% (34 rows 2–5%, 149 rows 5–10%, 167 rows 10–20%, 29 rows over 20%). This is an intraminute range proxy, not a measured quoted bid-ask spread.
- One row replayed: `BUY_CALL`, development, 2022-12-15 13:00 IST. Its modeled net P&L is negative across all six cost scenarios (about -₹166.19 to -₹194.79 depending on brokerage/stress). It is a single modeled row, not profitability evidence; no strategy is promoted.
- Persistence fix and a real Git-rebase regression test are committed; validation run [37983999726](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37983999726) is in progress. No filter, grid, costs, splits or holdout are changed.
- Historical note: the committed `report.json` was v0.1 (274 blocked / 205 proxy exclusions / 1 replay pass). The v0.2 run artifact is separately verified (100 blocked / 379 proxy exclusions / 1 replay pass); the difference reflects distinct pilot versions, not conflicting rows. See F52-DATA-PROVENANCE-001 closure in the error log.
- Persistence repair is verified: workflow [37983999726](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37983999726) passed its local-Git concurrency regression test and successfully persisted the replay checkpoint. Coverage is still inadequate; the audit-provenance correction v0.2.1 is running as [37984566094](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37984566094). No result is promoted.

## Bounded historical pilot checkpoint

- **Run:** [37983999726](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37983999726); job=success; self-test=success; plan-only=success; replay=success.
- **Pilot result status:** HISTORICAL_BASELINE_PILOT_COMPLETE_WITH_EXPLICIT_EXCLUSIONS; configs=40; planned config-event rows=480; executed=1; excluded/errors=479; cost rows=6; source file errors=0.
- **Interpretation:** bounded BASELINE engineering pilot only; no winner ranking/promotion. Holdout remains untouched. Queue enumeration is not a backtest count.

## Bounded historical pilot checkpoint

- **Run:** [37984566094](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37984566094); job=success; self-test=success; plan-only=success; replay=success.
- **Pilot result status:** HISTORICAL_BASELINE_PILOT_COMPLETE_WITH_EXPLICIT_EXCLUSIONS; configs=40; planned config-event rows=480; executed=1; excluded/errors=479; cost rows=6; source file errors=0.
- **Interpretation:** bounded BASELINE engineering pilot only; no winner ranking/promotion. Holdout remains untouched. Queue enumeration is not a backtest count.

## Leg-evidence repair run \37989502259

- Run: [\37989502259](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/\37989502259)
- Job status: \failure
- Intended change: preserve all resolved-leg range diagnostics without changing the frozen 2% eligibility rule, costs, or event universe.
- Status counts and per-row leg completeness must be reviewed from the uploaded artifact before using it in Phase 54.

## Leg-evidence repair run \37989783135

- Run: [\37989783135](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/\37989783135)
- Job status: \failure
- Intended change: preserve all resolved-leg range diagnostics without changing the frozen 2% eligibility rule, costs, or event universe.
- Status counts and per-row leg completeness must be reviewed from the uploaded artifact before using it in Phase 54.


## Leg-evidence repair checkpoint (2026-10-10)

First run failed closed on code-fingerprint drift and exposed escaped workflow expressions. Both issues were corrected. Verification run [37989827840](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37989827840) is queued; no replay result is accepted yet.

## Leg-evidence repair run 37990101556

- Run: [37990101556](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37990101556)
- Job status: failure
- Intended change: preserve all resolved-leg range diagnostics without changing the frozen 2% eligibility rule, costs, or event universe.
- Status counts and per-row leg completeness must be reviewed from the uploaded artifact before using it in Phase 54.

## Leg-evidence repair run 37990362985

- Run: [37990362985](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37990362985)
- Job status: success
- Intended change: preserve all resolved-leg range diagnostics without changing the frozen 2% eligibility rule, costs, or event universe.
- Status counts and per-row leg completeness must be reviewed from the uploaded artifact before using it in Phase 54.

## Leg-evidence repair run 37992542028

- Run: [37992542028](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37992542028)
- Job status: success
- Intended change: preserve all resolved-leg range diagnostics without changing the frozen 2% eligibility rule, costs, or event universe.
- Status counts and per-row leg completeness must be reviewed from the uploaded artifact before using it in Phase 54.

## Latest verified replay evidence — 2026-10-10

- Canonical evidence-repair run: [37990362985](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37990362985); replay, validation, artifact upload and persistence succeeded.
- Accepted v0.2.1 ledger: 480 rows; 40 frozen configurations × 24 development/validation events; 379 `EXCLUDED_OHLC_RANGE_PROXY`, 100 `BLOCKED_LEG_ELIGIBILITY`, 1 `REPLAY_PASS`; zero replay exceptions and zero source file errors.
- Payload audit: the 379 range-excluded rows and the single replay pass preserve complete selected-leg records. The 100 OI-blocked rows each contain a conclusive required-leg prior-OI failure (observed prior OI below 100), but remaining strategy legs are not all audited in this Phase 52 artifact.
- Phase 54 consumed the matching ledger byte-for-byte and completed its preregistered 11-threshold coverage sensitivity in [run 37992502101](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37992502101). Results are coverage-only; see the linked Phase 54 report on its branch.
- **Scientific conclusion unchanged:** only 1/480 row passed the frozen 2% gate. This does not establish profitability. No factor selector is validated and no strategy is promoted.
- **Next bounded engineering task:** Phase 55 now closes the remaining full-leg-audit gap for the 100 resolver-level OI blocks. It keeps the grid, source revision, 2% baseline, costs, splits and holdout unchanged. Current Phase 55 rerun: [37993167521](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37993167521); full row/leg validation remains pending.
- Ledger blob SHA: `dc0d600be6bd96da6e016623f6b5f4ffaef9a644`; pinned source revision `0f4800e43e6f96cec0794369d78eb4d3c4211ef5`.


## Cross-phase continuation checkpoint — 2026-10-10

- Phase 55 selected-leg serialization audit passed 480/480 rows; [run 37993968572](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37993968572).
- Phase 54 eligibility sensitivity completed from the canonical Phase 55 ledger; [run 38018639487](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/38018639487). The 11 thresholds admit 1, 1, 8, 24, 55, 91, 150, 227, 298, 345 and 380 rows, but this is not spread or P&L evidence.
- Supporting source diagnosis found one exact prior-minute row with source-recorded OI=0 for all 60 unique contract-time keys referenced by 220 blocked leg records across 100 configuration-event rows; [run 38018825640](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/38018825640). The OI>=100 rule remains unchanged.
- Phase 56 cost-aware OHLC price-reference sensitivity completed on the canonical Phase 55 ledger; [run 38019323348](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/38019323348). It emitted 18,960 modeled scenario rows; five configuration-threshold pairs pass the severe-cost screen only at the 1000% diagnostic threshold. These are quote-validation leads only, not strategy winners.
- The core Phase 52 factor-conditioned strategy research remains OPEN. BASELINE pilot has one eligible row at the frozen 2% proxy, the legacy factor-router validation was negative, and free independent historical bid/ask/depth remains a source blocker. No factor selector, configuration, or strategy is promoted; holdout remains untouched.
- Next gate: complete the independent Phase 57 replay reproduction, reconcile it to the accepted Phase 56 matrix for common cost cases, then return to source-backed factor-selector evaluation or stop if quote/data coverage remains insufficient.

## Cross-phase checkpoint — 2026-10-10, source gate closed

- Phase 55 full selected-leg audit: PASS, 480/480 rows, [run 37993968572](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/37993968572).
- Phase 54 sensitivity rerun against the synced canonical Phase 55 ledger: PASS, [run 38018639487](https://github.com/vishnuvcr/Final-Stand-v5-1-1-1/actions/runs/38018639487). Input SHA-256 `fbae8f080a685b2bafcc1248995b9342fea4c598110916e42296bee1af57dd55`; all 480 rows reconcile at all 11 thresholds.
- Phase 56/57 cost-aware OHLC-reference sensitivity and independent reproduction are complete; this validates model reproducibility only, not executable fills or profitability.
- Phase 60 evidence sufficiency and Phase 61 new-source restart audit both returned NO-GO. Five new leads reviewed; zero accepted for sample validation. No further empirical factor-conditioned testing is authorized until documented data-use rights and an exact target-date/contract sample are available.
- **Current decision:** Phase 52 remains scientifically OPEN but empirically BLOCKED at the data-source gate. The 2% baseline has one eligible/executed row out of 480; no factor selector or strategy is promoted; holdout untouched.
- **Next permitted action:** only resume source validation when written authorization or a genuinely new source with documented rights and exact sample/schema evidence is supplied. Do not repeat the same metadata-only source search or loosen the frozen OI/range gates.


## Point-in-time delta audit — run 38043797172 (2026-10-10T10:20:05.827568+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.


## Point-in-time delta audit — run 38131479306 (2026-10-11T10:24:42.166288+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.


## Point-in-time delta audit — run 38241851811 (2026-10-12T11:28:16.844289+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-12 18:48:55 IST
- Workflow run: 38253074668
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.

## Automated checkpoint — 2026-10-13 16:44:35 IST
- Workflow run: 38386288327
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 38387726161 (2026-10-13T11:18:18.649394+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-14 14:40:02 IST
- Workflow run: 38538476053
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 38539264113 (2026-10-14T09:12:51.530444+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-15 14:10:49 IST
- Workflow run: 38705997358
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 38706707521 (2026-10-15T08:43:26.042322+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-16 14:07:52 IST
- Workflow run: 38873224809
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 38874039857 (2026-10-16T08:41:00.615708+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-17 13:41:56 IST
- Workflow run: 39015511147
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39015815370 (2026-10-17T08:15:08.824313+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-18 13:57:35 IST
- Workflow run: 39110570295
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39111018345 (2026-10-18T08:31:11.670483+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-19 14:48:55 IST
- Workflow run: 39228001332
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39228966911 (2026-10-19T09:22:44.005601+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-20 14:30:24 IST
- Workflow run: 39395683474
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39396492186 (2026-10-20T09:04:09.567349+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-21 14:30:52 IST
- Workflow run: 39571720120
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39572517939 (2026-10-21T09:04:36.496626+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-22 14:29:54 IST
- Workflow run: 39750451309
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39751319049 (2026-10-22T09:03:39.041593+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-23 14:27:35 IST
- Workflow run: 39926719956
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 39927407797 (2026-10-23T09:00:03.481950+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-24 14:05:35 IST
- Workflow run: 40077519242
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 40077846281 (2026-10-24T08:39:44.161149+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-25 14:20:00 IST
- Workflow run: 40177284518
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 40177703521 (2026-10-25T08:53:26.558826+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-26 14:56:59 IST
- Workflow run: 40297823853
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 40298854732 (2026-10-26T09:29:38.042473+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-27 14:54:33 IST
- Workflow run: 40479121115
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 40479962266 (2026-10-27T09:29:17.145222+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-28 15:35:48 IST
- Workflow run: 40667942752
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 40668606315 (2026-10-28T10:08:30.619174+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-29 15:57:59 IST
- Workflow run: 40856283610
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 40857219144 (2026-10-29T10:31:13.814745+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-30 16:02:09 IST
- Workflow run: 41039770784
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 41040830742 (2026-10-30T10:35:08.652228+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-10-31 15:35:29 IST
- Workflow run: 41190387716
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 41190723256 (2026-10-31T10:08:18.701700+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-01 16:25:51 IST
- Workflow run: 41298597911
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 41299038861 (2026-11-01T10:58:54.647868+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-02 17:15:31 IST
- Workflow run: 41437477492
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 41438613086 (2026-11-02T11:48:28.937098+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-03 16:54:05 IST
- Workflow run: 41625179346
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 41626531160 (2026-11-03T11:26:52.692248+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-04 16:59:24 IST
- Workflow run: 41820062707
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 41821802415 (2026-11-04T11:36:00.061019+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-05 16:57:43 IST
- Workflow run: 42017899952
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 42019280528 (2026-11-05T11:31:41.840310+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-06 16:59:46 IST
- Workflow run: 42208974055
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 42210470249 (2026-11-06T11:33:09.971657+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-07 16:12:09 IST
- Workflow run: 42364311381
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 42364914083 (2026-11-07T10:44:37.693084+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-08 16:21:49 IST
- Workflow run: 42472266876
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 42472739791 (2026-11-08T10:54:14.965120+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-09 17:33:40 IST
- Workflow run: 42612752814
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 42614209907 (2026-11-09T12:09:21.538519+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-10 17:10:33 IST
- Workflow run: 42807762334
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 42809890031 (2026-11-10T11:47:48.032761+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-11 16:59:59 IST
- Workflow run: 43010764706
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 43011888152 (2026-11-11T11:32:26.644273+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-12 17:20:28 IST
- Workflow run: 43210689532
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 43212341368 (2026-11-12T11:53:15.272613+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-13 17:01:18 IST
- Workflow run: 43416269336
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 43417628029 (2026-11-13T11:33:54.848401+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-14 16:28:38 IST
- Workflow run: 43586685442
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 43587455700 (2026-11-14T11:01:24.961659+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-15 17:01:44 IST
- Workflow run: 43708336374
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 43709098542 (2026-11-15T11:34:22.219348+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-16 17:30:21 IST
- Workflow run: 43861320991
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 43862867956 (2026-11-16T12:04:53.955075+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-17 17:52:46 IST
- Workflow run: 44081046873
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 44083122660 (2026-11-17T12:29:17.393831+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-18 17:44:21 IST
- Workflow run: 44299778866
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 44301910241 (2026-11-18T12:16:38.210944+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-19 17:41:08 IST
- Workflow run: 44519406956
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 44520938830 (2026-11-19T12:14:23.533499+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-20 17:37:16 IST
- Workflow run: 44731917601
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 44733443731 (2026-11-20T12:12:35.835977+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-21 17:12:21 IST
- Workflow run: 44899502506
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 44900550771 (2026-11-21T11:46:44.639125+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-22 17:29:27 IST
- Workflow run: 45018906792
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 45019862888 (2026-11-22T12:02:25.149038+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-23 19:05:23 IST
- Workflow run: 45183636299
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 45185838457 (2026-11-23T13:39:57.308723+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-24 19:47:35 IST
- Workflow run: 45409914358
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 45412062896 (2026-11-24T14:20:44.510246+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-25 19:00:59 IST
- Workflow run: 45622013014
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 45623995899 (2026-11-25T13:33:42.777376+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-26 18:38:23 IST
- Workflow run: 45824508855
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 45826061316 (2026-11-26T13:11:16.212922+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-27 18:32:06 IST
- Workflow run: 46002414751
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 46004131097 (2026-11-27T13:08:15.873325+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-28 17:44:25 IST
- Workflow run: 46142940875
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 46144087444 (2026-11-28T12:22:39.317942+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-29 17:57:07 IST
- Workflow run: 46261604461
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 46262887639 (2026-11-29T12:36:11.840022+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-11-30 19:48:56 IST
- Workflow run: 46435570061
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 46438734494 (2026-11-30T14:27:20.788409+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-02 03:21:41 IST
- Workflow run: 46752078561
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 46754338198 (2026-12-01T21:58:36.009115+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-03 08:28:21 IST
- Workflow run: 47022905933
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 47024920658 (2026-12-03T03:08:13.775206+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-04 10:22:15 IST
- Workflow run: 47268166482
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 47269081903 (2026-12-04T04:54:17.508403+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-05 18:06:32 IST
- Workflow run: 47519320377
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 47520447379 (2026-12-05T12:39:13.511151+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-06 17:58:16 IST
- Workflow run: 47648549624
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 47650153754 (2026-12-06T12:38:16.951837+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-07 19:38:27 IST
- Workflow run: 47836126486
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 47838973928 (2026-12-07T14:14:11.669566+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-08 20:23:28 IST
- Workflow run: 48084944085
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 48086724427 (2026-12-08T14:56:36.499064+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-09 22:47:19 IST
- Workflow run: 48357850227
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 48360349401 (2026-12-09T17:23:05.532661+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-11 00:19:52 IST
- Workflow run: 48619140599
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 48621740220 (2026-12-10T18:56:47.094541+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-12 01:39:36 IST
- Workflow run: 48863444377
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 48865147313 (2026-12-11T20:12:18.404271+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-13 00:20:37 IST
- Workflow run: 49011522628
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 49012856843 (2026-12-12T18:56:53.826077+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-13 23:52:44 IST
- Workflow run: 49144952382
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 49146752475 (2026-12-13T18:28:10.105137+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-15 01:27:45 IST
- Workflow run: 49377123303
- Source leads newly recorded: 3.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 49379213368 (2026-12-14T20:01:44.775157+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-16 05:18:02 IST
- Workflow run: 49675084315
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 49677198833 (2026-12-15T23:50:49.700236+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-16 20:24:36 IST
- Workflow run: 49822750115
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 49824643776 (2026-12-16T14:57:17.434963+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-17 15:56:20 IST
- Workflow run: 50029272715
- Source leads newly recorded: 3.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 50031990283 (2026-12-17T10:33:24.768946+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-18 15:39:01 IST
- Workflow run: 50270777874
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 50271781550 (2026-12-18T10:11:55.215226+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-19 15:10:50 IST
- Workflow run: 50470959919
- Source leads newly recorded: 3.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 50471711130 (2026-12-19T09:43:27.223420+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-20 15:15:38 IST
- Workflow run: 50608527891
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 50609126166 (2026-12-20T09:48:35.874446+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-21 16:42:32 IST
- Workflow run: 50785494109
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 50787587824 (2026-12-21T11:15:57.193158+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-22 16:17:33 IST
- Workflow run: 51035717200
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 51037558620 (2026-12-22T10:50:37.655419+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-23 16:15:36 IST
- Workflow run: 51311286233
- Source leads newly recorded: 3.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 51314236851 (2026-12-23T10:56:25.490441+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-24 16:29:40 IST
- Workflow run: 51568609520
- Source leads newly recorded: 8.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 51569901145 (2026-12-24T11:01:56.188570+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-25 16:37:02 IST
- Workflow run: 51773728896
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 51774869443 (2026-12-25T11:10:43.283976+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-26 16:05:58 IST
- Workflow run: 51934511048
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 51935516919 (2026-12-26T10:38:39.507612+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-27 16:14:46 IST
- Workflow run: 52095794184
- Source leads newly recorded: 2.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 52096486461 (2026-12-27T10:47:55.569628+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-28 17:46:00 IST
- Workflow run: 52290772380
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 52294400623 (2026-12-28T12:27:47.029701+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-29 17:06:46 IST
- Workflow run: 52510533085
- Source leads newly recorded: 3.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 52512379822 (2026-12-29T11:40:20.621138+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-30 16:44:39 IST
- Workflow run: 52736139572
- Source leads newly recorded: 0.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 52738355020 (2026-12-30T11:17:12.448335+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2026-12-31 17:05:15 IST
- Workflow run: 52955708682
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 52957068832 (2026-12-31T11:37:46.482650+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2027-01-01 17:17:58 IST
- Workflow run: 53132861786
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 53134274823 (2027-01-01T11:51:51.109098+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.

## Automated checkpoint — 2027-01-02 16:19:58 IST
- Workflow run: 53285950623
- Source leads newly recorded: 1.
- Configurations enumerated in this run: 25,000 of 9,379,584 finite-grid combinations. This is queue enumeration only, not strategy testing.
- Selected ATM-offset audit: SELECTED_STRIKE_ATM_OFFSET_COVERAGE_AUDIT_COMPLETE; 27,768 leg-event rows; strict exact-index/OI/expiry-exit rows=10,405; no P&L.
- Daily EOD factor-selector: EOD_FACTOR_SELECTOR_VALIDATION_ONLY_NO_PROMOTION; validation diagnostic=EOD_VOLUME_PCR uplift=923 INR/event, Holm p=1.0000; report at results/phase52/daily_eod_selector/REPORT.md.
- Legacy factor-selector pilot: FACTOR_SELECTOR_VALIDATION_ONLY_HOLDOUT_BLOCKED_NO_PROMOTION (PIT match 68.2%); report at research/phase52/results/factor_attribution/REPORT.md.


## Point-in-time delta audit — run 53286795890 (2027-01-02T10:52:17.581501+00:00)
- Status: MODEL_DELTA_AUDIT_COMPLETE
- Dataset revision: 0f4800e43e6f96cec0794369d78eb4d3c4211ef5
- Audit source SHA256: 9d343d1f53338a6fe5741ba8c0d560a8ebfe783a2565c860f6873235a61b4ce3
- Replay protocol SHA256: 5d1a450407e07fc272272db9d42b9ddaad6bb43187ec7e5f7c2bbdd5841cf5a6
- Expiry files audited/errors: 267/0
- Expected/actual selection rows: 4272/4272
- Rows with prior-OI-qualified selections: 3892
- Exact entry fill bars available: 2232
- Model delta is diagnostic only; no P&L or promotion.
