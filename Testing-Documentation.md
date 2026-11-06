# Team12 - Testing documentation
## Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-23 | Initial version |
| Rev 1.1 | 2026-11-06 | Add heuristic evaluation |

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