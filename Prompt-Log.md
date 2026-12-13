# Prompt Log

<a name="iteration-1"></a>

<details>
<summary><b>Iteration 1</b></summary>

Original requests are retained below. Excerpts and shortened-history records are labelled.

| Contributor | Prompt |
| --- | --- |
| Junha Ham | **R&S draft review** · Complete request<br>R&amp;S 초안에 대해서 현재까지의 Proposal과 비교 검토 부탁해. |
| Junha Ham | **R&S review scope** · Later clarification<br>TTS/STT 모델명까지 구체적으로 쓰는건 Specification의 이후 영역이니까, 현재는 고려할 필요가 없다. |
| Junha Ham | **Runnable AI, TTS, and STT demo** · Complete request<br>목표는 AI·TTS·STT를 연결한 실행 가능한 데모야. |
| Junha Ham | **Work on a separate branch** · Complete request<br>main에 올리지 말고, iter1_init 이라는 branch를 파서 작업해줘. |
| Junha Ham | **R&S file format for GitHub submission** · Complete request<br>R&amp;S 초안을 써볼까? github 제출을 고려할 때, 로컬에서 어떻게 작업하는 게 좋을까?<br>doc? md? |
| Junha Ham | **Separate requirements from model selection** · Verbatim excerpt<br>AI 모델명까지 구체적으로 쓰는건 Specification의 이후 영역이니까,<br>현재 모델이 구현하는 Requirements &amp; Specification을 위주로 업데이트해보자. |
| Junha Ham | **Debug the Daily Digest schedule** · Complete request<br>이거 23:30으로 Daily Digest를 바꿨는데, 23:30에 안 뜨네.<br>뭐가 문제인지 다시 검사해줄래? |
| Daehyeop Kim | **Staged backend port** · Complete request<br>지금 private에서 코드를 리팩토링 잘 해서 git 브랜치 및 커밋 잘 정리해서 '설정·모델·마이그레이션 → 가족 가입·인증 → 게시물·댓글 → AI·음성 → 요약·스케줄러 → Android 공통 코드와 화면 → 문서' 순서로 public으로 옮기려고 해. commit 깔끔하게 관리해야하니까 각 기능들 만들때 이후 기능들의 확장성을 고려한 코드로 옮겨야해. git add 및 commit, push는 너가 쓴 코드 읽어보고 내가 할 거야. 먼저 '설정·모델·마이그레이션' 만 진행해줘 |
| Daehyeop Kim | **Preserve human-written comments** · Complete request<br>관련 주석들도 내가 열심히 쓴 거라서 그것도 적당히 잘 옮겨줘 |
| Daehyeop Kim | **Sample posts and viewer-specific explanations** · Complete request<br><details><summary>Read prompt</summary>C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\developer\samples\sample_img_1.png는 "포챔스에서 독개굴 이로치 잡았다~ 간지 ㅁㅌㅊ?" 내용으로 게시하고, sample image 2 는 "논문 너무 어려워 ㅠㅠ" 로 게시하도록 해줘.<br><br>그리고 C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\developer\test_codes\test_families.py 에서 만든 가족으로 test_posts.py 에서 포스트 테스트 하도록 하면 돼.<br><br>정아 (본인)이 게시글 두 개를 올리고 각 게시글을 친할머니(경자) 입장에서 요약을 하면 돼. 정아의 게시글 내용과 그게 경자 입장에서 어떻게 요약되는 지 html 시각해서 보여주도록 test를 수정해줘.<br><br>수정 안 해도 될 부분은 하지 말고, 수정해야할 부분만 수정해</details> |
| Daehyeop Kim | **Combine integration results into one HTML report** · Complete request<br>테스트에서 html 여러 개 생성하지 말고, html 하나에서 포스트, 경자 관점 요약, 댓글까지  다 보이게 해줘 |
| Daehyeop Kim | **Add the Daily Digest to the integration report** · Complete request<br>test 할 때 test의 게시글 두 개에 대한 digest를 C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\developer\test_media\grandma_report.html 이 html에 보이도록 해줘 |
| Daehyeop Kim | **Port Android screens to account authentication** · Complete request<br>굿. 이제 frontend만 옮기면 되지? private에서 public으로 frontend 옮기기 ㄱㄱ JVM 21있는데 그거 사용하면 될듯.<br>private에서 약간 바뀐 것들 있어서 그거 맞게 수정하면 됨(e.g. public은 private과 달리 계정의 아이디, 비밀번호를 설정함) |
| Jeongah Hong | **Design documentation draft** · Shortened-history record<br>Design Documentation guideline에 맞춰 design.md를 작성하려고 해. 내가 작성된 Requirements &amp; Specifications 문서와 현재 구현된 code files를 보내줄 테니, 이를 바탕으로 Iteration 1 수준의 design.md 초안을 작성해줘. 실제 자료에서 확인할 수 있는 구현 내용과 기술만 반영하고, 확인하기 어려운 부분이나 추가로 필요한 파일이 있다면 알려줘. |
| Jeongah Hong | **Initial Design documentation request** · Verbatim excerpt<br>난 이제 design.md를 작성해야해. 저 pdf가 guideline이고, 작년팀들 예시는 다음 github 주소를 보면 보일거야. 내가 이 다음 채팅에서 보내주는 파일들 바탕으로 design.md 작성해줘. |
| Jeongah Hong | **Check repository access and missing source files** · Verbatim excerpt<br>이 github 주소만 보내줘도 너가 코드를 확인할 수 있나? 혹시 부족한 거 있으면 알려줘 |
| Jeongah Hong | **Locate Android Kotlin files** · Complete request<br>나머지 .kt 파일들이 어디 있는지 모르겠어.. |
| Jeongah Hong | **Confirm Iteration 1 documentation scope** · Complete request<br>작년 팀들은 이런식으로 표현했던데 이건 최종본이고 우린 아직 iter1이니깐이렇게까진 안해도 되는걸까? 아니면 저렇게 수정할까? |
| Jangha Lee | **Korean STT/TTS model survey** · Complete prompt<br><details><summary>Read prompt</summary>Target Customers:<br><br>1. Primary Target: Older adults and senior citizens (including individuals living alone) who experience social isolation or face usability barriers with modern smartphones.<br><br>2. Secondary Target: Family members (e.g., adult children and grandchildren) who wish to stay connected with their elderly parents despite busy schedules.<br><br>Motivation &amp; Problem Statement:<br><br>1. Communication Asymmetry (Text vs. Voice): Younger family members rely on fast, asynchronous text-based messaging (e.g., KakaoTalk, photos, emojis). Conversely, seniors prefer real-time synchronous voice communication due to text input difficulties, yet often hesitate to call for fear of interrupting their children's busy days.<br><br>2. Lack of Shared Context &amp; Shallow Conversations: Infrequent phone calls often end in brief, formulaic check-ins (e.g., "Did you have dinner?") due to a lack of ongoing awareness of each other's daily activities.<br><br>3. Fragmented Smartphone UI Barriers: Key communication tasks—such as viewing photos, sending replies, and making video calls—are scattered across complex mobile interfaces, posing high technical hurdles for older users.<br><br>4. Core Value Proposition: Unlike conventional senior care chatbots that act as synthetic companions, No Bot functions as an AI Family Communication Manager. It bridges asynchronous text messages and synchronous voice interactions, fostering genuine human-to-human connection between seniors and their families.<br><br>● Related Work<br><br>○ $$Research Paper$$ The Impact of Smartphone Usage Types on Cognitive Function in Older Adults: Studies indicate that seniors who frequently utilize a diverse range of smartphone features exhibit higher cognitive function scores (MMSE-DS). Lowering mobile UI barriers is essential to improving cognitive engagement and digital accessibility.<br><br>○ $$Media Analysis$$ Social Isolation Analysis &amp; Senior Loneliness Shock / The Effect of Social Capital on the Quality of Life of Older Adults: Over 52.2% of individuals in their 80s report significant loneliness, driven primarily by relational poverty. Regular social interaction and shared daily context are crucial for improving quality of life.<br><br>○ Desktop/Mobile LLM Bot Interface Models: Analysis of conversational UI paradigms, including ChatGPT Desktop Pet Mode and Grok Bot, to inform senior-friendly interaction design.<br><br>● Main Features<br><br>[Main 1] Family Data &amp; Daily Context Aggregation<br><br>- Automatically aggregates context from family calendars, brief daily notes/voice entries, shared interest logs, and status updates.<br><br>- Replaces complex chat apps with a proactive AI agent that initiates timely, context-aware conversations with senior users.<br><br>[Main 2] Multimodal AI Communication Bridge (Asynchronous ↔ Synchronous Integration)<br><br>- Seamless Mode Conversion: When family members drop quick texts or photos into the app, the AI converts these updates into natural voice briefings synthesized in a child's or grandchild's voice at an ideal time for the senior (e.g., "Grandma, your son sent a photo from work..."). Senior voice replies are automatically converted to text messages and sent back to family members.<br><br>- Contextual Conversation Nudges: Analyzes mutual context to prompt meaningful interactions (e.g., notifying family: "Mom went on a 2-hour walk today," or prompting seniors: "Your granddaughter's exam is coming up!").<br><br>● Potential Sub-features<br><br>[Sub 1] Senior Accessibility &amp; Voice Assistance<br><br>- Complete voice-driven UI navigation to handle smartphone tasks (e.g., viewing/saving photos) without manual screen navigation.<br><br>- Automated typo correction and spelling guidance during senior text entry.<br><br>[Sub 2] Essential Family Reminders<br><br>- Automated reminders for medication schedules, daily to-do items, and family events.<br><br>[Sub 3] Context-Based Media Synthesis<br><br>- Generates weekly family digest reports and media summaries based on aggregated interaction logs.<br><br>● AI Features<br><br>- LLM-based personalized contextual memory &amp; RAG (Retrieval-Augmented Generation) system.<br><br>- Voice cloning and Text-to-Speech (TTS) engine for natural family tone adaptation.<br><br>- Speech-to-Text (STT) and real-time sentiment analysis.<br><br>- Multimodal text-voice conversion engine.<br><br>● Testing &amp; Demo<br><br>1. Dual-Device Demonstration Setup<br><br>Device Configuration: Two Samsung Galaxy S23 devices configured as the Senior Client (Main Device) and External Event Simulator (External Device).<br><br>Device A (Senior Client): Runs the core application handling context logging, voice-cloned proactive outreach, and voice-guided UI execution.<br><br>Device B (External Event Simulator): Generates external triggers, including simulated family text/photo updates, location logs, and calendar events.<br><br>Scenario Demo: Injected events from Device B trigger Device A's AI to initiate natural, context-aware voice interactions (e.g., using a grandchild's voice).<br><br>2. Evaluation Metrics &amp; Focus<br><br>Conversational Comfort &amp; Naturalness: Evaluate whether senior users find voice dialogue natural, relaxing, and easy to engage with.<br><br>Independent Execution (Unassisted Usage): Measure whether senior users can perform actions (e.g., checking photos, sending voice-to-text replies) completely without external or family assistance.<br><br>Proactive Outreach Appropriateness: Verify that AI nudges are timely and helpful, strictly ensuring the AI does not initiate intrusive or unnecessary conversations.<br><br>Family Connectivity &amp; Assistance: Assess the system's effectiveness in reducing smartphone usability barriers and enhancing genuine family interaction.<br><br>3. User Testing &amp; Acquisition Plan<br><br>Target Cohort Recruitment: Secure test pairs consisting of senior adults (aged 65+)—including individuals living independently—and their family members (children/grandchildren).<br><br>User Acquisition Channels: Partner with local senior welfare centers, community hubs, or family networks to recruit pilot participants.<br><br>Field Testing &amp; Evaluation Methodology:<br>Conduct a field testing trial with participant family pairs.<br><br>Quantitative Metrics: Task completion rate without assistance, frequency of unassisted interactions, and dialogue success rate.<br><br>Qualitative Feedback: Post-test interviews and usability surveys focusing on conversational comfort, perceived intrusiveness, and improvement in family communication frequency.<br><br>혹시 이 프로그램에서 TTS/STT 모델을 어떤거 써야할지 고려중입니다.<br><br>확인할 내용:<br><br>이름과 가족 관계를 제대로 사용하는지<br><br>사진이나 글에 없는 사실을 추가하는지<br><br>답장을 바꾸면서 원래 의미가 달라지는지<br><br>한국어 TTS를 듣고 이해하기 쉬운지<br><br>STT 결과가 답장에 사용할 만한지<br><br>응답 시간과 비용이 어느 정도인지<br><br>이것들 고려해서 한번 서베이 해줄래요?</details> |

