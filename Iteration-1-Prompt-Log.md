# Iteration 1 – Prompt Log

Supporting evidence for the AI Collaboration Report, October 9, 2026. Original Korean requests are retained below. Prompt timestamps and missing assistant model names are not inferred.

## 1. Junha

See [Junha’s prompt and runtime revision log](AI-Collaboration-Prompt-Log). Runtime prompts in that log are application behavior, not development-assistant requests. The report’s R&S revision example below follows Junha’s corrected wording supplied on October 9, 2026; the earlier log remains a record of the previously retained conversation.

### R&S review scope — wording confirmed by Junha

**Before, complete request:**

```text
R&S 초안에 대해서 현재까지의 Proposal과 비교 검토 부탁해.
```

**After, later clarification:**

```text
TTS/STT 모델명까지 구체적으로 쓰는건 Specification의 이후 영역이니까, 현재는 고려할 필요가 없다.
```

## 2. Daehyeop

Source: `team/Iter1/prompt/김대협_프롬프트.txt`. The saved conversation includes assistant commands and responses; the blocks below contain human requests only.

### Feature-by-feature port; human review before Git operations

Source lines 188–188.

```text
지금 private에서 코드를 리팩토링 잘 해서 git 브랜치 및 커밋 잘 정리해서 '설정·모델·마이그레이션 → 가족 가입·인증 → 게시물·댓글 → AI·음성 → 요약·스케줄러 → Android 공통 코드와 화면 → 문서' 순서로 public으로 옮기려고 해. commit 깔끔하게 관리해야하니까 각 기능들 만들때 이후 기능들의 확장성을 고려한 코드로 옮겨야해. git add 및 commit, push는 너가 쓴 코드 읽어보고 내가 할 거야. 먼저 '설정·모델·마이그레이션' 만 진행해줘
```

### Human-written comments

Source lines 558–558.

```text
관련 주석들도 내가 열심히 쓴 거라서 그것도 적당히 잘 옮겨줘
```

### Concrete sample posts and viewer context

Source lines 1949–1955.

```text
C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\developer\samples\sample_img_1.png는 "포챔스에서 독개굴 이로치 잡았다~ 간지 ㅁㅌㅊ?" 내용으로 게시하고, sample image 2 는 "논문 너무 어려워 ㅠㅠ" 로 게시하도록 해줘.

그리고 C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\developer\test_codes\test_families.py 에서 만든 가족으로 test_posts.py 에서 포스트 테스트 하도록 하면 돼.

정아 (본인)이 게시글 두 개를 올리고 각 게시글을 친할머니(경자) 입장에서 요약을 하면 돼. 정아의 게시글 내용과 그게 경자 입장에서 어떻게 요약되는 지 html 시각해서 보여주도록 test를 수정해줘.

수정 안 해도 될 부분은 하지 말고, 수정해야할 부분만 수정해
```

### One HTML report

Source lines 2953–2953.

```text
테스트에서 html 여러 개 생성하지 말고, html 하나에서 포스트, 경자 관점 요약, 댓글까지  다 보이게 해줘
```

### Digest in the same report

Source lines 3438–3438.

```text
test 할 때 test의 게시글 두 개에 대한 digest를 C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\developer\test_media\grandma_report.html 이 html에 보이도록 해줘
```

### Android port adapted to account authentication

Source lines 3598–3599.

```text
굿. 이제 frontend만 옮기면 되지? private에서 public으로 frontend 옮기기 ㄱㄱ JVM 21있는데 그거 사용하면 될듯.
private에서 약간 바뀐 것들 있어서 그거 맞게 수정하면 됨(e.g. public은 private과 달리 계정의 아이디, 비밀번호를 설정함)
```

### Adopted output and errors

