![agent-skill-packs](assets/banner.png)

# agent-skill-packs

**Twenty-two open-source packs that give an AI agent a real job in marketing and operations: SEO, ads, tracking, content, video, offers, analytics, a CRM, a sales bot and a family assistant.**

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20any%20SKILL.md%20agent-orange) ![22 packs](https://img.shields.io/badge/packs-22-green)

Most agent "skills" are a prompt in a folder. These came out of daily work, so each pack ships the parts a prompt cannot do: scripts that count and score, gates that exit non-zero, a worked example with real output, and a list of what it will not do.

Built by [Artem Mavrin](https://github.com/mavrin-xv). MIT licensed. Works with Claude Code, Codex and any agent that reads `SKILL.md`.

## Install any pack

```bash
git clone https://github.com/mavrin-xv/seo-operator && cd seo-operator
./install.sh                 # or: ./install.sh --project
```

In Claude Code you can skip the clone: `/plugin marketplace add mavrin-xv/seo-operator`, then `/plugin install seo-operator@seo-operator`. Swap the name for any pack below. For Codex or another agent that reads `SKILL.md`, clone the pack and copy the folders under its `skills/` into that agent's skills directory, or point the agent at them in the clone. On Windows, run `install.sh` from Git Bash or WSL and type `py -3` where the docs say `python3`. After install, the pack's `README.md` and `AGENTS.md` say what to ask the owner and which command proves it works. Each pack is separate, and no two packs share a skill name, so you can install several side by side.

## The packs

### Traffic and tracking
| Pack | What it does |
|---|---|
| [seo-operator](https://github.com/mavrin-xv/seo-operator) | SEO as a weekly loop: measure, pick the one change worth the next hour, do it, check later whether it worked. |
| [google-ads-doctor](https://github.com/mavrin-xv/google-ads-doctor) | Finds where Google Ads money leaks and fixes it in order: conversions, search terms, negatives, structure. |
| [tracking-doctor](https://github.com/mavrin-xv/tracking-doctor) | Explains why pixels and analytics disagree with orders, then audits consent, server events and attribution. |
| [marketing-analytics-hub](https://github.com/mavrin-xv/marketing-analytics-hub) | One dashboard and a morning report from GA4, Search Console, Google Ads and PostHog on a Cloudflare Worker. |

### Content
| Pack | What it does |
|---|---|
| [anti-slop-kit](https://github.com/mavrin-xv/anti-slop-kit) | A grep gate, a pattern check and a critic loop that make AI-assisted writing read like its author. |
| [ai-newsroom](https://github.com/mavrin-xv/ai-newsroom) | Five blind editors and a chief editor who returns one fix list and a SHIP, FIX or REWRITE verdict. |
| [content-atomizer](https://github.com/mavrin-xv/content-atomizer) | One article or transcript into native posts per platform, each with its own angle. |
| [creator-intel](https://github.com/mavrin-xv/creator-intel) | A creator teardown from a handle: metrics, outliers, hooks, CTA and what to copy. |
| [youtube-operator](https://github.com/mavrin-xv/youtube-operator) | Topic choice, title and thumbnail before the script, a publish package and a review of what to change. |
| [content-calendar](https://github.com/mavrin-xv/content-calendar) | A self-hosted Instagram posting calendar for several accounts, with skills to set it up, add posts and run it. |

### Video
| Pack | What it does |
|---|---|
| [video-replicate-kit](https://github.com/mavrin-xv/video-replicate-kit) | Rebuilds a reference video shot by shot: measure, pick an engine per shot, render, frame-diff until it matches. |
| [social-clip-kit](https://github.com/mavrin-xv/social-clip-kit) | One social post into a short product clip with word-by-word captions on a Remotion template. |

### Offers and sales
| Pack | What it does |
|---|---|
| [offer-lab](https://github.com/mavrin-xv/offer-lab) | From a skill or an idea to a priced, tested offer with evidence caps on every score. |
| [landing-factory](https://github.com/mavrin-xv/landing-factory) | A landing page built in rounds, each round checked by scripts and screenshots. |
| [lead-magnet-factory](https://github.com/mavrin-xv/lead-magnet-factory) | A short lead magnet people finish, the comment-to-DM flow and the posts that promote it. |
| [ads-creative-lab](https://github.com/mavrin-xv/ads-creative-lab) | A paid-social creative loop: concepts, safe-zone checks, a paused launch and a read on results. |
| [telegram-sales-bot](https://github.com/mavrin-xv/telegram-sales-bot) | A Telegram sales assistant that answers from your catalog and prices orders in code. |
| [mini-crm-site](https://github.com/mavrin-xv/mini-crm-site) | A website and a CRM for a small service business on one Cloudflare Worker and one D1 database. |

### Running things
| Pack | What it does |
|---|---|
| [decision-council](https://github.com/mavrin-xv/decision-council) | Five advisors argue, review each other blind, a chairman decides, then a pre-mortem and a log entry. |
| [daily-briefing-agent](https://github.com/mavrin-xv/daily-briefing-agent) | A morning brief, an evening review and a signals digest, with every failed step printed at the top. |
| [second-brain-for-agents](https://github.com/mavrin-xv/second-brain-for-agents) | A markdown vault the agent files into, compiles into a cited wiki and cleans up with your approval. |
| [butler](https://github.com/mavrin-xv/butler) | A family assistant in a Telegram group: expenses, budgets, to-dos, birthdays and a house wiki. |

## Where to start

- You run a site and want more traffic: `seo-operator`, then `tracking-doctor`.
- You spend on ads: `google-ads-doctor` for search, `ads-creative-lab` for paid social.
- You publish with AI and it shows: `anti-slop-kit`, then `ai-newsroom`.
- You have a skill and no offer yet: `offer-lab`, then `landing-factory` and `lead-magnet-factory`.
- Your numbers live in four tools and nobody trusts them: `marketing-analytics-hub`.
- Leads from your site get lost in an inbox: `mini-crm-site`, or `telegram-sales-bot` if customers write to you in Telegram.

## What every pack has

- `README.md` with a quick start you can paste, and an "Honest limits" section.
- `skills/<name>/SKILL.md` per skill, with the detail in `references/` and the arithmetic in `scripts/`.
- `examples/` with a fictional company and the real output of each script.
- `install.sh` that backs up any skill it would overwrite.
- A skeleton, slots and a method: the scripts and steps stay, the taste (design tokens, voice, formulas, thresholds) lives in slot files you fill, and `docs/build-your-own-canon.md` in each pack says how to fill them from your own references and data. The shared method is in [docs/build-your-own-canon.md](docs/build-your-own-canon.md).
- No account names, keys or client data. Secrets come from environment variables you set.

## License

MIT for every pack. Issues and pull requests are welcome in the repo they concern.
