# Design-Documentation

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

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-06 | Initial Iteration 1 design. |
| Rev 1.1 | 2026-10-22 | Reconciled the Iteration 2 architecture and code: personal accounts and profile changes, canonical family membership, text-only/multi-photo posts, gallery selection and bounded image loading, sequential publication feedback, feed refresh, updated UI, direct post summaries, family-scoped memory construction/retrieval, and current API/data models. Added diagrams, runtime dependencies, explicit limitations and two current pattern examples. |

| Rev 1.2 | 2026-11-06 | Reconciled Iteration 3: Android photo-letter UI/assistant, desktop web, multiple family rooms, versioned family trees, JSON images, post QA, cited memories, daily questions, account TTS voices, author-grouped Digests, persistent search workers, episode retrieval and Nginx deployment. |

## 2. Purpose and Design Scope

Talk Dock (토닥) supports asynchronous family communication in Korean through an Android app and a desktop web client. Members share text/photos, listen to explanations, prepare reviewed voice comments, ask about posts or family memories, answer daily conversation questions, and catch up through Daily Digests.

This developer-facing document describes the merged `iteration-3-demo` implementation at `ed296d4f6c86d4b2b6da48273d5e525e98bd641d`, reviewed on 2026-11-06. The preceding baseline was Iteration 2 at `00ea2d0`. Repository state does not establish the revision running on a remote server.

Iteration 3 replaces fixed relationship slots and the one-room policy with versioned family trees and explicit room selection, and exposes post questions and family memories in both clients. User scenarios/acceptance targets belong in [Requirements and Specifications](Requirements-and-Specifications); test plans and measured results belong in [Testing Documentation](Testing-Documentation). Video, room leaving, arbitrary editing of existing tree links, password reset, push notifications and fully voice-controlled navigation remain outside the implementation.

## 3. System Design

### 3.1 Architecture and trust boundaries

Django owns authentication, authorization, relational records, protected media and AI orchestration. Android handles native Views, local drafts, recording/playback and image lifecycle. The buildless web client uses HTML/CSS/ES modules served from the same origin as the API. SQLite is authoritative; Neo4j is a derived, eventually updated family-memory graph. Provider credentials stay on the server.

```mermaid
flowchart TB
  A[Android client] -->|Bearer HTTP| P[Nginx proxy / HTTPS ingress]
  W[Desktop browser] -->|Same-origin HTTP| P
  P --> B[Django API and web assets]
  P --> M[Static maintenance page / API JSON]
  B --> D[(SQLite authoritative records)]
  B --> F[(Protected media and speech cache)]
  B --> Q[Persistent in-process AI/search pool]
  Q --> L[OpenAI text / vision / embeddings]
  Q --> N[(Neo4j family memory)]
  B --> E[ElevenLabs STT / TTS]
  S[Separate Digest scheduler] --> D
  S --> Q
  C[Separate per-family construction worker] --> D
  C --> L
  C --> N
```

Room-wide routes require `X-Family-Room`, verified against the authenticated account's memberships. Post-ID and daily-question-ID routes instead authorize the object's actual room. Graph queries use the family selected by server authorization, never a model-selected ID. A multi-room user can intentionally access objects in any joined room; the selected-room header is not itself an access-control boundary.

Nginx is an optional committed local reverse proxy, not a TLS certificate or permanent host. The Digest scheduler and construction workers run separately. Search executes in a process-local pool and callers wait synchronously. External processing, server availability and network access remain runtime dependencies.

### 3.2 Major components and responsibilities

| Component | Responsibility | Implementation |
| --- | --- | --- |
| Android orchestration | Navigation, selected-room validation, account/room-scoped state and publication feedback. | `MainActivity.kt` |
| Android presentation | Photo-letter feed, assistant sheets, daily questions, family trees and memory evidence. | `ui/PhotoLetterDeck.kt`, `FloatingAssistantView.kt`, `DailyQuestionPanel.kt`, `FamilyTreeView.kt`, `FamilyMemoryPanel.kt`, `Ui.kt` |
| Desktop web | Same-origin API adapter, account/room state, feed/filter, dialogs, recording and floating assistant. | Repository `web/assets/app.js`, `api.js`, `floating-assistant.js`, `daily-questions.js` |
| HTTP adapter | JSON, streaming multipart uploads, authenticated image and speech requests; status-aware failures. | `data/ApiClient.kt` |
| Local account store | Selected server, signed-in account, saved accounts and per-account local text preference. | `data/SessionStore.kt` |
| Gallery and draft presentation | MediaStore access, ordered selection, preview/removal and permission states. | `PhotoPickerActivity.kt`, `PhotoSelection.java`, `DraftPhotoStrip.kt` |
| Remote photo presentation | Carousel navigation, aspect-ratio retention, visible-image binding, small thumbnail decoding and queued-work cancellation. | `PhotoCarousel.kt`, `ViewportPhotoLoader.kt` |
| Voice device adapters | Temporary AAC/M4A recording and MP3 playback with lifecycle cleanup. | `device/Voice.kt`: `Recorder`, `Speaker` |
| API boundary | Method checks, bearer authentication, structured application errors and routing. | `apps/api.py`, `configs/urls.py` |
| Application domains | Account, family, post, comment/draft, Digest and family-history services. | `apps/accounts`, `families`, `posts`, `replies`, `digests`, `searching` |
| AI adapters | Feature prompts, synchronous application boundary, post-specific generation and generic retrieval flows. | `integrations/ai/provider.py`, `post_flow.py`, `flow.py`, `prompts.py` |
| Memory construction | Describe ordered post media, persist description and add family-scoped episodes asynchronously. | `feed_description.py`, `ai_workers/construction_workers.py` |
| Memory retrieval | Persistent worker-owned event loops/clients; family-bound fact/episode retrieval and cited evidence. | `ai_workers/searching_workers.py`, `searching_graphiti.py`, `episode_embeddings.py`, `apps/searching/evidence.py` |
| Family graph projection | Deterministic SQL-person identity and rule-based relationship sync before post ingestion. | `integrations/utils/family_graph.py` |
| Web delivery / maintenance | Allowlisted assets and static outage responses. | `configs/web.py`, repository `web/run.py`, `deploy/nginx/nginx.conf` |
| Speech provider | HTTP STT/TTS calls, size checks, family/voice/text cache and protected MP3 responses. | `integrations/speech/provider.py`, `views.py` |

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

