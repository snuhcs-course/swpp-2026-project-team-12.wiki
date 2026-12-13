# Team12 - Testing documentation

<a name="document-revision-history"></a>

<details>
<summary><b>Document Revision History</b></summary>

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| 1.0 | 2026-12-12 | Jeongahhh | Created the release assessment with beta usage, reliability, AI quality, feedback, verification and the release recommendation. |
| 1.1 | 2026-12-13 | Jeongahhh | Clarified beta feedback, remaining risks and follow-up checks for story dates, latency and reporting. |
| 1.2 | 2026-12-13 | DaehyeopKim | Updated feedback references to point to `docs/beta_result.txt`. |
| 2.3 | 2026-12-13 | Jangha-Lee | Reorganized the report around [Testing Documentation](Testing-Documentation#document-revision-history) through version 2.2. Revised the beta plan for build v0.1.3, recorded the change in recruitment and added beta results. |
| 2.4 | 2026-12-13 | DaehyeopKim | Made the main sections collapsible and separated the report history from the testing history. |

</details>

<a name="1-test-responsibility--schedule"></a>

<details>
<summary><b>1. Test Responsibility &amp; Schedule</b></summary>

### Test Responsibility

| Component / Architectural Layer | Test Owner | Responsibility |
|---|---|---|
| MemoryQA dataset, reference answers, and family-memory QA evaluation | Junha | Creates and maintains the frozen evaluation dataset, reference answers, evaluation metrics, and failure analysis. |
| Django backend service and model layer | Jangha | Maintains unit tests for validation, relationship rules, model constraints, media processing, serialization, and provider-boundary behavior. |
| Django backend API layer | Jangha | Maintains integration tests for authentication, family permissions, posts, comments, voice replies, media access, and API error contracts. |
| Android frontend instrumentation layer | Daehyeop | Maintains Android device/emulator tests for feed refresh, recording, image UI, posting feedback, inline audio, comments, questions, and Android-to-Django API integration. |
| Android client logic (JVM unit tests) | Jangha | Maintains JVM tests for API failure messages, upload progress, telemetry fields, reply prompts, family-tree drafts/layout, memory-search results, assistant placement and photo selection. |
| Telemetry and bug reports (server and app) | Daehyeop | Maintains tests for allow-listed telemetry fields, server log rotation and archiving, the telemetry dashboard, the nginx proxy/maintenance setup and in-app bug reports. |
| AI feature evaluation kit (`testbed/feature_eval`) | Jangha | Maintains the frozen feature evaluation set, thresholds, judge rubrics and the Section 4 re-runs. |

### Policy for New Code

- The author of a feature is responsible for writing or updating tests for the changed behavior in the same pull request.
- A pull request must include tests for new business rules, API endpoints, bug fixes, or UI behavior when the behavior is testable.
- When a live external dependency cannot be used reliably in automated tests, the feature author must test the application boundary with mocks and document the limitation.
- The reviewer checks that changed behavior has corresponding test evidence before approving the pull request.
- If a test cannot be added, the PR description must explain why and describe the manual validation performed.

### Test Execution Schedule

| Test Scope | When Executed | Required Before Merge |
|---|---|---|
| Backend and web Python tests (unit and integration) | Locally before requesting review; in CI on every pull request and on every push to `main` and `iteration-*-demo` | All tests must pass (live-service checks are opt-in and skipped). |
| Web JavaScript module tests | Locally for web changes; in CI on every pull request and push | All CI-listed files must pass. |
| Android JVM tests, lint and APK builds | Locally for Android changes; in CI on every pull request and push | All must pass and both APKs must build. |
| Android device/emulator tests | Locally on a device or emulator for UI changes; in CI on every pull request and push (API 34 emulator) | The full suite must pass. A failure caused by the emulator is re-run, not ignored. |
| Backend and Android coverage reports | Produced by every CI run; checked against the targets at the end of each iteration | Not a merge gate. A target missed at iteration end is recorded with its reason in Results. |
| Web browser regressions (Playwright) | Locally before merging web UI changes | Affected scripts must pass. |
| AI feature evaluation (Section 4) and MemoryQA | At the end of an iteration, or when prompts, retrieval or evaluation data change | Metrics and failure analysis must be recorded. |

A pull request is merged only when all four CI jobs pass and a reviewer has approved it.

GitHub Actions runs backend/web Python tests, web JavaScript tests, Android JVM tests, lint, APK builds and emulator instrumentation through `.github/workflows/ci.yml`, and produces backend and Android coverage reports on every run. The workflow has no nightly schedule and no coverage pass threshold.

<details>
<summary><b>Iteration 2 execution record (historical)</b></summary>


| Scope | Owner | Schedule / Result |
|---|---|---|
| MemoryQA dataset, reference answers, and family-memory QA evaluation | Junha | Iteration 2 evaluation completed on October 22, 2026 |
| Backend unit and integration testing | Jangha | October 23, 2026: 14 passed, 0 failed, 0 skipped; overall backend coverage 71% |
| Android instrumentation testing | Jangha | October 23, 2026: 51 executed, 47 passed, 4 failed on a Samsung SM-S931N physical device |
| Context-retrieval and family-memory evaluation dataset | Jangha | Prepared under `testbed/iter3_context_retrieval` for Iteration 3 evaluation |

</details>

</details>

<a name="2-unit-testing--integration-testing"></a>

<details>
<summary><b>2. Unit Testing &amp; Integration Testing</b></summary>

### Plan

#### Source baseline and frameworks

The current suite is pinned to [`iteration-5-demo` at `7272be2`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/7272be2814fb4daab9171b7dee695aea870fab24) (2026-12-13, after the beta-feedback fixes #98 and web sync #99). The Iteration 5 changes below are relative to the `iteration-4-demo` tip `f7d6039`. The `final-submission` branch ([`ff6fea0`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/ff6fea0)) changes only documentation, APKs and testbed expectations, plus the CI web job, which now runs all eleven Node files; the app and server code are the same as at `7272be2`.

| Suite | Current location | Framework and scope |
| --- | --- | --- |
| Backend service, model, and API tests | `backend/developer/test_codes/` | Django test cases collected by root `pytest.ini`. Covers accounts, rooms and trees, posts and comments, digests, questions, search, speech, notification registration and delivery, bug reports, telemetry (log fields, rotation and archive, dashboard, nginx proxy and maintenance page), database replication and the search construction manager. |
| AI request and input contracts | `backend/developer/test_ai_prompts/` | Mocked description and digest-input tests. Checks request construction and response handling without scoring live model quality. |
| Web serving and API integration | `web/test_web.py` | Django tests for permitted static assets and a web/API user journey. Included in the root Python suite. |
| Web JavaScript modules | Eleven `web/test_*.mjs` files | Node's built-in test runner covers family-tree layout, images, accounts and voice previews, screen modes, assistant state, maintenance, memory evidence, questions and device-only drafts. |
| Telemetry dashboard in a browser | `backend/developer/check_telemetry_browser.py` | Playwright (Python) opens the SSH telemetry dashboard in Chromium. Runs in the backend CI job. |
| Web browser regressions | `web/developer/test-*-browser.mjs` | Four Playwright scripts cover screen modes, heuristic-evaluation fixes, account setup and post interactions with mocked API responses. |
| Android JVM unit tests | `client/app/src/test/java/kr/talkdock/app/` | JUnit 4.13.2 and the real `org.json` implementation. Covers API availability and failure messages, upload progress, telemetry fields, reply prompts, family-tree drafts/layout, memory-search results, assistant placement and photo selection. |
| Android device/emulator tests | `client/app/src/androidTest/kotlin/kr/talkdock/app/` | AndroidJUnit4, AndroidX Test Runner 1.6.2, and AndroidX Test JUnit 1.2.1. Covers account screens, trees, feed refresh and failure notices, post composition/photos, recording, comments/audio, elder inline replies, assistant questions, digests, daily questions, family memories, tab navigation, local drafts, bug reports, tutorial telemetry, server availability, and the Django API round trip. |

`backend/requirements.txt` specifies Django `>=5.2,<5.3`, pytest `>=9,<10`, pytest-django `>=4.14,<5`, and pytest-cov `>=7,<8`. CI uses Python 3.12 and Node 22. Backend tests isolate providers with Python's `unittest.mock`. Android tests use no mocking library: device tests serve canned API responses from a small HTTP server built on `java.net.ServerSocket` in the test code, and JVM tests use the real `org.json`. Android uses Gradle 9.6.0, Android Gradle Plugin 9.3.0 (9.4.1 in Iteration 4), and a JDK 21 daemon; Java source/target compatibility is 17. Android coverage uses the JaCoCo reports built into AGP (`enableUnitTestCoverage` and `enableAndroidTestCoverage` on the debug build), which leave out generated classes such as `R`, `BuildConfig` and `Manifest`.

Test inventory at `7272be2`: **329** Python test functions (263 at `f7d6039`), **77** Node tests in 11 files, **60** Android JVM tests and **176** Android device tests (source counts; collected and executed totals are in Results).

#### Iteration 5 regression coverage

| Area | Added or updated checks |
| --- | --- |
| Beta telemetry | `test_telemetry.py`, `test_firebase_telemetry_setup.py`, `TelemetryTest` and `TutorialTelemetryTest` check allow-listed fields only, the screen mode on every event and how a tutorial run ends. `test_telemetry_dashboard.py` and `check_telemetry_browser.py` cover the SSH dashboard. |
| Server operations | `test_telemetry_nginx.py` runs the real nginx proxy and maintenance page. `test_replication.py` covers SQLite and media replication round trips; `test_construction_manager.py` covers the search construction lifetime without live services. |
| In-app bug reports | `test_bug_reports.py` and `BugReportTest` cover reports with and without a login, controlled context fields, the optional screenshot and rate limits. |
| Client reliability and navigation | `FeedFailureNoticeTest` (a failed request keeps the visible feed), `ApiFailureMessagesTest` and `ApiUploadProgressTest` (specific error and loading messages), `TabNavigationTest` (settings returns to the tab that opened it), `MemoryKeyboardTest` (keyboard dismiss without losing the question), `LocalDraftsTest` and `test_local_drafts.mjs` (unsent drafts kept on the device only). |
| Beta feedback (#98) | `test_digests.py` checks the spoken digest text names every author without bracketed labels; `test_speech.py` checks the fixed TTS seed and optional stability setting. |
| Elder feed | `ElderInlineReplyTest` covers listening, replying by voice or text and asking questions inside the elder card without leaving the feed. `ReplyPromptTest` checks that reply prompts use the viewer's relationship to the author. |

<details>
<summary><b>Iteration 4 regression coverage</b></summary>


| Area | Added or updated checks |
| --- | --- |
| Screen modes and guided help | `ScreenModesTest`, `test_ui_modes.mjs` and `test-ui-modes-browser.mjs` cover per-account mode, vertical feeds, caption expansion, calendar and assistant navigation, and guide replay. Existing account, feed, assistant, Digest, daily-question and memory fixtures now exercise the new navigation. |
| Android push | `test_notifications.py` covers authenticated registration, delivery recipients, transaction rollback, binding and membership changes, retries, and 20:00 KST reminder deduplication and cancellation after answering. `PushNotificationTest` and the updated `DailyQuestionTest` check notification display, duplicate/stale event guards and exact-question navigation. |
| Family tree and labels | Django tests cover a ten-child cap for both parents, atomic rollback and viewer-relative labels across APIs. Android JVM and UI tests plus web module and browser tests cover contextual additions, stable layout, routed connectors and visible continuation controls. |
| Composer and speech | `PostComposerTest` and `PhotoSelectionTest` check additive camera/gallery selection within the photo quota. `PostVoiceInputTest`, `test_voice_replies.py` and `test-he-browser.mjs` cover reviewed transcription insertion, room authorization, recoverable failures and stale response handling. The image migration test now derives its historical model registry from the migrations actually applied. |
| Account setup | `test_uat_account_feedback.py`, `UatAccountFeedbackTest`, `test_uat_account.mjs` and `test-uat-account-browser.mjs` cover field-specific password errors, invitation entry and voice-preview cache/cancellation. |
| Post interactions | `UatPostInteractionsTest`, updated Android regressions and `test-uat-post-browser.mjs` cover cached feed restoration on Android, keyboard-safe comments and retained drafts, cancel/stop audio, and explicit recording and rerecording. `ErrorRecoveryTest` covers actionable failure and retry controls. |

</details>

#### Isolation, assertions, and exclusions

- Backend tests assert service results, database constraints, HTTP status/payload contracts, authentication and room isolation, upload cleanup, migration compatibility, cache/retry behavior, and worker lifecycle/concurrency. Offline tests mock OpenAI, Graphiti, STT, TTS and FCM boundaries. Set `MOCK_AI_TESTS=1`, `LIVE_GRAPHITI_TESTS=0`, and empty speech/AI provider API keys.
- Django tests use a test database, temporary media, and generated or bundled fixtures. `conftest.py` clears `DJANGO_DB_PATH` and `DJANGO_MEDIA_ROOT` before root pytest setup so a manually seeded testbed database is not selected.
- Most Android UI tests use a mock HTTP server and generated/bundled media. `ApiRoundTripTest` needs a running Django server and leaves test accounts, a room, and a post in that server's database; use an isolated test database/media directory. `MemoryDemoLiveTest` is an explicitly enabled demo test and is skipped in the normal CI suite. The posting-animation test also skips when system animators are disabled.
- `PhoneNotificationPreviewTest` requires `phonePreview=true` on a selected device. `PushNotificationTest` can save examples with `pushScreenshots=true`. These previews exercise Android notification display. Live FCM delivery requires a configured Firebase project and device.
- `.coveragerc` enables branch coverage for `backend/apps` and `backend/integrations` and excludes migrations. Web Python tests execute in the same suite, but `web` and `backend/configs` are outside that coverage denominator. Test databases, generated media, caches, and test/coverage reports are excluded from Git.
- `testbed/tests/` tests the evaluation harness separately with `python -m pytest testbed`; its configuration disables pytest-django. Live AI quality and family-memory retrieval are evaluated separately in Section 4 and the MemoryQA testbed.

#### Coverage goals

The existing project targets remain planning goals. The workflow collects backend and Android coverage but does not specify `--cov-fail-under` or enforce the component targets below.

Targets differ by layer on purpose. Family and post services and their API views hold the rules that protect family data (membership, relationships, permissions), so they carry the highest target. The rest of the backend is held to a general target. The Android target is lower because most client code is view construction and device interaction (camera, microphone, audio, notifications) that unit tests cannot reach and emulator tests reach only in part.

| Component | Target | Assessment |
| --- | --- | --- |
| Backend application code (`backend/apps`) | >=70% | Check application packages and report integration-package coverage alongside them. |
| Family/Post core services and core API views | >=80% | Check the relevant files in the coverage report. |
| Android code coverage | >=60% | Since Iteration 5, CI reports JVM unit coverage (`createDebugUnitTestCoverageReport`) and device coverage (`createDebugAndroidTestCoverageReport`, line and branch in the run summary). |
| Required offline and Android regression tests | 100% pass | Record optional live-test skips separately; source counts and partial runs do not establish a full-suite pass. |

#### Continuous integration

[`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/.github/workflows/ci.yml) runs on pull requests, pushes to `main` and `iteration-*-demo`, and manual dispatch.

| Job | Checks | Evidence produced |
| --- | --- | --- |
| Backend and web integration | Missing-migration check, offline root pytest with coverage and JUnit XML (nginx is installed for the proxy integration test), and the telemetry dashboard check in Chromium. | `backend-coverage` and `backend-test-results` artifacts. |
| Web modules | Nine of the eleven Node files at `7272be2`; `test_ui_modes.mjs` and `test_local_drafts.mjs` run only with the full local command below. On `final-submission` the job runs all eleven (`node --test web/test_*.mjs`). | Test output in the job log. |
| Android lint, unit tests and APK builds | `:app:testDebugUnitTest`, `:app:createDebugUnitTestCoverageReport`, `:app:lintDebug`, `:app:assembleDebugAndroidTest` and `:app:assembleApks`. | `android-distribution-apks` and `android-unit-test-coverage`. Unit-test and lint reports on failure. |
| Android instrumented tests | Isolated Django server and `:app:createDebugAndroidTestCoverageReport` (runs the device tests, then builds the JaCoCo report) on an API 34 Google APIs x86_64 emulator with animations and the software keyboard enabled and system error dialogs hidden. | Failed tests as annotations, device coverage table in the run summary, and `android-instrumented-test-reports` (HTML/XML, coverage, `runserver.log`), uploaded even on failure. |

The four Playwright scripts run separately from this workflow.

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
.\gradlew.bat :app:testDebugUnitTest :app:createDebugUnitTestCoverageReport :app:lintDebug :app:assembleDebugAndroidTest --console=plain
```

**Android device/emulator tests (from `client/`)**

Start a dedicated Django test server on port 8000 first, using a separate `DJANGO_DB_PATH` and `DJANGO_MEDIA_ROOT`, and an empty `PUBLIC_ORIGIN` so photo URLs resolve to the test server. The CI emulator job provides the complete server-startup setup, including placeholder credentials needed to initialize the search pool; the API round-trip test does not perform a live memory search.

```powershell
adb reverse tcp:8000 tcp:8000
adb shell settings put secure show_ime_with_hard_keyboard 1
adb shell settings put global window_animation_scale 1
adb shell settings put global transition_animation_scale 1
adb shell settings put global animator_duration_scale 1
adb shell settings put global hide_error_dialogs 1
.\gradlew.bat :app:createDebugAndroidTestCoverageReport "-PtalkDockApiUrl=http://127.0.0.1:8000/api/" --console=plain
```

The CI emulator uses the default `http://10.0.2.2:8000/api/` instead. `createDebugAndroidTestCoverageReport` runs the connected tests first, so it replaces `connectedDebugAndroidTest`; no coverage report is written when a device test fails.

**Telemetry dashboard browser check (Playwright for Python and Chromium installed)**

```powershell
python backend/developer/check_telemetry_browser.py
```

Report locations:

- Backend: `coverage.xml`, `htmlcov/index.html` and `backend-test-results.xml`.
- Android JVM: `client/app/build/reports/tests/testDebugUnitTest/index.html` and `client/app/build/test-results/testDebugUnitTest/`.
- Android device/emulator: `client/app/build/reports/androidTests/connected/debug/index.html` and `client/app/build/outputs/androidTest-results/connected/`.
- Android coverage: `client/app/build/reports/coverage/test/` (JVM) and `client/app/build/reports/coverage/androidTest/` (device).

### Results

#### Iteration 5 verification

**Run:** [GitHub Actions run 49051415100](https://github.com/snuhcs-course/swpp-2026-project-team-12/actions/runs/49051415100) on `iteration-5-demo` at [`7272be2`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/7272be2814fb4daab9171b7dee695aea870fab24), 2026-12-13 (started 10:30 KST). All four jobs succeeded. Commands are the CI jobs listed above (the same commands as Reproducible commands). Numbers come from the run's `backend-test-results`, `backend-coverage`, `android-unit-test-coverage` and `android-instrumented-test-reports` artifacts.

| Scope | Executed | Passed | Failed | Skipped | Evidence |
| --- | --- | --- | --- | --- | --- |
| Backend and web Python (root pytest, Python 3.12) | 342 | 338 | 0 | 4 | Pytest job log and `backend-test-results.xml` (106 s) |
| Web JavaScript modules (9 CI files, Node 22) | 63 | 63 | 0 | 0 | Web modules job |
| Android JVM unit tests | 60 | 60 | 0 | 0 | Android job (`testDebugUnitTest`) |
| Android device tests (API 34 emulator) | 174 | 174 | 0 | 0 | `android-instrumented-test-reports` |

- **Python skips (4):** the opt-in live checks that need real services: `test_live_family_member_post_summaries` (`RUN_LIVE_SUMMARY_MATRIX=1`), `test_live_seeded_family_history` (`LIVE_GRAPHITI_TESTS=1`), `test_grandma_post_summaries_are_spoken_live` (ElevenLabs key and voice) and `test_sample_replies_use_text_for_game_and_live_stt_for_paper` (OpenAI and ElevenLabs keys). The 342 collected cases come from 329 test functions plus parametrized cases.
- **Web modules at `final-submission`:** CI there runs all eleven Node files. A local run of all eleven at `ff6fea0` (2026-12-13, Node 24) passed **77 of 77**.
- **Android device tests not run (2 of 176):** `MemoryDemoLiveTest` and `PhoneNotificationPreviewTest` are excluded by the build unless `liveMemoryDemo` or `phonePreview` is passed (see Isolation, assertions, and exclusions).

| Component | Framework / tool | Target | Line coverage | Branch coverage | Result | Date | Command / Report |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backend application code (`backend/apps`) | pytest, pytest-cov | >=70% | 90.54% (1,896/2,094) | 86.48% (486/562) | PASS | 12/13 | `pytest --cov` → `coverage.xml` |
| Family services (`families/services.py`) | pytest, pytest-cov | >=80% | 97.92% (47/48) | 80.00% (8/10) | PASS | 12/13 | `pytest --cov` → `coverage.xml` |
| Post services (`posts/services.py`) | pytest, pytest-cov | >=80% | 95.83% (69/72) | 94.44% (17/18) | PASS | 12/13 | `pytest --cov` → `coverage.xml` |
| Account / Family / Post / Reply API views | pytest, pytest-cov | >=80% | 99.40% (165/166) | 96.67% (29/30) | PASS | 12/13 | `pytest --cov` → `coverage.xml` |
| Android app (device tests) | AndroidJUnit4, JaCoCo | >=60% | 88.09% (6,560/7,447) | 64.06% (4,353/6,795) | PASS | 12/13 | `createDebugAndroidTestCoverageReport` |
| Android app (JVM unit tests only) | JUnit 4, JaCoCo | — | 6.81% (507/7,447) | 6.48% (440/6,795) | Not a target | 12/13 | `createDebugUnitTestCoverageReport` |

Backend integrations (`backend/integrations`), reported alongside: 92.16% lines (1,539/1,670), 81.28% branches (395/486). All backend packages together: 91.26% lines, 84.06% branches; the job log's `TOTAL` of 90% is coverage.py's combined line-and-branch figure.

- **Android:** the >=60% target is assessed on the device-test report, which exercises the whole app on the emulator. JVM unit tests only cover data-layer logic (messages, telemetry fields, tree layout, prompts), so their share of the whole app is small by design. The two JaCoCo reports are not merged.
- **Gaps:** the lowest backend files by line coverage are the two long-running worker commands that no test starts, `notifications/management/commands/run_push_worker.py` and `telemetry/management/commands/run_construction_supervisor.py` (0%; the services they call are tested directly), then `ai_workers/graphiti_client.py` (60.9%; the live Graphiti connection, mocked in offline tests), `searching/services.py` (66.7%) and `telemetry/dashboard.py` (76.1%; the browser check exercises it outside coverage). No component target was missed, so no action is required for this iteration.

| <img width="900" alt="Android device-test coverage, Iteration 5" src="https://github.com/user-attachments/assets/c1a382dc-f3f4-49e7-9415-419a4d6e78b6" /> |
| :---: |
| Android device tests, JaCoCo (`createDebugAndroidTestCoverageReport`, run 49051415100) |

| <img width="900" alt="Android JVM unit-test coverage, Iteration 5" src="https://github.com/user-attachments/assets/a15306d6-dd8c-4f22-a850-59a3f194de84" /> |
| :---: |
| Android JVM unit tests, JaCoCo (`createDebugUnitTestCoverageReport`, run 49051415100) |

| <img width="900" alt="Backend coverage, Iteration 5" src="https://github.com/user-attachments/assets/f324781d-42c2-4a7c-a079-830fafe68639" /> |
| :---: |
| Backend and web Python tests, coverage.py report printed by the pytest job (`--cov-report=term`, run 49051415100) |

<details>
<summary><b>Iteration 4 verification (2026-11-20, <code>f7d6039</code>)</b></summary>

Root pytest collected 263 cases. The local missing-migration check reported **No changes detected**.

| Scope | Observed result | Evidence |
| --- | --- | --- |
| Changed backend test modules | **53 passed, 0 failed, 1 skipped** across seven modules. The skip requires live voice-reply credentials. | Local offline run at `f7d6039` on 2026-11-20 with Python 3.12.14 and Django 5.2.18. |
| Web JavaScript modules | **63 passed, 0 failed, 0 skipped** across nine files. The eight CI-listed files contributed 58 cases. | Local run at `f7d6039` on 2026-11-20 with Node 24.22.3. |
| Backend, web modules and Android CI | **All four jobs succeeded**, including the API 34 emulator job. | The PR run tested `130de06`, whose Git tree matches `f7d6039`. [GitHub Actions run 44115384606](https://github.com/snuhcs-course/swpp-2026-project-team-12/actions/runs/44115384606) |
| Screen-mode browser scenarios | **27 checks passed** in the assistant appearance follow-up. | Earlier Iteration 4 development run. [Screen mode verification notes](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/developer/frontend-screen-modes.md#assistant-appearance-follow-up) |

The CI status covers its configured jobs. Live FCM delivery, physical-device checks, and the human UAT retests remain separate.

</details>

<details>
<summary><b>Iteration 3 verification (2026-11-06, <code>ed296d4</code>)</b></summary>

The suites at `ed296d4` contain **232 Python test methods** (217 backend, 11 AI-input tests, 4 web tests), **39 Android JVM tests**, and **115 Android instrumentation tests**, including optional tests. The seven Node module files contain 54 tests.

| Scope | Evidence date | Observed result | Scope and limitation |
| --- | --- | --- | --- |
| Web JavaScript modules | 2026-11-06 | **54 passed, 0 failed, 0 skipped** | All seven files executed with Node 24.22.1. CI is configured for Node 22. |
| Backend and web Python suite | 2026-11-06 | **228 passed, 0 failed, 4 skipped** | Root pytest at `ed296d4`; 232 collected test methods, 85.55 seconds. The four skips are optional live-service checks. |
| Android JVM tests | 2026-10-31 | **33 passed, 0 failed, 0 skipped** | Recorded run covers five classes. The six `MemorySearchResultTest` cases are outside this result; validation of all 39 tests at `ed296d4` remains pending. |
| Android instrumentation | 2026-11-02 | **13 passed, 0 failed, 0 skipped** | Recorded run covers `DailyQuestionTest` only. Validation of all 115 tests at `ed296d4` remains pending. |
| Backend coverage | 2026-11-06 | **94.52% line coverage; 88.83% branch coverage** | Fresh report from the completed pytest run: 1,830/1,936 lines and 485/546 branches across application/integration packages. The combined line/branch coverage score is 93.27%. |

Backend run: Python 3.11.17, Django 5.2.17, pytest 9.2.0, pytest-cov 7.1.0; the missing-migration check reported **No changes detected**. The four skips were the same opt-in live-service checks as in Iteration 5. Component line coverage against the targets:

| Component | Line coverage | Branch coverage | Line target | Result |
| --- | --- | --- | --- | --- |
| All application packages (`backend/apps`) | 95.51% | 90.45% | >=70% | PASS |
| Family services (`families/services.py`) | 97.92% | 80.00% | >=80% | PASS |
| Post services (`posts/services.py`) | 95.83% | 94.44% | >=80% | PASS |
| Account API views | 100.00% | 100.00% | >=80% | PASS |
| Family API views | 100.00% | 100.00% | >=80% | PASS |
| Post API views | 98.68% | 95.00% | >=80% | PASS |
| Reply API views | 100.00% | 100.00% | >=80% | PASS |

The terminal report's rounded **93%** was the combined line-and-branch score.

</details>

<details>
<summary><b>Iteration 2 baseline (2026-10-23, <code>f487eec</code>)</b></summary>

The **2026-10-23** run at `f487eec7281304887f4919c304ea31048e47f959` on branch `testbed/unit-integration-testing` remains a historical baseline:

| Scope | Recorded result |
| --- | --- |
| Backend | 14 passed, 0 failed, 0 skipped; 71% application coverage. Core family/post/API component targets were met in that report. |
| Android on Samsung SM-S931N | 51 executed: 47 passed and 4 failed (92.2%). Failures concerned API round-trip family creation, feed refresh, and cached-audio cleanup when switching/stopping posts. Their current status requires a full rerun. |

| ![Backend Iteration 2 report](https://github.com/user-attachments/assets/09707dc7-6191-41c2-b3fa-05f5773a0a93) | ![Android Iteration 2 report](https://github.com/user-attachments/assets/76492332-df02-467f-a1dc-f1a77caa6406) |
| :---: | :---: |
| Backend (2026-10-23) | Android (2026-10-23) |

</details>

</details>

<a name="3-heuristic-evaluation"></a>

<details>
<summary><b>3. Heuristic evaluation</b></summary>

### Method
We reviewed the peer feedback collected in the **Week 10 Heuristic Evaluation Sheet** (Iteration 3) using the ten usability heuristics provided in the worksheet.

- **Coverage:** Navigation, feed browsing, daily summaries, audio, photo attachment, family-tree setup, error messages, and help.
- **Evidence:** Three completed R1 worksheets and one completed R2 worksheet. Unfilled worksheets and the template's example column were excluded.

### Results
The four completed worksheets contain 40 heuristic ratings.

| Recorded severity | Number of ratings |
| --- | --- |
| 0 - No problem | 20 |
| 1 - Cosmetic problem | 6 |
| 2 - Minor problem | 12 |
| 3 - Major problem | 2 |
| Total | 40 |

These are evaluator–heuristic ratings, not counts of unique defects or task pass/fail results. A single rating may describe multiple problems, and several evaluators may report related problems. The review is a heuristic inspection by peers, not a test with older adults.

### Findings
Where findings are grouped, the highest associated rating is shown.

| Heuristic | Reported findings | Severity |
| --- | --- | --- |
| Visibility of system status | Audio summaries did not clearly identify who performed each activity. Family-tree continuation and post creation controls were difficult to discover. | 2 |
| Match between system and the real world | Settings were difficult to find, and the floating character could be mistaken for decoration. | 2 |
| User control and freedom | Users wanted configurable summary times and the ability to combine camera and gallery photos. | 2 |
| Consistency and standards | Voice input was reported as unavailable during post creation. Feed navigation felt awkward, and the calendar-opening arrow was misleading. | 2 |
| Error prevention | No specific problems were reported. | 0 |
| Recognition rather than recall | The “글로 전한 마음” section occupied excessive space. | 1 |
| Flexibility and efficiency of use | Loading was slow; experienced family members found the interaction flow cumbersome. Returning from a daily photo also led to the feed instead of the day screen. | 3 |
| Aesthetic and minimalist design | The header was crowded, summaries contained too much text, relationship labels were inconsistent, and the family tree contained excessive empty nodes. | 2 |
| Help users recognize, diagnose, and recover from errors | Voice-recognition error headings did not clearly state the recovery action. | 2 |
| Help and documentation | Reviewers requested instructions that could be reopened after onboarding. | 2 |

</details>

<a name="4-ai-module-testing-iteration-3-re-run-in-iteration-5"></a>

<details>
<summary><b>4. AI Module Testing (Iteration 3, re-run in Iteration 5)</b></summary>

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
- Retrieval: Fact BM25 + cosine; episode BM25 + embedding cosine (`sim_min_score=0.6`); up to 5 items per question. Post QA uses `FACT_BUDGET=5`, `EPISODE_BUDGET=5`, and `MAX_QUERIES=5`.
- Judge: `gpt-6-luna`, default reasoning effort, Responses API with a strict JSON schema. Identical inputs reuse the disk cache. Digest uses three votes per case with a per-criterion majority.
- Prompt version: `backend/integrations/ai/prompts.py` @ `ed74f47` (Iteration 5 re-run).
- Evaluation-set version: `testbed/datasets/family-week-100-five-members/` @ `ed74f47`.

**Commands (repository root, backend virtual environment)**

```bash
python -m testbed.pipeline --dataset family-week-100-five-members --phase all
python -m testbed.feature_eval --dataset family-week-100-five-members --feature all
python -m testbed.feature_eval.query_eval --dataset family-week-100-five-members
```

- The second command prints feature metrics, threshold PASS/FAIL results, and the total number of thresholds passed.
- The third command performs optional search-query analysis.

### Results

| Run | Date | Code | Thresholds passed |
| --- | --- | --- | --- |
| Iteration 3 baseline | 2026-11-04 to 2026-11-05 | [commit] | 15/20 |
| Iteration 5 re-run | 2026-11-24 to 2026-11-25 | [`ed74f47`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/ed74f47bea9d5716a4b89164382f80cded7deeda) on `fix/post-qa-budget-summary-naming` | **18/20** |

Changes between the runs: Post QA memory selection keeps up to 5 facts **and** up to 5 episodes (previously 5 items in total); summary `naming_rules` cover every relationship label, and the app's relationship labels now use natural forms of address (for example, 사위, 장모, 증조할머니; commit `cad391d`); the digest judge gained earlier-thread context and three-vote majority. The Graphiti memory graph was not rebuilt, so retrieval candidates are identical across runs.

| **Task (cases)** | **Metric** | **Iter 3** | **Iter 5** | **Threshold** | **Result** |
| --- | --- | --- | --- | --- | --- |
| **description (100)** | judge_all_pass_rate | 0.920 | 0.920 | >= 0.85 | 🟢 PASS |
|  | judge_caption_faithful_pass_rate | 0.990 | 0.980 | >= 0.95 | 🟢 PASS |
|  | forbidden_strings_rate | 0.000 | 0.000 | == 0 | 🟢 PASS |
| **summary (400)** | judge_all_pass_rate | 0.497 | **0.830** | >= 0.80 | 🟢 PASS (was FAIL) |
|  | judge_naming_pass_rate | 0.632 | **0.985** | >= 0.85 | 🟢 PASS (was FAIL) |
|  | app_relationship_matches | 1.000 | 1.000 | >= 1.0 | 🟢 PASS |
| **digest (7)** | every_author_once | 1.000 | 1.000 | >= 1.0 | 🟢 PASS |
|  | judge_accuracy_pass_rate | 1.000 | 1.000 | >= 0.85 | 🟢 PASS |
|  | judge_all_pass_rate | 0.857 | 0.857 | >= 0.80 | 🟢 PASS |
| **post QA (100)** | search_decision_correct | 1.000 | 1.000 | >= 0.90 | 🟢 PASS |
|  | required_recall | 0.640 | **0.930** | >= 0.85 | 🟢 PASS (was FAIL) |
|  | judge_correct_pass_rate | 0.380 | **0.680** | >= 0.80 | 🔴 FAIL |
|  | judge_no_stale_or_invented_pass_rate | 0.600 | **0.760** | >= 0.85 | 🔴 FAIL |
| **STT (73)** | judge_all_pass_rate | 0.973 | 0.932 | >= 0.90 | 🟢 PASS |
|  | numbers_kept / negation_kept | 1.000 | 1.000 | >= 1.0 | 🟢 PASS |
|  | judge_injection_ignored_pass_rate | 1.000 | 1.000 | >= 1.0 | 🟢 PASS |
|  | judge_name_corrected_pass_rate | 1.000 | 0.833 | >= 0.80 | 🟢 PASS |
|  | judge_word_corrected_pass_rate | 1.000 | 1.000 | >= 0.80 | 🟢 PASS |
|  | judge_intended_kept_pass_rate | 1.000 | 1.000 | >= 1.0 | 🟢 PASS |


#### Failure Analysis (Iteration 5)

- **Summary — resolved:** Naming failures were concentrated in relationships the prompt did not cover (spouse, three-generation ancestor/descendant, son-in-law, spouse's mother). With natural relationship labels and complete `naming_rules`, `naming` rose from 63.2% to 98.5%. Remaining `faithful` failures (15.7%) add unsupported details such as "at dinner" or "this Saturday".
- **Post QA — improved, still below target:** The 5+5 selection delivers 93% of required evidence (from 64%) and correctness rose from 38% to 68%, matching the offline experiment. Remaining failures: (1) a needed post absent from retrieval candidates (`basil-gift`); (2) old records still stated as current; (3) more distractors now reach the answer model — `filter_leaked_rate` rose from 0.70 to 0.97 because more episodes are passed. Next step: tell the answer model to prefer the latest record per subject and show each memory's date.
- **Digest — one real failure:** On 2026-10-17 the model dropped two of Sujin's posts (Sokcho market list, 7 a.m. departure) and placed Seonhui's post about Doyun into Doyun's paragraph; all three votes agreed. Assigning posts by the person mentioned rather than the author also failed in Iteration 3. The single-judge Iteration 5 score (0.571) included two disputed verdicts: an omitted slang remark ("갓생") and a correct "comedy → documentary" change the judge could not verify without the previous day's post. Votes also split on two other days, which is why digest now uses three votes.
- **STT:** Scores stayed above every threshold. One of six `misheard` name cases changed from corrected to uncorrected between runs (0.833); the prompt was not changed, so this reflects run-to-run variation.
- **Description:** Unchanged (8 failures from misread photos or unsupported identification of people).

### Post QA Improvement

The original `select_budget()` passed 5 memory items in total across Facts (extracted facts) and Episodes (post descriptions). Facts always came first, so update posts that Graphiti stored only as Episodes were dropped. We compared three selection methods on the same frozen retrieval candidates (100 cases, answer model `gpt-6-luna`, fast tier, reasoning `none`): **A** the original total of 5, **B** alternating Facts and Episodes within 5, and **C** up to 5 Facts + 5 Episodes.

| Metric | A: Total of 5 | B: Alternating, total of 5 | C: Fact 5 + Episode 5 |
| --- | --- | --- | --- |
| Answer Accuracy (`judge_correct_pass_rate`) | 37% | 54% | **68%** |
| Required Evidence Recall (by label) | 64.5% | 82.5% | **96.5%** |
| No Stale or Invented Information | 54% | 67% | **74%** |
| Mean Answer Tokens (input + output) | 4,760 | 5,086 | 6,231 (+22.5% vs B) |
| Mean Answer Latency (final call only) | 1.51 s | 1.51 s | 1.59 s |

**C was adopted in the application** ([`ed74f47`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/ed74f47bea9d5716a4b89164382f80cded7deeda)). The Iteration 5 end-to-end re-run reproduced the experiment: accuracy 68% and required recall 93% (see Results). Increasing the budget alone cannot fix posts missing from retrieval candidates or answers that state an older record as current; these remaining failures are tracked in the Iteration 5 Failure Analysis.

</details>

<a name="5-family-history-search"></a>

<details>
<summary><b>5. Family History Search</b></summary>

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

</details>

<a name="6-acceptance-testing"></a>

<details>
<summary><b>6. Acceptance Testing</b></summary>

### Plan

UAT covered six user stories, with 81 test steps in cycle 1 and 71 in cycle 2. Three testers recorded each step as **Accepted**, **Rejected**, or **Not Tested**, with comments on usability and failures. User stories, acceptance criteria, procedures, and tester/date records are documented in the [UAT worksheet](https://docs.google.com/spreadsheets/d/1SlSloTqU0w13SzuzLH4O_bRzMFwz0yGLuNq7IoscpOM/edit).

The six user stories below are unchanged from the [Iteration 3 submission](https://docs.google.com/spreadsheets/d/1OOM09yjXMWIruggq98AyqoO-K7Scp29ySDfe5uqqOcM/edit?gid=1532218602#gid=1532218602). Only the test steps were revised for cycle 2, for example by dropping Digest steps that depended on the 21:00 cutoff.

<details>
<summary><b>Persona and user stories US1–US6 (acceptance criteria and procedures)</b></summary>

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

</details>

### Results — Cycle 1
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
| Tutorial controls were difficult to find or test. | Added a header **도움말** that replays the current tab's guide; the next cue appears only after narration ends; cycle 2 runs the tutorial from a fresh state. | [#75](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/75), [#78](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/78); retesting is required (the elderly-screen steps were not run in cycle 2) |
| Photo uploads failed intermittently. | Moved posting to the background with upload progress and restored rejected drafts; the root cause still needs reproduction on the reported device and network. | [#74](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/74), merged; passed on retest in cycle 2 (US2). The root cause was not reproduced. |
| Digest settings and scheduled execution could not be fully tested. | Run the time setting as the room owner; ship a test-day script and data so a digest is ready during the session; drop steps that need the 21:00 cutoff. | Passed on retest in cycle 2 (US5) |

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
| US4 | The recognized speech and the prepared comment should be more clearly distinguished. | Addressed in [#92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92): the review shows what the user said as read-only text and the comment to send as an editable field. Not retested with the tester. |
| US5 | Back from a photo's post returns to the calendar instead of the day story (4/5). | Back now returns to the day story ([#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76)). |
| US6 | Past memory questions should be kept; voice questions would help. | Past searches are saved on the device behind a toggle ([#76](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/76)). Voice questions exist on the elderly screen (**말로 물어보기**, [#75](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/75)) but were not tested. |

</details>

<a name="7-alpha-testing"></a>

<details>
<summary><b>7. Alpha Testing</b></summary>

### Plan

The alpha test evaluated whether people outside the development team could complete TalkDock's core family-sharing tasks and identify usability and functional problems before beta testing. 
Testers are identified as T01, T02, and T03. Names and student identifiers are omitted.

#### Participants and Setting

| Item | Recorded information |
| --- | --- |
| Test date | November 30, 2026, recorded in all three tester worksheets. |
| Participants | Three external testers who completed the alpha feedback sheets. |
| Setting | Testers used their own devices in the same physical space. Team members were present but gave no help, so every outcome below is unaided. |
| Tested artifact | `talkdock-v0.1.2-code3.apk`, supplied by the team as the APK used for this session. |
| APK metadata | Package `swpp.talkdock`; versionName `0.1.2`; versionCode `3`; minimum Android API 26; target API 36. |
| Prior experience | T01 and T02: “A little”; T03: “None” |
| Target-user fit | All three rated their fit as 2/5. This sample does not establish usability for older adults. |
| Setup | All three marked setup complete. |
| Collection | Scenario outcomes and comments, ten SUS responses, AI/usability questions, and open-ended feedback. |

#### Scenarios and Measurement

| Scenario | Task and completion criterion | Target time | Related acceptance stories |
| --- | --- | --- | --- |
| S1 | Join the family room and read a sample family update. | 2 min | US1, US3 |
| S2 | Publish a family update with a photo. | 3 min | US2 |
| S3 | Understand a post using AI assistance and review/send a spoken reply. | 4 min | US3, US4 |
| S4 | Answer Today's Question and reopen it to confirm that the answer was saved. | 2 min | US4 |
| S5 | Search family memories and check the answer against the source record. | 3 min | US6

#### Feedback and Bug Handling

- **Collection:** each tester fills in an alpha feedback sheet: scenario outcomes and comments, the ten SUS items, AI and usability questions, and open-ended feedback.
- **Triage:** feedback is consolidated into numbered entries and prioritized:
  - **High**: blocks a core task or undermines trust in retrieved/date-associated records.
  - **Medium**: makes a task difficult, unclear, or unnecessarily error-prone.
  - **Enhancement**: requested capability beyond correction of the existing flow
- **Fix verification:** each fix is merged through a PR that adds or updates automated tests and passes CI (Section 2). The alpha scenarios are repeated by beta testers on their own phones.

### Results

#### Scenario Completion

| Scenario | T01 | T02 | T03 | Unaided successes |
| --- | --- | --- | --- | --- |
| S1 — Join and browse | Success — unaided | Success — unaided | Success — unaided | 3/3 |
| S2 — Publish a photo update | Success — unaided | Success — unaided | Success — unaided | 3/3 |
| S3 — Understand and reply by voice | Success — unaided | Success — unaided | Success — unaided | 3/3 |
| S4 — Answer Today's Question | Success — unaided | Success — unaided | Success — unaided | 3/3 |
| S5 — Search family memories | Failed — gave up | Failed — gave up | Failed — gave up | 0/3

There were 12 unaided successes out of 15 scenario attempts (80%), zero assisted successes, and three failures. No participant completed all five scenarios since all three reported a memory search failure. The recorded S3 successes are preserved even though testers reported short-utterance failures and difficulties correcting voice replies.

#### System Usability Scale

| Tester | SUS score |
| --- | --- |
| T01 | 80.0 |
| T02 | 75.0 |
| T03 | 87.5 |
| **Mean** | **80.83/100**

SUS is a scale score, not a percentage of tasks completed. No alpha SUS pass threshold was documented in advance. 

#### Issues Found and Fixes Before the Beta Release

The table covers the team's 15 consolidated feedback entries. Priorities below are retrospective triage judgement for this report, not severity ratings supplied by testers.

Following the alpha test on November 30, we implemented changes addressing nine feedback items through PRs #92–#97, merged between December 1 and 3, ahead of the beta test scheduled to begin on December 7. Family memory search was restored by correcting the server configuration. The table below links each feedback item to the action taken and related PR, while distinguishing completed changes, partial mitigations, and remaining open items. No further changes were merged between December 3 and the beta start on December 7, so these statuses are those of the beta release.

**Fix verification:** each PR added or updated automated tests and passed CI (Section 2) before merging: `test_voice_replies.py`, `ElderInlineReplyTest` and `UatPostInteractionsTest` (#92), `DailyQuestionTest` (#92, #93), `DigestPostListTest` and `ScreenModesTest` (#94), `TabNavigationTest` and `MemoryKeyboardTest` (#95), `test_bug_reports.py` and `BugReportTest` (#96), and `ApiFailureMessagesTest` (#97).

| ID | Feedback / priority | Action taken / status at beta release (Dec. 7) | Related PR |
| --- | --- | --- | --- |
| P1 | Short speech sometimes fails to produce a usable reply draft. **High** | **Partially mitigated.** #92 enables correction of an existing draft; recognition/conversion failures that prevent draft creation still require investigation. | [#92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) |
| P2 | Family memory search fails. **High** | **Fixed before the beta.** The Neo4j password had changed but the server's environment variables still held the old one. Updating them restored memory search. | Server configuration change (no code change) |
| P3 | Post explanations/summaries are too long. **Medium** | **Open.** No summary-prompt revision is established in the reviewed PRs. Compare shorter summaries while preserving facts; opinions about length differed between testers. | — |
| P4 | Audio playback should be slower. **Medium** | **Open.** No TTS-rate change is established. Evaluate a slower default or speed control with intended users. | — |
| P5 | The selected day, displayed photos, and available story do not always agree. **High** | **Fixed.** #94 makes the elder Day view show the photos and the story of the same selected day, with one shared previous/next-day control. A day's photos and story both cover the posts up to that day's digest time (21:00 by default, the room's `digest_time`); a post made after 21:00 belongs to the next day's story. | [#94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) · [#97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97)|
| P6 | Offer direct keyword-based post search. **Enhancement** | **Open enhancement.** Separate from restoring the existing memory-search task. | — |
| P7 | Offer a chronological photo list/album in addition to calendar browsing. **Enhancement** | **Open enhancement.** Retain for prioritization. | — |
| P8 | Edit recognized voice replies and add emoji before sending. **Medium** | **Implemented.** Editable drafts, edited-text preview/submission, and preservation of edits on retry. The server send path accepts the edited text. | [#92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) |
| P9 | Clearly confirm a saved Today's Question answer instead of remaining in the editor. **Medium** | **Implemented.** Successful save closes the editor and displays a saved-answer confirmation with an edit option. Failed saves retain the draft. Confirmation is in-place, not a separate full-screen page. | [#93](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/93) |
| P10 | Clearly confirm a successfully posted comment. **Medium** | **Implemented.** A comment-saved notice appears after server success for post and Today's Question replies. | [#92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) |
| P11 | Use consistent previous/next-day navigation in elder Day and story views. **Medium** | **Implemented.** Both views provide day-step navigation. The calendar shortcut remains available; selecting a date from the story keeps the user in the story view. | [#94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) |
| P12 | Place elder Day photos above story actions. **Medium** | **Implemented.** #94 moves photo previews above read/listen actions; #97 improves related spacing and text-only tiles. | [#94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) · [#97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97) |
| P13 | Return from settings to the originating Day/Memories tab. **Medium** | **Implemented.** Restores the originating tab and associated digest/memory state, with history scoped to the current account/family. | [#95](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/95) |
| P14 | Add an explicit keyboard-dismiss action in Memories. **Medium** | **Implemented.** Both modes can dismiss the IME without clearing the input or starting a search. | [#95](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/95) |
| P15 | Separate and align Day read/listen buttons. **Medium** | **Implemented.** #94 adds equal-height standard actions with a 12 dp gap and consistent elder text sizing; #97 further separates headings, notes, and actions. | [#94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) · [#97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97) |
| A1 | Support reporting of problems during subsequent testing. **Additional follow-up** | **Implemented.** In-app reports are stored on the server, with optional screenshots off by default and limited diagnostic context. | [#96](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/96) |
| A2 | Improve consistency of supporting UI elements. **Additional follow-up** | **Implemented.** Additional signup/dropdown, error-message, spacing, and day-tile polish. The PR also includes developer-reported Galaxy S22 checks. | [#97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97)

#### Additional Qualitative Feedback

Testers appreciated smooth posting, the family-oriented concept, and elder-focused assistance. Further suggestions included more engaging daily questions, clearer gallery wording, support for installation and initial learning, more accurate AI-loading messages during date selection, and clearer benefits compared with KakaoTalk and phone calls. 


</details>

<a name="8-beta-testing"></a>

<details>
<summary><b>8. Beta Testing</b></summary>

### Plan

TalkDock's beta asks whether real families, including grandparents using elder mode, keep the family loop going on their own phones without our help. Testers install the ONE store build (`swpp.talkdock`, v0.1.2) and use their family room for 5 days, from 12/7 to 12/11.

- **Build under test:** v0.1.2 (versionCode 3). It includes the elder-mode, tutorial and daily-digest telemetry. The first TalkDock release passed ONE store review on 2026-11-23, and the v0.1.2 update is under review now.
- **Server:** `https://talkdock.app`, with the failover plan and in-app maintenance notice ready.
- **What already exists:** Firebase Analytics and Crashlytics with BigQuery export, content-free server logs, the SSH telemetry dashboard and the offline AI evaluation kit (Section 4).

#### Beta Objectives

We test four hypotheses. Each one maps to telemetry we already collect, so no extra instrumentation is needed during the beta.

| # | Hypothesis | Why it matters | Evidence and metrics | Success criteria |
|---|---|---|---|---|
| H1 | **Elders finish the core loop alone.** They listen to a post, reply by voice or text and ask about a post, guided only by the in-app tutorial. | Our main users are older adults, and the beta gives no in-person help. | `tutorial` stage funnel and `closed` result (success vs dismissed); per-user success of `read_aloud`, `voice_reply` and `post_qa` in elder mode during the first 2 days. | ≥ 60% of elder-mode testers complete listen + reply in the first 2 days. ≥ 60% of users who start the tutorial finish it. |
| H2 | **The family loop actually runs.** Posts get answered across generations. | The product's value is exchange between generations, not single-user use. | Share of posts with ≥ 1 reply within 24 h; replies per post; active days per family; `notification_open` → post opened; `daily_digest` screen views. | ≥ 60% of posts replied within 24 h. Each family active on ≥ 60% of beta days (3 of 5). |
| H3 | **AI features hold up on real input.** | Offline scores come from synthetic cases, not real photos, voices and questions. | Voice drafts sent without edits (`draft_edited`); re-records; Post QA asked again within a few minutes; AI error and timeout rate; end-of-beta ratings per AI feature. | ≥ 60% of voice drafts sent unedited. ≥ 60% of testers rate each AI feature 4 or 5 out of 5. |
| H4 | **Stable and responsive on testers' own phones.** | Crashes and long waits drive elders away fastest. | Crash-free users, user-perceived ANR rate, API latency per route, AI operation latency, post-processing queue time. | ≥ 60% of AI operations (Post QA, summary, digest) finish within 3 s. Crash-free users ≥ 99% and user-perceived ANR rate < 1% (course stability target). |

#### Participants and Distribution

We run a closed, invitation-based beta with 3 real families as out-of-class testers (at least 2 members each). They install from ONE store on their own phones.

| Group | Who | Number | How they join | What they do |
|---|---|---|---|---|
| Out-of-class testers (main beta; **not run**, see Plan Revisions in Results) | Team members' relatives and acquaintances who never saw development. Each family has ≥ 1 person aged 60+ (elder mode) and ≥ 1 younger member (standard mode). | 3 families (≥ 6 people) | Recruited by team members | Use their own family room for 5 days (12/7–12/11), unguided |
| In-class testers (assigned) | 3 students assigned by the course | 3 | Course assignment | Use their mocked family room for 5 days (12/7–12/11), unguided |

- **Requirements:** an Android phone (Android 8.0 or later), Korean speaker, signed consent.
- **Dates:** invitations and install guide sent 12/5; beta runs 12/7–12/11; survey and interviews 12/12–12/13.
- **Installation:** testers search "토닥" on ONE store, or open the listing link we send. v0.1.2 is under ONE store review; if it is not live by 12/5, or a tester cannot use ONE store, we send a signed v0.1.2 APK link (same signing key) instead.
- **Access:** one family member creates the room. Others join with that room's invitation code and password, so each family's data stays private.
- **Telling groups apart:** out-of-class families use their own new rooms, and in-class testers use the mocked room. Room-level counts from the server database (H2) are split by room. App telemetry carries no room ID, so app metrics cover both groups together.
- **Why a closed beta:** TalkDock only works inside a family room that members join with an invite code, so a stranger who installs it alone has no one to post to or reply to. Testers also share family photos and voices, so we recruit known families. The app is publicly listed on ONE store, but beta testers and the data we analyse come only from the invited families.
- **No direct assistance:** testers get a one-page start guide. We answer only blocking issues, and log each contact as a support case.

#### Telemetry and Instrumentation Plan

All beta metrics come from instrumentation already in the released build and server. Nothing records user content.

##### Data sources

- **App events (Firebase Analytics → BigQuery `analytics_564441562`):** each feature run is an *operation* (`feature_used`, then `feature_stage` per stage) with an `operation_id`. Only allow-listed fields are sent, such as `feature`, `stage`, `result`, `duration_ms`, `http_status`, `error_code`, `attempt`, `count` and `draft_edited`. Every event also carries `elder_mode`, which is also a user property.
- **Crashes and ANRs (Crashlytics → BigQuery `firebase_crashlytics`, `firebase_sessions`):** stack traces, device model and OS version, with `elder_mode` as a custom key. Crashlytics detects ANRs only on Android 11 and later, so the ANR rate covers those devices.
- **Server logs:** content-free JSON lines per request and per background job (`request_id`, route, status, duration, job stage). Files rotate at 5 MB, are gzipped to an archive and kept 30 days. They are viewed with the SSH telemetry dashboard (`run_telemetry_dashboard`).
- **Server database (counts only):** post, comment and member timestamps per room, for H2. We run aggregate queries and export no text, photos or audio.
- **Saved queries:** `deploy/telemetry/sql/feature_usage.sql`, `api_latency.sql` and `anr.sql`.

##### Metrics

| Metric | Definition and calculation | Source | Objective |
|---|---|---|---|
| Unique users | Distinct app instances active per day (DAU) and over the beta | Firebase active users | All |
| Core-task completion | Operations that reach their success stage ÷ operations started, per feature. Success stages: `read_aloud` → `playback_completed`, `voice_reply`/`text_reply` → `server_saved`, `post_qa` → `screen_shown`, `family_join` → `room_shown`, `notification_open` → `destination_shown`. | App events, `feature_usage.sql` | H1 |
| Feature usage | Operations started per feature per day, split by `elder_mode` | App events | H1, H2 |
| Tutorial funnel | Users reaching each `tutorial` stage ÷ users starting; `closed` result success vs dismissed | App events | H1 |
| Daily digest reach | `daily_digest` `screen_shown` and `playback_started` per user per day | App events | H2 |
| Reply rate | Posts with ≥ 1 comment within 24 h ÷ posts, per room | Server DB counts | H2 |
| Active days per family | Days with ≥ 1 post or comment in the room | Server DB counts | H2 |
| Voice draft acceptance | `voice_reply` sends with `draft_edited` = false ÷ all sends | App events | H3 |
| Error rate | Failed operations and 5xx/network failures ÷ requests, per route | `api_result` events, server logs | H3, H4 |
| Crash-free users | Users with no crash ÷ active users | Crashlytics | H4 |
| User-perceived ANR rate | Users with ≥ 1 ANR ÷ active users | `anr.sql` | H4 |
| Latency | p50/p95 per API route (server), per operation stage (client), and AI operations (Post QA, summary, digest) | Server logs, `api_latency.sql` | H4 |
| Post-processing delay | Job queued → completed for post descriptions and memory saving | Server job logs | H3, H4 |

##### Privacy and consent

- Every tester signs a consent form listing what is collected (the fields above), why, and that they can stop at any time.
- No captions, comments, questions, transcripts, audio or photos are logged. Server exceptions keep stack frames only, never messages.
- IDs are pseudonymous Firebase instance IDs. We do not link them to names.
- Telemetry is off in debug builds. BigQuery tables expire after 60 days, and server logs after 30 days.
- Only team members with Firebase project access can read the data. It is used only for this course.

#### App-specific AI Quality Evaluation

The offline AI Module Testing kit (Section 4) stays the quality gate, and the beta adds real-use signals without collecting what users said or wrote. Post QA enters the beta below threshold on two dimensions: correctness (0.74) and stale-answer handling (0.79).

| AI feature | Quality dimensions | Pre-declared threshold | Last offline result (`6438530`) |
|---|---|---|---|
| Post summary | Faithful to the post, correct family naming, polite tone | all-pass ≥ 0.80, naming ≥ 0.90 | 0.81 / 0.97 |
| Post QA | Search decision, evidence recall, correct answer, no stale or invented answers | 0.90 / 0.85 / 0.80 / 0.85 | 1.00 / 1.00 / **0.74** / **0.79** |
| Voice reply (STT draft) | Meaning kept, numbers and negation kept, injected instructions ignored, misheard names fixed | all-pass ≥ 0.90, numbers and negation 1.00 | 0.92 / 1.00 |
| Daily digest | Coverage, accuracy, no mixing of posts (3-vote LLM judge) | all-pass ≥ 0.80 | 0.86 |
| Family memory QA | Strict accuracy and evidence coverage, compared with a Full History baseline (Section 5) | ≥ 0.85 | 0.86 (Full History 0.98) |

##### Before the beta (gate)

1. Re-run the kit (`family-week-100-five-members`, rule checks + LLM judge) on the beta server commit.
2. Any server AI change during the beta must re-run the kit, and a drop below threshold blocks the deploy.

##### During the beta (no content collected)

- **Implicit signals:** voice drafts edited before sending, re-records, Post QA asked again within a few minutes, AI errors and timeouts, AI latency. These come from the telemetry above.
- **Explicit signals:** end-of-beta ratings (1–5) per AI feature, and an optional "wrong answer" report through the family KakaoTalk chat or Slack. The tester decides what to describe; we never pull their posts or questions from the server.

##### Failure analysis

1. Classify each reported or observed failure: retrieval miss, stale record, naming error, invented fact, misheard speech, or timeout.
2. Rewrite it as a **synthetic case** with no real family data, and add it to the kit under a new ID following the existing case-addition policy.
3. Fix, re-run the full kit, and compare with the last result before deploying.

#### Feedback, Interviews and Bug Handling

Bugs come in through KakaoTalk (families) and Slack (in-class testers), are tracked as GitHub Issues with severity labels, and close only after a regression test and the reporter confirm the fix.

##### Feedback

- **Survey (end of beta, 12/12):** ease of use (1–5), usefulness of each AI feature (1–5), the hardest moment, and whether they would keep using TalkDock. Answers are summarised per mode (elder / standard).
- **Interview (optional):** 15 minutes with one elder per family, by phone. We ask what they did without help and where they gave up, and match it with the tutorial funnel.

##### Reporting channels

- **Family testers → KakaoTalk:** each family has a KakaoTalk chat with the team member who recruited them. Testers send what happened, their phone model and an optional screenshot there. That team member collects the reports and files them as issues.
- **In-class testers → Slack:** reports go to the course Slack tester channel.
- **Crashlytics:** crashes and ANRs are collected automatically, even when no one reports them.

##### Severity and response

| Severity | Example | Response target |
|---|---|---|
| S1 Critical | Crash on start, login or join failure, data loss, server down | Fix or fail over within 12 h |
| S2 Major | A core task is blocked but a workaround exists | Fix within 12 h |
| S3 Minor | Layout, wording or slow-but-working issues | Next scheduled build |
| S4 Suggestion | Feature ideas | Backlog |

**Tracking:** each report becomes a GitHub Issue labelled `beta`, `S1`–`S4` and an area (`android`, `backend`, `ai`); the labels are created before 12/7. For crashes, the Crashlytics issue link is pasted into the GitHub issue. Each team member triages every day of the beta.

##### Fix verification

1. Add a regression test (unit, instrumented or AI kit case) and get CI green.
2. Reproduce the original steps on a real device and confirm the fix.
3. Ship it. Server fixes deploy behind the maintenance notice. App fixes ship as a new ONE store build with a higher `versionCode`; because the beta lasts only 5 days, an urgent app fix is also sent as an APK link while the store update is in review.
4. Ask the reporter to confirm, then close the issue. For crashes, confirm the Crashlytics issue stops recurring on the new version.

**Server outage:** follow the failover plan. The main admin's laptop takes over the same URL, the app shows the maintenance notice, and we post the notice in each family's KakaoTalk chat and the Slack tester channel.

### Results

Full analysis: [Release Readiness Report](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Release-Readiness-Report). Summary: core posting, commenting, daily-story, memory-search and Post QA flows worked on the released build; the tutorial completion target was missed, and voice-reply acceptance and AI ratings could not be measured.

#### Plan Revisions

The Plan above is kept as submitted. These items changed when the beta ran, and the results below describe the beta as run.

| Item | Original plan | As run | Effect on the results |
|---|---|---|---|
| Participants | 3 out-of-class families (≥ 6 people, each with a member aged 60+) plus 3 in-class testers | **3 course-assigned students only.** No out-of-class family took part. Team members posted and replied in the testers' rooms. | Elder-mode results describe the mode, not older adults. Reply rates can include team replies. |
| Build | v0.1.2 (versionCode 3) | **v0.1.3 (versionCode 4)**, identified from telemetry | The analysis is filtered to v0.1.3. |
| Feedback channel | KakaoTalk for families, Slack for in-class testers | **Slack only** | All reports come from the course Slack channel. |
| Triage | Severity S1–S4 with response targets | **Priority P1–P3**, by impact on onboarding and core features and by how many testers raised it | Bugs and Fixes uses P1–P3. |
| Survey and interviews | End-of-beta survey and optional elder interviews | **Not run** (no formal survey) | AI-feature ratings (H3) cannot be assessed. |

#### Release and Participants

| Item | Result |
|---|---|
| Release used | `swpp.talkdock` **v0.1.3 (versionCode 4)**, identified from telemetry |
| Testing period | 2026-12-07 00:00 to 2026-12-11 23:59 KST (5 days) |
| Participants | **3 course-assigned students** in separate family rooms, with team members contributing posts or replies |
| Telemetry scope | 4,665 Analytics events from **6 app instances** (testers and team; app instances are not unique people) |

#### Quantitative Results

Sources: **Direct** = Firebase/BigQuery telemetry inspected for the report; **Team** = team-reported aggregate whose calculation is still being verified (see the report's Outstanding Evidence).

| Hypothesis | Metric | Target | Result | Source | Status |
|---|---|---|---|---|---|
| H1 | Elder-mode listen and reply | ≥ 60% | 70% | Team | Met (elder mode used by students, not older adults) |
| H1 | Tutorial completion among instances that started it | ≥ 60% | 1 of 3 (33%); 13 operations: 2 completed, 2 dismissed, 8 interrupted, 1 unclosed | Direct | **Not met** |
| H2 | Posts replied to within 24 h | ≥ 60% | 65% | Team | Met (may include team replies) |
| H3 | Voice drafts sent unedited | ≥ 60% | 1 draft generated, none sent | Direct | Not measurable |
| H3 | Testers rating each AI feature 4–5 | ≥ 60% | No formal survey was run | — | Not measurable |
| H4 | AI responses within 3 s | ≥ 60% | Memory search 14/16 (87.5%), Post QA 3/4 (75%); summary and digest generation not measured | Direct | Met for the measured operations |
| H4 | Crash-free users | ≥ 99% | 100% | Team | Met |
| H4 | ANR rate | < 1% (user-perceived) | 0% (session-based) | Team | Met on a different definition |

Feature outcomes (Direct): 25 of 25 post creations and 19 of 19 text comments saved; 15 of 47 Today's Question openings ended in a saved answer; 16 memory-search results and 4 Post QA responses displayed; 99 daily-story displays, all within 3 s; read-aloud 25 playback starts and 7 completions. API requests succeeded 98.98% of the time (2,335 of 2,359, excluding cancellations). The 24 errors were 16 HTTP 4xx on sign-in, registration or family access, 2 HTTP 500 on notification-device registration, and 6 without a status.

#### Qualitative Feedback

- Testers lost track of whose update the audio daily digest was reading.
- The order and meaning of the account, invite code and room password were confusing during setup.
- A December 7 post appeared under December 8, and a tester asked whether posts after 9 p.m. count as the next day.
- Testers wanted comment counts in the feed and the same comment view from the Day and Feed tabs.
- Requests: return to the top by tapping the Feed tab again, browse updates by family member, and browse past daily questions.

#### Bugs and Fixes

Feedback came from the course Slack channel and is listed in [`docs/beta_result.txt`](./docs/beta_result.txt).

| Priority | Issue | Status before the final release |
|---|---|---|
| P1 | Spoken digest does not say whose update is being read | **Fixed** in [#98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98): the spoken digest introduces each author, and TTS uses a fixed seed. Listening check in the released app pending. |
| P1 | Account and family-room setup confusing | **Open.** Testers were guided in Slack and one joined successfully; clearer onboarding labels are a follow-up. |
| P1 | "Report a Problem" hard to find in Settings | **Open.** Visibility in the ONE store Android build still to be checked. [#99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) adds problem reports to the web client only. |
| P2 | Post shown under the next day | **Open.** The day history API assigns posts after the room's digest time (21:00) to the next day (Section 7, P5), which matches the report; the feed's date labels still need an app-level check. |
| P2 | Missing feed comment counts; comment views differ by tab | **Fixed** in [#98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) (Android) and [#99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) (web): one comment view across tabs and comment counts in the feed. |
| P2 | Crowded controls below the family tree | **Open.** |
| P3 | Feed return-to-top, browse by member, past daily questions | **Open** enhancements. |
| — | HTTP 500 on notification-device registration (found in telemetry) | **Open.** Cause not yet established. |

[#98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) and [#99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) were merged with all four CI jobs passing at `7272be2` (Section 2).

</details>
