<p align="center">
  <img src="./images/assets/brand/todak_logo.png" width="112" alt="토닥">
</p>

<h1 align="center">TalkDock (토닥)</h1>

<p align="center">
  Seoul National University · SWPP 2026 · Team 12
</p>

<p align="center">
  <a href="https://github.com/snuhcs-course/swpp-2026-project-team-12/blob/final-submission/T12_demo_video.mp4"><strong>Watch the demo</strong></a> &nbsp;·&nbsp;
  <a href="#documents"><strong>Documents</strong></a> &nbsp;·&nbsp;
  <a href="https://m.onestore.co.kr/v2/ko-kr/app/0001013271"><strong>ONEStore</strong></a>
</p>

## Making everyday connection easier

Family daily updates can be difficult to follow when small text, unfamiliar expressions, or typing become barriers. TalkDock helps older adults understand family stories and respond in their own words.

<img src="./images/teaser.png" width="100%" alt="A grandmother finds the slang in a family message confusing. TalkDock explains the post aloud and lets her reply by voice.">

TalkDock uses AI to explain posts in the context of family relationships.
Families can share photos and text, answer a daily question, or ask about a
shared memory.

## Answering questions with less context

**Motivation.** Apps that rely on paid AI APIs face an extra hurdle to profitability.
Every request adds token costs that revenue must cover on top of other operating
expenses. To keep TalkDock affordable to run as family histories grow, we reduced
the tokens needed per question without sacrificing accuracy.

**Temporally evolving knowledge graph.** TalkDock searches the family’s knowledge graph for facts and posts relevant to
each question. Compared with sending every past post to the model, this improved
accuracy on both tasks and used **78–92% fewer tokens per question**.

