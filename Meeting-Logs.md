# Meeting Logs

## Iteration 1

<details>
<summary>View meeting notes</summary>

### September 28, 2026 — Iteration 1 Prototype Planning

**Meeting slot:** 22:56–23:58 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- The prototype will cover five features: family registration, photo posts and a family feed, AI-generated messages for older family members, voice replies, and a daily digest. Weekly and monthly digests are deferred.
- Family registration will focus on a small, direct family group for the prototype. A second-generation family member will create the family space and add older and younger members.

#### Action items

- **Daehyeop:** Create the GitHub repository and set up the review rule.
- **Junha:** Share the requirements and prototype documentation by October 1.
- **Jangha:** Test candidate AI, TTS, and STT models.
- **Jeongah:** Prepare sample family photos and voice replies.

#### Next check-ins

- Brief progress check during class on **September 30**.
- Confirm the next full meeting time at that check-in.
- Build and review the prototype over the weekend ahead of the **October 7 TA check-in**.

### September 30, 2026 — Iteration 1 Prototype Requirements and Implementation Planning

**Meeting slot:** 17:40–18:40 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Family registration will use an invitation link and password. Members will enter their name, date of birth, and relationship to the room owner to populate a family tree.
- The prototype will support a single family room. Voice and text comments will be visible to all members in that room.
- Voice recording will use a button toggle: press once to start and again to stop. This accommodates pauses and slower speech among older users.
- Daily digest generation and notification times will be configurable per room.
- Use a simple color palette, smooth screen transitions, and an animated animal character to show when recording is in progress.

#### Action items

- **Junha:** Build the database, account creation, and family room creation and joining flows.
- **Junha:** Finalize wireframes and document detailed UI/UX specifications in Figma.

#### Next check-ins

- Brief progress check during class on **October 2**.

### October 2, 2026 — Wireframe Review and Prototype Testing Plan

**Meeting slot:** 19:57–20:28 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Review the 34 wireframes and simplify screens for older users, with larger controls and less explanatory text.
- Remove the time zone selection field. Defer guided navigation and personalization from the initial prototype.
- Test a working STT, TTS, and LLM setup before deciding whether the prototype needs more advanced AI features.
- Review the TA’s feedback and update the requirements document accordingly.

#### Action items

- **Jangha:** Test candidate AI models using older adults’ speech data from AI Hub and share a recommendation.
- **Junha:** Connect the selected models, push the prototype code to a separate branch, collect hands-on feedback, and update the project schedule.
- **Daehyeop, Jeongah, Jangha:** Try the Android prototype and send feedback to Junha.
- **Junha, Daehyeop, Jeongah:** Review the requirements and design documents.
- **Daehyeop:** Investigate how to provide family context to the LLM.

#### Next check-ins

- Review model test results and prototype feedback on **October 5**.

### October 5, 2026 — Android Prototype Test and UI Review

**Meeting slot:** 22:48–23:14 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Combine each pair of audio controls into a single button that changes state: play/stop for listening and start/stop for voice replies.
- Defer user-configurable daily digest delivery times to the next iteration.
- Explore whether an LLM can correct names that speech recognition gets wrong.

#### Implementation notes

- Voice reply tests produced inconsistent results across devices and microphone setups. Camera capture worked after adjusting the emulator camera setting.
- An image test showed that the app did not reliably identify a person in a photo.
- The database showed that the test posts were scheduled for the midnight digest.

#### Action items

- **Jeongah:** Draft the design implementation document from the requirements and specification by the evening of **October 6**.
- **Junha:** Send Jeongah the source documents and add sample images and related entries to the project schedule.
- **Daehyeop:** Clean up and push the current code.
- **Daehyeop, Junha:** Checked digest generation at midnight after the meeting.

#### Next check-ins

- Prepare for the TA meeting on **Wednesday, October 7**.
- Prepare the design implementation submission due **Friday, October 9**.

### October 9, 2026 — Iteration 1 Review and Iteration 2 Planning

**Meeting slot:** 21:30–21:55 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Reviewed the remaining Iteration 1 submissions and GitHub uploads.
- Agreed that Iteration 2 should identify a main AI feature and evaluate it with a corresponding metric. Improving the accuracy of Korean names in speech transcription was discussed as one possible focus.
- Use feedback from the first demo to build repeatable tests for how family context affects AI responses.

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
- Assign an owner to each app branch once the team finishes refactoring the shared code.

#### Next check-ins

- Kick off Iteration 2 on **Sunday, October 11**.

</details>

## Iteration 2

<details>
<summary>View meeting notes</summary>

### October 11, 2026 — Iteration 2 Kickoff and Family Context Evaluation Planning

