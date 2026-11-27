---
name: synthese-recherche
description: Fait la synthèse d'entretiens, de questionnaires, de tests, de tickets, d'avis clients en thèmes classés, segments, pistes et recommandations. À utiliser sur « fais la synthèse », une pile de notes d'entretien ou de retours bruts.
license: Apache-2.0
argument-hint: "<research topic or question>"
---

# Synthesize Research

Paths: `${CLAUDE_SKILL_DIR}` = this skill's folder (in Codex: the folder that contains this SKILL.md). No script. Questions to the user: `AskUserQuestion` on Claude Code, plain chat question in Codex. Extra sources come from the services the session exposes (knowledge base, feedback or ticket tool, product analytics, meeting transcripts): describe the service, never a fixed tool name.

## Workflow

```
- [ ] 1. Inputs and question
- [ ] 2. Extract per source
- [ ] 3. Themes and priority
- [ ] 4. Write the synthesis
- [ ] 5. Check, fix, then deliver
```

### 1. Inputs and question

Accept pasted notes, files (transcripts, CSV exports, reviews), and connected sources. Ask in one message, skip what is given: type of research, number of sources/participants, the question or hypothesis, the decision it will inform. If a prior study exists in the knowledge base, compare against it.

### 2. Extract per source

For each source: observations (what they did, said, felt), verbatim quotes, behaviors, pain points and workarounds, positive signals, context (segment, use case, experience).

- Behavior beats stated preference. If someone asks for X but never uses similar features, note the contradiction.
- A workaround is an unmet need in disguise.
- Attribute quotes to a participant type ("Enterprise admin, 200 people"), never a name. A quote is evidence, not a finding.
- Intensity: emotional language, frequency, effort spent on workarounds, consequence of failure.

### 3. Themes and priority

Code every observation (generous codes, merge later), group codes into themes, check each theme against the data (enough evidence? distinct? coherent?), name it with a one-to-two-sentence definition. Count prevalence per theme ("7 of 10", never "most"). Keep outliers, contradictions and surprises: they often reveal a segment.

Priority matrix: high frequency + high impact = top; low frequency + high impact = specific segments; high frequency + low impact = quality of life; low + low = note only.

### 4. Write the synthesis

Use this structure, 5-8 findings maximum (five strong beat twenty weak), each readable on its own, ordered by frequency x impact:

```markdown
## Research Synthesis: [study]
**Method:** [..] | **Participants/sources:** [n] | **Period:** [..] | **Question:** [..]

### Executive summary
[3-4 sentences]

### Findings
#### 1. [Finding statement, one sentence]
**Evidence:** "[quote]" (participant type); [data point]
**Prevalence:** [x of y] | **Impact:** [..] | **Confidence:** High / Medium / Low
**Implication:** [what it means for the product]

### Segments (only if the data shows distinct ones)
| Segment | Behaviors | Needs and pain points | Size |

### Opportunities
| Insight | Opportunity | Impact | Effort |

### Recommendations
[Specific, tied to findings, prioritized. "Add a progress indicator to the setup flow", never "improve onboarding"]

### Open questions and next research
### Methodology notes (limits, biases)
```

Confidence: High = multiple sources and methods; Medium = suggestive; Low = early signal (two interviews make a hypothesis, not a conclusion). Separate observation ("5 of 8 clicked the wrong button") from interpretation ("the placement is confusing").

### 5. Check and deliver

- Every finding has evidence, prevalence and a confidence level.
- No finding forced into a pre-set narrative; contradictions reported, not hidden.
- Recommendations trace back to findings.

Then offer: persona documents, opportunity map, presentation, follow-up research plan, roadmap implications.

## Surveys

- Show the distribution, not only the average (3.5 may be lukewarm or split between 1s and 5s); segment before aggregating.
- Check response rate and non-response bias; be cautious on small samples and tiny deltas (0.1 NPS point is noise).
- Code open-ended answers like interview notes; themes absent from structured questions reveal what you did not ask.
- Do not read correlation as causation in cross-tabs.

## Qualitative and quantitative together

- Use quantitative data to size qualitative themes, and qualitative data to explain quantitative anomalies: "47% report difficulty with X (survey), because Y (interviews)".
- Sources that disagree are a signal: check population, stated vs actual behavior, what the metric really measures. Report the gap; do not pick a side.

## Personas

Only from behavioral clusters in the data (goals, context, usage), never demographics or imagination. 3-5 at most. Per persona: who, goals, usage, top pain points, what they value, 2-3 quotes. Size each with quantitative data when possible. A persona that changes no product decision is dropped.

## Opportunity sizing

Impact = users affected x frequency x severity. Weigh evidence strength (multiple sources, behavior over stated), strategic fit, feasibility. Show the math and assumptions, use ranges ("1,500-2,500 users a month"), rank opportunities relative to each other.
