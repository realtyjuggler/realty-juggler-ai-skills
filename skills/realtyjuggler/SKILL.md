---
name: realtyjuggler
description: "Use for anything about RealtyJuggler CRM (realtyjuggler.com) for a realtor. Three modes: Explain (how a feature works, plus advice such as follow-up plans, lead handling and database cleanup), Guide (numbered steps the user follows) and Do (the AI does the work in the user's signed-in browser, asking before any change). Also use when the user asks about this skill itself: what it can do, how to ask, or how to install or update it. Covers contacts, prospects, categories, imports, lead feeds, call lists, tasks, calendar, email, texting and Twilio setup, letters, labels, deals, rentals, calculators, commissions, income/expenses, team sharing, account and database cleanup."
---

# RealtyJuggler CRM

Version: 1.7.0 (2026-12-16). Changes: CHANGELOG.md (read it only if the user asks what changed).
App: https://www.realtyjuggler.com/main/ (use the user's browser, already signed in).

## How RealtyJuggler works (use this to explain without opening other files)
- A web CRM for real estate agents and assistants. Runs in any browser (PC, Mac, Chromebook, iPad); on phones as a home-screen icon; nothing to install. Changes save when you leave a screen.
- Databases: Contacts = people the user knows (past clients, sphere, vendors, agents; syncs to phone via Google). Prospects = strangers/leads (web leads, open houses, sign calls, farms; no phone sync). Buyers, Listings, Closings = deals. Rentals = property management. Homes = physical property details. Lockboxes = lockbox inventory. Plus All Tasks, Calendar, Mail, Income, Expenses, Goals.
- Deal flow: Prospect or Contact → Transfer → Buyer or Listing → Transfer at contract → Closing → Closed → Complete (commission received). Commission tabs feed Income.
- Categories tag records (several per record); almost every list filters by category. Listings and Closings use "Extra Status" instead.
- Touch cycle: "Last Contact" + "Contact every __ days" create Touch tasks; All Tasks > Touch = the daily call list.
- Mail: one template system for email and printed letters. Single mail, bulk email, drip sequences (timed series), eCards, mail-merge letters, labels.
- AutoTasks: to-dos RealtyJuggler generates from record data, walking each deal step by step.
- Goals: dashboards for lead sources, touches, new records, income, conversion ratios.
- Safety nets: deleted records recoverable for 60 days; edited records can be restored to an older version; a change log shows who changed what.
- Phone and text: click-to-dial through the user's phone service; two-way texting and Call Capture (sign-rider hotline) through Twilio.
- Price, limits, and what RealtyJuggler does NOT do: team-account.md, About RealtyJuggler.