</details>

<a name="iteration-2"></a>

<details>
<summary><b>Iteration 2</b></summary>

| Contributor | Prompt |
| --- | --- |
| Daehyeop Kim | **Compare sequential and bulk ingestion** · Original input text<br>지금 C:\Users\DaehyeopKim\Desktop\26-2\SWPP\team12_project_public\swpp-2026-project-team-12\backend\integrations\ai_workers\construction_graphiti.py에서 add_episode 사용하고 있는데, 지금은 sqlite에서 100개 읽어서 episode 한 번에 넣는 거니까 add_episode_bulk가 더 좋으려나? |
| Jeongah Hong | **Combine recording controls** · Original input text<br>굿. 그리고 여기서 빨간색 버튼이 두개잖아. 그걸 하나로 합쳤으면 좋겠어. 말하기 시작 -&gt; 버튼 누르면 다 말했어요로 바뀌게. |
| Jeongah Hong | **Show celebration during posting** · Original input text<br>그리고 댓글 남기거나 글올리면 여기서 두번째 손주가 기뻐하는 애니메이션이 잠깐 화면 중앙에 떴으면 좋겠어. 그 로딩하는 시간동안! 지금은 로딩할 때 세번째가 뜨잖아. 근데 댓글이나 글 올린 경우에만 그렇게! |
| Jeongah Hong | **Separate loading and success feedback** · Original input text<br>흠.. 그럼 잠시만 기다려주세요~ 이거가 나오고 업로드가 완료되면 저 손주가 기뻐하는 애니메이션이 나오면서 글 업로드가 완료됐어요 / 댓글을 달았어요! 이런 멘트가 나오는 건 어때? 지금은 잠시만 기다려주세요랑 저 기뻐하는 애니메이션이 겹쳐서 잘 안보여.
| Jangha Lee | **Photo crawling and caption feasibility** · Original input text<br>지금 이 폴더에 대한 test 데이터베이스를 만드려고 해.<br><br>먼저, 너가 이것들 할 수 있는지 답변해줘.<br><br><br><br>1. 웹에서 필요한 사진 크롤링<br>2. 사진에 어울리는 코멘트 달기<br> |
| Jangha Lee | **Define a four-person family evaluation dataset** · Original input text<br>테스트 데이터를 가족 4인 기준 일주일치 데이터로 구성하고 싶어요. 우리가 확인해야할 요소들은 다음과 같아요.<br><br><br><br>1. 새로운 feed가 들어왔을 때, LLM이 graphiti를 통해 neo4j 데이터베이스에서 어떤 메모리를 retrieve해오는지<br>2. retrive해온 context를 LLM이 feed에 대한 comment에 얼마나 반영하고 얼마나 filter out 하는지<br>3. 가족마다 feed에 다른 comment가 나오는지<br> |
| Jangha Lee | **Choose quantitative evaluation metrics** · Original input text<br>위의 3가지 metric을 정량적으로 평가한다면 어떤 metric이 좋을까요?<br> |
| Jangha Lee | **Measure personalization with rules** · Original input text<br>personalization accuracy도 정량적인 rule based로 잴 수 있도록 테스트 데이터를 구성할 수 이쓸까요?<br> |
| Jangha Lee | **Build a configurable family testbed** · Original input text<br>core feed에 따른 sub feeds를 한명만이 올리는게 아니라, 서로 다른 사람들도 올릴 수 잇는 simulation을 만들면 좋을거 같아요. 가족 인원 수 및 관계 선택, 게시물 개수 선택 가능하도록 swpp-2026-project-team-12/test 폴더 만들어서 구현해볼래요? 사건들을 먼저 정의하고, 적절한 사진을 ㅞㅂ 크롤링해오는 방식으로 구현.<br> |
| Jangha Lee | **Visualize feed relationships as a graph** · Original input text<br>지금 저희 폴더 안에 있는거 혹시 이쁘게 그래프 형태 (node: feed 내용)으로 구성해서 visualize해줄래요?<br> |
| Jangha Lee | **Add six story threads and a larger family** · Original input text<br>혹시 또 다른 story config를 6개 만들어주고, 가족 구성원 6명 (아들, 어머니, 아버지, 할아버지,할머니)으로 일주일치 데이터셋 한번 더 만들어볼까? 먼저 config에 내용 담고, thread_ids 6개 추가하는거부터 해봅시다<br> |
| Jangha Lee | **Minimize testbed dependencies on the backend** · Original input text<br>제 생각엔 생성 코드가 어플 코드에 의존하는건 좋은데, 그 반대가 생기면 너무 복잡할듯해서 test 폴더에서 backend 폴더를 최대한 조금 부른채로 가능하도록<br> |
| Junha Ham | **Build and validate scaled family datasets** · Original input text<br>MemoryQA를 기반으로 4인 가족의 테스트베드를 구성해줘. 과거 기록은 100/200/300개, 사진은 40/80/120장으로 확장하고, 공통 평가 게시글 20개와 질문 30개를 사용해줘. 작성자·가족 관계·시간을 반영하고, 모든 규모에서 정답과 근거 게시글 ID가 유효한지 검수해줘. |
| Junha Ham | **Compare Full History and Graphiti** · Original input text<br>동일한 질문 30개를 100/200/300개 기록 규모에서 Full History와 Graphiti로 각각 3회씩, 총 540회 비교해줘. 모델은 Luna Fast를 사용하고 공유 앱 코드는 변경하지 마. 질문 시점 이후 기록은 제외하고, 실제 답변·검색 근거·입출력 토큰·응답 시간을 저장해줘. |
| Junha Ham | **Analyze retrieval quality and resource costs** · Original input text<br>실험 결과를 정답 충족률·정확도·근거 확보율·기억 갱신 오류·토큰·응답 시간으로 분석해줘. Full History를 1.00으로 두고 Graphiti의 상대 비율을 제시해줘. 실패 원인은 기억 추출·검색·답변 생성 단계로 구분해줘. |
| Junha Ham | **Evaluate and revise the summary prompt** · Original input text<br>현재 Post Summary 프롬프트를 정상 사례와 Edge Case로 평가하고 baseline을 기록해줘. 실패한 답변을 근거로 수정안을 만든 뒤, 같은 사례로 다시 비교해줘. 특정 사례에만 맞춘 수정인지 확인할 수 있도록 추가 검증 사례도 구성해줘. |
| Junha Ham | **Separate basic summaries from follow-up questions** · Original input text<br>Post Summary를 기본 요약과 추가 질문으로 분리해서 평가해줘. 기본 요약은 본문·사진의 사실을 정확히 전달하는지와 Prompt Injection으로 왜곡되는지를 확인하고, 추가 질문은 가족의 과거 기록을 올바르게 반영하는지 평가해줘. 간결한 지시안과 상세 지시안을 같은 조건에서 비교해줘. |
| Junha Ham | **Refine search-question decomposition** · Original input text<br>3-way 흐름에서 검색이 필요한 시점과 질문을 분리하는 기준을 구체화해줘. 대상·독립적인 속성·사건 시점이 다르면 검색 질문을 나누고, 최대 5개까지 생성하도록 해줘. 필요한 근거를 모두 확보했는지와 최종 답변이 질문을 모두 해결했는지를 구분해서 평가해줘. |

