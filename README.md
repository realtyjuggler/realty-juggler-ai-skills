<img src="assets/realtyjuggler-icon.png" alt="RealtyJuggler" width="96" align="right">

# RealtyJuggler Skill

An AI skill that lets Claude, ChatGPT, Gemini and other assistants work with RealtyJuggler CRM in three ways: **Explain** how anything works and give advice (follow-up plans, lead handling, database cleanup), **Guide** realtors step by step, or **Do** the work in a browser signed in to RealtyJuggler, asking before each change. You can also ask it what it can do and how to use it.

## Links
- **Start here:** [realtyjuggler.com/ai](https://www.realtyjuggler.com/ai), how to use RealtyJuggler with AI assistants.
- **Skill download** (Claude, Gemini, coding tools): [realtyjuggler.skill](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler.skill) · same file as [realtyjuggler-skill.zip](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-skill.zip)
- **Plugin download** (ChatGPT and other plugin tools): [realtyjuggler-plugin.zip](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-plugin.zip)
- **One-file version** (ChatGPT Project): [realtyjuggler-skill-combined.md](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-skill-combined.md)
- **GitHub project:** [github.com/realtyjuggler/realty-juggler-ai-skills](https://github.com/realtyjuggler/realty-juggler-ai-skills) · [all releases](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases)
- **Install guides:** [guides/](guides/) · **Privacy policy:** [realtyjuggler.com/Privacy](https://www.realtyjuggler.com/Privacy)

The download links always give the newest version.

## Contents
- [Links](#links)
- [Notation key](#notation-key)
- [Sources](#sources)
- [Install](#install)
- [Files](#files)
- [Versions](#versions)
- [Support](#support)

## Notation key
- "Quoted text": exact on-screen label.
- A > B > C: click A, then B, then C. "Main > X" is icon X on the Main screen.
- →: leads to, then, or use this instead.
- GAP: not documented yet; the AI checks the live screen or asks you.
- "(confirm)" or "with the user's OK": the AI asks you first.
- NEVER / ALWAYS / REQUIRED: hard rules.
- Sections are split into How it works (explaining), Steps (guiding or doing) and Watch out.
- Source tags such as [V##] and [FAQ] are listed under [Sources](#sources).

## Sources
| Tag | Source | Where | Date |
|---|---|---|---|
| [LIVE] | The live RealtyJuggler app | realtyjuggler.com | Nov 2026 |
| [V##] | Video tutorial number ## | [realtyjuggler.com/Docs](https://www.realtyjuggler.com/Docs), list in `references/videos.md` | ~2021 |
| [FAQ] | Official FAQ | [realtyjuggler.com/FAQ](https://www.realtyjuggler.com/FAQ) | Nov 2026 |
| [M:Name p.N] | PDF manual, page N (Manual, Mail, Tasks, Sync, Flyers, Goals, Twilio = SMS Texting Setup, C&R = Commissions and Referrals) | [realtyjuggler.com/Docs](https://www.realtyjuggler.com/Docs) | 2022–2026 |
| [WEB: Page] | Public website page | realtyjuggler.com/Page | Nov 2026 |
| [USER] | Confirmed by the RealtyJuggler team | — | Nov 2026 |
| [RPT] | Third-party CRM review | — | Nov 2026 |

When sources disagree: live screen > videos > FAQ > manuals.

## Install
- **Claude, ChatGPT or Gemini app:** download from the [latest release](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest) (`realtyjuggler.skill` for Claude and Gemini, or the same file as `realtyjuggler-skill.zip`; `realtyjuggler-plugin.zip` for ChatGPT's Skills upload (also on releases under its old name, `realtyjuggler-chatgpt-plugin.zip`); `realtyjuggler-skill-combined.md`, the whole skill in one file, for a ChatGPT Project) and follow the guide for your app in [guides/](guides/). Don't upload the release's "Source code" files or GitHub's "Download ZIP" of this repo.
- **Claude, with automatic updates:** this repo is also a plugin marketplace. In claude.ai: "Customize" > "Plugins" > "Add" > "Add marketplace" > `realtyjuggler/realty-juggler-ai-skills`. In Claude Code: `/plugin marketplace add realtyjuggler/realty-juggler-ai-skills`, then `/plugin install realtyjuggler@realtyjuggler` (turn on auto-update for the marketplace in `/plugin` > Marketplaces).
- **Coding tools, one command ([skills.sh](https://skills.sh)):** `npx skills add realtyjuggler/realty-juggler-ai-skills` (needs Node.js). It asks which tools to install to and whether to install for you or for one project. `npx skills update` gets new versions.
- **Coding tools, by hand:** copy the whole `skills/realtyjuggler` folder into your skills folder. When upgrading, delete the old folder first.

| Tool | Personal | Project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex CLI | `~/.codex/skills/` | `.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| Antigravity (app, CLI, IDE) | `~/.gemini/config/skills/` or `~/.agents/skills/` | `.agents/skills/` |
| Several tools at once | `~/.agents/skills/` (read by Antigravity and Gemini CLI) | `.agents/skills/` |

Other tools: see [agentskills.io](https://agentskills.io). To do work (not just explain), the AI needs a browser signed in to RealtyJuggler.

## Files
- `SKILL.md`: loads every time; overview, ways of working, safety rules and which reference file to read.
- `references/*.md`: one file per topic, read only when needed.

| File | Covers |
|---|---|
| screens.md | screen layout, lists, Do Multiple menus, Settings map, browser mechanics |
| records.md | finding people, contacts, prospects, categories, notes, delete and restore |
| import-export.md | imports, Valet Import, CSV columns, iCloud, business cards, export |
| cleanup.md | problem records, duplicates, bad emails, health report, housecleaning |
| followup.md | touch cycle, call list, Top100, lead feeds, birthdays, events |
| tasks-calendar.md | tasks, task plans, postcards, AutoTask, calendar, Google Sync |
| email.md | single and bulk email, eCards, drips, opt-outs, texting and Twilio setup, MailChimp |
| mail-setup.md | preferences, signature, letterhead, mail forms, custom drips |
| print-mail.md | letters, mass printing, labels, mailing lists |
| deals.md | buyers, listings, closings, showings, rentals, calculators, flyers |
| money.md | commissions, income, expenses, taxes, referrals, Goals |
| team-account.md | limits, sharing, lead assignment, purchasing, troubleshooting |
| settings.md | every Preferences tab and its fields |
| faq-index.md | official FAQ entries with links |
| videos.md | video tutorials with links |

## Versions
The version is in `SKILL.md`; `CHANGELOG.md` lists changes. MAJOR = files reorganized (reinstall clean), MINOR = new content, PATCH = corrections.

## Support
Published by RealOrganized, Inc., maker of RealtyJuggler. Developer: RealtyJuggler. [Privacy policy](https://www.realtyjuggler.com/Privacy) · [What the skill does with data](PRIVACY.md) · [Issues](https://github.com/realtyjuggler/realty-juggler-ai-skills/issues)