### 3.4 Architectural decisions

| Decision | Rationale | Trade-off or boundary |
| --- | --- | --- |
| Client-server AI instead of on-device processing | Shared family state, centralized prompts/caches and server-only credentials. | Network/provider dependency and external processing of family media. |
| REST-style HTTP instead of WebSocket | Discrete publish, fetch, transcribe, review and send operations keep the prototype straightforward. | Updates require refresh/revisit; there is no real-time push channel. |
| Personal authentication separate from invitation | Re-login restores the same identity without reclaiming an occupied family position. | Password validation, session rotation and account-recovery policy become separate responsibilities. |
| Explicit selected room | One account can use several rooms while feed/upload/Digest/search share a captured room context. | Validate saved room choices and clear room-owned drafts on switching; object routes check their own room. |
| Person tree independent of accounts | Multiple relatives in the same role and unregistered intermediate people can coexist. | Versioned invitation drafts append people/links; existing relationships are not freely editable. |
| SQLite plus local media | Simple prototype setup and Django integration. | Host-local persistence, limited concurrent writes and no distributed transaction across database/files/Neo4j. |
| Relational publication before graph construction | A successful post does not wait for vision/graph extraction. | Graph memories are eventually available and require a running construction worker. |
| Feature-specific AI paths | Post summaries/Digests use source input; post QA/voice correction may retrieve; family history searches first. | Shared worker startup initializes Graphiti clients even for direct features. |
| Server-resolved evidence and labels | Models return source episode IDs or author-keyed paragraphs; Django supplies post URLs and kinship labels. | Unknown citations are discarded; an answer may have no displayable source post. |
| Explicit voice review before send | Recognition and rewriting can be wrong; drafting must not publish automatically. | More interaction steps, balanced by one Start/Finish recording control. |
| Display-sized, viewport-driven image loading | A feed can contain many photos without retaining every decoded image or using full images as thumbnails. | Custom lifecycle/cancellation code and limited prefetching must be maintained. |
| Management commands instead of a task broker | One Digest process and one construction process per family fit the prototype. | Scheduling/ingestion stop when processes stop; locks and queues are not a distributed job system. |

## 4. Design Details

### 4.1 Android state, navigation and device adapters

`MainActivity` is a single-activity controller with programmatic Views, not MVVM. `navigation()` advances the page generation, closes transient panels, stops speech/recording, releases photo bindings and sets the back action. Bottom destinations are **소식** (Feed), **하루** (Digest) and **추억** (Memories). The centered room name opens room selection; writing, the Digest-date calendar and the profile menu are in the header. Settings/family-tree viewing are reached through profile/settings.

`PhotoLetterDeck` presents one news letter at a time, newest first, with photo count, caption, author/date and voice reply. Feed covers are intentional crops; the detail carousel/full viewer preserves proportions. Paging updates the assistant's post. `FloatingAssistantView` docks to an edge, supports dragging/accessible move actions, and offers post question, listen/stop, summary and family memories. Question sheets capture the current post/API client. Moving the mascot never changes the post, moves its metadata or submits a question.

Foreground requests use a background executor and `busy` guard; summary work has a two-thread executor and images have two workers. Question/memory panels cancel owned requests and reject stale callbacks. UI updates run on the main thread. `ApiClient` normally uses 10-second connect/80-second read timeouts; history search uses 150-second reads. Legacy evidence lookup uses separate 10-second reads and a 30-second loop budget. These are not global deadlines for queued/multi-step workflows.

`SessionStore` saves server, selected/saved account JSON, selected room and per-account large text in private `SharedPreferences`, without encryption. Password fields disable hierarchy-state saving; a debug-server change clears saved accounts. Activity state retains composer fields, selected letter, question drafts and memory-return state where possible. Question restoration is scoped to account/server/room/question; memory state to account/server/room. Switching rooms clears post/photo/question/memory/feed state and resets the Digest date. Local draft persistence is best effort, not cross-device storage.

