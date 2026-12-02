---
name: universal-skills-router
description: Route requests to the most relevant skill in the Universal Skills Bundle across content, marketing, research, technology, finance, security, MAX development, and media production.
metadata:
  bundle: universal-skills
  version: 1.0.0
---

# Universal Skills Router

Use this entrypoint when the host loads the bundle as one skill. Select the
smallest relevant specialist from `skills/manifest.json` and read that
specialist's `SKILL.md` before doing the work.

## Routing

- Current or evidence-heavy research → `deep-research`.
- MAX bots, webhooks, mini-apps, or MAX API code → `max-messenger`.
- Content strategy, SEO, social media, community, or repurposing → the
  corresponding LobeHub marketing skill.
- Engineering, finance, legal-risk, security, operations, or product work →
  the matching `headcount-*` skill.
- Card-news visuals → `card-news-generator`.
- Web-page extraction implementation → `web-reader`.

Do not load the whole catalog by default. Preserve the selected skill's own
constraints, references, attribution, and safety rules. If two domains are
needed, load only the two relevant specialists and state the combination.

## Portability

The bundle is host-neutral. Use the adapter README for the current host, then
resolve paths relative to the bundle root. Never embed credentials in a skill,
and ask before using a credential or changing an external service.
