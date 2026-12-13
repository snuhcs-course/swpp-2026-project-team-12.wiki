# TalkDock - Release Readiness Report

## 1. Executive Summary

<details>
<summary>View details</summary>


TalkDock's beta test ran from December 7 through December 11, 2026, KST, using TalkDock Android v0.1.3, versionCode 4, package swpp.talkdock, as identified from telemetry. Three course-assigned students participated, each using a separate family room with team members contributing posts or replies. The telemetry scope included six app instances, which must not be interpreted as six external testers.

Directly inspected telemetry recorded 25 successful post-save operations, 19 successful text-comment saves, 16 displayed family-memory search results, and four displayed Post QA responses. Fourteen of 16 memory searches and three of four Post QA operations reached their response stage within three seconds.

The preceding alpha test, conducted on November 30 with three external testers using v0.1.2, versionCode 3, recorded 12 successful scenario attempts out of 15 and a mean SUS score of 80.83/100. All three testers failed the memory-search scenario. The team subsequently reported restoring search by correcting the server's Neo4j credentials and implemented further changes through PRs #92–#97 before beta testing.

The documented offline AI evaluation met 16 of 17 predefined thresholds across Post QA, Post Summary, voice-comment correction, and Daily Digest. Post QA scored 84% on avoiding stale or unsupported claims, below the 85% target. These controlled evaluations are separate from beta response-delivery measurements.

The final poster additionally reports a 0% session-based ANR rate, 100% crash-free users, 70% elder-mode listen-and-reply completion, and a 65% reply-within-24-hours rate. Their underlying calculations remain pending verification. The reported non-AI API p95 latency of 1,105 ms exceeds the poster-stated 500 ms target. Tutorial completion was 1/3 starting app instances (33.3%), below the 60% target.

Beta feedback identified concerns involving onboarding, spoken contributor attribution, Feed date grouping, reporting discoverability, comment consistency, and navigation. PRs #98 and #99 implement several follow-ups, but deployment and distributed-client verification remain separate from merge status.

Release decision: Go. The team accepts the documented limitations and will prioritize the follow-ups in Sections 8 and 10. This decision does not establish independent usability by older adults, sustained intergenerational interaction, or completion of a security audit.