**Meeting slot:** 17:04–17:48 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Extend family context beyond names and relationships to include shared acquaintances, pets, familiar places, and past events.
- Build a complete family storyline and test bed before dividing the context implementation into separate features. Include scenarios spanning a week to a month to evaluate how the system retains changing information.
- Compare the current prototype under different context conditions: no context, names only, names and relationships, and names, relationships, and the post author. Archive the baseline results for later comparisons.
- Survey graph-based memory, retrieval, and context compression before settling on the implementation. Context preparation should support STT correction and comments that meaningfully connect to family history.
- Record task owners, test criteria, and planned validation before implementation. Prioritize the UI and backend issues collected during Iteration 1 alongside the AI work.

#### Action items

- **Jeongah:** Prepare the test-bed prompt and family storyline, including confusing Korean names, relationships, and varied speech situations, by **October 15**.
- **Junha, Jangha, Daehyeop:** Independently survey LLM memory and context-management approaches and share findings by **October 15**.
- **Team:** Run and archive baseline prototype evaluations using the test scenarios.
- **Team:** Group the remaining prototype feedback by feature and priority, then divide the implementation tasks after reviewing the survey results.

#### Next check-ins

- Hold an intermediate progress and feedback meeting at **22:00 on October 14**.
- Review the survey and test-bed work on **October 15**, then allocate coding tasks at the Friday meeting.

### October 13, 2026 — Graphiti Prototype Review and Iteration 2 Scope

**Meeting slot:** 22:05–22:57 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Focus Iteration 2 on building a Neo4j-backed Graphiti context store and passing relevant family history to the LLM.
- Defer photo-based identity recognition and image-based context matching. Continue with text-based family relationships and event history for this iteration.
- Exclude recommendations based on comparisons between different families. Keep each family's context within its own group.
- Prepare objective facts from post content before storing them as episode context, and include basic family information in the prompt.
- Explore time-based prompts or notifications that encourage relatives to follow up on family events. Keep the remaining feature scope limited while the graph and LLM integration are established.

#### Implementation notes

- Daehyeop demonstrated Graphiti's entity, episode, and community structures. Graph construction was slow enough to require background processing, while retrieval was responsive in the initial test.
- The team discussed handling changing facts through temporal information and retrieving only history relevant to the current post or question.

#### Action items

- **Daehyeop:** Complete and share the graph database construction setup by the morning of **October 14**, and add a basic family-information prefix to prompts.
- **Jangha:** Refine the format of retrieved graph information and the preprocessing needed for LLM input.
- **Junha, Jangha:** Use the shared database to connect the summary and AI features.
- **Junha:** Develop concrete cases that demonstrate why preserving family context improves the app's responses.

#### Next check-ins

- Meet around the **October 14 lab session** to review the database and integration progress.

### October 14, 2026 — AI Worker Architecture and Evaluation Design

**Meeting slot:** 15:26–16:03 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Preprocess posts into objective facts before storing family history, then use the prepared history for digest generation.
- Evaluate retrieval quality and whether generated responses use information relevant to the post. Define measurable criteria and a scoring rubric for the test scenarios.
- Refine prompts and constraints to improve response quality while considering latency and token costs for personalized summaries.
- Explore a shared character interface with animations during AI processing to make waiting easier for users.

#### Implementation notes

- Daehyeop presented a shared searching worker and a construction worker for each family. Construction workers process queued graph updates asynchronously.
- The team compared direct user questions with a flow where an LLM generates search questions before producing a response. Summary requests could involve several seconds of delay and additional model calls.

#### Action items

- **Daehyeop:** Clean up and upload the implemented worker and AI integration commits before dinner, and implement preprocessing before history storage.
- **Jangha:** Develop retrieval and response-quality metrics and a scoring rubric using the test scenarios.
- **Team:** Improve the prompts, explore the character UI, and record individual tasks in the shared document.

#### Next check-ins

- Review progress at **20:00 on October 16**.

### October 15, 2026 — UI Progress, Character Design, and Prompt Evaluation

**Meeting slot:** 21:59–22:58 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Use preset characters for the initial implementation and defer generating avatars from individual users' faces. Explore family-themed loading animations, with the final visual style still to be decided.
- Drop the paid 3D conversion tool and investigate free character and animation assets. Review a warmer, pencil-style direction after discussing concerns about the generated 3D designs.
- Test the Luna model on the same cases used for GPT-4.1 before deciding whether the model change resolves the observed errors.
- Make subject identification and avoiding invented family relationships central evaluation criteria. Also assess retrieval latency, relevance, history retention, and filtering of incorrect history.
- Add swipeable photo viewing and review the crop ratio for the multi-photo interface.

#### Implementation notes

- Jeongah demonstrated password validation and masking, multiple-photo selection with a limit of five, and separate text and voice comment controls.
- Junha's prompt tests exposed confusion about who performed an action, unsupported family relationships, nickname interpretation errors, and prompt-injection cases.
- Daehyeop outlined further worker integration and family-relationship database changes to improve how prompts identify relatives.

#### Action items

