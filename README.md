# 50 Marketing Agent Skills for Codex and Claude Code

Open-source marketing skills for Codex and Claude Code: SEO, growth strategy, go-to-market, competitor research, content, social media, email outreach, video repurposing, CRO, analytics, and client communication.

This is a public, single-catalogue collection for marketers who want an agent to produce usable work: strategy, research, SEO, content, social, lifecycle campaigns, creative briefs, reporting, and client communication. Each workflow has a defined output and a quality check.

## Publishing approved social content

Keep publishing behind the existing human-approval gate, then use
[BulkPublish](https://github.com/azeemkafridi/bulkpublish-api) to adapt,
schedule, and publish the approved content. The [BulkPublish social media
content skills](https://github.com/azeemkafridi/bulkpublish-api/tree/main/skills/social-media-content-skills)
and [API docs](https://app.bulkpublish.com/docs) describe the handoff.

Every workflow specifies the decision it supports, the inputs it needs, the deliverable it must return, and the checks that make the answer safe to use.

## Start here

Open [`marketing-skills/references/CATALOG.md`](marketing-skills/references/CATALOG.md). It is the complete, readable list of all 50 workflows in one place. You never need to hunt through 50 folders.

For agent use, install the single `marketing-skills` folder. It contains a router skill that selects the relevant workflow from the catalogue.

## The collection at a glance

| Area | Skills |
|---|---:|
| Growth strategy and GTM | 8 |
| Market and competitor intelligence | 8 |
| SEO and technical SEO | 9 |
| Content and conversion writing | 7 |
| Social and community | 5 |
| Lifecycle, outreach, and partnerships | 5 |
| Visual and video production | 4 |
| Analytics, conversion, and client operations | 4 |

## Install

### Codex

Copy `marketing-skills/` into `.agents/skills/marketing-skills/` in a project, then ask Codex to use `$marketing-skills` or describe the marketing job. Codex scans `.agents/skills` from the working directory toward the repository root. [OpenAI documentation](https://learn.chatgpt.com/docs/build-skills)

### Claude Code

Copy `marketing-skills/` into `.claude/skills/marketing-skills/`, then invoke `/marketing-skills` or ask for the matching workflow. Claude Code supports the open Agent Skills format and can load a relevant skill automatically. [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/skills)

## What makes these skills different

- **Evidence before output.** Research claims need URLs, quoted source context, or clearly labelled assumptions.
- **Original work only.** Competitor ads and posts are analysed for patterns, not copied or lightly paraphrased.
- **Decision-ready output.** Each workflow ends with a recommended next action, an owner, and a measurable signal.
- **No silent publishing.** Draft, schedule, spend, outreach, or publish only with explicit approval.
- **One source of truth.** The complete public catalogue lives in one file.

## Design principles

The collection is informed by the evidence-to-campaign pattern in Riley Brown’s public Chorus template: research public customer and competitor signals, extract hooks/offers/proof, produce original creative, and close the loop with measurement. This project is independently written and does not reproduce any proprietary templates. [Reference](https://chorus.com/templates/riley-brown)

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before proposing a new workflow or changing an existing one.

## License

MIT. See [`LICENSE`](LICENSE).
