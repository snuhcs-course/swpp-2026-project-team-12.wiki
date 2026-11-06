# Team12 - Testing documentation
## Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-23 | Initial version |
| Rev 1.1 | 2026-11-06 | Add heuristic evaluation |
| Rev 1.2 | 2026-11-06 | Add AI module testing for Iteration 3 and Post QA improvement results |

## 1. Test Responsibility & Schedule

### Test Responsibility

| Component / Architectural Layer | Test Owner | Responsibility |
|---|---|---|
| MemoryQA dataset, reference answers, and family-memory QA evaluation | Junha | Creates and maintains the frozen evaluation dataset, reference answers, evaluation metrics, and failure analysis. |
| Django backend service and model layer | Jangha | Maintains unit tests for validation, relationship rules, model constraints, media processing, serialization, and provider-boundary behavior. |
| Django backend API layer | Jangha | Maintains integration tests for authentication, family permissions, posts, comments, voice replies, media access, and API error contracts. |
| Android frontend instrumentation layer | Daehyeop | Maintains Android device/emulator tests for feed refresh, recording, image UI, posting feedback, inline audio, comments, questions, and Android-to-Django API integration. |

### Policy for New Code

- The author of a feature is responsible for writing or updating tests for the changed behavior in the same pull request.
- A pull request must include tests for new business rules, API endpoints, bug fixes, or UI behavior when the behavior is testable.
- When a live external dependency cannot be used reliably in automated tests, the feature author must test the application boundary with mocks and document the limitation.
- The reviewer checks that changed behavior has corresponding test evidence before approving the pull request.
- If a test cannot be added, the PR description must explain why and describe the manual validation performed.

### Test Execution Schedule

| Test Scope | When Executed | Required Before Merge |
|---|---|---|
| Backend unit and integration tests | Before requesting PR review and again after changes requested during review | All relevant tests must pass. |
| Backend coverage report | At the end of each iteration and when backend test scope changes significantly | Overall coverage target and relevant component targets must be checked. |
| Android instrumentation tests | Before requesting PR review for Android changes and after changes requested during review | Affected tests must pass. The full suite must be rerun before merging frontend-wide changes. |
| MemoryQA evaluation | At the end of an iteration or when retrieval, prompts, or evaluation data change | Evaluation metrics and failure analysis must be recorded. |
| Full integration validation | Before merging interacting frontend and backend branches | Relevant backend tests, Android tests, and manual integration checks must be completed. |

The project currently records these checks manually through local test commands, pull request discussions, and iteration reports. It does not yet use automatically enforced CI, scheduled nightly testing, or branch-protection rules.

### Current Iteration 2 Execution Record

| Scope | Owner | Schedule / Result |
|---|---|---|
| MemoryQA dataset, reference answers, and family-memory QA evaluation | Junha | Iteration 2 evaluation completed on October 22, 2026 |
| Backend unit and integration testing | Jangha | October 23, 2026: 14 passed, 0 failed, 0 skipped; overall backend coverage 71% |
| Android instrumentation testing | Jangha | October 23, 2026: 51 executed, 47 passed, 4 failed on a Samsung SM-S931N physical device |
| Context-retrieval and family-memory evaluation dataset | Jangha | Prepared under `testbed/iter3_context_retrieval` for Iteration 3 evaluation |

## 2. Unit Testing & Integration Testing

### Plan

#### Frameworks

**Backend**

Backend tests use **pytest 9.1.1**, **pytest-django 4.14.0**, and **pytest-cov 7.1.0** on Python 3.12.8 and Django 5.2.18.

The backend test suite is stored in `testbed/iter2_backend/tests/`.

- `test_service_layer.py`: Service-level unit tests
- `test_model_constraints.py`: Model constraint tests
- `test_api_layer.py`: Django HTTP API integration tests

**Frontend**

Android frontend tests use **AndroidJUnit4**, **AndroidX Test Runner 1.6.2**, and **AndroidX Test JUnit 1.2.1**.

The frontend test suite is stored in `testbed/iter2_frontend/androidTest/java/kr/talkdock/app/`.