- **Daehyeop:** Switch the model for comparison testing and continue improving the worker integration and family-relationship structure.
- **Junha:** Re-run the prompt tests with Luna and prepare character design candidates for team review.
- **Jangha:** Improve image descriptions and captions, design retrieval queries, and refine the evaluation metrics.
- **Jeongah:** Improve photo swiping and cropping, investigate free character assets and their costs, and prepare a pencil-style design reference.
- **Team:** Agree on a consistent visual style and define clear success and failure criteria for AI outputs.

#### Next check-ins

- Continue the design discussion on the morning of **October 16**.
- Review implementation and evaluation progress at the **October 16 evening meeting**.

### October 16, 2026 — Family Tree Changes, Prompt Selection, and Presentation Planning

**Meeting slot:** 19:59–20:44 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Separate adding people to a family tree from selecting the joining user's position. Support relatives without registered accounts and represent parent-child and spouse relationships explicitly.
- Provide a short, post-focused summary first, then let users request family-history-based follow-up through a character button.
- Adopt the more detailed summary instructions after comparing relationship errors and prompt-injection cases. Use prompt option C for follow-up question generation, explicitly separating subjects and allowing up to five questions.
- Evaluate factual consistency, correct relationships and actions, and robustness to prompt injection. Continue discussing dataset construction and the exact scoring procedure at the next meeting.
- Submit changes through separate feature branches and pull requests, with Daehyeop reviewing the PRs.

#### Implementation notes

- Jeongah demonstrated multi-photo selection and deletion, square photo crops, larger removal controls for older users, and character placement for posting, guidance, and follow-up questions.
- The team considered collecting images and generating matching stories, as well as using an existing social-post dataset, to reduce manual test-data preparation.

#### Action items

- **Junha:** Upload the follow-up button and prompt changes on **October 17**, and prepare suitable images and test cases.
- **Jangha:** Upload the construction-related changes on **October 18** and develop the dataset and evaluation plan with Junha.
- **Daehyeop:** Prepare the system architecture and technical approach sections for the presentation, and review the feature PRs.
- **Jeongah:** Prepare the project summary, title, and concept sections, assemble the presentation, and reduce the intensity of red UI elements to improve readability.
- **Team:** Share presentation content by the next meeting so Jeongah can assemble the slides and collect feedback.

#### Next check-ins

- The next meeting was planned for **19:30 on October 17**.
- Aim to assemble the slides by **October 18**, ahead of the **October 19 evening submission deadline**.

### October 17, 2026 — Retrieval Benchmark Design and Presentation Preparation

**Meeting slot:** 17:27–17:55 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Keep the core and probe post structure, with roughly 30–40% of follow-up events assigned to other family members so retrieval cannot rely only on the original author.
- Prioritize retrieval of relevant follow-up and updated facts. Also evaluate whether responses use that evidence, reject distractors, and address relatives correctly.
- Keep the initial summary fast and focused on the current post. Retrieve family history during the follow-up question stage.
- Define reference answers using the target, value, and supporting post IDs so distractors and changed facts can be evaluated precisely.
- Compare the memory PR and construction changes using the same model and metrics. Start with about 100 posts and compare graph retrieval with supplying the full history, considering input-token cost as well as answer quality.

#### Implementation notes

- Junha reported a test set containing 40 photo posts and 60 text posts. Larger collections were discussed as a further test of context handling and retrieval cost.
- The proposed test-data format used member placeholders in captions and explicit viewer-author relationships for checking personalized responses.

#### Action items

- **Jangha:** Refine reference answers to include targets, values, and evidence post IDs, and preserve the balanced author assignment in the generated scenarios.
- **Junha, Jangha:** Run the memory and graph-construction comparisons with a shared model, dataset, and evaluation criteria.
- **Daehyeop:** Send the architecture and technical content for the presentation to Jeongah after dinner.
- **Jeongah:** Assemble the slides from the shared material and post them in the team chat that evening for feedback.

#### Next check-ins

- Meet again on **October 24**.
- Complete the presentation review before the **October 19 submission deadline**.

### October 24, 2026 — Iteration 2 Review and Testing Preparation

**Meeting slot:** 21:08–21:46 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Prioritize testing, with clear methods, metrics, and reasons for choosing them. Include a heuristic evaluation based on lecture 8-2 in the testing document, using recorded usability issues and feedback.
- Complete urgent database changes before family testing to avoid having to migrate users' existing posts and family information after deployment.
- Consolidate photo storage in the post table, replacing the separate post-photo structure with a list of image hash keys for each post.
- Review how detailed summaries for storing photo information and personalized summaries for users work together. Resolve the design choices in a separate discussion.
- Prepare for user acceptance testing with Jeongah's family. Defer the memory album and video uploads beyond the immediate implementation scope.
- Jeongah will give the next presentation, with teammates supporting the Q&A. The team also reviewed the final presentation's poster-session format.

#### Implementation notes

