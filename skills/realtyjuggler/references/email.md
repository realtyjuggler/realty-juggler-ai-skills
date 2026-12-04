# RealtyJuggler: Sending Email

## How mail works [V12, V61, V71, FAQ]
How it works: Main > Mail screen: View ALL Mail, Email Opt-Out, Bulk Email, Export Mailing List, Mail Forms, Postcards, Print Pending Mail, Mass Print Letters, Labels & Envelopes, Preferences, Letterhead, MailChimp Newsletter. The same templates serve email and printed letters (Media: Email or Print). Status "Pending" mail goes out automatically at its send date/time (earliest: 2 hours from now; "Get Sample Email" previews at once) [FAQ]; "Draft" waits. Then "Sent". Emails go from RealtyJuggler's servers with reply-to = the user's address, an unsubscribe link and the return address (required; can't be removed) [FAQ]. No SMTP settings; to send from the user's own mail program instead, the @ icon (mail-setup.md, Mail preferences). Icons in mail lists: @ = email, envelope = print.
Watch out: confirm with the user before anything that sends or queues mail. Use Status "Draft" until approved. Setup (signature, letterhead, templates): mail-setup.md. Printing: print-mail.md.

## Send one email or eCard [V12, V16, V59, LIVE, M:Mail p.39]
Steps:
1. Open the Contact or Prospect > Mail tab > "New Mail".
2. Media: Email. Status: a new mail starts as "Pending" [LIVE]: set "Draft" FIRST, and "Pending" only after the user approves.
3. Send date/time and "To:" (pick the address); "BCC To:" for a spouse or work address.
4. Bottom drop-downs: library (Standard, Spanish, Custom, the current "eCards - Occasions <year>" or "eCards - Holidays <year>") then "Library Template". Fills subject and body; edit if needed.
5. "Get Sample Email" sends a preview to the user; check it.
6. Done. Pending email sends at the send time.
- "To:" holds one person (the template greets them); more people → "BCC To:", commas between addresses [M:Manual p.23].
- Own email program (attachments, groups, own Sent folder): the "@" icon right of an email address on the record [LIVE] opens the computer's default email program, pre-addressed with the user's signature; a mail form's "send by hand" link does the same [M:Manual p.23, M:Mail p.39]. Wrong program opens → Guide: Chrome + Gmail: open Gmail, click the protocol-handler (double-diamond) icon in the address bar, allow Gmail for mailto links (or chrome://settings/handlers); Firefox: Settings > search "mailto"; Mac: Mail > Preferences > General > "Default Email Reader"; Windows: Default Apps > choose defaults by link type > MAILTO [M:Mail p.39–40]. Mail sent this way isn't tracked in RealtyJuggler.

## Birthday eCard [V59]
Steps: Main > All Tasks > Show Category "B-Day" > "7 Days" tab > click the task > Mail tab > "New Mail" > Status "Draft" FIRST (new mail starts as "Pending") > Media Email > send date = the birthday, 9 AM > To: > library "eCards - Occasions <year>" > pick a card > "Get Sample Email" > Done. Show the user the list; set "Pending" only with their OK. Then mark the birthday task done (followup.md).
Watch out: eCards don't include the letterhead. Libraries update yearly; holiday cards vary by country.

## Bulk email / holiday eCard [V42, V59, V43]
Steps:
1. Main > Mail > Bulk Email.
2. Start Date/time (e.g. Dec 23, 9 AM for a holiday card).
3. "Send Emails to:" (Select Mailing To) e.g. "All Contacts Matching Show Category"; pick the category in Show Category (upper-right). Several categories: Show Category > "Select Multiple".
4. "Emails to Include:": "First Email in Each Selected Record" (default) or "ALL Emails…".
5. "Use:" library (Standard, Custom, "eCards - Holidays <year>"…) + "-- Library Template --".
6. "Get Sample Email" to preview. Show the user the count + sample.
7. After approval: "Create Email Batch" > OK. Review with "View Mail Queue".
Watch out: Return Mailing Address must be set (mail-setup.md, Mail preferences). Opt-outs, bad emails and role addresses (sales@, info@…) are skipped automatically [FAQ]. Bulk email updates Last Contact. Only to people who know the user.

## Apply a drip sequence [V14, V17, V45, V67]
How it works: a drip = a timed series of emails or letters (plus optional tasks) from a library or custom Drip Group. Libraries: Standard Drip, Spanish Drip, Exotic Drip, Custom Drip.
Steps:
1. Record > Mail tab > "New Drip Mail".
2. Media: Email, Print or Interleave. Status: "Draft" until the user approves, then "Pending". Start date. "To:" (+ "BCC To:").
3. Library (e.g. Standard Drip) + "-- Drip Group --" (e.g. "Prospect - General").
4. "Create Drip Mails" → OK (confirm; it says how many mails/tasks it will create).
5. Email drips send themselves. Print drips: print-mail.md, Print pending mail.
Watch out: drip already applied to this record → a red warning appears; "Create Drip Mails" would send it again [M:Mail p.18]. Late sequence → bold red link on the record's Mail tab shifts unsent items forward. After email/signature changes: New Drip Mail again; follow the red message to rebuild only unsent letters. No list's "-- Do Multiple --" menu applies a drip [LIVE]; do it per record with "Next >".

## Cancel queued mail [V14, V42]
Steps: record Mail tab (or Bulk Email > "View Mail Queue") > "multiple rows" > check the Pending items (header checkbox = all) > Do Multiple > "Delete Selected Rows" (wording varies) > OK. Only Pending (unsent) mail can be stopped.

## Review sent mail & read tracking [V60, V15, V71, LIVE, FAQ]
Steps:
- Main > Mail > View ALL Mail [LIVE]: tabs "Pending", "Sent" (by month), "Other"; Show: All / Email / Print. Read-rate percentages show upper-right [FAQ].
- Read tracking on: Main > Settings > Preferences > Mail > "Track if Email was Read". Opened emails show Status "Sent plus Read" (FAQ writes "Sent+Read"; with when). Link clicks are NOT tracked [RPT].
- Gmail history: record > Mail tab > "Google Gmail Search" (bottom) searches the user's Gmail for mail with that person; needs Google Sync [LIVE, M:Sync p.13].
Watch out: several emails never opened → RealtyJuggler adds category "Unread" to the record (old address or junk folder) [FAQ]; call for a current address instead of sending more.

## Opt-outs, bounces & complaints [V42, V72]
How it works: RealtyJuggler tracks unsubscribes, bounce-backs and spam complaints and keeps an Opt-Out list. Problem addresses show red and crossed out in lists (hover for the reason) and are skipped by queued and bulk email.
Steps: Main > Mail > Email Opt-Out (tabs Opt-Out, Add, Summary; also the "Opt-Out Email" tab on Bulk Email). "Add" an address the person asked to remove; "Download" the list for another email vendor; "Reset" only when the user confirms it was a mistake.
- Hard bounce: get a new email by phone/text. Unreachable → Dead.
- Opt-out: stop emailing. Keep if reachable another way; else Dead.
- Complaint: ask the user: call to check, or Dead. If a mistake, the recipient marks "not spam", then "Reset" next to the address.
- Failed email: fix the address, or set Media to Print; set Status back to Pending.
- Bogus address (e.g. spam@NoSpam.com, profanity): never email (spam-trap risk); flag to the user. Cleaning services: Kickbox, BulkEmailChecker.
- Find them all: cleanup.md, Bad emails.
- Email Opt-Out list Show filter [LIVE]: All, HardBounce, Complaint, OptOut, OptIn.
- "OptOut" vs "OptOutAll" [RPT, USER] (the FAQ calls the first level "OptOutDrip"): OptOut stops only bulk and drip (automated) email; the person still gets individual emails. OptOutAll stops those plus individual emails. Individual emails carry an OptOutAll link; bulk and drip emails carry two links (opt out of automated emails like these / opt out of all emails). Many people want normal emails but no drips, so honor OptOut by skipping bulk/drips only.
- How people opt out/in [USER]: usually the recipient clicks the opt-out link in an email; clicking the same link a second time opts them back in. The user can opt someone out or back in by hand at Main > Mail > Email Opt-Out (e.g. after an accidental opt-out; confirm with the user first).

## Deliverability & email reputation [V71, V72, M:Mail p.22]
How it works: RealtyJuggler delivers ~98–99% to inboxes because it enforces email vendors' rules. Too many bounces, opt-outs or complaints push the user's mail to junk and can get the user (and RealtyJuggler) blacklisted.
Rules to follow and explain:
1. Email only people who know the user and expect it. Never strangers or old cold leads.
2. Best trick: on first meeting, the user sends a short non-promotional email from their normal inbox asking for a reply (confirms the address; filters then trust later mail).
3. Remove crossed-out addresses (cleanup.md, Bad emails); delete old cold leads.
4. Golden Rule: if you'd mark it spam, don't send it.
5. Avoid: ALL CAPS, lots of punctuation in the subject, odd characters (@ for O), "ransom-note" mixed fonts, image-only emails, attachments or unknown links.
6. Never send the same email repeatedly or many emails quickly to one person.
7. Free mailbox (aol.com, hotmail.com …) as the From address raises the spam score (~20%); a paid or own-domain address (e.g. Google Workspace) is better. Ask new contacts to add the user to their address book; if a first email went to junk, ask them to mark it "not junk" [M:Mail p.22–23].
Problem list: Main > Mail > Email Opt-Out (Summary tab: open rates and counts of bounces, complaints, opt-outs). RealtyJuggler automatically adjusts bulk email when deliverability problems appear [RPT], and staff help with deliverability by phone.

## Text messages (SMS) [V74, WEB: realtyjuggler.com/SMS, LIVE, USER]
How it works: one-on-one two-way texts (and MMS: images, flyers converted from PDF, video thumbnails) with clients, prospects, agents and vendors. Runs through Twilio, a separate service the user connects and pays directly (RealtyJuggler adds no markup; most agents spend under ~$100/year). Each person has their own thread, visible on an SMS screen, on their contact record and on deals they're part of. Delivery and read status are tracked.
- No bulk, scheduled or group texts (legal prior-written-permission rules).
- First text to each person includes opt-out instructions. Reply STOP → automatic opt-out list / DNC (never text them); START opts back in.
- Text alerts (new leads, appointments, showings) and Call Capture use the same Twilio setup (followup.md, Call Capture).
Steps: setup → Guide: RealtyJuggler configures it free by phone, (970) 672-3467; the user needs a Twilio account. Settings live in Main > Settings > Phone > "Phone Settings" [LIVE]: "Your Mobile Phone:", "Twilio Account SID:", "Twilio Auth Token:", "Twilio Phone Number:" (Guide: secrets; the user types them), "Text Links Using:" MMS (Embed) / SMS (Link), "SMS Categories:", "Blocked Phone Numbers (1 per line):", "Twilio: Logs | Billing" links.
Send a text [USER, LIVE]: open the Contact > "SMS Texting" tab (list: Date, Name, Type, Categories; one row per phone, e.g. "Name - Main (phone)") > click the row → SMS Thread screen (Main:SMS Texting:SMS Thread; buttons "Return", "Delete Thread", "Mark Unread"; tabs SMS Thread, Backlinks, Transfer; "Phone:", "Name:", "Categories:") > type in the message box at the bottom > send button (round, right of the box); paperclip = attach a file/image. Prospect and deal records also have an "SMS Texting" tab listing threads with all parties. All threads, or start a new one: Main > SMS Texting; "Show Category:" All, Unfiled, Replied, NOT Replied, DNC. Sending a text = sending a message: show the text and get the user's OK first.
- Before Twilio setup the SMS screen says "You must activate your Twilio account first." Deleted threads: Settings > Undelete (Show "SMS Thread"). Whether a text counts as a touch: settings.md, Touch tab. Manual: Main > Settings > Phone > Tutorial 74 "SMS Manual".
Watch out: text only people who know the user; never try to work around the no-bulk rule.

## Newsletters [RPT, WEB: Integrations]
How it works: RealtyJuggler has no built-in newsletter. Options: eCards (Bulk email / holiday eCard), a bulk email that links or attaches the user's own PDF newsletter (mail-setup.md, Rich formatting), content partners (e.g. Keeping Current Matters), or a newsletter service (MailChimp below; others via print-mail.md, Export mailing list).

## MailChimp [V46]
How it works: sends a RealtyJuggler category to a MailChimp audience for newsletters. Free on MailChimp's small plan.
Steps:
1. (User, at MailChimp) create an account; "Audience" > "Create Audience" > Save; Profile > Extras > API Keys > "Create A Key"; copy it.
2. Main > Mail > MailChimp Newsletter > "Edit API Key…" > paste (no spaces) > OK > choose "MailChimp Audience Name".
3. Select Mailing To (e.g. "All Contacts Matching Show Category") + Show Category (e.g. Newsletter); first email or all emails per record.
4. "Send List to MailChimp" > OK (with the user's OK).
Watch out: bad, opted-out and complaining addresses are filtered out. The audience is additive (sending Prospects later adds to it) and duplicates across databases are removed. Constant Contact and other vendors: print-mail.md, Export mailing list.