</details>

<a name="iteration-3"></a>

<details>
<summary><b>Iteration 3</b></summary>

Selected inputs from Jangha's five Claude Code sessions are retained below with their original wording and typos. Dates are in KST; IDE metadata and automated task notifications are omitted. The other contributors' representative inputs were supplied in the team notes and are labelled accordingly.

| Contributor | Prompt |
| --- | --- |
| Jangha Lee | **Plan selectable TTS voices** · 2026-10-26 10:11 KST · Original input text<br>지금은 TTS의 voice id가 하나로 고정되어 있는데, 이거를 둘 중에 하나로 선택 가능하게 하려고 해. 현재 구현상에서 수정할 지점을 backend/frontend 나눠서 설명해줄 수 있어? |
| Jangha Lee | **Persist TTS choice per account** · 2026-10-26 10:14 KST · Original input text<br>계정별로 저장하는게 좋을 것 같아요. 그 방식으로 구현 해줄래요? |
| Jangha Lee | **Clarify optional TTS selection before interruption** · 2026-10-26 10:31 KST · Original input text (interrupted)<br>선택을 필수로 하기보다는 기본값은 male로 해두고, ) |
| Jangha Lee | **Clarify the TTS default and optional label** · 2026-10-26 10:31 KST · Original input text<br>선택을 필수로 하기보다는 기본값은 male로 해두고, (선택) 이런 식으로 postfix 달아서 설정할 수 있게 하면 어때요? |
| Jangha Lee | **Keep a human-maintained voice catalog** · 2026-10-26 15:55 KST · Original input text<br>voice name, voice id, voice 특징이 필드로 있었으면 좋겠어요. 그리고 env에서 가져오지 말고, 제가 그냥 직접 넣을게요. |
| Jangha Lee | **Centralize feature prompts** · 2026-10-26 21:19 KST · Original input text<br>혹시 위 8개 기능에 해당하는 prompts를 모두 integrations/ai/prompts.py에 넣는거 어떨까요? |
| Jangha Lee | **Configure models by feature group** · 2026-10-26 21:42 KST · Original input text<br>같은 계열의 기능끼리 묶어서 모델 선택할 수 있게 하면 좋을 것 같아요.<br><br>1. daily digest, post 설명 생성, feed summary<br>2. STT 보정<br>3. 가족 기록 검색 답변, post QA<br>4. 질문 query 생성 (digest, STT 보정)<br>5. 그래피티 관계 추출, reranker |
| Jangha Lee | **Generate and preview five voice samples** · 2026-10-26 22:41 KST · Original input text<br>지금 settings.py에 총 5개 voice options가 있는데 선택할때 각 voice의 sample을 들어볼 수 있게 하면 좋을 것 같아요. "가족의 일상을 잇는 따뜻한 공간, 토닥"이라는 문구로 sample 5개를 voice id 맞춰서 만들고 저장해둔 뒤, sample로 들을 수 있는 기능을 만들어줘요 |
| Jangha Lee | **Fix account navigation and family-room identification** · 2026-11-01 21:44 KST · Original input text<br>현재 이 어플에 대해 다음과 같은 버그를 확인해 수정하려고 해요.<br><br>- 계정 전환 창에서 뒤로 가면 메인 화면이 아니라 개인 설정 창으로 감<br>- 개인 설정 창에 아래에 버튼이 너무 많음<br>- 메인 화면에서 어떤 가족 방인지 드러나는게 없음<br>- 테스트 연결 설정 관련 버튼 모두 지우기<br>- 가족방 바꾸기 창에 가족 추억 찾기 있는거 없애기<br><br>이거 모두 반영해주세요. 2번의 경우 아래에 버튼들이 모두 무엇이 있는지 먼저 확인하고, 어떻게 할지 정해보려고요 |
| Jangha Lee | **Compare actual emulator screens** · 2026-11-01 21:48 KST · Original input text<br>바뀌기 전과 후의 화면을 보고 싶어서 직접 emulator에서 실행 후 비교한 이미지 보여줘요 |
| Jangha Lee | **Add calendar navigation and reorganize header controls** · 2026-11-02 00:23 KST · Original input text<br>여기에 그 캘린더 모양의 아이콘을 누르면 원하는 날짜의 feed 모음 화면으로 넘어가는 버튼을 메인 화면에 구현하고 싶어요. 이 화면 오른쪽 위 버튼 참고해주세요. 그리고 그러면 이제 왼쪽 위 토닥 로고 옆으로 게시글 추가 (+) 버튼을 옮기고, 오른쪽에 캘린더, 개인 프로필 이렇게 가면 좋을 것 같아요 |
| Jangha Lee | **Disable dates without a digest** · 2026-11-02 09:58 KST · Original input text<br>캘린더와 daily digest에서 과거 날짜 선택하는거, digest가 없는 날은 선택 못하도록 캘린더 화면 수정해줄래요? |
| Jangha Lee | **Prepare realistic heuristic-evaluation data** · 2026-11-02 10:29 KST · Original input text<br>heuristic evaluation 용으로 일주일 정도 분량의 가족 3명 기준 피드 데이터를 만들어두려고 해. 실제 가족들이 올릴거 같은 피드와 비슷하게 하면 좋을 것 같은데, 혹시 어떤 post들로 올리면 좋을까? |
| Jangha Lee | **Remove outdated palette components** · 2026-11-02 16:32 KST · Original input text<br>혹시 아직 화면, 아이콘, 버튼 등 UI components 중 옛날 색 pallete(분홍색 계열) 쓰고 있는게 있다면 수정해줄래요? |
| Jangha Lee | **Tighten digest spacing and bold author labels** · 2026-11-02 20:52 KST · Original input text<br>추가로, 지금 daily digest 결과가 줄 간격이 두 줄씩 떨어져 있는거 같은데, 한번 확인해줄 수 있나요? 한 줄씩만 떨어지고, 대신 앞에 이름 태그( [] )에 볼드체를 적용하면 좋을 것 같아요. |
| Jangha Lee | **Allow photo uploads and downsample for construction** · 2026-11-02 21:08 KST · Original input text<br>그리고 지금 올릴 수 있는 사진 용량이 제한되어 있는데, 올리는건 맘대로 할 수 있고, construction 처리 시에 들어갈 수 있는 사진의 최대 용량을 정해두고 그거 넘으면 downsampling 하는 방법으로 수정해줄 수 있어요? |
| Jangha Lee | **Reuse datasets for feature evaluations** · 2026-11-04 19:59 KST · Original input text<br>그러면 context retrieval과 post QA 데이터는 현재 그대로만 이용하고, 각 테스트에서 필요한 데이터는 비슷하게 생성해서 사용하면 좋을 것 같아요. 우선 코드부터 testbed 폴더에 짜주세요 |
| Jangha Lee | **Expand STT cases for a five-member family** · 2026-11-04 20:17 KST · Original input text<br>5명 가족 100개 event에 대해서도 STT 보정 관련 데이터를 많이 만들어줄 수 있나요? 추억 찾기는 memoryqa_scaling에서 진행하고 있어서 지금 안해도 될 것 같아요 |
| Jangha Lee | **Include slang in evaluation posts** · 2026-11-04 22:07 KST · Original input text<br>혹시 construction 넘어가기 전에 post의 문구 중에 최신 유행어 (ex. 야르, 킹받네 등) 들이 있는지도 확인해줄래요? 없으면 좀 수정해서 넣읍시다. |
| Jangha Lee | **Investigate Graphiti search errors** · 2026-11-05 00:37 KST · Original input text<br>&#124; TypeError: Graphiti.search_() got an unexpected keyword argument 'query_vector'<br>      +------------------------------------<br>  [post_qa] 85/100 laundry-probe@week_junho 오류: SearchUnavailable: <br><br>search에선 계속 오류 난거 같은ㄷ 한번 확인해줘 |
| Jangha Lee | **Review overly strict evaluation criteria** · 2026-11-05 11:30 KST · Original input text<br>eval criteria를 좀 수정하긴 해야겠네요. 너무 strict하지 않도록 |
| Jangha Lee | **Check the judge image evidence** · 2026-11-05 13:54 KST · Original input text<br>근데 faithful은 사진에만 있는 정보가 섞일수도 있는데 혹시 judg는 사진도 함께 보나요? |
| Jangha Lee | **Evaluate query quality separately** · 2026-11-05 14:05 KST · Original input text<br>STT나 post_qa는 query의 성능도 따로 확인해볼래요? |
| Jangha Lee | **Inspect evidence lost during selection** · 2026-11-05 15:08 KST · Original input text<br>그러면 5개의 episodes를 선택하는 과정에서 중요한 post가 걸러진건가요 |
| Jangha Lee | **Broaden STT retrieval beyond names** · 2026-11-05 17:24 KST · Original input text<br>이름 뿐만 아니라 틀려보이는 단어가 있거나 생소한 단어가 있으면 참고하라 하는게 낫지 않을까요? |
| Jangha Lee | **Leave threshold values to human judgment** · 2026-11-05 19:18 KST · Original input text<br>1. create threshold file. I will adjust the numbers |
| Jangha Lee | **Compare PR 63 and inspect CI logs** · 2026-11-05 20:08 KST · Original input text<br>아 맞네 그러면 PR 63 push 해서 비교해보고, 거기서 test 문제 생길 수 있는지 확인해주세요. 추가로 CI test 로그를 직접 확인하세요 |
| Jangha Lee | **Correct push to pull** · 2026-11-05 20:12 KST · Original input text<br>아 푸시가 아니라 pull해오라는 말이었는데, 혹시 지금 올라온 commit은 지울 수는 없나요? |
| Jangha Lee | **Restrict changes and retain manual commits** · 2026-11-05 20:14 KST · Original input text<br>흠 그냥 android test 문제만 수정해주세요. 제가 그 이후 commit 직접 올릴게요 |
| Jeongah Hong | **Simplify the older-user interface** · Contributor-supplied input text<br>하루나 추억 탭 없애고 소식 탭만 남겨줘 |
| Jeongah Hong | **Support text and voice comments** · Contributor-supplied input text<br>마이크 말로 댓글을 → 댓글 달기로 바꾸고, 그걸 누르면 게시글 탭으로 들어가지고. 거기서 글 or 말로 댓글 달 수 있도록 하자. |
| Jeongah Hong | **Reopen bot-assisted onboarding** · Contributor-supplied input text<br>도움말 추가해서 해당 튜토리얼을 다시 볼 수 있도록 구현해저 |
| Junha Ham | **Align dataset references** · Contributor-supplied input text<br>질문·정답·근거 ID와 Fact Catalog도 함께 맞춰줘. |
| Junha Ham | **Isolate the evidence-selection comparison** · Contributor-supplied input text<br>공유 앱 코드는 변경하지 말고, 별도 실험 환경에 기존 방식·번갈아 선택·reranker 비교 코드를 준비해줘. |
| Junha Ham | **Freeze evaluation conditions** · Contributor-supplied input text<br>평가셋과 채점 기준은 그대로 유지하고, 기존 선택·번갈아 선택·reranker로 예비 60건 실험 진행해줘. |
| Daehyeop Kim | **Preserve both facts and episode evidence** · Contributor-supplied input text<br>fact로 채워지면 episode가 안 채워지는 문제가 발생해. fact와 episode 각각 5개를 뽑아서 넣도록 총 10개로 수정해줘. |
| Daehyeop Kim | **Group daily digests and use rule-based relationships** · Contributor-supplied input text<br>같은 사람이 올린 게시글을 한 문단으로 묶고, 읽는 사람에 따른 관계는 LLM이 아니라 룰베이스로 표시해줘. |
| Daehyeop Kim | **Browse digest posts with horizontal swipes** · Contributor-supplied input text<br>digest하는 모든 게시글을 좌우로 슬라이드해서 볼 수 있도록 해줘. 각 게시글 크기는 지금처럼 세로로 자르는 거 유지하고. |