- The team flagged privacy concerns about family data in the web demo and requested a notice during server maintenance.
- Defer latency measurements until the search worker and LLM worker have been separated.

#### Action items

- **Junha:** Consolidate the photo database structure and start testing after **October 26**.
- **Daehyeop, Jangha:** Review and integrate the detailed and user-facing summary flows.
- **Junha, Jangha:** Run the heuristic evaluation and document the findings in the testing section.
- **Jeongah:** Refine the app icon, character alignment, and other UI elements, and coordinate family installation and testing.
- **Team:** Use the deployed app regularly, record issues and feedback, and prepare a maintenance notice image.
- **Team:** Complete the assigned urgent items marked in red by **October 25** and keep the project schedule updated.

#### Next check-ins

- Hold a focused summary-integration discussion on **October 26**, before class.
- Aim to finish the remaining implementation and readiness checks by **October 28–29** before starting family testing.
- If family testing cannot start on October 28, move it to **October 30 or later**.

### October 26, 2026 — Summary Integration and Bot UI Design

**Meeting slot:** 17:00–18:00 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Agree on the separate roles of Detailed Summaries and User Specific Summaries, including how each is stored in the database and used by the app.
- Reuse User Specific Summaries rather than generating them again for each request.
- Finalize the UI design for the Cute and Integrated Bot.

#### Implementation notes

- Identified an issue where Graphiti retrieval was not performing node searches.

#### Next check-ins

- Meet again on **October 28**.

### October 28, 2026 — Daily Request Feature Planning

**Meeting slot:** 17:00–17:40 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Add a Daily Request feature to help family members start conversations and encourage comments and new posts, addressing the professor's feedback from the midterm presentation.
- Organize Daily Requests into two groups: Post prompts with polls and multiple-choice questions, and Quest prompts with activities and open-ended questions.
- Use simple conversation starters, such as choosing a travel destination, posting a photo of the most beautiful thing seen that day, or sharing thoughts about life goals.
- Tag posts related to quests so they can be identified easily. Explore a distinct post color or other visual treatment to make Daily Requests stand out in the feed.

#### Action items

- **Jangha:** Prepare templates for polls and multiple-choice prompts.
- **Daehyeop:** Prepare templates for quests and open-ended prompts.
- **Junha:** Implement the bot and post UI for Daily Requests.
- **Jeongah:** Gather reference material for the feature by **October 29**.
- **Team:** Populate the templates with example prompts and activities.

#### Next check-ins

- Meet again on **October 30**.

</details>

## Iteration 3

<details>
<summary>View meeting notes</summary>

### October 30, 2026 — Daily Request Scope and UI Review

**Meeting slot:** 22:28–23:14 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Prioritize polls, multiple-choice questions, and open-ended conversation starters for Daily Requests. Defer the more complex quest and tagging flow, along with push notifications, to keep the iteration manageable.
- Start with 50 manually prepared questions, including balance games and tier-list topics. Defer automatic AI question generation until the team can control and review its output reliably.
- Show participants' choices and reasons in the Daily Request UI so family members can respond to one another.
- Show supporting posts below memory-search answers and link them to the original posts. Reuse the existing post UI to make the evidence easy to inspect.
- Simplify duplicate AI notices and summary labels, review font and button readability, and review the profile-image and name display to make post authors easy to identify.

#### Action items

- **Junha:** Prepare the first set of 50 questions by the evening of **October 31** and share them for feedback.
- **Junha:** Implement the supporting-post display and links for memory-search results.
- **Daehyeop:** Implement the Daily Request response UI, refine access to listening and summary controls through the bot, and deploy the current UI changes by the morning of **October 31**.
- **Jangha:** Consolidate duplicate AI notices and review the remaining UI wording.
- **Team:** Try the updated app and prepare the core features and UI for the heuristic evaluation.

#### Next check-ins

- Review the implementation and heuristic evaluation preparations on **November 1**.
- Prepare for the in-class heuristic evaluation on **November 4**.

### November 1, 2026 — Heuristic Evaluation Setup and Navigation Improvements

**Meeting slot:** 20:59–21:35 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Preload existing family scenarios and history into the evaluation database. Prepare four test accounts with older-adult and younger-family-member roles so evaluators can try the app with meaningful content.
- Cover posting, reading or listening to summaries, text and voice comments, post-related questions, memory search, and daily digests in the test scenarios. Prepare example memory questions alongside the data.
- Add a direct memory-search entry to the bottom navigation, while retaining access through the bot.
- Prioritize consistent layouts and the remaining usability issues before the evaluation. Continue to defer video uploads.

#### Implementation notes

- The team tried concurrent searches with five requests against four search workers. The small test showed no major delay, but did not establish capacity for a larger number of families.
- Graph construction still required manually starting a worker for each family. The team discussed automating this setup or sharing construction workers because additional processes could exceed the server's available memory.
- Moving the bot exposed a bug that mirrored post text, including names and dates. The team also noted thin borders and readability issues.

