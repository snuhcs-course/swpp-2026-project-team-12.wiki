# Iteration 1 – Design Documentation AI Collaboration Prompt Log

Draft evidence supplement, 2026-10-09. This page records the AI-assisted process used to prepare the Iteration 1 `design.md`. It is intended to accompany `AI Collaboration Report – Iteration 1` as a Wiki sub-page and does not replace the contributions or review records of other team members.

## 1. Documentation-assistant requests from the conversation

The Korean text inside each block is retained from the conversation. Minor surrounding explanations are added only to identify the purpose of each request.

### Initial design-document request — verbatim excerpt

```text
난 이제 design.md를 작성해야해. 저 pdf가 guideline이고, 작년팀들 예시는 다음 github 주소를 보면 보일거야. 내가 이 다음 채팅에서 보내주는 파일들 바탕으로 design.md 작성해줘.
```

This request established the course guideline, previous-team example, and files supplied by the author as the basis of the draft. It did not authorize the assistant to invent implementation details that were absent from those sources.

### Repository and missing-file check — verbatim excerpt

```text
이 github 주소만 보내줘도 너가 코드를 확인할 수 있나? 혹시 부족한 거 있으면 알려줘
```

Repository links alone did not provide enough verified implementation context. The author therefore supplied the Requirements and Specifications, API contract, README files, routing file, and relevant Android Kotlin files.

### Source-location follow-up — complete request

```text
나머지 .kt 파일들이 어디 있는지 모르겠어..
```

The assistant explained how to locate the Android source files, after which the author selected and provided the relevant files. This source collection was performed by the author rather than inferred from filenames or screenshots.

### Iteration-scope check — complete request

```text
작년 팀들은 이런식으로 표현했던데 이건 최종본이고 우린 아직 iter1이니깐이렇게까진 안해도 되는걸까? 아니면 저렇게 수정할까?
```

The final decision was to document the implemented Iteration 1 architecture accurately instead of copying the greater detail or technology choices of a previous team's final document.

## 2. Adopted AI output and supporting evidence

Codex organized the supplied materials into the first structured `design.md` draft. The adopted draft contains five Mermaid diagrams and nine Markdown tables covering the client–server architecture, components, technology stack, data model, REST APIs, voice-reply sequence, and Daily Digest flow.

The draft was grounded in the Iteration 1 implementation baseline on branch `iter1_init`, commit `7c59855db7a3e420bebceaed062c569d43df5dad`. It describes the Android client, Django backend, SQLite and local media storage, OpenAI integration, ElevenLabs STT/TTS, and Cloudflare Quick Tunnel used by the prototype.

AI was used to structure and phrase the documentation and to express verified relationships as Mermaid diagrams and tables. No production application code was generated as part of this documentation task.

## 3. Limitations and corrections

The repository links and partial source set were insufficient to verify every backend model field. Some ERD fields were therefore derived from the API contract and implementation documents and were marked for confirmation against the final Django models and submission branch.

Previous-team examples included technologies that were not part of Talk Dock's current implementation. The author checked the draft against the supplied code and retained only the technologies supported by the Iteration 1 sources. Mermaid rendering and links also require a final check after Notion-to-Markdown export and GitHub Wiki upload.

## 4. Prompt refinement

The first request broadly asked for a `design.md` based on the provided materials. Follow-up requests narrowed the task by asking what evidence was missing and then supplying the relevant R&S, API, README, routing, and Kotlin source files.

This changed the task from proposal-based writing to evidence-based documentation. Unsupported assumptions were removed or labelled for verification rather than presented as completed implementation.

## 5. Manual work and attribution boundaries

The author selected the authoritative files, located and supplied the Android sources, checked the Iteration 1 scope, and reviewed the draft against the course guideline and previous-team examples. The author also decided which final-project details should remain outside the Iteration 1 document.

Before publication, the team remains responsible for confirming the ERD against the final backend models, updating the branch and commit baseline, reviewing technical wording, checking Mermaid rendering, and approving the GitHub Wiki version. AI-produced prose or diagrams should not be treated as proof that the corresponding implementation or test passed.

## 6. Publication checklist

- Keep the main `AI Collaboration Report – Iteration 1` to the required one-page length and link this prompt log as supporting evidence.
- Confirm the final branch and commit before replacing the current `iter1_init` baseline.
- Verify every entity and field against the final Django models.
- Check all Mermaid blocks, tables, and repository links after uploading the Markdown to GitHub Wiki.
- Add each member's own prompts and manual-review notes separately; do not infer another member's AI usage.
- Mark any AI-generated production code separately if such code exists outside this documentation task.