Each row in the [AI module tests](Testing-Documentation#4-ai-module-testing) compares **Full History → TalkDock**. Full History includes every past
post in the prompt. Token counts cover model generation and exclude embeddings.

| Task | Accuracy | Tokens per question | Average response time |
| --- | ---: | ---: | ---: |
| Family memories (270 trials) | 97.8% → **99.6%** | 32,111 → **2,480** | 1.67 → 2.22 s (+0.55 s) |
| Questions about a post (100 trials) | 79% → **85%** | 21,948 → **4,783** | 2.25 → 1.47 s (−0.78 s) |

## Documents

| Document | Purpose |
| --- | --- |
| [Project Poster](./images/team12-final-poster.pdf) | Full-size overview of TalkDock, its architecture and test results. |
| [Project Proposal](Project-Proposal) | Original problem, customers and proposed scope. |
| [Requirements and Specifications](Requirements-and-Specifications) | User stories, acceptance criteria, interface flows and non-functional targets. |
| [Design Documentation](Design-Documentation) | Architecture, data/API contracts, AI/memory paths, clients and runtime constraints. |
| [Testing Documentation](Testing-Documentation) | Test plans/results and their execution conditions. |
| [Release Readiness Report](Release-Readiness-Report) | Beta evidence, release decision and remaining risks. |
| [Meeting Logs](Meeting-Logs) | Team discussions and decisions. |
| [AI Collaboration Reports](AI-Collaboration-Report) | Five iteration reports with links to the original prompts. |
| [Prompt Log](Prompt-Log) | Recorded development prompts and interactions. |

***

## Document Revision History

<details>
<summary>View revision history</summary>

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| 1.0 | 2026-09-30 | DaehyeopKim | Created the wiki and Overview, added the initial design and meeting notes, and created pages for the proposal, requirements, testing and AI collaboration. |
| 1.1 | 2026-10-06 to 2026-10-09 | DaehyeopKim, Jeongahhh | Recorded the wireframe and Android prototype reviews. Published the project proposal and updated the Overview. |
| 1.2 | 2026-10-09 | junhaham | Published the Iteration 1 requirements and design for family onboarding, photo posts, spoken explanations, voice replies and Daily Digests. Added color wireframes and measurable non-functional targets. |
| 1.3 | 2026-10-09 to 2026-10-10 | junhaham | Published the Iteration 1 AI Collaboration Report and consolidated the prompt logs into a single page organized by contributor. |
| 2.0 | 2026-10-22 | Jeongahhh | Updated the requirements, acceptance criteria and wireframes for personal accounts, profile changes, text-only and multi-photo posts, ordered photo selection and clearer posting feedback. |
| 2.1 | 2026-10-22 | Jeongahhh | Updated the design for family membership consistency, media loading and feed refresh. Documented post summaries and follow-up questions, family-scoped Graphiti retrieval, and the revised API and data models. |
| 2.2 | 2026-10-22 to 2026-10-23 | Jeongahhh, Jangha-Lee | Added the Iteration 2 AI collaboration account and recorded prompts used for the design, implementation and evaluation work. |
| 2.3 | 2026-10-23 | Jeongahhh, Jangha-Lee | Published Testing Documentation and revised the test plans and results, including the MemoryQA evaluation. |
| 2.4 | 2026-10-22 to 2026-10-28 | DaehyeopKim | Updated the Iteration 2 meeting logs with planning, retrieval evaluation, the iteration review and decisions on the assistant UI and daily questions. |
| 3.0 | 2026-11-06 | DaehyeopKim | Updated the design for multiple family rooms, versioned family trees, Android and desktop web, Post QA, daily questions, AI workers, speech and deployment. |
| 3.1 | 2026-11-06 | DaehyeopKim | Refreshed the Overview and revised the requirements and wireframes. Updated user stories 1–6 and added stories 7–9 for post questions, cited family memories and daily questions. |
| 3.2 | 2026-11-06 | Jeongahhh | Added the heuristic evaluation method, findings and follow-up actions to Testing Documentation. |
| 3.3 | 2026-11-06 | DaehyeopKim | Added Iteration 3 meeting notes, development prompts and the AI Collaboration Report, including prompt revisions and team decisions. |
| 3.4 | 2026-11-06 | DaehyeopKim | Documented AI module evaluation thresholds, results and failure analysis, including the Post QA evidence-selection comparison. |
| 3.5 | 2026-11-06 | DaehyeopKim | Updated Android, backend and web test coverage and CI instructions. Recorded 228 passing backend/web tests, four expected skips, 94.52% line coverage and 88.83% branch coverage. |
| 3.6 | 2026-11-06 | DaehyeopKim | Added the 540-case Full History versus Graphiti evaluation at 100, 200 and 300 records, with token, latency and failure comparisons. |
| 4.0 | 2026-11-20 | DaehyeopKim | Updated the Overview, design and requirements for standard and elderly screen modes, guided help, reviewed voice captions, additional photo attachments and Android notifications. |
| 4.1 | 2026-11-20 | junhaham | Added the first acceptance testing results, deviations from the criteria and follow-up actions for the issues reported during UAT. |
| 4.2 | 2026-11-20 | DaehyeopKim | Updated automated regression coverage, CI and verification for Iteration 4. Recorded meeting decisions on elderly mode, notification behavior, UAT and alpha preparation. |
| 4.3 | 2026-11-20 | DaehyeopKim | Added the Iteration 4 AI Collaboration Report and prompt entries for the implementation, testing and follow-up work. |
| 4.4 | 2026-11-24 | Jangha-Lee | Refined the UAT scenarios and recorded results from the second cycle. Traced findings to changes in posting, draft recovery, navigation and guided help. |
| 5.0 | 2026-11-25 | Jangha-Lee | Re-ran the AI module evaluation after changes to Post QA evidence selection and Digest naming. Documented majority-vote judging, earlier-thread context and remaining failures. |
| 5.1 | 2026-11-29 | Jangha-Lee | Added the beta testing plan with participant recruitment, telemetry, AI quality checks, feedback collection and fix verification. |
| 5.2 | 2026-12-03 | Jeongahhh | Published alpha testing results, including scenario completion, usability scores, participant feedback and links to implementation follow-ups. |
| 5.3 | 2026-12-04 | Jeongahhh | Updated the design for bounded Post QA evidence selection, automatic worker supervision, telemetry, diagnostic reporting and standby snapshot replication. |
| 5.4 | 2026-12-04 | junhaham | Updated user stories and acceptance criteria after UAT and alpha testing. Covered accessible navigation, editable Android voice replies, save feedback, in-app problem reporting and the beta ANR target. |
| 5.5 | 2026-12-04 | Jangha-Lee | Added the Iteration 5 AI Collaboration Report and prompt entries, including prompt revisions, manual fixes and remaining limitations. |
| 5.6 | 2026-12-04 | DaehyeopKim | Added Iteration 5 meeting logs covering the test plan, AI evaluation, alpha feedback, beta preparation and iteration closeout. |
| 6.0 | 2026-12-13 | DaehyeopKim | Refreshed the Overview and added the project poster, reusable visual assets, and wiki editing guidance. Added beta feedback and course documentation guidelines. |
| 6.1 | 2026-12-13 | DaehyeopKim | Added the December 8, 11 and 13 meeting logs and edited earlier entries for publication. |
| 6.2 | 2026-12-13 | junhaham | Updated [Requirements and Specifications](Requirements-and-Specifications) for the final build. Linked product stories to UAT, clarified ANR measurement and added UI flows, beta follow-ups and regression checks. |
| 6.3 | 2026-12-13 | junhaham | Added 24 Android screenshots in eight walkthroughs to [R&S §7.1](Requirements-and-Specifications#71-wireframes-and-transition-sequences), alongside the existing transition diagrams. |
| 6.4 | 2026-12-13 | DaehyeopKim | Updated the [competitive landscape](Requirements-and-Specifications#4-competitive-landscape) with a five-feature comparison and source links. |
| 6.5 | 2026-12-13 | DaehyeopKim | Made all main sections in [Requirements and Specifications](Requirements-and-Specifications) collapsible. |
| 6.6 | 2026-12-13 | DaehyeopKim | Condensed [Requirements and Specifications](Requirements-and-Specifications) around final behavior, acceptance criteria and screen flows. |
| 6.7 | 2026-12-13 | junhaham | Streamlined [Design Documentation](Design-Documentation) with a system overview, feature-level navigation and source links for the final submission. |
| 6.8 | 2026-12-13 | DaehyeopKim | Updated [AI Module Testing](Testing-Documentation#4-ai-module-testing) with five module results and QA comparisons. |
| 6.9 | 2026-12-13 | DaehyeopKim | Added the [Full History comparison](Testing-Documentation#talkdock-vs-full-history) and QA performance charts. |
| 6.10 | 2026-12-13 | DaehyeopKim | Restored section headings for wiki navigation and removed nested toggles across the reports and logs. Updated the editing guide to cover per-page revision histories. |
| 6.11 | 2026-12-13 | DaehyeopKim | Linked the [AI testing evidence](Testing-Documentation#4-ai-module-testing) and recorded the evaluation criteria. |
| 6.12 | 2026-12-13 | DaehyeopKim | Masked machine-specific paths in the prompt log and removed an editor trace from the AI collaboration report. |
| 6.13 | 2026-12-13 | DaehyeopKim | Added [beta results](Testing-Documentation#8-beta-testing) for the three course testers and restored the standalone release assessment. |
| 6.14 | 2026-12-13 | DaehyeopKim | Split [AI Collaboration Reports](AI-Collaboration-Report) into five shorter reports with a shared format, prompt links and sidebar navigation. |
| 6.15 | 2026-12-13 | Jeongahhh | Fixed the [Prioritized Remediation Plan](Release-Readiness-Report#8-prioritized-remediation-plan) heading in the Release Readiness Report. |
| 6.16 | 2026-12-13 | DaehyeopKim | Updated Home with the README introduction, demo link and AI test comparison. Linked the [project poster](#project-poster) from Documents and placed the preview at the end of the page. |

</details>

## Project Poster

<p align="center">
  <a href="./images/team12-final-poster.pdf" title="Open the full-size poster PDF">
    <img src="./images/team12-final-poster.png" width="680" alt="TalkDock final project poster with app screenshots, family memory search, system architecture, and testing results">
  </a>
</p>