#### Action items

- **Daehyeop:** Apply PRs **#51 and #52** to the deployed test environment and create the evaluation accounts.
- **Junha, Jangha:** Prepare the scenario datasets, family history, and example questions for the evaluation.
- **Jangha:** Fix the four UI issues identified during hands-on testing.
- **Junha:** Add the memory-search navigation entry and fix the mirrored name and date text.
- **Junha:** Bring the course-provided test phones on **November 2**.
- **Jeongah:** Store suitable sample photos on the test phones.
- **Team:** Organize the evaluation tasks and continue reporting usability issues while using the updated app.

#### Next check-ins

- Check the test data and device setup on **November 2**.
- Complete the remaining preparation before the **November 4 heuristic evaluation**.

### November 2, 2026 — Evaluation Test Beds and Daily Digest Refinement

**Meeting slot:** 16:50–17:30 KST (offline)\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Group daily digest content by author and combine each person's activities into a coherent summary. Use a name-and-relationship label for each section so the wording does not depend on the LLM choosing the correct term of address or Korean name particle.
- Improve digest readability with bold section labels and tighter paragraph spacing, and align the calendar and memory-search screens with the rest of the app.
- Load Jangha's three-generation family scenario and Junha's MemoryQA scenario into separate family rooms on the web server for the heuristic evaluation.
- Pair icons with text for older users. Simplify the crowded header, make better use of the feed space, and keep the memory-search shortcut in the bot.
- Relax photo upload restrictions that reject images from current phones, and consider downsampling for large images.
- Re-run the graph-retrieval versus full-history comparison using the latest implementation and prompts, and inspect failed answers before drawing conclusions about retrieval quality.

#### Implementation notes

- Both evaluation family rooms were made available with preloaded posts. The team began collecting example memories and search questions for an evaluation guide.
- Missing database migrations caused AI features to fail in the test environment and were applied during the day's checks.
- Hands-on feedback indicated that the revised daily digests were better, while feed sizing and header clipping still varied across devices.
- A later benchmark run showed improved accuracy with slightly higher token use and latency. Difficult cases still failed, and the team requested the individual failures for review.

#### Action items

- **Daehyeop:** Maintain the evaluation deployment, integrate the digest changes, and adjust feed sizing and the crowded main-screen layout.
- **Jangha:** Finish the calendar and memory-search styling changes, digest formatting, and photo upload adjustments.
- **Junha, Jangha:** Run the updated retrieval comparison and share failed questions and relevant database data for investigation.
- **Junha, Jangha:** Supply the scenario memories and example questions for the evaluation guide.
- **Team:** Check the preloaded family rooms and test phones, and review the primary listening, reply, and posting controls.

#### Next check-ins

- Finish the evaluation guide and device checks before the **November 4 heuristic evaluation and TA meeting**.
- Bring the latest AI comparison results and remaining issues to the TA meeting.

### November 4, 2026 — Heuristic Evaluation Feedback and AI Testing Review

**Meeting slot:** 16:50–17:30 KST (offline)\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Review the older-user interface around three core tasks: viewing posts, replying, and posting. Pursue separate UI treatments for older and younger users, with larger visible controls and clearer post navigation for older users.
- Address the family-tree joining flow, where users can miss the next-step control below the visible area, and add photo enlargement. Consider a short tutorial and an example post in new family rooms to introduce the main actions.
- Discuss interviewing older adults about which apps they use and how they learned them, to guide the balance between onboarding help and an interface they can understand immediately.
- Improve how detailed descriptions, personalized summaries, and post Q&A connect captions with images and explain unfamiliar expressions. Allow cautious interpretation without inventing events or identities, and reduce repetitive caveats that make useful answers hard to understand.
- Rerun failed benchmark queries one at a time and compare the answers with manual searches. Check for worker congestion and timeouts.
- Keep unit and integration results distinct from AI module evaluations, and use the existing UAT criteria in the testing document. Consider adding everyday slang and image-caption interpretation cases alongside difficult memory-retrieval cases.

#### Implementation notes

- A testable APK had been submitted on **November 3**. Prompt changes and refreshed test data were checked before the evaluation, and memory searches worked in both prepared family rooms during the pre-evaluation checks.
- Prompt review found that the two-sentence limit and strict fact-only rules could omit useful explanations in personalized summaries. Changes needed to be checked across the detailed-description and user-summary stages, including cached outputs.
- The team reported digest TTS skipping author labels or repeating content, and the mobile keyboard covering part of the screen.
- Jangha reported about 93% line coverage. Update the older figure in the testing document and list passed tests and API-dependent skips separately.

#### Action items