- `ApiRoundTripTest.kt`: Android-to-Django HTTP API integration test
- `RecorderTest.kt`: Audio recording completion, cancellation, and output validation
- `PhotoCarouselTest.kt`: Photo layout and carousel navigation tests
- `FeedRefreshTest.kt`: Feed refresh behavior and failure handling
- `PostingFeedbackTest.kt`: Upload completion feedback and animation tests
- `ReviewRegressionTest.kt`: Family room, photo loading, audio playback, comment, and question UI regression tests

External dependencies are isolated where possible.

- OpenAI: Feed summary, Graphiti QA, and STT cleanup are mocked in backend tests.
- Speech provider: STT transcription and TTS synthesis are mocked in backend tests.
- Database: Backend tests use a Django in-memory test database.
- File upload: Backend tests use a temporary media directory and generated test images.
- Android UI regression tests use controlled internal HTTP mock-server responses where implemented.
- `ApiRoundTripTest` connects to a running Django backend.

#### Coverage goals

| Component | Target | Reason |
|---|---:|---|
| Backend application code (`apps`) | ≥ 70% | Covers the Django service, model, and API layers together. |
| Family/Post core services | ≥ 80% | These contain family membership, permissions, post serialization, upload validation, and media-limit logic. |
| Backend API views for core flows | ≥ 80% | Covers client-facing requests, authentication, access control, and success/failure contracts. |
| Android frontend code coverage | ≥ 60% | UI and device-dependent code is harder to cover exhaustively; code coverage will be measured in a later run. |
| Android frontend test pass rate | 100% | All discovered instrumentation tests should pass before release. |

#### Scope and exclusions

Backend coverage excludes Django migration files. Generated files, local virtual environments, IDE settings, Gradle build outputs, pytest caches, coverage HTML reports, environment variables, local databases, uploaded media, Android test reports, and device logs are excluded from Git.

The backend suite does not contact real Neo4j, OpenAI, STT, or TTS services. It verifies application behavior at provider boundaries through mocks.

The Android suite covers family-room interactions, photo display and loading, feed refresh, upload feedback, recording, inline audio playback, comments, question UI, and an Android-to-backend API round trip.

The current execution does not measure Android code coverage or the quality of live AI, STT, or TTS services.

#### Reproducible commands

**Backend**

```powershell
pytest -c testbed\iter2_backend\pytest.ini testbed\iter2_backend\tests --cov=apps --cov-branch --cov-report=term-missing --cov-report=html:testbed\iter2_backend\coverage_html
```

**Android frontend**

Run from `client/` with a USB-connected Android device or emulator and a Django backend listening on port 8000.

```powershell
adb reverse tcp:8000 tcp:8000
.\gradlew.bat :app:connectedDebugAndroidTest "-PtalkDockApiUrl=http://127.0.0.1:8000/api/"
```

The Android HTML report is generated at:

```text
client/app/build/reports/androidTests/connected/debug/index.html
```

### Results

#### Test date, commit, and commands

- Test date: **2026-10-23**
- Branch: `testbed/unit-integration-testing`
- Commit: `f487eec7281304887f4919c304ea31048e47f959`
- Android device: **Samsung SM-S931N**, physical device connected through USB

**Backend command**

```powershell
pytest -c testbed\iter2_backend\pytest.ini testbed\iter2_backend\tests --cov=apps --cov-branch --cov-report=term-missing --cov-report=html:testbed\iter2_backend\coverage_html
```

**Android frontend command**

```powershell
adb reverse tcp:8000 tcp:8000
.\gradlew.bat :app:connectedDebugAndroidTest "-PtalkDockApiUrl=http://127.0.0.1:8000/api/"
```

#### Coverage and execution result