`Recorder` produces temporary mono AAC/M4A at 16 kHz/64 kbps with a 60-second limit. Opening Android's voice screen attempts capture when active and permission is granted. Its one control finishes capture or starts/retries when idle; the duration limit stops recording and leaves processing explicit. `Speaker` plays temporary MP3 asynchronously and releases/deletes it on stop/completion/error. Navigation/background lifecycle stops playback and capture.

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
```

| Entity | Key fields / invariant | Role |
| --- | --- | --- |
| `User` / `AccessToken` | Username, hashed password, display name (40), gender, `tts_voice`; unique SHA-256 token digest, user FK, 30-day expiry. | Personal identity; raw tokens are returned only to clients. |
| `FamilyRoom` | Name (60), unique invitation code, hashed room password, owner FK, Digest time, `tree_version`, `graph_synced_version`. | Default 21:00 KST; version gap drives graph sync. |
| `FamilyPerson` | Room FK, optional name, gender, generation, optional unique `graphiti_uuid`. | Exists before registration; creator generation 0, parent +1, child -1. |
| `ParentChild` / `Partnership` | Unique directed parent/child, no self-parent; unique spouse pair with `first < second`. | Services validate same-room additions, generations and at most two parents. |
| `Membership` | Room/user FKs, one-to-one person FK; unique `(room,user)`. | Multiple rooms per user, once per room; one account per claimed person. No slot field. |
| `Post` | Room FK, nullable author, `kind` (`news`/`question`), ordered storage-path JSON `images`, caption (2,000), description, time. | News requires an author and text or 1-5 photos. System question posts have no author. |
| `AdaptedMessage` | Unique `(post,viewer)`, text/status/prompt version/update time. | Viewer-specific cache with stale-processing claims. |
| `VoiceDraft` / `Comment` | Post/author FKs, recognized/converted draft; comment text/source and optional one-to-one draft. | Preparation is private; one draft publishes at most one comment. |
| `Digest` | Unique `(room,date)`, source-post M:N, status, interval, legacy text, JSON `summaries`, timestamps. | Author-ID/text paragraphs rendered with viewer-relative labels. |
| `QuestionTemplate` | Unique date, title (2,000), kind/options. | Optional global editorial override. |
| `DailyQuestion` | Unique `(room,date)`, one-to-one discussion post, frozen kind/options. | One question per room/Korean day. |
| `QuestionAnswer` | Unique `(question,author)`, choice (100), `other_text` (100), text (1,000), tiers, source and timestamps. | One editable answer; discussion uses linked post comments. |

`posts/0006_post_images.py` migrates cover and ordered extra images into `Post.images`, then removes `Post.image`/`PostPhoto`. Legacy `image_url` and single multipart `image` are API conveniences, not separate models. Family migrations instead begin directly with the tree schema and do not import the older slot database (section 6.2).

Feed order is newest time/ID first, capped at 100 news posts without pagination; comments are oldest time/ID first. Daily questions are excluded from the news limit, Digests, memory evidence and post construction. Neo4j episodes are derived records in `family_<room_id>`, with `post_<id>` names for source news posts.

### 4.3 Accounts and current-family consistency

Registration validates a normalized/case-folded username, display name, male/female relationship-label gender, password and optional known `tts_voice`. Passwords require 10-128 characters, a digit, and Django numeric/common/similarity checks. `update_account()` validates name/voice/paired passwords transactionally; rejection changes none. Password changes require the current password, revoke old tokens and return a replacement saved by the client before later requests.

Name changes invalidate room explanation/Digest caches, including structured summaries, and increment each joined room's tree version. The construction worker then synchronizes confirmed identity/relationships; historical post descriptions/episodes and old speech files are not regenerated/deleted automatically.

`GET families/` lists joined rooms. Android restores a saved room only if still joined, or chooses the only membership; several rooms without a valid choice require room selection. `families/current/` verifies `X-Family-Room`. Create/join can add rooms and validate/select the returned room. Feed, upload, Digest, search and speech share a captured room-aware API client; post-object authorization checks the post's own room independently.

Invitation lookup returns string person IDs, version, owner, people, parent edges and partnerships. `FamilyTreeDraft` appends people/links, supports undo and submits `tree_version`, `person_id` and ordered `additions`. Allowed additions are father, mother, unspecified parent, spouse and child; a child may include an eligible existing spouse/co-parent. At most 200 additions are accepted; existing nodes/links cannot be rewritten.

`join_tree()` conditionally increments the expected version and saves additions/person claim/membership in one transaction. Stale trees, occupied people, duplicate membership or competing joins return 409 without partial saves; gender mismatches are rejected. Unclaimed relatives are not accounts. Rule-based graph search derives viewer-relative kinship, using neutral fallbacks rather than face-based identities or guessed age-specific sibling honorifics.

### 4.4 API contracts and authorization

The base is `/api/`, with trailing slashes; JSON is a UTF-8 object. Protected routes use `Authorization: Bearer <token>`. The `api` decorator checks method/token and returns `APIError` as `{"error":"message"}` with `no-store` by default. **Room** below means verified `X-Family-Room`; **object** means membership in the object's room independently of that header.

| Method / path | Access and input | Result / behavior |
| --- | --- | --- |
| `POST accounts/register/`, `accounts/login/` | Anonymous; credentials, plus name/gender/optional `tts_voice` at registration. | Profile/token; registration 201, duplicate username 409, incorrect login 401. |
| `GET`, `PATCH accounts/me/` | Authenticated; PATCH name/voice/paired current-new passwords. | Profile; replacement token after password change. |
| `POST accounts/logout/` | Authenticated. | Revokes presented token. |
| `GET families/` | Authenticated. | Joined room IDs/names, owner flags and member counts. |
| `POST families/create/` | Authenticated; name, room password, optional Digest time. | 201 and room/creator membership; additional rooms allowed. |
| `POST families/lookup/` | Anonymous, valid invitation code/password. | Room/member/versioned tree setup data, no protected posts. |
| `POST families/join/` | Authenticated; invitation, version/person/additions. | Room; stale tree, occupied person or duplicate join returns 409. |
| `GET`, `PATCH families/current/` | Room; PATCH owner-only Digest time. | Selected room, invitation, members/relationships and tree. |
| `GET`, `POST posts/` | Room; POST multipart caption and repeated `images`, or legacy `image`. | Latest 100 news posts plus separate `daily_question` metadata, or confirmed new post; mixed image field styles rejected. |
| `GET posts/{id}/` | Object. | Post and ordered comments. |
| `GET posts/{id}/image/`, `posts/{id}/images/{index}/` | Object; zero-based index. | JPEG or 404; private five-minute HTTP cache. |
| `GET`, `POST posts/{id}/message/` | Object, news only; POST retries failed generation. | Viewer-specific text/status; stale prompt caches refresh. |
| `POST posts/{id}/questions/` | Object, news only; question up to 1,000 chars, up to 10 prior user/assistant turns (1,000 chars each). | Post-QA text; exposed in both assistants. |
| `POST posts/{id}/comments/` | Object; non-blank text up to 2,000 chars. | Typed comment ID; also question discussion. |
| `POST posts/{id}/replies/transcribe/` | Object; audio header and at most 5 MiB. | Recognized text up to 2,000 chars; no publication. |
| `POST posts/{id}/replies/prepare/` | Object; recognized text up to 2,000 chars. | Stored unposted rewritten voice draft. |
| `POST replies/{id}/send/` | Draft author and its post-room membership. | One comment per draft; repeats return the same comment. |
| `GET speech/voices/`, `speech/voices/{key}/sample/` | Anonymous. | Configured list/default and stored MP3 preview (404 if absent); samples cached publicly for one hour. |
| `POST speech/` | Room; non-blank text up to 4,000 chars. | MP3 using account-selected/default voice. |
| `GET`, `POST digests/` | Room; optional `YYYY-MM-DD` query/JSON date. | State, viewer-labelled text, time/source posts; POST retries failure. |
| `GET digests/history/` | Room. | Today, saved dates and dates derived from up to 200 recent news posts. |
| `POST searching/history/` | Room; question up to 1,000 chars. | Text, memories, source episode IDs, filtered `evidence_posts`/`evidence_kind`. |
| `POST searching/memories/` | Room; 1-3 queries, each up to 1,000 chars. | Raw family-scoped retrieval results. |
| `GET daily-questions/today/`, `history/` | Room; history accepts `before=YYYY-MM-DD`. | Today detail, or 30 rows/`next_before`; ensures today's question. |
| `GET daily-questions/{id}/` | Object. | Frozen question, own/others' answers and shared comments. |
| `PUT daily-questions/{id}/answer/` | Object; valid choice/text/tiers, optional reason/source/other text. | Upsert own answer and return detail; cannot change another member's answer. |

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

`PhotoSelection` is a platform-independent state object. It tracks ordered selected URIs, single/multiple mode and the preview URI. In multi-select mode, tapping appends in order, tapping a selected photo removes it, and an attempted sixth photo is rejected. `PhotoPickerActivity` queries local MediaStore in pages, handles OS-version-specific full/limited photo access, preserves selection/scroll state across recreation and returns confirmed URIs in order. Cancelling the picker leaves the previous composer draft intact. Confirming a new set replaces it. A successful new camera capture replaces the photo set with one image; cancelling capture does not replace it.

The composer uses `DraftPhotoStrip` to preview/remove files and preserves caption text while changing photos. It permits non-blank text alone, photos alone, or both. `ApiClient.uploadPost()` streams multipart parts with a fixed content length rather than assembling the full upload body in memory. The client/service accept up to five photos and 2,000 caption characters. Old 10 MiB/file and 30 MiB/selection byte limits are removed; the source-pixel guard is now 100 million pixels per image. Committed Nginx independently caps an entire request at 200 MiB. Framework buffering thresholds are not per-photo limits.

Pillow verifies every image, applies EXIF orientation, converts to RGB, scales within 1600 x 1600 and writes a normalized JPEG at quality 88 without retaining the original EXIF metadata. All inputs are prepared before persistence. `save_post()` creates the relational post and ordered storage-path list transactionally; if storage/database work fails, it attempts to delete files already written. Filesystem cleanup is compensating work, not a filesystem/database atomic transaction.

All paths are stored in ordered `Post.images`; the first supplies the compatibility cover URL. `StoredPhoto` gives AI callers lazy file access. The indexed image route replaces the old extra-photo-ID route. Upload success does not wait for `Post.description` or Neo4j ingestion. After confirmed publication, the waiting overlay is removed before the approximately three-second joyful-grandchild result; only post/comment sends use this completion view. Upload uncertainty has no general idempotency key, so a manual retry after a lost success response can duplicate a post.

### 4.6 Photo rendering, caches and cancellation

`PhotoCarousel` creates page frames but binds only the current and adjacent pages. It remembers each photo’s last measured aspect ratio independently of its drawable, keeping dimensions stable when off-screen bitmaps are released. The main view uses `FIT_CENTER` and a neutral background; small thumbnails use cropped previews. Swipe, thumbnails and explicit Previous/Next controls share the current-index state.

`ViewportPhotoLoader` observes layout/scroll/attach state on the activity root, stores weak view bindings and updates views on the main thread. Full pages use carousel visibility for limited neighboring-page prefetch; thumbnail visibility is checked separately. A source key includes server, token and URL; a decoded-image key also includes display width, height and crop mode. Downloads and equal-size decodes share in-flight work. The compressed-byte cache is capped at 4 MiB and decoded-bitmap cache at 12 MiB.

Before decoding, the loader reads image bounds and chooses a sampling factor. Full images fit within both display dimensions; thumbnails region-decode their center crop, avoiding a huge intermediate bitmap for tall or wide sources. Off-screen image views release their drawables. Unused queued downloads/decodes are cancelled and purged; an already running HTTP operation may continue until completion or timeout. Binding identity and generation checks discard stale results, and unpublished intermediate bitmaps can be recycled safely. Navigation clears bindings; account/server changes also clear caches; activity destruction removes observers and closes workers. These cache caps do not cap total application memory, local draft allocations or all UI objects.

Pull-to-refresh wraps the feed in `SwipeRefreshLayout`. It activates only at the top and while not busy. A refresh uses its own indicator rather than a full-screen waiting cover, ends the indicator on completion/failure and preserves the existing feed if that refresh fails. The navigation tabs do not implement continuous synchronization; the feed is now a letter deck rather than the former vertical list.

### 4.7 Voice comment and speech flow

```mermaid
sequenceDiagram
  participant A as Android member
  participant B as Django
  participant E as ElevenLabs
  participant L as LLM and memory
  A->>B: Explicit Finish, upload audio
  B->>E: STT
  E-->>B: Recognized text
  B-->>A: Recognized text
  A->>B: Prepare recognized text
  B->>L: Rewrite, optionally retrieve family context
  B-->>A: Stored unposted draft
  Note over A: Read/listen, Send or Speak again or Cancel
  A->>B: Confirm Send with draft ID
  B-->>A: One stored comment for this draft
  Note over A: Remove waiting, then completion animation
