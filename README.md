# RealtyJuggler Skill

Lets an AI assistant explain RealtyJuggler, walk a realtor through tasks, or do the work in a browser signed in to RealtyJuggler.

Published by RealOrganized, Inc., maker of RealtyJuggler. Privacy: [PRIVACY.md](PRIVACY.md). Questions and problems: [GitHub Issues](https://github.com/realtyjuggler/realty-juggler-ai-skills/issues).

## Guides for realtors
Plain-language guides, as web pages and PDFs, in [guides/](https://github.com/realtyjuggler/realty-juggler-ai-skills/tree/main/guides): what a skills file is, which apps work, installing the skill in Claude, ChatGPT or Gemini (free plans), and using it. Downloads: [latest release](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest).

## Install
Copy the whole `realtyjuggler` folder (SKILL.md plus `references/`) to your AI tool's skills folder. Upgrading: delete the old `realtyjuggler` folder first; don't copy over it, or files from the old version stay behind.

| Tool | Personal | Project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex CLI | `~/.codex/skills/` | `.codex/skills/` |
| Gemini CLI | — | `.gemini/skills/` |

Claude, ChatGPT and Gemini apps: download the ready-made file from the [latest release](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest) (`realtyjuggler-skill.zip` for Claude and Gemini, `realtyjuggler-chatgpt.md` for ChatGPT) and follow the install guide for your app in [guides/](https://github.com/realtyjuggler/realty-juggler-ai-skills/tree/main/guides). Don't upload GitHub's "Download ZIP" of this repo: SKILL.md is nested too deep in it.

Other tools that support the Agent Skills standard: see https://agentskills.io

To do work (not just explain), the AI must be able to control a web browser signed in to RealtyJuggler. Without one, it explains, guides you step by step, or works from CSV exports you give it.

## How it's organized
- `SKILL.md`: loads every time, kept small (~1.5k words): overview of RealtyJuggler, the three ways of working (Explain / Guide / Do), notation key, safety rules and a routing table.
- `references/*.md`: one file per topic, read only when needed. The AI reads just the matching section, so a typical question costs SKILL.md plus one short section. Browser mechanics (screens.md) load only when the AI works in your browser.

| File | Covers |
|---|---|
| screens.md | screen layout, list filters/sort/print, select multiple and Do Multiple menus, Settings map, browser mechanics |
| records.md | find a person, contacts, prospects, categories, notes, attachments, delete, undelete, restore, change log |
| import-export.md | import, Valet Import, CSV columns, iCloud, business cards, moving records, export, Import pages by source |
| cleanup.md | problem records, addresses, unfiled, dead prospects, duplicates, bad emails, health report, annual housecleaning |
| followup.md | touch cycle, call list, Top100, Email Feed and CallNow leads, birthdays, events |
| tasks-calendar.md | tasks, task plans, postcard sequences, AutoTask settings, calendar, Google Sync, phones |
| email.md | single/bulk email, eCards, drips, queue, opt-outs, deliverability, MailChimp |
| mail-setup.md | preferences, signature, letterhead, mail forms, rich formatting, custom drips |
| print-mail.md | letters, mass printing, labels, Christmas mailing, mailing-list exports |
| deals.md | buyers, listings, closings, AutoTask walkthroughs, Extra Status, showings, lockboxes, homes, rentals, calculators, flyers |
| money.md | commissions, income, expenses, taxes, referrals, Goals, education |
| team-account.md | about/limits, sharing, lead assignment, purchasing, passwords, international, help, troubleshooting |
| settings.md | every Preferences tab and its fields |
| faq-index.md | official FAQ entries by topic and vendor, with working links |
| videos.md | all video tutorials with links and the section covering each |
| CHANGELOG.md | what changed in each version (in the skill folder, next to SKILL.md) |

## Versions
The version number is on the first line under the title in SKILL.md; CHANGELOG.md lists what changed, newest first. MAJOR (2.0.0) = files renamed, moved or reorganized: delete the old folder and reinstall clean. MINOR (1.5.0) = new content. PATCH (1.4.1) = corrections only.

## Notation key (for people reading the files)
- "Quoted text" = exact on-screen label. A > B > C = click A, then B, then C. "Main > X" = icon X on the Main screen.
- → = leads to / then / use this instead.
- [V##] = source video tutorial number (see references/videos.md).
- [FAQ] = realtyjuggler.com/FAQ (Nov 2026). [WEB: Page] = realtyjuggler.com/Page. [RPT] = third-party CRM review (Nov 2026).
- [LIVE] = read on the live app (Nov 2026). [USER] = confirmed by the RealtyJuggler team (Nov 2026).
- [M:Name p.N] = RealtyJuggler PDF manual, page N (Manual, Mail, Tasks, Sync, Flyers, Goals, C&R = Commissions and Referrals; https://www.realtyjuggler.com/Docs, read Nov 2026).
- GAP: = not documented yet; the AI checks the live screen or asks you.
- "(confirm)" / "with the user's OK" = the AI asks you before doing it.
- NEVER / ALWAYS / REQUIRED = hard rules.
- Each section: How it works (for explaining) / Steps (for guiding or doing) / Watch out.

## Sources
RealtyJuggler's video tutorials (https://www.realtyjuggler.com/Docs, ~2021), the official FAQ (https://www.realtyjuggler.com/FAQ), the PDF user manuals (2022–2026), the public website including the Import page, and checks on the live app. Priority when they disagree: live screen > videos > FAQ > manuals. If RealtyJuggler's screens have changed, the AI trusts the screen.
