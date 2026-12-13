# AI Collaboration Report – Iteration 4

[All reports](AI-Collaboration-Report) · [Prompt Log](Prompt-Log#iteration-4)

**Written by** Team 12<br>
**Contributors** Jeongah Hong, Junha Ham, Jangha Lee, Daehyeop Kim<br>
**Tools** OpenAI Codex (GPT-6.1 Sol for Jeongah, GPT-6 series for Daehyeop and Junha) and Claude Code (Opus 5.5 for Jangha)

## 1. Where AI Was Used

<details>
<summary>View scope and responsibilities</summary>

- **Jeongah Hong** used clickable prototypes to compare feed layouts before implementing the selected Android screens, comment navigation and scroll restoration.
- **Jangha Lee** used Claude Code to group nine user stories into six functional requirements, prepare the user acceptance testing (UAT) workbook and rehearse scenarios in an isolated emulator.
- **Daehyeop Kim** used Codex to trace 80 previously failed Post QA cases from a restored Neo4j backup and compare evidence rankings.
- **Junha Ham** worked with Codex on guided practice in the feed, composer and reply screens ([PR #68](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/68)) and follow-up fixes for signup, playback and replies ([PR #72](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/72) and [PR #73](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/73)).

**Where we did not use AI.** Jangha personally chose which scenarios to merge or remove and selected the accounts, posts and questions for the workbook. Jeongah and Junha made the final choices about screen layout, tutorial triggers and when recording should start.

</details>

## 2. Prompt History

<details>
<summary>View original inputs</summary>

[Iteration 4 prompt log](Prompt-Log#iteration-4) · The 19 supplied inputs cover the two interfaces, scenario review, ranking experiments and voice guidance. Junha’s requests below show how the team evaluated a tutorial while using the app.

</details>

## 3. What AI Did Well

<details>
<summary>View examples and evidence</summary>

- **UAT preparation.** Claude Code grouped repetitive scenarios for review. Jangha reduced the draft from 90 to 64 scenarios. Checking visible labels against Android code led to 57 cell corrections. The rehearsal covered 41 rows, with 38 passes and three marked N/A. The [formal acceptance results](Testing-Documentation#6-acceptance-testing) are reported separately.
- **Post QA.** In 73 of 80 failed cases, search had found the evidence but the shared limit dropped it. Allowing up to five facts and five episodes recovered evidence for 73 cases. Adding time information raised the count to 74. Combining BM25 and cosine relevance with time delivered the evidence in 77 cases. These counts measure what reached the answer model. Final answer accuracy requires a separate check.

</details>

## 4. Hallucinations and Errors

<details>
<summary>View errors and impact</summary>

- **Scenario order.** Some generated rejection tests followed successful signup or room changes that invalidated their starting conditions. Jangha caught the dependency while checking prerequisites. The team had to reorder the scenarios and update row references.
- **Mixed rankings.** The generated report assigned three watering questions missed by the cosine and time method to the run that also used BM25. Daehyeop rechecked the individual rankings and corrected the comparison.
- **Tutorial clutter.** A popup hid the controls. Moving guidance onto the actual screens still left a character, hand and long instructions competing for attention. Junha caught both problems during visual review, requiring another design pass.

</details>

## 5. Prompt Revisions

<details>
<summary>View before and after</summary>

**Junha Ham · Guided practice**

**Before**

> 실제 화면에서 어르신이 클릭하면서 튜토리얼을 진행하도록 하고 싶은데, 어떻게 할까?

**After**

> 손가락과 캐릭터, 줄글이 같이 나오니까 가독성이 떨어져.

**Why it helped.** The first request placed practice on real screens. The second identified which cues were competing. Touch and typing animations with spoken guidance let users follow the action while keeping the controls visible.

</details>

## 6. Manual Fixes and Why

<details>
<summary>View human review and edits</summary>

Jangha checked the actual button labels and scenario dependencies himself because each test inherited state from earlier steps. Daehyeop chose equal weights for time and relevance and checked the top twenty candidates of each type. Junha chose a button press to start recording so the user controlled the microphone. The notes document these decisions without identifying a handwritten code patch.

</details>

## 7. Takeaway

<details>
<summary>View team takeaway</summary>

Rehearse scenarios in execution order. Keep the ranking configuration beside each missed case and report rehearsal results separately from formal UAT.

</details>