</details>

<a name="iteration-4"></a>

<details>
<summary><b>Iteration 4</b></summary>

These inputs come from the four contributors' Iteration 4 notes. The Korean wording and any ellipses are preserved as supplied.

| Contributor | Prompt |
| --- | --- |
| Jeongah Hong | **Teach scrolling through an actual interaction** · Contributor-supplied input text<br>근데 이걸 저렇게 글로만 설명하는게 아니라, 해당 글과 관련된 행동도 하도록. 예를 들어, ‘가족의 소식을 읽어봐요’ 이 부분에서는 다음 누르면 실제로 첫 화면에서 위아래로 왓다갓다 해보도록 하게. |
| Jeongah Hong | **Remove unrequested search controls from the standard screen** · Contributor-supplied input text<br>야 근데 왜 갑자기 기본화면에서 가족 화면에서 찾기 이런게 나타나 .. 그거 없애줘. |
| Jeongah Hong | **Use icon-only actions and two-line post previews** · Contributor-supplied input text<br>기본 화면에서는 댓글, 말로 댓글, 소식 듣기 -> 이걸 아이콘만 남기고 글 자체는 없애줘! 더보기도 두줄 까지만 보여주고 그 이후로는 더보기 처리해줘. 지금은 너무 많이 보여. |
| Jeongah Hong | **Match the Todak Helper appearance and show its name** · Contributor-supplied input text<br>그리고 어르신 화면에서도 토닥 도우미가 그 기본화면에 나타나는 애처럼 똑같이 생겻으면 좋겠어. 대신 어르신 화면에는 토닥 도우미 아래에 '토닥 도우미'라는 워딩이 있었으면 좋겠어. |
| Jeongah Hong | **Place the helper on the right in older-adult mode** · Contributor-supplied input text<br>아 어르신도 오른쪽에 배치해줘. |
| Jangha Lee | **Consolidate nine user stories around core features** · Contributor-supplied input text<br>현재 repo 위키에 있는 requirements & spefications 문서 내부에 user stories가 총 9개 있어요. … 좀 너무 많이 세분화되어 있다고 생각해서, 저희 어플의 주요 기능들을 먼저 추려보고 user story를 5~6개 정도로 merge할 방법이 있을까요? |
| Jangha Lee | **Merge into FR-3 and keep realistic boundary cases** · Contributor-supplied input text<br>그냥 FR-3에 합치기로 했고, 현재 각 requirement당 given-when-then 케이스가 너무 많아서 좀 의미없이 형식적인 boundary는 filter out하는게 좋을거 같아요. 예를 들면 비밀번호 128자 이상 되는 케이스는 현실적이지 않은 케이스인거 같아서요. |
| Jangha Lee | **Verify UAT button labels against the Android code** · Contributor-supplied input text<br>혹시 지금 action 들 중에 실제 화면에 보이는 버튼 이름과 다르게 되어있는 케이스가 일부 있는거 같은데, 직접 코드를 보면서 그런거 있으면 수정해줄래요? |
| Jangha Lee | **Add useful recent posts and reduce repetitive scenarios** · Contributor-supplied input text<br>최근 게시물에 유행어 사용같은게 없어서 활용도가 좀 떨어지는 느낌이 있는 것 같아요. 그리고 직접 해보니까 반복적인 테스트들이 너무 많아요 |
| Jangha Lee | **Replace the question that returned the wrong person** · Contributor-supplied input text<br>33번의 답변이 선희로 틀리게 나오는거 같아서, 다른 질문으로 바꿀 수 있을까요? |
| Daehyeop Kim | **Report failure cases and causes in HTML** · Contributor-supplied input text<br>틀린 것들 뭔지, 그리고 그 원인이 뭔지 정리해서 html로 ㄱㄱ |
| Daehyeop Kim | **Pass five facts and five episodes to the answer model** · Contributor-supplied input text<br>최종적으로 LLM에게 전달되는 것이 fact5개 + episode 5개 가 되도록 하란 거였어 |
| Daehyeop Kim | **Consider time priority relative to the question** · Contributor-supplied input text<br>검색 우선순위에, 질문한 시점 … 기준으로 시간에 대해 우선순위를 둬야하나? |
| Daehyeop Kim | **Rerank the top 20 with equal relevance and time weights** · Contributor-supplied input text<br>검색해서 나온 것의 상위 20개 중에 기존 검색 점수 50 : 시간 점수 50 으로 해서 재정렬하는거지 |
| Junha Ham | **Guide older adults through the actual app screens** · Contributor-supplied input text<br>실제 화면에서 어르신이 클릭하면서 튜토리얼을 진행하도록 하고 싶은데, 어떻게 할까? |
| Junha Ham | **Reduce visual clutter in the tutorial** · Contributor-supplied input text<br>손가락과 캐릭터, 줄글이 같이 나오니까 가독성이 떨어져. |
| Junha Ham | **Use the voice selected at signup for spoken guidance** · Contributor-supplied input text<br>이거 elevenlabs 목소리: 초기 회원가입 시 설정하는 목소리로 나오게끔 할 수도 있나? |
| Junha Ham | **Keep the family-tree behavior from PR 71** · Contributor-supplied input text<br>가계도는 PR 71 방식으로 유지하고, 우리가 수정한 나머지 항목들만 반영해서 PR 준비해줘. |
| Junha Ham | **Start recording with a button press** · Contributor-supplied input text<br>좋아. 4번도 버튼을 눌러 녹음 시작하는 방식으로 바꾸고, 정리한 수정안대로 구현해줘. |