```

Opening Android recording starts capture when permission is available; its one control finishes capture, starts/retries when idle, or processes a retained limit-stopped recording. Finishing sends the retained M4A file to the post-authorized transcription route. The backend checks file size/header and forwards it with Korean language configuration to ElevenLabs; there is no application model for storing raw incoming recordings. Framework buffering or an external provider’s retention is a separate policy concern. No recognized speech yields a correctable failure, not an empty comment.

The client sends recognized text to the separate prepare route. The backend supplies speaker, post author/caption and family-tree names to the correction prompt, optionally retrieves phonetic correction evidence, preserves intent/negation/dates/quantities/conditions, and stores `VoiceDraft`. Android displays the source post, recognized text and converted text, with optional speech playback. It offers Send and Speak again, with Back/navigation for leaving. Android does not directly edit recognized/prepared text; the web client allows transcription correction before requesting a rewritten draft, then requires confirmation of that draft. Only Send reaches `replies/{id}/send/`. The service checks author/room and uses the one-to-one draft relation plus `get_or_create()` inside a transaction, publishing the stored `converted` text exactly once for that draft rather than trusting replacement text from the client.

TTS authorizes the selected room and resolves the account's `tts_voice` through the server voice catalog. Registration/account editing can play committed previews without a new synthesis call; unavailable samples are not offered as playable. The server cache key is SHA-256 over room ID, TTS model, voice ID and text. A fixed set of 32 in-process locks reduces duplicate same-key work, and successful MP3 writes use a temporary file followed by `os.replace()`. The adapter validates non-empty audio type and a 16 MiB result limit. Cached files remain server-local without an eviction/retention policy; locks are not shared between server processes. Android deletes its temporary playback file when playback ends or stops.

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
| Post QA | Post/question/dialogue -> `ANSWER` decision -> optional retrieval -> `ANSWER`. | One batch, at most five queries/five unique memory items selected round-robin; no second round. |
| Voice correction | Recognized text/speaker/caption/family names -> `QUERY` decision -> optional retrieval -> `STT`. | At most three search calls; ambiguous corrections retain recognized wording. |
| Daily Digest | Author-grouped posts/explicit photo association -> direct `SUMMARY`. | No retrieval; strict author-ID-keyed response; eight-post/eight-image photo budget. |
| Family history | Search -> grounded `ANSWER` with source episode IDs. | Empty results return no-records; citations must exist in retrieved sources. |
| Raw memory lookup | Family-bound parallel searches. | Public 1-3 queries, each at most 1,000 chars. |
| Construction | Confirmed tree sync -> describe news -> add episode/embedding. | Up to 100 new posts oldest first; five-second loop delay; `--once` one pass. |

Search embeds a query once, runs fact BM25/cosine and episode BM25 plus custom cosine retrieval, and combines episode rankings with reciprocal-rank fusion. Results/sources remain filtered to `family_<room_id>`. Facts retain validity/invalidation times; episode `recorded_at` is not a factual validity interval. Full photo descriptions can therefore be found even when few useful fact edges were extracted.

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

Android's **하루** shows date/count, a horizontally scrollable source-cover strip (initials for text-only posts), author paragraphs with bold labels and playback. The header calendar uses Digest history: only available past/today dates plus today are selectable. Selecting a date opens its cutoff-based Digest, not an arbitrary midnight-to-midnight feed filter. Web has its own date/history view. Both distinguish pending/processing/ready/empty/failed and allow check/retry/playback without automatic rollover or push.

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

Client-side `401` removes the current saved session and opens login with a re-login explanation. Other handled failures show a dialog or panel-specific error. Empty/HTML 5xx, connection failures and timeouts have distinct notices. A 503 `code=maintenance` opens a recoverable overlay; reconnect uses safe connectivity GETs and never replays failed writes. Initial feed-load failure offers reload/return; failed pull-refresh preserves existing posts. Success animation appears only after a confirmed publication and never masks a failure. API errors use `no-store`; authenticated photos intentionally override this with private caching. Token/server changes clear in-memory photos, reducing reuse across account boundaries.

### 4.11 Daily conversation questions

A validated JSON rotation supplies choice, text, weather and tier questions; a dated `QuestionTemplate` overrides it. Titles are 1-2,000 characters; non-text kinds require 2-6 distinct options up to 100 characters, and text has none. The rotation starts on 2026-10-31 and wraps by date. Editing the file needs a server restart, not a client rebuild; published definitions remain frozen.

The first feed/today/history request ensures one question per room/Korean day without an AI call or separate scheduler. Question post and `DailyQuestion` are saved transactionally under unique `(room,date)`. SQLite lock conflicts roll back before bounded retry; six exhausted attempts return 503. Losing transactions cannot leave duplicate questions/orphan posts. History uses a 30-row date cursor; past answers remain editable.

Members may read before answering. Choice/weather permits one choice and optional reason; **기타** requires separate 1-100 character `other_text`. Text requires a non-blank answer up to 1,000 characters. Tier grades every option S/A/B/C with optional reason. Upsert maintains one answer per member/question. Shared discussion uses the linked post's comments. Daily answer/comment voice input transcribes into editable fields; it does not auto-publish or request ordinary post summary/QA.

The Android preview reserves space below the header. Its unread marker compares an opaque change token from other members' answers/comments; opening clears it without participation. Closing/reopening preserves unsent choices, text, grades and comments within the same account/server/room/question, resolving today's question before restoration. These activities remain outside news cards, Digests and Graphiti post ingestion.

### 4.12 Desktop web client

Django serves `/` and allowlisted `/web/assets/<name>` with same-origin CSP, no-sniff, frame denial and no-cache. Hash navigation covers feed, memories, Digest, family/settings and rooms. Sidebar navigation/dialogs replace Android tabs/sheets. Feed text/author filtering searches the latest 100 loaded news posts, not the graph archive.

Bearer tokens live in tab `sessionStorage`; last room per account, text preference, unread state and assistant geometry use browser storage. Account/room changes clear owned transient question/conversation state and protected-image Blob caches. Fetch requests carry the room, omit cookies and use a 150-second timeout. Authenticated local image requests produce revocable Blob URLs without tokens in image URLs.

The movable/resizable browser assistant captures post context. The client shares tree joining, post QA/history, original evidence cards, daily questions, voice choice and profile updates. `getUserMedia`/`MediaRecorder` needs HTTPS or localhost, stops at two minutes or an earlier size threshold, and rejects transcription uploads over 5 MiB. Ordinary web replies allow correction of recognized text before rewrite; Android's ordinary reply does not. Both require final-draft confirmation. Reduced-motion settings suppress success animation movement. Client flows are therefore documented separately.

## 5. UI and Accessibility Design

Frontend-v2 uses white paper, warm coral/peach, beige supporting panels, photo letters and a transparent child mascot, superseding the old blue/off-white palette.

| Token | Android value | Use |
| --- | --- | --- |
| Background / surface | `#FFFFFF` | Screens/cards. |
| Accent / soft accent | `#BE5239` / `#FAE8DC` | Emphasis/actions. |
| Muted surface / blush | `#F7EDDB` / `#FFEFE1` | Supporting/selected/comment surfaces. |
| Text / secondary / supporting | `#442C30` / `#7C675F` / `#68483B` | Body/metadata/controls. |
| Border / sheet | `#EEDFCC` / `#FFF9EE` | Dividers/sheets. |

