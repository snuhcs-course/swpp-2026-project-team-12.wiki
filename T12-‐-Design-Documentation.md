# T12 - Talk Dock (토닥) Design Documentation

## Table of contents

## 1. Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| Rev 1.0 | 2026-10-06 | Initial version |

## 2. Purpose and Design Scope

Talk Dock is a Korean Android application that lets family members share photo updates asynchronously while allowing older adults to consume and answer those updates through speech. The Iteration 1 prototype supports:

- creation of and invitation-based joining to a private family room;
- registration in a limited three-generation family structure;
- photo posts with optional captions and a shared family feed;
- viewer-relative AI explanations of posts;
- server-generated Korean speech for explanations and Digests;
- speech recognition followed by an AI-prepared, review-before-send family comment; and
- a scheduled Daily Digest of family posts.

Video posts, Weekly/Monthly Digests, push notifications, account recovery, general-purpose kinship inference, and permanent cloud deployment are outside the current implementation. User-visible behavior and acceptance criteria are documented separately in [Requirements and Specifications](Requirements-and-Specifications). Test plans and results are intentionally excluded from this document.

## 3. System Design

### 3.1 High-level architecture

Talk Dock follows a client–server architecture. The Android client owns interaction, local session selection, recording, playback, and presentation. The Django backend is the source of truth for family rooms, memberships, posts, comments, generated messages, voice drafts, and Digests. External AI and speech providers are called only by the backend.

```mermaid
flowchart TB
    A["Android client\nKotlin + Android Views"]
    T["Cloudflare Quick Tunnel\nshared-demo HTTPS endpoint"]
    B["Django REST-style backend\nPython 3.11 + Django 5.2"]
    S["Digest scheduler\nDjango management command"]
    DB[("SQLite database")]
    M[("Local media storage\nphotos and speech cache")]
    O["OpenAI Responses API\ngpt-4.1-mini"]
    E["ElevenLabs API\nSTT and TTS"]

    A -->|"JSON, multipart, audio; Bearer token"| T
    T -->|"HTTPS forwarding"| B
    S -->|"30-second due-room check"| B
    B --> DB
    B --> M
    B -->|"post explanation, reply conversion, Digest"| O
    B -->|"speech recognition and synthesis"| E
```

For local emulator development, the client connects directly to `http://10.0.2.2:8000/api/`. For short-lived multi-device demonstrations, the backend is exposed through a Cloudflare Quick Tunnel. The tunnel is not a permanent deployment: the host computer, Django process, scheduler, and tunnel must remain running.

### 3.2 Major components

