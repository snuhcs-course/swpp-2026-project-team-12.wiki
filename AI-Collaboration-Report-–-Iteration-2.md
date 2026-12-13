# AI Collaboration Report – Iteration 2

[All reports](AI-Collaboration-Report) · [Prompt Log](Prompt-Log#iteration-2)

**Written by** Jeongah Hong<br>
**Contributors** Jeongah Hong, Junha Ham, Jangha Lee, Daehyeop Kim<br>
**Tools** OpenAI Codex (gpt-5.6-sol, gpt-5.6-terra)

## 1. Where AI Was Used

<details>
<summary>View scope and responsibilities</summary>

- **Jeongah Hong** worked with Codex on recording controls, posting feedback, feed refresh and photo display in `MainActivity.kt`, `PhotoCarousel.kt`, `ViewportPhotoLoader.kt` and `TodakSuccessView.kt`.
- **Daehyeop Kim** asked for help tracing Graphiti ingestion through `construction_graphiti.py` and the background workers.
- **Jangha Lee** used Codex to prepare family events, images, loading scripts and visualizations for the family memory and speech tests.
- **Junha Ham** requested datasets of different sizes and comparisons of Full History and Graphiti, including answer quality and retrieval coverage.

**Where we did not use AI.** Daehyeop independently read the construction and search functions to check the explanation against the implementation. He also managed Git operations himself to control the order and scope of commits.

</details>

## 2. Prompt History

<details>
<summary>View original inputs</summary>

[Iteration 2 prompt log](Prompt-Log#iteration-2) · The log includes the original recording and posting requests, questions about bulk ingestion and requests for evaluation cases. Jeongah’s two messages below show how the UI requirement changed after visual review.

</details>

## 3. What AI Did Well

<details>
<summary>View examples and evidence</summary>

- **UI behavior.** Helped implement one recording control and separate waiting/success feedback. In the reviewed code, the [waiting overlay is removed](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/MainActivity.kt#L254) before the completion callback, and a [separate success overlay](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/MainActivity.kt#L288) handles confirmation.
- **Graphiti explanation.** Distinguished reading up to 100 posts from combining them into one episode. The [construction loop](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/construction_workers.py#L53) shows that the worker adds each post separately. The team had no timing results for bulk ingestion.

Reusable family and event configurations let the team ask how two viewers would interpret the same post. Keeping the post fixed made it easier to inspect which details depended on the viewer’s relationship to the author.

</details>

## 4. Hallucinations and Errors

<details>
<summary>View errors and impact</summary>

- **Posting feedback.** Jeongah saw the waiting text overlap the celebration. The first version followed the instruction to animate during loading, but the two messages competed for space and suggested success before the upload finished. Fixing this required another UI revision.
- **Authentication.** Codex first suspected the model or service tier. Jangha supplied the traceback, which showed HTTP 401 and a placeholder API key. The diagnosis took another exchange and an environment check.
- **Graphiti lifetime.** Daehyeop flagged per-request creation in the [reviewed search worker](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/searching_workers.py#L34). The worker also performs cleanup. The team could verify that allocation pattern, but had no reproducer showing it caused an event-loop failure.

</details>

## 5. Prompt Revisions

<details>
<summary>View before and after</summary>

**Jeongah Hong · Posting feedback**

**Before**

> 그리고 댓글 남기거나 글올리면 여기서 두번째 손주가 기뻐하는 애니메이션이 잠깐 화면 중앙에 떴으면 좋겠어. 그 로딩하는 시간동안! 지금은 로딩할 때 세번째가 뜨잖아. 근데 댓글이나 글 올린 경우에만 그렇게!

**After**

> 흠.. 그럼 잠시만 기다려주세요~ 이거가 나오고 업로드가 완료되면 저 손주가 기뻐하는 애니메이션이 나오면서 글 업로드가 완료됐어요 / 댓글을 달았어요! 이런 멘트가 나오는 건 어때? 지금은 잠시만 기다려주세요랑 저 기뻐하는 애니메이션이 겹쳐서 잘 안보여.

**Why it helped.** The revision tied each message to a specific event. Waiting begins when the user sends a post or comment. The success animation starts only when the upload finishes. A reviewer can check the transition by watching a slow upload.

</details>

## 6. Manual Fixes and Why

<details>
<summary>View human review and edits</summary>

Daehyeop inspected the worker code himself because the explanation depended on how resources were created and released. The team chose the wording for family relationships and the tone of summaries, then made the PR base and merge decisions. Codex applied the testbed and speech extraction changes. Contributors reported no handwritten code correction.

</details>

## 7. Takeaway

<details>
<summary>View team takeaway</summary>

Review loading and success states separately on screen. Ask for the traceback before changing model settings, and verify resource lifetimes against the worker code.

</details>