- **Daehyeop:** Share the prompt changes in a PR, investigate the digest TTS behavior, and update affected digest regression tests.
- **Jangha:** Re-run AI module evaluations with the updated prompts, try serialized requests to investigate the benchmark discrepancy, and update the unit and integration testing figures.
- **Junha:** Check post Q&A and review the failed memory-retrieval cases with the team.
- **Team:** Consolidate heuristic evaluation feedback into UI tasks, review the remaining user stories for Iteration 3, and plan the older-user interface and onboarding improvements.
- **Team:** Validate prompt changes with newly generated descriptions and refreshed summaries so cached results do not hide their effects.

#### Next check-ins

- Aim to collect the updated AI module testing results by **November 5**.
- Carry the remaining UI improvements, prompt evaluation, and retrieval investigation into **Iteration 4** planning.

### November 6, 2026 — Iteration 3 Closeout and UAT Planning

**Meeting slot:** 21:00–22:00 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Reviewed separate feed mockups for standard and older-adult use. The older-adult design emphasized reading and listening to posts, replying, and sharing updates. The team also discussed making dates easier to scan and reconsidering how much space the assistant should occupy.
- Investigated why Post Q&A dropped relevant evidence even when retrieval found it. The shared five-item limit favored extracted facts over post descriptions stored as episodes. The team compared separate limits for facts and episodes, and found that an additional relevance-ranking call improved results at the cost of extra latency.
- Planned to start user acceptance testing (UAT) with interviews about older adults' app habits, how they learn unfamiliar apps, and when they need help. Use that feedback to refine the interface before testing the main tasks in a family setting.
- Consolidated the heuristic evaluation, unit and integration testing, and AI module results for the Iteration 3 submission.

#### Action items

- **Jeongah:** Record heuristic evaluation feedback and share the two feed mockups for review.
- **Jangha:** Update unit and integration test results and run the AI module evaluations.
- **Junha:** Complete the Post Q&A and family-memory comparisons and draft the interview guide.
- **Daehyeop:** Compare evidence-selection settings and assemble the Iteration 3 submission.
- **Junha, Jangha, Jeongah:** Collect initial interview feedback for Iteration 4.

</details>

## Iteration 4

<details>
<summary>View meeting notes</summary>

### November 9, 2026 — Older-Adult Mode and Onboarding

**Meeting slot:** 17:00–17:30 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Use the interviews to guide a simpler older-adult mode with large, visible controls for reading, posting, and replying. Make writing an update the primary feed action and keep Daily Digest and memory search available through the assistant.
- Design onboarding around family-assisted account setup and room entry. Introduce the main actions on first entry to a family room and show users where they can reopen guided help.
- Break help into short, task-specific guides so users can learn additional features when they need them.

#### Implementation notes

- The standard and older-adult screen modes were merged into the new Iteration 4 branch. Guided help was available through the assistant, and the team identified gaps in coverage for writing posts and answering the Daily Question.

#### Action items

- **Jeongah:** Finalize the first screen-mode changes for the Iteration 4 branch.
- **Junha:** Extend guided help to cover writing a post and answering the Daily Question.
- **Team:** Try the older-adult mode and review whether first-time users can find the main actions and reopen help.

### November 11, 2026 — Guided Posting and Reply Practice

**Meeting slot:** 17:00–17:30 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Compared broad screen highlights with smaller cues placed beside the active control. Keep instructions short and make the current action clear on a small screen.
- Prioritize guided practice for opening a family post, replying, and writing an update. Use the actual app screens so users can practice the controls they will encounter again.

#### Implementation notes

- Merged the guided posting and reply changes. The Android guide can narrate steps using the user's selected voice and offer reply practice on the first family post.

#### Action items

- **Jangha:** Draft the revised user stories and acceptance criteria for review.
- **Team:** Check that the tutorial cues are easy to follow and that the UAT instructions match the updated posting and reply flows.

### November 13, 2026 — Acceptance Criteria and UAT Preparation

**Meeting slot:** 21:00–22:00 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Keep six UAT user stories. Include guided help in the story about browsing and understanding family posts.
- Organize the 81 test steps by requirement, with dependent steps in execution order. Match the wording to the actual button labels and use standard mode for the classroom walkthrough.
- Keep the main walkthrough practical for a single device. Reuse the heuristic evaluation data where it fits and add fixtures for cases such as text-only posts, posts with several photos, and posts around the Digest cutoff.
- Check offline posting feedback and verify that the camera-permission instructions match what the app does.

#### Action items

- **Jangha:** Finalize the acceptance criteria, test steps, and fixture requirements.
- **Junha:** Review the guided-help and camera steps against the current app.
- **Daehyeop:** Submit the UAT worksheet after the team review.

### November 16, 2026 — Initial UAT and Android Notifications

**Meeting slot:** 17:00–17:30 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Reviewed the initial classroom UAT findings, including how invitation codes handle letter case and how users add relatives from the family tree. The walkthrough reused the earlier heuristic evaluation setup.
- Early use by older adults showed that participants needed time to learn the app and that some rarely returned to it. The team prioritized notifications for family activity and unanswered Daily Questions, with follow-up needed to see whether they encouraged return visits.

