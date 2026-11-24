# Team12 - Testing documentation
## Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-23 | Initial version |
| Rev 1.1 | 2026-11-06 | Add heuristic evaluation |
| Rev 1.2 | 2026-11-06 | Add AI module testing for Iteration 3 and Post QA improvement results |
| Rev 1.3 | 2026-11-06 | Refresh unit/integration test suites, CI commands, and current versus historical verification evidence |
| Rev 1.4 | 2026-11-06 | Record completed backend/web pytest run, expected live-test skips, and fresh coverage results |
| Rev 1.5 | 2026-11-06 | Add Family History Search comparison across history sizes, evaluation metrics, failure cases, and interpretation limits |
| Rev 1.6 | 2026-11-20 | Add Iteration 4 acceptance testing results and UAT follow-up actions |
| Rev 1.7 | 2026-11-20 | Record Iteration 4 regression coverage, CI changes and verification at `f7d6039`. |
| Rev 1.8 | 2026-11-24 | Record UAT results and update user stories. |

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

GitHub Actions runs backend/web Python tests, web JavaScript tests, Android JVM tests, lint, APK builds and emulator instrumentation through `.github/workflows/ci.yml`. The workflow has no nightly schedule or coverage pass threshold.

### Iteration 2 Execution Record (historical)

| Scope | Owner | Schedule / Result |
|---|---|---|
| MemoryQA dataset, reference answers, and family-memory QA evaluation | Junha | Iteration 2 evaluation completed on October 22, 2026 |
| Backend unit and integration testing | Jangha | October 23, 2026: 14 passed, 0 failed, 0 skipped; overall backend coverage 71% |
| Android instrumentation testing | Jangha | October 23, 2026: 51 executed, 47 passed, 4 failed on a Samsung SM-S931N physical device |
| Context-retrieval and family-memory evaluation dataset | Jangha | Prepared under `testbed/iter3_context_retrieval` for Iteration 3 evaluation |

## 2. Unit Testing & Integration Testing

### Plan

#### Source baseline and frameworks

The current suite is pinned to [`iteration-4-demo` at `f7d6039`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46). The changes below are relative to the `iteration-3-demo` tip `7a8df58`.

| Suite | Current location | Framework and scope |
| --- | --- | --- |
| Backend service, model, and API tests | `backend/developer/test_codes/` | Django test cases collected by root `pytest.ini`. Covers accounts, rooms and trees, posts and comments, digests, questions, search, speech, and notification registration and delivery. |
| AI request and input contracts | `backend/developer/test_ai_prompts/` | Mocked description and digest-input tests. Checks request construction and response handling without scoring live model quality. |
| Web serving and API integration | `web/test_web.py` | Django tests for permitted static assets and a web/API user journey. Included in the root Python suite. |
| Web JavaScript modules | Nine `web/test_*.mjs` files | Node's built-in test runner covers family-tree layout, images, accounts and voice previews, screen modes, assistant state, maintenance, memory evidence and questions. |
| Web browser regressions | `web/developer/test-*-browser.mjs` | Four Playwright scripts cover screen modes, heuristic-evaluation fixes, account setup and post interactions with mocked API responses. |
| Android JVM unit tests | `client/app/src/test/java/kr/talkdock/app/` | JUnit 4.13.2 and the real `org.json` implementation. Covers API availability and recovery messages, family-tree drafts/layout, memory-search results, assistant placement and photo selection. |
| Android device/emulator tests | `client/app/src/androidTest/kotlin/kr/talkdock/app/` | AndroidJUnit4, AndroidX Test Runner 1.6.2, and AndroidX Test JUnit 1.2.1. Covers account screens, trees, feed refresh, post composition/photos, recording, comments/audio, assistant questions, digests, daily questions, family memories, server availability, and the Django API round trip. |

`backend/requirements.txt` specifies Django `>=5.2,<5.3`, pytest `>=9,<10`, pytest-django `>=4.14,<5`, and pytest-cov `>=7,<8`. CI uses Python 3.12 and Node 22. Android uses Gradle 9.6.0, Android Gradle Plugin 9.4.1, and a JDK 21 daemon; Java source/target compatibility is 17.

#### Iteration 4 regression coverage

