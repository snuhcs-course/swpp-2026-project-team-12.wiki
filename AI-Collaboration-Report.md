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

- **Why it helped:** Specified the transition from waiting to successful completion, replacing an ambiguous request to celebrate during loading.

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

# Iteration 3

**Written by:** Team 12 | **Contributors:** Jeongah Hong, Junha Ham, Jangha Lee, Daehyeop Kim  
**Tools used:** ChatGPT Codex (Jeongah, Junha, Daehyeop); Claude Code (Jangha).

## 1. Where AI Was Used

- **UI prototypes — Jeongah Hong:** Built shareable HTML/CSS/JavaScript mockups to compare the standard and older-user interfaces, including scrolling, text and voice comments, and bot-assisted onboarding. Used automated browser tests to check the main interactions.
- **Testbed and Post QA experiments — Junha Ham:** Reworked MemoryQA photos into family posts, aligned questions, answers, evidence post IDs, and the Fact Catalog, and built runners to compare evidence-selection methods. Collected accuracy, evidence coverage, token use, latency, and failure cases.
- **TTS and prompt configuration — Jangha Lee:** Implemented account-level voice selection, a centrally managed voice catalog, and voice samples (PRs #38 and #40). Consolidated prompts in `backend/integrations/ai/prompts.py` and added model configuration by feature group (PR #39).
- **UI and feature evaluation — Jangha Lee:** Updated family-room identification, calendar navigation, colors, memory-search layout, and photo downsampling. Refactored the feature testbed around a five-member family with 100 posts and LLM-judge evaluation, and investigated AndroidTest failures. Relevant commits include [`cd9ee31`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/cd9ee31) and [`da8f0ac`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/da8f0ac).
- **Android UI and AI integration — Daehyeop Kim:** Refined layouts, fonts, colors, loading animations, and device-dependent post sizing. Used Codex to improve Graphiti evidence selection and daily digests, and to assist with tests, APK builds, PR descriptions, and wiki documentation.
- **Work retained by humans:** Product and design choices, evaluation thresholds, final visual review, and Git decisions. Jangha normally performed commits, pushes, and PR creation himself; an unintended Git operation is recorded below.

## 2. Prompt History

Representative inputs are recorded in [Prompt Log – Iteration 3](Prompt-Log#iteration-3), preserving their original wording and typos. Jangha's entries were selected from five archived Claude Code sessions covering **October 26–November 5 KST**; the other contributors' entries come from the supplied team notes. Automated task notifications and IDE metadata are omitted.

The selected requests cover UI simplification and onboarding, fixed-condition experiment comparisons, TTS selection, centralized prompts, feature evaluation, retrieval diagnosis, and author-grouped daily digests.

## 3. What AI Did Well

- **Interactive UI exploration — Jeongah:** Turned natural-language requirements into clickable prototypes and incorporated repeated layout and navigation changes. This made alternative screens easier to share and compare; time savings were not measured.
- **Repeatable experiments — Junha:** Wrote repeated-call, result-saving, and metric-aggregation code. Comparing failed answers with their actual evidence helped distinguish missing search candidates from problems in the final evidence-selection step.
- **Retrieval diagnosis — Jangha:** Traced Post QA failures to `select_budget` in `post_flow.py`. Facts appeared before direct episode hits and could fill the five-item budget, excluding newer posts before answer generation. The session analysis reported **97.5% raw evidence recall versus 64% after selection**. Jangha estimated that finding this manually could have taken more than half a day; this was an estimate, not a measured saving.
- **Environment diagnosis — Jangha:** Identified that all 100 Post QA cases had failed with `SearchUnavailable` because the local environment had `graphiti-core` **0.30.2**, while requirements pinned **0.31.1**. The older version rejected the `query_vector` argument. The session records an environment update, a successful search check, and a request to rerun the affected cases.
- **Asset and visual checks — Jangha:** Flagged the deletion of `td_art_grandmother.png` in [`fe37e14`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/fe37e14), prompting restoration of an asset still used by the family-room screen. Emulator screenshots also helped compare changes and prepare PR figures.
- **Changes across multiple components — Daehyeop:** Followed the search, digest, and family-relationship display flows across files, and combined implementation work with tests and documentation. Emulator output made UI changes easier to assess.

## 4. Hallucinations / Errors

- **Help did not match the intended interaction — Jeongah:** The initial help design emphasized reading explanations, while she wanted users to learn through actual operations. Visual review and concrete examples exposed the mismatch and led to another prototype revision; time was not recorded.
- **Runtime Post QA hallucinations — Junha:** The evaluated model attributed a blue sweater to Sunhee despite a correction identifying Sujin as its owner. It also turned a plan that Sujin would read a borrowed book over the weekend into a claim that she was currently reading it. These were errors by the evaluated application model, rather than claims made by the coding assistant.
- **Evaluation rules contradicted the application prompt — Jangha:** AI-generated summary checks imposed a sentence limit even though the prompt explicitly allowed unrestricted length. The judge also rejected cautious interpretations such as “~같아요” too strictly. An unusually low **3.5% summary pass rate** prompted review. The criteria were revised and existing outputs were rescored once using judge calls; that change alone does not demonstrate an improvement in the application model.
- **Push/pull ambiguity caused an unintended Git operation — Jangha:** The request “PR 63 push 해서 비교” was intended to mean pulling the PR for comparison. The session instead produced an unintended merge commit, [`73fd5c6`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/73fd5c6), and included an unwanted `client/build.gradle.kts` change. Follow-up requests clarified pull versus push and restricted further work to the Android test; cleanup was required.
- **Color changes exceeded the intended scope — Daehyeop:** Codex interpreted a white-background request as permission to change the overall palette. Screenshot review showed the mismatch, and a narrower follow-up clarified that the current colors should be retained. This was a requirements interpretation error; its cost was another UI revision, with no measured duration.

## 5. Prompt Revisions

**Jeongah Hong — interactive onboarding and return navigation**

- **Before (reported behavior):** Help mainly presented explanations, and closing the comment screen returned to the news list.
- **After (revision summary):** Teach through guided operations, allow users to reopen the tutorial from Help, and return from comments to the same post and scroll position.
- **Why it helped:** Specified how users learn the interface and continue reading without losing their place.

**Junha Ham — isolate the experiment and freeze its conditions**

- **Before (request summary):** Find the cause of missing evidence, modify the code, and test again.
- **After (contributor-supplied input):** “공유 앱 코드는 변경하지 말고, 별도 실험 환경에 기존 방식·번갈아 선택·reranker 비교 코드를 준비해줘.” A follow-up kept the evaluation set and scoring rules unchanged for a preliminary 60-case comparison.
- **Why it helped:** Protected shared work and made the evidence-selection method the intended comparison variable.

**Jangha Lee — broaden STT retrieval beyond names**

- **Before (reported instruction):** Search only when a name appeared inconsistent with the input.
- **After (original input):** “이름 뿐만 아니라 틀려보이는 단어가 있거나 생소한 단어가 있으면 참고하라 하는게 낫지 않을까요?”
- **Why it helped:** Addressed cases where STT never invoked search and extended correction to other possibly misheard words. Jangha also requested additional cases and another evaluation run.

**Daehyeop Kim — limit the palette change**

- **Before (contributor-supplied input):** “배경은 그냥 흰색인 게 예쁜듯? 나머지 부분들도 그거에 맞춰서 색 조합 맞춰봐.”
- **After (contributor-supplied input):** “색감은 지금 유지하되, 배경만 하얀색으로. 그리고 나머지도 적당히 잘 어울리게 바꾸라는 말이었음.”
- **Why it helped:** Made the preserved design and the requested change explicit.

## 6. Manual Fixes and Why

- **Jeongah:** Drew and supplied the intended main screen, then reviewed buttons, wording, navigation, and scroll restoration. These were human design inputs and review decisions; the supplied notes do not identify handwritten implementation fixes.
- **Junha:** Reviewed captions that sounded like explanations and supplied examples such as “우리 고양이 모모~” to guide realistic post wording. He chose the comparison methods, repetition counts, and fixed evaluation conditions so results would remain comparable.
- **Jangha:** Entered voice catalog values and adjusted evaluation thresholds directly. He also changed prompt strings to triple-quoted form and removed `.strip()` himself because that edit was faster than describing it. After several unsuccessful logo-spacing requests, he stopped the repeated adjustments; the notes do not establish a final manual layout fix. He also closed the outdated PR #38 and restarted from the updated branch after identifying a missing fetch.
- **Daehyeop:** Marked target areas on reference images and screenshots, selected the final option from 12 font combinations, and decided the author-grouped digest format and rule-based relationship labels. These choices required human judgments about appearance and service behavior; AI applied the corresponding code changes.

## 7. Takeaway for Iteration 4

- State which visual elements and shared files must remain unchanged, and describe expected navigation and return states with concrete examples.
- Review evaluation rules against the actual feature prompts, check what evidence the judge can see, and freeze criteria before the official run. Report rescoring separately from changes to model behavior.
- Measure retrieval before and after evidence selection, and distinguish dependency failures, search failures, and answer hallucinations before revising prompts.
- Use explicit Git verbs and reserve publication operations for human control. Continue pairing screenshots and failure examples with the prompt, reviewer decision, and validation result.
