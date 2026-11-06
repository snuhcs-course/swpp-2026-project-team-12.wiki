# Overview

## Talk Dock (토닥)

Talk Dock is a Korean family communication service for relatives living apart. Members share text/photos, listen to explanations, review voice-to-text comments before sending, ask about family memories and catch up through Daily Digests. Android and desktop web use the same accounts and backend.

This overview reflects Iteration 3 on `iteration-3-demo` at [`ed296d4`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/ed296d4f6c86d4b2b6da48273d5e525e98bd641d), reviewed on **2026-11-06**. Repository capabilities do not establish remote deployment or measured acceptance results.

## Documents

| Document | Purpose |
| --- | --- |
| [Project Proposal](Project-Proposal) | Original problem, customers and proposed scope. |
| [Requirements and Specifications](Requirements-and-Specifications) | User stories, acceptance criteria, interface flows and non-functional targets. |
| [Design Documentation](Design-Documentation) | Architecture, data/API contracts, AI/memory paths, clients and runtime constraints. |
| [Testing Documentation](Testing-Documentation) | Test plans/results and their execution conditions. |
| [Meeting Logs](Meeting-Logs) | Team discussions and decisions. |
| [AI Collaboration Report](AI-Collaboration-Report) | How the team used AI during development. |
| [Prompt Log](Prompt-Log) | Recorded development prompts and interactions. |

## Iteration 3 at a glance

| Area | Current behavior |
| --- | --- |
| Accounts and speech | Register/log in, return on another device, edit name/password, and select/preview a reading voice. Password changes revoke old sessions. Android supports saved accounts and local large text. |
| Multiple rooms | Create/join several rooms with one account and select the room for feed, new posts, Digests and memories. Switching clears room-owned drafts/context. |
| Family trees | People exist independently of accounts. Invitation drafts add parents/spouses/children or claim an unregistered person, with pan/zoom/undo and conflict handling. Multiple relatives in the same role and viewer-relative labels are supported. |
| Posts and comments | Share text alone or up to five ordered photos, refresh news, open original photos/comments, and send typed or reviewed voice comments. Successful publication has separate confirmation feedback. |
| Android UI | Photo-letter feed with **소식 / 하루 / 추억** tabs, room/calendar/profile header controls and a movable contextual assistant. Post questions, listening and summary use the selected letter. |
| Post questions | Ask about the current post and continue a short dialogue. Answers use post content and may retrieve missing family context; asking publishes no family comment. |
| Family memories | Ask about earlier family records and view original posts supporting the answer. Sources are validated within the requested room; Android retains the result when returning from source detail. |
| Today's question | One daily question per room/Korean day: choice, short text, mood weather or S/A/B/C tiers. Read before answering, save/edit one answer, discuss in shared comments and revisit history. Voice input becomes an editable draft. |
| Daily Digest | Summarize news in the configured cutoff interval with one paragraph per author and viewer-relative labels. Read/listen and open source posts through **하루** or the calendar. Questions/answers/comments are excluded. |
| Desktop web | Same-origin browser UI for accounts, rooms/trees, posts/comments, speech, assistant questions, memories, daily questions and Digests. Browser recording needs HTTPS or localhost. |
| Runtime | Django/SQLite/local media, derived Graphiti/Neo4j memories, separate construction/Digest processes and persistent search workers. Optional Nginx provides maintenance notices and manual reconnect. |

Iteration 2 already provided accounts, text/multi-photo sharing, reviewed voice comments, feed refresh and Digests. Iteration 3 adds tree-based relationships, multiple rooms, desktop web, assistant questions/memories and daily conversation prompts, and revises Android presentation, image storage, AI retrieval/prompts, speech choices and Digest attribution.

## Using the implementation

1. Register or sign in, then create/join/select a room. Joining validates its invitation and lets you claim a person in the family tree.
2. Share text/photos and browse letters. Open a post for original photos/comments; listen or leave a typed/reviewed voice comment.
3. Use the assistant for post questions, **추억** for earlier records and **오늘의 질문** for daily conversation. AI answers may be mistaken; new posts may take time to enter memory search.
4. Open **하루** or the calendar for available Digests. Dates refer to the room's cutoff interval, defaulting to 21:00 Korea Standard Time.

Android requires Android 8.0+ and a reachable API. A browser visits the same server without installing the APK. Installing an APK does not start backend/scheduler/memory services; WSGI/ASGI startup also initializes search clients. Setup references: [repository README](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/README.md), [Android guide](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/client/README.md), [web guide](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/ed296d4f6c86d4b2b6da48273d5e525e98bd641d/web/README.md). Where older guide prose differs from current contracts, use the reconciled [Design Documentation](Design-Documentation).

## Current boundaries

News returns the latest 100 posts without pagination. Memory ingestion is asynchronous. Daily questions stay outside news/Digest/memory construction. Object access checks membership in the object's room, including for multi-room accounts.

Video, push, room leaving, post editing/deletion, password reset, free editing of existing tree links and cross-device drafts are not implemented. Accessibility/performance and older-adult acceptance remain targets until measured. Family schema changes do not automatically import the Iteration 2 slot database; see Design Documentation before upgrading retained data.

***
## Document Revision History

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| 1.0 | 2026-09-30 | DaehyeopKim | Initial Draft |
| 1.1 | 2026-10-09 | JeongahHong | Finalized the final proposal |
| 1.2 | 2026-11-06 | DaehyeopKim | Updated Design Documentation for Iteration 3 at `ed296d4`: multi-room trees, Android/web, questions/memories, AI workers, media, Digests, speech and deployment. |
| 1.3 | 2026-11-06 | DaehyeopKim | Expanded Overview with Iteration 3 features, document roles, user flow, source/setup references and current boundaries. |
| 1.4 | 2026-11-06 | DaehyeopKim | Updated Requirements and Specifications to v1.4: reconciled Stories 1-6, added post QA/memory/daily-question Stories 7-9, revised wireframes, acceptance inputs, NFR gaps and current-source traceability. |