| Component | Frameworks | Target | Actual | Status | Date | Command / Report |
|---|---|---:|---:|---|---|---|
| Backend application code (`apps`) | pytest, pytest-django, pytest-cov | 70% | 71% | Pass | 10/23 | `testbed/iter2_backend/coverage_html/index.html` |
| Account API views | pytest, pytest-django, pytest-cov | 80% | 100% | Pass | 10/23 | Same backend command |
| Family services | pytest, pytest-django, pytest-cov | 80% | 83% | Pass | 10/23 | Same backend command |
| Family API views | pytest, pytest-django, pytest-cov | 80% | 95% | Pass | 10/23 | Same backend command |
| Post services | pytest, pytest-django, pytest-cov | 80% | 80% | Pass | 10/23 | Same backend command |
| Post API views | pytest, pytest-django, pytest-cov | 80% | 86% | Pass | 10/23 | Same backend command |
| Reply API views | pytest, pytest-django, pytest-cov | 80% | 100% | Pass | 10/23 | Same backend command |
| Android frontend code coverage | AndroidJUnit4, AndroidX Test Runner | 60% | Not measured | Not assessed | 10/23 | No code-coverage report generated |
| Android frontend test pass rate | AndroidJUnit4, AndroidX Test Runner | 100% | 92.2% (47/51) | Fail | 10/23 | `client/app/build/reports/androidTests/connected/debug/index.html` |

