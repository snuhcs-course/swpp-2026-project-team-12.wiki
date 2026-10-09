# Meeting Logs
## Iteration 1
### September 28, 2026 — Iteration 1 Prototype Planning

**Time:** 22:56–23:58 KST  
**Attendees:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeonga Hong

#### Key decisions

- The prototype will cover five features: family registration, photo posts and a family feed, AI-generated messages for older family members, voice replies, and a daily digest. Weekly and monthly digests are deferred.
- Family registration will focus on a small, direct family group for the prototype. A second-generation family member will create the family space and add older and younger members.

#### Action items

- **Daehyeop:** Create the GitHub repository and set up the review rule.
- **Junha:** Share the requirements and prototype documentation by October 1.
- **Jangha:** Test candidate AI, TTS, and STT models.
- **Jeonga:** Prepare sample family photos and voice replies.

#### Next check-ins

- Brief progress check during class on **September 30**.
- Confirm the next full meeting time at that check-in.
- Build and review the prototype over the weekend ahead of the **October 7 TA check-in**.

### September 30, 2026 — Iteration 1 Prototype Requirements and Implementation Planning

**Time:** 17:40–18:40 KST  
**Attendees:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeonga Hong

### Key decisions

- Family registration will use an invitation link and password. Members will enter their name, date of birth, and relationship to the room owner to populate a family tree.
- The prototype will support a single family room. Voice and text comments will be visible to all members in that room.
- Voice recording will use a button toggle: press once to start and again to stop. This accommodates pauses and slower speech among older users.
- Daily digest generation and notification times will be configurable per room.
- The interface will use a clean color palette and simple screen transitions. A friendly animal character(12간지?) will provide animated feedback during recording.

### Action items

- **Junha:** Build the database, account creation, and family room creation and joining flows.
- **Junha:** Finalize wireframes and document detailed UI/UX specifications in Figma.
That is, Junha should fix the starting point of our project.

### Implementation notes
-

### Next check-ins

- The next meeting time and implementation deadlines were not recorded.
- Brief progress check during class on **October 2**.

### October 2, 2026 — Wireframe Review and Prototype Testing Plan

**Time:** 19:57–20:28 KST 
**Attendees:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeonga Hong

#### Key decisions

- Review the 34 wireframes and simplify screens for older users, with larger controls and less explanatory text.
- Remove the time zone selection field. Defer guided navigation and personalization from the initial prototype.
- Test a working STT, TTS, and LLM setup before deciding whether the prototype needs more advanced AI features.
- Review the TA’s feedback and update the requirements document accordingly.

#### Action items

- **Jangha:** Test candidate AI models using older adults’ speech data from AI Hub and share a recommendation.
- **Junha:** Connect the selected models, push the prototype code to a separate branch, collect hands-on feedback, and update the project schedule.
- **Daehyeop, Jeonga, Jangha:** Try the Android prototype and send feedback to Junha.
- **Junha, Daehyeop, Jeonga:** Review the requirements and design documents.
- **Daehyeop:** Investigate how to provide family context to the LLM.

#### Next check-ins

- Share model test results and prototype feedback over the weekend during light meeting on **October 5**.

### October 5, 2026 — Android Prototype Test and UI Review

**Time:** 22:48–23:14 KST 
**Attendees:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeonga Hong

#### Key decisions

- Combine each pair of audio controls into a single button that changes state: play/stop for listening and start/stop for voice replies.
- Defer user-configurable daily digest delivery times to the next iteration.
- Consider an LLM correction step for names that STT transcribes incorrectly. The team has not yet confirmed this as an implemented fix.
- For more feedback, refer to [First Demo Feedback](https://app.notion.com/p/3e4171a1e39380db9f82cdce7b794798?p=3f0171a1e39380dbab6ecb93e7952dab&pm=s)

#### Implementation notes

- Voice reply tests produced inconsistent results across devices and microphone setups. Camera capture worked after adjusting the emulator camera setting.
- An image test showed that the app did not reliably identify a person in a photo.
- The team checked the database and confirmed that the tested posts were scheduled for the next midnight digest. Digest generation still needed to be checked at that time. $\to$ we checked it!

#### Action items

- **Jeonga:** Draft the design implementation document from the requirements and specification by the evening of **October 6**.
- **Junha:** Send Jeonga the source documents and add sample images and related entries to the project schedule.
- **Daehyeop:** Clean up and push the current code.
- **Daehyeop, Junha:** Check whether the daily digest generates at midnight. $\to$ we checked it!

#### Next check-ins

- Verify the midnight digest after this meeting. $\to$ we checked it!
- Prepare for the TA meeting **Wednes day, October 7**
- Prepare the design implementation submission due **Friday, October 9**.

### October 9, 2026 — Iteration 1 Review and Iteration 2 Planning

**Time:** 21:30–21:55 KST  
**Attendees:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeonga Hong

#### Key discussion

- Reviewed the remaining Iteration 1 submissions and GitHub uploads.
- Agreed that Iteration 2 should identify a main AI feature and evaluate it with a corresponding metric. Improving the accuracy of Korean names in speech transcription was discussed as one possible focus.
- Discussed testing how additional family context affects AI responses before adding more features. A reusable test bed and the issues collected in the First Demo Feedback were suggested as starting points.

#### Action items

- Upload the Requirements & Specifications and Design Documents to the GitHub wiki.
- Upload the daily standup logs after completing this review meeting log.
- Add a main screen and `README.md` to the MVP on the `iteration-1-demo` branch.
- Submit the Iteration 1 requirements, design, project schedule, and AI collaboration report in the required formats.
- Share individual AI prompts for the AI collaboration report.

#### Iteration 2 suggestions

- Break schedule items into smaller tasks, ideally estimated at no more than two hours each.
- Investigate context compression and build test cases for the chosen AI feature.
- Consider weekly and monthly digests, AI prompted replies, and changes based on daily feedback.
- Revisit the proposal and clarify the project's technical development goals.
- Since the baseline code refactoring ends, designate a person for each app-focused branches.

#### Next check-ins

- Next meeting (iteration 2 kick off) will be  **Sun day, October 11**