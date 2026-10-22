# Team12 - Testing documentation
## Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-23 | Initial version |

## 1. Test Responsibility & Schedule

### 1.1 Test Execution Schedule

| Scope | Owner | Schedule |
| --- | --- | --- |
| MemoryQA dataset, reference answers, and family-memory QA evaluation | Junha | Iteration 2 evaluation completed on October 22, 2026 |

### 1.2 Pull Request and Merge Requirements

Changes are submitted through separate feature branches and pull requests.
The October 16 meeting assigned PR review to Daehyeop.

During Iteration 2, Junha performed additional manual validation:

- PR #13 recorded 45 passing backend tests and one skipped live test.
- PR #17/#18 were checked together for build, lint, UI behavior,
family-room consistency, and photo memory usage. Blocking findings
were followed by fixes and rechecks.
- Integration PR #21 recorded a conflict-free merge preview and
119 backend tests: 116 passed and three skipped.

Proposed checks for subsequent merges:

- Run tests covering the changed behavior and affected existing features.
- For Android changes, require the debug build, lint, and affected
instrumentation tests to pass.
- Fix and recheck blocking correctness, privacy, and resource-use issues.
- Validate interacting branches together before integration.
- Record the tested revision, commands, results, and reasons for skipped tests.

These records demonstrate manual review and validation; they do not
establish automatically enforced CI or branch-protection requirements.

### Pull Request and Merge Requirements

Changes are submitted through separate feature branches and pull requests.
The October 16 meeting assigned PR review to Daehyeop.

During Iteration 2, Junha performed additional manual validation:

- PR #13 recorded 45 passing backend tests and one skipped live test.
- PR #17/#18 were checked together for build, lint, UI behavior,
family-room consistency, and photo memory usage. Blocking findings
were followed by fixes and rechecks.
- Integration PR #21 recorded a conflict-free merge preview and
119 backend tests: 116 passed and three skipped.

Proposed checks for subsequent merges:

- Run tests covering the changed behavior and affected existing features.
- For Android changes, require the debug build, lint, and affected
instrumentation tests to pass.
- Fix and recheck blocking correctness, privacy, and resource-use issues.
- Validate interacting branches together before integration.
- Record the tested revision, commands, results, and reasons for skipped tests.

These records demonstrate manual review and validation; they do not
establish automatically enforced CI or branch-protection requirements.

## 2. Unit & Integration Testing - iter2

### 2.1 Plan

#### 2.1.1 Test Environments

#### 2.1.2 Components, Scope, and Exclusions

#### 2.1.3 Test Frameworks, Mocking Libraries, and Coverage Tools

#### 2.1.4 Coverage Targets and Rationale

#### 2.1.5 External Dependency Isolation and Test Data

#### 2.1.6 Test Cases and Mapping to User Stories and Acceptance Criteria

#### 2.1.7 Reproducible Test and Coverage Commands

### 2.2 Results

#### 2.2.1 Test Dates, Commit References, and Execution Settings

#### 2.2.2 Unit Test Results

#### 2.2.3 Integration Test Results

#### 2.2.4 Coverage Results Compared with Targets

#### 2.2.5 Failed and Skipped Tests

#### 2.2.6 Deviations from the Plan and Follow-up Actions

#### 2.2.7 Test Logs, Coverage Reports, and Screenshots

## 3. AI Module Testing

### Plan

**Objective.** Compare Graphiti with Full History for answering questions about family posts as stored history grows.

**Dataset.** MemoryQA photos were adapted into posts for one synthetic four-person family. The three nested datasets contain 100/200/300 historical posts and 40/80/120 historical photos. All conditions use the same 20 current posts and 30 questions, covering family facts, changed responsibilities, corrections, and similar objects belonging to different people. Only records preceding the question time are eligible.

Each question has an expected answer, supporting post IDs, and a semantic grading rubric. The original ten questions were retained and twenty added. Three repetitions per question produce **540 tasks: 30 × 3 × 3 history sizes × 2 conditions**.