| Area | Added or updated checks |
| --- | --- |
| Screen modes and guided help | `ScreenModesTest`, `test_ui_modes.mjs` and `test-ui-modes-browser.mjs` cover per-account mode, vertical feeds, caption expansion, calendar and assistant navigation, and guide replay. Existing account, feed, assistant, Digest, daily-question and memory fixtures now exercise the new navigation. |
| Android push | `test_notifications.py` covers authenticated registration, delivery recipients, transaction rollback, binding and membership changes, retries, and 20:00 KST reminder deduplication and cancellation after answering. `PushNotificationTest` and the updated `DailyQuestionTest` check notification display, duplicate/stale event guards and exact-question navigation. |
| Family tree and labels | Django tests cover a ten-child cap for both parents, atomic rollback and viewer-relative labels across APIs. Android JVM and UI tests plus web module and browser tests cover contextual additions, stable layout, routed connectors and visible continuation controls. |
| Composer and speech | `PostComposerTest` and `PhotoSelectionTest` check additive camera/gallery selection within the photo quota. `PostVoiceInputTest`, `test_voice_replies.py` and `test-he-browser.mjs` cover reviewed transcription insertion, room authorization, recoverable failures and stale response handling. The image migration test now derives its historical model registry from the migrations actually applied. |
| Account setup | `test_uat_account_feedback.py`, `UatAccountFeedbackTest`, `test_uat_account.mjs` and `test-uat-account-browser.mjs` cover field-specific password errors, invitation entry and voice-preview cache/cancellation. |
| Post interactions | `UatPostInteractionsTest`, updated Android regressions and `test-uat-post-browser.mjs` cover cached feed restoration on Android, keyboard-safe comments and retained drafts, cancel/stop audio, and explicit recording and rerecording. `ErrorRecoveryTest` covers actionable failure and retry controls. |

#### Isolation, assertions, and exclusions

- Backend tests assert service results, database constraints, HTTP status/payload contracts, authentication and room isolation, upload cleanup, migration compatibility, cache/retry behavior, and worker lifecycle/concurrency. Offline tests mock OpenAI, Graphiti, STT, TTS and FCM boundaries. Set `MOCK_AI_TESTS=1`, `LIVE_GRAPHITI_TESTS=0`, and empty speech/AI provider API keys.
- Django tests use a test database, temporary media, and generated or bundled fixtures. `conftest.py` clears `DJANGO_DB_PATH` and `DJANGO_MEDIA_ROOT` before root pytest setup so a manually seeded testbed database is not selected.
- Most Android UI tests use a mock HTTP server and generated/bundled media. `ApiRoundTripTest` needs a running Django server and leaves test accounts, a room, and a post in that server's database; use an isolated test database/media directory. `MemoryDemoLiveTest` is an explicitly enabled demo test and is skipped in the normal CI suite. The posting-animation test also skips when system animators are disabled.
- `PhoneNotificationPreviewTest` requires `phonePreview=true` on a selected device. `PushNotificationTest` can save examples with `pushScreenshots=true`. These previews exercise Android notification display. Live FCM delivery requires a configured Firebase project and device.
- `.coveragerc` enables branch coverage for `backend/apps` and `backend/integrations` and excludes migrations. Web Python tests execute in the same suite, but `web` and `backend/configs` are outside that coverage denominator. Test databases, generated media, caches, and test/coverage reports are excluded from Git.
- `testbed/tests/` tests the evaluation harness separately with `python -m pytest testbed`; its configuration disables pytest-django. Live AI quality and family-memory retrieval are evaluated separately in Section 4 and the MemoryQA testbed.

#### Coverage goals

The existing project targets remain planning goals. The current workflow collects backend coverage but does not specify `--cov-fail-under` or enforce the component targets below.

| Component | Target | Assessment |
| --- | --- | --- |
| Backend application code (`backend/apps`) | >=70% | Check application packages and report integration-package coverage alongside them. |
| Family/Post core services and core API views | >=80% | Check the relevant files in the coverage report. |
| Android code coverage | >=60% | Use the debug unit and device coverage tasks below to assess this target. The Iteration 4 record contains test and build status. |
| Required offline and Android regression tests | 100% pass | Record optional live-test skips separately; source counts and partial runs do not establish a full-suite pass. |

#### Continuous integration

