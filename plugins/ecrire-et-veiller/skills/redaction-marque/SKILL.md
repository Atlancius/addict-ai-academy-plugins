---
name: redaction-marque
description: 'Rédige articles, posts, newsletters, communiqués et études de cas dans la voix de ta marque, avec des notes SEO. À utiliser sur « écris un post », « article », « post LinkedIn », « newsletter », « communiqué », « étude de cas ».'
license: Apache-2.0
argument-hint: "<content type and topic>"
user-invocable: true
---

# Draft marketing content

Paths: `${CLAUDE_SKILL_DIR}` = this skill's folder (in Codex: the folder that contains this SKILL.md). Upstream: Anthropic knowledge-work-plugins (marketing, `draft-content` + `content-creation`), Apache-2.0, see `LICENSE`.

Scope: long and short editorial formats. Conversion copy (landing, sales page, ads, email copy, headlines, hooks, CTAs) goes to [copywriting](../copywriting/SKILL.md); a multi-email flow to [marketing-email-sequence](../marketing-email-sequence/SKILL.md). Landing request: say so and hand over.

Checklist:
- [ ] 1. Brief
- [ ] 2. Brand voice
- [ ] 3. Draft
- [ ] 4. Deliver

## 1. Brief

Ask only for what is missing, in one message: content type (blog post, social post with platform, newsletter, press release, case study), topic, audience (role, pain points), 2-4 key messages, length. Facts, figures, quotes and customer names come from the user or the given sources; mark gaps `[à fournir]`, never invent a statistic, quote or result.

## 2. Brand voice

Look for a voice guide first: a file given by the user, or a `voix.md` / `brand-voice.md` in the project. It sets tone, words to use and words to avoid; announce only offers it lists as available. Several brands: one piece of content = one brand, never mix them. Brand unclear: ask before writing. No guide: ask three questions (who reads, tutoiement or vouvoiement, two words that describe the tone), else neutral professional tone. Say which voice was applied.

## 3. Draft

Default structures; adapt length to the brief.

**Blog post**: 2-3 headline options; intro with a hook (question, figure, claim or scene) and the primary keyword; 3-5 sections with descriptive H2, one idea each backed by an example or sourced figure; conclusion with one CTA; meta description. Short paragraphs, a subheading every 200-300 words, active voice, key point first in each section.

**Social post**: first line is the hook; 2-4 concise points or a short story; one CTA; 3-5 hashtags only where the platform uses them. Fit the platform's current character limit and conventions (LinkedIn: line breaks, personal angle; X: tight, thread for long; Instagram: visual-first caption); check the limit on the platform when it matters.

**Newsletter**: subject (2-3 options, concise, value or curiosity), preview text that complements the subject, one-line value statement, 2-3 scannable blocks, one primary CTA, footer with unsubscribe link and sender identity.

**Press release**: factual headline, optional subheadline, dateline, lead paragraph (who, what, when, where, why in 2-3 sentences), body with context and quotes, boilerplate, media contact. Quotes and contacts are placeholders unless supplied.

**Case study**: title "[Customer] achieves [result] with [product]"; snapshot (customer, sector, size, product, key result); challenge; solution; results with the supplied metrics; customer quote; CTA. Without real metrics and written customer approval, produce an outline with placeholders only.

**SEO (web content)**: one primary keyword and 2-3 secondary; primary keyword in title, first paragraph, one subheading, slug and meta description; descriptive image alt text; 2-3 internal links and 1-2 authoritative external links. Write for readers first. Google sets no meta description length limit and truncates snippets to the device width, so front-load the point ([Google snippets doc](https://developers.google.com/search/docs/appearance/snippet)). Public-page rules: [SEO conventions](../../../rules/conventions/conventions-seo-aeo-geo.md); audit of the published page: `audit-seo`.

## 4. Deliver

Draft first, formatted ready to paste. After it, three lines at most: voice applied, SEO notes (web content), open items to supply (data, quotes, approvals). Offer once a revision, a variation for another channel, or a visual brief; do not re-ask what was declined.
