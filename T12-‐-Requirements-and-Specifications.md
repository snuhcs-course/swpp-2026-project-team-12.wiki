# T12 - Talk Dock Requirements and Specifications

## Contents

1. [Document Revision History](#1-document-revision-history)
2. [Project Abstract](#2-project-abstract)
3. [Customer](#3-customer)
4. [Competitive Landscape](#4-competitive-landscape)
5. [Functional Requirements](#5-functional-requirements)
6. [Non-functional Requirements](#6-non-functional-requirements)
7. [User Interface Requirements](#7-user-interface-requirements)
8. [Review Decisions and Remaining Gaps](#appendix-a-review-decisions-and-remaining-gaps)
9. [Acceptance Test Data](#appendix-b-acceptance-test-data)

## 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| v1.1 | 2026-09-30 | Defined the initial requirements with five user stories and Given–When–Then acceptance criteria. |
| v1.2 | 2026-10-09 | Updated requirements to reflect the prototype; added CLOVA CareCall, color wireframe flows, and measurable NFR targets. |

## 2. Project Abstract

Talk Dock (토닥) is a mobile application that helps older adults and their families share everyday experiences through photos, text, and speech. Family members can create a private family room, invite relatives using an invitation code and room password, and register a supported position in a creator-centered family structure. Members share photos with optional captions in a common family feed. Older adults can view these posts and listen to explanations generated from the original post content. The application identifies relatives from the viewer’s perspective, using supported relationship labels rather than asking users to interpret a fixed family hierarchy. Family members can comment by typing, and older adults can respond by speaking. The application transcribes their speech, prepares a readable comment, and asks them to review it before publication. Published comments remain attached to the original post and are visible to every member of that family room. At the family room’s configured daily time, the application prepares a shared Daily Digest of eligible family posts, with related photos and an option to listen. The goal is to let families exchange updates at different times while giving older adults a simple way to follow those updates and participate without typing their replies.

## 3. Customer

The general audience is families whose members live apart or cannot regularly communicate at the same time. The initial use case is a three-generation family sharing everyday photos and short updates in Korean.

| Customer type | Need | Typical use |
| --- | --- | --- |
| Older adult | Follow family news and respond without relying on text entry. | Listen to a grandchild’s update, view the photo, and leave a spoken comment. |
| Adult family member | Bring relatives into a shared space and keep up with them around work or other commitments. | Create a room, share its invitation information, and help an older relative complete initial setup. |
| Child or grandchild | Share a small part of daily life with little effort. | Publish a photo and short caption, then read comments from family members. |

The room creator may belong to any generation. The creator is a reference point for registration, not a fixed reference for every relationship label. A member may help an older adult with initial setup; the intended everyday experience lets the older adult listen and comment independently. This is a usability goal to evaluate, not a result already demonstrated by user testing.

## 4. Competitive Landscape

Talk Dock addresses family communication and older adults’ access to everyday updates. Relevant alternatives include group-sharing applications and AI conversation services for older adults.

| Alternative | Documented capabilities | Talk Dock’s intended focus |
| --- | --- | --- |
| KakaoTalk | Group conversations, message editing, voice-call recordings in chat, and a feed of friends’ updates are described on its official service page. [KakaoTalk](https://www.kakaocorp.com/page/service/service/KakaoTalk?tab=all) | A family-specific sequence from a photo post to a spoken explanation and a reviewed voice-to-text comment. |
| BAND | Its help center describes photo/video attachments, albums, and management of posts and comments. [BAND Help Center](https://help.band.us/faq/post-and-attachment) | Family-tree-based relationship labels, an older-adult listening flow, and a nightly spoken family digest. |
| CLOVA CareCall | AI calls older adults living alone, asks about everyday topics such as meals, sleep, and health, and supports natural conversation. [NAVER service announcement](https://www.navercorp.com/media/pressReleasesDetail?seq=30794) | CLOVA CareCall supports conversations between AI and older adults. Talk Dock uses AI to support and encourage conversations among family members by explaining family posts and helping older adults reply to their relatives. |

## 5. Functional Requirements

### 5.1 Scope and terminology

| Term | Meaning |
| --- | --- |
| Family room | A private space containing one family’s members, posts, comments, and Daily Digests. |
| Room creator | The member who creates the room, selects its password, and controls its Daily Digest time. The creator is the reference for joining positions. |
| Family-tree position | One of the supported relationship positions relative to the creator. An available position does not represent an active account until someone joins. |
| Spoken update | A generated explanation of a photo post, shown as text and available to listen to. |
| Voice comment | A comment prepared from a member’s speech, reviewed by that member, and published under a post for the entire room. |
| Daily Digest | A dated, room-wide summary of eligible photo posts, with related photos and a listening option. |

| Scope | Features |
| --- | --- |
| Current functional baseline | Invitation-based creation and joining; supported family positions; camera or photo-library input; one photo with an optional caption; family feed; viewer-relative author labels and explanations; typed and reviewed voice comments; configurable Daily Digests; date selection; listening controls; large-text mode. |
| Outside the current baseline | Video posts; Weekly/Monthly Digests; recurring reminders; push notifications; voice cloning; proactive conversations; full voice navigation; calendar integration; complex or freely editable family trees; post editing/deletion; voice replies rewritten into youth slang. |
| Feedback awaiting a decision or further implementation | Recovering an existing membership after session expiry or on another device; choosing a replacement library photo directly from the preview; simplifying recording controls; publishing the original voice recording. See Appendix A. |

The initial platform is Android 8.0 or later. The interface, explanations, transcription, and speech playback are initially in Korean. This document is in English. Sharing, generation, and speech processing require an internet connection and an available service. Newly supplied photos, captions, and recordings must be processed; prepared sample content does not replace the real workflow.

These requirements describe externally observable behavior. Provider names, model versions, endpoints, database structures, codecs, and deployment choices belong in Design Documentation. Numerical limits below describe the current baseline and remain subject to team review. A requirement is not evidence that every device or generated output has already passed acceptance testing. Key stories for final user acceptance testing will be selected by the end of Iteration 3, as described in the course guideline; that selection has not yet been made.

### 5.2 User Stories

#### User Story 1: Create or Join a family room

**As a** family member, **I want** to create or join a family room and register my place in its family structure, **so that** I can share updates with relatives under my own name and relationship.

**Acceptance Criteria:**

- **Scenario 1: Create a room**
  - **Given** I have entered my name, a room name, and a room password
  - **When** I confirm creation with the default Daily Digest time or a time I selected
  - **Then** the room is created with me as its creator, and the invitation screen shows the invitation code and the password I supplied. I can copy the code and open the family feed. The default Digest time is 21:00 Korea Standard Time.

- **Scenario 2: Missing information or failed creation**
  - **Given** required creation information is missing or creation cannot be completed
  - **When** I submit the form
  - **Then** the app identifies missing information or reports failure, does not claim success, and lets me correct the input or try again.

- **Scenario 3: Validate an invitation**
  - **Given** I have a valid invitation code and matching room password
  - **When** I submit them
  - **Then** I see the creator-centered relationship selection view and the members who have already joined. Invalid details keep me outside the room and do not reveal its members or content.

- **Scenario 4: Select a supported position**
  - **Given** the invitation is valid
  - **When** I use the up/down controls
  - **Then** I can choose an available position up to two generations above or below the creator. The supported positions are father, mother, paternal grandmother, maternal grandmother, son, daughter, grandson, and granddaughter. Selecting the creator’s name returns to the reference position.

- **Scenario 5: Confirm membership**
  - **Given** I have selected an available position
  - **When** I enter my name and confirm the displayed relationship to the creator
  - **Then** I join under my own name and reach the family feed. A grandmother can join without the intermediate parent having an account; no account is created for that unregistered parent.

- **Scenario 6: Occupied or incomplete registration**
  - **Given** a position is occupied, or my name or position is missing
  - **When** I view or submit registration
  - **Then** occupied positions cannot be selected, missing information prevents joining, and an occupied position cannot be claimed by a second member even if it became occupied after I opened the screen.

- **Scenario 7: View and invite family members**
  - **Given** I belong to a room
  - **When** I open “우리 가족” or the invitation view
  - **Then** I can see registered members and supported relationship labels, or view/copy the room’s invitation code. Later invitation views remind me to share the password chosen at creation; they do not retrieve the original password.

- **Scenario 8: Return with a valid saved membership**
  - **Given** this device retains my membership and its session remains valid
  - **When** I reopen the app against the same service
  - **Then** I return to the family feed without repeating the invitation flow. If multiple memberships were saved on this device, I can select among their views.

- **Scenario 9: Expired or unavailable membership**
  - **Given** my saved session has expired or this device no longer retains it
  - **When** I attempt to use the room
  - **Then** an expired session does not permit access. Existing-membership recovery and re-login are not available in the current baseline; joining again must not be described as recovery of the same identity.

**Notes:**

Each supported position has one occupant per room. This cannot represent two sons, two daughters, siblings of the creator, or an arbitrary extended family. The shared room password is invitation information, not a personal login password. A valid saved session currently lasts 30 days from issue. Changing the test service address clears this device’s saved memberships. Recovery, password reset, and correcting a selected relationship remain open in Appendix A.

#### User Story 2: Publish a daily photo update

**As a** family member, **I want** to take or select a photo and optionally add a caption, **so that** I can share an everyday moment with my family.

**Acceptance Criteria:**

- **Scenario 1: Capture or select a photo**
  - **Given** I am in my room’s feed
  - **When** I choose to log a moment and take a photo with the device camera or select one from the photo library
  - **Then** the app shows that photo in a publication preview. A post contains one photo.

- **Scenario 2: Publish with or without a caption**
  - **Given** I am previewing a valid photo and the caption is empty or at most 2,000 characters
  - **When** I choose to upload
  - **Then** the saved post records me as its author, includes its posting time, and becomes visible in my room’s feed. Success is shown only after publication is confirmed.

- **Scenario 3: Retake or cancel**
  - **Given** I am previewing an unpublished photo
  - **When** I retake it or confirm that I want to stop composing
  - **Then** retaking replaces the photo only after a successful capture, while cancelling discards the local draft without publishing. If I cancel the new capture, the earlier preview remains available.

- **Scenario 4: Input limits and invalid photos**
  - **Given** a photo exceeds 10 MiB or 20 million pixels, cannot be read, or the caption exceeds 2,000 characters
  - **When** I attempt to use or publish it
  - **Then** the app rejects the input and offers a visible explanation rather than publishing invalid content.

- **Scenario 5: Unavailable camera or failed upload**
  - **Given** the camera cannot open or publication fails
  - **When** the result is shown
  - **Then** the app reports the problem. I can use the photo-library option or return when the camera is unavailable; a failed upload retains the current photo and caption in the open composer for another attempt.

**Notes:**

Retention during retry does not guarantee draft recovery after clearing app data, changing devices, or every interruption. The current preview offers retaking; directly choosing a different library photo from that preview is feedback awaiting implementation. Video capture and publication are outside this baseline.

#### User Story 3: Browse and Understand family posts

**As a** family member, **I want** to browse family posts and read or listen to explanations of them, **so that** I can understand my relatives’ daily updates in a way that is comfortable for me.

**Acceptance Criteria:**

- **Scenario 1: Browse the feed**
  - **Given** my room contains posts
  - **When** I open or revisit the family feed
  - **Then** I see the most recent posts first, with author name, supported relationship, posting time, photo, caption if supplied, and comment count. The current feed shows up to the latest 100 posts.

- **Scenario 2: Supported relationship labels**
  - **Given** registered information supports a relationship between me and an author
  - **When** I view their post or explanation
  - **Then** the author’s name is accompanied by that supported relationship from my perspective. When a specific label cannot be established, the app uses a neutral label such as “가족” rather than inventing a relationship.

- **Scenario 3: Empty feed or failed loading**
  - **Given** the room has no posts or loading fails
  - **When** I open the feed
  - **Then** an empty state provides a logging action, while a failed request reports a problem without implying that loading succeeded.

- **Scenario 4: Read an explanation**
  - **Given** a photo post with an optional caption exists
  - **When** I open its listening view
  - **Then** I see the original photo and author information alongside a generated explanation, or an indication that it is being prepared.

- **Scenario 5: Listen, stop, and listen again**
  - **Given** the explanation is ready
  - **When** I choose Listen or Stop
  - **Then** speech corresponds to the displayed explanation, stops on request, and can be played again. Playback also stops when I leave the screen or the app moves to the background.

- **Scenario 6: Preserve supported facts**
  - **Given** a post whose facts have been annotated for acceptance testing
  - **When** its explanation is generated
  - **Then** the explanation preserves the author and stated event and does not add unsupported outcomes, participants, locations, or intentions. Author identity and kinship come from registration, not face recognition.

- **Scenario 7: Explanation or playback failure**
  - **Given** explanation generation or speech playback fails
  - **When** the failure is shown
  - **Then** the original post remains available and I can retry the failed action. If an explanation is unavailable but the post has a caption, the listening view can still offer the original caption as speech.

**Notes:**

For a creator whose information supports “손자” and a grandmother who joined in the appropriate position, their views can show “손자 준하” and “할머니 영희”. When the creator’s gender-specific label is unspecified, “손주” is used. Other member-to-member combinations have limited coverage and may use “가족”. This is a supported-position system, not general kinship inference.

A presentation photo captioned “오늘 발표 끝 ㅋㅋ” supports saying the author finished a presentation. It does not establish that they won an award or received a good evaluation. These are meaning-based criteria, not exact required sentences. Generated-output correctness still requires evaluation.

#### User Story 4: Write and Read family comments

**As a** family member, **I want** to write a comment or draft one by speaking, review voice comments before publication, and read comments from relatives, **so that** I can participate in family conversations using the input method I prefer.

**Acceptance Criteria:**

- **Scenario 1: Publish a typed comment**
  - **Given** I am viewing a post and have entered a non-empty comment of at most 2,000 characters
  - **When** I confirm sending it
  - **Then** it appears under that post with my name and supported relationship, and every member of the room can see it after loading the post.

- **Scenario 2: Start and complete recording**
  - **Given** microphone access is available
  - **When** I choose “말하기 시작”, speak, and select “다 말했어요”
  - **Then** recording is completed and my speech is processed for a comment draft. Recording is limited to 60 seconds; reaching the limit ends recording and leaves it available for explicit submission for processing.

- **Scenario 3: Review before publication**
  - **Given** speech processing succeeds
  - **When** the review screen opens
  - **Then** I see the recognized speech, prepared comment, original post and author, and a notice that the comment will be visible to the family. I can also listen to the prepared comment. Nothing has been published yet.

- **Scenario 4: Preserve intent**
  - **Given** the recording expresses a particular intention
  - **When** the comment is prepared
  - **Then** names, negation, conditions, dates, and quantities retain their meaning. A delivery instruction such as “tell him” may be removed without changing the message.

- **Scenario 5: Publish the reviewed draft**
  - **Given** I have reviewed the prepared comment
  - **When** I choose “가족에게 보내기”
  - **Then** that reviewed text is published under the original post with my identity and a successful result is shown. Sending the same voice draft again produces one published comment, not an additional copy.

- **Scenario 6: Speak again or cancel**
  - **Given** a voice draft is ready
  - **When** I choose Speak again or Cancel
  - **Then** that draft is not published. Speak again returns to recording, while Cancel returns to the post’s listening view.

- **Scenario 7: No usable speech or failed recording**
  - **Given** microphone access is denied, recording fails, or speech cannot be recognized within the supported input limit
  - **When** I attempt to prepare a reply
  - **Then** the app explains that I need to check microphone access or speak again and does not publish an empty comment.

- **Scenario 8: Processing or publication failure**
  - **Given** transcription, comment preparation, or publication fails
  - **When** the result is shown
  - **Then** the app reports failure rather than success. A failed publication keeps the reviewed draft available in the open review screen so I can send it again.

- **Scenario 9: Shared visibility and ordering**
  - **Given** comments have been published
  - **When** any member of the room opens or revisits the post
  - **Then** the published comments appear below that post in oldest-to-newest order with author information. Unconfirmed voice drafts are absent. Comments are not private messages to the post author.

- **Scenario 10: Room boundary**
  - **Given** a person is not a member of this room
  - **When** they attempt to access its posts, photos, comments, or voice drafts
  - **Then** the content is unavailable to that person. A member cannot send another member’s unconfirmed draft.

**Notes:**

“대협이 고생했다고 전해줘” may become “대협아 수고 많았다”; “올 수 있으면 와” must not become “꼭 와”. Exact phrasing may vary while meaning stays intact. The current flow publishes text, not the original recording. Direct editing of recognized speech or the prepared voice draft is not available; the user can speak again. Recognized speech used for preparation is limited to 2,000 characters. Typed comments and photo uploads do not yet have the same confirmed duplicate-prevention behavior as a repeated send of one voice draft.

#### User Story 5: Read or listen to the nightly Daily Digest

**As a** family member, **I want** a Daily Digest to be prepared at my room’s daily time, **so that** I can catch up on family updates without opening every post.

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
  - **Then** it includes posts at or after the preceding interval’s end and strictly before this cutoff. If there is no previous-day interval, it starts at the previous day’s configured cutoff. Posts at or after the new cutoff belong to a later interval. Comments do not contribute to the current Digest.

- **Scenario 4: Date and midnight**
  - **Given** a room is set to 00:00
  - **When** generation takes place at midnight on October 6
  - **Then** the result is listed under October 6, even when its posts were published on October 5. Selecting October 5 must not show that October 6 Digest.

- **Scenario 5: Read, listen, and open source posts**
  - **Given** a Digest is ready
  - **When** I select its date
  - **Then** I can read the summary, view photos from the eligible posts, start/stop/restart speech playback, and open a source post from its photo. The summary is shared by the room and names its authors; it is not rewritten separately for each viewer’s relationship labels.

- **Scenario 6: Preserve attribution and facts**
  - **Given** eligible posts have distinct authors and annotated facts
  - **When** their Digest is generated
  - **Then** it does not invent activities or attribute one author’s event to another. Photos outside the collection interval are not presented as source photos.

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
  - **Then** I can retrieve its current state. The present app requires this explicit refresh/date selection and does not promise automatic midnight rollover or push notification. An overdue result can also be prepared when its date is requested; an early request cannot generate it before the cutoff.

**Notes:**

The daily time can be set outside evening hours for testing or family preference. “Nightly” describes the default use case, not a restriction on valid times. Daily is the only committed period. Skipped-date coverage, automatic refresh, and broader schedule-change behavior remain review items rather than guarantees of gap-free historical backfill.

## 6. Non-functional Requirements

The following values are engineering acceptance targets. Measured results belong in Testing Documentation; the targets below do not represent completed performance or user testing.

### 6.1 Measurement conditions

| Condition | Defined workload or measurement rule |
| --- | --- |
| Reference device | A physical Android 12-or-later phone with 4 GiB RAM. Android 8.0-or-later remains the supported functional range; these performance targets apply to the reference device. Record the model, OS, and app build. Emulator results are reported separately. |
| Service resources | A backend host allocated 2 CPU cores and 4 GiB RAM. Record the service build, hosting location, and external-service configuration. Start the app and service before timed trials; startup is measured separately. |
| Network | At least 20 Mbps download and 10 Mbps upload, with device-to-service round-trip time at most 100 ms before each batch. Include the tunnel and external processing in elapsed time. Record conditions before and after testing. |
| Family workload | Five active users in total across three rooms; each room contains 100 posts and 200 comments. Standard latency inputs use photos at most 2 MiB and captions at most 200 characters; speech is 5-15 seconds and produces at most 200 recognized characters. Test maximum-size inputs separately. |
| Timing rule | Run 20 trials for each latency target and each applicable load level: one user and five concurrent users. Each concurrent batch starts five operations within a 1-second window. The 95th percentile is the 19th value after sorting 20 durations; at least 19 of 20 must meet the target. |
| Trial accounting | Include the first uncached request and its upload/download time. Test uncached and cached speech separately. A failed, timed-out, or incorrect result counts as exceeding the latency target. Record outages separately, but do not remove failed trials from a started batch. |
| Time boundaries | Measure from the stated user action to the complete visible result or audible playback. Voice processing starts after the user finishes recording; it includes upload, transcription, and comment preparation. Digest timing starts at the saved cutoff and includes scheduling delay. |
| Units | MiB and GiB use powers of 1,024. Seconds and milliseconds are elapsed wall-clock time; dp and sp are Android layout and text-size units. |

### 6.2 Acceptance targets

| ID | Requirement and numerical target | Verification |
| --- | --- | --- |
| NFR-01 Meaning preservation | In 30 annotated outputs, preserve 100% of names, author attribution, supported kinship, negation, conditions, dates, and quantities; add 0 unsupported factual claims. Retain at least 95% of the remaining annotated meaning units across the set. | Use 10 post explanations, 10 prepared voice comments, and 10 Digests. Annotate required facts and intent before generation. Two reviewers independently assess outputs and resolve disagreements against the source. Different wording is acceptable. |
| NFR-02 Accessible interaction | Body text is at least 18sp in standard mode and 24sp in large-text mode. Primary touch targets are at least 64 × 64dp; listening and recording actions are at least 76dp high. Other actionable targets are at least 48 × 48dp. Body-text contrast is at least 4.5:1 ([W3C contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)). At least 4 of 5 users aged 60 or older complete the listen-review-send task within 3 minutes without typing or facilitator help after setup. | Inspect all interactive screens in both text modes. Evaluate the user task with one family post and a spoken reply of at most 15 seconds under section 6.1 conditions. Start timing when the user opens the post; stop when the published comment is shown. Retain the selected text mode through 10 app restarts. |
| NFR-03 Response time | Meet the operation-specific 95th-percentile limits in section 6.3. Show local button/recording feedback within 200 ms and a processing indicator within 500 ms for a waiting action. | Measure both one-user and five-user workloads under section 6.1. Record start/end events and whether the result is correct. Frame or screen recordings verify feedback timing independently of network timing. |
| NFR-04 Private family content | Disclose 0 protected posts, images, comments, Digests, or drafts to a non-member, another room’s member, or an invalid/expired session in 50 unauthorized attempts. Publish 0 drafts submitted by anyone other than their author. | Distribute attempts across the five content types, the three unauthorized identities, and draft-send ownership. A rejected request must return no protected text or media bytes. Valid invitation lookup may reveal setup information, but must not reveal protected content. |
| NFR-05 Failure feedback and recovery | Show an error and a usable retry/return action within 1 second of detecting a failure. Resolve or report ordinary data requests within 30 seconds and foreground AI/speech requests within 90 seconds. A Digest still incomplete 180 seconds after its cutoff must show a failed/retry state rather than remain indefinitely preparing. | Inject network loss, microphone denial, camera denial, invalid input, external-service failure, and failed publication. Test each class 5 times. All 30 cases must avoid false success and provide a recovery or return action. Timeouts release blocked foreground controls. |
| NFR-06 Persistence and sessions | Preserve 100% of 20 confirmed posts, 20 confirmed comments, 3 completed Digests, and the saved membership through 10 app restarts and 3 service restarts with the same persistent storage. Sessions remain valid for 30 days from issue and grant 0 protected access after expiry. Sending one reviewed voice draft 10 times creates exactly 1 comment. | Compare IDs and content before and after restarts. Use controlled time to check just before and at expiry. Clearing app data, replacing the device, re-login, and service-storage loss remain outside this prototype’s persistence guarantee. |
| NFR-07 Korean speech usability | Aggregate STT character error rate is at most 15% across 30 real Korean recordings of 5-15 seconds. At least 4 of 5 listeners aged 60 or older correctly answer both an author question and an event question after hearing each of 5 TTS samples. No voice comment is published before confirmation. | Use at least 5 speakers, including at least 3 aged 60 or older, in a quiet room with the phone 20-40 cm away. Include names, numbers, dates, pauses, negation, and conditions. Character error rate is total insertions, deletions, and substitutions divided by total reference characters after normalizing Korean composition and removing spaces/punctuation. Correct critical details are also required by NFR-01. Synthetic samples do not substitute for these recordings. |
| NFR-08 Recording privacy | Publish 0 unconfirmed recordings or drafts. Persist 0 incoming raw-audio files in the app service. Remove on-device temporary reply recordings within 60 seconds of successful sending, cancellation, replacement, or screen exit. Display the external-processing notice before the first recording submission on a device. | Exercise each cleanup trigger 5 times, check temporary storage after 60 seconds, and inspect service storage after 20 submissions. Preserve a local recording during a recoverable processing failure until the user retries or exits. Draft-text and generated-audio retention periods remain a separate policy decision. |
| NFR-09 Concurrent use and reliability | Support 5 concurrent members across 3 rooms for a 30-minute mixed-use session with 0 app crashes, service crashes, or Android not-responding incidents. At least 99 of 100 valid non-AI operations and 19 of 20 AI workflows complete correctly. Meet section 6.3 latency limits at this load. | Mix room lookup, feed/comment reads, photo uploads, text comments, spoken updates, voice comments, and Digest viewing. Include simultaneous publication and privacy checks. Use newly supplied media and speech. Record all failures and partial completions; do not count prepared sample responses as AI success. |
| NFR-10 Memory and temporary storage | Android app total proportional set size (PSS) is at most 256 MiB ([Android memory diagnostics](https://developer.android.com/tools/dumpsys#meminfo)). Combined backend and Digest-worker resident memory (RSS) is at most 1 GiB. App-owned temporary photo/audio storage is at most 50 MiB. After 20 repeated compose-listen-reply cycles, idle app PSS is no more than 20 MiB above the warmed-up baseline. | Sample memory and temporary-storage usage every second during the 30-minute workload and maximum-size input checks. Warm up with 3 complete cycles before the growth check; compare 60-second idle medians before and after 20 cycles. Count only the app process for PSS and service/worker processes for RSS; exclude the OS, external camera app, and external AI infrastructure. This does not cap permanent family media stored on the service. |

### 6.3 Operation-specific latency limits

All limits use the 95th-percentile rule in section 6.1. The photo, explanation, voice, and speech limits cover complete user-visible operations, including required external processing.

| Operation and timing boundary | Input or state | Limit |
| --- | --- | --- |
| Open feed/comments or select an already prepared Digest, to the complete requested text and visible media thumbnails | The family workload in section 6.1; up to 20 currently visible thumbnails totaling at most 2 MiB | 2 seconds |
| Submit valid creation/invitation/join information or a typed comment, to success confirmation | Valid inputs within their functional limits | 2 seconds |
| Upload, to the confirmed new post appearing in the feed | One photo at most 2 MiB and at most 200 caption characters | 5 seconds |
| Upload, to the confirmed new post appearing in the feed | One valid photo at the 10 MiB / 20-million-pixel boundary; caption at most 2,000 characters | 15 seconds |
| Open an uncached spoken update, to its explanation being available for reading | One photo at most 2 MiB and at most 200 caption characters | 15 seconds |
| Select Listen on a ready explanation, to audible playback starting | At most 300 Korean characters; no existing generated audio | 10 seconds |
| Select Listen, to audible playback starting | Audio already retained on the device | 1 second |
| Select Stop or leave the listening view, to audio stopping | Playback already active | 500 ms |
| Select Finish, to recognized speech and prepared comment being fully shown | Recording at most 15 seconds; recognized text at most 200 characters | 20 seconds |
| Select Finish, to recognized speech and prepared comment being fully shown | Recording at the supported 60-second boundary | 45 seconds |
| Confirm Send, to the published voice comment appearing under the post | Prepared draft already available | 2 seconds |
| Saved cutoff, to a ready Digest being retrievable | At most 20 eligible posts per room; up to 3 rooms reach the cutoff together | 120 seconds |

Reading a ready explanation and listening are separate actions. If Listen is requested before its explanation is ready, the combined explanation-plus-audio-start target is 25 seconds for the standard input. Generation is not included in the 2-second limit for viewing an already prepared Digest.


## 7. User Interface Requirements

### 7.1 Wireframes and transition sequences

- [Interactive color WallFrame](https://daehyeopkim.github.io/SWPP_team12/docs/index.html#welcome)
- [Full WallFrame](https://daehyeopkim.github.io/SWPP_team12/docs/wall-frame.svg)
- [Earlier Figma wireframes](https://www.figma.com/design/LDF288sqKuaDGpU4CYGAfe)

The color screens below serve as the wireframes. Screens are arranged in task order and connected by arrows labeled with the user’s action. Solid arrows show the main flow; dashed arrows show failure and recovery; dotted arrows show scheduled system activity. The screen specification in section 7.2 defines allowed inputs, outcomes, and alternative states.

The screens use sample content from the invitation-based prototype. Screen captions and arrow labels are in English; app text is in Korean. Native controls and some wording may differ from these exports. The earlier Figma file is a historical reference where it still includes video or Weekly/Monthly Digests.

**Flow A — Create a family room (User Story 1)**

![Color wireframes for room creation, invitation details, and family feed, connected by action and retry arrows](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/images/color-flow-create.png)

**Flow B — Join a family room (User Story 1)**

![Color wireframes for invitation entry, family position, membership confirmation, and invalid-invitation recovery](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/images/color-flow-join.png)

**Flow C — Publish a photo update (User Story 2)**

![Color wireframes for photo input, preview, publication, retake, permission failure, and upload retry](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/images/color-flow-post.png)

The camera view illustrates photo capture. The photo-library path also opens the same preview. A cancelled new capture keeps the earlier preview; confirming Cancel in the composer returns to the feed without publication.

**Flow D — Listen and reply to a post (User Stories 3 and 4)**

![Color wireframes for spoken updates, recording, comment review, public comments, and speech or sending failures](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/images/color-flow-reply.png)

Voice reply opens the recording controls; selecting Start begins recording. The diagram shows the active recording state. Finish prepares the draft; Send publishes the reviewed text. Speak again returns to recording controls, and Cancel returns without publication. The post’s comments view also allows typed comments. Listen and Stop control playback on the current screen.

**Flow E — Read the Daily Digest (User Story 5)**

![Color wireframes for date selection, Daily Digest, source posts, and pending, empty, and failed states](https://github.com/snuhcs-course/swpp-2026-project-team-12/wiki/images/color-flow-digest.png)

The WallFrame uses a dated list for selection; the native app can use a date picker for the same task. A Digest becomes ready after scheduled preparation succeeds. No posts produces an empty state, and retrying a failed result uses its original source interval.

### 7.2 Screen specification

| Screen | Inputs and actions | Result or transition | Failure or alternative state | User Stories |
| --- | --- | --- | --- | --- |
| Entry / saved memberships | Create, join, or use an already saved membership. | Open setup or the selected feed. | No saved session; expired session; recovery unavailable. | User Story 1 |
| Room creation | Name, room name, chosen room password, relationship wording preference, optional Digest time. | Invitation details; creator membership. | Missing input or creation failure. | User Story 1, User Story 5 |
| Invitation details | View/copy code; share the chosen password; open feed. | Family feed or invitation entry for another member. | Later visits do not retrieve the original password. | User Story 1 |
| Invitation entry | Code and room password. | Valid invitation opens position selection. | Invalid invitation or connection failure. | User Story 1 |
| Family position selection | Up/down levels; creator-name reset; available slot. | Name registration with selected relationship. | Occupied or unsupported position. | User Story 1 |
| Name registration | Name; confirm relationship; large-text preference. | Joined room’s feed. | Missing name or position occupied before confirmation. | User Story 1 |
| Family feed | Browse; log; open post/listening view; use bottom navigation. | Capture/select photo, post, Digest, or family list. | Empty or loading failure. | User Stories 2–5 |
| Photo input | Device camera or photo library. | Publication preview. | Camera/library unavailable, cancellation, invalid image. | User Story 2 |
| Photo preview | Optional caption; publish; retake; cancel. | Updated feed or another capture. | Upload failure retains open draft; direct library replacement is pending. | User Story 2 |
| Post and comments | Original photo/caption; comments; type comment; open listening view. | Published comment or spoken update. | Empty comments, invalid comment, failed send. | User Story 3, User Story 4 |
| Spoken update | Read explanation; listen/stop; record reply; view comments. | Playback, recording, or post detail. | Processing, explanation failure/retry, caption fallback, playback failure. | User Story 3, User Story 4 |
| Voice recording | Start; finish; cancel. | Process speech and open review. | Microphone denial, no usable speech, duration limit, processing failure. | User Story 4 |
| Comment review | Original post; recognized speech; prepared text; listen; send; speak again; cancel. | Published comment, recording, or listening view. | Preparation or publication failure. | User Story 4 |
| Daily Digest | Select date; read; listen/stop; open a source photo. | Summary or source post. | Not due, preparing, empty, failed/retry, playback failure. | User Story 5 |
| Family list | Members; invite; large-text toggle; creator-only Digest-time change. | Updated preference/time or invitation view. | Non-creator cannot change time. | User Story 1, User Story 5 |

### 7.3 User-triggered transitions

| Flow | Triggered transitions |
| --- | --- |
| Create | Entry → **Create** → Creation form → **Submit valid information** → Invitation details → **Open feed** → Family feed |
| Join | Entry → **Join** → Invitation entry → **Validate** → Position selection → **Select slot** → Name/relationship confirmation → **Join** → Family feed |
| Publish | Feed → **Log** → Photo input → **Capture or select** → Preview → **Publish successfully** → Feed |
| Retake / abandon | Preview → **Retake** → Camera → **Successful capture** → Replaced preview; Preview → **Confirm cancel** → Feed without publication |
| Listen | Feed → **Open post/listening view** → Spoken update → **Listen / Stop** → Playback started / stopped |
| Typed comment | Feed → **Open post** → Comments → **Enter text and send successfully** → Post with comment |
| Voice comment | Spoken update → **Voice reply** → Recording → **Start / Finish** → Review → **Confirm send successfully** → Post with public comment |
| Speak again / cancel | Review → **Speak again** → Recording; Review → **Cancel** → Spoken update without publication |
| Digest | Bottom navigation → **Daily Digest** → Selected date → Ready / pending / preparing / empty / failed; **Select another date or revisit** → Updated result |
| Preferences | Family list → **Toggle large text** → Updated display; creator’s family list → **Change Digest time** → Saved schedule |

Generation is a scheduled system event; selecting a date is a viewing or overdue-recovery action. Publishing does not switch the author into another family member’s identity. Different members open their own views using their own saved memberships. The current app does not continuously refresh the feed, comments, or Digest in the background.

### 7.4 Family position and relationship behavior

The creator’s name is the reference at the center of selection, without a separate “room creator” label attached to the name. Up/down controls move one generation at a time; selecting the name resets the view. Two-grandmother positions distinguish the father’s and mother’s side. Occupied positions show registered names and cannot be reclaimed. The introduction invites the user to begin with the creator when nobody else has joined, or states who is already participating when members exist.

Selection records a supported position rather than constructing an arbitrary family graph. An unregistered intermediate relative is not an active user. Feeds, post explanations, and comments use supported viewer-relative labels with a neutral fallback. A Daily Digest instead shares author names across the room, avoiding a creator-relative label that could be wrong for other viewers.

## Appendix A Review Decisions and Remaining Gaps

Resolved portions of the earlier open decisions have been incorporated into the requirements. The remaining items below are not additional approved features. Feedback is not treated as completed implementation.

| Earlier ID / source | Incorporated baseline | Still needs review or future work |
| --- | --- | --- |
| OD-01 | Default 21:00; creator-selected time; KST; cutoff interval and date semantics; posts at/after cutoff deferred. | Behavior across missing generation dates and all schedule-change cases; automatic refresh and clearer midnight date handling. |
| OD-02 | Eight supported positions; two levels each direction; occupied-slot exclusion; limited viewer-relative labels and neutral fallback. | Multiple people in the same role, additional kinship combinations, and correcting a mistaken position. |
| OD-03 / 10/5 feedback | Saved membership on the same device; 30-day session; expiry blocks access. | Re-login to the same membership, device migration, invitation/password reset. These are not currently supported. |
| OD-04 | Android 8.0+; large-text option; measurable accessibility, latency, speech-quality, concurrency, and memory targets in section 6. | Execute the defined acceptance measurements; record whether the targets are met and any corrective work. |
| OD-05 / 10/5 feedback | One photo; 10 MiB/20-million-pixel limit; 2,000-character caption; retake and open-draft retry. | Direct library-photo replacement from preview; broader draft recovery; duplicate handling after an uncertain upload result. |
| OD-06 / 10/5 feedback | Explicit start/finish; 60-second limit; recognized/prepared text review. | Whether to simplify to one state-changing recording control; long-pause usability. No automatic silence-based completion is promised. |
| OD-07 | Daily only; posts as source; explicit failed-generation retry; no push notification. | Notification scope and future periods. |
| OD-08 | Latest-first feed; oldest-first comments; explicit reload; duplicate prevention for one voice draft’s repeated send. | Automatic refresh, older-post browsing beyond the latest 100, and duplicate prevention for typed comments or photo publication retries. |
| OD-09 / 10/5 feedback | Unconfirmed recordings/drafts are not public; original audio is not posted as a reply. | External processing notice/consent, retention and deletion policy, and whether original-audio replies should be added. |

The 10/5 feedback page raises replacement photos, simpler controls, original-voice posting, and re-login. It does not establish that those features have been implemented or approved. Section 6 defines acceptance targets; technical validation and earlier discussion do not establish that those targets have already been met.

## Appendix B Acceptance Test Data

Use a consistent family scenario across UI review, generated-output evaluation, and integration testing. The following describes acceptance inputs, not completed test results.

| Material | Required checks |
| --- | --- |
| Creator, supported grandmother slot, missing intermediate parent, and an occupied slot | Join without creating a parent account; slot occupancy; inverse labels; neutral fallback. |
| Valid invitation, wrong code/password, blank fields, expired session | Admission, rejection, required inputs, and unavailable recovery. |
| Camera photo, library photo, no caption, oversize/unreadable photo, long caption | Preview, publication, limits, retake/cancel, and open-draft retry. |
| Posts by distinct authors/times; more than one comment | Latest-first feed; author information; oldest-first comments; explicit reloading. |
| Speech with a name, number, date, negation, condition, a pause, and silence | Transcription, intent preservation, no-speech behavior, manual finish, and duration limit. |
| Reviewed draft sent twice; another user’s draft | One published voice comment and draft ownership protection. |
| Two family members on separate devices/sessions and a non-member | Shared publication, private room content, persistence, and actual speech playback. |
| Posts before, exactly at, and after a known cutoff; no posts | Correct collection interval, source photos, attribution, and empty result. |
| 00:00 cutoff; completed Digest; today’s empty result with a later cutoff; failed Digest | New-date label, no early generation, preserve completed results, extend today’s empty window, retry the original failed interval. |
| Unavailable camera/microphone/network and failed processing or publication | Visible failure and recoverable next action; no false success. |
| Reference phone/service, standard and boundary inputs, one-user and five-user runs | The latency limits and timing boundaries in section 6.3; record all 20 trials per operation and their 95th percentile. |
| Thirty annotated outputs and thirty real Korean recordings | NFR-01 critical-detail/meaning checks, NFR-07 character error rate, and older-adult listening comprehension. |
| Thirty-minute mixed-use run, twenty repeated cycles, restart/expiry/cleanup cases | Concurrency success rate, app/service memory budgets, retained confirmed data, session rejection, and temporary recording cleanup. |

Annotate facts and intent that must survive generation. Multiple phrasings may pass when they preserve the same meaning. Record sample IDs, device/service conditions, expected behavior, observed result, and pass/fail reason. A passing synthetic recording or an automated service request does not replace a physical-phone test with real speech. Use of prerecorded or synthetic materials must be identified in the results.