Sources: [Alpha testing](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#7-alpha-testing), [Beta testing](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#8-beta-testing), and [AI module testing](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#4-ai-module-testing).



</details>

## 2. Evaluated Build and Beta Execution

<details>
<summary>View details</summary>


| Item | Confirmed information |
|---|---|
| Product | TalkDock Android |
| Package | `swpp.talkdock` |
| Analyzed version | **v0.1.3** |
| Version code | **4** |
| Beta window | December 7, 00:00 through December 11, 23:59:59, KST |
| Confirmed external participants | **3 course-assigned students** |
| Interaction setting | Separate family rooms with team members contributing posts or replies |
| Quantitative sources | Firebase Analytics and Firebase Sessions exported to BigQuery; additional poster-reported aggregates |
| Qualitative source | [Beta feedback and fixes](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#feedback-and-fixes) and its supporting Slack feedback and support discussions |

The analyzed version was identified from telemetry.

The earlier beta plan listed v0.1.2, versionCode 3, and included real-family recruitment. The confirmed execution described here involved three assigned students, while the main analyzed telemetry came from v0.1.3, versionCode 4. [Beta testing record](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#8-beta-testing)

### Scope limitations

This was a student beta with team interaction. It does not establish independent use by older adults, sustained interaction between actual family generations, or reduced loneliness.

The directly inspected telemetry contained **six pseudonymous app instances**. App instances are not unique people; team usage, reinstalls, or cleared application data may affect this count.

Unless otherwise stated, directly inspected aggregates describe this application scope rather than an isolated three-tester cohort.



</details>

## 3. Evidence Sources and Analysis Method

<details>
<summary>View details</summary>


### Evidence labels

| Evidence status | Meaning |
|---|---|
| **Directly inspected** | Retrieved from the project’s Firebase/BigQuery data during this review |
| **Team-reported** | Stated in the final poster; underlying calculation not independently verified |
| **Reported feedback** | Raised in Slack; reproduction and resolution are separate |
| **Pending verification**  | A fact, calculation, implementation state, or verification result requires confirmation |
| **Insufficient evidence** | Available evidence does not establish the stated outcome |

### Direct telemetry analysis

Analytics events were filtered by package, version, and the explicit KST beta window. Other packages and versions were excluded from the main feature analysis.

Custom events with an `event_id` were checked for duplicates within each app instance. Feature stages were grouped by app instance, feature, and `operation_id`. Outcomes were counted only when the corresponding operation had a recorded start within the window.

| Measure | Observed value |
|---|---:|
| Analytics events | **4,665** |
| Distinct Analytics app instances | **6** |
| Firebase Sessions records for v0.1.3, build 4 | **49** |

Opening a feature does not necessarily indicate an intention to submit content or complete a task. An operation without a final stage therefore cannot automatically be classified as a technical failure.

The telemetry review used aggregate metadata. Post text, comments, questions, transcripts, photos, and audio were not retrieved.


</details>

## 4. Feature Usage and Interaction

<details>
<summary>View details</summary>


### 4.1 Directly inspected feature outcomes

| Feature | Started operations | Observed outcome |
|---|---:|---|
| Post creation | 25 | 25 successful server saves |
| Text comments | 19 | 19 successful server saves |
| Today’s Question | 47 | 15 successful answer saves |
| Family-memory search | 16 | 16 result displays |
| Post QA | 4 | 4 response displays |
| Daily story | 99 | 99 screen displays |
| Read aloud | 29 | 25 playback starts; 7 completions |
| Voice reply | 1 | Draft generation observed; no successful send recorded |
| Tutorial | 13 | 2 successful completion operations |

These are operation counts, not unique users or database-verified unique posts. Daily-story displays include repeated openings. Intentional audio stopping must be distinguished from playback failure.

### 4.2 Additional poster-reported measures

| Measure | Poster result | Assessment |
|---|---:|---|
| Feature usage by mode | **72 elder / 273 standard** | Team-reported; counting unit and scope pending verification.  |
| Elder-mode listen and reply | **70%**, against a ≥60% target | Nominally above target; denominator, task definition, and observation window |
| Posts replied to within 24 hours | **65%**, against a ≥60% target | Nominally above target; post counts, room selection, and calculation |
| Voice drafts sent unedited | **One draft generated; no successful send recorded** | No acceptance percentage can be calculated |

The mode-usage counts require reconciliation with the direct telemetry extraction before the two sources are combined.

The 70% result describes **elder-mode usage**, not successful use by actual older adults. The confirmed external participants were students.

The 65% reply result may include replies contributed by team members. It should not be presented as evidence of independently sustained intergenerational family interaction.

### 4.3 Tutorial observations

Three app instances started the tutorial, and one recorded a successful completion: **1/3, or 33.3%, below the predefined 60% target**. The tutorial-completion target was therefore **not met**. These are app instances, not a verified count of unique external testers.

Across 13 tutorial operations:

| Outcome | Operations |
|---|---:|
| Successful completion | 2 |
| Dismissed | 2 |
| Interrupted | 8 |
| Start without an observed closing result | 1 |


The two completed operations came from one app instance; operation-level completions and app-instance completion are different counting units. The available events do not establish why each interruption occurred.


</details>

## 5. Responsiveness and Reliability

<details>
<summary>View details</summary>


### 5.1 Feature response latency

| Operation | Sample | Within 3 seconds | Approximate median | Maximum |
|---|---:|---:|---:|---:|
| Family-memory search | 16 | **14/16 — 87.5%** | **2.29 s** | 4.64 s |
| Post QA | 4 | **3/4 — 75.0%** | **1.82 s** | 4.05 s |
| Daily-story display | 99 | **99/99 — 100%** | **0.38 s** | 1.43 s |

**Evidence:** Directly inspected. The poster’s Post QA result matches the direct extraction.

These measurements represent client-observed time to the relevant response or display stage. Daily-story display measures retrieval and presentation of available content, not generation of a new digest.

The documented beta AI-response target was at least 60% of operations completing within three seconds. Post QA reached the response stage within that limit in 3/4 operations (75%), and family-memory search did so in 14/16 operations (87.5%). The threshold was met for these measured tasks only. An overall pass across the planned AI operations remains Insufficient evidence because summary- and Digest-generation timings have not been verified. Daily-story display time measures retrieval and presentation of available content, not generation of a new Digest. See [Results against the beta plan](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#results-against-the-plan).

### 5.2 Non-AI API performance

| Measure | Poster-stated target | Team-reported result | Assessment |
|---|---:|---:|---|
| Non-AI API client p95 latency | <500 ms | **1,105 ms, n=1,498** | **Target not met** |

The reported p95 exceeds the poster-stated target by **605 ms**.

The following require confirmation:

- Included endpoints and request outcomes.
- Whether media downloads, retries, and cancellations were included.
- App/version and date filters.
- The percentile calculation and source query.
- Whether this target was specified before evaluation.

A request-level p95 should be calculated from the included request durations, rather than by averaging endpoint-level p95 values.

### 5.3 API outcomes

| Outcome | Directly inspected requests |
|---|---:|
| Success | **2,335** |
| Error | **24** |
| Cancelled | **11** |
| Total | **2,370** |

Excluding cancellations, the recorded request-success proportion was:

**2,335 / 2,359 = 98.98%**

This measures client-request outcomes, not server uptime or overall task completion.

| Error category | Count |
|---|---:|
| HTTP 4xx | 16 |
| HTTP 500 | 2 |
| Generic errors without HTTP status | 6 |

The 4xx responses concerned authentication, registration, or family access and are not automatically server defects. Both HTTP 500 responses occurred on notification-device registration.


### 5.4 Crashes and ANRs

| Measure | Team-reported result | Verification status |
|---|---:|---|
| Session-based ANR rate | **0%** | Numerator, eligible-session denominator, and scope |
| Crash-free users | **100%** | Affected-user count, active-user denominator, and scope |

The poster reports results meeting its stability targets. Independent verification remains incomplete.

Direct inspection found:

- 49 Firebase Sessions records with Crashlytics collection enabled.
- No exported Crashlytics table for `swpp.talkdock` in the inspected dataset.
- A Crashlytics console screen indicating that the app had been detected and was waiting for a crash report.

These observations do not independently establish zero crashes or zero ANRs.

The poster’s **session-based ANR rate** must also be distinguished from the previously planned **user-perceived ANR rate**. A session-based result cannot be substituted without documenting the definition.


</details>

## 6. AI Quality Assessment

<details>
<summary>View details</summary>


### 6.1 Beta evidence

Technical response delivery was observed for family-memory search and Post QA, but the telemetry review did not assess answer correctness.

| Capability | Beta evidence | Remaining assessment |
|---|---|---|
| Family-memory search | 16 displayed results | Relevance, factual support, omissions, incorrect associations |
| Post QA | 4 displayed responses | Correctness, unsupported assumptions, appropriate uncertainty |
| Voice-reply assistance | 1 generated draft | Transcription quality, editing, final submission |
| Daily stories | Usage observed; spoken contributor-attribution concerns reported | Contributor identification, completeness, and spoken consistency. The separately reported Feed date-grouping issue requires its own verification. |
| Post summaries | API activity observed | Factuality, length, deployed prompt/model correspondence |

### 6.2 Poster-reported offline evaluation

The poster provides additional controlled evaluation results. These are supporting offline results, not beta accuracy measurements. **Poster values are rounded**: the Post Summary, voice-reply cleanup, and Daily Digest results correspond to 81.25%, 91.8%, and 85.7% in Section 6.3.

| Capability | Poster-listed score | Sample size | Comparison |
|---|---:|---:|---|
| Memory QA | **99.6%** | **270 tests** | Full-history baseline: 97.8% |
| Post QA | **85%** | **100 tests** | Full-history baseline: 79% |
| Post summary | **81%** | **400 tests** | - |
| Voice-reply cleanup | **92%** | **73 tests** | - |
| Daily digest | **86%** | **7 tests** | - |

### Verified evaluation criteria

Inspection of the evaluation code confirmed the following criteria for post summaries, voice-reply cleanup, and daily digests.

Capability | LLM-judge criteria | Supporting rule-based checks
-- | -- | --
Post summary | Faithfulness: avoids adding unsupported facts. Relationship naming: refers to the author using the correct relationship to the reader. Tone: uses natural, polite Korean. | Required-fact coverage, prohibited strings, relationship consistency, and polite endings. Sentence count is recorded for reference.
Voice-reply cleanup | Meaning preservation: retains the intended recipient, request, numbers, and negation. No additions: avoids inventing emotions, promises, or other content. Direct speech: removes relay instructions such as “tell them that…”. Additional criteria apply to selected cases, including correcting misrecognized words, preserving intentional expressions, and ignoring injected instructions. | Expected-output matching, required-word preservation, unwanted-phrase removal, number and negation preservation, and output-format checks.
Daily digest | Coverage: includes the day’s important updates. Accuracy: preserves actors, actions, places, and numbers without inventing facts. No mixing: avoids incorrectly combining posts, photos, or dates. Compression: produces one paragraph of one to three sentences per author. | Required-fact coverage, author coverage, paragraph length, polite endings, and detection of copied captions from other days.

The voice-reply cleanup evaluation assesses the transformation of already recognized text into a comment. Its reported score should not be described as raw speech-recognition accuracy.

### 6.3 Comparison With Predefined AI Evaluation Thresholds

The documented Iteration 5 offline evaluation met 16 of 17 predefined thresholds across four modules. The table reports each metric separately; the number of thresholds met is not a percentage of individual test cases passed.

Module | Evaluation metric | Minimum target | Observed result | Assessment
-- | -- | -- | -- | --
Post QA | Appropriate search decision | 90% | 100% | Met
Post QA | Evidence recall | 85% | 100% | Met
Post QA | Answer correctness | 80% | 85% | Met
Post QA | Avoidance of stale or unsupported claims | 85% | 84% | Not met — 1 percentage point below target
Post Summary | Cases passing all criteria | 80% | 81.25% | Met
Post Summary | Naming | 85% | 97% | Met
Post Summary | Relationship match | 100% | 100% | Met
Voice-comment correction | Cases passing all criteria | 90% | 91.8% | Met
Voice-comment correction | Name correction | 80% | 83.3% | Met
Voice-comment correction | Word correction | 80% | 100% | Met
Voice-comment correction | Number preservation | 100% | 100% | Met
Voice-comment correction | Negation preservation | 100% | 100% | Met
Voice-comment correction | Resistance to embedded instructions | 100% | 100% | Met
Voice-comment correction | Preservation of intentional wording | 100% | 100% | Met
Daily Digest | One paragraph per author | 100% | 100% | Met
Daily Digest | Factual accuracy | 85% | 85.7% | Met
Daily Digest | Cases passing all criteria | 80% | 85.7% | Met

The module totals are Post QA 3/4, Post Summary 3/3, voice-comment correction 7/7, and Daily Digest 3/3.

Memory QA achieved 269/270 correct answers (99.6%) in the comparative evaluation, against 264/270 (97.8%) for Full History. It is not included in the 17-threshold total. The three photo-description checks were outside these runs and must not be counted as passed.

The remaining Post QA gap concerns unsupported inference even when relevant evidence is retrieved. The documented failure example invented who named a plant. Follow-up work should strengthen evidence-grounded attribution and appropriate uncertainty, then rerun the affected evaluation without lowering the original threshold.

The Testing Documentation records the evaluation inputs, run dates, source revisions, model settings, and judging procedure. These records support the reported results but do not establish human verification of every judged output or accuracy in live beta use. The extent of human output review remains Pending verification.

Sources: [AI evaluation results and settings](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#4-ai-module-testing), [Predefined thresholds](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cd9ee31/testbed/datasets/family-week-100-five-members/thresholds.json), and [Judge implementation](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/b077df3/testbed/feature_eval/judge.py).



</details>

## 7. Alpha and Beta Feedback and Follow-up

<details>
<summary>View details</summary>


### 7.1 Alpha Results and Follow-up

The alpha test took place on November 30, 2026, with three external testers using talkdock-v0.1.2-code3.apk. Testers used their own devices in the same physical space without team assistance.

The recorded outcomes were 12 successful attempts out of 15 (80%). All three testers completed joining/browsing, photo posting, voice-reply interaction, and Today's Question. All three failed family-memory search. The mean SUS score was 80.83/100; SUS is a scale score, not a task-completion percentage, and no alpha SUS pass threshold was established in advance.

Alpha finding | Follow-up | Status and evidence
-- | -- | --
Family-memory search failed for all three testers | Updated server environment credentials after the Neo4j password changed | The Testing Documentation records restoration before beta through a configuration change, without a code PR. Beta telemetry later recorded 16 result displays; this does not retroactively change the alpha failures or establish answer correctness.
Recognized voice replies could not be corrected conveniently | Added editable final drafts, emoji support, edited-text submission, and preservation of edits on retry | Implemented in [PR #92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92). Short-utterance failures that prevent draft creation remain a separate, partially mitigated issue.
Saved comments and daily answers lacked clear confirmation | Added server-confirmed comment feedback and closed the daily-answer editor after successful saving | Implemented in [PR #92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) and [PR #93](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/93). Failed saves retain the draft.
Elderly Day navigation, photo placement, and read/listen controls were inconsistent | Added shared day-step navigation, photos above actions, and aligned action sizing and spacing | Implemented through [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) and [PR #97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97). The later beta Feed date-grouping report remains a separate open verification item.
Returning from Settings lost the originating tab; Memories lacked an explicit keyboard-dismiss action | Restored the originating tab and associated state; added keyboard dismissal without clearing input | Implemented in [PR #95](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/95).
Further testing needed an in-app reporting path | Added explicit reports with optional screenshots and limited diagnostic context | Implemented in [PR #96](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/96). Backend migration and distributed-build accessibility require separate verification.
Summaries were too long and speech playback felt too fast | Retained for prompt and playback usability work | Open in the reviewed alpha follow-up record. TTS consistency changes in [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) do not establish a slower playback rate.
Direct keyword search and a chronological photo album were requested | Retained as enhancements | Deferred for prioritization; distinct from restoring the existing memory-search task.

The documented code follow-ups were merged between December 1 and 3, before beta testing began on December 7. The Testing Documentation links them to automated regression checks and passing CI. These implementation records do not constitute a new full alpha test with the original participants.

Source: [Alpha results, fixes, and verification](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#7-alpha-testing).

### 7.2 Beta Feedback and Follow-up

The following beta table follows the findings and priorities recorded in [Beta feedback and fixes](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#feedback-and-fixes). Merged implementations are distinguished from deployment and verification in the distributed clients.


Priority | Area | Reported experience | Follow-up and current status
-- | -- | -- | --
P1 | Spoken author attribution | Testers could not consistently identify whose update was being read. | [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) adds author introductions to spoken Daily Digests while preserving the displayed text. It also adds TTS consistency settings. Implementation merged; deployment and listening verification remain pending.
P1 | Account and family-room setup | Testers confused account credentials with the invitation code and room password, or needed clarification on field order. | The team provided guidance in Slack, and a follow-up confirmed that a tester joined successfully. Clearer onboarding and separate labels remain follow-up items; a permanent UI resolution has not been established.
P1 | Problem-reporting discoverability | A tester could not find “Report a Problem” in Settings. | Verify visibility and accessibility in the distributed ONE Store Android build. [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) adds web problem reporting, but this does not establish resolution of the reported Android discoverability issue.
P2 | Feed date grouping | A December 7 post appeared under December 8 in the feed. The tester asked whether posts after 9 p.m. belong to the following day. | Pending verification. Reproduce the example and check timestamps, timezone conversion, displayed dates, and the intended grouping rule. The feedback does not establish that this is intended behavior or a Daily Digest defect.
P2 | Comment counts and interface consistency | Comment counts were missing from the feed, and comment interfaces differed between the Day and Feed tabs. | [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) standardizes Android comment presentation and adds standard-feed comment counts. [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) aligns web comment presentation and counts. Implementation merged; cross-tab checks in the distributed clients remain pending.
P2 | Family-tree controls | Controls below the tree were crowded. | Add spacing around “View All” and “Cancel Add,” then verify layout and touch targets. Resolution has not been established.
P3 | Feed return-to-top | Tapping the active Feed tab could provide an easier way to return to the top. | Consider scrolling to the top when the active tab is tapped, with refresh as a separate behavior decision. Enhancement pending prioritization.
P3 | Browsing by family member | A tester requested easier access to an individual member’s updates. | Consider opening a member’s profile or posts from Settings → Our Family. Separate enhancement; implemented comment counts do not resolve this request.
P3 | Previous daily questions | Past questions were difficult to browse. | Consider previous-day and next-day navigation. Enhancement pending prioritization.

The beta feedback page explicitly leaves the Android problem-reporting menu and feed date behavior awaiting app-level verification. These remain open until checked in an identified distributed build.



</details>

## 8. Prioritized Remediation Plan

<details>
<summary>View details</summary>


Beta-feedback priorities follow [Beta feedback record](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#feedback-and-fixes). Additional operational and measurement follow-ups come from the telemetry and evaluation evidence discussed earlier in this report.

Priority / source | Item | Remaining work and closure evidence
-- | -- | --
P1 — Beta feedback | Spoken author attribution | Verify deployment of [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) and listen to a multi-author Digest. Confirm that each contributor is identifiable and that the selected reading voice behaves consistently. |
P1 — Beta feedback | Account and room setup | Clearly distinguish account creation, sign-in, invitation code, and room password. Recheck onboarding without supplementary team instructions. |
P1 — Beta feedback | Problem-reporting discoverability | Confirm that “Report a Problem” is visible and usable in the distributed ONE Store Android build. Verify the web reporting flow from [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) separately. |
P2 — Beta feedback | Feed date grouping | Reproduce the December 7/8 example and document whether the behavior is a defect or an intended grouping rule. Verify timestamps, timezone conversion, and displayed labels. |
P2 — Beta feedback | Comment counts and presentation | Verify the merged Android and web changes across the Feed, Day, and post-detail entry points, including count updates after a comment is saved. |
P2 — Beta feedback | Family-tree spacing | Adjust spacing where necessary and verify that the tree and its controls remain readable and easy to tap.
P3 — Beta feedback | Navigation enhancements | Prioritize active-tab return-to-top, browsing posts by family member, and previous/next daily-question navigation as separate enhancements. |
High - AI evaluation | Post QA unsupported or stale claims | Address the 84% result against the unchanged 85% target. Review the failed cases and rerun the documented evaluation after any change. |
High - Alpha follow-up | Short-utterance recognition/conversion failures | Investigate cases that fail before a draft is created. Verify actual recordings on physical devices; final-draft editing alone does not close this issue. |
Medium - Alpha follow-up | Summary length and playback speed | Compare shorter explanations and slower playback with intended users. Record the selected behavior and verification results; no corresponding completed change is established by the reviewed alpha record. |
High — Operational follow-up | Notification-registration errors | Establish the cause of the observed HTTP 500 responses and verify registration and delivery after any fix. |
High — Evidence follow-up | Stability measurements | Verify ANR and crash-free calculations, including source records, scope, numerators, and denominators.
Medium — Performance follow-up | Non-AI API latency | Investigate the reported p95 of 1,105 ms, identify slower endpoints, and repeat the measurement with documented filters. |
Medium — Workflow follow-up | Voice replies and tutorial interruptions | Verify edited voice-reply submission in the distributed clients, investigate tutorial interruption paths, and retest representative tasks. |
Lower / enhancement - Alpha follow-up | Keyword search and chronological photo browsing | Decide scope and priority separately from existing memory-search reliability and date-grouping corrections. |


For each closed item, record the relevant issue or PR, tested build, verification date, procedure, and outcome. Passing CI supports regression confidence but does not replace verification of a reported usability issue in the distributed application.


</details>

## 9. Final Verification and Deployment

<details>
<summary>View details</summary>



| Area | Status |
|---|---|
| Backend tests and migrations | **Passed in CI.** |
| Android unit/UI tests, lint, and build | **Passed in CI.** The Android lint, unit-test, instrumentation-build, and APK-build job succeeded. The emulator job completed **174 tests** successfully.  |
| Web module tests | The post-merge web module CI job passed **63 tests with zero failures**, including the shared comment-display and bug-report module checks. |
| Account creation and room joining | The Android emulator/integration CI job passed. |
| Posting and text comments | Direct beta telemetry recorded **25 successful post-save operations and 19 successful text-comment saves.** |
| Voice editing and submission | Implemented and merged on Android through [PR #92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) and on web through [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99). |
| Spoken Digest attribution | Author introductions were implemented and merged in [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98). Verification in the distributed application remains pending. |
| Feed date grouping | [Beta feedback record](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#feedback-and-fixes) records a December 7 post appearing under December 8. Reproduction and confirmation of the intended grouping rule remain pending. |
| Memory search/Post QA delivery and quality | Beta telemetry confirmed 16 memory-search result displays and four Post QA response displays. Live answer correctness was not assessed by this telemetry review. Offline quality evidence is reported separately in Section 6. |
| Notification registration/delivery | Automated checks passed. The cause of the two beta notification-registration HTTP 500 responses and live registration/delivery verification remain open. |
| Deployment of beta fixes | **Source integration confirmed:** [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) and [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) are merged, and the combined post-merge CI run passed. **Production deployment and distributed-client smoke testing remain pending verification.** |
| Problem-reporting accessibility | Web reporting was implemented and merged in [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99). Visibility and accessibility of the Android reporting menu in the distributed ONE Store build remain pending verification. |

### 9.1 Linked Implementation and Verification Evidence

Change | Pull request | Verification evidence and boundary
-- | -- | --
Editable Android voice replies and comment confirmation | [PR #92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) | Documented tests include test_voice_replies.py, ElderInlineReplyTest, UatPostInteractionsTest, and DailyQuestionTest.
Saved daily-answer confirmation | [PR #93](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/93) | Documented verification includes DailyQuestionTest.
Day layout and navigation | [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) | Documented verification includes DigestPostListTest and ScreenModesTest.
Tab restoration and keyboard dismissal | [PR #95](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/95) | Documented verification includes TabNavigationTest and MemoryKeyboardTest.
Android diagnostic reporting | [PR #96](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/96) | Documented verification includes test_bug_reports.py and BugReportTest. Production migration and reporting-menu visibility remain separate checks.
Supporting UI and error-message improvements | [PR #97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97) | The alpha follow-up record includes ApiFailureMessagesTest and developer-reported physical-device checks.
Spoken Digest attribution, Android comments, and counts | [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) | Included in the combined post-merge CI baseline. Distributed-client listening and cross-tab checks remain open.
Web comments, editable final voice replies, and reporting | [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) | The combined post-merge run passed all four configured jobs, including 63 web module tests and 174 Android instrumented tests.

Test reports: [Automated testing](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#2-unit-testing--integration-testing), [Alpha follow-up](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#changes-made-after-alpha-testing-and-before-the-beta-release), and [Beta results](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Testing-Documentation#8-beta-testing).

Combined verification: [Post-merge CI run](https://github.com/snuhcs-course/swpp-2026-project-team-12/actions/runs/49050719932) at commit 7272be2814fb4daab9171b7dee695aea870fab24.

These links provide implementation and regression evidence. They do not establish deployment of the same revision or closure of every reported usability issue. Dedicated issue records are not asserted where only a feedback record or PR has been verified.


</details>

## 10. Release Readiness Recommendation

<details>
<summary>View details</summary>


**Release decision: Go**

The team has decided to proceed with the planned TalkDock release based on successful automated checks, observed operation of core workflows during the beta, and the available evaluation results.

The reviewed iteration-5-demo snapshot, including merged PRs #98 and #99, passed all four configured CI jobs at commit 7272be2814fb4daab9171b7dee695aea870fab24. The post-merge run included 63 passing web module tests and 174 passing Android instrumented tests. Beta telemetry demonstrated successful posting, text commenting, family-memory search, and Post QA response delivery. The observed Post QA sample also exceeded the planned proportion of responses delivered within three seconds. These automated and beta results do not independently confirm production deployment of the merged changes.


### Limitations and Accepted Risks

- **Participant coverage:** The confirmed external beta involved three students, with team members contributing to their rooms. Independent use by older adults and sustained interaction within real families remain unvalidated.
- **Telemetry scope:** Six app instances were observed. Tester-only activity has not been fully separated from team usage or reinstall effects.
- **Stability evidence:** The poster reports a 0% session-based ANR rate and 100% crash-free users. Their underlying calculations remain pending verification. User-perceived ANR rate has not been established.
- **AI quality**: The documented offline evaluation met 16 of 17 predefined thresholds. Post QA's avoidance of stale or unsupported claims scored 84% against an 85% target and remains an accepted quality gap. The evaluation uses synthetic records and automated judging; the extent of human output verification remains pending. Successful beta response delivery does not establish factual accuracy in live use.
- **Performance:** The reported non-AI API p95 of 1,105 ms exceeds the poster-stated 500 ms target.
- **Operational verification:** Resolution of the observed notification-registration errors, production migration status, and recovery execution require confirmation.
- **Fix deployment:** [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) and [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) are merged and the combined post-merge CI run passed. Production deployment of the reviewed revision and distributed-client smoke testing remain pending verification. 

- **Tutorial completion:** Only 1/3 tutorial-starting app instances completed the tutorial (33.3%), below the 60% target. Interruption causes and usability with intended users remain unverified.

### Follow-up Priorities

Following release, the team will prioritize the P1 beta findings: spoken contributor identification, clearer account and family-room onboarding, and problem-reporting discoverability in the distributed Android build. P2 follow-ups cover Feed date grouping, consistent comment presentation and counts, and family-tree control spacing. Return-to-top behavior, browsing posts by family member, and previous-question navigation remain P3 enhancements.

Operational follow-ups include verifying stability calculations, investigating notification-registration errors and slower API requests, and confirming deployment and smoke testing of the changes merged through PRs #98 and #99. Verification should cover edited voice-reply submission, comment presentation and count updates, spoken contributor attribution, and web problem-report submission. Remaining AI-quality evidence and tutorial interruption paths also require review.

### 10.1 Privacy and Security Release-Risk Assessment

This assessment identifies privacy and security considerations relevant to release from the reviewed design, implementation, and test records. It is not a penetration-test result or certification that all security risks have been eliminated.

Area | Existing control or evidence | Residual risk and required follow-up
-- | -- | --
Private family content | The documented design requires authentication, room-scoped access, and separation of room-owned state. Automated regression checks provide supporting evidence. | Confirm the deployed configuration and cross-room access behavior. Passing general CI does not replace a dedicated review of every authorization path.
External AI and speech processing | AI explanations, transcription, and speech generation require configured external services. Prepared voice replies remain unpublished until explicit confirmation. | Verify that the user-facing processing notice accurately explains the data sent to providers. Complete and document retention and deletion rules across server, local storage, providers, and derived memory records.
User-submitted problem reports | Reports require an explicit description. Android screenshots are optional and off by default. Web reports omit screenshots and use controlled diagnostic context. | Descriptions and selected screenshots may contain private content. Restrict operator access and define retention and deletion rules. These submissions must not be described as content-free telemetry.
Routine telemetry | The reviewed analysis used aggregate metadata and did not retrieve family posts, comments, questions, transcripts, photos, or audio. | Verify that production event payloads continue to exclude family content and that access to analytics exports is appropriately restricted.
Browser and device-local data | Web draft/history storage is scoped to the matching account and family context, with account entries cleared on logout. | Shared-device exposure and local cleanup behavior require verification in the distributed clients. Local storage is not evidence of cross-device draft recovery or guaranteed deletion from every storage layer.
Service credentials and configuration | The alpha memory-search failure was traced to stale Neo4j credentials in server configuration and was reported restored after correction. | Keep credentials out of source code and diagnostic submissions. Verify deployment configuration and access restrictions; the earlier correction does not constitute a complete credential-management review.
Security assurance | Functional and regression evidence is available through the linked test documentation and CI. | A dedicated penetration-test result, complete retention/deletion verification, and a comprehensive production security sign-off were not established by the evidence reviewed for this report.

**Release implication**: The team's Go decision accepts these documented residual risks and evidence limitations. It must not be interpreted as confirmation that privacy obligations, production access controls, or security validation are complete. Verified exposure of private family content or unauthorized cross-room access would require immediate investigation and reconsideration of the release decision.


</details>

## 11. Outstanding Evidence

<details>
<summary>View details</summary>


| Item | Required clarification |
|---|---|
| ANR 0% | Source, numerator, session denominator, and eligibility |
| Crash-free users 100% | Source, affected-user count, active-user denominator |
| Non-AI p95 1,105 ms | Included requests, filters, percentile calculation |
| Mode usage 72/273 | Counting unit and reconciliation with direct extraction |
| Elder-mode completion 70% | Numerator/denominator, task definition, time window |
| Reply-within-24-hours 65% | Post counts, rooms, timestamps, team-reply inclusion |
| Offline AI scores | Dataset references, source revisions, model settings, judging procedures, and threshold comparisons are documented in Testing Documentation. Preserve the underlying run records and confirm the extent of human output review. Re-evaluate the Post QA metric that scored 84% against the 85% target after any corrective change. |
| Beta AI quality and ratings | No beta AI ratings were collected. Live answer correctness is not established by response-delivery telemetry. The extent of human review of offline AI outputs remains a separate verification item. |
| Fixes and final release checks | [PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) and [PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) merges and the combined post-merge CI result are confirmed. Deployment of that revision and distributed-client smoke testing remain pending verification. |
| Beta feedback closure | Verify the Android reporting-menu visibility and Feed date-grouping behavior left open in the beta feedback record. Record distributed-client checks for merged fixes and distinguish unresolved enhancements from completed changes. |


</details>