- Lines 2827–2829: API stages transcribe → prepare → send, duplicate-send behavior, and mocked tests.
- Lines 2947–2951: transcript records a live STT/OpenAI run using `sample_reply_2.m4a`; recognized speech was “힘내 정아야 할 수 있어”.
- Lines 3083–3085: transcript records consolidation into `grandma_report.html`.
- Lines 3477–3517: AI-generated test wrongly expected chronological order. The API used newest-first order. Codex changed the assertion and reran the integration test. The saved transcript reports success; this review did not rerun the external services.
- Current code evidence: [assertCountEqual at line 193](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/cb193071dd5c2a2a76d4ed1cb271b86b99d568bd/backend/developer/test_codes/test_voice_replies.py#L193).
- Lines 3834–3838: Android port and compilation are reported in the conversation, but device testing was not performed there. At the checked course commit `cb193071`, the client directory contains only `TODO.md`; the port is not treated as published course code.

## 3. Jeongah Hong — Design Documentation

See [the Design documentation prompt log](AI-Collaboration-Prompt-Log-Design-Documentation). It contains the original Korean excerpts, source collection process, diagram/table output, and partial ERD evidence.

### Detailed Design prompt supplied in the shortened history

Source: `AI_prompt_history_shortened.docx`, Korean prompt paragraph. Reproduced exactly as recorded in that file, without the surrounding quotation marks. The original full conversation was not supplied, so this is labelled as a shortened-history record, not authenticated as a complete original turn.

```text
Design Documentation guideline에 맞춰 design.md를 작성하려고 해. 내가 작성된 Requirements & Specifications 문서와 현재 구현된 code files를 보내줄 테니, 이를 바탕으로 Iteration 1 수준의 design.md 초안을 작성해줘. 실제 자료에서 확인할 수 있는 구현 내용과 기술만 반영하고, 확인하기 어려운 부분이나 추가로 필요한 파일이 있다면 알려줘.
```

`AI_prompt_history_shortened.docx` identifies GPT 6 sol. The main report now uses its detailed Korean prompt and labels its source. The before/after summaries in the DOCX are not presented as verbatim conversation turns. It says ERD/Mermaid verification was completed, while the Markdown log leaves final verification pending; the report therefore does not claim a completed code comparison. Junha confirmed Jeongah Hong as the Design Documentation author and added Jangha Lee to the report’s contributors on October 9, 2026. Jangha’s supplied research record is included below.

## 4. Jangha Lee — Speech-model research

Source: `team/Iter1/prompt/ChatGPT-음성 모델 비교 evaluate-20261009-2331.txt`, attributed to Jangha by Junha. The export labels the account “Anonymous”; contributor attribution comes from the user’s confirmation.

- First prompt timestamp: September 30, 2026, 11:06:58 (as recorded).
- Response model label: `gpt-6-astra-wm`. The October 2 follow-up uses the same label; the October 3 follow-up uses `gpt-5.6-terra-wm`. These are raw export labels, not inferred UI model names.
- Selected prompt: the first survey request, because it combines family-name/relationship accuracy, unsupported facts, reply meaning, Korean TTS comprehension, STT usefulness, latency, and cost.
- Report excerpt: source lines 111–127, preserved verbatim. The older proposal text is contextual material, not evidence that its voice cloning, proactive outreach, RAG, or other proposed features were implemented.
- Recorded AI output: survey criteria, comparison structure, and candidate datasets. The record does not show model execution, downloaded datasets, a completed comparison benchmark, or measured elderly-user performance. Provider model names, prices, and data claims in the response were not independently validated for this report.

### Selected request — complete prompt

```text
Target Customers:

1. Primary Target: Older adults and senior citizens (including individuals living alone) who experience social isolation or face usability barriers with modern smartphones.

2. Secondary Target: Family members (e.g., adult children and grandchildren) who wish to stay connected with their elderly parents despite busy schedules.

Motivation & Problem Statement:

1. Communication Asymmetry (Text vs. Voice): Younger family members rely on fast, asynchronous text-based messaging (e.g., KakaoTalk, photos, emojis). Conversely, seniors prefer real-time synchronous voice communication due to text input difficulties, yet often hesitate to call for fear of interrupting their children's busy days.

2. Lack of Shared Context & Shallow Conversations: Infrequent phone calls often end in brief, formulaic check-ins (e.g., "Did you have dinner?") due to a lack of ongoing awareness of each other's daily activities.

3. Fragmented Smartphone UI Barriers: Key communication tasks—such as viewing photos, sending replies, and making video calls—are scattered across complex mobile interfaces, posing high technical hurdles for older users.

4. Core Value Proposition: Unlike conventional senior care chatbots that act as synthetic companions, No Bot functions as an AI Family Communication Manager. It bridges asynchronous text messages and synchronous voice interactions, fostering genuine human-to-human connection between seniors and their families.

● Related Work

○ $$Research Paper$$ The Impact of Smartphone Usage Types on Cognitive Function in Older Adults: Studies indicate that seniors who frequently utilize a diverse range of smartphone features exhibit higher cognitive function scores (MMSE-DS). Lowering mobile UI barriers is essential to improving cognitive engagement and digital accessibility.

○ $$Media Analysis$$ Social Isolation Analysis & Senior Loneliness Shock / The Effect of Social Capital on the Quality of Life of Older Adults: Over 52.2% of individuals in their 80s report significant loneliness, driven primarily by relational poverty. Regular social interaction and shared daily context are crucial for improving quality of life.

○ Desktop/Mobile LLM Bot Interface Models: Analysis of conversational UI paradigms, including ChatGPT Desktop Pet Mode and Grok Bot, to inform senior-friendly interaction design.

● Main Features

[Main 1] Family Data & Daily Context Aggregation

- Automatically aggregates context from family calendars, brief daily notes/voice entries, shared interest logs, and status updates.

- Replaces complex chat apps with a proactive AI agent that initiates timely, context-aware conversations with senior users.

[Main 2] Multimodal AI Communication Bridge (Asynchronous ↔ Synchronous Integration)

- Seamless Mode Conversion: When family members drop quick texts or photos into the app, the AI converts these updates into natural voice briefings synthesized in a child's or grandchild's voice at an ideal time for the senior (e.g., "Grandma, your son sent a photo from work..."). Senior voice replies are automatically converted to text messages and sent back to family members.

- Contextual Conversation Nudges: Analyzes mutual context to prompt meaningful interactions (e.g., notifying family: "Mom went on a 2-hour walk today," or prompting seniors: "Your granddaughter's exam is coming up!").

● Potential Sub-features

[Sub 1] Senior Accessibility & Voice Assistance

- Complete voice-driven UI navigation to handle smartphone tasks (e.g., viewing/saving photos) without manual screen navigation.

- Automated typo correction and spelling guidance during senior text entry.

[Sub 2] Essential Family Reminders

- Automated reminders for medication schedules, daily to-do items, and family events.

[Sub 3] Context-Based Media Synthesis

- Generates weekly family digest reports and media summaries based on aggregated interaction logs.

● AI Features

- LLM-based personalized contextual memory & RAG (Retrieval-Augmented Generation) system.

- Voice cloning and Text-to-Speech (TTS) engine for natural family tone adaptation.

- Speech-to-Text (STT) and real-time sentiment analysis.

- Multimodal text-voice conversion engine.

● Testing & Demo

1. Dual-Device Demonstration Setup

Device Configuration: Two Samsung Galaxy S23 devices configured as the Senior Client (Main Device) and External Event Simulator (External Device).

Device A (Senior Client): Runs the core application handling context logging, voice-cloned proactive outreach, and voice-guided UI execution.

Device B (External Event Simulator): Generates external triggers, including simulated family text/photo updates, location logs, and calendar events.

Scenario Demo: Injected events from Device B trigger Device A's AI to initiate natural, context-aware voice interactions (e.g., using a grandchild's voice).

2. Evaluation Metrics & Focus

Conversational Comfort & Naturalness: Evaluate whether senior users find voice dialogue natural, relaxing, and easy to engage with.

Independent Execution (Unassisted Usage): Measure whether senior users can perform actions (e.g., checking photos, sending voice-to-text replies) completely without external or family assistance.

Proactive Outreach Appropriateness: Verify that AI nudges are timely and helpful, strictly ensuring the AI does not initiate intrusive or unnecessary conversations.

Family Connectivity & Assistance: Assess the system's effectiveness in reducing smartphone usability barriers and enhancing genuine family interaction.

3. User Testing & Acquisition Plan

Target Cohort Recruitment: Secure test pairs consisting of senior adults (aged 65+)—including individuals living independently—and their family members (children/grandchildren).

User Acquisition Channels: Partner with local senior welfare centers, community hubs, or family networks to recruit pilot participants.

Field Testing & Evaluation Methodology:
Conduct a field testing trial with participant family pairs.

Quantitative Metrics: Task completion rate without assistance, frequency of unassisted interactions, and dialogue success rate.

Qualitative Feedback: Post-test interviews and usability surveys focusing on conversational comfort, perceived intrusiveness, and improvement in family communication frequency.

혹시 이 프로그램에서 TTS/STT 모델을 어떤거 써야할지 고려중입니다.

확인할 내용:

이름과 가족 관계를 제대로 사용하는지

사진이나 글에 없는 사실을 추가하는지

답장을 바꾸면서 원래 의미가 달라지는지

한국어 TTS를 듣고 이해하기 쉬운지

STT 결과가 답장에 사용할 만한지

응답 시간과 비용이 어느 정도인지

이것들 고려해서 한번 서베이 해줄래요?
```

The report uses only the final survey request excerpt to stay within the main-page length. Other follow-ups ask for noisy Korean elderly voice samples and informal child speech; their original prompts remain in the source export.

## 5. Human work and publication

The user confirmed that no manual code-fix example or deliberately AI-free implementation task should be reported. Daehyeop’s requests reserve code review and Git operations for himself and mention human-written comments. AI-applied patches and a generated build workaround are not human code edits.

All team members should confirm attribution before submission. The checked source contained no AI tool/date/reviewer markers; each contributor must add accurate markers to their adopted sections and link them from the report. When publishing, place this log on the Wiki sub-page `Iteration 1 – Prompt Log`, replace local supporting-file links with Wiki links, and link the report from the Sidebar.
