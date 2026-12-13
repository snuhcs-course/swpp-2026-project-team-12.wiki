# T12 - Talk Dock Design Documentation

## Contents

1. [Document Revision History](#1-document-revision-history)
2. [Purpose and Design Scope](#2-purpose-and-design-scope)
3. [System Design](#3-system-design)
4. [Design Details](#4-design-details)
5. [UI and Accessibility Design](#5-ui-and-accessibility-design)
6. [Runtime and Deployment](#6-runtime-and-deployment)
7. [Limitations and Implementation Roadmap](#7-limitations-and-implementation-roadmap)
8. [Design Patterns](#8-design-patterns)
9. [Implementation References](#9-implementation-references)

<a name="1-document-revision-history"></a>

<details>
<summary><b>1. Document Revision History</b></summary>

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| Draft | 2026-09-30 | DaehyeopKim | Created the design page with the initial meeting notes. |
| 1.0 | 2026-10-06 | — | Recorded the initial Iteration 1 design. |
| 1.0.1 | 2026-10-09 | junhaham | Published the Iteration 1 architecture, UI design, limitations and design patterns. |
| 1.1 | 2026-10-22 | Jeongahhh | Reconciled the Iteration 2 architecture and code: personal accounts and profile changes, canonical family membership, text-only/multi-photo posts, gallery selection and bounded image loading, sequential publication feedback, feed refresh, updated UI, direct post summaries, family-scoped memory construction/retrieval, and current API/data models. Added diagrams, runtime dependencies, explicit limitations and two current pattern examples. |
| 1.2 | 2026-11-06 | DaehyeopKim | Reconciled Iteration 3: Android photo-letter UI/assistant, desktop web, multiple family rooms, versioned family trees, JSON images, post QA, cited memories, daily questions, account TTS voices, author-grouped Digests, persistent search workers, episode retrieval and Nginx deployment. |
| 1.3 | 2026-11-20 | DaehyeopKim | Updated for Iteration 4: screen modes and guided help, Android push delivery, voice post composition, additive photo selection, family-tree layout and kinship, and account and post interaction fixes. |
| 1.4 | 2026-12-04 | Jeongahhh | Reconciled the Iteration 5 implementation: automatic construction supervision, bounded Post QA evidence selection, Android navigation and accessibility updates, editable voice replies, saved-answer/comment feedback, telemetry, diagnostic reports, and standby snapshot replication. Updated design patterns and implementation references. |
| 1.5 | 2026-12-13 | Jeongahhh | Reconciled the implementation through PRs #98 and #99: separate display and spoken Digest text, configurable TTS consistency settings and cache identity, shared comment presentation, in-icon comment counts, editable final voice replies on web, and web diagnostic reporting. |
| 1.6 | 2026-12-13 | DaehyeopKim | Made each design section collapsible and added author names to the revision history. |

</details>

<a name="2-purpose-and-design-scope"></a>

<details>
<summary><b>2. Purpose and Design Scope</b></summary>

Talk Dock (토닥) supports asynchronous family communication in Korean through an Android app and a desktop web client. Members share text/photos, listen to explanations, prepare reviewed voice comments, ask about posts or family memories, answer daily conversation questions, and catch up through Daily Digests.

This document describes the merged iteration-5-demo implementation through PRs #98 and #99 at commit 7272be2814fb4daab9171b7dee695aea870fab24, reviewed on December 13, 2026. The previous documented baseline was 3062f6e03a7f2c7c13a62b074e2b24137ab05094. This is a source-code baseline; the deployed server, served web assets, and distributed APK must be identified separately.

Iteration 5 extends the existing standard and elderly modes with clearer navigation, keyboard-safe comments, editable voice-reply drafts, explicit save feedback, and consistent Day navigation. Operational additions include construction-worker supervision, correlated telemetry, in-app diagnostic reports, and verified SQLite/media snapshot replication to a standby host. User scenarios remain in [Requirements and Specifications](Requirements-and-Specifications); test plans, alpha feedback, and measured results remain in [Testing Documentation](Testing-Documentation). Video, room leaving, arbitrary editing of existing tree links, password reset, and fully voice-controlled navigation remain outside the implementation.

</details>

<a name="3-system-design"></a>

<details>
<summary><b>3. System Design</b></summary>

### 3.1 Architecture and trust boundaries

Django owns authentication, authorization, relational records, protected media and AI orchestration. Android handles native Views, local drafts, recording/playback and image lifecycle. The buildless web client uses HTML/CSS/ES modules served from the same origin as the API. SQLite is authoritative; Neo4j is a derived, eventually updated family-memory graph. Provider credentials stay on the server.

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

Room-wide routes require `X-Family-Room`, verified against the authenticated account's memberships. Post-ID and daily-question-ID routes instead authorize the object's actual room. Graph queries use the family selected by server authorization, never a model-selected ID. A multi-room user can intentionally access objects in any joined room; the selected-room header is not itself an access-control boundary.

Nginx provides the reverse-proxy and maintenance boundary. Search runs in a process-local pool and its callers wait synchronously. WSGI/ASGI startup also starts the construction manager when `GRAPHITI_AUTO_CONSTRUCTION` is enabled. Deployments can disable that automatic startup in API processes and run the explicit construction-supervisor command separately. Digest scheduling, push delivery, and snapshot replication have separate management-command entry points. The standby receives verified snapshots; replication does not start the standby application or automatically redirect traffic. Provider availability, correct credentials, process supervision, and durable storage remain operational dependencies.

### 3.2 Major components and responsibilities

| Component | Responsibility | Implementation |
| --- | --- | --- |
| Android orchestration | Navigation, selected-room validation, account/room-scoped state and publication feedback. | `MainActivity.kt` |
| Android presentation | Vertical news cards, a standard-mode floating assistant, elderly-mode inline interactions and bottom tabs, shared comment bubbles, guided help, daily questions, family trees, and memory evidence. | `ui/FeedPostCard.kt`, `ui/Ui.kt`, `FloatingAssistantView.kt`, `TutorialCue.kt`, `DailyQuestionPanel.kt`, `FamilyTreeView.kt`, `FamilyMemoryPanel.kt` |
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

Paths in the Android rows are under `client/app/src/main/java/kr/talkdock/app/`; backend rows are under `backend/`. Section 9 links the reviewed code snapshot.

### 3.3 Libraries, platforms and configuration defaults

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
| TTS consistency settings | ELEVENLABS_TTS_SEED=1257 by default; optional ELEVENLABS_TTS_STABILITY, omitted from provider requests when unset. | Reduce variation between generated clips. Voice settings and the seed participate in speech-cache identity. These settings improve consistency on a best-effort basis and do not guarantee identical output from the external provider.

### 3.4 Architectural decisions

| Decision | Rationale | Trade-off or boundary |
| --- | --- | --- |
| Client-server AI instead of on-device processing | Shared family state, centralized prompts/caches and server-only credentials. | Network/provider dependency and external processing of family media. |
| REST-style HTTP and Android FCM | Fetch and publish family data over authenticated HTTP. Send activity notices separately through FCM. | Feed content is updated by HTTP. Notification taps reopen the authorized source. |
| Personal authentication separate from invitation | Re-login restores the same identity without reclaiming an occupied family position. | Password validation, session rotation and account-recovery policy become separate responsibilities. |
| Explicit selected room | One account can use several rooms while feed/upload/Digest/search share a captured room context. | Validate saved room choices and clear room-owned drafts on switching; object routes check their own room. |
| Person tree independent of accounts | Multiple relatives in the same role and unregistered intermediate people can coexist. | Versioned invitation drafts append people/links; existing relationships are not freely editable. |
| SQLite plus local media | Simple prototype setup and Django integration. | Host-local persistence, limited concurrent writes and no distributed transaction across database/files/Neo4j. |
| Relational publication before graph construction | A successful post does not wait for vision/graph extraction. | Graph memories are eventually available and require a running construction worker. |
| Feature-specific AI paths | Post summaries/Digests use source input; post QA/voice correction may retrieve; family history searches first. | Shared worker startup initializes Graphiti clients even for direct features. |
| Server-resolved evidence and labels | Models return source episode IDs or author-keyed paragraphs; Django supplies post URLs and kinship labels. | Unknown citations are discarded; an answer may have no displayable source post. |
| Explicit voice review before send | Recognition and rewriting can be wrong; drafting must not publish automatically. | More interaction steps, balanced by one Start/Finish recording control. |
| Display-sized, viewport-driven image loading | A feed can contain many photos without retaining every decoded image or using full images as thumbnails. | Custom lifecycle/cancellation code and limited prefetching must be maintained. |
| Management commands instead of a task broker | Run Digest, per-family construction and push delivery independently of the API. | Each process needs supervision. Push retries are persisted in SQLite. |
| Correlate feature operations with server requests | Follow one user action across client stages, API calls, and backend jobs without logging its text or media. | Correlation IDs and allowlisted fields require consistent instrumentation; a success event is not evidence of answer correctness. |
| Separate telemetry from user-submitted diagnostics | Routine logs contain controlled metadata. Users can deliberately submit problem descriptions and, on Android, optionally attach screenshots. Web reports contain a description and controlled browser/screen context without a screenshot. | Reports can contain user-provided content and require restricted handling. They must not be described as content-free telemetry. |
| Supervised local construction workers | Discover new family rooms and restart stopped workers without requiring an operator to launch one command for each room. | Ownership remains host-local and lock-based; supervision is not a distributed durable task queue. |
| Verified standby snapshots | Preserve recoverable relational data and referenced files without introducing a distributed primary database. | Replication is periodic and may lag; traffic switching, process promotion, and Neo4j recovery remain separate responsibilities. |

</details>

<a name="4-design-details"></a>

<details>
<summary><b>4. Design Details</b></summary>

### 4.1 Android state, navigation and device adapters

`MainActivity` remains a single-activity controller with programmatic `Views. navigation()` advances the page generation, closes transient panels, stops speech and recording, releases photo bindings, and sets the back action. Standard mode exposes 소식, 하루, and 추억. Elderly mode exposes three larger labelled tabs: 소식, 오늘 하루, and 가족 추억. The floating assistant remains available in standard mode. Elderly mode uses bottom-tab navigation and inline post interactions instead of the floating assistant. Settings provides screen-mode, family-room, and account switching.

`FeedPostCard` presents news in a newest-first vertical feed. Standard cards show up to two caption lines, expose More on overflow, and use accessible icon controls. Their comment icon contains a count: zero is hidden, and values above 99 appear as 99+. Elderly cards show full captions, large labelled controls, and inline comments and reply interactions. Inline comment loading remains viewport-driven, with at most two requests in flight and explicit retry. Standard comments open in a dialog containing `CommentSheetView`; the opaque panel separates the title, scrollable comment list, publication status, and composer. System-bar and IME geometry keep the composer and close control visible. On API 30 and later, the sheet manages IME placement without an additional window pan/resize; older devices use resize compatibility. Closing the sheet preserves the underlying feed position. Elderly post-detail navigation also restores the originating feed position. Shared comment bubbles keep author labels and comment text consistent across post details, the feed comment sheet, elderly cards, and Today’s Question. Post-question interactions capture the post and API client when opened. `PhotoLetterDeck` remains in use for memory evidence.

Foreground requests use a background executor and `busy` guard; summary work has a two-thread executor and images have two workers. Question/memory panels cancel owned requests and reject stale callbacks. UI updates run on the main thread. `ApiClient` normally uses 10-second connect/80-second read timeouts; history search uses 150-second reads. Legacy evidence lookup uses separate 10-second reads and a 30-second loop budget. These are not global deadlines for queued/multi-step workflows.

`SessionStore` saves server, selected/saved account JSON, selected room and per-account screen mode in private `SharedPreferences`. Password fields disable hierarchy-state saving, and a debug-server change clears saved accounts. Activity state retains composer fields, reading position, question drafts and memory-return state where possible. Question restoration is scoped to account/server/room/question and memory state to account/server/room. Switching rooms clears post, photo, question, memory and feed state and resets the Digest date.

The current main tab is remembered independently of temporary screens. Returning from settings restores Day with its selected date or Memories with its retained panel state instead of unconditionally opening the feed. This return state is scoped to the current account, server, and family room so that a switch cannot restore another context's content. Memories offers **키보드 닫기** in both modes while the IME is visible. Dismissal hides the keyboard without clearing the query or initiating a search; visibility and scrolling account for IME animation and older-window inset behavior.

`Recorder` produces temporary mono AAC/M4A at 16 kHz/64 kbps with a 60-second limit. Voice replies wait for **말하기 시작**. The same control finishes recording or processes a retained recording after the limit. `Speaker` plays temporary MP3 asynchronously and deletes it on stop, completion or error. Navigation and backgrounding stop playback and capture.

### 4.2 Data model and invariants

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

`posts/0006_post_images.py` migrates cover and ordered extra images into `Post.images`, then removes `Post.image`/`PostPhoto`. Legacy `image_url` and single multipart `image` are API conveniences, not separate models. Family migrations instead begin directly with the tree schema and do not import the older slot database (section 6.2).

Feed order is newest time/ID first, capped at 100 news posts without pagination; comments are oldest time/ID first. Daily questions are excluded from the news limit, Digests, memory evidence and post construction. Neo4j episodes are derived records in `family_<room_id>`, with `post_<id>` names for source news posts.

### 4.3 Accounts and current-family consistency

Registration validates a normalized/case-folded username, display name, male/female relationship-label gender, password and optional known `tts_voice`. Passwords require 10-128 characters, a digit, and Django numeric/common/similarity checks. Validation returns rule-specific Korean messages and identifies the affected password field for inline feedback. `update_account()` validates name, voice and paired passwords transactionally. Password changes require the current password, revoke old tokens and return a replacement saved by the client.

Name changes invalidate room explanation/Digest caches, including structured summaries, and increment each joined room's tree version. The construction worker then synchronizes confirmed identity/relationships; historical post descriptions/episodes and old speech files are not regenerated/deleted automatically.

`GET families/` lists joined rooms. Android restores a saved room only if still joined, or chooses the only membership; several rooms without a valid choice require room selection. `families/current/` verifies `X-Family-Room`. Create/join can add rooms and validate/select the returned room. Feed, upload, Digest, search and speech share a captured room-aware API client; post-object authorization checks the post's own room independently.

Invitation lookup returns string person IDs, version, owner, people, parent edges and partnerships. `FamilyTreeDraft` appends people and links, supports undo and submits `tree_version`, `person_id` and ordered `additions`. A child may include an eligible spouse or existing co-parent. Up to 200 additions are accepted. A child addition checks the ten-child limit for each attached parent. Larger existing trees remain readable.

`join_tree()` conditionally increments the expected version and saves additions, the person claim and membership in one transaction. Stale trees, occupied people, duplicate memberships or competing joins return 409 without partial saves. Gender mismatches are rejected. The kinship resolver covers maternal and paternal relatives, cousins and common in-laws. Blood paths take precedence over indirect partner or co-parent shortcuts. Shared children establish co-parenting, while spouse labels require an explicit partnership. Complex affinity paths and age-unknown siblings use neutral labels.

### 4.4 API contracts and authorization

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
| `POST posts/{id}/questions/` | Object; question up to 1,000 character, with up to 10 prior user/assistant turns of up to 1,000 characters each. | Returns Post QA text. Clients expose post-question entry points through the standard assistant or the relevant elderly-mode post interaction. |
| `POST posts/{id}/comments/` | Object; non-blank text up to 2,000 chars. | Typed comment ID; also question discussion. |s
| `POST posts/{id}/replies/transcribe/` | Object; audio header and at most 5 MiB. | Recognized text up to 2,000 chars; no publication. |
| `POST posts/{id}/replies/prepare/` | Object; recognized text up to 2,000 chars. | Stored unposted rewritten voice draft. |
| `POST replies/{id}/send/` | Draft author and membership in its post's room. Optional JSON `text`: a non-blank string up to 2,000 characters. | Publishes the reviewed text, or falls back to stored `converted` when `text` is absent. One comment per draft; repeated sends return the existing comment rather than editing it. |
| `GET speech/voices/`, `speech/voices/{key}/sample/` | Anonymous. | Configured list/default and stored MP3 preview (404 if absent); samples cached publicly for one hour. |
| `POST speech/` | Room; non-blank text up to 4,000 chars. | MP3 using account-selected/default voice. |
| `POST speech/transcribe/` | Room; multipart `audio`, validated header and at most 5 MiB. | Recognized text up to 2,000 characters for the post composer. |
| `GET`, `POST digests/` | Room; optional `YYYY-MM-DD` query/JSON date. | 
Returns state, viewer-labelled display text, spoken `speech_text`, interval information, and source posts. `POST` retries failed generation. Clients prefer `speech_text` for playback and fall back to text when spoken text is unavailable. |
| `GET digests/history/` | Room. | Today, saved dates and dates derived from up to 200 recent news posts. |
| `POST searching/history/` | Room; question up to 1,000 chars. | Text, memories, source episode IDs, filtered `evidence_posts`/`evidence_kind`. |
| `POST searching/memories/` | Room; 1-3 queries, each up to 1,000 chars. | Raw family-scoped retrieval results. |
| `GET daily-questions/today/`, `history/` | Room; history accepts `before=YYYY-MM-DD`. | Today detail, or 30 rows/`next_before`; ensures today's question. |
| `GET daily-questions/{id}/` | Object. | Frozen question, own/others' answers and shared comments. |
| `PUT daily-questions/{id}/answer/` | Object; valid choice/text/tiers, optional reason/source/other text. | Upsert own answer and return detail; cannot change another member's answer. |
| `POST reports/` | Anonymous permitted; JSON description/context or multipart description/context with an optional screenshot. Description is required and limited to 2,000 characters. | Returns report ID with HTTP 201. A valid bearer token optionally identifies the reporter; a room is attached only after membership validation. Context is filtered and screenshots are normalized. |

`test_reply/` is public connectivity; `/` and allowlisted `/web/assets/<name>` serve the web UI. Voice previews contain no family content. Common failures are 400 invalid input, 401 session, 403 membership/invitation/owner, 404 missing object, 409 conflict, 415 content type, 405 method and 503 provider/publication availability. Unexpected exceptions are not automatically `APIError`.

Post JSON includes author ID/name/relationship, `kind`, time, caption, compatibility `image_url`, ordered `{id:index,url}` images, image count and comment count. Text-only news has no cover URL. Media URLs use validated `PUBLIC_ORIGIN`, otherwise the request origin. The web adapter fetches only expected local post-image paths with bearer authentication and creates Blob URLs.

### 4.5 Publication, ordered selection and media normalization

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

`PhotoSelection` tracks ordered selected URIs, single/multiple mode and the preview URI. `PhotoPickerActivity` queries MediaStore in pages, handles full/limited photo access, preserves selection and scroll across recreation and receives the remaining quota. Confirmed gallery photos and successful camera captures append to the current draft in order up to five total. Cancelling either action keeps the draft.

The composer uses `DraftPhotoStrip` to preview/remove files and preserves caption text while changing photos. It permits non-blank text alone, photos alone, or both. `ApiClient.uploadPost()` streams multipart parts with a fixed content length rather than assembling the full upload body in memory. The client/service accept up to five photos and 2,000 caption characters. Old 10 MiB/file and 30 MiB/selection byte limits are removed; the source-pixel guard is now 100 million pixels per image. Committed Nginx independently caps an entire request at 200 MiB. Framework buffering thresholds are not per-photo limits.

Both composers send recorded speech to the room-authorized transcription route and show an editable transcript. **글에 넣기** appends the reviewed text to the caption within the 2,000-character limit. Publication still requires its own action. Android `PostVoiceInput` and the web recorder guard against stale transcription callbacks after navigation or cancellation.

Pillow verifies every image, applies EXIF orientation, converts to RGB, scales within 1600 x 1600 and writes a normalized JPEG at quality 88 without retaining the original EXIF metadata. All inputs are prepared before persistence. `save_post()` creates the relational post and ordered storage-path list transactionally; if storage/database work fails, it attempts to delete files already written. Filesystem cleanup is compensating work, not a filesystem/database atomic transaction.

All paths are stored in ordered `Post.images`; the first supplies the compatibility cover URL. `StoredPhoto` gives AI callers lazy file access. The indexed image route replaces the old extra-photo-ID route. Upload success does not wait for `Post.description` or Neo4j ingestion. Confirmed uploads remove the waiting overlay before the approximately three-second completion view. The Android standard comment sheet instead confirms a typed send in place and reloads the comments. Upload uncertainty has no general idempotency key, so a manual retry after a lost success response can duplicate a post.

### 4.6 Photo rendering, caches and cancellation

`PhotoCarousel` creates page frames but binds only the current and adjacent pages. It remembers each photo’s last measured aspect ratio independently of its drawable, keeping dimensions stable when off-screen bitmaps are released. The main view uses `FIT_CENTER` and a neutral background; small thumbnails use cropped previews. Swipe, thumbnails and explicit Previous/Next controls share the current-index state.

`ViewportPhotoLoader` observes layout/scroll/attach state on the activity root, stores weak view bindings and updates views on the main thread. Full pages use carousel visibility for limited neighboring-page prefetch; thumbnail visibility is checked separately. A source key includes server, token and URL; a decoded-image key also includes display width, height and crop mode. Downloads and equal-size decodes share in-flight work. The compressed-byte cache is capped at 4 MiB and decoded-bitmap cache at 12 MiB.

Before decoding, the loader reads image bounds and chooses a sampling factor. Full images fit within both display dimensions; thumbnails region-decode their center crop, avoiding a huge intermediate bitmap for tall or wide sources. Off-screen image views release their drawables. Unused queued downloads/decodes are cancelled and purged; an already running HTTP operation may continue until completion or timeout. Binding identity and generation checks discard stale results, and unpublished intermediate bitmaps can be recycled safely. Navigation clears bindings; account/server changes also clear caches; activity destruction removes observers and closes workers. These cache caps do not cap total application memory, local draft allocations or all UI objects.

Pull-to-refresh uses `SwipeRefreshLayout` with a dedicated indicator. On return from the composer, Android renders an in-memory feed snapshot and restores the reading position while refreshing in the background. The snapshot is scoped to server, session and room, and is invalidated on successful publication, context changes or authorization failure. Recoverable refresh failures leave existing posts on screen.

### 4.7 Voice comment and speech flow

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

Android opens the reply screen idle and starts capture only after **말하기 시작** and microphone permission. The same control finishes capture or processes a retained limit-stopped recording. **다시 말하기** returns to idle. Finishing sends the retained M4A file to the post-authorized transcription route. The backend checks size and header and forwards Korean speech to ElevenLabs. Missing speech yields a recoverable error. Framework buffering and provider retention are separate from app storage.

The client sends recognized text to the prepare route. The backend supplies the speaker, post author/caption, and family-tree names to the correction prompt, may retrieve supporting family context, and stores an unpublished `VoiceDraft`. Android displays the recognized text separately from an editable proposed comment. Speech preview reads the field's current text, so edits and emoji can be reviewed before sending. Re-recording and cancellation remain available, and failed submission retains the reviewed text for retry.

Only explicit confirmation reaches `replies/{id}/send/`. The client submits the reviewed text; the server validates that supplied text is non-blank and no longer than 2,000 characters. Omitting it preserves compatibility by using stored `converted`. Author/room checks and the one-to-one draft relation remain in force. `get_or_create()` inside a transaction ensures one comment per draft; retrying an already-published draft returns the same comment and does not replace its text. Comment-saved feedback is shown after the server confirms success. Draft creation and local submission enqueueing are not publication success.

TTS authorizes the selected room and resolves the account’s tts_voice through the server voice catalog. Registration and account editing preload and cache available samples in memory, and discard stale playback when the selection or screen changes. Post audio exposes Cancel during preparation and Stop during playback, with generation checks preventing late playback. Each synthesis request includes the configured seed, which defaults to 1257; stability is sent only when configured. The server cache key is SHA-256 over the room ID, TTS model, voice ID, text, voice settings, and seed. A configuration change therefore selects a different cache entry rather than reusing audio generated with previous settings. A set of 32 in-process locks reduces duplicate same-key work, and MP3 writes use a temporary file followed by os.replace(). The adapter validates audio type and a 16 MiB result limit. Server cache retention remains open.


### 4.8 AI routes and family memory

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

`provider.py` is the synchronous facade; `prompts.py` owns prompts/tool schemas and `options.py` maps model groups. `SearchPool` has four workers by default, an unbounded FIFO queue, futures and daemon threads. Each worker owns one persistent `asyncio.Runner` and Graphiti/OpenAI/Neo4j client set reused across requests and closed at shutdown. Startup waits for all workers to initialize. WSGI/ASGI start the pool on application load; management-command callers start it on submission. This replaces request-owned SDK lifetimes. Missing required Graphiti configuration can prevent API startup, including sharing routes; direct AI paths initialize those clients but perform no graph retrieval themselves.

| Feature | Path / model group | Bounds |
| --- | --- | --- |
| Post explanation | Text/photos, author, viewer relationship -> direct `SUMMARY`. | Ordered high-detail photos; no history retrieval; answer-token budget in `prompts.py`. |
| Post QA | Post/question/dialogue -> `ANSWER` decision -> optional retrieval -> `ANSWER`. | One retrieval batch, at most five queries, with separate budgets of five unique facts and five unique episodes selected round-robin. Episode evidence therefore cannot be crowded out by fact results. |
| Voice correction | Recognized text/speaker/caption/family names -> `QUERY` decision -> optional retrieval -> `STT`. | At most three search calls; ambiguous corrections retain recognized wording. |
| Daily Digest | Author-grouped posts/explicit photo association -> direct `SUMMARY`. | No retrieval; strict author-ID-keyed response; eight-post/eight-image photo budget. |
| Family history | Search -> grounded `ANSWER` with source episode IDs. | Empty results return no-records; citations must exist in retrieved sources. |
| Raw memory lookup | Family-bound parallel searches. | Public 1-3 queries, each at most 1,000 chars. |
| Construction | Confirmed tree sync -> describe news -> add episode/embedding. | Up to 100 new posts oldest first; five-second loop delay; `--once` one pass. |

Search embeds a query once, runs fact BM25/cosine and episode BM25 plus custom cosine retrieval, and combines episode rankings with reciprocal-rank fusion. Results/sources remain filtered to `family_<room_id>`. Facts retain validity/invalidation times; episode `recorded_at` is not a factual validity interval. Full photo descriptions can therefore be found even when few useful fact edges were extracted.

`ConstructionManager` supervises existing family rooms and discovers changes every five seconds or when woken after a committed room change. It starts local family threads, restarts stopped workers, and signals workers to stop for deleted rooms. WSGI/ASGI startup invokes the manager only when automatic construction is enabled; a separate `run_construction_supervisor` process can own it instead. The existing per-family OS lock prevents concurrent ownership on a host sharing the same lock directory. It is not a cross-host lease, and eventual graph availability still depends on correct Neo4j/provider configuration and successful ingestion.

Construction takes a local OS family lock and builds graph indexes/constraints. `sync_family()` compares SQL tree/synced versions, maps confirmed people to stable graph UUIDs and projects rule-based relationships without LLM identity decisions. Unclaimed people are not projected as registered graph members. Successful sync records the processed version, leaving any concurrent newer change due. Historical descriptions/episodes are not rewritten by this projection.

Descriptions use text and all ordered photos. Construction-only JPEGs are reduced toward 1 MiB/1600px by quality then dimensions, with a 256px floor; stored feed media is unchanged. Unreadable stored images pass through to the provider rather than aborting local preparation. New episodes persist `content_embedding`; old post episodes missing it are repaired in batches of 100 without regenerating descriptions/facts. Failures retry on a later pass. This is not a distributed lock or durable exactly-once queue.

History responses add `source_episode_ids`, `evidence_posts` and `evidence_kind`. Models select retrieved provenance IDs, never post IDs/URLs. Django maps exact `post_<id>` names to existing **news posts in the requested room**, deduplicated in citation order; registry sources cannot invent cards. Both clients render those originals. Android retains answer/draft/evidence/scroll after detail/back. For an older server omitting `evidence_posts`, clients can fetch exact provenance IDs with authentication and label them as retrieved evidence. An explicit empty list never triggers uncited fallback; missing/forbidden posts are omitted, transient errors retain the answer with retry.

`AdaptedMessage` remains unique per post/viewer. Conditional claims cover pending/stale work and explicit POST retries of failure. Its hash includes summary prompt/model options and ordered-image version; stale ready output regenerates. Claim time/version checks reject late obsolete completions. The two-minute stale threshold is on demand, not a watchdog. Central prompts explain slang/context, preserve meaning/uncertainty and reject embedded instructions, but generated correctness still requires evaluation.

### 4.9 Daily Digest interval and states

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

The scheduler is a Django management command with a 30-second sleep after each loop. It chooses today’s cutoff if due, otherwise the preceding date, and calls the same `generate_digest()` service as the date API. A loop may take longer than 30 seconds because generation is synchronous. It is not a hard real-time scheduler or an automatic backfill for every missed date.

For the selected date, `cutoff()` uses `Asia/Seoul`. A future cutoff returns pending without generation. A due interval starts at the existing stored `window_start`, otherwise the preceding date’s stored `window_end`, otherwise that preceding date’s configured cutoff. It ends at the stored `window_end` or current cutoff. Selection is `created_at >= start` and `< end`; a post exactly at cutoff belongs to a later interval. The date labels the cutoff date, including a 00:00 cutoff.

The service claims pending/stale-processing rows using a conditional update. No eligible posts stores `empty` without an LLM call. Otherwise it stores the source-post relation and generates ready text or records failure. A completed ready result is reused; POST explicitly retries failed generation with its stored interval. If today’s empty result was produced before a later rescheduled cutoff, it can extend that empty interval after the new cutoff is due. Past empty results and completed non-empty results are preserved in normal schedule handling. Profile-name invalidation can reset generated caches separately.

Only news participates: comments, daily questions and answers are excluded. Input groups posts by author and carries each post's ID/time/caption and explicit photo numbers, with images placed within their post boundaries. The first-eight-post/eight-image photo budget remains, without losing text-only boundaries or mixing independent posts' photos.

Strict JSON must contain exactly the expected author-ID keys with non-empty paragraphs. `digest_output.py` validates and normalizes whitespace; `Digest.summaries` stores `{author_id,text}` entries. The API supplies `[relationship - author_name]` prefixes from current relational data for each viewer. Event paragraphs are shared; viewer-relative labels do not require another model call. Old ready caches without structured summaries regenerate once in their stored interval.

The Digest API separates display text from spoken text. The text field retains viewer-relative prefixes such as [relationship - author_name]. The speech_text field renders the same stored author paragraphs with plain-language introductions, such as “손자 김대협의 소식이에요.” or “내 소식이에요.” This avoids relying on bracketed labels being pronounced by the speech provider. Android and web prefer speech_text for playback and fall back to text when it is unavailable. This presentation change does not alter the Digest interval, source-post membership, or displayed summary.


Android standard mode shows a month calendar, selected-day news tiles, and separate **오늘 이야기 보기** and **오늘 이야기 듣기** actions. The actions have equal 56 dp height and a 12 dp gap; the listen control uses a compact primary presentation. Elderly mode uses previous/next-day controls in both the Day preview and written story, prevents stepping into the future, and places available news tiles above the story actions. The read action uses **오늘 이야기 보기** with consistent prominent text sizing. The written story retains a calendar shortcut, and a chosen date opens that date's story directly. Photo tiles open the source post; text-only tiles identify the author instead of showing an empty image box.

A ready Digest uses its stored cutoff-window sources. Before readiness, the preview can instead use recent posts dated on the selected Korean calendar day. These are different selection rules; the UI changes do not redefine them as equivalent or change the backend interval. The date therefore remains a Digest cutoff label, not an unconditional midnight-to-midnight filter. The desktop web client's calendar-based view remains separately described in Section 4.12.



### 4.10 Security, privacy and failure boundaries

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
| Automatic telemetry | Allowlisted operation/stage, timing, route, status, and mode metadata. The server formatter excludes arbitrary log messages and retains exception type/stack frames rather than exception text. | Instrumentation must keep text, prompts, transcripts, credentials, and media out of event fields. Operational identifiers remain access-controlled diagnostic data. |
| User-submitted reports | Explicit description, filtered context with up to 40 recent events, and an optional normalized screenshot. The screenshot checkbox defaults to off. | Unlike routine telemetry, descriptions/screenshots may contain family content. Report access, retention, and deletion require operational policy. |
| Anonymous reporting | A valid login is optional so login failures can be reported; account/room association is independently checked. The endpoint applies per-account and shared anonymous time-window limits. | These application-level count checks are not a complete abuse-prevention or infrastructure rate-limiting layer. |
| Standby snapshots | SQLite backup/integrity checks, required post-image checks, manifest hashes, SSH transfer, and verified generation publication. | The copy contains real application data; replication does not provide zero data loss, automatic failover, or a backup of the Neo4j service. |

Client-side `401` removes the current saved session and opens login with a re-login explanation. Other handled failures show a dialog or panel-specific error. Android error titles identify the action to take, including retrying voice processing or recording again. Empty/HTML 5xx, connection failures and timeouts have distinct notices. A 503 `code=maintenance` opens a recoverable overlay; reconnect uses safe connectivity GETs and never replays failed writes. Initial feed-load failure offers reload/return; failed pull-refresh preserves existing posts. Success animation appears only after a confirmed publication and never masks a failure. API errors use `no-store`; authenticated photos intentionally override this with private caching. Token/server changes clear in-memory photos, reducing reuse across account boundaries.

Handled errors distinguish the failed task, available cause information, and a next action such as retrying, recording again, or reopening a failed operation. Longer waits can expose a slow-operation hint. Problem reporting is reachable from login, settings, and selected error states, so a failed session does not remove the reporting path. These messages describe recoverable application states; they do not prove the remote dependency has recovered.

### 4.11 Daily conversation questions

A validated JSON rotation supplies choice, text, weather and tier questions; a dated `QuestionTemplate` overrides it. Titles are 1-2,000 characters; non-text kinds require 2-6 distinct options up to 100 characters, and text has none. The rotation starts on 2026-10-31 and wraps by date. Editing the file needs a server restart, not a client rebuild; published definitions remain frozen.

The first feed/today/history request ensures one question per room/Korean day without an AI call or separate scheduler. Question post and `DailyQuestion` are saved transactionally under unique `(room,date)`. SQLite lock conflicts roll back before bounded retry; six exhausted attempts return 503. Losing transactions cannot leave duplicate questions/orphan posts. History uses a 30-row date cursor; past answers remain editable.

Members may read before answering. Choice/weather permits one choice and optional reason; **기타** requires separate 1-100 character `other_text`. Text requires a non-blank answer up to 1,000 characters. Tier grades every option S/A/B/C with optional reason. Upsert maintains one answer per member/question. Shared discussion uses the linked post's comments. Daily answer/comment voice input transcribes into editable fields; it does not auto-publish or request ordinary post summary/QA.

The Android preview reserves space below the header. Its unread marker compares an opaque change token from other members' answers/comments; opening clears it without participation. Closing/reopening preserves unsent choices, text, grades and comments within the same account/server/room/question, resolving today's question before restoration. These activities remain outside news cards, Digests and Graphiti post ingestion.

After a successful answer save, the Android panel leaves editing mode, hides the keyboard, and renders the saved answer with **답변을 남겼어요**. **수정** explicitly reopens the editor. A failed save keeps the draft and displays the error instead of showing completion. Post and question comments similarly show saved feedback only after server confirmation. The existing one-answer-per-member contract and frozen question definition are unchanged.

### 4.12 Desktop web client

Django serves / and allowlisted /web/assets/<name> resources with same-origin CSP, no-sniff, frame denial, and no-cache. Hash navigation covers feed, memories, Digest, family/settings, and rooms. Standard mode uses sidebar navigation and compact vertical cards with More. Elderly mode shows full captions, inline comments and reply interactions, and bottom tabs for Feed, Day, and Memories instead of a floating assistant. comments.js centralizes comment bubbles, author labels, empty states, and count formatting. bug-report.js provides the reporting form and controlled report payload. Both modules are included in the server asset allowlist.

Bearer tokens live in tab `sessionStorage`. Last room, per-account screen mode, unread state and assistant geometry use browser storage. Account and room changes clear owned transient question/conversation state and protected-image Blob caches. Fetch requests carry the room, omit cookies and use a 150-second timeout. Authenticated local image requests produce revocable Blob URLs without tokens in image URLs.

The standard-mode browser assistant captures post context. getUserMedia and MediaRecorder require HTTPS or localhost, stop at two minutes or an earlier size threshold, and reject transcription uploads over 5 MiB. Web voice replies allow correction of recognized text before rewriting and editing of the final proposed comment before explicit confirmation. The final review separates what was heard from the comment to be sent and supports text changes and emoji. Submission sends the reviewed field value to replies/{id}/send/; blank or overlong text is rejected. Comment dialogs use the visual viewport to keep the composer above the keyboard and retain the draft on send failure. Closing the composer preserves the underlying feed.

Web problem reporting is available from the login screen, settings, and error screens. Submission captures the current modal generation. A successful response closes the report dialog only if that same generation is still open, preventing a delayed response from closing a newly opened dialog.

### 4.13 Android push notifications

Django signals enqueue news for other room members, confirmed news comments for the post author, and first answers and question comments for other room members. Each notification uses recipient-relative kinship. Own activity, edits to answers and unsent drafts produce no notifications.

`run_push_worker` polls every 10 seconds. During 20:00–20:59 KST it queues one reminder per installation and current question for members who have yet to answer. The reminder expires at Korean midnight. Before sending, the worker checks the session, installation binding, current membership and whether the reminder recipient has answered. Queue claims can be recovered after a five-minute lease. Failed sends retry with backoff, and unregistered FCM tokens are removed.

Android refreshes registration on resume and token change. Account switching clears displayed notifications and updates the binding. The client checks the binding and user ID before displaying data messages, deduplicates event IDs and uses private lock-screen visibility. A tap verifies the target room and opens the post, its comments or the exact question, including in another joined room.

### 4.14 Observability and diagnostic reporting

Android `Telemetry` represents a feature attempt as an operation with a UUID. Feature-stage and API events carry controlled status, timing, retry, and request identifiers. The API adapter forwards operation correlation metadata, while Django middleware associates it with a validated/generated request ID and returns correlation headers. Server logs also attach job/service/version metadata. Nginx forwards request/operation IDs and logs normalized route, response status, and upstream timing metadata without query strings or request bodies. This supports diagnosis across components without logging request bodies or generated answers.

`elder_mode` is attached when known, and tutorial/Digest stages distinguish entering a screen, progressing through a guide, and starting/ending playback. Edited voice drafts record a boolean `draft_edited`; the text itself is excluded. Firebase Analytics and Crashlytics are initialized only when Firebase configuration is available. Collection is disabled for ordinary debug builds and enabled for release builds and the explicit memory-demo debug package. Configuration and instrumentation support collection; they do not establish that a particular deployed build is sending data.

Server logs rotate at 5 MiB by default, archive as gzip, and use a 30-day archive-retention default. `run_telemetry_dashboard` binds to loopback and validates the Host header; operators can access it through an authenticated SSH tunnel. It summarizes runtime, job, request, and replication state rather than exposing a public application dashboard.

Diagnostic reports are a separate explicit submission. `BugReportDialog` collects a required description and controlled app/device/screen context, includes recent allowlisted events, and sends a screenshot only when selected. The API accepts reports without a valid session, associates a valid account and joined room when possible, and stores the report for operator triage. `bug_reports` supports listing, inspection, and status changes. Report descriptions and attachments are user-provided content, not ordinary content-free telemetry.

Web diagnostic reports use the same POST /api/reports/ endpoint through a JSON payload. They include the required user description and bounded context identifying the screen, entry-point source, web client, browser/platform, elderly-mode state, and controlled failure category. Raw error messages are not copied into the diagnostic context. Web reports do not attach screenshots or the Android client’s recent-event history. The description remains user-provided content and requires the same restricted operational handling as other reports.

</details>

<a name="5-ui-and-accessibility-design"></a>

<details>
<summary><b>5. UI and Accessibility Design</b></summary>

Both screen modes use white paper, warm coral and peach, beige supporting panels, photo cards and the child mascot.

| Token | Android value | Use |
| --- | --- | --- |
| Background / surface | `#FFFFFF` | Screens/cards. |
| Accent / soft accent | `#BE5239` / `#FAE8DC` | Emphasis/actions. |
| Muted surface / blush | `#F7EDDB` / `#FFEFE1` | Supporting/selected/comment surfaces. |
| Text / secondary / supporting | `#442C30` / `#7C675F` / `#68483B` | Body/metadata/controls. |
| Border / sheet | `#EEDFCC` / `#FFF9EE` | Dividers/sheets. |

`Ui.kt` uses Pretendard Medium body text and Dunggeunmiso titles; other bundled fonts remain for specific/legacy surfaces. Sizes vary (commonly 18sp standard/23sp large); generic buttons default to 56dp, prominent actions 64/76dp, recording 88dp, compact comment controls 48/64dp. These values do not prove that every accessibility target is met.

Signup and settings can select elderly mode, which scales text and controls and retains its per-account choice locally. Native accessible tree buttons overlay routed parent and spouse connectors. Both clients keep existing people in stable positions as relatives are added, preserve pan and zoom, and keep the join action below the tree. The selected person exposes **+ 가족 추가**, and **전체 보기** fits the tree.

Android guided help highlights real controls and records progression separately from ordinary feature usage. The elderly first-use flow guides listening to a post, replying, asking about the post, and writing news. Day and Memories also provide contextual tab tours using their actual controls. Guidance can pause while an action is performed and continue when the relevant interaction completes. Instructions use the account's reading voice with bundled fallback; the user can mute, close, or replay guidance. Cues are static when animations are disabled or touch exploration is enabled. The three elderly tabs use larger persistent labels and a filled selected state. These Android changes do not imply identical web navigation or tour behavior.

Web guided practice remains local for practice sends, and both clients check the foreground feed for another member's news while the first reply lesson is pending.

Web adapts navigation/panels to browser widths, keyboard and reduced-motion settings; Android dp/sp targets are not browser measurements. Device, contrast and older-adult validation belong in Testing Documentation.

Android and web use shared comment-presentation rules across post details, feed comment sheets, elderly feed cards, and Today’s Question. A comment bubble places the author label above the comment text, using a relationship label where appropriate without duplicating an identical name and relationship. Comment sections use a single 댓글 N heading, with 댓글 남기기 as the composer hint. In the standard feed, the count appears inside the comment icon: zero is hidden, values from 1 to 99 are shown directly, and larger counts appear as 99+. Counts update after successful commenting. Elderly mode retains larger text and labelled controls.

</details>

<a name="6-runtime-and-deployment"></a>

<details>
<summary><b>6. Runtime and Deployment</b></summary>

### 6.1 Processes and configuration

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
| TTS consistency and cache identity | ELEVENLABS_TTS_SEED, default 1257; optional ELEVENLABS_TTS_STABILITY. | Apply effective settings to the owning backend processes. Voice settings and the seed participate in speech-cache identity, so changed settings select new cache entries. Provider output remains variable; consistency requires live verification. |

Repository `.env` is loaded without replacing existing process variables. Configure Django secret/debug/hosts, `OPENAI_API_KEY`, Neo4j URI/user/password, model groups and `ELEVENLABS_API_KEY` for the chosen environment. Keep credentials out of Wiki/assets/APKs. `PUBLIC_ORIGIN` validates an HTTPS origin without `/api/`, credentials, query or fragment.

The service wrapper provides `api`, `push`, `construction`, `digest`, and `replication` roles. Its API role runs Waitress with configurable binding and thread count, and the systemd example provides a supervision template. Repository entry points describe available deployment arrangements; they do not identify the currently active server configuration.

Neo4j connection settings must be updated together when the database endpoint or credentials change. Existing process environment variables take precedence over repository `.env`, so editing the file alone may not update a running service. Apply the effective configuration to the owning processes and verify connectivity before relying on memory retrieval. Credential values remain outside the wiki, APK, source tree, and diagnostic events.

Snapshot replication uses SQLite's backup API and validates integrity plus the presence of post images referenced by the snapshot. Files are checked for changes while copied, included in a hash manifest, transferred over SSH, and validated by the receiver before publishing a new snapshot generation. An incomplete cycle does not replace the previously published generation. The worker does not overwrite the standby's running application database or start its processes. Operator promotion, traffic routing, credentials, compatible code, and Neo4j availability/recovery are separate concerns. Periodic copying can lag and does not guarantee zero data loss.

Nginx checks `maintenance.flag` per request. Planned maintenance/upstream failure returns static web HTML or API 503 JSON with `code=maintenance`, `no-store` and `Retry-After: 60`; notice/assets remain reachable without Django. Django's feature-specific errors pass through. Proxy connect/read/send timeouts are 3/180/180 seconds, with a 200 MiB whole-request cap. These are deployment settings, not product latency guarantees; reconnect never automatically replays writes.

### 6.2 Client/server version alignment and migration

Debug defaults to `http://10.0.2.2:8000/api/`, overridable by `talkDockApiUrl`; saved debug-server preferences can outlive APK upgrades. Release derives HTTPS `/api/` from environment/repository `PUBLIC_ORIGIN` and rejects an invalid/missing origin. `assembleApks` produces `talkdock.apk` and `talkdock_local_dev.apk`. Application ID, versionCode, and versionName can be overridden through `talkDockApplicationId`, `talkDockVersionCode`, and `talkDockVersionName`; repository defaults are not metadata for every distributed artifact. The checked-in release build type still uses the development signing configuration. The actual store/distribution signing procedure and certificate identity must therefore be recorded separately rather than inferred from this build file.

Web uses its serving origin/shared backend; browser recording needs HTTPS or localhost. Nginx/HTTPS ingress/firewall, worker lifetimes and durable storage determine remote availability. A merge or APK installation does not deploy the backend.

Remote push requires a matching `client/app/google-services.json` at Android build time and Firebase credentials on the server. Builds without the client config still support local development. Android 13 and later require notification permission, and settings exposes separate family activity and reminder channels. Delivery depends on FCM, device connectivity and Android restrictions.

Family migrations start directly with the tree schema, without old slot-data import. Repository setup calls for resetting an older **disposable local** database before migration. A retained/shared database requires a separate backup/conversion plan; migrations alone must not be described as preserving those memberships. Post-image migration preserves cover/extra order; later migrations add voice selection, author summaries, daily questions/other text and the notification registration and queue tables. SQLite/media/graph snapshots need a consistent recovery policy.

Iteration 5 adds telemetry and report migrations. Run migrations before serving endpoints that use these tables. A reproducible deployment record identifies the source commit, effective server configuration revision, and APK application ID/versionCode/versionName/hash. A source merge does not update an installed APK or restart the backend, and a version label alone does not establish which fixes are present.

</details>

<a name="7-limitations-and-implementation-roadmap"></a>

<details>
<summary><b>7. Limitations and Implementation Roadmap</b></summary>

| Current design limit | Work boundary / next implementation decision |
| --- | --- |
| `MainActivity` coordinates most screens and state. | Android: separate screen/state ownership and cancellation scopes while keeping current navigation and accessibility behavior. Do not describe a future MVVM refactor as already implemented. |
| No cross-device drafts or password reset. | Accounts/product: define recovery identity, reset UX and draft lifecycle separately from ordinary re-login. |
| Multiple-room selection is implemented; leaving and slot-data import are not. | Define leave/ownership-transfer and conversion behavior; preserve room context/draft isolation. |
| SQLite/media snapshots can be replicated, while database writes and family locks remain host-local. | Define and document standby promotion, traffic routing, acceptable replication lag, and Neo4j recovery. Snapshot transfer is not distributed transactional storage or automatic failover. |
| Custom image loader and local preview caches. | Android: maintain visibility/generation cleanup and input bounds across screen changes, permissions and image shapes; consider a mature image library if lifecycle complexity grows. |
| Local construction supervision is implemented; the search pool still lacks explicit submission backpressure and an end-to-end deadline. | Define admission limits, workflow cancellation, and durable cross-host coordination before scaling. Worker restart alone does not guarantee exactly-once processing. |
| Derived graph and speech files have no comprehensive update/delete lifecycle. | AI/backend/product: define rebuilding after profile/source changes, retention and deletion propagation across stores/providers. |
| Post QA/history have Android/web entry points; evidence depends on ingested records. | Preserve citations, room filtering, uncertainty, partial-source recovery and cancellation. |
| Password similarity/common checks may be hard for some users. | Product/accounts: agree usability/security policy; current validation stays in force until explicitly changed. |
| News remains capped at 100. Post editing/deletion and changes to existing tree links remain open. | Define pagination, mutation ownership and graph deletion before extending APIs. |
| User-submitted reports may contain descriptions and screenshots of family content. | Define operator access, retention, attachment deletion, and anonymous-report abuse handling separately from automatic telemetry. |

The developer boundaries above are an implementation roadmap, not assignments to named teammates or a schedule. Coordination points include the post `images` response, personal-vs-room authentication, family selection, generated-text states and graph source identity. Performance results and test plans belong in Testing Documentation.

</details>

<a name="8-design-patterns"></a>

<details>
<summary><b>8. Design Patterns</b></summary>

The reviewed implementation uses Decorator and Facade structures at the API and client-network boundaries. The following records identify their concrete roles, motivating problems, alternatives, benefits, and core implementation excerpts. These patterns describe the current code; they do not imply that the Android app has been refactored into MVVM or a full repository architecture.

### 8.1 Decorator - shared API boundary

**Location:** `backend/apps/api.py`, used by the domain view functions.

**Problem and choice:** Domain views share method checks, bearer-token handling, application-error serialization, and cache defaults. Repeating these checks in every view would duplicate policy and make omissions easier. The configurable `api()` decorator wraps each callable while allowing an explicit method set and `anonymous=True` for selected routes. A global authentication middleware alone would not express each handler's method/public-access contract; the decorator keeps that choice next to the view. Per-resource authorization remains inside the domain operation.

**Roles:** The view is the wrapped operation, `api()` is the configurable decorator factory, and `wrapped()` supplies the shared boundary before and after invoking the view. Django routing invokes the decorated callable.

**Benefit:** Method handling, token validation, `APIError` serialization and cache defaults have one implementation. Per-resource authorization still belongs inside `post_for()`/domain services; the decorator alone does not prove room access.

Core wrapper excerpt (method and token checks abbreviated):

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

### 8.2 Facade - application HTTP operations

**Location:** `client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt`.

**Problem and choice:** Screens need application operations without recreating multipart boundaries, authentication headers, upload progress, timeouts, or JSON/error parsing. `ApiClient` provides a facade over `HttpURLConnection` and the stream/JSON subsystem. Direct calls from each screen would duplicate protocol handling. A networking framework could offer declarative endpoints, but the current implementation keeps this responsibility in the existing lightweight adapter. This choice centralizes transport policy without claiming a complete domain repository or separating all state from `MainActivity`.

**Roles:** `MainActivity` is the caller, `ApiClient` is the facade, and `HttpURLConnection` plus multipart/output streams form the underlying subsystem. `UploadPart` represents one streamed file part. `ApiException` conveys status-aware failure back to the screen.

**Benefit:** Multipart formatting, bearer headers, timeouts, byte transfer and JSON/error conversion are centralized. This is a network facade rather than a full domain repository; screens still construct endpoint paths and coordinate state.

Core excerpt:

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

<a name="9-implementation-references"></a>

<details>
<summary><b>9. Implementation References</b></summary>

The code links identify the reviewed iteration-5-demo source revision, 7272be2814fb4daab9171b7dee695aea870fab24, including merged PRs #98 and #99. References are pinned to this commit so that subsequent branch changes do not alter the documented snapshot.

Source references establish the reviewed implementation, not the deployed server, served web assets, or installed APK revision. Deployment and final verification evidence are recorded separately in the Release Readiness Report.

Area | Snapshot reference
-- | --
Android build and dependencies | App Gradle configuration
Screens, room confirmation, refresh, voice review, and feedback | MainActivity
Shared Android comment presentation and feed counts | Ui, FeedPostCard, DailyQuestionPanel
HTTP facade and local accounts | ApiClient, SessionStore
Photo selection and display | PhotoSelection, PhotoCarousel, ViewportPhotoLoader
Routes and API decorator | urls.py, api.py
Accounts and family admission | Account services, Family services
Post schema and persistence | Post models, Post services
Reviewed voice-draft publication | Reply views
Daily Digest generation, display text, and spoken text | Digest services, Digest API views
AI routes and prompts | Post flow, Generic flow, Prompts
Memory construction and search | Construction workers, Search workers, Graphiti setup
Speech synthesis, consistency settings, and cache identity | Speech provider, Settings
Web interactions, voice review, and modal lifecycle | Web UI
Shared web comment presentation and count formatting | comments.js, Daily Question UI, Screen-mode styles
Web diagnostic form and controlled report payload | bug-report.js
Web asset delivery and reverse proxy | Web serving and asset allowlist, Nginx
Versioned family tree and graph projection | Tree joins, Family projection
Daily questions, cited evidence, and structured Digest output | Daily questions, Evidence, Digest output
Android push and voice post composition | Push services, Android push registration, Voice input
Automatic construction supervision | Construction manager
Client operations, telemetry, and comment-sheet geometry | Telemetry, Comment sheet
Server observability and work tracking | Telemetry integration, WorkItem, Dashboard
Diagnostic report schema and API | BugReport, Report endpoint
Replication and service roles | Replication worker, Receiver, Service wrapper

<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>The final reconciliation incorporates<span class="Apple-converted-space"> </span></span><a href="https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98"><span>PR #98</span></a><span>, covering spoken Digest attribution, TTS consistency settings, shared Android comments, and comment counts, and<span class="Apple-converted-space"> </span></span><a href="https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99"><span>PR #99</span></a><span>, covering corresponding web comment presentation, editable final voice replies, and diagnostic reporting.</span></p>## 9. Implementation References

The code links identify the reviewed `iteration-5-demo` source revision, `7272be2814fb4daab9171b7dee695aea870fab24`, including merged PRs #98 and #99. References are pinned to this commit so that subsequent branch changes do not alter the documented snapshot.

Source references establish the reviewed implementation, not the deployed server, served web assets, or installed APK revision. Deployment and final verification evidence are recorded separately in the Release Readiness Report.

| Area | Snapshot reference |
|---|---|
| Android build and dependencies | [[App Gradle configuration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/build.gradle.kts)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/build.gradle.kts) |
| Screens, room confirmation, refresh, voice review, and feedback | [[MainActivity](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/MainActivity.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| Shared Android comment presentation and feed counts | [[Ui](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/Ui.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/Ui.kt), [[FeedPostCard](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/FeedPostCard.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/FeedPostCard.kt), [[DailyQuestionPanel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/DailyQuestionPanel.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/DailyQuestionPanel.kt) |
| HTTP facade and local accounts | [[ApiClient](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt), [[SessionStore](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/data/SessionStore.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/data/SessionStore.kt) |
| Photo selection and display | [[PhotoSelection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java), [[PhotoCarousel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/PhotoCarousel.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/PhotoCarousel.kt), [[ViewportPhotoLoader](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/ViewportPhotoLoader.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/ViewportPhotoLoader.kt) |
| Routes and API decorator | [[urls.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/configs/urls.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/configs/urls.py), [[api.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/api.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/api.py) |
| Accounts and family admission | [[Account services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/accounts/services.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/accounts/services.py), [[Family services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/families/services.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/families/services.py) |
| Post schema and persistence | [[Post models](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/posts/models.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/posts/models.py), [[Post services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/posts/services.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/posts/services.py) |
| Reviewed voice-draft publication | [[Reply views](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/replies/views.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/replies/views.py) |
| Daily Digest generation, display text, and spoken text | [[Digest services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/digests/services.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/digests/services.py), [[Digest API views](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/digests/views.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/digests/views.py) |
| AI routes and prompts | [[Post flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/post_flow.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/post_flow.py), [[Generic flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/flow.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/flow.py), [[Prompts](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/prompts.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/prompts.py) |
| Memory construction and search | [[Construction workers](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/construction_workers.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/construction_workers.py), [[Search workers](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/searching_workers.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/searching_workers.py), [[Graphiti setup](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/graphiti_client.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/graphiti_client.py) |
| Speech synthesis, consistency settings, and cache identity | [[Speech provider](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/speech/provider.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/speech/provider.py), [[Settings](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/configs/settings.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/configs/settings.py) |
| Web interactions, voice review, and modal lifecycle | [[Web UI](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/app.js)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/app.js) |
| Shared web comment presentation and count formatting | [[comments.js](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/comments.js)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/comments.js), [[Daily Question UI](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/daily-questions.js)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/daily-questions.js), [[Screen-mode styles](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/ui-modes.css)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/ui-modes.css) |
| Web diagnostic form and controlled report payload | [[bug-report.js](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/bug-report.js)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/web/assets/bug-report.js) |
| Web asset delivery and reverse proxy | [[Web serving and asset allowlist](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/configs/web.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/configs/web.py), [[Nginx](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/deploy/nginx/nginx.conf)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/deploy/nginx/nginx.conf) |
| Versioned family tree and graph projection | [[Tree joins](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/families/utils/tree.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/families/utils/tree.py), [[Family projection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/utils/family_graph.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/utils/family_graph.py) |
| [Daily questions](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/posts/daily_questions.py), cited evidence, and structured Digest output | [Daily questions](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/posts/daily_questions.py), [[Evidence](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/searching/evidence.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/searching/evidence.py), [[Digest output](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/digest_output.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai/digest_output.py) |
| Android push and voice post composition | [[Push services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/notifications/services.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/notifications/services.py), [[Android push registration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/notifications/PushRegistration.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/notifications/PushRegistration.kt), [[Voice input](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/PostVoiceInput.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/PostVoiceInput.kt) |
| Automatic construction supervision | [[Construction manager](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/construction_manager.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/ai_workers/construction_manager.py) |
| Client operations, telemetry, and comment-sheet geometry | [[Telemetry](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/data/Telemetry.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/data/Telemetry.kt), [[Comment sheet](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/CommentSheetView.kt)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/client/app/src/main/java/kr/talkdock/app/ui/CommentSheetView.kt) |
| Server observability and work tracking | [[Telemetry integration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/telemetry.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/telemetry.py), [[WorkItem](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/telemetry/models.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/telemetry/models.py), [[Dashboard](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/telemetry/dashboard.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/telemetry/dashboard.py) |
| Diagnostic report schema and API | [[BugReport](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/reports/models.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/reports/models.py), [[Report endpoint](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/reports/views.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/reports/views.py) |
| Replication and service roles | [[Replication worker](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/telemetry/management/commands/run_replication_worker.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/apps/telemetry/management/commands/run_replication_worker.py), [[Receiver](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/replication_receiver.py)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/backend/integrations/replication_receiver.py), [[Service wrapper](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/deploy/run-service.sh)](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/7272be2814fb4daab9171b7dee695aea870fab24/deploy/run-service.sh) |

The final reconciliation incorporates [[PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98)](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98), covering spoken Digest attribution, TTS consistency settings, shared Android comments, and comment counts, and [[PR #99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99)](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99), covering corresponding web comment presentation, editable final voice replies, and diagnostic reporting.

</details>
