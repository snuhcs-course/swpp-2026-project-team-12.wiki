# AI Collaboration Report – Iteration 1

[All reports](AI-Collaboration-Report) · [Prompt Log](Prompt-Log#iteration-1)

**Written by** Junha Ham<br>
**Contributors** Jeongah Hong, Junha Ham, Jangha Lee, Daehyeop Kim<br>
**Tools** OpenAI Codex (GPT-6 Sol for design) and ChatGPT (gpt-6-astra-wm, gpt-5.6-terra-wm)

## 1. Where AI Was Used

<details>
<summary>View scope and responsibilities</summary>

- **Junha Ham** used AI for the Android and Django prototype, wireframes, requirements and shared testing instructions. The earlier prototype is recorded in `DaehyeopKim/SWPP_team12` at `7c59855`.
- **Daehyeop Kim** used Codex to move the backend into the public repository in stages. Work covered accounts, families, posts, replies, digests, speech integrations and tests in `backend/developer/test_codes`.
- **Jeongah Hong** supplied the requirements and available source files for a first draft of the architecture, data model, API and workflow diagrams in `design.md`.
- **Jangha Lee** used ChatGPT to compare evaluation criteria and candidate datasets for Korean speech recognition and synthesis.

**Where we did not use AI.** We chose product behavior and test materials ourselves. Daehyeop explicitly reserved staging, committing and pushing for his own review. No contributor reported setting aside an entire implementation task for unaided work.

</details>

## 2. Prompt History

<details>
<summary>View original inputs</summary>

[Iteration 1 prompt log](Prompt-Log#iteration-1) · Junha’s scope clarification appears below. The log also includes Daehyeop’s staged port request, Jeongah’s design inputs and Jangha’s speech research questions. It identifies excerpts and shortened records.

</details>

## 3. What AI Did Well

<details>
<summary>View examples and evidence</summary>

- **Voice-reply tests.** Codex checked that preparing a draft creates no comment and sending it twice creates only one. See [`test_voice_replies.py`, L95–127](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L95).
- **Integration report.** Codex built `grandma_report.html` with two photo posts, viewer-relative explanations, text/voice comments, the recording, and Daily Digest. Daehyeop’s transcript records a successful live rerun. [The implementation starts at L129](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L129).
- **Evaluation planning.** Jangha’s survey separated STT transcription errors from LLM rewriting errors and provider latency from end-to-end delay. The survey informed the evaluation plan.

The combined report let a reviewer follow one family interaction from the original photos through the viewer’s explanation and reply to the daily summary. That made it possible to check whether the same two posts appeared across the flow.

</details>

## 4. Hallucinations and Errors

<details>
<summary>View errors and impact</summary>

- **Incorrect ordering assumption.** An AI-written Digest test expected chronological order although the API returned newest first. The live test failed despite including both posts. Codex changed the assertion to [`assertCountEqual`, L193](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L193). The failed run required a patch and a rerun.

The test had confused two requirements. It needed to verify which posts appeared in the digest. Requiring a particular order made a correct response fail. Comparing the collections still catches a missing or duplicated post.

The design draft also inferred fields from incomplete source files. The review notes identify no specific false field, so those inferences remained unverified.

</details>

## 5. Prompt Revisions

<details>
<summary>View before and after</summary>

**Junha Ham · Requirements review**

**Before**

> R&S 초안에 대해서 현재까지의 Proposal과 비교 검토 부탁해.

**After**

> TTS/STT 모델명까지 구체적으로 쓰는건 Specification의 이후 영역이니까, 현재는 고려할 필요가 없다.

**Why it helped.** The first request left the level of technical detail open. The clarification gave the reviewer a concrete boundary. Check whether the proposed features meet the requirements and leave the choice of speech models for a later decision.

</details>

## 6. Manual Fixes and Why

<details>
<summary>View human review and edits</summary>

Codex corrected the assertion. No one reported a handwritten code fix. The team decided what the test should guarantee, selected the source files for the design review and checked the changes before committing. Those decisions depended on the intended behavior of the product, which the generated test had assumed incorrectly.

</details>

## 7. Takeaway

<details>
<summary>View team takeaway</summary>

Give the assistant a specific source revision and state which behaviors the test must guarantee. Record who reviewed the result and who made each correction.

</details>
