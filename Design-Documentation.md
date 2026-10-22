# T12 - Talk Dock Design Documentation

## Contents

1. [Document Revision History](about:blank#1-document-revision-history)
2. [Purpose and Design Scope](about:blank#2-purpose-and-design-scope)
3. [System Design](about:blank#3-system-design)
4. [Design Details](about:blank#4-design-details)
5. [UI and Accessibility Design](about:blank#5-ui-and-accessibility-design)
6. [Runtime and Deployment](about:blank#6-runtime-and-deployment)
7. [Limitations and Implementation Roadmap](about:blank#7-limitations-and-implementation-roadmap)
8. [Design Patterns](about:blank#8-design-patterns)
9. [Implementation References](about:blank#9-implementation-references)

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-06 | Initial Iteration 1 design. |
| Rev 1.1 | 2026-10-19 | Reconciled the Iteration 2 architecture and code: personal accounts and profile changes, canonical family membership, text-only/multi-photo posts, gallery selection and bounded image loading, sequential publication feedback, feed refresh, updated UI, direct post summaries, family-scoped memory construction/retrieval, and current API/data models. Added diagrams, runtime dependencies, explicit limitations and two current pattern examples. |

## 2. Purpose and Design Scope

Talk Dock (토닥) is a Korean Android application for asynchronous family communication. Members publish text and photos in a private family room; older adults can listen to post explanations and prepare a reviewed text comment by speaking. A room-wide Daily Digest summarizes eligible updates at a configured time.

This document is for developers maintaining and extending the system. It describes the merged `iteration-2-demo` implementation at `00ea2d04fb0b9c5814615ecfc868b732d7888dfd`, reviewed on 2026-10-19. It updates the existing Wiki rather than assuming that the old Iteration 1 architecture is still accurate. A code revision is not evidence that the same revision is deployed on a school or public server.

The baseline includes personal registration/login/re-login, name/password editing, one current family per account, invitations and supported relationship slots, text-only or up-to-five-photo posts, ordered photo selection, post listening, typed and reviewed voice comments, pull-to-refresh, large-text preferences and Daily Digests. Backend post-question/history APIs are documented as backend capabilities; the reviewed Android app does not expose a question-entry screen.

User-visible scenarios belong in [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Design-Documentation/Requirements-and-Specifications), including the companion v1.3 revision. Testing plans, measurements and results belong in [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Design-Documentation/Testing-Documentation) and are intentionally excluded here. Video posts, room switching/leaving, arbitrary genealogy, password reset, push notifications and permanent hosting are outside the current implementation.

## 3. System Design

### 3.1 Architecture and trust boundaries

The system uses a client-server architecture. Android handles interaction, temporary drafts, recording/playback and display. Django owns authentication, current-room selection, authorization, relational records and protected media. AI credentials and graph credentials stay on the server. SQLite is the authoritative application database; Neo4j holds a derived family-memory graph and does not replace the membership or posting database.

```mermaid
flowchart TB
  A[Android client] -->|JSON / multipart / image / audio| B[Django API]
  B --> D[(SQLite authoritative records)]
  B --> F[(Protected local media)]
  S[Digest scheduler] -->|generate due interval| B
  B --> W[In-process search and AI pool]
  W --> L[OpenAI]
  W -. family-scoped retrieval .-> N[(Neo4j derived memory)]
  C[Per-family construction worker] -->|poll posts| D
  C -->|vision description| L
  C -->|episodes| N
  B --> E[ElevenLabs STT and TTS]
```

The client exchanges authenticated JSON, multipart uploads, protected image bytes and MP3 speech with Django. A reachable HTTPS endpoint is needed for shared-phone use; a local emulator can use the debug default. The Digest scheduler and per-family construction worker are separate processes. Search is a worker pool inside the API process; callers wait for its result. OpenAI supplies text/vision generation and Graphiti-related language, embedding and reranking calls. ElevenLabs supplies STT/TTS. Search scopes are selected from authenticated membership, not a room identifier suggested by the model.

### 3.2 Major components and responsibilities

| Component | Responsibility | Implementation |
| --- | --- | --- |
| Android orchestration | Navigation, screen state, API/device coordination, canonical-room checks and publication feedback. | `MainActivity.kt` |
| UI construction | Programmatic Views, typography, buttons, inputs, icons and shared palette. | `ui/Ui.kt`, character/waiting/success Views |
| HTTP adapter | JSON, streaming multipart uploads, authenticated image and speech requests; status-aware failures. | `data/ApiClient.kt` |
| Local account store | Selected server, signed-in account, saved accounts and per-account local text preference. | `data/SessionStore.kt` |
| Gallery and draft presentation | MediaStore access, ordered selection, preview/removal and permission states. | `PhotoPickerActivity.kt`, `PhotoSelection.java`, `DraftPhotoStrip.kt` |
| Remote photo presentation | Carousel navigation, aspect-ratio retention, visible-image binding, small thumbnail decoding and queued-work cancellation. | `PhotoCarousel.kt`, `ViewportPhotoLoader.kt` |
| Voice device adapters | Temporary AAC/M4A recording and MP3 playback with lifecycle cleanup. | `device/Voice.kt`: `Recorder`, `Speaker` |
| API boundary | Method checks, bearer authentication, structured application errors and routing. | `apps/api.py`, `configs/urls.py` |
| Application domains | Account, family, post, comment/draft, Digest and family-history services. | `apps/accounts`, `families`, `posts`, `replies`, `digests`, `searching` |
| AI adapters | Feature prompts, synchronous application boundary, post-specific generation and generic retrieval flows. | `integrations/ai/provider.py`, `post_flow.py`, `flow.py`, `prompts.py` |
| Memory construction | Describe ordered post media, persist description and add family-scoped episodes asynchronously. | `feed_description.py`, `ai_workers/construction_workers.py` |
| Memory retrieval | Family-bound Graphiti search, temporal/source evidence and request-owned SDK lifecycle. | `ai_workers/searching_workers.py`, `searching_graphiti.py`, `graphiti_client.py` |
| Speech provider | HTTP STT/TTS calls, size checks, family/voice/text cache and protected MP3 responses. | `integrations/speech/provider.py`, `views.py` |

Paths in the Android rows are under `client/app/src/main/java/kr/talkdock/app/`; backend rows are under `backend/`. Section 9 links the reviewed code snapshot.

### 3.3 Libraries, platforms and configuration defaults

| Area | Declared technology | Design role |
| --- | --- | --- |
| Android platform | Android Views with Kotlin/Java; min SDK 26; compile/target SDK 36. | Native screen, permission, camera, media and lifecycle integration. |
| Build | Android Gradle Plugin 9.4.1; Java 17 compile target; repository setup recommends Android Studio JDK 21. | Reproducible build configuration; tool JDK and language bytecode target are distinct. |
| Android dependencies | `androidsvg-aar:1.4`, `core-ktx:1.10.1`, `activity-ktx:1.10.1`, `swiperefreshlayout:1.2.0`. | SVG assets, Android conveniences, activity result handling and feed refresh. |
| HTTP/device APIs | `HttpURLConnection`, `MediaStore`, `MediaRecorder`, `MediaPlayer`. | No extra networking or image-loading framework in the main client. |
| Backend | Django `>=5.2,<5.3`; Pillow `>=11,<13`. | Models, transactions, routing, management commands and image normalization. |
| Memory integration | `graphiti-core==0.30.2`, Neo4j, `httpx`; OpenAI/Neo4j SDKs imported through the dependency stack. | Derived graph construction, retrieval, embedding and generation. Not every transitive dependency is pinned separately. |
| Primary storage | SQLite and local files under `MEDIA_ROOT`. | Authoritative account/family/post records, normalized images and generated-speech cache. |
| LLM defaults in this revision | `OPENAI_MODEL`, `POST_AI_MODEL` and `GRAPHITI_MODEL` default to `gpt-6-luna`; post service tier `fast`, reasoning effort `none`. | Environment-overridable defaults, not a guarantee of provider availability or of the model deployed elsewhere. |
| Embeddings | `text-embedding-3-small`. | Graphiti’s configured embedding model. |
| Speech defaults | ElevenLabs `scribe_v2` and `eleven_multilingual_v2`; selected voice ID supplied by environment. | Korean STT and MP3 TTS; TTS speed is configured as 0.85 in the adapter. |

### 3.4 Architectural decisions

| Decision | Rationale | Trade-off or boundary |
| --- | --- | --- |
| Client-server AI instead of on-device processing | Shared family state, centralized prompts/caches and server-only credentials. | Network/provider dependency and external processing of family media. |
| REST-style HTTP instead of WebSocket | Discrete publish, fetch, transcribe, review and send operations keep the prototype straightforward. | Updates require refresh/revisit; there is no real-time push channel. |
| Personal authentication separate from invitation | Re-login restores the same identity without reclaiming an occupied family position. | Password validation, session rotation and account-recovery policy become separate responsibilities. |
| Service-confirmed family instead of trusting a cached room | Viewing and posting must agree on the backend’s current-room rule. | Startup/login/setup require a room check; offline restoration cannot imply verified membership. |
| SQLite plus local media | Simple prototype setup and Django integration. | Host-local persistence, limited concurrent writes and no distributed transaction across database/files/Neo4j. |
| Relational publication before graph construction | A successful post does not wait for vision/graph extraction. | Graph memories are eventually available and require a running construction worker. |
| Direct post summary; optional retrieval for questions | A post explanation stays grounded in its own text, images and viewer relationship. Questions can request missing family context separately. | Separate prompts, budgets and failure paths must be maintained. |
| Explicit voice review before send | Recognition and rewriting can be wrong; drafting must not publish automatically. | More interaction steps, balanced by one Start/Finish recording control. |
| Display-sized, viewport-driven image loading | A feed can contain many photos without retaining every decoded image or using full images as thumbnails. | Custom lifecycle/cancellation code and limited prefetching must be maintained. |
| Management commands instead of a task broker | One Digest process and one construction process per family fit the prototype. | Scheduling/ingestion stop when processes stop; locks and queues are not a distributed job system. |

## 4. Design Details

### 4.1 Android state, navigation and device adapters

`MainActivity` remains a single-activity screen controller using programmatic Views; the current code is not MVVM and has no ViewModel/repository layer. `navigation()` changes the logical screen/page generation, stops speech and recording, releases photo bindings, rebuilds the View tree and installs the back action. The bottom destinations are Feed (소식), Family Room (가족방) and Settings (설정). Daily Digest is reached from the feed rather than a separate bottom tab.

Ordinary foreground requests use one background executor and a `busy` guard. Summary work has a separate two-thread executor and generation/request checks so stale callbacks do not overwrite a new screen. Image loading has its own two workers. UI mutation occurs on the main thread. `ApiClient` sets a 10-second connection timeout and an 80-second read timeout. These socket settings are not a global deadline for an entire multi-step AI workflow.

Activity state saves the logical screen, selected post, caption, photo paths, selected-photo index and pending camera path where possible. `SessionStore` saves server URL, selected account JSON, saved accounts and that account’s `large` preference in private `SharedPreferences`. Tokens are stored in this app-private file without an encryption layer. Password inputs disable hierarchy-state saving. A changed debug service address clears saved accounts because their tokens belong to another backend. Draft persistence is best effort; there is no durable cross-device draft service.

`Recorder` wraps `MediaRecorder` as `start()`, `finish()` and `close()`. It writes a temporary mono AAC recording in an M4A container at 16 kHz/64 kbps, with a 60-second limit. The limit ends recording but leaves explicit processing to the member. `Speaker` wraps `MediaPlayer`, plays a temporary MP3 asynchronously and deletes/releases it on stop, completion or error. Navigation/background lifecycle handlers stop playback and active recording; retained drafts do not imply persistent raw-voice publication.

### 4.2 Data model and invariants

```mermaid
erDiagram
  USER ||--o{ ACCESS_TOKEN : owns
  USER ||--o{ MEMBERSHIP : joins
  USER ||--o{ FAMILY_ROOM : creates
  FAMILY_ROOM ||--o{ MEMBERSHIP : contains
  FAMILY_ROOM ||--o{ POST : contains
  USER ||--o{ POST : authors
  POST ||--o{ POST_PHOTO : contains
  POST ||--o{ ADAPTED_MESSAGE : generates
  USER ||--o{ ADAPTED_MESSAGE : views
  POST ||--o{ VOICE_DRAFT : receives
  USER ||--o{ VOICE_DRAFT : prepares
  POST ||--o{ COMMENT : contains
  USER ||--o{ COMMENT : authors
  VOICE_DRAFT o|--o| COMMENT : publishes_as
  FAMILY_ROOM ||--o{ DIGEST : owns
  DIGEST }o--o{ POST : summarizes
  USER {
    int id PK
    string username
    string password
    string display_name
    string gender
  }
  ACCESS_TOKEN {
    int id PK
    int user_id FK
    string digest UK
    datetime expires_at
  }
  FAMILY_ROOM {
    int id PK
    int owner_id FK
    string invite_code UK
    string password_hash
    time digest_time
  }
  MEMBERSHIP {
    int id PK
    int room_id FK
    int user_id FK
    string slot
    datetime joined_at
  }
  POST {
    int id PK
    int room_id FK
    int author_id FK
    string image
    string caption
    text description
    datetime created_at
  }
  POST_PHOTO {
    int id PK
    int post_id FK
    string image
    int position
  }
  ADAPTED_MESSAGE {
    int id PK
    int post_id FK
    int viewer_id FK
    text text
    string status
    string prompt_version
  }
  VOICE_DRAFT {
    int id PK
    int post_id FK
    int author_id FK
    text recognized
    text converted
  }
  COMMENT {
    int id PK
    int post_id FK
    int author_id FK
    int draft_id FK
    text text
    string source
  }
  DIGEST {
    int id PK
    int room_id FK
    date date
    text text
    string status
    datetime window_start
    datetime window_end
  }
```

The ER diagram shows the main relationships; the foreign-key columns below specify all ownership/viewer links. Diagrams are embedded as editable Mermaid code and render directly in the Wiki, without separate image files.

| Entity | Key fields and relationships | Invariant / role |
| --- | --- | --- |
| `User` | Django `AbstractUser`; `username`, hashed `password`, `display_name` (40), `gender`. | Personal identity independent of device or invitation; services normalize/case-fold usernames. |
| `AccessToken` | `digest` (unique SHA-256), `user` FK, `expires_at`. | Only the raw token is returned to the client. Server storage keeps its digest; expiry is 30 days from issue. |
| `FamilyRoom` | `name` (60), unique `invite_code`, `password_hash`, `owner` FK, `digest_time`, creation time. | Default cutoff 21:00 KST; account password and room password are separate hashes. |
| `Membership` | `room` FK, `user` FK, `slot`, `joined_at`. | Unique `(room,user)` and `(room,slot)`. One-room-per-account is a service policy, not a global `UNIQUE(user)` database constraint. |
| `Post` | `room` FK, `author` FK, optional `image`, `caption` (2,000), `description`, creation time. | First image remains in the legacy `image` field; no image is valid when text is non-blank. `description` is derived background-ingestion text. |
| `PostPhoto` | `post` FK, `image`, `position`. | Extra ordered images; unique `(post,position)`. A normal new post has at most four extras after its cover image. |
| `AdaptedMessage` | `post` FK, `viewer` FK, `text`, `status`, `prompt_version`, `updated_at`. | Unique `(post,viewer)` because relationship wording can depend on the listener. |
| `VoiceDraft` | `post` FK, `author` FK, `recognized`, `converted`, creation time. | Private preparation state; no published comment is created merely by preparing it. |
| `Comment` | `post` FK, `author` FK, `text`, `source`, optional one-to-one `draft`, creation time. | A voice draft maps to at most one comment; typed comments have no draft link. |
| `Digest` | `room` FK, `date`, `text`, `status`, `window_start`, `window_end`, timestamps; M:N relation to `Post`. | Unique `(room,date)`; the join table retains the chosen source posts. |

Feed order is newest post/time/ID first; comment order is oldest time/ID first. The feed currently returns the latest 100 posts without pagination. Graphiti episodes are separate derived records in Neo4j, grouped by `family_<room_id>` and named `post_<post_id>`; they are not Django model rows or the source of membership authorization.

### 4.3 Accounts and current-family consistency

Registration validates username, display name, relationship-wording preference and password. Login authenticates the existing user and issues another bearer token. Passwords currently require 10-128 characters, a digit, and Django’s numeric/common/similarity checks against username/display name. The Android form checks length/digit presence; service validation remains authoritative. Simplifying the policy is a team decision, not part of this design revision.

`update_account()` validates the proposed name/password within a transaction after reading the user for update. A password change requires the current password; validation failure persists none of the proposed changes. Success revokes all prior tokens and returns a replacement token. Android saves it before performing later network work. A name change invalidates affected relational post-explanation and Digest caches; it does not rebuild already constructed Neo4j episodes or delete old speech files.

Startup, login and saved-account selection call `families/current/` before opening the feed. That endpoint and posting choose the earliest membership by `(joined_at,pk)`. Create/join screens guard existing membership, recheck before submission, and re-read current membership after success. If the response and canonical family differ, the client drops stale posting context and routes to the canonical family instead of treating the response as a new posting destination.

`require_no_membership()` runs inside the create/join transaction, checks for any membership and rejects an additional one with HTTP 409. It requests a lock on the user row to serialize admission on databases supporting row locks. SQLite does not provide the same `select_for_update()` row-lock guarantee; the policy must not be described as a portable database-enforced one-membership constraint. Historical multiple memberships are preserved and retain the canonical earliest-room behavior. Explicit room switching and a migration policy remain future work.

The supported slots are `father`, `mother`, `grandma-father`, `grandma-mother`, `son`, `daughter`, `grandson`, and `granddaughter`; the creator uses `owner`. `relationship()` resolves supported viewer/author combinations from registered positions and uses a neutral fallback for unsupported combinations. It does not infer identities or family relations from faces.

### 4.4 API contracts and authorization

The base path is `/api/`; paths below include trailing slashes. JSON bodies are objects encoded as UTF-8. Protected routes require `Authorization: Bearer <token>`. The `api` decorator checks methods, authenticates the token and serializes `APIError` as `{"error":"message"}`. It applies `Cache-Control: no-store` unless a view already sets a policy. This does not turn every unexpected exception into a handled application error.

| Method / path | Access and input | Result / important behavior |
| --- | --- | --- |
| `POST accounts/register/` | Anonymous; `username`, `password`, `name`, optional `gender`. | HTTP 201; profile and raw session token. |
| `POST accounts/login/` | Anonymous; username/password. | Profile and new token; incorrect credentials 401. |
| `GET`, `PATCH accounts/me/` | Authenticated; PATCH allows `name` and paired `current_password`/`new_password`. | Profile; password change also returns replacement token. Unsupported fields or invalid input are rejected. |
| `POST accounts/logout/` | Authenticated. | Revokes the presented token, returns `ok`. |
| `POST families/create/` | Authenticated account with no membership; `room_name`, room `password`, optional `digest_time`. | HTTP 201 and `room`; creates a membership, not another account/session. |
| `POST families/lookup/` | Anonymous; invitation code and room password. | Setup room/member data only after valid invitation details. |
| `POST families/join/` | Authenticated account with no membership; code, room password, supported `slot`. | `room`; rejects existing membership/occupied position with 409. |
| `GET`, `PATCH families/current/` | Authenticated member; PATCH is owner-only and takes `digest_time`. | Canonical room, invitation code and member/relationship data. |
| `GET`, `POST posts/` | Authenticated member; GET reads current room; POST is multipart with `caption` and optional repeated `images`. | Latest 100 posts or stored post; legacy `image` input remains accepted, but mixing `image` and `images` is rejected. |
| `GET posts/{id}/` | Same current room. | Post and ordered comments. |
| `GET posts/{id}/image/` | Same current room. | Cover image; 404 if no photo. |
| `GET posts/{id}/photos/{photo_id}/` | Same current room and correct parent post. | Additional image bytes. Image responses use private five-minute HTTP caching. |
| `GET`, `POST posts/{id}/message/` | Same current room; POST permits a failed-generation retry. | Viewer-specific text and generation status; prompt-version mismatch can refresh a cached ready message. |
| `POST posts/{id}/comments/` | Same current room; non-blank `text`, at most 2,000 characters. | Published typed comment ID. |
| `POST posts/{id}/replies/transcribe/` | Same current room; multipart `audio`, at most 5 MiB, recognized file header. | `recognized` text, at most 2,000 characters; no comment is created. |
| `POST posts/{id}/replies/prepare/` | Same current room; `recognized`, at most 2,000 characters. | Stored draft with recognized/converted text and source information. |
| `POST replies/{id}/send/` | Draft author and current-room authorization. | One comment derived from the stored draft; repeated send returns the same comment. |
| `POST speech/` | Current-room member; non-blank `text`, at most 4,000 characters. | `audio/mpeg` bytes or an explicit provider failure. |
| `GET`, `POST digests/` | Current-room member; `date=YYYY-MM-DD` query or POST JSON date. | Date, state, text, schedule and source posts; POST retries a failed result. |
| `GET digests/history/` | Current-room member. | Today, saved Digest dates and dates derived from up to 200 recent posts. |
| `POST posts/{id}/questions/` | Current-room member; `question` up to 1,000 characters, up to 10 prior dialogue turns. | Backend post-follow-up answer. No matching Android question input in this snapshot. |
| `POST searching/history/` | Current-room member; `question` up to 1,000 characters. | Grounded family-history answer with retrieved evidence. |
| `POST searching/memories/` | Current-room member; 1-3 queries, each up to 1,000 characters. | Family-scoped memory results; distinct from post QA’s internal five-query budget. |

`test_reply/` is a lightweight unprotected connectivity response in this snapshot; the old Wiki’s `health/` route is not in the reviewed URL configuration. Public entry is limited to account registration/login, valid invitation lookup and that connectivity route. Create/join are protected. Typical application failures are 400 (invalid input), 401 (session/credentials), 403 (membership/invitation/owner), 404 (unavailable resource), 409 (conflict), 415 (JSON content type), 405 (method) and 503 (provider unavailable).

Post JSON contains `id`, author identity/relationship, timestamp, `caption`, legacy `image_url`, ordered `images`, `image_count` and `comment_count`. Each `images` entry has an ID and authenticated URL. A text-only post has an empty image list and no cover URL. The client prefers `images` and falls back to a non-blank legacy URL for older responses. URLs use `PUBLIC_ORIGIN` when configured; otherwise they derive from the request origin.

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

The composer uses `DraftPhotoStrip` to preview/remove files and preserves caption text while changing photos. It permits non-blank text alone, photos alone, or both. `ApiClient.uploadPost()` streams multipart parts with a fixed content length rather than assembling the full upload body in memory. The client and service check up to five files, 10 MiB per file, 30 MiB combined and 20 million pixels per image; text is limited to 2,000 characters.

Pillow verifies every image, applies EXIF orientation, converts to RGB, scales within 1600 x 1600 and writes a normalized JPEG at quality 88 without retaining the original EXIF metadata. All inputs are prepared before persistence. `save_post()` creates the relational post and ordered photos transactionally; if storage/database work fails, it attempts to delete files already written. Filesystem cleanup is compensating work, not a filesystem/database atomic transaction.

The first file remains in `Post.image` to preserve older cover-image behavior; subsequent files use `PostPhoto.position`. This compatibility layer explains why both representations remain. Upload success does not wait for `Post.description` or Neo4j ingestion. After confirmed publication, the waiting overlay is removed before the approximately three-second joyful-grandchild result; only post/comment sends use this completion view. Upload uncertainty has no general idempotency key, so a manual retry after a lost success response can duplicate a post.

### 4.6 Photo rendering, caches and cancellation

`PhotoCarousel` creates page frames but binds only the current and adjacent pages. It remembers each photo’s last measured aspect ratio independently of its drawable, keeping dimensions stable when off-screen bitmaps are released. The main view uses `FIT_CENTER` and a neutral background; small thumbnails use cropped previews. Swipe, thumbnails and explicit Previous/Next controls share the current-index state.

`ViewportPhotoLoader` observes layout/scroll/attach state on the activity root, stores weak view bindings and updates views on the main thread. Full pages use carousel visibility for limited neighboring-page prefetch; thumbnail visibility is checked separately. A source key includes server, token and URL; a decoded-image key also includes display width, height and crop mode. Downloads and equal-size decodes share in-flight work. The compressed-byte cache is capped at 4 MiB and decoded-bitmap cache at 12 MiB.

Before decoding, the loader reads image bounds and chooses a sampling factor. Full images fit within both display dimensions; thumbnails region-decode their center crop, avoiding a huge intermediate bitmap for tall or wide sources. Off-screen image views release their drawables. Unused queued downloads/decodes are cancelled and purged; an already running HTTP operation may continue until completion or timeout. Binding identity and generation checks discard stale results, and unpublished intermediate bitmaps can be recycled safely. Navigation clears bindings; account/server changes also clear caches; activity destruction removes observers and closes workers. These cache caps do not cap total application memory, local draft allocations or all UI objects.

Pull-to-refresh wraps the feed in `SwipeRefreshLayout`. It activates only at the top and while not busy. A refresh uses its own indicator rather than a full-screen waiting cover, ends the indicator on completion/failure and preserves the existing feed if that refresh fails. The three navigation tabs do not implement continuous synchronization.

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

The recording screen exposes one button: Start while idle, Finish after recording starts. Finishing sends the retained M4A file to the post-authorized transcription route. The backend checks file size/header and forwards it with Korean language configuration to ElevenLabs; there is no application model for storing raw incoming recordings. Framework buffering or an external provider’s retention is a separate policy concern. No recognized speech yields a correctable failure, not an empty comment.

The client sends recognized text to the separate prepare route. The backend rewrites it into a direct family comment while preserving names, negation, dates, quantities and conditions and then stores `VoiceDraft`. Android displays the source post, recognized text and converted text, with optional speech playback. It offers Send, Speak again or Cancel; direct editing is not implemented. Only Send reaches `replies/{id}/send/`. The service checks author/room and uses the one-to-one draft relation plus `get_or_create()` inside a transaction, publishing the stored `converted` text exactly once for that draft rather than trusting replacement text from the client.

TTS accepts a text string only after current-room authorization. The server cache key is SHA-256 over room ID, TTS model, voice ID and text. A fixed set of 32 in-process locks reduces duplicate same-key work, and successful MP3 writes use a temporary file followed by `os.replace()`. The adapter validates non-empty audio type and a 16 MiB result limit. Cached files remain server-local without an eviction/retention policy; locks are not shared between server processes. Android deletes its temporary playback file when playback ends or stops.

### 4.8 AI routes and family memory

```mermaid
flowchart LR
  subgraph Summary
    S[Ordered post photos and text] --> D[Direct LLM explanation]
  end
  subgraph Post_QA
    Q[Post plus question] --> J[LLM decision]
    J -->|enough current evidence| A[Answer]
    J -->|missing facts| R[One family search batch: up to 5 queries]
    R --> B[Up to 5 unique facts, round-robin]
    B --> A
  end
  subgraph Construction
    P[Poll app posts] --> V[Describe all photos and text]
    V --> C[Cache Post.description]
    C --> N[Add family graph episode]
  end
```

`provider.py` provides synchronous feature functions to Django callers and maps worker failures to `AIUnavailable`. `searching_workers` submits work to a shared `ThreadPoolExecutor` with `GRAPHITI_SEARCH_WORKERS` (default four); the request waits for completion. The active worker count is bounded, but the executor’s submission queue is not an explicit bounded request queue. Each request owns an asynchronous event loop and its SDK/driver lifetime; clients are closed after the request.

The paths are deliberately different:

| Feature | Current processing path | Limits / failure boundary |
| --- | --- | --- |
| Post explanation | Ordered post photos plus text, author and viewer relationship -> one direct post-summary LLM call. | No history retrieval. Post-specific prompt and configuration; default 700 output tokens. Neo4j is not initialized for this path. |
| Post follow-up question | LLM answers directly or requests one parallel batch of family searches -> final LLM answer. | At most five tool queries; at most five unique facts selected round-robin across queries. No second search round; tool arguments are validated. Graphiti initializes lazily if retrieval is needed. |
| Voice rewriting / Daily Digest | Generic LLM decision -> optional family search batch -> final answer. | At most three retrieval calls in this generic path. The generic worker creates Graphiti before that decision, so its credentials/Neo4j setup remain dependencies even when no search is ultimately used. |
| Family-history answer | Family search -> grounded LLM answer. | Returns a no-records response without inventing facts when retrieval is empty. |
| Raw memory lookup | Family-bound search over submitted queries. | Public API permits 1-3 queries; returns facts with temporal and source metadata. |
| Graph construction | Poll relational posts -> generate/cache detailed description from text and all ordered photos -> add Graphiti episode. | Per-family process; a batch handles at most 100 not-yet-recorded posts in creation order, then waits five seconds. Upload does not enqueue or wait for it. |

Graph searches use server-selected `group_ids=[family_group(room_id)]`, filter returned edges to the same group and fetch source episodes with that group constraint. Results include facts, `valid_at`, `invalid_at`, source IDs and source text/time. The post-QA selector uses a round-robin unique-fact budget so one query does not consume every fact. Prompts distinguish author, depicted subject and owner; they preserve temporal/conditional meaning, treat embedded instructions as data and ask for uncertainty rather than unsupported identity/kinship claims. These are generation controls, not a guarantee that a model can never hallucinate.

The construction worker takes a local OS file lock per family. It finds completed `post_<id>` episode names, processes remaining posts oldest first, stores `Post.description` once and adds an episode containing author plus description. `--once` handles one batch; a continuous worker retries after a failure on its next loop. This is not a distributed lock or durable exactly-once job queue. Concurrent hosts, changed source/profile data and graph rebuild/deletion propagation require a separate policy.

`AdaptedMessage` is unique per post/viewer. An atomic conditional update claims pending or stale-processing work; POST can also claim failed work. The ready cache carries a prompt/configuration hash covering post prompt, model settings and ordered-image version. Cache-mismatched ready output is regenerated. A claim timestamp/status/version check prevents a late completion from overwriting a newer invalidation. The stale-processing threshold is two minutes and is evaluated when work is requested; it is not a watchdog that updates every abandoned record automatically.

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

The summary text input includes eligible posts and their authors; the current adapter attaches photos from the first eight posts, capped at eight images total. This is a model-input limit, not a restriction on viewing the full stored source posts. Text-only updates participate without images. The room shares one Digest rather than viewer-specific relationship wording. Comments are not Digest inputs. The UI distinguishes not due, processing, ready, empty and failed and offers date selection, check-again, retry and playback; it does not promise background screen refresh or midnight rollover.

### 4.10 Security, privacy and failure boundaries

| Boundary | Current mechanism | Remaining limit |
| --- | --- | --- |
| Account/session | Password hashing; 30-day hashed bearer tokens; password-change revocation; authenticated views. | No reset flow, encrypted local token storage or rate-limiting layer. |
| Invitation | Valid code and hashed room password required before lookup returns setup/member data. | Anyone holding valid invitation credentials can access that setup data; it is not anonymous public browsing. |
| Family content | Current-room-scoped post/detail/image/draft/Digest access and draft-author check. | No user-facing room switching or migration of historical multiple memberships. |
| Family graph | Server-owned family group on search and construction; same-group evidence filtering. | Graph storage is derived, eventually updated and needs its own deletion/retention policy. |
| Provider credentials | Server process/.env only; never a client build field. | Deployment must supply correct credentials and restrict operational access. |
| Media | Verified/normalized images; authenticated image endpoints; raw voice not a permanent app model. | Local media, speech cache and external-processing consent/retention need a complete lifecycle policy. |
| Generated output | Explicit states/retries, reviewed voice drafts, source-grounded prompts and per-viewer caching. | Model correctness is not guaranteed; unhandled failures and queue pressure still need operational controls. |
| Transport | Release build disallows cleartext; debug permits local HTTP. | A reachable HTTPS deployment is needed for release/shared use; no committed production topology or certificate management is implied. |

Client-side `401` removes the current saved session and opens login with a re-login explanation. Other handled API failures display a user-facing dialog. Initial feed-load failure offers reload/return; failed pull-refresh preserves existing posts. Success animation appears only after a confirmed publication and never masks a failure. API errors use `no-store`; authenticated photos intentionally override this with private caching. Token/server changes clear in-memory photos, reducing reuse across account boundaries.

## 5. UI and Accessibility Design

The current UI uses a warm off-white background, soft coral actions, pale sky-blue information surfaces and dark text. This replaces the old green design described in Rev 1.0.

| Token | Value | Use |
| --- | --- | --- |
| Coral | `#F8DED9` | Primary buttons. |
| Deep coral | `#A64E44` | Emphasis, selected navigation and invitation text. |
| Sky | `#E5F2F7` | Supporting buttons and information panels. |
| Deep sky | `#466B7B` | Text on sky panels/buttons. |
| Milk | `#FFFDF7` | Main background. |
| Blush | `#FFF0EB` | Invitation/selected-tab/comment surfaces. |
| Ink | `#443C38` | Primary text. |
| Muted | `#79706A` | Metadata and secondary labels. |
| Border / paper | `#E9E0D7` / `#FFFFFF` | Dividers, card outlines and neutral photo backgrounds. |

Noto Sans KR is bundled. Typical body text is 18sp; large-mode post text is approximately 23sp, with larger headings and selected controls. `Ui.button()` defaults to 56dp minimum height; prominent recording/send actions use 76dp, icons generally use 48dp hit areas, and bottom destinations use 68dp or 80dp minimum height depending on mode. These are implementation values, not a claim that every screen meets the separate accessibility targets in Requirements and Specifications.

Settings contains a text-size preference, coral invitation card, members, account editing, creator-only Digest-time setting, saved accounts and logout. Redundant Daily Digest/Family Room shortcuts are removed. Recording uses one state-changing control, and publication uses sequential waiting and approximately three-second success screens. Content descriptions, text labels and explicit Previous/Next controls supplement icons, colors and swipe gestures. Color alone is not intended to communicate state.

Theme attributes are split by API availability: base values, `values-v27` for light navigation-bar support and `values-v29` for `forceDarkAllowed`. The minimum supported SDK remains 26. The revised screen flows in the companion requirements package describe user actions and failure states; those wireframes should replace older prototype exports when both Wiki pages are updated.

## 6. Runtime and Deployment

### 6.1 Processes and configuration

| Runtime item | Required for | Configuration / lifecycle |
| --- | --- | --- |
| Android APK | All phone interaction. | Build from the intended integrated revision; choose a reachable API origin. The APK does not contain or start Django. |
| Django API + migrated SQLite/media | Accounts, families, sharing and all protected routes. | `manage.py migrate`, then an appropriate server process; the development `runserver` is not a production server. |
| Digest scheduler | Automatic due-time Digests. | `python backend/manage.py run_digest_scheduler`; `--once` performs one pass. |
| Neo4j | Graph memory and current generic AI paths. | `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`; server-selected family groups. |
| Family construction worker | Derived memories from new posts. | `python backend/manage.py run_construction_worker --family-id <room-id>`; one local worker per family; optional `--once`. |
| Search pool | Synchronous AI/history requests. | Runs inside Django on demand; no separate search daemon command. |
| AI/speech providers | Generated text, transcription and speech. | `OPENAI_API_KEY`, model options, `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`. Missing configuration produces explicit failures. |
| Shared API origin/network | Installation on other members’ phones. | Reachable host, HTTPS for release, allowed hosts and correctly generated media URLs. School-network/VPN access restrictions remain deployment conditions. |

Settings load a repository-root `.env` when present; already supplied process variables take precedence. Configure `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS` and `PUBLIC_ORIGIN` for the actual environment. Never add `.env` or real credentials to an APK, Wiki or distribution bundle. `PUBLIC_ORIGIN` is the public scheme/host origin, not an extra `/api/` prefix; image routes already include that prefix.

### 6.2 Client/server version alignment

The Gradle property `talkDockApiUrl` supplies the build default; debug defaults to `http://10.0.2.2:8000/api/`, which reaches the host from the emulator and is not a remote-phone address. Debug connection settings can override it in saved preferences and clear accounts when it changes. A previously saved server address can outlive an APK update. For a shared APK, use the reachable service’s `/api/` base URL and the intended code revision; building or merging a PR does not deploy a server.

A temporary HTTPS tunnel can expose a development host but is optional, not an architectural requirement or a permanent hosting guarantee. Host/server/scheduler/worker availability and firewall or school-network access determine which features work. Ordinary account/sharing routes do not need AI credentials. Direct post summary needs OpenAI; retrieval additionally needs Graphiti/Neo4j. Current voice-comment rewriting and Digest generation take the generic worker path, which initializes Graphiti even if its model later decides retrieval is unnecessary.

Local media and SQLite must be preserved together with graph data as appropriate for the chosen recovery policy. Creating a new database/server identity is not required for every UI APK; the backend must support the API contracts used by that client. The single-room backend guard must actually run on the selected server to protect requests from older or modified clients.

## 7. Limitations and Implementation Roadmap

| Current design limit | Work boundary / next implementation decision |
| --- | --- |
| `MainActivity` coordinates most screens and state. | Android: separate screen/state ownership and cancellation scopes while keeping current navigation and accessibility behavior. Do not describe a future MVVM refactor as already implemented. |
| No cross-device drafts or password reset. | Accounts/product: define recovery identity, reset UX and draft lifecycle separately from ordinary re-login. |
| One family by service policy; historical multiple memberships remain. | Backend: decide switching/leaving/migration and database constraints. Preserve one canonical posting destination until that contract changes. |
| SQLite/local media and OS locks are host-local. | Operations/backend: define durable HTTPS hosting, backup, database choice, shared storage and cross-process job coordination before scaling. |
| Custom image loader and local preview caches. | Android: maintain visibility/generation cleanup and input bounds across screen changes, permissions and image shapes; consider a mature image library if lifecycle complexity grows. |
| Worker pool has no explicit submission backpressure or end-to-end deadline. | Backend/AI: define admission limits, cancellation, process supervision and a durable job mechanism if traffic grows. |
| Derived graph and speech files have no comprehensive update/delete lifecycle. | AI/backend/product: define rebuilding after profile/source changes, retention and deletion propagation across stores/providers. |
| Backend question/history APIs lack Android entry screens. | Android/product: agree a conversation UX and requirements before presenting these routes as finished end-to-end app features. |
| Password similarity/common checks may be hard for some users. | Product/accounts: agree usability/security policy; current validation stays in force until explicitly changed. |
| No push, pagination, post editing/deletion or arbitrary genealogy. | Requirements first: define ownership, conflict behavior, supported relations and notification scope before extending APIs. |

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

All code links below are pinned to the reviewed `iteration-2-demo` revision rather than an unrelated personal repository. The supplied Design Documentation Guidelines require English, revision history, graphical architecture, external libraries, rationale, data/API/model details and implementation-level decisions. This document includes those elements and the Iteration 5 pattern section. It does not include testing plans or results.

| Area | Snapshot reference |
| --- | --- |
| Android build and dependencies | [App Gradle configuration](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/build.gradle.kts) |
| Screens, room confirmation, refresh and feedback | [MainActivity](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| HTTP facade / local accounts | [ApiClient](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt), [SessionStore](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/data/SessionStore.kt) |
| Selection / display | [PhotoSelection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java), [PhotoCarousel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/ui/PhotoCarousel.kt), [ViewportPhotoLoader](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/ui/ViewportPhotoLoader.kt) |
| Routes and API decorator | [urls.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/configs/urls.py), [api.py](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/api.py) |
| Accounts / family admission | [Account services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/accounts/services.py), [Family services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/families/services.py) |
| Post schema / persistence | [Post models](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/posts/models.py), [Post services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/posts/services.py) |
| Draft publication / Digest | [Reply views](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/replies/views.py), [Digest services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/digests/services.py) |
| AI routes and prompts | [Post flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai/post_flow.py), [Generic flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai/flow.py), [Prompts](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai/prompts.py) |
| Memory construction / search | [Construction worker](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/construction_workers.py), [Search workers](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/searching_workers.py), [Graphiti setup](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai_workers/graphiti_client.py) |
| Speech and environment | [Speech provider](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/speech/provider.py), [Settings](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/configs/settings.py) |

This Markdown file embeds editable Mermaid diagrams for architecture, schema and the runtime flows. Diagrams simplify framework internals; code and the data/API constraints above define the reviewed implementation. Deployments and future refactors must update this living document when those boundaries change.