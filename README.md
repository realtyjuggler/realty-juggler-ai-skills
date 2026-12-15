# RealtyJuggler Skill

An AI skill that lets Claude, ChatGPT, Gemini and other assistants explain RealtyJuggler CRM, guide realtors step by step, or do the work in a browser signed in to RealtyJuggler.

## Contents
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
| [M:Name p.N] | PDF manual, page N (Manual, Mail, Tasks, Sync, Flyers, Goals, C&R = Commissions and Referrals) | [realtyjuggler.com/Docs](https://www.realtyjuggler.com/Docs) | 2022–2026 |
| [WEB: Page] | Public website page | realtyjuggler.com/Page | Nov 2026 |
| [USER] | Confirmed by the RealtyJuggler team | — | Nov 2026 |
| [RPT] | Third-party CRM review | — | Nov 2026 |

When sources disagree: live screen > videos > FAQ > manuals.

## Install
- **Claude, ChatGPT or Gemini app:** download from the [latest release](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest) (`realtyjuggler.skill` for Claude and Gemini, or the same file as `realtyjuggler-skill.zip`; `realtyjuggler-chatgpt-plugin.zip` for ChatGPT's Skills upload; `realtyjuggler-skill-combined.md`, the whole skill in one file, for a ChatGPT Project) and follow the guide for your app in [guides/](guides/). Don't upload the release's "Source code" files or GitHub's "Download ZIP" of this repo.
- **Coding tools:** copy the whole `skills/realtyjuggler` folder into your skills folder. When upgrading, delete the old folder first.

| Tool | Personal | Project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex CLI | `~/.codex/skills/` | `.codex/skills/` |
| Gemini CLI | — | `.gemini/skills/` |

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
| email.md | single and bulk email, eCards, drips, opt-outs, MailChimp |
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
Published by RealOrganized, Inc., maker of RealtyJuggler. [Privacy](PRIVACY.md) · [Issues](https://github.com/realtyjuggler/realty-juggler-ai-skills/issues)