</details>

<a name="iteration-5"></a>

<details>
<summary><b>Iteration 5</b></summary>

These inputs come from the four contributors' Iteration 5 notes. The Korean wording and any ellipses are preserved as supplied.

| Contributor | Prompt |
|---|---|
| Hong, Jeongah | **Improve comment and story screen layout** · Contributor-supplied input text<br>이야기 읽기에서도 밖에서처럼 전날/다음날 넘기는 식으로 선택할 수 있도록 통일하자 |
| Hong, Jeongah | **Place photos above the story actions** · Contributor-supplied input text<br>사진이 위에 보이고 그 아래에 이야기 읽기/듣기가 나오도록 해줘 |
| Hong, Jeongah | **Separate and align story buttons** · Contributor-supplied input text<br>이야기 듣기와 이야기 보기 버튼 사이에 틈이 있도록 하고, 두 버튼의 크기가 동일했으면 좋겠어 |
| Hong, Jeongah | **Unify older-adult story button wording** · Contributor-supplied input text<br>어르신 하루에서도 ‘글로 읽기’를 ‘오늘 이야기 보기’로 바꿔줘 |
| Ham, Junha | **Fade the comment completion notice** · Contributor-supplied input text<br>댓글을 남겼어요가 표시되면 몇 초 뒤에 사라져? 사라지는 기능 없으면 3초 뒤에 스르륵 사라지게 해줘. |
| Ham, Junha | **Separate comment editing and completion feedback PRs** · Contributor-supplied input text<br>댓글 수정 및 이모지 추가와 댓글 작성 완료 먼저 PR 올려줄래? |
| Ham, Junha | **Submit Today’s Question save feedback next** · Contributor-supplied input text<br>다음 PR로 이어서 “구현한 답변 저장 완료 안내” 올려줘 |
| Ham, Junha | **Preserve UAT criteria while updating the requirements wiki** · Contributor-supplied input text<br>기존 UAT User Story와 Acceptance Criteria는 그대로 두고, 정리한 수정안을 iteration-5-demo 최신 커밋 기준으로 GitHub R&S 위키에 영어로 반영해줘. Beta ANR 목표도 Crashlytics 세션 기준 <1%로 적어줘. |
| Kim, Daehyeop | **Keep the existing Waitress deployment** · Contributor-supplied input text<br>그러면 Gunicorn 안 한다고 생각하고 명세 수정/보완해줘 |
| Kim, Daehyeop | **Add standby replication status to the dashboard** · Contributor-supplied input text<br>이제 대시보드(html)에 이중화 잘 되고 있나 (마지막 이중화 시각) 도 보여주게 해줘 |
| Kim, Daehyeop | **Update the existing operation sheet instead of creating a new document** · Contributor-supplied input text<br>아니 /home/swpp26-13/talkdock/CHEETSHEET.md를 수정하라고 docs 자꾸 추가하지말고 |
| Kim, Daehyeop | **Visualize response-time distributions** · Contributor-supplied input text<br>reponse time 시각화해줘. 분포좀 보게 |
| Lee, Jangha | **Improve Android UI feedback and keyboard behavior** · Contributor-supplied input text<br>가족 추억에서 키보드 닫기 버튼을 만들고, 키보드가 내려가도 질문이 유지되도록 해줘. |
| Lee, Jangha | **Restore navigation and selected state** · Contributor-supplied input text<br>설정에서 뒤로가면 소식 탭으로 이동하는 문제가 있으니 들어오기 전의 오늘 하루 또는 가족 추억 탭으로 복귀하도록 해줘. |
| Lee, Jangha | **Keep Android changes within scope** · Contributor-supplied input text<br>Android와 웹을 함께 수정하던 기존 방식이 아니라 이후 변경은 Android에만 적용하도록 명시해줘. |
| Lee, Jangha | **Review CI failures and UI-test synchronization** · Contributor-supplied input text<br>CI가 반복해서 실패하니까 키보드 처리와 UI 테스트의 화면 상태를 읽는 시점 및 스레드를 점검하고 테스트 보조 코드도 수정해줘. |

</details>