`Ui.kt` uses Pretendard Medium body text and Dunggeunmiso titles; other bundled fonts remain for specific/legacy surfaces. Sizes vary (commonly 18sp standard/23sp large); generic buttons default to 56dp, prominent actions 64/76dp, recording 88dp, compact comment controls 48/64dp. These values do not prove that every accessibility target is met.

Large text scales selected content/actions. Labels, accessibility descriptions and Previous/Next supplement icons, color, dragging and gestures. The assistant hides for modal/loading/recording/settings contexts and can move without moving post metadata. Native accessible tree buttons overlay parent/spouse connectors, with pan/zoom/recenter/undo during joining and a read-only settings view. Multiline comments reserve send space above the keyboard. Waiting and approximately three-second confirmed post/comment success remain sequential.

Web adapts navigation/panels to browser widths, keyboard and reduced-motion settings; Android dp/sp targets are not browser measurements. Device, contrast and older-adult validation belong in Testing Documentation.

## 6. Runtime and Deployment

### 6.1 Processes and configuration

| Runtime | Startup / role | Boundary |
| --- | --- | --- |
| Django + SQLite/media | Install backend dependencies, `python backend/manage.py migrate`, then suitable WSGI/ASGI service. | WSGI/ASGI initializes search clients, requiring OpenAI/Neo4j configuration. `runserver` is development-only. |
| Web launcher | `python web/run.py --host 127.0.0.1 --port 8000`; migrates by default, serves UI/API together. | `--skip-migrate`/`--no-reload` available; also uses development `runserver`. |
| Search pool | Four persistent worker/client/event-loop sets per process by default. | No separate daemon, bounded queue or global workflow deadline. |
| Digest scheduler | `python backend/manage.py run_digest_scheduler`; optional `--once`. | Separate process with 30-second loop delay, not complete historical backfill. |
| Construction / Neo4j | `python backend/manage.py run_construction_worker --family-id <id>`; optional `--once`. | Local OS-locked worker per family; tree sync, news ingestion, embedding repair. |
| Daily questions | Valid `backend/apps/posts/data/daily_questions.json`. | Lazy publication requires no AI call/scheduler; normal API startup still initializes search clients. |
| Voice catalog/samples | `TTS_VOICES`, `TTS_DEFAULT_VOICE`, `generate_voice_samples`. | Stored previews need no new provider call; synthesis/transcription needs ElevenLabs. |
| Nginx | `deploy/nginx/nginx.conf`; setup/prefix in repository web guide. | Loopback 8080 -> Django 8000; public HTTPS ingress is separate. |

