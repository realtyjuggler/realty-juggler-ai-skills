# RealtyJuggler skill: changes

Newest first. Version numbers: MAJOR = files renamed, moved or reorganized (delete the old `realtyjuggler` folder and reinstall clean); MINOR = new content or sections; PATCH = corrections only.

## 1.7.0 (2026-12-16)
- Automatic updates without the directory: this repo is now a Claude plugin marketplace (.claude-plugin/marketplace.json). Add it once in claude.ai ("Customize" > "Plugins" > "Add" > "Add marketplace" > realtyjuggler/realty-juggler-ai-skills) or Claude Code, and new versions arrive by themselves. Team and Enterprise Owners can use "Sync from GitHub" for the whole office.
- Ask the skill whether you have the latest version: it gives its version and, if it can browse, compares it with the newest release and gives the update steps. It never checks on its own.
- Install guides checked against the OpenAI, Claude and Google help pages (16 December 2026): Claude's new upload path ("Customize" > "Skills" > "Add" > "Upload skill"), picking the skill with "/", the "User-created skills" setting for Owners; ChatGPT Skills on Healthcare plans too; Gemini skills picked with "/" or "@". README lists the Antigravity skill folders.

## 1.6.0 (2026-12-16)
- Texting setup from the new SMS Texting Setup manual (Twilio_Setup_Manual.pdf): step-by-step Twilio account setup and connection, upgrading the Twilio account, and the US A2P 10DLC registration with tips for the consent question. New sections in email.md; Call Capture, the Twilio Text Phone dialer, driving directions by text and SMS Alarms got the manual's details.
- Clearer description: it names the three ways of working (Explain, including advice; Guide; Do) and says you can ask the skill about itself.
- New "About this skill" part in SKILL.md: what to offer when you ask what it can do, example questions, and where to install or update it (realtyjuggler.com/ai and the GitHub releases).
- Downloads: the plugin file is now `realtyjuggler-plugin.zip` (it isn't only for ChatGPT). Releases still carry the same file as `realtyjuggler-chatgpt-plugin.zip` for older links. The plugin now has the RealtyJuggler icon and links the privacy policy at realtyjuggler.com/Privacy.

## 1.5.2 (2026-12-14)
- Ready for the Claude plugin directory: the repo now has a plugin manifest (.claude-plugin/plugin.json), a privacy note (PRIVACY.md) and a publisher line in the README. The skill's instructions are unchanged.
- README install note corrected: download `realtyjuggler-skill.zip` (Claude, Gemini) or `realtyjuggler-chatgpt.md` (ChatGPT) from the latest release and follow the guide for your app in guides/.

## 1.5.1 (2026-11-21)
- Install note for Claude's "Upload a plugin" / skill upload screen: upload realtyjuggler.zip (the skill folder only), not RJ_Skills.zip (the whole project).

## 1.5.0 (2026-11-21)
- Version numbers and this change list are new. The version is on the line under the title in SKILL.md.
- Checked the skill against the Import instructions page (realtyjuggler.com/Import, ~80 sources). It now lists every source so the AI can look up the right export steps when you name your old CRM, and it explains the CSV column rules and the live Prospect import formats (Zillow, Trulia, LandVoice and others).
- Checked against all 7 PDF user manuals (396 headings). Added what was missing: the @ icon for sending from your own email program, the iCalendar feed, Google event colors and "Categories to Guests:", the "Google Gmail Search" link, and flyer logo, disclaimer and printing tips.
- Important corrections: transferring a deal deletes its unsent letters; merging duplicates keeps the older record, and the newer record's mail, tasks and notes are not merged (copy what you need first).
- Fixed labels that changed on the live screen ("Auto Save To Google:") and corrected stale manual page numbers.
- Google Sync and spreadsheet import each got their own section, so a typical question still loads only a short piece.

## 1.4.0 (2026-11-21)
- Checked every one of the ~430 official FAQ answers against the skill and filled the gaps in the sections where each topic lives (Google Sync errors, renaming and deleting task plans, troubleshooting, mail status tabs, eMail Feed addresses).
- New FAQ index (references/faq-index.md): every vendor and topic links straight to its official FAQ answer, so per-vendor steps (exports, lead feeds, imports) are looked up instead of stored.
- Made the skill cheaper to run: the always-loaded part was cut by about a third. Browser mechanics moved to a new screens.md file, and import/export moved out of records.md into a new import-export.md file.
- Version 1.3.0 was not used; numbering jumps from 1.2.0 to 1.4.0 to match the project's conversation count.

## 1.2.0 (2026-11-21)
- Validated the skill: every video tutorial maps to a section, and every on-screen label in quotes was checked against the videos, the FAQ or the live app. Labels that could not be confirmed were reworded as plain text.
- Tested the most-used tasks live on test records (touch cycle, birthday AutoTasks, global tasks, building and applying task plans), then deleted the test records.
- Important fix: new email starts as "Pending", which sends automatically. The skill now sets "Draft" first and switches to "Pending" only after you approve.
- Corrected labels that had changed since the videos (moving a record to another account, repeating tasks, mass printing with missing addresses, closing status).
- Documented the AutoTasks for seller-side closings and rentals, and that prospects get no deal AutoTasks.

## 1.1.0 (2026-11-21)
- Aligned the skill with the live app: Main screen, Settings, all 15 Preferences tabs, Mail, Phone/Text, and the Do Multiple menus on 14 list screens.
- New settings.md: every Preferences tab and its fields.
- Closed 22 of 23 open gaps (restore screen, backup timing, opt-out types, signature images, text-message steps and more), some confirmed by the RealtyJuggler team.
- Corrected several things the older videos showed differently (left menu changes by screen, contact record tabs, restore backup timing).

## 1.0.0 (2026-11-20)
- First version: built from all 72 RealtyJuggler video tutorials, organized as one small main file plus one reference file per topic.
- Three ways of working: explain, guide you step by step, or do the work in your signed-in browser, with safety rules (ask before deleting, merging, importing or sending).
- Added plan, price and limits, a list of what RealtyJuggler does not do, and features from the public website (phone dialer, Call Capture, lead feeds, text messages, permissions).
- Index of all video tutorials with links and the section covering each.
