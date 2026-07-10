# spidey-seo — a Claude Code skill for personal-brand SEO

> With great prompts comes great outputs.

A Claude Code skill that encodes a battle-tested playbook for **ranking your
own name** — including the nasty case where Google's AI Overview **merges you
with another person who has the same name** (entity conflation) and answers
questions about you with someone else's biography.

Built from a real fight: two professionals, same name, one Knowledge Graph
entity. This playbook split them.

## What it covers

- **Entity disambiguation** — `disambiguatingDescription`, locations,
  languages, `identifier`, `hasOccupation`, and the cross-site `@id` trick
  that fuses your portfolio + resume into one strong entity
- **Visible citable text** — because AI Overviews quote text, not schema
- **llms.txt with a disambiguation section** for ChatGPT / Perplexity / Claude
- **Technical kit** — robots.txt for AI crawlers, sitemap, IndexNow, GSC
- **The off-site loop** — the bio/backlink work only a human can do
- **Honesty rules** — what personal SEO can and cannot win, so the skill
  never overpromises
- **Vercel pinned-alias gotcha** — the deploy trap that silently serves
  your old build after `vercel --prod`

## Install

```bash
git clone https://github.com/Subha-jit007/claude-seo-skill ~/.claude/skills/spidey-seo
```

(Windows: clone into `%USERPROFILE%\.claude\skills\spidey-seo`.)

Then in Claude Code just describe the problem — "google mixes me up with
someone with my name", "rank my portfolio for my name" — and the skill
triggers.

## License

MIT
