# AI Collaboration Report – Iteration 5

[All reports](AI-Collaboration-Report) · [Prompt Log](Prompt-Log#iteration-5)

**Written by** Team 12<br>
**Contributors** Jeongah Hong, Junha Ham, Jangha Lee, Daehyeop Kim<br>
**Tools** OpenAI Codex (GPT-6.1 Sol for Jeongah, Daehyeop and Jangha, GPT-6.2 Astra for Junha)

## 1. Where AI Was Used

<details>
<summary>View scope and responsibilities</summary>

- **Jeongah Hong** used alpha feedback to revise the Android comment composer, Today’s Stories and navigation after leaving Settings. Codex also helped investigate failing UI tests.
- **Junha Ham** worked on editable voice comments, emoji, save confirmation and Today’s Question ([PR #92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) and [PR #93](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/93)). He used Codex to compare the requirements wiki with the implementation.
- **Daehyeop Kim** automated family-room memory workers, linked request and job logs, and built monitoring for worker recovery and standby replication.
- **Jangha Lee** used Codex to review Android date selection, keyboard dismissal, story thumbnails and button spacing.

**Where we did not use AI.** We reserved the choice of alpha feedback to implement and the final visual review for the team. Junha kept the existing UAT criteria fixed. Daehyeop selected the analysis window and decided which data to replicate.

</details>

## 2. Prompt History

<details>
<summary>View original inputs</summary>

[Iteration 5 prompt log](Prompt-Log#iteration-5) · The log includes the team’s original requests for Android changes, PR separation, UAT documentation and server operations. Jeongah’s follow-up below names the exact label an older adult should see.

</details>

## 3. What AI Did Well

<details>
<summary>View examples and evidence</summary>

- **Voice replies.** Codex helped carry edits to recognized speech through preview and submission. The team checked that the same text reached both steps and that a failed save preserved the draft.
- **Navigation.** Review of [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94) and [PR #95](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/95) identified cases where selecting a room again or recreating the selection screen could return the user to Home. These cases gave reviewers specific paths to reproduce.
- **Alpha traffic.** From 15:30 to 17:00 on November 30, the team analyzed 662 API requests. Overall p95 response time was about 1.45 seconds, yet all 19 Memory Search requests returned HTTP 503. Breaking the logs down by endpoint exposed a service failure that the overall latency figure could hide.

</details>

## 4. Hallucinations and Errors

<details>
<summary>View errors and impact</summary>

- **Frozen acceptance criteria.** The first wiki draft suggested changing acceptance criteria to match the latest UI. Junha checked the course freeze requirement. The team had to separate the UI documentation from the existing user stories and cover the changes with regression tests.
- **Stale test build.** A local check of PR #95 could not load the test classes. Rebuilding and reinstalling from current source took an extra test cycle. Seven checks then ran, including two that reproduced navigation failures.
- **Runtime configuration.** Memory Search still failed after the Neo4j configuration changed. An older shell variable overrode the new file value. The team traced the mismatch and documented how to clear the variable and restart the API.

</details>

## 5. Prompt Revisions

<details>
<summary>View before and after</summary>

**Jeongah Hong · Today’s Stories**

**Before**

> 사진이 위에 보이고 그 아래에 이야기 읽기/듣기가 나오도록 해줘

**After**

> 어르신 하루에서도 ‘글로 읽기’를 ‘오늘 이야기 보기’로 바꿔줘

**Why it helped.** The layout request fixed the order of the photo and actions. The follow-up gave reviewers a precise Korean label to check across both display modes.

</details>

## 6. Manual Fixes and Why

<details>
<summary>View human review and edits</summary>

Jeongah and Jangha checked keyboard behavior on Android because the in-app dismissal button behaved differently across configurations. Junha chose a three-second confirmation and separate PRs for comments and daily answers. Daehyeop retained Waitress and limited periodic replication to SQLite and media because the team could rebuild Neo4j during recovery. Contributors recorded these decisions without identifying a handwritten code fix.

</details>

## 7. Takeaway

<details>
<summary>View team takeaway</summary>

Install a fresh build before diagnosing test failures. Check availability for each endpoint alongside latency and preserve the acceptance criteria used in earlier runs.

</details>
