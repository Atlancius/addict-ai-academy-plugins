---
name: plan-etude
description: "Prépare une étude auprès des utilisateurs : objectifs, méthode, participants, guide d'entretien, test d'usage, questionnaire, calendrier. À utiliser sur « plan d'étude », « guide d'entretien », « questionnaire », « test utilisateur »."
license: Apache-2.0
---

# UX Research Plan

Paths: `${CLAUDE_SKILL_DIR}` = this skill's folder (in Codex: the folder that contains this SKILL.md). No script, no runtime-specific tool. Questions to the user: plain chat question (`AskUserQuestion` on Claude Code).

Scope: planning a study and writing its instruments. Turning collected data into themes and recommendations → skill `synthese-recherche`.

## Workflow

```
- [ ] 1. Objectives and decision
- [ ] 2. Method
- [ ] 3. Participants
- [ ] 4. Instrument (guide, tasks or survey)
- [ ] 5. Plan document, checked
```

### 1. Objectives and decision

Ask, one question at a time: what decision will this study inform, what do we already know, and which 2-4 research questions must it answer. A study with no decision attached does not start.

### 2. Method

Pick one primary method by the research question; add a second only if the first cannot answer it. Figures are rules of thumb: justify any deviation.

| Method | Best for | Typical sample | Typical time |
|---|---|---|---|
| User interviews | needs, motivations, current workflow | 5-8 | 2-4 weeks |
| Usability testing | evaluating a specific design or flow | 5-8 per round | 1-2 weeks |
| Survey | quantifying attitudes and preferences | 100+ | 1-2 weeks |
| Card sorting | information architecture | 15-30 | 1 week |
| Diary study | behavior over time | 10-15 | 2-8 weeks |
| A/B test | comparing two specific design choices | enough for statistical significance | 1-4 weeks |

### 3. Participants

Screener criteria (who qualifies, who is excluded), recruitment channel, incentive, count including no-shows, consent and data handling. Real participant data stays out of shared notes beyond what the consent covers.

### 4. Instrument

- **Interview guide** (about 50 min): warm-up 5 (rapport, explain the session, ask consent to record) / context 10 (current workflow) / deep dive 20 (the topic, open questions with follow-up probes) / reaction 10 (concept or prototype) / wrap-up 5 (anything missed, thanks). Ask about past behavior, not hypotheticals; no leading questions.
- **Usability test**: 3-6 realistic task scenarios (goal, no UI wording), success criteria per task, think-aloud instruction, post-task questions.
- **Survey**: one question per research question, neutral wording, closed questions for measurement, one open question at most, pilot on 2-3 people.

### 5. Plan document

Write: context and decision, research questions, method and why, participants and screener, instrument (appended), timeline, owners, deliverables (research plan, guide, synthesis report, highlight reel of quotes and observations). Check every research question is covered by at least one instrument item and every instrument item serves a research question; fix, then deliver.
