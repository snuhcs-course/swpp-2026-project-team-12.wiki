# Software Development Principles and Practice Project Proposal

This proposal will be changed shortly. 

## 1. Team information
* Daehyeop Kim (2021-12590)
* Jangha Lee (2021-11782)
* Juhha Ham (2021-10499)
* Jeongah Hong (2020-14746)

## 2. Project name 

토닥 (Talk Dock)
AI-Powered Family Communication Manager


<a name="3-motivation--target-customers"></a>

<details>
<summary><b>3. Motivation &amp; Target customers</b></summary>

### Target Customers:
1. Primary Target: Older adults and senior citizens (including individuals living alone) who experience social isolation or face usability barriers with modern smartphones.
2. Secondary Target: Family members (e.g., adult children and grandchildren) who wish to stay connected with their elderly parents despite busy schedules.

### Motivation & Problem Statement:
1. Communication Asymmetry (Text vs. Voice): Younger family members rely on fast, asynchronous text-based messaging (e.g., KakaoTalk, photos, emojis). Conversely, seniors prefer real-time synchronous voice communication due to text input difficulties, yet often hesitate to call for fear of interrupting their children's busy days.
2. Lack of Shared Context & Shallow Conversations: Infrequent phone calls often end in brief, formulaic check-ins (e.g., "Did you have dinner?") due to a lack of ongoing awareness of each other's daily activities.
3. Fragmented Smartphone UI Barriers: Key communication tasks—such as viewing photos, sending replies, and making video calls—are scattered across complex mobile interfaces, posing high technical hurdles for older users.
4. Core Value Proposition: Unlike conventional senior care chatbots that act as synthetic companions, No Bot functions as an AI Family Communication Manager. It bridges asynchronous text messages and synchronous voice interactions, fostering genuine human-to-human connection between seniors and their families.

</details>

<a name="4-related-work"></a>

<details>
<summary><b>4. Related Work</b></summary>

* [[Research Paper] The Impact of Smartphone Usage Types on Cognitive Function in Older Adults](https://scienceon.kisti.re.kr/srch/selectPORSrchArticle.do?cn=DIKO0016658017): Studies indicate that seniors who frequently utilize a diverse range of smartphone features exhibit higher cognitive function scores (MMSE-DS). Lowering mobile UI barriers is essential to improving cognitive engagement and digital accessibility.
* [[Media Analysis] Social Isolation Analysis & Senior Loneliness Shock](https://www.mediasearch.co.kr/news/articleView.html?idxno=30336) / [The Effect of Social Capital on the Quality of Life of Older Adults](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002550171): Over 52.2% of individuals in their 80s report significant loneliness, driven primarily by relational poverty. Regular social interaction and shared daily context are crucial for improving quality of life.
* Desktop/Mobile LLM Bot Interface Models: Analysis of conversational UI paradigms, including ChatGPT Desktop Pet Mode and Grok Bot, to inform senior-friendly interaction design.

</details>

<a name="5-main-features"></a>

<details>
<summary><b>5. Main Features</b></summary>

[Main 1] Family Data & Daily Context Aggregation
* Automatically aggregates context from family calendars, brief daily notes/voice entries, shared interest logs, and status updates.
* Replaces complex chat apps with a proactive AI agent that initiates timely, context-aware conversations with senior users.

[Main 2] Multimodal AI Communication Bridge (Asynchronous ↔ Synchronous Integration)
* Seamless Mode Conversion: When family members drop quick texts or photos into the app, the AI converts these updates into natural voice briefings synthesized in a child's or grandchild's voice at an ideal time for the senior (e.g., "Grandma, your son sent a photo from work..."). Senior voice replies are automatically converted to text messages and sent back to family members.
* Contextual Conversation Nudges: Analyzes mutual context to prompt meaningful interactions (e.g., notifying family: "Mom went on a 2-hour walk today," or prompting seniors: "Your granddaughter's exam is coming up!").

</details>

<a name="6-potential-sub-features"></a>

<details>
<summary><b>6. Potential Sub-features</b></summary>

[Sub 1] Senior Accessibility & Voice Assistance
* Complete voice-driven UI navigation to handle smartphone tasks (e.g., viewing/saving photos) without manual screen navigation.
* Automated typo correction and spelling guidance during senior text entry.

[Sub 2] Essential Family Reminders
* Automated reminders for medication schedules, daily to-do items, and family events.

[Sub 3] Context-Based Media Synthesis
* Generates weekly family digest reports and media summaries based on aggregated interaction logs.

</details>

<a name="7-ai-features"></a>

<details>
<summary><b>7. AI Features</b></summary>

* LLM-based personalized contextual memory & RAG (Retrieval-Augmented Generation) system.
* Voice cloning and Text-to-Speech (TTS) engine for natural family tone adaptation.
* Speech-to-Text (STT) and real-time sentiment analysis.
* Multimodal text-voice conversion engine.

</details>

<a name="8-testing--demo"></a>

<details>
<summary><b>8. Testing &amp; Demo</b></summary>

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

</details>
