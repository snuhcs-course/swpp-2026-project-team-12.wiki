# TalkDock (토닥) — Requirements and Specifications

## Contents

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements)
6. [Non-functional Requirements](#6-non-functional-requirements)
7. [User Interface Requirements](#7-user-interface-requirements)

<a name="1-document-revision-history"></a>

<details>
<summary><b>1. Document Revision History</b></summary>

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| 1.1 | 2026-09-30 | — | Defined five user stories and their acceptance criteria. |
| 1.2 | 2026-10-09 | junhaham | Added competitor comparisons, wireframes and measurable quality targets. |
| 2.0 | 2026-10-22 | Jeongahhh | Specified accounts, text and photo posts, and family room selection. |
| 3.0 | 2026-11-06 | DaehyeopKim | Covered multiple rooms, family trees, desktop web, post questions and memory search. |
| 4.0 | 2026-11-20 | DaehyeopKim | Specified screen modes, guided help, voice captions and Android alerts. |
| 5.0 | 2026-12-04 | junhaham | Added problem reporting and Android reliability targets. |
| 5.1 | 2026-12-04 | junhaham | Aligned user stories and acceptance criteria with the Iteration 5 build. |
| 6.0 | 2026-12-13 | junhaham | Mapped 11 stories to UAT scenarios and defined the ANR session rate. |
| 6.1 | 2026-12-13 | junhaham | Illustrated eight Android flows with 24 screenshots. |
| 6.2 | 2026-12-13 | DaehyeopKim | Grouped detailed requirements and added contributor names. |
| 6.3 | 2026-12-13 | DaehyeopKim | Compared five features across four services. |
| 6.4 | 2026-12-13 | DaehyeopKim | Made all sections collapsible. |
| 6.5 | 2026-12-13 | DaehyeopKim | Consolidated acceptance criteria, quality targets and UI flows into the final specification. |

</details>

<a name="2-project-abstract"></a>

<details>
<summary><b>2. Project Abstract</b></summary>

**TalkDock (토닥) helps older adults and relatives exchange everyday updates in private family spaces through Android and desktop web.** Each member signs in with a personal account and can join several family rooms by invitation. A family tree lets readers see how each author is related to them. Members can share a short message or up to five photos with an optional caption. **They can listen to explanations, ask the assistant about a post, and search earlier family memories with original posts supporting the answer.** Questions about a post stay private. To reply to the family, members can type or speak, review the draft and edit it before sending. Relatives can read and respond whenever their schedules allow them. Each room also offers a daily question that everyone can answer and discuss. At a time set by the room creator, the Daily Digest groups updates by author. Members can revisit past dates or listen in their preferred reading voice as each author is introduced. Elderly mode offers larger controls and guided help. Android users can receive family activity alerts and reminders to answer the daily question. Both Android and web users can report problems, even when they cannot sign in.

</details>

<a name="3-customer"></a>

<details>
<summary><b>3. Customer</b></summary>

TalkDock serves families who live apart or keep different schedules. Its primary users are older adults who find small text and smartphone keyboards difficult to use.

| Customer Type | Needs | Typical Use Case |
|---|---|---|
| **Older adults (Primary)** | Understand family updates and participate independently. | Listen to a grandchild’s post, ask about unfamiliar expressions, and reply by voice. |
| Adult children (Secondary) | Stay connected with aging parents despite busy schedules. | Share daily updates and help parents with initial setup. |
| Grandchildren (Secondary) | Share everyday experiences with grandparents. | Upload photos and short captions, and exchange comments. |

</details>

<a name="4-competitive-landscape"></a>

<details>
<summary><b>4. Competitive Landscape</b></summary>

TalkDock combines family photo sharing with spoken explanations that use the listener’s relationship to the author.

| Feature | KakaoTalk | BAND | CLOVA CareCall | **TalkDock** |
| --- | :---: | :---: | :---: | :---: |
| **Photo sharing** | O | O | X | **O** |
| **Voice communication** | O | O | O | **O** |
| **Dedicated elder app mode** | X | X | X | **O** |
| **Family-aware AI explanations** | X | X | X | **O** |
| **Daily family questions** | X | X | X | **O** |

<sub>O = supported · X = not identified in the cited materials</sub><br>
<sub>References · [KakaoTalk](https://www.kakaocorp.com/page/service/service/KakaoTalk?tab=all) · [BAND Help Center](https://help.band.us/faq/post-and-attachment) · [NAVER CLOVA CareCall](https://www.navercorp.com/en/media/pressReleasesDetail?seq=30922) · [TalkDock](https://github.com/snuhcs-course/swpp-2026-project-team-12/tree/final-submission)</sub>

</details>

<a name="5-functional-requirements"></a>

<details>
<summary><b>5. Functional Requirements</b></summary>

TalkDock supports Korean on Android 8.0+ and desktop web. Members need a connection to share content or use AI features. Browser recording requires microphone permission and HTTPS or localhost.

The 11 product stories below map to the [six UAT scenarios](Testing-Documentation#6-acceptance-testing). Select a story for its acceptance criteria or a UAT link for the test procedure.

<a name="52-user-stories"></a>
<a name="52-user-story-overview"></a>
<a name="53-user-stories-and-acceptance-criteria"></a>

| Product story | Related UAT scenario |
| --- | --- |
| [1. Family rooms](#user-story-1-create-join-and-select-family-rooms) | [US1 · Setup](Testing-Documentation#us1-create-account--join-family-room) |
| [2. Publish an update](#user-story-2-publish-a-text-or-photo-update) | [US2 · Publishing](Testing-Documentation#us2-publish-an-update) |
| [3. Browse the feed](#user-story-3-browse-and-understand-family-posts) | [US3 · Browsing and help](Testing-Documentation#us3-browse-understand-and-learn-to-use-family-posts) |
| [4. Comments](#user-story-4-write-and-read-family-comments) | [US4 · Conversation](Testing-Documentation#us4-converse-with-family) |
| [5. Daily Digest](#user-story-5-read-or-listen-to-the-nightly-daily-digest) | [US5 · Daily Digest](Testing-Documentation#us5-daily-digest) |
| [6. Account and profile](#user-story-6-manage-my-account-and-return-to-my-family) | [US1 · Setup](Testing-Documentation#us1-create-account--join-family-room) |
| [7. Post questions](#user-story-7-ask-about-the-current-family-post) | [US3 · Browsing and help](Testing-Documentation#us3-browse-understand-and-learn-to-use-family-posts) |
| [8. Family memories](#user-story-8-find-family-memories-and-open-their-sources) | [US6 · Memory search](Testing-Documentation#us6-family-memory-search) |
| [9. Today’s Question](#user-story-9-participate-in-daily-family-conversation) | [US4 · Conversation](Testing-Documentation#us4-converse-with-family) |
| [10. Android notifications](#user-story-10-receive-family-activity-and-daily-question-notifications-on-android) | Outside core UAT |
| [11. Android problem reports](#user-story-11-report-a-problem-on-android) | Outside core UAT |

#### User Story 1: Create, join and select family rooms

**As a** signed-in family member, **I want** to create/join rooms, claim my place in each family tree and choose which room to visit, **so that** I can communicate with several family groups under one identity.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I am signed in | I create a room with a name and password | I become its owner and first family tree member. I can share the invitation code and password. |
| I have a valid invitation | I select an unclaimed person and confirm | I join the room in that position. If someone claimed it first, the tree reloads without saving partial changes. |
| I belong to two rooms | I switch rooms | The selected room shows only its own posts and drafts. |

</details>

#### User Story 2: Publish a text or photo update

**As a** family member, **I want** to write a short update and optionally attach photos, **so that** I can share everyday moments even when I have no photo.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I am composing a post | I publish text, one to five photos or both | The feed shows my name, time and photos in selection order. The first photo is the cover. |
| I have dictated a caption | I review and edit it | Only the text I approve appears in the composer. |
| The post is empty, exceeds 2,000 characters or includes an unreadable photo or one over 100 million pixels | I try to publish | I see what to fix. A failed upload keeps the draft for retry. |

</details>

#### User Story 3: Browse and understand family posts

**As a** family member, **I want** to browse family posts and read or listen to explanations of them, **so that** I can understand my relatives’ daily updates in a way that is comfortable for me.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| A post contains several photos | I open a photo | I can browse the full images in order with their proportions intact. |
| I open a relative’s post | I request an explanation or tap Listen | I can read or hear the update and stop playback. Unknown relationships use neutral wording. |
| I need help in elderly mode | I tap **도움말** | The app guides me through the available actions. |

</details>

#### User Story 4: Write and read family comments

**As a** family member, **I want** to write a comment or draft one by speaking, review and correct a prepared voice comment before sending it, and read comments from relatives, **so that** I can participate in family conversations using the input method I prefer.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I have written a nonblank comment of up to 2,000 characters | I send it | The saved comment appears under the post with my name. |
| I finish recording a reply | I compare the transcript and prepared text | I can edit, record again or cancel. Only confirmed text is shared. |
| I review a voice reply | Sending fails or I retry the same draft | I can retry without losing my text. A successful retry creates only one comment. |

</details>

#### User Story 5: Read or listen to the nightly Daily Digest

**As a** family member, **I want** a Daily Digest to be prepared at my room’s daily time, **so that** I can catch up on family updates without opening every post.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I own a room | I choose a Digest time | The room uses that daily cutoff in Korean time. The default is 21:00. |
| The cutoff arrives | The Digest is prepared | It groups posts by author from the previous cutoff up to but excluding this one. Comments and daily questions stay separate. |
| I select a date | I read or play the Digest | I can open source posts. Playback introduces each author by name and known relationship, or says **내 소식이에요** for my news. |
| No Digest is ready | I open the date | I can distinguish an empty day from preparation or failure and retry a failed request. |

</details>

#### User Story 6: Manage my account and return to my family

**As a** family member, **I want** to sign in with my own account and update my displayed name or password, **so that** I can return to the same family identity and keep my account information current.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I register | I enter a unique username, a display name of 1–40 characters and matching passwords | I can proceed to family setup. Passwords must be 10–128 characters, include a digit and pass common-password, similarity and numeric-only checks. |
| I sign in on another device | I open my profile | I see my saved name and memberships. Changing my password invalidates prior sessions. |
| I choose a screen mode | I reopen the app | My chosen mode is remembered for this account on this device. I can preview available voices. |

</details>

#### User Story 7: Ask about the current family post

**As a** family member, **I want** to ask a private question about a selected post, **so that** I can understand expressions, photos, or family context.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I have a post open | I ask a private question of 1–1,000 characters | The assistant uses that post and its family context. Follow-up questions stay with the post. |
| The answer is unavailable | I retry or close the panel | My question never appears as a family comment. |

</details>

#### User Story 8: Find family memories and open their sources

**As a** family member, **I want** to ask about past family updates and inspect the original posts behind an answer, **so that** I can recall events and check their source.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I select a family room | I ask a question of 1–1,000 characters | The answer uses records from that room only. I can open any cited post and return to the results. |
| No supporting records are available | I search | The response makes the lack of evidence clear and shows no invented sources. |

</details>

#### User Story 9: Participate in daily family conversation

**As a** family member, **I want** a small daily question, editable personal answers and shared discussion, **so that** I can start a conversation even without news or photos to post.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I open Today’s Question | I read the discussion without answering | I see the same prompt as other room members for that Korean calendar day. |
| I type or dictate an answer | I review and save it, then edit it | The question shows one answer under my name. Relatives can comment on the question. |
| I choose **기타** | I leave its required text blank | The form asks for 1–100 characters. A reason may contain up to 1,000 characters. |

</details>

#### User Story 10: Receive family activity and daily question notifications on Android

**As an** Android member, **I want** notifications for family activity and unanswered daily questions, **so that** I can open the relevant conversation when I return to the app.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I allow notifications | A relative posts, comments on my post, first answers or comments on a daily question | Tapping the alert verifies my account and opens the relevant post or question. |
| I have not answered today’s question | Reminders run during the 20:00 KST hour | At most one reminder is queued per installation. Answering cancels eligibility and the reminder expires at midnight. |
| I switch accounts | I try to open an old alert | The previous account’s content stays private. |

</details>

#### User Story 11: Report a problem on Android

**As an** Android user, **I want** to report a problem from the app, **so that** the team can investigate it even when I cannot sign in.

<details>
<summary>Acceptance criteria</summary>

| Given | When | Then |
| --- | --- | --- |
| I am signed out or using Settings | I describe a problem in 1–2,000 characters | I can send the report. A screenshot is attached only if I opt in. |
| I submit a report | The request finishes | Success closes the form and confirms receipt. Failure keeps my description for retry. |

</details>

</details>

<a name="6-non-functional-requirements"></a>

<details>
<summary><b>6. Non-functional Requirements</b></summary>

These are acceptance targets. See [Testing Documentation](Testing-Documentation) for measured results.

| ID | Quality | Acceptance target |
| --- | --- | --- |
| NFR-01 | Meaning | Across 10 post explanations, 10 voice replies and 10 Digests, preserve every name, author, relationship, date, quantity, condition and negation. Retain at least 95% of other meaning and add no unsupported facts. |
| NFR-02 | Accessibility | At least 4 of 5 adults aged 60+ can listen to a post, review a spoken reply and send it within 3 minutes without typing or assistance after setup. |
| NFR-03 | Responsiveness | Give feedback within 200 ms and show progress within 500 ms. Meet the time limits below in at least 19 of 20 trials per operation at each load. |
| NFR-04 | Privacy | In 50 unauthorized attempts, disclose no private content. Only a draft’s author can publish it. Search results and sources stay within the selected room. |
| NFR-05 | Recovery | Within 1 second of detecting a failure, offer retry or return. Resolve or report ordinary requests within 30 seconds, AI or speech within 90 seconds and overdue Digests within 180 seconds of cutoff. |
| NFR-06 | Persistence | Retain 20 posts, 20 comments, 3 Digests and all memberships through 10 app and 3 service restarts. Reject expired sessions after 30 days. Sending the same voice draft 10 times creates one comment. |
| NFR-07 | Korean speech | Character error rate ≤15% across 30 real recordings of 5–15 seconds. At least 4 of 5 listeners aged 60+ must identify both the author and event in each of 5 audio samples. |
| NFR-08 | Recording privacy | Explain external processing before first submission. Store no raw incoming recordings on the service. Remove temporary reply audio within 60 seconds of sending, cancelling, replacing or leaving. |
| NFR-09 | Reliability | Over 30 minutes with 5 users across 3 rooms, require zero crashes or freezes, at least 99 of 100 successful non-AI actions and 19 of 20 successful AI workflows. |
| NFR-10 | Resource use | Limit Android memory to 256 MiB, backend and Digest worker memory to 1 GiB combined, and temporary media to 50 MiB. After 20 compose/listen/reply cycles, idle app memory may grow by at most 20 MiB. |

**Android stability.** Fewer than 1% of eligible sessions may have an Application Not Responding (ANR) event. Count each affected session once. Include sessions on the designated beta build that start during the beta period in Korea on Android 11+ with Crashlytics enabled. No eligible sessions means insufficient data.

<details>
<summary>Response time limits and measurement conditions</summary>

Use a physical Android 12+ phone with 4 GiB RAM, a two-core server with 4 GiB RAM and a connection of at least 20 Mbps down and 10 Mbps up with round-trip time ≤100 ms. Test one user and five concurrent users across three rooms with 100 posts and 200 comments each. Include network time and count failures as missed targets.

| Action | Time limit |
| --- | ---: |
| Load the feed, comments or a ready Digest with up to 20 thumbnails totaling 2 MiB | 2 s |
| Confirm room creation, invitation lookup, joining or a comment | 2 s |
| Publish one photo up to 2 MiB with up to 200 characters | 5 s |
| Prepare a new explanation for the same input size | 15 s |
| Start playback of up to 300 Korean characters | 10 s uncached, 1 s cached |
| Stop playback | 500 ms |
| Show transcript and draft after recording | 20 s for 15 s of speech, 45 s for 60 s |
| Make the Digest available after cutoff for up to 20 posts per room across three rooms | 120 s |

</details>

</details>

<a name="7-user-interface-requirements"></a>

<details>
<summary><b>7. User Interface Requirements</b></summary>

### 7.1 Wireframes and transition sequences

The screens below come from [the final Android build](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/ff6fea02f78b5b52b42ed8c6eb252e3082d8bb51) running on an Android 16 emulator. They use fictional accounts, a sample photo and simulated server responses. Expand each diagram for alternate paths and error handling.

[Join a family room](#a-join-a-family-room) · [Share a photo](#b-share-a-photo) · [Understand a family post](#c-understand-a-family-post) · [Reply by voice](#d-reply-by-voice)

[Read the Daily Digest](#e-read-the-daily-digest) · [Find a family memory](#f-find-a-family-memory) · [Answer today’s question](#g-answer-todays-question) · [Report a problem](#h-report-a-problem)

#### A. Join a family room

*Android · Standard mode · Stories 1 and 6*

![Room selection, invitation form and family tree with two open places for children.](./images/android-flows/a-family-room.png)

After signing in, enter the room’s invitation code and password. Select an available place in the family tree to join.

<details>
<summary>Flow A · Accounts, rooms and family tree (Stories 1 and 6)</summary>

```mermaid
flowchart TB
  W["Welcome: register / login / Android saved account"] --> A["Account: credentials, name/gender, optional reading voice and elderly screen"]
  A -->|"Valid session"| R["Open a verified room<br/>or select one"]
  R -->|"Create"| C["Room name, password<br/>and Digest time"]
  R -->|"Join another room"| J["Invitation code<br/>and room password"]
  J -->|"Valid invitation"| T["Add relatives or undo<br/>Choose a free place"]
  T -->|"Confirm place"| V["Save tree and membership<br/>Verify room"]
  C -->|"Created"| V
  V --> F["Selected family feed"]
  R -->|"Existing room"| F
  F -->|"Switch rooms"| R
  T -.->|"Tree changed or place taken"| E["Reload tree<br/>No partial save"]
  E --> T
  A -.-> X["Sign-in or access error<br/>Correct or retry"]
  R -.-> X
  J -.-> X
  class W,A,R,C,J,T,V,F screen;
  class E,X failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

Members can create or join another room at any time. Switching rooms clears the current view and keeps drafts separate. Changing accounts switches identity. Invalid invitations reveal no family details. The feed opens only after the service verifies membership. Tree changes stay local until the member joins.

</details>

#### B. Share a photo

*Android · Standard mode · Story 2*

![A new post, the attached cat photo and the draft caption before publication.](./images/android-flows/b-photo-post.png)

Attach a photo and optionally add a caption. Tap **가족에게 전하기** to publish the update to the current room.

<details>
<summary>Flow B · Compose, select and publish (User Story 2)</summary>

```mermaid
flowchart TB
  F["Feed"] -->|"Write"| C["Compose a post"]
  C -->|"Photos"| G["Select from gallery<br/>or use camera"]
  C -->|"Voice"| T["Record and edit<br/>the transcript"]
  C -->|"Text"| R["Review draft"]
  G -.->|"Sixth photo"| L["Keep the first five"]
  L --> G
  G -->|"Add in order"| R
  T -->|"Insert"| R
  C -->|"Back"| D{"Discard?"}
  D -->|"No"| C
  D -->|"Yes"| F
  R -->|"Publish"| V{"Valid post?"}
  V -.->|"No"| E["Correct the draft"]
  E --> R
  V -->|"Yes"| Q["Uploading"]
  Q -->|"Saved"| S["Confirm and return to feed"]
  Q -.->|"Failed"| U["Keep text and photos"]
  U -->|"Retry"| R
  class F,C,G,T,R screen;
  class V,Q,D info;
  class S action;
  class E,L,U failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef action fill:#FAE8DC,stroke:#BE5239,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

Enter up to 2,000 characters, attach one to five photos, or do both. A text-only post needs nonblank text. In the gallery, preview photos and select them in order. Next appends the numbered selection. Accepting a camera photo adds it to the same five-photo limit. Cancel keeps the previous draft. Remove a photo to make room for another.

Correct an empty draft, unreadable photo or invalid input before retrying. On Android, Back lets the member keep writing or discard the draft. Once the service confirms the upload, the success animation and message appear for about three seconds before the feed returns.

</details>

#### C. Understand a family post

*Android · Elderly mode · Stories 3 and 7*

![A family post about a cat, its spoken summary and a private explanation of the phrase 집콕.](./images/android-flows/c-post-question.png)

Tap **소식 듣기** to hear the summary, then **소식 물어보기** to ask privately what “집콕” means. The answer stays out of the comments.

<details>
<summary>Flow C · Feed, comments and listening (Stories 3 and 4)</summary>

```mermaid
flowchart TB
  F["News feed<br/>Text, photos and comments"] -->|"Open post"| D["Post, author, relationship, photos and comments"]
  F -->|"Comments"| C["Read replies<br/>with author labels"]
  D -->|"Comments"| C
  C -->|"Type or speak"| V["Review and send"]
  V -->|"Saved"| C
  V -.->|"Failed"| K["Keep draft and retry"]
  K --> V
  F -->|"Pull refresh"| R["Single refresh indicator"]
  R -->|"Ready"| F
  R -.-> E["Keep posts and retry"]
  D -->|"Photo"| P["Full photo viewer<br/>Thumbnails, Previous, Next"]
  P -->|"Close"| D
  F -->|"Listen"| S["Inline explanation / listen / cancel or stop"]
  D --> S
  S -.-> X["Retry or use caption<br/>Original stays visible"]
  X -->|"Retry/check"| S
  class F,D,P,S,C,V screen;
  class K info;
  class R,E,X info;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
```

In standard mode, the comment icon has no badge for zero comments, shows 1–99 and displays **99+** for larger counts. Opening comments shows the full count. Post and daily question comments show the author above the message, with a relationship label where applicable.

Standard mode offers the assistant. Elderly mode offers listening and replies directly on the card. Feed covers crop previews. Detail preserves photo proportions. Summary alone does not start speech. Cancel during preparation prevents late playback, and Stop ends active playback. The elderly Help button replays guidance on real controls. On first visits to Today and Family Memories in elderly mode, short walkthroughs point to controls for listening or changing days and for using an example search and its answer.

</details>

#### D. Reply by voice

*Android · Elderly mode · Story 4*

![Voice recording in progress, an edited reply with a heart and the posted comment.](./images/android-flows/d-voice-reply.png)

Review the transcript, change the wording or add an emoji, then tap **가족에게 보내기**. The saved reply appears under the post.

<details>
<summary>Flow D · Record, review and send a voice reply (Story 4)</summary>

```mermaid
flowchart TB
  P["Post: reply by voice"] -->|"Android"| R["Ready to record"]
  P -->|"Web"| W["Record in the browser"]
  W -->|"Standard mode"| T["Review transcript"]
  W -->|"Elderly mode"| V
  T -->|"Prepare reply"| V
  W -.->|"Error"| E
  R -->|"Start with permission"| A["Recording"]
  A -->|"Finish"| Q["Transcribe then prepare comment"]
  A -->|"60-second limit"| L["Stopped recording; explicit process action"]
  L --> Q
  Q --> V["Unpublished review: edit prepared text or add emoji; preview where offered; send / speak again"]
  V -->|"Send"| S["Publication waiting"]
  S -->|"Confirmed"| Y["Show saved feedback in the active comment flow"]
  V -->|"Record again"| P
  V -->|"Cancel"| Z["Exit without sending"]
  Q -.-> E["Speech/processing error; retry without publication"]
  S -.-> X["Keep reviewed draft; explicit retry"]
  X --> V
  class P,R,A,V,Y,Z,W,T screen;
  class Q,L,S,E,X info;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
```

On Android and desktop web, compare the transcript with the prepared reply, edit the wording or add emoji, then select **가족에게 보내기**. Where Android offers playback, it reads the edited text. A failed send keeps the draft. After a confirmed inline send on Android, **댓글을 남겼어요** fades after about three seconds.

Android recording stops at 60 seconds. Browser capture is limited to two minutes and 5 MiB. In standard web mode, members can also correct the transcript before requesting a rewrite. Daily question voice input returns to the editable answer or comment field.

</details>

#### E. Read the Daily Digest

*Android · Elderly mode · Story 5*

![Daily photos, the digest grouped by author and the calendar in the story view.](./images/android-flows/e-daily-digest.png)

Open **오늘 하루** to preview the photos. Read the story or listen to it. Tap the date to switch days without leaving the story.

<details>
<summary>Flow E · Daily Digest and profile/settings (Stories 1, 5, 6 and 10)</summary>

```mermaid
flowchart TB
  F["News, Day, Memories"] -->|"Day tab"| D["Day preview<br/>Photos, Read and Listen"]
  D --> C{"State?"}
  C --> N["Pending or processing<br/>Check again"]
  C --> R["Ready<br/>Read or open post"]
  R -->|"Pick a date"| R
  R -->|"Listen"| L["Introduce author<br/>and read news"]
  L -->|"Stop or finish"| R
  C --> E["No updates"]
  C -.-> X["Failed<br/>Retry same interval"]
  X --> D
  N -->|"Revisit/check"| D
  F -->|"Settings button"| S["Settings<br/>Profile, rooms, alerts"]
  S --> A["Edit name, voice<br/>or password"]
  A -->|"Save"| S
  A -.-> B["Rejected<br/>Keep account details"]
  S -->|"Back"| F
  class F,D,R,S,A,L screen;
  class N,E,X,B info;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
```

Each spoken paragraph introduces its author. The listener hears **내 소식이에요.** for their own news, the relationship and name for a known relative, or the name alone if the relationship is unclear. The written Digest keeps its author labels.

A pending Digest shows the cutoff time. Android Settings also provides invitations, the family tree and the room creator’s Digest time. In Android elderly mode, both Day and the written story offer Previous and Next. The written-story date opens a calendar, and picking a date keeps the written-story view open. A prepared story uses the configured cutoff interval. Back from Settings restores the originating tab within the same account and room, including the selected date or memory state when available. Standard web uses sidebar navigation. Elderly web offers labelled bottom tabs.

</details>

#### F. Find a family memory

*Android · Standard mode · Story 8*

![A question about Jiwoo’s cat, the answer Momo and the original post naming the cat.](./images/android-flows/f-memories.png)

Ask for the name of Jiwoo’s cat. The search returns Momo and shows the family post that supports the answer.

<details>
<summary>Flow F · Post assistant and family memories (Stories 7 and 8)</summary>

```mermaid
flowchart TB
  P["Current post"] -->|"Ask privately"| Q["Captured post; question draft; short dialogue"]
  Q -->|"Submit"| A["Pending -> answer; optional family context"]
  A --> Q
  Q -.-> E["Error retains draft; close discards stale callbacks"]
  M["Memories tab or web search"] --> H["Selected-room question"]
  H -->|"Submit"| R["Answer + cited original news cards / no-records state"]
  R -->|"Open source"| D["Normal detail/photos/comments"]
  D -->|"Back on Android"| R
  H -.-> X["Failure: keep question, retry/re-login"]
  class P,Q,A,M,H,R,D screen;
  class E,X failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

Questioning the assistant does not publish a family comment. Original memory cards resolve to authorized posts in the selected room. Android restores the search answer, draft, and scroll when returning from a source post within the same account/server/room. **키보드 닫기** hides the keyboard without clearing the question or starting a search.

</details>

#### G. Answer today’s question

*Android · Standard mode · Story 9*

![Weekend activity options, a walk selected with a note and the saved answer above the family’s responses.](./images/android-flows/g-daily-question.png)

Choose a weekend activity and add a short note. Saving closes the editor. Tap **수정** to change the answer.

<details>
<summary>Flow G · Today's question and discussion (Story 9)</summary>

```mermaid
flowchart TB
  F["Daily question preview"] -->|"Open"| Q["Read the question,<br/>answers and comments"]
  Q --> A["Choose, rate or write"]
  A -->|"Other"| O["Enter a custom choice"]
  O -->|"Save"| S
  A -->|"Speak"| V["Review transcript"]
  V -->|"Save"| S
  A -->|"Save"| S["Confirm saved answer"]
  S -->|"Edit"| A
  Q -->|"Shared discussion"| C["Review comment<br/>and send"]
  Q -->|"Past questions"| H["Read or edit<br/>an earlier answer"]
  A -.->|"Error"| E["Keep draft<br/>for this question"]
  class F,Q,A,O,V,S,C,H screen;
  class E failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

A member can choose an option, select a mood, write a short answer or assign all requested grades. Other requires a custom choice separate from any reason. Each member has one editable answer per question. Daily question activity is separate from news, Digests and memory construction. Opening clears the unread marker without forcing participation. On Android, a successful save shows the saved answer and **답변을 남겼어요**. **수정** reopens the editor. A failed save retains the draft for correction. Drafts remain scoped to the same account, room, and question.

</details>

#### H. Report a problem

*Android · Elderly mode · Story 11*

![Settings, the report form with the screenshot option off and a confirmation after sending.](./images/android-flows/h-problem-report.png)

Open **문제 신고하기** in Settings and enter a description. The screenshot option starts unchecked. Sending the report displays a confirmation.

<details>
<summary>Flow H · Report a problem (Story 11)</summary>

```mermaid
flowchart TB
  A["Sign-in or error screen"] -->|"Report a problem"| F["Describe the problem"]
  B["Android Settings"] -->|"Report a problem"| F
  F -->|"Cancel"| C["Exit without sending"]
  F -->|"Android"| P["Optional screenshot<br/>Select to preview"]
  P -->|"Send"| V
  F -->|"Web: Send"| V{"Valid description?"}
  V -.->|"No"| E["Correct input"]
  E --> F
  V -->|"Yes"| S["Send report"]
  S -->|"Accepted"| Y["Close and confirm"]
  S -.->|"Failed"| R["Keep description<br/>Show error"]
  R -->|"Retry"| F
  class A,B,F,P,C,Y screen;
  class V,S info;
  class E,R failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

Users can report a problem from the sign-in screen without an active session. On Android, **지금 화면을 함께 보내기** is off by default. If a screenshot is available, select the option to preview and attach it. On the web, reports include browser and screen details without a screenshot. Web users can also report room synchronization and page loading errors.

Select **보내기** to submit. The description must contain 1–2,000 characters after trimming. On success, the app confirms **신고를 보냈어요. 고맙습니다!** A failed submission leaves the description available for retry.

</details>

### 7.2 Screen specification

| Screen | Inputs/actions and result | Failure/alternative | Stories |
| --- | --- | --- | --- |
| Welcome/account | Register, log in, Android saved accounts. Registration includes name/gender, password confirmation, optional voice preview and elderly mode. | Duplicate username, inline password/confirmation errors, expired session, connection failure. | 6 |
| Room selection | Joined room cards; select, create or join even with existing rooms; verify destination. | No membership; invalid saved room; retry without using unverified content. | 1 |
| Create/invitation | Room name/password/time; code/password lookup; copy code after creation. | Missing/invalid input; later visits cannot retrieve stored password. | 1, 5 |
| Invitation tree | Select a person to add relatives, pan/zoom, fit, undo and confirm. Continue stays below the scrollable tree. | Occupied or incompatible person, child cap, stale version reload. | 1 |
| Feed | Refresh the feed or open a post. Standard mode shows comment counts on the icon. Elderly mode shows full captions and labelled Listen and Comment buttons. Both modes provide the daily question preview. | An empty room has an empty state. A failed refresh keeps existing posts available. | 2–4, 9 |
| Header/profile | The Android main header opens Settings. In elderly mode, **도움말** is available on main screens and post detail. The selected date opens its calendar from the written story. | Calendar-load error preserves the current view. Future dates are disabled. | 1, 3, 5, 6 |
| Composer/picker | Typed text or reviewed voice transcript, append camera/library photos in order, remove, publish or discard. | Sixth/unreadable/over-pixel photo, permissions, transcription or upload failure. Keep correctable draft. | 2 |
| Post/photos/comments | Open the full text or photo viewer. Each comment shows the author and any applicable relationship above the message. Type or dictate a reply. | Handle missing photos, empty comments and send errors. Keep the send control visible above the keyboard. | 3, 4 |
| Inline summary/listen | Summary-only or listen, with Cancel during preparation and Stop during playback. | Failed/retry, caption speech fallback, audio failure. | 3 |
| Assistant and guided help | Standard-mode assistant provides contextual actions. Elderly mode uses labelled tabs, guidance from **도움말**, and a post-level question control. | Questions require a selected post. Guidance can be dismissed or muted. | 3, 5, 7, 8 |
| Post question sheet | Captured post/author, short dialogue, multiline question, pending/close. | Empty/too-long input, error retains draft, stale callbacks discarded. | 7 |
| Memory search | Room-scoped question, answer, original sources and detail/back. On Android, **키보드 닫기** keeps the current input without starting a search. | No records/sources, partial source failure, retry/re-login, and same-context Android restoration. | 8 |
| Voice/review | Review and edit a prepared reply on Android or web. Add emoji, preview where available, then send or record again. | Handle permission denial, recording limits and processing errors. A failed send keeps the reviewed text. | 4 |
| Daily question | Read family answers, draft a response, explicitly save or edit, and open shared comments and history. Android closes the editor after a successful save and shows **답변을 남겼어요** with an Edit action. | Invalid input or failed save leaves a correctable draft. | 9 |
| Digest | Elderly Day places photos above Read and Listen. Use Previous or Next on Day or the story. Picking a date in the story keeps it open. Playback identifies each author. | Show pending, processing, empty or retry states. The completed story uses posts from its cutoff interval. | 5 |
| Settings/tree | Manage screen mode, invitations, the family tree, rooms, accounts and Digest time. Android includes notifications and problem reporting. The elderly mode description highlights larger controls and per-post actions. | Only the creator can change the Digest time. See Appendix A for navigation exceptions. | 1, 5, 6, 10, 11 |
| Edit account/voice | Read-only username; name, voice/available sample, paired passwords. | Invalid fields/current password; no partial save; voice sample may be unavailable. | 6 |
| Publication/maintenance | Successful writes show confirmation after server acknowledgement. Android inline post and question comments show **댓글을 남겼어요** and fade it after about three seconds. Maintenance provides manual reconnect. | Failed writes retain correctable input. Reconnect does not resubmit a write. | 2, 4, 6, 9 |
| Desktop web | The same browser keeps post text drafts, unsent comments, recent post questions, and memory search results for the matching account and family room. Logout clears that account’s local entries. Post attachments are outside draft storage. | Microphone requires HTTPS/localhost. Login is tab-scoped. Draft restoration depends on browser storage being available. | 1–9 |
| Problem report | Open from sign-in or supported error screens on either client, or Android Settings. Enter 1–2,000 characters. Only Android offers an optional screenshot. | Reject blank input. Confirm receipt on success. Keep the description on failure and allow retry. | 11 |

### 7.3 Input and display rules

- **Reading and navigation.** Standard Android tabs are **소식 / 하루 / 추억**. Elderly mode uses **소식 / 오늘 하루 / 가족 추억** and adds **도움말**. Use at least 18sp body text in standard mode and 24sp in large-text mode, with [4.5:1 contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). Primary controls need 64 × 64dp, listening and recording controls at least 76dp in height, and other controls 48 × 48dp.
- **Comments.** Standard feed icons show no badge for zero comments, the count for 1–99 and **99+** above that. Author names and known relationships appear above comments.
- **Voice replies.** Android recording stops at 60 seconds. Web recording allows up to two minutes and 5 MiB. Members can edit the prepared text before tapping **가족에게 보내기**.
- **Family tree.** Members can pan, zoom, fit and undo additions before confirming. Each person can have up to two parents. The app blocks new child links once a parent has ten children. Settings shows a read-only tree with the viewer highlighted.

</details>