| Condition | Memory supplied to the answer model |
| --- | --- |
| Full History | All eligible stored photo-and-caption descriptions in one answer call |
| Graphiti | Search decision → graph retrieval → answer using selected facts and source descriptions |

Both receive the same current photo, caption, and author/viewer relationship. They share the base answer prompt; Graphiti additionally uses the app’s retrieval instructions.

| Setting | Value |
| --- | --- |
| Model / service tier / reasoning | `gpt-6-luna` / `fast` / `none` |
| Output limits | Answer: 700 tokens; search decision: 1,200 tokens |
| Search limits | Up to 5 queries; final fact budget: 5 |
| Execution | Concurrency 1; task-order seed 20261022; no warmup exclusion |
| App commit | `f66961ed7201989fc1f74674afde85af88a8028f` |

Prompt text and settings are preserved in [frozen_sources.json](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation/Family-Memory-QA-30-2026-10-22/frozen_sources.json). Cases and references are in [qa_runtime.json](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation/Family-Memory-QA-30-2026-10-22/qa_runtime.json) and [qa_gold.json](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation/Family-Memory-QA-30-2026-10-22/qa_gold.json).

**Assessment.** Answers and supplied evidence were reviewed semantically against the rubric; exact wording was not required. Independent human review is pending.

**Relative metrics.** At each history size, calculate **Graphiti / Full History**, with Full History set to **1.00**. Proposed targets retain at least 90% of baseline quality, reduce generation tokens by at least 30%, and allow up to twice the response time. Apply each target separately at 100, 200, and 300 posts.

| Metric | Definition | Proposed target |
| --- | --- | --- |
| Answer Satisfaction Ratio | Ratio of rates answering the requested fact correctly for the intended person and time | ≥0.90 |
| Answer Accuracy Ratio | Ratio of rates satisfying the question without material false or unsupported additions | ≥0.90 |
| Evidence Coverage Ratio | Ratio of rates with sufficient support in the final memory context | ≥0.90 |
| False Connection Rate Ratio | Ratio of rates asserting a wrong person, object, relationship, or temporal state | ≤1.50 |
| Unsupported Addition Rate Ratio | Ratio of rates adding material false or unsupported facts | ≤1.50 |
| Memory Update Error Rate Ratio | Ratio of rates asserting old states as current, within 11 update questions | ≤1.50 |
| Generation Tokens per Question Ratio | Ratio of input + output tokens across all generation calls per question | ≤0.70 |
| Mean Response Time Ratio | Ratio of mean server QA durations | ≤2.00 |
| P95 Response Time Ratio | Ratio of P95 server QA durations | ≤2.00 |

For error metrics with a zero Full History rate, report counts and apply an absolute Graphiti error-rate limit of 5% instead of dividing by zero. For the update subset, this permits at most 1 error out of 33. Quality ratios measure baseline retention, not absolute accuracy or statistical non-inferiority.

**Target revision.** The original targets were Satisfaction ≥90%, Accuracy ≥85%, Evidence ≥90%, False Connections and Unsupported Additions ≤5%, and P95 ≤10 seconds; update errors and tokens had no acceptance target. These were locally frozen before the run, without a pre-run Git commit or team approval. The first relative proposal used quality ≥0.95, error ratios ≤1.00 with zero errors when the baseline was zero, token ratio ≤0.50, and time ratios ≤1.00. The relaxed proposal above allows a larger quality and latency trade-off for lower token usage. These numerical limits are engineering proposals, not validated or team-approved thresholds. Current results are shown against them descriptively; they were set after this run and require agreement before a future acceptance test.

### Results

**Date:** October 22, 2026. **Completed:** 540/540 tasks; zero service errors. Shared app code, prompts, source records, and existing graphs were preserved.

Each condition has 90 responses per size: 30 questions × 3 repetitions. All ratios below use **Graphiti / Full History**; Pass/Fail describes whether the observed value meets the relaxed proposed target.

