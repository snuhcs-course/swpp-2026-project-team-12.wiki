# TalkDock (토닥) — Design Documentation

**Android and desktop web share one Django API.** SQLite holds the family’s records. After publication, a background worker indexes posts in Neo4j for family memory search.

## Contents

| Section | What it covers |
| --- | --- |
| [1. Document Revision History](#1-document-revision-history) | Changes by version and contributor |
| [2. Purpose and Design Scope](#2-purpose-and-design-scope) | Clients, services and source revision |
| [3. System Design](#3-system-design) | Architecture, dependencies and design decisions |
| [4. Design Details](#4-design-details) | Data model, API contracts and feature workflows |
| [5. UI and Accessibility Design](#5-ui-and-accessibility-design) | Standard and elderly modes, comments and guided help |
| [6. Runtime and Deployment](#6-runtime-and-deployment) | Processes, configuration, maintenance and recovery |
| [7. Limitations and Implementation Roadmap](#7-limitations-and-implementation-roadmap) | Current limits and next decisions |
| [8. Design Patterns](#8-design-patterns) | Decorator and Facade examples from the code |
| [9. Implementation References](#9-implementation-references) | Source files for each component |

<a name="1-document-revision-history"></a>

<details>
<summary><b>1. Document Revision History</b></summary>

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| Draft | 2026-09-30 | DaehyeopKim | Created the design page with the initial meeting notes. |
| 1.0 | 2026-10-06 | — | Recorded the initial Iteration 1 design. |
| 1.0.1 | 2026-10-09 | junhaham | Published the Iteration 1 architecture, UI design, limitations and design patterns. |
| 1.1 | 2026-10-22 | Jeongahhh | Added personal accounts, room membership, ordered photos, bounded image loading, post summaries and family memory. |
| 1.2 | 2026-11-06 | DaehyeopKim | Added desktop web, multiple rooms, family trees, cited search, post questions, daily questions and author-grouped Digests. |
| 1.3 | 2026-11-20 | DaehyeopKim | Added screen modes, guided help, push notifications, voice captions, photo selection and kinship rules. |
| 1.4 | 2026-12-04 | Jeongahhh | Updated worker supervision, Post QA, Android navigation, editable replies, telemetry, reporting and replication. |
| 1.5 | 2026-12-13 | Jeongahhh | Documented [#98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98) and [#99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99) for spoken attribution, TTS settings, comments, web voice review and reporting. |
| 1.6 | 2026-12-13 | DaehyeopKim | Added collapsible sections and revision authors. |
| 1.7 | 2026-12-13 | junhaham | Added a system overview, grouped implementation details by task and linked the final source revision. |

</details>

<a name="2-purpose-and-design-scope"></a>

<details>
<summary><b>2. Purpose and Design Scope</b></summary>

TalkDock helps Korean-speaking families share photos, listen to updates and reply by voice. Both clients support post questions, family memory search, daily questions and a Daily Digest.

This page describes [`final-submission` at `ff6fea0`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51). The application logic documented at [`7272be2`](https://github.com/snuhcs-course/swpp-2026-project-team-12/compare/7272be2814fb4daab9171b7dee695aea870fab24...ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51) carries forward to this revision.

See [Requirements and Specifications](Requirements-and-Specifications) for expected behavior, [Testing Documentation](Testing-Documentation) for evaluation and the [Release Readiness Report](Release-Readiness-Report) for deployment evidence.

</details>

<a name="3-system-design"></a>

<details>
<summary><b>3. System Design</b></summary>

### 3.1 Architecture and trust boundaries

```mermaid
flowchart TB
  A[Android] -->|HTTPS| B[Django API]
  W[Desktop web] -->|Same origin| B
  B -->|Save and read| D[(SQLite and protected media)]
  B -->|Speech| E[ElevenLabs]
  B -->|Generate text| L[OpenAI]
  D -->|Saved posts and photos| C[Family worker]
  C -->|Describe and embed| L
  C -->|Index| G[(Neo4j)]
  B -->|Search via Graphiti| G
```

**Publication does not wait for indexing.** Django confirms a post after saving its data and photos. A family worker later indexes it. A new post can appear in the feed before memory search finds it.

**Django enforces room access.** For room-wide requests it checks `X-Family-Room` against the member’s rooms. For a post or question ID it checks the room that owns the object. A member can open an authorized object in another joined room. The server sets the graph’s family ID.

<details>
<summary>Full architecture with ingress, background jobs, telemetry and standby storage</summary>

```mermaid
flowchart TB
  A[Android client] -->|Bearer HTTP and operation ID| P[Nginx / HTTPS ingress]
  W[Desktop browser] -->|Same-origin HTTP| P
  P --> B[Django API and web assets]
  P --> M[Static maintenance responses]
  B --> D[(SQLite authoritative records)]
  B --> F[(Protected media and speech cache)]
  B --> Q[In-process AI and search pool]
  Q --> L[OpenAI]
  Q --> N[(Neo4j derived family memory)]
  B --> E[ElevenLabs STT and TTS]
  C[Construction supervisor and family workers] --> D
  C --> L
  C --> N
  S[Digest scheduler] --> D
  S --> Q
  U[Push worker] --> D
  U --> FC[Firebase Cloud Messaging]
  FC --> A
  A --> AT[Firebase Analytics and Crashlytics]
  B --> BR[Diagnostic reporting]
  BR --> D
  BR --> F
  B --> T[Structured server telemetry]
  C --> T
  S --> T
  U --> T
  T --> V[Loopback operations dashboard]
  D --> R[Snapshot replication worker]
  F --> R
  R -->|Verified transfer over SSH| SB[Standby snapshot storage]
  R --> T
```

Nginx handles ingress and maintenance. Django waits for search results from a local pool. The API or a separate supervisor owns construction. Digest scheduling, push delivery and replication run separately. Operators promote the standby and switch traffic manually.

</details>

### 3.2 Major components and responsibilities

| Component | Responsibility |
| --- | --- |
| Android · Kotlin and Java | Native screens, local state, photos, recording and playback |
| Desktop web · ES modules | Same-origin UI, browser storage and voice review |
| Django | Membership checks, publication, AI requests and source verification |
| SQLite and local files | Original records, ordered photos and cached speech |
| Graphiti and Neo4j | Family relationships, searchable facts and post episodes |
| OpenAI and ElevenLabs | Text and image processing, embeddings, transcription and speech |
| Firebase and server telemetry | Android notifications, usage events, crash reports and request timing |

<details>
<summary>Component and file map</summary>

| Component | Responsibility | Implementation |
| --- | --- | --- |
| Android orchestration | Navigation, selected-room validation, account/room-scoped state and publication feedback. | `MainActivity.kt` |
| Android presentation | Vertical news cards, a standard-mode floating assistant, elderly-mode inline interactions and bottom tabs, shared comment bubbles, guided help, daily questions, family trees, and memory evidence. | `ui/FeedPostCard.kt`, `ui/Ui.kt`, `FloatingAssistantView.kt`, `TutorialCue.kt`, `DailyQuestionPanel.kt`, `FamilyTreeView.kt`, `FamilyMemoryPanel.kt` |
| Desktop web | Same-origin API access, account/room state, screen modes, dialogs, recording, editable voice-reply review, shared comment presentation, diagnostic reporting, and guided practice. | Repository `web/assets/app.js`, `api.js`, `ui-modes.js`, `guided-help.js`, `comments.js`, `bug-report.js` |
| HTTP adapter | JSON, streaming multipart uploads, authenticated image and speech requests; status-aware failures. | `data/ApiClient.kt` |
| Local account store | Selected server, signed-in account, saved accounts and per-account screen mode. | `data/SessionStore.kt` |
| Gallery and draft presentation | MediaStore access, ordered selection, preview/removal and permission states. | `PhotoPickerActivity.kt`, `PhotoSelection.java`, `DraftPhotoStrip.kt` |
| Remote photo presentation | Carousel navigation, aspect-ratio retention, visible-image binding, small thumbnail decoding and queued-work cancellation. | `PhotoCarousel.kt`, `ViewportPhotoLoader.kt` |
| Voice device adapters | Temporary AAC/M4A recording and MP3 playback with lifecycle cleanup. | `device/Voice.kt`: `Recorder`, `Speaker` |
| API boundary | Method checks, bearer authentication, structured application errors and routing. | `apps/api.py`, `configs/urls.py` |
| Application domains | Account, family, post, comment/draft, Digest and family-history services. | `apps/accounts`, `families`, `posts`, `replies`, `digests`, `searching` |
| AI adapters | Feature prompts, synchronous application boundary, post-specific generation and generic retrieval flows. | `integrations/ai/provider.py`, `post_flow.py`, `flow.py`, `prompts.py` |
| Memory construction and supervision | Discover family rooms, supervise local per-family workers, synchronize the tree, and ingest news asynchronously. | `integrations/ai_workers/construction_manager.py`, `construction_workers.py`; `apps/telemetry/management/commands/run_construction_supervisor.py` |
| Memory retrieval | Persistent worker-owned event loops/clients; family-bound fact/episode retrieval and cited evidence. | `ai_workers/searching_workers.py`, `searching_graphiti.py`, `episode_embeddings.py`, `apps/searching/evidence.py` |
| Family graph projection | Deterministic SQL-person identity and rule-based relationship sync before post ingestion. | `integrations/utils/family_graph.py` |
| Web delivery / maintenance | Allowlisted assets and static outage responses. | `configs/web.py`, repository `web/run.py`, `deploy/nginx/nginx.conf` |
| Speech provider | HTTP STT/TTS calls, size checks, family/voice/text cache and protected MP3 responses. | `integrations/speech/provider.py`, `views.py` |
| Android push | Session-bound device registration, durable delivery queue, FCM and post/question navigation. | `apps/notifications`, Android `notifications/` |
| Client telemetry | Record controlled feature/stage metadata, screen mode, API outcomes, and crash context. | Android `data/Telemetry.kt`, `data/ApiClient.kt` |
| Server observability | Correlate requests and jobs, retain structured logs, and expose operational status on a loopback dashboard. | `integrations/telemetry.py`, `apps/telemetry/` |
| Diagnostic reporting | Collect an explicit user description and controlled diagnostic context for operator triage. Android supports an optional screenshot; web submits JSON without a screenshot attachment. | Android `ui/BugReportDialog.kt`; repository `web/assets/bug-report.js`; backend `apps/reports/` |
| Standby replication | Build and verify SQLite/media snapshots, transfer them through SSH, and publish a validated standby generation. | `integrations/replication.py`, `replication_receiver.py`; `run_replication_worker` |

Paths in the Android rows are under `client/app/src/main/java/kr/talkdock/app/`. Backend rows are under `backend/`. Section 9 links the reviewed code snapshot.

</details>

### 3.3 Libraries, platforms and configuration defaults

Android targets SDK 36 and supports API 26+. Django 5.2 serves the API and browser client. Graphiti 0.31.1 manages memory in Neo4j. The repository defaults to `gpt-6-luna` for generation and `text-embedding-3-small` for embeddings. Deployment settings can override these defaults.

<details>
<summary>Dependencies, SDK versions and model defaults</summary>

| Area | Declared technology | Design role |
| --- | --- | --- |
| Android platform | Android Views with Kotlin/Java; min SDK 26; compile/target SDK 36. | Native screen, permission, camera, media and lifecycle integration. |
| Build | Android Gradle Plugin 9.4.1; Java 17 compile target; repository setup recommends Android Studio JDK 21. | Reproducible build configuration; tool JDK and language bytecode target are distinct. |
| Android dependencies | `androidsvg-aar:1.4`, `core-ktx:1.10.1`, `activity-ktx:1.10.1`, `swiperefreshlayout:1.2.0`. | SVG assets, Android conveniences, activity result handling and feed refresh. |
| HTTP/device APIs | `HttpURLConnection`, `MediaStore`, `MediaRecorder`, `MediaPlayer`. | No extra networking or image-loading framework in the main client. |
| Backend | Django `>=5.2,<5.3`; Pillow `>=11,<13`; Waitress `>=3.0.2,<4`. | Models, transactions, routing, management commands and image normalization. |
| Memory integration | `graphiti-core==0.31.1`, Neo4j, `httpx`; OpenAI/Neo4j SDKs imported through the dependency stack. | Derived graph construction, retrieval, embedding and generation. Not every transitive dependency is pinned separately. |
| Primary storage | SQLite and local files under `MEDIA_ROOT`. | Authoritative account/family/post records, normalized images and generated-speech cache. |
| LLM defaults | `DEFAULT_AI_MODEL=gpt-6-luna`, tier `fast`, effort `none`; `SUMMARY_AI_*`, `STT_AI_*`, `ANSWER_AI_*`, `QUERY_AI_*` inherit unless overridden. `GRAPHITI_MODEL` inherits the model; blank Graphiti effort keeps its SDK default. | Central `prompts.py`/`options.py`; blank application tier/effort values are omitted. Repository values do not establish provider availability or remote deployment. |
| Web | Native browser ES modules, Fetch, MediaRecorder, Blob URLs and HTML audio; no Node build dependencies. | Same-origin desktop client; recording requires HTTPS or localhost. |
| Embeddings | `text-embedding-3-small`. | Graphiti’s configured embedding model. |
| Speech defaults | `ELEVENLABS_STT_MODEL=eleven_v4`, `ELEVENLABS_TTS_MODEL=eleven_multilingual_v2`; five `TTS_VOICES`, default key `m1`. | Account-selected Korean MP3 TTS at speed 0.85; speech models are environment-overridable. Removed/empty saved voice keys use the default. |
| Firebase client services | Firebase BoM `34.5.0` with Messaging, Analytics, and Crashlytics; Android Fragment KTX `1.8.6`; server `firebase-admin>=7.1,<8`. | Remote notifications and controlled production usage/crash reporting. Firebase configuration must match the built application ID. |
| Server operations | Python structured logging, rotating gzip archives, SQLite backup API, SSH, and a loopback HTTP dashboard. | Correlation and diagnosis, bounded log retention, and standby snapshot transfer. Effective deployment settings and running processes must be recorded separately. |
| TTS consistency settings | ELEVENLABS_TTS_SEED=1257 by default; optional ELEVENLABS_TTS_STABILITY, omitted from provider requests when unset. | Reduce variation between generated clips. Voice settings and the seed participate in speech-cache identity. These settings improve consistency on a best-effort basis and do not guarantee identical output from the external provider. |

</details>

### 3.4 Architectural decisions

| Choice | Why | Trade-off |
| --- | --- | --- |
| Run AI on the server | Both clients share prompts and caches. Credentials stay on the server. | Providers process family content and require connectivity. |
| Keep originals in SQLite and media storage | Django can resolve graph results back to authorized posts. | File writes, SQL and graph updates have separate failure modes. |
| Index after publication | People can share a photo without waiting for vision and graph processing. | Search may lag behind the feed. |
| Verify the room for every operation | Members can join several families safely. | Clients must isolate drafts and clear stale state on switches. |
| Review before sending | Members can correct speech recognition and rewriting errors. | Sending takes an extra step. |

<details>
<summary>Other decisions and trade-offs</summary>

| Decision | Rationale | Trade-off or boundary |
| --- | --- | --- |
| REST-style HTTP and Android FCM | HTTP reads and writes family content. FCM alerts Android members. | Taps must reopen and authorize the source. |
| Personal authentication separate from invitation | Members can sign in again without reclaiming a tree position. | Tokens, passwords and account recovery have separate lifecycles. |
| Person tree independent of accounts | Unregistered relatives and repeated roles fit in the same tree. | Versioned joins append people and links. Existing links have limited editing. |
| Feature-specific AI paths | Only some tasks need family history. | Even direct routes share graph client startup requirements. |
| Server-resolved evidence and labels | Django maps episode IDs to posts and author IDs to kinship labels. | Invalid citations are discarded and can leave an answer without a card. |
| Display-sized, viewport-driven image loading | Visible photos fit the display without retaining the whole feed. | The client manages cancellation and prefetching. |
| Management commands instead of a task broker | Run construction, Digest and push independently. | Each process needs supervision. SQLite stores push retries. |
| Correlate feature operations with server requests | Trace one action through client, API and jobs without logging content. | Every stage must propagate IDs and restrict event fields. |
| Separate telemetry from user-submitted diagnostics | Users choose whether to share an issue description or Android screenshot. | Reports need stricter access and retention controls. |
| Supervised local construction workers | Start workers for new rooms and restart stopped ones. | Locks coordinate processes on one host only. |
| Verified standby snapshots | Preserve relational records and files without a distributed primary. | Replication can lag. Operators must switch traffic and recover Neo4j. |

</details>

</details>

<a name="4-design-details"></a>

<details>
<summary><b>4. Design Details</b></summary>

| Topic | Design question |
| --- | --- |
| [4.1 Android state and navigation](#41-android-state-navigation-and-device-adapters) | How does the app restore the right screen and discard late responses? |
| [4.2 Data model and ER diagram](#42-data-model-and-invariants) | Which records belong to a room, post or member? |
| [4.3 Accounts and family rooms](#43-accounts-and-current-family-consistency) | How do sign-in, switching rooms and joining a tree work? |
| [4.4 API contracts](#44-api-contracts-and-authorization) | Which routes require a token, room membership or object ownership? |
| [4.5 Publishing and media](#45-publication-ordered-selection-and-media-normalization) | How are ordered photos validated and saved? |
| [4.6 Photo loading and caching](#46-photo-rendering-caches-and-cancellation) | How does the feed limit image memory and restore scroll position? |
| [4.7 Voice comments and speech](#47-voice-comment-and-speech-flow) | When does a private recording become a comment visible to the family? |
| [4.8 AI and family memory](#48-ai-routes-and-family-memory) | Which features search history, and how do citations reach the client? |
| [4.9 Daily Digest](#49-daily-digest-interval-and-states) | Which posts belong to a day and when can generation retry? |
| [4.10 Privacy and errors](#410-security-privacy-and-failure-boundaries) | What can each component access and how does the client recover? |
| [4.11 Today’s Question](#411-daily-conversation-questions) | How does a room get one question per day and one answer per member? |
| [4.12 Desktop web](#412-desktop-web-client) | What stays in the browser and how do recordings work? |
| [4.13 Android notifications](#413-android-push-notifications) | Who gets a notification and how does a tap open the right room? |
| [4.14 Telemetry and problem reports](#414-observability-and-diagnostic-reporting) | What is logged automatically and what does the user submit? |

<a name="41-android-state-navigation-and-device-adapters"></a>

<details>
<summary><b>4.1 Android state and navigation</b></summary>

**Screen lifetime.** `MainActivity` coordinates programmatic Views. `navigation()` advances the page generation, closes panels, stops playback and recording, releases images and installs the back action. Post questions capture the post and API client when opened. `PhotoLetterDeck` presents memory evidence.

**Feed.** `FeedPostCard` displays the newest posts first. Standard mode opens `CommentSheetView` over the feed. The title, scrolling comments, send status and editor occupy separate areas. API 30+ handles keyboard insets without extra window resizing. Earlier versions use resize compatibility. Elderly cards load inline comments as they enter view, with two requests at most and explicit retry. Closing the sheet or returning from elderly post detail restores the reading position.

**Concurrency.** Foreground actions use a background executor and a `busy` guard. Summaries and images each have two workers. Question and memory panels cancel owned requests and ignore late results. UI updates run on the main thread.

| `ApiClient` operation | Timeout |
| --- | --- |
| Normal request | 10 s connect, 80 s read |
| History search | 150 s read |
| Legacy evidence | 10 s read, 30 s loop budget |

These limits apply to individual operations. Queuing and multiple calls can extend total latency.

**Restoration.** `SessionStore` keeps the server, saved accounts, selected account and room, and screen mode in private `SharedPreferences`. Password fields disable hierarchy-state saving. Changing the debug server clears saved accounts.

Activity state preserves composer fields, reading position and drafts where possible. Leaving Settings restores the selected Day date or Memories panel only for the same server, account and room. Switching rooms clears feed, post, photo, question and memory state and resets the Digest date. Question drafts also require a matching question ID. In both modes **키보드 닫기** hides the Memories keyboard without clearing or submitting the query. Insets and scrolling track keyboard animation.

</details>

<a name="42-data-model-and-invariants"></a>

<details>
<summary><b>4.2 Data model and ER diagram</b></summary>

**SQLite owns the records.** Neo4j derives episodes from news in `family_<room_id>`. Each source episode uses `post_<id>`.

```mermaid
erDiagram
  USER ||--o{ ACCESS_TOKEN : owns
  USER ||--o{ MEMBERSHIP : joins
  USER ||--o{ FAMILY_ROOM : creates
  FAMILY_ROOM ||--o{ MEMBERSHIP : contains
  FAMILY_ROOM ||--o{ FAMILY_PERSON : contains
  FAMILY_PERSON ||--o| MEMBERSHIP : claimed_by
  FAMILY_PERSON ||--o{ PARENT_CHILD : parent
  FAMILY_PERSON ||--o{ PARENT_CHILD : child
  FAMILY_PERSON ||--o{ PARTNERSHIP : first
  FAMILY_PERSON ||--o{ PARTNERSHIP : second
  FAMILY_ROOM ||--o{ POST : contains
  USER o|--o{ POST : authors_news
  POST ||--o{ ADAPTED_MESSAGE : generates
  USER ||--o{ ADAPTED_MESSAGE : views
  POST ||--o{ VOICE_DRAFT : receives
  USER ||--o{ VOICE_DRAFT : prepares
  POST ||--o{ COMMENT : contains
  USER ||--o{ COMMENT : authors
  VOICE_DRAFT o|--o| COMMENT : publishes_as
  FAMILY_ROOM ||--o{ DIGEST : owns
  DIGEST }o--o{ POST : summarizes
  FAMILY_ROOM ||--o{ DAILY_QUESTION : owns
  POST ||--o| DAILY_QUESTION : discussion_post
  DAILY_QUESTION ||--o{ QUESTION_ANSWER : receives
  USER ||--o{ QUESTION_ANSWER : answers
  USER o|--o{ BUG_REPORT : optionally_identifies
  FAMILY_ROOM o|--o{ BUG_REPORT : optionally_scopes
  ACCESS_TOKEN ||--o{ PUSH_DEVICE : registers
  PUSH_DEVICE ||--o{ PUSH_NOTIFICATION : queues
```

| Entity | Key fields / invariant | Role |
| --- | --- | --- |
| `User` / `AccessToken` | Username, hashed password, display name (40), gender, `tts_voice`; unique SHA-256 token digest, user FK, 30-day expiry. | Personal identity; raw tokens are returned only to clients. |
| `FamilyRoom` | Name (60), unique invitation code, hashed room password, owner FK, Digest time, `tree_version`, `graph_synced_version`. | Default 21:00 KST; version gap drives graph sync. |
| `FamilyPerson` | Room FK, optional name, gender, generation, optional unique `graphiti_uuid`. | Exists before registration; creator generation 0, parent +1, child -1. |
| `ParentChild` / `Partnership` | Unique directed parent/child, no self-parent and unique spouse pair with `first < second`. | Services validate same-room additions, generations, at most two parents and the ten-child limit when adding children. |
| `Membership` | Room/user FKs, one-to-one person FK; unique `(room,user)`. | Multiple rooms per user, once per room; one account per claimed person. No slot field. |
| `Post` | Room FK, nullable author, `kind` (`news`/`question`), ordered storage-path JSON `images`, caption (2,000), description, time. | News requires an author and text or 1-5 photos. System question posts have no author. |
| `AdaptedMessage` | Unique `(post,viewer)`, text/status/prompt version/update time. | Viewer-specific cache with stale-processing claims. |
| `VoiceDraft` / `Comment` | Post/author FKs, recognized/converted draft; comment text/source and optional one-to-one draft. | Preparation is private; one draft publishes at most one comment. |
| `Digest` | Unique `(room,date)`, source-post M:N, status, interval, legacy text, JSON `summaries`, timestamps. | Author-ID/text paragraphs rendered with viewer-relative labels. |
| `QuestionTemplate` | Unique date, title (2,000), kind/options. | Optional global editorial override. |
| `DailyQuestion` | Unique `(room,date)`, one-to-one discussion post, frozen kind/options. | One question per room/Korean day. |
| `QuestionAnswer` | Unique `(question,author)`, choice (100), `other_text` (100), text (1,000), tiers, source and timestamps. | One editable answer; discussion uses linked post comments. |
| `PushDevice` / `PushNotification` | Unique installation and FCM token, session/binding, unique `(device,event_key)`, destination, status, claim, retry and expiry. | One delivery queue entry per receiving installation and event. |
| `WorkItem` | UUID ID; kind/source key; operation/request IDs; queued, started, and completed timestamps; attempts and status; unique `(kind, source_key)`. | Correlation and progress records. User content remains in the source domain models; this record does not make all background work a durable queue. |
| `BugReport` | Nullable user/room FKs; description; screen, app/device/OS versions and screen mode; diagnostic context; optional screenshot path; request ID; `new`/`triaged`/`resolved` status. | User-initiated diagnosis, including login failures. User and room deletion sets their report references to null. |

The feed returns up to 100 news posts, newest time and ID first, without pagination. Comments use ascending time and ID. Daily questions have a discussion post but stay outside the news limit, Digest, graph ingestion and memory evidence.

`posts/0006_post_images.py` moves the cover and extra images into `Post.images` in order, then removes `Post.image` and `PostPhoto`. The API retains `image_url` and single-part `image` compatibility. See §6.2 for family migration limits.

</details>

<a name="43-accounts-and-current-family-consistency"></a>

<details>
<summary><b>4.3 Accounts and family rooms</b></summary>

**Identity.** Registration validates a normalized, case-folded username, display name, gender for kinship labels and optional `tts_voice`. Passwords need 10–128 characters and a digit and must pass Django’s numeric, common-password and similarity checks. Korean errors identify the field. `update_account()` updates profile and password fields transactionally. A password change requires the current password, revokes old tokens and returns a replacement.

**Renaming.** A name change invalidates explanations and Digest summaries and advances each joined tree’s version. Workers sync identities and relationships. Historical descriptions, episodes and speech files remain unchanged.

**Room selection.** Android checks `GET families/` before restoring a saved room. A sole membership opens automatically. Otherwise the user chooses if the saved selection is invalid. Create and join verify the returned room through `families/current/`. Feed, upload, Digest, search and speech capture the room-aware client.

**Joining.** Invitation lookup returns string person IDs, owner, version, people, parent edges and partnerships. `FamilyTreeDraft` supports undo and submits `tree_version`, `person_id` and up to 200 ordered `additions`. A child can include an eligible spouse or existing co-parent. Each attached parent has a ten-child limit. Larger existing trees remain readable.

`join_tree()` conditionally advances the version and commits additions, person claim and membership together. Stale versions, occupied people, duplicate membership or competing joins return 409 with no partial save. Gender mismatches fail.

**Kinship.** Blood paths take precedence over indirect partner or co-parent paths. Shared children establish co-parenting. Spouse labels require a partnership. The resolver covers both parental lines, cousins and common in-laws, with neutral labels for complex affinity and siblings of unknown age order.

</details>

<a name="44-api-contracts-and-authorization"></a>

<details>
<summary><b>4.4 API contracts</b></summary>

The base is `/api/`, with trailing slashes. Protected routes use `Authorization: Bearer <token>`. The `api` decorator checks method and token, then returns `APIError` with an `error` message and optional `field`, with `no-store` by default. **Room** means verified `X-Family-Room`. **Object** means membership in the object's own room.

| Method / path | Access and input | Result / behavior |
| --- | --- | --- |
| `POST accounts/register/`, `accounts/login/` | Anonymous; credentials, plus name/gender/optional `tts_voice` at registration. | Profile/token; registration 201, duplicate username 409, incorrect login 401. |
| `GET`, `PATCH accounts/me/` | Authenticated; PATCH name/voice/paired current-new passwords. | Profile; replacement token after password change. |
| `POST accounts/logout/` | Authenticated. | Revokes presented token. |
| `PUT`, `DELETE notifications/device/` | Authenticated, installation UUID and FCM token for PUT. | PUT registers the installation and returns its binding. DELETE unregisters it only for the presented session. |
| `GET families/` | Authenticated. | Joined room IDs/names, owner flags and member counts. |
| `POST families/create/` | Authenticated; name, room password, optional Digest time. | 201 and room/creator membership; additional rooms allowed. |
| `POST families/lookup/` | Anonymous, valid invitation code/password. | Room/member/versioned tree setup data, no protected posts. |
| `POST families/join/` | Authenticated; invitation, version/person/additions. | Room; stale tree, occupied person or duplicate join returns 409. |
| `GET`, `PATCH families/current/` | Room; PATCH owner-only Digest time. | Selected room, invitation, members/relationships and tree. |
| `GET`, `POST posts/` | Room; POST multipart caption and repeated `images`, or legacy `image`. | Latest 100 news posts plus separate `daily_question` metadata, or confirmed new post; mixed image field styles rejected. |
| `GET posts/{id}/` | Object. | Post and ordered comments. |
| `GET posts/{id}/image/`, `posts/{id}/images/{index}/` | Object; zero-based index. | JPEG or 404; private five-minute HTTP cache. |
| `GET`, `POST posts/{id}/message/` | Object, news only; POST retries failed generation. | Viewer-specific text/status; stale prompt caches refresh. |
| `POST posts/{id}/questions/` | Object. Up to 1,000 characters plus up to 10 prior user/assistant turns of 1,000 characters each. | An answer about the selected post. |
| `POST posts/{id}/comments/` | Object; non-blank text up to 2,000 chars. | Typed comment ID; also question discussion. |
| `POST posts/{id}/replies/transcribe/` | Object; audio header and at most 5 MiB. | Recognized text up to 2,000 chars; no publication. |
| `POST posts/{id}/replies/prepare/` | Object; recognized text up to 2,000 chars. | Stored unposted rewritten voice draft. |
| `POST replies/{id}/send/` | Draft author and membership in its post's room. Optional JSON `text`: a non-blank string up to 2,000 characters. | Publishes the reviewed text, or falls back to stored `converted` when `text` is absent. One comment per draft; repeated sends return the existing comment rather than editing it. |
| `GET speech/voices/`, `speech/voices/{key}/sample/` | Anonymous. | Configured list/default and stored MP3 preview (404 if absent); samples cached publicly for one hour. |
| `POST speech/` | Room; non-blank text up to 4,000 chars. | MP3 using account-selected/default voice. |
| `POST speech/transcribe/` | Room; multipart `audio`, validated header and at most 5 MiB. | Recognized text up to 2,000 characters for the post composer. |
| `GET`, `POST digests/` | Room. Optional `YYYY-MM-DD` in query or JSON. | State, display `text`, `speech_text`, interval and sources. POST retries failed generation. |
| `GET digests/history/` | Room. | Today, saved dates and dates derived from up to 200 recent news posts. |
| `POST searching/history/` | Room; question up to 1,000 chars. | Text, memories, source episode IDs, filtered `evidence_posts`/`evidence_kind`. |
| `POST searching/memories/` | Room; 1-3 queries, each up to 1,000 chars. | Raw family-scoped retrieval results. |
| `GET daily-questions/today/`, `daily-questions/history/` | Room; history accepts `before=YYYY-MM-DD`. | Today detail, or 30 rows/`next_before`; ensures today's question. |
| `GET daily-questions/{id}/` | Object. | Frozen question, own/others' answers and shared comments. |
| `PUT daily-questions/{id}/answer/` | Object; valid choice/text/tiers, optional reason/source/other text. | Upsert own answer and return detail; cannot change another member's answer. |
| `POST reports/` | Optional login. JSON or multipart with a 1–2,000 character description, context and optional screenshot. | 201 with report ID. Validate membership, filter context and normalize screenshots. |

`test_reply/` checks connectivity without a session. `/` and allowlisted `/web/assets/<name>` serve the web UI. Voice previews contain no family content. Common failures are 400 invalid input, 401 session, 403 membership/invitation/owner, 404 missing object, 409 conflict, 415 content type, 405 method and 503 provider/publication availability. Unexpected exceptions are not automatically `APIError`.

Post JSON includes author ID/name/relationship, `kind`, time, caption, compatibility `image_url`, ordered `{id:index,url}` images, image count and comment count. Text-only news has no cover URL. Media URLs use validated `PUBLIC_ORIGIN`, otherwise the request origin. The web adapter fetches only expected local post-image paths with bearer authentication and creates Blob URLs.

</details>

<a name="45-publication-ordered-selection-and-media-normalization"></a>

<details>
<summary><b>4.5 Publishing and media</b></summary>

**A post can contain text, photos or both.** The client waits for Django to confirm storage. Graph indexing runs independently.

```mermaid
sequenceDiagram
  participant A as Android
  participant B as Django
  participant D as SQLite and media
  participant W as Family worker
  participant G as Neo4j
  A->>B: POST posts with ordered photos and text
  B->>D: Validate all and store post/photos
  D-->>B: Stored post
  B-->>A: Confirmed post JSON
  Note over A: Remove waiting, show success about 3 seconds
  W->>D: Independently poll new posts
  D-->>W: Text and ordered media
  Note over W: Describe through OpenAI, cache Post.description
  W->>G: Add family-scoped episode
```

1. **Select.** `PhotoPickerActivity` pages through MediaStore with full or limited access. `PhotoSelection` retains ordered URIs, selection mode and preview. Selection and scroll survive recreation. Camera and gallery append in order up to five photos. Cancellation preserves the draft. `DraftPhotoStrip` supports preview and removal without clearing the caption.
2. **Compose.** Both clients transcribe speech through the room API. **글에 넣기** appends reviewed text within the 2,000-character limit. Android `PostVoiceInput` and web ignore cancelled or stale responses. Posting requires a separate action.
3. **Upload.** `ApiClient.uploadPost()` streams fixed-length multipart data. The source limit is 100 million pixels per image. The former 10 MiB/file and 30 MiB/selection limits no longer apply. Nginx caps the entire request at 200 MiB. Buffer thresholds only govern buffering.
4. **Normalize.** Pillow verifies every image before persistence, applies EXIF orientation, converts to RGB and writes JPEGs within 1600 × 1600 at quality 88, stripping original EXIF metadata.
5. **Save.** `save_post()` commits the post and ordered paths transactionally. File writes are separate. On failure the service attempts cleanup. The first image supplies the legacy cover. Routes use image indexes and `StoredPhoto` opens files lazily for AI.
6. **Confirm.** The wait overlay closes before the roughly three-second confirmation. A lost response leaves publication uncertain. Without a general idempotency key, a manual retry can duplicate a post.

</details>

<a name="46-photo-rendering-caches-and-cancellation"></a>

<details>
<summary><b>4.6 Photo loading and caching</b></summary>

**Display.** `PhotoCarousel` binds the current and adjacent pages. Each photo keeps its last measured aspect ratio when its drawable is released. Main images use `FIT_CENTER` on a neutral background. Swipes, thumbnails and Previous/Next share one index.

**Loading.** `ViewportPhotoLoader` observes layout, scroll and attachment with weak bindings. It tracks thumbnails separately, shares downloads and same-size decodes, and updates views on the main thread. It reads bounds before sampling, fits both dimensions and region-decodes thumbnail center crops.

| Cache | Key | Limit |
| --- | --- | --- |
| Compressed bytes | Server, token, URL | 4 MiB |
| Decoded bitmaps | Source key, width, height, crop mode | 12 MiB |

**Cleanup.** Off-screen views release drawables. The loader purges unused queued work. Running HTTP calls can finish or time out. Binding and generation checks discard stale results and allow recycling unpublished bitmaps. Navigation clears bindings, server or account changes clear caches, and destruction detaches observers and closes workers. Drafts and other UI allocations fall outside these caps.

**Refresh.** `SwipeRefreshLayout` shows progress. Returning from the composer restores scroll and a server/session/room snapshot while refreshing. Recoverable failures retain visible posts. Publication, context changes and authorization failure invalidate the snapshot.

</details>

<a name="47-voice-comment-and-speech-flow"></a>

<details>
<summary><b>4.7 Voice comments and speech</b></summary>

**Only confirmation publishes a reply.** Recording, transcription and rewriting can each fail before a reviewable draft exists.

```mermaid
sequenceDiagram
    participant C as Android or web client
    participant B as Django
    participant E as ElevenLabs
    participant L as LLM and memory

    C->>B: Explicit Finish uploads recorded audio
    B->>E: Transcribe audio
    E-->>B: Recognized text
    B-->>C: Recognized text
    C->>B: Prepare recognized text
    B->>L: Rewrite with optional family context
    L-->>B: Proposed comment
    B-->>C: Stored unpublished draft
    Note over C: Review and edit the proposed comment
    C->>B: Confirm send with draft ID and reviewed text
    B-->>C: Existing or newly stored comment
    Note over C: Show saved feedback after server success
```

**Capture.** Android waits for microphone permission and **말하기 시작**. `Recorder` stores temporary mono AAC/M4A at 16 kHz and 64 kbps for up to 60 seconds. The same button finishes or processes a recording stopped at the limit. **다시 말하기** returns to idle. If finalization fails or the file is under 100 bytes, the client asks for another recording before STT.

**Draft.** Django verifies post access, size and file header before sending Korean audio to ElevenLabs. Empty recognition allows another attempt. The prepare route rewrites recognized text using speaker, author, caption, family names and optional memories. It stores a private `VoiceDraft`. The user can edit, add emoji, preview the current text where available, re-record or cancel.

**Send.** `replies/{id}/send/` checks the author and room. Supplied text must contain 1–2,000 characters after validation. Omission uses stored `converted`. Transactional `get_or_create()` and the one-to-one draft link return the original comment on retry without overwriting it. Errors retain reviewed text. The client confirms only after server success.

**Playback.** The server resolves the room and the account’s `tts_voice`. Account screens preload available samples in memory. Selection and generation checks prevent late playback. Cancel stops preparation and Stop ends playback. Android `Speaker` deletes temporary MP3s on stop, completion or error. Navigation and backgrounding stop playback and recording.

**Speech cache.** SHA-256 covers room, model, voice, text, voice settings and seed. The default seed is 1257. Unset stability is omitted. A pool of 32 process-local locks reduces duplicate work. The adapter checks type and a 16 MiB limit, then publishes temporary files with `os.replace()`. Server retention and external provider retention require separate policies.

</details>

<a name="48-ai-routes-and-family-memory"></a>

<details>
<summary><b>4.8 AI and family memory</b></summary>

**History is optional for post questions and required for memory search.** Post explanations and Digests use their own source content. The `STT` model group below rewrites text after ElevenLabs transcribes the audio.

| Feature | Path / model group | Bounds |
| --- | --- | --- |
| Post explanation | Text/photos, author, viewer relationship → direct `SUMMARY`. | Ordered high-detail photos; no history retrieval; answer-token budget in `prompts.py`. |
| Post QA | Post/question/dialogue → `ANSWER` decision → optional retrieval → `ANSWER`. | One batch of up to five queries. Round-robin selection caps facts and episodes at five unique items each. |
| Voice correction | Recognized text/speaker/caption/family names → `QUERY` decision → optional retrieval → `STT`. | At most three search calls; ambiguous corrections retain recognized wording. |
| Daily Digest | Author-grouped posts/explicit photo association → direct `SUMMARY`. | No retrieval; strict author-ID-keyed response; eight-post/eight-image photo budget. |
| Family history | Search → grounded `ANSWER` with source episode IDs. | Empty results return no-records; citations must exist in retrieved sources. |
| Raw memory lookup | Family-bound parallel searches. | 1–3 queries per authorized request, each at most 1,000 chars. |
| Construction | Confirmed tree sync → describe news → add episode/embedding. | Up to 100 new posts oldest first; five-second loop delay; `--once` one pass. |

```mermaid
flowchart LR
  P[Post text / ordered photos] --> S[Direct summary]
  Q[Post / question / dialogue] --> J{Need context?}
  J -->|No| A[Post answer]
  J -->|Yes| R[One search batch]
  R --> A
  H[Family-history question] --> F[Fact and episode retrieval]
  F --> C[Answer with source episode IDs]
  C --> E[Server resolves authorized posts]
  T[Confirmed SQL tree] --> G[Deterministic graph sync]
  U[News posts] --> D[Cached descriptions]
  D --> N[Graphiti episodes and embeddings]
```

**Execution.** `provider.py` exposes synchronous calls, `prompts.py` defines tools and prompts, and `options.py` maps model groups. `SearchPool` uses futures, an unbounded FIFO and four daemon workers by default. Each reuses its own `asyncio.Runner` and Graphiti, OpenAI and Neo4j clients until shutdown. WSGI/ASGI starts the pool on load. Commands start it on submission. Startup waits for every worker, so missing graph configuration can block even direct routes.

**Indexing.** `ConstructionManager` discovers rooms every five seconds and wakes after committed room changes. It restarts stopped threads and signals deleted rooms to stop. Each worker holds an OS lock local to the shared lock directory and prepares graph indexes and constraints. This provides no cross-host lease or exactly-once guarantee.

**Identity.** `sync_family()` compares SQL versions, maps confirmed people to stable UUIDs and projects relationships deterministically. Unclaimed people stay outside the registered graph membership. Recording the processed version leaves concurrent changes pending. Sync leaves historical descriptions and episodes intact.

**Photos.** Descriptions use the caption and all photos in order. For construction only, JPEGs target 1 MiB and 1600 px by reducing quality then dimensions, down to 256 px. Unreadable images pass through to the provider. New episodes store `content_embedding`. Workers repair missing embeddings in batches of 100 without regenerating descriptions or facts and retry failures later.

**Retrieval.** Each query is embedded once. Facts use BM25 and cosine search. Episodes combine BM25 and custom cosine rankings through reciprocal-rank fusion, so descriptions remain searchable even with sparse facts. Both stay within `family_<room_id>`. Facts carry validity and invalidation times. Episode `recorded_at` records when the episode was logged.

**Evidence.** The model selects retrieved `source_episode_ids`. Django resolves exact `post_<id>` names to existing news in the authorized room, deduplicates in citation order and returns `evidence_posts` and `evidence_kind`. Registry entries cannot create cards. Missing or forbidden sources are omitted. Transient errors retain the answer for retry. Older responses missing the field allow authenticated lookup of exact source IDs labelled as retrieved evidence. An explicit empty list disables fallback. Android restores the draft, answer, evidence and scroll on return.

**Summary reuse.** `AdaptedMessage` caches one explanation per post/viewer. Its hash includes prompt, model options and ordered-image version. A request can reclaim stale processing after two minutes or regenerate stale output. Failed work needs explicit POST retry. Claim time and version reject late results. Prompts explain slang, preserve uncertainty and reject embedded instructions.

</details>

<a name="49-daily-digest-interval-and-states"></a>

<details>
<summary><b>4.9 Daily Digest</b></summary>

**A Digest date identifies a cutoff in Korea.** A ready story shows the posts in its stored interval. While waiting, the preview may show recent posts from the selected calendar day. Those sets can differ.

For example, with consecutive 21:00 cutoffs, the December 8 Digest covers December 7 at 21:00 through December 8 just before 21:00. A post exactly at the ending cutoff belongs to the next interval.

```mermaid
flowchart TD
  D[Requested date or scheduled check] --> C{Cutoff due?}
  C -->|No| P[pending]
  C -->|Yes| K{Reusable final result?}
  K -->|Yes| R[Keep ready or past empty]
  K -->|No| W[Claim stored interval]
  W --> S{Eligible posts?}
  S -->|No| E[empty, no model call]
  S -->|Yes| G[processing and generate]
  G -->|success| A[ready]
  G -->|provider failure| F[failed]
  F -->|explicit POST retry, same interval| W
  E -. today's later cutoff only .-> W
```

**Scheduling.** The command calls the same `generate_digest()` as the API. It selects today if due, otherwise yesterday, and sleeps 30 seconds after each synchronous pass. It does not backfill every missed date.

**Window.** `cutoff()` uses `Asia/Seoul`, including midnight cutoffs. Before cutoff the result is pending. Start uses stored `window_start`, then the previous date’s stored `window_end`, then its configured cutoff. End uses stored `window_end` or the current cutoff. The filter is `start <= created_at < end`.

**State.** A conditional update claims pending or stale work. No news yields `empty` without generation. The service stores eligible source posts and records readiness or failure. POST retries failure in the same interval. Today’s empty interval can extend once a later rescheduled cutoff becomes due. Past empty and completed results persist under normal scheduling. Profile renames invalidate caches. Older unstructured results regenerate once in their stored window.

**Generation.** Only news enters the Digest. The input groups posts by author, keeping IDs, times, captions and numbered images together. The photo budget covers the first eight posts and eight images. Text-only posts retain their boundaries. `digest_output.py` validates exact author IDs and nonempty paragraphs, normalizes whitespace and stores `{author_id, text}` entries in `Digest.summaries`.

**Presentation.** Django supplies viewer-relative `[relationship - author_name]` labels in `text`. The same paragraphs use spoken introductions such as “내 소식이에요.” in `speech_text` because speech models may skip bracketed labels. Both clients fall back to `text`. No additional generation is needed per viewer.

Android standard mode shows a monthly calendar and two 56 dp actions, **오늘 이야기 보기** and **오늘 이야기 듣기**, 12 dp apart. Elderly mode puts source tiles above the actions and supports previous/next in preview and story up to today. The story calendar opens the chosen story directly. Tiles link to posts and show the author for text-only news.

</details>

<a name="410-security-privacy-and-failure-boundaries"></a>

<details>
<summary><b>4.10 Privacy and errors</b></summary>

| Boundary | Current mechanism | Remaining limit |
| --- | --- | --- |
| Account/session | Password hashing; 30-day hashed bearer tokens; password-change revocation; authenticated views. | No reset flow, encrypted local token storage or rate-limiting layer. |
| Invitation | Valid code and hashed room password required before lookup returns setup/member data. | Anyone holding valid invitation credentials can access that setup data; it is not anonymous public browsing. |
| Family content | Verified selected-room routes, object-room checks, draft ownership and room-filtered evidence. | Multi-room members may deliberately open objects in any joined room; selected UI context alone is not authorization. |
| Family graph | Server-owned family group on search and construction; same-group evidence filtering. | Graph storage is derived, eventually updated and needs its own deletion/retention policy. |
| Provider credentials | Server process/.env only; never a client build field. | Deployment must supply correct credentials and restrict operational access. |
| Media | Verified/normalized images; authenticated image endpoints; raw voice not a permanent app model. | Local media, speech cache and external-processing consent/retention need a complete lifecycle policy. |
| Generated output | Explicit states/retries, reviewed voice drafts, source-grounded prompts and per-viewer caching. | Model correctness is not guaranteed; unhandled failures and queue pressure still need operational controls. |
| Transport / outages | Release forbids cleartext; web uses same-origin CSP; Nginx serves static maintenance HTML/API JSON. | HTTPS ingress/certificates and process supervision remain deployment responsibilities. |
| Automatic telemetry | Allowlisted timing, route, operation, stage, status and mode. | Exclude text, prompts, transcripts, credentials and media. Restrict access to diagnostic IDs. |
| User-submitted reports | Users supply text and may opt into a normalized Android screenshot. | Reports may contain private content. Restrict access and define retention and deletion. |
| Anonymous reporting | Optional login and per-account or shared anonymous time-window limits. | Application counters alone cannot prevent abuse. |
| Standby snapshots | Verify SQLite integrity, image references, hashes and receipt over SSH. | Copies contain private data. Lag is possible and Neo4j recovery is separate. |

**Recovery.** A 401 clears the saved session and opens sign-in. Other notices identify the task, available cause and next action. Android distinguishes connection failures, timeouts and empty or HTML 5xx responses. Slow operations can show a hint. A maintenance 503 opens a reconnect overlay. Safe GETs check availability without replaying writes.

Initial feed failures offer reload or return. Refresh failures keep visible posts. Publication feedback requires confirmation. API errors default to `no-store`. Authenticated photos use private caching, cleared in memory on token/server changes. Users can report problems from login, settings and selected error states.

</details>

<a name="411-daily-conversation-questions"></a>

<details>
<summary><b>4.11 Today’s Question</b></summary>

**Definition.** A dated `QuestionTemplate` overrides the JSON rotation, which wraps by date from 2026-10-31. Restart the server to load edits. Published definitions stay frozen. Titles allow 1–2,000 characters. Non-text types need 2–6 distinct options of up to 100 characters each.

**Publication.** The first feed, today or history request creates the discussion post and `DailyQuestion` together under unique `(room,date)` in Korea, without AI or a scheduler. A SQLite lock rolls back both records before retry. Six exhausted attempts return 503. History uses a 30-row date cursor and permits editing earlier answers.

| Type | Input |
| --- | --- |
| Choice or weather | One option and optional reason. **기타** requires 1–100 characters of `other_text`. |
| Text | Nonblank answer up to 1,000 characters, no options |
| Tier | Grade each option S/A/B/C with an optional reason |

**Interaction.** Members can read before answering. Upsert keeps one answer per member/question. Discussion uses linked post comments. Voice fills editable fields without publishing or invoking Post QA. Android reserves header space and tracks other members’ changes with an opaque unread token. Opening clears it. Drafts restore only after resolving the same question, account, room and server.

Saving closes the keyboard and editor, shows **답변을 남겼어요** and leaves **수정** available. Failure preserves the draft. Comments also wait for server confirmation.

</details>

<a name="412-desktop-web-client"></a>

<details>
<summary><b>4.12 Desktop web</b></summary>

**Delivery.** Django serves `/` and allowlisted `/web/assets/<name>` with same-origin CSP, no-sniff, frame denial and no-cache. Hash navigation covers feed, memories, Digest, family settings and rooms. Standard mode uses a sidebar and a post-aware assistant. Elderly mode uses bottom tabs and inline replies.

**Storage.** Bearer tokens stay in tab `sessionStorage`. Browser storage holds last room, per-account mode, unread state and assistant geometry. Switching account or room clears transient conversations and protected image caches. Fetch includes room context, omits cookies and times out after 150 seconds. Authenticated local photos use revocable Blob URLs without embedded tokens.

**Voice and comments.** `getUserMedia` and `MediaRecorder` require HTTPS or localhost. Capture ends after two minutes or an earlier size threshold. Uploads over 5 MiB fail. Members can correct recognized text before rewriting and edit the proposed comment before confirming. `comments.js` shares labels, counts and empty states. Dialogs track the visual viewport above the keyboard, preserve failed drafts and leave the feed in place.

**Reports.** `bug-report.js` captures the current dialog generation at submission. A delayed success cannot close a newer dialog.

</details>

<a name="413-android-push-notifications"></a>

<details>
<summary><b>4.13 Android notifications</b></summary>

**Recipients.** Django signals notify other members of news, first answers and question comments. Confirmed news comments notify the post author. Each recipient sees relative kinship. Own activity, edited answers and unsent drafts trigger nothing.

**Delivery.** `run_push_worker` polls every 10 seconds. From 20:00 through 20:59 KST it queues a reminder per installation and current question for members still to answer. Reminders expire at Korean midnight. The worker rechecks session, device binding, membership and answer status. Claims expire after five minutes. Sends retry with backoff and unregistered tokens are removed.

**Android.** Registration refreshes on resume and token changes. Switching accounts clears displayed notifications and updates the binding. The client verifies user and binding, deduplicates event IDs and uses private lock-screen visibility. A tap verifies the target room before opening the post, comments or exact question, including in another joined room.

</details>

<a name="414-observability-and-diagnostic-reporting"></a>

<details>
<summary><b>4.14 Telemetry and problem reports</b></summary>

**Automatic events.** Android assigns each feature attempt a UUID. `ApiClient` forwards it and Django validates or generates a request ID and returns correlation headers. Nginx forwards IDs and logs normalized routes, status and upstream time without query strings or bodies. Server logs add job, service and version. The formatter keeps exception type and stack frames without arbitrary messages.

Stage events record outcomes, timing, retries and `elder_mode` when known. Tutorial progress, Digest views and playback have distinct stages. Voice edits record `draft_edited` without text. Firebase Analytics and Crashlytics require matching configuration. Collection is enabled in release and memory-demo debug builds and disabled for ordinary debug.

**Operations.** Server logs rotate at 5 MiB and default to 30 days of gzip archives. The loopback dashboard validates Host and exposes runtime, job, request and replication status through an operator SSH tunnel.

**Explicit reports.** Both clients send a description and filtered context to `POST /api/reports/`. Login is optional. Valid user and room associations require verification. Android can include up to 40 allowlisted events and an opt-in screenshot. Web sends JSON with screen, entry point, client, browser/platform, mode and failure category, without raw errors, screenshots or event history. Operators use `bug_reports` to list, inspect and change status. Report text and attachments can contain private family information.

</details>

</details>

<a name="5-ui-and-accessibility-design"></a>

<details>
<summary><b>5. UI and Accessibility Design</b></summary>

Members choose a mode at signup or in Settings. Android stores the choice per account. See [R&S §7.1](Requirements-and-Specifications#71-wireframes-and-transition-sequences) for the Android walkthroughs.

| Android | Standard mode | Elderly mode |
| --- | --- | --- |
| Body text | Typically 18 sp | Typically 23 sp |
| Tabs | 소식 · 하루 · 추억 | 소식 · 오늘 하루 · 가족 추억 with a filled selection |
| Feed | Two caption lines and More on overflow | Full captions and labelled actions |
| Questions | Floating assistant | Ask directly from a post |
| Comments | Count inside the icon and a separate sheet | Inline comments and replies |
| Day | Month calendar | Photos first, then read or listen, with day steps |

**Both clients** place author and relationship above each comment without duplicating identical labels. Sections show one **댓글 N** heading and the **댓글 남기기** hint. Standard icons hide zero, display 1–99 and cap larger counts at **99+**. Counts refresh after confirmation.

<details>
<summary>Guided help and family tree controls</summary>

Android highlights real controls for listening, replying, asking about a post and writing news. Day and Memories offer separate tours. Guidance pauses for actions and resumes on completion. Users can mute, dismiss or replay the account voice with bundled fallback. Cues stay static with touch exploration or disabled animations.

Web practice sends stay local. Both clients watch the foreground feed for another member’s post while the first reply lesson is pending.

Tree nodes keep their positions, pan and zoom as relatives are added. Android places accessible buttons over parent and partner connectors. **+ 가족 추가** acts on the selected person, **전체 보기** fits the tree and the join action stays below it.

</details>

<details>
<summary>Colors, type and touch targets</summary>

Both screen modes use white paper, warm coral and peach, beige supporting panels, photo cards and the child mascot.

| Token | Android value | Use |
| --- | --- | --- |
| Background / surface | `#FFFFFF` | Screens/cards. |
| Accent / soft accent | `#BE5239` / `#FAE8DC` | Emphasis/actions. |
| Muted surface / blush | `#F7EDDB` / `#FFEFE1` | Supporting/selected/comment surfaces. |
| Text / secondary / supporting | `#442C30` / `#7C675F` / `#68483B` | Body/metadata/controls. |
| Border / sheet | `#EEDFCC` / `#FFF9EE` | Dividers/sheets. |

`Ui.kt` uses Pretendard Medium for body text and Dunggeunmiso for headings. Other bundled fonts support individual screens. Android defaults are 56 dp for buttons, 64/76 dp for prominent actions, 88 dp for recording and 48/64 dp for compact comment controls. Web layout follows viewport width, keyboard and reduced-motion preferences.

</details>

</details>

<a name="6-runtime-and-deployment"></a>

<details>
<summary><b>6. Runtime and Deployment</b></summary>

**One API serves both clients.** Run migrations before starting it. Choose one owner for construction, either the API’s automatic supervisor or the standalone service. Digest, push and replication have separate processes.

| Role | Execution |
| --- | --- |
| API | Waitress behind Nginx, with a search pool per process |
| Construction | One worker per family with a local ownership lock |
| Digest | Generate due stories, then wait 30 seconds |
| Push | Poll the delivery queue every 10 seconds |
| Replication | Transfer verified SQLite and media snapshots every 60 seconds by default |

<a name="61-processes-and-configuration"></a>

<details>
<summary>6.1 Processes, commands and configuration</summary>

| Runtime | Startup / role | Boundary |
| --- | --- | --- |
| Django + SQLite/media | Install backend dependencies, `python backend/manage.py migrate`, then suitable WSGI/ASGI service. | WSGI/ASGI initializes search clients, requiring OpenAI/Neo4j configuration. `runserver` is development-only. |
| Web launcher | `python web/run.py --host 127.0.0.1 --port 8000`; migrates by default, serves UI/API together. | `--skip-migrate`/`--no-reload` available; also uses development `runserver`. |
| Search pool | Four persistent worker/client/event-loop sets per process by default. | No separate daemon, bounded queue or global workflow deadline. |
| Digest scheduler | `python backend/manage.py run_digest_scheduler`; optional `--once`. | Separate process with 30-second loop delay, not complete historical backfill. |
| Automatic construction manager | WSGI/ASGI startup when `GRAPHITI_AUTO_CONSTRUCTION=1`; discovers and supervises family workers. | Defaults to enabled. Workers still use host-local family locks and external provider/Neo4j connections. |
| Separate construction service | `python backend/manage.py run_construction_supervisor`, or the `construction` role in `deploy/run-service.sh`. | Disable automatic construction in API processes when assigning ownership to this service. Manual `run_construction_worker --family-id <id>` remains available. |
| Daily questions | Valid `backend/apps/posts/data/daily_questions.json`. | Lazy publication requires no AI call/scheduler; normal API startup still initializes search clients. |
| Push worker | `python backend/manage.py run_push_worker`, optionally `--once`, with Firebase Application Default Credentials. | Requires the notifications migration and an Android build configured for the same Firebase project. |
| Voice catalog/samples | `TTS_VOICES`, `TTS_DEFAULT_VOICE`, `generate_voice_samples`. | Stored previews need no new provider call; synthesis/transcription needs ElevenLabs. |
| Nginx | `deploy/nginx/nginx.conf`; setup/prefix in repository web guide. | Loopback 8080 -> Django/Waitress 8002 in the checked-in Nginx configuration; public HTTPS ingress is separate. |
| Structured telemetry | Django request middleware, measured jobs, runtime state, and rotating local JSON logs. | Log paths, environment/version labels, maximum size, and archive retention are configurable. |
| Operations dashboard | `python backend/manage.py run_telemetry_dashboard`, default loopback port 8765. | Loopback-only with Host validation; operator SSH access is separate from application authentication. |
| Replication worker | `python backend/manage.py run_replication_worker`; default 60-second interval, 55-second cycle timeout, three retained snapshot generations. | Requires configured SSH access and a valid destination. Transfers SQLite/media; never starts the standby application. |
| Report triage | Apply migrations, then use `python backend/manage.py bug_reports`. | Reports are stored in SQLite and optional screenshots under media storage; access and retention need operational control. |

`deploy/run-service.sh` provides `api`, `push`, `construction`, `digest` and `replication` roles. Waitress binding and thread count are configurable. A systemd example illustrates supervision.

**Credentials.** Set Django secret, debug and allowed hosts, `OPENAI_API_KEY`, Neo4j URI/user/password, model groups and `ELEVENLABS_API_KEY` on the server. Process variables override repository `.env`. When Neo4j changes, update the effective values, restart the owning services and verify connectivity. Keep secrets out of clients, docs and logs. See §3.3 for TTS seed and stability defaults.

</details>

<a name="62-clientserver-version-alignment-and-migration"></a>

<details>
<summary>6.2 Client versions and data migration</summary>

**Android.** Debug uses `http://10.0.2.2:8000/api/` unless overridden by `talkDockApiUrl` or a saved server preference that may survive upgrades. Release builds derive `/api/` from `PUBLIC_ORIGIN`, which must be an HTTPS origin without credentials, path, query or fragment. `assembleApks` produces `talkdock.apk` and `talkdock_local_dev.apk`. Overrides are `talkDockApplicationId`, `talkDockVersionCode` and `talkDockVersionName`. The checked-in release type uses development signing. Record the actual distribution certificate, APK ID, versions, hash, source commit and effective server revision separately.

**Web and push.** The browser uses its serving origin. Microphone capture needs HTTPS or localhost. Remote push requires matching `client/app/google-services.json` at build time and server credentials. Local builds can omit Firebase. Android 13+ needs notification permission. Family activity and reminders use separate channels. Delivery depends on FCM, connectivity and OS restrictions.

**Migration.** The family tree schema has no importer for legacy slots. Only disposable local databases can be reset. Back up and plan conversion for retained data. Post migration preserves photo order. Apply migrations for voices, structured summaries, questions, other text, push, telemetry and reports before serving requests. Client installation and server deployment are independent.

</details>

<details>
<summary>Maintenance and standby recovery</summary>

Nginx checks `maintenance.flag` on each request. Maintenance or upstream failure serves static HTML or API 503 JSON with `code=maintenance`, `no-store` and `Retry-After: 60`. Notices remain available without Django. Feature errors pass through. Connect/read/send timeouts are 3/180/180 seconds. The entire request is limited to 200 MiB.

The worker uses SQLite’s backup API, checks integrity and referenced images, detects files changing during copy and sends a hash manifest and files over SSH. The receiver verifies each generation before publication. Failure leaves the last generation intact. Replication can lag. It neither overwrites a running standby database nor promotes the application. Operators must arrange compatible code, credentials, Neo4j recovery and traffic switching.

</details>

</details>

<a name="7-limitations-and-implementation-roadmap"></a>

<details>
<summary><b>7. Limitations and Implementation Roadmap</b></summary>

| Current limit | Next decision |
| --- | --- |
| `MainActivity` owns most screens | Separate state and cancellation by screen while preserving navigation and accessibility. |
| Local drafts and no password reset | Define cross-device drafts, recovery identity and usable password rules. |
| Room membership and existing tree links | Design leaving, ownership transfer, link edits and legacy slot conversion. |
| News feed capped at 100 | Define pagination, edit/delete ownership and removal from the graph. |
| Custom image loading | Assess a library against visibility, permission, memory and cancellation requirements. |
| Unbounded search queue and local worker locks | Set admission limits, end-to-end deadlines and cross-host coordination. |
| Search depends on ingestion | Preserve citations, room isolation, uncertainty and partial-source recovery during retries. |
| Derived graph data and speech caches | Specify rebuild, retention and deletion after profile or source changes. |
| Host-local storage and periodic snapshots | Define acceptable lag, standby promotion, traffic switching and Neo4j recovery. |
| Reports can contain family data | Restrict access and define retention, attachment deletion and anonymous abuse handling. |

</details>

<a name="8-design-patterns"></a>

<details>
<summary><b>8. Design Patterns</b></summary>

| Pattern | Location | What it centralizes |
| --- | --- | --- |
| Decorator | Django `api()` | Method checks, authentication and error responses |
| Facade | Android `ApiClient` | Headers, timeouts, multipart uploads and response handling |

<a name="81-decorator---shared-api-boundary"></a>

<details>
<summary>8.1 Decorator · Django API boundary</summary>

**Choice.** In `backend/apps/api.py`, repeating method and token checks in each domain view risks omissions. Global authentication middleware alone cannot express each view’s allowed methods and anonymous access as directly.

**Roles and benefit.** Django calls `wrapped()`. The `api()` factory configures the methods and optional `anonymous=True` around a domain view. The wrapper handles tokens, `APIError` responses and cache defaults once. Domain services such as `post_for()` still check object access.

Method and token checks are abbreviated below.

```python
def api(*methods, anonymous=False):
    def decorate(view):
        @wraps(view)
        def wrapped(request, *args, **kwargs):
            # Method checks precede this excerpt.
            try:
                # Token checks for non-anonymous routes are omitted here.
                result = view(request, *args, **kwargs)
                response = result if hasattr(result, "status_code") else JsonResponse(result)
            except APIError as error:
                payload = {"error": error.message}
                if error.field:
                    payload["field"] = error.field
                response = JsonResponse(payload, status=error.status)
            if "Cache-Control" not in response:
                response["Cache-Control"] = "no-store"
            return response
        return wrapped
    return decorate
```

</details>

<a name="82-facade---application-http-operations"></a>

<details>
<summary>8.2 Facade · Android HTTP operations</summary>

**Choice.** `client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt` keeps multipart formatting, bearer headers, progress, timeouts and response parsing out of individual screens. The existing adapter avoids both duplicated HTTP code and an extra networking framework.

**Roles and benefit.** `MainActivity` calls the `ApiClient` facade. It streams each `UploadPart` through `HttpURLConnection` and translates failures to `ApiException`. Screens retain endpoint selection and UI state. The same transport policy applies across features.

```kotlin
fun uploadPost(
    photos: List<File>, caption: String,
    onProgress: ((Int) -> Unit)? = null
): JSONObject =
    multipartParts("posts/",
        photos.mapIndexed { index, file ->
            UploadPart("images", "photo-$index.jpg", "image/jpeg", file)
        },
        mapOf("caption" to caption), onProgress)
```

</details>

</details>

<a name="9-implementation-references"></a>

<details>
<summary><b>9. Implementation References</b></summary>

Source links are pinned to [`ff6fea0`](https://github.com/snuhcs-course/swpp-2026-project-team-12/tree/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51). See the [Release Readiness Report](Release-Readiness-Report) for the builds and services observed in use.

| Area | Source files |
| --- | --- |
| Android build and dependencies | [App Gradle configuration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/build.gradle.kts) |
| Screens, room confirmation, refresh, voice review, and feedback | [MainActivity](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| Shared Android comment presentation and feed counts | [Ui](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/Ui.kt), [FeedPostCard](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/FeedPostCard.kt), [DailyQuestionPanel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/DailyQuestionPanel.kt) |
| HTTP facade and local accounts | [ApiClient](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt), [SessionStore](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/data/SessionStore.kt) |
| Photo selection and display | [PhotoSelection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java), [PhotoCarousel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/PhotoCarousel.kt), [ViewportPhotoLoader](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/ViewportPhotoLoader.kt) |
| Routes and API decorator | [urls.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/configs/urls.py), [api.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/api.py) |
| Accounts and family admission | [Account services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/accounts/services.py), [Family services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/families/services.py) |
| Post schema and persistence | [Post models](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/posts/models.py), [Post services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/posts/services.py) |
| Reviewed voice-draft publication | [Reply views](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/replies/views.py) |
| Daily Digest generation, display text, and spoken text | [Digest services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/digests/services.py), [Digest API views](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/digests/views.py) |
| AI routes and prompts | [Post flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai/post_flow.py), [Generic flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai/flow.py), [Prompts](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai/prompts.py), [Model options](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai/options.py) |
| Memory construction and search | [Construction workers](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai_workers/construction_workers.py), [Search workers](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai_workers/searching_workers.py), [Graphiti setup](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai_workers/graphiti_client.py), [Graph search](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai_workers/searching_graphiti.py), [Embeddings](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai_workers/episode_embeddings.py) |
| Speech synthesis, consistency settings, and cache identity | [Speech provider](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/speech/provider.py), [Settings](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/configs/settings.py) |
| Web interactions, voice review, and modal lifecycle | [Web UI](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/web/assets/app.js) |
| Shared web comment presentation and count formatting | [comments.js](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/web/assets/comments.js), [Daily Question UI](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/web/assets/daily-questions.js), [Screen-mode styles](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/web/assets/ui-modes.css) |
| Web diagnostic form and controlled report payload | [bug-report.js](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/web/assets/bug-report.js) |
| Web asset delivery and reverse proxy | [Web serving and asset allowlist](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/configs/web.py), [Nginx](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/deploy/nginx/nginx.conf) |
| Versioned family tree and graph projection | [Tree joins](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/families/utils/tree.py), [Family projection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/utils/family_graph.py) |
| Daily questions, cited evidence, and structured Digest output | [Daily questions](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/posts/daily_questions.py), [Evidence](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/searching/evidence.py), [Digest output](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai/digest_output.py) |
| Android push and voice post composition | [Push services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/notifications/services.py), [Android push registration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/notifications/PushRegistration.kt), [Voice input](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/PostVoiceInput.kt) |
| Automatic construction supervision | [Construction manager](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/ai_workers/construction_manager.py) |
| Client operations, telemetry, and comment-sheet geometry | [Telemetry](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/data/Telemetry.kt), [Comment sheet](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/client/app/src/main/java/kr/talkdock/app/ui/CommentSheetView.kt) |
| Server observability and work tracking | [Telemetry integration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/telemetry.py), [WorkItem](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/telemetry/models.py), [Dashboard](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/telemetry/dashboard.py) |
| Diagnostic report schema and API | [BugReport](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/reports/models.py), [Report endpoint](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/reports/views.py) |
| Replication and service roles | [Replication worker](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/apps/telemetry/management/commands/run_replication_worker.py), [Receiver](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/backend/integrations/replication_receiver.py), [Service wrapper](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51/deploy/run-service.sh) |

</details>
