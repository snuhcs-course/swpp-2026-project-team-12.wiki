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