[`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/.github/workflows/ci.yml) runs on pull requests, pushes to `main` and `iteration-*-demo`, and manual dispatch.

| Job | Checks | Evidence produced |
| --- | --- | --- |
| Backend and web integration | Missing-migration check and offline root pytest with coverage and JUnit XML. | `backend-coverage` and `backend-test-results` artifacts. |
| Web modules | Eight Node files, including the new account tests. The full local Node command also includes `test_ui_modes.mjs`. | Test output in the job log. |
| Android lint, unit tests and APK builds | `:app:testDebugUnitTest`, `:app:lintDebug`, `:app:assembleDebugAndroidTest` and `:app:assembleApks`. | `android-distribution-apks` on success. Unit-test and lint reports on failure. |
| Android instrumented tests | Isolated Django server and `:app:connectedDebugAndroidTest` on an API 34 Google APIs x86_64 emulator with animations and the software keyboard enabled. | Android HTML/XML reports and `runserver.log`, uploaded even on failure. |

The four Playwright scripts run separately from this workflow.

The workflow has no scheduled trigger. Coverage targets are checked separately from test pass/fail results.

#### Reproducible commands

Install `backend/requirements.txt` and run the following commands from the repository root.

**Backend and web Python tests (PowerShell)**

```powershell
$env:MOCK_AI_TESTS = "1"
$env:LIVE_GRAPHITI_TESTS = "0"
$env:OPENAI_API_KEY = ""
$env:ELEVENLABS_API_KEY = ""
python backend/manage.py makemigrations --check --dry-run
python -m pytest --cov --cov-report=term-missing --cov-report=xml:coverage.xml --cov-report=html:htmlcov --junitxml=backend-test-results.xml
```

The root configuration selects `backend/developer/test_codes`, `backend/developer/test_ai_prompts`, and `web/test_web.py`. The equivalent Django-runner entry point for these test modules is:

```powershell
python backend/manage.py test developer.test_codes developer.test_ai_prompts web
```

The Django command does not generate the pytest coverage report. Live Graphiti, summary-matrix, TTS, and voice-reply checks require their explicit flags/credentials and are excluded from the offline pass total.

**Web JavaScript tests**

```powershell
$webTests = Get-ChildItem web/test_*.mjs | ForEach-Object FullName
node --test $webTests
```

**Web browser regressions (Playwright and Chromium installed)**

```powershell
node web/developer/test-ui-modes-browser.mjs
node web/developer/test-he-browser.mjs
node web/developer/test-uat-account-browser.mjs
node web/developer/test-uat-post-browser.mjs
```

**Android JVM tests, lint and test-APK build (from `client/`, JDK 21 and Android SDK installed)**

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:lintDebug :app:assembleDebugAndroidTest --console=plain
```

**Android device/emulator tests (from `client/`)**

Start a dedicated Django test server on port 8000 first, using a separate `DJANGO_DB_PATH` and `DJANGO_MEDIA_ROOT`, and an empty `PUBLIC_ORIGIN` so photo URLs resolve to the test server. The CI emulator job provides the complete server-startup setup, including placeholder credentials needed to initialize the search pool; the API round-trip test does not perform a live memory search.

```powershell
adb reverse tcp:8000 tcp:8000
adb shell settings put secure show_ime_with_hard_keyboard 1
adb shell settings put global window_animation_scale 1
adb shell settings put global transition_animation_scale 1
adb shell settings put global animator_duration_scale 1
.\gradlew.bat :app:connectedDebugAndroidTest "-PtalkDockApiUrl=http://127.0.0.1:8000/api/" --console=plain
```

The CI emulator uses the default `http://10.0.2.2:8000/api/` instead. Coverage tasks documented in the Android build configuration are `:app:createDebugUnitTestCoverageReport` and `:app:createDebugAndroidTestCoverageReport`.

Report locations:

- Backend: `coverage.xml`, `htmlcov/index.html` and `backend-test-results.xml`.
- Android JVM: `client/app/build/reports/tests/testDebugUnitTest/index.html` and `client/app/build/test-results/testDebugUnitTest/`.
- Android device/emulator: `client/app/build/reports/androidTests/connected/debug/index.html` and `client/app/build/outputs/androidTest-results/connected/`.

### Results

#### Iteration 4 verification

Root pytest collected 263 cases. The local missing-migration check reported **No changes detected**.

| Scope | Observed result | Evidence |
| --- | --- | --- |
| Changed backend test modules | **53 passed, 0 failed, 1 skipped** across seven modules. The skip requires live voice-reply credentials. | Local offline run at `f7d6039` on 2026-11-20 with Python 3.12.14 and Django 5.2.18. |
| Web JavaScript modules | **63 passed, 0 failed, 0 skipped** across nine files. The eight CI-listed files contributed 58 cases. | Local run at `f7d6039` on 2026-11-20 with Node 24.22.3. |
| Backend, web modules and Android CI | **All four jobs succeeded**, including the API 34 emulator job. | The PR run tested `130de06`, whose Git tree matches `f7d6039`. [GitHub Actions run 44115384606](https://github.com/snuhcs-course/swpp-2026-project-team-12/actions/runs/44115384606) |
| Screen-mode browser scenarios | **27 checks passed** in the assistant appearance follow-up. | Earlier Iteration 4 development run. [Screen mode verification notes](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/developer/frontend-screen-modes.md#assistant-appearance-follow-up) |

The CI status covers its configured jobs. Live FCM delivery, physical-device checks, and the human UAT retests remain separate.

#### Iteration 3 inventory and verification (historical, 2026-11-06)

The suites at `ed296d4` contain **232 Python test methods** (217 backend, 11 AI-input tests, 4 web tests), **39 Android JVM tests**, and **115 Android instrumentation tests**, including optional tests. Execution results are reported separately below. The seven Node module files contain 54 tests.

| Scope | Evidence date | Observed result | Scope and limitation |
| --- | --- | --- | --- |
| Web JavaScript modules | 2026-11-06 | **54 passed, 0 failed, 0 skipped** | All seven files executed with Node 24.22.1. CI is configured for Node 22. |
| Backend and web Python suite | 2026-11-06 | **228 passed, 0 failed, 4 skipped** | Root pytest at `ed296d4`; 232 collected test methods, 85.55 seconds. The four skips are optional live-service checks. |
| Android JVM tests | 2026-10-31 | **33 passed, 0 failed, 0 skipped** | Recorded run covers five classes. The six `MemorySearchResultTest` cases are outside this result; validation of all 39 tests at `ed296d4` remains pending. |
| Android instrumentation | 2026-11-02 | **13 passed, 0 failed, 0 skipped** | Recorded run covers `DailyQuestionTest` only. Validation of all 115 tests at `ed296d4` remains pending. |
| Backend coverage | 2026-11-06 | **94.52% line coverage; 88.83% branch coverage** | Fresh report from the completed pytest run: 1,830/1,936 lines and 485/546 branches across application/integration packages. The combined line/branch coverage score is 93.27%. |

#### Iteration 3 backend execution and coverage details

**Test configuration:** Python **3.11.17**, Django **5.2.17**, pytest **9.2.0**, pytest-django **4.14.0**, pytest-cov **7.1.0**, and coverage.py **7.17.2**. The missing-migration check (`makemigrations --check --dry-run`) passed with **No changes detected**.

Test totals refer to pytest's 232 collected test methods. External AI, graph, and speech providers were mocked using the settings in the execution commands above.

The four expected skips were:

- `PostAPITests.test_live_family_member_post_summaries`: Requires the opt-in live summary matrix and an OpenAI API key.
- `LiveHistoryTests.test_live_seeded_family_history`: Requires `LIVE_GRAPHITI_TESTS=1` and a live graph database.
- `SpeechAPITests.test_grandma_post_summaries_are_spoken_live`: Requires ElevenLabs credentials and a configured voice.
- `VoiceReplyAPITests.test_sample_replies_use_text_for_game_and_live_stt_for_paper`: Requires OpenAI and ElevenLabs credentials.

One Graphiti/Pydantic deprecation warning was reported; there were no test failures or errors. These results validate the offline application contracts; live model/speech quality remains covered by the separate evaluations.

The following component results use line coverage for the existing targets; branch coverage is reported separately.

| Component | Line coverage | Branch coverage | Line target | Result |
| --- | --- | --- | --- | --- |
| All application packages (`backend/apps`) | 95.51% | 90.45% | >=70% | PASS |
| Family services (`families/services.py`) | 97.92% | 80.00% | >=80% | PASS |
| Post services (`posts/services.py`) | 95.83% | 94.44% | >=80% | PASS |
| Account API views | 100.00% | 100.00% | >=80% | PASS |
| Family API views | 100.00% | 100.00% | >=80% | PASS |
| Post API views | 98.68% | 95.00% | >=80% | PASS |
| Reply API views | 100.00% | 100.00% | >=80% | PASS |

The overall report includes both `backend/apps` and `backend/integrations`, with migrations excluded. Line coverage, branch coverage, and their combined score use different denominators. In particular, the terminal report's rounded **93%** is the combined score, not the line-coverage percentage.

#### Iteration 3 coverage observations

- **Android posting feedback:** Commit `da8f0ac` updated the regression to poll and capture animation frames on the main thread. The Iteration 3 record above covers only the listed targeted runs. Iteration 4 CI enables animations for the emulator suite.
- **Coverage gaps:** The Iteration 3 application and listed core service/API line targets passed. Lower-coverage files in that run included `backend/integrations/ai_workers/graphiti_client.py` (60.87% lines) and `backend/apps/searching/services.py` (66.67% lines).

#### Iteration 2 baseline (historical)

The **2026-10-23** run at `f487eec7281304887f4919c304ea31048e47f959` on branch `testbed/unit-integration-testing` remains a historical baseline:

| Scope | Recorded result |
| --- | --- |
| Backend | 14 passed, 0 failed, 0 skipped; 71% application coverage. Core family/post/API component targets were met in that report. |
| Android on Samsung SM-S931N | 51 executed: 47 passed and 4 failed (92.2%). Failures concerned API round-trip family creation, feed refresh, and cached-audio cleanup when switching/stopping posts. Their current status requires a full rerun. |

| ![Backend Iteration 2 report](https://github.com/user-attachments/assets/09707dc7-6191-41c2-b3fa-05f5773a0a93) | ![Android Iteration 2 report](https://github.com/user-attachments/assets/76492332-df02-467f-a1dc-f1a77caa6406) |
| :---: | :---: |
| Backend (2026-10-23) | Android (2026-10-23) |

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
The table preserves the original ratings and follow-up plan. Where findings are grouped, the highest associated rating is shown. See Verification and Limitations for the Iteration 4 regressions.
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
Prototype checks confirmed guided scrolling, practice comments, listening, calendar access, help replay and restoration of the original reading position. Iteration 4 adds application regressions for screen modes, mixed camera/gallery attachments, reviewed voice captions, family-tree controls and error recovery. Section 2 records the automated coverage and execution evidence.

The peer feedback is a heuristic review, not evidence of completed older-adult UAT. No post-change peer ratings or before/after usability measurements are available yet. Final closure requires application-level verification and a follow-up review.

## 4. AI Module Testing (Iteration 3)

**Scope:**

- Post photo descriptions (`description`)
- Feed summaries tailored to each reader (`summary`)
- Daily digests (`digest`)
- Answers to follow-up questions about posts (post QA)
- Voice-comment correction (STT)
- Family-history retrieval is evaluated separately in `testbed/memoryqa_scaling`; results are reported in [Section 5](#5-family-history-search).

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

## 5. Family History Search

### Experiment Setup

- Application version: `iteration-3-demo` at `ed296d4`. The evaluation covered the family-history path from **question to retrieval to answer and supporting source posts**.
- Dataset: A **synthetic four-member family** based on MemoryQA photos, with **100/200/300 historical records** and **40/80/120 photos**. Existing photo descriptions and graphs were reused; the current evaluation posts and photos were excluded from the input.
- Questions: 8 single-fact, 8 updates/corrections, 6 entity-disambiguation, 4 multi-record reasoning, and 4 unanswerable questions, for **30 questions** in total. The same questions, reference answers, and evidence were used at all three history sizes. Records later than the question timestamp were excluded.
- Comparison: **Full History** received all historical descriptions; **Graphiti** received memories retrieved by the application. Both methods used the same family-history prompt and source-output format.
- Model: **Luna Fast**, reasoning effort `none`, with a maximum of **1,200 output tokens**. A preliminary 20-case run was separate. The main experiment comprised **30 questions x 3 history sizes x 2 methods x 3 repetitions = 540 cases**, all completed and scored. Shared application code and graphs were unchanged.

### Comparison Results

| History Size | Method | Answer Accuracy | Evidence Recall | Citation Sufficiency | Tokens / Question | Mean Latency |
| --- | --- | --- | --- | --- | --- | --- |
| 100 | Full History | 97.8% (88/90) | 100.0% | 89.7% | 16,622 | 1.50 s |
| 100 | Graphiti | 98.9% (89/90) | 100.0% | 100.0% | 2,733 | 1.59 s |
| 200 | Full History | 100.0% (90/90) | 100.0% | 98.7% | 32,125 | 1.62 s |
| 200 | Graphiti | 93.3% (84/90) | 92.3% | 88.5% | 2,763 | 1.59 s |
| 300 | Full History | 97.8% (88/90) | 100.0% | 96.2% | 47,585 | 1.89 s |
| 300 | Graphiti | 91.1% (82/90) | 94.2% | 92.3% | 2,826 | 1.72 s |

Evidence Recall measures whether the retrieved post IDs include a sufficient combination of supporting evidence. Citation Sufficiency measures **whether the final displayed posts alone support the correct answer**. Both metrics were calculated for the 26 answerable questions.

| History Size | Tokens: Graphiti / Full | Latency: Graphiti / Full | Accuracy Difference |
| --- | --- | --- | --- |
| 100 | 0.164x | 1.054x | +1.1 percentage points |
| 200 | 0.086x | 0.977x | -6.7 percentage points |
| 300 | 0.059x | 0.912x | -6.7 percentage points |

**Graphiti reduced input-plus-output token usage by 83.6-94.1%, while answer accuracy was 6.7 percentage points lower at both 200 and 300 records.** Mean latency was similar between methods. Full History had a slightly lower median latency at every size, so the results do not establish a consistent speed advantage for Graphiti.

### Main Failure Cases

- **Retrieval omission - HQ09/HQ26:** The answer to "Which tool did Doyun pay for?" is an inverter. The payment record and Fact for `M04-4` existed in all three graphs, but at 200 and 300 records, retrieval returned other tool posts or an older shopping-cart post, leaving the question unanswered. These two questions accounted for **12 failures**, caused by retrieval rather than missing storage.
- **Excessive uncertainty - HQ23:** For "Who was assigned to feed Momo breakfast, and at what time?", the model received both Jimin's assignment record and the 8 a.m. record but said it could not confirm whether the same time applied after the person responsible changed. This occurred with both methods.
- **Incorrect citation - Full History, HQ17:** The answer correctly stated that Cheolsu bought a pressure washer, but cited `B033` ("Finished organizing the bag") instead of the supporting record `M04-5`. Answer accuracy and citation accuracy therefore require separate evaluation.
- **Citations for unanswerable questions - HQ30:** The answer stated that the order number could not be confirmed but still attached a payment post. Both methods achieved **100% answer accuracy** on unanswerable questions, while **75%** of those responses returned an empty source list.

### Interpretation Notes

- Token counts cover input plus output for online generation, including cached input. Embedding, ingestion, and scoring costs are excluded. Latency includes context assembly, retrieval, and answer generation, but excludes HTTP, worker queueing, UI, and TTS.
- The same Luna Fast judge was used for scoring; independent human review has not yet been performed. **Interpretation of Memory Update Error is deferred because false negatives were found in automated judgments.** Answers that deferred the applicability of time information remain borderline cases; the raw scores were not adjusted.
- The evaluation uses one synthetic family and does not report scores on the original MemoryQA benchmark. The graphs for the three history sizes were constructed independently, so the comparison also includes variation in Fact extraction.

## 6. Acceptance Testing

### Plan

UAT covered six user stories and 81 (updated to 71 in UAT-2) test steps. Three testers recorded each step as **Accepted**, **Rejected**, or **Not Tested**, with comments on usability and failures. User stories, acceptance criteria, procedures, and tester/date records are documented in the [UAT worksheet](https://docs.google.com/spreadsheets/d/1SlSloTqU0w13SzuzLH4O_bRzMFwz0yGLuNq7IoscpOM/edit).

**Persona.** Sunhee, a 74-year-old senior living alone. She wants to follow her family's daily lives and reply by voice instead of typing, without struggling with small text or calling at a bad time.

#### US1. Create account & join family room
> As a grandmother whose son helped her set up the app, I want to sign in with my own account and join our family room as "grandmother" in the family tree, so that I always come back to the same family as myself without having to set anything up again.

- **Acceptance criteria**
  - A valid sign-up opens family setup.
  - A numbers-only password is rejected with an explanation.
  - The correct invite code and room password open the family tree. A wrong one shows an error and no family data.
  - The user's place in the tree and the membership are saved together.
  - A wrong login or an expired session shows a message and no room content.
  - Switching rooms clears the previous room's post and assistant context.
- **Procedure:**
  1. Register.
  2. Join with a wrong room password, then the correct one.
  3. Claim a place in the tree.
  4. Switch rooms.
  5. Log in with a wrong password.

#### US2. Publish an update
> As a grandmother, who finds typing slow, I want to share a photo of my garden with or without a few words, so that my family can see my day even when I don't have much to write.

- **Acceptance criteria**
  - Text-only posts and posts with up to 5 photos (gallery or camera) are published. Photos keep the order they were picked in.
  - Dictated text is shown for review before it is added.
  - An empty post and a 6th photo are rejected.
  - A network failure keeps the text and photos in the composer.
  - Leaving with '그만하기' discards the draft.
- **Procedure:**
  1. Post text only.
  2. Post with 3 gallery photos.
  3. Add a camera photo.
  4. Dictate text.
  5. Try an empty post, a 6th photo, and offline publishing.

#### US3. Browse, understand and learn to use family posts
> As a grandmother, who has trouble reading small text, doesn't know young people's slang and is new to the app, I want to be shown out loud how to use the app, and to listen to an explanation of each family post and privately ask what it means, so that I can understand my granddaughter's news on my own without giving discomfort to the family.

- **Acceptance criteria**
  - The feed shows the newest posts first. The detail view shows the full text, comments, and photos in order.
  - The AI summary matches the post and can be played and stopped as speech.
  - A private question, such as what '럭키비키' means, gets an answer in the post's context and creates no comment.
  - The first-run tutorial narrates each step in order, and '도움말' replays it.
  - Closing the tutorial keeps a half-written comment.
  - If no summary is available, the family's caption is read aloud instead of showing an error.
- **Procedure:**
  1. Open the feed and a 3-photo post.
  2. Listen to the summaries of posts #97 and #96.
  3. Ask about the slang in #100.
  4. On the elderly screen, follow the tutorial and replay it with '도움말'.
  5. Listen to a post that has no summary.

#### US4. Converse with family
> As a grandmother, who prefers speaking to typing, I want to reply to posts and answer the daily question by voice, and check the text before it is shared, so that I can join family conversations in my own words without sending something by mistake.

- **Acceptance criteria**
  - A typed or spoken comment is published once, under the right post, and other members can see it.
  - A spoken reply becomes a draft that keeps the meaning (conditions, negations). Nothing is sent before '가족에게 보내기'.
  - The daily question can be answered with a choice and a typed or spoken reason. Editing it creates no duplicate.
  - These cases publish nothing:
    - mic permission denied
    - silence
    - '다시 말하기'
    - more than 60 s of speech
    - an empty '기타' answer
  - A double tap on send publishes only one comment.
- **Procedure:**
  1. Type a comment on #95.
  2. Reply by voice on #92, review the draft, and send.
  3. Answer the daily question, then edit the answer.
  4. Repeat the negative cases.
  5. On the elderly screen, reply inside the feed card.

#### US5. Daily Digest
> As grandmother, who can't keep up with every post during the day, I want to listen to one summary of the family's news each preset time, so that I know what everyone did today without scrolling through every post.

- **Acceptance criteria**
  - The room owner can change the digest time.
  - A past day's story covers that day's posts, with one paragraph per author and relationship labels from the viewer's point of view.
  - Touching a photo opens its source post.
  - Before the cutoff time, today shows a not-ready state.
- **Procedure:**
  1. Change the digest time.
  2. Open 2026-10-12 in the '하루' tab and touch a photo.
  3. Compare the labels as two different users.
  4. Open today's story before 21:00.

#### US6. Family memory search
> As a grandmother, who sometimes forgets when things happened, I want to ask about past family events in my own words and see the original posts behind the answer, so that I can recall our memories and trust that the answer isn't made up.

- **Acceptance criteria**
  - The answer is grounded in family posts. Its source cards open the original posts.
  - A question with no matching records gets a "no records" answer, distinct from a service error. A service error offers a retry.
  - Posts from other rooms and daily-question answers are never cited.
  - A spoken question is searched the same way as a typed one.
- **Procedure:**
  1. Ask who owns the small camera and open a source card.
  2. Ask about a trip that never happened.
  3. Switch rooms and check that the previous result is gone.
  4. On the elderly screen, ask by voice.

### Results - Cycle 1
| Tester | Device | Test date |
|---|---|---|
| Tester 1 | Galaxy S25 | 2026-11-16 |
| Tester 2 | Galaxy Tab / Galaxy S22 | 2026-11-16 |
| Tester 3 | Galaxy Fold 8 | 2026-11-16 |

Counts are Accepted / Rejected / Not Tested, summed over the three testers.

| User story | Steps | Accepted | Rejected | Not Tested | Result |
|---|---|---|---|---|---|
| US1. Create account & join family room | 14 | 40 | 0 | 2 | **Pass** |
| US2. Publish an update | 10 | 17 | 3 | 10 | **Fail** |
| US3. Browse, understand and learn to use family posts | 21 | 31 | 0 | 32 | **Pass** (partially tested) |
| US4. Converse with family | 18 | 20 | 1 | 33 | **Fail** |
| US5. Daily Digest | 9 | 10 | 1 | 16 | **Fail** |
| US6. Family memory search | 9 | 9 | 0 | 18 | **Pass** (partially tested) |
| **Total** | **81** | **127** | **5** | **111** | |

A story passes only if no tester rejected any of its steps.

#### Deviations from the acceptance criteria

**US1. Create account & join family room — Pass**
- All tested steps met the criteria.
- Usability notes:
  - The password error icon is too small, so a rejected sign-up looks like no response (Testers 2 and 3).
  - Adding or cancelling a place in the family tree is unclear (Testers 2 and 3).
  - The tree drawing overlaps its buttons (Tester 1).
  - Invite codes are generated in upper case but accepted in lower case (Tester 1).
  - The voice preview is sometimes slow (Testers 1 and 3).

**US2. Publish an update — Fail**
- Tester 1 rejected the 3-photo upload and the two camera-photo steps (Severe): publishing worked only intermittently. Testers 2 and 3 accepted the same steps.
- Two negative steps were left untested because the procedure was unclear (offline publishing and the 6th-photo limit) or judged unnecessary (the empty-post check).
- Usability notes: photo loading and the feed reload after publishing are slow.

**US3. Browse, understand and learn to use family posts — Pass (partially tested)**
- Every tested step was accepted.
- The first-run tutorial steps could not be run in order: the account had already seen the tutorial, and it could not be reset during the session.
- Usability notes:
  - The tutorial close button and '듣기 중지' are hard to find (Tester 2).
  - The comment box overlaps earlier comments (Tester 2, satisfaction 2/5).
  - One step named the wrong button ('질문 보내기' instead of '이 소식 물어보기').

**US4. Converse with family — Fail**
- Tester 2 rejected the '다시 말하기' step: the button did not exist on the review screen.
- Tester 2 also reported that recognized speech could not be corrected before sending (accepted, satisfaction 2/5).
- Testers 1 and 3 covered only part of the steps.

**US5. Daily Digest — Fail**
- Tester 2 rejected changing the digest time: the '하루 요약 시간' setting could not be found.
- Time-dependent steps (a digest generated at the preset time) could not run within the UAT session; Tester 1 asked for them to be made testable within the session.
- Tester 3 did not reach this story.

**US6. Family memory search — Pass (partially tested)**
- All tested steps were accepted (Tester 2: 8 of 9; Tester 1: 1).
- Tester 3 did not reach this story.

**Overall tester comments**
- The structure and UI are good overall (Tester 2). Most features worked as described in the scenarios (Tester 3).
- Button order should be more intuitive for elderly users (Tester 2).
- The layout breaks on some devices, so test on more screen sizes (Tester 2).
- Test data should be prepared in advance so the session runs faster (Tester 2).
- Users need more freedom to go back or undo (Tester 3).

### Findings and Changes

| Finding | Change | Evidence / status |
| --- | --- | --- |
| Voice previews were slow; invitation-code and password feedback were unclear. | Cached voice samples, cancelled stale playback, normalized invitation codes to upper case, and added specific inline password errors. | [#72](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/72), merged |
| Family-tree controls overlapped or were difficult to use. | Kept continuation controls visible, introduced contextual family additions, and preserved the viewport. | [#71](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/71), merged |
| Feed restoration was slow and comment inputs were obscured. | Restored the cached feed position, kept inputs above the keyboard, and preserved failed-send drafts. | [#73](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/73), merged |
| Audio stopping and rerecording were unclear. | Added visible cancel/stop controls and an explicit recording start. | [#73](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/73), merged |
| Button order was not intuitive for elderly users; users lacked ways to go back or recover unfinished work. | Simplified the elderly screen (no assistant bot; listen, reply and ask on each card), kept post/comment drafts on the device, and returned to the day story after opening a post. | [#75](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/75), [#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76), merged |
| Tutorial controls were difficult to find or test. | Added a header **도움말** that replays the current tab's guide; the next cue appears only after narration ends; cycle 2 runs the tutorial from a fresh state. | [#75](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/75), [#78](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/78); retesting is required |
| Photo uploads failed intermittently. | Moved posting to the background with upload progress and restored rejected drafts; the root cause still needs reproduction on the reported device and network. | [#74](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/74), merged; under examination |
| Digest settings and scheduled execution could not be fully tested. | Run the time setting as the room owner; ship a test-day script and data so a digest is ready during the session; drop steps that need the 21:00 cutoff. | Retesting is required |

### Results — Cycle 2

| Tester | Device | Test date |
|---|---|---|
| Tester 1 | Galaxy S22 | 2026-11-23 |
| Tester 2 | Galaxy S22 | — (overall comment only; no steps recorded) |

Counts are Accepted / Rejected / Not Tested for the 71 cycle 2 steps, from Tester 1.

| User story | Steps | Accepted | Rejected | Not Tested | Result |
|---|---|---|---|---|---|
| US1. Create account & join family room | 10 | 1 | 0 | 9 | **Pass** (partially tested) |
| US2. Publish an update | 10 | 10 | 0 | 0 | **Pass** |
| US3. Browse, understand and learn to use family posts | 17 | 8 | 0 | 9 | **Pass** (partially tested) |
| US4. Converse with family | 18 | 9 | 0 | 9 | **Pass** (partially tested) |
| US5. Daily Digest | 5 | 4 | 0 | 1 | **Pass** |
| US6. Family memory search | 11 | 4 | 0 | 7 | **Pass** (partially tested) |
| **Total** | **71** | **36** | **0** | **35** | |

No step was rejected in cycle 2.

All cycle 1 failures passed on retest:
- **US2:** photo upload, 3 photos and camera, all accepted.
- **US4:** the '다시 말하기' / voice reply review step was accepted.
- **US5:** the digest time setting and the day story were accepted.

Coverage gaps:
- The 14 steps for the elderly screen (US3 tutorial and listening, US4 in-card reply, US6 voice and example questions) were not run in this session.
- Most US1 account steps were skipped because the accounts from cycle 1 already existed.

#### Deviations and comments (all on accepted steps)

| Story | Comment | Follow-up |
|---|---|---|
| US2 | Leaving the composer should offer to save a draft, not only discard it. | Drafts are kept on the device; the leave dialog offers **임시 저장** ([#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76)). |
| US3 | Leaving or closing a question sheet loses the question and answer (satisfaction 3/5). | Earlier questions to Todak are saved per post on the device and shown behind one toggle ([#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76)). |
| US4 | The recognized speech and the prepared comment should be more clearly distinguished. | Open. |
| US5 | Back from a photo's post returns to the calendar instead of the day story (4/5). | Back now returns to the day story ([#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76)). |
| US6 | Past memory questions should be kept; voice questions would help. | Past searches are saved on the device behind a toggle ([#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76)). Voice questions exist on the elderly screen (**말로 물어보기**, [#75](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/75)) but were not tested. |