#### Implementation notes

- The team verified access after moving the deployment to the course-provided server.
- Shared an updated Android build with push notifications. Physical-device checks were needed because emulator notification behavior differed.

#### Action items

- **Daehyeop:** Check notification delivery on a physical Android device and keep the test deployment available.
- **Junha, Jeongah:** Consolidate observations from the classroom walkthrough and follow up with older-adult participants.
- **Jangha:** Check the UAT worksheet against the build and identify steps that need clearer instructions or preloaded data.

### November 18, 2026 — UAT Follow-up and TA Review

**Meeting slot:** 17:00–17:30 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Turn heuristic evaluation and UAT feedback into fixes for family-tree navigation and relationship labels, invitation-code and password feedback, and post interaction. Keep follow-up test outcomes separate from the initial results.
- Revise a copy of the UAT worksheet, verify the packet and fixtures, and check whether running the tutorial first would make the setup easier. Flag cases that need two devices and prepare for the next classroom session on **November 23**.
- Prepare the Iteration 4 TA review around the interface changes, server migration, UAT findings, and remaining work. Review Android alpha distribution and response-time checks.

#### Implementation notes

- Merged the heuristic evaluation and UAT changes in PRs **#71–#73**, including visible family-tree controls, clearer account feedback, comment inputs that remain accessible above the keyboard, and explicit voice recording and playback controls.
- Testers reported intermittent photo upload failures. The team still needed a consistent reproduction before identifying the cause.

#### Action items

- **Jeongah:** Consolidate UAT feedback and record the TA review notes.
- **Junha:** Address the app issues raised in UAT and follow up on older-adult feedback.
- **Jangha:** Update the UAT procedures and fixtures and prepare the TA review slides.
- **Daehyeop:** Integrate the usability fixes, resolve CI failures, and check the test deployment.

### November 20, 2026 — Iteration 4 Submission and Alpha Release Preparation

**Meeting slot:** 21:00–22:00 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Consolidate the Iteration 4 submission, including heuristic evaluation follow-up, initial UAT results, pending retests, and recent regression coverage. Collect each member's AI collaboration notes and update the project schedule.
- Continue investigating temporal errors in family-memory search. Compare the date a post was shared with the date its event occurred, using cases where the two dates differ.
- Prepare the Android alpha build for ONE store review by **November 22**. The team discussed comparing the current older-adult mode with a simpler version that gives the main actions more prominence.

#### Action items

- **Junha, Jangha:** Check the UAT and testing write-up and supply the latest evaluation results.
- **Daehyeop:** Add the Iteration 4 regression coverage, assemble the submission, and continue investigating the remaining memory-search failures.
- **Team:** Complete the AI collaboration and schedule entries, review the Android alpha build, and plan the older-adult interface comparison.

#### Next check-ins

- Prepare the Android review submission over the weekend.
- Rerun pending acceptance checks for photo uploads, tutorial access, recording controls, and Daily Digest access on the updated build.

</details>

## Iteration 5

<details>
<summary>View meeting notes</summary>

### November 24, 2026 — Iteration 5 Kickoff and Testing Plan

**Meeting slot:** 21:58–22:14 KST \
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Prepare the beta testing plan by **November 29** and the alpha session for **November 30**. Define metrics around the user stories, including task completion, time on task, and error rate.
- Measure latency for the main user-facing features where response time matters. Verify the second-round UAT findings against the current build.
- Batch remaining fixes into a single ONE store build where possible. Align the requirements, design, and testing documents with the current implementation and UAT results.

#### Action items

- **Daehyeop:** Share the latest test results and measure latency for the selected features. Prepare the Neo4j and technology-stack material for the final presentation and update the database and graphics sections of the design document.
- **Junha:** Summarize the implemented features for the final presentation and update the testing definitions in the wiki.
- **Jangha:** Assemble the TA review slides with the testing methods and metrics, and revise the requirements user stories to reflect UAT.
- **Jeongah, Junha:** Review the wiki for consistency with the current app.
- **Team:** Record each member's choice of team to test in the shared spreadsheet.

#### Next check-ins

- Review the plan and testing metrics at the **November 25 TA meeting**.
- Prepare for the **December 14 final presentation**.

### November 28, 2026 — Alpha Readiness and AI Testing Results

**Meeting slot:** 22:28–22:40 KST \
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Reuse a small subset of the heuristic evaluation data for alpha testing. Update Requirements and Specifications and Design Documentation after alpha testing so both can reflect any resulting changes.
- Use the completed AI module, unit, and integration testing as the basis for the write-up. Highlight the changes that improved AI accuracy or latency and show before-and-after results in the poster.

#### Implementation notes

- The build was awaiting verification ahead of alpha testing. The team planned to investigate any backend issues during the session.
- The team reviewed backup and recovery readiness and confirmed that telemetry was available for alpha testing.

#### Action items

