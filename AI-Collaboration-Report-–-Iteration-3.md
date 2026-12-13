# AI Collaboration Report – Iteration 3

[All reports](AI-Collaboration-Report) · [Prompt Log](Prompt-Log#iteration-3)

**Written by** Team 12<br>
**Contributors** Jeongah Hong, Junha Ham, Jangha Lee, Daehyeop Kim<br>
**Tools** OpenAI Codex (Jeongah, Junha, Daehyeop) and Claude Code (Jangha)

## 1. Where AI Was Used

<details>
<summary>View scope and responsibilities</summary>

- **Jeongah Hong** built interactive prototypes of the standard and older-adult interfaces. Browser tests exercised scrolling, comments and onboarding.
- **Junha Ham** aligned photos, questions, answers and evidence IDs in the Post QA testbed. He used Codex to compare evidence selection methods and save results for each run.
- **Jangha Lee** used Claude Code for account-level voice selection ([PR #38](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/38) and [PR #40](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/40)), shared prompts in `backend/integrations/ai/prompts.py` ([PR #39](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/39)) and a five-member family testbed.
- **Daehyeop Kim** used Codex to refine Android layouts, trace Graphiti retrieval and group Daily Digest entries by author.

**Where we did not use AI.** We chose the evaluation thresholds and final visual designs ourselves. Jeongah drew the intended main screen. Daehyeop marked the areas to change on screenshots and selected the final design from twelve font combinations.

</details>

## 2. Prompt History

<details>
<summary>View original inputs</summary>

[Iteration 3 prompt log](Prompt-Log#iteration-3) · Jangha’s entries come from five archived Claude Code sessions from October 26 to November 5. The other contributors supplied notes on prototypes, controlled comparisons, retrieval and digest formatting.

</details>

## 3. What AI Did Well

<details>
<summary>View examples and evidence</summary>

- **Lost evidence.** In `post_flow.py`, Claude Code traced a drop in evidence recall from 97.5% to 64% to `select_budget`. Facts came first and could take all five slots before the selector reached direct episode hits. Comparing candidates before and after selection showed where relevant posts disappeared.
- **Failed searches.** All 100 Post QA cases returned `SearchUnavailable`. The installed `graphiti-core` version, 0.30.2, rejected `query_vector`. After updating to the pinned 0.31.1, a search check succeeded. The affected cases still required a rerun. This check separated a dependency failure from a retrieval error. Until the worker could issue a valid query, the failed cases told us nothing about ranking quality.

</details>

## 4. Hallucinations and Errors

<details>
<summary>View errors and impact</summary>

- **Conflicting evaluation rules.** A 3.5% summary pass rate led Jangha to compare the judge with the application prompt. The generated checks imposed a sentence limit the prompt explicitly left open and penalized cautious Korean phrasing. The team revised the rules and ran another round of judge calls on the same outputs. Rescoring alone says nothing about whether the model improved.
- **Git operation.** Jangha meant to fetch PR #63 for comparison. His request used “push,” and the agent produced an unintended [merge commit](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/73fd5c6) with a change to `client/build.gradle.kts`. Reviewing the diff exposed the extra change. Cleanup and a narrower instruction were necessary.

</details>

## 5. Prompt Revisions

<details>
<summary>View before and after</summary>

**Jangha Lee · Voice preferences**

**Before**

> 지금은 TTS의 voice id가 하나로 고정되어 있는데, 이거를 둘 중에 하나로 선택 가능하게 하려고 해. 현재 구현상에서 수정할 지점을 backend/frontend 나눠서 설명해줄 수 있어?

**After**

> 계정별로 저장하는게 좋을 것 같아요. 그 방식으로 구현 해줄래요?

**Why it helped.** The first question identified the components involved. The follow-up specified who owns the preference. Saving it per account gave the client and backend a common rule for loading the selected voice.

</details>

## 6. Manual Fixes and Why

<details>
<summary>View human review and edits</summary>

Jangha entered the voice catalog values and adjusted the evaluation thresholds by hand. In the shared prompts he switched to triple-quoted strings and removed `.strip()` because making that small edit was faster than explaining it. Junha checked captions and supplied informal family examples when the generated posts sounded like descriptions.

</details>

## 7. Takeaway

<details>
<summary>View team takeaway</summary>

Check the judge against the feature prompt before a run. Save candidates before and after selection so a missing answer can be traced to the right stage.

</details>