Repository `.env` is loaded without replacing existing process variables. Configure Django secret/debug/hosts, `OPENAI_API_KEY`, Neo4j URI/user/password, model groups and `ELEVENLABS_API_KEY` for the chosen environment. Keep credentials out of Wiki/assets/APKs. `PUBLIC_ORIGIN` validates an HTTPS origin without `/api/`, credentials, query or fragment.

Nginx checks `maintenance.flag` per request. Planned maintenance/upstream failure returns static web HTML or API 503 JSON with `code=maintenance`, `no-store` and `Retry-After: 60`; notice/assets remain reachable without Django. Django's feature-specific errors pass through. Proxy connect/read/send timeouts are 3/180/180 seconds, with a 200 MiB whole-request cap. These are deployment settings, not product latency guarantees; reconnect never automatically replays writes.

### 6.2 Client/server version alignment and migration

Debug defaults to `http://10.0.2.2:8000/api/`, overridable by `talkDockApiUrl`; saved debug server preferences can outlive APK upgrades. Release derives HTTPS `/api/` from environment/repository `PUBLIC_ORIGIN` and fails the build if invalid/missing. `assembleApks` produces distribution `talkdock.apk` and `talkdock_local_dev.apk`. Release currently uses development signing, not a completed store-release process.

Web uses its serving origin/shared backend; browser recording needs HTTPS or localhost. Nginx/HTTPS ingress/firewall, worker lifetimes and durable storage determine remote availability. A merge or APK installation does not deploy the backend.

