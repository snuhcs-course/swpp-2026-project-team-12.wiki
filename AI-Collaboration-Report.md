# Team 12 AI Collaboration Report

# Iteration 1

**Written by:** Junha Ham | **Contributors:** Junha Ham, Daehyeop Kim, Jeongah Hong, Jangha Lee  
**Tools used:** OpenAI Codex (GPT 6 sol recorded for Design); ChatGPT (export labels: `gpt-6-astra-wm`, `gpt-5.6-terra-wm`).

## 1. Where AI Was Used

- **Prototype and Requirements&Specifications— Junha Ham:** Android/Django prototype, color wireframes, requirements, and shared testing instructions. Earlier prototype: `DaehyeopKim/SWPP_team12`, commit `7c59855`.
- **Backend port and tests — Daehyeop Kim:** `backend/apps/accounts`, `families`, `posts`, `replies`, `digests`, AI/speech integrations, and `backend/developer/test_codes`. Human review preceded Git operations.
- **Design Documentation — Jeongah Hong:** `design.md` architecture, data-model, API, and workflow diagrams, using supplied R&S and source files.
- **Speech-model research — Jangha Lee:** ChatGPT survey of Korean STT/TTS evaluation criteria and candidate speech datasets.
- **Not used:** No deliberately AI-free implementation task was reported. Humans chose product behavior and test materials, reviewed changes, and managed commits. Runtime AI services are separate from the coding assistant.

## 2. Prompt History

**[Daehyeop Kim— staged backend port, complete request]**

> 지금 private에서 코드를 리팩토링 잘 해서 git 브랜치 및 커밋 잘 정리해서 '설정·모델·마이그레이션 → 가족 가입·인증 → 게시물·댓글 → AI·음성 → 요약·스케줄러 → Android 공통 코드와 화면 → 문서' 순서로 public으로 옮기려고 해. commit 깔끔하게 관리해야하니까 각 기능들 만들때 이후 기능들의 확장성을 고려한 코드로 옮겨야해. git add 및 commit, push는 너가 쓴 코드 읽어보고 내가 할 거야. 먼저 '설정·모델·마이그레이션' 만 진행해줘

**[Jeongah Hong — scope and evidence, as recorded in shortened history]**

> Design Documentation guideline에 맞춰 design.md를 작성하려고 해. 내가 작성된 Requirements & Specifications 문서와 현재 구현된 code files를 보내줄 테니, 이를 바탕으로 Iteration 1 수준의 design.md 초안을 작성해줘. 실제 자료에서 확인할 수 있는 구현 내용과 기술만 반영하고, 확인하기 어려운 부분이나 추가로 필요한 파일이 있다면 알려줘.

**[Jangha Lee, September 30 — speech-model survey, verbatim excerpt]**

> 혹시 이 프로그램에서 TTS/STT 모델을 어떤거 써야할지 고려중입니다.
>
> 확인할 내용:
>
> 이름과 가족 관계를 제대로 사용하는지
>
> 사진이나 글에 없는 사실을 추가하는지
>
> 답장을 바꾸면서 원래 의미가 달라지는지
>
> 한국어 TTS를 듣고 이해하기 쉬운지
>
> STT 결과가 답장에 사용할 만한지
>
> 응답 시간과 비용이 어느 정도인지
>
> 이것들 고려해서 한번 서베이 해줄래요?