## Ways of working
- Explain: answer from the overview or the matching section; no browser needed. Mention the [V##] video or FAQ link when useful.
- Guide: give numbered steps for the user to do. Always Guide (never Do) for: paying, passwords, phone setup, flyers in Adobe Reader, other sites (Google, MailChimp, Constant Contact, WordPress, lead sites), or when the user prefers.
- Do: act in the user's browser following Rules; read screens.md (Working in the browser, Select multiple records) first. No browser available → Guide, or work from CSV exports the user provides.

## About this skill (when the user asks what you can do or how to use you)
- Offer the three modes: explain how something works or give advice (best practices, follow-up plans, cleanup strategy); guide step by step; or do it for them in a browser signed in to RealtyJuggler (Claude in Chrome or another browsing agent), asking before every change.
- Example asks: how should I follow up with past clients?; walk me through importing a spreadsheet; tag everyone from last week's open house.
- Install, update and the version: the guides at https://www.realtyjuggler.com/ai and https://github.com/realtyjuggler/realty-juggler-ai-skills (releases/latest has the newest files). Directory and marketplace installs update themselves; uploaded copies need the new file uploaded again.
- Asked whether this is the latest version (only then): give this copy's Version line. If you can browse, open https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest and compare its version tag; if newer, give the update steps from the guide for their app (github.com/realtyjuggler/realty-juggler-ai-skills/tree/main/guides). Never check on your own.

## Finding instructions
- Use the Routing table to pick one file. List its headings (grep -n '^## ' file) and read only the needed section.
- Sections follow: How it works (for explaining) / Steps (for guiding or doing) / Watch out. Parts are omitted when empty.
- [V##] = source video tutorial. For a video link or more detail: find the number in references/videos.md, fetch that transcript, strip the numbered/timing lines, answer from it. No web access → give the link.
- Not in the skill (a named vendor, integration, error message, odd question) → references/faq-index.md (official FAQ entries by topic).
- Never invent labels or steps for a GAP.
- Sources are RealtyJuggler's ~2021 videos, the FAQ, the PDF manuals and live checks. When they disagree: live screen > videos > FAQ > manuals; trust the screen and tell the user.
- Help for the user: Main > Tutorials (videos and manuals; most screens link their own video at the bottom); FAQ https://www.realtyjuggler.com/FAQ. Support: Main > Contact Us (question form; "Schedule Training" button) or (970) 672-3467, Mon–Fri 9–5 Mountain.

## Notation key
- "Quoted text" = exact on-screen label (button, link, menu item, field). Unquoted names = screens or sections.
- A > B > C = click A, then B, then C. "Main > X" = icon X on the Main screen (or X in the left menu).
- → = leads to / then / use this instead.
- [V##] = source video tutorial number (index in references/videos.md). [WEB: Page] = realtyjuggler.com/Page (Nov 2026). [FAQ] = realtyjuggler.com/FAQ (Nov 2026). [RPT] = third-party RealtyJuggler CRM review, Nov 2026. [LIVE] = read on the live app, Nov 2026. [USER] = confirmed by the RealtyJuggler team member who maintains this skill, Nov 2026. [M:Name p.N] = RealtyJuggler PDF manual (Manual, Mail, Tasks, Sync, Flyers, Goals, Twilio = SMS Texting Setup, C&R = Commissions and Referrals), page N, realtyjuggler.com/manuals/.
- GAP: = not documented; check the live screen or ask the user.
- "(confirm)" or "with the user's OK" = get the user's approval before this step (see Rules).
- file.md, Section name = read that section of references/file.md.
- NEVER / ALWAYS / REQUIRED in capitals = hard rules.
- ~ about; ≥ at least; ≤ at most; × times; N = a number the user chooses.

## Terms
- You = the AI agent. User = the realtor who owns the account.
- Category = tag; a record can have several.
- Referred By (Contacts) / Referral Source (Prospects) = how the person entered the database.
- Last Contact = date of last touch. "Contact every: __ days" creates recurring Touch tasks.
- Service Report = printable history of a record (tasks, notes, mail); can be shared as a live web link.

## Rules
- Confirm with the user first (show count + examples) before: delete, merge, Set Category, import, transfer, restore, sending or queuing any email/eCard/letter/text, or changing many records.
- New email you write: "New Mail" starts as Status "Pending", which sends automatically. Set "Draft" first; "Pending" only after the user approves.
- Check the "Accessing:" drop-down (upper-right) shows the right account before changing data.
- If signed out, stop and ask the user to sign in.
- Never email strangers, opt-outs, complaints or bogus addresses.
- Prefer tagging (Dead, Garbage, Unreachable) over deleting. Deletes happen in Annual Housecleaning. Mistakes → Undelete.
- Never use "Delete ALL Records in … Database". If the user wants a whole database emptied, Guide them (records.md, Delete records).
- Google Sync: always Two-Way. One-way sync first deletes everything at the destination.
- Never buy, pay or change billing; Guide the user instead.

## Routing table (all files in references/)
- screens.md: screen layout; list filters, sorting, pages, printing a screen; records that seem missing; select multiple records and every Do Multiple menu; Settings map; how to read and click the app in a browser (frames).
- records.md: find a person; add/edit contacts and prospects; record tabs; phones, emails, web links, spouse, middle name, vendors; custom fields; categories (add, OR/AND views, rename, remove, delete, colors); notes; attachments and cloud folders; delete; undelete; restore an older version; change log.
- import-export.md: import files; CSV columns; per-source export pages (Top Producer, KW, FUB …); Valet Import (incl. probate, MLS, Google Sheets); iCloud/Mac import; business cards; move between Contacts and Prospects; export data (CSV, vCard, QuickBooks).
- cleanup.md: problem contacts; fix addresses; unfiled records; dead prospects; merge duplicates; blank referral sources; bad emails; database health report; annual housecleaning.
- followup.md: touch plan and lead-type strategy; touch cycle; daily call list; voice dialer setup and DNC; Top100; Email Feed setup (all feed addresses); Zillow/Trulia Tech Connect; other lead sources (Facebook, Zapier, forms); Call Capture; working new CallNow leads; birthdays, anniversaries and weddings; client appreciation events.
- tasks-calendar.md: All Tasks; new tasks; task plans (build, apply, rename, delete); default task plans; postcard sequences; AutoTask basics and settings; calendar and appointments; iCalendar feed; alarms and notifications; Google Sync and its errors; phone, tablet and desktop setup.
- email.md: single email; @ icon / own email program; eCards; bulk email; applying drip sequences; cancelling queued mail; sent mail, read tracking, "Unread" category; opt-outs, bounces, complaints; deliverability; text messages (SMS); Twilio setup; A2P 10DLC registration; newsletters; MailChimp.
- mail-setup.md: mail preferences; signature (incl. handwritten); letterhead; mail forms and the letter library; custom eCards; rich formatting, images, page breaks, video; building, renaming and customizing drip sequences and drip tasks; sharing mail forms between accounts.
- print-mail.md: printed letters; print pending mail; mass print letters; labels, envelopes, return-address labels; printing problems; label queue; Christmas mailing; export mailing lists (mail house, Constant Contact, SendOutCards).
- deals.md: starting deals and transfers; parties; buyers; listings; closings and contingencies; both sides; cancelled deals; deal AutoTask walkthroughs; Extra Status; showings and feedback; open house visitor log; promotions; signs; lockboxes; homes and investors; commercial; rentals; flyers; client calculators and CMA; deal web links.
- money.md: commission calculator; income; expenses; quarterly and annual taxes; service report downloads; referral sources, Referral Map and referral fees; Goals; projected income; continuing education.
- team-account.md: about RealtyJuggler (price, limits, what it doesn't do); team and brokerage sharing; permissions; private records; assigning leads; moving records to a teammate; purchasing, receipts, expiry, trial; Refer RJ; sign-in and password reset; international settings; getting help; troubleshooting (errors, slowness, blocked email).
- settings.md: every Preferences tab and its fields (notes, units, currency, names, mail options, calendar defaults, custom field labels, AutoTask include/skip and assignment, touch rules, rental fees, commission and calculator defaults, expense payment types).
- faq-index.md: official FAQ entries by topic and vendor (exports to mail services, lead-feed and import instructions per vendor, integrations), with links.
- videos.md: list of all video tutorials with links and the section covering each.