Family migrations start directly with the tree schema, without old slot-data import. Repository setup calls for resetting an older **disposable local** database before migration. A retained/shared database requires a separate backup/conversion plan; migrations alone must not be described as preserving those memberships. Post-image migration preserves cover/extra order; later migrations add voice selection, author summaries and daily questions/other text. SQLite/media/graph snapshots need a consistent recovery policy.

## 7. Limitations and Implementation Roadmap

| Current design limit | Work boundary / next implementation decision |
| --- | --- |
| `MainActivity` coordinates most screens and state. | Android: separate screen/state ownership and cancellation scopes while keeping current navigation and accessibility behavior. Do not describe a future MVVM refactor as already implemented. |
| No cross-device drafts or password reset. | Accounts/product: define recovery identity, reset UX and draft lifecycle separately from ordinary re-login. |
| Multiple-room selection is implemented; leaving and slot-data import are not. | Define leave/ownership-transfer and conversion behavior; preserve room context/draft isolation. |
| SQLite/local media and OS locks are host-local. | Operations/backend: define durable HTTPS hosting, backup, database choice, shared storage and cross-process job coordination before scaling. |
| Custom image loader and local preview caches. | Android: maintain visibility/generation cleanup and input bounds across screen changes, permissions and image shapes; consider a mature image library if lifecycle complexity grows. |
| Worker pool has no explicit submission backpressure or end-to-end deadline. | Backend/AI: define admission limits, cancellation, process supervision and a durable job mechanism if traffic grows. |
| Derived graph and speech files have no comprehensive update/delete lifecycle. | AI/backend/product: define rebuilding after profile/source changes, retention and deletion propagation across stores/providers. |
| Post QA/history have Android/web entry points; evidence depends on ingested records. | Preserve citations, room filtering, uncertainty, partial-source recovery and cancellation. |
| Password similarity/common checks may be hard for some users. | Product/accounts: agree usability/security policy; current validation stays in force until explicitly changed. |
| News remains capped at 100; no push, post edit/delete or free editing of existing tree links. | Define pagination, ownership/mutation, graph deletion and notification scope before extending APIs. |