| History | Satisfaction ratio | Accuracy ratio | Evidence ratio | All three ≥0.90 |
| --- | --- | --- | --- | --- |
| 100 | 0.744 | 0.786 | 0.767 | Fail |
| 200 | 0.778 | 0.843 | 0.778 | Fail |
| 300 | 0.782 | 0.786 | 0.778 | Fail |

| History | False connection ratio ≤1.50 | Unsupported addition ratio ≤1.50 | Update errors: Graphiti vs. Full History; target ≤1/33 |
| --- | --- | --- | --- |
| 100 | 1.000 — Pass | 0.167 — Pass | 5/33 vs. 0/33 — Fail |
| 200 | 0.333 — Pass | 0.000 — Pass | 2/33 vs. 0/33 — Fail |
| 300 | 1.250 — Pass | 0.667 — Pass | 1/33 vs. 0/33 — Pass |

| History | Token ratio ≤0.70 | Mean-time ratio ≤2.00 | P95-time ratio ≤2.00 |
| --- | --- | --- | --- |
| 100 | 0.587 — Pass | 1.953 — Pass | 1.941 — Pass |
| 200 | 0.334 — Pass | 1.808 — Pass | 1.691 — Pass |
| 300 | 0.235 — Pass | 1.810 — Pass | 1.762 — Pass |

Graphiti met the relaxed token and latency targets at every size, but missed all three quality-retention targets. Update errors exceeded the fallback limit at 100 and 200 posts. It reduced generation tokens by **41.3–76.5%**, while mean response time was **1.81–1.95×** Full History. No history size met all proposed targets.

Embedding usage was separate: 37.2/37.4/38.9 tokens per Graphiti question. Cached input is included in generation totals; token savings are not dollar-cost estimates. Timing excludes ingestion, initial history assembly, automatic index initialization, mobile UI, and TTS.

### Failures and Follow-up

| Finding | Observed result | Next action |
| --- | --- | --- |
| Missing fact attribution or retrieval | Of 65 Graphiti core-answer failures, 42 lacked fact-edge attribution for sufficient sources and 18 failed to retrieve sufficient sources | Audit source-to-fact extraction and retrieval separately |
| Answer failure despite evidence | Five Graphiti failures had sufficient final context | Review person, object, and time resolution |
| Photo and memory confusion | Full History missed FQ27 in all three 300-post trials: the father’s recorded book differed from the book in the current photo | Add explicit checks against photo-to-owner assumptions |
| Unsupported additions | Some otherwise correct answers added unverified dates or product specifications | Check additional claims against the supplied sources |

No app or prompt changes were made after this evaluation. All Graphiti tasks generated one query; this run does not validate multi-query splitting.

**Limits.** This is one synthetic family with ten event stories and answerable questions only. Repetitions are not independent cases. Graphs were constructed separately at each size, so accuracy changes cannot be attributed solely to history size. Post Summary, prompt injection, refusal, and UI behavior are outside this evaluation.

**Evidence and reproduction.** [Detailed results](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation/Family-Memory-QA-30-2026-10-22/run_20261022/Results.md), [all responses and contexts](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation/Family-Memory-QA-30-2026-10-22/run_20261022/report.html), and [machine-readable metrics](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation/Family-Memory-QA-30-2026-10-22/run_20261022/comparison.json).

From the project workspace, the following commands resume the frozen evaluation and regenerate metrics. The evaluation requires the original environment, API credentials, SQL snapshots, and existing Neo4j groups; new tasks incur API charges.

```bash
talkdock-prompt-lab/.venv/bin/python team/iter2/Family-Memory-QA-30-2026-10-22/run_20261022/dispatch.py run
talkdock-prompt-lab/.venv/bin/python team/iter2/Family-Memory-QA-30-2026-10-22/run_20261022/analyze.py
```

Completed tasks are retained. A fresh replication requires a separate output directory and new execution records.

## 4. Known Issues & Regression Tracking - iter2

### 4.1 Known Issue Register

### 4.2 Fixes and Regression Test Results

### 4.3 Outstanding Issues and Follow-up Actions