| Component | Responsibility | Main implementation |
| --- | --- | --- |
| Android screen controller | Owns navigation, transient screen state, user actions, and orchestration of API/device operations. | [`MainActivity.kt`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| Android UI factory | Creates reusable text, input, button, photo, icon, spacing, and color components programmatically. | [`Ui.kt`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/client/app/src/main/java/kr/talkdock/app/ui/Ui.kt) |
| API client | Sends authenticated JSON and multipart requests, downloads protected images, and receives MP3 speech. | [`ApiClient.kt`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/client/app/src/main/java/kr/talkdock/app/data/ApiClient.kt) |
| Local session store | Stores the selected server, current session, and sessions available on the device. | [`SessionStore.kt`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/client/app/src/main/java/kr/talkdock/app/data/SessionStore.kt) |
| Family-tree presentation logic | Defines the eight supported slots and client-side labels used during registration. | [`FamilyLogic.kt`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/client/app/src/main/java/kr/talkdock/app/data/FamilyLogic.kt) |
| Device voice adapter | Records temporary AAC/M4A audio and plays temporary server-generated MP3 files. | [`Voice.kt`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/client/app/src/main/java/kr/talkdock/app/device/Voice.kt) |
| Django API | Authenticates requests and coordinates family, post, reply, speech, and Digest services. | [`backend/configs/urls.py`](https://github.com/DaehyeopKim/SWPP_team12/blob/7c59855db7a3e420bebceaed062c569d43df5dad/backend/configs/urls.py) |
| AI integration | Produces grounded post explanations, converts recognized speech into a direct comment, and summarizes posts. | `backend/integrations/ai/provider.py` |
| Speech integration | Sends recordings to STT and text to TTS; returns recognized Korean text or MP3 audio. | `backend/integrations/speech/provider.py` |
| Digest service and scheduler | Selects each room’s time interval, generates or retries a Digest, and persists its state. | `backend/apps/digests/services.py`, `run_digest_scheduler.py` |

### 3.3 Technology and external dependencies

| Area | Technology | Design role |
| --- | --- | --- |
| Android | Kotlin, Android Views, JDK 21, Android SDK 36 | Native mobile interaction, camera/gallery intents, recording, and playback. |
| HTTP | `HttpURLConnection` | Lightweight JSON, multipart upload, protected image download, and binary MP3 requests without an additional networking framework. |
| Backend | Python 3.11+, Django 5.2 | Request routing, authorization, persistence, AI orchestration, and scheduled Digest generation. |
| Image processing | Pillow 11–12 | Rotation correction, EXIF removal, resizing, and JPEG normalization on the server. |
| Database | SQLite | Prototype persistence with minimal setup. |
| LLM | OpenAI `gpt-4.1-mini` | Post explanation, voice-comment conversion, and Daily Digest generation. |
| STT | ElevenLabs `scribe_v2` | Korean speech transcription. |
| TTS | ElevenLabs `eleven_multilingual_v2` | Korean MP3 speech generation. |
| Shared demo access | Cloudflare Quick Tunnel | Temporary HTTPS access to a locally hosted backend. |

API credentials and the ElevenLabs `voice_id` are stored only in the backend `.env`; they are not included in the APK.

### 3.4 Architectural decisions and rationale

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Client–server processing instead of on-device AI | All family members need a shared source of truth, and provider credentials must remain outside the APK. Central processing also keeps model prompts and generated results consistent. | The prototype depends on backend and internet availability. Uploaded content is processed by external providers. |
| REST-style HTTP instead of WebSocket | Iteration 1 operations are discrete request–response tasks: create, join, upload, generate, transcribe, confirm, and fetch. REST is simpler to implement and inspect for this scope. | The feed and Digest do not update in real time; users must revisit or refresh a screen. |
| Django and SQLite for the prototype | Django provides routing, models, file handling, and management commands quickly. SQLite requires no separate database service. | SQLite and local media storage are unsuitable for horizontal scaling or durable production deployment. |
| External AI calls only from the backend | Secrets remain server-side, access control is checked before processing, and generated results can be persisted or cached centrally. | The backend becomes responsible for provider failures, latency, cost, and data-handling policy. |
| Explicit review before publishing voice replies | STT and LLM transformation may be imperfect. Separating transcription, draft preparation, and sending prevents an unreviewed recording from becoming a public family comment. | The flow requires more steps than immediate voice messaging. |
| Stored generation states and explicit retries | `pending`, `processing`, `ready`, `failed`, and `empty` distinguish user-visible states and prevent every GET request from repeatedly calling paid providers. | State recovery logic is more complex, and persisted output can become stale if source behavior changes. |
| Management-command scheduler instead of Celery/Redis | A single periodic process is sufficient for an Iteration 1 prototype and avoids extra infrastructure. | Scheduled generation stops when that process stops and is not distributed or fault tolerant. |
| Single Activity with programmatic Views | This allowed rapid end-to-end prototyping and centralized consistent senior-oriented controls. | `MainActivity` has broad responsibility and will become difficult to maintain as the app grows; later iterations should consider screen-level classes and a clearer presentation/data separation. |

## 4. Design Details

### 4.1 Android client structure

`MainActivity` is the navigation and orchestration hub. A screen transition rebuilds the current View hierarchy using `Ui`, updates the logical screen name, stops ongoing speech or recording, and assigns a back action. The three persistent top-level destinations are Family Feed, Daily Digest, and My Family.

All ordinary remote operations are executed on a single background executor so network work does not block the UI thread. Two additional threads load images. A 12 MiB `LruCache` stores decoded bitmaps by session token and image URL. A full-screen progress layer blocks duplicate user actions while a remote operation is active. The client uses a 10-second connection timeout and an 80-second read timeout because AI and speech operations may take longer than normal API calls.

The following state is retained across activity recreation when possible: current screen, selected post, selected/pending photo path, and caption. Long-term device state is stored by `SessionStore` in private `SharedPreferences`:

- selected API base URL;
- current session JSON;
- sessions for family members registered on that device; and
- the per-session large-text preference.

Changing the test server clears locally stored sessions because bearer tokens belong to one backend. In the prototype, the session JSON—including the token—is stored in ordinary private `SharedPreferences`; encrypted credential storage should be considered before production use.

### 4.2 Family room and relationship model

The room creator is the structural reference used during joining. The prototype supports eight fixed slots:

| Generation | Slot keys | Display concepts |
| --- | --- | --- |
| Two generations above | `grandma-father`, `grandma-mother` | paternal grandmother, maternal grandmother |
| One generation above | `father`, `mother` | father, mother |
| One generation below | `son`, `daughter` | son, daughter |
| Two generations below | `grandson`, `granddaughter` | grandson, granddaughter |

The creator is stored as `owner`, outside these joinable slots. The client uses the slots to present available positions; the server enforces occupancy and calculates relationship labels from the current viewer’s perspective. Unsupported or ambiguous combinations fall back to a neutral label such as “family.” This is a bounded relationship model, not a general genealogy engine.

### 4.3 Data model

The diagram shows the entities and relationships required by the implemented flows. It focuses on design-relevant fields rather than every Django field.

```mermaid
erDiagram
    USER ||--o{ ACCESS_TOKEN : owns
    USER ||--o{ MEMBERSHIP : joins
    FAMILY_ROOM ||--o{ MEMBERSHIP : contains
    USER ||--o{ POST : authors
    FAMILY_ROOM ||--o{ POST : contains
    POST ||--o{ ADAPTED_MESSAGE : generates
    USER ||--o{ ADAPTED_MESSAGE : views
    POST ||--o{ VOICE_DRAFT : receives
    USER ||--o{ VOICE_DRAFT : prepares
    POST ||--o{ COMMENT : has
    USER ||--o{ COMMENT : authors
    VOICE_DRAFT o|--o| COMMENT : publishes_as
    FAMILY_ROOM ||--o{ DIGEST : owns
    DIGEST }o--o{ POST : summarizes

    USER {
        int id PK
        string name
        string gender
    }
    ACCESS_TOKEN {
        int id PK
        string token_hash
        datetime expires_at
    }
    FAMILY_ROOM {
        int id PK
        string name
        string invite_code
        string password_hash
        time digest_time
        int creator_id FK
    }
    MEMBERSHIP {
        int id PK
        int room_id FK
        int user_id FK
        string slot
    }
    POST {
        int id PK
        int room_id FK
        int author_id FK
        string image
        string caption
        datetime created_at
    }
    ADAPTED_MESSAGE {
        int id PK
        int post_id FK
        int viewer_id FK
        string status
        text generated_text
    }
    VOICE_DRAFT {
        int id PK
        int post_id FK
        int author_id FK
        text recognized
        text converted
        datetime created_at
    }
    COMMENT {
        int id PK
        int post_id FK
        int author_id FK
        text text
        string input_type
        datetime created_at
    }
    DIGEST {
        int id PK
        int room_id FK
        date digest_date
        datetime interval_start
        datetime interval_end
        string status
        text generated_text
    }
```

Important constraints include one membership per user and room, one registered member per room slot, one Digest per room and date, and family-room authorization on every protected resource. A voice draft may be published as at most one comment, making repeated send requests idempotent.

### 4.4 REST API

The API base path is `/api/`. JSON is UTF-8, uploads use `multipart/form-data`, and protected requests include `Authorization: Bearer <token>`. Error responses use `{"error": "user-facing message"}`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `health/` | Check backend availability. |
| `POST` | `families/create/` | Create a room and its creator session. |
| `POST` | `families/lookup/` | Validate invitation code/password and return the joinable family structure. |
| `POST` | `families/join/` | Register a named member in an available slot and create a session. |
| `GET`, `PATCH` | `families/current/` | Read room membership; let the creator update `digest_time`. |
| `GET`, `POST` | `posts/` | Read the newest posts or publish a photo with an optional caption. |
| `GET` | `posts/{id}/` | Read one post and its family-visible comments. |
| `GET` | `posts/{id}/image/` | Return an authenticated image to a member of the same room. |
| `GET`, `POST` | `posts/{id}/message/` | Read a viewer-specific explanation or explicitly retry failed generation. |
| `POST` | `posts/{id}/comments/` | Publish a typed family comment. |
| `POST` | `posts/{id}/replies/transcribe/` | Convert uploaded audio into recognized text without publishing. |
| `POST` | `posts/{id}/replies/prepare/` | Convert recognized speech into an unposted comment draft. |
| `POST` | `replies/{id}/send/` | Publish the server-stored converted draft exactly once. |
| `POST` | `speech/` | Return authenticated `audio/mpeg` for submitted text. |
| `GET`, `POST` | `digests/` | Read a date’s Digest or explicitly retry failed generation. |
| `GET` | `digests/history/` | Return dates that can be selected in the Digest UI. |

Unauthenticated endpoints are limited to health, room creation, room lookup, room joining, and a development-only sample-family endpoint. Server-side authorization prevents users from accessing another room’s posts, images, comments, drafts, or Digests.

### 4.5 Photo-post and spoken-update flow

The Android app delegates capture to the device camera app or accepts a gallery document. It previews the selected image, corrects preview orientation, and uploads the image and optional caption as multipart data. The server validates the file, removes EXIF metadata, corrects orientation, limits the stored image to 1600 pixels, and saves it as JPEG. Current limits are 10 MiB, 20 million pixels, and 2,000 caption characters.

```mermaid
sequenceDiagram
    participant F as Family member
    participant A as Android app
    participant B as Django backend
    participant L as OpenAI
    participant E as ElevenLabs

    F->>A: Capture/select photo and publish
    A->>B: POST posts/ (multipart)
    B-->>A: Stored post
    F->>A: Open “listen and reply”
    A->>B: GET posts/{id}/message/
    B->>L: Photo + caption + viewer relationship
    L-->>B: Grounded explanation
    B-->>A: ready text
    A->>B: POST speech/ with text
    B->>E: TTS request
    E-->>B: MP3
    B-->>A: audio/mpeg
    A-->>F: Play explanation
```

Generated explanations are stored per post and viewer because the correct relationship wording may differ by listener. Prompts must preserve names, registered relationships, and source facts and must not add unsupported events.

### 4.6 Voice-reply flow

The recorder creates a temporary MPEG-4 file using AAC, mono, 16 kHz, and 64 kbps, with a 60-second maximum duration. The client sends audio only after the user explicitly finishes. The backend does not keep the raw recording permanently, and the client deletes temporary recordings after success, cancellation, replacement, or screen exit.

```mermaid
sequenceDiagram
    participant S as Senior user
    participant A as Android app
    participant B as Django backend
    participant E as ElevenLabs STT
    participant L as OpenAI

    S->>A: Start and finish speaking
    A->>B: POST replies/transcribe/ (M4A)
    B->>E: scribe_v2 transcription
    E-->>B: Recognized Korean text
    B-->>A: recognized
    A->>B: POST replies/prepare/
    B->>L: Recognized text + post context
    L-->>B: Direct family-comment wording
    B-->>A: Draft with recognized + converted
    A-->>S: Review text and optional TTS
    alt User confirms
        A->>B: POST replies/{id}/send/
        B-->>A: Published family comment
    else User retries or cancels
        A-->>S: Return to recording or post
    end
```

The server, rather than the client, supplies the final converted text during `send`. This prevents a modified client request from replacing the reviewed draft. Draft creation alone does not publish anything, and repeating the send request does not create duplicate comments.

### 4.7 Daily Digest design

Each room has a configurable `digest_time`; the default is 21:00 in `Asia/Seoul`. A Django management command checks rooms every 30 seconds. For a normal date, the source interval begins at the previous cutoff (or the preceding stored interval end) and ends immediately before the current cutoff. Posts at or after the cutoff belong to the next Digest.

```mermaid
flowchart TD
    C["Scheduler checks due rooms"] --> D{"Digest already final?"}
    D -->|"ready or past empty"| K["Keep stored result"]
    D -->|"missing, retryable, or expandable today's empty"| P["Select posts in interval"]
    P --> E{"Any posts?"}
    E -->|No| X["Store empty"]
    E -->|Yes| G["Set processing and call LLM"]
    G --> R{"Generation succeeds?"}
    R -->|Yes| Y["Store ready text and related posts"]
    R -->|No| F["Store failed; allow explicit retry"]
```

The five states are:

- `pending`: the scheduled time has not arrived;
- `processing`: generation is underway;
- `ready`: summary text and related posts are available;
- `failed`: generation failed and may be explicitly retried; and
- `empty`: the interval contained no posts, so no LLM call was made.

If today’s `empty` Digest was created and the creator later moves the cutoff to a later time, the service may re-evaluate the expanded interval. Completed non-empty Digests and past empty Digests remain unchanged. The current Digest is shared by the room and names authors; unlike post explanations, it is not separately rewritten for every viewer.

### 4.8 Concurrency, caching, and failure handling

- The client prevents overlapping foreground actions with a `busy` flag and progress overlay.
- Ordinary network work is serialized; image loading uses a separate two-thread executor.
- Bitmap caching is scoped by both token hash and image URL, reducing cross-session image reuse.
- The backend uses persisted generation states to avoid duplicate AI calls. Work stuck for more than two minutes can become retryable.
- Failed generation is retried only through explicit POST endpoints, not on every GET.
- TTS output is cached by family room, voice, model, and text; access remains authenticated.
- Android temporary playback files are deleted when playback stops or completes.
- A `401` response clears the current local session and returns the user to entry. Other API errors are shown in a blocking dialog with a user-facing message.
- Network, AI, STT, TTS, upload, permission, and empty-content states are displayed separately rather than being presented as success.

### 4.9 Security and privacy boundaries

| Boundary | Current design |
| --- | --- |
| Room entry | Invitation code and room password are validated before the family structure is returned. Passwords are stored as hashes. |
| Session authentication | A 30-day bearer token is returned after create/join. Only its SHA-256 hash is stored on the server. |
| Tenant isolation | Protected queries are scoped to the authenticated user’s family room. Images use authenticated endpoints rather than public media URLs. |
| Provider credentials | OpenAI and ElevenLabs credentials exist only in the server environment. |
| Raw voice | Audio is limited to 5 MiB, forwarded for STT, and not permanently stored by the application server. |
| Photo metadata | The server normalizes images and removes EXIF data before storage. |
| Generated content | Users review converted voice replies before publication; provider failure is represented explicitly. |

The prototype does not yet provide account recovery, device transfer, room-password reset, a user-facing deletion policy, encrypted local session storage, rate limiting, or a permanent deployment policy. These must be addressed before production use.

## 5. UI and Accessibility Design

The Android UI uses a white, photo-centered layout and a restrained green palette. The primary colors implemented in `Ui.kt` are:

| Token | Value | Use |
| --- | --- | --- |
| Primary green | `#2F5D4B` | Primary actions and active navigation |
| Main text | `#242824` | Headings and body text |
| Muted text | `#6C746E` | Secondary labels and metadata |
| Light sage | `#F2F5F2` | Secondary buttons and information cards |
| Border | `#E6E9E6` | Dividers and input outlines |

Noto Sans KR is bundled for Korean readability. Standard body text is 18sp, major headings are 28sp, large-mode headings are 30sp, and prominent senior-facing guidance uses approximately 23sp. Standard buttons have a minimum height of 64dp; primary senior actions use 76dp. A user can switch the current device session between default and large-text presentation.

Senior-oriented screens reduce the number of competing actions and use explicit labels such as “Listen,” “Start speaking,” “I am finished,” “Review reply,” and “Send to family.” Recording, transcription, draft preparation, playback, and publication are separate visible stages. The app also provides content descriptions for interactive icons and family images. These are design accommodations, not yet evidence of completed usability or accessibility evaluation.

## 6. Known Design Limitations and Evolution

| Current limitation | Intended design direction |
| --- | --- |
| `MainActivity` owns most navigation and orchestration. | Split screens and state into smaller components; introduce a clearer presentation/domain/data boundary if scope expands. |
| SQLite, local media, and Quick Tunnel depend on one host computer. | Move to durable HTTPS deployment, managed persistence, media object storage, and operational monitoring. |
| Family structure supports only eight slots around the creator. | Define supported kinship requirements before extending the relationship graph and correction flow. |
| The Daily Digest is shared rather than viewer-relative. | Decide whether relationship-aware personalized wording is required and how to cache it safely. |
| Feed/Digest refresh is manual. | Add lifecycle-aware refresh or notifications after the expected interaction model is agreed. |
| Sessions cannot be recovered on another device. | Introduce a personal authentication and recovery model distinct from the shared room password. |
| No post/comment editing, deletion, or retention controls. | Define ownership, deletion propagation, media retention, and external-provider data policy. |
| External model quality can vary. | Add systematic AI evaluation and mitigation rules in the separate Testing Documentation in later iterations. |
| Video and Weekly/Monthly summaries are absent. | Consider only after the photo–speech–Daily Digest core flow is stable. |

## 7. Design Patterns

Detailed design-pattern documentation is scheduled for Iteration 5, when patterns are intentionally introduced or refactored. At that time, this section will identify at least two applied patterns, their code locations, motivating problems, alternatives, benefits, key roles, and short core-logic snippets.