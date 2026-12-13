## Executive Summary

TalkDock (토닥) helps older adults follow family news and reply on their own. In a private family room, a member can listen to a grandchild’s post, ask privately about an unfamiliar phrase, then review a spoken reply before sharing it.

| What members want to do | How TalkDock helps |
| --- | --- |
| Keep up with family | Share text and photos, listen to individual posts or hear a Daily Digest organized by author. |
| Join the conversation | Type a comment, edit a voice draft before sending, or answer Today’s Question. |
| Recall an earlier event | Ask about a family memory and open the original posts cited in the answer. |

**Final submission** · [`01c82a1`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/01c82a14250c06583aaf77eec8305f3321e19006) · 13 December 2026 · Android 8.0+ and desktop web, in Korean

[Story index](#52-user-stories) · [Final changes](#54-additional-features-and-enhancements) · [Quality targets](#6-non-functional-requirements) · [Screen flows](#71-wireframes-and-transition-sequences) · [Open issues](#appendix-a-review-decisions-and-remaining-gaps)

<details>
<summary>Full contents</summary>

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements)
6. [Non-functional Requirements](#6-non-functional-requirements)
7. [User Interface Requirements](#7-user-interface-requirements)
8. [Review Decisions and Remaining Gaps](#appendix-a-review-decisions-and-remaining-gaps)
9. [Acceptance Test Data](#appendix-b-acceptance-test-data)
10. [Revision Sources and Traceability](#appendix-c-revision-sources-and-traceability)

</details>

## 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| v1.8 | 2026-12-13 | Mapped product stories to the six UAT scenarios. Documented final changes to comments, spoken Digests, web voice replies and problem reports. |
| v1.7 | 2026-12-04 | Aligned product stories and criteria with the Iteration 5 build. |

<details>
<summary>Earlier revisions (v1.1–v1.6)</summary>

| Version | Date | Changes |
| --- | --- | --- |
| v1.1 | 2026-09-30 | Defined the initial requirements with five user stories and Given-When-Then acceptance criteria. |
| v1.2 | 2026-10-09 | Updated requirements to reflect the prototype; added CLOVA CareCall, color wireframe flows, and measurable NFR targets. |
| v1.3 | 2026-10-22 | Updated the Iteration 2 baseline for personal accounts and profile changes, text-only and multi-photo posts, ordered photo selection, aspect-ratio-aware viewing, one recording control, separate waiting/success feedback, feed refresh, simplified settings, and current-family consistency. Added account acceptance criteria and revised wireframes, test inputs, and remaining gaps. |
| v1.4 | 2026-11-06 | Reconciled Iteration 3 at `ed296d4`: multiple rooms and versioned family trees, Android photo-letter/assistant UI, desktop web, post questions and cited family memories, daily questions/answers, TTS voice choice, updated media limits and viewer-labelled author Digests. Preserved story IDs 1-6; added stories 7-9 and revised flows, acceptance inputs and remaining gaps. |
| v1.5 | 2026-11-20 | Updated for Iteration 4 at `f7d6039`: standard and elderly modes, guided help, additive photo attachments, reviewed voice captions, tree/account/post usability fixes and Android notifications. |
| v1.6 | 2026-12-04 | Updated for Iteration 5 at `3062f6e`. Documented Android and web changes after UAT and alpha testing, added Android problem reporting, and defined the beta ANR target. |

</details>

## 2. Project Abstract

TalkDock is a Korean-language family app for relatives who live apart or catch up at different times. Each member signs in with a personal account and joins a private room through an invitation. A family tree lets the app describe each author’s relationship to the reader. Members can post a few words, share up to five photos in order, or dictate a caption. Older adults can use larger controls and guided help, listen to an AI explanation and check a voice reply before sending it. Questions about a post stay private. A separate search helps members find older stories and check the cited posts. Each room also has a shared daily question and a Daily Digest organized by author. The room creator sets the Digest time. Members can revisit earlier dates and choose a reading voice.

## 3. Customer

The general audience is families whose members live apart or cannot regularly communicate at the same time. The initial use case is a three-generation family sharing everyday text, photos, and spoken replies in Korean.

| Customer type | Need | Typical use |
| --- | --- | --- |
| Older adult | Follow family news and respond without relying on text entry. | Listen to a grandchild’s update, view the photo, and leave a spoken comment. |
| Adult family member | Bring relatives into a shared space and keep up with them around work or other commitments. | Create a room, share its invitation information, and help an older relative complete initial setup. |
| Child or grandchild | Share a small part of daily life with little effort. | Publish a short text update or several photos, then read comments from family members. |

A relative may help with setup. The [accessibility target](#62-acceptance-targets) measures whether an older adult can then listen, review and send a reply independently.

## 4. Competitive Landscape

TalkDock addresses family communication and older adults' access to everyday updates. Relevant alternatives include group-sharing applications and AI conversation services for older adults. The comparison describes their documented focus; it does not claim that other products cannot offer similar features.

| Alternative | Documented capabilities | TalkDock's intended focus |
| --- | --- | --- |
| KakaoTalk | Group conversations, organization of chats, and editing or deleting sent messages. [Official service page](https://www.kakaocorp.com/page/service/service/KakaoTalk?tab=all) | A family-specific path from a shared update to a spoken explanation and a reviewed voice-to-text comment. |
| BAND | Photo/video attachments, albums, and management of posts and comments. [Official help center](https://help.band.us/faq/post-and-attachment) | Supported family relationship labels, accessible listening and reply controls, and a shared Daily Digest. |
| CLOVA CareCall | AI telephone conversations with older adults living alone, including follow-up conversations about health, diet, and sleep. [NAVER service announcement](https://www.navercorp.com/en/media/pressReleasesDetail?seq=30922) | AI supports communication between actual family members by explaining their posts and helping older relatives prepare replies. |

## 5. Functional Requirements

### 5.1 Scope and terminology

| Platform | Scope |
| --- | --- |
| Both clients | Personal accounts, multiple family rooms, family tree, posts, comments, private post questions, memory search, daily questions, Digests and problem reports. |
| Android 8.0+ | Saved accounts, guided help, family activity alerts, daily question reminders and optional screenshots in problem reports. |
| Desktop web | Login lasts for the tab session. The same browser can restore text drafts and recent questions for the matching account and room. Recording requires microphone access and HTTPS or localhost. |

Sharing requires a connection to the service. Speech and AI features also depend on their providers. Scheduled Digests require the scheduling service. Test these flows with fresh inputs so the full service path runs.

<details>
<summary>Features outside the current scope</summary>

- **Posts and speech** · Video, post editing or deletion, original-audio replies, voice cloning, full voice navigation and slang rewriting.
- **Accounts and rooms** · Password reset, leaving a room, changing existing tree links and syncing drafts across devices.
- **Calendars and notifications** · Weekly or monthly Digests, external calendar integration, Digest notifications and browser push.

</details>

<details>
<summary>Glossary of account, room, post and conversation terms</summary>

| Term | Meaning |
| --- | --- |
| Account | A person's login identity, displayed name, and personal password. It persists independently of this device's saved session. |
| Family room | A private space for a family's members, posts/comments, questions and Digests. An account may join multiple rooms and explicitly select the room being viewed. |
| Room creator | The member who creates the room and controls its Daily Digest time. The creator begins the tree and chooses the shared invitation password; changing/resetting that password is not implemented. |
| Family-tree person | A person linked by parent/child or spouse relationships, independently of an account. An unclaimed person may be selected during joining; one person can be claimed by one member in that room. |
| Post / update | A published text update, a set of one to five photos with optional text, or both text and photos. |
| Spoken update | A generated explanation of a post, shown as text and available to listen to. |
| Voice comment | Text prepared from a member's speech, reviewed by that member, and published under a post for the entire room. The original recording is not published. |
| Daily Digest | A cutoff-dated collection of news, with one shared paragraph per author, viewer-relative relationship/name labels, original source posts and listening. |
| Post question | A private interaction with the assistant about the selected news post, distinct from a published family comment. |
| Family memory | An answer retrieved from earlier family records, optionally accompanied by its cited original news posts. Newly published news may not yet be searchable. |
| Daily question | One conversation prompt per room/Korean day, separate from news, with one editable answer per member and shared comments. |
| Saved account | An account previously signed in on Android. Choosing it changes identity; choosing a room within that identity is a separate action. Browser login is scoped to its tab session. |

</details>

### 5.2 User Stories

The product has **11 stories**. The [acceptance test plan](Testing-Documentation#6-acceptance-testing) groups related tasks into **six UAT scenarios** with their own IDs. Select a product story for its criteria or a UAT link for the original test procedure.

| Task | Product stories | UAT scenario |
| --- | --- | --- |
| Sign in and join a family | [6 · Account](#user-story-6-manage-my-account-and-return-to-my-family) and [1 · Rooms and tree](#user-story-1-create-join-and-select-family-rooms) | [US1 · Setup](Testing-Documentation#us1-create-account--join-family-room) |
| Publish an update | [2 · Text and photos](#user-story-2-publish-a-text-or-photo-update) | [US2 · Publishing](Testing-Documentation#us2-publish-an-update) |
| Understand a post | [3 · Feed and help](#user-story-3-browse-and-understand-family-posts) and [7 · Private questions](#user-story-7-ask-about-the-current-family-post) | [US3 · Browsing and help](Testing-Documentation#us3-browse-understand-and-learn-to-use-family-posts) |
| Take part in family conversations | [4 · Comments](#user-story-4-write-and-read-family-comments) and [9 · Today’s Question](#user-story-9-participate-in-daily-family-conversation) | [US4 · Conversation](Testing-Documentation#us4-converse-with-family) |
| Catch up on the day | [5 · Daily Digest](#user-story-5-read-or-listen-to-the-nightly-daily-digest) | [US5 · Daily Digest](Testing-Documentation#us5-daily-digest) |
| Find an earlier event | [8 · Memories and sources](#user-story-8-find-family-memories-and-open-their-sources) | [US6 · Memory search](Testing-Documentation#us6-family-memory-search) |
| Receive alerts on Android | [10 · Notifications](#user-story-10-receive-family-activity-and-daily-question-notifications-on-android) | Outside the six UAT scenarios |
| Get help with a problem on Android | [11 · Problem reporting](#user-story-11-report-a-problem-on-android) | Outside the six UAT scenarios |

### 5.3 User Stories and Acceptance Criteria

The six core UAT stories and their acceptance criteria remain fixed in the [UAT record](Testing-Documentation#6-acceptance-testing). The product stories below retain their existing wording. [Section 5.4](#54-additional-features-and-enhancements) lists later changes separately.

#### User Story 1: Create, join and select family rooms

**As a** signed-in family member, **I want** to create/join rooms, claim my place in each family tree and choose which room to visit, **so that** I can communicate with several family groups under one identity.

<details>
<summary>Acceptance criteria (9 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Create a room**
    - **Given** I am signed in, with or without existing memberships
    - **When** I submit a valid room name/password and default or selected Digest time
    - **Then** a new room is created with me as owner and its initial tree person. It is selected after service validation; invitation details show the code and just-supplied password. The default time is 21:00 KST.
- **Scenario 2: Invalid setup or invitation**
    - **Given** required room input is missing, invitation credentials are wrong or the service fails
    - **When** I submit setup
    - **Then** I receive correctable feedback without false success. The invitation field uppercases the code as I enter it. An invalid invitation reveals neither tree/member setup data nor protected content.
- **Scenario 3: Extend an invitation tree**
    - **Given** a valid invitation and its current tree
    - **When** I pan or zoom, select a person and use **+ 가족 추가**, or undo an addition
    - **Then** the draft shows parent/child and spouse links by generation. Additions preserve the viewport and existing relative positions. **전체 보기** fits the tree, and the continue action remains below it. Changes stay local until joining is confirmed.
- **Scenario 4: Select and confirm my person**
    - **Given** an unclaimed existing/new person compatible with my account gender
    - **When** I select it and confirm joining, including the Android elderly-screen choice
    - **Then** my account claims that person and the additions/membership are saved together. Empty intermediate people remain without accounts. Missing, occupied or incompatible people cannot be claimed.
- **Scenario 5: Stale tree or competing claim**
    - **Given** another member changes the tree or claims my selected person after I loaded it
    - **When** I submit the old draft
    - **Then** joining reports a conflict, saves none of my additions/membership, and lets me reload the latest tree and start again. Joining the same room twice is rejected; joining another room is allowed.
- **Scenario 6: View and invite relatives**
    - **Given** I belong to a room
    - **When** I view its family tree/settings/invitation
    - **Then** I see registered and unclaimed people, my highlighted place and supported viewer-relative labels, and can copy the invitation code. Later visits do not reveal the stored room password.
- **Scenario 7: Restore room selection**
    - **Given** I return with a valid account session
    - **When** the app loads my memberships
    - **Then** a still-valid saved room is verified before use, a sole membership can open directly, and multiple memberships without a saved choice show selection. No membership offers Create/Join.
- **Scenario 8: Switch rooms safely**
    - **Given** I belong to rooms A and B
    - **When** I open family-room selection and choose B. On Android, this is **Settings → Change family room**
    - **Then** B's feed, publication destination, Digest, questions and memory searches use B. A's open post/photo/answer/memory context is cleared rather than carried into B; joining B does not create another account.
- **Scenario 9: Failed membership check**
    - **Given** the service cannot validate a saved/selected room
    - **When** I return or switch
    - **Then** I see connection/retry or login guidance and no unverified cached room is presented as confirmed. The application does not silently post into another room.

**Notes:**

The tree supports up to 200 append-only additions per join and at most two parents per person. Child additions are limited to ten per parent, counting each linked parent's existing children. Larger existing families remain viewable. No age is collected, so age-dependent kinship uses neutral wording. Room leaving and old slot-schema import are not part of this flow. A personal password remains distinct from a room invitation password.

</details>

#### User Story 2: Publish a text or photo update

**As a** family member, **I want** to write a short update and optionally attach photos, **so that** I can share everyday moments even when I have no photo.

<details>
<summary>Acceptance criteria (12 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Compose text alone**
    - **Given** I belong to a room and have opened the composer
    - **When** I enter non-blank text of at most 2,000 characters and publish without photos
    - **Then** the text-only post is saved under my identity and appears as a text card in the family feed.
- **Scenario 2: Choose library photos in order**
    - **Given** the app has access to at least one library photo
    - **When** I open the photo picker, enable multiple selection if needed, select up to five photos, and choose Next
    - **Then** a preview and numbered selection indicate the chosen order. Tapping a selected photo deselects it. The composer appends the confirmed photos in that order, counting existing attachments toward the five-photo limit.
- **Scenario 3: Capture a photo**
    - **Given** the device camera is available
    - **When** I capture a photo and accept it
    - **Then** the composer appends the new photo when there is room and preserves the current attachments and text. Cancelling capture retains the draft.
- **Scenario 4: Review or change attached photos**
    - **Given** the composer contains selected photos and text
    - **When** I remove a photo or open the library picker again and confirm a new selection
    - **Then** removal preserves the remaining order and text, and confirming a library selection appends photos within the remaining quota. Cancelling the picker keeps the draft. Removing all photos still allows a non-blank text-only post.
- **Scenario 5: Publish photos with or without text**
    - **Given** one to five valid photos are attached and text is empty or at most 2,000 characters
    - **When** I publish and the service confirms storage
    - **Then** the post records my identity and posting time, preserves photo order, and becomes visible in my current family feed. Older single-photo posts remain viewable.
- **Scenario 6: Reject empty or invalid input**
    - **Given** both text and photos are empty, text exceeds 2,000 characters, or an attached photo is unreadable or exceeds the supported limits
    - **When** I attempt publication
    - **Then** the app or service rejects the input with a visible explanation. At most five photos and 100 million source pixels per photo are accepted. The earlier 10 MiB/file and 30 MiB/selection app limits are removed; an actual deployment may still reject a whole request (the committed proxy allows up to 200 MiB). A partially valid selection is not published as a successful complete post.
- **Scenario 7: Camera or library access unavailable**
    - **Given** camera/library access is denied, limited by the operating system, or unavailable
    - **When** I choose that input method
    - **Then** the app reports the access problem or shows only accessible photos. I can change permissions, use an available alternative, write text alone, or return without publishing.
- **Scenario 8: Failed upload**
    - **Given** a valid draft is open and publication fails
    - **When** the result is shown
    - **Then** the app reports failure without a completion animation and retains the current text and photos in the open composer for correction or retry.
- **Scenario 9: Separate waiting from completion**
    - **Given** a valid publication is in progress
    - **When** the service first processes the request and then confirms success
    - **Then** waiting feedback is shown during processing. It is removed before a centered joyful-grandchild animation and the message "글 업로드가 완료됐어요" appear for approximately three seconds, after which the feed opens. Waiting and completion views do not overlap.
- **Scenario 10: Abandon an unpublished draft**
    - **Given** I have an unpublished draft
    - **When** I use Back and confirm that I want to stop composing
    - **Then** the composer closes without creating a post. Android discards the draft and restores the previous feed and reading position. Web returns to the underlying feed and can retain the text as a local draft.
- **Scenario 11: Write a caption by voice**
    - **Given** my post composer is open and I allow microphone access
    - **When** I record using **말로 쓰기** and transcription succeeds
    - **Then** I can correct the recognized text and explicitly add it to the caption with **글에 넣기**, within the 2,000-character total. The draft is shared only after I choose to publish.
- **Scenario 12: Resume a web text draft**
    - **Given** I entered unpublished text in a desktop browser with local storage available
    - **When** I reopen the composer in the same browser, account, and family room
    - **Then** the text is restored. Photo attachments must be selected again. Successful publication clears the draft for that room, and logout clears the account’s local drafts on that browser.

**Notes:**

The first selected photo is the representative photo, while every accepted photo remains part of the post. The detail/full-photo viewer preserves proportions; feed/evidence covers and small thumbnails intentionally crop previews without changing stored images. Standard feed captions use More for longer text. Elderly cards show full captions. Retry retention does not guarantee recovery after clearing app data, changing devices, or every interruption. Duplicate prevention after an uncertain upload result remains open. Video is outside this baseline.

</details>

#### User Story 3: Browse and understand family posts

**As a** family member, **I want** to browse family posts and read or listen to explanations of them, **so that** I can understand my relatives’ daily updates in a way that is comfortable for me.

<details>
<summary>Acceptance criteria (10 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Browse the feed**
    - **Given** my room contains posts
    - **When** I open or revisit the family feed
    - **Then** I browse up to 100 news posts in a newest-first vertical feed. Standard cards show up to two caption lines with More for longer captions and accessible icon actions. Elderly cards show full captions, large labelled actions and inline family comments. Daily questions stay separate from that list.
- **Scenario 2: Supported relationship labels**
    - **Given** registered information supports a relationship between me and an author
    - **When** I view their post detail, comment or explanation
    - **Then** the author’s name is accompanied by supported kinship from my perspective, including maternal/paternal relatives, cousins and common in-laws. Shared children alone establish co-parenting. Unknown or complex relationships use neutral wording.
- **Scenario 3: Empty feed or failed loading**
    - **Given** the room has no posts or loading fails
    - **When** I open the feed
    - **Then** an empty state provides a writing action, while a failed request reports a problem without implying that loading succeeded.
- **Scenario 4: Read or listen to an explanation**
    - **Given** a text-only or photo-containing post exists
    - **When** I choose a post’s summary or listening control, or use the standard-mode assistant
    - **Then** the explanation or preparation state appears alongside the original post. The summary action displays text, and the listening action can play the explanation. A text-only post can be explained.
- **Scenario 5: Listen, stop, and listen again**
    - **Given** audio is being prepared or played
    - **When** I choose Cancel during preparation or Stop during playback
    - **Then** pending audio does not start late, active speech stops and I can listen again. Playback also stops when I leave the screen or the app moves to the background.
- **Scenario 6: Preserve supported facts**
    - **Given** a post whose facts have been annotated for acceptance testing
    - **When** its explanation is generated
    - **Then** the explanation preserves the author and stated event and does not add unsupported outcomes, participants, locations, or intentions. Author identity and kinship come from registration, not face recognition.
- **Scenario 7: Explanation or playback failure**
    - **Given** explanation generation or speech playback fails
    - **When** the failure is shown
    - **Then** the original post remains available and I can retry the failed action. If an explanation is unavailable but the post has a caption, the listening view can still offer the original caption as speech.
- **Scenario 8: Explicit feed refresh**
    - **Given** I am at the top of the feed and no other refresh is active
    - **When** I pull down or use the feed refresh action
    - **Then** a visible indicator remains until the request completes, and the feed retrieves recent posts. Another refresh does not start concurrently. If the pull-to-refresh request fails, the existing posts remain visible, the indicator stops, and the app reports the failure so I can retry.
- **Scenario 9: Browse multiple photos without distortion**
    - **Given** a post has several photos with different proportions
    - **When** I swipe, choose a thumbnail, use Previous/Next, or open a photo for a larger view
    - **Then** I can navigate in publication order and identify the current photo number. The detail/full-view image keeps its original proportions; feed covers are separate cropped previews. Thumbnail crops are previews and do not change the stored photo.
- **Scenario 10: Get guided help**
    - **Given** I first open the elderly feed or select **도움말**
    - **When** I follow or dismiss the guide
    - **Then** Android highlights actual reading, writing, reply, and question controls as they become available. Sample hints stay out of the draft fields. Spoken hints can be muted and use the selected reading voice when available. First visits to **오늘 하루** and **가족 추억** also guide the user through relevant controls. Web offers local practice, with a reply lesson when another member’s post is available.

**Notes:**

Relationship labels derive from the confirmed person graph. The question sheet stays tied to the post it opened from.

A presentation photo captioned “오늘 발표 끝 ㅋㅋ” supports saying the author finished a presentation. It does not establish that they won an award or received a good evaluation. These are meaning-based criteria, not exact required sentences. Generated-output correctness still requires evaluation.

</details>

#### User Story 4: Write and read family comments

**As a** family member, **I want** to write a comment or draft one by speaking, review and correct a prepared voice comment before sending it, and read comments from relatives, **so that** I can participate in family conversations using the input method I prefer.

<details>
<summary>Acceptance criteria (11 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Publish a typed comment**
    - **Given** I am viewing a post and have entered a non-empty comment of at most 2,000 characters
    - **When** I confirm sending it
    - **Then** it appears under that post with my name and supported relationship, and every member of the room can see it after loading the post. The composer stays above the keyboard and retains typed text if sending fails.
- **Scenario 2: Start and complete recording**
    - **Given** I open Android voice reply and its recording screen is idle
    - **When** I choose **말하기 시작** and grant microphone access if needed
    - **Then** recording starts with a 60-second limit. The same control finishes capture and prepares a draft. Reaching the limit stops capture and leaves a separate action to check the recording. Denied permission leaves a recoverable state.

- **Scenario 3: Review and edit before publication**
    - **Given** speech processing succeeds on Android
    - **When** the review screen or inline reply opens
    - **Then** I can edit the prepared comment and add emoji before sending. The dedicated review screen also shows my recognized speech and the source post. Where a preview is offered, it plays the text currently in the field. The reply stays unpublished until I send it.
- **Scenario 4: Preserve intent**
    - **Given** the recording expresses a particular intention
    - **When** the comment is prepared
    - **Then** names, negation, conditions, dates, and quantities retain their meaning. A delivery instruction such as “tell him” may be removed without changing the message.
- **Scenario 5: Publish the reviewed draft**
    - **Given** I have reviewed the prepared comment
    - **When** I choose “가족에게 보내기”
    - **Then** the comment is published under the original post with my identity and exactly the reviewed text, including any emoji I added. A successful result is shown. Repeated submission of the same voice draft returns the same published comment.
- **Scenario 6: Speak again or cancel**
    - **Given** a voice draft is ready
    - **When** I choose Speak again or leave without sending
    - **Then** the draft stays unpublished. **다시 말하기** lets me replace the recording. Leaving the review without sending exits without posting it.
- **Scenario 7: No usable speech or failed recording**
    - **Given** microphone access is denied, recording fails, or speech cannot be recognized within the supported input limit
    - **When** I attempt to prepare a reply
    - **Then** the app explains that I need to check microphone access or speak again and does not publish an empty comment.
- **Scenario 8: Processing or publication failure**
    - **Given** transcription, comment preparation, or publication fails
    - **When** the result is shown
    - **Then** the app shows an error and lets me recover. If publication fails after submission, the retry uses the same reviewed text, including my edits.
- **Scenario 9: Shared visibility and ordering**
    - **Given** comments have been published
    - **When** any member of the room opens or revisits the post
    - **Then** the published comments appear below that post in oldest-to-newest order with author information. Unconfirmed voice drafts are absent. Comments are not private messages to the post author.
- **Scenario 10: Room boundary**
    - **Given** a person is not a member of this room
    - **When** they attempt to access its posts, photos, comments, or voice drafts
    - **Then** the content is unavailable to that person. A member cannot send another member’s unconfirmed draft.
- **Scenario 11: Confirmed comment feedback**
    - **Given** I have sent a typed comment or confirmed a reviewed voice comment
    - **When** the service confirms publication
    - **Then** Android shows confirmation after the server acknowledges the send. The standard comment sheet confirms in place. The inline **댓글을 남겼어요** notice fades after about three seconds. A failed send keeps the entered text available and shows an error.

**Notes:**

“대협이 고생했다고 전해줘” may become “대협아 수고 많았다”; “올 수 있으면 와” must not become “꼭 와”. Exact phrasing may vary while meaning stays intact. The current flow publishes text, not the original recording. Android allows the prepared reply to be edited before sending. The dedicated review shows the original transcription separately. Web ordinary replies permit correction of the transcription before requesting a rewrite, then require review/confirmation of the final draft. Browser recording has a two-minute/5 MiB boundary; the 60-second criteria above describe Android. Recognized speech used for preparation is limited to 2,000 characters. Typed comments and text/photo uploads do not yet have the same confirmed duplicate-prevention behavior as a repeated send of one voice draft.

</details>

#### User Story 5: Read or listen to the nightly Daily Digest

**As a** family member, **I want** a Daily Digest to be prepared at my room’s daily time, **so that** I can catch up on family updates without opening every post.

<details>
<summary>Acceptance criteria (11 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Set the daily time**
    - **Given** I am creating a room or am its creator
    - **When** I accept the default time or select another time
    - **Then** its Daily Digest time is saved. The default is 21:00 in Korea Standard Time (UTC+09:00); members other than the creator cannot change it.
- **Scenario 2: Scheduled generation**
    - **Given** the service is available and the collection interval contains posts
    - **When** the saved daily time arrives
    - **Then** a Digest is prepared without requiring a member to open the app. Before that time the app shows a not-yet-ready state; preparation does not begin early. Delivery latency is not guaranteed to be zero.
- **Scenario 3: Correct collection interval**
    - **Given** posts occur before, at, and after the cutoff
    - **When** the Digest is generated
    - **Then** it includes posts at or after the preceding interval’s end and strictly before this cutoff. If there is no previous-day interval, it starts at the previous day’s configured cutoff. Posts at or after the new cutoff belong to a later interval. Comments, daily questions and their answers do not contribute to the Digest.
- **Scenario 4: Date and midnight**
    - **Given** a room is set to 00:00
    - **When** generation takes place at midnight on October 6
    - **Then** the result is listed under October 6, even when its posts were published on October 5. Selecting October 5 must not show that October 6 Digest.
- **Scenario 5: Read, listen, and open source posts**
    - **Given** a Digest is ready
    - **When** I select its date
    - **Then** I can read the summary, view available photos from eligible posts, start/stop/restart speech playback, and open a source post from its photo. Text-only posts can contribute to the summary without supplying a photo. It contains one shared event paragraph per author, with current author names and viewer-relative relationship prefixes. These labels vary by viewer without changing the underlying events; text-only source posts remain openable using their source tiles.
- **Scenario 6: Preserve attribution and facts**
    - **Given** eligible posts have distinct authors and annotated facts
    - **When** their Digest is generated
    - **Then** it does not invent activities, transfer facts between authors or mix photos from independent posts. Text-only posts keep their own attribution. Photos outside the interval are not presented as sources.
- **Scenario 7: No updates, processing, or failure**
    - **Given** the selected interval is empty, still being processed, or failed
    - **When** I view its date
    - **Then** the app distinguishes no new updates, preparing, and failed states. An empty interval does not generate fictional news; processing provides a way to check again; failure provides a generation retry action.
- **Scenario 8: Repeated viewing and retry**
    - **Given** a Digest is complete or its generation failed
    - **When** I revisit the date or explicitly retry the failed generation
    - **Then** revisiting does not replace a completed summary, and retry uses the failed result’s original source interval rather than silently changing its contents.
- **Scenario 9: Change the time after an empty result**
    - **Given** today’s interval has already produced no updates
    - **When** the creator moves today’s cutoff later
    - **Then** the extended interval is checked once the new time is due, allowing newly eligible posts to be summarized. Completed non-empty Digests and empty results for past dates are not overwritten by this change.
- **Scenario 10: Refresh and recover an overdue result**
    - **Given** a Digest finishes after I opened the screen or the current date changes
    - **When** I reopen the view or select the relevant date
    - **Then** I can retrieve its current state. Digest refresh and date selection are explicit. An overdue result can also be prepared when its date is requested, and an early request cannot generate it before the cutoff.
- **Scenario 11: Change dates in elderly mode**
    - **Given** I am viewing Day or its written story on elderly Android
    - **When** I choose Previous or Next, or select a date from the written story’s calendar
    - **Then** day-step controls change the date in the current view. Next cannot go beyond today. Selecting a date in the story calendar keeps me in the written story for that date.

**Notes:**

The daily time can be set outside evening hours for testing or family preference. “Nightly” describes the default use case, not a restriction on valid times. Daily is the only committed period. Skipped-date coverage, automatic refresh, and broader schedule-change behavior remain review items rather than guarantees of gap-free historical backfill.

In elderly Android mode, the Day preview shows the selected date’s photos or text-only tiles above the read and listen actions. The preview can show news from the selected Korean calendar day while the Digest is being prepared. The completed story’s sources follow the configured cutoff interval.

</details>

#### User Story 6: Manage my account and return to my family

**As a** family member, **I want** to sign in with my own account and update my displayed name or password, **so that** I can return to the same family identity and keep my account information current.

<details>
<summary>Acceptance criteria (13 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Register a personal account**
    - **Given** I have no account
    - **When** I submit a unique valid username, a displayed name of 1-40 characters, a valid account password, and my relationship-wording preference
    - **Then** an account is created and I can proceed to family setup. A duplicate username or missing/invalid input is rejected without claiming registration succeeded.
- **Scenario 2: Use the current password policy**
    - **Given** I am registering or changing my personal password
    - **When** I submit a password that is shorter than 10 or longer than 128 characters, lacks a digit, contains only numbers, is commonly used, or is too similar to my username/name under the current policy
    - **Then** the request is rejected with inline guidance for the affected password field and the failed rules. A failed change preserves the stored name and password.
- **Scenario 3: Sign in on this or another device**
    - **Given** my account and membership already exist and the same service is reachable
    - **When** I submit the correct username and personal password
    - **Then** I sign in as the same account and reach the family confirmed by the service without rejoining or claiming another family position. Wrong credentials do not expose family content.
- **Scenario 4: Recover from an expired session**
    - **Given** a saved session has expired or been invalidated
    - **When** I request protected content
    - **Then** the app stops using that session and opens login with a re-login explanation. Correct credentials restore my existing account and membership; the old session remains invalid.
- **Scenario 5: Update my displayed name**
    - **Given** I am signed in and open Edit account
    - **When** I save a non-blank displayed name of at most 40 characters without requesting a password change
    - **Then** the name is saved under the same account and membership and is used when family data is next loaded. Previously generated wording containing the old name is invalidated for regeneration. The username remains read-only.
- **Scenario 6: Change my personal password**
    - **Given** I know the current password and supply a valid new password
    - **When** I save the change
    - **Then** the password is updated, this device retains the replacement session, and prior sessions on other devices become invalid. Those devices must log in again using the new password.
- **Scenario 7: Reject an incomplete or incorrect profile change**
    - **Given** a name is invalid, only one password field is supplied, the current password is wrong, or the new password fails validation
    - **When** I attempt to save
    - **Then** the app or service explains the problem, leaves the stored account data unchanged, and lets me correct the form. It does not silently weaken the password rules or claim success.
- **Scenario 8: Choose a saved account**
    - **Given** more than one account has been signed in on this device
    - **When** I choose an account from this device's account list
    - **Then** the app uses that account's session and validates its saved room or offers room selection before opening a feed. This does not create another membership. Family-room selection within that account is the separate User Story 1 flow.
- **Scenario 9: Log out**
    - **Given** I am signed in
    - **When** I choose Log out and the service confirms it
    - **Then** the current session is revoked, its saved account entry is removed from this device, and the welcome screen opens. The account, family membership, and published content are preserved.
- **Scenario 10: Select and preview a reading voice**
    - **Given** registration or account settings offers configured reading voices
    - **When** I preview an available sample and save my choice
    - **Then** subsequent generated speech uses that account preference. Available samples are preloaded and cached when possible. Changing selection or leaving cancels stale playback. An unset or removed preference uses the configured default.
- **Scenario 11: Confirm registration password**
    - **Given** I enter a password and confirmation during registration
    - **When** the values differ or confirmation is missing
    - **Then** the client identifies the problem without submitting a successful registration; correcting the fields allows normal validation.
- **Scenario 12: Choose a screen mode**
    - **Given** I am registering or using settings
    - **When** I choose the standard or elderly screen
    - **Then** the client remembers my choice for this account locally and uses the corresponding feed and navigation. Elderly Android shows **소식**, **오늘 하루**, and **가족 추억** tabs and a dedicated **도움말** button.
- **Scenario 13: Return to the tab that opened Settings**
    - **Given** I opened Settings from News, Day, or Family Memories on Android
    - **When** I go back without changing account or family room
    - **Then** the app returns to the originating tab. It keeps the selected Day date or the Family Memories search state where available. Room selection exceptions are listed in Appendix A.

**Notes:**

A personal password is different from the shared family invitation password. Registration confirms the password before submission and can offer optional reading-voice selection/preview; existing accounts can change voice from account settings. Unavailable previews must not appear playable, and a removed voice preference uses the default. Changing voice does not publish a post or comment. Lost-password reset, username changes, relationship-position correction, and changing the account's relationship-wording preference after registration are outside the current baseline. Signing in again on another device is supported; transferring an unsent draft or a device-specific larger-text preference is not promised. Changing the debug service address clears saved account sessions and requires login to the selected service.

</details>

#### User Story 7: Ask about the current family post

**As a** family member, **I want** to ask a private question about a selected post, **so that** I can understand expressions, photos, or family context.

<details>
<summary>Acceptance criteria (6 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Open a contextual question**
    - **Given** I am viewing a family post
    - **When** I open its question control or choose the contextual question from the standard-mode assistant
    - **Then** I can ask about that specific post. Elderly mode offers the question action from the post. Web detail offers a question field for the post. The app waits for explicit submission and keeps family replies separate.
- **Scenario 2: Submit and follow up**
    - **Given** a non-blank question of at most 1,000 characters
    - **When** I submit it
    - **Then** pending feedback prevents duplicate sends and a successful answer appears with the dialogue. Bounded previous dialogue can inform follow-up answers; the captured post remains the target even if other UI context changes.
- **Scenario 3: Explain meaning with evidence**
    - **Given** a question about the post or related family facts
    - **When** the answer is generated
    - **Then** it explains relevant slang/jokes/photo context, uses family records when needed, preserves author/time/conditions and does not invent identities or events. If evidence is insufficient, it communicates that uncertainty.
- **Scenario 4: Failure, close and no publication**
    - **Given** a question draft, a failed request or an open conversation
    - **When** failure is reported or I close/navigate away
    - **Then** errors retain the correctable draft while open, closing dismisses pending presentation and stale results do not repaint another screen. No family post/comment is created.
- **Scenario 5: Current-post controls in standard mode**
    - **Given** the standard-mode assistant is showing contextual actions
    - **When** I scroll to another post or move the mascot
    - **Then** scrolling updates the contextual target and closes the menu. Moving the mascot alone keeps the post target. Family Memories searches the selected room.
- **Scenario 6: Revisit web questions**
    - **Given** I previously asked about a post in a desktop browser with local storage available
    - **When** I revisit that post in the same browser, account, and family room
    - **Then** recent questions and answers for that post are available from its local history. Logout clears the account’s local history.

</details>

#### User Story 8: Find family memories and open their sources

**As a** family member, **I want** to ask about past family updates and inspect the original posts behind an answer, **so that** I can recall events and check their source.

<details>
<summary>Acceptance criteria (8 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Search the selected family**
    - **Given** I have selected a room and open **추억** in standard Android, **가족 추억** in elderly Android, or Family Memories on the web
    - **When** I submit a non-blank question of at most 1,000 characters
    - **Then** a visible pending state leads to an answer grounded in that family's organized records.
- **Scenario 2: Inspect supporting posts**
    - **Given** the answer cites original news posts
    - **When** its result is displayed
    - **Then** ordered, deduplicated source cards show real author/date/caption/photo information and can open normal detail/photos/comments. Only existing posts in the searched room are resolved; unknown generated IDs or graph registry records do not fabricate cards.
- **Scenario 3: Return to Android search state**
    - **Given** an answer, question draft, evidence and scroll position
    - **When** I open a source detail and return, including after activity recreation
    - **Then** that state is restored within the same account/server/room. Selecting another account or room does not expose the previous search state.
- **Scenario 4: No records or no source cards**
    - **Given** no matching memory or no displayable original posts
    - **When** the request completes
    - **Then** the view distinguishes an honest no-records/no-source result from a loading failure. It does not add unrelated feed posts as apparent evidence. A notice explains AI mistakes and that new posts may still be organizing.
- **Scenario 5: Partial evidence or older service response**
    - **Given** a source is missing/inaccessible, temporarily unavailable, or a compatible older service returns only retrieved provenance
    - **When** the client builds the evidence list
    - **Then** missing/forbidden posts are omitted and temporary failures keep the answer with retry guidance. Older provenance resolves only authenticated exact post references and is treated as retrieved evidence; an explicit empty source list does not trigger uncited fallback.
- **Scenario 6: Retry and privacy**
    - **Given** search fails, my session expires or I navigate away
    - **When** the result is handled
    - **Then** a failed open search keeps its question and allows retry/re-login, navigation discards stale callbacks, and no unauthorized original text/photos are disclosed. A multi-room account's search in A cannot display B evidence simply because it also belongs to B.
- **Scenario 7: Dismiss the Android keyboard**
    - **Given** my question is in the input field and the keyboard is open
    - **When** I choose **키보드 닫기**
    - **Then** the keyboard closes and the question remains in the input. Closing the keyboard does not submit a search.
- **Scenario 8: Reopen a recent web search**
    - **Given** I previously ran a search in a desktop browser with local storage available
    - **When** I choose a recent question in the same browser, account, and family room
    - **Then** the browser shows the saved answer and locally retained source cards without repeating the search. Logout clears this account’s recent searches on that browser.

</details>

#### User Story 9: Participate in daily family conversation

**As a** family member, **I want** a small daily question, editable personal answers and shared discussion, **so that** I can start a conversation even without news or photos to post.

<details>
<summary>Acceptance criteria (12 checks)</summary>

**Acceptance Criteria:**

- **Scenario 1: Open today's question**
    - **Given** I open a room's feed on a Korean calendar day
    - **When** its question preview is loaded/opened
    - **Then** the actual title leads to that room/day's question. A single question is created on first access without AI generation or a separate scheduling process; reopening does not duplicate it.
- **Scenario 2: Read without answering**
    - **Given** I have not participated
    - **When** I open the question
    - **Then** I can read existing family answers/comments without submitting my own. Opening clears its local unread dot; my own answers/comments do not create new unread activity for me.
- **Scenario 3: Choice and weather**
    - **Given** a choice or mood-weather prompt
    - **When** I choose an offered option, optionally add a reason and save
    - **Then** one answer is stored under my identity. **기타** reveals a required custom value of at most 100 characters, kept separately from the optional reason; empty custom content cannot be submitted as a valid answer.
- **Scenario 4: Short text and tiers**
    - **Given** a text or tier prompt
    - **When** I enter non-blank text, or grade every listed item S/A/B/C, and save
    - **Then** the answer is validated and stored; explanation/reason text is at most 1,000 characters. Missing required text or incomplete tiers remains correctable.
- **Scenario 5: Review voice answer input**
    - **Given** I choose voice input for an answer/comment
    - **When** recording/transcription succeeds
    - **Then** recognized text returns to its editable field without sending. I may correct it before explicitly saving the answer or sending the shared comment. Cancelling does not replace a saved answer.
- **Scenario 6: Edit my answer**
    - **Given** I already answered
    - **When** I choose Edit and save a new valid response
    - **Then** the existing answer is updated and others’ answers stay unchanged. Choice and weather options keep my selection marked. Shared discussion stays with the question.
- **Scenario 7: Preserve unsent Android work**
    - **Given** I have unsent choices/custom text/reason/tiers/comment
    - **When** I close/reopen the same question or return from another feature
    - **Then** its draft is restored for the same account/server/room/question and the feed reading position can be retained. Today's question is resolved before restoration, so yesterday's draft cannot appear as today's answer. Failure retains a correctable draft without false success.
- **Scenario 8: Discuss and revisit**
    - **Given** today's or a past question
    - **When** I open shared comments/history or select my past answer for editing
    - **Then** text/voice discussion uses that question's comments, history loads additional dates as needed, and past answers stay readable/editable. Discussing never automatically changes my saved answer.
- **Scenario 9: Keep conversation separate from news**
    - **Given** question posts, answers and discussion exist
    - **When** I browse the news feed, a Digest or family memories
    - **Then** question activity does not occupy news slots, appear as ordinary memory evidence, or contribute to Digest/post-memory construction.
- **Scenario 10: Concurrent publication and room isolation**
    - **Given** simultaneous first access or members from other rooms
    - **When** they load or modify questions
    - **Then** the room/day still has one question and each member one answer; a conflict can report retry without an orphan publication. Only room members can read/discuss/answer, and one member cannot overwrite another's answer.
- **Scenario 11: Confirm a saved answer on Android**
    - **Given** I submit an answer from the editor
    - **When** the service confirms the save
    - **Then** the editor closes and shows **답변을 남겼어요** with the saved answer. **수정** reopens the editor with the saved content. If saving fails, the editor keeps the draft and shows an error.
- **Scenario 12: Confirm a posted question comment on Android**
    - **Given** I submit a comment on a question
    - **When** the service confirms the send
    - **Then** the comment appears in the discussion and **댓글을 남겼어요** fades after about three seconds. If sending fails, the composer keeps the draft and shows an error.

**Notes:**

Question definitions come from a curated rotation or editorial date override. Published title/options remain stable. Draft restoration is local to the matching question context. Android alerts for question activity and unanswered prompts follow Story 10.

</details>

#### User Story 10: Receive family activity and daily question notifications on Android

**As an** Android member, **I want** notifications for family activity and unanswered daily questions, **so that** I can open the relevant conversation when I return to the app.

<details>
<summary>Acceptance criteria (3 checks)</summary>

- **Scenario 1: Receive family activity**
    - **Given** notifications are allowed for my active Android account and delivery is configured
    - **When** another member publishes news, comments on my news post, first answers a daily question or comments on a question
    - **Then** I can receive an alert with the actor's relationship from my perspective. Other members' news comments notify only the post author. My own activity, edits to answers and unsent voice drafts stay silent.
- **Scenario 2: Receive a daily question reminder**
    - **Given** I have an unanswered question in a joined room
    - **When** the service checks at 20:00 KST or catches up within that hour
    - **Then** at most one reminder is queued per installation and question. Answering before delivery makes it ineligible. Reminders expire at Korean midnight.
- **Scenario 3: Open and manage notifications**
    - **Given** a notification belongs to my current account
    - **When** I tap it
    - **Then** the app verifies the destination and opens the related post, its comments or the exact question, including in another joined room. Android provides separate settings for family activity and reminders. Account switches clear displayed notifications and prevent old-account alerts from opening protected content.

</details>

#### User Story 11: Report a problem on Android

**As an** Android user, **I want** to report a problem from the app, **so that** the team can investigate it even when I cannot sign in.

<details>
<summary>Acceptance criteria (4 checks)</summary>

**Acceptance Criteria**

- **Open and describe the problem.** Given I am on the sign-in screen, in Settings, or on a screen that offers a report action, when I choose the problem-report action, then I can open a report form and enter a description. A blank or over-2,000-character description cannot be submitted successfully.
- **Choose whether to attach the current screen.** Given a screenshot is available, when I open the form, then the screenshot option is off by default. The attachment is sent only if I select the option.
- **Send and confirm.** Given the service accepts a valid report, when I send it, then the app closes the form and confirms that the report was sent. I can submit from the sign-in screen without an active session.
- **Recover from failure.** Given sending fails, when the error is shown, then the form keeps my description and lets me retry.

</details>

### 5.4 Additional Features and Enhancements

These changes are in the [final submission](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/01c82a14250c06583aaf77eec8305f3321e19006). [Appendix B](#final-submission-regression-checks) lists the checks for them. The [release report](Release-Readiness-Report#7-beta-feedback-and-follow-up) tracks what still needs verification on distributed builds.

| Area | What the user sees | Related stories |
| --- | --- | --- |
| Comment counts | In standard mode on Android and web, the feed icon shows no badge for zero comments, the count for 1–99 and **99+** above 99. Opening the comments shows the full count. | 3, 4 |
| Comment authors | Post and daily question comments show the author above the message, with a relationship label where applicable. Android elderly mode uses larger author text. | 4, 9 |
| Spoken Daily Digest | Each paragraph starts by identifying the author. A reader hears **내 소식이에요.** for their own news, **손녀 정아의 소식이에요.** for a known relationship, or the name alone when no specific relationship is available. The screen keeps the written author label. | 5 |
| Android navigation | Settings describes larger text and buttons and the Listen and Comment actions on each post. Day and Family Memories remain separate tabs. | 3, 5, 8 |
| Web voice replies | In either screen mode, the member can compare the recognized speech with the prepared reply, edit the reply or add emoji, and send the reviewed text explicitly. | 4 |
| Web problem reports | Members can report a problem before signing in or from supported error screens. The report includes a description and diagnostic context such as the browser and screen name. Web reports contain no screenshot. | 11, extended to web |

## 6. Non-functional Requirements

These are **targets**. See [Testing Documentation](Testing-Documentation) for test outcomes and the [Release Readiness Report](Release-Readiness-Report) for beta evidence. The Android targets apply to the reference device. The team still needs to agree on latency limits for desktop web, post questions and memory search.

| Selected target | Acceptance threshold |
| --- | --- |
| Independent use | At least 4 of 5 adults aged 60+ listen, review and send within 3 minutes without typing or help after setup. |
| Room privacy | No protected content disclosed in 50 unauthorized attempts. |
| Response time | At least 19 of 20 trials meet the [limit for each operation](#64-operation-specific-latency-limits) at each load level. |
| Android stability | Fewer than 1% of [eligible Crashlytics sessions](#65-beta-telemetry-and-anr-target) have an ANR. |

### 6.1 Measurement conditions

<details>
<summary>Device, network, family workload and timing rules</summary>

| Condition | Defined workload or measurement rule |
| --- | --- |
| Reference device | A physical Android 12-or-later phone with 4 GiB RAM. Android 8.0-or-later remains the supported functional range; these performance targets apply to the reference device. Record the model, OS, and app build. Emulator results are reported separately. |
| Service resources | A backend host allocated 2 CPU cores and 4 GiB RAM. Record the service build, hosting location, and external-service configuration. Start the app and service before timed trials; startup is measured separately. |
| Network | At least 20 Mbps download and 10 Mbps upload, with device-to-service round-trip time at most 100 ms before each batch. Include the tunnel and external processing in elapsed time. Record conditions before and after testing. |
| Family workload | Five active users in total across three rooms; each room contains 100 posts and 200 comments. Standard latency inputs use photos at most 2 MiB and captions at most 200 characters; speech is 5-15 seconds and produces at most 200 recognized characters. Test high-byte-size, 48-50MP, 100-million-pixel-boundary and five-photo inputs separately; there is no longer a 10/30 MiB application byte boundary. |
| Timing rule | Run 20 trials for each latency target and each applicable load level: one user and five concurrent users. Each concurrent batch starts five operations within a 1-second window. The 95th percentile is the 19th value after sorting 20 durations; at least 19 of 20 must meet the target. |
| Trial accounting | Include the first uncached request and its upload/download time. Test uncached and cached speech separately. A failed, timed-out, or incorrect result counts as exceeding the latency target. Record outages separately, but do not remove failed trials from a started batch. |
| Time boundaries | Measure from the stated user action to the complete visible result or audible playback. Voice processing starts after the user finishes recording; it includes upload, transcription, and comment preparation. Digest timing starts at the saved cutoff and includes scheduling delay. |
| Units | MiB and GiB use powers of 1,024. Seconds and milliseconds are elapsed wall-clock time; dp and sp are Android layout and text-size units. |

</details>

### 6.2 Acceptance targets

<details>
<summary>NFR-01 · Meaning preservation</summary>

**Target**

In 30 annotated outputs, preserve 100% of names, author attribution, supported kinship, negation, conditions, dates, and quantities; add 0 unsupported factual claims. Retain at least 95% of the remaining annotated meaning units across the set.

**Verification**

Use 10 post explanations, 10 prepared voice comments, and 10 Digests. Annotate required facts and intent before generation. Two reviewers independently assess outputs and resolve disagreements against the source. Different wording is acceptable.

</details>

<details>
<summary>NFR-02 · Accessible interaction</summary>

**Target**

Body text is at least 18sp in standard mode and 24sp in large-text mode. Primary touch targets are at least 64 × 64dp; listening and recording actions are at least 76dp high. Other actionable targets are at least 48 × 48dp. Body-text contrast is at least 4.5:1 ([W3C contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)). At least 4 of 5 users aged 60 or older complete the listen-review-send task within 3 minutes without typing or facilitator help after setup.

**Verification**

Inspect all interactive screens in both text modes. Evaluate the user task with one family post and a spoken reply of at most 15 seconds under section 6.1 conditions. Start timing when the user opens the post; stop when the published comment is shown. Retain the selected text mode through 10 app restarts.

</details>

<details>
<summary>NFR-03 · Response time</summary>

**Target**

Meet the operation-specific 95th-percentile limits in section 6.4. Show local button/recording feedback within 200 ms and a processing indicator within 500 ms for a waiting action.

**Verification**

Measure both one-user and five-user workloads under section 6.1. Record start/end events and whether the result is correct. Frame or screen recordings verify feedback timing independently of network timing.

</details>

<details>
<summary>NFR-04 · Private family content</summary>

**Target**

Disclose 0 protected posts, images, comments, Digests, drafts, daily answers/discussion, or memory evidence to a non-member, another room’s member, or an invalid/expired session in 50 unauthorized attempts. Publish 0 drafts submitted by anyone other than their author.

**Verification**

Distribute attempts across these protected content types, the three unauthorized identities and draft/answer ownership. Also query room A as a member of both A and B and require A-only memory evidence. Public valid-invitation setup and public voice previews are separate from protected content. A rejected request must return no protected text or media bytes. Valid invitation lookup may reveal setup information, but must not reveal protected content.

</details>

<details>
<summary>NFR-05 · Failure feedback and recovery</summary>

**Target**

Show an error and a usable retry/return action within 1 second of detecting a failure. Resolve or report ordinary data requests within 30 seconds and foreground AI/speech requests within 90 seconds. A Digest still incomplete 180 seconds after its cutoff must show a failed/retry state rather than remain indefinitely preparing.

**Verification**

Inject network loss, microphone denial, camera denial, invalid input, external-service failure, and failed publication. Test each class 5 times. All 30 cases must avoid false success and provide a recovery or return action. Timeouts release blocked foreground controls.

</details>

<details>
<summary>NFR-06 · Persistence and sessions</summary>

**Target**

Preserve 100% of 20 confirmed posts, 20 confirmed comments, 3 completed Digests, and the saved account identity/membership through 10 app restarts and 3 service restarts with the same persistent storage. Sessions remain valid for 30 days from issue and grant 0 protected access after expiry. Sending one reviewed voice draft 10 times creates exactly 1 comment.

**Verification**

Compare IDs and content before and after restarts. Use controlled time to check just before and at expiry. Re-login to the same persistent service must restore the account and membership, including on another device. Clearing app data does not retain local drafts/preferences, and service-storage loss remains outside this guarantee. Verify that password changes revoke prior sessions and rejected profile changes leave stored data unchanged.

</details>

<details>
<summary>NFR-07 · Korean speech usability</summary>

**Target**

Aggregate STT character error rate is at most 15% across 30 real Korean recordings of 5-15 seconds. At least 4 of 5 listeners aged 60 or older correctly answer both an author question and an event question after hearing each of 5 TTS samples. No voice comment is published before confirmation.

**Verification**

Use at least 5 speakers, including at least 3 aged 60 or older, in a quiet room with the phone 20-40 cm away. Include names, numbers, dates, pauses, negation, and conditions. Character error rate is total insertions, deletions, and substitutions divided by total reference characters after normalizing Korean composition and removing spaces/punctuation. Correct critical details are also required by NFR-01. Synthetic samples do not substitute for these recordings.

</details>

<details>
<summary>NFR-08 · Recording privacy</summary>

**Target**

Publish 0 unconfirmed recordings or drafts. Persist 0 incoming raw-audio files in the app service. Remove on-device temporary reply recordings within 60 seconds of successful sending, cancellation, replacement, or screen exit. Display the external-processing notice before the first recording submission on a device.

**Verification**

Exercise each cleanup trigger 5 times, check temporary storage after 60 seconds, and inspect service storage after 20 submissions. Preserve a local recording during a recoverable processing failure until the user retries or exits. Draft-text and generated-audio retention periods remain a separate policy decision.

</details>

<details>
<summary>NFR-09 · Concurrent use and reliability</summary>

**Target**

Support 5 concurrent members across 3 rooms for a 30-minute mixed-use session with 0 app crashes, service crashes, or Android not-responding incidents. At least 99 of 100 valid non-AI operations and 19 of 20 AI workflows complete correctly. Meet section 6.4 latency limits at this load.

**Verification**

Mix room lookup, feed/comment reads, photo uploads, text comments, spoken updates, voice comments, and Digest viewing. Include simultaneous publication and privacy checks. Use newly supplied media and speech. Record all failures and partial completions; do not count prepared sample responses as AI success.

</details>

<details>
<summary>NFR-10 · Memory and temporary storage</summary>

**Target**

Android app total proportional set size (PSS) is at most 256 MiB ([Android memory diagnostics](https://developer.android.com/tools/dumpsys#meminfo)). Combined backend and Digest-worker resident memory (RSS) is at most 1 GiB. App-owned temporary photo/audio storage is at most 50 MiB. After 20 repeated compose-listen-reply cycles, idle app PSS is no more than 20 MiB above the warmed-up baseline.

**Verification**

Sample memory and temporary-storage usage every second during the 30-minute workload and maximum-size input checks. Also browse a feed of 30 posts with five photos each, including wide and tall images; inspect initial loading, thumbnail sizing, scrolling, navigation away, and queued work for off-screen views. Images that leave the visible area must not retain unbounded display allocations. Emulator/mock-service results are diagnostic evidence and do not establish the physical-device target. Warm up with 3 complete cycles before the growth check; compare 60-second idle medians before and after 20 cycles. Count only the app process for PSS and service/worker processes for RSS; exclude the OS, external camera app, and external AI infrastructure. This does not cap permanent family media stored on the service.

</details>

### 6.3 Consistency and evidence invariants

| Invariant | Acceptance check |
| --- | --- |
| Room context | Switch A -> B with unsent post/question/memory state; no A draft is published in B. A user joined to both rooms receives only A evidence for an A memory search. |
| Family-tree transaction | Competing stale/occupied joins create no partial people/edges/membership; a valid retry claims one person once, without blocking another room membership. |
| Daily publication/answer | Concurrent first access creates one room/day question and no orphan post; repeated saves maintain one answer per member. Read-before-answer and voice-draft non-publication stay intact. |
| Evidence integrity | Every displayed source is an existing authorized news post resolved from allowed provenance; unknown citations are discarded, explicit empty evidence stays empty and daily question posts are excluded. |
| Digest attribution | One paragraph per author; independent posts keep photo/text boundaries; viewer labels change without assigning another author's events to that viewer. |
| Notification routing | Deliver one queued event per eligible installation. Verify that account switching, membership loss and an answer before reminder delivery suppress stale alerts. |

Current transport timeouts can exceed the earlier NFR-05 90-second goal (history/browser requests allow 150 seconds), and some standard feed text is below NFR-02's 18sp target. These remain explicit implementation/validation gaps. No physical-phone, older-adult, browser performance or live AI quality pass is inferred from code inspection. Browser recording's two-minute limit also needs a separate long-input latency budget; the Android 60-second target below is not reused for it.

### 6.4 Operation-specific latency limits

All limits use the 95th-percentile rule in section 6.1. The photo, explanation, voice, and speech limits cover complete user-visible operations, including required external processing.

| Operation and timing boundary | Input or state | Limit |
| --- | --- | --- |
| Open feed/comments or select an already prepared Digest, to the complete requested text and visible media thumbnails | The family workload in section 6.1; up to 20 currently visible thumbnails totaling at most 2 MiB | 2 seconds |
| Submit valid creation/invitation/join information or a typed comment, to success confirmation | Valid inputs within their functional limits | 2 seconds |
| Upload, to the confirmed new post appearing in the feed | One photo at most 2 MiB and at most 200 text characters | 5 seconds |
| Upload, to confirmed storage | Historical benchmark: one 10 MiB / 20-million-pixel photo and at most 2,000 text characters; these are benchmark dimensions, no longer rejection limits | 15 seconds |
| Open an uncached spoken update, to its explanation being available for reading | One photo at most 2 MiB and at most 200 text characters | 15 seconds |
| Select Listen on a ready explanation, to audible playback starting | At most 300 Korean characters; no existing generated audio | 10 seconds |
| Select Listen, to audible playback starting | Audio already retained on the device | 1 second |
| Select Stop or leave the listening view, to audio stopping | Playback already active | 500 ms |
| Select Finish, to recognized speech and prepared comment being fully shown | Recording at most 15 seconds; recognized text at most 200 characters | 20 seconds |
| Select Finish, to recognized speech and prepared comment being fully shown | Recording at the supported 60-second boundary | 45 seconds |
| Confirm Send, to the published voice comment appearing under the post | Prepared draft already available | 2 seconds |
| Saved cutoff, to a ready Digest being retrievable | At most 20 eligible posts per room; up to 3 rooms reach the cutoff together | 120 seconds |

Reading a ready explanation and listening are separate actions. If Listen is requested before its explanation is ready, the combined explanation-plus-audio-start target is 25 seconds for the standard input. Generation is not included in the 2-second limit for viewing an already prepared Digest. Record end-to-end durations separately for text-only uploads and five-photo uploads, including high-byte-size and 100-million-pixel-boundary photos; their acceptance budgets require team review and must not be inferred from the one-photo limits. Keep the upload/loading result separate from the approximately three-second success animation; measure the confirmation event and the final feed arrival separately.

### 6.5 Beta telemetry and ANR target

Track crashes, app freezes (ANRs), feature use and response times under the [Beta Testing Plan](Testing-Documentation#8-beta-testing-plan).

**The Crashlytics ANR session rate must stay below 1%.** Divide the number of eligible sessions with at least one ANR by all eligible sessions and multiply by 100.

- Count each session once. Include Android 11+ sessions on the designated beta build with Crashlytics collection enabled and a start time in the beta window (KST).
- Report both counts and the percentage. If there are no eligible sessions, report insufficient data.
- The [reference query](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/deploy/telemetry/sql/anr.sql) defaults to the last seven complete Korean calendar days. Set the dates and filter by build before reporting a build-specific rate.

Automatic telemetry records diagnostic fields such as feature, stage, outcome and duration. A problem report includes text the user submits. Only Android supports adding a screenshot, and the user must opt in. Access, retention and deletion policies remain open.

## 7. User Interface Requirements

[Screen reference](#72-screen-specification) · [Navigation](#73-user-triggered-transitions) · [Visual design](#74-visual-and-interaction-consistency) · [Family tree](#75-family-tree-and-relationship-behavior)

### 7.1 Wireframes and transition sequences

Expand a flow to see its screens, actions and recovery paths. The diagrams use English labels for the Korean interface.

<details>
<summary>Flow A · Accounts, rooms and family tree (Stories 1 and 6)</summary>

```mermaid
flowchart TB
  W["Welcome: register / login / Android saved account"] --> A["Account: credentials, name/gender, optional reading voice and elderly screen"]
  A -->|"Valid session"| R["Load joined rooms: restore valid choice / choose sole room / select room"]
  R -->|"Create"| C["Room name, invitation password, Digest time"]
  R -->|"Join another room"| J["Invitation code and password"]
  J -->|"Valid invitation"| T["Pan/zoom tree; select person to add relatives / undo; select unclaimed person"]
  T -->|"Confirm versioned draft"| V["Save additions and claim together; verify selected room"]
  C -->|"Created"| V
  V --> F["Selected family feed"]
  R -->|"Existing room"| F
  F -->|"Room header / change family"| R
  T -.->|"Stale tree / occupied person"| E["No partial save; reload tree"]
  E --> T
  A -.-> X["Validation / login / connection error; correct or retry"]
  R -.-> X
  J -.-> X
  class W,A,R,C,J,T,V,F screen;
  class E,X failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

Create/Join remain available with existing memberships. Room switching resets owned drafts/context, while account selection changes identity. Invalid invitations do not reveal setup data; failed membership checks do not open an unverified feed. Tree changes are local until joining succeeds.

</details>

<details>
<summary>Flow B · Compose, select and publish (User Story 2)</summary>

```mermaid
flowchart TB
    F["Feed<br/>Write an update"]
    C["Composer<br/>Text up to 2,000 characters<br/>Zero to five photos; add or remove<br/>Publish / Back"]
    G["Photo picker<br/>Preview, single/multiple selection<br/>Numbered tap order; Next / Cancel"]
    L["Selection limit<br/>Reject a sixth photo; keep the selected five"]
    K["Camera<br/>Accept a new capture or cancel"]
    T["Record and review editable transcript"]
    V{"Non-blank text<br/>or valid photos?"}
    Q["Waiting<br/>Publication in progress"]
    S["Confirmed success<br/>Joyful-grandchild animation<br/>Upload complete; about three seconds"]
    E["Input error<br/>Correct the open draft"]
    U["Upload failed<br/>Keep text and photos; allow retry"]
    D{"Confirm discard?"}
    F -->|"Write"| C
    C -->|"Choose library photos"| G
    G -->|"Next: append selected photos in order"| C
    G -->|"Cancel: retain earlier draft"| C
    G -.->|"Attempt sixth selection"| L
    L -->|"Deselect or choose another"| G
    C -->|"Take a photo"| K
    K -->|"Accepted: append photo"| C
    K -->|"Cancelled: retain draft"| C
    C -->|"Write by voice"| T
    T -->|"Insert reviewed text"| C
    C -->|"Publish"| V
    V -.->|"Empty, unreadable or over limits"| E
    E -->|"Correct input"| C
    V -->|"Valid text-only or photo post"| Q
    Q -->|"Service confirms storage"| S
    Q -.->|"Request fails"| U
    U -->|"Retry from retained draft"| C
    S -->|"Completion ends"| F
    C -->|"Back"| D
    D -->|"Keep composing"| C
    D -->|"Discard without publishing"| F
    class F,C,G,K,T screen;
    class V,Q,D info;
    class S action;
    class E,L,U failure;
    classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
    classDef action fill:#FAE8DC,stroke:#BE5239,color:#442C30;
    classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
    classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

The composer can publish text alone or attach one to five photos. Gallery and camera additions share the same limit. Upload failure keeps the draft. Successful publication replaces waiting with the joyful animation and completion message before returning to the feed.

</details>

<details>
<summary>Flow C · News cards, original detail and listening (Story 3)</summary>

```mermaid
flowchart TB
  F["Vertical feed: standard caption preview and icon actions, or elderly full captions and inline comments"] -->|"Open post"| D["Detail: full text, relationship, ordered photos and comments"]
  F -->|"Pull refresh"| R["Single refresh indicator"]
  R -->|"Ready"| F
  R -.-> E["Keep existing posts; show retry"]
  D -->|"Photo"| P["Carousel/full viewer: proportions, thumbnails, previous/next"]
  P -->|"Close"| D
  F -->|"Listen on the card or use the standard-mode assistant"| S["Inline explanation / listen / cancel or stop"]
  D --> S
  S -.-> X["Preparing / retry / caption fallback; original remains visible"]
  X -->|"Retry/check"| S
  class F,D,P,S screen;
  class R,E,X info;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
```

Feed covers crop previews. Detail preserves photo proportions. Summary alone does not start speech. Cancel during preparation prevents late playback, and Stop ends active playback. The elderly Help button replays guidance on real controls. On first visits to Today and Family Memories in elderly mode, short walkthroughs point to controls for listening or changing days and for using an example search and its answer.

</details>

<details>
<summary>Flow D · Record, review and send (Story 4)</summary>

```mermaid
flowchart TB
  P["Source post: voice reply"] --> R["Android voice screen: idle"]
  R -->|"Start with permission"| A["Recording"]
  A -->|"Finish"| Q["Transcribe then prepare comment"]
  A -->|"60-second limit"| L["Stopped recording; explicit process action"]
  L --> Q
  Q --> V["Unpublished review: edit prepared text or add emoji; preview where offered; send / speak again"]
  V -->|"Send"| S["Publication waiting"]
  S -->|"Confirmed"| Y["Show saved feedback in the active comment flow"]
  V -->|"Speak again"| R
  V -->|"Leave without sending"| P
  Q -.-> E["Speech/processing error; retry without publication"]
  S -.-> X["Keep reviewed draft; explicit retry"]
  X --> V
  class P,R,A,V,Y screen;
  class Q,L,S,E,X info;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
```

Android members can correct the prepared reply and add emoji before sending. Where the review offers playback, it reads the edited text. A failed send retains the text for retry. The inline **댓글을 남겼어요** notice fades after about three seconds once the server confirms the send. Web capture has a two-minute/5 MiB limit. Members can correct the transcript before rewriting and edit the prepared reply before sending. Daily answer and comment transcription returns to its editable question form.

</details>

<details>
<summary>Flow E · Daily Digest and profile/settings (Stories 1, 5, 6 and 10)</summary>

```mermaid
flowchart TB
  F["Bottom tabs: News / Day / Memories"] -->|"Day tab"| D["Day preview; elderly mode shows photos before story and audio actions"]
  D --> C{"State?"}
  C --> N["Pending: show cutoff / Processing: check again"]
  C --> R["Ready: read/listen; open original post"]
  R -->|"Choose a date in the story calendar"| R
  C --> E["Empty: no updates"]
  C -.-> X["Failed: retry original interval"]
  X --> D
  N -->|"Revisit/check"| D
  F -->|"Settings button"| S["Settings: screen mode, invitation, family tree, room/account switching, owner Digest time, Android notifications"]
  S --> A["Edit name/reading voice; paired passwords; username read-only"]
  A -->|"Valid save / replacement token if needed"| S
  A -.-> B["Rejected change: stored account unchanged"]
  S -->|"Back within the same account and room"| F
  class F,D,R,S,A screen;
  class N,E,X,B info;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef info fill:#F7EDDB,stroke:#68483B,color:#442C30;
```

In Android elderly mode, both Day and the written story offer Previous and Next. The written-story date opens a calendar, and picking a date keeps the written-story view open. A prepared story uses the configured cutoff interval. Back from Settings restores the originating tab within the same account and room, including the selected date or memory state when available. Standard web uses sidebar navigation. Elderly web offers labelled bottom tabs.

</details>

<details>
<summary>Flow F · Post assistant and family memories (Stories 7 and 8)</summary>

```mermaid
flowchart TB
  P["Current post"] -->|"Post question control or standard-mode assistant"| Q["Captured post; question draft; short dialogue"]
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

<details>
<summary>Flow G · Today's question and discussion (Story 9)</summary>

```mermaid
flowchart TB
  F["Feed: fixed question preview / local unread dot"] -->|"Open"| Q["Today's title, family answers, shared comments; no participation gate"]
  Q --> A["Choice/weather + optional reason; text; all S/A/B/C grades"]
  A -->|"Other"| O["Required custom text, separate from reason"]
  O --> A
  A -->|"Voice input"| V["Transcribe into editable draft; nothing sent"]
  V --> A
  A -->|"Explicit save/edit"| S["One saved answer per member; Android closes the editor and confirms the save"]
  S -->|"Edit"| A
  S --> Q
  Q -->|"Shared discussion"| C["Text/voice draft -> explicit comment send"]
  Q -->|"Past questions"| H["Date history; read/edit past answer"]
  A -.-> E["Failure retains draft; reopen only in matching question context"]
  class F,Q,A,O,V,S,C,H screen;
  class E failure;
  classDef screen fill:#FFFFFF,stroke:#EEDFCC,color:#442C30;
  classDef failure fill:#FFEFE1,stroke:#BE5239,color:#442C30;
```

Daily question activity is separate from news, Digests and memory construction. Opening clears the unread marker without forcing participation. On Android, a successful save shows the saved answer and **답변을 남겼어요**. **수정** reopens the editor. A failed save retains the draft for correction. Drafts remain scoped to the same account, room, and question.

</details>

<details>
<summary>Earlier design references</summary>

[earlier interactive WallFrame](https://daehyeopkim.github.io/SWPP_team12/docs/index.html#welcome), [earlier full WallFrame](https://daehyeopkim.github.io/SWPP_team12/docs/wall-frame.svg), and [earlier Figma wireframes](https://www.figma.com/design/LDF288sqKuaDGpU4CYGAfe). These designs predate the current flows. Use the screen specifications below for the final submission.

</details>

### 7.2 Screen specification

| Screen | Inputs/actions and result | Failure/alternative | Stories |
| --- | --- | --- | --- |
| Welcome/account | Register, log in, Android saved accounts. Registration includes name/gender, password confirmation, optional voice preview and elderly mode. | Duplicate username, inline password/confirmation errors, expired session, connection failure. | 6 |
| Room selection | Joined room cards; select, create or join even with existing rooms; verify destination. | No membership; invalid saved room; retry without using unverified content. | 1 |
| Create/invitation | Room name/password/time; code/password lookup; copy code after creation. | Missing/invalid input; later visits cannot retrieve stored password. | 1, 5 |
| Invitation tree | Select a person to add relatives, pan/zoom, fit, undo and confirm. Continue stays below the scrollable tree. | Occupied or incompatible person, child cap, stale version reload. | 1 |
| Feed | Vertical cards, refresh and fixed daily question preview. Standard shows More and icon actions with a comment count when present. Elderly shows full text, labelled actions and inline comments. | Text-only or empty states. Recoverable refresh failure keeps existing posts. | 2-4, 9 |
| Header/profile | The Android main header opens Settings. In elderly mode, **도움말** is available on main screens and post detail. The selected date opens its calendar from the written story. | Calendar-load error preserves the current view. Future dates are disabled. | 1, 3, 5, 6 |
| Composer/picker | Typed text or reviewed voice transcript, append camera/library photos in order, remove, publish or discard. | Sixth/unreadable/over-pixel photo, permissions, transcription or upload failure. Keep correctable draft. | 2 |
| Post/photos/comments | Full text and relationship; carousel/full photo; published comments; compact multiline comment send/voice. | Text-only view, missing photo, empty comments, keyboard/inline send error. | 3, 4 |
| Inline summary/listen | Summary-only or listen, with Cancel during preparation and Stop during playback. | Failed/retry, caption speech fallback, audio failure. | 3 |
| Assistant and guided help | Standard-mode assistant provides contextual actions. Elderly mode uses labelled tabs, guidance from **도움말**, and a post-level question control. | Questions require a selected post. Guidance can be dismissed or muted. | 3, 5, 7, 8 |
| Post question sheet | Captured post/author, short dialogue, multiline question, pending/close. | Empty/too-long input, error retains draft, stale callbacks discarded. | 7 |
| Memory search | Room-scoped question, answer, original sources and detail/back. On Android, **키보드 닫기** keeps the current input without starting a search. | No records/sources, partial source failure, retry/re-login, and same-context Android restoration. | 8 |
| Voice/review | On Android and web, record, review and edit the prepared text, then send or record again. Where available, playback reads the edited reply. | Permission, length, processing or send error. Keep the reviewed text on failure. | 4 |
| Daily question | Read family answers, draft a response, explicitly save or edit, and open shared comments and history. Android closes the editor after a successful save and shows **답변을 남겼어요** with an Edit action. | Invalid input or failed save leaves a correctable draft. | 9 |
| Digest | Elderly Day shows photos above the read/listen actions. Elderly Day and story show Previous/Next. The story calendar opens the selected date in the story. Ready Digests show source cards and introduce each author aloud. | Pending, processing, empty or failed states. Prepared sources use the cutoff interval. | 5 |
| Settings/tree | Screen mode, invitation, tree, room/account switching, owner-only Digest time, and Android notification controls. Back restores the originating tab in the same account and room. | Only the creator changes the Digest time. See Appendix A for navigation exceptions. | 1, 5, 6, 10 |
| Edit account/voice | Read-only username; name, voice/available sample, paired passwords. | Invalid fields/current password; no partial save; voice sample may be unavailable. | 6 |
| Publication/maintenance | Successful writes show confirmation after server acknowledgement. Android inline post and question comments show **댓글을 남겼어요** and fade it after about three seconds. Maintenance provides manual reconnect. | Failed writes retain correctable input. Reconnect does not resubmit a write. | 2, 4, 6, 9 |
| Desktop web | The same browser keeps post text drafts, unsent comments, recent post questions, and memory search results for the matching account and family room. Logout clears that account’s local entries. Post attachments are outside draft storage. | Microphone requires HTTPS/localhost. Login is tab-scoped. Draft restoration depends on browser storage being available. | 1–9 |
| Problem report | Both clients offer reports at sign-in and on supported errors. Android also offers Settings and an optional screenshot, off by default. Web sends text and diagnostic context. | Require a description of 1–2,000 characters after trimming. Confirm success or keep the description for retry. | 11 |

### 7.3 User-triggered transitions

| Flow | User-triggered transitions |
| --- | --- |
| Entry/rooms | Register/login → load memberships → validate saved/sole room or choose; room header → choose/create/join → verify destination → feed. |
| Join | Invitation → versioned tree draft → select person → confirm additions/claim → feed; stale/occupied → reload without partial save. |
| Share | Write → type or insert reviewed speech → append photos → publish → waiting → confirmed success → feed. Failed upload keeps the draft. |
| Browse/listen | Scroll cards → open detail/photos/comments. Listen → prepare → play, with Cancel/Stop available. |
| Comment | Typed send or voice recording → review → edit → optional playback → explicit send → confirmed feedback. The reviewed text remains available when sending fails. |
| Assistant/memories | Current-post question → submit/follow up; Memories → search → answer/sources → detail → restored Android result. |
| Daily conversation | Open preview → read answers → draft → explicit save → Android shows the saved answer with Edit. Comments and history stay with the selected question. |
| Digest | Open Day → browse previews → read or listen. In elderly mode, Previous/Next work on Day and story. Picking a date in the story calendar keeps the story open. |
| Profile/outage | Settings → edit preferences or return to the originating tab for the same room. Connection or maintenance failure offers manual reconnect without replaying writes. |
| Android notifications | Tap activity or reminder → verify account and destination room → open post, comments or exact question. |
| Problem report | Open form → describe problem → optionally attach screenshot on Android → send → confirm or retry. |

Feeds refresh on revisit or request. Android push opens the relevant content through the service. Scheduled Digests and daily questions have separate generation rules.

### 7.4 Visual and interaction consistency

Android uses white paper, warm coral/peach actions, beige support panels and dark warm text. Pretendard body text and Dunggeunmiso headings accompany the news cards and child mascot. Captions/author/date remain readable and stationary when the assistant moves. Feed/evidence covers may crop; original detail photos preserve proportions. Labels/icons and explicit navigation supplement color/gestures, and multiline comments reserve visible send space above the keyboard.

Standard Android has **소식 / 하루 / 추억** tabs. Elderly Android has larger **소식 / 오늘 하루 / 가족 추억** tabs, a visible **도움말** entry, and a labelled write action on News. Both clients save screen mode per account on the current client. Waiting and confirmed publication success are sequential. Web supports keyboard interaction, responsive panels and reduced motion.

### 7.5 Family-tree and relationship behavior

Joining uses parent/child and explicit spouse links. Pan, zoom, fit and undo support contextual additions while the join action stays visible below the tree. Occupied people show registered identities and cannot be reclaimed. Additions are append-only, generation-consistent and committed atomically with a person claim. Multiple children and siblings are supported, with child additions capped at ten per parent. Settings shows a read-only tree and highlights the viewer. Labels use confirmed viewer-relative paths with neutral fallbacks; Digest prefixes use the viewer's relationship and the current author name.

## Appendix A Review Decisions and Remaining Gaps

**Priority checks on the distributed build**

- Can listeners identify the author of each Digest paragraph?
- Can new members distinguish account credentials from room invitations?
- Can Android users find problem reporting in Settings?

Also verify the date shown for late posts, spacing below the family tree and comment counts across tabs. Check feed dates separately from the Digest cutoff. See [beta feedback and follow-up](Release-Readiness-Report#7-beta-feedback-and-follow-up) for the reported examples.

<details>
<summary>Full issue register and pending decisions</summary>

| Earlier ID / area | Current baseline | Remaining decision/validation |
| --- | --- | --- |
| OD-01 / Digest | Default 21:00 KST, cutoff-based stories, calendar selection, and elderly day-step controls. | Alpha testers reported mismatches between the selected day, photos, and available story. Investigate date, cutoff, and cache behavior. Backfill, automatic rollover, attribution, and latency checks remain open. |
| OD-02 / tree | Stable tree positions, contextual additions, up to ten children per parent on new additions, expanded kinship and versioned atomic joins. | Correcting existing links/claims, unsupported kinship and retained slot-database conversion. |
| OD-03 / accounts | Personal re-login, saved Android identities, expiry/logout, name/password/reading-voice changes. | Password/room-password reset, account recovery and cross-device drafts/preferences. |
| OD-04 / accessibility | Android Settings now describes the larger controls and per-post actions in elderly mode. Guided help and labelled tabs remain available. | Verify tutorial discoverability, type size, contrast and touch targets with older adults on physical phones. |
| OD-05 / media | Text or up to five ordered photos, additive camera/gallery selection and 100-million-pixel guard. | Reproduce intermittent upload failures reported in UAT, measure large-input latency/memory and address uncertain-result duplicates. |
| OD-06 / recording | Android replies wait for explicit Start, stop at 60 seconds and require final review. Both composers allow reviewed voice captions. | Physical-device microphone and playback, platform-specific latency, and broader interruption/draft recovery. |
| OD-07 / periods | Daily Digest with calendar/check/retry. Android question reminders at 20:00 KST. | Digest scheduling and owner-control retests, other Digest periods and sustained worker operation. |
| OD-08 / feed | Latest 100 news posts in a vertical feed, cached Android restoration, pull refresh, oldest-first comments and idempotent voice draft sending. | News pagination, continuous sync and other uncertain-write idempotency. |
| OD-09 / privacy | Reviewed text replies; raw recording/unconfirmed draft is not a public reply; evidence is room-filtered. | External-processing notice/consent and complete retention/deletion across local/server/providers/derived graph. |
| Password review | Existing password validation/atomic rejection/session revocation retained. | Whether common/similarity rules should change for target users. |
| Room-mismatch review | Multiple memberships and explicit selection replace additional-room rejection; switching resets room-owned state. Object access checks its actual room. | Room leaving/ownership transfer and older-client/shared-database upgrade strategy. |
| Publication feedback | Android confirms saved comments and daily answers after server acknowledgement. Inline comment confirmation fades after about three seconds. | Target-user comprehension and uncertain network outcome handling. |
| Assistant / post QA (Story 7) | Android question sheet and desktop assistant, captured post, short dialogue, explicit ask and evidence-aware answers. | Live quality/latency and prompt robustness; ordinary family replies remain separate. |
| Family memories (Story 8) | Dedicated entry, fact/episode retrieval, cited original posts, Android result restoration and older-response compatibility. | Ingestion coverage/delay, graph update/delete lifecycle, citation quality and source-error recovery under live load. |
| Daily questions (Story 9) | Curated daily rotation, four kinds/Other, read-before-answer, one editable answer, shared discussion/history and scoped local drafts. | Editorial ownership, target-user usability and day-change/concurrency validation; not AI proactive conversation. |
| Web / maintenance | Shared-origin desktop client, safe image fetch, tab session and recoverable static maintenance notice. | Browser matrix, HTTPS hosting/process supervision and desktop NFR/UAT budgets. |
| Android tab restoration | Back from Settings returns to the originating tab in the same account and room. | Selecting the current room again or recreating the room picker can return to News. |
| Diagnostic reports | Both clients accept text reports. Android supports optional screenshots. | Check Android discoverability on the distributed build and define access, retention and deletion rules. |
| Iteration 4 UAT | Initial execution and fixes recorded in [Testing Documentation](Testing-Documentation#6-acceptance-testing). | Retest rejected and untested steps on the updated build. |

</details>

See [Testing Documentation](Testing-Documentation) for measured results and target-user acceptance evidence.

## Appendix B Acceptance Test Data

[Iteration 5 checks](#iteration-5-regression-checks) · [Final submission checks](#final-submission-regression-checks)

Use one consistent family scenario across interface review, generated-output evaluation, and integration testing. The scenarios below cover the current product. For the acceptance criteria and results of earlier UAT runs, use the records linked in Section 5.

<details>
<summary>Test inputs and required checks for accounts, posts, speech, privacy and reliability</summary>

| Material / scenario | Required checks |
| --- | --- |
| New account, duplicate username, missing fields, valid and invalid passwords | Registration success/rejection; length/digit guidance; service-side rejection of numeric-only/common/similar passwords; no false success. |
| Existing account on this and a second device, wrong credentials, expired/revoked session | Same identity and membership after login; protected content unavailable before successful authentication; expiry routes to login. |
| Name edit, valid password change, wrong current password, invalid or incomplete new password | Same membership, refreshed displayed name, regenerated stale wording, revoked old sessions, and no partial account change after rejection. |
| Creator, unclaimed grandmother through an absent parent, multiple sons/daughters/siblings, occupied person and gender mismatch | Append-only tree/undo/pan/zoom, no phantom accounts, correct viewer-relative labels/fallback and one claim per person. |
| Wrong invitation, same-room duplicate, two valid rooms, stale version/competing claim and invalid saved selection | Allow another room; reject duplicate/conflicting join without partial saves; verify selected destination; clear cross-room drafts and never open unverified content. |
| Text-only post, one camera photo and gallery selections in a known tap order | Text-only publication, mixed camera/gallery append order, representative first photo and cancellation preserving attachments. |
| Sixth selection, deselection/reselection, revoked/limited photo access, missing photo | Five-photo limit without losing selected items; numbered order; accessible-only gallery and visible recovery. |
| Photos above former 10/30 MiB byte caps, 48-50MP and 100-million-pixel boundary, unreadable/over-pixel photo, five-photo set and 2,000-character text | Former byte caps do not reject valid app input; count/pixel/text limits still apply, actual proxy cap is separate; no partial successful post; retained correctable draft. |
| Portrait, landscape, panorama and tall photos in feed/evidence/detail | Feed preview crop versus original detail proportions; ordered carousel/thumbnails/previous/next, full-screen close and source-card detail/back. |
| Successful and failed post, typed-comment and voice-comment sends | Waiting before completion, in-place Android standard-sheet confirmation, separate completion view for uploads/detail/review sends, retained draft on failure. |
| Feed with existing content, composer return, new remote post, empty feed and failed refresh | Latest-first order, immediate same-room Android restore, background refresh, preserved reading position and no previous-room snapshot. |
| Speech with a name, number, date, negation, condition, pause and silence | Idle until Start, manual finish, duration limit, accurate intent and visible recovery. Verify editable caption insertion and separate review before publishing a reply. |
| Reviewed draft sent twice and another member's draft | One published comment for repeated sending of that draft; draft ownership protection. |
| Two family members on separate devices, another room's member and a non-member | Shared confirmed content after reload; private room boundary; actual playback; no unconfirmed draft disclosure. |
| Text-only and multi-photo posts before, exactly at and after a known cutoff | Correct Digest interval, author attribution, inclusion of eligible text, available source photos, and no outside-interval source photos. |
| 00:00 cutoff, completed/empty/failed Digest, time moved later after today's empty result | Correct date label, no early generation, preserve completed summary, extend eligible empty window, retry original failed interval. |
| Header, profiles and account/voice views in both screen modes | Standard News/Day/Memories and labelled elderly tabs/Help, owner-only time, saved mode and voice, and no stale preview after changing selection. |
| Selected post, scrolling, moving assistant, follow-up question, insufficient evidence and API failure | Captured post context, bounded dialogue, draft/error/close behavior and no family comment publication. |
| Memory answer with cited, empty, unknown, duplicate, missing and older provenance; member joined to two rooms | Exact room-only original cards in citation order; explicit-empty behavior; partial-error notice; Android answer/draft/scroll restoration; no guessed links. |
| Choice/Other, short text, mood weather, all tier grades, text/voice discussion and history | Read-before-answer, valid custom text/reasons, one editable answer, voice remains an editable draft, past editing and no news/Digest/memory contamination. |
| Simultaneous first question access, repeated answer saves, day/account/server/room changes | One question/day without orphan posts; one own answer; scoped drafts/unread marker and no previous-day restoration. |
| Eligible Android installations, two joined rooms, own activity, answer edit and answer before reminder delivery | Correct recipient and destination, own/edited activity silent, one queued reminder per installation/question, no stale account or answered reminder. |
| Desktop browser, refresh/tab close, HTTPS/localhost versus plain HTTP microphone, maintenance 503 and reconnect | Shared accounts/data, tab session, browser transcription correction, voice limits, safe image access and no automatic write replay. |
| Camera/microphone/network denial and external processing failure | Visible error plus retry/return, retained recoverable draft, no false success. |
| Reference physical phone/service, standard and boundary inputs, one-user and five-user workloads | Section 6 conditions; 20 timed trials per operation and the 95th percentile; report emulator/mock results separately. |
| Thirty annotated outputs and thirty real Korean recordings | Meaning/critical-detail checks, STT character error rate and older-adult listening comprehension. |
| Thirty-minute workload, 20 repeated cycles, and 30 posts x 5 varied photos | Memory/storage budgets, off-screen image behavior, bounded thumbnail processing, navigation/cancellation, session/privacy isolation and temporary-recording cleanup. |

</details>

Annotate the facts and intent that must survive generation before running each case. Multiple phrasings may pass when they preserve meaning. Record sample IDs, app/service revisions, device and network conditions, expected behavior, observed behavior, and the pass/fail reason. Identify generated media, synthetic speech, emulators, mock services and live integrations explicitly. Automated tests or synthetic recordings do not replace physical-phone testing with real speech and target users.

### Iteration 5 regression checks

These checks supplement the six frozen UAT scenarios.

| Scenario | Expected behavior |
| --- | --- |
| Edit a prepared Android voice comment and add emoji, then preview and send it | Where playback is offered, it reads the edited text. The published comment matches the reviewed text. A failed send keeps the edit. |
| Save a comment or a Today's Question answer, including a failed first attempt | On failure, the draft remains. Once the server confirms success, the inline comment notice appears and fades, or the answer editor closes and shows the saved answer with Edit. |
| Follow elderly Help and use the Day or Family Memories tab for the first time | Guidance points to the real controls. From Day or the story, step between dates. In the story, pick a past date in the calendar and stay in the story. |
| Leave Android Settings after opening Day or Family Memories | Back restores the originating tab and its date or search state in the same account and room. Dismissing the Memories keyboard keeps the question. |
| Reload the desktop web app, switch rooms, and log out | Only matching local drafts and recent history are restored. Logout clears the account's entries. Draft storage does not restore attached photos. |
| Report a problem on Android before sign-in or from Settings | Blank input is rejected, the default send omits a screenshot, and selecting the option includes the offered screenshot. Success is acknowledged. A failed send lets the user retry with the same description. |

### Final submission regression checks

These are expected outcomes for retesting. See the [release report](Release-Readiness-Report#9-final-verification-and-deployment) for verification status.

| Action | Expected outcome |
| --- | --- |
| Open standard feed posts with 0, 1, 99 and 100 comments on Android and web. Add a comment to the post with 99. | The icon shows no badge, 1, 99 and 99+ respectively. After the save, the updated post shows 99+ and its comment view shows 100. |
| Compare a relative’s comments under a post and Today’s Question. | The same author and applicable relationship appear above each message. |
| Listen to a Digest with the reader’s own news, a known relative and a member with no specific relationship label. | The spoken introduction identifies self, relationship plus name, or name alone. Each event stays with its author. |
| In each web mode, edit a prepared voice reply, add an emoji and send. | Nothing is posted before confirmation. The published comment contains the reviewed text and emoji. |
| From web sign-in, try a blank report, then submit a description. Simulate a failed request and retry. | Blank input is rejected. A failed submission keeps the description. Success is acknowledged without a screenshot. |
| Open Android Settings in elderly mode and return to News. | The description matches the larger controls. Listen and Comment are available on each post. |

## Appendix C Revision Sources and Traceability

The final submission is pinned to [01c82a1](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/01c82a14250c06583aaf77eec8305f3321e19006) ([PR #100](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/100)). For implementation details see [Design Documentation](Design-Documentation).

| Change | Source at the final commit |
| --- | --- |
| Android comment layout, counts and Settings ([#98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98)) | [Feed cards](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/client/app/src/main/java/kr/talkdock/app/ui/FeedPostCard.kt) · [Main activity](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| Spoken Digest attribution ([#98](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/98)) | [Written and spoken author labels](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/backend/apps/digests/services.py#L26-L46) |
| Desktop comments and voice editing ([#99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99)) | [Comment labels and counts](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/web/assets/comments.js) · [Reply review](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/web/assets/app.js#L691-L700) |
| Web diagnostic reports ([#99](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/99)) | [Form and submitted fields](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/01c82a14250c06583aaf77eec8305f3321e19006/web/assets/bug-report.js) |

<details>
<summary>Iteration 5 · v1.6 and v1.7</summary>

Revision v1.6 uses [`iteration-5-demo` at `3062f6e`](https://github.com/snuhcs-course/swpp-2026-project-team-12/commit/3062f6e03a7f2c7c13a62b074e2b24137ab05094). Revision v1.7 also aligns the product stories and acceptance criteria with that commit. The course freezes the core UAT stories selected by the end of Iteration 3. The [prior specification](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/Requirements-and-Specifications/e9414af1238b036c1e10e7a5f13609538d270275#52-user-stories) and the [UAT record](Testing-Documentation#6-acceptance-testing) retain the earlier reference for interpreting completed UAT runs.

| Iteration 5 change | Evidence |
| --- | --- |
| Elderly navigation and guided help | [Android navigation and tutorials](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/3062f6e03a7f2c7c13a62b074e2b24137ab05094/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) |
| Editable voice replies and comment confirmation | [PR #92](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/92) |
| Saved daily answer | [PR #93](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/93) |
| Daily Digest layout and date navigation | [PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/94), [PR #97](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/97) |
| Tab restoration and keyboard dismissal | [PR #95](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/95) |
| Desktop local storage | [Browser storage](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/3062f6e03a7f2c7c13a62b074e2b24137ab05094/web/assets/local-drafts.js) |
| Android problem reporting | [PR #96](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/96) |
| Beta ANR measurement | [ANR SQL](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/3062f6e03a7f2c7c13a62b074e2b24137ab05094/deploy/telemetry/sql/anr.sql), [Beta Testing Plan](Testing-Documentation#8-beta-testing-plan) |

</details>

<details>
<summary>Iteration 4 · v1.5</summary>

Revision v1.5 was prepared on **2026-11-20** by comparing the local `iteration-3-demo` tip `7a8df58` with merged `iteration-4-demo` at `f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46`. Iteration 4 acceptance testing and retest items are recorded in [Testing Documentation](Testing-Documentation#6-acceptance-testing).

| Requirement area | Pinned implementation evidence |
| --- | --- |
| Accounts and reading voices | [Account services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/accounts/services.py), [voice list/samples](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/integrations/speech/voices.py) |
| Multiple rooms and object authorization | [Family services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/families/services.py), [post services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/posts/services.py) |
| Tree drafts/claim/relationships | [Tree transactions](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/families/utils/tree.py), [relationship resolver](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/families/utils/relationships.py) |
| Screen modes and guided help | [MainActivity](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/app/src/main/java/kr/talkdock/app/MainActivity.kt), [Screen mode behavior](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/developer/frontend-screen-modes.md) |
| Photo selection/storage/current limits | [PhotoSelection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java), [post models](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/posts/models.py), [settings](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/configs/settings.py) |
| Typed/voice comments | [Reply services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/replies/views.py), [comment composer](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/app/src/main/java/kr/talkdock/app/ui/CommentComposer.kt) |
| Digest interval/author paragraphs | [Digest services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/digests/services.py), [input adapter](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/integrations/ai/provider.py), [structured output](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/integrations/ai/digest_output.py) |
| Post questions and meaning | [Post-QA flow](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/integrations/ai/post_flow.py), [shared prompts](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/integrations/ai/prompts.py) |
| Family memories/original evidence | [Evidence resolution](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/searching/evidence.py), [history citations](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/integrations/ai/history_evidence.py), [Android memory panel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/app/src/main/java/kr/talkdock/app/ui/FamilyMemoryPanel.kt) |
| Daily questions/answers/history | [Daily-question API](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/backend/apps/posts/daily_questions.py), [Android panel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/app/src/main/java/kr/talkdock/app/ui/DailyQuestionPanel.kt) |
| Voice captions and notifications | [Android voice input](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/client/app/src/main/java/kr/talkdock/app/ui/PostVoiceInput.kt), [Push behavior](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/README.md#android-push-notifications) |
| Desktop and maintenance | [Web client](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/web/assets/app.js), [web API adapter](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/web/assets/api.js), [Nginx](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/f7d6039d80d7fbf91e67f7ae3d1a737d3dc24c46/deploy/nginx/nginx.conf) |

</details>
