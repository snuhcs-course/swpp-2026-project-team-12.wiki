# Overview

## Talk Dock (토닥)

Talk Dock is a Korean family communication service for relatives living apart. Members share text/photos, listen to explanations, review voice input before posting or commenting, ask about family memories and catch up through Daily Digests. Android and desktop web share accounts and offer standard and elderly screen modes with guided help. Android also supports family activity notifications and reminders for unanswered daily questions.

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

***
## Document Revision History

| Version | Date | Username | Key Changes |
| --- | --- | --- | --- |
| 1.0 | 2026-09-30 | DaehyeopKim | Initial Draft |
| 1.1 | 2026-10-09 | JeongahHong | Finalized the final proposal |
| 1.2 | 2026-11-06 | DaehyeopKim | Updated Design Documentation for Iteration 3 at `ed296d4`: multi-room trees, Android/web, questions/memories, AI workers, media, Digests, speech and deployment. |
| 1.3 | 2026-11-06 | DaehyeopKim | Expanded Overview with Iteration 3 features, document roles, user flow, source/setup references and current boundaries. |
| 1.4 | 2026-11-06 | DaehyeopKim | Updated Requirements and Specifications to v1.4: reconciled Stories 1-6, added post QA/memory/daily-question Stories 7-9, revised wireframes, acceptance inputs, NFR gaps and current-source traceability. |
| 1.5 | 2026-11-06 | DaehyeopKim | Added Iteration 3 Prompt Log entries for TTS, UI, feature evaluation, retrieval diagnosis, and team-supplied prompts, preserving original inputs and KST timestamps. |
| 1.6 | 2026-11-06 | DaehyeopKim | Added the Iteration 3 AI Collaboration Report covering team contributions, successes, errors, prompt revisions, manual decisions, and Iteration 4 takeaways. |
| 1.7 | 2026-11-06 | DaehyeopKim | Expanded Testing Documentation with Iteration 3 AI evaluation plans, thresholds, results, failure analysis, and the Post QA evidence-selection comparison. |
| 1.8 | 2026-11-06 | DaehyeopKim | Updated Unit and Integration Testing against `ed296d4`: backend/web suites, Android tests, CI commands, and current versus historical verification evidence. |
| 1.9 | 2026-11-06 | DaehyeopKim | Updated backend/web verification at `ed296d4`: 228 passed, 4 expected live-test skips, 94.52% line coverage, and 88.83% branch coverage. |
| 1.10 | 2026-11-06 | DaehyeopKim | Added Family History Search evaluation to Testing Documentation: Full History versus Graphiti at 100/200/300 records, 540 scored cases, token/latency comparisons, and failure analysis. |
| 1.11 | 2026-11-20 | DaehyeopKim | Updated the Overview, Design Documentation and Requirements and Specifications for Iteration 4 at `f7d6039`, including screen modes, guided help, Android notifications, voice post composition and UAT follow-up changes. |