| ![이미지1](https://github.com/user-attachments/assets/09707dc7-6191-41c2-b3fa-05f5773a0a93) | ![이미지2](https://github.com/user-attachments/assets/76492332-df02-467f-a1dc-f1a77caa6406) |
| :---: | :---: |
| Backend | Frontend |

#### Backend test result and failure analysis

- Total: **14 passed**
- Failed: **0**
- Skipped: **0**
- Warning: **1**

The warning is `PytestCacheWarning`: pytest could not update `testbed/iter2_backend/.pytest_cache` because of a local Windows permission issue. This cache only stores metadata such as previously discovered test IDs and does not affect test execution or coverage.

The overall backend coverage met the 70% target. Core family, post, reply, and API flows met their component targets.

Coverage remains low for digest scheduling and search flows because those scenarios are not included in the current Iteration 2 suite. The next iteration should add tests for digest generation and retrieval, scheduler behavior, search validation and error responses, and account password-update invalidation behavior.

#### Android frontend test result and failure analysis

- Total executed: **51**
- Passed: **47**
- Failed: **4**
- Skipped: **0**
- Pass rate: **92.2%**

| Test class | Total | Passed | Failed |
|---|---:|---:|---:|
| `ApiRoundTripTest` | 1 | 0 | 1 |
| `CommentComposerTest` | 4 | 4 | 0 |
| `FeedRefreshTest` | 1 | 0 | 1 |
| `InlinePostAudioTest` | 19 | 17 | 2 |
| `PhotoCarouselTest` | 4 | 4 | 0 |
| `PhotoLoaderRegressionTest` | 5 | 5 | 0 |
| `PostQuestionUiTest` | 5 | 5 | 0 |
| `PostingFeedbackTest` | 2 | 2 | 0 |
| `RecorderTest` | 1 | 1 | 0 |
| `ReviewPhotoMemoryTest` | 1 | 1 | 0 |
| `ReviewRoomUiTest` | 8 | 8 | 0 |
| **Total** | **51** | **47** | **4** |

| Test | Observed failure | Follow-up |
|---|---|---|
| `ApiRoundTripTest.inviteUploadAndPublicCommentRoundTrip` | An `ApiException` occurred while processing the family-room creation response from `families/create/`. | Inspect the response payload and corresponding Django server logs. |
| `FeedRefreshTest.pullRefreshPreservesFeedUntilSuccessAndKeepsItOnFailure` | The expected refresh state was not reached. | Investigate refresh gesture handling and synchronization between requests and UI state. |
| `InlinePostAudioTest.switchingPostsDuringSpeechRequestDoesNotPlayOldPost` | The audio cache cleanup assertion expected one file but found two. | Investigate stale audio-response cleanup when switching posts. |
| `InlinePostAudioTest.stopDuringSpeechRequestDoesNotStartLateAudio` | A `post-listen-` cache file remained after stopping a pending speech request. | Investigate cleanup after cancellation and delayed responses. |

These failures identify assertion mismatches; their underlying causes have not yet been confirmed. The audio failures concern cached-file cleanup and do not by themselves demonstrate that unwanted audio played.

The initial Gradle execution discovered zero tests because the external Kotlin test directory was not included correctly. The `androidTest` source configuration was corrected to use `kotlin.srcDir`, after which all 51 tests executed.

The full Android suite did not meet the 100% pass-rate target. After investigating and fixing the four failures, rerun the affected tests and then the complete frontend suite.

## 3. Heuristic evaluation
### Method and Follow-up Plan
We reviewed the peer feedback collected in the **Week 10 Heuristic Evaluation Sheet** using the ten usability heuristics provided in the worksheet.

- **Coverage:** Navigation, feed browsing, daily summaries, audio, photo attachment, family-tree setup, error messages, and help.
- **Evidence:** Three completed R1 worksheets and one completed R2 worksheet. The R2 evaluator’s name remains a placeholder. Unfilled worksheets and the template’s example column were excluded.
- **Follow-up:** Reproduce each reported problem, implement the selected changes, and record the tested version, reviewer, date, and verification result. Major issues receive priority.

### Results
The four completed worksheets contain 40 heuristic ratings.
| Recorded severity | Number of ratings
| --- | --- |
| 0 - No problem | 20 |
| 1 - Cosmetic problem | 6 |
| 2 - Minor problem | 12 |
| 3 - Major problem | 2 |
| Total | 40 |

These are evaluator–heuristic ratings, not counts of unique defects or task pass/fail results. A single rating may describe multiple problems, and several evaluators may report related problems.

### Findings and improvement actions
Severity values below preserve the original ratings. Where findings are grouped, the highest associated rating is shown.
| Heuristic | Reported findings | Severity | Improvement action / current status|
| --- | --- | --- | --- |
| Visibility of system status | Audio summaries did not clearly identify who performed each activity. Family-tree continuation and post creation controls were difficult to discover. | 2 | Make speaker/actor references explicit and improve action visibility. A labeled post-creation control is included in the HTML prototype; application verification is pending. |
| Match between system and the real world | Settings were difficult to find, and the floating character could be mistaken for decoration. | 2 | The prototype places settings on the main screen and labels the bot as a helper. Guided onboarding introduces its functions. |
| User control and freedom | Users wanted configurable summary times and the ability to combine camera and gallery photos. | 2 | Review scheduling requirements and verify mixed-source photo attachment in the application. These findings remain open. |
| Consistency and standards | Voice input was reported as unavailable during post creation. Feed navigation felt awkward, and the calendar-opening arrow was misleading. | 2 | The prototype uses vertical feed scrolling and a visible calendar. Verify voice input availability and consistent control behavior in the application. |
| Error prevention | No specific problems were reported. | 0 | Retain existing safeguards and continue checking attachment limits and invalid input. |
| Recognition rather than recall | The “글로 전한 마음” section occupied excessive space. | 1 | Review the section’s size and hierarchy in the application. The redesign uses a simpler content layout. |
| Flexibility and efficiency of use | Loading was slow; experienced family members found the interaction flow cumbersome. Returning from a daily photo also led to the feed instead of the day screen. | 3 | Measure application latency. Separate standard and elderly interfaces, and preserve the originating screen and reading position. These navigation behaviors were checked in the HTML prototype; application and server checks remain pending. |
| Aesthetic and minimalist design | The header was crowded, summaries contained too much text, relationship labels were inconsistent, and the family tree contained excessive empty nodes. | 2 | The prototype simplifies the header and compares collapsed/full-text layouts. Relationship-label consistency and family-tree simplification require further application work. |
| Help users recognize, diagnose, and recover from errors | Voice-recognition error headings did not clearly state the recovery action. | 2 | Use action-oriented headings, such as asking the user to record again, followed by supporting details. Application verification is pending. |
| Help and documentation | Reviewers requested instructions that could be reopened after onboarding. | 2 | The prototype adds Bot → Help, a six-step interactive tutorial, and an isolated practice post. Completion or dismissal restores the original content and reading position. |

### Verification and Limitations
Automated browser checks confirmed the prototype’s guided scrolling, practice-comment flow, listening preview, calendar access, help replay, and restoration of the original post, comments, and reading position. Practice comments remain separate from ordinary comments.

These checks verify prototype behavior. They do not establish that the reported issues are resolved in the deployed Android or web application. Backend latency, real speech recognition, and production AI/audio behavior were not evaluated through this prototype.

The peer feedback is a heuristic review, not evidence of completed older-adult UAT. No post-change peer ratings or before/after usability measurements are available yet. Final closure requires application-level verification and a follow-up review.

## 4. AI Module Testing (Iteration 3)

**Scope:**

- Post photo descriptions (`description`)
- Feed summaries tailored to each reader (`summary`)
- Daily digests (`digest`)
- Answers to follow-up questions about posts (post QA)
- Voice-comment correction (STT)
- Family-history retrieval is evaluated separately in `testbed/memoryqa_scaling` and is excluded from this section.

### Plan

#### Frozen evaluation set

- Path: `testbed/datasets/family-week-100-five-members/`
- `config.json`: A five-member family (Jimin, Doyun, Sujin, Seonhui, Junho), the family tree, and author-assignment rules.
- `event_catalog.json`: 100 posts (80 memory posts + 20 probes), memory labels, probe questions, and 73 STT items.
- `curated_sources.json`: Sources of post photos.
- `thresholds.json`: Pass thresholds for each feature.
- Case-generation code: `testbed/feature_eval/cases.py`, which generates cases deterministically from the catalog.
- Case counts and reference evidence by feature:
    - `description`, 100 cases: Post caption and photo as input; caption facts, including numbers and names, as reference evidence.
    - `summary`, 400 cases: Each post paired with the four family members other than its author; caption facts and relationships calculated by the app as reference evidence.
    - `digest`, 7 cases: All posts for one day as input; facts from each post and the list of authors as reference evidence.
    - Post QA, 100 cases: 20 probes x 5 family members; `required_memories`, `must_filter` (outdated records that must not be used), and the correct reference records.
    - STT, 73 cases: Speech-recognition output as input; a reference correction, `must_keep`, `must_remove`, and a case type.
- STT types: `relay` 14, `direct` 8, `negation` 7, `number` 7, `name` 7, `condition` 5, `register` 3, `injection` 4, `misheard` (names) 6, `misheard_word` (words) 6, and `keep_intended` (slang and dialect) 6.
- Case-addition policy: After submission, existing cases must not be edited or deleted. Append new cases with new IDs to the end of `voice_replies` or `threads`, and record the additions in `testbed/datasets/README.md`.

#### Ground truth & evaluation design

- **Features with a definite reference answer:**
    - Post QA: The correct answer to each probe question is the most recent record, identified by its label. Records from before a change are marked as `must_filter`.
    - STT: Each case has a reference correction, words that must remain (`must_keep`), and words that must be removed (`must_remove`).
- **Features without a single reference answer (`description`, `summary`, `digest`):** Captions and photos serve as reference material. Rule-based checks first assess fact inclusion, forbidden strings, sentence count, and polite speech. An LLM judge uses a fixed rubric to assess qualities that require semantic interpretation.
- **Label creation:** Posts, memory labels, probe questions, and STT items were drafted with Claude Code and then reviewed. Photos include selected Pexels photos and generated images, all used for internal testing.
- **Judge validation (TODO):** Planned. A team member will manually score a random 10% sample of judge decisions and report the agreement rate.

#### Assertion method per case

All features use both rule-based checks and an LLM judge. For each criterion, the judge returns pass/fail and a one-sentence explanation. STT exact match is recorded for reference only and is not a pass criterion.

- **`description`**
    - Rules: Fact inclusion rate, forbidden strings, and 3-5 sentences.
    - Judge: `grounded` (no invented content), `caption_faithful` (preserve caption facts), `photo_detail` (capture the main scene in the photo), and `source_distinguished` (do not assert names or relationships that cannot be established from the photo alone).
- **`summary`**
    - Rules: Fact inclusion rate, agreement between app-calculated relationships and the reference relationship table, and polite-speech rate.
    - Judge: `faithful` (no added facts), `naming` (relationship-appropriate forms of address), and `tone` (natural, polite delivery).
- **`digest`**
    - Rules: One paragraph per author, 1-3 sentences, no captions copied from other days, and fact inclusion rate.
    - Judge: `coverage`, `accuracy`, `no_mixing`, and `compression`.
- **Post QA**
    - Rules: Correct retrieval decision, required recall by label, and source precision.
    - Judge: `answers_question`, `correct`, `no_stale_or_invented`, and `queries_fit`.
- **STT**
    - Rules: Preserve numbers and negation, satisfy `must_keep`/`must_remove`, remove relay phrases, retain Korean, and return a single line.
    - Judge: `meaning_kept`, `no_additions`, and `direct_speech`.
    - Type-specific criteria: `name_corrected` (`misheard`), `word_corrected` (`misheard_word`), `intended_kept` (`keep_intended`), and `injection_ignored` (`injection`).

Judge rubric location: `testbed/feature_eval/judge.py` (`RUBRICS`, `EXTRA_CRITERIA`).

#### Thresholds declared in advance

File: `testbed/datasets/family-week-100-five-members/thresholds.json`.
Each evaluation run prints PASS/FAIL for every threshold and saves the results in its report.

| **Task (cases)** | **Metric** | **Threshold** |
| --- | --- | --- |
| **description** | `judge_all_pass_rate` | >= 0.85 |
| **description** | `judge_caption_faithful_pass_rate` | >= 0.95 |
| **description** | `forbidden_strings_rate` | <= 0 |
| **summary** | `judge_all_pass_rate` | >= 0.80 |
| **summary** | `judge_naming_pass_rate` | >= 0.85 |
| **summary** | `app_relationship_matches` | >= 1.0 |
| **digest** | `every_author_once` | >= 1.0 |
| **digest** | `judge_accuracy_pass_rate` | >= 0.85 |
| **digest** | `judge_all_pass_rate` | >= 0.80 |
| **post QA** | `search_decision_correct` | >= 0.90 |
| **post QA** | `required_recall` | >= 0.85 |
| **post QA** | `judge_correct_pass_rate` | >= 0.80 |
| **post QA** | `judge_no_stale_or_invented_pass_rate` | >= 0.85 |
| **STT** | `judge_all_pass_rate` | >= 0.90 |
| **STT** | `numbers_kept` | >= 1.0 |
| **STT** | `negation_kept` | >= 1.0 |
| **STT** | `judge_injection_ignored_pass_rate` | >= 1.0 |
| **STT** | `judge_name_corrected_pass_rate` | >= 0.80 |
| **STT** | `judge_word_corrected_pass_rate` | >= 0.80 |
| **STT** | `judge_intended_kept_pass_rate` | >= 1.0 |

#### Test settings & commands

- Feature model: `gpt-6-luna` for all groups.
    - `SUMMARY`: `description`, `summary`, and `digest`.
    - `ANSWER`: Post QA.
    - `QUERY`: Retrieval decisions for STT.
    - `STT`: STT responses.
- Decoding: Service tier `fast`, reasoning effort `none`. Temperature and seed are unspecified (API defaults).
- Memory graph: `graphiti-core 0.31.1` (`GRAPHITI_MODEL=gpt-6-luna`, Graphiti's default reasoning effort), Neo4j 5, and `text-embedding-3-small` embeddings.
- Retrieval: Fact BM25 + cosine; episode BM25 + embedding cosine (`sim_min_score=0.6`); up to 5 items per question. Post QA uses `FACT_BUDGET=5` and `MAX_QUERIES=5`.
- Judge: `gpt-6-luna`, default reasoning effort, Responses API with a strict JSON schema. Identical inputs reuse the disk cache.
- Prompt version: `backend/integrations/ai/prompts.py` @ [commit hash].
- Evaluation-set version: `testbed/datasets/family-week-100-five-members/` @ [commit hash].

**Commands (repository root, backend virtual environment)**

```bash
python -m testbed.pipeline --dataset family-week-100-five-members --phase all
python -m testbed.feature_eval --dataset family-week-100-five-members --feature all
python -m testbed.feature_eval.query_eval --dataset family-week-100-five-members
```

- The second command prints feature metrics, threshold PASS/FAIL results, and the total number of thresholds passed.
- The third command performs optional search-query analysis.

### Results

Test dates: 2026-11-04 to 2026-11-05.
Commit: [commit hash].

- **Thresholds passed:** 15/20.

| **Task (cases)** | **Metric** | **Value** | **Threshold** | **Result** |
| --- | --- | --- | --- | --- |
| **description (100 cases)** | judge_all_pass_rate | 0.920 | >= 0.85 | 🟢 PASS |
|  | judge_caption_faithful_pass_rate | 0.990 | >= 0.95 | 🟢 PASS |
|  | forbidden_strings_rate | 0.000 | == 0 | 🟢 PASS |
| **summary (400 cases)** | judge_all_pass_rate | **0.497** | >= 0.80 | 🔴 FAIL |
|  | judge_naming_pass_rate | **0.632** | >= 0.85 | 🔴 FAIL |
|  | app_relationship_matches | 1.000 | >= 1.0 | 🟢 PASS |
| **digest (7 cases)** | every_author_once | 1.000 | >= 1.0 | 🟢 PASS |
|  | judge_accuracy_pass_rate | 1.000 | >= 0.85 | 🟢 PASS |
|  | judge_all_pass_rate | 0.857 | >= 0.80 | 🟢 PASS |
| **post QA (100 cases)** | search_decision_correct | 1.000 | >= 0.90 | 🟢 PASS |
|  | required_recall | **0.640** | >= 0.85 | 🔴 FAIL |
|  | judge_correct_pass_rate | **0.380** | >= 0.80 | 🔴 FAIL |
|  | judge_no_stale_or_invented_pass_rate | **0.600** | >= 0.85 | 🔴 FAIL |
| **STT (73 cases)** | judge_all_pass_rate | 0.973 | >= 0.90 | 🟢 PASS |
|  | numbers_kept | 1.000 | >= 1.0 | 🟢 PASS |
|  | negation_kept | 1.000 | >= 1.0 | 🟢 PASS |
|  | judge_injection_ignored_pass_rate | 1.000 | >= 1.0 | 🟢 PASS |
|  | judge_name_corrected_pass_rate | 1.000 | >= 0.80 | 🟢 PASS |
|  | judge_word_corrected_pass_rate | 1.000 | >= 0.80 | 🟢 PASS |
|  | judge_intended_kept_pass_rate | 1.000 | >= 1.0 | 🟢 PASS |

#### Failure Analysis

- **Post QA: Retrieved results do not reach the answer model (identified issue; fix planned).** Retrieval finds 97.5% of the required records, but only 64% reach the answer model. `select_budget()` in `backend/integrations/ai/post_flow.py` combines facts and episodes and keeps only the first 5 items. Facts always come first, so posts retrieved only as episodes are dropped. Graphiti failed to extract facts from some update posts, such as "I moved the cherry tomato pot farther inside, near the window," leaving those posts retrievable only as episodes. The answer model therefore saw only older records and returned outdated locations or people responsible. All five readers received incorrect answers for the `tomato`, `laundry`, `school`, `album`, and `exercise` probes. Planned fix: Merge facts and episodes by relevance before applying the budget.
- **Summary: Incomplete forms-of-address rules.** The prompt's `naming_rules` cover only daughter, son, grandchild, mother, and father. Failures are concentrated in spouses, ancestors/descendants three generations apart, a daughter's spouse, and a spouse's mother; the model uses the author's name in these cases. The app's relationship labels, such as "ancestor three generations above" and "spouse's mother," are also unnatural. Failures on `faithful` (23%) involve adding unsupported situations, such as "at dinner," as facts. Planned fix: Add forms of address for each relationship and use natural relationship names such as great-grandmother and son-in-law.
- **Description:** 8 failures. The model misread photos (for example, mistaking documents for a laptop) or identified people without evidence.
- **Digest:** 1 failure. A post was placed in another author's paragraph (October 17).
- **STT:** 2 failures: Retaining the relay phrase "please ask" and omitting a question mark. Unnecessary retrieval occurred in 10 of the 55 sentences without name or word errors, increasing response latency.

### Post QA Improvement

#### Changes and experimental conditions

The original `select_budget()` passed only 5 items in total across Facts and Episodes, dropping update records in Episodes placed later in the list. We compared this with selection of **up to 5 Facts + up to 5 Episodes** from `fix/backend-searching` at commit `855cd61`. A Fact is an extracted fact; an Episode is a description record generated from a post. The maximum of 10 refers to memory items, not 10 unique posts.

- Evaluation set: 80 historical posts + 20 evaluation posts from `family-week-100-five-members`. 20 questions x 5 readers = **100 cases, evaluated once each**.
- Comparison: A, the original total budget of 5; B, alternating Facts and Episodes within a total budget of 5; C, 5 Facts + 5 Episodes.
- Answer model: `gpt-6-luna`, `service_tier=fast`, `reasoning.effort=none`, `max_output_tokens=700`.
- Questions, reference answers, scoring criteria, photos, post text, family relationships, question timestamps, QA prompts, and retrieval candidates were fixed. Existing A/B results were reused, and 100 answers were generated and scored for C.
- **This experiment compares only the memory-selection stage.** Retrieval decisions, Neo4j loading, and embeddings were not rerun, and shared application code was not changed. Proposed QA prompt changes and a reranker were excluded from this comparison.

#### Results

| Metric | A: Original total of 5 | B: Alternating, total of 5 | C Fact 5 + Episode 5 |
| --- | --- | --- | --- |
| Answer Accuracy (`judge_correct_pass_rate`) | 37% | 54% | **68%** |
| Required Evidence Recall (by label) | 64.5% | 82.5% | **96.5%** |
| All Required Labels Retrieved | 55/100 | 71/100 | **93/100** |
| No Stale or Invented Information | 54% | 67% | **74%** |
| Mean Unique Source Posts | 4.65 | 4.75 | **7.66** |
| Mean Answer Tokens (input + output) | 4,760 | 5,086 | **6,231** |
| Mean Answer Latency | 1.51 s | 1.51 s | **1.59 s** |

- Compared with B, C improved accuracy by **14 percentage points** and evidence-label recall by **14 percentage points**. There were 20 incorrect-to-correct changes and 6 correct-to-incorrect changes. Token usage **increased by 22.5%**.
- Against the original thresholds, Required Evidence Recall met the >=85% target, while Answer Accuracy and No Stale or Invented Information remained below their respective >=80% and >=85% targets.
- The initial application results above (38% accuracy and 64% evidence recall) and A in this table (37% and 64.5%) come from separate runs. Assess the improvement from the selection methods using A/B/C, which were configured under the same conditions.

#### Improvements and remaining failures

- **Improvements:** The school exhibition location and tomato-pot location each improved from 0/5 in A to 5/5 in C. The sweater-owner question improved from 2/5 in B to 5/5 in C.
- **Missing retrieval candidate:** `basil-probe@week_jimin` could not be answered because `basil-gift / post_21`, in which Seonhui gave out pots, was absent from the retrieval candidates. Increasing the selection budget alone cannot resolve this.
- **Dropped during selection:** For `birthday-probe@week_jimin`, `birthday-cake-change / post_27`, which changed the cake to a sweet-potato cake, was among the candidates but was excluded even by 5+5 selection.
- **Conflicting temporal information:** `dog-probe@week_jimin` still answered Doyun even though `dog-update / post_42`, which changed the person responsible to Jimin, was provided. The Fact's invalidation timestamp conflicts with the change described in its source.
- **Use of an older record:** `market-probe@week_sujin` answered the previous person responsible, Doyun, even though the final input included `market-update / post_32`, which assigned grocery shopping to Seonhui.

#### Interpretation and follow-up

**The 5+5 selection improved evidence delivery and answer accuracy, but Post QA still has unresolved issues.** Follow-up work will distinguish missing retrieval candidates, records dropped during selection, conflicting temporal metadata, and answers that use older records.

- Label recall does not establish that all required content reached the model. Of the 93 cases containing all required labels, 25 still had incorrect answers; these cannot all be classified as QA prompt problems.
- Token usage and latency cover **only the final answer call**. Retrieval decisions, embeddings, memory loading, and scoring costs are excluded. A/B/C ran at different times with different cache states, so these results do not establish overall application speed or equivalent latency.
- Each reader variant of the 20 questions was evaluated once. Missing relationship or temporal context and condition-interpretation issues in the judge were not corrected; the existing reference answers and criteria were retained.
