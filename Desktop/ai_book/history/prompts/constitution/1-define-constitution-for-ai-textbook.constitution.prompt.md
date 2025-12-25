---
id: 1
title: Define Constitution for AI Textbook
stage: constitution
date: 2025-12-24
surface: agent
model: {{MODEL}}
feature: none
branch: {{BRANCH}}
user: {{USER}}
command: /sp.constitution Define constitutional rules for an AI textbook covering Physical AI and Humanoid Robotics, ensuring safety, ethical considerations, and responsible AI usage are always included.
labels: [constitution, ai-textbook, safety, ethics]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - .specify/templates/plan-template.md
 - .specify/templates/spec-template.md
 - .specify/templates/tasks-template.md
tests:
 (none)
---

## Prompt

/sp.constitution Define constitutional rules for an AI textbook covering Physical AI and Humanoid Robotics, ensuring safety, ethical considerations, and responsible AI usage are always included.

## Response snapshot

I have successfully updated the project constitution and propagated the changes to the relevant templates.

- **Version**: 1.0.0
- **Commit Suggestion**: `docs: amend constitution to v1.0.0 (principle additions + governance update)`

No manual follow-up is required.

## Outcome

- ✅ Impact: {{OUTCOME_IMPACT}}
- 🧪 Tests: {{TESTS_SUMMARY}}
- 📁 Files: {{FILES_SUMMARY}}
- 🔁 Next prompts: {{NEXT_PROMPTS}}
- 🧠 Reflection: {{REFLECTION_NOTE}}

## Evaluation notes (flywheel)

- Failure modes observed: {{FAILURE_MODES}}
- Graders run and results (PASS/FAIL): {{GRADER_RESULTS}}
- Prompt variant (if applicable): {{PROMPT_VARIANT_ID}}
- Next experiment (smallest change to try): {{NEXT_EXPERIMENT}}