Full prompts and source notes: [Prompt Log – Iteration 1](Prompt-Log#iteration-1).

## 3. What AI Did Well

- **Voice-reply tests:** Checked that preparing a draft creates no comment and sending it twice creates only one. Evidence: [`test_voice_replies.py`, L95–127](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L95).
- **Visible integration results:** Built `grandma_report.html` with two photo posts, viewer-relative explanations, text/voice comments, the recording, and Daily Digest. Daehyeop’s transcript records a successful live rerun; [the implementation starts at L129](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L129). This report did not rerun the external APIs.
- **Evaluation planning:** Jangha’s survey separated STT transcription errors from LLM rewriting errors and provider latency from end-to-end delay. This was research guidance, not a measured model benchmark.
- **Design draft:** Organized the supplied materials into architecture, data-model, API, and workflow diagrams. Time savings were not measured.

## 4. Hallucinations / Errors

- **Incorrect ordering assumption:** An AI-written Digest test expected chronological order although the API returned newest first. The live test failed despite including both posts. Codex changed the assertion to [`assertCountEqual`, L193](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L193). Cost: a failed run, patch, and rerun; time unrecorded.
- **Unverified ERD details:** Partial source access led to inferred fields in the Design draft. The notes identify no specific false field. Compare these with the submission models.

## 5. Prompt Revisions

**Junha Ham — R&S scope**

- **Before, complete request:** “R&S 초안에 대해서 현재까지의 Proposal과 비교 검토 부탁해.”
- **After, later clarification:** “TTS/STT 모델명까지 구체적으로 쓰는건 Specification의 이후 영역이니까, 현재는 고려할 필요가 없다.”
- **Why it helped:** Kept the R&S review focused on alignment with the Proposal and excluded TTS/STT model selection from the current review.

## 6. Manual Fixes and Why

- **Manual code fixes:** None reported. Codex applied the corrections above; human review and configuration are not counted as handwritten code fixes.
- **Human responsibility:** Team members selected source files, decided feature scope, reviewed output, and retained control over commits.
- **Attribution still needed:** No AI tool/date/reviewer comments were found in the reviewed course source at `cb193071`. Contributors must add accurate markers and link them from the report before submission.

## 7. Takeaway for Iteration 2

- Record the prompt, reviewer, test result, and any manual edit with each adopted feature.
- Supply target files and a shared repository commit before requesting documentation or cross-file changes.

----------------
# Iteration 2

**Written by:** Jeongah Hong | **Contributors:** Jeongah Hong, Daehyeop Kim, Jangha Lee, Junha Ham
**Tools used:** OpenAI Codex(gpt-5.6-sol, gpt-5.6-terra)

## 1. Where AI Was Used

- **Android UI and review fixes — Jeongah Hong:** Recording controls, posting feedback, feed refresh, photo presentation, and review-driven fixes; relevant files include `MainActivity.kt`, `PhotoCarousel.kt`, `ViewportPhotoLoader.kt`, and `TodakSuccessView.kt`.
- **Code and Graphiti understanding — Daehyeop Kim:** Code writing, document wording, and questions about unfamiliar Graphiti behavior, including episode ingestion in `construction_graphiti.py`.
- **Family-memory QA and speech tests - Jangha Lee:** Configuration, events, images, loading, evaluation and visualization in testbed/family-memory-qa.
- **AI evaluation planning - Junha Ham:** Request scaled family-memory datasets, Full history/graphiti comparisons, and analysis of answer quality, evidence retrieval.
- **Not used — Daehyeop Kim:** Independently reading Graphiti functions and construction/search flows to align his understanding with the implementation; manually managing Git to keep commit history clean.

## 2. Prompt History

Available input prompts are recorded in the
[Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Prompt-Log).
Original wording and typos are preserved.

## 3. What AI Did Well

- **UI behavior:** Helped implement one recording control and separate waiting/success feedback. In the reviewed code, the [waiting overlay is removed](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/MainActivity.kt#L254) before the completion callback, and a [separate success overlay](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/MainActivity.kt#L288) handles confirmation.
- **Graphiti explanation:** Distinguished reading up to 100 posts from combining them into one episode. The [construction loop](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/construction_workers.py#L53) supports the explanation: it adds each post separately. The supplied bulk-ingestion advice provides a comparison to investigate, not a measured speedup. Time savings were unrecorded.
- **Testbed and viewer comparison:** Reusable family/event configurations support evaluation. 

## 4. Hallucinations / Errors

- **Overlapping feedback:** Jeongah visually found waiting text overlapping the celebratory animation. She requested waiting first and celebration after successful upload. Cost: another UI revision; time unrecorded.
- **Reported lifecycle mismatch:** Daehyeop identified per-request Graphiti creation by reading the code. The [reviewed search worker](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/searching_workers.py#L34) has request-scoped creation and cleanup. His original failure exchange, intended lifecycle, corrective diff, and cost are missing. This allocation pattern alone does not establish a bug across event loops; the concern remains unverified rather than recorded as fixed.
- **Premature diagnosis:** Jangha found codex initially prioritizing model/tier problems. Subsequent traceback-based diagnosis identified a placeholder API key and HTTP 401. Cost: another log exchange and environment check; time unrecorded.

## 5. Prompt Revisions

**Jeongah Hong — posting feedback timing**

**Before, original request text:**

> 그리고 댓글 남기거나 글올리면 여기서 두번째 손주가 기뻐하는 애니메이션이 잠깐 화면 중앙에 떴으면 좋겠어. 그 로딩하는 시간동안! 지금은 로딩할 때 세번째가 뜨잖아. 근데 댓글이나 글 올린 경우에만 그렇게! 

**After, original follow-up text:**

> 흠.. 그럼 잠시만 기다려주세요~ 이거가 나오고 업로드가 완료되면 저 손주가 기뻐하는 애니메이션이 나오면서 글 업로드가 완료됐어요 / 댓글을 달았어요! 이런 멘트가 나오는 건 어때? 지금은 잠시만 기다려주세요랑 저 기뻐하는 애니메이션이 겹쳐서 잘 안보여.

- **Why it helped:** Specified the transition from waiting to successful completion, replacing an ambiguous request to celebrate during loading. J02/J03 in the prompt log preserve the same inputs and attachment context.

**Junha Ham — separating evaluation responsibilities**

- **Before (request summary):** Evaluate and improve the existing Post Summary prompt using normal and edge cases.
- **After (follow-up summary):** Evaluate basic summaries and follow-up questions separately, then distinguish retrieval evidence coverage from final-answer completeness.
- **Why this refinement matters:** It separates factual summarization, family-memory retrieval and answer generation, making failures easier to investigate. Measured improvement requires the corresponding experiment results.

## 6. Manual Fixes and Why

- **Human-applied changes:** Daehyeop reported manual inspection, with no specific handwritten correction supplied.
- **Attribution:** Agent-applied corrections are not counted as human rewrites. Under v1.1, all AI-generated code does not require marking; a short nearby comment is appropriate when it helps locate a manual fix discussed here.
- **Human decisions:** Chose summary tone/relationship wording and PR base/merge decisions. Codex applied tests, testbed changes and STT extraction.

## 7. Takeaway for Iteration 3

- Record tool/model, original inputs, failure evidence, and manual-edit reasons alongside each adopted change.
- Review the full relevant sessions before finalizing team findings; check resource lifetimes and UI transitions against the code.