The developer boundaries above are an implementation roadmap, not assignments to named teammates or a schedule. Coordination points include the post `images` response, personal-vs-room authentication, family selection, generated-text states and graph source identity. Performance results and test plans belong in Testing Documentation.

## 8. Design Patterns

The course requests detailed pattern documentation for Iteration 5. The following two recognizable structures already exist in the reviewed code and provide an initial record; they should be revisited when later refactors are complete. They are not evidence that the app follows every formal role of a larger architectural framework.

### 8.1 Decorator - shared API boundary

**Location:** `backend/apps/api.py`, used by the domain view functions.

**Problem and choice:** Each view needs method/authentication/error handling without repeating those checks. The function decorator wraps the view instead of placing a separate copy in every handler. Unlike a route-wide anonymous assumption, `anonymous=True` is explicit for the small set of public entry points.

**Roles:** The view is the wrapped operation, `api()` is the configurable decorator factory, and `wrapped()` supplies the shared boundary before and after invoking the view. Django routing invokes the decorated callable.

**Benefit:** Method handling, token validation, `APIError` serialization and cache defaults have one implementation. Per-resource authorization still belongs inside `post_for()`/domain services; the decorator alone does not prove room access.

Core application excerpt (shared wrapper details omitted):

```python
@api("POST")
def text_comment(request, pk):
    post = post_for(request, pk)
    text = required(body(request), "text", 2000)
    comment = Comment.objects.create(
        post=post, author=request.user, text=text
    )
    return {"id": comment.pk}
```

### 8.2 Facade - application HTTP operations

**Location:** `client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt`.

**Problem and choice:** Screens need operations such as publishing photos and transcribing audio without constructing boundaries, streaming lengths, authentication headers or response parsing themselves. `ApiClient` supplies a small application-facing facade over `HttpURLConnection`; this lightweight choice avoids a separate networking framework in the current scope.

**Roles:** `MainActivity` is the caller, `ApiClient` is the facade, and `HttpURLConnection` plus multipart/output streams form the underlying subsystem. `UploadPart` represents one streamed file part. `ApiException` conveys status-aware failure back to the screen.

**Benefit:** Multipart formatting, bearer headers, timeouts, byte transfer and JSON/error conversion are centralized. This is a network facade rather than a full domain repository; screens still construct endpoint paths and coordinate state.

Core excerpt:

```kotlin
fun uploadPost(photos: List<File>, caption: String): JSONObject =
    multipartParts("posts/",
        photos.mapIndexed { index, file ->
            UploadPart("images", "photo-$index.jpg", "image/jpeg", file)
        },
        mapOf("caption" to caption))
```

## 9. Implementation References

All code links below are pinned to the reviewed `iteration-3-demo` revision rather than an unrelated personal repository. The document retains architecture, data/API rationale and the initial pattern record, with Iteration 3 web/graph/question references below. Test plans and measurements remain in Testing Documentation.

| Area | Snapshot reference |
| --- | --- |
| Android build and dependencies | [App Gradle configuration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/build.gradle.kts) |
| Screens, room confirmation, refresh and feedback | [MainActivity](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| HTTP facade / local accounts | [ApiClient](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt), [SessionStore](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/src/main/java/kr/talkdock/app/data/SessionStore.kt) |
| Selection / display | [PhotoSelection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java), [PhotoCarousel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/src/main/java/kr/talkdock/app/ui/PhotoCarousel.kt), [ViewportPhotoLoader](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/app/src/main/java/kr/talkdock/app/ui/ViewportPhotoLoader.kt) |
| Routes and API decorator | [urls.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/configs/urls.py), [api.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/api.py) |
| Accounts / family admission | [Account services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/accounts/services.py), [Family services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/families/services.py) |
| Post schema / persistence | [Post models](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/posts/models.py), [Post services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/posts/services.py) |
| Draft publication / Digest | [Reply views](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/replies/views.py), [Digest services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/digests/services.py) |
| AI routes and prompts | [Post flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai/post_flow.py), [Generic flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai/flow.py), [Prompts](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai/prompts.py) |
| Memory construction / search | [Construction worker](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai_workers/construction_workers.py), [Search workers](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai_workers/searching_workers.py), [Graphiti setup](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai_workers/graphiti_client.py) |
| Speech and environment | [Speech provider](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/speech/provider.py), [Settings](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/configs/settings.py) |
| Web / deployment | [Web UI](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/web/assets/app.js), [Web serving](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/configs/web.py), [Nginx](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/deploy/nginx/nginx.conf) |
| Versioned tree / projection | [Tree joins](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/families/utils/tree.py), [Family projection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/utils/family_graph.py) |
| Daily questions / evidence / Digest format | [Daily questions](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/posts/daily_questions.py), [Evidence](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/apps/searching/evidence.py), [Digest output](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/backend/integrations/ai/digest_output.py) |

This Markdown file embeds editable Mermaid diagrams for architecture, schema and runtime flows. Diagrams simplify framework internals; code and the data/API constraints define the reviewed implementation. Deployments and future refactors must update this document when those boundaries change.