- **Jangha:** Complete and share the alpha test worksheet for review.
- **Daehyeop:** Send Junha the AI module testing commit history and results.
- **Junha:** Summarize the major AI improvements for the testing wiki and poster using the commit history and results.
- **Team:** Review the worksheet and try the updated app before alpha testing. Report bugs and usability issues.

#### Next check-ins

- Run alpha testing on **November 30**, then revisit how to have families use the app.

### December 2, 2026 — Alpha Testing Results and Beta Preparation

**Meeting slot:** 17:00–17:30 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Review the **November 30** alpha testing feedback and use it to prioritize UI fixes for the next Android build. Junha and Jeongah divided the fixes.
- Add in-app problem reporting so testers can send feedback from the app during later testing.

#### Implementation notes

- The team submitted the beta testing plan and the Android build for ONE store review. While the build was under review, the alpha session used a directly distributed APK and a preloaded test family room.
- Jeongah consolidated the alpha feedback. Daehyeop shared server telemetry from the session, with a 95th-percentile response time of about 1.45 seconds. Memory search failed during the session and was reported restored after a configuration fix.

#### Action items

- **Junha, Jeongah:** Address the UI issues identified in alpha testing.
- **Jangha:** Add in-app problem reporting and prepare the updated Android build.
- **Team:** Review individual Iteration 5 schedule entries and update hours and status.

#### Next check-ins

- Prepare the updated Android build by **December 3**.

### December 4, 2026 — Alpha Follow-up and Iteration 5 Submission Preparation

**Meeting slot:** 16:00–16:30 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- Document the alpha testing feedback and link the fixes in the testing wiki. Prepare the Iteration 5 submission with updated requirements and design documents, UAT analysis, telemetry results, the project schedule, and AI collaboration reports.
- Review a family-summary case where the app referred to the reader in the third person. The team discussed clarifying the reader's perspective when generating summaries.

#### Implementation notes

- Added in-app problem reporting on Android. [PR #96](https://github.com/snuhcs-course/swpp-2026-project-team-12/pull/96)
- Jeongah updated Design Documentation, and Junha updated Requirements and Specifications and completed his AI collaboration report.

#### Action items

- **Jeongah:** Document the alpha feedback and the corresponding fixes in the testing wiki.
- **Daehyeop:** Consolidate the UAT results and analysis.
- **Jangha:** Document telemetry in the testing wiki, consolidate the project schedule, and outline the final poster.
- **Team:** Complete the AI collaboration reports and finish the Iteration 5 submission by **22:00 KST**.

</details>

## Final Submission

<details>
<summary>View meeting notes</summary>

### December 8, 2026 — Poster Planning and Demo Preparation

**Meeting slot:** 15:50–16:01 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Divide the poster into six sections covering motivation and alternatives, key screens, architecture, technical references, test results and improvements, and the demo.
- Leave space for the beta results until Friday’s review. Use a team build for the live demo.

#### Action items

- **Team:** Send poster sections to Jangha by **noon on December 10** and update the corresponding wiki pages.
- **Jangha:** Write the testing section and share the assembled poster by **14:00 on December 11** for review at **15:30**.
- **Jeongah, Junha:** Summarize beta feedback for the report and poster. Jeongah will also compile the product metrics from telemetry.
- **Daehyeop:** Update the meeting logs, prompt log, and wiki overview.

### December 11, 2026 — Poster Review and Beta Results

**Meeting slot:** 15:30–16:00 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key discussion

- The motivation section repeated the description of personalized AI explanations. The team suggested using the Daily Question to show how TalkDock helps families start conversations.
- Junha checked the beta logs. The [95th-percentile response time for non-AI API requests](Release-Readiness-Report) was 1,105 ms, above the 500 ms target. The team also wanted the poster to show what testers asked for alongside the performance figures.

#### Follow-up

- Daehyeop shortened the text to make room for larger type. He and Jangha also checked whether the team had introduced background uploads and family room permissions in response to user acceptance testing (UAT).
- Jangha shared the final poster PDF that evening for a last check before submission.

### December 13, 2026 — Demo and Final Submission

**Meeting slot:** 12:00–13:00 KST\
**Team:** Junha Ham, Jangha Lee, Daehyeop Kim, Jeongah Hong

#### Key decisions

- Use the latest Android build to record one demo video showing the main features. Include the release APK and the video in the repository.
- Merge the demo branch into `main`, then prepare the README and release files on a separate submission branch. Check the wiki against that version of the code.
- Summarize beta feedback in [Testing Documentation](Testing-Documentation) and keep the release assessment in the [Release Readiness Report](Release-Readiness-Report).

#### Action items

- **Jeongah:** Record the demo using the updated build.
- **Jangha:** Update the project schedule and shorten the testing page by linking to the relevant acceptance criteria.
- **Daehyeop:** Prepare the submission branch, update the README and project logs, and add the AI evaluation charts to the wiki.

</details>
