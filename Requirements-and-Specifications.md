# Requirements-and-Specifications

# T12 - Talk Dock Requirements and Specifications

## Contents

1. [Document Revision History](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
2. [Project Abstract](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
3. [Customer](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
4. [Competitive Landscape](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
5. [Functional Requirements](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
6. [Non-functional Requirements](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
7. [User Interface Requirements](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
8. [Review Decisions and Remaining Gaps](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
9. [Acceptance Test Data](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)
10. [Revision Sources and Traceability](https://app.notion.com/p/Requirements-and-Specifications-49f171a1e393822abc1c015e69d74400?pvs=21)

## 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| v1.1 | 2026-09-30 | Defined the initial requirements with five user stories and Given-When-Then acceptance criteria. |
| v1.2 | 2026-10-09 | Updated requirements to reflect the prototype; added CLOVA CareCall, color wireframe flows, and measurable NFR targets. |
| v1.3 | 2026-10-19 | Updated the Iteration 2 baseline for personal accounts and profile changes, text-only and multi-photo posts, ordered photo selection, aspect-ratio-aware viewing, one recording control, separate waiting/success feedback, feed refresh, simplified settings, and current-family consistency. Added account acceptance criteria and revised wireframes, test inputs, and remaining gaps. |

## 2. Project Abstract

Talk Dock (토닥) is an Android application that helps older adults and their relatives exchange everyday updates in a private family space. A member creates a personal account, creates or joins one family room using an invitation code and room password, and registers a supported family position. Members publish text alone or attach up to five photos, browse a shared feed, and read comments from relatives. Photos retain their proportions, and members can refresh the feed to retrieve recent updates. Older adults can read or listen to generated explanations of posts and reply without typing. One recording button changes from starting to finishing a recording; the app then transcribes the speech and prepares a comment for review. The comment becomes public to the family only after confirmation. Waiting feedback and a brief completion animation distinguish processing from successful publication. A Daily Digest collects eligible family posts at the room's configured time and offers reading and listening. Members can sign in again, change their displayed name or password, and choose larger text. Talk Dock aims to reduce the effort of following family news and responding across generations while preserving authorship, meaning, privacy, and a clear distinction between drafts and published content.

## 3. Customer

The general audience is families whose members live apart or cannot regularly communicate at the same time. The initial use case is a three-generation family sharing everyday text, photos, and spoken replies in Korean.

| Customer type | Need | Typical use |
| --- | --- | --- |
| Older adult | Follow family news and respond without relying on text entry. | Listen to a grandchild’s update, view the photo, and leave a spoken comment. |
| Adult family member | Bring relatives into a shared space and keep up with them around work or other commitments. | Create a room, share its invitation information, and help an older relative complete initial setup. |
| Child or grandchild | Share a small part of daily life with little effort. | Publish a short text update or several photos, then read comments from family members. |

The room creator may belong to any generation. The creator is a reference point for registration, not a fixed reference for every relationship label. A member may help an older adult with initial setup; the intended everyday experience lets the older adult listen and comment independently. This is a usability goal to evaluate, not a result already demonstrated by user testing.

## 4. Competitive Landscape

Talk Dock addresses family communication and older adults' access to everyday updates. Relevant alternatives include group-sharing applications and AI conversation services for older adults. The comparison describes their documented focus; it does not claim that other products cannot offer similar features.

| Alternative | Documented capabilities | Talk Dock's intended focus |
| --- | --- | --- |
| KakaoTalk | Group conversations, organization of chats, and editing or deleting sent messages. [Official service page](https://www.kakaocorp.com/page/service/service/KakaoTalk?tab=all) | A family-specific path from a shared update to a spoken explanation and a reviewed voice-to-text comment. |
| BAND | Photo/video attachments, albums, and management of posts and comments. [Official help center](https://help.band.us/faq/post-and-attachment) | Supported family relationship labels, accessible listening and reply controls, and a shared Daily Digest. |
| CLOVA CareCall | AI telephone conversations with older adults living alone, including follow-up conversations about health, diet, and sleep. [NAVER service announcement](https://www.navercorp.com/en/media/pressReleasesDetail?seq=30922) | AI supports communication between actual family members by explaining their posts and helping older relatives prepare replies. |

## 5. Functional Requirements

### 5.1 Scope and terminology

| Term | Meaning |
| --- | --- |
| Account | A person's login identity, displayed name, and personal password. It persists independently of this device's saved session. |
| Family room | A private space containing one family's members, posts, comments, and Daily Digests. Each account can create or join one room in the current baseline. |
| Room creator | The member who creates the room and controls its invitation password and Daily Digest time. The creator is the reference for joining positions. |
| Family-tree position | One of the supported relationship positions relative to the creator. An available position does not represent an active account until someone joins. |
| Post / update | A published text update, a set of one to five photos with optional text, or both text and photos. |
| Spoken update | A generated explanation of a post, shown as text and available to listen to. |
| Voice comment | Text prepared from a member's speech, reviewed by that member, and published under a post for the entire room. The original recording is not published. |
| Daily Digest | A dated, room-wide summary of eligible posts, with available source photos and a listening option. |
| Saved account | An account previously signed in on this device. Choosing a saved account changes the signed-in identity; it is not family-room switching within one account. |

| Scope | Features |
| --- | --- |
| Current functional baseline | Personal registration and login; re-login to an existing membership; displayed-name and password changes; one family room per account; invitation-based creation/joining; supported family positions; text-only posts; camera input or ordered selection of up to five library photos; draft photo removal/reselection; family feed and pull-to-refresh; photo browsing without forced square cropping; supported viewer-relative labels and post explanations; typed and reviewed voice comments; one recording control; separate waiting and confirmed-publication feedback; configurable Daily Digests, date selection, listening controls, and a larger-text preference. |
| Outside the current baseline | Video posts; Weekly/Monthly Digests; recurring reminders; push notifications; voice cloning; proactive conversations; full voice navigation; calendar integration; arbitrary or freely editable family trees; family-room switching/leaving; post editing/deletion; original-audio replies; direct editing of a prepared voice comment; password reset; voice replies rewritten into youth slang. |
| Feedback or integration awaiting a decision | Simpler password rules; account recovery without the existing password; expanded relationship support; broader draft recovery and uncertain-upload duplicate handling; recording-processing disclosure and retention policy; Android access to the separately available post-question service. See Appendix A. |

The initial platform is Android 8.0 or later. The interface, explanations, transcription, and speech playback are initially in Korean. This document is in English. Sharing, generation, and speech processing require a connection to the configured service and, where applicable, available external speech/AI services. Scheduled Digests also require the scheduling service to be running. Installing an APK alone does not supply these services. Newly supplied photos, text, and recordings must be processed; prepared sample responses do not replace the real workflow.

These requirements describe user-visible behavior. Provider names, model versions, endpoints, database structures, image-decoding algorithms, and deployment commands belong in Design Documentation. Numerical limits describe the current baseline or explicitly labeled acceptance targets. Requirements are not proof that every device, deployment, or generated output has passed testing. Key stories for final user acceptance testing must be selected by the end of Iteration 3 and then kept fixed. This revision does not make that selection; User Stories 1-5 retain their identities, and account management is added as User Story 6.

### 5.2 User Stories

#### User Story 1: Create or join one family room

**As a** signed-in family member, **I want** to create or join a family room and register my place in its family structure, **so that** I can share updates with relatives under my own identity.

**Acceptance Criteria:**

- **Scenario 1: Create a room**
    - **Given** my account does not yet belong to a room and I have entered a room name and room password
    - **When** I confirm creation with the default Daily Digest time or a selected time
    - **Then** the room is created with me as its creator. The invitation screen shows the invitation code and the room password I just supplied. I can copy the code and open the feed. The default Digest time is 21:00 Korea Standard Time.
- **Scenario 2: Missing input or failed creation**
    - **Given** required room information is missing or creation cannot be completed
    - **When** I submit the form
    - **Then** the app identifies missing information or reports failure, does not claim success, and lets me correct the input or return.
- **Scenario 3: Validate an invitation**
    - **Given** my account has no room and I have an invitation code and room password
    - **When** I submit valid details
    - **Then** I see the creator-centered position view and registered members. Invalid details keep me outside the room and do not reveal its members or protected content.
- **Scenario 4: Select a supported position**
    - **Given** the invitation is valid
    - **When** I use the up/down controls and choose an available position
    - **Then** I can select up to two generations above or below the creator. Supported positions are father, mother, paternal grandmother, maternal grandmother, son, daughter, grandson, and granddaughter. Selecting the creator's name resets the reference view.
- **Scenario 5: Confirm membership**
    - **Given** I have selected an available position
    - **When** I confirm the displayed relationship and text-size preference
    - **Then** I join using my existing account name and reach the room feed. A grandmother can join without the intermediate parent having an account; no account is created for that unregistered parent.
- **Scenario 6: Occupied or missing position**
    - **Given** a position is occupied or no valid position has been selected
    - **When** I view or submit registration
    - **Then** an occupied position cannot be selected or claimed by another member, including when it becomes occupied after I opened the selection screen.
- **Scenario 7: View and invite relatives**
    - **Given** I belong to a room
    - **When** I open Family Room, Settings, or invitation details
    - **Then** I can view registered members and supported relationship labels or view/copy the invitation code. Later invitation views ask me to share the originally chosen room password; they do not reveal that stored password.
- **Scenario 8: Restore the actual current family**
    - **Given** my account has a valid saved session
    - **When** I reopen the app, sign in, or choose that saved account
    - **Then** the app confirms the current family with the service before opening its feed. If the saved family differs, the confirmed family is used and a stale post draft is not carried into that family.
- **Scenario 9: Block additional rooms**
    - **Given** my account already belongs to a family
    - **When** I open Family Room or attempt another creation/join request
    - **Then** creation/join buttons are hidden and the service rejects additional membership without creating another room or membership. The current room and the destination of posts remain unchanged.
- **Scenario 10: Check a membership that changed during setup**
    - **Given** I opened creation/joining while my account had no family, but another device has since added a membership
    - **When** I submit or complete setup
    - **Then** the app rechecks the current family, prevents an additional membership, and shows the actual current family rather than accepting a different creation/join response as the posting destination.
- **Scenario 11: Current-family check fails**
    - **Given** my saved family cannot be confirmed because the service is unavailable
    - **When** the app tries to restore access
    - **Then** it reports the problem and does not open a cached family feed as if it had confirmed that room. An invalid or expired session requires re-login as specified in User Story 6.

**Notes:**

Each supported position has one occupant per room; this does not model two sons, two daughters, siblings of the creator, or an arbitrary extended family. The invitation password differs from each person's account password. Existing historical multiple memberships are not deleted by this revision; the service's established current room remains authoritative, and new memberships are blocked until explicit room switching is supported.

#### User Story 2: Publish a text or photo update

**As a** family member, **I want** to write a short update and optionally attach photos, **so that** I can share everyday moments even when I have no photo.

**Acceptance Criteria:**

- **Scenario 1: Compose text alone**
    - **Given** I belong to a room and have opened the composer
    - **When** I enter non-blank text of at most 2,000 characters and publish without photos
    - **Then** the text-only post is saved under my identity and appears in the family feed without an empty photo panel.
- **Scenario 2: Choose library photos in order**
    - **Given** the app has access to at least one library photo
    - **When** I open the photo picker, enable multiple selection if needed, select up to five photos, and choose Next
    - **Then** a preview and numbered selection indicate the chosen order. Tapping a selected photo deselects it. The composer receives photos in that order; an attempted sixth selection is rejected without removing the existing five.
- **Scenario 3: Capture a photo**
    - **Given** the device camera is available
    - **When** I capture a photo and accept it
    - **Then** the composer displays that photo with the current text. Capturing a replacement replaces the current photo set with that one photo only after capture succeeds; cancelling capture retains the earlier draft.
- **Scenario 4: Review or change attached photos**
    - **Given** the composer contains selected photos and text
    - **When** I remove a photo or open the library picker again and confirm a new selection
    - **Then** removal preserves the remaining order and text. Confirming a new library selection replaces the earlier set; cancelling the picker keeps the earlier set. Removing all photos still allows a non-blank text-only post.
- **Scenario 5: Publish photos with or without text**
    - **Given** one to five valid photos are attached and text is empty or at most 2,000 characters
    - **When** I publish and the service confirms storage
    - **Then** the post records my identity and posting time, preserves photo order, and becomes visible in my current family feed. Older single-photo posts remain viewable.
- **Scenario 6: Reject empty or invalid input**
    - **Given** both text and photos are empty, text exceeds 2,000 characters, or an attached photo is unreadable or exceeds the supported limits
    - **When** I attempt publication
    - **Then** the app or service rejects the input with a visible explanation. At most five photos are accepted, each at most 10 MiB and 20 million pixels, with a combined photo size at most 30 MiB. A partially valid selection is not published as a successful complete post.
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
    - **Then** the local draft is discarded and the feed opens without creating a post.

**Notes:**

The first selected photo is the representative photo, while every accepted photo remains part of the post. The main post viewer preserves photo proportions rather than forcing a square; small selection thumbnails may use cropped previews. Retry retention does not guarantee recovery after clearing app data, changing devices, or every interruption. Duplicate prevention after an uncertain upload result remains open. Video is outside this baseline.

#### User Story 3: Browse and understand family posts

**As a** family member, **I want** to browse family posts and read or listen to explanations of them, **so that** I can understand my relatives’ daily updates in a way that is comfortable for me.

**Acceptance Criteria:**

- **Scenario 1: Browse the feed**
    - **Given** my room contains posts
    - **When** I open or revisit the family feed
    - **Then** I see the most recent posts first, with author name, supported relationship, posting time, supplied text and photos, and comment count. Text-only posts have no photo panel. The current feed shows up to the latest 100 posts.
- **Scenario 2: Supported relationship labels**
    - **Given** registered information supports a relationship between me and an author
    - **When** I view their post or explanation
    - **Then** the author’s name is accompanied by that supported relationship from my perspective. When a specific label cannot be established, the app uses a neutral label such as “가족” rather than inventing a relationship.
- **Scenario 3: Empty feed or failed loading**
    - **Given** the room has no posts or loading fails
    - **When** I open the feed
    - **Then** an empty state provides a logging action, while a failed request reports a problem without implying that loading succeeded.
- **Scenario 4: Read an explanation**
    - **Given** a text-only or photo-containing post exists
    - **When** I open its listening view
    - **Then** I see the original text, any photos, and author information alongside a generated explanation, or an indication that it is being prepared. A text-only post does not require a photo before it can be explained.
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
- **Scenario 8: Explicit feed refresh**
    - **Given** I am at the top of the feed and no other refresh is active
    - **When** I pull down or use the feed refresh action
    - **Then** a visible indicator remains until the request completes, and the feed retrieves recent posts. Another refresh does not start concurrently. If the pull-to-refresh request fails, the existing posts remain visible, the indicator stops, and the app reports the failure so I can retry.
- **Scenario 9: Browse multiple photos without distortion**
    - **Given** a post has several photos with different proportions
    - **When** I swipe, choose a thumbnail, use Previous/Next, or open a photo for a larger view
    - **Then** I can navigate in publication order and identify the current photo number. The main image keeps its original proportions without forced square cropping or decorative blue side bands. Thumbnail crops are previews and do not change the stored photo.

**Notes:**

For a creator whose information supports “손자” and a grandmother who joined in the appropriate position, their views can show “손자 준하” and “할머니 영희”. When the creator’s gender-specific label is unspecified, “손주” is used. Other member-to-member combinations have limited coverage and may use “가족”. This is a supported-position system, not general kinship inference.

A presentation photo captioned “오늘 발표 끝 ㅋㅋ” supports saying the author finished a presentation. It does not establish that they won an award or received a good evaluation. These are meaning-based criteria, not exact required sentences. Generated-output correctness still requires evaluation.

#### User Story 4: Write and read family comments

**As a** family member, **I want** to write a comment or draft one by speaking, review voice comments before publication, and read comments from relatives, **so that** I can participate in family conversations using the input method I prefer.

**Acceptance Criteria:**

- **Scenario 1: Publish a typed comment**
    - **Given** I am viewing a post and have entered a non-empty comment of at most 2,000 characters
    - **When** I confirm sending it
    - **Then** it appears under that post with my name and supported relationship, and every member of the room can see it after loading the post.
- **Scenario 2: Start and complete recording**
    - **Given** microphone access is available and the recording screen shows one primary recording button labeled "말하기 시작"
    - **When** I press it to start speaking
    - **Then** recording begins and that same button changes to "다 말했어요". Pressing it again ends recording and begins preparing the comment draft; the screen does not show separate Start and Finish buttons together. Recording is limited to 60 seconds; reaching the limit ends recording and leaves it available for explicit submission for processing.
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
- **Scenario 11: Confirmed comment feedback**
    - **Given** I have sent a typed comment or confirmed a reviewed voice comment
    - **When** the service confirms publication
    - **Then** the waiting view is removed before a centered joyful-grandchild animation and "댓글을 달았어요!" appear for approximately three seconds. The post then opens with its comments. Other loading actions do not display this publication-success animation, and failure never displays it.

**Notes:**

“대협이 고생했다고 전해줘” may become “대협아 수고 많았다”; “올 수 있으면 와” must not become “꼭 와”. Exact phrasing may vary while meaning stays intact. The current flow publishes text, not the original recording. Direct editing of recognized speech or the prepared voice draft is not available; the user can speak again. Recognized speech used for preparation is limited to 2,000 characters. Typed comments and text/photo uploads do not yet have the same confirmed duplicate-prevention behavior as a repeated send of one voice draft.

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
    - **Then** I can read the summary, view available photos from eligible posts, start/stop/restart speech playback, and open a source post from its photo. Text-only posts can contribute to the summary without supplying a photo. The summary is shared by the room and names its authors; it is not rewritten separately for each viewer’s relationship labels.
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

#### User Story 6: Manage my account and return to my family

**As a** family member, **I want** to sign in with my own account and update my displayed name or password, **so that** I can return to the same family identity and keep my account information current.

**Acceptance Criteria:**

- **Scenario 1: Register a personal account**
    - **Given** I have no account
    - **When** I submit a unique valid username, a displayed name of 1-40 characters, a valid account password, and my relationship-wording preference
    - **Then** an account is created and I can proceed to family setup. A duplicate username or missing/invalid input is rejected without claiming registration succeeded.
- **Scenario 2: Use the current password policy**
    - **Given** I am registering or changing my personal password
    - **When** I submit a password that is shorter than 10 or longer than 128 characters, lacks a digit, contains only numbers, is commonly used, or is too similar to my username/name under the current policy
    - **Then** the request is rejected with guidance. The client checks length and digit presence; further service validation may reject a value that passes those initial checks. A failed change does not alter the stored name or password. This policy is unchanged pending the team discussion in Appendix A.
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
    - **Then** the app uses that account's session and confirms its current family before opening the feed. This does not create another membership or switch family rooms within a single account.
- **Scenario 9: Log out**
    - **Given** I am signed in
    - **When** I choose Log out and the service confirms it
    - **Then** the current session is revoked, its saved account entry is removed from this device, and the welcome screen opens. The account, family membership, and published content are preserved.

**Notes:**

A personal password is different from the shared family invitation password. Lost-password reset, username changes, relationship-position correction, and changing the account's relationship-wording preference after registration are outside the current baseline. Signing in again on another device is supported; transferring an unsent draft or a device-specific larger-text preference is not promised. Changing the debug service address clears saved account sessions and requires login to the selected service.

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
| NFR-06 Persistence and sessions | Preserve 100% of 20 confirmed posts, 20 confirmed comments, 3 completed Digests, and the saved account identity/membership through 10 app restarts and 3 service restarts with the same persistent storage. Sessions remain valid for 30 days from issue and grant 0 protected access after expiry. Sending one reviewed voice draft 10 times creates exactly 1 comment. | Compare IDs and content before and after restarts. Use controlled time to check just before and at expiry. Re-login to the same persistent service must restore the account and membership, including on another device. Clearing app data does not retain local drafts/preferences, and service-storage loss remains outside this guarantee. Verify that password changes revoke prior sessions and rejected profile changes leave stored data unchanged. |
| NFR-07 Korean speech usability | Aggregate STT character error rate is at most 15% across 30 real Korean recordings of 5-15 seconds. At least 4 of 5 listeners aged 60 or older correctly answer both an author question and an event question after hearing each of 5 TTS samples. No voice comment is published before confirmation. | Use at least 5 speakers, including at least 3 aged 60 or older, in a quiet room with the phone 20-40 cm away. Include names, numbers, dates, pauses, negation, and conditions. Character error rate is total insertions, deletions, and substitutions divided by total reference characters after normalizing Korean composition and removing spaces/punctuation. Correct critical details are also required by NFR-01. Synthetic samples do not substitute for these recordings. |
| NFR-08 Recording privacy | Publish 0 unconfirmed recordings or drafts. Persist 0 incoming raw-audio files in the app service. Remove on-device temporary reply recordings within 60 seconds of successful sending, cancellation, replacement, or screen exit. Display the external-processing notice before the first recording submission on a device. | Exercise each cleanup trigger 5 times, check temporary storage after 60 seconds, and inspect service storage after 20 submissions. Preserve a local recording during a recoverable processing failure until the user retries or exits. Draft-text and generated-audio retention periods remain a separate policy decision. |
| NFR-09 Concurrent use and reliability | Support 5 concurrent members across 3 rooms for a 30-minute mixed-use session with 0 app crashes, service crashes, or Android not-responding incidents. At least 99 of 100 valid non-AI operations and 19 of 20 AI workflows complete correctly. Meet section 6.3 latency limits at this load. | Mix room lookup, feed/comment reads, photo uploads, text comments, spoken updates, voice comments, and Digest viewing. Include simultaneous publication and privacy checks. Use newly supplied media and speech. Record all failures and partial completions; do not count prepared sample responses as AI success. |
| NFR-10 Memory and temporary storage | Android app total proportional set size (PSS) is at most 256 MiB ([Android memory diagnostics](https://developer.android.com/tools/dumpsys#meminfo)). Combined backend and Digest-worker resident memory (RSS) is at most 1 GiB. App-owned temporary photo/audio storage is at most 50 MiB. After 20 repeated compose-listen-reply cycles, idle app PSS is no more than 20 MiB above the warmed-up baseline. | Sample memory and temporary-storage usage every second during the 30-minute workload and maximum-size input checks. Also browse a feed of 30 posts with five photos each, including wide and tall images; inspect initial loading, thumbnail sizing, scrolling, navigation away, and queued work for off-screen views. Images that leave the visible area must not retain unbounded display allocations. Emulator/mock-service results are diagnostic evidence and do not establish the physical-device target. Warm up with 3 complete cycles before the growth check; compare 60-second idle medians before and after 20 cycles. Count only the app process for PSS and service/worker processes for RSS; exclude the OS, external camera app, and external AI infrastructure. This does not cap permanent family media stored on the service. |

### 6.3 Operation-specific latency limits

All limits use the 95th-percentile rule in section 6.1. The photo, explanation, voice, and speech limits cover complete user-visible operations, including required external processing.

| Operation and timing boundary | Input or state | Limit |
| --- | --- | --- |
| Open feed/comments or select an already prepared Digest, to the complete requested text and visible media thumbnails | The family workload in section 6.1; up to 20 currently visible thumbnails totaling at most 2 MiB | 2 seconds |
| Submit valid creation/invitation/join information or a typed comment, to success confirmation | Valid inputs within their functional limits | 2 seconds |
| Upload, to the confirmed new post appearing in the feed | One photo at most 2 MiB and at most 200 text characters | 5 seconds |
| Upload, to the confirmed new post appearing in the feed | One valid photo at the 10 MiB / 20-million-pixel boundary; text at most 2,000 characters | 15 seconds |
| Open an uncached spoken update, to its explanation being available for reading | One photo at most 2 MiB and at most 200 text characters | 15 seconds |
| Select Listen on a ready explanation, to audible playback starting | At most 300 Korean characters; no existing generated audio | 10 seconds |
| Select Listen, to audible playback starting | Audio already retained on the device | 1 second |
| Select Stop or leave the listening view, to audio stopping | Playback already active | 500 ms |
| Select Finish, to recognized speech and prepared comment being fully shown | Recording at most 15 seconds; recognized text at most 200 characters | 20 seconds |
| Select Finish, to recognized speech and prepared comment being fully shown | Recording at the supported 60-second boundary | 45 seconds |
| Confirm Send, to the published voice comment appearing under the post | Prepared draft already available | 2 seconds |
| Saved cutoff, to a ready Digest being retrievable | At most 20 eligible posts per room; up to 3 rooms reach the cutoff together | 120 seconds |

Reading a ready explanation and listening are separate actions. If Listen is requested before its explanation is ready, the combined explanation-plus-audio-start target is 25 seconds for the standard input. Generation is not included in the 2-second limit for viewing an already prepared Digest. Record end-to-end durations separately for text-only uploads and five-photo uploads up to the 30 MiB combined limit; their acceptance budgets require team review and must not be inferred from the one-photo limits. Keep the upload/loading result separate from the approximately three-second success animation; measure the confirmation event and the final feed arrival separately.

## 7. User Interface Requirements

### 7.1 Wireframes and transition sequences

The revised low-fidelity screen maps below describe the Iteration 2 flows. They are embedded Mermaid diagrams rendered directly by the Wiki; no separate image upload is required. Controls are labeled in English for this specification; the app uses Korean labels. Each screen shows its primary input/action, and arrows name the action or confirmed event that advances the flow. Dashed arrows and error-state boxes describe rejection, failure, and recovery. These wireframes specify behavior and are not screenshots or evidence of completed user testing.

Historical design references: [earlier interactive WallFrame](https://daehyeopkim.github.io/SWPP_team12/docs/index.html#welcome), [earlier full WallFrame](https://daehyeopkim.github.io/SWPP_team12/docs/wall-frame.svg), and [earlier Figma wireframes](https://www.figma.com/design/LDF288sqKuaDGpU4CYGAfe). These predate the account, multi-photo, and recording changes. Where they differ, the revised flows and screen specifications in this document define the baseline.

**Flow A - Account and family entry (User Stories 1 and 6)**

```mermaid
flowchart TB
    W["Welcome<br/>Register / Log in / Choose saved account"]
    A["Account form<br/>Username and personal password<br/>Registration also asks name and relationship wording"]
    C{"Service-confirmed<br/>current family?"}
    N["Family setup<br/>Create a family / Join by invitation"]
    R["Create form<br/>Room name, room password, Digest time"]
    J["Invitation entry<br/>Code and room password"]
    P["Select an available position<br/>Confirm relationship and text preference"]
    V["Verify current family after creation/joining"]
    F["Existing-family feed<br/>Posting uses the same confirmed family"]
    E["Input or invitation error<br/>Correct the form; no success claimed"]
    X["Family check failed<br/>Show error; do not open a stale-room feed"]
    B["Already a member<br/>Hide Create/Join; reject extra membership"]
    W -->|"Register or log in"| A
    A -->|"Valid account"| C
    W -->|"Valid saved account"| C
    A -.->|"Rejected input"| E
    C -->|"No membership"| N
    C -->|"Existing membership"| F
    C -.->|"Unavailable or expired session"| X
    N -->|"Create"| R
    N -->|"Join"| J
    R -->|"Confirmed creation"| V
    J -->|"Valid invitation"| P
    P -->|"Confirm joining"| V
    J -.->|"Wrong invitation"| E
    P -.->|"Occupied position"| E
    V -->|"Use authoritative family"| F
    V -.->|"Check fails"| X
    R -.->|"Membership added elsewhere"| B
    P -.->|"Membership added elsewhere"| B
    B -->|"Confirm current family"| C
    class W,A,N,R,J,P,F screen;
    class C,V info;
    class E,X,B failure;
    classDef screen fill:#FFFDF7,stroke:#E9E0D7,color:#443C38;
    classDef action fill:#F8DED9,stroke:#A64E44,color:#443C38;
    classDef info fill:#E5F2F7,stroke:#466B7B,color:#443C38;
    classDef failure fill:#FFF0EB,stroke:#A64E44,color:#443C38;
```

Registration and personal login precede family setup. A returning member goes to the service-confirmed existing family; only an account with no membership sees Create/Join. Joining continues through invitation validation, available-position selection, and confirmation. Existing members cannot create or join another room. The account form validates required fields; a failed current-family check does not open an unverified cached room.

**Flow B - Compose, select and publish (User Story 2)**

```mermaid
flowchart TB
    F["Feed<br/>Write an update"]
    C["Composer<br/>Text up to 2,000 characters<br/>Zero to five photos; remove or reselect<br/>Publish / Back"]
    G["Photo picker<br/>Preview, single/multiple selection<br/>Numbered tap order; Next / Cancel"]
    L["Selection limit<br/>Reject a sixth photo; keep the selected five"]
    K["Camera<br/>Accept a new capture or cancel"]
    V{"Non-blank text<br/>or valid photos?"}
    Q["Waiting<br/>Publication in progress"]
    S["Confirmed success<br/>Joyful-grandchild animation<br/>Upload complete; about three seconds"]
    E["Input error<br/>Correct the open draft"]
    U["Upload failed<br/>Keep text and photos; allow retry"]
    D{"Confirm discard?"}
    F -->|"Write"| C
    C -->|"Choose library photos"| G
    G -->|"Next: replace with confirmed ordered set"| C
    G -->|"Cancel: retain earlier draft"| C
    G -.->|"Attempt sixth selection"| L
    L -->|"Deselect or choose another"| G
    C -->|"Take or replace photo"| K
    K -->|"Accepted: replace set with one photo"| C
    K -->|"Cancelled: retain draft"| C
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
    class F,C,G,K screen;
    class V,Q,D info;
    class S action;
    class E,L,U failure;
    classDef screen fill:#FFFDF7,stroke:#E9E0D7,color:#443C38;
    classDef action fill:#F8DED9,stroke:#A64E44,color:#443C38;
    classDef info fill:#E5F2F7,stroke:#466B7B,color:#443C38;
    classDef failure fill:#FFF0EB,stroke:#A64E44,color:#443C38;
```

The composer can publish text alone or attach one to five photos. The picker numbers photos in tap order and rejects a sixth. Selecting a new set replaces the prior set only after confirmation; cancelling keeps the open draft. Upload failure keeps the draft and shows an error. Successful publication replaces waiting with the joyful animation and completion message before returning to the feed.

**Flow C - Browse, refresh and listen (User Story 3)**

```mermaid
flowchart TB
    F["Family feed<br/>Latest updates first<br/>Text, photos, author and comment count<br/>Write / Comments / Voice reply / Listen / Digest"]
    R["Refresh indicator<br/>One active request; top-of-feed pull gesture"]
    P["Post and comments<br/>Read text and published comments<br/>Type a comment or open listening"]
    I["Photo viewer<br/>Original proportions<br/>Swipe / Thumbnails / Previous / Next<br/>Tap for larger view; Close to return"]
    S["Spoken update<br/>Original post and author<br/>Generated explanation; Listen / Stop"]
    G["Explanation preparing<br/>Keep original post available"]
    E["Refresh failed<br/>Stop indicator; preserve existing feed<br/>Show error and allow retry"]
    X["Explanation or playback failure<br/>Retry; original-text speech where available"]
    F -->|"Pull down at top or refresh action"| R
    R -->|"Success: retrieve recent posts"| F
    R -.->|"Failure"| E
    E -->|"Retry"| R
    F -->|"Open comments/post"| P
    P -->|"Choose a photo"| I
    I -->|"Change photo"| I
    I -->|"Close"| P
    F -->|"Open listening"| S
    P -->|"Listen view"| S
    S -->|"Explanation not ready"| G
    G -->|"Ready text"| S
    G -.->|"Generation fails"| X
    S -.->|"Playback fails"| X
    X -->|"Retry"| S
    S -->|"Back; stop playback"| F
    class F,P,I,S screen;
    class R,G info;
    class E,X failure;
    classDef screen fill:#FFFDF7,stroke:#E9E0D7,color:#443C38;
    classDef action fill:#F8DED9,stroke:#A64E44,color:#443C38;
    classDef info fill:#E5F2F7,stroke:#466B7B,color:#443C38;
    classDef failure fill:#FFF0EB,stroke:#A64E44,color:#443C38;
```

Pull-to-refresh is available at the top of the feed, with a visible indicator and no overlapping refresh request. The existing feed remains visible after a failed pull refresh. Main photos preserve their proportions; thumbnails can crop their small previews. A post's text and photos remain available while its explanation is prepared or retried. Listen/Stop controls do not publish a post or comment.

**Flow D - Record, review and send a comment (User Story 4)**

```mermaid
flowchart TB
    P["Source post / listening view<br/>Voice reply"]
    I["Recording: idle<br/>One primary button: Start speaking<br/>Cancel"]
    R["Recording: active<br/>The same button now says Finish speaking<br/>Up to sixty seconds"]
    L["Duration limit reached<br/>Recording retained; wait for explicit Finish"]
    Q["Processing<br/>Transcribe, then prepare a comment draft"]
    V["Review before publication<br/>Source post, recognized speech, prepared text<br/>Listen / Send / Speak again / Cancel"]
    S["Sending<br/>Waiting feedback"]
    Y["Confirmed comment<br/>Joyful animation and Comment posted<br/>About three seconds"]
    E["Microphone or speech failure<br/>Explain and allow another recording"]
    X["Send failed<br/>Keep the reviewed draft for retry"]
    P -->|"Voice reply"| I
    I -->|"Press Start"| R
    R -->|"Press the same button: Finish"| Q
    R -->|"Sixty-second limit"| L
    L -->|"Explicit Finish"| Q
    I -.->|"Microphone unavailable"| E
    Q -.->|"Unusable speech or processing failure"| E
    E -->|"Speak again"| I
    Q -->|"Draft prepared; not published"| V
    V -->|"Speak again"| I
    I -->|"Cancel without sending"| P
    V -->|"Cancel without sending"| P
    V -->|"Confirm Send"| S
    S -->|"Service confirms publication"| Y
    S -.->|"Publication fails"| X
    X -->|"Review and retry"| V
    Y -->|"Open published comments"| P
    class P,I,R,V screen;
    class L,Q,S info;
    class Y action;
    class E,X failure;
    classDef screen fill:#FFFDF7,stroke:#E9E0D7,color:#443C38;
    classDef action fill:#F8DED9,stroke:#A64E44,color:#443C38;
    classDef info fill:#E5F2F7,stroke:#466B7B,color:#443C38;
    classDef failure fill:#FFF0EB,stroke:#A64E44,color:#443C38;
```

The initial button says "말하기 시작". After recording starts, that same button says "다 말했어요". Pressing it finishes recording and starts transcription/preparation; reaching the duration limit leaves the recording available for explicit processing. The review screen shows recognized speech, prepared text, and the source post. Send publishes only after confirmation; Speak again and Cancel do not publish. Typed comments use the same waiting-then-success publication feedback without the voice-review stage.

**Flow E - Daily Digest and settings (User Stories 1, 5 and 6)**

```mermaid
flowchart TB
    F["Feed<br/>Daily Digest entry"]
    D["Daily Digest<br/>Select date or history<br/>Read / Listen / Stop / Source photos"]
    C{"Result state?"}
    N["Not due<br/>Show scheduled time"]
    W["Preparing<br/>Check again"]
    E["Empty<br/>No family updates in the interval"]
    X["Failed<br/>Explicit generation retry"]
    R["Ready<br/>Shared summary and available source photos"]
    S["Settings tab<br/>Larger text; coral invitation card; members<br/>Edit account; creator-only Digest time<br/>Saved accounts; logout<br/>No duplicate Digest or Family Room shortcuts"]
    A["Edit account<br/>Read-only username; displayed name<br/>Optional current/new password fields"]
    P["Preferences / invitation<br/>Save local text size or view/copy invitation code"]
    Y["Creator schedule<br/>Choose and save daily time"]
    B["Rejected change<br/>Correct input; keep stored account unchanged"]
    F -->|"Open Daily Digest"| D
    D -->|"Retrieve selected date"| C
    C -->|"Not due"| N
    C -->|"Processing"| W
    C -->|"No eligible posts"| E
    C -.->|"Generation failure"| X
    C -->|"Ready"| R
    W -->|"Check again"| D
    X -->|"Retry same interval"| D
    R -->|"Select another date or revisit"| D
    F -->|"Settings bottom tab"| S
    S -->|"Edit account"| A
    A -->|"Valid save; rotate session if password changes"| S
    A -.->|"Invalid name/password or wrong current password"| B
    B -->|"Correct form"| A
    S -->|"Text preference or invitation"| P
    P -->|"Return"| S
    S -->|"Creator only"| Y
    Y -->|"Saved"| S
    class F,D,S,A,P,Y screen;
    class C,N,W,E,R info;
    class X,B failure;
    classDef screen fill:#FFFDF7,stroke:#E9E0D7,color:#443C38;
    classDef action fill:#F8DED9,stroke:#A64E44,color:#443C38;
    classDef info fill:#E5F2F7,stroke:#466B7B,color:#443C38;
    classDef failure fill:#FFF0EB,stroke:#A64E44,color:#443C38;
```

The bottom navigation contains Feed (소식), Family Room (가족방), and Settings (설정). Daily Digest is entered from the feed. Settings contains the larger-text control, family invitation, members, account editing, owner-only Digest-time setting, saved-account selection, and logout. It does not repeat the old "하루 요약 보기" or "가족방 보기" shortcut buttons. The invitation card uses the coral action style. Digest viewing, processing, and failure states use ordinary loading/retry feedback rather than the post/comment completion animation.

### 7.2 Screen specification

| Screen | Inputs and actions | Result or transition | Failure or alternative state | Stories |
| --- | --- | --- | --- | --- |
| Welcome / saved accounts | Register, log in, choose an account previously signed in on this device. | Account form or current-family confirmation. | No saved account; invalid/expired session requires login. | 1, 6 |
| Registration / login | Username, personal password; name and relationship wording at registration. Password visibility toggle. | Signed-in account, then family setup or confirmed existing feed. | Missing input, duplicate username, rejected password, incorrect credentials, unavailable service. | 6 |
| Current-family confirmation | Automatic check after startup/login/account selection and during family setup. | Confirmed current family or Create/Join if no membership. | Failure is reported; stale family feed is not used as confirmed data. | 1, 6 |
| Family Room | Existing-family card and members, or Create/Join for an account with no family. | Existing feed or room setup. | Existing members do not see Create/Join; additional membership is rejected. | 1 |
| Room creation | Room name, shared room password, optional Digest time. | Verified room and invitation details. | Missing input, existing membership, or creation failure. | 1, 5 |
| Invitation / position / confirmation | Code, room password; available position; relationship confirmation and larger-text preference. | Membership under the signed-in identity and confirmed room feed. | Invalid invitation, occupied/unsupported position, or membership added elsewhere. | 1 |
| Invitation details | View/copy code, see/share the just-supplied password on creation, open feed. | Invite relatives or return. | Later visits do not retrieve the original room password. | 1 |
| Feed | Browse, write a post, pull down at top, open comments, listen or voice-reply, open Digest. | Refreshed feed, composer, post, voice flow, or Digest. | Empty state; initial load failure; failed pull refresh retains existing posts. | 2-5 |
| Composer | Text; library selection; camera capture; remove photos; publish; confirm discard. | Ordered post or returned feed without publication. | Empty/oversized/invalid input; failed upload retains the open draft. | 2 |
| Photo picker | Single/multiple selection, preview, numbered order, deselect, Next, Back, access controls. | Confirm up to five photos in order or cancel without replacing draft. | Empty/inaccessible library, limited permissions, removed photo, rejected sixth selection. | 2 |
| Post / photo viewer | Read text/comments; browse ordered photos by swipe, thumbnails or buttons; enlarge/close photo; type/send comment. | Current photo, published comment or listening/voice flow. | Text-only post has no empty photo panel; empty comments; image/send failure. | 3, 4 |
| Spoken update | Read explanation; Listen/Stop; voice reply; view comments. | Playback, recording, or post detail. | Preparing, failed/retry, original-text speech fallback, playback failure. | 3, 4 |
| Voice recording | One state-changing Start/Finish button; Cancel. | Record, then process and open review. | Microphone denial, unusable/short speech, duration limit, processing failure, interruption. | 4 |
| Comment review | Source post; recognized/prepared text; listen; Send; Speak again; Cancel. | Confirmed comment, a new recording, or return without publication. | Failed send retains the reviewed draft. Text is not directly editable here. | 4 |
| Waiting / publication success | Waiting indicator during a request; success requires confirmed post/comment publication. | Centered joyful animation and result message for about three seconds, then feed/post. | Failed requests show errors; ordinary loading never shows a publication-success result. | 2, 4 |
| Daily Digest | Select date/history; read; Listen/Stop; open source photos; retry/check again. | Ready summary or source post. | Not due, preparing, empty, failed/retry, playback failure. | 5 |
| Settings | Larger text; coral invitation card; members; account editing; creator-only Digest time; saved accounts; logout. | Updated preference/account/time or relevant view. | Non-owner cannot change Digest time; no redundant Digest/Family Room shortcuts. | 1, 5, 6 |
| Edit account | Displayed name; optional paired current/new password; username read-only. | Saved information; replacement session after password change. | Invalid input or wrong password leaves stored account information unchanged. | 6 |

### 7.3 User-triggered transitions

| Flow | Triggered transitions |
| --- | --- |
| First use | Welcome -> **Register successfully** -> Signed-in account -> **No membership** -> Family setup |
| Return | Welcome -> **Log in / choose saved account** -> **Confirm current family** -> Existing feed; failure -> Login or visible connection error |
| Create | Family setup -> **Create** -> Room form -> **Submit valid information** -> **Verify current family** -> Invitation -> Feed |
| Join | Family setup -> **Join** -> **Validate invitation** -> **Choose available position** -> **Confirm** -> **Verify current family** -> Feed |
| Publish | Feed -> **Write** -> Composer -> **Enter text and/or confirm photos** -> **Publish** -> Waiting -> **Confirmed** -> Joy/message -> Feed |
| Change photos | Composer -> **Open library** -> **Confirm ordered set** -> Replaced photos; **Cancel picker** -> Existing draft; **Successful capture** -> One-photo replacement |
| Browse / refresh | Feed -> **Open post** -> Detail; **Swipe/select thumbnail** -> Another photo; **Pull down at top** -> Refresh -> Updated feed or preserved feed with error |
| Listen | Feed/detail -> **Listen view** -> **Listen / Stop** -> Playback started/stopped; generation failure -> **Retry** -> Preparing |
| Typed comment | Post -> **Enter text / Send** -> Waiting -> **Confirmed** -> Joy/message -> Post with comment |
| Voice comment | Post/listening view -> **Voice reply** -> **Start** -> Same button becomes **Finish** -> **Finish** -> Processing -> Review -> **Confirm Send** -> Waiting -> **Confirmed** -> Joy/message -> Post |
| Voice alternatives | Review -> **Speak again** -> Recording; Review -> **Cancel** -> Source view without publication; failed Send -> Review with retry |
| Digest | Feed -> **Daily Digest** -> **Choose date / refresh** -> Ready, not due, preparing, empty or failed; failed -> **Retry** -> Preparing |
| Preferences / account | Settings -> **Toggle text size** -> Updated display; **Edit account / Save** -> Updated name/password; creator -> **Set Digest time** -> Saved schedule |

Generation is a scheduled service event; selecting a date is a viewing or overdue-recovery action. Publishing does not switch the author into another member's identity. Other relatives see confirmed content after refreshing or reopening the relevant view. There is no promise of continuous background synchronization, push notification, or automatic midnight rollover.

### 7.4 Visual and interaction consistency

Primary actions use soft coral, supporting/information panels use pale sky blue, and screens use a warm off-white background with dark text. The invitation card follows the coral action style. Text labels and icons accompany important actions; color alone does not distinguish success, recording, selection, or errors. Main photos preserve their proportions, while gallery thumbnails may crop previews. Loading and success are sequential full-screen states, keeping their text and character animation legible.

Large-text mode increases selected text and action labels and is retained for that saved account on the device. Accessibility dimensions and contrast remain acceptance targets in section 6; a visual redesign alone does not establish that all of those targets have passed measurement.

### 7.5 Family position and relationship behavior

The creator's name is the center reference for position selection. Up/down controls move one generation at a time; selecting the name resets the view. The two grandmother positions distinguish the father's and mother's side. Occupied positions show registered names and cannot be reclaimed. An unregistered intermediate relative is not an active user. Posts and comments use supported viewer-relative labels with a neutral fallback; the room-wide Daily Digest uses author names rather than one viewer's kinship labels.

## Appendix A Review Decisions and Remaining Gaps

Completed feedback is incorporated above. Items in the last column are not silently added as approved features or represented as completed implementation.

| Earlier ID / source | Incorporated baseline | Remaining decision or validation |
| --- | --- | --- |
| OD-01 | Default 21:00 KST; creator-selected time; explicit date/cutoff intervals; defer posts at/after cutoff. | Missing-date/backfill coverage, broader schedule changes, and automatic midnight refresh. |
| OD-02 | Eight supported positions; occupied-slot exclusion; supported viewer-relative labels and neutral fallback. | Multiple relatives in one role, more kinship combinations, and correcting a chosen position. |
| OD-03 / re-login feedback | Personal accounts, re-login on the same or another device, expiry handling, saved-account selection, and logout. | Lost-password reset, invitation/room-password reset, and migration of device-only drafts/preferences. |
| OD-04 | Android 8.0+; larger-text preference; measurable accessibility, latency, speech, privacy, concurrency and memory targets. | Physical-phone and older-adult testing; all typography/touch/contrast targets; sustained varied-image memory measurements. An emulator regression pass is not completion of these NFRs. |
| OD-05 / photo feedback | Text alone or up to five photos; ordered picker; removal/reselection; aspect-ratio-aware main photos; 10 MiB per photo / 30 MiB total / 20-million-pixel limits; open-draft retry. | Broader draft recovery, uncertain-result duplicate prevention, and latency budgets for text-only and maximum multi-photo uploads. |
| OD-06 / recording feedback | One Start/Finish button; 60-second limit; recognized/prepared text review; explicit publication confirmation. | Long-pause usability and any future silence-based completion. Neither automatic silence completion nor direct voice-draft editing is promised. |
| OD-07 | Daily only; text and photo posts as sources; date/history selection; failed-generation retry. | Notification scope, additional periods, and deployment of the required scheduling/AI services. |
| OD-08 / feed feedback | Pull-to-refresh at the top; latest-first feed; oldest-first comments; explicit reload; idempotent sending of one voice draft. | Continuous synchronization, browsing beyond the latest 100 posts, and duplicate prevention for other uncertain publication retries. |
| OD-09 / audio feedback | Voice replies publish reviewed text; unconfirmed drafts and original recordings are not public replies. | External-processing notice/consent and retention/deletion policy; original-audio replies require a separate decision. |
| Account/password review | Name/password editing, validation feedback, atomic rejection, and revocation of previous sessions after password changes. | Whether similarity/common-password rules should be simplified for the target users. Until agreed and implemented, the current policy remains in force. |
| Room-mismatch review | Hide additional-room actions, verify the service-confirmed family, reject additional memberships, and keep posting aligned with that family. | Explicit room switching/leaving and migration of historical multiple memberships. |
| Posting-feedback review | Sequential waiting and approximately three-second joyful completion feedback for posts and typed/voice comments; simplified settings navigation. | Confirm legibility, timing and task comprehension with target users. |
| Post-question service | A follow-up question capability exists in the backend. | It has no corresponding question input in the reviewed Android UI. Do not present it as an accepted end-to-end Android feature until the interaction and its acceptance criteria are agreed and implemented. |

The UAT story selection must be finalized by the end of Iteration 3. This revision keeps it pending rather than claiming approval from implementation or automated tests. Measured results and their device/service conditions belong in Testing Documentation.

## Appendix B Acceptance Test Data

Use one consistent family scenario across interface review, generated-output evaluation, and integration testing. These are acceptance inputs and checks, not completed results.

| Material / scenario | Required checks |
| --- | --- |
| New account, duplicate username, missing fields, valid and invalid passwords | Registration success/rejection; length/digit guidance; service-side rejection of numeric-only/common/similar passwords; no false success. |
| Existing account on this and a second device, wrong credentials, expired/revoked session | Same identity and membership after login; protected content unavailable before successful authentication; expiry routes to login. |
| Name edit, valid password change, wrong current password, invalid or incomplete new password | Same membership, refreshed displayed name, regenerated stale wording, revoked old sessions, and no partial account change after rejection. |
| Creator, a grandmother slot, absent intermediate parent, occupied slot | Supported joining, no phantom parent account, correct supported labels and neutral fallback. |
| Wrong invitation, existing member, membership added on another device, stale saved room | Reject invalid/additional membership; hidden buttons; confirmed current family matches posting destination; failed family check never opens stale-room content. |
| Text-only post; one camera photo; one library photo; five selected in a known tap order | Text-only publication, preserved author and order, representative first photo, camera replacement and picker replacement/cancellation. |
| Sixth selection, deselection/reselection, revoked/limited photo access, missing photo | Five-photo limit without losing selected items; numbered order; accessible-only gallery and visible recovery. |
| 10 MiB / 20-million-pixel photo, 30 MiB combined set, oversize/unreadable image, 2,000-character text | Boundary acceptance and rejection; no partial successful post; rejected content retains a correctable open draft. |
| Portrait, landscape, panorama and tall photos in an ordered carousel | Main photo proportions, thumbnail selection, previous/next/swipe and full-screen close; no forced square cropping or decorative blue side bands. |
| Successful and failed post, typed-comment and voice-comment sends | Waiting before success; no overlapping waiting/joy views; correct completion wording and approximately three-second display; failure does not show success. |
| Feed with existing content, new remote post, empty feed, failed and repeated refresh attempts | Latest-first order; top-only pull gesture; no concurrent refresh; spinner stops; failed pull refresh preserves the existing feed. |
| Speech with a name, number, date, negation, condition, pause and silence | One Start/Finish button, manual finish, duration limit, accurate intent, review before publication and visible no-speech failure. |
| Reviewed draft sent twice and another member's draft | One published comment for repeated sending of that draft; draft ownership protection. |
| Two family members on separate devices, another room's member and a non-member | Shared confirmed content after reload; private room boundary; actual playback; no unconfirmed draft disclosure. |
| Text-only and multi-photo posts before, exactly at and after a known cutoff | Correct Digest interval, author attribution, inclusion of eligible text, available source photos, and no outside-interval source photos. |
| 00:00 cutoff, completed/empty/failed Digest, time moved later after today's empty result | Correct date label, no early generation, preserve completed summary, extend eligible empty window, retry original failed interval. |
| Settings in both text modes, invitation and account views | Three bottom tabs; Digest entry from feed; coral invitation; no redundant Settings shortcuts; owner-only time control and read-only username. |
| Camera/microphone/network denial and external processing failure | Visible error plus retry/return, retained recoverable draft, no false success. |
| Reference physical phone/service, standard and boundary inputs, one-user and five-user workloads | Section 6 conditions; 20 timed trials per operation and the 95th percentile; report emulator/mock results separately. |
| Thirty annotated outputs and thirty real Korean recordings | Meaning/critical-detail checks, STT character error rate and older-adult listening comprehension. |
| Thirty-minute workload, 20 repeated cycles, and 30 posts x 5 varied photos | Memory/storage budgets, off-screen image behavior, bounded thumbnail processing, navigation/cancellation, session/privacy isolation and temporary-recording cleanup. |

Annotate the facts and intent that must survive generation before running each case. Multiple phrasings may pass when they preserve meaning. Record sample IDs, app/service revisions, device and network conditions, expected behavior, observed behavior, and the pass/fail reason. Identify generated media, synthetic speech, emulators, mock services and live integrations explicitly. Automated tests or synthetic recordings do not replace physical-phone testing with real speech and target users.

## Appendix C Revision Sources and Traceability

This revision was prepared on 2026-10-19 from the existing v1.2 Wiki and the merged `iteration-2-demo` source at `00ea2d04fb0b9c5814615ecfc868b732d7888dfd`. It does not assert that a school or production server has deployed that revision. The course Requirements & Specifications Guidelines supplied with this revision require an English document, revision history, an approximately 200-word abstract, customers/competitors, at least five Connextra user stories with Given-When-Then criteria, non-functional requirements, and wireframes showing inputs, transitions and failures. The six stories and revised flows above cover those components.

| Requirement area | Evidence used to reconcile the specification |
| --- | --- |
| Personal accounts, name/password edits and validation | [Account services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/accounts/services.py) and [PR #15](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/15) |
| Text-only and multi-photo publication | [Post services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/posts/services.py) and [PR #14](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/14) |
| UI, recording, completion feedback, refresh and settings | [Android main screens](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/MainActivity.kt) and [PR #17](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/17) |
| Ordered gallery selection and photo proportions | [Photo selection](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/ui/PhotoSelection.java), [photo carousel](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/client/app/src/main/java/kr/talkdock/app/ui/PhotoCarousel.kt), and [PR #18](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/18) |
| Current-family consistency and additional-membership rejection | [Family services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/families/services.py) and [PR #19](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/19) |
| Digest interval, retry, text and photo sources | [Digest services](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/apps/digests/services.py) and [generation adapter](https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/00ea2d04fb0b9c5814615ecfc868b732d7888dfd/backend/integrations/ai/provider.py) |

Implementation references support the baseline descriptions; they do not replace user acceptance tests or the performance targets in section 6. The separate backend follow-up-question route is recorded in Appendix A because it is not exposed in the reviewed Android interface.